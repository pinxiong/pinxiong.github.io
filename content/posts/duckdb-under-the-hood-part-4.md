---
title: "DuckDB Under the Hood, Part 4: How Pipelines and Atomic Morsels Put Every Core to Work"
date: 2026-12-30
draft: false
description: "A source-level look at DuckDB pipelines, event dependencies, atomic morsel claiming and thread scaling from 1 to 8 workers."
tags: ["ai", "agents", "duckdb", "database", "olap", "parallelism", "architecture"]
images: ["/images/duckdb-under-the-hood-part-4/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-4/cover.png"
  alt: "DuckDB Under the Hood Part 4 cover showing pipelines, events and atomic morsels"
---

Part 3 ended with one `DataChunk` of 2,048 rows moving through a chain of operators. That explains what one thread computes, not how eight threads divide 2,457,600 rows without stepping on each other. The answer lives one level up in DuckDB's parallel executor: a scheduler turns a physical plan into dependent events, each event launches tasks for a pipeline, and the scan hands out row groups through a single atomic counter.

This article follows that path in the pinned source at commit `5b661ff8e667588a116d806a71af2db925c53e12`, then measures how three queries on that table scale from 1 to 8 threads on a local DuckDB v2.0.1 build. The source citations are reproducible; the timings describe one machine only.

## 1. Three axes, not one

The cost map in Part 1 separated storage, execution and parallelism on purpose. Part 2 stayed in storage with row groups, column segments and zonemaps. Part 3 stayed in execution with vectors and dispatch. Part 4 moves to parallelism, where three ideas stay orthogonal:

- **Vectors** define the batch unit inside one operator call. `DEFAULT_STANDARD_VECTOR_SIZE` is 2,048 rows and the row group is 122,880 rows or exactly 60 vectors.[1][2]
- **Pipelines** define the chain of operators that pushes `DataChunk` objects from a source to a sink, with blocking operators such as a hash join splitting that chain into separate pipelines.[3]
- **Threads** define who runs those pipeline tasks. `TaskScheduler::SetThreads` sets the number of worker threads, and each pipeline asks the scheduler how many threads it may use.[4][5]

![Left: one pipeline of 1,200 vectors from Part 3; right: eight PipelineTasks over 20 row groups in Part 4](/images/duckdb-under-the-hood-part-4/F1-one-vector-to-many-workers.png)

*Figure 1: Part 3 traced one batch at a time through one pipeline. Part 4 adds events, task queues and an atomic claim counter on top of the same 2,048-row layout.*

Nothing about the vector size changes when threads increase. A 2,048-row `DataChunk` stays the unit of work; the executor simply runs many chunks in parallel across row groups.

## 2. From a physical plan to ordered events

The executor does not start threads directly on a physical operator tree. It first builds `MetaPipeline` objects, where a meta pipeline is a set of pipelines that share one sink, then resolves them into a schedule of stages. The header states the rule for joins explicitly: for joins, DuckDB builds the blocking side first, and the streaming pipeline gets a dependency on it.[3]

```cpp
// executor.cpp:99-143
void Executor::ScheduleEventsInternal(ScheduleEventData &event_data) {
	auto &events = event_data.events;
	D_ASSERT(events.empty());

	auto schedule = std::move(event_data.resolved_schedule);
	const bool reused_resolved_schedule = schedule != nullptr;
	if (!schedule) {
		schedule = BuildPipelineSchedule(event_data.meta_pipelines);
	}
	if (schedule->HasCycle(PipelineScheduleGraph::SCHEDULED)) {
		throw InternalException("Cyclic dependency in pipeline schedule");
	}
	// Recursive seeds belong to the initial schedule. Iterations use a separate schedule.
	if (event_data.initial_schedule) {
		if (reused_resolved_schedule) {
			// The reused schedule already carries the runtime-filter edges the liveness analysis validated,
			// so only the stale filters need clearing.
			ClearRuntimeFilters(*schedule);
		} else {
			ScheduleRuntimeFilters(*schedule);
		}
	}
	events.reserve(schedule->stages.size());
	for (auto &stage : schedule->stages) {
		events.push_back(CreatePipelineScheduleEvent(stage, event_data.initial_schedule));
	}
	for (idx_t stage_idx = 0; stage_idx < schedule->stages.size(); stage_idx++) {
		for (auto dependency : schedule->stages[stage_idx].dependencies) {
			events[stage_idx]->AddDependency(*events[dependency]);
		}
	}
	for (auto &pipeline : schedule->initialize_on_schedule_pipelines) {
		pipeline.get().ResetSource(true);
	}
	// verify that we have no cyclic dependencies
	VerifyScheduledEvents(events);

	// the events that do not have dependencies start the schedule
	for (auto &event : events) {
		if (!event->HasDependencies()) {
			event_data.ready_events.push_back(event);
		}
	}
}
```

`CreatePipelineScheduleEvent` (lines 77 to 97) maps each stage to an event type: `INITIALIZE`, `EXECUTE`, `PREPARE_FINISH`, `FINISH` and `COMPLETE`. The `HasCycle` check guards the dependency graph before anything runs. Events without dependencies become the ready seeds. For our familiar aggregation query with a hash join, the build side consumes the 100,000-row `customers` dimension table, and the probe pipeline that scans 2,457,600 `orders` rows waits for the build to finish.[3][6][11]

![Left: the five ordered event stages; right: the hash join build barrier before the probe pipeline](/images/duckdb-under-the-hood-part-4/F2-meta-pipeline-events.png)

*Figure 2: Event stages on the left, and the build-before-probe dependency on the right. The schedule graph encodes which pipeline may start only after another completes.*

This is why a database with many cores still has synchronization points. Parallelism applies inside each pipeline, while the dependency graph decides when one pipeline may feed the next.

## 3. One atomic counter hands out scan work

Once a pipeline's execute event is ready, workers need to divide the scan. Part 2 showed that `orders` holds 20 row groups of 122,880 rows. `RowGroupCollection::InitializeParallelScan` copies references to the loaded segments into `state.claim_nodes` when the claim mode is `ATOMIC` and resets `claim_index` to zero.[7]

```cpp
// row_group_collection.cpp:397-431
optional_idx RowGroupCollection::NextParallelScanAtomic(ClientContext &context, ParallelCollectionScanState &state,
                                                        CollectionScanState &scan_state, bool initialize_columns) {
	D_ASSERT(!state.reorderer && !state.partitions_to_scan);
	D_ASSERT(!state.row_number_base.IsValid() && !scan_state.row_number_base.IsValid());
	D_ASSERT(!ClientConfig::GetConfig(context).verify_parallelism);
	idx_t skipped_rows = 0;
	while (true) {
		const auto index = state.claim_index.fetch_add(1, std::memory_order_relaxed);
		if (index >= state.claim_nodes.size()) {
			break;
		}
		auto &node = state.claim_nodes[index].get();
		auto &row_group = node.GetNode();
		const auto start = node.GetRowStart();
		const auto end = MinValue<idx_t>(start + row_group.count, state.max_row);
		const auto count = end > start ? end - start : 0;
		scan_state.batch_index = node.GetIndex() + 1;
		if (count &&
		    InitializeScanInRowGroup(context, scan_state, *state.collection, node, 0, end, initialize_columns)) {
			if (skipped_rows) {
				state.skipped_rows.fetch_add(skipped_rows, std::memory_order_relaxed);
			}
			return count;
		}
		skipped_rows += count;
		if ((index + 1) % 2048 == 0) {
			context.InterruptCheck();
		}
	}
	if (skipped_rows) {
		state.skipped_rows.fetch_add(skipped_rows, std::memory_order_relaxed);
	}
	scan_state.batch_index = state.claim_nodes.size();
	return optional_idx();
}
```

The central line is `claim_index.fetch_add(1, std::memory_order_relaxed)`. Each worker gets a distinct old value in one atomic step and uses that value to pick a row group. There is no central dispatcher assigning ranges and no mutex around the handout. When the returned index reaches `claim_nodes.size()`, the loop ends and the worker returns an empty `optional_idx`. Two details are easy to miss. First, `skipped_rows` accumulates locally across skipped claims and is added atomically to `state.skipped_rows` before the function returns, so zonemap pruning stays visible to the wider scan. Second, `context.InterruptCheck()` runs inside the skip branch when `(index + 1) % 2048 == 0`, which lets a cancelled query stop even when many row groups are skipped.[7]

![Left: the claim array of 20 nodes and one atomic counter; right: four workers receiving distinct indices](/images/duckdb-under-the-hood-part-4/F3-atomic-claim.png)

*Figure 3: Atomic morsel claiming in `NextParallelScanAtomic`. The counter is shared; each row group is assigned to exactly one worker.*

A row group is the morsel in this path. It is large enough that the atomic operation costs almost nothing next to scanning 122,880 rows and small enough that 20 row groups can still spread across eight workers.

## 4. Launching tasks and respecting limits

`Pipeline::Schedule` decides whether a pipeline can run in parallel at all. It calls `ScheduleParallel`, which asks `TryGetMaxThreads` for a thread count. That helper first checks whether every operator supports parallel execution, then caps the candidate count by the active worker threads from `TaskScheduler::NumberOfThreads()`, by `MaxThreads()` reported by each operator's state, and by the sink's `MaxThreads()`. When any check fails, `ScheduleParallel` returns false and `Schedule` falls back to `ScheduleSequentialTask`.[5]

```cpp
// pipeline.cpp:369-397
void Pipeline::Schedule(shared_ptr<Event> &event) {
	D_ASSERT(ready);
	D_ASSERT(sink);
	if (IsExternalInput()) {
		ScheduleExternalInputEvent(event);
		return;
	}
	Reset();
	if (!ScheduleParallel(event)) {
		// could not parallelize this pipeline: push a sequential task instead
		ScheduleSequentialTask(event);
	}
}

bool Pipeline::LaunchScanTasks(shared_ptr<Event> &event, idx_t max_threads) {
	// split the scan up into parts and schedule the parts
	if (max_threads <= 1) {
		// too small to parallelize
		return false;
	}

	// launch a task for every thread
	vector<shared_ptr<Task>> tasks;
	for (idx_t i = 0; i < max_threads; i++) {
		tasks.push_back(make_uniq<PipelineTask>(*this, event));
	}
	event->SetTasks(std::move(tasks));
	return true;
}
```

When `max_threads` is one or less, `LaunchScanTasks` returns false and the pipeline falls back to a single sequential task. Otherwise DuckDB creates one `PipelineTask` per allowed thread and hands them to the event. `TaskScheduler::ProcessTask` then runs a dequeued task and reschedules it immediately when it returns `TASK_NOT_FINISHED` or deschedules it when it returns `TASK_BLOCKED`.[8]

![Left: max_threads <= 1 falls back to a sequential task; right: eight threads launch eight PipelineTasks through TaskScheduler queues](/images/duckdb-under-the-hood-part-4/F4-task-launch.png)

*Figure 4: The parallel and sequential branches of `Pipeline::Schedule`, followed by the task scheduler loop.*

There is also an ordering dimension. `Pipeline::GetExecutionOrder` returns `ORDERED` when the pipeline has no sink and `PARTITIONED` when the sink requires partition awareness. Otherwise it calls `IsOrderDependent`, which inspects the source order, operator order, `PreserveInsertionOrderSetting` and `sink->SinkOrderDependent()` before choosing `ORDERED` or `UNORDERED`.[5] That decision affects semantics, not just speed.

## 5. Measured: scaling from 1 to 8 threads

To see what these mechanics buy in practice, I ran three queries against the same 2,457,600-row `orders` database from Part 2. Each setting ran seven times through `EXPLAIN ANALYZE` and I took the median total time. The environment was DuckDB v2.0.1 on an Apple M3 with `memory_limit='4GB'`; the full script and raw output are in `experiment/`.

| Query | 1 thread | 2 threads | 4 threads | 8 threads | 1 to 8 speedup |
|---|---:|---:|---:|---:|---:|
| `sum(amount)` | 2.7 ms | 2.1 ms | 1.8 ms | 1.8 ms | 1.5x |
| `sum(sin(amount) + cos(amount))` | 23.6 ms | 12.5 ms | 7.1 ms | 6.2 ms | 3.8x |
| `orders` JOIN 100K `customers`, grouped by city | 22.6 ms | 11.8 ms | 7.9 ms | 7.7 ms | 2.9x |

The two compute-heavy queries follow the same pattern. Doubling threads from 1 to 2 nearly halves the time, which is the regime where 20 row groups easily feed two workers. Going from 4 to 8 threads buys much less: 7.1 ms to 6.2 ms for the compute query and 7.9 ms to 7.7 ms for the join. All three queries read the same 262.1 kB, so the flat `sum(amount)` curve comes from its very light per-row work where fixed startup dominates once two threads are active. Those causes are query-specific: coarse row groups and startup limit the compute query, the build barrier limits the join and startup dominates `sum(amount)`. The atomic counter scales the handout, not the entire query.

![Left: compute query times from 23.6 ms at 1 thread to 6.2 ms at 8; right: hash join times from 22.6 ms to 7.7 ms](/images/duckdb-under-the-hood-part-4/F5-measured-scaling.png)

*Figure 5: Medians of 7 `EXPLAIN ANALYZE` runs per setting, DuckDB v2.0.1, Apple M3, 4 GB memory limit. Both queries plateau between 4 and 8 threads.*

I also checked `preserve_insertion_order` on a sorted `order_id` query with `LIMIT 100` at 8 threads. The true and false runs both had a 1.6 ms median, inside run-to-run noise. The setting changes which execution order the scheduler may choose, but this local timing does not prove which internal path ran and this query had too little work for the semantics choice to change runtime.[5]

![Left: ORDERED and UNORDERED semantics with the 1.6 ms / 1.6 ms check; right: query-specific causes of the 4-to-8-thread plateau](/images/duckdb-under-the-hood-part-4/F6-order-and-boundaries.png)

*Figure 6: Ordering semantics on the left, and the query-specific reasons extra threads stop buying time on this dataset on the right.*

## 6. Boundaries and common misunderstandings

- **The atomic counter is one mechanism, not the whole scheduler.** `NextParallelScanAtomic` divides scan work inside a pipeline. Events, dependencies and task queues decide which pipelines run and when.[3][8]
- **More threads do not mean linear speedup.** Our 1 to 8 thread run reached 3.8x on compute and 2.9x on the join. Treat those numbers as one local observation, not a universal scaling law.
- **The claim mode can differ.** `RowGroupCollection::NextParallelScan` chooses `NextParallelScanAtomic` or `NextParallelScanLocked` based on `state.claim_mode`. The atomic path shown here is the default parallel scan path, not the only code path in the file.[7]
- **Order requirements are semantic.** `Pipeline::GetExecutionOrder` distinguishes `ORDERED`, `UNORDERED` and `PARTITIONED`, with `IsOrderDependent` consulting `PreserveInsertionOrderSetting` and `sink->SinkOrderDependent()`, because some consumers need stable row positions while others can accept an arbitrary order.[5]
- **Amazon Athena shares the analytical problem, not necessarily this implementation.** Athena engine version 3 is based on Trino. Athena also offers a DuckDB engine in preview.[9][10] Do not assume that these C++ class names or these local scaling numbers transfer verbatim to Athena.

## 7. Next: when one machine is not enough

Pipelines and atomic morsels explain how DuckDB fills the cores of one process. Part 5 follows the same `orders` table into the next boundary: what happens when memory runs out, how the engine spills intermediate state to disk and how zero-copy exchange with Arrow reduces the cost of handing results to another process.

---

## References and evidence policy

Documentation and pinned source links were checked on **December 29, 2026**. Pinned commit links make source references reproducible; local experiment numbers come from `experiment/run_experiment.py` and describe that environment only. The local CLI reported DuckDB v2.0.1 (build `8d78114e90`), which is a release build of v2.0.1 and not the pinned source revision used for the code excerpts.

1. [Pinned revision: `DEFAULT_ROW_GROUP_SIZE` in `storage_info.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/storage/storage_info.hpp#L23)
2. [Pinned revision: `DEFAULT_STANDARD_VECTOR_SIZE` in `vector_size.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_size.hpp#L15-L25)
3. [Pinned revision: `MetaPipeline` join-build dependency rules in `meta_pipeline.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/parallel/meta_pipeline.hpp#L13-L45)
4. [Pinned revision: `TaskScheduler::SetThreads` in `task_scheduler.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/parallel/task_scheduler.cpp#L421-L435)
5. [Pinned revision: `TryGetMaxThreads`, `GetExecutionOrder`, `IsOrderDependent`, `Schedule` and `LaunchScanTasks` in `pipeline.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/parallel/pipeline.cpp#L185-L397)
6. [Pinned revision: `PhysicalHashJoin` build state in `physical_hash_join.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/operator/join/physical_hash_join.cpp#L345-L445)
7. [Pinned revision: `InitializeParallelScan` and `NextParallelScanAtomic` in `row_group_collection.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/table/row_group_collection.cpp#L355-L433)
8. [Pinned revision: `TaskScheduler::ProcessTask` in `task_scheduler.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/parallel/task_scheduler.cpp#L156-L185)
9. [Amazon Athena: serverless interactive analytics service for Amazon S3](https://aws.amazon.com/athena/)
10. [Amazon Athena pricing: DuckDB engine preview and Athena engine version 3](https://aws.amazon.com/athena/pricing/)
11. [Pinned revision: `CreatePipelineScheduleEvent` and `Executor::ScheduleEventsInternal` in `executor.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/parallel/executor.cpp#L77-L143)

---
title: "DuckDB Under the Hood, Part 5: Memory Limits, Spill and the Cost of Sharing Data"
date: 2027-01-01
draft: false
description: "A source-level look at DuckDB buffer eviction, spill to disk under memory limits and the real boundary of Arrow zero-copy results."
tags: ["ai", "agents", "duckdb", "database", "olap", "memory", "architecture"]
images: ["/images/duckdb-under-the-hood-part-5/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-5/cover.png"
  alt: "DuckDB Under the Hood Part 5 cover showing memory limits, spill and zero-copy results"
---

> Verified against pinned commit `5b661ff8e667588a116d806a71af2db925c53e12` and a local DuckDB v2.0.1 build (`8d78114e90`). Source excerpts are verbatim; the timings and spill bytes describe one machine only.

Part 4 filled all eight cores by handing out row groups through one atomic counter. That story assumes the working set fits in memory and the result stays inside the process. This article crosses both boundaries. What does the buffer manager do when an operator asks for more memory than the budget allows, what lands in `temp_directory` and what does zero-copy really mean when a result leaves DuckDB through the Arrow C Data Interface?

The findings are these.

- `StandardBufferManager::RegisterMemory` calls `EvictBlocksOrThrow` before allocating, so memory pressure is handled by evicting blocks or throwing `OutOfMemoryException`, not by silently growing without bound.[1]
- On 2,457,600 rows, cutting `memory_limit` from 1 GB to 24 MB pushed a median of 43.41 MiB of extra bytes to disk for `ORDER BY` and 66.31 MiB for a high-cardinality `GROUP BY`, slowing the sort operator from 53.5 ms to 169.1 ms across seven local runs.
- Arrow zero-copy applies at the result handoff through `ArrowConverter::ToArrowArray`, not to decompression, filtering or aggregation that happened earlier in the query.[3]

## When not to

Skip this article if you only run small queries in a local notebook and never set `memory_limit` or exchange Arrow arrays. If you run DuckDB inside a memory-constrained container, a Lambda function or an agent that serves many concurrent queries, the eviction path below is the one that decides whether your process degrades gracefully or dies.

## 1. The embedded boundary

A client-server database has two address spaces. The application builds rows in its own heap, serializes them into a wire format, copies the bytes through a socket, and the server deserializes them before planning and execution. The result travels back along the same path. Even when both processes sit on the same machine, the serialization step and the IPC copy remain.

`import duckdb` removes that boundary. The engine becomes a library inside the host process, and a SQL statement is a function call into `ClientContext`. The `DataChunk` objects from Part 3 never cross a socket. The host and the engine share one heap, one address space and one failure domain.

![Left: application serialization, socket and server deserialization; right: in-process SQL call over shared DataChunks](/images/duckdb-under-the-hood-part-5/F1-client-server-vs-in-process.png)

*Figure 1: Client-server pays for a round trip even on localhost. Embedded mode removes the wire while sharing memory with the host.*

That last point is the trade that motivates this article. Sharing the heap removes copies, but it also means an unbounded intermediate structure inside DuckDB competes directly with the host application for the same memory.

## 2. One buffer manager, two outcomes

DuckDB routes temporary memory through `StandardBufferManager`. Before a new buffer is created, `RegisterMemory` computes the aligned allocation size and asks `EvictBlocksOrThrow` for a reservation. The pool evicts existing blocks until the requested delta fits; if it cannot, the query throws `OutOfMemoryException` with a human-readable usage string and `InMemoryWarning`.[1]

```cpp
// standard_buffer_manager.cpp:138-150
TempBufferPoolReservation StandardBufferManager::EvictBlocksOrThrow(Context &context, MemoryTag tag, idx_t memory_delta,
                                                                    unique_ptr<FileBuffer> *buffer,
                                                                    const char *error_prefix) {
	auto r = buffer_pool.EvictBlocks(context, tag, memory_delta, buffer_pool.maximum_memory, buffer);
	if (!r.success) {
		string extra_text = StringUtil::Format(" (%s/%s used)", StringUtil::BytesToHumanReadableString(GetUsedMemory()),
		                                       StringUtil::BytesToHumanReadableString(GetMaxMemory()));
		extra_text += InMemoryWarning();
		throw OutOfMemoryException("%s of size %s%s", error_prefix,
		                           StringUtil::BytesToHumanReadableString(memory_delta), extra_text);
	}
	return std::move(r.reservation);
}
```

The next excerpt shows what happens once the reservation succeeds. `ConstructManagedBuffer` may reuse the evicted `reusable_buffer`, and the new `BlockHandle` is registered with `temp_block_manager`. The flag `DestroyBufferUpon::EVICTION` versus `DestroyBufferUpon::BLOCK` decides whether eviction discards the buffer or writes it out for later reuse.[1]

```cpp
// standard_buffer_manager.cpp:182-197
shared_ptr<BlockHandle> StandardBufferManager::RegisterMemory(MemoryTag tag, idx_t block_size, idx_t block_header_size,
                                                              bool can_destroy, Context &context) {
	auto alloc_size = GetAllocSize(block_size + block_header_size);

	// Evict blocks until there is enough memory to store the buffer.
	unique_ptr<FileBuffer> reusable_buffer;
	auto res = EvictBlocksOrThrow(context, tag, alloc_size, &reusable_buffer, "could not allocate block");

	// Create a new buffer and a block to hold the buffer.
	const auto file_buffer_type =
	    tag == MemoryTag::EXTERNAL_FILE_CACHE ? FileBufferType::EXTERNAL_FILE : FileBufferType::MANAGED_BUFFER;
	auto buffer = ConstructManagedBuffer(block_size, block_header_size, std::move(reusable_buffer), file_buffer_type);
	const auto destroy_buffer_upon = can_destroy ? DestroyBufferUpon::EVICTION : DestroyBufferUpon::BLOCK;
	return make_shared_ptr<BlockHandle>(*temp_block_manager, ++temporary_id, tag, std::move(buffer),
	                                    destroy_buffer_upon, alloc_size, std::move(res));
}
```

`memory_limit` bounds the pool that this manager serves. `temp_directory` names where evicted blocks go, and `max_temp_directory_size` bounds that directory.[2] The important distinction is that eviction is a normal allocation step, not an error path: a smaller budget causes more blocks to move between RAM and disk before the engine ever considers throwing.[1]

Eviction is a buffer-pool decision at block granularity; spill is what an operator does when its own intermediate state no longer fits in memory. They are connected but not identical. An operator can request a block, trigger eviction, and then decide to write a sorted run or an exported state to `temp_directory`.

![Left: EvictBlocksOrThrow grants a reservation and pins a managed buffer; right: limit reached, evict to temp_directory or throw](/images/duckdb-under-the-hood-part-5/F2-buffer-manager-eviction.png)

*Figure 2: The same RegisterMemory call takes two outcomes depending on available headroom in the buffer pool.*

## 3. Two ways an operator spills

`PhysicalOrder` is a thin wrapper around a sort state. Its `Sink` method forwards every `DataChunk` to the underlying sort state and `Finalize` forwards the finalize call. Sorting therefore inherits the buffer manager's eviction behavior: when the in-memory run no longer fits, sorted runs are written to the temporary directory and merged back during `GetData`.[4]

```cpp
// physical_order.cpp:45-53
SinkResultType PhysicalOrder::Sink(ExecutionContext &context, DataChunk &chunk, OperatorSinkInput &input) const {
	auto &gstate = input.global_state.Cast<OrderGlobalSinkState>();
	auto &lstate = input.local_state.Cast<OrderLocalSinkState>();
	if (!lstate.state) {
		lstate.state = gstate.sort.GetLocalSinkState(context);
	}
	OperatorSinkInput sort_input {*gstate.state, *lstate.state, input.interrupt_state};
	return gstate.sort.Sink(context, chunk, sort_input);
}
```

Aggregation has a second, more selective path. `AggregateStateSpilling::TryCreateSpillPlan` inspects the aggregate state layout and returns `nullptr` if any function owns resources beyond the arena (`HasStateDestructorCallback`) or if no field can reference arena memory. Only arena-backed states get an export plan; simple counts and sums have pointer-free states whose rows spill on their own.[5]

```cpp
// aggregate_state_spilling.cpp:42-84
unique_ptr<AggregateStateSpillPlan> AggregateStateSpilling::TryCreateSpillPlan(const TupleDataLayout &layout) {
	auto &aggregates = layout.GetAggregates();
	if (aggregates.empty()) {
		return nullptr;
	}
	auto plan = make_uniq<AggregateStateSpillPlan>();
	plan->serializers.reserve(aggregates.size());
	for (auto &aggr : aggregates) {
		if (aggr.function.HasStateDestructorCallback()) {
			// the state owns resources beyond the arena
			return nullptr;
		}
		if (aggr.function.HasGetStateTypeCallback()) {
			plan->serializers.emplace_back(aggr.function.GetStateType(aggr.GetFunctionData()), aggr.function,
			                               aggr.GetFunctionData());
			continue;
		}
		// the states combine_aggr accumulates have the layout of the aggregate that exported them
		auto combined = ExportAggregateFunction::TryGetCombinedStateSerializer(aggr.function, aggr.GetFunctionData());
		if (!combined) {
			// the aggregate cannot describe its state, and it is not a combine_aggr over states that can
			return nullptr;
		}
		plan->serializers.push_back(std::move(*combined));
	}
	// only layouts whose states can reference the arena benefit from spilling
	bool arena_backed = false;
	for (auto &serializer : plan->serializers) {
		auto &state_layout = serializer.layout;
		if (state_layout.spill_opaque_arena_memory || FieldHasArenaReferences(state_layout.type, state_layout.field)) {
			arena_backed = true;
			break;
		}
	}
	if (!arena_backed) {
		return nullptr;
	}
	plan->exported_types = layout.GetTypes();
	for (auto &serializer : plan->serializers) {
		plan->exported_types.push_back(serializer.layout.type);
	}
	return plan;
}
```

A pointer-free state such as `count(*)` or `sum(amount)` never enters `TryCreateSpillPlan`. Its rows still spill as ordinary tuples when the operator runs out of memory.[5]

Both paths favor a smooth slowdown over a hard crash. Neither makes spill free: once intermediate rows leave RAM, the query pays extra write and read operations, and an exhausted `max_temp_directory_size` still ends in an error.

![Left: ORDER_BY writes sorted runs and merges them back; right: GROUP BY exports arena-backed aggregate states](/images/duckdb-under-the-hood-part-5/F3-two-spill-paths.png)

*Figure 3: Sort spills runs; aggregation can export serialized state when the layout is arena-backed.*

## 4. Measured: what a smaller budget costs

I used the same 2,457,600-row `orders` database from Parts 2 through 4 and ran two queries under four `memory_limit` settings, one thread, `temp_directory` pointed at a local folder. The sort query ordered `orders` by `amount DESC, order_id` while projecting `order_id`, `amount` and `city`; the aggregate query grouped `orders` by `order_id` with `count` and `sum(amount)`. Both fed a CSV sink at '/dev/null' so the optimizer kept the full sort and aggregation. Each setting ran seven times and I took the median. The full script and raw profiling JSON are in `experiment/`.

| Query (`memory_limit`) | Extra bytes written vs 1 GB | Operator time | Time vs 1 GB |
|---|---:|---:|---:|
| `ORDER BY amount DESC, order_id` · 1 GB | 0.00 MiB | 53.5 ms | 1.00x |
| `ORDER BY amount DESC, order_id` · 48 MB | 19.59 MiB | 133.5 ms | 2.49x |
| `ORDER BY amount DESC, order_id` · 32 MB | 27.94 MiB | 143.5 ms | 2.68x |
| `ORDER BY amount DESC, order_id` · 24 MB | 43.41 MiB | 169.1 ms | 3.16x |
| `GROUP BY order_id` · 1 GB | 0.00 MiB | 97.3 ms | 1.00x |
| `GROUP BY order_id` · 48 MB | 52.25 MiB | 165.4 ms | 1.70x |
| `GROUP BY order_id` · 32 MB | 62.59 MiB | 183.1 ms | 1.88x |
| `GROUP BY order_id` · 24 MB | 66.31 MiB | 170.2 ms | 1.75x |

A caveat on the measurement: `io.total_bytes_written` from the profiling JSON includes the CSV result stream written to `/dev/null`. To isolate spill I subtracted the identical query's 1 GB result, where no spill occurred. The reported values are therefore a delta over baseline, not a direct temp-file byte counter.

![Left: 1 GB sort with 0.00 MiB spill and 53.5 ms; right: 24 MB sort with 43.41 MiB spill and 169.1 ms](/images/duckdb-under-the-hood-part-5/F4-measured-sort-spill.png)

*Figure 4: Sort spill bytes and operator time across four memory budgets. Medians of 7 runs, Apple M3, 1 thread.*

The sort numbers move cleanly: a smaller budget sends more bytes to disk and takes longer, reaching 3.16x at 24 MB. The aggregate writes even more, because 2,457,600 distinct `order_id` keys build a larger hash table than the sort's projected columns. Its timing is not strictly monotonic, with 32 MB at 183.1 ms and 24 MB at 170.2 ms. Run sizes and merge schedules vary with the budget, so the honest reading is that spill cost is real and noisy at this scale, not that every smaller setting is always slower.

![Left: 1 GB aggregate with 0.00 MiB spill and 97.3 ms; right: 24 MB aggregate with 66.31 MiB spill and 170.2 ms](/images/duckdb-under-the-hood-part-5/F5-measured-aggregate-spill.png)

*Figure 5: High-cardinality aggregation writes more than sorting, while its runtime does not decrease monotonically with budget.*

## 5. What the three mechanisms changed

| Boundary | What is saved | What it costs | Where the code sits |
|---|---|---|---|
| Embedded execution | Wire serialization and IPC copies | Shared heap and failure domain with the host | `ClientContext` / `DataChunk` |
| Bounded memory with spill | Predictable memory ceiling, query completes | Extra disk writes and merge reads | `StandardBufferManager`, `PhysicalOrder`, `AggregateStateSpilling` |
| Arrow result handoff | Shared buffers across the C Data Interface | Export work for strings and nested types | `ArrowConverter::ToArrowArray` |

All three move a copy or a limit rather than deleting it. That is the recurring theme of this series: Part 2 avoided reading bytes with zonemaps, Part 3 kept vectors in cache, Part 4 scaled the handout across cores and Part 5 bounds the memory those optimizations consume.

## 6. Zero-copy has a boundary too

DuckDB's C API can hand a result to another runtime through the Arrow C Data Interface. `ArrowConverter::ToArrowArray` builds an `ArrowAppender` over an incoming `DataChunk`, appends the chunk and assigns the finalized array to the caller's `ArrowArray` struct.[3]

```cpp
// arrow_converter.cpp:19-25
void ArrowConverter::ToArrowArray(
    DataChunk &input, ArrowArray *out_array, ClientProperties options,
    const unordered_map<idx_t, const shared_ptr<ArrowTypeExtensionData>> &extension_type_cast) {
	ArrowAppender appender(input.GetTypes(), input.size(), std::move(options), extension_type_cast);
	appender.Append(input, 0, input.size(), input.size());
	*out_array = appender.Finalize();
}
```

For the schema side, `ToArrowSchema` transfers ownership of its internal holder through `out_schema->private_data` and installs `ReleaseDuckDBArrowSchema` as the release callback. The consumer reads the buffers and calls release when done; DuckDB does not keep a hidden copy of the schema state.[6]

```cpp
// arrow_converter.cpp:441-476
void ArrowConverter::ToArrowSchema(ArrowSchema *out_schema, const vector<LogicalType> &types,
                                   const vector<string> &names, ClientProperties &options) {
	D_ASSERT(out_schema);
	D_ASSERT(types.size() == names.size());
	const idx_t column_count = types.size();
	// Allocate as unique_ptr first to clean-up properly on error
	auto root_holder = make_uniq<DuckDBArrowSchemaHolder>();

	// Allocate the children
	root_holder->children.resize(column_count);
	root_holder->children_ptrs.resize(column_count, nullptr);
	for (size_t i = 0; i < column_count; ++i) {
		root_holder->children_ptrs[i] = &root_holder->children[i];
	}
	out_schema->children = root_holder->children_ptrs.data();
	out_schema->n_children = NumericCast<int64_t>(column_count);

	// Store the schema
	out_schema->format = "+s"; // struct apparently
	out_schema->flags = 0;
	out_schema->metadata = nullptr;
	out_schema->name = "duckdb_query_result";
	out_schema->dictionary = nullptr;

	// Configure all child schemas
	for (idx_t col_idx = 0; col_idx < column_count; col_idx++) {
		root_holder->owned_column_names.push_back(AddName(names[col_idx]));
		auto &child = root_holder->children[col_idx];
		InitializeChild(child, *root_holder, names[col_idx]);
		SetArrowFormat(*root_holder, child, types[col_idx], options, *options.client_context);
	}

	// Release ownership to caller
	out_schema->private_data = root_holder.release();
	out_schema->release = ReleaseDuckDBArrowSchema;
}
```

Zero-copy describes this handoff, not the whole query. Earlier operators still decompress column segments into `DataChunk` vectors, apply `SelectionVector` slices for filters and allocate new buffers for joins and aggregates. Variable-length strings and nested types may need contiguous materialization before an Arrow array can point at them. The saving is real, and it is local to the boundary where results leave the engine.[3]

![Left: DataChunk vectors to ArrowArray buffers with a release callback; right: where decompression, filters and materialization still copy](/images/duckdb-under-the-hood-part-5/F6-zero-copy-boundary.png)

*Figure 6: Arrow shares buffers at the result boundary; earlier stages still allocate and copy.*

## 7. What surprised me, what this does not cover and how I measured

**What surprised me**

- At the median of seven runs, the spill delta over the 1 GB baseline grew as the budget shrank, while aggregate wall time was not monotonic. Extra bytes written is the more reliable signal of memory pressure than a single timing.
- `TryCreateSpillPlan` refuses to serialize aggregate states that own resources outside the arena. Spill support is an explicit property of each aggregate function, not a blanket capability of the execution engine.

**What this does not cover**

- I did not measure `max_temp_directory_size` exhaustion, encryption of temporary files, or the behavior of `external_file_cache_spill`.
- The Arrow section is source analysis of the C Data Interface boundary; I did not benchmark end-to-end Arrow export throughput against a client-server driver.
- These numbers come from one machine and one dataset. They show the direction of the effect, not a universal cost formula.
- Amazon Athena shares the analytical problem, not necessarily this implementation. Athena engine version 3 is based on Trino and Athena also offers a DuckDB engine in preview.[7][8] Do not assume that these C++ class names or these local spill numbers transfer verbatim to Athena.

**How I measured**

`experiment/run_experiment.py` calls the DuckDB v2.0.1 CLI (`8d78114e90`) on an Apple M3 with `threads=1`, `temp_directory` set to a local folder, and `enable_profiling='json'`. Each of the eight query and budget combinations ran seven times and `results.json` records the seven samples and medians of `io.total_bytes_written` and operator `timing` from the JSON profile. Spill bytes are the difference from the 1 GB baseline of the same query, because the CSV output to `/dev/null` is included in `total_bytes_written`. The pinned source links in the references point to commit `5b661ff8`, which differs from the local release build.

## 8. Next: how the optimizer picks join order

Memory pressure is one limit on a query; plan shape is another. Part 6 moves into the optimizer to see how cardinality estimates, build/probe side selection and perfect hash joins decide which tables meet first and why a wrong estimate can turn a cheap join into a spilled one.

---

## References and evidence policy

Documentation and pinned source links were checked on **January 1, 2027**. Pinned commit links make source references reproducible; local experiment numbers come from `experiment/run_experiment.py` and describe that environment only. The local CLI reported DuckDB v2.0.1 (build `8d78114e90`), which is a release build of v2.0.1 and not the pinned source revision used for the code excerpts.

1. [Pinned revision: `EvictBlocksOrThrow` and `RegisterMemory` in `standard_buffer_manager.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/standard_buffer_manager.cpp#L138-L197)
2. [Pinned revision: `SetTemporaryDirectory` and `maximum_swap_space` in `standard_buffer_manager.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/standard_buffer_manager.cpp#L73-L94)
3. [Pinned revision: `ToArrowArray` in `arrow_converter.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/common/arrow/arrow_converter.cpp#L19-L25)
4. [Pinned revision: `PhysicalOrder::Sink`, `Combine` and `Finalize` in `physical_order.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/operator/order/physical_order.cpp#L45-L70)
5. [Pinned revision: `AggregateStateSpilling::TryCreateSpillPlan` in `aggregate_state_spilling.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/aggregate/aggregate_state_spilling.cpp#L42-L84)
6. [Pinned revision: `ToArrowSchema` ownership transfer in `arrow_converter.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/common/arrow/arrow_converter.cpp#L441-L476)
7. [Amazon Athena: serverless interactive analytics service for Amazon S3](https://aws.amazon.com/athena/)
8. [Amazon Athena pricing: DuckDB engine preview and Athena engine version 3](https://aws.amazon.com/athena/pricing/)

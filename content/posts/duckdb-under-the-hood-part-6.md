---
title: "DuckDB Under the Hood, Part 6: How the Optimizer Picks Join Order and Build Sides"
date: 2027-01-02
draft: false
description: "A source-level look at DuckDB join order enumeration, cardinality estimates, build side selection and the perfect hash join fast path."
tags: ["ai", "agents", "duckdb", "database", "olap", "optimizer", "architecture"]
images: ["/images/duckdb-under-the-hood-part-6/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-6/cover.png"
  alt: "DuckDB Under the Hood Part 6 cover showing join order, build sides and perfect hash joins"
---

> Verified against pinned commit `5b661ff8e667588a116d806a71af2db925c53e12` and a local DuckDB v2.0.1 build (`8d78114e90`). Source excerpts are verbatim; the timings and estimates describe one machine only.

Parts 2 through 5 followed one five-line query downward through storage, vectors, morsels and memory limits. Every one of those stages executes a plan that was already chosen. This article goes one step earlier. Before a single column segment is decompressed, the optimizer turns the SQL join into a query graph, enumerates candidate orders, picks which child is hashed and decides whether a direct-address lookup is legal.

The findings are these.

- `JoinOrderOptimizer::Optimize` builds a query graph over inner join regions and scores candidate trees with `CostModel::ComputeCost`, which sums estimated rows of subplans and outputs.[1][3][11]
- `BuildProbeSideOptimizer` chooses the hash build side from estimated bytes, including tuple width and hash entry overhead.[4] When a predicate is hard to estimate, that choice can be based on a number far from reality.
- Direct-address lookup is an internal `HASH_JOIN` strategy gated by a bounded integer key domain. Local v2.0.1 shows no separate `EXPLAIN` operator for it, and `perfect_ht_threshold` controls perfect hash aggregation rather than the join backend.[5][6][7][12][13]

## When not to

Skip this article if your workloads are single-table scans or simple two-table joins with an obvious dimension table. Read it when a multi-table `EXPLAIN` surprises you, when a filtered join builds a much larger hash table than expected, or when you want to know why `ANALYZE` did not change your plan.

## 1. A query graph replaces the written order

SQL states join predicates, not join order. DuckDB's `JoinOrderOptimizer` receives a logical plan and asks `QueryGraphManager` to extract relations and equality edges. When the region is reorderable, it constructs a `CostModel` and a `PlanEnumerator`, initializes one leaf plan per relation, solves the join order by dynamic programming and reconstructs a logical tree from the winning plans.[1]

```cpp
// src/optimizer/join_order/join_order_optimizer.cpp:53-78
	if (reorderable || (relation_manager.NumRelations() > 1 && relation_manager.HasCompleteStats())) {
		// A retained join order still has an estimable region when all inputs were captured.
		CardinalityEstimator cardinality_estimator(*graph);
		if (reorderable) {
			auto cost_model = CostModel(cardinality_estimator);
			bool inner_region = true;
			for (auto &join : graph->GetJoinOperators()) {
				inner_region &=
				    join->type == JoinOrderOperatorType::INNER || join->type == JoinOrderOperatorType::CROSS_PRODUCT;
			}
			if (inner_region) {
				cost_model.InitializeRecursiveMemory(context, relation_manager);
			}

			// Initialize a plan enumerator.
			auto plan_enumerator = PlanEnumerator(*graph, cost_model, graph->GetQueryGraphEdges());

			// Initialize the leaf/single node plans
			plan_enumerator.InitLeafPlans();
			if (plan_enumerator.SolveJoinOrder()) {
				// now reconstruct a logical plan from the query graph plan
				graph->plans = plan_enumerator.GetPlans();
				auto reconstructed = graph->Reconstruct(std::move(plan), cardinality_estimator);
				new_logical_plan = std::move(reconstructed.op);
				output_stats = std::move(reconstructed.stats);
			}
```

The DP enumerator does not blindly enumerate every subset of `n` relations. It expands connected subsets along the query graph's neighbor sets, so a predicate between two relations creates the edge that allows them to meet early.[2] `JoinOrderOptimizer::Optimize` keeps the original tree when enumeration cannot complete, which makes reordering a bounded optimization rather than a correctness requirement.[1]

![Left: written SQL join order is fixed; right: query graph and DP enumeration choose a tree](/images/duckdb-under-the-hood-part-6/F1-query-graph-reorder.png)

*Figure 1: Inner join regions become a query graph; dynamic programming reconstructs the cheapest estimated tree.*

## 2. Cost is estimated rows, not measured time

Before any query runs, `CardinalityEstimation::EstimateCardinality` computes a `CardinalityValue` for each relation subset and caches it. For a leaf set it multiplies base rows by selectivity, the fraction of rows a filter is expected to keep; for a multi-relation set it combines subsets across a join boundary using `GetJoinSelectivity`.[3]

```cpp
// src/optimizer/join_order/cardinality_estimation.cpp:991-1008
CardinalityValue CardinalityEstimation::EstimateCardinality(JoinRelationSet &set) {
	D_ASSERT(!leaves.empty() && !set.Empty());
	auto entry = cardinalities.find(set);
	if (entry != cardinalities.end()) {
		return entry->second.cardinality;
	}
	optional_ptr<JoinRelationSet> region;
	auto boundary = FindBoundary(set, region);
	CardinalityValue result;
	CardinalityValue retention(1);
	optional_idx maximum;
	if (!boundary) {
		auto selectivity = GetInnerSelectivity(set);
		result = GetNumerator(set) * selectivity;
		if (set.count == 1) {
			retention = leaves.at(set.relations[0].index).row_retention * MinValue(CardinalityValue(1), selectivity);
		}
		maximum = optional_idx(1);
```

`CostModel::ComputeCost` then scores each candidate join by adding the two child costs, an input term for `LEFT` joins and the estimated output rows of the join.[11]

```cpp
// src/optimizer/join_order/cost_model.cpp:18-32
double CostModel::ComputeCost(const DPJoinNode &left, const DPJoinNode &right,
                              optional_ptr<JoinOrderOperator> join_operator, JoinRelationSet &output) {
	auto input_cost = join_operator && join_operator->type == JoinOrderOperatorType::LEFT
	                      ? cardinality_estimator.EstimateCardinalityForCost(right.set).GetDouble()
	                      : 0;
	// Keep fractional INNER estimates distinct when comparing join orders.
	auto output_rows = !join_operator || join_operator->type == JoinOrderOperatorType::INNER
	                       ? cardinality_estimator.EstimateCardinality(output).GetDouble()
	                       : cardinality_estimator.EstimateCardinalityForCost(output).GetDouble();
	return left.cost + right.cost + input_cost + output_rows;
}

double CostModel::ComputeCostLowerBound(const DPJoinNode &left, const DPJoinNode &right, double output_rows) {
	return left.cost + right.cost + output_rows;
}
```

That formula is why statistics matter so much. On a three-table join of `orders`, `customers` and `regions`, the chosen plan joins `customers` with `regions` first, estimating 3,030 rows and emitting 3,334. It then probes that result with a date-filtered scan of `orders`; the upper `HASH_JOIN` feeding the aggregate estimates 14,858 rows and actually emits 4,789. Disabling the optimizer with `SET disabled_optimizers='join_order'` flips the plan to `orders` against `customers` first, where both join nodes estimate 2,457,600 rows and emit 4,789. The reordered plan cuts the estimated cardinality of the join feeding the aggregate by more than 165x before execution, although on this small-result query its median total operator time was 0.6937 ms versus 0.6214 ms with the optimizer disabled. Those two sample sets overlap, so this is not a demonstrated speedup.

![Left: cardinality cache and selectivity; right: child costs plus estimated output rows](/images/duckdb-under-the-hood-part-6/F2-estimated-vs-actual-rows.png)

*Figure 2: The DP cost is a sum of estimates. Wrong estimates produce a confidently wrong score.*

Running `ANALYZE` on these tables did not change the `EXPLAIN` estimates. DuckDB already maintains row-group and column statistics on the stored data, so explicit `ANALYZE` is not a magic switch for every plan. The hard cases come from predicates whose selectivity statistics cannot express, not from stale table metadata.

## 3. Which side becomes the hash build side

`PhysicalHashJoin` stores the probe side as `children[0]` and the build side as `children[1]`. The build side is the right child unless `BuildProbeSideOptimizer::TryFlipJoinChildren` swaps them. `GetBuildSize` estimates hash table footprint from the tuple layout width, a penalty for variable-length and nested columns, a per-column penalty and roughly three hash entry pointers per row.[4]

```cpp
// src/optimizer/build_probe_side_optimizer.cpp:248-279
double BuildProbeSideOptimizer::GetBuildSize(vector<LogicalType> types, const idx_t cardinality) {
	// Row width in the hash table
	types.push_back(LogicalType::HASH);
	auto tuple_layout = TupleDataLayout();
	tuple_layout.Initialize(types, TupleDataValidityType::CAN_HAVE_NULL_VALUES);
	auto row_width = tuple_layout.GetRowWidth();

	for (const auto &type : types) {
		TypeVisitor::VisitReplace(type, [&](const LogicalType &visited_type) {
			// Penalty for variable-size types (we don't have statistics here yet)
			switch (visited_type.InternalType()) {
			case PhysicalType::VARCHAR:
				row_width += 8;
				break;
			case PhysicalType::LIST:
			case PhysicalType::ARRAY:
				row_width += 32;
				break;
			default:
				break;
			}

			// Penalty for number of (recursive) columns
			row_width += COLUMN_COUNT_PENALTY;

			return visited_type;
		});
	}

	// There is also a cost of NextPowerOfTwo(count * 2) * sizeof(ht_entry_t) per tuple in the hash table
	// This is a not a smooth cost function, so instead we do the average, which is ~3 * sizeof(ht_entry_t)
	row_width += 3 * sizeof(ht_entry_t);

```

The swap decision multiplies either side by dynamic-filter bonuses and a penalty for putting a deep join tree on the probe side, then flips when the right side costs more to build.[4] A dynamic filter is a runtime predicate built from the build side's keys and pushed into the probe scan so it can skip rows or row groups. Estimated bytes, not just row counts, decide which relation is materialized into the hash table.

![Left: tiny dimension builds, large scan probes; right: large build risks a big hash table](/images/duckdb-under-the-hood-part-6/F3-build-side-vs-probe-side.png)

*Figure 3: BuildProbeSideOptimizer estimates bytes on each side and flips the children when building the right side is more expensive.*

## 4. Measured: estimates, plans and timings

I used the 2,457,600-row `orders` table from Parts 2 through 5 on a copy named `join_bench.duckdb`, added `customers` with 10,000 rows, `regions` with 10 rows and `tiny_customers` with 10 rows and ran `EXPLAIN ANALYZE` with JSON profiling enabled. Each query ran seven times and the table reports medians of operator timing from the JSON profile. All timings are from one Apple M3 machine; CLI wall-clock medians range from 24.8 to 32.6 ms with most around 25 to 27 ms and include process startup, so I do not use them to compare operators.[8]

| Case | Predicate or knob | Estimated rows at join | Actual rows | Build side estimated / actual | Hash join median |
|---|---|---:|---:|---:|---:|
| Q2 | `order_date = DATE '2025-01-31'` | 313 | 3,366 | 3,147 / 3,366 | 0.0980 ms |
| Q3 | `(order_date - DATE '2025-01-01') % 30 = 0` | 313 | 29,657 | 3,147 / 29,657 | 1.1917 ms |
| Q4 | `(order_id % 3) = 0` | 1 | 83,334 | 2 / 83,334 | 1.6108 ms |
| Q5 | join `tiny_customers` (10 rows) | 245 | 250 | 10 / 10 | 0.1548 ms |
| Q6 | join `customers` (10,000 rows) | 245,117 | 250,000 | 10,000 / 10,000 | 0.4593 ms |

Two patterns stand out. First, a simple equality predicate gives a usable estimate: Q2 estimates 313 rows and emits 3,366, a 10.8x underestimate. A modulo expression on dates pushes the same estimated 313 rows to 29,657, a 94.8x underestimate and hash join time rises from 0.0980 ms to 1.1917 ms. The extreme case is Q4, where `(order_id % 3) = 0` estimates 2 build rows and actually builds 83,334 while the scan estimate is 2 against 819,200 actual rows, a 409,600x underestimate. These three queries are a family rather than a controlled single-variable experiment, but they show how estimate drift translates into a much larger hash table and longer join time.

![Left: Q2 selective equality, 313 estimated vs 3,366 actual, 0.0980 ms; right: Q3 expression, 313 vs 29,657, 1.1917 ms](/images/duckdb-under-the-hood-part-6/F4-measured-join-plans.png)

*Figure 4: The same estimated cardinality can hide a 94.8x miss. Medians of 7 runs, Apple M3, JSON profile operator timing.*

The second pattern is about build size. Q5 builds a 10-row dimension and Q6 builds a 10,000-row dimension, with hash join medians of 0.1548 ms and 0.4593 ms. Their result sizes also differ, 250 rows versus 250,000 rows, so this pair is not a pure build-side benchmark. In the JSON profile both plans keep `orders` on `children[0]` as the probe side and the dimension on `children[1]` as the build side, with dynamic filter predicates on the probe scan. The actual side flip appears in Q2 through Q4: `customers` sits on `children[0]` as the probe side while the filtered `orders` child becomes `children[1]` as the build side.

## 5. Perfect hash join is an execution strategy, not an EXPLAIN operator

In the pinned source at commit `5b661ff8`, a build side with one integer equality key may skip hash bucketing altogether. `JoinHashTable::FinishInitWithLayout` creates a `PerfectHashJoinTable` candidate only for a single equality key, choosing a `BITMAP` directory when duplicate keys do not need row pointers and `ROWS` otherwise.[5]

```cpp
// src/execution/join_hashtable.cpp:177-192
void JoinHashTable::FinishInitWithLayout(shared_ptr<TupleDataLayout> published_layout,
                                         shared_ptr<const DictSurvivingInfo> dict_info_p) {
	D_ASSERT(!layout_ptr);
	layout_ptr = std::move(published_layout);
	D_ASSERT(!dict_info_p || dict_info_p->columns.size() == build_types.size());
	dict_info = std::move(dict_info_p);
	// A directory entry must identify an entire equality group.
	if (equality_types.size() == 1) {
		const auto track_matches = (join_type == JoinType::RIGHT_SEMI || join_type == JoinType::RIGHT_ANTI) &&
		                           non_equality_predicates.empty() && !residual_predicate;
		const auto type = track_matches || (!insert_duplicate_keys && mark_join_info.correlated_types.empty())
		                      ? PerfectHashJoinTable::Type::BITMAP
		                      : PerfectHashJoinTable::Type::ROWS;
		perfect_hash_candidate = PerfectHashJoinTable::Create(equality_types[0].InternalType(), type,
		                                                      null_values_are_equal[0], track_matches);
	}
```

`TypedPerfectHashJoinTable::CheckRange` then rejects a domain wider than the direct-address budget. Bitmap directories may span up to `MAX_BITMAP_BYTES` of 64 MiB, while pointer directories cap at `MAX_BYTES` of 8 MiB in `perfect_hash_join_table.hpp`.[6][13]

```cpp
// src/execution/perfect_hash_join_table.cpp:372-402
	void CheckRange() {
		const auto max_slots =
		    IsBitmap() ? GetMaxBytes() * 8 / (track_matches ? 2 : 1) : GetMaxBytes() / sizeof(uint64_t);
		if (has_bounds && KeyDistance(max, min) >= static_cast<uhugeint_t>(max_slots - 1)) {
			range_too_large = true;
		}
	}

	bool InRange(T value) const {
		return has_bounds && value >= min && value <= max;
	}

	idx_t GetIndex(T value) const {
		D_ASSERT(InRange(value));
		return KeyDistance(value, min).lower;
	}

	static bool Contains(const array_ptr<const uint64_t> &directory, idx_t slot) {
		return (directory[slot / 64] & (static_cast<uint64_t>(1) << (slot % 64))) != 0;
	}

private:
	idx_t GetMaxBytes() const {
		return IsBitmap() ? MAX_BITMAP_BYTES : MAX_BYTES;
	}

	static constexpr idx_t MAX_BITMAP_BYTES = 64ULL * 1024ULL * 1024ULL;
	static constexpr idx_t PREFETCH_MIN_BYTES = 1024ULL * 1024ULL;
	static constexpr idx_t PREFETCH_MIN_COUNT = 128;
	static constexpr uint32_t MISS_BIT = static_cast<uint32_t>(1) << 31;
	static_assert(MAX_BITMAP_BYTES * 8 < MISS_BIT, "Bitmap slots must leave the high bit available");
```

At finalize time `JoinHashTable::TryInitializePerfectHashTable` asks the candidate to initialize; `AllocatePointerTable` then resets the hash map and sets `capacity` to `perfect_hash_table->EntryCount()`, otherwise it allocates a regular hash map.[7]

A boundary matters for interpreting experiments. The `perfect_ht_threshold` setting accepts integers from 0 to 32 with a default of 12. DuckDB describes it as a byte threshold, while `plan_aggregate.cpp` reads it as a bit budget: in both the pinned commit at 5b661ff8 and local v2.0.1 it is checked only there, where it caps the bits used by perfect hash aggregation.[12] It does not choose the join backend. Local v2.0.1 uses `PerfectHashJoinExecutor` with `MAX_BUILD_SIZE = 1048576`[14] in place of the `PerfectHashJoinTable` inside `JoinHashTable` at the pinned commit. Both revisions expose a `HASH_JOIN` plan node, so v2.0.1 shows `Hash Join` in `EXPLAIN` and `HASH_JOIN` in the JSON profile even when direct lookup runs inside the operator.

I tested this boundary directly. Running the same `orders` join against 10-row `tiny_customers` (Q7 and Q8 in `results.json`) with `perfect_ht_threshold=12` and then `0` returned identical results, including checksum `9935487984954387317`, with hash join medians of 0.1857 ms and 0.2106 ms. The samples overlap. Because the setting governs aggregation and not joins, this pair confirms that the knob has no effect on this join plan; it is not evidence of a backend switch or a direct-lookup speedup.

![Left: regular hash buckets with collision chains; right: direct slot array addressed by key minus min](/images/duckdb-under-the-hood-part-6/F5-perfect-hash-direct-slot.png)

*Figure 5: Direct addressing removes hashing and collisions when the key domain stays inside the range budget. Mechanism shown for pinned commit `5b661ff8`.*

## 6. What the optimizer changed

| Decision | Input it reads | What it chooses | When it fails | Code location |
|---|---|---|---|---|
| Join order | Relation stats and equality edges | Connected DP order minimizing estimated rows | Estimate drift picks a poor tree | `JoinOrderOptimizer`, `DPHypEnumerator`, `CostModel` |
| Build side | Estimated child rows and tuple layout width | Which child becomes `children[1]` | Hard predicates underestimate build rows | `BuildProbeSideOptimizer::TryFlipJoinChildren` |
| Lookup backend (pinned `5b661ff8`) | Single integer key and actual key bounds | Direct bitmap or pointer slots versus hash map | Wide domain fails `CheckRange` | `JoinHashTable`, `PerfectHashJoinTable` |

The first two decisions are bets on statistics. Perfect-hash eligibility is a deterministic check on the build side's actual key bounds and fixed byte ceilings. None of these choices changes the query result; they change how much intermediate data the engine builds, probes and keeps in memory.

![Left: good estimates produce a small build and tight intermediate rows; right: bad estimates or a wide key domain cause big builds or fallback](/images/duckdb-under-the-hood-part-6/F6-optimizer-decision-boundaries.png)

*Figure 6: Join order and build side depend on estimates; direct-address eligibility is a fixed range check.*

## 7. What surprised me, what this does not cover and how I measured

**What surprised me**

- `ANALYZE` did not change a single `EXPLAIN` estimate in the three-table join. DuckDB's automatic row-group statistics were already present, so the usual textbook reflex is not the lever here.
- Turning off `join_order` made the estimated cardinality much worse, 2,457,600 versus 14,858 for the join feeding the aggregate, with the enabled plan's lower join estimating 3,030 against 3,334 actual rows. Yet the median total operator time on this particular small-result query was slightly lower at 0.6214 ms. Better estimates are not the same as a faster plan on every query.
- Lowering `memory_limit` on Q4 did not produce a hash join spill. At 20 MB the query ended with `Out of Memory Error: failed to pin block of size 256.0 KiB`, while 64 MB completed without spilling. A separate self-join probe at 48 MB with `preserve_insertion_order=false` hit the same OOM message. Part 5 measured spill for `ORDER BY` and `GROUP BY`; for these hash joins I observed OOM instead of spill. Part 5's preview suggested a wrong estimate might turn a cheap join into a spilled one, so that is a correction to the earlier framing.

**What this does not cover**

- I did not test external hash join spill on a larger build side that fits a smaller budget, nor multi-way joins beyond three relations.
- The `perfect_ht_threshold` pair on Q7 and Q8 tests an aggregation setting against a join plan. It shows no join effect and does not measure the direct-address path.
- These are local single-machine numbers. Amazon Athena engine version 3 is based on Trino and Athena also offers a DuckDB engine in preview.[9][10] Do not assume these C++ class names or operator timings transfer to Athena.
- The pinned source at commit `5b661ff8` and the local v2.0.1 release build `8d78114e90` are not the same revision, so source excerpts and timings are correlated but not byte-identical builds.

**How I measured**

`experiment/run_experiment.py` copies the 15 MB `orders` database from Part 4 into `experiment/join_bench.duckdb`, adds the three dimension tables and runs `EXPLAIN` plus seven iterations of `SET enable_profiling='json'; EXPLAIN ANALYZE` per case. `results.json` stores all seven samples and medians of JSON-profile operator timings, estimated and actual cardinalities, and the exact SQL of every case. `explain.txt`, `explain_analyze.txt`, `probe_stdout.txt`, `settings.txt` and `profiles/` hold the raw output verbatim. The probe-side and build-side attribution follows `children[0]` and `children[1]` in the JSON profile, corroborated by dynamic filters appearing on the probe-side scan.

These scripts and raw files are my own, not official DuckDB code. Every artifact cited above is linked in the public [duckdb-under-the-hood-evidence](https://github.com/pinxiong/duckdb-under-the-hood-evidence) repository:

- [Dataset generator](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/generate_dataset.py) and [experiment script](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/run_experiment.py). Run `python3 generate_dataset.py && python3 part6/run_experiment.py` to rebuild the 2,457,600-row dataset and reproduce every case.
- [results.json](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/evidence/results.json): all seven samples, medians, estimated and actual cardinalities, checksums and memory-pressure outputs.
- [explain.txt](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/evidence/explain.txt), [explain_analyze.txt](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/evidence/explain_analyze.txt) and [probe_stdout.txt](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/evidence/probe_stdout.txt): verbatim plans, exit codes and CLI output.
- [settings.txt](https://github.com/pinxiong/duckdb-under-the-hood-evidence/blob/main/part6/evidence/settings.txt) and [80 JSON profiles](https://github.com/pinxiong/duckdb-under-the-hood-evidence/tree/main/part6/evidence/profiles): version, settings and raw profiling documents.

## 8. Next: from local files to remote storage

Plan shape is only one variable. Part 7 moves outside the local disk to see what changes when `orders` lives on S3: HTTP range reads, parquet metadata requests and the boundary between local DuckDB and cloud query services.

---

## References and evidence policy

Documentation and pinned source links were checked on **January 1, 2027**. Pinned commit links make source references reproducible; the C++ excerpts come from the upstream DuckDB repository linked below, while the local experiment scripts and raw output are authored for this series and published at [pinxiong/duckdb-under-the-hood-evidence](https://github.com/pinxiong/duckdb-under-the-hood-evidence). Local experiment numbers come from `experiment/run_experiment.py` and describe that environment only. The local CLI reported DuckDB v2.0.1 (build `8d78114e90`), which is a release build of v2.0.1 and not the pinned source revision used for the code excerpts.

1. [Pinned revision: `JoinOrderOptimizer::Optimize` in `join_order_optimizer.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/join_order/join_order_optimizer.cpp#L53-L110)
2. [Pinned revision: connected subset expansion and DP enumeration in `dphyp_enumerator.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/join_order/dphyp_enumerator.cpp#L29-L292)
3. [Pinned revision: `EstimateCardinality` in `cardinality_estimation.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/join_order/cardinality_estimation.cpp#L991-L1048)
4. [Pinned revision: `GetBuildSize` and `TryFlipJoinChildren` in `build_probe_side_optimizer.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/build_probe_side_optimizer.cpp#L248-L353)
5. [Pinned revision: `FinishInitWithLayout` in `join_hashtable.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/join_hashtable.cpp#L177-L192)
6. [Pinned revision: `CheckRange` and size ceilings in `perfect_hash_join_table.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/perfect_hash_join_table.cpp#L372-L402)
7. [Pinned revision: `TryInitializePerfectHashTable` and `AllocatePointerTable` in `join_hashtable.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/join_hashtable.cpp#L1695-L1725)
8. [DuckDB documentation: profiling and EXPLAIN ANALYZE](https://duckdb.org/docs/stable/guides/performance/how_to_tune_workloads)
9. [Amazon Athena: serverless interactive analytics service for Amazon S3](https://aws.amazon.com/athena/)
10. [Amazon Athena pricing: DuckDB engine preview and Athena engine version 3](https://aws.amazon.com/athena/pricing/)
11. [Pinned revision: `ComputeCost` and `ComputeCostLowerBound` in `cost_model.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/join_order/cost_model.cpp#L18-L32)
12. [Local v2.0.1: `perfect_hash_bits` checked against `PerfectHtThresholdSetting` in `plan_aggregate.cpp`](https://github.com/duckdb/duckdb/blob/v2.0.1/src/execution/physical_plan/plan_aggregate.cpp#L225-L240)
13. [Pinned revision: `MAX_BYTES` in `perfect_hash_join_table.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/execution/perfect_hash_join_table.hpp#L74-L95)
14. [Local v2.0.1: `PerfectHashJoinExecutor::MAX_BUILD_SIZE` in `perfect_hash_join_executor.cpp`](https://github.com/duckdb/duckdb/blob/v2.0.1/src/execution/operator/join/perfect_hash_join_executor.cpp#L115-L130)

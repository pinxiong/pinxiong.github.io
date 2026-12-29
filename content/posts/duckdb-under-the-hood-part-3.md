---
title: "DuckDB Under the Hood, Part 3: Why 2,048-Row Vectors Make Execution Fast"
date: 2026-12-29
draft: false
description: "A source-level look at DuckDB vectorized execution: 2,048-row DataChunks, SelectionVectors, specialized executor paths and CPU cache."
tags: ["ai", "agents", "duckdb", "database", "olap", "storage", "architecture"]
images: ["/images/duckdb-under-the-hood-part-3/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-3/cover.png"
  alt: "DuckDB Under the Hood Part 3 cover showing 2,048-row vectors and execution paths"
---

Part 2 stopped at the boundary of the storage layer. Column projection chose which columns enter the scan, zonemaps skipped row groups that could not match and per-segment compression reduced the bytes left to decompress. The same five-line query now hands those bytes upward:

```sql
SELECT c.city, sum(o.amount) AS revenue
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.id
WHERE o.order_date >= DATE '2026-01-01'
GROUP BY c.city;
```

The next question is about the execution layer. Once the scan has produced values, why does DuckDB process them in batches of 2,048 instead of calling a function for one row at a time? And what does that number have to do with the CPU cache?

Three ideas answer the question:

- **A `DataChunk` carries a fixed batch of rows as a set of column vectors.** One operator call processes up to `STANDARD_VECTOR_SIZE` values (2,048 by default) per vector, so dispatch and bookkeeping happen once per batch rather than once per row.
- **Vectors carry their own data pointer and validity mask, while a filter attaches one shared selection vector across the chunk's columns.** A filter can narrow the active rows by changing index arrays instead of copying and compacting every column.
- **The pinned source specializes the execution loop by vector shape.** All-constant inputs compute one value; flat inputs walk contiguous arrays in a tight loop; everything else goes through a generic indexed path. That layout is what lets the compiler keep data in registers and cache.

Part 3 follows that path from the row-group boundary into `DataChunk`, `Vector`, `SelectionVector` and `ScalarExecutor`, then checks three predictions against a reproducible local run.

## 1. From segments to vectors: where execution begins

The storage and execution layers share a size invariant, enforced by assertions in two different headers. In the pinned revision, `DEFAULT_ROW_GROUP_SIZE` is 122,880 rows in `storage_info.hpp`, which asserts that it is an exact multiple of the vector size:[1][2]

```cpp
// storage_info.hpp
#define DEFAULT_ROW_GROUP_SIZE 122880ULL
#if (DEFAULT_ROW_GROUP_SIZE % STANDARD_VECTOR_SIZE != 0)
#error The row group size must be a multiple of the vector size
#endif
```

`vector_size.hpp` defines the default vector size of 2,048 tuples and asserts that it is a power of two:[3]

```cpp
// vector_size.hpp
#define DEFAULT_STANDARD_VECTOR_SIZE 2048U
#if (STANDARD_VECTOR_SIZE & (STANDARD_VECTOR_SIZE - 1) != 0)
#error The vector size must be a power of two
#endif
```

The arithmetic is exact: `122,880 / 2,048 = 60`. Every default row group maps onto 60 full execution vectors. Our 2,457,600-row `orders` table spans 20 row groups, which is 1,200 vectors of 2,048 rows, with no remainder. Throughout this article, "1,200 vectors" means 1,200 batches of up to 2,048 rows; a "column vector" is one column's array inside such a batch.

That alignment is not cosmetic. A scan can fill a `DataChunk` from decompressed column segments without stitching partial batches across row-group boundaries. Each column of the chunk is a `Vector` holding the values for the same up-to-2,048 row positions and operators pass the whole `DataChunk` from one operator to the next. `DataChunk::Initialize` defaults to `STANDARD_VECTOR_SIZE` capacity.[4]

![A 122,880-row group splits into 60 execution chunks of 2,048 rows](/images/duckdb-under-the-hood-part-3/F1-segment-to-chunk.png)

*Figure 1: The row group and vector sizes are aligned at compile time. One row group yields 60 full `DataChunk` batches; Figure 1 shows four consecutive 2,048-row chunks of Row Group 0.*

This is the second place where the row-group size matters in this series. In Part 2 it set the granularity of zonemap pruning; here it sets the granularity of execution batches. A smaller row group would give finer pruning but more metadata checks; a vector size that did not divide it evenly would require partial-batch handling at the boundary (and possibly copying).

## 2. Row-by-row vs vectorized: the same expression, two dispatch patterns

Suppose an operator applies `amount + 1` to every row. A row-by-row interpreter repeats a full dispatch cycle for each value: fetch one row, resolve the expression node, check its type and null flag, call a function, write one result, advance to the next row. For 2,457,600 rows that is 2,457,600 dispatches. Most of that work has nothing to do with adding two numbers.

A vectorized engine pays the dispatch cost once per batch. `ExpressionExecutor::Execute` receives a `DataChunk *input` and a `DataChunk &result`, then loops over the expressions and calls `ExecuteExpression(i, result.data[i])` for each output vector.[5] Inside a scalar operation, `ScalarExecutor::ExecuteFlat` takes base pointers for all input vectors once and runs a plain loop over the contiguous array:[6]

```cpp
auto result_data = FlatVector::GetDataMutable<RESULT_TYPE>(result);
auto input_data = std::make_tuple(FlatVector::GetData<ARGS>(inputs[Is].get())...);
...
for (; base_idx < next; base_idx++) {
    result_data[base_idx] =
        adapter.Operation(result_validity, base_idx,
                          std::get<Is>(input_data)[InputIndex<Is, CONSTANT_MASK>(base_idx)]...);
}
```

The difference is where the overhead lives. In the row-by-row pattern, per-row dispatch dominates for cheap expressions. In the vectorized pattern, the engine amortizes type resolution, virtual calls and null-mask setup across 2,048 values, and the hot loop walks pointers that are adjacent in memory. Adjacent accesses let the CPU prefetch the next cache lines and let the compiler vectorize plain arithmetic loops when the types and aliasing permit it.

![Left: per-row dispatch repeats 2,457,600 times. Right: vectorized dispatch repeats 1,200 times, each over 2,048 contiguous values](/images/duckdb-under-the-hood-part-3/F2-row-vs-vector.png)

*Figure 2: The same `amount + 1` expression under two dispatch models on the 2,457,600-row `orders` table. Orange marks repeated per-row dispatch; blue marks one batch dispatch followed by a tight loop over contiguous values.*

Notice what this claim does **not** say. DuckDB does not contain a row-by-row mode we can switch on for an A/B benchmark, and the figure is a mechanism comparison rather than a measured speedup ratio. The loop above also shows why batching alone is not magic: when `result_validity.CanHaveNull()` is true, the loop walks 64-bit validity entries. An `AllValid` entry runs the tight loop over its rows, a `NoneValid` entry is skipped entirely (`base_idx = next`), and a mixed entry checks validity bit by bit.[6][7] The win comes from combining batch dispatch, contiguous storage and null-aware tight loops.

## 3. Inside a DataChunk: Vector, validity and shared SelectionVector

A `DataChunk` is a collection of `Vector` objects, one per column, sharing the same row cardinality. The interesting part is what a `Vector` can be. DuckDB vectors are not always flat arrays: a vector may be flat, constant, dictionary-encoded, sequence-based, Fast Static Symbol Table (FSST)-compressed or shredded.[8] That is why `vector.hpp` defines a canonical read format, `UnifiedVectorFormat`, with a comment that traces the idea back to Orri Erling:[8]

```cpp
//! Creates a UnifiedVectorFormat of a vector
//! The UnifiedVectorFormat allows efficient reading of vectors regardless of their vector type
//! It contains (1) a data pointer, (2) a validity mask, and (3) a selection vector
//! Access to the individual vector elements can be performed through data_pointer[sel_idx[i]]/validity[sel_idx[i]]
//! The most common vector types (flat, constant & dictionary) can be converted to the canonical format "for free"
//! ToUnifiedFormat was originally called Orrify, as a tribute to Orri Erling who came up with it
```

At the physical level, each vector has two parts of its own: a typed data pointer and a validity mask. The third element of `UnifiedVectorFormat` is a **selection vector shared across the chunk's columns**, produced when a slice or filter merges index arrays through `DataChunk::Slice`.[13] That distinction matters:

| Component | Ownership | What it carries |
|---|---|---|
| Data pointer | Per column vector | Contiguous typed values; one pointer fetch per vector, not per row |
| Validity mask | Per column vector | One bit per row, packed into 64-bit entries[7] |
| Selection vector (`SelectionVector`) | One `SelectionData` shared across the chunk's columns | 2-byte `sel_t` indices, 4 KiB for 2,048 rows[9][13] |

`2,048 / 64 = 32` validity entries cover a full vector, so whole entries can be tested at once. `SelectionVector::Initialize` defaults its capacity to `STANDARD_VECTOR_SIZE`.[9] After a predicate such as `(order_id % 100) < 5`, the engine can keep the underlying 2,048 values in place and apply one shared index array to the chunk. `DataChunk::Slice` creates a single `SelCache merge_cache` and passes it to every column's `Vector::Slice`, so the columns share the merged selection rather than allocating one per column.[13]

![A DataChunk holds one Vector per column; each Vector exposes a data pointer and validity mask, while one shared selection vector indexes all columns](/images/duckdb-under-the-hood-part-3/F3-chunk-anatomy.png)

*Figure 3: Anatomy of one 2,048-row `DataChunk` with three projected vectors. Each vector owns a data pointer and a 32-entry validity mask; one shared `SelectionVector` (4 KiB) applies across all three vectors.*

This design explains a common misconception about filtering. **A `SelectionVector` is not compression and it is not row deletion.** The physical values stay where they are; only the index array changes. If the surviving rows later need dense contiguous layout, `Vector::Flatten` materializes a flat vector from the selection.[8] Until then, operators that tolerate indirection consume the shared view directly.

## 4. Three execution paths in the pinned source

The clearest evidence for vectorized design is the dispatch inside `ScalarExecutor`. `ExecuteInternal` inspects the input vectors with `GetInputProfile` and then specializes on their shape:[6]

```cpp
auto profile = GetInputProfile(inputs, indices);
if (profile.all_constant) {
    ExecuteConstant<RESULT_TYPE, ADAPTER, ARGS...>(inputs, result, count, profile.any_constant_null, adapter, indices);
    return;
}
if constexpr (POLICY::SPECIALIZE_FLAT && N <= 3) {
    if (profile.all_flat_or_constant) {
        // switch (profile.constant_mask) selects the ExecuteFlat template instantiation
        ExecuteFlat<...>(inputs, result, count, adapter, indices);
        return;
    }
}
ExecuteGeneric<...>(inputs, result, count, adapter, indices);
```

Three outcomes follow from the shape of the inputs:

1. **All constant**: `ExecuteConstant` computes one result value and sets the output vector to `CONSTANT_VECTOR`. For `1 + 2`, both operands are constant, so the addition happens once per batch.[6] By contrast, `amount + 1` has a flat left operand and a constant right operand: `all_constant` is false, so the engine takes `ExecuteFlat` with a `constant_mask` that folds the constant side to index 0, while still running 2,048 additions.[6]
2. **Flat or constant inputs (up to three arguments)**: `ExecuteFlat` takes raw typed pointers and walks them in order. `GetInputProfile` computes a `constant_mask` bitmask, and `ExecuteInternal` switches on it to pick the matching `ExecuteFlat` template instantiation. Validity is processed in `ValidityMask::BITS_PER_VALUE` chunks of 64 rows, taking the tight `AllValid` loop when no nulls can occur and skipping entirely invalid entries.[6][7]
3. **Anything else (dictionary, selection-vector outputs, mixed shapes)**: `ExecuteGeneric` calls `ToUnifiedFormat` on each input and uses `formats[Is].sel->get_index(row)` to resolve each value indirectly.[6][8]

One level up, `BinaryExecutor::ExecuteSwitch` dispatches on `OPWRAPPER::AddsNulls()` to either `ExecuteSwitchInternal<true, ...>` or `ExecuteSwitchInternal<false, ...>`, binding a `BinaryScalarAdapter` to the operation; only the `Execute` overload that accepts a `std::function` performs type erasure.[10]

![Left: constant and flat fast paths. Right: generic fallback that resolves indices via UnifiedVectorFormat](/images/duckdb-under-the-hood-part-3/F4-source-paths.png)

*Figure 4: `ScalarExecutor::ExecuteInternal` chooses a path from `GetInputProfile`. Source: pinned commit `5b661ff8`, `scalar_executor.hpp`.*

The generic path is still vectorized: it processes up to 2,048 rows per call and writes into a flat result vector. What changes is the addressing cost. A flat input reads `input_data[i]`; a selected input reads `input_data[sel->get_index(i)]`. That extra indirection is the price of avoiding a full copy after a selective filter.

## 5. Why 2,048? Cache arithmetic and SIMD lanes

The source proves that 2,048 is the compile-time default and a power of two, but a constant alone does not explain the choice. The cache arithmetic makes it concrete. On this Apple M3 host, the E-core cluster (perflevel1) reports a 64 KiB L1 data cache (65,536 bytes) and a 4 MiB L2 cache; the P-core cluster (perflevel0) reports 128 KiB L1d and 16 MiB L2.

For one 2,048-row vector on the E-core cluster:

| Value width | Data bytes per vector | Share of 64 KiB L1d |
|---|---|---|
| 4 bytes (`INTEGER`, `DATE`) | 8 KiB | 12.5% |
| 8 bytes (`BIGINT`, `DOUBLE`, `DECIMAL(10,2)`) | 16 KiB | 25% |
| Validity mask (64-bit entries) | 256 bytes | 0.4% |

Two 8-byte column vectors, their two validity masks and the `DataChunk`'s one shared 4 KiB selection vector take `2 x 16 + 2 x 0.25 + 4 = 36.5 KiB` inside a 64 KiB L1 data cache. If a single vector held a whole row group (122,880 rows), one column would occupy 480–960 KiB and would spill out of L1 on every pass; at 2,048 rows, the batch is small enough to be reused from L1.

![Left: 64 KiB L1d budget on this host's E-core cluster. Right: two 8-byte vectors plus validity masks and one shared selection vector](/images/duckdb-under-the-hood-part-3/F5-cache-math.png)

*Figure 5: Cache arithmetic for one 2,048-row `DataChunk` with two 8-byte vectors. The 36.5 KiB total fits in the 64 KiB L1d; the selection vector is shared once per chunk, not once per column.*

The number is also friendly to SIMD (Single Instruction, Multiple Data) execution. A power-of-two count divides cleanly into fixed-width SIMD lanes: assuming a 256-bit register, 2,048 / 8 = 256 iterations for eight 32-bit lanes, or 512 iterations for four 64-bit lanes; on this M3's 128-bit NEON (Arm Advanced SIMD) registers the equivalent counts are 512 iterations for four 32-bit lanes or 1,024 for two 64-bit lanes. It divides evenly by the 64-bit validity entry size as well: `2,048 / 64 = 32` validity words, which is why `ScalarExecutor::ExecuteFlat` can step through whole validity entries and only handle a ragged tail at the end.[6][7]

Two cautions keep this honest. First, DuckDB's scalar executor does not hand-write AVX or NEON intrinsics in the files inspected here; it relies on contiguous arrays, `__restrict` pointers in specialized generic helpers and compiler auto-vectorization where the loop permits.[6] The SIMD arithmetic is a capacity argument about layout, not a claim about a specific handwritten instruction sequence. Second, 2,048 is a compiled default, not a runtime setting proved optimal for every CPU or query. The cache math explains why this order of magnitude works; it does not establish a universal optimum.

## 6. Measured: three predictions from the source

The source predicts three behaviors. More projected columns per `DataChunk` means more bytes per batch; a selective filter cannot erase the fixed cost of scanning all vectors when zonemaps cannot prune; and heavier per-value functions scale with the work inside the vector loop.

The experiment reuses the two persistent databases from Part 2: `orders_ordered.duckdb` and `orders_random.duckdb`, each with 2,457,600 rows in 20 row groups and 1,200 batches of 2,048 rows. It runs DuckDB v2.0.1 (Cyanoptera) `8d78114e90` on an Apple M3 with `threads=8`, `memory_limit='4GB'`, taking the median of 7 runs per query. The script (`experiment/run_experiment.py`), numeric summary (`experiment/results.json`) and raw `EXPLAIN ANALYZE` output (`experiment/results_explain.txt`) are in the source package; all numbers describe this host only. The executed binary `8d78114e90` and the source-tracking commit `5b661ff8` are not the same revision, so the C++ excerpts explain the mechanism rather than claim byte-for-byte correspondence with that binary.

**Prediction 1: wider chunks move more bytes.** On `orders_ordered.duckdb` with no `WHERE` clause, all 20 row groups and 2,457,600 rows are scanned (1,200 batches). Adding the first three numeric columns increases both bytes read and time:

| Projected sum columns | Data Read | Median total time |
|---|---|---|
| 1 (`amount`) | 1.3 MB | 0.0020 s |
| 2 (`amount`, `customer_id`) | 2.3 MB | 0.0023 s |
| 3 (`amount`, `customer_id`, `order_id`) | 2.6 MB | 0.0027 s |

Adding a fourth and sixth numeric *expression* over those columns raises the median to 0.0046 s and 0.0040 s while Data Read stays at 2.6 MB. That growth comes from expression count, not extra columns, and the 7 individual runs contain outliers (up to 0.0172 s for the four-expression query), so these figures are not a stable linear scaling law.

**Prediction 2: a filter cannot erase the scan when zonemaps are useless.** On `orders_random.duckdb`, `(order_id % 100) < K` spans the full range of `order_id` in every row group, so zonemaps prune nothing and all 20 row groups (1,200 batches) are scanned. Each filtered query also reads `amount` and applies `sum(sin(amount))`. Compare the three filtered cases first:

| Selectivity (`K`) | Rows reaching `sin()` | Data Read | Median total time |
|---|---|---|---|
| 5% | 122,880 | 2.0 MB | 0.0039 s |
| 25% | 614,400 | 2.0 MB | 0.0046 s |
| 50% | 1,228,800 | 2.0 MB | 0.0058 s |

Across 5% to 50%, selected rows rise 10x while the scan reads the same 2.0 MB and total time moves from 3.9 ms to 5.8 ms. The `SelectionVector` narrows the values that `sin()` sees; it does not reduce the 1,200 batches the scan must visit. The unfiltered `K = 100%` case has a different plan: it has no `Filters:` line; it reads only 1.8 MB because the K=100% query has no WHERE clause, so `order_id` is never projected; and it finishes in 5.2 ms. It is not a like-for-like fourth point in the selectivity curve, and the millisecond-scale runs show high variance (the 50% runs span 5.3–23.4 ms).

**Prediction 3: per-value compute dominates inside the loop.** In a separate experiment on `orders_ordered.duckdb` with no `WHERE` clause, all 2,457,600 rows are scanned and 1.3 MB is read. Replacing one arithmetic expression with transcendental functions raises the time directly:

| Expression | Median total time |
|---|---|
| `sum(amount)` | 0.0020 s |
| `sum(sin(amount))` | 0.0056 s |
| `sum(sin(amount) + cos(amount))` | 0.0074 s |

This is the signature of the tight vector loop. When the body is cheap, time is dominated by moving contiguous bytes; as the per-value body grows, the loop spends more time computing and the fixed batch dispatch matters less. Both regimes benefit from the same 2,048-row batch layout.

![Left: filtered selectivity 5% to 50% keeps Data Read flat, with a 100% no-WHERE reference; right: per-value compute cost rises from sum to sin to sin+cos, which abbreviates sum(sin(amount) + cos(amount))](/images/duckdb-under-the-hood-part-3/F6-measured.png)

*Figure 6: Two panels from the local experiment. Left compares three filtered plans (5%, 25% and 50%) at 2.0 MB read with the 100% no-WHERE reference at 1.8 MB; `sum(sin+cos)` abbreviates `sum(sin(amount) + cos(amount))`. Right shows per-value compute over the full table at 1.3 MB read. Medians of 7 runs, DuckDB v2.0.1, Apple M3, 8 threads, 4 GB limit.*

## 7. Boundaries and common misunderstandings

- **Vectorized execution is not the same as parallel execution.** A `DataChunk` is the unit of work inside one pipeline; parallelism comes from splitting scans and pipelines across threads and row groups. Part 1's cost map separated execution from parallelism for this reason.
- **`ToUnifiedFormat` is cheap for common shapes, not free for all shapes.** The header states that flat, constant and dictionary vectors can convert to the canonical format "for free" because they borrow the existing pointers and metadata; exotic shapes still require materialization.[8]
- **A `SelectionVector` avoids copying until someone needs density.** Operators that can consume indexed values keep the zero-copy view; `Vector::Flatten` is the point where a dense flat buffer is produced.[8]
- **SIMD is an enabling consequence, not a user-facing switch.** The pinned source uses contiguous buffers and compiler-friendly loops; it does not expose a knob for AVX2 or NEON in these files. Treat auto-vectorization as an opportunity created by layout, not a guarantee for every expression.[6]
- **The 2,048 number is a compile-time default.** `DEFAULT_STANDARD_VECTOR_SIZE` can be overridden only by compiling with a different `STANDARD_VECTOR_SIZE`, and the power-of-two and row-group divisibility assertions must still hold.[1][3] The cache math explains the design, not a benchmarked universal optimum.
- **Amazon Athena shares the idea, not necessarily the implementation.** As noted in Part 2 §9, Athena engine version 3 is based on Trino and Athena also offers a DuckDB engine in preview;[11][12] do not assume the C++ functions traced here appear verbatim there, and do not benchmark the two engines from these local numbers.

## 8. Next: how vectors move through pipelines

A `DataChunk` explains what one operator works on, not how operators connect, how threads divide the 1,200 batches of `orders`, or when a pipeline blocks to build a hash table or produce a sorted run. Part 4 moves up one level to physical operators, pipelines and parallelism, closing the loop with the cost map from Part 1.

---

## References and evidence policy

Documentation and pinned source links were checked on **December 28, 2026**. Current documentation describes current behavior, while pinned commit links make source references reproducible. Local experiment numbers come from `experiment/run_experiment.py` and describe that environment only.

1. [Pinned revision: `DEFAULT_ROW_GROUP_SIZE` in `storage_info.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/storage/storage_info.hpp#L23)
2. [Pinned revision: row-group and vector-size alignment assertions in `storage_info.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/storage/storage_info.hpp#L398-L412)
3. [Pinned revision: `DEFAULT_STANDARD_VECTOR_SIZE` and power-of-two assertion in `vector_size.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_size.hpp#L15-L25)
4. [Pinned revision: `DataChunk` class comment and `Initialize` capacity defaults in `data_chunk.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/types/data_chunk.hpp#L28-L117)
5. [Pinned revision: `ExpressionExecutor::Execute` and `SelectExpression` in `expression_executor.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/expression_executor.cpp#L115-L175)
6. [Pinned revision: `ScalarExecutor::ExecuteFlat`, `ExecuteConstant`, `ExecuteGeneric` and `ExecuteInternal` in `scalar_executor.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_operations/scalar_executor.hpp#L137-L468)
7. [Pinned revision: `ValidityMask::BITS_PER_VALUE` and `STANDARD_ENTRY_COUNT` in `validity_mask.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/types/validity_mask.hpp#L18-L70)
8. [Pinned revision: `Vector::ToUnifiedFormat`, `Slice` and `Flatten` declarations in `vector.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/types/vector.hpp#L83-L128)
9. [Pinned revision: `SelectionVector::Initialize` and `SelectionData` in `selection_vector.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/types/selection_vector.hpp#L23-L110)
10. [Pinned revision: `BinaryExecutor::ExecuteSwitch` and `Execute` in `binary_executor.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_operations/binary_executor.hpp#L155-L225)
11. [Amazon Athena: serverless interactive analytics service for Amazon S3](https://aws.amazon.com/athena/)
12. [Amazon Athena pricing: DuckDB engine preview and Athena engine version 3](https://aws.amazon.com/athena/pricing/)
13. [Pinned revision: `DataChunk::Slice` with a shared `SelCache` in `data_chunk.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/common/types/data_chunk.cpp#L382-L412)

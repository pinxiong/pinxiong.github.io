---
title: "DuckDB Under the Hood, Part 1: How a SQL Query Travels from Disk to Results"
date: 2026-12-25
draft: false
description: "A source-level map of how DuckDB turns five lines of SQL into results: two maps, four cost layers, 2,048-row vectors, 122,880-row groups and three pinned C++ excerpts."
tags: ["ai", "agents", "duckdb", "database", "olap", "sql", "architecture"]
images: ["/images/duckdb-under-the-hood-part-1/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-1/cover.png"
  alt: "DuckDB Under the Hood Part 1 cover showing one SQL query and four cost layers"
---

This SQL query has only five lines. It filters orders, joins customers and calculates revenue by city.

```sql
SELECT c.city, sum(o.amount) AS revenue
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.id
WHERE o.order_date >= DATE '2026-01-01'
GROUP BY c.city;
```

The interesting questions start after we run it. **How much data does the engine read? In what unit does the CPU compute? How do multiple cores divide the work? How does the result return to the application?**

DuckDB does not answer these questions with one isolated acceleration trick. Instead, it combines several designs that reinforce each other. Columnar storage and zonemaps reduce reads. Vectorized execution improves CPU efficiency. Morsel-driven parallelism uses multiple cores. An embedded architecture shortens the delivery path.

This series will follow the same query through each mechanism. The first article builds two maps that later articles will reuse. The **control-flow map** shows the order in which components work. The **cost-flow map** shows where the system removes work.

Three conclusions set the direction:

- **Category:** DuckDB is an analytical SQL database that can run inside a host process. It targets OLAP rather than high-concurrency, short transactions, and its single-machine parallelism is not the same as distributed execution.
- **Architecture:** No single feature explains its performance. Several layers remove different kinds of cost.
- **Reading method:** The four layers in this article are an analytical framework, not an official source-code layout or four serial execution stages.

## 1. Put DuckDB in the right category

DuckDB calls itself an analytical SQL database that can run in-process. It also emphasizes three qualities: simple, fast and portable.[1]

Three parts of that definition matter here.

**Analytical means OLAP.** Analytical queries often scan, filter, join or aggregate a significant portion of a dataset. Calculating annual revenue by city is a typical example. OLTP workloads have a different center of gravity. They usually process many short transactions, such as creating an order and updating inventory. Both workloads use SQL, but they create different bottlenecks.[2]

**In-process describes the default deployment model.** DuckDB normally runs as a library inside a host process, such as a Python or Java application. It does not require a separate DBMS server process. This design removes a service boundary and allows more direct data exchange between the application and the engine.[2]

**Simple and portable describe integration, not internal complexity.** DuckDB emphasizes the absence of external dependencies and support for major operating systems and CPU architectures. A simple deployment story does not imply a simple query engine or a toy feature set.[2]

The homepage says **can run in-process**, not *can only run in-process*. DuckDB can also run in a traditional client-server setup through the Quack protocol. This article focuses on the default embedded path because it motivates many of the design choices discussed below.[3]

![DuckDB positioning map showing embedded OLAP by default and an optional client-server path through Quack](/images/duckdb-under-the-hood-part-1/F1-positioning.png)

*Figure 1: This is a positioning map, not a performance ranking. Distance between products does not represent a performance difference.*

## 2. Use two maps: control flow and cost flow

A common misreading turns "storage, execution, parallelism and process" into four serial stages. That model breaks as soon as we follow an actual query.

A simplified control path looks like this:

```text
SQL Text
→ Parse and bind
→ Logical plan
→ Optimize
→ Physical plan
→ Execute pipelines
→ QueryResult
```

This is the **control-flow map**. Parsing turns SQL text into a syntax tree. Binding resolves names such as `orders` and `o.amount` to database objects. The logical plan describes what to compute. The optimizer rewrites that plan and the physical plan chooses executable operators. Finally, the executor schedules pipelines and returns a result. A pipeline is a chain of operators that carries data.[12][13]

For a newly planned statement with all parameters bound, the pinned source makes these handoffs concrete. This excerpt omits profiling, prepared-plan replacement and reuse, result metadata and the early return for unbound parameters:

```cpp
logical_planner.CreatePlan(std::move(statement));

if (logical_planner.properties.bound_all_parameters) {
    logical_planner.Optimize();
}
auto logical_plan = std::move(logical_planner.plan);

// Result metadata and parameter checks omitted.
PhysicalPlanGenerator physical_planner(*this);
result->physical_plan = physical_planner.Plan(std::move(logical_plan));
```

On this fresh-plan path, logical planning, optimization and physical plan generation precede pipeline execution. Reused prepared plans and statements with unbound parameters take different branches in `CreatePreparedStatementInternal`.

![SQL lifecycle from text through binding, optimization, physical planning and pipelines to the query result](/images/duckdb-under-the-hood-part-1/F2-lifecycle.png)

*Figure 2: The optimizer acts before execution, but its choices affect the physical work performed later.*

The second map asks a different question: **where does the system spend or avoid time?**

- The **storage layer** measures how many bytes the engine reads and how much data it can avoid reading.
- The **execution layer** measures the instruction and memory-access cost of processing each value.
- The **parallel layer** measures worker utilization, scheduling overhead and waiting caused by uneven work.
- The **process layer** measures the boundaries, conversions and copies involved in calls and result delivery.

These layers do not replace the control flow. They provide four views of the same execution.

## 3. Follow the query through four cost layers

![Four-layer cost map showing storage, execution, parallelism and process delivery around one SQL query](/images/duckdb-under-the-hood-part-1/F3-cost-map.png)

*Figure 3: Each layer removes a different kind of work. The layers are cost perspectives, not four serial stages.*

### 3.1 Storage: exclude data before computation starts

Our query needs only three columns from `orders`: `order_date`, `customer_id` and `amount`. In a columnar layout, values from each column are stored together, so the engine can read those columns without bringing every field of every row into the read path.

Column projection is only the first opportunity. DuckDB divides a table into horizontal row groups and maintains zonemaps, also called min-max indexes, in column metadata. For the predicate `order_date >= DATE '2026-01-01'`, a row group whose maximum date precedes 2026 cannot contain a match. The scan can skip it.[5][6]

Two boundaries prevent overgeneralization:

- **A zonemap is not a B-tree.** It answers whether a value could exist within a range. It does not locate an individual row.
- **Data distribution determines usefulness.** Because ordered dates usually produce narrow min-max ranges, they often enable more pruning. In contrast, a table whose row groups all span almost the same value range may offer no pruning opportunity.[6]

Compression reduces physical storage and I/O. The current documentation adds an important qualification: lightweight compression is enabled by default for persistent databases, not for purely in-memory instances. An in-memory database requires an explicit option to enable it.[5]

This layer removes reads of irrelevant columns, impossible row groups and some physical bytes after compression.

### 3.2 Execution: process values in batches

Once data reaches the execution engine, DuckDB stores in-memory column values in a `Vector`. A `DataChunk` groups several vectors. The official execution-format documentation gives a default `STANDARD_VECTOR_SIZE` of **2,048 tuples**.[4]

A row-at-a-time model repeatedly fetches one row, invokes expressions and moves to the next operator. By contrast, a vectorized model amortizes that work across a batch. Filters, expressions and aggregates process many values in a tight loop. This batch processing reduces interpretation overhead and improves instruction and data locality.[2][4]

A filter evaluates the predicate for a batch and records matching input positions in a `SelectionVector`. If every row matches, DuckDB can reference the input batch unchanged. If only some rows match, it can expose just those positions instead of constructing a new set of rows. The pinned `PhysicalFilter` implementation shows these two paths through `Reference` and `Slice`:[9]

```cpp
idx_t result_count = state.executor.SelectExpression(input, state.sel);
if (result_count == input.size()) {
    chunk.Reference(input);
} else if (result_count > 0) {
    chunk.Slice(input, state.sel, result_count);
}
```

**Source checkpoint.** The `Reference` call handles the all-match case. The `Slice` call handles a partial match. The C++ syntax is less important than the mechanism: filtering can change which positions are visible without returning to row-at-a-time processing.

**Vectorization is not the same as SIMD.** Vectorization describes batch-at-a-time execution. SIMD describes a hardware instruction that processes several values at once. Tight vector loops give a compiler more opportunities to use SIMD, but they do not guarantee identical benefits for every operator or data type.[2]

This layer reduces per-value calls, interpretation overhead and some unnecessary data movement.

### 3.3 Parallelism: distribute work instead of splitting it once

Batching data does not automatically use multiple cores. The executor still has to decide which worker processes each unit and how to respond when some workers finish earlier than others.

DuckDB uses Morsel-Driven Parallelism. It divides input into units of work called morsels and assigns them dynamically to active threads. In external aggregation, each thread first builds local aggregation state. Later phases partition and combine that state. Morsel size is context-specific, not another global constant alongside 2,048 and 122,880.[10]

Pipelines and morsels answer different questions:

- A **pipeline** describes how data flows through physical operators and where materialization or synchronization creates a boundary.
- A **morsel** describes a unit of parallel work that the engine can assign to a worker.

Because dynamic assignment lets workers take available work, it can reduce idle time when partitions are uneven or workers progress at different speeds.[14] It does not mean that more threads always help. Small tasks can lose more time to scheduling and synchronization than they gain from parallelism. Blocking operators such as joins and aggregates still require coordination.

This layer reduces idle cores and waiting caused by an uneven static division of work.

### 3.4 Process: shorten the call and result-delivery path

A client-server database usually serializes a request, sends it across a process or network boundary and serializes the result on the way back. In the default embedded model, DuckDB runs inside the application process, so that service boundary disappears. This can simplify deployment and reduce data-transfer overhead.[2]

That does not make execution or result delivery universally "zero-copy." The result API still matters. For example, Python's DB-API-to-Arrow path can add a conversion, while starting from a Relation can avoid that particular extra copy.[11]

The trade-off is that the engine and application share memory and a failure domain. Remember this layer as: **remove the service boundary, then check the remaining conversions and copies**.

This layer removes some service, conversion and delivery costs. Memory pressure and spill I/O are resource-management concerns, not costs unique to the embedded interface.[10]

## 4. Understand two scales: 2,048 and 122,880

Two defaults appear repeatedly in DuckDB internals, but they describe different objects:

- **2,048 rows:** one standard execution vector, which is the batch used during computation.[4][7]
- **122,880 rows:** one default row group in the pinned storage source.[8]

One full default row group therefore contains enough rows for **60 full execution vectors**:

```text
122,880 = 60 × 2,048
One 64-bit integer value buffer: 2,048 × 8 bytes = 16,384 bytes = 16 KiB
```

Remember it this way: **122,880 is the storage-scale chunk; 2,048 is the compute-scale batch. Sixty is an alignment ratio, not a speedup.**

![Granularity alignment showing one default row group containing 60 default vectors and one 64-bit value buffer occupying 16 KiB](/images/duckdb-under-the-hood-part-1/F4-granularity.png)

*Figure 4: The 16 KiB figure covers only raw values from one 64-bit integer column. It is not a DataChunk-wide or L1-cache guarantee.*

**Source checkpoint.** The pinned `storage_info.hpp` defines the default and enforces this alignment at compile time:[8]

```cpp
#define DEFAULT_ROW_GROUP_SIZE 122880ULL

#if (DEFAULT_ROW_GROUP_SIZE % STANDARD_VECTOR_SIZE != 0)
#error The row group size must be a multiple of the vector size
#endif
#if (DEFAULT_ROW_GROUP_SIZE < STANDARD_VECTOR_SIZE)
#error Row groups must be able to hold at least one vector
#endif
```

These checks guarantee that a full default row group spans exactly 60 default vectors. Row groups can also inform scan parallelism, but they do not make vectors, row groups and morsels the same scheduling granularity.[5][8]

The optional 16 KiB calculation covers only 2,048 raw values from one 64-bit integer column. It does not include other vectors, validity or selection data, string buffers or intermediate state. CPU cache sizes also vary, so the calculation does not prove that an entire `DataChunk` stays in L1 cache.

The row-group size is not immutable either. Current storage documentation allows `ATTACH ... (ROW_GROUP_SIZE ...)`, which is why this article consistently says "default" and identifies the pinned source revision.[5][8]

## 5. Locate the optimizer: a vertical control path

If the four layers describe execution costs, where does the optimizer belong?

The optimizer is not a fifth cost layer. It is a **control component that runs before execution**. It rewrites the logical plan, for example by pushing filters closer to scans and choosing join order. The physical plan generator then turns the result into executable operators.[13]

Consequently, the textual order of `orders JOIN customers` does not determine the final physical join order or which side supplies the hash table.

**Cardinality estimation** means predicting how many rows an operator will produce. Those predictions influence choices such as join order, build/probe-side selection and some operator rewrites, but they can also be wrong. A later article will compare those predictions with observed execution using `EXPLAIN` and `EXPLAIN ANALYZE`.

## 6. What this architecture does not solve

The boundaries matter more than another impressive performance number.

1. **DuckDB does not target high-concurrency, short-transaction OLTP as its primary workload.** It supports transactions, but that fact does not make it a drop-in replacement for every MySQL or PostgreSQL deployment.[2]
2. **Single-machine morsel parallelism is not cross-machine scheduling.** DuckDB can use many cores on one machine, but that capability alone does not replace every Spark or Trino workload.
3. **An embedded engine shares the host's resources and failure domain.** The application gains a shorter data path and accepts responsibility for memory limits, temporary files and fault isolation.
4. **A mechanism does not guarantee a fixed speedup.** Columnar storage, zonemaps, vectorization, Arrow and spilling all have conditions. Data distribution, query shape, API choice and hardware still determine the result.

This architecture is highly focused when the main problem is **single-machine or embedded analytics**. High-concurrency transactions and naturally distributed computation require a fresh evaluation, not just a different engine name.

## 7. Read the same query again

We can now read the opening query with both maps in mind:

- The **optimizer** chooses logical and physical paths before execution.
- The **storage layer** decides which columns and row groups deserve to enter the read path.
- The **execution layer** organizes values into vectors and processes filters, joins and aggregates in batches.
- The **parallel layer** assigns work to workers and coordinates necessary synchronization and merging.
- The **process layer** determines how calls and results cross the application boundary and which conversions they require.

In short, the control-flow map locates components in time. The cost-flow map locates the work they avoid. Later articles will return to both maps, but each will examine only one mechanism and verify it with source code, query plans or experiments.

## 8. Next: fast computation often starts with not reading data

The next article moves into the storage layer and asks a narrower question:

> For the same `orders` table, how does DuckDB read only the required columns and skip row groups that cannot match the predicate?

We will use `PRAGMA storage_info` to inspect row groups, column segments, compression and statistics. We will then compare ordered and random data to see how their zonemaps differ. The goal is not to repeat that columnar storage is fast. The goal is to make "read less data" visible and verifiable.

---

## References and evidence policy

All sources were checked on **December 24, 2026**. Current documentation describes current behavior. Pinned source links make code references reproducible. The article keeps these two kinds of evidence separate.

1. [DuckDB homepage: An analytical SQL database that can run in-process](https://duckdb.org/)
2. [Why DuckDB: in-process operation, OLAP, vectorization and design trade-offs](https://duckdb.org/why_duckdb)
3. [Announcing DuckDB 2.0.0 LTS: Quack and client-server support](https://duckdb.org/2026/10/21/announcing-duckdb-200)
4. [Execution Format: Vector, DataChunk and the default of 2,048 tuples](https://duckdb.org/docs/current/internals/vector)
5. [Storage Versions and Format: row groups, compression and ROW_GROUP_SIZE](https://duckdb.org/docs/current/internals/storage)
6. [Indexing: zonemaps, min-max ranges and the effect of ordering](https://duckdb.org/docs/current/guides/performance/indexing)
7. [Pinned revision: DEFAULT_STANDARD_VECTOR_SIZE in vector_size.hpp](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_size.hpp)
8. [Pinned revision: DEFAULT_ROW_GROUP_SIZE and alignment checks in storage_info.hpp](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/storage/storage_info.hpp)
9. [Pinned revision: PhysicalFilter and SelectionVector](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/execution/operator/filter/physical_filter.cpp)
10. [No Memory? No Problem. External Aggregation in DuckDB: morsels, local aggregation and spilling](https://duckdb.org/2024/03/29/external-aggregation)
11. [Conversion between DuckDB and Python: Arrow paths and extra-copy behavior](https://duckdb.org/docs/current/clients/python/conversion)
12. [Pinned revision: the main planning path in client_context.cpp](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/main/client_context.cpp)
13. [Pinned revision: optimization steps in optimizer.cpp](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/optimizer/optimizer.cpp)
14. [Morsel-Driven Parallelism: A NUMA-Aware Query Evaluation Framework for the Many-Core Age](https://db.in.tum.de/~leis/papers/morsels.pdf)

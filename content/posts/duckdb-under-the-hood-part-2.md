---
title: "DuckDB Under the Hood, Part 2: How Columnar Storage, Zonemaps and Compression Avoid Reading Data"
date: 2026-12-29
draft: false
description: "A source-level look at DuckDB columnar storage: zonemaps, per-segment compression, ordered vs random data and Amazon Athena."
tags: ["ai", "agents", "duckdb", "database", "olap", "storage", "architecture"]
images: ["/images/duckdb-under-the-hood-part-2/cover.png"]
cover:
  image: "/images/duckdb-under-the-hood-part-2/cover.png"
  alt: "DuckDB Under the Hood Part 2 cover showing column pruning, zonemaps and compression"
---

The same five-line query from Part 1 returns to the storage layer:

```sql
SELECT c.city, sum(o.amount) AS revenue
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.id
WHERE o.order_date >= DATE '2026-01-01'
GROUP BY c.city;
```

The question is narrower now. How does DuckDB avoid reading the bytes that this query cannot use?

Three answers explain most of the gain:

- **Columnar storage** lets the scan project only the columns that the query needs.
- **Row group statistics**, called **zonemaps**, let the scan skip entire row groups before it reads their column segments.
- **Per-segment compression** shrinks each data segment according to the values inside that segment.

These are three distinct mechanisms. Columnar storage alone does not skip a single row group. A zonemap alone does not avoid reading the columns that survive pruning. Part 2 starts from the physical layout, explains each mechanism with pinned source and figures and verifies the combined effect with a reproducible experiment.

## 1. Row-oriented vs column-oriented: the same data, two layouts

An `orders` row describes one order. It holds an `order_id`, an `order_date`, a `customer_id`, an `amount` and a `city`. A database engine must decide how to place those field values next to each other on disk. That single decision shapes which bytes a query touches.

A **row-oriented** layout stores all fields of one record together, then all fields of the next record. A **column-oriented** layout stores all `order_id` values together, then all `order_date` values together, and so on. Consider four records:

```text
order_id  order_date  customer_id  amount  city
1001      2025-01-01  42           19.99   city-7
1002      2025-01-01  17           42.50   city-2
1003      2025-01-02  42           8.00    city-7
1004      2025-01-02  88           75.25   city-9
```

In a row-oriented file, the bytes appear in record order. A sequential row scan reaches `amount` on row 1003 only after passing `order_id`, `order_date` and `customer_id` for that record. In a column-oriented file, the four `amount` values sit next to each other in one block. A query that only sums `amount` can skip the other four column blocks entirely. The real `orders` table also has a sixth column, `note`, which this small example leaves out.

![The same four records stored row-oriented versus column-oriented, highlighting the three columns used by the query](/images/duckdb-under-the-hood-part-2/F1-row-vs-column.png)

*Figure 1: The same four records under two physical layouts. Orange rows show how a sequential row scan reads whole records. Blue column rows hold the values needed by our running query; grey rows are skipped by projection. Dates use MM-DD notation.*

The tradeoff is symmetric:

| Question | Row-oriented layout | Column-oriented layout |
|---|---|---|
| What sits next to `amount` for row 1001? | The other four fields of that order | The `amount` values of other orders |
| Sequential scan aggregating `amount` | Pass through all five fields of every row | Read only the `amount` column |
| Cost of fetching one complete order by key | One contiguous record read | One value from each column block |
| Typical fit | Transactional lookups and row updates | Scans, aggregations and analytics |

DuckDB is an analytical engine, so it chooses the column-oriented layout. That choice creates a first way to do less work: **column projection**. Before any predicate is evaluated, the scan can ignore every column that the query never mentions.

## 2. From tables to row groups and segments

DuckDB stores a table in a single database file. It divides the table horizontally into **row groups**. In the pinned revision, `DEFAULT_ROW_GROUP_SIZE` is 122,880 rows, and the source enforces that this value is a multiple of `STANDARD_VECTOR_SIZE` (2,048 tuples, the execution batch size from Part 1) at compile time.[1][2] The current documentation also allows a different row group size through `ATTACH ... (ROW_GROUP_SIZE ...)`.[3]

A column-oriented file does not keep one enormous column per table. Inside one row group, DuckDB stores the values of each column in one or more **column segments**. A column can split into multiple segments when a segment reaches its size limit. A separate **validity segment** records which rows hold `NULL`, so a data segment and its validity segment can cover the same rows. DuckDB compresses each segment independently. Each data segment stores its own minimum and maximum values. DuckDB merges those segment statistics into one row-group-level min-max range per column. DuckDB calls this metadata a **zonemap** or a **min-max index**.[5] The scan checks the row-group range first, then checks segment ranges as it advances through a surviving group.[7][15]

That layout creates three different opportunities to do less work:

| Opportunity | Decision made by the scan | What it avoids |
|---|---|---|
| Column projection | Read only the columns in the `SELECT`, `WHERE` and `JOIN` clauses | Bytes from unused columns |
| Zonemap pruning | Skip a row group when its min-max range cannot satisfy the filter | Reading any column segment of that row group |
| Segment compression | Decompress fewer bytes from the segments that remain | Raw-value bytes in surviving segments (fewer bytes fetched and decompressed) |

![DuckDB storage layout from table to row groups, column segments, per-column compression and min-max statistics](/images/duckdb-under-the-hood-part-2/F2-layout.png)

*Figure 2: Row Group 0 of `orders_ordered.duckdb` (Section 6). Blue rows are the columns needed by the running query; grey rows are projected out. Each data segment carries its own compression type and min-max statistics, which merge into the row-group column range. Validity segments store null flags, not min-max.*

You can inspect this layout directly with `PRAGMA storage_info`. In DuckDB 2.0 the table function also accepts `include_segment_info := true` for an extra `segment_info` column with detail on some compression modes.[6]

```sql
SELECT row_group_id, column_name, segment_type, compression, stats, count
FROM pragma_storage_info('orders', include_segment_info := true)
WHERE column_name = 'order_date'
  AND segment_type <> 'VALIDITY'
ORDER BY row_group_id, segment_id;
```

Each returned row describes one data segment. Filtering out `VALIDITY` keeps the result focused on min-max statistics, because validity segments carry null flags instead. Use `count(*)` on the table to get its row count rather than summing `count` across all returned segments.[6]

## 3. Column projection reads only the columns you ask for

Our running query filters on `order_date`, joins on `customer_id` and aggregates `amount`. It never needs `order_id`, `city` or `note` from `orders`.

Figure 3 shows what that means on the four-record example without a filter. A row-oriented scan visits all five fields of every record to reach `amount`. A column-oriented scan visits only the `amount` segment.

![Row scan visiting all fields of every record compared with a column scan visiting only the amount column](/images/duckdb-under-the-hood-part-2/F3-projection.png)

*Figure 3: The same `sum` aggregation over `orders` under two layouts. The row scan touches 20 field values across four records; the column scan touches 4 values in one column segment. Illustrative four-row example with MM-DD dates.*

To isolate the `orders` scan of the running query, the experiment runs a single-table projection query over `orders_ordered.duckdb`. Its `EXPLAIN` output shows the choice:

```text
│ Table: orders_ordered.main.orders       │
│ Type: Sequential Scan                   │
│ Projections: customer_id, amount        │
│ Filters:                                │
│ order_date >= '2026-01-01'::DATE        │
```

The `Projections` line lists the columns that the scan materializes for its parent operator. `order_date` is also used by the scan, but table filters are consumed inside the scan rather than materialized for its parent, so they do not appear in `Projections`. Section 6 shows when its segment still must be read.

Column projection answers one question: **which columns must enter the scan?** It does not answer the next question: **which row groups can the scan ignore completely?**

## 4. What a zonemap actually stores

A **zonemap**, also called a **min-max index** or a **block range index**, is a small piece of metadata attached to the data.[4][5] For one column in one row group, it keeps the minimum value, the maximum value and null flags. It does not store every value in the column, and it does not record where a particular value lives.

That distinction explains why zonemaps help. Without statistics, the engine has no way to know whether a row group contains a matching date. It must read the group's `order_date` segment, decompress it and evaluate the predicate row by row before it can decide to ignore anything. Figure 4 contrasts that baseline with a zonemap check.

![Without statistics every row group must be read, while a zonemap compares the filter against one min-max pair per row group](/images/duckdb-under-the-hood-part-2/F4-what-is-zonemap.png)

*Figure 4: The left panel shows a scan with no statistics, where every row group is read to test the predicate. The right panel shows the real `order_date` zonemaps of RG0, RG9 and RG10 in `orders_ordered.duckdb` against `order_date >= 2026-01-01`. For RG10, dropping the filter means the scan reads the projected `amount` segment without evaluating a date predicate.*

DuckDB creates zonemaps automatically for the columns of general-purpose data types and uses them both for predicate pushdown into scans and for computing aggregations.[4] For the predicate `order_date >= DATE '2026-01-01'`, the engine compares the cutoff against each row group's `[min, max]` range:

- If `max` is before 2026-01-01, no value in the group can match. DuckDB skips the entire row group without reading any of its column segments.
- If `min` is on or after 2026-01-01, every non-null value in the group matches. DuckDB can drop the filter for that group. Our test data has no `NULL` values.
- If `min` is before the cutoff and `max` is on or after it, the range straddles the boundary. DuckDB reads the `order_date` segment and evaluates each row.

The metadata is cheap because it is one pair of boundary values per column per row group, not one index entry per row. The same design sets its limit: a zonemap can rule out a group, but it cannot locate a matching row. The min-max values in Figure 4 come directly from the `stats` field of `PRAGMA storage_info`. Section 5 follows the pinned source that performs this check.

## 5. Zonemap pruning follows the pinned source

**Source checkpoint.** The two C++ excerpts below reproduce the pinned commit. One function walks the filters for a row group, and the other compares a filter against the row-group column statistics.

`RowGroup::CheckZonemap` walks the filters for one row group and asks each column for a pruning result:[7]

```cpp
bool RowGroup::CheckZonemap(optional_ptr<ClientContext> context, ScanFilterInfo &filters, idx_t row_start) {
	auto &filter_list = filters.GetFilterList();
	// new row group - label all filters as up for grabs again
	filters.CheckAllFilters();
	for (idx_t i = 0; i < filter_list.size(); i++) {
		auto &entry = filter_list[i];
		auto &filter = entry.filter;
		const auto &base_column_index = entry.table_column_index;

		FilterPropagateResult prune_result;
		if (base_column_index.IsRowIdColumn()) {
			// the row ids in this row group span exactly [row_start, row_start + count)
			prune_result = CheckRowIdFilter(filter, row_start, row_start + count);
		} else {
			prune_result = GetColumn(base_column_index).CheckZonemap(context, base_column_index, filter);
		}
		if (prune_result == FilterPropagateResult::FILTER_ALWAYS_FALSE ||
		    prune_result == FilterPropagateResult::FILTER_FALSE_OR_NULL) {
			return false;
		}
		if (ExpressionFilter::IsRootNonSelectivityOptionalFilter(filter)) {
			// these are only for pruning, set as always true so we don't execute them
			filters.SetFilterAlwaysTrue(i);
		} else if (prune_result == FilterPropagateResult::FILTER_ALWAYS_TRUE) {
			// filter is always true - no need to check it
			// label the filter as always true so we don't need to check it anymore
			filters.SetFilterAlwaysTrue(i);
		}
	}
	// A single column can rule out the group before we collect statistics for a multi-column predicate.
	return CheckPruningFilters(*this, context, filters.GetPruningFilters(), row_start);
}
```

The `IsRootNonSelectivityOptionalFilter` and `FILTER_ALWAYS_TRUE` branches label a filter as always true so the executor can skip evaluating it later. Both `FILTER_ALWAYS_FALSE` and `FILTER_FALSE_OR_NULL` reject the entire row group, which happens when the predicate cannot match any non-null value in that group. One column can reject the group before any data segment is fetched.

`ColumnData::CheckZonemap` performs the comparison by handing the row-group column statistics to the expression filter:[8]

```cpp
FilterPropagateResult ColumnData::CheckZonemap(optional_ptr<ClientContext> context, const StorageIndex &index,
                                               TableFilter &filter) {
	if (!stats) {
		throw InternalException("ColumnData::CheckZonemap called on a column without stats");
	}
	lock_guard<mutex> l(stats_lock);
	if (index.IsPushdownExtract()) {
		auto child_stats = stats->statistics.PushdownExtract(index.GetChildIndex(0));
		if (!child_stats) {
			return FilterPropagateResult::NO_PRUNING_POSSIBLE;
		}
		auto &expr_filter = ExpressionFilter::GetExpressionFilter(filter, "ColumnData::CheckZonemap");
		return context ? expr_filter.CheckStatistics(*context, *child_stats)
		               : expr_filter.CheckStatistics(*child_stats);
	}
	auto &expr_filter = ExpressionFilter::GetExpressionFilter(filter, "ColumnData::CheckZonemap");
	return context ? expr_filter.CheckStatistics(*context, stats->statistics)
	               : expr_filter.CheckStatistics(stats->statistics);
}
```

Here `stats->statistics` is the row-group-level column zonemap, merged from the column's data segments. The `PushdownExtract` branch handles filters pushed into a child column of a nested type. For our `order_date >= DATE '2026-01-01'` predicate, `CheckStatistics` has three practical effects:

- `FILTER_ALWAYS_FALSE` when the row group maximum is before 2026-01-01, so the engine skips the row group.
- `FILTER_ALWAYS_TRUE` when the row group minimum is on or after 2026-01-01, so the engine drops the filter for that group.
- `NO_PRUNING_POSSIBLE` when the range straddles the boundary, so the engine reads the `order_date` segment and evaluates each row.

![Zonemap check flow from SQL filter through RowGroup::CheckZonemap to segment read or skip](/images/duckdb-under-the-hood-part-2/F5-zonemap-flow.png)

*Figure 5: The engine checks row-group column statistics before it reads a data segment. A single always-false result skips the row group.*

## 6. Verify the effect with a reproducible experiment

The mechanism predicts a concrete difference between ordered and unordered data. The official DuckDB documentation states the same rule: the more ordered a column is, the more value its zonemaps provide and random values are the worst case.[4]

To isolate the scan from the join, the experiment uses a single-table query over the `orders` table from the running example:

```sql
SELECT sum(amount)
FROM orders
WHERE order_date >= DATE '2026-01-01';
```

We build two persistent databases that hold the same 2,457,600 rows in the same six columns. Each table spans 20 default row groups of 122,880 rows. The only difference is the order of `order_date` values:

- `orders_ordered.duckdb` inserts `order_date` in ascending order from 2025-01-01 through 2026-12-31.
- `orders_random.duckdb` draws `order_date` from the same 730-date domain with a deterministic hash expression.

The run uses DuckDB v2.0.1 (Cyanoptera) `8d78114e90`, an Apple M3 host with 8 vCPU and 16 GiB RAM, `threads=8` and `memory_limit='4GB'`. The full script (`experiment/run_experiment.py`) and raw output (`experiment/results.json`) live in the source package.

`EXPLAIN ANALYZE` reports the difference directly:

```text
orders_ordered.duckdb                 orders_random.duckdb
Row Groups Scanned: 10 / 20           Row Groups Scanned: 20 / 20
Data Read:   1.3 MB                   Data Read:   5.2 MB
Projections: amount                   Projections: amount
```

Here is how the three outcomes from Section 5 explain those numbers:

- In the first 10 row groups of the ordered table, the maximum `order_date` is before 2026-01-01. `CheckStatistics` returns `FILTER_ALWAYS_FALSE`, so DuckDB skips those groups.
- In the remaining 10 row groups, the minimum `order_date` is on or after 2026-01-01. `CheckStatistics` returns `FILTER_ALWAYS_TRUE`, so the engine drops the filter and never reads the `order_date` data segment.
- In every row group of the random table, the min-max range spans 2025-01-01 to 2026-12-31. `CheckStatistics` returns `NO_PRUNING_POSSIBLE`, so DuckDB must read every `order_date` segment to find matching rows.

A small comparison against the same aggregation without a `WHERE` clause isolates the cost of evaluating the filter:

```sql
-- Q0: no filter
SELECT sum(amount) FROM orders;

-- Q1: date filter
SELECT sum(amount) FROM orders WHERE order_date >= DATE '2026-01-01';
```

| Query | Ordered table | Random table |
|---|---|---|
| Q0 (no filter) | 20 / 20 groups · 1.3 MB | 20 / 20 groups · 1.8 MB |
| Q1 (date filter) | 10 / 20 groups · 1.3 MB | 20 / 20 groups · 5.2 MB |

On the ordered table, adding the date predicate does not increase `Data Read` at 1.3 MB. The zonemap rejects half the row groups and removes the filter on the other half, so the engine reads only the `amount` segments. On the random table, the same predicate raises `Data Read` from 1.8 MB to 5.2 MB because `NO_PRUNING_POSSIBLE` forces the engine to read the `order_date` segments as well. `Data Read` is reported at whole-block granularity. With DuckDB's 256 KiB default block size (`default_block_size = 262144`)[14], one block can hold pieces of several column segments, so these figures are directional evidence for the mechanism rather than exact column sizes.

![Two independent pruning axes: column projection and row group skipping](/images/duckdb-under-the-hood-part-2/F6-two-axes.png)

*Figure 6: Column projection and zonemap pruning operate on different axes. Axis 1 shows the isolated `orders` scan from Section 3; Axis 2 shows the ordered table's row group check (RG0 to RG9 pruned), with measurements in Figure 7.*

The raw `stats` field from `PRAGMA storage_info` makes the difference visible row group by row group. Here are the `order_date` data segment min-max values in row groups 0, 1 and 2:

| Row group | Ordered `order_date` min-max | Random `order_date` min-max |
|---|---|---|
| 0 | 2025-01-01 to 2025-02-06 | 2025-01-01 to 2026-12-31 |
| 1 | 2025-02-06 to 2025-03-14 | 2025-01-01 to 2026-12-31 |
| 2 | 2025-03-15 to 2025-04-20 | 2025-01-01 to 2026-12-31 |

The predicate cannot match row groups 0, 1 or 2 in the ordered table. In the random table, every row group claims that the full date range is possible, so the engine cannot rule out any of them.

![Measured comparison of ordered and random orders tables: row groups scanned, data read, file size and order_date data codec](/images/duckdb-under-the-hood-part-2/F7-experiment.png)

*Figure 7: Local observation on DuckDB v2.0.1. The row order changes pruning, read volume, file size and the data codec chosen for `order_date`.*

These numbers describe one local run on small local database files with a warm OS page cache. They are reproducible evidence for the mechanism, not a general performance ratio for production tables. DuckDB's own microbenchmark with a `DATETIME` column reports a 2.5× storage size reduction from ordering, and only about 10% query time improvement when the query reads the entire column.[4] That result agrees with our design point: ordering pays off most when a selective filter can skip work.

## 7. Compression adds a third kind of avoidance

Even after projection and pruning, the surviving segments still hold bytes. DuckDB compresses each data segment with an algorithm chosen for the values inside it. Three of the codecs in our experiment show how that choice works:

- **Run-length encoding (`RLE`)** replaces a run of equal values with one value plus a repeat count. Sorted dates produce long runs of the same day, so the ordered `order_date` segment compresses into a short list of `(date, count)` pairs.
- **Bit packing (`BitPacking`)** stores integers at the smallest fixed bit width that fits the values in the segment. When values change from one row to the next, no long runs exist, so bit packing avoids the 32-bit or 64-bit width of a plain integer array. Frame of Reference (FOR) is a related codec that first subtracts the segment minimum and then packs the smaller offsets.
- **`DICT_FSST`** combines dictionary encoding with FSST, a fast static symbol table for strings. Repeated strings such as `city-7` become small integer codes and FSST compresses the unique strings in the dictionary.

![Illustrative examples of RLE, BitPacking and DICT_FSST encoding on sorted dates, random dates and repeated strings](/images/duckdb-under-the-hood-part-2/F8-compression.png)

*Figure 8: Illustrative encoding patterns, not raw file bytes. RLE collapses repeated runs, BitPacking packs changing integers at a narrow width and DICT_FSST replaces repeated strings with small codes. Figure 7 shows the measured `order_date` codec; the full per-column codec table appears below.*

`PRAGMA storage_info` reports a compression type for every segment, so the `compression` column mixes data segments with validity segments. Because none of our rows contain `NULL`, every `VALIDITY` segment uses `Constant` in both databases. The table below isolates the **data segment** codecs:

| Column | Ordered data codec | Random data codec |
|---|---|---|
| `order_date` | `RLE` | `BitPacking` |
| `order_id` | `BitPacking` | `BitPacking` |
| `customer_id` | `BitPacking` | `BitPacking` |
| `city` | `DICT_FSST` | `DICT_FSST` |
| `amount` | `BitPacking` | `BitPacking` |
| `note` | `DICT_FSST` | `DICT_FSST` |

In this experiment, `order_date` is the only column whose data codec changes with row order. The two database files still differ in size: 15.26 MiB for the ordered table and 19.01 MiB for the random table.

DuckDB chooses the compression method per segment, so one column can use different methods across segments or row groups.[3][9] The supported algorithms include Constant Encoding, Run-Length Encoding, Bit Packing, Frame of Reference, Dictionary Encoding, FSST, ALP, Chimp, Patas and Zstd.[9]

Compression applies to persistent databases by default. In-memory instances do not use compression unless the caller enables it with `ATTACH ... (COMPRESS ...)`.[9] The default storage version since DuckDB 2.0 is v2.0.0 (storage version 69), which loads column metadata lazily and enables `DICT_FSST` for strings by default.[3]

Ordering helps twice. First, narrow min-max ranges let the scan skip row groups. Second, sorted or clustered values compress better inside the segments that remain. Both effects reduce the bytes that enter execution, which is why Part 1 placed storage at the bottom of the cost map.

## 8. Boundaries and common misunderstandings

- **A zonemap is not a row locator.** It only says whether a row group *might* contain a match. If the range overlaps the predicate, DuckDB reads the surviving segments and evaluates their rows. The pinned source also checks statistics at segment boundaries through `CheckZonemapSegments`, `CheckZonemapAt` and `CheckSegmentStatistics`, so a segment can still be skipped inside a surviving row group.[7][15] For highly selective point lookups, an **ART index** (Adaptive Radix Tree) is a different mechanism.[4][10]
- **Wrap the filtered column in a function and pruning usually disappears.** The official sorting guide warns that a `WHERE` clause should filter directly on a stored column. Unless the function supplies a specific pruning rule, DuckDB evaluates the expression for each row and cannot skip row groups through a simple min-max check. Use `EXPLAIN ANALYZE` to verify what happens to your query.[11]
- **Random or high-cardinality values defeat narrow ranges.** Inserting random UUIDs spreads values across every row group. Sorted integers work better for selective filters for exactly this reason.[4][11]
- **Small inserts erode locality.** Single-row or small-batch inserts follow insertion time rather than a chosen sort key. Bulk loading or a periodic re-sorting job preserves tight zonemaps.[11]
- **Row group size is a tradeoff.** Smaller row groups can reduce the rows scanned per group, but the engine checks metadata more often. DuckDB recommends a power of two and notes that multithreading is based on row groups.[11]
- **Column projection does not remove the filter column.** A selective `WHERE` clause still needs statistics and sometimes the `order_date` segment itself to identify matching rows.

## 9. Why this matters beyond a local file

This article inspects the in-process file format, not a managed service. Amazon Athena is AWS's serverless interactive analytics service for querying data in Amazon S3 with standard SQL.[12] Athena engine version 3 is based on Trino and Athena now also offers a DuckDB engine in preview.[13] They are different implementations, so do not assume that every DuckDB internal check appears verbatim in Athena. The broader ideas still transfer: remote object storage makes avoided reads especially valuable and columnar files such as Parquet use their own row group and column chunk min-max statistics for the same purpose. We do not benchmark Athena and standalone DuckDB here.

## 10. Next: fewer bytes are only half the story

For the same `orders` table, DuckDB first limits which columns and row groups enter the scan. Those bytes then arrive at the execution layer as 2,048-row vectors. Part 3 asks why computing in batches beats calling a function for each row and what CPU cache has to do with the number 2,048.

---

## References and evidence policy

Documentation and pinned source links were checked on **December 28, 2026**. Current documentation describes current behavior, while pinned commit links make source references reproducible. Local experiment numbers come from the script in the source package and describe that environment only.

1. [Pinned revision: `DEFAULT_ROW_GROUP_SIZE` and vector-size alignment in `storage_info.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/storage/storage_info.hpp)
2. [Pinned revision: `STANDARD_VECTOR_SIZE` in `vector_size.hpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/include/duckdb/common/vector_size.hpp)
3. [DuckDB docs: Storage Versions and Format (v2.0.0, Row Groups, Compression)](https://duckdb.org/docs/2.0/internals/storage)
4. [DuckDB docs: Indexing (Zonemaps, Effect of Ordering, Microbenchmark)](https://duckdb.org/docs/2.0/guides/performance/indexing)
5. [DuckDB blog: Sorting on Insert for Fast Selective Queries](https://duckdb.org/2025/05/14/sorting-for-fast-selective-queries.html)
6. [DuckDB docs: Pragmas (`PRAGMA storage_info`)](https://duckdb.org/docs/2.0/configuration/pragmas)
7. [Pinned revision: `RowGroup::CheckZonemap` and `RowGroup::CheckZonemapSegments` in `row_group.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/table/row_group.cpp#L789-L864)
8. [Pinned revision: `ColumnData::CheckZonemap` in `column_data.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/table/column_data.cpp#L574-L592)
9. [DuckDB docs: Compression Algorithms](https://duckdb.org/docs/2.0/internals/storage#compression)
10. [DuckDB docs: ART Indexes](https://duckdb.org/docs/2.0/guides/performance/indexing#art-indexes)
11. [DuckDB blog: Sorting on Insert for Fast Selective Queries (Best Practices and Additional Techniques)](https://duckdb.org/2025/05/14/sorting-for-fast-selective-queries.html)
12. [Amazon Athena: serverless interactive analytics service for Amazon S3](https://aws.amazon.com/athena/)
13. [Amazon Athena pricing: DuckDB engine preview and Athena engine version 3](https://aws.amazon.com/athena/pricing/)
14. [DuckDB docs: Configuration (`default_block_size`)](https://duckdb.org/docs/2.0/configuration/overview)
15. [Pinned revision: `ColumnData::CheckZonemap` segment-level path and `CheckSegmentStatistics` in `column_data.cpp`](https://github.com/duckdb/duckdb/blob/5b661ff8e667588a116d806a71af2db925c53e12/src/storage/table/column_data.cpp#L509-L572)

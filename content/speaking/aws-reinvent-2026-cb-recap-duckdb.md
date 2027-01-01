---
title: "Seven Days of Logs, One SQL Query"
subtitle: "DuckDB, Amazon Athena, and why the local query is the one to start with"
date: 2026-12-29
event: "AWS re:Invent 2026 re:Cap · CB 解读第一期"
replayUrl: "https://weixin.qq.com/sph/Av6HjeY8f2"
location: "Online · WeChat Channels"
role: "Speaker · DuckDB"
cover: "/images/speaking/aws-reinvent-2026-cb-recap-duckdb/poster.jpg"
tags: ["ai", "agents", "duckdb", "aws", "athena"]
summary: "A 60-minute community recap of re:Invent 2026. I walked through DuckDB from a four-row log example to one SQL query over seven CSV files, then drew the boundary where Amazon Athena takes over."
showTableOfContents: false
showAuthor: false
showRelatedContent: false
showDate: false
---

<div class="talk-hero">
  <img src="/images/speaking/aws-reinvent-2026-cb-recap-duckdb/poster.jpg" alt="Event poster for AWS re:Invent 2026 re:Cap, Community Builders Recap Episode 1 on DuckDB and Amazon Ergo, showing the six participants including Pin Xiong">
</div>

<div class="talk-facts">
  <div><span>Event</span>AWS re:Invent 2026 re:Cap · Community Builders Recap, Episode 1</div>
  <div><span>Date</span>29 December 2026</div>
  <div><span>Format</span>One-hour livestream on WeChat Channels</div>
  <div><span>My part</span>DuckDB walkthrough (05:15–23:00) and CB roundtable</div>
</div>

<div class="talk-links">
  <a href="https://weixin.qq.com/sph/Av6HjeY8f2" target="_blank" rel="noopener">Watch the replay on WeChat Channels ↗</a>
</div>

At re:Invent 2026, AWS announced Amazon Athena powered by DuckDB in public preview. This community recap paired that release with Amazon Ergo: I took the DuckDB half, Ma Yinchen took Ergo, and five of us closed with a roundtable on what these tools change in day-to-day work.

I did not want to lead with a benchmark. DuckDB's speed comes from four specific places where it removes a classic database cost, and the easiest way to see that is to start with four rows of log data.

## What I covered

- **What DuckDB is.** An open-source analytical SQL database that runs in-process, reads CSV, JSON, Parquet and Iceberg directly, and speaks Python, Java, Go and R. The DuckDB Foundation still governs the project; DuckLabs joined AWS in August 2026.
- **Four layers, four savings.** Column storage plus zonemaps skip irrelevant columns and row groups. Vectorized execution handles 2048-row batches with one function call instead of one call per row, and a selection vector filters by row index without copying data. Morsel-driven scheduling hands out 122,880-row groups so idle cores pick up work. Running inside the application process removes sockets, serialization and cross-process copies.
- **Why one machine is often enough.** AWS's observation is that roughly 95% of real queries read under 300 GB, with a median around 100 MB. On stage at re:Invent, DuckDB co-founder Hannes Mühleisen grouped 3 billion Parquet rows in about 2 seconds on a MacBook. Those are stage numbers, not an SLA.
- **Why an agent changes the query infrastructure.** An agent exploring a dataset fires dozens to hundreds of short queries in parallel. Millisecond startup, no root or server setup, direct queries on files, and error messages clear enough for an agent to correct its own SQL matter more than peak throughput.
- **What Athena powered by DuckDB adds.** Serverless SQL over S3 with no cluster to manage, Glue Data Catalog for shared table definitions, Arrow and ADBC for streaming results into pandas, and Iceberg v3 support. AWS reports up to 2x faster queries and up to 50% lower cost on queries above 100 GB. Querying still happens in the cloud; the local file path does not travel with it.

## The walkthrough, start to finish

The first example is four rows of access logs stored as Parquet. To count 5xx responses per day, DuckDB reads only `log_date` and `status` and skips the message column. Four values reach the filter in one batch instead of four separate calls. The filter condition decides which rows survive; batching decides how many values cross between operators at once.

Then the four rows become seven daily CSV files. One query stays in the SQL so a colleague can check the date range, the denominator and the rule:

```sql
SELECT log_date, count(*) AS total,
       countif(status BETWEEN 500 AND 599) AS errors
FROM read_csv('week01/*.csv')
GROUP BY log_date
ORDER BY errors DESC, log_date;
```

`count(*)` keeps days with zero errors in the result, so the error rate still has a denominator. Running the teaching files with DuckDB 2.0.1 gave Tuesday the most errors (18 of 3,600, 0.5%) and Monday the highest error rate (12 of 1,200, 1%). Sorting by error count and sorting by error rate answer different questions.

The next step draws the boundary with Athena. The aggregation rule can carry over, but `week01/*.csv` is a path on my laptop. With the Athena extension installed and authorized in a local DuckDB session, the same session submits the query to an Athena workgroup using the DuckDB engine; Athena reads `s3://my-bucket/week01/*.csv` in the cloud. Before widening the range to a full month, I would run both sides on the same approved sample and check daily totals. A request at 00:15 Beijing time on Tuesday belongs to Monday 16:15 UTC, so a timezone mismatch hides in a weekly total.

I closed with a query over my own re:Invent catalog JSON: 37 distinct documents produced 61 topic assignments because 16 documents belong to more than one topic. A homepage count and a per-topic count are different measures, and naming the columns `assignments` and `documents` keeps that visible.

## The roundtable

Ma Yinchen, Fred Cheung, ChengHan Lin (Scott), Wang Yuanjie and I joined host Lv Zhaobo for four working questions:

- What changed in SQL data analysis when a local DuckDB query can be checked before going to Athena.
- How to triage a 5xx spike after a release when traffic rose at the same time, and when error rate matters more than error count.
- When to run models through Bedrock and when to self-host.
- What evidence a release owner needs before accepting an AI-generated fix and its passing tests.

## Slides and photos

The session replay is on WeChat Channels. Below are the livestream room and two frames from my DuckDB section.

<div class="talk-photos">
  <figure class="talk-photos-wide">
    <img src="/images/speaking/aws-reinvent-2026-cb-recap-duckdb/roundtable-livestream.jpg" alt="Six-video grid from the 29 December 2026 AWS re:Invent re:Cap livestream, with Pin Xiong in the top-left tile and the other five participants around the table">
    <figcaption>The room on 29 December. Six participants on the roundtable after the two technical talks.</figcaption>
  </figure>
  <figure class="talk-photos-wide">
    <img src="/images/speaking/aws-reinvent-2026-cb-recap-duckdb/weekly-report-slide.png" alt="Slide showing one DuckDB SQL query over seven daily CSV log files and the resulting top two days by error count">
    <figcaption>One SQL query over seven CSV files, with error count and error rate kept as separate measures.</figcaption>
  </figure>
  <figure class="talk-photos-wide">
    <img src="/images/speaking/aws-reinvent-2026-cb-recap-duckdb/catalog-count-slide.png" alt="Slide explaining why 37 conference documents produce 61 topic assignments when documents belong to multiple topics">
    <figcaption>37 documents, 61 topic assignments. The same lesson as the log report: name what you count.</figcaption>
  </figure>
</div>

## Related writing

- [DuckDB Under the Hood, Part 1: How a SQL Query Travels from Disk to Results](/posts/duckdb-under-the-hood-part-1/) · the four cost layers in source-level detail.
- [DuckDB Under the Hood, Part 5: Memory Limits, Spill and the Cost of Sharing Data](/posts/duckdb-under-the-hood-part-5/) · where the in-process advantage stops being free.
- [Does Agent Governance Still Matter?](/speaking/aws-ug-agent-governance-roundtable-2026/) · the December AWS User Group roundtable on agent boundaries.

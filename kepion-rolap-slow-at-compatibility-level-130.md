---
name: kepion-rolap-slow-at-compatibility-level-130
description: A Kepion form over a ROLAP partition whose source is a layered SQL view can take 40+ seconds at database compatibility level 130; raising the app database to 160 or higher fixed it (45s to 1.5s) through the newer cardinality estimator, not batch mode
type: reference
classification: public
scope: public
repo: public-knowledge
---

**Symptom:** a Kepion report form over a model with a ROLAP partition (for example the
Reporting model's rule partition in an FP&A template, sourced from a `V_R_Model_*` view)
spins for 40 seconds or more when filtered to a top-level member such as Location = All.
SQL Server shows each SSAS query using almost all CPU and tens of millions of logical
reads, yet the partition's source view on its own returns all its rows in under a second.

**Cause:** SSAS wraps the ROLAP source view in a query that joins it to the parent-child
hierarchy of the Account dimension (unions, OR predicates and a correlated `COUNT_BIG`
per member). The view stacks several `GROUP BY` layers, each followed by
`WHERE [Value] <> 0`, and at compatibility level 130 the optimizer's estimate shrinks at
each layer until it expects about one row. It then picks a nested-loop join and re-runs
the hierarchy branch for every row the view actually returns (hundreds of thousands).
Each part is cheap. The cost comes from repeating the hierarchy branch once per view row.

**Fix that worked:** raise the application database to compatibility level 160 or higher.
Use the highest level that both your SQL Server version and your Kepion version support.

```sql
SELECT name, compatibility_level FROM sys.databases WHERE name = DB_NAME();
ALTER DATABASE [<app database>] SET COMPATIBILITY_LEVEL = 160;  -- undo: = 130
```

In the observed case the same SSAS queries dropped from 41-46 s to 1.3-1.6 s, logical
reads from about 85 million to about 2 million, and the cube returned identical values.

**Why it worked:** the new plans used cardinality estimation model 160 instead of 130 and a
different join strategy. They contained **no batch-mode operators and no adaptive joins**.
Don't credit batch mode until the plan shows it. Batch mode on rowstore (compatibility 150+)
is gated by table-size heuristics and is an Enterprise-edition feature (Developer edition
includes it, Standard does not). It is a further benefit on large tables, not the reason
this case was fixed.

**How to apply:**
- For a slow ROLAP form, read the cached plan before touching data or indexes. Find the
  SSAS query in `sys.dm_exec_query_stats` by a column alias it generates (for example
  `SysCache_V_H_Account_AccountMemberId1_0`), then check the estimated rows on the outer
  input of the top nested-loop join against the view's real row count.
- Check the database compatibility level. Databases restored or upgraded from older
  servers often keep 130 or lower on a newer engine.
- To confirm what helped, read `CardinalityEstimationModelVersion` and count
  `EstimatedExecutionMode="Batch"` operators in the new plan
  (`sys.dm_exec_text_query_plan`; very deep plans can come back NULL from the XML version).
- Indexes rarely help here: every table involved can be small and the view itself is fast.
- `ALTER DATABASE` cannot run inside a transaction, so tools that wrap statements in a
  transaction will refuse it.
- Changing compatibility level changes plans for every query in the database. Test it on a
  copy first, time other heavy forms too, and take it through your normal change and
  review process before applying it to a client or shared environment.

## Microsoft documentation

- [ALTER DATABASE compatibility level](https://learn.microsoft.com/sql/t-sql/statements/alter-database-transact-sql-compatibility-level): what each level changes, including the 130 to 140, 140 to 150 and 150 to 160 differences
- [Cardinality estimation (SQL Server)](https://learn.microsoft.com/sql/relational-databases/performance/cardinality-estimation-sql-server): how the CE model version follows the compatibility level
- [Intelligent query processing](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing): which features each compatibility level enables, and which need Query Store
- [Batch mode on rowstore](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing-details#batch-mode-on-rowstore): requires compatibility 150, uses heuristics, can be turned off with `BATCH_MODE_ON_ROWSTORE`
- [Adaptive joins](https://learn.microsoft.com/sql/relational-databases/performance/joins#adaptive-joins): switch between hash and nested-loop joins at run time, but only when the hash join runs in batch mode
- [Cardinality estimation feedback](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback): compatibility 160, needs Query Store; corrects repeated bad estimates
- [Editions and supported features (SQL Server 2019)](https://learn.microsoft.com/sql/sql-server/editions-and-components-of-sql-server-2019#intelligent-query-processing): batch mode on rowstore and adaptive joins are Enterprise-only

## Evidence and limits

Observed on one Kepion 6.2 FP&A application on SQL Server 2025 Developer edition, with
about 260k rows flowing through the ROLAP view. Timings come from
`sys.dm_exec_query_stats` before and after the change, and plan contents from the cached
plans. The cached plan holds estimates only, so the "hundreds of thousands of repeats"
explanation is inferred from reads per row, not from an actual-rows plan. Whether a given
Kepion version is certified at compatibility level 160 or higher is not established here.
Confirm it with the product team before recommending it to a client.

Related: [[porting-derived-measures-between-olap-engines]]

# Challenge 04: Materialized lake views and the change batch

**[Home](../README.md)** - [Previous Challenge](challenge-03.md) - [Next Challenge](challenge-05.md)

> **17 minutes · session minutes 43–60.** Prerequisite: Challenges 01-03 pass.

## Goal

| Goal | Start | Open | Finish signal |
|---|---|---|---|
| Prove current and historical answers together | Bronze, Silver and Gold portal PASS | `nb_bootcamp_mlv`, then `pl_bootcamp_build` | MLV initial PASS; four change-batch PASS results |

### Two steps, two different states

First create the materialized lake views (MLVs): query results that Fabric
stores and manages. At this first check Chloe is **still Utrecht / Plus**.
Then approve the November file and pipeline. Only after that run should the
results be:

| Question | Before the batch | After the batch |
|---|---|---|
| Who is Chloe now? | Utrecht / Plus | Amsterdam / Premium |
| Which version belongs to O1003 (11 October)? | Utrecht / Plus | Utrecht / Plus |
| Customer-history rows / current customers | 6 / 6 | 8 / 6 |
| Sales lines / units / net sales | 9 / 16 / 516.73 | 9 / 16 / 516.73 |

C007 joins; C002 loses its current row but keeps its history. The story is
about preserving the right customer version, not changing the sales total.

## Prompts

### 1. Create only the MLV notebook

```text
Use spark-cli.
Goal: create only nb_bootcamp_mlv for lh_bootcamp; do not run it.
Confirm Gold portal PASS. Read Silver and spec sections 1 and 7.
Generate NEW %%sql for gold.sales_daily and gold.customer_current only.
Use scripts/prepare-artifacts.py shells --stage mlv.
Validate with fixed checks. Preserve other tables and notebooks.
Show definitions, refresh explanation and write set. Stop for my notebook approval.
After approval save this notebook, give its portal link and stop.
```

Reply `approve` only after checking the two real
`CREATE OR REPLACE MATERIALIZED LAKE VIEW` definitions over Silver,
exact grouping and `ON MISMATCH FAIL` constraints. Native Spark SQL cells use `%%sql` and
`-- Stage: mlv - ...`. No tables or ordinary views in place of MLVs.

Open **nb_bootcamp_mlv** in Fabric: confirm its default `lh_bootcamp`, SQL,
unchanged fixed validator and final check. MLV has **no baseline cell**.
Creation does not run it and does not create the pipeline.

```text
Goal: run only nb_bootcamp_mlv once.
Confirm Gold portal PASS, its binding and no active job.
Stop for my run approval.
On run, execute and monitor this notebook; validate its terminal job status.
Preserve other resources. Give the Fabric run link.
Then stop for my portal check; do not create or run the pipeline.
```

Reply `run`; if submission is unsupported and no job was accepted, use
manual **Run all** instead, never both. After completion open **Fabric >
Monitor > this run > run snapshot > final check cell**.

Read your actual `PASS: bootcamp mlv contract, initial load (fixed read-only checks)`,
both definitions confirmed via `SHOW CREATE MATERIALIZED LAKE VIEW`, and
`bootcamp mlv rows validated: ...`: 7 sales groups and 6 current customers.
The views reconcile every group/value to Silver, not to Gold's star.
Recreating definitions does not prove incremental refresh or unchanged Delta
versions. Save the output; Chloe is still Utrecht / Plus.

### 2. Create and inspect the pipeline

Only after your MLV portal check, paste:

```text
Use spark-cli.
Goal: create pl_bootcamp_build only after all four portal checks pass.
Discover the four existing notebook IDs. Use scripts/prepare-artifacts.py pipeline.
Show serial wiring and exact write set. Stop for my pipeline approval.
After approval create and validate the unscheduled pipeline, give its portal
link and stop. Do not run it or upload changes.
Preserve every notebook and all data.
```

Reply `approve`. In Fabric open **pl_bootcamp_build** and inspect the
existing notebook bindings: Bronze -> Silver -> Gold -> MLV, success-only
dependencies, zero retries, no parallel branches and no schedule.

### 3. Land the file and run once

```text
Goal: land the customer change batch and run pl_bootcamp_build once.
Confirm all four portal checks passed, pipeline wiring is correct,
no job is running and Files/bootcamp/changes/ is empty.
Stop for my go/no-go.
On go, upload data/bootcamp/changes/customer_changes.csv there, verify bytes,
and run this pipeline once. Validate every child's terminal job status.
Preserve notebooks and wiring. Give portal run links and stop.
```

Reply `go` only after inspecting the pipeline and clean preflight; otherwise
`stop`. This is the only planned multi-layer run. It applies the same code
already reviewed and run separately, not new downstream implementations.

Allow about 10-13 minutes on F2 for the serial jobs. While the pipeline
runs, inspect only saved definitions and the graph; do not start another job.

### 4. Inspect the completed build

After the pipeline completes, open **Manage materialized lake views** to show
lineage. Report refresh strategy only when Fabric exposes it. For the live
finish, use the saved fixed-check output and the table above. Do not start a
new Spark session just to run extra queries.

**Optional read-only queries:** If time remains after the jobs finish, open
the lakehouse **SQL analytics endpoint** and select **Refresh** in Explorer
before querying. The endpoint can still show the pre-batch state. Refresh
syncs metadata; it does not rebuild data. If views are not yet visible,
keep the fixed-check output rather than rerunning the pipeline.

**Who is Chloe now?**

```sql
SELECT customer_id, city, loyalty_tier
FROM gold.customer_current
WHERE customer_id = 'C003';
```

**Who was she when O1003 happened?**

```sql
SELECT DISTINCT f.order_id, d.date AS order_date,
       c.city AS city_at_purchase, c.loyalty_tier AS rewards_at_purchase
FROM gold.fact_sales f
JOIN gold.dim_date d ON d.date_key = f.date_key
JOIN gold.dim_customer c ON c.customer_sk = f.customer_sk
WHERE f.order_id = 'O1003';
```

Expect Amsterdam / Premium for the current profile and 11 October 2026,
Utrecht / Plus for the sale. `DISTINCT` shows one order-level answer here;
it does not change the stored one-row-per-order-line fact grain.

**Final acceptance in the portal.** Open every pipeline activity's child
notebook run and final fixed check. Bronze, Silver and Gold also print the
built-by-this-run or already-current result; MLV has no baseline/no-op result.
An output-retrieval failure must not cause another pipeline submission.

## Success criteria

- Actual `PASS: bootcamp mlv contract, initial load (fixed read-only checks)`
  with both view definitions confirmed and lineage inspected; the
  `bootcamp mlv rows validated: ...` line gives the row count of each view.
- `gold.sales_daily`: seven groups reconcile individually, totalling nine
  sales lines, 16 units and 516.73 net sales.
- The change file is uploaded and verified; one approved `pl_bootcamp_build` run
  succeeds and every stage reports
  `PASS: bootcamp <stage> contract, after the customer change batch (fixed read-only checks)`.
- C003 has an expired and a current version (Amsterdam, Premium), C007 one
  current version and C002 no current version but retained history, in both
  `silver.customer_history` and `gold.dim_customer`; `gold.customer_current`
  has six customers.
- Generated code and check output are saved in your notebooks. Tick the
  completed tasks.

## Finish the live build

Stop at the end of the 45-minute build. Record completed stages, actual
output and any pending job ID; an unfinished job is not a PASS.
Stop only sessions or jobs you started.

**Optional next steps:** [Project Osmos](challenge-05.md) in a fresh
approved target, or [semantic model and Fabric IQ](challenge-06.md)
over this completed Gold layer.

## Learning resources

* [Materialized lake views overview](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
* [Create materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view)
* [Data quality in materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/data-quality)
* [Materialized lake view lineage](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/view-lineage)
* [Notebook activity](https://learn.microsoft.com/en-us/fabric/data-factory/notebook-activity)
* [Lakehouse SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint)

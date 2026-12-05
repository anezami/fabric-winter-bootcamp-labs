# Challenge 04: Chloe moves: lake views and the November change

**[Home](../README.md)** - [Previous Challenge](challenge-03.md) - [Next Challenge](challenge-05.md)

> ⏱️ About 17 minutes · **Story so far:** On 2 November Chloe moves to Amsterdam and becomes Premium. Time to see your lakehouse handle it.

## Goal

Add two always-fresh lake views, connect all four notebooks in one pipeline, then let Chloe's move flow through every layer. Her October order must stay a Utrecht, Plus sale.

## Prompts

Paste the prompts one at a time. After each plan, reply `approve`, `change: <what>` or `stop`.

### Build the lake views (07)

```text
07. Build the notebook nb_bootcamp_mlv with two materialized lake views on Silver: daily sales per date, store and channel, and the current version of every customer. Add quality rules that stop the refresh when data looks wrong. Show me only the plan, not the code. Don't run it.
```

Reply `approve`; Copilot can prepare the lake views notebook while Gold runs. Once Gold shows PASS, open `nb_bootcamp_mlv`, pick your existing high concurrency session and select **Run all**. Check the output under the last cell.

### Build the pipeline (08)

```text
08. Create a pipeline pl_bootcamp_build that runs my four notebooks one after the other: Bronze, Silver, Gold, then MLV. Don't schedule it or run it.
```

Reply `approve`, then open `pl_bootcamp_build`. It shows four notebook steps in a row, joined by green "on success" arrows. Don't run it yet.

### Chloe moves (09–10)

```text
09. Chloe has moved! Upload the November customer change file to the "changes" folder of lh_bootcamp. Don't run anything.
```

When Copilot confirms the upload, open `pl_bootcamp_build` and select **Run**. The run takes 10 to 20 minutes, because the pipeline starts its own Spark compute.

> 💡 **While it runs:** predict three answers. How many customer versions after the move? How many current customers? Does total net sales change?
>
> <details><summary>Answers</summary>
>
> 8 customer versions (Chloe's old and new versions, plus Guus), 6 current customers (Guus joins, Bram leaves), and total net sales stays 516.73.
>
> </details>

When all four steps show **Succeeded**, paste prompt 10. Each step runs a notebook whose last cell holds the checks, so four green steps mean four PASS results. To read a step's output anyway: **Monitor** → the pipeline run → the step → **Item snapshots**.

```text
10. Who is Chloe (C003) now, and who was she when she placed order O1003? Query my lakehouse and show me the SQL you used.
```

Optional: in `lh_bootcamp`, select **Manage materialized lake views** to see the lineage.

## Success criteria

- The last cell of `nb_bootcamp_mlv` shows:

```text
gold.sales_daily: materialized lake view definition confirmed
gold.customer_current: materialized lake view definition confirmed
PASS: bootcamp mlv contract, initial load (fixed read-only checks)
bootcamp mlv rows validated: gold.customer_current=6, gold.sales_daily=7, silver.customer_history=6, silver.order_lines=9, silver.orders=7
```

- All four steps of `pl_bootcamp_build` show **Succeeded**.
- Copilot answers that Chloe is now Amsterdam, Premium, and was Utrecht, Plus for O1003 on 11 October 2026.
- The finish line from the story: 8 customer versions, 6 current customers, and sales of 9 / 16 / 516.73, unchanged.

## Learning resources

- [Materialized lake views overview](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)
- [Data quality in materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/data-quality)
- [Notebook activity](https://learn.microsoft.com/en-us/fabric/data-factory/notebook-activity)
- [Lakehouse SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint)

Stuck? See [If something goes wrong](../README.md#if-something-goes-wrong).

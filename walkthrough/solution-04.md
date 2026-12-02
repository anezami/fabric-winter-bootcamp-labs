# Solution 04: Chloe moves: lake views and the November change

**[Home](../README.md)** - [Previous Challenge Solution](solution-03.md)

Duration: 17 minutes

## Prerequisites

The last cell of `nb_bootcamp_gold` showed its PASS lines in [Challenge 03](../challenges/challenge-03.md).

### Task 1: Build the lake views

1. Paste prompt 07:

   ```text
   07. Build the notebook nb_bootcamp_mlv with two materialized lake views on Silver: daily sales per date, store and channel, and the current version of every customer. Add quality rules that stop the refresh when data looks wrong. Show me the plan and the code first. Don't run it.
   ```

2. Copilot shows two `CREATE OR REPLACE MATERIALIZED LAKE VIEW` definitions: `gold.sales_daily` and `gold.customer_current`, each with `ON MISMATCH FAIL` quality rules.
3. Reply `approve`. Copilot saves `nb_bootcamp_mlv` and gives its link.
4. Open it, pick your existing high concurrency session on the **Run** tab and select **Run all**.
5. The last cell shows:

   ```text
   gold.sales_daily: materialized lake view definition confirmed
   gold.customer_current: materialized lake view definition confirmed
   PASS: bootcamp mlv contract, initial load (fixed read-only checks)
   bootcamp mlv rows validated: gold.customer_current=6, gold.sales_daily=7, silver.customer_history=6, silver.order_lines=9, silver.orders=7
   ```

Chloe is still Utrecht, Plus at this point.

### Task 2: Build the pipeline

1. Paste prompt 08:

   ```text
   08. Create a pipeline pl_bootcamp_build that runs my four notebooks one after the other: Bronze, Silver, Gold, then MLV. Don't schedule it or run it.
   ```

2. Copilot asks you to approve only if all four notebooks showed their PASS lines. Reply `approve`.
3. Open `pl_bootcamp_build` from the link. The canvas shows four notebook steps in a row: Bronze → Silver → Gold → MLV, joined by green "on success" arrows. There is no schedule. Don't run it yet.

### Task 3: Chloe moves

1. Paste prompt 09:

   ```text
   09. Chloe has moved! Upload the November customer change file to the "changes" folder of lh_bootcamp. Don't run anything.
   ```

2. Reply `approve`. Copilot uploads `customer_changes.csv` and confirms it arrived byte for byte. In the lakehouse explorer, **Files › bootcamp › changes** now shows the file.
3. Open `pl_bootcamp_build` and select **Run** on the toolbar.
4. Watch the run status under the canvas (**Output** tab). Each step goes from **In progress** to **Succeeded**; the whole run takes about 10 minutes. A failing check fails its step, so four green steps mean four PASS results.

💡 **Prediction answers:** after the move there are **8** customer versions (Chloe's old and new versions, plus Guus), **6** current customers (Guus joins, Bram leaves), and total net sales stays **516.73**.

### Task 4: Ask who Chloe is

1. When all four steps show **Succeeded**, paste prompt 10:

   ```text
   10. Who is Chloe (C003) now, and who was she when she placed order O1003? Query my lakehouse and show me the SQL you used.
   ```

2. Copilot answers: Chloe is now **Amsterdam, Premium**, and for O1003 on 11 October 2026 she was **Utrecht, Plus**.

**Do it yourself instead.** Open `lh_bootcamp`, switch to the **SQL analytics endpoint** (top right), select **Refresh** first, then select **New SQL query**:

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

💡 `DISTINCT` shows one answer per order. The fact table still keeps one row per order line.

### Task 5: Read each step's check output (optional)

1. Open **Monitor** in the left navigation and select the `pl_bootcamp_build` run.
2. Select a notebook step and open **Item snapshots** to see that notebook's output, including its last cell.
3. Each notebook prints `PASS: bootcamp <stage> contract, after the customer change batch (fixed read-only checks)`. Bronze, Silver and Gold also print `PASS: bootcamp <stage> was built or brought to contract by this run`.

The counts after the move:

```text
bootcamp bronze rows validated: bronze.customer_changes_source=3, bronze.customers_current=6, bronze.customers_source=6, bronze.order_lines=9, bronze.orders=7, bronze.products=4, bronze.stores=2
bootcamp silver rows validated: lab_ops.cdf_watermarks=10, silver.customer_history=8, silver.dim_product=4, silver.dim_store=2, silver.order_lines=9, silver.orders=7
bootcamp gold rows validated: gold.dim_customer=8, gold.dim_date=7, gold.dim_product=4, gold.dim_store=2, gold.fact_sales=9, lab_ops.cdf_watermarks=10, silver.customer_history=8, silver.order_lines=9, silver.orders=7
bootcamp mlv rows validated: gold.customer_current=6, gold.sales_daily=7, silver.customer_history=8, silver.order_lines=9, silver.orders=7
```

💡 If you run the pipeline a second time, Bronze, Silver and Gold print `PASS: bootcamp <stage> was already current and the rerun changed nothing`. That's correct too.

Optional: in `lh_bootcamp`, select **Manage materialized lake views** to see the lineage from Silver to the two views.

<details><summary>Deep review (optional, for experienced engineers)</summary>

- Two real `CREATE OR REPLACE MATERIALIZED LAKE VIEW` definitions over Silver, never tables or ordinary views.
- `gold.sales_daily` groups by `date_key`, `store_id` and `channel` with six `ON MISMATCH FAIL` constraints; `gold.customer_current` has one for non-null keys.
- Both reconcile to Silver, not to Gold's star: seven groups, nine lines, 16 units, 516.73 net sales; six current customers.
- The MLV notebook has no baseline cell. Recreating a definition is not proof of incremental refresh; claim that only when Fabric reports it.
- Each generated cell is `%%sql` with a `-- Stage: mlv - ...` header.
- The pipeline is serial: Bronze → Silver → Gold → MLV, success-only links, zero retries, no parallel branches and no schedule.
- After the move: C003 has an expired and a current version, C007 one current version, and C002 no current version but keeps its history, in both `silver.customer_history` and `gold.dim_customer`. All ten watermarks equal their source versions.

</details>

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `TooManyRequestsForCapacity` or HTTP 430 | The shared capacity is busy | Wait a minute, then select Run all again |
| A cell turns red with `AssertionError` | A built-in check found a difference | Paste into Copilot: "The last cell of nb_bootcamp_mlv failed with: <error>. Explain it in plain words and propose a fix." Approve, then Run all again. Never edit the check cells |
| `PATH_NOT_FOUND`, `DELTA_CDC_START_VERSION_AFTER_LATEST`, `UNRESOLVED_COLUMN`, `Failed to decode multipart name`, `DELTA_UNSUPPORTED_SUBQUERY` | A known Spark SQL pitfall; the lab rules know the fix | Paste the error into Copilot and ask for a fix |
| A pipeline step is red | That notebook's check failed | Open the step, paste the error into Copilot, approve the fix, run the pipeline again |
| Chloe still shows as Utrecht after the move | The SQL analytics endpoint hasn't synced yet | Select Refresh in the SQL analytics endpoint and ask again |

You completed challenge 04! 🚀

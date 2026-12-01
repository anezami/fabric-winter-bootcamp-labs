# Solution 03: Gold: link each sale to the right customer version

**[Home](../README.md)** - [Previous Challenge Solution](solution-02.md) - [Next Challenge Solution](solution-04.md)

Duration: 8 minutes

## Prerequisites

The last cell of `nb_bootcamp_silver` showed its PASS lines in [Challenge 02](../challenges/challenge-02.md).

### Task 1: Build the Gold notebook

1. Paste prompt 06:

   ```text
   06. Build the Gold notebook nb_bootcamp_gold: a star schema with one fact row per order line and dimensions for customer, product, store and date. Link every sale to the customer version that was valid on the order date, and read only what changed in Silver. Show me the plan and the code first. Don't run it.
   ```

2. Copilot shows the plan and the SQL cells. The key line is the date-range join: a sale gets the customer version where `order_ts >= valid_from` and `order_ts < valid_to`.
3. Reply `approve`. Copilot saves `nb_bootcamp_gold` and gives its link.

### Task 2: Run Gold in the same session

1. Open the notebook link.
2. On the **Run** tab, pick your existing high concurrency session in the session dropdown.
3. Select **Run all**.
4. The last cell shows:

   ```text
   PASS: bootcamp gold contract, initial load (fixed read-only checks)
   bootcamp gold rows validated: gold.dim_customer=6, gold.dim_date=7, gold.dim_product=4, gold.dim_store=2, gold.fact_sales=9, lab_ops.cdf_watermarks=10, silver.customer_history=6, silver.order_lines=9, silver.orders=7
   PASS: bootcamp gold was built or brought to contract by this run
   ```

💡 `lab_ops.cdf_watermarks=10` now: Silver's five bookmarks plus Gold's five.

### Task 3: Look at the star schema

Refresh **Tables** and open **gold**:

| Table | What it holds |
|---|---|
| `gold.fact_sales` | Nine sales lines: 16 units, 516.73 net sales |
| `gold.dim_customer` | Every customer version, keyed on `customer_sk` |
| `gold.dim_product` | Four products |
| `gold.dim_store` | Two stores |
| `gold.dim_date` | Seven days, 10 to 16 October 2026 |

Order O1003 has `customer_sk` of Chloe's Utrecht, Plus version.

<details><summary>Deep review (optional, for experienced engineers)</summary>

- Each generated cell is `%%sql` with a `-- Stage: gold - ...` header.
- It uses Silver `table_changes()` from each watermark + 1 to find changed keys, ignores `update_preimage`, and uses current Silver rows to assemble affected facts and dates. It never reads Bronze and has no Silver or MLV code.
- Every MERGE source is inline in `USING (...)`; `dim_customer` is keyed on `customer_sk`. Stable keys everywhere, so a rerun commits nothing. No `mergeSchema`.
- `fact_sales` recomputes only touched orders, joins the version valid at `order_ts` (`o.order_ts >= c.valid_from AND o.order_ts < c.valid_to`), and removes deleted lines with `WHEN NOT MATCHED BY SOURCE` limited to the touched orders through an array session variable. It never deletes unrelated facts.
- Net amount is `quantity * unit_price * (1 - discount)`, rounded HALF_UP to two decimals per line.
- `dim_date` adds only missing days and covers 2026-10-10 to 2026-10-16.
- Gold tables and columns carry comments.
- Each watermark advances only after its target write.

</details>

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `TooManyRequestsForCapacity` or HTTP 430 | The shared capacity is busy | Wait a minute, then select Run all again |
| A cell turns red with `AssertionError` | A built-in check found a difference | Paste into Copilot: "The last cell of nb_bootcamp_gold failed with: <error>. Explain it in plain words and propose a fix." Approve, then Run all again. Never edit the check cells |
| `PATH_NOT_FOUND`, `DELTA_CDC_START_VERSION_AFTER_LATEST`, `UNRESOLVED_COLUMN`, `Failed to decode multipart name`, `DELTA_UNSUPPORTED_SUBQUERY` | A known Spark SQL pitfall; the lab rules know the fix | Paste the error into Copilot and ask for a fix |

You completed challenge 03! 🚀

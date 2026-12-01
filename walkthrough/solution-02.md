# Solution 02: Silver: keep every customer version

**[Home](../README.md)** - [Previous Challenge Solution](solution-01.md) - [Next Challenge Solution](solution-03.md)

Duration: 7 minutes

## Prerequisites

The last cell of `nb_bootcamp_bronze` showed its PASS lines in [Challenge 01](../challenges/challenge-01.md).

### Task 1: Build the Silver notebook

1. Paste prompt 05:

   ```text
   05. Build the Silver notebook nb_bootcamp_silver. Read only what changed in Bronze, give every column its proper type and keep a dated history of every customer version, so a move never overwrites the past. Recommend how to create the customer key and explain the alternative. Show me the plan and the code first. Don't run it.
   ```

2. Copilot shows the plan and the SQL cells. It also explains two ways to create the customer key:
   - **Option A (recommended):** a hash of the customer ID and the start date, `xxhash64(customer_id, valid_from)`. The same version always gets the same key, even if you rebuild.
   - **Option B:** the highest existing key plus a row number. Shorter numbers, but they depend on the order in which changes arrive.
3. Reply `approve` for option A. Ask "why?" first if you like, or reply `change: use option B`.
4. Copilot saves `nb_bootcamp_silver` and gives its link.

### Task 2: Run Silver in the same session

1. Open the notebook link.
2. On the **Run** tab, open the session dropdown and pick your existing high concurrency session (the one Bronze started).
3. Select **Run all**. It starts right away because the session is already running.
4. The last cell shows:

   ```text
   PASS: bootcamp silver contract, initial load (fixed read-only checks)
   bootcamp silver rows validated: lab_ops.cdf_watermarks=5, silver.customer_history=6, silver.dim_product=4, silver.dim_store=2, silver.order_lines=9, silver.orders=7
   PASS: bootcamp silver was built or brought to contract by this run
   ```

💡 The watermark table `lab_ops.cdf_watermarks` is Silver's bookmark. It holds one row per Bronze table: the last change version Silver processed.

### Task 3: Look at the tables

Refresh **Tables** in the lakehouse explorer and open **silver** and **lab_ops**:

| Table | What it holds |
|---|---|
| `silver.customer_history` | Six customer versions, each with `valid_from`, `valid_to` and `is_current` |
| `silver.dim_product` | Four products with typed prices |
| `silver.dim_store` | Two stores |
| `silver.orders` | Seven orders with a real timestamp |
| `silver.order_lines` | Nine lines with typed quantity, price and discount |
| `lab_ops.cdf_watermarks` | Five bookmarks, one per Bronze source |

Chloe (C003) has exactly one version: Utrecht, Plus, valid from 1 January 2026 until `9999-12-31` (meaning "still valid").

<details><summary>Deep review (optional, for experienced engineers)</summary>

- Each generated cell is `%%sql` with a `-- Stage: silver - ...` header.
- It reads only Bronze through `table_changes()` from each watermark + 1, writes only `silver` and its five `lab_ops.cdf_watermarks` rows, and advances each watermark only after its target write.
- Each target cell reads its `(source_table, target_table)` row directly from `lab_ops.cdf_watermarks` into a session variable, then reads the Bronze upper bound in a separate statement. Never through a temporary view (`Failed to decode multipart name`).
- It ignores `update_preimage` and keeps the latest change per key by commit version.
- Types: prices DECIMAL(18,2), discount DECIMAL(6,4), `line_number` and `quantity` INT, `order_ts` TIMESTAMP.
- Every MERGE source is inline in `USING (...)` and uses the table's stable key, so a rerun commits nothing. No `mergeSchema`.
- SCD2: a MERGE closes the current version, then an INSERT opens the new one; `valid_from`/`valid_to` come from `effective_at`; validity is `[valid_from, valid_to)`; an open version ends at `9999-12-31`.
- Null or duplicate keys are checked before a watermark moves. A zero watermark is only for the first load; a missing watermark on an existing target is an error.
- No Gold or MLV code in any cell. Fixed cells are unchanged.

</details>

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `TooManyRequestsForCapacity` or HTTP 430 | The shared capacity is busy | Wait a minute, then select Run all again |
| A cell turns red with `AssertionError` | A built-in check found a difference | Paste into Copilot: "The last cell of nb_bootcamp_silver failed with: <error>. Explain it in plain words and propose a fix." Approve, then Run all again. Never edit the check cells |
| `PATH_NOT_FOUND`, `DELTA_CDC_START_VERSION_AFTER_LATEST`, `UNRESOLVED_COLUMN`, `Failed to decode multipart name`, `DELTA_UNSUPPORTED_SUBQUERY` | A known Spark SQL pitfall; the lab rules know the fix | Paste the error into Copilot and ask for a fix |

You completed challenge 02! 🚀

# Solution 01: Create the lakehouse and Bronze

**[Home](../README.md)** - [Previous Challenge Solution](solution-00.md) - [Next Challenge Solution](solution-02.md)

Duration: 13 minutes

## Prerequisites

You completed [Challenge 00](../challenges/challenge-00.md): Copilot confirmed your account, an empty workspace and an active capacity.

### Task 1: Create the lakehouse

1. Paste prompt 03 with your workspace name:

   ```text
   03. My Fabric workspace is "<your workspace name>". Create a lakehouse called lh_bootcamp with schemas turned on, upload the five starter CSV files and add an empty "changes" folder for later. Show me your plan first.
   ```

2. Copilot shows a short plan: it checks your account and workspace once more, creates `lh_bootcamp` with schemas on, uploads `customers.csv`, `products.csv`, `stores.csv`, `orders.csv` and `order_lines.csv`, checks that each file arrived byte for byte, and creates an empty `changes` folder. No notebooks or tables yet.
3. Reply `approve`. Copilot works for a minute and reports what it created.
4. In Fabric, open your workspace and select **lh_bootcamp**. In the lakehouse explorer on the left:
   - **Files › bootcamp › initial** shows the five CSV files.
   - **Files › bootcamp › changes** exists and is empty.
   - **Tables** shows a `dbo` folder. That means schemas are turned on.

💡 The November change file stays on your laptop until Challenge 04.

### Task 2: Build the Bronze notebook

1. Paste prompt 04:

   ```text
   04. Build the Bronze notebook nb_bootcamp_bronze. Load the five CSV files into Bronze tables exactly as they arrive (every value stays text) and add three audit columns: load time, source file and batch ID. Show me the plan and the code first. Don't run it.
   ```

2. Copilot shows the plan and the SQL cells: one table per file, every column as text, plus `_ingested_at`, `_source_file` and `_batch_id`. It also prepares an empty table for the change file and a `customers_current` table.
3. Reply `approve`. Copilot saves `nb_bootcamp_bronze` and gives its link.

### Task 3: Run Bronze in a high concurrency session

1. Open the notebook link. The notebook shows its default lakehouse `lh_bootcamp` on the left.
2. Select the **Run** tab. Open the session dropdown (it shows **Standard**) and select **New high concurrency session**.
3. Select **Run all**. The first Spark start can take a few minutes on a small capacity.
4. Scroll to the last cell. When it finishes, it shows:

   ```text
   PASS: bootcamp bronze contract, initial load (fixed read-only checks)
   bootcamp bronze rows validated: bronze.customers_current=6, bronze.customers_source=6, bronze.order_lines=9, bronze.orders=7, bronze.products=4, bronze.stores=2
   PASS: bootcamp bronze was built or brought to contract by this run
   ```

💡 If you select **Run all** a second time, the last line reads `PASS: bootcamp bronze was already current and the rerun changed nothing`. That's correct too.

### Task 4: Look at the tables

In the lakehouse explorer, refresh **Tables** and open **bronze**. You see seven tables:

| Table | What it holds |
|---|---|
| `customers_source` | The six customers, exactly as in the file |
| `products` | Four products |
| `stores` | Two stores |
| `orders` | Seven orders |
| `order_lines` | Nine order lines |
| `customer_changes_source` | Empty until Challenge 04 |
| `customers_current` | The current state of each customer (six now) |

Every table also has `_ingested_at`, `_source_file` and `_batch_id`.

<details><summary>Deep review (optional, for experienced engineers)</summary>

- Raw columns stay STRING; the audit columns are `_ingested_at` (TIMESTAMP), `_source_file` (clean path, `regexp_replace(input_file_name(), '[?].*$', '')`) and `_batch_id` (one `uuid()` session variable per run).
- Change data feed is enabled when each table is created, never by a later `ALTER`.
- Raw tables use `CREATE TABLE IF NOT EXISTS ... AS SELECT` from a CSV temporary view and are never rewritten.
- `customer_changes_source` loads once with `INSERT ... WHERE NOT EXISTS`.
- `customers_current` uses a keyed MERGE; for a `D` event it first stamps `effective_at` on the row, then removes it with a second `MERGE ... WHEN MATCHED THEN DELETE`.
- Every MERGE source is inline in `USING (...)`, never a temporary view over a Delta table.
- No `mergeSchema` or schema auto-merge; no extra cleansing; no Silver or Gold code.
- The `USING csv` view over the empty changes folder declares all seven columns as `STRING`, in the change file's header order. A list of names alone fails.
- Each generated cell is `%%sql` and starts with `-- Stage: bronze - ...`. The description, validator, baseline and check cells are unchanged.

</details>

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| Copilot can't find your workspace | Wrong account or name | Run `az account show`, sign in again with `az login`, check the name with the instructor |
| The first Spark start takes a few minutes | Fabric is starting compute | Normal once; later notebooks reuse the session |
| `TooManyRequestsForCapacity` or HTTP 430 | The shared capacity is busy | Wait a minute, then select Run all again |
| A cell turns red with `AssertionError` | A built-in check found a difference | Paste into Copilot: "The last cell of nb_bootcamp_bronze failed with: <error>. Explain it in plain words and propose a fix." Approve, then Run all again. Never edit the check cells |
| `PATH_NOT_FOUND`, `UNRESOLVED_COLUMN`, `Failed to decode multipart name`, `DELTA_UNSUPPORTED_SUBQUERY` | A known Spark SQL pitfall; the lab rules know the fix | Paste the error into Copilot and ask for a fix |

You completed challenge 01! 🚀

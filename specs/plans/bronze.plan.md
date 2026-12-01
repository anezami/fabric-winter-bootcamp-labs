# Bronze plan (Challenge 01, part 2)

Sources: spec sections 3 and 4. Status: design only. The cells are generated
at the Bronze prompt, which then stops at Decision 2.

## Engine

- Notebook: `nb_bootcamp_bronze`, bound to `lh_bootcamp`.
- Language: native Spark SQL `%%sql` cells, each with a
  `-- Stage: bronze - ...` header.
- Execution: one RunNotebook job after code approval.

## Tables

All tables are Delta in schema `bronze`, with CDF enabled at creation.

| Table | Grain / key | Source | Write pattern |
|---|---|---|---|
| `customers_source` | one row per CSV row (`customer_id`) | `initial/customers.csv` | `CREATE TABLE IF NOT EXISTS ... AS SELECT`, once |
| `products` | `product_id` | `initial/products.csv` | same |
| `stores` | `store_id` | `initial/stores.csv` | same |
| `orders` | `order_id` | `initial/orders.csv` | same |
| `order_lines` | `order_id`, `line_number` | `initial/order_lines.csv` | same |
| `customer_changes_source` | one row per change event | `changes/` folder (empty in Challenge 01) | created empty; `INSERT ... WHERE NOT EXISTS` |
| `customers_current` | `customer_id` | `customers_source` plus the events | created once; keyed MERGE with an inline `USING (...)` |

Columns:
- Source columns stay STRING. The only cleansing is: trim, turn empty strings
  into null, and drop rows that are entirely null.
- Audit columns:
  - `_ingested_at` TIMESTAMP
  - `_source_file` STRING, set to
    `regexp_replace(input_file_name(), '[?].*$', '')`
  - `_batch_id` STRING, taken from the `v_batch_id` (`uuid()`) session
    variable

## Stages

1. Create schema `bronze` if needed, and declare the run's batch ID.
2. Create temporary CSV views over the five initial files (with header row,
   all columns strings) and over the `changes/` folder (explicit columns).
3. Create the five raw tables, once, with audit columns and CDF.
4. Create `customer_changes_source` empty, then insert only new events.
   Challenge 01 inserts 0 rows.
5. Create `customers_current` once, then apply the events with keyed MERGEs.
   `U` updates, `I` inserts, and `D` stamps `effective_at` before a second
   MERGE deletes the row. Challenge 01 commits nothing here.

## Replay safety

Each write commits only when something is missing or differs, so a rerun
commits nothing. There is no `mergeSchema`, no schema evolution, and no reset
of properties.

## Run and evidence

After approval:
1. Replace only the placeholder cell, then read the notebook back.
2. Confirm that no job is running.
3. Submit RunNotebook once and poll every 10-30 seconds.
4. Record the job ID, the status and the actual fixed-check output.
5. Stop at Decision 3.

## Risks

- **Cold start:** F2 Spark may take several minutes to start.
- **Runtime 2.0 limits:**
  - A MERGE whose source is a temporary view over Delta fails, so write the
    source inline.
  - A `DELETE` condition cannot contain a subquery.
- **Output retrieval:** the Jobs API returns status only. Read the printed
  check lines from the run's driver log or its Fabric run snapshot. Never
  claim PASS without seeing the actual lines.

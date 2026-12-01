# Bronze plan (Challenge 01, part 2)

Sources: spec sections 3 and 4. Status: design only. The cells are generated
at the Bronze prompt, which then stops for notebook creation approval.

## Engine

- Notebook: `nb_bootcamp_bronze`, bound to `lh_bootcamp`.
- Language: native Spark SQL `%%sql` cells, each with a
  `-- Stage: bronze - ...` header.
- Execution: one RunNotebook job after separate `run` approval.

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

1. After the fixed baseline, create schema `bronze` if needed and declare
   the run's batch ID.
2. Create temporary CSV views over the five initial files (with header row,
   all columns strings). For `changes/`, declare all seven columns as
   `STRING` in [CSV header order](../../data/bootcamp/changes/customer_changes.csv)
   before `USING csv`. This lets the view read the empty folder without
   trying to infer its schema.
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

1. After notebook approval, use `scripts/prepare-artifacts.py shells --stage bronze`,
   replace only the placeholder and create the reviewed notebook. Read back
   its binding and fixed cells, give the portal link, and stop.
2. The participant inspects the notebook and separately approves `run`.
3. Check there is no active job; submit only Bronze once and monitor it.
   If submission is unsupported and no job was accepted, use manual **Run all**
   instead, never both.
4. Report terminal status and the run link. The participant inspects the
   actual PASS lines and row counts in the portal before starting Challenge 02.

## Risks

- **Cold start:** F2 Spark may take several minutes to start.
- **Runtime 2.0 limits:**
  - A MERGE whose source is a temporary view over Delta fails, so write the
    source inline.
  - A `DELETE` condition cannot contain a subquery.
- **Output retrieval:** the Jobs API returns status only. Read the printed
  check lines from the run's driver log or its Fabric run snapshot. Never
  claim PASS without seeing the actual lines.

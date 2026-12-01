# Silver plan (Challenge 02)

**Engine and dependency:** native Spark SQL in `nb_bootcamp_silver`, bound to
`lh_bootcamp`. Start after the Bronze portal PASS. The implementation reads
only the following Bronze change feeds, not CSVs or Bronze snapshots.

| Bronze feed | Silver target | Grain / stable key |
|---|---|---|
| `bronze.products` | `silver.dim_product` | One product per `product_id` |
| `bronze.stores` | `silver.dim_store` | One store per `store_id` |
| `bronze.orders` | `silver.orders` | One order per `order_id` |
| `bronze.order_lines` | `silver.order_lines` | One line per `(order_id, line_number)` |
| `bronze.customers_current` | `silver.customer_history` | One version per `(customer_id, valid_from)`; unique BIGINT `customer_sk` |

**Keys:** recommend `xxhash64(customer_id, valid_from)` with a UTC timestamp:
the same version gets the same key even on a rebuild. A hash is not a
uniqueness guarantee; check for null or duplicate keys before bookmarking the
history write. Alternative: `COALESCE(MAX(customer_sk), 0) + row_number()`
over only missing versions, ordered by `(customer_id, valid_from)`. That gives compact
keys but depends on batch order and a single writer.

**Steps and write set on a separately approved run:**

1. After the fixed baseline, create the `silver` and `lab_ops` schemas and
   `lab_ops.cdf_watermarks` if absent. Own only the five source/target pairs
   above. Create each target as Delta with CDF enabled on first use.
   The approved Silver SQL quotes the watermark schema and table separately:
   `` `lab_ops`.`cdf_watermarks` ``. The previous run reported a multipart-name
   decoding error for `lab_ops` in the products cell; only a new run can
   establish whether quoting resolves it.
2. Read each pair from its saved version + 1 (zero for a new target) through
   the latest Bronze change version. Show the bounds. Ignore `update_preimage`
   and rank the remaining events by commit version within the stable key.
3. MERGE the four typed tables: delete on a delete, update only differences,
   insert missing rows. Cast prices to DECIMAL(18,2), discount to DECIMAL(6,4),
   line number and quantity to INT, and order time to TIMESTAMP.
4. For history, close the current version on update/delete at `effective_at`
   without changing its original attributes, key or source version. Insert a
   missing non-delete version with the event's commit version and open end
   `9999-12-31 00:00:00`. Each version covers `[valid_from, valid_to)`.
5. Advance each pair **after** its target succeeds; both history writes and
   the key check precede its watermark. Then run the unchanged final check.
   Initial expectation: 4 products, 2 stores, 7 orders, 9 lines, 6 history
   rows (all current), and 5 Silver watermark rows.

**Risks and replay:** the exercise has one business event per affected
customer per batch. For the stamp-then-delete, rank before excluding deletes
from the insert. An existing target without a bookmark (even an empty one),
a bookmark without a target, a bad bookmark or unavailable CDF history must
stop the run. Do not recover by resetting state. With no new changes, write
no Delta commits. No other layer, file or pipeline is in scope.

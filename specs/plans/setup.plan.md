# Setup plan (Challenge 01, part 1)

Sources: [spec section 1](../bootcamp-lakehouse.spec.md#1-authoring-and-execution)
and [Challenge 01 setup](../../challenges/challenge-01.md#1-set-up-the-lakehouse).

## Confirm the target (read-only)

Confirm the signed-in identity and its access to the assigned empty
workspace. Check that its assigned Fabric capacity is active; sharing is fine.
Show the participant the target and proposed `lh_bootcamp` before setup approval.
Keep actual IDs and preflight evidence in ignored `out/` files.

## Engine

- Fabric REST (`api.fabric.microsoft.com`). Every call, including polls,
  carries the `x-ms-fabric-skill: spark-cli` header.
- OneLake DFS uses the storage token audience.
- The signed-in CLI identity supplies tokens at runtime. They stay in
  memory and are never printed or saved.
- Setup starts no Spark.

## Write set (exactly)

| # | Remote write | Verification |
|---|---|---|
| W1 | Lakehouse `lh_bootcamp` with `creationPayload.enableSchemas=true`. Fabric adds its SQL analytics endpoint automatically. | Operation Succeeded; `properties.defaultSchema` present |
| W2 | Folders `Files/bootcamp/initial/` and `Files/bootcamp/changes/` (the latter stays empty) | Directory listing |
| W3 | `customers.csv`, `products.csv`, `stores.csv`, `orders.csv` and `order_lines.csv` in `Files/bootcamp/initial/` | Read back; size and SHA-256 equal the committed bytes |

Local only: keep the upload bytes and `bootcamp-setup.json` in `out\`.

Excluded:
- Spark sessions
- notebook and pipeline creation, runs and schedules
- tables
- `customer_changes.csv` (Challenge 04)
- permissions, capacities and other workspaces

## Steps

1. Immediately before W1, recheck the approved identity, the empty workspace
   and its active Fabric capacity assignment. Stop if any check fails.
2. W1, then verify schema support.
3. W2 and W3, then verify every byte.
4. Save `out\bootcamp-setup.json` and stop for inspection of the lakehouse
   and files. Only the separate Bronze prompt starts notebook creation.

## Risks

- **Long-running operations:** capture the `Location` and operation ID, then
  poll. Never resubmit an accepted create. After an uncertain response, list
  items before retrying.
- **Schemas disabled on the lakehouse:** stop; do not substitute another
  lakehouse.
- **Line endings:** `core.autocrlf` gives the working tree CRLF copies. The
  plan uploads the committed LF bytes (520, 253, 107, 326 and 295 bytes) and
  verifies against those bytes.
- **Conflicts** (an unexpected item or a mismatched file): stop and ask.
  Never overwrite, delete or reset.
- **Time:** setup and the cold Bronze start share Challenge 01's 13 minutes.

# Setup plan (Challenge 01, part 1)

Sources: spec section 1 and `labs/bootcamp/setup.md` steps 1-4.

## Confirm the target (read-only)

Confirm the signed-in identity and its access to the assigned empty
workspace. Check that the assigned F2 is active and dedicated to that
workspace. Show the participant the target and proposed `lh_bootcamp` before
Decision 1. Keep actual IDs and preflight evidence in ignored `out/` files.

## Engine

- Fabric REST (`api.fabric.microsoft.com`). Every call, including polls,
  carries the `x-ms-fabric-skill: spark-cli` header.
- OneLake DFS uses the storage token audience.
- The signed-in CLI identity supplies tokens at runtime. They stay in
  memory and are never printed or saved.
- `labs/bootcamp/prepare-artifacts.py` builds the shells and the pipeline
  payload locally.
- Setup starts no Spark.

## Write set (exactly)

| # | Remote write | Verification |
|---|---|---|
| W1 | Lakehouse `lh_bootcamp` with `creationPayload.enableSchemas=true`. Fabric adds its SQL analytics endpoint automatically. | Operation Succeeded; `properties.defaultSchema` present |
| W2 | Folders `Files/bootcamp/initial/` and `Files/bootcamp/changes/` (the latter stays empty) | Directory listing |
| W3 | `customers.csv`, `products.csv`, `stores.csv`, `orders.csv` and `order_lines.csv` in `Files/bootcamp/initial/` | Read back; size and SHA-256 equal the committed bytes |
| W4 | Notebooks `nb_bootcamp_bronze`, `nb_bootcamp_silver`, `nb_bootcamp_gold` and `nb_bootcamp_mlv`, from `out\bootcamp-shells` | `getDefinition` (see W4 checks below) |
| W5 | DataPipeline `pl_bootcamp_build`, from `out\bootcamp-pipeline` | `getDefinition` (see W5 checks below) |

W4 checks: the `lh_bootcamp` binding; description, validator, baseline,
placeholder and check cells in order; fixed cells byte-equal to the local
shell; layer isolation.

W5 checks: Bronze -> Silver -> Gold -> MLV; success-only dependencies;
0 retries; unscheduled.

Local only: `out\` holds the shells, the pipeline payload, the upload bytes,
`bootcamp-notebook-ids.json` and `bootcamp-setup.json`.

Excluded:
- Spark sessions
- notebook or pipeline runs, and schedules
- tables
- `customer_changes.csv` (Challenge 04)
- permissions, capacities and other workspaces

## Steps

1. Immediately before W1, recheck the approved identity, the empty workspace
   and its dedicated active F2. Stop if the target doesn't meet these conditions.
2. W1, then verify schema support.
3. W2 and W3, then verify every byte.
4. Build the shells, then W4. Read each notebook back and save
   `out\bootcamp-notebook-ids.json`.
5. Build the pipeline, then W5. Read it back.
6. At the setup checkpoint, save `out\bootcamp-setup.json` and stop.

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

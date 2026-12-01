# Silver tasks (Challenge 02)

- [x] 1. Confirm the Bronze run's fixed PASS and inspect the five Bronze CDF inputs.
- [x] 2. Review the Silver plan, proposed SQL, key strategy and exact write set.
- [x] 3. On notebook approval only, generate the Silver shell with `scripts/prepare-artifacts.py shells --stage silver`; replace only its placeholder. Save `nb_bootcamp_silver` and verify its cells and lakehouse binding. Give its portal link and stop.
- [x] 4. After portal inspection and separate `run` approval, check for an active job and run only Silver once if idle. The manual session finished before the quoted version was submitted.
- [ ] 5. Record the terminal job and version ranges. Inspect the actual fixed PASS lines and row counts in the portal; stop on a failure.

The quoted version failed on 2026-12-01 after 36 seconds. Fabric reported
`System_Cancelled_Session_Statements_Failed`; the specific statement was not
confirmed. No Silver PASS, row counts or consumed version ranges were verified.
The run receipt and terminal status are under `out/silver-shell-creation/`.

**Correction pending:** Spark history shows the quoted watermark DDL and
bookmark view creation completed. No product write was recorded. OneLake
contained no Silver target tables, and the watermark table had no data files.
The revised cells read bookmarks directly, without the view. Review those
cells before saving the replacement notebook in place; inspect it in Fabric
before approving a new run. Step 5 stays open until the fixed checks pass.

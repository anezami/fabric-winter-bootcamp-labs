# Optional: replay the lakehouse build with Project Osmos

**After the session · untimed; not part of the 45-minute follow-along**

The bootcamp live path has Copilot generate and execute new code, then proves
outputs with unchanged stage checks. Only Osmos is demo-only during the hour.
Use the public `project-osmos` skill to ask Project Osmos to perform
the same build as one end-to-end task. This is a separate run in the assigned
workspace; never run it concurrently with pipeline or individual notebook
writers. Do not overwrite the completed live build. For a separate replay,
ask the facilitator to assign a fresh empty workspace with its dedicated
active capacity; do not create or reassign a workspace yourself. Confirm that
new target explicitly, then run only the
[Lab 1 setup prompt](01-bronze.md): create `lh_bootcamp`, stage the CSVs and
create the empty changes folder only. Skip the Bronze prompt. Do not delete
or reset the completed build.

Before starting, confirm the participant workspace and isolated `lh_bootcamp`,
active Fabric capacity, the five initial CSVs in OneLake, and the public
[`microsoft/project-osmos`](https://github.com/microsoft/project-osmos)
installation. Use the same `specs/bootcamp-lakehouse.spec.md`; do not ask
Osmos to inspect `solution/` or `facilitator/`, and do not include credentials.

Submit one task with this scope. It follows the
[recommended outcome pattern](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices):
goal, sources, transformations, outputs, validation and constraints.

```text
Use project-osmos.
Goal: build the isolated Zava sales lakehouse in my assigned workspace and
lh_bootcamp, following specs/bootcamp-lakehouse.spec.md.
Read the CSVs in Files/bootcamp/initial/ and, after the first build, land and
read data/bootcamp/changes/customer_changes.csv in Files/bootcamp/changes/.
Apply raw Bronze with CDF; typed Silver with SCD2 customer history fed by
Bronze CDF; a documented Gold star maintained from Silver CDF and current
Silver rows.
Create or update the Bronze, Silver, Gold and lab_ops tables, and
gold.sales_daily and gold.customer_current as Fabric materialized lake views
over Silver. Create each notebook only at its own approved layer gate
(prepare-artifacts.py shells --stage <stage>), each writing only its own
layer, as native Spark SQL (%%sql cells with -- Stage:
comments; PySpark only where SQL cannot), with fixed validation in each.
Keep the fixed validator, baseline and check cells unchanged.
Write pattern: create each Bronze table once; merge Silver and Gold on stable
keys and retain expired customer versions; replace the two views; keep
schemas locked and stop on a schema mismatch.
Reruns: with no new input Bronze, Silver and Gold commit nothing; MLV
definitions are replaced. Advance CDF watermarks only after target writes;
run the pipeline once after landing the change file.
Validate source counts, SCD2 state, dimension keys, fact grain and revenue,
watermarks, replay, and MLV totals and lineage, using only each stage's fixed
checks, even among unused definitions. Report row counts per table and
inserted, updated, deleted and unchanged counts per MERGE where Spark returns
them; rejected: none.
Preserve the OneLake CSVs, existing notebook bindings and lh_zava. Write only
to lh_bootcamp schemas bronze, silver, gold and lab_ops. Touch no other
workspace, capacity or permission. Add no data-quality quarantine. Do not rely
on shared session state or promise session reuse.
Confirm the plan and exact write set before execution; stop on a CDF
retention gap or unsupported MLV feature.
Keep the spec's major-step approvals. Recommend a customer key with its
alternative in the Silver plan. Stop for each notebook's creation approval,
then separately for run approval. Show its portal link; stop until I confirm
the actual portal PASS and explicitly start the next layer. Create no later
notebook early. After four checks, stop for pipeline creation approval;
only my later go permits landing changes and running it. Use the same task.
```

One task does not mean unrestricted execution. Review the plan, choose the
key and approve each notebook's creation and run separately. Manually inspect
its actual fixed output in Fabric and explicitly start the next layer in the
same task. The initial four checks must pass
before the change-file `go`. If the connected executor cannot pause at those
boundaries, stop and report that limitation rather than waive approval.
Keep the same task ID for follow-up or recovery. At completion, compare actual table counts, notebook
changes, CDF version ranges, SCD2 versions, MLV reconciliation, and lineage
against the spec. Record any unavailable feature honestly. Do not claim that a
successful MLV create or full refresh proves incremental refresh.
Run the same fixed `validate_bootcamp` stages against the outputs at their
corresponding checkpoints; never rewrite the validator to fit Osmos' result.
Only Bronze, Silver and Gold additionally report the built/no-op baseline
proof. MLV reports its contract PASS and row counts, not unchanged Delta versions.

**Capacity and cost.** Osmos consumes LLM tokens as well as Spark compute, so
start with this one bounded task in one workspace and run it alone. Measure
both: the Microsoft Fabric Capacity Metrics app for Spark and the Project
Osmos consumption page for the agent. A separate workspace on a shared
capacity gives no compute isolation, while a separately assigned capacity
does; that is why each participant has a dedicated capacity. F2 was rehearsed,
not a required SKU. If a capacity is
shared, consider on-demand (autoscale) billing for Spark. Its capacity-unit
limit bounds Spark compute, not LLM tokens.

The [semantic-model/Fabric IQ extension](06-semantic-model-fabric-iq.md) is a
separate optional lab, not an implied part of this Osmos task or live hour.

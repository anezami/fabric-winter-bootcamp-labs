# Challenge 05 (optional): Project Osmos

**[Home](../README.md)** - [Previous Challenge](challenge-04.md) - [Next Challenge](challenge-06.md)

> **Optional, after the session; untimed.**

## Goal

Ask Project Osmos to build the same lakehouse as one end-to-end task, then
compare its actual outputs against the same fixed contracts.

## Prompts

### 1. Prepare a fresh target

This challenge starts from the
[Challenge 01 setup checkpoint](../labs/bootcamp/setup.md#2-create-the-lakehouse-and-stage-inputs):
five staged CSVs and an empty changes folder, with no notebooks, tables or pipeline yet.
Do not overwrite your completed live build. For a separate replay, ask the
instructor to assign a fresh empty workspace on an active Fabric capacity.
Confirm the new target, then run only the
[Challenge 01 setup prompt](challenge-01.md#1-set-up-the-lakehouse); skip the
Bronze prompt.
Do not reset resources, create workspaces or change capacity yourself.

Confirm identity, assigned workspace, isolated schema-enabled `lh_bootcamp`,
active Fabric capacity and staged initial CSVs. Do not overlap an Osmos task with other notebook/pipeline writers.

Use the public `project-osmos` skill from
[Skills for Fabric](https://github.com/microsoft/skills-for-fabric).
Verify it is installed, enabled and usable in your client. See
[Project Osmos setup](https://github.com/microsoft/project-osmos) for
prerequisites. Never send credentials in a prompt.

### 2. Submit a bounded task

Submit one task. It follows the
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
key and approve each notebook's creation and run separately. Inspect each portal
result before starting the next layer in the same task. The initial four checks must pass
before the change-file `go`. If the connected executor cannot pause at those
boundaries, stop and report that limitation rather than waive approval.
Keep the task ID for follow-up; inspect its status rather than submitting
duplicates.

**Capacity and cost.** Osmos consumes LLM tokens as well as Spark compute, so
start with this one bounded task in one workspace and run it alone. Measure
both: the Microsoft Fabric Capacity Metrics app for Spark and the Project
Osmos consumption page for the agent. A fresh workspace keeps the replay
separate from the live build, but other workspaces on the same capacity can
still compete for compute. If needed, ask your instructor about on-demand
(autoscale) billing for Spark. Its capacity-unit limit bounds Spark compute,
not LLM tokens.

### 3. Check the result

Use the unchanged fixed check cell in each stage notebook, as in
Challenges 01-04.
Before the change file lands each stage prints its initial-load PASS; after
the pipeline run it prints
`PASS: bootcamp <stage> contract, after the customer change batch (fixed read-only checks)`.
Only Bronze, Silver and Gold additionally report either
`PASS: bootcamp <stage> was built or brought to contract by this run` or
`PASS: bootcamp <stage> was already current and the rerun changed nothing`.
MLV reports its contract PASS and row counts, not unchanged Delta versions.

Inspect real bounded reads, version ranges, watermark ordering, MLV DDL and
Fabric lineage. Do not infer the method from matching counts, or incremental
MLV refresh from a successful create.

## Success criteria

* The task actually completes and every fixed stage check passes, before and
  after the change batch.
* History, facts, keys and all ten watermarks meet the same contract as
  Challenges 01-04; reruns without new input preserve them.
* Osmos' reported row counts match the `rows validated` lines of the fixed
  checks.
* Both real MLVs pass: `gold.sales_daily` has seven reconciled groups and six
  FAIL constraints, `gold.customer_current` six current customers, and
  lineage is inspected.
* Keep generated notebooks, task ID, output and an explanation of how
  Osmos approached the specification. Label unsupported/incomplete work.

Stop sessions started for this exercise. The
[semantic-model challenge](challenge-06.md) is a separate optional task, not
part of this Osmos request.

## Learning resources

* [Data engineering agent best practices](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices)
* [Project Osmos](https://github.com/microsoft/project-osmos)
* [Microsoft Fabric Capacity Metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)
* [Skills for Fabric](https://github.com/microsoft/skills-for-fabric)

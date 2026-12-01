# Challenge 05 (optional): Project Osmos

**[Home](../README.md)** - [Previous Challenge](challenge-04.md) - [Next Challenge](challenge-06.md)

> **Optional, after the session; untimed.**

## Goal

Ask Project Osmos to build the same lakehouse as one end-to-end task, then
compare its actual outputs against the same fixed contracts.

## Prompts

### 1. Prepare a fresh target

Use a fresh, assigned empty workspace on an active Fabric capacity, never the
completed live build. Run only the [Challenge 01 setup prompt](challenge-01.md#1-set-up-the-lakehouse)
in that workspace. Confirm the schema-enabled `lh_bootcamp`, five initial CSVs
and empty `changes/` folder. There should be no tables, notebooks or pipeline yet.

Use the public `project-osmos` skill from
[Skills for Fabric](https://github.com/microsoft/skills-for-fabric).
Verify it is installed, enabled and usable in your client. See
[Project Osmos setup](https://github.com/microsoft/project-osmos) for
prerequisites. Never send credentials in a prompt.

### 2. Submit a bounded task

Submit one task. Run no other notebooks or pipelines against this target.

```text
Use project-osmos.
Build lh_bootcamp from the staged CSVs in my confirmed fresh workspace using
specs/bootcamp-lakehouse.spec.md. Show each layer's plan, SQL and write set.
Preserve files and fixed checks. Generate only the current stage's shell.
Stop separately for notebook creation, run approval and my portal PASS before
I start the next layer. After four checks, request pipeline creation approval.
Only my later go authorizes the change upload and one pipeline run.
Report actual counts and lineage.
```

Keep the task ID. If the executor cannot pause at the spec's approval steps,
stop; do not grant blanket approval or submit duplicate tasks.

**Capacity and cost.** Measure Spark compute in the Fabric Capacity Metrics
app and LLM tokens on the Osmos consumption page. The fresh workspace keeps
your data separate; other workspaces can still share its capacity.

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

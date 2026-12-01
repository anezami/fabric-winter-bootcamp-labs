# Challenge 01: Create the lakehouse and Bronze

**[Home](../README.md)** - [Previous Challenge](challenge-00.md) - [Next Challenge](challenge-02.md)

> **13 minutes · session minutes 15–28.** Prerequisite: the
> [Challenge 00 success criteria](challenge-00.md#success-criteria).

## Goal

| Goal | Start | Open | Finish signal |
|---|---|---|---|
| Keep the original evidence | Empty assigned workspace | `lh_bootcamp`, then `nb_bootcamp_bronze` | Bronze portal PASS; counts 6/4/2/7/9 |

**Watch, work, check:** watch the target approval, create only Bronze,
then check your own run output before opening Silver.

**Story now:** Chloe (`C003`) is Utrecht / Plus and order `O1003` is in
October. The November file that moves her to Amsterdam / Premium stays local
until Challenge 04.

**Your route:** approve lakehouse/files -> approve Bronze notebook -> inspect
it in Fabric -> approve one run -> validate in the portal -> open Challenge 02.
Use one interactive Copilot conversation at the repository root. Paste only
the current prompt, not the whole page. No Silver, Gold or MLV notebooks,
code or tables, and no pipeline, are created in this challenge.

## Prompts

### 1. Set up the lakehouse

Replace the placeholder with your assigned empty workspace's name.

```text
Use spark-cli.
Goal: set up lh_bootcamp in <assigned workspace name>, which starts empty
on an active Fabric capacity. Shared capacity is valid.
Run az account show; confirm identity, capacity and contents.
Read specs/bootcamp-lakehouse.spec.md and labs/bootcamp/setup.md steps 1-2.
Show the plan and lakehouse/files write set. Stop for my setup approval.
After approval create only the lakehouse, five initial uploads and empty
changes folder; validate their bytes and stop.
Preserve other resources. No notebooks, tables or pipeline yet.
```

**Approve setup.** Check your identity, workspace and active capacity. Reply
`approve`, `change: <what>` or `stop`. Routine discovery, file checks and
polling are one approved step, not a question for every API call.
Setup approval does not authorize running transformations.

In Fabric open the workspace and `lh_bootcamp`. Confirm
`creationPayload.enableSchemas=true` was used; the lakehouse has schemas.
Copilot uploads the five initial CSVs and verifies their bytes. In **Files >
bootcamp > initial** check customers, products, stores, orders and order_lines.
**Files > bootcamp > changes** must exist and be empty. No notebook or
pipeline should exist yet. [Setup reference](../labs/bootcamp/setup.md).

### 2. Create only the Bronze notebook

```text
Use spark-cli.
Goal: create only nb_bootcamp_bronze for lh_bootcamp; do not run it.
Read spec sections 1, 3 and 4 and Files/bootcamp/initial/.
Generate NEW Spark SQL %%sql cells to create only bronze tables;
validate with fixed checks on run.
Use prepare-artifacts.py shells --stage bronze.
Preserve files and fixed checks; create no downstream notebooks or pipeline.
Show plan, cells and write set. Stop for my notebook approval.
After approval save this notebook, give its portal link and stop.
```

**Approve notebook creation.** Review raw STRING columns plus `_ingested_at`,
`_source_file`, `_batch_id`; CDF enabled at table creation; stable-key MERGE
with its source inline in `USING (...)`, never a temporary view. No
`mergeSchema` or schema auto-merge, no invented repairs, and no Silver/Gold
references anywhere in the notebook. Generated cells start with `%%sql`
and `-- Stage: bronze - ...`. Reply `approve` to create/save it, **not run it**.

### 3. Inspect, then run Bronze

In the portal open **nb_bootcamp_bronze**. Verify its default lakehouse is
your `lh_bootcamp`, its reviewed SQL is present, and the description and
fixed validator, baseline and final check cells are unchanged. Later
notebooks must still be absent. Then paste:

```text
Goal: run only nb_bootcamp_bronze once.
Confirm its binding, reviewed cells and no active job.
Stop for my run approval.
On run, execute and monitor this notebook; validate its terminal job status.
Preserve all other resources. Give the Fabric run link.
Then stop and direct me to Challenge 02; do not start it or create its notebook.
```

Reply `run`. If job submission is unavailable and no job was accepted,
use the agreed manual **Run all** in this notebook instead; never both.
Keep the job ID and wait. Do not start another workload.

### 4. Validate in the portal, then stop

Open **Fabric > Monitor > your notebook run > run snapshot > final check
cell** (or the same notebook's output after manual Run all). A green job
status or Copilot's summary alone is not enough: Copilot reports the job
status and run link, but Fabric's job API does not return cell output, so
reading the PASS lines is your step. The fixed cells already call:

```python
bootcamp_begin(spark, "bronze")
# Your approved SQL runs between these fixed cells.
validate_bootcamp(spark, "bronze")
```

Do not paste these calls again.

## Success criteria

Confirm your own actual output:

- `PASS: bootcamp bronze contract, initial load (fixed read-only checks)`
- `PASS: bootcamp bronze was built or brought to contract by this run`
- `bootcamp bronze rows validated: ...` shows 6 customers, 4 products,
  2 stores, 7 orders and 9 lines; `customers_current` has 6 rows.
- Source values, audit paths and CDF match; the changes folder is empty.

Save code/output and tick the tasks. An optional second **Run all** with no
new input must print `PASS: bootcamp bronze was already current and the rerun changed nothing`.
Do not spend the next challenge's time on optional reruns.

## If blocked

Reply `repair: <actual error>`; approve the generated-code patch,
then separately approve one run. `Failed to decode multipart name` means
inspect MERGE sources and inline them in `USING (...)`. Never edit checks
or reset state. Follow [repair and recovery](../labs/bootcamp/recovery.md).

**Stop here.** Copilot must not start Silver. After your portal PASS,
open [Challenge 02 - Silver](challenge-02.md) and paste its first prompt yourself.

## Learning resources

* [Lakehouse overview](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)
* [Lakehouse schemas](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-schemas)
* [Medallion lakehouse architecture](https://learn.microsoft.com/en-us/fabric/onelake/onelake-medallion-lakehouse-architecture)
* [Develop, execute and manage notebooks](https://learn.microsoft.com/en-us/fabric/data-engineering/how-to-use-notebook)
* [Create notebook REST API](https://learn.microsoft.com/en-us/rest/api/fabric/notebook/items/create-notebook)
* [Pipeline REST API capabilities](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-rest-api-capabilities)
* [Notebook activity](https://learn.microsoft.com/en-us/fabric/data-factory/notebook-activity)
* [Delta Lake change data feed](https://docs.delta.io/delta-change-data-feed/)

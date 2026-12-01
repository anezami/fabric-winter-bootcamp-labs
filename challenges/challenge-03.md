# Challenge 03: Gold from the Silver change feed

**[Home](../README.md)** - [Previous Challenge](challenge-02.md) - [Next Challenge](challenge-04.md)

> **8 minutes · session minutes 35–43.** Prerequisite: Challenge 02 passes.

## Goal

| Goal | Start | Open | Finish signal |
|---|---|---|---|
| Link sales to the customer version at purchase | Silver portal PASS | `nb_bootcamp_gold` | Gold portal PASS; 9 lines, 16 units, 516.73 net |

**Watch, work, check:** watch the as-of join, approve only Gold creation,
then separately run it and verify your own output.

**Your route:** create only this notebook -> inspect -> approve one run ->
validate in Fabric -> stop. The next notebook does not exist yet.

### The story behind the code

**Story now:** O1003 is an October order. Its one-row-per-order-line facts must use
Utrecht / Plus even after Chloe (`C003`) moves to Amsterdam / Premium in Challenge 04.
The date-range join is
`o.order_ts >= c.valid_from AND o.order_ts < c.valid_to`.
In plain language: choose the customer row whose effective dates contain
the order date.
The grain is one order line. Facts record sales; dimensions describe the
customer, product, store and date. This star schema makes the story reportable.

## Prompts

### 1. Propose this notebook

Paste into the same Copilot conversation only after the previous challenge passes.

```text
Use spark-cli.
Goal: link each sale to the version valid at purchase in lh_bootcamp.
Confirm Silver portal PASS. Read spec sections 1, 3, 6 and 8 and Silver table_changes().
Generate NEW %%sql in only nb_bootcamp_gold; do not run it.
Use prepare-artifacts.py shells --stage gold.
Validate with fixed checks. Preserve other layers and fixed cells.
Show plan, cells and write set. Stop for my notebook approval.
After approval create/save only this notebook, give its portal link and stop.
```

### 2. Approve creation, not execution

Review the proposed code and write set:

- Each generated cell is `%%sql` with a `-- Stage: gold - …` header.
- It uses Silver `table_changes()` from each watermark + 1 to identify
  changed keys, ignores `update_preimage`, and uses current Silver rows to
  assemble affected facts and dates. It never reads Bronze and contains no
  Silver-building or MLV code; the fixed baseline and check cells are
  Gold-specific too.
- Every MERGE source is inline in `USING (...)`; `dim_customer` is keyed on
  `customer_sk`. Every MERGE uses the stable key from the write-pattern table
  in spec section 3, so a rerun with no new changes commits nothing, and
  there is no `mergeSchema` or schema auto-merge.
- `fact_sales` recomputes only the touched orders, joins the customer version
  valid at `order_ts` and removes deleted lines with
  `WHEN NOT MATCHED BY SOURCE` restricted to those touched orders; it must
  not delete unrelated facts.
- Each watermark advances only after its target write.

Reply `approve`, `change: <what>` or `stop`. Approval creates/saves only
this notebook with the fixed cells; no run or downstream provisioning.
Routine implementation details do not need separate approvals.

In Fabric open **nb_bootcamp_gold**, verify the default `lh_bootcamp`,
reviewed SQL and unchanged fixed cells. It declares its own session state;
temporary views do not survive between notebooks.

### 3. Approve one run

```text
Goal: run only nb_bootcamp_gold once.
Confirm Silver portal PASS, this notebook's binding and no active job.
Stop for my run approval.
On run, execute and monitor this notebook; validate its terminal job status.
Preserve other resources. Give the Fabric run link.
Then stop and direct me to Challenge 04; do not start it or create its notebook.
```

Reply `run`. If submission is unavailable and no job was accepted, use
manual **Run all** instead; never both. Wait for completion.

### 4. Verify

These calls already wrap your generated cells in the shell; do not paste
them as additional cells:

```python
bootcamp_begin(spark, "gold")         # fixed baseline cell, before the generated cells
# ... your NEW %%sql cells run here ...
validate_bootcamp(spark, "gold")      # fixed check cell, after the generated cells
```

If time remains, an optional second **Run all** in the warm session lets the
baseline find Gold current, so the check proves that your cells committed
nothing.

In **Fabric > Monitor > your notebook run > run snapshot > final check
cell**, read the actual PASS lines and row counts below. For a manual run,
use that notebook's output. A Completed status or chat summary is not proof.
**Stretch inspection:** inspect tables through the lakehouse explorer after completion; extra
queries are stretch work, not reasons to start another Spark session.

## Success criteria

- Actual `PASS: bootcamp gold contract, initial load (fixed read-only checks)`
  and `PASS: bootcamp gold was built or brought to contract by this run`.
  An optional second **Run all** in the warm session prints
  `PASS: bootcamp gold was already current and the rerun changed nothing`.
- Gold dimensions equal Silver; `dim_date` covers 2026-10-10 to 2026-10-16.
- `fact_sales` has 9 lines, 16 units and 516.73 net sales with as-of
  customer keys.
- The five Silver-to-Gold watermarks equal the Silver versions; the consumed
  version ranges are in the generated code and the watermark rows.
- The `bootcamp gold rows validated: ...` line lists the row count of every
  table the check read.
- Gold tables and columns carry comments; code is documented native Spark
  SQL. Save evidence and tick your tasks.

## If blocked

On failure, reply `repair: <actual error>`, approve the patch to save it, then separately approve one run.
Never reset watermarks, overwrite history or relax the contract to pass; see
[repair and recovery](../labs/bootcamp/recovery.md). Do not run the full pipeline until Challenge 04.

**Stop here.** Copilot links [Challenge 04](challenge-04.md) and stops. After
your portal check, open it and paste the next prompt yourself.

## Learning resources

* [Delta Lake change data feed](https://docs.delta.io/delta-change-data-feed/)
* [Delta Lake table deletes, updates and merges](https://docs.delta.io/delta-update/)
* [Understand star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
* [Dimensional modeling in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-overview)

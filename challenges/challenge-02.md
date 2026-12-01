# Challenge 02: Silver from the Bronze change feed

**[Home](../README.md)** - [Previous Challenge](challenge-01.md) - [Next Challenge](challenge-03.md)

> **7 minutes · session minutes 28–35.** Prerequisite: Challenge 01 passes.

## Goal

| Goal | Start | Open | Finish signal |
|---|---|---|---|
| Keep dated customer versions | Bronze portal PASS | `nb_bootcamp_silver` | Silver portal PASS; six history rows |

**Watch, work, check:** watch the customer-key trade-off, approve your
Silver notebook, then separately run it and inspect the output.

**Your route:** create only this notebook -> inspect -> approve one run ->
validate in Fabric -> stop. The next notebook does not exist yet.

### The story behind the code

**Story now:** Chloe (`C003`) is still Utrecht / Plus, one of six current
versions; her October order is `O1003`. Build the SCD2 close/open logic now.
Only Challenge 04's change file makes Amsterdam / Premium current.
SCD2 keeps dated versions instead of overwriting history. CDF lists changed
Bronze rows; each watermark is Silver's saved processing bookmark.

## Prompts

### 1. Propose this notebook

Paste into the same Copilot conversation only after the previous challenge passes.

```text
Use spark-cli.
Goal: preserve dated customer versions in lh_bootcamp.
Confirm Bronze portal PASS. Read spec sections 1, 3 and 5 and Bronze table_changes().
Generate NEW %%sql in only nb_bootcamp_silver; do not run it.
Use prepare-artifacts.py shells --stage silver.
Include a recommended customer_sk strategy and explain the alternative.
Validate with fixed checks. Preserve other layers and fixed cells.
Show plan, cells and write set. Stop for my notebook approval.
After approval create/save only this notebook, give its portal link and stop.
```

### 2. Approve creation, not execution

The plan recommends **A:** `xxhash64(customer_id, valid_from)` for
deterministic rebuilds. **B:** current maximum plus `row_number()` is a
compact sequence dependent on processing order. Both are unique non-null
BIGINT keys. Accept A with notebook approval or request B using `change:`
before approving. There is no separate compulsory key-choice question.

Review the proposed code and write set:

- Each generated cell is `%%sql` with a `-- Stage: silver - …` header.
- It reads only Bronze through `table_changes()` from each watermark + 1,
  writes only `silver` and its five `lab_ops.cdf_watermarks` rows, and
  advances each watermark only after its target write.
- Every MERGE source is inline in `USING (...)`.
- Every MERGE uses the table's stable key from the write-pattern table in
  spec section 3, so a rerun with no new changes commits nothing, and there is
  no `mergeSchema` or schema auto-merge.
- SCD2: a MERGE closes the current version, then an INSERT opens the new one;
  `valid_from`/`valid_to` come from `effective_at`; an open version ends at
  `9999-12-31`; `customer_sk` follows your approved strategy.
- No Gold or MLV code in any cell, including the fixed baseline and check
  cells.

Reply `approve`, `change: <what>` or `stop`. Approval creates/saves only
this notebook with the fixed cells; no run or downstream provisioning.
Routine implementation details do not need separate approvals.

In Fabric open **nb_bootcamp_silver**, verify the default `lh_bootcamp`,
reviewed SQL and unchanged fixed cells. It declares its own session state;
temporary views do not survive between notebooks.

### 3. Approve one run

```text
Goal: run only nb_bootcamp_silver once.
Confirm Bronze portal PASS, this notebook's binding and no active job.
Stop for my run approval.
On run, execute and monitor this notebook; validate its terminal job status.
Preserve other resources. Give the Fabric run link.
Then stop and direct me to Challenge 03; do not start it or create its notebook.
```

Reply `run`. If submission is unavailable and no job was accepted, use
manual **Run all** instead; never both. Wait for completion.

### 4. Verify and explain

These calls already wrap your generated cells in the shell; do not paste
them as additional cells:

```python
bootcamp_begin(spark, "silver")       # fixed baseline cell, before the generated cells
# ... your NEW %%sql cells run here ...
validate_bootcamp(spark, "silver")    # fixed check cell, after the generated cells
```

If time remains, an optional second **Run all** in the warm session lets the
baseline find Silver current, so the check proves that your cells committed
nothing.

In **Fabric > Monitor > your notebook run > run snapshot > final check
cell**, read the actual PASS lines and row counts below. For a manual run,
use that notebook's output. A Completed status or chat summary is not proof.
**Stretch inspection:** inspect tables through the lakehouse explorer after completion; extra
queries are stretch work, not reasons to start another Spark session.

## Success criteria

- Actual `PASS: bootcamp silver contract, initial load (fixed read-only checks)`
  and `PASS: bootcamp silver was built or brought to contract by this run`.
  An optional second **Run all** in the warm session prints
  `PASS: bootcamp silver was already current and the rerun changed nothing`.
- Typed products, stores, orders and order lines match every source value.
- Six customer versions have unique BIGINT keys from your chosen strategy,
  exact validity bounds, current flags and Bronze source commit versions.
- CDF is enabled on all five Silver tables; the five Bronze-to-Silver
  watermarks equal the Bronze versions.
- The `bootcamp silver rows validated: ...` line lists the row count of every
  table the check read.
- Code is documented native Spark SQL. Save output and tick your tasks.

## If blocked

On failure, reply `repair: <actual error>`, approve the generated-code patch, then separately approve one run. Never recreate history, reset watermarks or
change expected results; see [repair and recovery](../labs/bootcamp/recovery.md).

**Stop here.** Copilot links [Challenge 03](challenge-03.md) and stops. After
your portal check, open it and paste the next prompt yourself.

## Learning resources

* [Delta Lake change data feed](https://docs.delta.io/delta-change-data-feed/)
* [Delta Lake table deletes, updates and merges](https://docs.delta.io/delta-update/)
* [Slowly changing dimension type 2](https://learn.microsoft.com/en-us/fabric/data-factory/slowly-changing-dimension-type-two)

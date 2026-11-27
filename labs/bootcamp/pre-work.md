# Bootcamp pre-work

Prepare tools and access before the session. Start the live build with an
**empty workspace** and a dedicated active Fabric capacity already assigned to it.
Lakehouse/files setup and Bronze creation/cold startup belong to Lab 1.
Create each later notebook only in its own lab; create the pipeline only in
Lab 4. All provisioning and approvals count inside the 45-minute build.

## How you and Copilot work together

You do not need to know agentic development already. An **agent** is an AI
assistant that can plan, write code and use tools, not just suggest an answer.
Here Copilot proposes one step, you review it, and Fabric executes it only
after approval. A **skill** is a reusable set of instructions for Copilot;
`spark-cli` helps it use Fabric correctly, but grants no extra permissions.

Keep three places straight:

| Where | What belongs there |
|---|---|
| PowerShell terminal | Commands such as `git clone`, `az login` and `copilot` |
| Copilot conversation | The lab's `text` prompt blocks, `/plugin` commands and your decisions |
| Fabric in the browser | Inspect the lakehouse, notebooks and run output in Monitor |

Use one Copilot conversation from the repository root for Labs 1-4. Paste
one prompt, not the whole lab page, then wait. Copilot reads the spec and
writes the plan/tasks; you do not have to author those files yourself.
If you restart, tell it which lab passed and ask it to confirm the existing
target and job state before continuing; do not repeat setup.

Before `approve`, ask Copilot to explain **what it reads, what it changes,
and which check proves success**. For example: “Explain these cells in plain
language and show why they cannot change Silver yet.” If you cannot explain
the proposed action, use `change: <what>` or `stop` and get help. Approval
is for the displayed step, not the rest of the lab. Tool-permission dialogs
must match that scope; do not enable blanket approvals to save time.
Here `stop` declines the pending step; it does not cancel an already-running
Fabric job. Keep its job ID and monitor it or request a scoped cancellation;
do not submit another job while it runs.

Notebook approval creates/saves only the current notebook. Inspect it in
Fabric, then use the separate run prompt and reply `run`. After completion,
open **Monitor > notebook run > run snapshot > final check cell** and verify
actual PASS lines and row counts. Paste the next lab's prompt yourself only
after this check; Copilot must stop rather than start the next layer.

## Get ready

You need the organizer-assigned empty Fabric workspace on its dedicated Fabric capacity, Git,
Python 3.10+, GitHub Copilot, Azure CLI, and the public Skills for Fabric
plugin. Sign in to GitHub Copilot and run `az login`; confirm `az account show`
matches the identity the facilitator assigned.

For the presenter rehearsal, use the same public checkout as participants.
From PowerShell:

```powershell
git clone https://github.com/anezami/fabric-winter-bootcamp-labs.git
cd fabric-winter-bootcamp-labs
az login
az account show
copilot
```

If already cloned, open that folder instead of cloning again. Your GitHub
sign-in enables Copilot; `az login` selects the identity for Fabric. These
are separate sign-ins, so follow Copilot's sign-in prompt as well. For an identity
without an Azure subscription, use `az login --allow-no-subscriptions`.
Confirm the right tenant/account with the instructor. Inside Copilot, install
the public Fabric skills if missing, then restart Copilot from this folder:

```text
/plugin marketplace add microsoft/skills-for-fabric
/plugin install fabric-skills@fabric-collection
```

## Check access only

In Copilot, replace the placeholder and paste this read-only request:

```text
Use spark-cli. Check my signed-in identity and assigned workspace
<assigned workspace name>, its capacity assignment and Active status,
current items and my access. Confirm that it is empty.
Do not create or change anything, upload files or start Spark.
Report blockers and stop.
```

Ask the
facilitator to confirm that the capacity is dedicated to your workspace and
that the runtime supports materialized lake views. Do not create a workspace,
change capacity/permissions or test access by creating items. Your Fabric
permissions are the authorization boundary: never paste credentials or tokens
into a prompt. Because the capacity is dedicated to your workspace, nobody else's
jobs compete with yours; run one workload at a time yourself.

Do not create a lakehouse, upload CSVs, provision notebooks/pipelines, create
tables or start Spark during pre-work. Do not import the prepared build notebook
or generate transformations. The [Lab 1 setup prompt](01-bronze.md) performs
steps 1-2 of the [setup procedure](setup.md) after approval. Each later
notebook-creation prompt uses its own stage's unchanged sections from
[`validate-lakehouse.py`](validate-lakehouse.py).

## Terms you will meet

| Term | Meaning in this lab |
|---|---|
| Spec / contract | The agreed goal, boundaries and exact expected results |
| Write set | The complete list of items or tables a step may change |
| Notebook shell | A bound notebook with fixed checks and a placeholder, not finished code |
| Grain | What one row represents; one sales fact is one order line |
| SCD2 (Slowly Changing Dimension Type 2) | Keep dated customer versions instead of overwriting history |
| Surrogate key (`customer_sk`) | An ID for one customer version, not for the person across all time |
| CDF (Change Data Feed) | A Delta table's inserted, updated and deleted rows |
| Watermark | A saved bookmark recording which change versions were processed |
| MLV (materialized lake view) | A query whose result Fabric stores and manages |
| Pipeline | The runner that executes Bronze, Silver, Gold and MLV in order |

**Story checkpoint:** Labs 1-3 build from the initial files only. Chloe is
Utrecht / Plus throughout those labs. Lab 4 introduces the November file;
only then should her current profile become Amsterdam / Premium.

## Ready check

- GitHub Copilot, `spark-cli`, Python and Azure CLI are available; sign-in works.
- The signed-in identity and assigned **empty workspace** are correct, with
  its dedicated Fabric capacity already assigned and Active.
- All six CSVs (five initial, one change batch) are present locally under
  `data/bootcamp/`; no upload is required yet.
- No lakehouse, notebooks, pipeline, data tables or Spark session exist yet.

If access or capacity is blocked, or the workspace is not empty, ask the
facilitator before the session. Do not reset existing work or use another
participant's resources.

The facilitator must rehearse the **empty-workspace setup prompt through
final checks**, including every decision moment and cold startup. Historical
rehearsals do not establish the completion time of this beginner-paced route.

The [stage recovery procedure](recovery.md) is a recovery option only.
Record supplied stages, keep fixed checks, and respect the hard stop at minute
60. Never silently replace a failed live build with prepared code.

**Next:** [Lab 1 - create the lakehouse and Bronze](01-bronze.md).

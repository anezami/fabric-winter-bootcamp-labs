# Challenge 00: Get ready (pre-work)

**[Home](../README.md)** - [Next Challenge](challenge-01.md)

> **Before the session; untimed.** Create nothing in Fabric and do not start
> Spark during this challenge.

## Goal

Open the participant repository on your computer and confirm read-only access
to your assigned **empty workspace** on an active Fabric capacity. Shared
capacity is fine.

### How you and Copilot work together

| Where | What belongs there |
|---|---|
| PowerShell terminal | Commands such as `git clone`, `az login` and `copilot` |
| Copilot conversation | The challenge's `text` prompt blocks, `/plugin` commands and your decisions |
| Fabric in the browser | Inspect the lakehouse, notebooks and run output in Monitor |

Use one Copilot conversation from the repository root. Paste one prompt at a
time. Copilot reads the [spec](../specs/bootcamp-lakehouse.spec.md) and proposes
what it will read, change and check. `approve` covers only that step;
`change: <what>` requests a revision and `stop` declines it. Approving a
notebook saves it, but does not run it. Inspect it in Fabric before replying
`run`, then check the PASS lines and row counts in Monitor before continuing.

## Prompts

### 1. Clone the participant repository

With Git installed, run these two commands in PowerShell:

```powershell
git clone https://github.com/anezami/fabric-winter-bootcamp-labs.git
cd fabric-winter-bootcamp-labs
```

Stay in `fabric-winter-bootcamp-labs` for all challenges. If you already
cloned this repository, open PowerShell in that folder instead.

### 2. Sign in and start Copilot

You need Python 3.10+, Azure CLI and GitHub Copilot CLI. Sign in with your
assigned Fabric identity, check the account shown, then launch Copilot:

```powershell
az login
az account show
copilot
```

If your Fabric identity has no Azure subscription, use
`az login --allow-no-subscriptions`. Sign in to Copilot separately with
your GitHub account. Never paste credentials or tokens into chat.

Inside Copilot, check installed plugins. If the Fabric bundle is missing:

```text
/plugin marketplace add microsoft/skills-for-fabric
/plugin install fabric-skills@fabric-collection
```

Restart Copilot from the repository root after installing the plugin.

### 3. Check access only

In Copilot, replace the placeholder and paste this read-only request:

```text
Use spark-cli. Check my signed-in identity and assigned workspace
<assigned workspace name>, its capacity assignment and Active status,
current items and my access. Confirm that it is empty.
Do not create or change anything, upload files or start Spark.
Report blockers and stop.
```

Confirm with the instructor that the runtime supports materialized lake views
and your role allows lakehouse, notebook and pipeline creation. Do not create
items to test access. If the workspace isn't empty, stop.

## Success criteria

* GitHub Copilot, `spark-cli`, Python and Azure CLI are available; sign-in works.
* Correct identity and assigned **empty workspace** on an active Fabric capacity.
* The five initial CSVs and one change CSV are present [locally](../data/bootcamp/).
  Nothing has been uploaded or created and Spark has not been started.

When these checks pass, open [Challenge 01: Set up the lakehouse](challenge-01.md#1-set-up-the-lakehouse).

## Learning resources

* [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)
* [Sign in with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli)
* [Skills for Fabric](https://github.com/microsoft/skills-for-fabric)

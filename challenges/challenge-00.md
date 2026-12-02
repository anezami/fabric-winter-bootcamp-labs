# Challenge 00: Get ready

**[Home](../README.md)** - [Next Challenge](challenge-01.md)

> ⏱️ Before the session · **Story so far:** Before the session: get your laptop and Copilot ready. Nothing is built yet.

## Goal

Install the tools, sign in, and let Copilot confirm that you can reach your empty Fabric workspace. Nothing is created in Fabric yet.

## Set up your laptop

Run these steps in a terminal (PowerShell on Windows, Terminal on macOS).

**1. Install the tools.** Git, Python, the Azure CLI and GitHub Copilot CLI. Windows (PowerShell):

```powershell
winget install --id Git.Git -e
winget install --id Python.Python.3.12 -e
winget install --id Microsoft.AzureCLI -e
winget install GitHub.Copilot
```

macOS:

```bash
brew install git python azure-cli
brew install --cask copilot-cli
```

Close and reopen the terminal, then check that each tool answers. Python must be 3.10 or newer (use `python3` on macOS).

```text
git --version
python --version
az version
copilot version
```

**2. Get the lab files.** Download this lab and go into its folder. Stay in this folder for the whole lab.

```text
git clone https://github.com/anezami/fabric-winter-bootcamp-labs.git
cd fabric-winter-bootcamp-labs
```

**3. Sign in.** Sign in to Azure with your Fabric account (add `--allow-no-subscriptions` if it has no Azure subscription, or `--tenant <tenant from the instructor>` if you have accounts in several organizations), then to Copilot with your GitHub account.

```text
az login
copilot login
```

**4. Add the Fabric skills.** These teach Copilot how to work with Fabric. Afterwards, `copilot plugin list` should show `fabric-skills`.

```text
copilot plugin marketplace add microsoft/skills-for-fabric
copilot plugin install fabric-skills@fabric-collection
copilot plugin list
```

**5. Start Copilot** in the lab folder with `copilot`. If it asks whether you trust the files in this folder, choose yes.

## Prompts

Paste the prompts one at a time. After each plan, reply `approve`, `change: <what>` or `stop`.

### Meet Copilot (01)

```text
01. Hi! In a few short bullets, explain how you'll help me in this lab and what you will never do without my OK.
```

Copilot summarizes the lab rules: it shows a plan, waits for your reply and never runs anything without your OK.

### Check your access (02)

```text
02. My Fabric workspace is "<your workspace name>". Check that I'm signed in as the right user and that this workspace is empty and on an active capacity. Only look, don't change anything.
```

Replace `<your workspace name>` with the name from the instructor. Copilot only looks; it reports your account, the workspace and its capacity.

## Success criteria

- `git --version`, `python --version`, `az version` and `copilot version` all answer.
- `copilot plugin list` shows `fabric-skills`.
- Copilot explains the lab rules in a few bullets.
- Copilot confirms your account, an empty workspace and an active capacity.
- Nothing was created in Fabric.

## Learning resources

- [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)
- [Sign in with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli)
- [Skills for Fabric](https://github.com/microsoft/skills-for-fabric)

Stuck? See [If something goes wrong](../README.md#if-something-goes-wrong).

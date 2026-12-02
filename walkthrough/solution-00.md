# Solution 00: Get ready

**[Home](../README.md)** - [Next Challenge Solution](solution-01.md)

Duration: before the session, about 15 minutes

## Prerequisites

Check the [general prerequisites](../README.md#what-you-need) before you start: a laptop where you can install tools, a GitHub account with a Copilot plan, and your Fabric sign-in and workspace name from the instructor.

### Task 1: Install the tools

**Windows**

1. Open **PowerShell** (Start menu → type `PowerShell` → **Windows PowerShell**).
2. Run each line. If Windows asks for permission, select **Yes**.

   ```powershell
   winget install --id Git.Git -e
   winget install --id Python.Python.3.12 -e
   winget install --id Microsoft.AzureCLI -e
   winget install GitHub.Copilot
   ```

3. Close PowerShell and open it again, so it finds the new tools.

💡 If `winget` itself isn't found, install **App Installer** from the Microsoft Store and try again.

**macOS**

1. Open **Terminal** (Launchpad → **Terminal**).
2. If `brew --version` doesn't answer, install Homebrew first from [brew.sh](https://brew.sh).
3. Run:

   ```bash
   brew install git python azure-cli
   brew install --cask copilot-cli
   ```

4. Close Terminal and open it again.

**Check the tools (both systems)**

```text
git --version
python --version
az version
copilot version
```

Each command prints a version number. Python must be 3.10 or newer. On macOS, use `python3 --version`.

### Task 2: Get the lab files

1. Go to the folder where you keep projects, for example your home folder.
2. Run:

   ```text
   git clone https://github.com/anezami/fabric-winter-bootcamp-labs.git
   cd fabric-winter-bootcamp-labs
   ```

3. Stay in this folder for the whole lab. If you open a new terminal later, `cd` into it again first.

### Task 3: Sign in

1. Sign in to Azure with the **Fabric account from the instructor**:

   ```text
   az login
   ```

   A browser opens. Pick the Fabric account. If you see "No subscriptions found", run `az login --allow-no-subscriptions` instead. If you have accounts in several organizations, add `--tenant <tenant from the instructor>` so you sign in to the right one.

2. Check that the right account is signed in: `az account show` shows it under `user` → `name`.
3. Sign in to Copilot with your **GitHub account**:

   ```text
   copilot login
   ```

   Follow the device-code steps in your browser.

### Task 4: Add the Fabric skills

1. Run:

   ```text
   copilot plugin marketplace add microsoft/skills-for-fabric
   copilot plugin install fabric-skills@fabric-collection
   copilot plugin list
   ```

2. The list shows `fabric-skills`.

### Task 5: Start Copilot and check access

1. In the lab folder, run `copilot`.
2. If it asks whether you trust the files in this folder, choose **Yes**. This lets Copilot load the lab rules that come with the lab files.
3. Optional: in a second terminal in the lab folder, run `copilot instruction`. It lists the instruction files Copilot loads, and you should see this lab's rules file.
4. Paste prompt 01:

   ```text
   01. Hi! In a few short bullets, explain how you'll help me in this lab and what you will never do without my OK.
   ```

   Copilot answers with a few bullets, for example: it shows a short plan before every change and waits for `approve`, `change: <what>` or `stop`; it works only in your workspace; it never runs notebooks or pipelines unless you ask; it never asks for passwords or tokens.

5. Paste prompt 02 with your workspace name:

   ```text
   02. My Fabric workspace is "<your workspace name>". Check that I'm signed in as the right user and that this workspace is empty and on an active capacity. Only look, don't change anything.
   ```

   Copilot reports your signed-in account, that the workspace exists and has no items, and the name and state (**Active**) of its capacity. It creates nothing.

💡 A shared capacity is fine. Other participants may use the same capacity, each in their own workspace.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `copilot`, `az` or `git` not found | Tool missing or terminal not restarted | Reopen the terminal; repeat the install step |
| `fabric-skills` missing from `copilot plugin list` | Plugin not installed | Repeat the two `copilot plugin` commands |
| Copilot can't find your workspace | Wrong account, organization or name | Run `az account show`, sign in again with `az login --tenant <tenant from the instructor>`, check the name with the instructor |

You completed challenge 00! 🚀

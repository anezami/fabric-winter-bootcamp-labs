# Zava Lakehouse Bootcamp

Build a Microsoft Fabric lakehouse with GitHub Copilot: a 15-minute introduction and 45 minutes hands-on.

You don't write the code yourself. You describe each step in plain language, GitHub Copilot proposes a plan and writes the code, you approve it, Fabric runs it, and built-in checks confirm the result.

![Winter illustration of Chloe moving from Utrecht (Plus) to Amsterdam (Premium), carrying her indoor planter.](assets/chloe-winter-move.png)

## The story: Chloe moved, but her purchase didn't

Zava is a DIY store chain with shops in Rotterdam and Antwerp. Customers buy in the store, on the web or in the app, and they earn loyalty rewards at three levels: **Standard**, **Plus** and **Premium**.

**Meet Chloe.** On 11 October she lives in Utrecht and is a Plus member. That day she orders an indoor planter in the Zava app (order O1003). On 2 November she moves to Amsterdam and upgrades to Premium.

Now two colleagues each ask a question about Chloe:

- **Customer service:** "Where do we send Chloe's next catalog?" The answer is **Amsterdam, Premium**, because they need to know who she is *now*.
- **Marketing:** "Did our Plus members in Utrecht buy more in October?" Chloe's planter has to count as a **Utrecht, Plus** sale, because they need to know who she was *when she bought*.

Both answers are right. They're just about different moments in time.

**What goes wrong without history.** Many systems simply overwrite Chloe's profile when she moves. As soon as the new address is loaded, her October purchase looks like an Amsterdam, Premium sale. Utrecht's October numbers quietly drop, even though nobody touched a single order. When reports change after the fact like this, people stop trusting them.

**What you build instead.** You build a lakehouse in Microsoft Fabric. It keeps every version of a customer, each with the dates it was valid, and it links every sale to the version that was valid on the day of the purchase. The core lakehouse has three layers, with lake views as an optional extra:

| Layer | In plain words | Chloe's example |
|---|---|---|
| **Bronze** | Keep the receipts: store every file exactly as it arrived. | The original customer list and the November change file, untouched |
| **Silver** | Keep a dated address book: never cross anything out; close the old page and start a new one. | "Utrecht, Plus, until 2 Nov" and "Amsterdam, Premium, from 2 Nov" |
| **Gold** | Match each sale to the right page of the address book. | Order O1003 points to "Utrecht, Plus" |
| **Lake views (optional)** | Stored query results you can refresh, with built-in quality rules. | Daily sales, and a list of current customers |

When the November file arrives, one pipeline carries the change through Bronze, Silver and Gold. Each layer only processes what changed since its last run, like a bookmark that remembers where it stopped reading. You can add lake views afterwards; they aren't needed to answer either question about Chloe.

**The finish line**

| Question | Before the move | After the move |
|---|---|---|
| Where does Chloe live now? | Utrecht, Plus | **Amsterdam, Premium** |
| Who was Chloe when she ordered O1003? | Utrecht, Plus | **Utrecht, Plus** (unchanged) |
| Customer versions kept | 6 | 8 |
| Current customers | 6 | 6 (Guus joins, Bram leaves) |
| Sales: lines / units / net | 9 / 16 / 516.73 | 9 / 16 / 516.73 |

The sales total stays the same. The move changes who Chloe is today, not what she bought.

**Why this matters beyond Zava.** The same problem appears whenever something you report on changes over time, like a customer's region, an employee's department, a product's category or an account's sales rep.

> Don't mix them up: Standard, Plus and Premium are Zava's loyalty levels. Bronze, Silver and Gold are the lakehouse layers.

## Challenges

| # | Challenge | Time | What you build |
|---|---|---|---|
| 00 | [Get ready](challenges/challenge-00.md) ⬅️ Start here | Before the session | Tools, sign-in and an access check |
| 01 | [Create the lakehouse and Bronze](challenges/challenge-01.md) | 13 min | `lh_bootcamp`, the starter files and the Bronze notebook |
| 02 | [Silver: keep every customer version](challenges/challenge-02.md) | 7 min | The Silver notebook with customer history |
| 03 | [Gold: link each sale to the right customer version](challenges/challenge-03.md) | 8 min | The Gold star schema |
| 04 | [Chloe moves: the pipeline and the November change](challenges/challenge-04.md) | 17 min | The three-step pipeline and Chloe's move |
| 05 | [Optional: Materialized lake views](challenges/challenge-05.md) | After the session | Two views over Silver with built-in quality rules |
| 06 | [Optional: Project Osmos](challenges/challenge-06.md) | After the session | A separate lakehouse, three notebooks and a pipeline that applies Chloe's move |
| 07 | [Optional: Semantic model and Fabric IQ](challenges/challenge-07.md) | After the session | A semantic model you can ask questions |

After Challenge 04, choose any optional challenge. They don't depend on each other.

## What you need

- A Windows or macOS laptop where you can install tools.
- A GitHub account with a Copilot plan. If Copilot comes through your company, your admin must allow Copilot CLI.
- Your Fabric sign-in and the name of your empty Fabric workspace, both from the instructor.

Everything else is installed in Challenge 00.

## How each challenge works

1. **Paste a prompt.** Copy one numbered prompt from the challenge page into Copilot.
2. **Copilot shows only a plan.** It says in plain words what it will read, create or change, and how you'll check it. Notebook code goes in the notebook, not the chat or console. Then it waits.
3. **You reply.** Use one of the three replies below.
4. **You run it in Fabric.** Copilot gives you a link. Once the previous layer has passed, open the notebook and select **Run all**.
5. **You check the PASS lines.** They appear under the last cell of the notebook.

| Reply | What happens |
|---|---|
| `approve` | Copilot does exactly what the plan says, then stops. |
| `change: <what>` | Copilot updates the plan and shows it again. |
| `stop` | Copilot does nothing and waits for your next prompt. |

In the optional Osmos challenge, one approval also covers its notebook runs, change-file upload and pipeline run.

## Good to know

- Work only in your own workspace.
- Never paste passwords or tokens into the chat.
- Paste one prompt at a time and wait for Copilot to finish.
- While a notebook runs, you can ask Copilot to prepare and save the next one. Wait for the previous notebook's PASS lines before running it.
- The first Spark start can take a few minutes. Later notebooks reuse the same session, so they start right away. The pipeline in Challenge 04 starts fresh compute; allow several minutes.
- Falling behind is fine: finish the remaining challenges after the session.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `copilot`, `az` or `git` not found | A tool is missing, or the terminal wasn't restarted | Reopen the terminal and repeat the install step |
| `fabric-skills` missing from `copilot plugin list` | The plugin isn't installed | Repeat the two `copilot plugin` commands from Challenge 00 |
| Copilot can't find your workspace | Wrong account, organization or name | Run `az account show`, sign in again with `az login --tenant <your organization>`, and check the workspace name |
| The first Spark start takes a few minutes | Fabric is starting compute | Normal once; later notebooks reuse the same session |
| `TooManyRequestsForCapacity`, HTTP 430 or 429 | The capacity is busy | Wait a minute, then select **Run all** again |
| A cell turns red with `AssertionError` | A built-in check found a difference | Paste into Copilot: "The last cell of <notebook> failed with: <error>. Explain it in plain words and propose a fix." Reply `approve`, then select **Run all** again. Never edit the check cells |
| Another red cell, such as `PATH_NOT_FOUND` or `UNRESOLVED_COLUMN` | A known Spark SQL pitfall; Copilot knows the fix | Paste the error into Copilot and ask for a fix |
| A pipeline step is red | That notebook's check failed | Open the step, paste the error into Copilot, approve the fix, and run the pipeline again |
| Chloe still shows as Utrecht after the move | The SQL analytics endpoint hasn't synced yet | Select **Refresh** in the SQL analytics endpoint and ask again |

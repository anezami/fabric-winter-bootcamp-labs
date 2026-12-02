# Zava Lakehouse Bootcamp

Build a Microsoft Fabric lakehouse with GitHub Copilot: a 15-minute introduction and 45 minutes hands-on.

You don't write the code yourself. You describe each step in plain language, GitHub Copilot proposes a plan and writes the code, you approve it, Fabric runs it, and built-in checks confirm the result.

```mermaid
flowchart LR
    A[CSV files] --> B[Bronze: keep the receipts]
    B --> C[Silver: dated address book]
    C --> D[Gold: sales matched to the right version]
    D --> E[Lake views: always-fresh summaries]
```

## The story: Chloe moved, but her purchase didn't

Zava is a DIY store chain with shops in Rotterdam and Antwerp. Customers buy in the store, on the web or in the app, and they earn loyalty rewards at three levels: **Standard**, **Plus** and **Premium**.

**Meet Chloe.** On 11 October she lives in Utrecht and is a Plus member. That day she orders an indoor planter in the Zava app (order O1003). On 2 November she moves to Amsterdam and upgrades to Premium.

Now two colleagues each ask a question about Chloe:

- **Customer service:** "Where do we send Chloe's next catalog?" The answer is **Amsterdam, Premium**, because they need to know who she is *now*.
- **Marketing:** "Did our Plus members in Utrecht buy more in October?" Chloe's planter has to count as a **Utrecht, Plus** sale, because they need to know who she was *when she bought*.

Both answers are right. They're just about different moments in time.

**What goes wrong without history.** Many systems simply overwrite Chloe's profile when she moves. As soon as the new address is loaded, her October purchase looks like an Amsterdam, Premium sale. Utrecht's October numbers quietly drop, even though nobody touched a single order. When reports change after the fact like this, people stop trusting them.

**What you build instead.** You build a lakehouse in Microsoft Fabric. It keeps every version of a customer, each with the dates it was valid, and it links every sale to the version that was valid on the day of the purchase. The lakehouse has four layers:

| Layer | In plain words | Chloe's example |
|---|---|---|
| **Bronze** | Keep the receipts: store every file exactly as it arrived. | The original customer list and the November change file, untouched |
| **Silver** | Keep a dated address book: never cross anything out; close the old page and start a new one. | "Utrecht, Plus, until 2 Nov" and "Amsterdam, Premium, from 2 Nov" |
| **Gold** | Match each sale to the right page of the address book. | Order O1003 points to "Utrecht, Plus" |
| **Lake views** | Summaries that stay up to date, with built-in quality rules. | Daily sales, and a list of current customers |

When the November file arrives, one pipeline carries the change through all four layers. Each layer only processes what changed since its last run, like a bookmark that remembers where it stopped reading.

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

| # | Challenge | Time | What you build | Walkthrough (spoiler) |
|---|---|---|---|---|
| 00 | [Get ready](challenges/challenge-00.md) ⬅️ Start here | Before the session | Tools, sign-in and an access check | [Solution 00](walkthrough/solution-00.md) |
| 01 | [Create the lakehouse and Bronze](challenges/challenge-01.md) | 13 min | `lh_bootcamp`, the starter files and the Bronze notebook | [Solution 01](walkthrough/solution-01.md) |
| 02 | [Silver: keep every customer version](challenges/challenge-02.md) | 7 min | The Silver notebook with customer history | [Solution 02](walkthrough/solution-02.md) |
| 03 | [Gold: link each sale to the right customer version](challenges/challenge-03.md) | 8 min | The Gold star schema | [Solution 03](walkthrough/solution-03.md) |
| 04 | [Chloe moves: lake views and the November change](challenges/challenge-04.md) | 17 min | Two lake views, the pipeline and Chloe's move | [Solution 04](walkthrough/solution-04.md) |
| 05 | [Optional: Project Osmos](challenges/challenge-05.md) | After the session | The same lakehouse, built by one agent task | - |
| 06 | [Optional: Semantic model and Fabric IQ](challenges/challenge-06.md) | After the session | A semantic model you can ask questions | - |

## What you need

- A Windows or macOS laptop where you can install tools.
- A GitHub account with a Copilot plan. If Copilot comes through your company, your admin must allow Copilot CLI.
- Your Fabric sign-in and the name of your empty Fabric workspace, both from the instructor.

Everything else is installed in Challenge 00.

## How each challenge works

1. **Paste a prompt.** Copy one numbered prompt from the challenge page into Copilot.
2. **Copilot shows a plan.** It says in plain words what it will read, create or change, and how you'll check it. Then it waits.
3. **You reply.** Use one of the three replies below.
4. **You run it in Fabric.** Copilot gives you a link. Open the notebook and select **Run all**.
5. **You check the PASS lines.** They appear under the last cell of the notebook.

| Reply | What happens |
|---|---|
| `approve` | Copilot does exactly what the plan says, then stops. |
| `change: <what>` | Copilot updates the plan and shows it again. |
| `stop` | Copilot does nothing and waits for your next prompt. |

## Good to know

- Work only in your own workspace.
- Never paste passwords or tokens into the chat.
- Paste one prompt at a time and wait for Copilot to finish.
- The first Spark start can take a few minutes. Later notebooks reuse the same session, so they start right away. The pipeline in Challenge 04 starts fresh compute and takes about 10 minutes.
- Falling behind is fine: the walkthrough shows every step.

For instructors: see [instructor/README.md](instructor/README.md).

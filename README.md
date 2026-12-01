# Zava Lakehouse Bootcamp

**Build a Microsoft Fabric lakehouse with AI: 15-minute introduction +
45 minutes of hands-on challenges.**

*Agentic* means Copilot can plan, write code and use tools for an approved step.
No prior experience is needed. **You decide;
Copilot assists; Fabric executes; fixed checks test the result.**

## The story: the customer moved; the sale didn't

On 11 October, Chloe (`C003`) places order `O1003`: Utrecht / Plus rewards.
On 2 November, she moves: Amsterdam / Premium rewards. **Who is Chloe now,
and who was she when she bought?** Her current profile changes; October's
sale stays linked to Utrecht / Plus.
Customer reward levels are **Standard, Plus and Premium**.

**Bootcamp goal:** keep the source, preserve dated customer versions and report
sales without rewriting history. Bronze keeps the source; Silver keeps the
versions; Gold matches the sale to its customer-at-purchase; materialized lake
views (MLVs) serve checked results.

**Build first, then introduce change.** Challenges 01-03 and the first MLV
run use only the initial snapshot: Chloe is still Utrecht / Plus. Only
Challenge 04 lands the November file and runs the pipeline. Afterward her
current profile is Amsterdam / Premium; O1003 still points to Utrecht / Plus.

## Get started

Complete [Challenge 00: Get ready](challenges/challenge-00.md) before the
session: tools, clone, sign-in, access, **where to type** and a glossary.
Start with an assigned **empty workspace on an active Fabric capacity**.
The capacity can be shared. Create nothing and do not warm Spark.

Open [Challenge 01](challenges/challenge-01.md) beside Copilot at the repo
root. Paste its setup prompt with your workspace name. Approve
[setup](labs/bootcamp/setup.md), then use the separate Bronze prompt.
Copilot reads the [spec](specs/bootcamp-lakehouse.spec.md) and
[guardrails](.github/copilot-instructions.md); you review its plan.

## Challenges

Use **one Copilot conversation, one prompt at a time**. Ask what it will
read, change and check before replying `approve`, `change: <what>` or `stop`.
Setup creates only the lakehouse/files. Each challenge creates only its own
notebook after approval. Inspect it in Fabric, then separately approve `run`.
If submission is unavailable, use manual **Run all** instead, never both.
Keep fixed cells unchanged. Check actual PASS/row counts in Fabric Monitor;
then paste the next challenge's prompt yourself. Copilot stops rather than
starting the next layer.

| Minutes | Challenge | Build | Success criteria |
|---|---|---|---|
| Before | [Challenge 00: Get ready (pre-work)](challenges/challenge-00.md) **<- Start here** | Check tools, sign-in and access; create nothing | Tools work; empty assigned workspace on an active Fabric capacity confirmed. |
| 0-15 | Introduction | Follow Chloe's order | Explain why history matters. |
| 15–28 | [Challenge 01: Setup + Bronze](challenges/challenge-01.md) | Preserve the source and original customer row | Setup verified; Bronze PASS, audit intact; counts 6/4/2/7/9. |
| 28–35 | [Challenge 02: Silver + SCD2](challenges/challenge-02.md) | Build history handling; load six initial versions | Silver PASS; unique keys, CDF and five watermarks. |
| 35–43 | [Challenge 03: Gold from CDF](challenges/challenge-03.md) | Link O1003 to the version valid at purchase | Gold PASS; 9 facts, 16 units, 516.73 net; keys resolve. |
| 43–60 | [Challenge 04: MLVs + changes](challenges/challenge-04.md) | Apply the batch and check current versus historical answers | MLVs reconcile; pipeline passes without rewriting O1003's history. |

Create the serial pipeline in Challenge 04 only **after all four portal checks pass**.
Inspect its wiring first; `go` separately authorizes landing the change file and running it.

## Finish

Explain the two answers: **Chloe now = Amsterdam / Premium; O1003 at
purchase = Utrecht / Plus.** Show fixed-check output, retained history and
MLV lineage; Challenge 04 includes optional read-only queries for the
comparison.

**45 minutes is a time box, not a completion guarantee.** Stop at session
minute 60. Keep notebooks, output and pending job IDs; stop only sessions you
started. If blocked, use [recovery](labs/bootcamp/recovery.md) and label
supplied or incomplete stages. Never change fixtures or checks to force a pass.

## Optional challenges after the session

| Challenge | Success criteria |
|---|---|
| [Challenge 05: Project Osmos](challenges/challenge-05.md) | Replay in a fresh approved target; the same fixed checks pass. |
| [Challenge 06: Semantic model + Fabric IQ](challenges/challenge-06.md) | Approve, create and query a model; answers reconcile to Gold. |

## Good to know

- Every challenge page has a **Goal**, **Prompts**, **Success criteria** and
  **Learning resources**; Challenges 00-04 also say what to do **If blocked**.
- There are no solution pages. Copilot generates each layer's code with you,
  and the fixed checks decide the result. If you are blocked, follow
  [repair and recovery](labs/bootcamp/recovery.md): the instructor can supply
  a stage's recovery cells, which you label as supplied, not generated.
- [Setup](labs/bootcamp/setup.md) is the reference for what the Challenge 01
  setup prompt creates. The [spec](specs/bootcamp-lakehouse.spec.md) is the
  contract and the [guardrails](.github/copilot-instructions.md) bound what
  Copilot may do.
- Keep source files immutable. Use only your confirmed workspace and
  lakehouse; change no capacity or permissions. Never paste credentials into
  prompts or commit credentials or environment-specific IDs.

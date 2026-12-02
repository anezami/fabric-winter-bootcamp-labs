# Instructor guide

**[Home](../README.md)**

This page is for the people who run the Zava Lakehouse Bootcamp. Participants only need the [README](../README.md), their challenge page and, if stuck, its walkthrough.

## Session plan (60 minutes)

| Time | What happens |
|---|---|
| 0:00–0:15 | Introduction: the Chloe story, the four layers, and a short demo of one prompt → plan → `approve` → **Run all** → PASS |
| 0:15–0:28 | [Challenge 01: Create the lakehouse and Bronze](../challenges/challenge-01.md) (13 min, includes the first Spark start) |
| 0:28–0:35 | [Challenge 02: Silver: keep every customer version](../challenges/challenge-02.md) (7 min) |
| 0:35–0:43 | [Challenge 03: Gold: link each sale to the right customer version](../challenges/challenge-03.md) (8 min) |
| 0:43–1:00 | [Challenge 04: Chloe moves: lake views and the November change](../challenges/challenge-04.md) (17 min) |

[Challenge 00](../challenges/challenge-00.md) is pre-work. Challenges [05](../challenges/challenge-05.md) and [06](../challenges/challenge-06.md) are optional, after the session.

## Before the session

- Give each participant one **empty** Fabric workspace on an **active** capacity (a shared capacity is fine) and their Fabric sign-in. Participants need a role that can create items (Contributor or higher).
- Make sure the tenant allows materialized lake views and schema-enabled lakehouses on the capacity's Spark runtime.
- In every participant workspace, open **Workspace settings** → **Data Engineering/Science** → **Spark settings** → **High concurrency** and turn on both **For notebooks** and **For pipeline running multiple notebooks**. The second setting lets the four pipeline steps share one Spark session: in our end-to-end test on an F2 capacity the Challenge 04 pipeline took about 10 minutes with it and about 18 minutes without it.
- Tell participants which Microsoft Entra tenant their Fabric account lives in. If they have several accounts, they sign in with `az login --tenant <tenant>`.
- Send [Challenge 00](../challenges/challenge-00.md) at least a day ahead. Pre-work is tools, clone, sign-in and read-only checks only: no lakehouses, files, notebooks or warm Spark sessions.
- For Challenge 05, give participants who want it a second empty workspace and Project Osmos access.
- If Copilot comes through the participants' company, check that Copilot CLI is allowed by policy.

## How the flow works

1. The participant pastes one numbered prompt (01–14).
2. Copilot shows a short plan (what it reads, creates or changes, and how we check it) and waits.
3. The participant replies `approve`, `change: <what>` or `stop`.
4. Copilot creates or saves the item and gives its Fabric link. It never runs notebooks or pipelines unless asked.
5. The participant selects **Run all** in one shared high concurrency session: **New high concurrency session** for Bronze, then the same session for Silver, Gold and MLV, so later notebooks start right away.
6. The PASS lines appear under the last cell. In Challenge 04, the participant selects **Run** on the pipeline; four **Succeeded** steps mean four PASS results.

Copilot loads its rules automatically from `.github/copilot-instructions.md` (the "lab rules"). Participants can list them with `copilot instruction`. That file holds every technical rule, so the prompts stay short.

## Where things live

| Path | What it is |
|---|---|
| `README.md`, `challenges/`, `walkthrough/` | Participant pages |
| `.github/copilot-instructions.md` | Lab rules that Copilot CLI loads automatically |
| `specs/bootcamp-lakehouse.spec.md` | Full technical contract: tables, columns, keys, write patterns and acceptance |
| `scripts/prepare-artifacts.py` | Builds the notebook shells (with the fixed check cells) and the pipeline definition locally |
| `scripts/validate-lakehouse.py` | The fixed checks that print the PASS lines |
| `data/bootcamp/` | Synthetic source CSVs; setup checks their exact bytes, so never edit them |
| `out/` | Local IDs, payloads and logs (ignored by Git) |

## Helping participants who are stuck

- **Behind schedule:** that's fine. Each walkthrough shows every step, the expected output and the deep-review notes. Unfinished stages count as incomplete, not failed.
- **Red cell with `AssertionError`:** a fixed check found a difference. The participant pastes the error into Copilot, approves the fix and selects **Run all** again. Never let anyone edit the check cells, the spec or the CSVs.
- **`TooManyRequestsForCapacity` or HTTP 430:** the shared capacity is busy. Wait a minute and run again; stagger runs if many participants share one capacity.
- **Slow first start:** the first Spark start can take 3–4 minutes on a small capacity (F2 in our test). Later notebooks reuse the high concurrency session and start right away. The pipeline starts fresh compute: about 10 minutes with high concurrency for pipelines turned on, about 18 without. Challenge 04 is the tightest slot, so start the pipeline as soon as the change file is uploaded.
- **Chloe still in Utrecht after the move:** select **Refresh** in the SQL analytics endpoint; it can lag right after a pipeline run.
- **Copilot wants to run something:** the lab rules tell it to wait for an explicit request. Remind participants that only `approve` counts.

Each walkthrough ends with a troubleshooting table for its challenge.

## After the session

- Participants can delete their own `lh_bootcamp`, notebooks and pipeline, or you can remove the workspaces.
- Pause or remove any capacity you created for the session.

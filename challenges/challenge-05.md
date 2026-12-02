# Challenge 05: Optional: Project Osmos

**[Home](../README.md)** - [Previous Challenge](challenge-04.md) - [Next Challenge](challenge-06.md)

> ⏱️ After the session · **Story so far:** Your lakehouse works. Now let one AI agent task build the same thing from scratch, next to yours.

## Goal

Hand one goal to Project Osmos and let it build the Bronze, Silver, Gold and lake view notebooks on its own, in a separate lakehouse `lh_bootcamp_osmos` in your own workspace. Osmos plans, writes and runs the code autonomously; you only start it and look at the result. Your own `lh_bootcamp` and notebooks stay untouched.

**You need:**

- Challenges 01–04 finished, with all four pipeline steps **Succeeded**.
- Access to Project Osmos. See [Project Osmos](https://github.com/microsoft/project-osmos) for setup.
- The Azure CLI signed in with your lab account as the default (`az account show`). Osmos uses that account to sign in.

## Prompts

Paste the prompt, then reply `approve`, `change: <what>` or `stop` to the plan.

### Let Osmos build it (11)

```text
11. Use Project Osmos to build the Bronze, Silver, Gold and MLV notebooks on its own, in a separate lakehouse lh_bootcamp_osmos in my workspace "<workspace name>". Name the notebooks nb_osmos_bronze, nb_osmos_silver, nb_osmos_gold and nb_osmos_mlv so I can tell them apart from mine.
```

Reply `approve` once. Copilot creates `lh_bootcamp_osmos` with the same starter files, starts one Osmos task and gives you a link to follow it in Fabric. Osmos works on its own, so you don't approve each layer. Ask Copilot "How is my Osmos task doing?" at any time.

> ⚠️ Don't run your own notebooks or pipeline while Osmos works: one workload at a time per workspace.

> 💡 **Cost:** Osmos keeps Spark and AI agents busy for a while (often more than an hour). Spark compute shows in the Microsoft Fabric Capacity Metrics app, and AI tokens on the Project Osmos consumption page. On a small capacity such as F2, Osmos can be throttled and other work in the same capacity slows down; a larger capacity runs it much more smoothly.

## Success criteria

- Osmos finishes, and your workspace holds `nb_osmos_bronze`, `nb_osmos_silver`, `nb_osmos_gold` and `nb_osmos_mlv`, each marked "Created by Project Osmos" and bound to `lh_bootcamp_osmos`.
- Each Osmos notebook shows its PASS lines under the last cell.
- Your own `lh_bootcamp` and `nb_bootcamp_*` notebooks are unchanged.
- Compare the Osmos notebooks with the ones you built in Challenges 01–04.

## Learning resources

- [Project Osmos](https://github.com/microsoft/project-osmos)
- [Data engineering agent best practices](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices)
- [Microsoft Fabric Capacity Metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)

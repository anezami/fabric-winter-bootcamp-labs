# Challenge 05: Optional: Project Osmos

**[Home](../README.md)** - [Previous Challenge](challenge-04.md) - [Next Challenge](challenge-06.md)

> ⏱️ After the session · **Story so far:** Your lakehouse works. Now let one AI agent task build the same thing from scratch.

## Goal

Hand one goal to Project Osmos and let it build the Bronze, Silver, Gold and lake view notebooks on its own in a second, empty workspace. Osmos plans, writes and runs the code autonomously; you only start it and look at the result.

**You need:**

- A second, empty workspace and access to Project Osmos. See [Project Osmos](https://github.com/microsoft/project-osmos) for setup.
- The Azure CLI signed in with your lab account as the default (`az account show`). Osmos uses that account to sign in.

## Prompts

Paste the prompts one at a time. After each plan, reply `approve`, `change: <what>` or `stop`.

### Prepare the second workspace (03)

Close Copilot and start it again with `copilot`. Then paste prompt 03 from [Challenge 01](challenge-01.md) with your **second** workspace name, and reply `approve`.

### Let Osmos build it (11)

```text
11. Use Project Osmos to build the Bronze, Silver, Gold and MLV notebooks for lh_bootcamp in my second workspace "<second workspace name>", on its own from start to finish.
```

Reply `approve` once to start the task. Copilot gives you a link to follow Osmos in Fabric. Osmos works on its own, so you don't approve each layer. Ask Copilot "How is my Osmos task doing?" at any time.

> 💡 **Cost:** Osmos keeps Spark and AI agents busy for a while. Spark compute shows in the Microsoft Fabric Capacity Metrics app, and AI tokens on the Project Osmos consumption page. On a small capacity such as F2, other work in the same capacity can slow down or be throttled while Osmos runs.

## Success criteria

- Osmos finishes, and the workspace holds `nb_bootcamp_bronze`, `nb_bootcamp_silver`, `nb_bootcamp_gold` and `nb_bootcamp_mlv`.
- Compare its notebooks with the ones you built in Challenges 01–04.

## Learning resources

- [Project Osmos](https://github.com/microsoft/project-osmos)
- [Data engineering agent best practices](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices)
- [Microsoft Fabric Capacity Metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)

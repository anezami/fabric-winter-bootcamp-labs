# Challenge 05: Optional: Project Osmos

**[Home](../README.md)** - [Previous Challenge](challenge-04.md) - [Next Challenge](challenge-06.md)

> ⏱️ After the session · **Story so far:** Your lakehouse works. Now let one AI agent task build the same thing from scratch.

## Goal

Let Project Osmos build the Bronze, Silver, Gold and lake view notebooks in a second, empty workspace, and compare its result with the same built-in checks.

**You need:** a second, empty workspace from the instructor and access to Project Osmos. See [Project Osmos](https://github.com/microsoft/project-osmos) for setup.

## Prompts

Paste the prompts one at a time. After each plan, reply `approve`, `change: <what>` or `stop`.

### Prepare the second workspace (03)

Close Copilot and start it again with `copilot`. Then paste prompt 03 from [Challenge 01](challenge-01.md) with your **second** workspace name, and reply `approve`.

### Let Osmos build it (11)

```text
11. Use Project Osmos to build the Bronze, Silver, Gold and MLV notebooks for lh_bootcamp in my second workspace "<second workspace name>". Ask for my approval before each layer, and stop when all four notebooks pass their checks.
```

Approve each layer when Osmos asks. To finish the story, paste prompts 08, 09 and 10 as in [Challenge 04](challenge-04.md).

> 💡 **Cost:** Spark compute shows in the Microsoft Fabric Capacity Metrics app, and AI tokens on the Project Osmos consumption page.

## Success criteria

- Every notebook shows the same PASS output as in Challenges 01–04.
- After the pipeline run, Chloe is Amsterdam, Premium now and Utrecht, Plus for O1003.

## Learning resources

- [Project Osmos](https://github.com/microsoft/project-osmos)
- [Data engineering agent best practices](https://learn.microsoft.com/en-us/fabric/data-engineering/data-engineering-agent-best-practices)
- [Microsoft Fabric Capacity Metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)

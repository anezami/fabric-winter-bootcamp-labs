# Challenge 07: Optional: Semantic model and Fabric IQ

**[Home](../README.md)** - [Previous Challenge](challenge-06.md)

> ⏱️ After the session · **Story so far:** Your Gold tables are ready. Now make them easy to ask questions about.

## Goal

Let Copilot design a semantic model on your Gold fact and dimension tables, create it after your approval, and then ask it a question in plain language with Fabric IQ. No lake views or Osmos build are needed.

**You need:**

- Challenge 04 completed.
- Power BI authoring rights, usually Pro or PPU. A Fabric capacity or a Copilot plan alone isn't enough.
- The Fabric IQ connection in Copilot CLI: follow the [Fabric IQ MCP setup](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp). Sign it in with the same account you use for your lab workspace; with another account, Fabric IQ can't find your model.

## Prompts

Paste the prompts one at a time. After each plan, reply `approve`, `change: <what>` or `stop`.

### Design the model (12)

```text
12. Propose a Direct Lake semantic model on my lh_bootcamp Gold fact and dimension tables that explains daily sales by date, store and channel. Don't use the optional lake views. Suggest a few measures and explain each in plain words. If you include customers, link sales to the customer version that was valid at purchase. Show me the design first; don't create anything.
```

Read the measures and what they mean. Ask "why?" or reply `change: <what>` until the design makes sense.

### Create and check it (13)

```text
13. Create the semantic model as approved, refresh it and check every measure against the Gold tables. Don't create a report.
```

Reply `approve`. Copilot creates the model and compares every measure with the Gold tables.

### Ask a question (14)

```text
14. Use Fabric IQ to ask my semantic model: which date, store and channel had the highest net sales, and how much? Show the numbers and tell me which model you used.
```

> 💡 **Try more:** ask Fabric IQ your own questions about Zava's sales.

### Bonus: a simple report (15)

```text
15. Create a simple Power BI report on my semantic model: one page with the Net Sales, Units and Orders totals, and a table of net sales by date, store and channel. Show me the plan first.
```

Reply `approve`, then open the report link Copilot gives you.

## Success criteria

- The model refreshes without errors.
- Every measure matches the Gold tables: seven daily groups, 516.73 in total.
- Fabric IQ answers prompt 14 with 15 October 2026, Zava Antwerp, app, 129.99.
- If customers are in the model, O1003 still counts as Utrecht, Plus.
- Bonus: the report shows 516.73 net sales, 16 units and 7 orders, and seven table rows.

## Learning resources

- [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)
- [Microsoft Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)
- [Fabric IQ MCP capabilities and setup](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp)
- [Understand star schema](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
- [Power BI report format (PBIR)](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report)

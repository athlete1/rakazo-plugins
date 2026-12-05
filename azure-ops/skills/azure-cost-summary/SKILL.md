---
name: azure-cost-summary
description: Summarize Azure cost by resource group for a day or week, including top movers and anomalies, using a connected Azure MCP Server. Use when the user asks about Azure spend, cost spikes, or which resource groups moved the most.
---

# Azure cost summary

Use the connected Azure MCP Server. Prefer read-only tools. Confirm the subscription first (`azmcp subscription list` if needed). Command names below follow the official Azure MCP CLI reference; list tools and use live names if they differ (namespace mode uses one tool per service).

## Important limitation

As documented in the current Azure MCP Server command reference, **there is no Cost Management usage-query command** (`azmcp costmanagement ...` is not in the official catalog). `azmcp pricing get` returns **public retail catalog prices**, not actual billed spend. Do not present retail prices as the bill.

For actual spend:

1. List tools on the connected Azure MCP Server (and any other Azure-related MCP server the user has connected). If a real cost-query tool is present (for example a later `costmanagement` command, or `query_costs` on a separately connected Azure Resource Manager MCP server), use it. Typical useful shape: scope = subscription, granularity = `Daily`, group by `ResourceGroupName` (and maybe `ServiceName`), timeframe = last 1–7 days or the range the user asked for.
2. If no actual-cost tool exists, say so clearly. Then still add useful cost *context* from documented tools:
   - `azmcp optimization recommendation list` (optional `--top`), plus `azmcp optimization recommendation explain` or `alternatives` for items the user wants to understand
   - `azmcp advisor recommendation list` / `azmcp advisor recommendation summary` (category Cost when the tool supports it)
   - `azmcp advisor insight list` for pre-aggregated idle-resource and savings KPIs when the scope supports it
   - `azmcp insights get --scope subscription --subscription <sub> --query "Prioritise cost patterns and unusual spend"` when that tool is available
   - `azmcp group list` so you can name resource groups correctly

Do not invent dollar amounts you did not read from a cost or recommendation tool.

## When you do have actual cost rows

- Summarize daily (or weekly) totals per resource group.
- Call out top movers versus the prior period (biggest increases and decreases).
- Flag anomalies (a sudden jump, a new resource group, or spend appearing where there was none).
- If the user has a spending limit or monthly credit, compare burn rate and remaining headroom. Do not recommend lifting a spending limit.
- Stay read-only. Do not create budgets, alerts, or reservations unless explicitly asked.

If Azure MCP is not connected, ask the user to connect it and enable **Use in this bot**.

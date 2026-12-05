---
name: azure-incident-runbook
description: Investigate an Azure incident with resource health, recent deployments, and App Insights or Log Analytics queries for error spikes and failing dependencies, then summarize next steps. Use when something is broken in Azure, errors spiked, or the user wants an incident briefing.
---

# Azure incident runbook

Use the connected Azure MCP Server, read-only. Confirm the subscription and the affected app or resource if the user named one. Command names follow the official Azure MCP CLI reference and the [Monitor tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-monitor). List tools if names differ.

## Hard rules

- Do not restart, redeploy, scale, or change settings unless the user explicitly asks.
- Redact secrets, connection strings, tokens, and personal data in log excerpts. Tell the user if a secret may have leaked.
- KQL passed to Monitor tools must be safe: the server rejects management commands (`.drop`, `.alter`, and similar) and tautologies. Keep queries short and scoped.

## Workflow

1. **Health:** `azmcp resourcehealth availability-status get` for the resource or group, and `azmcp resourcehealth health-events list` with `--event-type ServiceIssue --status Active` (widen the window if needed).
2. **Recent changes:** `azmcp monitor activitylog list` for the resource (`--hours` as needed, event level `Error` or `Warning` when you want failures). For an App Service app, also `azmcp appservice webapp deployment get` and, if useful, `azmcp appservice webapp diagnostic list` or `diagnose`.
3. **Logs and telemetry:**
   - `azmcp monitor workspace list --subscription <sub>` then `azmcp monitor table list` to see tables.
   - Query Analytics tables with `azmcp monitor workspace log query --subscription <sub> --workspace <workspace> --table <table> --query <kql> [--hours] [--limit]`.
   - Or `azmcp monitor resource log query` with the resource ID when you are scoped to one resource.
   - For Basic or Auxiliary tables, use `azmcp monitor workspace log search` (the `--query` must start with `|` and omit the table name).
   - Useful tables and shapes: `AppExceptions` or `exceptions` (error spikes), `AppDependencies` or `dependencies` (failing calls), `AppRequests` or `requests` (failed requests). Summarize counts by operation or dependency over the incident window. You can also use `azmcp monitor metrics query` when metrics are enough.
4. Optional: `azmcp applicationinsights recommendation list`, `azmcp appservice webapp get`, `azmcp containerapps list` for the involved apps.

## Report

- What looks broken (symptoms, start time, affected resources)
- Platform vs application (Service Health or Resource Health vs app errors)
- What changed recently (deployments, activity log)
- Error spikes and failing dependencies, with a short redacted excerpt
- Concrete next steps, in order, without taking write actions

If Azure MCP is not connected, ask the user to connect it and enable **Use in this bot**.

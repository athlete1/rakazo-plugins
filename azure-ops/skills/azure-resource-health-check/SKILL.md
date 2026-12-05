---
name: azure-resource-health-check
description: Report unhealthy Azure resources and Service Health incidents that affect a subscription, using a connected Azure MCP Server. Use when the user asks if Azure is down, which resources are unhealthy, or whether there is an incident.
---

# Azure resource and service health check

Use the connected Azure MCP Server. Confirm the subscription (`azmcp subscription list` if needed). Command names follow the official Azure MCP CLI reference and the [Resource Health tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-resource-health). List tools if names differ.

## Workflow

1. Resource availability — `azmcp resourcehealth availability-status get --subscription <sub>`. Omit `--resourceId` to list the subscription (or pass `--resource-group` to narrow). Status values include `Available`, `Unavailable`, `Degraded`, and `Unknown`.
2. Service Health events — `azmcp resourcehealth health-events list --subscription <sub>`. Start with `--event-type ServiceIssue` and `--status Active`. Widen to `PlannedMaintenance`, `HealthAdvisory`, or `Security`, or a time range (`--query-start-time` / `--query-end-time` in ISO 8601), when the user wants history. Results include `trackingId`, `title`, `summary`, `eventType`, `status`, `startTime`, `endTime`, and `impactedServices`.
3. Optional context: `azmcp group list`, or `azmcp advisor recommendation list` / `azmcp applicationinsights recommendation list` if reliability recommendations would help.

## Report

- Unhealthy resources first (`Unavailable` and `Degraded`), with resource name, type, group, status, and reason.
- Active Service Health incidents that appear to affect this subscription, with tracking ID and impacted services.
- Planned maintenance only if it is soon or the user asked for it.
- Stay read-only. Do not change resources or open support tickets unless asked.

If the tool returns nothing, say whether that means everything is `Available` or that permissions were missing.

If Azure MCP is not connected, ask the user to connect it and enable **Use in this bot**.

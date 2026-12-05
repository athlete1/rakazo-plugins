# Azure operations plugin

Skills-only (no `mcp.json`). These skills assume Microsoft's official [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/) is already connected in Rakazo and enabled with **Use in this bot**.

This plugin does not ship the server. The official Azure MCP Server is commonly run as local `stdio` (`azmcp server start`), and Rakazo plugins cannot wrap stdio or localhost endpoints. Connect whatever supported remote or already-installed Azure MCP connection you have, preferably started with `--read-only`.

Command names in the skills follow the official CLI reference in [azmcp-commands.md](https://github.com/microsoft/mcp/blob/main/servers/Azure.Mcp.Server/docs/azmcp-commands.md) and the [tools catalog](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/). In default **namespace** mode the server exposes one tool per service namespace (for example `monitor`, `keyvault`, `resourcehealth`) that routes to operations; in **all** mode, tools look like `azmcp_subscription_list`. If a name fails, list tools (or use `azmcp tools list` / the namespace `learn` parameter) and use the live equivalents.

## Skills

- `azure-cost-summary` — daily or weekly cost view by resource group, top movers, and anomalies
- `azure-resource-health-check` — unhealthy resources and Service Health incidents
- `azure-orphaned-resources` — report unattached disks, idle public IPs, empty plans or environments, unused NICs, and old snapshots (report only)
- `azure-incident-runbook` — health, recent deployments, App Insights / Log Analytics error spikes, and next steps
- `azure-keyvault-expiry` — secret, certificate, and key *expiry metadata only* (never values)

## Hard rules (all skills)

- Read-only by default. Any create, update, delete, or spend-changing action needs an explicit ask.
- Never print secrets, keys, connection strings, or secret values from logs.
- Respect known spending limits or monthly credits; call out burn rate against the remaining amount when you have those numbers.
- Ask for the subscription (and tenant, if needed) if it is not already in context. Do not invent subscription IDs.

## Authentication

Whatever the connected Azure MCP Server requires (usually Azure CLI or Microsoft Entra sign-in). This plugin has no sign-in of its own.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/azure-ops` → **Preview** → **Add skills**.

Separately connect Azure MCP and choose **Use in this bot**. Installs are pinned to a commit; to update, remove the plugin and install it again.

## Try it

"Check resource health for this subscription and list any active Service Health incidents." (Provide the subscription name or ID.)

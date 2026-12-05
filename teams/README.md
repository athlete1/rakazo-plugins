# Teams plugin

Skills-only (no `mcp.json`). These skills work with a Microsoft Teams or Work IQ MCP server that **you add yourself** in Rakazo.

This plugin cannot ship `mcp.json` because Microsoft's hosted Teams server URL includes your tenant ID:

`https://agent365.svc.cloud.microsoft/agents/tenants/{tenant_id}/servers/mcp_TeamsServer`

Rakazo rejects `${VAR}` placeholders, and a real tenant ID must not be stored in this repository. Replace `{tenant_id}` with your Entra tenant ID only in the Rakazo UI.

## Recommended server for new projects

Microsoft recommends **Work IQ MCP** (generic tools that discover resource paths at runtime) for new projects, not the workload-specific Teams server. The Teams server (`mcp_TeamsServer`, preview) is retained for testing and backward compatibility and is not meant for production or new work. See [Understand MCP server options in Agent 365](https://learn.microsoft.com/en-us/microsoft-agent-365/tooling-servers-overview) and the [Teams reference (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-teams-tools).

Work IQ MCP tool names are documented in the [Work IQ MCP tool reference](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/mcp/tool-reference) (`search_paths`, `get_schema`, `fetch`, and others). Use the current Work IQ MCP connection documentation for the endpoint, and add that URL in Rakazo the same way if you use Work IQ.

## How to add the server in Rakazo

1. In the Microsoft 365 admin center, confirm **Agent 365** is available to your tenant and that an administrator has enabled the server in the **Tools** registry and granted admin consent. Availability depends on tenant, region, rollout, **licensing**, and policy. This is preview functionality and can change.
2. Open Rakazo **Integrations** → **+** → **Manage MCP servers**.
3. Add a remote HTTPS server. For the legacy Teams server, use the tenant-specific URL above (your tenant ID, not a placeholder). For Work IQ MCP, use the endpoint from Microsoft's current Work IQ MCP docs.
4. **Sign in** with an Entra **work** account. Use **delegated** permissions for the signed-in user. Do not configure app-only (application permission) access for these skills.
5. With a bot selected, choose **Use in this bot**.
6. Install this plugin's skills: **Integrations** → **+** → **From GitHub** → paste
   `https://github.com/athlete1/rakazo-plugins/tree/main/teams` → **Preview** → **Add skills**.

Installs are pinned to a commit. To update the skills, remove the plugin and install it again. Updating the MCP URL is done in **Manage MCP servers**, not in this repo.

## Skills

- `teams-channel-digest` — summarize recent channel or chat activity
- `teams-find-decision` — find a decision in a thread and cite the messages
- `teams-draft-post` — always draft text for a person to review; do not post unless explicitly asked
- `teams-thread-to-work-items` — turn a thread into draft GitHub issues or Azure DevOps work items

## Try it

"Summarize this week's messages in the engineering channel and list open questions." (Name the team and channel, or paste a link.)

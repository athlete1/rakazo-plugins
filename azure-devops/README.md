# Azure DevOps plugin

Wraps Microsoft's official **remote** Azure DevOps MCP server (streamable HTTP, hosted by Azure DevOps). This is not the local `stdio` server.

Documented in [Set up the remote Azure DevOps MCP Server](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops). Microsoft also documents that you may omit the organization name from the URL and pass it as context on each tool call. This plugin uses that org-agnostic URL so the files never contain an organization name.

## MCP server

| Server name in `mcp.json` | URL | Auth |
| --- | --- | --- |
| `azure-devops` | `https://mcp.dev.azure.com/` | Microsoft Entra ID (OAuth) |

After you sign in, tell the bot your Azure DevOps **organization** and **project** names. The bot must pass the organization as context on every tool call because it is not in the URL.

Tool names in the skills follow the public tool catalog in [microsoft/azure-devops-mcp TOOLSET.md](https://github.com/microsoft/azure-devops-mcp/blob/main/docs/TOOLSET.md), which Microsoft says is being aligned with the remote server. Confirm with `list tools` after connect.

## Skills

- `ado-work-item-triage` — find, write, and triage work items
- `ado-pull-request-review` — review Azure Repos pull requests
- `ado-pipeline-triage` — diagnose failed pipeline or build runs

## Authentication

1. Choose **Sign in** on the installed server and complete Microsoft Entra ID sign-in.
2. The Azure DevOps organization must be backed by a Microsoft Entra tenant. Standalone Microsoft account (MSA) organizations are not supported by the remote server.
3. If dynamic client registration is unavailable, register an Entra app with the Rakazo callback URL and enter the client ID and optional secret under **Manage MCP servers** → edit the server → **Advanced**.
4. Do not put PATs, org names, or `${VAR}` placeholders in these files.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/azure-devops` → **Preview** → **Connect** → **Add skills** → sign in → **Use in this bot**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

"List my active work items in this Azure DevOps organization and project, and flag anything blocked." (Provide the organization and project names in the chat.)

# Rakazo plugins

Public plugin pack for [Rakazo](https://rakazo.com/). Each folder is a self-contained
plugin you can install on its own. Rakazo reads the plugin files; it never runs code
from this repository.

These plugins are aimed at .NET and Azure engineers who work in GitHub every day.
They wrap officially documented remote MCP servers (HTTPS only) and add skills that
teach bots how to use those tools well. One plugin is skills-only and needs no
server.

Source of truth for the plugin format: [Build a plugin](https://rakazo.com/docs/build-a-plugin/).

## Plugins

| Plugin | What it is | Install URL |
| --- | --- | --- |
| [github](github/) | GitHub official remote MCP (default + documented read-only endpoint) plus skills for PR review, issues, Actions, repo digests, and release notes | https://github.com/athlete1/rakazo-plugins/tree/main/github |
| [microsoft-learn](microsoft-learn/) | Microsoft Learn docs MCP (no auth) plus skills for cited answers and official code samples | https://github.com/athlete1/rakazo-plugins/tree/main/microsoft-learn |
| [azure-devops](azure-devops/) | Azure DevOps official remote MCP (org-agnostic URL) plus skills for work items, PRs, and pipelines | https://github.com/athlete1/rakazo-plugins/tree/main/azure-devops |
| [dev-workflow](dev-workflow/) | Skills only: coding briefs, PR descriptions, ADRs, a .NET review checklist, and docs-as-code layout | https://github.com/athlete1/rakazo-plugins/tree/main/dev-workflow |
| [context7](context7/) | Context7 remote MCP for up-to-date library docs and examples | https://github.com/athlete1/rakazo-plugins/tree/main/context7 |

## How to install in Rakazo

1. Open **Integrations**.
2. Choose **+** → **From GitHub**.
3. Paste the plugin folder URL from the table above (not the repository root, unless you only want one plugin at the root).
4. Choose **Preview**. Check the servers, skills, and any skipped parts.
5. Choose **Connect** to install the connector (plugins with `mcp.json`).
6. Choose **Add skills** in the Skills section if the plugin includes skills.
7. Sign in if the plugin's README says the server needs authentication.
8. With a bot selected, choose **Use in this bot** for the server, then try a real task from that plugin's README.

If preview skips a part, fix the files and preview again before relying on the install. A valid preview does not prove that tool calls or sign-in work; test one real call after connecting.

## Authentication notes

Do not put tokens, keys, or `${VAR}` placeholders in plugin files. Rakazo rejects those. Sign in or add a token only in the Rakazo UI after install.

- **github:** Sign in via OAuth on the installed server. If dynamic client registration is unavailable, register a GitHub App or OAuth app with the Rakazo callback URL, then enter the client ID and secret under **Manage MCP servers** → edit the server → **Advanced**. A personal access token also works in **Access token (optional)**, but a GitHub App is preferred. The plugin also exposes a documented read-only server named `github-readonly`. Enable that one in a bot if you want read tools only.
- **microsoft-learn:** No authentication. It can work immediately after **Connect** and **Use in this bot**.
- **azure-devops:** Sign in via Microsoft Entra ID (OAuth). The Azure DevOps organization must be backed by a Microsoft Entra tenant; standalone Microsoft account organizations are not supported by the remote server. If dynamic client registration is unavailable, register an Entra app with the Rakazo callback and enter the client ID and secret under **Manage MCP servers** → edit the server → **Advanced**. The plugin uses the documented org-agnostic URL `https://mcp.dev.azure.com/`, so tell the bot your organization and project names; it must pass the organization as context on each tool call. Do not put an organization name in the plugin files.
- **dev-workflow:** No server and no authentication. Add the skills and use them with any bot.
- **context7:** Prefer **Sign in** via OAuth (the plugin points at the documented `/mcp/oauth` endpoint). If your client cannot complete OAuth, create a Context7 API key and paste it under **Manage MCP servers** → edit the server → **Advanced** → **Access token (optional)**.

Each plugin folder also has a README with the same notes and a short test prompt.

## How to update

Installs are pinned to a commit. Changing `version` in `plugin.json` does not update an existing install. To pick up changes:

1. Remove the installed plugin in Rakazo.
2. Install it again from the same GitHub folder URL.
3. Preview first if the files changed recently, then **Connect** / **Add skills** again and re-enable **Use in this bot**.

## What is not in this repo

- No local `stdio` or localhost MCP servers. Rakazo plugins only support remote HTTPS servers.
- This repository is not submitted to the Rakazo marketplace from here. You can install directly from GitHub.
- Tool names in skills follow official docs at the time these files were written. If a server changes its tools, trust `list tools` from the live server and update the skill.

## License

MIT. See [LICENSE](LICENSE).

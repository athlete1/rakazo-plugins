# GitHub plugin

Wraps GitHub's official remote MCP server and adds skills for everyday repository work.

## MCP servers

Both URLs are documented in GitHub's [remote server guide](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md).

| Server name in `mcp.json` | URL | Purpose |
| --- | --- | --- |
| `github` | `https://api.githubcopilot.com/mcp/` | Default toolset, including write tools the signed-in account can use |
| `github-readonly` | `https://api.githubcopilot.com/mcp/readonly` | The same default toolset, restricted to read-only tools |

Enable **one** of these on a bot unless you have a reason to expose both. Prefer `github-readonly` on bots that should only inspect repositories. Use `github` when the bot must comment, open issues, or open pull requests.

## Skills

- `github-pr-review` — review a pull request with the current GitHub MCP tools
- `github-issue-triage` — search, write, and triage issues
- `github-actions-triage` — diagnose failing workflow runs
- `github-repo-digest` — summarize the current state of a repository
- `github-release-notes` — draft release notes from merged work since the last tag

## Authentication

Sign in via OAuth on the installed server (**Sign in** in Rakazo after **Connect**).

If dynamic client registration is unavailable, register a GitHub App (preferred) or an OAuth app with the Rakazo callback URL, then enter the client ID and optional secret under **Manage MCP servers** → edit the server → **Advanced**.

A personal access token also works in **Access token (optional)** under **Advanced**, but a GitHub App is preferred over a PAT.

Do not put tokens, client secrets, or `${VAR}` placeholders in these files.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/github` → **Preview** → **Connect** → **Add skills** → **Use in this bot**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

After sign-in, ask: "Summarize my open pull requests and point out anything waiting on me."

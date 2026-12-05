# Context7 plugin

Wraps Context7's official remote MCP server so bots can look up current library documentation and examples (useful for .NET, Azure SDKs, and everything else that is not only on Microsoft Learn).

The remote URL and OAuth variant are documented in [Context7 installation](https://context7.com/docs/installation), [MCP clients](https://context7.com/docs/resources/all-clients), and [Set up OAuth](https://context7.com/docs/howto/oauth).

## MCP server

| Server name in `mcp.json` | URL | Auth |
| --- | --- | --- |
| `context7` | `https://mcp.context7.com/mcp/oauth` | OAuth (preferred in Rakazo) |

Context7 also documents `https://mcp.context7.com/mcp` with an `Authorization: Bearer` API key. This plugin uses the OAuth endpoint so you can **Sign in** without putting a key in the plugin files.

Documented tools:

- `resolve-library-id` — resolve a library name to a Context7 library ID
- `query-docs` — fetch current documentation and examples for that library

## Skills

- `context7-library-docs` — resolve a library, query its docs, and cite what you used

## Authentication

1. After **Connect**, choose **Sign in** and complete Context7 OAuth (pick the teamspace Context7 asks for).
2. If OAuth is not available in your client, create a Context7 API key and paste it under **Manage MCP servers** → edit the server → **Advanced** → **Access token (optional)**. You may need to point that installed server at `https://mcp.context7.com/mcp` instead of the `/mcp/oauth` URL; do that in the Rakazo UI, not by putting a key in this repo.
3. Do not put API keys or `${VAR}` placeholders in these files.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/context7` → **Preview** → **Connect** → **Add skills** → **Sign in** → **Use in this bot**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

"Query current docs for the Azure.Identity .NET library and show the recommended way to use DefaultAzureCredential."

# Microsoft Learn plugin

Wraps the official Microsoft Learn MCP server so bots can answer .NET and Azure questions from current documentation and official samples.

The endpoint and the "no authentication" requirement are documented in [Microsoft Learn MCP Server overview](https://learn.microsoft.com/en-us/training/support/mcp) and the [developer reference](https://learn.microsoft.com/en-us/training/support/mcp-developer-reference).

## MCP server

| Server name in `mcp.json` | URL | Auth |
| --- | --- | --- |
| `microsoft-learn` | `https://learn.microsoft.com/api/mcp` | None. Public, no charge. |

The endpoint uses streamable HTTP. Opening it in a browser may return HTTP 405; that is expected. It is meant for MCP clients, not manual browsing.

Documented tools (confirm with `list tools` after connect, because Microsoft may add or rename tools):

- `microsoft_docs_search` — search official Learn documentation
- `microsoft_docs_fetch` — fetch a complete article
- `microsoft_code_sample_search` — search official code samples

## Skills

- `microsoft-learn-answer` — answer questions with citations from official docs
- `microsoft-learn-samples` — find official code samples

## Authentication

None. After **Connect**, choose **Use in this bot** and ask a question.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/microsoft-learn` → **Preview** → **Connect** → **Add skills** → **Use in this bot**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

"How do I authenticate an Azure Container App to Azure SQL using a managed identity? Cite current Learn docs."

# Dev workflow plugin

A skills-only plugin (no `mcp.json`). It teaches bots how to write a clean coding brief, a PR description, an architecture decision record, a .NET-focused code review, and a docs-as-code layout for a central platform documentation repo.

These skills do not call a dedicated MCP server. Combine them with the `github` or `azure-devops` plugins when the bot also needs to read or write in a repository.

## Skills

- `write-coding-brief` — brief a change with scope, constraints, and a definition of done
- `write-pr-description` — write a complete pull request description
- `write-architecture-decision` — write an ADR
- `dotnet-code-review` — review .NET code against a practical checklist
- `docs-as-code-platform` — set up or extend a platform-docs repo and per-service `docs/` folders

## Authentication

None.

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/dev-workflow` → **Preview** → **Add** / **Add skills**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

"Write a coding brief for adding gRPC to an existing ASP.NET Core API, with a definition of done."

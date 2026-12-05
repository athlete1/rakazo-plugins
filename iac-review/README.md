# IaC review plugin

Skills-only (no `mcp.json`). These skills help review Bicep and Terraform changes, apply Azure naming and tagging conventions, and insist on a what-if or plan before apply.

They do not need their own server. Pair them with the `github` or `azure-devops` plugins when the change lives in a pull request. If Microsoft's Azure MCP Server is connected, you can also use documented tools such as `azmcp bicepschema get` and `azmcp azureterraform azurerm get` / `avm` / `conftest`.

## Skills

- `bicep-pr-review` — review a Bicep (or ARM) pull request
- `terraform-pr-review` — review a Terraform pull request for Azure
- `azure-naming-and-tagging` — check or propose names and tags, with CAF-based defaults you can override
- `iac-safe-deploy` — run what-if or plan, review deletes and replacements, and require approval before apply (especially in production)

## Install

In Rakazo: **Integrations** → **+** → **From GitHub** → paste
`https://github.com/athlete1/rakazo-plugins/tree/main/iac-review` → **Preview** → **Add skills**.

Installs are pinned to a commit. To update, remove the plugin and install it again.

## Try it

"Review the Bicep changes in this pull request for security, naming, and destructive changes."

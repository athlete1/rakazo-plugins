---
name: terraform-pr-review
description: Review a Terraform pull request for Azure, including plan impact, security, and module quality. Use when the user asks for a Terraform review or a PR that changes .tf files, modules, or a Terraform plan.
---

# Review a Terraform pull request

Read the actual `.tf` diff, and the plan file or plan comment if one is attached. If the change is on GitHub or Azure DevOps, use that plugin's PR skill to fetch files and (only if asked) post the review.

## What to check

- **Intent vs diff:** resources, modules, and variables match the PR description. State backend and workspaces are not changed casually.
- **Plan impact:** prefer a checked-in or CI plan. Look for `destroy`, replacement (`+/-` or forces replacement), and unexpected creates. A review without a plan should say so and stay conservative.
- **Security:** no secrets in `.tf`, `.tfvars`, or plan output. Sensitive variables marked `sensitive`. Prefer managed identity over access keys. Tighten NSGs, public IPs, and storage public access.
- **Azure modules and providers:** prefer Azure Verified Modules when the repo uses them. If Azure MCP is connected, documented helpers include `azmcp azureterraformbestpractices get`, `azmcp azureterraform azurerm get --resource-type <type>`, `azmcp azureterraform avm list` / `avm get`, and `azmcp azureterraform conftest workspace` or `conftest plan` when a workspace or plan folder is available. List tools if names differ.
- **State and blast radius:** `terraform state rm/mv`, provider or major module upgrades, and changes to `lifecycle.prevent_destroy` need a clear explanation.
- **Naming and tags:** follow the repo's convention, or the `azure-naming-and-tagging` skill defaults.

## Rules

- One unit of work per PR.
- Do not merge, approve, or run `terraform apply` unless the user explicitly asked, and never apply to production without the `iac-safe-deploy` approval path.

Group findings as **Blockers**, **Should fix**, and **Nits**, with file and line evidence.

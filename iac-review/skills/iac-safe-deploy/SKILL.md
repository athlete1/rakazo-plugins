---
name: iac-safe-deploy
description: Deploy Azure infrastructure only after a what-if or Terraform plan, a review of deletes and replacements, and explicit approval for production. Use when the user wants to deploy Bicep, ARM, or Terraform, or asks whether a plan is safe to apply.
---

# Safe IaC deploy

Never apply first. Always produce a preview, review it, and wait for approval when the target is production or the plan contains destroys or replacements.

## Preview (required)

- **Bicep / ARM:** `az deployment group what-if` or `az deployment sub what-if` (or the pipeline task that wraps them), against the intended subscription, resource group, and parameter file. Do not run `az deployment ... create` yet.
- **Terraform:** `terraform plan` (or `terraform plan -out=...`) in the correct workspace, with the intended var files. Do not run `terraform apply` yet.
- If Azure MCP is connected, it may help with schema or policy checks (`azmcp bicepschema get`, `azmcp azureterraform conftest plan --plan-folder <folder>`). The official Azure MCP command reference does not replace ARM what-if or `terraform plan`. If a dedicated what-if tool appears when you list tools, you may use it. `azmcp deploy plan get` is for Azure Developer CLI style deploy plans, not a substitute for ARM what-if unless the project is actually an azd project.

## Review the preview

Call out, with resource names:

- **Deletes / destroys**
- **Replacements** (force-new, or Bicep/ARM delete+create)
- Creates and in-place changes, briefly
- Scope surprises (wrong subscription, group, or region)
- Secrets appearing in the plan output (redact them)

## Approval

- **Production** (or any environment the user treats as production): do not apply until the user explicitly approves **this** plan or what-if, including the deletes and replacements you listed.
- Non-production: still show the preview first. Apply only if the user asked to deploy and the plan has no unexpected destroys.
- If the code changes after the preview, run a new what-if or plan. Do not apply a stale plan.

## Apply

Only after approval, use the same parameter files, workspace, and scope as the preview. Prefer the saved Terraform plan file. Report the result and any failed resources. Never set a spending limit higher, and never skip what-if "because it is a small change."

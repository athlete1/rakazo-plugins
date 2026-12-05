---
name: bicep-pr-review
description: Review a Bicep or ARM pull request for correctness, security, naming, and destructive changes. Use when the user asks for a Bicep review, an ARM template review, or a PR that changes .bicep or ARM JSON files.
---

# Review a Bicep pull request

Read the actual diff before commenting. If the change is on GitHub or Azure DevOps, use that plugin's PR skill to fetch files and (only if asked) post the review.

## What to check

- **Intent vs diff:** modules, parameters, and outputs match the PR description. Parameter defaults are safe for the target environment.
- **API versions and schema:** prefer current stable API versions. If Azure MCP is connected, `azmcp bicepschema get --resource-type Microsoft.Xxx/yyy` (ARM type format) can confirm properties. List tools if the name differs.
- **Security:** no secrets, keys, or connection strings in parameters, outputs, or source. Use Key Vault references or secure parameters. Public endpoints, overly open NSGs (`*`), and admin credentials in templates are blockers.
- **Identity and RBAC:** managed identity over keys where practical; role assignments are least privilege and scoped tightly.
- **Naming and tags:** follow the repo's convention, or the `azure-naming-and-tagging` skill defaults.
- **Destructive or high-risk changes:** resource replacements, deletions, SKU or name changes that force replace, existing resource IDs changing. Call these out explicitly.
- **What-if:** if a what-if or deploy log is in the PR, use it. If not, say that `az deployment group what-if` / `az deployment sub what-if` (or the pipeline equivalent) should be run before merge to production.

## Rules

- One unit of work per PR. Flag unrelated refactors.
- Do not merge or approve unless the user explicitly asked.
- Do not apply or deploy from this skill.

Group findings as **Blockers**, **Should fix**, and **Nits**, with file and line evidence.

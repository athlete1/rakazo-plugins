---
name: azure-naming-and-tagging
description: Check or propose Azure resource names and tags using configurable conventions, with Cloud Adoption Framework defaults. Use when the user wants a naming standard, a tag schema, or a review of names and tags in code or a subscription.
---

# Azure naming and tagging

Use the repository or organization's documented convention when one exists. If the user provides a pattern, that wins. Otherwise use the Cloud Adoption Framework (CAF) defaults below and say that they are defaults, not a mandate.

## Cite these official docs

- [Define your naming convention](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Abbreviation recommendations for Azure resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
- [Define your tagging strategy](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
- [Resource naming and tagging decision guide](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming-and-tagging-decision-guide)

## Default naming pattern

CAF recommends a consistent, hyphen-separated name made of stable components, for example:

`{resource-type-abbrev}-{workload}-{environment}-{region}-{instance}`

Examples: `rg-shop-prod-eastus-001`, `ca-shop-prod-eastus-001`, `kv-shop-prod-eastus-001`.

- Use CAF abbreviations for the resource type (`rg`, `vm`, `st`, `kv`, `appi`, `plan`, and so on).
- Environment values such as `dev`, `test`, `stg`, `prod`.
- Region uses the Azure region short name (`eastus`, `southcentralus`).
- Instance is a zero-padded number when you need uniqueness (`001`).
- Keep names limited to stable information. Put changing or operational data in tags.
- Respect Azure name length, character, and global-uniqueness rules for that resource type (storage accounts are a common exception: no hyphens, length limits, must be unique).
- Never put secrets in a name.

## Default tags

Recommend a small required set, unless the user already has one:

| Tag | Purpose |
| --- | --- |
| `Environment` | `dev` / `test` / `stg` / `prod` |
| `Application` or `Workload` | The system or product |
| `Owner` | Team or distribution list (not a personal password or secret) |
| `CostCenter` | For chargeback or showback |
| `CreatedBy` | How it was provisioned (pipeline or IaC), when useful |

CAF also discusses classification, purpose, and criticality tags. Enforce required tags with Azure Policy when the organization is ready. Use consistent key casing (CAF discusses lowercase keys as a consistency choice; follow the existing tenant standard if one exists). **Never store secrets, keys, or personal data in tags.**

## When reviewing or proposing

List violations (too long, wrong pattern, missing required tags, secrets in names or tags) and suggest a compliant name. If Azure MCP is connected and the user asked about live resources, you may list groups with `azmcp group list` or `azmcp group resource list`, but stay read-only.

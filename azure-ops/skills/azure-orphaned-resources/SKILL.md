---
name: azure-orphaned-resources
description: Report likely-orphaned Azure resources such as unattached disks, idle public IPs, empty Container Apps environments or App Service plans, unused NICs, and old snapshots. Report only; never delete unless the user explicitly asks. Use when the user wants a cleanup candidate list or unused Azure resources.
---

# Report orphaned Azure resources

Use the connected Azure MCP Server. Confirm the subscription. **Report only.** Never call delete, update, or deallocate tools unless the user later gives an explicit, named approval for specific resources.

Command names follow the official Azure MCP CLI reference. List tools if they differ. Several orphan types have no dedicated command; use inventory tools and say when a conclusion is inferred.

## Gather

1. `azmcp subscription list` and `azmcp group list --subscription <sub>`.
2. Inventory per group with `azmcp group resource list --subscription <sub> --resource-group <rg>` when you need types that have no dedicated list command.
3. **Unattached managed disks:** `azmcp compute disk get --subscription <sub>` (optional `--resource-group`). Omitting `--disk-name` lists disks. Flag disks that are unattached (for example empty `managedBy` or a disk state of `Unattached`).
4. **Container Apps:** `azmcp containerapps list --subscription <sub>` (optional `--resource-group`). Compare apps with `Microsoft.App/managedEnvironments` from `azmcp group resource list`. Flag environments with no apps.
5. **App Service plans:** `azmcp appservice webapp get --subscription <sub>` lists web apps when `--app` is omitted. Compare with `Microsoft.Web/serverfarms` from `azmcp group resource list`. Flag plans with no apps (and note a plan that only hosts stopped apps separately).
6. **Public IPs, NICs, snapshots:** the current official command reference does not include dedicated `azmcp network` or snapshot list commands. Use `azmcp group resource list` and inspect properties (for example a public IP with no `ipConfiguration`, a NIC with no `virtualMachine`, a snapshot's `timeCreated`). If list tools shows a more specific command, use that instead.

## Report

Group candidates by type. For each: name, resource group, region, size or SKU, age if known, and *why* it looks unused. Mark confidence (direct property vs inferred). Do not recommend deleting until the user confirms the resource is unused, and never delete in this skill's default path.

If Azure MCP is not connected, ask the user to connect it and enable **Use in this bot**.

---
name: azure-keyvault-expiry
description: List Azure Key Vault secret, certificate, and key expiry METADATA only. Never read or print secret values, key material, or private keys. Use when the user asks what is expiring in Key Vault, or wants a certificate or secret expiry report.
---

# Key Vault expiry metadata

Use the connected Azure MCP Server. Command names follow the official Azure MCP CLI reference and the [Key Vault tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-key-vault). List tools if names differ.

## Hard rules

- **Metadata only.** Names, enabled state, `nbf` / `exp` (not-before / expiry), created, updated, and content type are fine. **Never request or print secret values, key material, or certificate private keys.**
- Official docs: `azmcp keyvault secret get --vault <vault>` **without** `--secret` lists secret **names and properties, not values**. Passing `--secret` returns the secret value and requires user consent (elicitation). **Do not pass `--secret`.** The same pattern applies to keys and certificates: omit `--key` / `--certificate` to list.
- Do not call `azmcp keyvault secret create`, `key create`, `certificate create`, or `certificate import`.
- Do not start the server with elicitation disabled. Do not ask the user to disable it.
- If a tool still returns a value, do not repeat it. Stop and tell the user.

## Workflow

1. Confirm the subscription. Discover vaults with `azmcp group resource list` (type `Microsoft.KeyVault/vaults`) or any vault-list tool that appears when you list tools. Ask which vaults to scan if the set is large.
2. For each vault:
   - `azmcp keyvault secret get --vault <vault>` (no `--secret`)
   - `azmcp keyvault certificate get --vault <vault>` (no `--certificate`)
   - `azmcp keyvault key get --vault <vault>` (no `--key`)
3. Build a table of items expiring within the window the user asked for (default: next 90 days), already expired, or with **no expiry set**. Include vault, type (secret / cert / key), name, expiry date, and days remaining. Sort by expiry.

Stay read-only. Do not rotate or renew unless the user explicitly asks, and even then never handle the new secret value in chat.

If Azure MCP is not connected, ask the user to connect it and enable **Use in this bot**.

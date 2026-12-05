---
name: context7-library-docs
description: Look up current third-party or SDK documentation with Context7. Use when the user asks how a library works, wants up-to-date API usage or examples, or when Microsoft Learn does not cover the package they named.
---

# Query library docs with Context7

Use the connected `context7` MCP server. Documented tools:

- `resolve-library-id` — turn a library name into a Context7 library ID
- `query-docs` — fetch current docs and examples for that ID

If tool names differ after `list tools`, use the server's current equivalents.

## Hard rules

- Always resolve the library ID first, then query docs. Do not skip resolve unless the user already gave a Context7 ID.
- If several libraries match, pick the official package the user meant (confirm when it is ambiguous).
- Cite the library ID and any source links the server returns. Do not invent APIs that did not appear in the result.
- Prefer Context7 for package and SDK usage. Prefer Microsoft Learn for Azure product behavior, portal steps, and service limits. Use both when a question spans them.
- Strip secrets from examples. Keep placeholders as placeholders.

## Workflow

1. Identify the library (name, language, and major version if the user gave one).
2. Call `resolve-library-id`.
3. Call `query-docs` with the chosen ID and a focused question or topic.
4. Answer with the current recommended usage, a short example when one is present, and version caveats.
5. If the result is empty or clearly for the wrong package, say so and retry resolve with a more precise name.

If the server returns an auth error, ask the user to **Sign in** on the Context7 server in Integrations (or to add an API key under **Advanced**) and to enable **Use in this bot**.

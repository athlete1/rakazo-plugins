---
name: microsoft-learn-samples
description: Find official Microsoft code samples from Microsoft Learn. Use when the user wants sample code, a reference implementation, or an example of a .NET or Azure API from Microsoft, not a generic web snippet.
---

# Find official Microsoft code samples

Use the connected `microsoft-learn` MCP server. Start with `microsoft_code_sample_search`. Use `microsoft_docs_search` and `microsoft_docs_fetch` when you need the article that explains the sample.

Microsoft may change tool names; if a name fails, list tools and use the current sample-search tool.

## Hard rules

- Prefer official samples returned by the server over unofficial gists or remembered snippets.
- Match the user's stack when they specified it (for example ASP.NET Core, Azure Functions, Azure SDK for .NET, C#).
- Do not present sample code as production-ready if it is clearly simplified. Mention preview APIs.
- Strip or replace any placeholder secrets. Keep connection strings and keys as placeholders.
- Link to the sample or Learn page the server returned.

## Workflow

1. Capture language, product, and the scenario (for example "managed identity to Service Bus in C#").
2. Search with `microsoft_code_sample_search`.
3. If the hits are thin, also search docs with `microsoft_docs_search` and fetch the tutorial or how-to that includes a sample.
4. Return a short list (two or three strong hits) with title, URL, and why it fits. Then show only the relevant excerpt or pattern, not an entire large file unless asked.
5. If nothing official matches, say so and point to the closest documented approach rather than inventing a sample.

If the server is not connected, ask the user to add this plugin in Integrations and enable **Use in this bot**. No sign-in is required.

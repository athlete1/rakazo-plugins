---
name: microsoft-learn-answer
description: Answer .NET, Azure, and other Microsoft product questions from official Microsoft Learn docs, with citations. Use when the user wants a documented answer, current API behavior, or a source from learn.microsoft.com.
---

# Answer from Microsoft Learn

Use the connected `microsoft-learn` MCP server. Official tool names documented by Microsoft:

- `microsoft_docs_search` — search documentation
- `microsoft_docs_fetch` — fetch the full article for a result you intend to rely on
- `microsoft_code_sample_search` — official samples (use the companion skill when the user mainly wants sample code)

Microsoft says the tool list can change; call `list tools` if a name fails and use the current equivalents.

## Hard rules

- Do not answer from memory when the question is about current Microsoft APIs, Azure portal steps, SKU limits, or authentication. Search first.
- Cite the Learn URLs returned by the server. If you cannot cite a source, say so.
- Prefer the latest official docs over blog posts or outdated training. If results conflict, prefer the more specific product doc and mention the conflict.
- Call out preview, deprecated, or retired features when the article does.
- Do not invent cmdlets, portal clicks, SDK method names, or connection string values.

## Workflow

1. Clarify the product and context if needed (for example .NET 10 vs an older TFM, Azure resource type, region-agnostic vs a specific SKU). Do not delay a search if you can already query well.
2. Search with `microsoft_docs_search` using precise terms (product name + task + language or SDK).
3. Fetch the most relevant articles with `microsoft_docs_fetch` before writing the answer. Skim more than one when the first hit is a generic overview.
4. Answer in the user's terms: the recommended approach, important constraints, and a short sequence of steps when steps exist in the docs.
5. End with a short source list (article title + URL). Quote only short passages that are needed.
6. If the docs do not cover the question, say what you found and what is still unknown. Offer a sample search via `microsoft_code_sample_search` when example code would help.

If the server is not connected, ask the user to add this plugin in Integrations and enable **Use in this bot**. No sign-in is required.

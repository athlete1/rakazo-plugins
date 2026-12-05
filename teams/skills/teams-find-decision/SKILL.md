---
name: teams-find-decision
description: Find a decision in a Microsoft Teams thread or chat and cite the supporting messages. Use when the user asks what was decided, who approved something, or wants a cited answer from a Teams discussion.
---

# Find a decision in Teams

Use the connected Teams or Work IQ MCP server. List tools and use live names. Prefer read tools only.

## Tools

- **Work IQ MCP:** `search_paths` / `get_schema` / `fetch` (and `retrieve` or `ask` only if they help locate content without posting). Discover paths at runtime.
- **mcp_TeamsServer:** `mcp_graph_teams_listChannelMessages` (expand replies), or `mcp_graph_chat_listChatMessages` / `mcp_graph_chat_getChatMessage`. Resolve team, channel, or chat IDs first with the list/get tools documented in the [Teams reference (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-teams-tools).

## Workflow

1. Confirm which team/channel or chat and the topic or time range.
2. Read the thread, including replies, not just the root message.
3. Extract the decision in one or two sentences: what was decided, by whom (if stated), and when.
4. **Cite** the supporting messages (author, timestamp, and a short quote or message id). If people disagreed and it was later resolved, cite both the objection and the resolution.
5. If no clear decision exists, say so and list the open question plus the last relevant messages. Do not invent consensus.

Do not post a summary back to Teams unless the user explicitly asked to post, and even then draft first (`teams-draft-post`).

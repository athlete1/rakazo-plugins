---
name: teams-channel-digest
description: Summarize recent Microsoft Teams channel or chat activity using a connected Teams or Work IQ MCP server. Use when the user wants a channel digest, standup notes from Teams, or a recap of recent messages.
---

# Teams channel or chat digest

Use the connected Microsoft 365 MCP server. List tools first and use live names. Microsoft may change preview tool names.

## Which server

- **Work IQ MCP** (recommended for new projects): generic tools such as `search_paths`, `get_schema`, and `fetch`. Discover Teams paths at runtime, then `fetch` message collections (for example paths like `/me/chats`, `/me/chats/{id}/messages`, or team/channel message paths that `search_paths` returns). Chat messages may be capped per request; page carefully if the tool allows it. Prefer `fetch` (read) over `create_entity` / `update_entity` / `delete_entity` / `do_action`. Work IQ may block writes by default.
- **mcp_TeamsServer** (preview, backward compatibility): documented tools include `mcp_graph_teams_listTeams`, `mcp_graph_teams_listChannels`, `mcp_graph_teams_getChannel`, `mcp_graph_teams_listChannelMessages` (optional `$top`, `$expand` for replies), `mcp_graph_teams_getTeam`, and for chats `mcp_graph_chat_listChats`, `mcp_graph_chat_getChat`, `mcp_graph_chat_listChatMessages`. Tool reference: [Teams reference (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-teams-tools).

## Hard rules

- Read-only. Do not post, edit, or delete messages, or change membership, unless the user explicitly asked for that exact action (this digest skill should not do those things).
- Do not copy secrets, tokens, or obviously private data from messages into the digest.
- If the server is not connected, tell the user to add it under **Manage MCP servers** (see this plugin's README) and enable **Use in this bot**.

## Workflow

1. Identify team, channel, or chat from the user's words or a link. If user, team, or channel IDs are required and missing, resolve them with list/get tools (for `mcp_graph_teams_listTeams`, a `user-id` is required).
2. Fetch recent messages and, for channel threads, replies (`$expand` when available).
3. Write a short digest: themes, decisions, open questions, action items (owner and due date if stated), and notable links. Cite a few message authors and timestamps so the user can find the thread. Stay in the requested time window (default: the last few days).

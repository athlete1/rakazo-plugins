---
name: teams-draft-post
description: Draft a Microsoft Teams channel or chat message for a human to review. Never post, edit, or delete messages, or create or delete chats or channels, or change membership, unless the user explicitly asks for that exact action. Use when the user wants a Teams reply, announcement, or message drafted.
---

# Draft a Teams message (do not post)

**Default: draft only.** Write the message text in chat for the user to copy or approve. Do not call any write tool until the user clearly asks you to send *this* draft to a named chat or channel.

## Never do these unless the user explicitly asks for that exact action

On **mcp_TeamsServer**, that means do not call (among others): `mcp_graph_chat_postMessage`, `mcp_graph_teams_postChannelMessage`, `mcp_graph_teams_replyToChannelMessage`, `mcp_graph_chat_updateChatMessage`, `mcp_graph_chat_deleteChatMessage`, `mcp_graph_chat_createChat`, `mcp_graph_chat_deleteChat`, `mcp_graph_chat_addChatMember`, `mcp_graph_teams_createChannel`, `mcp_graph_teams_createPrivateChannel`, `mcp_graph_teams_updateChannel`, `mcp_graph_teams_addChannelMember`, `mcp_graph_teams_updateChannelMember`.

On **Work IQ MCP**, that means do not call `create_entity`, `update_entity`, `delete_entity`, or `do_action` to post or change Teams resources. Tenant policy often blocks these anyway.

## Draft quality

- Match the tone of the channel (short and plain unless the user wants something formal).
- Plain text, because the documented Teams post tools accept plain-text `body.content`.
- If it is a reply, say which message it would reply to.
- Do not include secrets. Ask the user to fill in anything sensitive.

If they later say "send it," show the final text once more, confirm the destination, then call the matching post or reply tool only. `mcp_graph_chat_postMessage` and `mcp_graph_teams_postChannelMessage` are not idempotent; do not retry blindly.

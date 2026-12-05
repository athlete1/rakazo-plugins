---
name: teams-thread-to-work-items
description: Turn a Microsoft Teams thread into draft GitHub issues or Azure DevOps work items. Always draft first and wait for approval before creating items. Use when the user wants bugs, tasks, or issues filed from a Teams discussion.
---

# Thread to work items (draft first)

1. **Read the thread** with the connected Teams or Work IQ MCP server (same read tools as `teams-channel-digest` / `teams-find-decision`). Include replies. List tools and use live names.
2. **Split work** into distinct items (one problem or request each). Drop chatter that is not actionable. Note already-completed work as "already done," not as a new item.
3. **Draft** GitHub issues or Azure DevOps work items in chat, matching what the user asked for:
   - Title, type (bug / task / user story), proposed repo or project/area, and a body with summary, context, acceptance criteria or repro, and **links or citations** back to the Teams messages (author and timestamp).
   - If the `github` or `azure-devops` plugin is available, follow those skills' templates, but **do not call write tools yet**.
4. **Create items only after the user approves** the drafts (and the destination). Then use `issue_write` (GitHub) or `wit_work_item_write` (Azure DevOps) as those plugins document. Tell the user each created ID and URL.
5. Do not post the new work-item links back to Teams unless the user explicitly asked; if they do, draft the Teams message first (`teams-draft-post`).

If no GitHub or Azure DevOps connection is available, leave the drafts in chat for the user to paste.

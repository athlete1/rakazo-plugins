---
name: ado-work-item-triage
description: Find, write, and triage Azure DevOps work items with the official remote Azure DevOps MCP tools. Use when the user wants a backlog view, a well-written work item, comments, or help cleaning up Boards work.
---

# Triage Azure DevOps work items

Use the connected `azure-devops` server at `https://mcp.dev.azure.com/`. Because the plugin omits the organization from the URL, **include the organization name as context on every tool call**. Also collect the project (and team, when relevant). If those are missing, ask once; do not guess.

Documented tool names (confirm with `list tools`): `wit_work_item`, `wit_work_item_write`, `wit_work_item_comment_write`, `wit_work_item_link_write`, `wit_query`, `wit_backlog`, `search_workitem`, and `core_list_projects` / `core_list_project_teams` when you need to resolve names.

Many of these tools take an `action` (for example `wit_work_item` with `action: "get"`, `"get_batch"`, `"my"`, `"list_comments"`, `"list_revisions"`, `"list_for_iteration"`).

## Hard rules

- Do not create, update, close, or reassign work items unless the user asked for that write.
- Do not put secrets in titles, descriptions, or comments.
- Do not hard-code or assume an organization name from memory. Use the name the user just provided.
- Search for duplicates (`search_workitem` or `wit_query` with `action: "wiql"`) before opening a new item.

## Read

- `wit_work_item` `action: "my"` for the signed-in user's work.
- `wit_work_item` `action: "get"` or `"get_batch"` for details.
- `wit_query` with `action: "get_results"` or `"wiql"` for a filtered list.
- `wit_backlog` to list backlog levels or work items in a level.
- `search_workitem` for text search.

## Write a good work item

Use a clear title, a short summary, acceptance criteria as a checklist, and notes on impact or dependencies. Keep repro steps on bugs. Then, only when asked:

- `wit_work_item_write` `action: "create"` or `"update"` (use `"update_batch"` for several, `"add_child"` for child items).
- `wit_work_item_comment_write` `action: "add"` or `"update"`.
- `wit_work_item_link_write` to link items or a pull request, when asked.

When triaging, group by state, age, and blocked items, and propose next actions without changing the board until the user agrees.

If sign-in fails, remind the user that the remote server requires a Microsoft Entra-backed organization and **Sign in** on the installed server.

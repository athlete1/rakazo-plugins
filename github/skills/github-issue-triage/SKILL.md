---
name: github-issue-triage
description: Search, write, and triage GitHub issues with the official GitHub MCP tools. Use when the user wants to file a good issue, clean up a backlog, label or comment on issues, or find duplicates.
---

# Triage and write GitHub issues

Use the connected GitHub MCP server. Tool names below match GitHub's official MCP server documentation.

## Hard rules

- Do not close, reopen, reassign, or relabel issues unless the user asked for that change.
- Do not include secrets in issue bodies or comments (tokens, passwords, connection strings, private data).
- Search for duplicates before opening a new issue.
- Prefer editing a draft with the user before calling write tools, unless they clearly asked you to file it now.

## Find and read

- `search_issues` or `list_issues` to gather candidates. Use GitHub search qualifiers in `search_issues` (for example `repo:owner/name is:issue is:open label:bug`).
- `issue_read` with `method: "get"` for the issue body and metadata. Also use `get_comments`, `get_labels`, `get_sub_issues`, or `get_parent` when hierarchy or discussion matters.
- `list_issue_types` and `list_issue_fields` when the repository uses issue types or issue fields.
- `list_label` or `get_label` before applying labels, so you use names that already exist.

## Write a good issue

When creating or rewriting an issue, use this structure:

- **Title:** specific, one problem or request, no trailing punctuation pile-up.
- **Summary:** one or two sentences on what is wrong or wanted.
- **Expected:** what should happen.
- **Actual:** what happens instead.
- **Steps to reproduce:** numbered, minimal.
- **Environment:** runtime, OS, versions, relevant config (names only, no secret values).
- **Impact / proposed direction:** optional, if the user has one.

Create or update with `issue_write`:

- `method: "create"` to open an issue (`owner`, `repo`, `title`, `body`, optional `labels`, `assignees`, `issue_fields`, or `parent_issue_number`).
- `method: "update"` with `issue_number` to change an existing issue.

Comment with `add_issue_comment`. Edit a comment with `update_issue_comment` only when the user wants a correction.

## Triage a backlog

1. List open issues and group them (bugs, questions, duplicates, needs-info, ready).
2. For each item, say what you think it is and what the next step should be.
3. Apply labels, assignees, or comments only after the user agrees, unless they already authorized those edits.
4. If something belongs as a sub-issue, use `sub_issue_write` only when asked.

If the server is not connected, ask the user to sign in under Integrations and enable **Use in this bot**.

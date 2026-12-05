---
name: github-repo-digest
description: Summarize the current state of a GitHub repository with the official GitHub MCP tools. Use when the user asks how a repo is doing, wants a status digest, standup notes, or an overview of open PRs, issues, CI, and recent releases.
---

# Repository status digest

Use the connected GitHub MCP server. Prefer `github-readonly` when the bot should only read. Tool names below match GitHub's official MCP server documentation.

## Hard rules

- Read current data from the server. Do not invent issue counts, check results, or release dates.
- This skill is read-only. Do not merge, close, comment, or change the repository unless the user follows up with a clear write request.
- Skip or redact anything that looks like a secret.

## Gather (only what you need)

1. Confirm `owner` and `repo`. Use `get_me` if the user said "my" repositories and you need the signed-in login.
2. Open work:
   - `list_pull_requests` or `search_pull_requests` for open PRs (note drafts, review status, and age).
   - `list_issues` or `search_issues` with `is:issue is:open` so PRs are not mixed in if the list endpoint includes both.
3. Recent activity: `list_commits` and, if useful, `list_branches`.
4. Releases: `get_latest_release`, and `list_releases` if you need cadence. Use `get_release_by_tag` for a specific tag. If there are no releases, say so.
5. CI: `actions_list` with `method: "list_workflow_runs"` for recent run conclusions on the default branch.
6. Optional context: `get_file_contents` for README or docs at the repo root; `get_repository_tree` if you need to see how the repo is laid out.

## Write the digest

Keep it short and dated. Use this shape unless the user asks for a different format:

- **Repository:** owner/name, and one line on what it is.
- **Latest release:** tag, date, and a one-line highlight, or "no releases".
- **Open pull requests:** count, plus the ones that are stale, blocked, or waiting on review.
- **Open issues:** count and any notable clusters (bugs vs questions, stale, needs-info).
- **CI on the default branch:** latest run conclusion and any current failures.
- **Recent commits:** a few highlights, not a full log.
- **Suggested next actions:** only if they are supported by the data.

If the server is not connected, ask the user to sign in under Integrations and enable **Use in this bot**.

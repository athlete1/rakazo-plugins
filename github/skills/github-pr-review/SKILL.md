---
name: github-pr-review
description: Review a GitHub pull request with the official GitHub MCP tools. Use when the user asks for a PR review, a code review on a pull request, review comments, or whether a PR is ready to merge.
---

# Review a GitHub pull request

Use the connected GitHub MCP server (`github`, or `github-readonly` if the user only wants a read-only assessment). Tool names below match GitHub's official MCP server documentation.

## Hard rules

- Deliver **one pull request per piece of work**. Do not open a second PR for the same change while one is already open; put follow-up fixes on the existing branch and PR.
- **Never merge** a pull request unless the user explicitly asked to merge that specific PR. Do not call `merge_pull_request` on your own initiative, even if checks are green.
- **Never approve** with `pull_request_review_write` unless the user explicitly asked you to approve. Default to a comment review, or request changes when something is blocking.
- Flag secrets in the diff (tokens, passwords, private keys, connection strings, `.env` files, certificates). Do not quote secret values. Ask the author to rotate anything that may already have been pushed.
- Do not push commits, force-push, or change PR metadata unless the user asked for that action.

## Workflow

1. Identify `owner`, `repo`, and `pullNumber`. If any are missing, ask or resolve them with `list_pull_requests` or `search_pull_requests`.
2. Read the PR:
   - `pull_request_read` with `method: "get"` for title, body, branches, draft state, reviewers, and labels.
   - `pull_request_read` with `method: "get_files"` for the changed file list (paginate).
   - `pull_request_read` with `method: "get_diff"` for the actual patch. Read the diff before commenting.
   - `pull_request_read` with `method: "get_commits"` for commit history.
   - `pull_request_read` with `method: "get_status"` and `method: "get_check_runs"` for CI.
   - `pull_request_read` with `method: "get_reviews"` and `method: "get_review_comments"` for existing review threads. Use `method: "get_comments"` for general conversation comments.
3. Review the change against the stated intent in the PR body. Look for correctness, regressions, missing tests, API contract breaks, and security issues. For .NET code, also check async usage, disposal, nullable annotations, and configuration or secret handling.
4. Write the review with evidence from the diff (file and line). Prefer a few precise findings over a long list of style nits.
5. If the user asked you to post the review on GitHub, use `pull_request_review_write`:
   - `method: "create"` with `event: "COMMENT"` or `event: "REQUEST_CHANGES"` (use `"APPROVE"` only when explicitly asked).
   - For inline comments, start or continue a pending review, call `add_comment_to_pending_review` for each line comment, then `pull_request_review_write` with `method: "submit"`.
   - Reply to an existing thread with `add_reply_to_pull_request_comment`.
   - Resolve or un-resolve a thread only when appropriate, using `method: "resolve_thread"` or `"unresolve_thread"` with `threadId` from `get_review_comments`.
6. If the user only wanted a review in chat, do not post to GitHub. Summarize findings, CI status, and whether you would request changes.
7. If checks are failing, point to `github-actions-triage` rather than guessing.

## When you must stop

If the server is not connected or a tool returns an auth error, tell the user to sign in under Integrations and to enable **Use in this bot**. Do not invent review findings you did not read from the PR.

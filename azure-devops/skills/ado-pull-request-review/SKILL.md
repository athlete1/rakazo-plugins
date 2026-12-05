---
name: ado-pull-request-review
description: Review an Azure Repos pull request with the official remote Azure DevOps MCP tools. Use when the user asks for a PR review, PR status, or comments on a pull request in Azure DevOps.
---

# Review an Azure DevOps pull request

Use the connected `azure-devops` server. **Pass the organization name as context on every tool call.** Also collect project, repository, and pull request ID. Ask if any are missing.

Documented tools (confirm with `list tools`): `repo_pull_request`, `repo_pull_request_thread`, `repo_pull_request_write`, `repo_pull_request_thread_write`, `repo_file`, `repo_branch`, `repo_repository`, and `repo_pull_request_org` for the signed-in user's PRs across the organization.

Examples: `repo_pull_request` with `action: "get"` or `"list"`; `repo_pull_request_thread` with `action: "list"` or `"list_comments"`; `repo_file` with `action: "get_content"` to read a changed file.

## Hard rules

- **Never complete or merge** a pull request, set autocomplete, or cast an approving vote unless the user explicitly asked for that specific PR. Do not call `repo_pull_request_write` `action: "update"` or `"vote"` for approval/complete on your own.
- One change set per PR. Do not recommend bundling unrelated work.
- Flag secrets in the diff. Do not quote secret values.
- Default to commenting. Vote or request changes only when asked, or when the user clearly wants a formal review recorded.

## Workflow

1. Resolve the PR with `repo_pull_request` `action: "get"` (or `"list"` / `repo_pull_request_org` to find it).
2. Read threads with `repo_pull_request_thread`. Read changed file content with `repo_file` as needed.
3. Review for correctness, tests, contract changes, and security. For .NET, also check async, disposal, and configuration handling.
4. If the user wants comments posted, use `repo_pull_request_thread_write` (`action: "create"`, `"reply"`, `"update"`, or `"update_status"`). Keep findings specific to file and line.
5. If they only wanted an assessment in chat, do not write to Azure DevOps.

If sign-in fails, remind the user that the remote server requires Microsoft Entra sign-in and an Entra-backed organization.

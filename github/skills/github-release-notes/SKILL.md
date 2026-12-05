---
name: github-release-notes
description: Draft GitHub release notes from merged pull requests and commits since the last release or tag. Use when the user asks for a changelog, release notes, or a draft for the next version.
---

# Draft GitHub release notes

Use the connected GitHub MCP server. Tool names below match GitHub's official MCP server documentation.

## Hard rules

- Draft notes in chat (or in a file the user asked for). Do not publish a GitHub Release unless the user explicitly asked to publish, and only then if a create-release tool is actually available on the connected server.
- Use the real merge history. Do not invent PRs, authors, or features.
- Never include secrets, internal URLs that should stay private, or "updated dependencies" noise unless the user wants that level of detail.
- One release describes one version. Do not mix in unrelated unreleased work from another branch unless the user asked.

## Workflow

1. Identify `owner` and `repo`, and the range to cover.
2. Find the previous baseline with `get_latest_release`, `list_releases`, `list_tags`, and `get_release_by_tag` if the user named a tag. If there is no prior release, agree a starting commit or tag with the user, or start from the beginning of the default branch.
3. Collect work since that baseline:
   - `list_commits` on the release branch (usually the default branch).
   - `list_pull_requests` or `search_pull_requests` for PRs merged in the window (for example `repo:owner/name is:pr is:merged merged:>YYYY-MM-DD`).
   - `pull_request_read` with `method: "get"` when a PR body is needed to understand the change.
4. Group items into user-facing sections, for example Added, Changed, Fixed, and Internal. Prefer PR titles, cleaned up, over raw commit subjects. Credit authors when it is useful.
5. Propose a version number only if the history supports it (breaking change, feature, or fix). If the repo has a version file or existing tag scheme, follow that scheme.
6. Output markdown the user can paste into a GitHub Release:

   - Title: version and date
   - Short summary (two or three sentences)
   - Sectioned list with PR numbers (`#123`)
   - Upgrade notes or breaking changes, if any

If something landed without a PR, include the commit subject and SHA prefix rather than dropping it.

If the server is not connected, ask the user to sign in under Integrations and enable **Use in this bot**.

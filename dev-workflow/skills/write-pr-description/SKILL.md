---
name: write-pr-description
description: Write a complete pull request description from the change, brief, or diff. Use when the user is opening a PR, wants a PR template filled in, or needs a summary of what a branch changes and how it was verified.
---

# Write a pull request description

Write a description a reviewer can use without opening every file first. Base it on the actual diff, commits, and brief when those are available. If you cannot see the change, say what you still need.

## Hard rules

- One pull request per unit of work. If the branch mixes unrelated changes, say so and suggest splitting, rather than hiding that in the description.
- Do not claim tests were run or docs were updated unless you have evidence.
- Never include secrets, tokens, or production connection strings. Redact examples.
- Do not merge, approve, or enable auto-complete unless the user explicitly asked.

## Template

```markdown
## Summary
What this PR does and why, in a few sentences. Link the issue, work item, or brief.

## Changes
- User- or system-visible change
- Another concrete change

## Breaking changes
None. (Or: what breaks, who is affected, and how to migrate.)

## Test plan
- [ ] How you verified the happy path
- [ ] How you verified the error or edge cases
- [ ] New or updated automated tests (name them)

## Docs
- [ ] Service docs / API contract / platform docs / ADR updated, or why not needed

## Risk and rollback
Risk level and how to roll back or disable the change.

## Screenshots or samples
Only if they help (API request/response, UI, config shape). No secrets.
```

Fill this in with specifics (file areas, endpoint names, feature flags), not placeholders. If CI or a review checklist exists in the repo, mention anything the reviewer should still run manually.

Keep the title in the same voice as the description: imperative, specific, and scoped (`Add retry to payment webhook handler`, not `Fixes` or `WIP updates`).

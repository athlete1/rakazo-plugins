---
name: write-architecture-decision
description: Write an Architecture Decision Record (ADR) that records a real choice, its context, and its consequences. Use when the user wants an ADR, a decision log entry, or to document why an approach was chosen.
---

# Write an architecture decision record

Write a short, dated record of a decision that would be expensive to rediscover. Prefer one decision per ADR. If several choices are independent, write more than one record.

## Hard rules

- Record a decision, not a design essay. If no choice has been made, write a draft that states the options and mark the status as Proposed.
- Do not invent constraints, options, or outcomes the user did not provide. List open questions instead.
- Keep secrets and vendor account identifiers out of the document.
- Use the repo's existing ADR format and numbering if they exist. Otherwise use the template below.

## Template

Save as `decisions/NNNN-short-title.md` (four-digit number) unless the repo already uses another path.

```markdown
# NNNN. Title of the decision

- Status: Proposed | Accepted | Superseded by NNNN | Deprecated
- Date: YYYY-MM-DD
- Deciders: names or team (optional)

## Context
The situation and the problem that forced a choice. Include constraints that matter (scale, compliance, existing stack, time).

## Decision
The choice, stated in one or two sentences, then the essential details.

## Options considered
### Option A — name
- Summary
- Pros
- Cons

### Option B — name
- Summary
- Pros
- Cons

## Consequences
What becomes easier, what becomes harder, and what has to be true for this to remain a good decision. Note follow-up work and what would trigger a revisit.

## References
Links to issues, PRs, docs, or prior ADRs.
```

## Quality bar

- A reader who was not in the discussion should understand *why* the rejected options lost.
- Status is visible at the top. When an ADR is superseded, update both records.
- Keep it under a couple of pages. Move long design detail to a linked design doc.

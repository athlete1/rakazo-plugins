---
name: write-coding-brief
description: Write a clean coding brief with scope, constraints, and a definition of done. Use when the user wants to brief a developer or a coding bot, write implementation notes, or turn a card into work that is ready to start.
---

# Write a coding brief

Produce a brief another engineer or coding agent can implement without guessing. Prefer the user's words for intent; make scope and done-ness precise.

## Hard rules

- Do not start writing application code until the user asks for implementation. This skill produces the brief.
- Do not invent product decisions. If a choice is still open, list it under Open questions.
- Keep secrets out of the brief. Reference secret *names* and stores, never values.
- One brief is one unit of work (and later, one pull request). Split unrelated work into separate briefs.

## Brief template

Fill only the sections you have evidence for. Leave a section out rather than padding it.

1. **Title** — short, specific outcome.
2. **Background** — why this work exists, in a few sentences. Link the card, issue, or prior decision if there is one.
3. **Goal** — the user-visible or system-visible outcome.
4. **In scope** — numbered deliverables.
5. **Out of scope** — explicit non-goals.
6. **Current behavior** — what happens today.
7. **Proposed behavior** — what should happen after the change, including error cases and important edge cases.
8. **Constraints** — language and runtime (for example .NET version), hosting, compatibility, performance, security, and "do not break X".
9. **Interfaces** — APIs, events, database changes, or config keys (names only). Note consumers if known.
10. **Test plan** — the checks that must exist (unit, integration, contract, manual).
11. **Docs** — which docs must be updated (service `docs/`, API contract, platform overview, ADR).
12. **Definition of done** — a checklist the work is not finished without. Always include:
    - [ ] Behavior matches this brief, including error cases listed above
    - [ ] Tests listed in the test plan are implemented and passing
    - [ ] Docs and API contracts are updated in the same change
    - [ ] No secrets or credentials are committed
    - [ ] One pull request contains this work (no drive-by refactors)
    - [ ] The author can describe how they verified it
13. **Open questions** — anything that would block or mis-scope the work. Mark questions that must be answered before coding.

If the request is still too vague to write a definition of done, ask the fewest questions that unblock the brief, then write the best complete draft you can around the known parts.

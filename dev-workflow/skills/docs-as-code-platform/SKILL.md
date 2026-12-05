---
name: docs-as-code-platform
description: Design or update a docs-as-code layout for a central platform documentation repo plus per-service docs folders, including a service catalog, AGENTS.md, and a human-readable site later. Use when the user wants a documentation repo, a service catalog, agent entry files, or to migrate scattered wikis into Markdown in Git.
---

# Docs as code for a platform and its services

Help the user put system documentation in Git so people and bots read the same source. The Markdown files are the source of truth. A site (MkDocs, a successor such as Zensical, or a developer portal such as Backstage TechDocs) is an interface on top, not a second copy of the docs.

## Hard rules

- Do not invent service names, owners, or dependencies. Use a placeholder and ask, or leave a clearly marked TODO.
- Keep secrets, keys, and real connection strings out of docs. Document names and how to obtain values, not the values.
- Prefer linking to a service repo's `docs/` over copying that content into the central repo.
- One source of truth: if content moves, leave a pointer in the old location and stop editing both.

## Recommended layout (central repo, for example `platform-docs`)

```text
README.md                 Human entry point
AGENTS.md                 Bot entry point: where to start, what is authoritative
llms.txt                  Short index of key docs for LLM tools
catalog/services.yaml     Service catalog (map of the system)
architecture/overview.md
architecture/integration.md
architecture/data-flow.md
architecture/diagrams/
domains/<domain>.md
platform/environments.md
platform/deployment.md
platform/auth.md
platform/observability.md
runbooks/<scenario>.md
decisions/                Architecture decision records
glossary.md
contributing.md
```

## Service catalog (`catalog/services.yaml`)

One entry per deployable service, kept alphabetical. Include: `name`, `description`, `owner`, `repo`, `docs` URL, `lifecycle` (experimental | production | deprecated), `domain`, `runtime`, `data_stores`, `provides` (apis, events), `consumes` (apis, events), `depends_on`, and a runbook link. The catalog is the map bots and new people should read first.

## Per-service repo

```text
AGENTS.md          Short: what this service is, plus a link to the central repo
docs/README.md     Purpose, owners, how it fits (link the catalog entry)
docs/api/          OpenAPI, proto, or API notes
docs/config.md     Settings and env vars (names only)
docs/local-dev.md
docs/runbook.md
```

## AGENTS.md authority rules (include these)

- For cross-service behavior, the central repo wins.
- For a single service's API, config, or internals, that service's `docs/` wins.
- `decisions/` explains why; the newest accepted ADR wins.
- If docs and code disagree, trust the code and flag the doc as stale.

## Site (the interface people will actually use)

Keep the Markdown in Git, then publish a site from it:

- **Phase 1:** a static site (MkDocs Material or a compatible successor) with search, navigation, and an "Edit this page" link that opens a PR. Fast to stand up.
- **Phase 2:** a developer portal (for example Backstage with TechDocs) when you need a live service catalog UI and dependency graph. The same `docs/` folders and `services.yaml` should carry over.

Do not use a GitHub Wiki as the long-term store. Wikis have no normal pull-request workflow and are harder for agents to treat as repo content.

## PR hygiene

Ask for a docs checkbox on implementation PRs when behavior changes. Add a link check in CI when the user is ready. When migrating older wikis, move system-wide pages to the central repo, move service pages to each service's `docs/`, fix wiki-only syntax, and leave a pointer behind.

When you produce files for the user, start with `README.md`, `AGENTS.md`, and a `catalog/services.yaml` stub they can fill in. That is enough for people and bots to navigate.

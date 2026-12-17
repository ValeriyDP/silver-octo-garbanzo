---
name: INV-42559 - Measurabl provision round 2 (INV-42559)
date: 2026-12-10T11:57:21.406Z
tags:
  - inv-42559-measurabl-provision-round-2
  - inv-42559
  - index
---

# INV-42559 - Measurabl provision round 2 (INV-42559)

Blank investigation workspace. Two folders, two jobs:

| Folder | Job | Modelled on |
| ------ | --- | ----------- |
| [wiki/](_resources/templates/investigation-project/wiki/index.md) | **Knowledge base** — what we know, how things work, how-tos, diagrams, open questions | Smart Accounts |
| [decisions/](_resources/templates/investigation-project/decisions/INDEX.md) | **ADR investigation** — what we chose and why | Hub Keys Everywhere |

They stay separate so a how-to does not become a decision record, and an ADR does not become a dump of source notes. **Cross-link** when a wiki page forces a choice, or when an accepted ADR changes what the wiki says.

Agent instructions: [AGENTS](_resources/templates/investigation-project/AGENTS.md) → [CLAUDE](_resources/templates/investigation-project/CLAUDE.md).

## Application

- `~/work/inveniam/inveniam.io`

If this is unset, the agent must ask for the repo path(s) before investigating.

## Round 1

`../INV-42559 - Measurabl provision` is deprecated in favour of this folder. Read it for context only. Its events are disabled in code: [ADR-0001](decisions/ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md).

## Start here

1. Drop sources into `raw/` (never edit them after).
2. Ingest into `wiki/` (summaries, concept pages, how-tos).
3. When you hit a fork (two ways to build it), open an ADR in `decisions/`.
4. Link both ways. Update [_resources/templates/investigation-project/wiki/index](_resources/templates/investigation-project/wiki/index.md) and [_resources/templates/investigation-project/decisions/INDEX](_resources/templates/investigation-project/decisions/INDEX.md). Append both logs.

## qmd (search)

From this folder:

```bash
qmd collection add "$(pwd)" --name inv-42559-measurabl-provision-round-2 --mask "**/*.md"
qmd context add qmd://inv-42559-measurabl-provision-round-2 "INV-42559 - Measurabl provision round 2 investigation"
qmd embed
qmd update
```

Or run `_resources/scripts/qmd-sync.sh "$(pwd)"` (reads `qmd-collection` in this folder). There are no hooks — after each page add or edit, the agent must `qmd update` and `qmd embed -c inv-42559-measurabl-provision-round-2` (or that script). Exclude `raw/` from the collection if you add it later (sources stay immutable and unindexed).

For application source (TS/JS/Python/Go), do not expand this mask. Use [Qmd Code Search](_resources/Qmd%20Code%20Search.md).

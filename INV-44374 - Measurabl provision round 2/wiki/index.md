---
name: Wiki Index
date: 2026-12-10T11:57:21.406Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - index
---

# Wiki Index

Knowledge base for **INV-44374 - Measurabl provision round 2 (INV-44374)**. How-tos, diagrams, current state, open questions.

Decisions live in [decisions/INDEX](INV-44374%20-%20Measurabl%20provision%20round%202/decisions/INDEX.md). Cross-link; do not copy ADRs here. Accepted: [ADR-0001](ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md), [ADR-0002](ADR-0002%20Register%20NVNM%20L1%20On%20Deal%20Creation.md).

The first round (`../INV-42559 - Measurabl provision`) is deprecated. Read it for context only.

## Pages

- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md) — Current organisation HubKeys path. Manual customer actions and the symbol then document sequence.
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md) — Automatic deal symbol registration. NVNM L1 starts when the deal is created. Production Helm still rejects that write.
- [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md) — Guide: seven V2 API calls from API key to uploaded document. Portfolio, deal, storage, folder, upload, verify, gotchas, script.
- [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md) — NVNM auto file sync, file sync pause/resume, registry and file sync status on the v2 hub key row, and the fixes found in live checks. Implemented, uncommitted.
- [NVNM Pause Period Catch-up Plan](NVNM%20Pause%20Period%20Catch-up%20Plan.md) — Proposed next step after the auto file sync plan: on resume, ask whether to create registries and sync files for the pause period. Depends on the bulk anchoring FIFO queue. Not implemented.
- [Bulk Anchoring Merge Notes](Bulk%20Anchoring%20Merge%20Notes.md) — Merging the bulk anchoring branch: three provider-list conflicts in IO Hub Service; keep `PublishHubDocumentSyncingRequestedInternalHandler` or NVNM L1 file sync stops.
- [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md) — Questions that are not decisions yet.

## Related

- [Project README](INV-44374%20-%20Measurabl%20provision%20round%202/README.md)
- [CLAUDE](INV-44374%20-%20Measurabl%20provision%20round%202/CLAUDE.md)

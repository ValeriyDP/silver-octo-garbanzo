---
name: Wiki Log
date: 2026-12-10T11:57:21.406Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - log
---

# Wiki log

Append-only. Newest at the bottom.

- 2026-12-10 — Created knowledge base (`wiki/`) for INV-42559 - Measurabl provision round 2 (INV-42559). Starter page: [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md).
- 2026-12-10 — Wrote [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md). Current organisation HubKeys path: manual customer actions, symbol transaction, document transaction. Registered on [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md).
- 2026-12-10 — [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md): start and response arrows in the sequence are dashed.
- 2026-12-10 — [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md): manual-actions table with who acts and where.
- 2026-12-10 — Wrote [Deal Ledger Automation](Deal%20Ledger%20Automation.md). Automatic symbol registration, the bootstrap switch, register-as-deploy ledgers, and NVNM L1 inside that job. Registered on [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md).
- 2026-12-11 — [Deal Ledger Automation](Deal%20Ledger%20Automation.md): NVNM L1 registry starts on deal creation and is left out of the shared job. Production `enable_nvnm_next: 'false'` is recorded and was not changed.
- 2026-12-17 — Wrote [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md) from `raw/Proposed workflow.md`. Environments named live / non-live; INV-43697 (PR #9842) kept out of the body. Registered on [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md).
- 2026-12-17 — [Deal Ledger Automation](Deal%20Ledger%20Automation.md): `"false"` is the local Helm chart only; deployed environments are `true`. Pause deal connections. Code state. "Four ways". Production → live.
- 2026-12-17 — [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md): links to ADR-0001, automation and the V2 guide.
- 2026-12-17 — [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md): added #2–#6.
- 2026-12-17 — [Deal Ledger Automation](Deal%20Ledger%20Automation.md) code state: `.gitignore` is not committed with this feature (local-environment entries only). Same note on ADR-0001 and ADR-0002.
- 2026-12-17 — Folder renamed to INV-44374 - Measurabl provision round 2. Tags `inv-42559-measurabl-provision-round-2` → `inv-44374-measurabl-provision-round-2` and `inv-42559` → `inv-44374` on every page except `raw/`. qmd collection is now `inv-44374-measurabl-provision-round-2`. Round 1 stays INV-42559.
- 2026-12-17 — [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md): public route → service route for every call, request chain (CloudFront → API Gateway → ingress → pod), prefix → service table, local development note. Source: `iac_deployments/configs/applications/inveniam_public_api.yaml.tpl`. Sync and automation status have no public route.
- 2026-12-17 — [Deal Ledger Automation](Deal%20Ledger%20Automation.md): Pause deal connections routes and status endpoint (`GET /new-deals/integration-settings/organisations`); not in the V2 API.
- 2026-12-17 — [Open Questions](Open%20Questions.md): #3 answered from code (V2 deal create → `DealResourceCreatedEvent` → `DealCreatedEvent` → NVNM L1 registry); #2 notes Sync has no V2 API route. [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md): ledger-path paragraph verified from code; NVNM needs no token deploy.
- 2026-12-17 — Wrote [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md). Proposed, awaiting review; not implemented. Registered on [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md).
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): auto file sync scoped to `NVNM_NEXT` only (routes, response field, data-room handler, registry event, UI badge and menu items); added to Decisions.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): Phase 1 — pausing registry creation disables auto file sync (one event with both flags), registry-ready step syncs a deal's pending files after its registry. Added Phase 2 (catch-up of the pause period on resume) with the dependency on INV-43987 bulk anchoring FIFO (PR 9917).
- 2026-12-17 — Split the pause period catch-up out of [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md) into [NVNM Pause Period Catch-up Plan](NVNM%20Pause%20Period%20Catch-up%20Plan.md). The auto file sync plan no longer references it. Registered on [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md).
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): implemented; added Implementation notes (registry-ready from symbol registration, single saga dispatching `RequestFileAutoSyncCommand`, data-room `hub-auto-sync` module, derived On/Off in UI helpers). Uncommitted, awaiting review.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): proposed reusing `HubSymbolRegisteringSucceededEvent` instead of a separate registry-ready event. Proposed, awaiting review; not implemented.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): reuse of `HubSymbolRegisteringSucceededEvent` approved and implemented; the separate registry-ready event is removed. Uncommitted.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): organisation switches move onto `TokenizationBootstrapLedgerStatusUpdatedEvent` (optional `autoFileSyncPaused`); the separate automation event is dropped. Approved; implementing.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): switches on `TokenizationBootstrapLedgerStatusUpdatedEvent` implemented; `OrganisationLedgerAutomationUpdatedEvent` and the IO Hub Service handler removed. Uncommitted.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): added fix for the NVNM_NEXT row missing from the file DLT status popover (`NvnmNext` vs `nvnm-next`). Approved; implementing.
- 2026-12-17 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): NVNM_NEXT DLT status row fix implemented (equivalence `nvnmnext` ↔ `nvnm-next`). Uncommitted.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): fixed stale ledger row actions menu after pause/resume (page-local `latestRow`; CDK menu portal caches `menuData`). Uncommitted.
- 2026-12-18 — [Open Questions](Open%20Questions.md): added #7, "Deals connected" counts only Active deals while onboarded deals stay Coming Soon with an NVNM L1 registry.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): "Pause auto file sync" disabled with "Resume registry creation first" while registry creation is paused. Uncommitted.
- 2026-12-18 — [Open Questions](Open%20Questions.md): #1 answered (NVNM L2 legacy, read-only); #4 owner DevOps; #5 marked to investigate; #7 stays open. #2 and #6 awaiting clarification.
- 2026-12-18 — [Open Questions](Open%20Questions.md): #2 answered (auto file sync; V2 API upload uses the same path; no sync trigger or status for API clients).
- 2026-12-18 — [Open Questions](Open%20Questions.md): removed #6 (duplicate V2 API creates) as unrelated to this project; still recorded in [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md).
- 2026-12-18 — [Open Questions](Open%20Questions.md): restored #6 with status out of scope (not related to this project).
- 2026-12-18 — [Open Questions](Open%20Questions.md): #4 answered (DevOps applies `enable_nvnm_next` on live).
- 2026-12-18 — [Open Questions](Open%20Questions.md): #4 answered (DevOps applies `enable_nvnm_next` on live).
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): fix for switches never reaching data-room (aggregate id not a UUID) plus `switchesUpdatedAt` ordering guard. Approved; implementing. [Open Questions](Open%20Questions.md): added #8, UI does not wait for data-room to apply a switch.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): switches fix implemented (UUID aggregate id, `switchesUpdatedAt`, guarded upsert, migration `1794900000001`). Uncommitted.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): fix for resume of registry creation skipping Coming Soon deals created during the pause (store `autoDealConnectionsPausedAt`, catch-up Active + Coming Soon since then). Approved; implementing.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): resume catch-up for deals created during the pause implemented (`autoDealConnectionsPausedAt`, `findDealsForOrganisationByStatus`). Uncommitted.
- 2026-12-18 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): catch-up query now uses `is_deleted IS NOT TRUE` (files with NULL were skipped). Uncommitted.
- 2026-12-18 — Wrote [Bulk Anchoring Merge Notes](Bulk%20Anchoring%20Merge%20Notes.md): merge of INV-43987-bulk-anchoring with round 2 (3 conflicts, resolution table). Index: NVNM Auto File Sync Plan marked implemented.
- 2026-12-18 — [Bulk Anchoring Merge Notes](Bulk%20Anchoring%20Merge%20Notes.md): linked to and from the Bulk Anchoring project ([SQS FIFO Approach](../../INV-43987%20-%20Bulk%20Anchoring/wiki/SQS%20FIFO%20Approach.md), index).
- 2026-12-21 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): fix for Retry of an NVNM L1 connection issue doing nothing (`retryFailedJobs` does not pass `includeNvnmNext`). Proposed, awaiting review; not implemented.
- 2026-12-21 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): Retry fix approved with the skip warning; implemented (`includeNvnmNext` on retry, `retry skipped` warning, 2 tests). Uncommitted.
- 2026-12-21 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): hide "Pause auto file sync" while the ledger row is in Error, like "Pause deal connections". Proposed, awaiting review; not implemented.
- 2026-12-21 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): review changed the Error-row fix to hide both Pause and Resume auto file sync. Approved; implementing.
- 2026-12-21 — [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): Error-row fix implemented in inveniam-v2 (`fileSyncAvailable` excludes Error rows; spec added). Uncommitted.

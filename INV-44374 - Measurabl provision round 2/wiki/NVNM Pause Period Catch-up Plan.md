---
name: NVNM Pause Period Catch-up Plan
date: 2026-12-17T00:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - plan
---

# NVNM pause period catch-up (registries and files)

## Prerequisite
Implemented after [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md): registry creation and auto file sync
pause/resume for `NVNM_NEXT`, `OrganisationLedgerAutomationUpdatedEvent`, `DealLedgerRegistryReadyEvent` and the
data-room registry-ready step.

## Context
Deals created and files uploaded while registry creation or auto file sync was paused are not handled automatically.
On resume, the user is asked whether to process them.

### Registries
- Resume of deal connections takes a body `{ catchUp: boolean }`. UI asks
  "N deals were created while paused. Create registries for them?"
- This changes today's resume, which always catches up (`completeHeldJobsForLedger` + `startBootstrap`). With
  `catchUp: false`, held jobs are cancelled instead of completed.
- To verify: catch-up selects Active deals only, while `NVNM_NEXT` registers deals on creation regardless of status. Deals
  created through the V2 API during the pause may not be Active and would be missed. Catch-up for `nvnm-next` must select
  deals created during the pause that have no registry, whatever their status.
- Count of deals for the prompt comes from deals-service (deals of the org without an `nvnm-next` registry).

### Files
- Resume of file sync takes `{ catchUp: boolean }`. UI asks "N files were uploaded while paused. Sync them?" The count comes
  from data-room: files in the org's deals that have no `NVNM_NEXT` taxonomy.
- Order: when registries are caught up too, files go only through the registry-ready step of the auto file sync plan (registry first,
  then files). Otherwise data-room dispatches them directly.
- Cost: every file is a paid write. The prompt shows the file count next to the wallet balance.

### Dependency: bulk anchoring FIFO
- A large file catch-up is a burst of writes from one org wallet. Branch `INV-43987-bulk-anchoring` (PR 9917) re-publishes
  every `HubDocumentSyncingRequestedEvent` to an internal SQS FIFO queue grouped by `organisationId`
  (`PublishHubDocumentSyncingRequestedInternalHandler`, deduplication by `taxonomyId`; `TransactionsSagas.syncDocument`
  consumes only the internal copy when `usesAnchoringInternalFifo()`), and redelivers on a THE HUB outage
  (`rethrowIfHubOutage`). One file in flight per org wallet.
- AWS only on that branch; Azure Service Bus sessions are on `INV-44280-bulk-anchoring-azure`. The bulk anchoring
  investigation is on hold.
- The branch's parked documents (`deal_anchors.pendingDocument`, `StoreDealAnchorRegistryCommand` ->
  `StartParkedDocumentProvisioningCommand`) belong to the round 1 Identity path that ADR-0001 disables; not reused.
- Without the FIFO queue merged, file catch-up is limited (per deal, sequential) or left out.

---

## Related pages
- [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md)
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [Open Questions](Open%20Questions.md)

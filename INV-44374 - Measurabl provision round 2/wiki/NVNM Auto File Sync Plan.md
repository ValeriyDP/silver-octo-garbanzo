---
name: NVNM Auto File Sync Plan
date: 2026-12-17T00:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - plan
---

# NVNM auto file sync + hub key row status (v2 UI)

## Context
Deals already get an NVNM registry automatically (`DealCreatedEvent` -> `DealCreatedNvnmRegistryCommand`), gated by the per-ledger
"Pause/Resume deal connections" flag (`config.autoDealConnectionsPaused`). Files are still anchored to NVNM only by the manual Sync button.
Goal: files sync to NVNM automatically (like Metachain), with an org-level on/off switch per ledger (default ON, available only for NVNM_NEXT / provider `nvnm-next`; every other ledger has no auto file sync),
and the v2 ledgers page shows "Registry creation On/Off" and "Auto file sync On/Off" per hub key row; both toggles enabled only
when wallet balance > 0, otherwise tooltip "Wallet balance should be positive".

## What exists (findings)
- Metachain auto trigger: `File` aggregate emits `FDRAutoSyncInitEvent` (file.model.ts:2188, 1157, 1167; main path
  `FDRFileResourceAddedEvent` -> `RaiseFDRFileAutoIngestionAndSyncCommand`). `TaxonomySaga.autoSyncTaxonomyPayloads`
  (data-room `taxonomy/application/sagas/taxonomy.saga.ts:89-106`) maps it to `RequestDataRoomFileTaxonomyDLTCommand`
  with `ledgerType: Metachain, autoSync: true`. No flag, no ledger/settings check.
- Manual NVNM Sync uses the same command with `ledgerType: NvnmNext, isHubConnected: true, symbol: <registry>` ->
  `Taxonomy.requestLedgerSync` -> `HubDocumentSyncingRequestedEvent` -> hub `SyncDocumentCommand` -> `NvnmNextLedgerProvider`.
  `symbol` is the NVNM registryId and is required. Results flow back via `TaxonomySaga.handleDLTResponse`.
- For NVNM the registry symbol is `deal config.symbol || dealId` (tokenization-bootstrap.service.ts:1413-1421).
- data-room has no deals-service client and receives no integration-settings events. Hub receives no file events.
- Pause/resume: deals `organisation-integration-settings.controller.ts:141/157`, `TokenizationBootstrapService.pause/resumeAutoDealConnections`
  (L752/782), flag written to all org rows of the provider (L2179), event `TokenizationBootstrapLedgerStatusUpdatedEvent`
  (deals + websocket only).
- v2 UI: row actions menu `ledger-settings-page.component.html:434-503`, handlers `component.ts:376-422`,
  visibility `helpers/ledger-settings-actions.helpers.ts:50-76`, row model `models/ledger-settings-row.model.ts`,
  badge pattern `html:279-297` + `helpers/ledger-settings-table.helpers.ts:134-181`, DTO
  `packages/shared/dto/.../integration-settings/index.ts:73-93`, endpoints under
  `packages/shared/inveniam-api/.../organisations/ledgers/(ledgerType)/pause|resume`. walletBalance is stored on the row as a
  formatted string (`formatWalletBalance` :58). i18n: both xlf files, `i18nMissingTranslation: error`.

## Recommended design

### 1. deals-service (setting + event)
- New jsonb key `config.autoFileSyncPaused` (absent = ON), written like `setAutoDealConnectionsPaused` (L2179) to all org rows of the provider.
- Routes next to pause/resume: `POST integration-settings/organisations/ledgers/:ledgerType/file-sync/pause|resume`
  (permission `HubKeysEdit`), `NVNM_NEXT` only (400 for any other `:ledgerType`). New commands `Pause/ResumeAutoFileSyncCommand`
  in `domain/commands`, registered in `domain/commands/index.ts`, via the command factory.
- `toResponseDto` adds `autoFileSyncPaused: boolean` for `nvnm-next` rows only (omitted for other providers); response DTO updated.
- New event `OrganisationLedgerAutomationUpdatedEvent { organisationId, ledgerType, providerType, registryCreationPaused, autoFileSyncPaused }`
  in `shared-modules/Events/DLT/`, exported in `DLT/index.ts`, routed in `EventsConstants.ts` (`EventToMSMap` +
  `MSToEventsMap`) to `dataroom`, `hub`, `websocket_main`. Rebuild `shared-modules/Events`.
  Emitted for `nvnm-next` on every change of either flag: file-sync pause/resume **and** the existing deal connections
  pause/resume (`pauseAutoDealConnections` L752, `resumeAutoDealConnections` L782).
- Pausing registry creation also disables auto file sync. Effective auto file sync = `!registryCreationPaused && !autoFileSyncPaused`.
  The stored `autoFileSyncPaused` value is kept as is, so resuming registry creation restores the previous file sync choice.
  Reason: data-room never has to track which deals have a symbol while registry creation is paused.

### 2. data-room-service (the trigger, next to Metachain)
- Small read model table `organisation_ledger_auto_sync (organisation_id, ledger_type, registry_creation_paused, auto_file_sync_paused, updated_at)`
  + migration, filled by an `@EventsHandler` for the new event (handler registration is required for the event to be consumed).
- New `@Saga()` in `taxonomy.saga.ts` beside `autoSyncTaxonomyPayloads`: `FDRAutoSyncInitEvent` -> new
  `RequestHubAutoSyncCommand`. Handler: acts only for `NVNM_NEXT` (no other ledger is ever auto-synced by this command); skip if the org has registry
  creation paused or auto file sync paused, resolve dealId + registry symbol,
  dispatch `RequestDataRoomFileTaxonomyDLTCommand({ ledgerType: NvnmNext, isHubConnected: true, symbol, autoSync: true })`
  **after** the Metachain command (same `File` aggregate; avoid `COULD_NOT_SERIALIZE`).
- "Default ON": a deal is auto-synced when it has a row in `deal_ledger_registry` and the org row for that ledger has
  neither `registry_creation_paused` nor `auto_file_sync_paused` set. No row in `organisation_ledger_auto_sync` means ON.
- Registry symbol (decided: event read model): for nvnm-next "register" = token deploy (`REGISTER_AS_DEPLOY_PROVIDERS`,
  tokenization-bootstrap.service.ts:76). After `HubDeployTokenSucceededCommandHandler`
  (deals `domain/commands/hub-deploy-token-succeeded.command.ts:35`) saves success for provider `nvnm-next` only, deals emits new
  `DealLedgerRegistryReadyEvent { organisationId, dealId, ledgerType, providerType, symbol }` (symbol from saved deal config),
  routed to `dataroom`. data-room stores it in `deal_ledger_registry (deal_id, ledger_type, symbol)`.
  `RequestHubAutoSyncCommand` skips files whose deal has no registry row yet (logged, no error).
- Registry first, then files: the `@EventsHandler` for `DealLedgerRegistryReadyEvent`, after storing the row, syncs that deal's
  files that have no `NVNM_NEXT` taxonomy yet (files uploaded before the registry existed), only when effective auto file sync
  is ON. Files are dispatched one after another, never in parallel (one org wallet; same `File` aggregate rules as above).
  This gives the ordering without parking documents in IO Hub Service.
- Backfill for existing deals/orgs: out of scope for v1; files uploaded before the read model exists stay manual-sync.

### 3. hub-service
- `@EventsHandler` for the new event (log + optional cache) so it is consumed; actual sync stays the existing
  `SyncDocumentCommand` path. No new hub logic needed for anchoring.

### 4. inveniam-v2 UI
- DTO: `autoFileSyncPaused?: boolean`; endpoints `.../ledgers/(ledgerType)/file-sync/pause|resume`; API service
  `pauseAutoFileSync / resumeAutoFileSync` (copy `pauseDealConnections` :235-253).
- Row model: `registryCreationEnabled` (= !autoDealConnectionsPaused), `autoFileSyncEnabled`, numeric `walletBalanceValue`;
  fill in both server and pending mappings (`component.ts:219-251`, `:260-284`).
- Two badge columns after `status`: "Registry creation" On/Off, "Auto file sync" On/Off (`NVNM_NEXT` rows only, `-` for every other ledger),
  helpers `getRegistryCreationBadge`, `getAutoFileSyncBadge`. While registry creation is paused, the file sync badge shows
  "Off (registry paused)" and the file-sync Resume item is disabled with tooltip "Resume registry creation first".
- Menu items Pause/Resume auto file sync (confirm modal like `onPauseDealConnections`), shown only for `NVNM_NEXT` rows;
  visibility in `getLedgerActionVisibility`. When `walletBalanceValue <= 0`: registry and file-sync "Start/Resume" items disabled with
  `[invTooltip]` "Wallet balance should be positive" (new combo: disabled `inv-menu-item` + tooltip; verify it renders).
- Strings via `$localize` with `@@hub-integration-settings.ledger-settings.*` IDs; add units to `messages.xlf` and
  `messages.ar-AE.xlf` (run `extract-i18n`).
- Specs: page spec (actions menu, mapping), helper specs (visibility, badges), API service spec.

### 5. NVNM pause/resume fixes (approved in scope)
- `startBootstrap` resolves ledgers with `includeNvnmNext` when the request is for nvnm-next
  (tokenization-bootstrap.service.ts:206); resume must not leave the flag cleared when catch-up fails to start.
- `emitLedgerStatusUpdatedForProvider` (L1931) falls back to the data-validation row when no tokenization row exists.

## Decisions
- Registry id: event read model in data-room. Balance gate: UI only. NVNM pause/resume bugs: fixed in this work.
- Pausing registry creation disables auto file sync; files of a deal are synced only after its registry is ready.
- Auto file sync scope: `NVNM_NEXT` only. All other ledgers (NVNM L2, Provenance, Accumulate, etc.) have no auto file sync,
  no file-sync endpoints, no badge value and no menu items.

## Out of scope
- Helm/base compose `INV_HUB_SERVICE_HOST` for deals (from previous investigation).
- Backfilling registry read model for existing deals.
- Catch-up of deals created and files uploaded while registry creation or auto file sync was paused.
- Commits: never include `.gitignore` / `docker-compose.override.yml`.

## Verification
- Unit: deals command/controller specs, data-room saga + command handler specs (paused / not paused / non-NVNM_NEXT ledger ignored /
  no registry), v2 helper + page + API specs (`nx test hub-integration-settings`, `nx test inveniam-api`).
- Local E2E: rebuild `shared-modules/Events`, restart `inv-deals-ms`, `inv-data-room-ms`, `inv-hub-ms`; on
  `localhost:9880/settings/blockchain/ledgers` see both badges for NVNM_NEXT; upload a file to an Active NVNM deal ->
  `docker logs inv-hub-ms` shows `SyncDocumentCommand` for NVNM_NEXT, taxonomy shows NVNM sync; pause file sync -> new upload
  only syncs Metachain; pause registry creation -> new upload only syncs Metachain and the file sync badge shows
  "Off (registry paused)"; upload a file before the deal's registry is ready -> it syncs to NVNM_NEXT after
  `DealLedgerRegistryReadyEvent`; with 0 balance the resume items are disabled with the tooltip.

## Implementation notes
Where the code differs from the design above:

- Registry-ready source: for `nvnm-next`, registry creation completes through symbol registration, not token deploy.
  `HubSymbolRegisteringSucceededEvent` carries the registry id as `symbol`, decoded from the transaction receipt.
  There is no separate registry-ready event: data-room consumes `HubSymbolRegisteringSucceededEvent` directly
  (`hub-auto-sync/domain/events/hub-symbol-registering-succeeded.handler.ts`). deals is unchanged for this step.
- Trigger: there is no second `@Saga()`. The existing `autoSyncTaxonomyPayloads` in `taxonomy.saga.ts` maps `FDRAutoSyncInitEvent`
  to `RequestFileAutoSyncCommand { fileId, userId, organisationId }`. Its handler runs the Metachain `RequestDataRoomFileTaxonomyDLTCommand` first,
  then the `NVNM_NEXT` command when the deal is enabled, one after the other on the same `File` aggregate.
  A Metachain failure is logged as a warning and does not block `NVNM_NEXT`. An `NVNM_NEXT` failure is logged and does not fail the command.
- data-room layout: `src/data-room/hub-auto-sync/` holds the read model entities (`organisation_ledger_auto_sync`, `deal_ledger_registry`),
  repositories, `HubAutoSyncService`, `RequestFileAutoSyncCommand`, `SyncDealFilesToHubLedgerCommand` and both event handlers.
  Migration: `src/data-room/migrations/1794900000000-add-hub-auto-sync-tables.ts`.
- Pending files for a deal: `LINKED`, not deleted, with a checksum, and no `data_room_file_taxonomies` row with the same checksum
  for `ledger_provider = NvnmNext`. Ordered by `created_at`. A failed file does not stop the next one.
- Row model: `autoFileSyncPaused` and `walletBalanceValue` are carried as-is. On/Off is derived in the helpers
  (`isRegistryCreationPaused`, `isAutoFileSyncOn`), not stored as `registryCreationEnabled` / `autoFileSyncEnabled`.
  An unknown wallet balance counts as not positive, so the Resume items are disabled.
- The existing "Resume deal connections" menu item keeps its label and now has the same wallet-balance disabled state and tooltip.
- New endpoint errors: `file-sync/pause|resume` for any ledger other than `NVNM_NEXT` returns 400
  "Automatic file sync is available only for NVNM_NEXT".

## Change: reuse `HubSymbolRegisteringSucceededEvent` (implemented)
data-room listens to the event IO Hub Service already publishes when a registry symbol is registered. There is no separate registry-ready event.

What the existing event provides:
- Published only when the transaction status is `DLTOperationStatuses.Succeed` (`apps/hub-service/src/transactions/domain/models/transactions.model.ts`).
- Payload:

```ts
export interface HubSymbolRegisteringSucceededEventPayload extends BaseDealInterface {
  // BaseDealInterface: dealId, userId, userEmail, organisationId, ledgerType: HubLedgerTypeEnum, transactionType
  transactionId: string;
  hubJobId?: string;
  txStartTime?: Date;
  status: DLTOperationStatuses;
  canBeCancelled?: boolean;
  symbol?: string; // registry id for NVNM_NEXT
  taxonomyId?: string;
}
```

- Routed today to `deals`, `hub`, `metachain`, `websocket_main`.

Steps:
1. Events: add `dataroom` to `EventToMSMap.HubSymbolRegisteringSucceededEvent` and `HubSymbolRegisteringSucceededEvent` to `MSToEventsMap.dataroom`.
   Delete `DealLedgerRegistryReadyEvent`, `DealLedgerRegistryReadyPayload`, their exports and map entries.
2. deals: remove `notifyDealLedgerRegistryReady` from `TokenizationBootstrapModel` and `TokenizationBootstrapService`, and `notifyRegistryReady`
   from `SymbolRegistrationSucceededCommandHandler`, with their tests. The handler goes back to its committed behaviour.
3. data-room: replace the registry-ready handler with an `@EventsHandler(HubSymbolRegisteringSucceededEvent)`. It acts only when
   `ledgerType === NVNM_NEXT`, `dealId` is present and `symbol` is non-empty after trim; any other event is ignored.
   Then the same as before: upsert `deal_ledger_registry`, then `SyncDealFilesToHubLedgerCommand`.
4. Tests: data-room handler spec rewritten for the new event; deals specs for the removed calls deleted.

Behaviour difference: data-room no longer waits for deals to persist the registry. If deals fails to save it, data-room still records
the registry and syncs files. Repeated delivery is safe: the registry row is an upsert, and files that already have an `NvnmNext`
taxonomy are skipped.

## Change: reuse `TokenizationBootstrapLedgerStatusUpdatedEvent` for the switches (implemented)
The organisation switches travel on the existing ledger status event. There is no separate automation event.

```ts
export interface TokenizationBootstrapLedgerStatusUpdatedPayload {
  organisationId: string;
  ledgerType: HubLedgerTypeEnum;
  providerType: string;
  connectionStatus: AutoDealConnectionStatus;
  autoDealConnectionsPaused: boolean; // registry creation paused
  dealsConnected: number;
  issueCount: number;
  affectedDealCount: number;
  autoFileSyncPaused?: boolean;       // nvnm-next only; missing means false
}
```

The field is optional, so events already in flight and every existing producer stay valid. Consumers read a missing value as `false`.

Steps:
1. Events: add `autoFileSyncPaused?: boolean` to `TokenizationBootstrapLedgerStatusUpdatedPayload`. Add `dataroom` to the event's routing
   (`EventToMSMap`, `MSToEventsMap.dataroom`). Delete `OrganisationLedgerAutomationUpdatedEvent`, its payload, exports and map entries.
2. deals: `emitLedgerStatusUpdatedForProvider` sets `autoFileSyncPaused` for `nvnm-next` from the same organisation row it reads
   `autoDealConnectionsPaused` from. File-sync pause/resume call `emitLedgerStatusUpdatedForProvider`.
   Remove `emitLedgerAutomationUpdated` and `notifyLedgerAutomationUpdated`; deal-connection pause/resume already send the status event.
3. data-room: the switches handler listens to `TokenizationBootstrapLedgerStatusUpdatedEvent`, acts only for `NVNM_NEXT`, and stores
   `registry_creation_paused = autoDealConnectionsPaused` and `auto_file_sync_paused = autoFileSyncPaused === true`.
4. IO Hub Service: no handler. It does not need the switches.
5. websockets: no new config entry; `autoFileSyncPaused` is added to the existing event's `visiblePayloadProps`.
6. Tests updated for each step.

The status event is also sent when bootstrap counts change. data-room overwrites the same row each time, so repeated delivery is harmless.


## Fix: NVNM_NEXT row in the DLT status popover (implemented)
The file DLT status popover lists a taxonomy only when its ledger name matches an available ledger of the deal.
The taxonomy is stored as `NvnmNext` (lowercased `nvnmnext`); the available ledger is `nvnm-next`. Without an equivalence
entry the NVNM_NEXT row is filtered out and only Metachain is shown, although the sync succeeded.

Change (inveniam-v2, `packages/browser/features/dataroom/src/lib/models/dlt-management.model.ts`):

```ts
export const EQUIVALENT_LEDGER_NAMES: Record<string, string[]> = {
  metachain: ['metachain', 'metachainv2'],
  metachainv2: ['metachain', 'metachainv2'],
  hederahashgraph: ['hederahashgraph', 'hedera-hashgraph'],
  'hedera-hashgraph': ['hederahashgraph', 'hedera-hashgraph'],
  nvnmnext: ['nvnmnext', 'nvnm-next'],
  'nvnm-next': ['nvnmnext', 'nvnm-next'],
};
```

Spec: `models/dlt-management.model.spec.ts` checks that `nvnmnext` and `nvnm-next` are equivalent and that NVNM L2 (`nvnm`) stays separate. The popover component has no spec of its own.

## Fix: ledger row actions menu after pause or resume (implemented)
After Pause or Resume (deal connections or auto file sync), the status chips update but the row actions menu keeps the previous items until the page is reloaded.
The design-system `MenuTriggerForDirective` extends the Angular CDK `CdkMenuTriggerBase`. Its `getMenuContentPortal()` builds the menu portal once with the current `menuData` and rebuilds it only when the menu template changes. The trigger button survives `settingsResource.reload()`, so the menu keeps the row object from its first open.

Change (inveniam-v2, `packages/browser/features/hub-integration-settings/src/lib/pages/ledger-settings-page/`), local to the page; the shared directive stays unchanged:

```ts
// ledger-settings-page.component.ts
// The menu trigger keeps the row it got on first open; read the current one by id.
latestRow(row: LedgerSettingsRow): LedgerSettingsRow {
  return this.displayedSettings().find(({ id }) => id === row.id) ?? row;
}
```

```html
<!-- ledger-settings-page.component.html -->
<ng-template #actions let-menuRow>
  @let element = latestRow(menuRow);
  @let visibility = getLedgerActionVisibility(element, nvnmNextEnabled());
```

Other `invMenuTriggerFor` menus that pass changing row data have the same behaviour. The root fix (rebuild the portal when `menuData` changes) belongs in the design system.

## Fix: pause auto file sync while registry creation is paused (implemented)
While registry creation is paused, the Auto file sync chip shows `Off (registry paused)`, but the menu offered an enabled "Pause auto file sync", because the item followed only the file sync switch. The item is now shown disabled with the same tooltip the Resume item already used.

Change (inveniam-v2, `packages/browser/features/hub-integration-settings/src/lib/`), integration settings only:

```ts
// helpers/ledger-settings-actions.helpers.ts, getLedgerActionVisibility
// File sync is already off while registry creation is paused.
pauseAutoFileSyncDisabledReason:
  fileSyncAvailable && isRegistryCreationPaused(row)
    ? LEDGER_SETTINGS_TEXTS.resumeRegistryCreationFirst
    : undefined,
```

The "Pause auto file sync" menu item in `pages/ledger-settings-page/ledger-settings-page.component.html` binds `[disabled]` and `[invTooltip]` to `pauseAutoFileSyncDisabledReason`. The spec `helpers/ledger-settings-actions.helpers.spec.ts` covers the disabled case.


## Fix: switches never reach data-room (implemented)
Pausing auto file sync or registry creation is saved in deals-service, but data-room keeps syncing files. `TokenizationBootstrapLedgerStatusUpdatedEvent` is never published.

`TokenizationBootstrapModel.notifyLedgerStatusUpdated` (`apps/deals-service/src/core/integration-settings/domain/models/tokenization-bootstrap.model.ts`) uses `` `${organisationId}:${providerType}` `` as the aggregate id. The event store column `aggregates.id` is `uuid`, so the insert fails (`invalid input syntax for type uuid`). `emitLedgerStatusUpdatedForProvider` catches the error and logs `failed to emit ledger status update`. data-room never stores the switches, so both count as on.

Changes:

1. deals-service: the aggregate id becomes `uuid()`, as `notifyConnectionIssueUpdated` in the same model already does. A fixed id per organisation and ledger is not possible: every emit builds a new model at version 0, and the second emit fails the version check.
2. Ordering: with a new aggregate id per event, two events for one organisation and ledger are not ordered. The payload gets an optional `switchesUpdatedAt`, set by deals-service when it emits after saving a switch. data-room stores it and ignores an event older than the stored one. An event without the field is applied.

```ts
export interface TokenizationBootstrapLedgerStatusUpdatedPayload {
  // ...existing fields
  /** nvnm-next only. Missing means auto file sync is not paused. */
  autoFileSyncPaused?: boolean;
  /** ISO time deals-service emitted the switches. data-room drops an event older than the stored one. */
  switchesUpdatedAt?: string;
}
```

3. data-room: migration adds `switches_updated_at TIMESTAMP WITH TIME ZONE NULL` to `organisation_ledger_auto_sync`. `upsertSwitches` writes in one statement and updates an existing row only when the stored time is missing or not newer:

```sql
INSERT INTO organisation_ledger_auto_sync (organisation_id, ledger_type, registry_creation_paused, auto_file_sync_paused, switches_updated_at)
VALUES ($1, $2, $3, $4, $5)
ON CONFLICT (organisation_id, ledger_type) DO UPDATE SET
  registry_creation_paused = EXCLUDED.registry_creation_paused,
  auto_file_sync_paused = EXCLUDED.auto_file_sync_paused,
  switches_updated_at = COALESCE(EXCLUDED.switches_updated_at, organisation_ledger_auto_sync.switches_updated_at),
  updated_at = now()
WHERE EXCLUDED.switches_updated_at IS NULL
   OR organisation_ledger_auto_sync.switches_updated_at IS NULL
   OR EXCLUDED.switches_updated_at >= organisation_ledger_auto_sync.switches_updated_at
RETURNING organisation_id;
```

`LedgerStatusUpdatedHandler` logs `stored switches` or `ignored older switches`.

Existing events checked: `TokenizationBootstrapLedgerStatusUpdatedEvent` is extended with one optional field; no new event.

Tests: deals model (aggregate id is a UUID), service payload carries `switchesUpdatedAt`; data-room handler passes it and logs the ignored case.

Migration: `apps/data-room-service/src/data-room/migrations/1794900000001-add-switches-updated-at-to-organisation-ledger-auto-sync.ts`. Repository test: `hub-auto-sync/infrastructure/organisation-ledger-auto-sync.repository.test.ts`.


## Fix: resume of registry creation registers deals created during the pause (implemented)
A deal created while NVNM L1 registry creation is paused gets no registry. On resume, `resumeAutoDealConnections` starts the catch-up through `startBootstrap`, which takes deals from `findActiveDealsForOrganisation` (`apps/deals-service/src/core/deals/infrastructure/repositories/deal-organisation-mapping.repository.ts`, `deal.status = Active`). A new deal is stored as Coming Soon, so the catch-up enqueues nothing: the deal never gets a registry and its files never reach NVNM L1.

Scope: on resume, register only deals created during the pause. Older deals without a registry are not registered (each registration is a paid transaction from the organisation wallet). The Hub key upload cut-off (`HUB_KEY_UPLOAD_DEAL_CREATED_AFTER`, 1 October 2025) does not fit: it applies to Active deals only and covers almost every deal.

Changes (deals-service only):

1. Pause stores the time on the organisation settings: `config.autoDealConnectionsPausedAt` (ISO string). A repeated pause keeps the earlier time. Resume removes it.
2. `resumeAutoDealConnections` reads the earliest `autoDealConnectionsPausedAt` before it clears the flag. For `nvnm-next` with a stored time it passes it to `startBootstrap`:

```ts
startBootstrap(request, userInfo, TokenizationBootstrapTriggerEnum.ledgerConnected, {
  skipFailedJobs: true,
  pausedDealsCreatedAfter: new Date(pausedAt) // nvnm-next only
});
```

3. `startBootstrap` with `pausedDealsCreatedAfter` takes Active and Coming Soon deals created at or after that time; otherwise the Active-only list stays. New repository method:

```ts
findDealsForOrganisationByStatus(
  organisationId: string,
  statuses: DealStatus[],
  createdAfter?: Date
): Promise<ActiveDealForOrganisation[]>
// findActiveDealsForOrganisation(organisationId, createdAfter) delegates with [DealStatus.Active]
```

4. `precheckDeal` still skips a deal that already has a registry (`isSymbolAlreadyRegisteredAndDeployed`).
5. No stored time (paused before this change, or another ledger): the current behaviour stays (Active deals only).

After the registry is created, data-room's `HubSymbolRegisteringSucceededHandler` runs `SyncDealFilesToHubLedgerCommand`, which syncs the files uploaded during the pause.

Tests: pause stores and keeps `autoDealConnectionsPausedAt`; resume passes it for `nvnm-next` and clears it; `startBootstrap` uses Active and Coming Soon with the cut-off; repository builds the status and date filter.

A failed catch-up start keeps the ledger paused with the original `autoDealConnectionsPausedAt`. Repository test: `apps/deals-service/src/core/deals/infrastructure/repositories/deal-organisation-mapping.repository.test.ts`.


## Fix: catch-up skips files with an unset `is_deleted` (implemented)
After a deal's registry is created, `SyncDealFilesToHubLedgerCommand` found no files (`pending: 0`) although the deal had a linked file with only a Metachain taxonomy. `DealLedgerRegistryRepository.findFileIdsWithoutLedgerTaxonomy` (`apps/data-room-service/src/data-room/hub-auto-sync/infrastructure/deal-ledger-registry.repository.ts`) filtered `f.is_deleted = false`. Files whose `is_deleted` is NULL never match.

```sql
AND f.is_deleted IS NOT TRUE
```

NULL and `false` both count as not deleted. Test: `hub-auto-sync/infrastructure/deal-ledger-registry.repository.test.ts` checks the filter.


## Fix: Retry of an NVNM L1 connection issue does nothing (implemented)
A failed NVNM L1 registry job keeps the hub key row in **Error** (`issueCount > 0` in `resolveAutoDealConnectionStatus`). Retry in "View connection issues" answers 202 but creates no job, and the row stays in Error.

1. The UI sends `POST /new-deals/integration-settings/organisations/connection-issues/<jobId>/retry`. Response: 202 with an empty body.
2. `TokenizationBootstrapService.retryFailedJobs` finds the failed job and calls `prepareSingleDealBootstrap` without `includeNvnmNext` (`apps/deals-service/src/core/integration-settings/application/services/tokenization-bootstrap.service.ts`).
3. `resolveConnectedOrgLedgers` drops NVNM L1 unless that flag is set:
   ```ts
   // NVNM L1 registry is started from deal creation. The shared job skips it.
   if (setting.providerType === ProviderTypeEnum.nvnmNext && !options.includeNvnmNext) {
     return false;
   }
   ```
4. No ledgers are left, so the deal is skipped ("No Hub-connected organisation ledger found…"). Nothing is logged and no job is created.

Only `DealCreatedNvnmRegistryCommandHandler` passes `includeNvnmNext: true`. The retry path was not updated.

Proposed fix (deals-service, small):
- In `retryFailedJobs`, pass `includeNvnmNext: job.providerType === ProviderTypeEnum.nvnmNext` to `prepareSingleDealBootstrap`. This covers both single Retry and Retry all, since both go through it.
- Add a unit test: retrying a failed `nvnm-next` job creates a new pending job.
- Extra, not required: log a warning when the retry skips a deal, with the reason.

Implemented in `retryFailedJobs`:

```ts
const prepared = await this.prepareSingleDealBootstrap({
  // ...
  trigger: TokenizationBootstrapTriggerEnum.retry,
  runId,
  includeNvnmNext: job.providerType === ProviderTypeEnum.nvnmNext
});
for (const skipped of prepared.response.skipped) {
  logger.warn('TokenizationBootstrapService: retry skipped', {
    organisationId, jobId, dealId, providerType, reason
  });
}
```

The skip warning is in scope. Tests in `tokenization-bootstrap.service.test.ts`: a failed `nvnm-next` job is retried (new pending job, batch enqueued with trigger `retry`); a skipped retry logs the warning with the reason.


## Fix: hide the auto file sync items while the ledger row is in Error (implemented)
A row in Error (a failed registry job counted in `issueCount`, or a failed hub connection) hides "Pause deal connections", because that item needs `isConnectionActive(row)`. "Pause auto file sync" and "Resume auto file sync" stay visible on the same row. File sync items follow the same rule as the registry item.

Proposed fix (inveniam-v2, `packages/browser/features/hub-integration-settings/src/lib/helpers/ledger-settings-actions.helpers.ts`):
- In `getLedgerActionVisibility`, file sync items are available only while the row is not in Error:
  ```ts
  const fileSyncAvailable =
    hubConfigured && supportsAutoFileSync(row) && !isConnectionError(row);
  ```
  "Pause auto file sync" and "Resume auto file sync" are both hidden in Error.
- Spec (`ledger-settings-actions.helpers.spec.ts`): an NVNM L1 row in Error returns `showPauseAutoFileSync: false` with file sync on and `showResumeAutoFileSync: false` with file sync paused; an Active row is unchanged.

---

## Related pages
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [Open Questions](Open%20Questions.md)

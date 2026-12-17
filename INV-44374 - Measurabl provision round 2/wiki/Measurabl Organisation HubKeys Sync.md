---
name: Measurabl Organisation HubKeys Sync
date: 2026-12-10T12:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - diagram
  - how-to
---

# Measurabl Organisation HubKeys Sync

**Summary**: Measurabl file sync on the current organisation HubKeys path. L1. The customer uses existing IO screens. IO Hub Service runs the existing symbol and document transactions.

**Sources**: `apps/hub-service/src/integration-keys/`; `apps/deals-service/src/core/integration-settings/application/services/event-factory-providers/Hub/hub-events-factory.ts`; `apps/hub-service/src/transactions/domain/sagas/transactions.sagas.ts`; `apps/hub-service/src/transactions/transactions.controller.ts`; `apps/hub-service/src/transactions/domain/models/transactions.model.ts`; `apps/data-room-service/src/data-room/data-room.controller.ts`; `apps/data-room-service/src/data-room/taxonomy/application/sagas/taxonomy.saga.ts`; `apps/data-room-service/src/data-room/taxonomy/domain/services/taxonomy-functional.service.ts`; `shared-modules/Events/Hub/interfaces.ts` (`LedgerUiNames`).

**Last updated**: 2026-12-17

---

The ledger is L1. The code value is `NVNM_NEXT`. The UI label is NVNM (source: `LedgerUiNames`). HubKeys are organisation scope. IO Hub Service reads them from IO Vault and signs as the organisation wallet.

`OrganisationToHubProvision` and `ClientDLTTransaction` are not part of this path. IO Hub Service does not consume them in this iteration ([ADR-0001 Disable Round 1 Hub Provisioning Events](ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)).

## Manual actions

These actions are manual. Everything after the click is the current implementation. Symbol registration on deal creation ([Deal Ledger Automation](Deal%20Ledger%20Automation.md)) and the V2 API ([V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md)) are replacing the deal, symbol, storage and upload rows. Sync stays manual.

| Step | Who acts | Where |
| --- | --- | --- |
| Integration keys exist on THE HUB, and the organisation wallet holds native L1 token. The webhook already reaches IO Hub Service. | Already done outside IO | THE HUB |
| Upload those keys to the IO organisation for L1. The screen label is NVNM. The API is `POST /hub/integration-keys`. | Customer, organisation admin | IO organisation HubKeys |
| Create the deal | Customer | Deals |
| Register the symbol on that deal for NVNM | Customer | Deal → Apps & Integrations → Register symbol |
| Connect a data room storage provider | Customer | Data room |
| Upload the file | Customer | Data room |
| Click Sync on that file for NVNM | Customer | File → Sync |

Register symbol connects the ledger. Sync is one request: `POST /dataroom/taxonomy/create-request/{fileId}` (source: `data-room.controller.ts`). That request creates the taxonomy and emits `HubDocumentSyncingRequestedEvent`. The IO user who clicks Sync is the user on that request.

## Sequence

```plantuml
@startuml
title Measurabl round 2 — current organisation HubKeys path

actor "Customer" as User
participant "Deals" as Deals
participant "Data room" as DR
participant "IO Hub Service" as IO
database "IO Vault" as Vault
participant "THE HUB" as Hub

== Already done outside IO ==

note over Hub
  Keys exist.
  Organisation wallet holds native L1.
  Webhook reaches IO Hub Service.
end note

== Manual ==

User -> Vault : Upload organisation HubKeys\nNVNM (L1, NVNM_NEXT)
User -> Deals : Create deal
User --> Deals : Register symbol for NVNM

== Current symbol transaction ==

Deals --> IO : HubSymbolRegisteringRequestedEvent
IO -> Vault : Read organisation HubKeys
IO -> Hub : Register as the organisation wallet
Hub --> IO : POST /hub/transactions/on-complete
IO --> Deals : HubSymbolRegisteringSucceededEvent\nsymbol Active, ledger connected

== Manual ==

User -> DR : Connect data room storage
User -> DR : Upload file
User --> DR : Click Sync for NVNM

== Current document transaction ==

DR --> DR : POST /dataroom/taxonomy/create-request/{fileId}\ntaxonomy row created
DR --> IO : HubDocumentSyncingRequestedEvent\nsymbol, taxonomyId
IO -> Vault : Read organisation HubKeys
IO -> Hub : Sync document as the organisation wallet
note over Hub : Inside THE HUB stays out of scope
Hub --> IO : POST /hub/transactions/on-complete
IO --> DR : HubDocumentSyncingSucceededEvent
DR --> DR : Taxonomy status Succeed
DR --> User : File shows Synced

@enduml
```

Deals emits `HubSymbolRegisteringRequestedEvent` (source: `hub-events-factory.ts`). IO Hub Service handles it with `RegisterSymbolCommand` (source: `transactions.sagas.ts`). On success it emits `HubSymbolRegisteringSucceededEvent`. The deal symbol is Active. Sync sends that symbol.

IO Hub Service handles `HubDocumentSyncingRequestedEvent` with `SyncDocumentCommand` (source: `transactions.sagas.ts`). On THE HUB webhook it emits `HubDocumentSyncingSucceededEvent` (source: `transactions.model.ts`). Data room `TaxonomySaga` runs `UpdateDataRoomFileTaxonomyCommand`, which sets the taxonomy status (source: `taxonomy.saga.ts`, `taxonomy-functional.service.ts`).

No further customer action sits between Sync and the Synced badge. A missing taxonomy, a symbol that is not Active, or HubKeys stored under L2 (`NVNM`) stops the transaction before THE HUB can complete it.

## Related pages

- [ADR-0001 Disable Round 1 Hub Provisioning Events](ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md)
- [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)
- [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md)

---
name: Deal Ledger Automation
date: 2026-12-10T13:59:00.000Z
tags:
  - inv-42559-measurabl-provision-round-2
  - inv-42559
  - wiki
  - how-to
---

# Deal Ledger Automation

**Summary**: How the deals service registers a deal symbol on Hub ledgers without the Register symbol click. One environment switch starts that job for every connected Hub ledger. NVNM L1 is inside that same job.

**Sources**: `apps/deals-service/src/core/integration-settings/application/services/tokenization-bootstrap.service.ts`; `apps/deals-service/src/config/environment.ts`; `helm/configs/deals.yaml`; `docker-compose.yml`; `apps/deals-service/src/core/deals/domain/models/deal.model.ts`; `apps/deals-service/src/core/deals/domain/commands/update-deal.command.ts`; `apps/deals-service/src/core/integration-settings/application/sagas/deal-integration-events.sagas.ts`; `apps/deals-service/src/core/integration-settings/domain/commands/deal-activated-bootstrap.command.ts`; `apps/deals-service/src/core/integration-settings/domain/events/deal-activated.event.handler.ts`; `apps/deals-service/src/core/integration-settings/domain/commands/symbol-registration-succeeded.command.ts`; `apps/deals-service/src/core/integration-settings/domain/commands/hub-set-integration-keys-complete-bootstrap.command.ts`; `apps/deals-service/src/core/integration-settings/application/controllers/organisation-integration-settings.controller.ts`; `apps/deals-service/src/core/integration-settings/domain/services/token-metadata-derivation.service.ts`; `shared-modules/Events/DLT/interfaces.ts`; `shared-modules/Events/Deals/Deals/deal-activated.event.ts`; `shared-modules/Events/EventsConstants.ts`; `apps/data-room-service/src/data-room/taxonomy/application/sagas/taxonomy.saga.ts`.

**Last updated**: 2026-12-10

---

The deals service can register a symbol for a deal on the organisation's Hub ledgers, and on most of those ledgers it then deploys a token. The customer does not open the deal and click Register symbol. The code lives in `TokenizationBootstrapService`.

## The switch

`ENABLE_TOKENIZATION_BOOTSTRAP=true` on the deals service is the only switch. `environment.ts` reads it as `enableTokenizationBootstrap`. Helm sets it to `"false"` in `helm/configs/deals.yaml`. Local compose sets it to `true`.

With the switch off, saving HubKeys, setting a deal to Active, and `POST /integration-settings/organisations/tokenization-bootstrap` all return without registering a symbol. The POST still responds `202` with an empty `enqueued` list and a `runId`.

With the switch on, the same job starts for every Hub ledger already connected to the organisation. It is not limited to three ledgers.

## What must already be true

- Batch processing is running. The deals service enqueues there. If it is down, bootstrap stops with `Tokenization bootstrap requires batch-processing-ms`.
- The organisation has an Active Hub integration setting for the ledger. Saving HubKeys while the switch is already on creates that setting. Keys saved while the switch was off do not.
- Automatic deal connections are not paused on that ledger. Pause and resume are `POST /integration-settings/organisations/ledgers/{ledgerType}/pause` and `.../resume` (`HubKeysEdit`).
- The Hub connection probe does not report the ledger disconnected. An inconclusive probe still allows the job.
- Quorum, Metachain, and Hyperledger are skipped when HubKeys are saved (`ExcludedProviderTypeEnum` in `hub-set-integration-keys-complete-bootstrap.command.ts`).

The bootstrap does not read a wallet balance. For an NVNM L1 write to finish, the organisation wallet still has to hold native L1 token. An empty wallet fails on THE HUB after the job has started. The webhook `POST /hub/transactions/on-complete` has to reach IO Hub Service so the deal setting can become Active.

## Three ways a symbol starts

| Way | What happens |
| --- | --- |
| A deal becomes Active | `DealActivatedEvent` registers that one deal on every connected Hub ledger. |
| HubKeys are saved while the switch is on | Active deals created on or after 1 October 2025 are registered on that ledger. Older Active deals stay as they are. |
| `POST /integration-settings/organisations/tokenization-bootstrap` | Every current Active deal is registered. No October 2025 cutoff. Body `{ "providerType": "nvnm-next" }` limits the run to NVNM L1. Permission `DealEditAppstore`. |

`GET /integration-settings/organisations/tokenization-bootstrap/{runId}` shows each job. `GET /integration-settings/organisations/connection-issues` lists failures.

A deal is skipped when its symbol is already registered and deployed, a register or deploy is already pending, or a bootstrap job is already in progress.

## Deal status and the event

A new deal is stored as Coming Soon (`deal.model.ts`). The person sets the status to Active through the deal update. That save writes `Active` and applies `DealActivatedEvent`. The deals service consumes the event. The saga `subscribeForDealActivatedEvent` runs `DealActivatedBootstrapCommand`, which calls `bootstrapSingleDeal`. The event handler only logs.

The event does not write the status. The status write emits the event. There is no extra publish after the save. Publishing `DealActivatedEvent` by itself starts the same registration and leaves the deal status unchanged. `bootstrapSingleDeal` does not read the deal status.

The payload needs `dealId` and `organisationId`. Without `organisationId` the command returns. `userId` falls back to `meta.createdBy`. `previousStatus` is on the event and unused by the bootstrap. The aggregate id is the deal id.

Metachain is also a consumer of `DealActivatedEvent` (`EventsConstants.ts`). In this repo the deals service is the consumer that starts the bootstrap.

A later edit of a deal that is already Active does not emit the event again.

## One job, two endings

Every eligible ledger starts with symbol registration. The event is `HubSymbolRegisteringRequestedEvent`, the same event as the Register symbol screen.

`REGISTER_AS_DEPLOY_PROVIDERS` is a hardcoded set in `tokenization-bootstrap.service.ts`, not an environment flag:

- Accumulate (`accumulate`)
- Provenance (`provenance`)
- NVNM L1 (`nvnm-next`, screen label NVNM)

`shouldDeployAfterRegister` is false for those three. When the symbol succeeds, `onRegisterSucceeded` marks the job Done. No token-deploy transaction is sent.

Every other connected Hub ledger continues in the same job: phase `Deploying`, then a token deploy. The job phases are Pending, Registering, Deploying, Done, or Failed.

On register success, the deals service sets `isTokenDeployed` to true for Accumulate, Provenance, NVNM L2 (`nvnm`), and NVNM L1 (`symbol-registration-succeeded.command.ts`). NVNM L2 is marked connected after registration, and it is absent from `REGISTER_AS_DEPLOY_PROVIDERS`. If the global job runs for L2, it still starts a token deploy after the symbol succeeds.

The screen flag `isRegisterSymbolSupported` is set on Accumulate, Provenance, and both NVNM UI configs. It changes how the deal screen handles provider errors. It does not choose which ledger skips the token.

## Token fields

The deals service fills these during the job. Decimals default to 18. Total supply is 0 (`DEFAULT_TOTAL_SUPPLY` in `token-metadata-derivation.service.ts`, and `totalSupply: 0` on the register-as-deploy path). For ledgers that deploy, the symbol is a generated ticker when the deal does not already have one, and the name comes from the deal title. For Accumulate, Provenance, and NVNM L1 the symbol is the existing symbol or the deal id. Nothing has to be entered before the job starts. A token does not have to exist before symbol registration starts.

## Document sync

This job stops when the deal is connected to the ledger. It does not create a file taxonomy.

The data room creates a taxonomy inside `requestChecksumVerification`. The only automatic caller is Metachain: `TaxonomySaga.autoSyncTaxonomyPayloads` handles `FDRAutoSyncInitEvent` and always passes `LedgerTypes.Metachain`. An NVNM taxonomy is created by the Sync click, `POST /dataroom/taxonomy/create-request/{fileId}`.

## NVNM inside the global job

NVNM L1 registry creation uses this same switch. There is no NVNM-only setting. `nvnm-next` is named only in `REGISTER_AS_DEPLOY_PROVIDERS`, which tells the global job to stop after the symbol.

That mixes NVNM registry creation with token creation for the other ledgers. The stated direction is to skip provider `nvnm-next` in `resolveConnectedOrgLedgers` and in the HubKeys-upload handler, and to leave the switch in place for the other ledgers. That skip is not in the code. Whether provider `nvnm` (L2) is skipped with it is open.

## Related pages

- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)
- [Open Questions](Open%20Questions.md)
- [Wiki Index](index.md)

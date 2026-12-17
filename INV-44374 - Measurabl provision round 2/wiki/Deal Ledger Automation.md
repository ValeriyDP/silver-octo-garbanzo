---
name: Deal Ledger Automation
date: 2026-12-11T12:40:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
  - how-to
---

# Deal Ledger Automation

**Summary**: How the deals service registers a deal symbol on Hub ledgers without the Register symbol click. NVNM L1 is registered when the deal is created. The shared job skips that ledger. Live still rejects the NVNM L1 write until Helm is changed.

**Sources**: `helm/configs/deals.yaml` (local chart); `apps/deals-service/src/core/integration-settings/application/services/tokenization-bootstrap.service.ts`; `apps/deals-service/src/core/integration-settings/domain/commands/deal-created-nvnm-registry.command.ts`; `apps/deals-service/src/core/integration-settings/application/sagas/deal-integration-events.sagas.ts`; `apps/deals-service/src/config/environment.ts`; `apps/hub-service/src/config/environment.ts`; `apps/hub-service/src/transactions/application/providers/ledger-io.provider.ts`; `helm_env_configs/apps/inveniam/configs/defaults.yaml`; `helm_env_configs/apps/inveniam/configs/environments/prod.yaml`; `helm_env_configs/apps/inveniam/values/deals.yaml.gotmpl`; `helm_env_configs/apps/inveniam/values/hub.yaml.gotmpl`; `shared-modules/Events/DLT/tokenization-bootstrap.interfaces.ts`; `apps/deals-service/src/core/integration-settings/application/controllers/organisation-integration-settings.controller.ts`; `iac_deployments/configs/applications/inveniam_public_api.yaml.tpl`.

**Last updated**: 2026-12-17

---

The deals service can register a symbol for a deal on the organisation's Hub ledgers, and on most of those ledgers it then deploys a token. The customer does not open the deal and click Register symbol. The code lives in `TokenizationBootstrapService`.

## The switch

`ENABLE_TOKENIZATION_BOOTSTRAP=true` on the deals service is the only switch. `environment.ts` reads it as `enableTokenizationBootstrap`.

| Where | Value | Source |
| --- | --- | --- |
| Live and non-live (deployed) | `true` | `feature_tokenization_bootstrap: true` in `helm_env_configs/apps/inveniam/configs/defaults.yaml`, rendered by `values/deals.yaml.gotmpl`. No environment file overrides it. |
| Local compose | `true` | `docker-compose.yml` |
| Local Helm chart | `"false"` | `inveniam.io/helm/configs/deals.yaml`. Applies only when deals runs from that chart. |

The per-ledger brake is **Pause deal connections** on the organisation HubKeys screen. It sets `autoDealConnectionsPaused` on that ledger, and the job skips it.

The brake and its status are deals-service routes, guarded by the organisation token (`apps/deals-service/src/core/integration-settings/application/controllers/organisation-integration-settings.controller.ts`):

| Route | Does |
| --- | --- |
| `GET /new-deals/integration-settings/organisations` | One entry per organisation ledger, with `autoDealConnectionsPaused`, `connectionStatus` (`Active`, `Paused` or `Error`), `dealsConnected` and `issueCount`. `Paused` wins over `Error`; `Error` means unresolved connection issues or a failed hub connection (`domain/utils/auto-deal-connection-status.util.ts`). |
| `POST /new-deals/integration-settings/organisations/ledgers/{ledgerType}/pause` | Sets the brake. Needs `HubKeysEdit`. |
| `POST /new-deals/integration-settings/organisations/ledgers/{ledgerType}/resume` | Clears the brake and starts a catch-up bootstrap run (`runId`). Needs `HubKeysEdit`. |
| `GET /new-deals/integration-settings/organisations/connection-issues` | The failures behind `Error`. Needs `HubKeysView`. |

None of these routes is in the V2 API gateway table (`iac_deployments/configs/applications/inveniam_public_api.yaml.tpl`), so a V2 API client cannot read or change the brake. The environment switch is not exposed by any route: a ledger can show `Active` while the job is off.

With the switch off, saving HubKeys, setting a deal to Active, and `POST /integration-settings/organisations/tokenization-bootstrap` all return without registering a symbol. The POST still responds `202` with an empty `enqueued` list and a `runId`.

With the switch on, the same job starts for every connected Hub ledger except NVNM L1. NVNM L1 has its own start, below.

## What must already be true

- Batch processing is running. The deals service enqueues there. If it is down, bootstrap stops with `Tokenization bootstrap requires batch-processing-ms`.
- The organisation has an Active Hub integration setting for the ledger. Saving HubKeys while the switch is already on creates that setting. Keys saved while the switch was off do not.
- Automatic deal connections are not paused on that ledger. Pause and resume are `POST /integration-settings/organisations/ledgers/{ledgerType}/pause` and `.../resume` (`HubKeysEdit`).
- The Hub connection probe does not report the ledger disconnected. An inconclusive probe still allows the job.
- Quorum, Metachain, and Hyperledger are skipped when HubKeys are saved (`ExcludedProviderTypeEnum` in `hub-set-integration-keys-complete-bootstrap.command.ts`).

The bootstrap does not read a wallet balance. For an NVNM L1 write to finish, the organisation wallet still has to hold native L1 token. An empty wallet fails on THE HUB after the job has started. The webhook `POST /hub/transactions/on-complete` has to reach IO Hub Service so the deal setting can become Active.

## Four ways a symbol starts

| Way | What happens |
| --- | --- |
| A deal is created | `DealCreatedEvent` runs `DealCreatedNvnmRegistryCommand`. That registers provider `nvnm-next` only. Metachain connect on the same event is unchanged. |
| A deal becomes Active | `DealActivatedEvent` registers that one deal on every connected Hub ledger except `nvnm-next`. |
| HubKeys are saved while the switch is on | Active deals created on or after 1 October 2025 are registered on that ledger. Older Active deals stay as they are. Saving NVNM L1 keys still prepares the organisation ledger and does not fan symbols out to existing deals. |
| `POST /integration-settings/organisations/tokenization-bootstrap` | Every current Active deal is registered on the connected Hub ledgers except `nvnm-next`. No October 2025 cutoff. Permission `DealEditAppstore`. |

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

## NVNM L1 registry

Creating a deal emits `DealCreatedEvent`. The saga `subscribeForDealCreatedNvnmRegistry` runs `DealCreatedNvnmRegistryCommand`, which calls `bootstrapSingleDeal` with `providerType: nvnm-next` and `includeNvnmNext: true`. `resolveConnectedOrgLedgers` drops `nvnm-next` on every other call, so the Active-deal job, the HubKeys fan-out, and the manual POST do not register it again.

`nvnm-next` stays in `REGISTER_AS_DEPLOY_PROVIDERS`. The job stops after the symbol. The deal is still stored as Coming Soon. This path does not change the deal status.

The organisation still needs an Active Hub integration setting for `nvnm-next`, deal connections for that ledger not paused, and native L1 token on the organisation wallet. `ENABLE_TOKENIZATION_BOOTSTRAP` must be true. NVNM L2 (`nvnm`) stays in the shared job.

## Live Helm for NVNM L1 writes

This value was not changed.

`helm_env_configs/apps/inveniam/configs/defaults.yaml` sets `enable_nvnm_next: true`. `helm_env_configs/apps/inveniam/configs/environments/prod.yaml` overrides it to `'false'`. `helm_env_configs/apps/inveniam/values/hub.yaml.gotmpl` renders that as `ENABLE_NVNM_NEXT` on IO Hub Service.

While `ENABLE_NVNM_NEXT` is false, `LedgerIOProvider.write` rejects `NVNM_NEXT`. The deals service can still enqueue the registry. The write stops in IO Hub Service. Live registry creation for NVNM L1 needs `enable_nvnm_next` set to `true` in `apps/inveniam/configs/environments/prod.yaml`. That change is prepared here only; a person applies it.

`ENABLE_TOKENIZATION_BOOTSTRAP` is already `true` on live. No live change is required for the switch.

## Code state

The deal-created registry (`DealCreatedNvnmRegistryCommand`, `subscribeForDealCreatedNvnmRegistry`, `includeNvnmNext` on `bootstrapSingleDeal`, trigger `TokenizationBootstrapTriggerEnum.dealCreated`) is in the `inveniam.io` working tree, not committed and not merged.

Do not commit `.gitignore` with this feature. Its working-tree change adds local-environment entries only (`tmp/*`, `graylog/*`, `data/*`, `docker-compose.override.yml`, `dev-tools/inv-floci-az/`). `docker-compose.override.yml` and `apps/metachain-service/root` are not part of this feature either.

## Related pages

- [ADR-0002 Register NVNM L1 On Deal Creation](ADR-0002%20Register%20NVNM%20L1%20On%20Deal%20Creation.md)
- [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md)
- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)
- [Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md)
- [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)

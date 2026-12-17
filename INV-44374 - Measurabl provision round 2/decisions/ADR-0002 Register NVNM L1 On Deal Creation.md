---
name: ADR-0002 Register NVNM L1 On Deal Creation
date: 2026-12-11T00:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - adr
  - architecture
---

# ADR-0002 Register NVNM L1 On Deal Creation

- **Status**: Accepted
- **Date**: 2026-12-11
- **Area**: deals-service, helm
- **Deciders**: Feature developer
- **Related**: [Deal Ledger Automation](Deal%20Ledger%20Automation.md), [ADR-0001 Disable Round 1 Hub Provisioning Events](ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)

## Context

Every deal needs an NVNM L1 (`nvnm-next`) registry before its files can sync. Today that needs the Register symbol click, or the tokenization bootstrap job, which starts only when a deal becomes Active (`DealActivatedEvent`), when HubKeys are saved, or on the manual bootstrap POST.

`ENABLE_TOKENIZATION_BOOTSTRAP` is one job for every connected Hub ledger. On most ledgers it registers a symbol and then deploys a token. `nvnm-next` is only named in the hardcoded `REGISTER_AS_DEPLOY_PROVIDERS`, which stops the job after the symbol. NVNM L1 registry creation is therefore tied to token creation on the other ledgers and to the deal status change.

## Decision

On `DealCreatedEvent`, register `nvnm-next` only. Take `nvnm-next` out of every other start of the shared job.

- Saga `subscribeForDealCreatedNvnmRegistry` maps `DealCreatedEvent` to `DealCreatedNvnmRegistryCommand` (`dealId`, `organisationId`, `userId`).
- The command calls `bootstrapSingleDeal` with `providerType: nvnm-next`, `includeNvnmNext: true` and trigger `TokenizationBootstrapTriggerEnum.dealCreated`.
- `bootstrapSingleDeal` passes `includeNvnmNext` to `prepareSingleDealBootstrap`, then to `resolveConnectedOrgLedgers`, which keeps `nvnm-next` only when the flag is true. The Active-deal job, the HubKeys fan-out and the manual POST leave it out.
- `nvnm-next` stays in `REGISTER_AS_DEPLOY_PROVIDERS`, so the job stops after the symbol.
- The deal stays Coming Soon. Metachain connect on deal creation is unchanged.
- NVNM L2 (`nvnm`) stays in the shared job.

## Alternatives considered

- **Keep NVNM L1 in the shared job and activate the deal** — rejected. Activation is a manual status change, and it also starts symbol and token jobs on every other connected ledger.
- **Publish `DealActivatedEvent` without changing the status** — rejected. Same fan-out to every ledger, and the event no longer matches the deal state.
- **A per-ledger environment switch** — not available. The job has one switch; the per-ledger control is the organisation's Pause deal connections.

## Consequences

- **Positive**: A deal created through the UI or the V2 API gets its NVNM L1 registry with no click and no status change.
- **Negative / trade-offs**: Every deal of an organisation with active NVNM L1 HubKeys spends native L1 token at creation. A ledger paused with Pause deal connections is still skipped.
- **Follow-ups / open threads**:
  - Live: `enable_nvnm_next` is `'false'` in `helm_env_configs/apps/inveniam/configs/environments/prod.yaml`. IO Hub Service rejects `NVNM_NEXT` writes until it is `true`. Prepared, not applied.
  - Whether NVNM L2 should also leave the shared job ([Open Questions](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Open%20Questions.md) #1).

## Affected code

Repository `inveniam.io`. Not committed at the time of writing. Do not commit `.gitignore` with this feature. Its working-tree change adds local-environment entries only (`tmp/*`, `graylog/*`, `data/*`, `docker-compose.override.yml`, `dev-tools/inv-floci-az/`). `docker-compose.override.yml` and `apps/metachain-service/root` are not part of this feature either.

| Path | What changed |
| ---- | ------------ |
| `apps/deals-service/src/core/integration-settings/domain/commands/deal-created-nvnm-registry.command.ts` | New command and handler (with test) |
| `apps/deals-service/src/core/integration-settings/domain/commands/index.ts` | Registers the new handler |
| `apps/deals-service/src/core/integration-settings/application/sagas/deal-integration-events.sagas.ts` | `subscribeForDealCreatedNvnmRegistry` |
| `apps/deals-service/src/core/integration-settings/application/services/tokenization-bootstrap.service.ts` | `includeNvnmNext`; `resolveConnectedOrgLedgers` drops `nvnm-next` by default |
| `shared-modules/Events/DLT/tokenization-bootstrap.interfaces.ts` | `TokenizationBootstrapTriggerEnum.dealCreated` |

## Related

- [Decision register](INV-44374%20-%20Measurabl%20provision%20round%202/decisions/INDEX.md)
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md)
- [Wiki](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)

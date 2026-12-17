---
name: ADR-0001 Disable Round 1 Hub Provisioning Events
date: 2026-12-10T00:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - adr
  - architecture
---

# ADR-0001 Disable Round 1 Hub Provisioning Events

- **Status**: Accepted
- **Date**: 2026-12-10
- **Area**: hub-service, shared-modules
- **Deciders**: Feature developer
- **Related**: [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)

## Context

The first round added two events consumed by IO Hub Service. `OrganisationToHubProvision` links an IO organisation to THE HUB through the THE HUB admin API: organisation, `NVNM_NEXT` profile, organisation wallet, webhook, and the Vault HubKeys write. `ClientDLTTransaction` creates a per-portfolio Identity wallet on THE HUB and signs `addRegistry` / `addRecord` as `{portfolioId}@measurabl.com`. It reads `io_hub_organisation_map`, which only `OrganisationToHubProvision` fills.

In this iteration IO cannot call THE HUB for those flows. Neither event has a step that can succeed. With the handlers registered, an accidental publish still calls THE HUB and fails. `StoreDealAnchorRegistrySaga` also listens to every `HubSymbolRegisteringSucceededEvent`, including an organisation HubKeys register, and can start a document write as an Identity.

## Decision

Keep the code; make it unreachable. Each block is commented out with a `// NOTE:` that IO cannot call THE HUB for these flows in this iteration and that the lines return once THE HUB has the required changes. Imports of the commented providers are removed.

- Broker routes: `OrganisationToHubProvision` and `ClientDLTTransaction` on `EventToMSMap` and on the `hub` list of `MSToEventsMap`.
- Event handlers: `OrganisationToHubProvisionEventHandler`, `ClientDLTTransactionEventHandler`.
- Sagas: `OrganisationToHubProvisionSaga`, `ClientDltProvisioningSaga`, `StoreDealAnchorRegistrySaga`. `LogDocumentSyncFinishedSaga` stays; it only logs.
- Command handlers: `RunOrganisationProvisioningCommandHandler`, `RunPortfolioProvisioningCommandHandler`, `RunRegistryProvisioningCommandHandler`, `RunDocumentProvisioningCommandHandler`, `StoreDealAnchorRegistryCommandHandler`. `export *` still exposes the command classes.

Measurabl organisations use the organisation-level HubKeys path, the same as any other organisation.

## Alternatives considered

- **Delete the round 1 code** — rejected. The flows return once THE HUB changes.
- **Keep the handlers registered and stop publishing** — rejected. A publish from a script or another service still reaches THE HUB and fails, and `StoreDealAnchorRegistrySaga` reacts to ordinary register-success events.
- **Let `ClientDLTTransaction` drop `userEmail` and sign as the organisation wallet** — rejected. That is a different contract under the same event name.

## Consequences

- **Positive**: No Measurabl-specific transaction path in IO Hub Service. Restoring is uncommenting the providers and the two routes, then re-adding imports.
- **Negative / trade-offs**: A new organisation gets no HubKeys from IO; keys are created on THE HUB and uploaded by an organisation admin. The organisation wallet must already hold native L1 token. Commented code can drift from the rest of the service.
- **Follow-ups / open threads**: Restore when THE HUB supports the round 1 calls. Chain step files, factories and their unit tests still compile because tests build handlers directly.

## Affected code

Repository `inveniam.io`. Not committed at the time of writing. Do not commit `.gitignore` with this feature. Its working-tree change adds local-environment entries only (`tmp/*`, `graylog/*`, `data/*`, `docker-compose.override.yml`, `dev-tools/inv-floci-az/`). `docker-compose.override.yml` and `apps/metachain-service/root` are not part of this feature either.

| Path | What changed |
| ---- | ------------ |
| `shared-modules/Events/EventsConstants.ts` | Two routes commented out on `EventToMSMap` and on the `hub` consumer list |
| `apps/hub-service/src/organisation-provisioning/domain/events/index.ts` | Both event handlers commented out |
| `apps/hub-service/src/organisation-provisioning/application/sagas/index.ts` | Three sagas commented out |
| `apps/hub-service/src/organisation-provisioning/domain/commands/index.ts` | Five command handlers commented out |

## Related

- [Decision register](INV-44374%20-%20Measurabl%20provision%20round%202/decisions/INDEX.md)
- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)
- [Wiki](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)

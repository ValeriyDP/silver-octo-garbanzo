---
name: Open Questions
date: 2026-12-10T11:57:21.406Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - wiki
---

# Open Questions

**Summary**: Parking lot for things we do not know yet. Promote a question to an ADR in `decisions/` when a design choice is required.

**Sources**: [Deal Ledger Automation](Deal%20Ledger%20Automation.md); [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md).

**Last updated**: 2026-12-18

---

| #   | Question                                                                                                  | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Status          |
| --- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| 1 | Skip provider `nvnm` (NVNM L2) together with `nvnm-next` in the shared bootstrap job? | No change needed. NVNM L2 (`nvnm`) is legacy and read-only and takes no new requests. NVNM L1 (`nvnm-next`) is the only NVNM ledger that gets registries and files. See [ADR-0002](../decisions/ADR-0002%20Register%20NVNM%20L1%20On%20Deal%20Creation.md). | answered |
| 2   | How does an uploaded file reach NVNM without the Sync click?                                              | Nothing creates an NVNM taxonomy on upload. The only automatic taxonomy is Metachain (`TaxonomySaga.autoSyncTaxonomyPayloads`). The V2 workflow ends at upload. The Sync call (`POST /dataroom/taxonomy/create-request/{fileId}`) has no V2 API gateway route, so a V2 API client cannot start it either.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | open            |
| 3   | Does a deal created through the V2 API emit `DealCreatedEvent` and start the NVNM L1 registry?            | Yes, from the code. `POST /v2/deals` → `POST /iam/resources/create-deal` → `DealResourceCreatedEvent` (`apps/iam-service/src/core/resources/domain/models/resource.model.ts`) → `DealsSaga.dealResourceAdded` → `CreateFromHierarchyDealCommand` → `DealCreatedEvent` (`apps/deals-service/src/core/deals/domain/models/deal.model.ts`) → `subscribeForDealCreatedNvnmRegistry`. The web UI creates deals through the same IAM route. A duplicate title emits a creation-failed event instead. Confirm on the first run: `DealCreatedNvnmRegistryCommand` in the deals-service logs.                                                                                                                                                                                                           | answered (code) |
| 4 | Who applies `enable_nvnm_next: true` on live, and when? | Owner: DevOps. Without it IO Hub Service rejects every `NVNM_NEXT` write. Prepared in [Deal Ledger Automation](Deal%20Ledger%20Automation.md), not applied. | open (DevOps) |
| 5 | Do V2 uploads land in the bucket under `groups/<dealId>/`? | Not confirmed in the recorded run. Needs investigation. | open (to investigate) |
| 6   | Duplicate creates return `500 OptimisticConcurrencyControlError` after the first `409`. Ticket it?        | The workflow reads before it creates to avoid it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | open            |
| 7   | Should "Deals connected" on the organisation ledgers page count connected deals whatever the deal status? | The count (`countConnectedDealsByProviderForOrganisation`, `apps/deals-service/src/core/integration-settings/infrastructure/repositories/deal-integration-settings.repository.ts`) needs both `config.isTokenDeployed = 'true'` and `deal.status = Active`. A deal created on onboarding stays Coming Soon, yet gets an `nvnm-next` registry (`config.symbol`, `deals.deal_symbol`) and its files are anchored, so the NVNM L1 row shows `0`. A deal with a registry is connected to the ledger regardless of its status. Options: drop the status filter and keep `isTokenDeployed` (fits every ledger), or count `config.symbol` (fits registry-only ledgers `nvnm-next`, `nvnm`, `accumulate`, `provenance`; on token ledgers a symbol precedes the token deploy). Applies to every ledger. | open            |

When a row becomes a decision, add the ADR and link it here. Leave the question in place with status `decided` and a link, so the wiki still explains *what we asked*.

## Related pages

- [Wiki Index](INV-44374%20-%20Measurabl%20provision%20round%202/wiki/index.md)
- [Measurabl Organisation HubKeys Sync](Measurabl%20Organisation%20HubKeys%20Sync.md)
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [V2 API Deal Setup Workflow](V2%20API%20Deal%20Setup%20Workflow.md)
- [ADR-0002 Register NVNM L1 On Deal Creation](ADR-0002%20Register%20NVNM%20L1%20On%20Deal%20Creation.md)
- [Decision register](INV-44374%20-%20Measurabl%20provision%20round%202/decisions/INDEX.md)

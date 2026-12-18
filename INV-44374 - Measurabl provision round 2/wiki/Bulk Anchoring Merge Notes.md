---
name: Bulk Anchoring Merge Notes
date: 2026-12-18T00:00:00.000Z
tags:
  - inv-44374-measurabl-provision-round-2
  - inv-44374
  - inv-43987
  - bulk-anchoring
  - merge
  - wiki
---

# Bulk Anchoring Merge Notes

**Summary**: Merging the bulk anchoring branch with this feature gives three text conflicts in IO Hub Service `organisation-provisioning` provider lists. The resolution must keep `PublishHubDocumentSyncingRequestedInternalHandler` registered, or every NVNM L1 file sync request stops in IO Hub Service without an error.

**Sources**: `git merge-tree` of the feature branch against the remote bulk anchoring branch (18 December 2026); `git show` of the bulk anchoring files listed below. No checkout.

**Last updated**: 2026-12-18

---

## Scope of the bulk anchoring branch

96 files, all under `apps/hub-service` and `shared-modules/NestAwsCqrs`. It does not touch deals-service, data-room-service, websockets-service, `shared-modules/Events/EventsConstants.ts` or event payloads. The NVNM L1 auto file sync code in deals-service and data-room-service does not overlap with it.

## Text conflicts

All three are provider lists in `apps/hub-service/src/organisation-provisioning/`. This feature comments out the round 1 provisioning and ClientDLT providers ([ADR-0001](../decisions/ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)). The bulk anchoring branch adds providers to the same lists.

| File | This feature | Bulk anchoring branch |
| ---- | ------------ | --------------------- |
| `application/sagas/index.ts` | Comments out `OrganisationToHubProvisionSaga`, `ClientDltProvisioningSaga`, `StoreDealAnchorRegistrySaga` | Adds `DocumentProvisioningRequestedSaga` |
| `domain/commands/index.ts` | Comments out `Run*ProvisioningCommandHandler` and `StoreDealAnchorRegistryCommandHandler` | Adds `StartParkedDocumentProvisioningCommandHandler` |
| `domain/events/index.ts` | Comments out `OrganisationToHubProvisionEventHandler`, `ClientDLTTransactionEventHandler` | Adds seven internal event handlers |

## NVNM L1 file sync depends on one added handler

On SNS/SQS (`BROKER_TYPE` `snssqs`, the default), `TransactionsSagas.syncDocument` (`apps/hub-service/src/transactions/domain/sagas/transactions.sagas.ts`) ignores the public `HubDocumentSyncingRequestedEvent` and reacts only to the internal copy:

```ts
syncDocument = (events$: Observable<any>): Observable<ICommand> =>
  events$.pipe(
    ofType(HubDocumentSyncingRequestedInternal, HubDocumentSyncingRequestedEvent),
    filter((event) =>
      event instanceof HubDocumentSyncingRequestedInternal || !usesAnchoringInternalFifo()
    ),
    map(({ payload }) => new SyncDocumentCommand(payload))
  );

// apps/hub-service/src/organisation-provisioning/application/anchoring-internal-fifo.ts
export function usesAnchoringInternalFifo(brokerType = process.env.BROKER_TYPE): boolean {
  return (brokerType || 'snssqs') === 'snssqs';
}
```

`PublishHubDocumentSyncingRequestedInternalHandler` creates that copy: it handles `HubDocumentSyncingRequestedEvent` and publishes `HubDocumentSyncingRequestedInternal` with `messageGroupId` per organisation and `messageDeduplicationId` = `taxonomyId`. It is registered in `domain/events/index.ts`, one of the conflicting files. Without it, upload sync and the registry catch-up (`SyncDealFilesToHubLedgerCommand`) both stop before `SyncDocumentCommand`.

## Resolution

| Added by the bulk anchoring branch | Resolution | Reason |
| ---------------------------------- | ---------- | ------ |
| `PublishHubDocumentSyncingRequestedInternalHandler`, `HubDocumentSyncingRequestedInternalEventHandler` | Keep registered | NVNM L1 file sync goes through them |
| `ClientDLTTransactionInternalEventHandler`, `PublishClientDltTransactionInternalHandler` | Comment out | Internal ClientDLT copies; ClientDLT stays off ([ADR-0001](../decisions/ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)) |
| `DocumentProvisioningRequestedSaga`, `DocumentProvisioningRequestedInternalEventHandler`, `StartParkedDocumentProvisioningCommandHandler` | Comment out | Continue the round 1 document provisioning chain; `RunDocumentProvisioningCommandHandler` is off |
| `PublishHubSymbolRegisteringSucceededInternalHandler`, `HubSymbolRegisteringSucceededInternalEventHandler` | Comment out | The only acting consumer is `StoreDealAnchorRegistrySaga`, which is off. For NVNM L1 registries the publisher stops with "Deal anchor is missing" on every registration |

Comment out with the same `NOTE` block style as the existing entries, so the providers can be restored together once THE HUB lets IO call it again.

## What stays compatible

- data-room-service receives the public `HubSymbolRegisteringSucceededEvent` through `EventToMSMap`. The bulk anchoring branch does not change that routing, so the registry catch-up keeps working.
- The per-organisation FIFO group serialises document writes from one organisation wallet, which matches the catch-up sending one file at a time.
- Deduplication by `taxonomyId` drops a second request for the same taxonomy, for example when an upload and a registry creation request the same file at once.

## Checks after the merge

- hub-service test: `syncDocument` maps `HubDocumentSyncingRequestedInternal` to `SyncDocumentCommand` (exists on the bulk anchoring branch).
- `PublishHubDocumentSyncingRequestedInternalHandler` is in the `domain/events/index.ts` provider list.
- Live: upload to a deal with an NVNM L1 registry reaches `HubDocumentSyncingSucceededEvent`.
- Live: pause registry creation, create a deal, upload, resume; the file reaches `HubDocumentSyncingSucceededEvent`.

## Related pages

- [NVNM Auto File Sync Plan](NVNM%20Auto%20File%20Sync%20Plan.md)
- [NVNM Pause Period Catch-up Plan](NVNM%20Pause%20Period%20Catch-up%20Plan.md)
- [Deal Ledger Automation](Deal%20Ledger%20Automation.md)
- [ADR-0001 Disable Round 1 Hub Provisioning Events](../decisions/ADR-0001%20Disable%20Round%201%20Hub%20Provisioning%20Events.md)
- [SQS FIFO Approach](../../INV-43987%20-%20Bulk%20Anchoring/wiki/SQS%20FIFO%20Approach.md) (Bulk Anchoring: internal FIFO copies, wallet groups, deduplication)
- [Bulk Anchoring Wiki Index](../../INV-43987%20-%20Bulk%20Anchoring/wiki/index.md)

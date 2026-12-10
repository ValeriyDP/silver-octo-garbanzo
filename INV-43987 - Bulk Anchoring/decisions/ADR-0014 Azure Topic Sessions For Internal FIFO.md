---
name: ADR-0014 Azure Topic Sessions For Internal FIFO
date: 2026-12-03T12:08:00.000Z
tags:
  - bulk-anchoring
  - inv-43987
  - adr
  - architecture
  - azure
  - service-bus
---

# ADR-0014 Azure Topic Sessions For Internal FIFO

> [!info] Active SQS FIFO direction
> Azure counterpart of [ADR-0011](ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md). Implementation list: [Azure Service Bus FIFO](../wiki/Azure%20Service%20Bus%20FIFO.md).

- **Status**: Accepted
- **Date**: 2026-12-03
- **Area**: hub-service, NestAwsCqrs
- **Deciders**: Bulk Anchoring investigation. Topic-vs-queue chosen 2026-12-03.
- **Related**: [Azure Service Bus FIFO](../wiki/Azure%20Service%20Bus%20FIFO.md), [SQS FIFO Approach](../wiki/SQS%20FIFO%20Approach.md), [ADR-0011 FIFO Per-Wallet Chain Without Hold](ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md)

## Context

[ADR-0011](ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md) serialises a signing wallet by copying public starts to hub-internal events and sending them to the **hub command FIFO queue** with `MessageGroupId` = wallet. That `SendMessage` exists only for SNS/SQS. Azure IO Hub Service consumes a Service Bus **topic** with two session-enabled subscriptions (event and command). There is no command-queue URL.

`InternalEventProducer` currently throws on `SERVICEBUS`. Without an Azure sender, ClientDLT, register-resume, and regular-start never reach the sagas that listen only to Internal twins.

Two Azure shapes were on the table: a new hub-only queue (mirrors AWS direct send), or the existing topic with `sessionId` as the group.

## Decision

**Rollout.** Release 1: Internal FIFO on SNS/SQS only; Azure and RabbitMQ stay on public-event sagas (copy handlers do not send). Release 2: Azure joins Internal FIFO. RabbitMQ never gets an Internal producer.

Release 2: publish Internal events onto the **existing Service Bus topic**.

- `sessionId` = the same wallet group AWS uses (`anchoring:identity:{portfolioId}` / `anchoring:org:{organisationId}`).
- `messageId` = the AWS `MessageDeduplicationId` (informational unless the entity has duplicate detection; do not depend on it for the first slice).
- `applicationProperties.destinations` from `EventToMSMap` with **hub only**, so the SQL filter `destinations LIKE '%hub%'` already applied at startup keeps other microservices off the copy (source: `NestAwsService.applyServiceBusSubscriptionFilterPolicy`).
- Body is the raw `IBrokerMessage`. Azure `fromTransportToBrokerMessage` does not unwrap an SNS envelope (source: `ServiceBusConsumer.ts`).
- A dedicated `InternalServiceBusProducer` throws on send failure. `ServiceBusProducer.publish` swallows errors and must not be the Internal path.
- Sagas stay on the command subscription (`executeCommandHandlers`). The event subscription will also receive the hub-only copy and only run dummy `@EventsHandler` loggers.

Internal event **class names** must be added to `EventToMSMap` as `['hub']`. The classes themselves stay in IO Hub Service.

Local emulator: floci-az Service Bus with `mocked: false`. Connection string with `UseDevelopmentEmulator=true`. No public Azure credentials.

## Alternatives considered

- **Dedicated hub Service Bus queue + consumer** — closer to AWS `SendMessage`. Needs a new Azure entity, helm/Terraform, and a second consumer path. Rejected to keep infrastructure unchanged.
- **Set `messageGroupId` on the public event and skip the Internal copy** — data room (and other publishers) set the public group. Hub cannot regroup `HubDocumentSyncingRequestedEvent` (hub + metachain) or `HubSymbolRegisteringSucceededEvent` (deals and others) without reordering those consumers. Same reason ADR-0011 uses Internal twins.
- **RabbitMQ Internal send** — no per-wallet group and no stable queue. Never built. Public sagas stay.
- **Azure Internal in the same release as SNS/SQS** — rejected. First ship must not throw on Azure copy handlers. Public-event fallback is the release-1 bridge.

## Consequences

- **Positive**: Azure FIFO uses the same Internal events, group ids, and sagas as AWS. No new Azure entities. Existing session receivers already serialise by `sessionId`.
- **Negative / trade-offs**: Both hub subscriptions receive the copy; event path is log-only noise. Topic duplicate detection may be off, so `messageId` is not AWS FIFO dedup. `ServiceBusProducer` still swallows public publish errors. floci-az has no init hooks; local topology is a compose one-shot against the Atom API.
- **Follow-ups / open threads**: Release 1 helper is `snssqs` only (sagas + copy + parked-doc in-process). Release 2 flips the helper to include `servicebus` and adds `InternalServiceBusProducer`. RabbitMQ stays on the public path. Temporary all-MS local switch is release 2; `inv-cron` cannot follow (SNS-only plugin).

## Affected code

| Path | What changes |
| ---- | ------------ |
| `shared-modules/NestAwsCqrs/src/broker/azure/InternalServiceBusProducer.ts` | New. Native body, sessionId, messageId, destinations, throw on failure |
| `shared-modules/NestAwsCqrs/src/broker/InternalEventProducer.ts` | `SERVICEBUS` constructs the Azure sender instead of throwing |
| `shared-modules/NestAwsCqrs/src/broker/azure/ServiceBusProducer.ts`, `ServiceBusConsumer.ts`, `NestAwsService.ts` | Connection-string client for floci-az |
| `apps/hub-service/src/organisation-provisioning/application/hub-internal-events.ts` | Azure target: topic, namespace, connection string |
| `apps/hub-service/src/organisation-provisioning/domain/events/publish-internal-event.base.handler.ts` | `context.messageGroupId` on the Internal event |
| `shared-modules/Events/EventsConstants.ts` | Four Internal names → `['hub']` |
| `docker-compose.override.yml`, `dev-tools/inv-floci-az/01-inveniam-servicebus.py` | floci-az + Atom init; temporary `BROKER_TYPE=servicebus` on NestAwsCqrs services |

## Related

- [Decision register](INV-43987%20-%20Bulk%20Anchoring/decisions/INDEX.md)
- [Azure Service Bus FIFO](../wiki/Azure%20Service%20Bus%20FIFO.md)
- [SQS FIFO Approach](../wiki/SQS%20FIFO%20Approach.md)
- [ADR-0011 FIFO Per-Wallet Chain Without Hold](ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md)

---
name: Azure Service Bus FIFO
date: 2026-12-03T12:08:00.000Z
tags:
  - bulk-anchoring
  - inv-43987
  - wiki
  - architecture
  - azure
  - service-bus
---

# Azure Service Bus FIFO

> [!info] Active
> Implementation plan. Not in the code yet. Extends the AWS hop in [SQS FIFO Approach](SQS%20FIFO%20Approach.md). Choice of topic vs dedicated queue: [ADR-0014 Azure Topic Sessions For Internal FIFO](../decisions/ADR-0014%20Azure%20Topic%20Sessions%20For%20Internal%20FIFO.md).

**Summary**: Azure IO Hub Service uses Service Bus, not SQS. `InternalEventProducer.create(SERVICEBUS)` throws today, so ClientDLT, register-resume, and regular-start copies never reach the sagas. Plan: send the same Internal events onto the existing session-enabled topic (`sessionId` = wallet group, `destinations` = hub only). Floci-az can emulate Service Bus with sessions if AMQP is on. Local override gets `inv-floci-az` plus an Atom-API init script (floci-az has no `ready.d` hooks) and temporarily points every NestAwsCqrs microservice at Service Bus.

**Sources**: `shared-modules/NestAwsCqrs/src/broker/InternalEventProducer.ts`, `shared-modules/NestAwsCqrs/src/broker/aws/InternalSQSProducer.ts`, `shared-modules/NestAwsCqrs/src/broker/azure/ServiceBusProducer.ts`, `shared-modules/NestAwsCqrs/src/broker/azure/ServiceBusConsumer.ts`, `shared-modules/NestAwsCqrs/src/NestAwsCqrs.ts`, `shared-modules/NestAwsCqrs/src/NestAwsService.ts`, `shared-modules/Events/EventsConstants.ts`, `apps/hub-service/src/organisation-provisioning/application/hub-internal-events.ts`, `apps/hub-service/src/organisation-provisioning/domain/events/publish-internal-event.base.handler.ts`, `docker-compose.override.yml`, [floci-az Service Bus](https://floci.io/floci-az/services/service-bus/), [SQS FIFO Approach](SQS%20FIFO%20Approach.md), [ADR-0011 FIFO Per-Wallet Chain Without Hold](../decisions/ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md).

**Last updated**: 2026-12-03

---

## Gap

On AWS, IO Hub Service copies public starts onto the hub command FIFO queue through `HubInternalEvents` → `InternalSQSProducer` (`MessageGroupId` = signing wallet). Sagas listen only to the Internal twins. Azure is `BROKER_TYPE.SERVICEBUS`. `InternalEventProducer.create` throws *Azure Service Bus has no direct internal send* (source: `InternalEventProducer.ts`). The copy handlers fail on first send. Hub still boots (`resolve()` is lazy). Timestamp columns and public-event persist (`DealCreatedEvent`, `OrganisationToHubProvision`) are unaffected.

Azure already has session receivers: `ServiceBusConsumer.acceptNextSession` on the event and command subscriptions, `sessionId` from `context.messageGroupId` or `aggregateId` (source: `ServiceBusConsumer.ts`, `ServiceBusProducer.ts`). There is no SQS queue URL to `SendMessage` into.

## Chosen shape

Reuse the **existing topic**. No new Azure queues. [ADR-0014](../decisions/ADR-0014%20Azure%20Topic%20Sessions%20For%20Internal%20FIFO.md).

```
sessionId              = messageGroupId   (anchoring:identity:{portfolioId} | anchoring:org:{organisationId})
messageId              = messageDeduplicationId
applicationProperties.destinations = EventToMSMap[eventName]  (hub only)
body                   = JSON(IBrokerMessage)   // not the SNS { Message: ... } envelope
```

Sagas run only on the **command** subscription (`executeCommandHandlers`, source: `NestAwsCqrs.ts`). The event subscription also matches `destinations LIKE '%hub%'` and only hits the dummy `@EventsHandler` loggers. Extra log noise, not a double chain.

Do not reuse `ServiceBusProducer.publish` for Internal send: it swallows errors. Parked-document send must throw so `InternalQueueSendError` can redeliver.

## Build list

1. **`InternalServiceBusProducer`** (`shared-modules/NestAwsCqrs/src/broker/azure/`). Same `toBrokerMessage` as `InternalSQSProducer` (sets `meta.createdAt`). Native body. Throw on send failure. Keep one sender.

2. **`InternalEventProducer.create(SERVICEBUS)`** builds that producer. Extend `InternalEventTarget` with `topicName`, `namespace`, optional `connectionString`. RabbitMQ still throws.

3. **`HubInternalEvents.resolve`**: on SERVICEBUS pass topic, namespace, connection string. AWS path stays `queueUrl` + `endpoint`.

4. **`PublishInternalEventBaseHandler`**: also set `internal.context.messageGroupId`.

5. **`EventToMSMap`** hub-only keys (classes stay in hub-service):
   - `ClientDLTTransactionInternal`
   - `HubDocumentSyncingRequestedInternal`
   - `HubSymbolRegisteringSucceededInternal`
   - `DocumentProvisioningRequestedInternal`
   Without these, Azure SQL filter `destinations LIKE '%hub%'` drops the copy.

6. **Emulator-capable clients**: if `AZ_SERVICE_BUS_CONNECTION_STRING` is set (config or `process.env`) use `fromConnectionString`; else `DefaultAzureCredential` + `{namespace}.servicebus.windows.net`. Used by producer, consumer, admin client, Internal send. Do not log the value.

7. **Tests**: factory SERVICEBUS vs RabbitMQ; sessionId / messageId / destinations / native body / rethrow; HubInternalEvents Azure target; `context.messageGroupId`; EventToMSMap.

## Local: floci-az

[floci-az Service Bus](https://floci.io/floci-az/services/service-bus/) implements sessions (`RequiresSession`, `acceptNextSession`, FIFO within a session). Default `mocked: true` is management-only — **no AMQP**. Real broker: `FLOCI_AZ_SERVICES_SERVICE_BUS_MOCKED=false`, `START_ON_BOOT=true`, publish 4577 / 5673 / 5674, mount Docker socket.

**floci-az has no `ready.d` init hooks** (`GET /_floci/init` always has empty script lists). AWS `01-inveniam-queues.py` cannot run inside the Azure image.

Tracked script: `inveniam.io/dev-tools/inv-floci-az/01-inveniam-servicebus.py`. Compose one-shot `inv-floci-az-init` waits for `GET /ready` then creates entities over the Atom HTTP API (`/{account}-servicebus/` on 4577). Same `CONSUMERS` map as the AWS queues hook (`hub` → `hub`, `data-room` → `dataroom`, …). Per prefix: topic `inveniam-events` with sessions; subscriptions `{prefix}-event-handlers` and `{prefix}-command-handlers` with `RequiresSession`; SQL rule `destinations LIKE '%{msName}%'`. Idempotent PUT. Microservices `depends_on` that job with `service_completed_successfully`.

`docker-compose.override.yml` is gitignored (same as `inv-floci`). Add service `inv-floci-az` there. Connection string for apps: `Endpoint=sb://inv-floci-az:5673;…;UseDevelopmentEmulator=true`. Loopback-only published ports.

## Temporary all-MS switch

While testing Azure, every NestAwsCqrs service that today merges `x-floci-broker` (`BROKER_TYPE: snssqs`) switches to `x-floci-az-broker` (`BROKER_TYPE: servicebus`) plus that MS’s subscription names. Keep the AWS YAML anchors in the file so revert is a merge-key swap.

**`inv-cron` stays on SNS.** Its send plugin takes `AWS_ENDPOINT`. It cannot publish to Service Bus. Leave it on `inv-floci`.

Postgres stays `inv-db`. Do not point DefaultAzureCredential or `az` at public Azure.

## Out of scope

- RabbitMQ Internal send.
- New Azure queues, Terraform, or helm entity changes (topic already session-enabled in prod).
- Holding the start message until the webhook (same as AWS: chain runs inside the handler; session lock renews via `azure.sessionLockTime`).
- Making public `ServiceBusProducer.publish` start throwing.

## Related pages

- [Wiki Index](index.md)
- [SQS FIFO Approach](SQS%20FIFO%20Approach.md)
- [Holding The Start Message](Holding%20The%20Start%20Message.md)
- [ADR-0011 FIFO Per-Wallet Chain Without Hold](../decisions/ADR-0011%20FIFO%20Per-Wallet%20Chain%20Without%20Hold.md)
- [ADR-0014 Azure Topic Sessions For Internal FIFO](../decisions/ADR-0014%20Azure%20Topic%20Sessions%20For%20Internal%20FIFO.md)
- [Open Questions](Open%20Questions.md)

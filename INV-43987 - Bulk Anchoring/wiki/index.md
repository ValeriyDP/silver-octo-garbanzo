---
name: Wiki Index
date: 2026-12-03T12:08:00.000Z
tags:
  - bulk-anchoring
  - inv-43987
  - on-hold
  - wiki
  - index
---

# Wiki Index

> [!warning] On hold
> This investigation is on hold. Nothing here is a candidate for implementation. Use it as reference only.

Knowledge base for **Bulk Anchoring (INV-43987)**. How-tos, diagrams, current state, open questions.

Decisions live in [decisions/INDEX](../decisions/INDEX.md). Cross-link; do not copy ADRs here.

## Pages

- [SQS FIFO Approach](SQS%20FIFO%20Approach.md) — **Active.** IO Hub Service republishes file starts to the existing hub SQS FIFO queue, grouped by signing wallet. The start hop, register-success resume, and regular-start hop are implemented on AWS.
- [Azure Service Bus FIFO](Azure%20Service%20Bus%20FIFO.md) — **Active.** Iterative rollout: SNS/SQS Internal first (Azure/RabbitMQ stay on public events), then Azure topic sessions, never RabbitMQ Internal. [ADR-0014](../decisions/ADR-0014%20Azure%20Topic%20Sessions%20For%20Internal%20FIFO.md).
- [Holding The Start Message](Holding%20The%20Start%20Message.md) — **Active.** Ways to hold a start message until the finish: throw with the global error handler, wait inside the handler, dedicated queue with its own consumer. Why a second consumer on the shared queue fails. Direct `SendMessage` instead of SNS.
- [Code Review Plan](Code%20Review%20Plan.md) — **Active.** Review scope is NVNM document anchoring. Four settled deletions, the SQS patch and `@EventsHandler` registration stay, and an open direction for one in-process module that decides outage or final for a failed THE HUB call.
- [Legacy Tokenization](Legacy%20Tokenization.md) — Reference. The token lifecycle (deploy, supply, distribution, relation) and every non-NVNM ledger. Frozen and out of the review. What the NVNM codec encodes, and who still sends the legacy events.

Every page below is on hold and kept as reference.

- [File Start Today](File%20Start%20Today.md) — Hub starts each file on arrival. Who sends which event. How hub writes to THE HUB. The 150 s organisation lock.
- [Anchoring Bucket](Anchoring%20Bucket.md) — Proposed standalone module: one in-flight file per THE HUB signing wallet, `client_dlt` source wired, `regular` source stubbed, terminal rows kept.
- [Anchoring Bucket Diagrams](Anchoring%20Bucket%20Diagrams.md) — PlantUML for module and sources, end-to-end `client_dlt` sequence, intake, finish-and-claim, per-wallet queues, status.
- [Anchoring Bucket Board](Anchoring%20Bucket%20Board.excalidraw.md) — Excalidraw board of the same flow. JSON: [Anchoring Bucket Board.excalidraw](Anchoring%20Bucket%20Board.excalidraw).
- [Bucket Pattern And Alternatives](Bucket%20Pattern%20And%20Alternatives.md) — Pattern name (per-key admission gate in front of the process, keyed semaphore, Sequential Convoy; not fan-in). Why job queues and brokers do not replace it. AWS Step Functions and Azure Durable Functions as native options. Gaps against mature tools.
- [Anchoring Bucket Module](Anchoring%20Bucket%20Module.excalidraw.md) — Excalidraw drawing of the module and sources: data room → source adapters (intake, start, finish) → core → `anchoring_bucket`. JSON: [Anchoring Bucket Module.excalidraw](Anchoring%20Bucket%20Module.excalidraw).
- [Open Questions](INV-43987%20-%20Bulk%20Anchoring/wiki/Open%20Questions.md) — Three decided (including the register-success resume), one direction agreed (503 queue-full requeues to the tail), seven open (manual sync wallet, taxonomy reuse, registry-failure payload, recovery after a pod reset, graceful shutdown of the current file, register again when the local registry was never stored, stale nonce on a document write). #9 is a schema follow-up.

## Related

- [Project README](../README.md)
- [CLAUDE](../CLAUDE.md)
- [Decision register](../decisions/INDEX.md)
- [Bulk Anchoring Merge Notes](../../INV-44374%20-%20Measurabl%20provision%20round%202/wiki/Bulk%20Anchoring%20Merge%20Notes.md) — Measurabl provision round 2: merging this branch, keep `PublishHubDocumentSyncingRequestedInternalHandler`

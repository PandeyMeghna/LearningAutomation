# Azure Event Grid, Event Hubs and Event-Driven Architecture

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Event-Driven Architecture Basics](#1-event-driven-architecture-basics)
- [2. Azure Event Grid: Reactive Event Routing](#2-azure-event-grid-reactive-event-routing)
- [3. Event Grid Delivery, Retries, Dead-Lettering and Security](#3-event-grid-delivery-retries-dead-lettering-and-security)
- [4. Azure Event Hubs: Event Streaming](#4-azure-event-hubs-event-streaming)
- [5. Consuming Event Hubs: Consumer Groups, Checkpoints and Scaling](#5-consuming-event-hubs-consumer-groups-checkpoints-and-scaling)
- [6. Service Bus vs Event Grid vs Event Hubs](#6-service-bus-vs-event-grid-vs-event-hubs)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Azure has three messaging services that look similar but solve different problems. [Service Bus](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md) handles **business messages** that must not be lost. This note covers the other two:

- **Azure Event Grid** - a fully managed **event router**: "something happened" notifications (a blob was created, a Key Vault secret is about to expire, a case was approved) pushed to interested handlers within seconds, at massive scale and low cost.
- **Azure Event Hubs** - a **big-data streaming platform**: ingest millions of events per second (telemetry, clickstreams, logs, audit streams) into a partitioned, replayable log, Kafka-compatible.

You will also learn the principles of **event-driven architecture (EDA)** - event types, schemas, idempotency, eventual consistency - and how the three services combine in a real system.

> **Remember:** **Service Bus = messages (commands/business events, high-value, transactional). Event Grid = discrete event notifications (reactive, push, fan-out). Event Hubs = event streams (high volume, ordered per partition, replay).** Many systems use all three.

**Before you read this:** [13 - Service Bus](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md), [07 - Functions](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md).

---

## 1. Event-Driven Architecture Basics

### 🧭 In a Nutshell

In **event-driven architecture**, components communicate by **producing** and **reacting to events** - facts about something that already happened (`CaseSubmitted`, `BlobCreated`). The producer doesn't know or care who consumes the event.

| Term | Meaning |
|---|---|
| **Event** | Immutable fact in the past tense with a timestamp |
| **Event notification** | Small event with an ID/link; consumers fetch details if needed ("thin event") |
| **Event-carried state transfer** | Event contains the data consumers need ("fat event") |
| **Event sourcing** | Store state as a sequence of events (different concept: persistence pattern) |
| **Discrete event** | Something happened, each is meaningful on its own (Event Grid) |
| **Event stream / series** | Continuous flow, value in the aggregate/time series (Event Hubs) |

### 🎯 Why Do We Need It?

- **Loose coupling:** add a new consumer (e.g. fraud detection) without changing the producer.
- **Scalability:** consumers scale independently.
- **Responsiveness:** react in near real time instead of polling.

Trade-offs: **eventual consistency**, harder debugging (no single call stack), need for idempotency, schema evolution and observability (correlation IDs).

### 🌍 Real-Life Analogy

A **newspaper**: the publisher prints the news (event) without knowing who reads it. Subscribers decide what to do with it. A **stock ticker tape** is a stream: individual ticks matter less than the continuous flow you can rewind and analyze.

### 🔑 Key Takeaways

- Events are facts; producers don't know consumers. Gains: decoupling and scale. Costs: eventual consistency, idempotency and observability work.

---

## 2. Azure Event Grid: Reactive Event Routing

### 🧭 In a Nutshell

**Event Grid** receives events from **sources** and **pushes** them to **handlers** based on **subscriptions** with filters.

| Concept | Meaning | Example |
|---|---|---|
| **Event source** | Where the event happens | Storage account, Key Vault, Resource groups, your app |
| **System topic** | Built-in topic for an Azure service's events | `stcpsingestprodweu` blob events |
| **Custom topic** | Your own topic for application events | `egt-cps-case-events` |
| **Namespace** (newer model) | Event Grid namespaces with namespace topics, **pull delivery**, and MQTT broker support | IoT devices, pull-based consumers |
| **Event subscription** | Which events (filters) go to which handler | `BlobCreated` with subject begins with `/blobServices/default/containers/incoming/` → Function |
| **Event handler** | Destination | Azure Functions, Webhook, Service Bus queue/topic, Storage Queue, Event Hubs, Logic Apps |
| **Schema** | Event format | **CloudEvents 1.0** (recommended, CNCF standard) or Event Grid schema |

### 🎯 Why Do We Need It?

Without Event Grid, you'd **poll** ("any new blobs?") - wasteful and slow - or build custom notification infrastructure. Event Grid offers push delivery in seconds, per-event pricing, and native integration with dozens of Azure services.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    ST[(Storage: BlobCreated)] --> SYS[System topic]
    KV[Key Vault: SecretNearExpiry] --> SYS2[System topic]
    APP[Case API] -->|publish CloudEvents| CT[Custom topic: case-events]
    SYS -->|"filter: subject begins with /containers/incoming/"| F1[Function: scan]
    SYS2 --> F2[Function: rotate secret]
    CT -->|"filter: type = Cps.Case.Approved"| WH[Webhook: partner system]
    CT -->|all| SBQ[[Service Bus queue: durable buffer]]
```

A CloudEvents event:

```json
{
  "specversion": "1.0",
  "type": "Microsoft.Storage.BlobCreated",
  "source": "/subscriptions/.../storageAccounts/stcpsingestprodweu",
  "id": "9aeb0fdf-c01e-0131-0922-9eb54906e209",
  "time": "2026-12-24T09:41:00.9584103Z",
  "subject": "/blobServices/default/containers/incoming/blobs/CASE-1001/passport.pdf",
  "data": {
    "api": "PutBlob",
    "contentType": "application/pdf",
    "contentLength": 482113,
    "url": "https://stcpsingestprodweu.blob.core.windows.net/incoming/CASE-1001/passport.pdf"
  }
}
```

**Filtering:** by event type, subject prefix/suffix, and **advanced filters** on data fields (`data.contentLength` greater than 0, `data.contentType` in [...]).

### 💻 Practical Implementation

**Publishing custom events from .NET:**

```csharp
// dotnet add package Azure.Messaging.EventGrid
using Azure.Identity;
using Azure.Messaging;
using Azure.Messaging.EventGrid;

var publisher = new EventGridPublisherClient(
    new Uri("https://egt-cps-case-events.westeurope-1.eventgrid.azure.net/api/events"),
    new DefaultAzureCredential());   // identity needs "EventGrid Data Sender"

var cloudEvent = new CloudEvent(
    source: "/cps/case-api",
    type: "Cps.Case.Approved",
    jsonSerializableData: new { caseId = "CASE-1001", approvedBy = "3f2c-oid", approvedAt = DateTimeOffset.UtcNow })
{
    Subject = "cases/CASE-1001",
    Id = $"case-approved-CASE-1001"   // stable ID helps consumers deduplicate
};
await publisher.SendEventAsync(cloudEvent);
```

**Handling events in a Function:**

```csharp
[Function(nameof(OnCaseApproved))]
public async Task OnCaseApproved([EventGridTrigger] CloudEvent evt, CancellationToken ct)
{
    var data = evt.Data!.ToObjectFromJson<CaseApprovedData>()!;
    logger.LogInformation("{Type} for {CaseId} (event {Id})", evt.Type, data.CaseId, evt.Id);
    // idempotent: use evt.Id to detect duplicates
}
public record CaseApprovedData(string CaseId, string ApprovedBy, DateTimeOffset ApprovedAt);
// Output: Cps.Case.Approved for CASE-1001 (event case-approved-CASE-1001)
```

**Subscribing with the CLI:**

```bash
az eventgrid system-topic create -g rg-cps-prod-weu -n egst-cps-ingest --location westeurope \
  --topic-type Microsoft.Storage.StorageAccounts --source <ingest-storage-id>

az eventgrid system-topic event-subscription create -g rg-cps-prod-weu --system-topic-name egst-cps-ingest \
  -n to-scan-function --endpoint-type azurefunction --endpoint <function-resource-id>/functions/OnBlobCreated \
  --included-event-types Microsoft.Storage.BlobCreated \
  --subject-begins-with /blobServices/default/containers/incoming/ \
  --event-delivery-schema cloudeventschemav1_0 \
  --max-delivery-attempts 30 --event-ttl 1440 \
  --deadletter-endpoint <storage-id>/blobServices/default/containers/eventgrid-deadletter
```

### 🔑 Key Takeaways

- Event Grid pushes discrete events from Azure services or your app to handlers via filtered subscriptions. Use CloudEvents and system topics.

---

## 3. Event Grid Delivery, Retries, Dead-Lettering and Security

### 🧭 In a Nutshell

- **At-least-once delivery**, **no ordering guarantee**.
- **Retries:** if the handler doesn't return success, Event Grid retries with exponential backoff for up to **24 hours / 30 attempts** by default (configurable lower).
- **Dead-lettering:** after retries are exhausted (or TTL expires), events are written to a **Blob Storage container** - only if you configure it; otherwise they're dropped.
- **Webhook validation:** webhooks must prove ownership (respond to a validation handshake - CloudEvents uses an HTTP OPTIONS abuse-protection handshake).
- **Security:** publish with Entra ID (`EventGrid Data Sender`) or access keys; deliver with **managed identity** to Service Bus/Event Hubs/Storage; Entra-protected webhooks; private endpoints for topics (inbound).

### 🌍 Real-Life Analogy

Event Grid is a **courier who rings your doorbell**: if you're not home, they try again later, many times, for a day; if you never answer, they leave the parcel at the depot (dead-letter) - but only if you told them where the depot is.

### ⚙️ How It Actually Works

**Pattern - Event Grid → Service Bus:** for important events, deliver to a **Service Bus queue** instead of directly to a Function. Service Bus gives you DLQ, sessions, controlled consumption (pull) and back-pressure, while Event Grid gives native Azure event sources and fan-out.

### 🏭 Real Production Example

**Failure:** during a Function App outage (bad deployment for 2 hours), Event Grid retried `BlobCreated` events. Most were delivered after recovery, but a few hundred exceeded the configured `--max-delivery-attempts 10` and - because no dead-letter destination was configured in that environment - were **dropped**. Those documents sat in `incoming` unscanned. Fixes: dead-letter container configured everywhere, default 30 attempts/24 hours, a reconciliation job that lists blobs older than 1 hour in `incoming` and re-triggers processing, and alerting on `DeadLetteredCount` and `DeliveryFailedCount` metrics.

### 🔑 Key Takeaways

- At-least-once, unordered, retries up to 24h; **configure dead-lettering**; route critical events into Service Bus; reconcile.

---

## 4. Azure Event Hubs: Event Streaming

### 🧭 In a Nutshell

**Event Hubs** is a partitioned, append-only **event log** designed for very high throughput. Producers append events; consumers **read** at their own position (offset) and can **replay** within the retention period. It supports the **Apache Kafka protocol**, so Kafka clients work without code changes.

| Concept | Meaning |
|---|---|
| **Namespace** | Container + endpoint (`evhns-cps-prod.servicebus.windows.net`), capacity units |
| **Event hub** | A stream (like a Kafka topic) |
| **Partition** | Ordered sequence of events; unit of parallelism. Fixed count chosen at creation (changeable only in Premium/Dedicated) |
| **Partition key** | Value hashed to choose a partition → ordering per key |
| **Consumer group** | Independent view of the stream (each group has its own positions) |
| **Offset / sequence number** | Position of an event in a partition |
| **Checkpoint** | Consumer-recorded position, so it can resume after restart |
| **Retention** | How long events are kept (1 day Standard up to 7 days; up to 90 days Premium/Dedicated) |
| **Capture** | Automatically write the stream to Blob/Data Lake in Avro/Parquet |
| **Schema Registry** | Central schema management (Avro/JSON) for producers/consumers |

**Tiers:** Basic, Standard (**throughput units** - 1 TU ≈ 1 MB/s or 1,000 events/s ingress), Premium (**processing units**, isolated), Dedicated (single-tenant clusters).

### 🎯 Why Do We Need It?

Queues delete messages once processed and aren't built for millions of events per second or multiple independent readers replaying history. Streams are for telemetry, logs, IoT, clickstreams, audit trails, change data capture and real-time analytics.

### 🌍 Real-Life Analogy

Event Hubs is a **multi-lane recording tape**: events are recorded continuously on several lanes (partitions); different listeners (consumer groups) can play the tape from wherever they are, at their own speed, and rewind (replay) - the tape is erased only after the retention period.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    P1[Producers: API, Functions, devices] -->|partition key = caseId| EH
    subgraph EH["Event hub: case-audit (4 partitions)"]
      PA[P0: e1 e5 e9 ...]
      PB[P1: e2 e6 ...]
      PC[P2: e3 e7 ...]
      PD[P3: e4 e8 ...]
    end
    EH --> CG1["Consumer group: audit-writer<br/>(checkpoints in Blob)"]
    EH --> CG2["Consumer group: stream-analytics<br/>(real-time dashboards)"]
    EH --> CAP[Capture → Data Lake (Parquet)]
```

### 💻 Practical Implementation

```csharp
// dotnet add package Azure.Messaging.EventHubs
using Azure.Messaging.EventHubs;
using Azure.Messaging.EventHubs.Producer;

await using var producer = new EventHubProducerClient(
    "evhns-cps-prod.servicebus.windows.net", "case-audit", new DefaultAzureCredential()); // "Azure Event Hubs Data Sender"

// Batch for throughput; partition key keeps one case's events ordered
using EventDataBatch batch = await producer.CreateBatchAsync(new CreateBatchOptions { PartitionKey = "CASE-1001" });
batch.TryAdd(new EventData(BinaryData.FromObjectAsJson(new { caseId = "CASE-1001", action = "Viewed", by = "3f2c-oid" })));
batch.TryAdd(new EventData(BinaryData.FromObjectAsJson(new { caseId = "CASE-1001", action = "DocumentDownloaded", by = "3f2c-oid" })));
await producer.SendAsync(batch);
Console.WriteLine($"Sent {batch.Count} events");   // Output: Sent 2 events
```

For very high volumes, `EventHubBufferedProducerClient` batches automatically in the background.

### 🔑 Key Takeaways

- Event Hubs = partitioned, replayable, high-throughput log (Kafka-compatible). Partition key → ordering per key; consumer groups → independent readers.

---

## 5. Consuming Event Hubs: Consumer Groups, Checkpoints and Scaling

### 🧭 In a Nutshell

- Use **`EventProcessorClient`** (or the Functions Event Hubs trigger), which **balances partitions** across instances (via ownership records in Blob Storage) and **checkpoints** progress.
- **Max useful parallelism per consumer group = number of partitions** (each partition is read by one processor instance at a time).
- Delivery is **at-least-once**: after a crash, events since the last checkpoint are reprocessed → idempotency again.

### ⚙️ How It Actually Works

```csharp
// dotnet add package Azure.Messaging.EventHubs.Processor
using Azure.Messaging.EventHubs;
using Azure.Messaging.EventHubs.Consumer;
using Azure.Storage.Blobs;

var checkpoints = new BlobContainerClient(new Uri("https://stcpscheckpointsprod.blob.core.windows.net/eh-checkpoints"), credential);
var processor = new EventProcessorClient(checkpoints, "audit-writer",
    "evhns-cps-prod.servicebus.windows.net", "case-audit", credential);

int sinceCheckpoint = 0;
processor.ProcessEventAsync += async args =>
{
    if (!args.HasEvent) return;
    var audit = args.Data.EventBody.ToObjectFromJson<AuditEvent>();
    await auditStore.UpsertAsync(audit!, idempotencyKey: $"{args.Partition.PartitionId}-{args.Data.SequenceNumber}");

    if (++sinceCheckpoint >= 100)                 // checkpoint every N events (checkpointing each event is slow/expensive)
    {
        await args.UpdateCheckpointAsync();
        sinceCheckpoint = 0;
    }
};
processor.ProcessErrorAsync += args => { logger.LogError(args.Exception, "Partition {P}", args.PartitionId); return Task.CompletedTask; };

await processor.StartProcessingAsync();
```

### 🏭 Real Production Example

CPS publishes **audit events** (who viewed/downloaded which case document - a GDPR requirement) to Event Hubs `case-audit` (Standard, 4 TUs autoinflate to 10, 8 partitions, 7-day retention, Capture to Data Lake in Parquet for 7-year retention and analytics).

- Consumer group `audit-writer` → Function writes to Cosmos DB audit timeline (per-case queries).
- Consumer group `security-analytics` → Microsoft Sentinel/Fabric for anomaly detection (e.g. one user downloading 500 cases in an hour).

**Failure - poison event blocks a partition:** a malformed event caused the Function (Event Hubs trigger) to throw repeatedly. Unlike Service Bus, there's **no DLQ**; with a retry policy the partition kept retrying, and **consumer lag** grew on that partition. Fix: catch per-event exceptions, write failed events to a "dead-letter" blob container/queue, and continue; alert on consumer lag (Event Hubs metric/Azure Monitor or custom lag telemetry).

**Failure - hot partition:** a bulk-import job used a single partition key (`"bulk"`) for 2 million events → one partition overloaded while others were idle. Fix: partition key = `caseId` (high cardinality).

### 🔑 Key Takeaways

- `EventProcessorClient`/Functions trigger for balanced, checkpointed consumption. Parallelism ≤ partitions. No DLQ - handle poison events yourself. Choose high-cardinality partition keys.

---

## 6. Service Bus vs Event Grid vs Event Hubs

### 🧭 In a Nutshell

| | **Service Bus** | **Event Grid** | **Event Hubs** |
|---|---|---|---|
| Purpose | Enterprise messaging (commands, business events) | Event routing / reactive notifications | Event streaming / telemetry ingestion |
| Model | Queue/topic, consumers **pull** (AMQP) | **Push** to handlers (also pull in namespaces) | Partitioned log, consumers **pull** and track offsets |
| Message value | High - each one matters | Notification of a state change | Individual events less important than the stream |
| Ordering | Sessions (FIFO per key) | ❌ | Per partition |
| Delivery | At-least-once (peek-lock) or at-most-once | At-least-once, retries up to 24 h | At-least-once from checkpoint |
| Replay | ❌ (consumed = gone) | ❌ | ✅ within retention |
| DLQ | ✅ built-in | ✅ to Blob (if configured) | ❌ (DIY) |
| Transactions / duplicate detection | ✅ | ❌ | ❌ (idempotent producer for Kafka) |
| Throughput | Thousands/sec per MU | Millions of events/sec routed | Millions/sec ingress |
| Typical CPS use | `CaseSubmitted` processing, workflow commands | BlobCreated → scan; SecretNearExpiry → rotate; publish `CaseApproved` to partners | Audit trail, telemetry, analytics feed |

### 🌍 Real-Life Analogy

- **Service Bus** = registered mail with tracking and signatures.
- **Event Grid** = push notifications on your phone.
- **Event Hubs** = a CCTV recording system - continuous recording you can replay.

### 🔑 Key Takeaways

- Choose by **intent**: must-process business messages (Service Bus), react to something that happened (Event Grid), high-volume stream for analytics/replay (Event Hubs).

---

## Where It's Used in Real Projects

**CPS: all three together**

```mermaid
flowchart TB
    U[Citizen uploads document] --> ST[(Ingest storage)]
    ST -->|BlobCreated| EG[Event Grid system topic]
    EG -->|deliver to| SBQ[[Service Bus: document-uploaded]]
    SBQ --> F1[Function: attach document to case]
    API[Case API] -->|outbox| SB[[Service Bus: case-submitted]] --> F2[Processor]
    F2 -->|Cps.Case.Approved CloudEvent| EGT[Event Grid custom topic]
    EGT --> PARTNER[Partner webhook]
    EGT --> LA[Logic App: email]
    API -->|audit events| EH[Event Hubs: case-audit]
    F1 -->|audit events| EH
    EH --> AUD[Audit writer → Cosmos DB]
    EH --> CAP[Capture → Data Lake 7 years]
```

**End-to-end observability:** each event carries a correlation (W3C `traceparent` for Service Bus/Event Hubs via SDK, a `correlationid` extension attribute on CloudEvents), so Application Insights can follow a case from upload to approval ([note 18](18-Azure-Monitoring-Application-Insights-Azure-Monitor-Log-Analytics-and-KQL.md)).

**Schema versioning:** event types include a version (`Cps.Case.Approved.v1`) or a `dataschema` attribute; consumers ignore unknown fields (tolerant reader) and new versions are additive.

---

## Which One Should I Use?

| Scenario | Service |
|---|---|
| React when a blob is uploaded | Event Grid (system topic) |
| Rotate secrets when near expiry | Event Grid (Key Vault events) |
| Notify partners/webhooks when a case is approved | Event Grid custom topic |
| Process orders/cases reliably with retries and DLQ | Service Bus |
| Ordered workflow per entity | Service Bus sessions |
| Millions of telemetry/audit events, replay, analytics | Event Hubs |
| Existing Kafka applications | Event Hubs (Kafka endpoint) |
| IoT devices via MQTT | Event Grid namespaces (MQTT broker) or IoT Hub |
| Durable buffer for important Event Grid events | Event Grid → Service Bus queue |

---

## Common Mistakes

**Event Grid**
- No dead-letter destination → events silently dropped after retries.
- Assuming ordering; non-idempotent handlers.
- Handlers that take too long to respond (Event Grid expects a quick acknowledgement; offload work to a queue).

**Event Hubs**
- Too few partitions (limits parallelism; hard to change on Standard) or low-cardinality partition keys (hot partitions).
- Checkpointing every event (slow, costly) or never (huge replays after restart).
- No poison-event handling → stuck partitions.
- Reusing the same consumer group for different applications (they steal partitions from each other).

**Choosing**
- Using Event Hubs as a job queue (no per-message ack/DLQ) or Service Bus for high-volume telemetry (cost/throughput).

---

## Try It Yourself

**Exercise 1 (easy):** Choose a service: (a) 20,000 sensor readings/second for dashboards, (b) trigger thumbnail creation when an image is uploaded, (c) payment commands that must never be lost and need DLQ, (d) a new team wants to re-read the last 3 days of audit events.

**Exercise 2 (medium):** Design how a `BlobCreated` event leads to reliable document processing even if the processing Function is down for 6 hours.

**Exercise 3 (medium):** An Event Hubs consumer group has 4 partitions and you run 8 processor instances. What happens? How would you increase throughput?

### Answers

**1.** (a) Event Hubs. (b) Event Grid (Storage system topic) → Function. (c) Service Bus. (d) Event Hubs - new consumer group reading from the earliest retained offset (retention ≥ 3 days).

**2.** Event Grid system topic subscription delivering to a **Service Bus queue** (managed identity), not directly to the Function. Messages wait in the queue during the outage (TTL long enough); the Function processes them when back, with DLQ for failures. Configure Event Grid dead-lettering to Blob as a second safety net and a reconciliation job for unprocessed blobs.

**3.** Only 4 instances get partitions; the other 4 sit idle (standby, useful for failover). To increase throughput: more partitions (Premium/Dedicated can increase; Standard requires a new event hub), faster per-event processing (batching, async I/O), fewer checkpoints, and scaling downstream stores.

---

## Interview Questions

### Q1. ⭐ Compare Service Bus, Event Grid and Event Hubs.

> **Answer:** Service Bus is an enterprise message broker for high-value commands and business events with peek-lock, DLQ, sessions, transactions and duplicate detection. Event Grid is a push-based event router for discrete notifications from Azure services or apps with filtering, retries and dead-lettering to Blob. Event Hubs is a partitioned, replayable event log for high-throughput streaming and analytics, Kafka-compatible, ordered per partition.

---

### Q2. ⭐ What delivery guarantees does Event Grid provide?

> **Answer:** At-least-once delivery without ordering. It retries with exponential backoff up to 24 hours or 30 attempts by default, then dead-letters to a Blob container if configured (otherwise drops). Handlers must be idempotent and respond quickly.

---

### Q3. ⭐ What are partitions and consumer groups in Event Hubs?

> **Answer:** Partitions are ordered, append-only sequences that provide parallelism; events with the same partition key go to the same partition and stay ordered. Consumer groups are independent views of the stream with their own offsets/checkpoints, letting different applications read the same events at their own pace. Within a group, each partition is read by one consumer at a time.

---

### Q4. What is checkpointing?

> **Answer:** The consumer storing the last processed offset/sequence number per partition (e.g. in Blob Storage via EventProcessorClient) so it resumes from there after restart or rebalancing. Events after the last checkpoint are reprocessed, so processing must be idempotent; checkpoint frequency trades performance vs replay volume.

---

### Q5. Why route Event Grid events into Service Bus?

> **Answer:** To get durable buffering, pull-based controlled consumption, back-pressure, DLQ, sessions and longer retention for important events, while still using Event Grid's native integration with Azure event sources and fan-out.

---

### Q6. What are the challenges of event-driven architecture?

> **Answer:** Eventual consistency, duplicate and out-of-order events (idempotency, versioning), schema evolution, harder debugging and tracing across async hops (correlation IDs, distributed tracing), error handling without a caller (DLQs, reconciliation), and understanding who consumes which events (event catalog/governance).

---

Prev: [Service Bus: Queues, Topics, DLQ and Sessions](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md) · Up: [Azure](README.md) · Next: [Azure SQL Database](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md)

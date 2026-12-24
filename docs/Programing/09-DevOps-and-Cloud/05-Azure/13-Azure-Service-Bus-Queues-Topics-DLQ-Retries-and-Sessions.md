# Azure Service Bus: Queues, Topics, DLQ, Retries and Sessions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Why Messaging: Decoupling, Load Leveling and Reliability](#1-why-messaging-decoupling-load-leveling-and-reliability)
- [2. Namespaces, Queues, Topics and Subscriptions](#2-namespaces-queues-topics-and-subscriptions)
- [3. Sending and Receiving: Peek-Lock, Settlement and Locks](#3-sending-and-receiving-peek-lock-settlement-and-locks)
- [4. Retries, Dead-Letter Queues and Poison Messages](#4-retries-dead-letter-queues-and-poison-messages)
- [5. Sessions, Ordering, Duplicate Detection and Scheduling](#5-sessions-ordering-duplicate-detection-and-scheduling)
- [6. Reliable Publishing: Transactions and the Outbox Pattern](#6-reliable-publishing-transactions-and-the-outbox-pattern)
- [7. Tiers, Security, Networking and Monitoring](#7-tiers-security-networking-and-monitoring)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

**Azure Service Bus** is a fully managed **enterprise message broker**. Applications send **messages** to **queues** (one consumer group processes each message) or **topics** (many independent subscribers each get a copy), and receivers process them reliably, at their own pace, with built-in retries, **dead-lettering**, **ordering (sessions)**, **duplicate detection**, **scheduled delivery** and **transactions**.

In the CPS, Service Bus is the backbone between the synchronous API and asynchronous processing: the API accepts a case, saves it, publishes `CaseSubmitted`, and returns `202 Accepted` immediately; Functions and workers do the slow work. This note explains how Service Bus works internally, how to use it correctly from .NET with `Azure.Messaging.ServiceBus`, and how to handle the hard production problems: duplicates, poison messages, ordering and reliable publishing.

> **Remember:** Use **peek-lock** and settle messages explicitly (complete/abandon/dead-letter). Expect **at-least-once** delivery → **idempotent** consumers. Monitor the **DLQ**. Use **sessions** for ordered processing per entity, **topics** for pub/sub, and the **outbox pattern** to publish reliably after a database commit.

**Before you read this:** [07 - Functions (retries, idempotency)](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md), [12 - Storage Queue vs Service Bus](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md); messaging concepts in [07-Architecture](../../07-Architecture/README.md).

---

## 1. Why Messaging: Decoupling, Load Leveling and Reliability

### 🧭 In a Nutshell

Instead of service A calling service B directly over HTTP (and failing if B is down or slow), A puts a **message** into a broker, and B processes it when it can.

### 🎯 Why Do We Need It?

| Problem with direct calls | How messaging helps |
|---|---|
| B is down → A's request fails | Message waits in the queue until B recovers (**temporal decoupling**) |
| Burst of 50,000 submissions overloads B | Queue buffers; B processes at a steady rate (**queue-based load leveling**) |
| A must know every consumer | Topic: A publishes once, any number of subscribers react (**pub/sub**) |
| Long work inside an HTTP request times out | Return 202 quickly; process asynchronously |
| Scaling consumers | Add more receivers (**competing consumers**) |

### 🌍 Real-Life Analogy

A **restaurant order rail**: waiters (API) clip order tickets on the rail (queue) and return to customers immediately. Cooks (consumers) take tickets one at a time. If the kitchen is busy, tickets wait; more cooks can be added at peak. A ticket for the bar and the kitchen (topic) is copied to both stations.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    API[Case API] -->|send CaseSubmitted| Q[[Queue: case-submitted]]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    API -->|publish CaseStatusChanged| T[[Topic: case-events]]
    T --> S1[Sub: notifications]
    T --> S2[Sub: audit]
    T --> S3["Sub: reporting (filter: Status = 'Closed')"]
```

**Commands vs events:**
- **Command** = "do this" (one intended handler) → **queue**. Example: `ValidateCaseDocuments`.
- **Event** = "this happened" (zero or many interested parties) → **topic**. Example: `CaseSubmitted`, `CaseApproved`.

### 🔑 Key Takeaways

- Messaging decouples services in time and load. Queues for commands, topics for events.

---

## 2. Namespaces, Queues, Topics and Subscriptions

### 🧭 In a Nutshell

| Concept | Meaning |
|---|---|
| **Namespace** | The Service Bus resource and endpoint: `sb-cps-prod-weu.servicebus.windows.net`. Contains entities. Tier and capacity are set here |
| **Queue** | Point-to-point: each message is processed by **one** receiver (competing consumers) |
| **Topic** | Publish/subscribe entry point; senders send to the topic |
| **Subscription** | A named "virtual queue" under a topic; each subscription gets its own copy of each matching message |
| **Rules / filters** | Per subscription: SQL filter (`Status = 'Closed' AND Region = 'North'`), correlation filter (exact matches on properties, faster), or true filter; plus optional actions to modify properties |
| **Auto-forwarding** | Automatically forward messages from a queue/subscription to another queue/topic (chaining) |

A **message** contains: **body** (bytes - usually JSON), **system properties** (`MessageId`, `CorrelationId`, `SessionId`, `ContentType`, `Subject`, `TimeToLive`, `ScheduledEnqueueTime`, `DeliveryCount`, `EnqueuedTime`, `SequenceNumber`) and **application properties** (your custom key-values, used for filtering).

### ⚙️ How It Actually Works

- Topic subscriptions with filters evaluate application/system properties, **not the body** - put routing info in properties.
- Each entity has settings: **lock duration** (default 30 s, max 5 min), **max delivery count** (default 10), **default TTL**, **dead-lettering on expiration**, **requires session**, **duplicate detection window**, **max size**.

### 💻 Practical Implementation

```bash
az servicebus namespace create -g rg-cps-prod-weu -n sb-cps-prod-weu --sku Premium --capacity 1 \
  --zone-redundant true --disable-local-auth true
az servicebus queue create -g rg-cps-prod-weu --namespace-name sb-cps-prod-weu -n case-submitted \
  --lock-duration PT1M --max-delivery-count 10 --enable-dead-lettering-on-message-expiration true \
  --duplicate-detection-history-time-window PT10M --enable-duplicate-detection true
az servicebus topic create -g rg-cps-prod-weu --namespace-name sb-cps-prod-weu -n case-events
az servicebus topic subscription create -g rg-cps-prod-weu --namespace-name sb-cps-prod-weu \
  --topic-name case-events -n reporting
az servicebus topic subscription rule create -g rg-cps-prod-weu --namespace-name sb-cps-prod-weu \
  --topic-name case-events --subscription-name reporting -n closed-only --filter-sql-expression "Status = 'Closed'"
# (Remove the default $Default "1=1" rule so only filtered messages arrive)
az servicebus topic subscription rule delete -g rg-cps-prod-weu --namespace-name sb-cps-prod-weu \
  --topic-name case-events --subscription-name reporting -n '$Default'
```

### 🔑 Key Takeaways

- Namespace → queues/topics → subscriptions with filters. Route using **properties**, not body content.

---

## 3. Sending and Receiving: Peek-Lock, Settlement and Locks

### 🧭 In a Nutshell

Two receive modes:

- **ReceiveAndDelete:** message is removed when delivered. Fast, but if the consumer crashes, the message is **lost** (at-most-once).
- **PeekLock** (default ✅): message is **locked** for the consumer for the lock duration; the consumer then **settles** it:

| Settlement | Effect |
|---|---|
| `Complete` | Done → removed |
| `Abandon` | Release lock → redelivered (DeliveryCount++) |
| `DeadLetter` | Move to DLQ with reason/description |
| `Defer` | Set aside; retrieve later by sequence number |
| (lock expires) | Same as abandon - redelivered |

### 🌍 Real-Life Analogy

Peek-lock is like **borrowing a library book**: you take it (lock), and either return it finished (complete) or put it back on the shelf (abandon). If you don't return it by the due date (lock expiry), the library assumes you lost it and lends it to someone else.

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant R as Receiver
    participant Q as Queue
    R->>Q: Receive (PeekLock)
    Q-->>R: Message (locked for 60s, DeliveryCount=1)
    alt success
        R->>Q: Complete
    else transient failure
        R->>Q: Abandon → available again, DeliveryCount=2
    else invalid message
        R->>Q: DeadLetter(reason="ValidationFailed")
    else processing longer than lock
        Note over R,Q: Lock auto-renewed by processor (MaxAutoLockRenewalDuration)<br/>otherwise lock lost → duplicate processing
    end
```

### 💻 Practical Implementation

**Simple - send and receive:**

```csharp
// dotnet add package Azure.Messaging.ServiceBus
// dotnet add package Azure.Identity
using Azure.Identity;
using Azure.Messaging.ServiceBus;

await using var client = new ServiceBusClient("sb-cps-dev-weu.servicebus.windows.net", new DefaultAzureCredential());

ServiceBusSender sender = client.CreateSender("case-submitted");
var evt = new CaseSubmitted("CASE-1001", "alex@example.com", DateTimeOffset.UtcNow);
var message = new ServiceBusMessage(BinaryData.FromObjectAsJson(evt))
{
    MessageId = $"case-submitted-{evt.CaseId}",     // stable ID → enables duplicate detection
    ContentType = "application/json",
    Subject = nameof(CaseSubmitted),
    CorrelationId = Activity.Current?.TraceId.ToString()
};
message.ApplicationProperties["CaseType"] = "Permit";
await sender.SendMessageAsync(message);

ServiceBusReceiver receiver = client.CreateReceiver("case-submitted");
ServiceBusReceivedMessage received = await receiver.ReceiveMessageAsync(TimeSpan.FromSeconds(5));
var body = received.Body.ToObjectFromJson<CaseSubmitted>();
Console.WriteLine($"{body!.CaseId} delivery #{received.DeliveryCount}");   // Output: CASE-1001 delivery #1
await receiver.CompleteMessageAsync(received);

public record CaseSubmitted(string CaseId, string ApplicantEmail, DateTimeOffset SubmittedAt);
```

**Production - long-running processor (worker / Container Apps):**

```csharp
builder.Services.AddAzureClients(c =>
{
    c.UseCredential(new DefaultAzureCredential());
    c.AddServiceBusClientWithNamespace(builder.Configuration["ServiceBus:Namespace"]!);   // singleton
});
builder.Services.AddHostedService<CaseSubmittedWorker>();

public sealed class CaseSubmittedWorker(ServiceBusClient client, IServiceScopeFactory scopes, ILogger<CaseSubmittedWorker> logger)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await using ServiceBusProcessor processor = client.CreateProcessor("case-submitted", new ServiceBusProcessorOptions
        {
            MaxConcurrentCalls = 8,                                   // parallelism per instance
            PrefetchCount = 16,                                       // fewer round trips (keep ≤ what you can process within lock)
            AutoCompleteMessages = false,                             // settle explicitly
            MaxAutoLockRenewalDuration = TimeSpan.FromMinutes(10)     // renew lock for long processing
        });

        processor.ProcessMessageAsync += async args =>
        {
            using var scope = scopes.CreateScope();
            var handler = scope.ServiceProvider.GetRequiredService<ICaseSubmittedHandler>();
            try
            {
                var evt = args.Message.Body.ToObjectFromJson<CaseSubmitted>()
                          ?? throw new InvalidDataException("Empty body");
                await handler.HandleAsync(evt, args.Message.MessageId, args.CancellationToken);
                await args.CompleteMessageAsync(args.Message, args.CancellationToken);
            }
            catch (InvalidDataException ex)   // permanent: retrying won't help
            {
                await args.DeadLetterMessageAsync(args.Message, "InvalidPayload", ex.Message, args.CancellationToken);
            }
            // Transient exceptions propagate → processor abandons → redelivery up to MaxDeliveryCount
        };
        processor.ProcessErrorAsync += args =>
        {
            logger.LogError(args.Exception, "Service Bus error. Source: {Source}, Entity: {Entity}", args.ErrorSource, args.EntityPath);
            return Task.CompletedTask;
        };

        await processor.StartProcessingAsync(stoppingToken);
        try { await Task.Delay(Timeout.Infinite, stoppingToken); } catch (OperationCanceledException) { }
        await processor.StopProcessingAsync();
    }
}
```

Key classes: `ServiceBusClient` (one per app, thread-safe, owns the AMQP connection), `ServiceBusSender` (per entity, cache it), `ServiceBusProcessor` (push-style message pump with concurrency, lock renewal and error handling), `ServiceBusReceiver` (pull-style), `ServiceBusSessionProcessor` (sessions), `ServiceBusAdministrationClient` (manage entities).

### 🏭 Real Production Example

**Failure - lock lost:** document validation sometimes took 90 seconds; lock duration was 30 s and auto-renewal wasn't configured (`ReceiveMessageAsync` manual loop). Messages were redelivered while still being processed → duplicate audit entries and `MessageLockLostException` on complete. Fix: `ServiceBusProcessor` with `MaxAutoLockRenewalDuration`, lock duration 1 minute, idempotent handler.

### 🔑 Key Takeaways

- PeekLock + explicit settlement. Use `ServiceBusProcessor` for workers; singleton client; configure lock renewal for long work.

---

## 4. Retries, Dead-Letter Queues and Poison Messages

### 🧭 In a Nutshell

- **Retries happen at two levels:**
  1. **Client/SDK retries** for transient connection errors when sending/receiving (`ServiceBusRetryOptions`: exponential backoff, max retries).
  2. **Message redelivery**: each abandon/lock expiry increments `DeliveryCount`; at `MaxDeliveryCount` the message moves to the **DLQ**.
- **Dead-letter queue (DLQ):** a sub-queue of every queue/subscription (`case-submitted/$deadletterqueue`) holding messages that couldn't be processed: exceeded delivery count, expired TTL (if enabled), filter evaluation errors, or explicitly dead-lettered. Messages stay until you handle them (no automatic expiry).
- **Poison message:** a message that will **never** succeed (bad data, bug) - must not block the queue or loop forever.

### 🎯 Why Do We Need It?

Without a DLQ, a poison message would be retried forever (wasting resources) or silently dropped (data loss). The DLQ isolates failures for human or automated investigation.

### ⚙️ How It Actually Works

Retry strategy for consumers:

| Error type | Action |
|---|---|
| Transient (timeout, 429 from SQL/API, network) | Throw/abandon → redelivery (optionally delay via scheduled re-send for backoff) |
| Permanent (validation, deserialization, business rule) | Dead-letter immediately with a clear reason |
| Downstream outage (dependency down for minutes) | Circuit breaker; stop processor temporarily; avoid burning all delivery attempts |

> **Note:** abandoning a message makes it available **immediately** - there is no built-in delay between redeliveries. For backoff, complete the original and re-send a copy with `ScheduledEnqueueTime` (+ a retry counter property), or rely on Functions/processor-level retry policies.

### 💻 Practical Implementation

```csharp
// Client-level transient retry policy
var client = new ServiceBusClient(ns, credential, new ServiceBusClientOptions
{
    RetryOptions = new ServiceBusRetryOptions
    {
        Mode = ServiceBusRetryMode.Exponential, MaxRetries = 5,
        Delay = TimeSpan.FromSeconds(0.8), MaxDelay = TimeSpan.FromSeconds(30)
    }
});

// Inspect the DLQ
ServiceBusReceiver dlq = client.CreateReceiver("case-submitted",
    new ServiceBusReceiverOptions { SubQueue = SubQueue.DeadLetter, ReceiveMode = ServiceBusReceiveMode.PeekLock });

foreach (ServiceBusReceivedMessage m in await dlq.PeekMessagesAsync(maxMessages: 20))
    Console.WriteLine($"{m.MessageId}: {m.DeadLetterReason} - {m.DeadLetterErrorDescription} (deliveries: {m.DeliveryCount})");
// Output:
// case-submitted-CASE-1077: MaxDeliveryCountExceeded - Message could not be consumed after 10 delivery attempts. (deliveries: 10)
// case-submitted-CASE-1080: InvalidPayload - Empty body (deliveries: 1)

// Resubmit after fixing the bug (copy, send to main queue, complete the DLQ message)
ServiceBusSender sender = client.CreateSender("case-submitted");
ServiceBusReceivedMessage toFix = await dlq.ReceiveMessageAsync();
await sender.SendMessageAsync(new ServiceBusMessage(toFix));   // copy constructor keeps body + properties
await dlq.CompleteMessageAsync(toFix);
```

### 🏭 Real Production Example

- Alert rule: **`DeadletteredMessages` metric > 0** on any CPS entity (5-minute window) → on-call Teams channel.
- Runbook: inspect reasons (Portal **Service Bus Explorer** or a small admin tool) → classify (bug / bad data / downstream outage) → fix → resubmit → confirm idempotency made it safe.
- **Failure:** the address-validation partner was down for 40 minutes. Every message hit `MaxDeliveryCount` within a minute (immediate redelivery) and ~3,000 messages were dead-lettered. Improvements: circuit breaker around the partner call - when open, the worker **pauses** the processor (`StopProcessingAsync`) for a few minutes instead of burning delivery attempts; raised `MaxDeliveryCount` to 20; automated "resubmit all with reason MaxDeliveryCountExceeded" tool after recovery.

### 🔑 Key Takeaways

- Transient → retry; permanent → dead-letter with reason. Alert on DLQ, have a resubmit process, and avoid burning delivery attempts during outages.

---

## 5. Sessions, Ordering, Duplicate Detection and Scheduling

### 🧭 In a Nutshell

- **Sessions:** messages with the same `SessionId` are delivered **in order** (FIFO) to **one** receiver at a time, which holds a **session lock**. Different sessions are processed in parallel. Requires a session-enabled queue/subscription.
- **Duplicate detection:** Service Bus drops a message whose `MessageId` was already seen within the configured window (e.g. 10 minutes). Protects against duplicate **sends** (e.g. sender retried after a timeout).
- **Scheduled messages:** `ScheduledEnqueueTime` makes a message invisible until a future time (reminders, delayed retries). Can be cancelled by sequence number.
- **TTL:** messages expire after `TimeToLive`; optionally moved to DLQ.
- **Session state:** a small blob of state stored per session (workflow progress).

### 🎯 Why Do We Need It?

Without sessions, competing consumers process messages in parallel and out of order: `CaseUpdated(v2)` might be processed before `CaseCreated`. With sessions keyed by `CaseId`, events for one case are strictly ordered while different cases still scale out.

### 🌍 Real-Life Analogy

Sessions are like **assigning each customer to one bank teller**: all of Alice's requests are handled in order by the same teller, while other tellers serve other customers simultaneously.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    S[Sender] -->|"SessionId=CASE-1, seq 1,2,3"| Q[[Session-enabled queue]]
    S -->|"SessionId=CASE-2, seq 1,2"| Q
    Q -->|"CASE-1 locked to R1 (in order)"| R1[Receiver 1]
    Q -->|"CASE-2 locked to R2 (in order)"| R2[Receiver 2]
```

### 💻 Practical Implementation

```csharp
// Sending ordered events for a case
await sender.SendMessageAsync(new ServiceBusMessage(BinaryData.FromObjectAsJson(update))
{
    SessionId = update.CaseId,                       // ordering key
    MessageId = $"{update.CaseId}-{update.Version}"  // idempotent send
});

// Processing sessions
ServiceBusSessionProcessor sp = client.CreateSessionProcessor("case-updates", new ServiceBusSessionProcessorOptions
{
    MaxConcurrentSessions = 16,        // parallel sessions (cases)
    MaxConcurrentCallsPerSession = 1,  // strict order within a session
    AutoCompleteMessages = false,
    SessionIdleTimeout = TimeSpan.FromSeconds(10)
});
sp.ProcessMessageAsync += async args =>
{
    Console.WriteLine($"Case {args.SessionId}: {args.Message.MessageId}");
    await args.CompleteMessageAsync(args.Message);
};
sp.ProcessErrorAsync += _ => Task.CompletedTask;
await sp.StartProcessingAsync();
// Output (per session, always in send order):
// Case CASE-1: CASE-1-1
// Case CASE-1: CASE-1-2
// Case CASE-2: CASE-2-1

// Scheduled reminder in 3 days
long seq = await sender.ScheduleMessageAsync(
    new ServiceBusMessage(BinaryData.FromObjectAsJson(new { caseId = "CASE-1001", type = "MissingDocumentsReminder" })),
    DateTimeOffset.UtcNow.AddDays(3));
// await sender.CancelScheduledMessageAsync(seq);  // if the documents arrive earlier
```

Functions equivalent: `[ServiceBusTrigger("case-updates", Connection = "ServiceBus", IsSessionsEnabled = true)]`.

### 🏭 Real Production Example

`case-updates` queue is session-enabled with `SessionId = CaseId`; the read model in Cosmos DB is updated strictly in order per case.

**Failure - one bad message blocks a session:** a poison message in session `CASE-2001` was retried 10 times before dead-lettering; meanwhile later messages for that case waited (head-of-line blocking) - but other cases were unaffected. That's acceptable by design; the team reduced the time to DLQ by dead-lettering validation errors immediately.

**Duplicate detection limit:** it only covers the window (here 10 minutes) and only identical `MessageId`s; consumers still must be idempotent (a crash after processing causes redelivery of the *same* message, which duplicate detection doesn't prevent).

### 🔑 Key Takeaways

- Sessions = ordered processing per key with parallelism across keys. Duplicate detection handles duplicate sends within a window; consumers must still be idempotent.

---

## 6. Reliable Publishing: Transactions and the Outbox Pattern

### 🧭 In a Nutshell

**The dual-write problem:** the API saves a case to SQL **and** sends `CaseSubmitted` to Service Bus. These are two different systems - there's no distributed transaction. If SQL commits and the send fails (or the process crashes in between), the case exists but nobody processes it. If you send first and SQL fails, consumers process a case that doesn't exist.

**Transactional outbox pattern:** write the message into an **Outbox table in the same SQL transaction** as the business data; a separate **relay** reads unsent outbox rows and publishes them to Service Bus, marking them sent. Combined with idempotent consumers, this gives effectively-once outcomes.

**Service Bus transactions** group operations **within Service Bus** (e.g. complete an incoming message and send outgoing messages atomically - "receive-process-send") but cannot include SQL.

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant API as Case API
    participant DB as Azure SQL
    participant Relay as Outbox relay (BackgroundService / Function)
    participant SB as Service Bus
    API->>DB: BEGIN TRAN: INSERT Case + INSERT OutboxMessage; COMMIT
    API-->>API: 202 Accepted
    loop every few seconds
        Relay->>DB: SELECT TOP 100 unsent outbox rows (UPDLOCK, READPAST)
        Relay->>SB: Send (MessageId = outbox Id → duplicate detection)
        Relay->>DB: mark sent
    end
```

### 💻 Practical Implementation

```csharp
// In the API: one EF Core SaveChanges = one transaction
public async Task<IResult> SubmitCase(SubmitCaseRequest req, CasesDbContext db, ClaimsPrincipal user, CancellationToken ct)
{
    var entity = Case.Submit(req, submittedBy: user.GetObjectId()!);
    db.Cases.Add(entity);
    db.OutboxMessages.Add(OutboxMessage.From(
        new CaseSubmitted(entity.Id, req.ApplicantEmail, DateTimeOffset.UtcNow), type: nameof(CaseSubmitted)));
    await db.SaveChangesAsync(ct);                  // case + outbox row commit together
    return Results.Accepted($"/cases/{entity.Id}", new { entity.Id, status = "Submitted" });
}

// Relay
public sealed class OutboxRelay(IServiceScopeFactory scopes, ServiceBusClient sb) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        ServiceBusSender sender = sb.CreateSender("case-submitted");
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(2));
        while (await timer.WaitForNextTickAsync(ct))
        {
            using var scope = scopes.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<CasesDbContext>();
            var batch = await db.OutboxMessages.Where(o => o.SentAt == null).OrderBy(o => o.CreatedAt).Take(100).ToListAsync(ct);
            foreach (var o in batch)
            {
                await sender.SendMessageAsync(new ServiceBusMessage(o.Payload) { MessageId = o.Id.ToString(), Subject = o.Type }, ct);
                o.SentAt = DateTime.UtcNow;
            }
            await db.SaveChangesAsync(ct);
            // If we crash after sending but before saving, the message is re-sent → duplicate detection (same MessageId) + idempotent consumers
        }
    }
}
```

In production, use a library (e.g. MassTransit, NServiceBus, Wolverine outbox implementations) or a careful implementation with row locking for multiple instances.

### 🏭 Real Production Example

Before the outbox, ~0.1% of cases were "stuck in Submitted" after transient Service Bus errors during deployments. After introducing the outbox: zero lost events; a dashboard shows **outbox lag** (oldest unsent row age) with an alert at > 2 minutes.

### 🔑 Key Takeaways

- Don't dual-write. Use the **outbox** for DB + message consistency; Service Bus transactions for receive-process-send within Service Bus.

---

## 7. Tiers, Security, Networking and Monitoring

### 🧭 In a Nutshell

| | Basic | Standard | **Premium** |
|---|---|---|---|
| Queues | ✅ | ✅ | ✅ |
| Topics/subscriptions | ❌ | ✅ | ✅ |
| Sessions, transactions, duplicate detection | ❌ | ✅ | ✅ |
| Max message size | 256 KB | 256 KB | Up to 100 MB |
| Resources | Shared | Shared (variable latency) | **Dedicated messaging units**, predictable performance |
| Availability zones, private endpoints, geo-replication/DR | ❌ | ❌ | ✅ |
| Pricing | Per operation | Base + operations | Per messaging unit (hour) |

**Security:** Entra ID with roles **Azure Service Bus Data Sender / Receiver / Owner**, `disableLocalAuth: true` to turn off SAS keys; SAS policies only when a client can't use Entra. **Networking:** private endpoints (Premium), IP firewall. **DR:** Premium **Geo-Replication** (replicates metadata and data) or **Geo-Disaster Recovery** (metadata only, alias-based).

**Monitoring (metrics):** `ActiveMessages`, `DeadletteredMessages`, `ScheduledMessages`, `IncomingMessages`, `OutgoingMessages`, `ServerErrors`, `ThrottledRequests`, `NamespaceCpuUsage`/`NamespaceMemoryUsage` (Premium), and **message age** (oldest message - via custom telemetry). Distributed tracing: the SDK propagates `Diagnostic-Id`/`traceparent` so Application Insights links producer and consumer operations.

### 🏭 Real Production Example

`sb-cps-prod-weu`: Premium, 1 messaging unit (autoscale to 2 on CPU > 70%), zone-redundant, private endpoint, local auth disabled, geo-replication to North Europe.

Alerts:
- `ActiveMessages` on `case-submitted` > 5,000 for 15 min → consumers falling behind (scale or investigate).
- `DeadletteredMessages` > 0.
- `ThrottledRequests` > 0 / `NamespaceCpuUsage` > 80% → scale messaging units.

**Troubleshooting "messages not processed":** Are messages arriving (`IncomingMessages`)? Are consumers connected (`OutgoingMessages`, active connections)? Errors in `ProcessErrorAsync` logs (`UnauthorizedAccessException` = missing Data Receiver role; `ServiceBusException: ServiceCommunicationProblem` = network/DNS)? Is the subscription filter correct (messages going to a subscription with no matching rule are simply not copied)?

### 🔑 Key Takeaways

- Production: **Premium** (isolation, zones, private endpoints, large messages), Entra-only auth, alerts on backlog/DLQ/throttling, tracing end-to-end.

---

## Where It's Used in Real Projects

**CPS messaging topology**

```mermaid
flowchart LR
    API[Case API] -->|outbox relay| Q1[["Queue: case-submitted<br/>(dup detection)"]]
    Q1 --> F1[Function: CaseSubmittedProcessor]
    F1 -->|"publish CaseStatusChanged<br/>props: Status, CaseType"| T[[Topic: case-events]]
    T --> SN["Sub: notifications<br/>(all)"] --> F2[Notification Function]
    T --> SA["Sub: audit<br/>(all)"] --> F3[Audit writer → Cosmos DB]
    T --> SR["Sub: reporting<br/>(Status = 'Closed')"] --> F4[Reporting projection]
    API -->|"SessionId = CaseId"| Q2[["Queue: case-updates<br/>(sessions)"]] --> W[Read-model updater]
    Q1 -.DLQ.-> AL[Alert + resubmit tool]
```

**Claim-check pattern** for big payloads: put the large document in Blob Storage, send only the blob reference in the message (keeps messages small, works on Standard, reduces cost).

```csharp
var msg = new ServiceBusMessage(BinaryData.FromObjectAsJson(new { caseId, blobUri = blob.Uri }))
{ Subject = "DocumentReadyForOcr" };
```

---

## Which One Should I Use?

| Need | Service |
|---|---|
| Business commands/events with reliability, DLQ, ordering, transactions | **Service Bus** |
| Reactive notifications about state changes (blob created, resource changed), push to many handlers | **Event Grid** ([14](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md)) |
| High-throughput telemetry/event streams (millions/sec), replay | **Event Hubs** ([14](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md)) |
| Simple, cheap background jobs | Storage Queue |
| Ordered processing per entity | Service Bus sessions |
| Delayed processing / reminders | Service Bus scheduled messages |

---

## Common Mistakes

**Correctness**
- ReceiveAndDelete for business-critical messages (lost on crash).
- Non-idempotent consumers; assuming duplicate detection = exactly-once processing.
- Dual-writing to SQL and Service Bus without an outbox.

**Operations**
- No DLQ monitoring - failed cases disappear silently.
- Lock duration shorter than processing time without auto-renewal.
- Large `PrefetchCount` with slow processing → locks expire on prefetched messages.

**Design**
- Routing by message body instead of properties (filters can't see the body).
- Leaving the `$Default` (1=1) rule on filtered subscriptions.
- Sending huge payloads instead of claim-check.

**Performance/security**
- Creating a new `ServiceBusClient` per message (connection churn).
- Using SAS connection strings instead of managed identity.

---

## Try It Yourself

**Exercise 1 (easy):** Queue or topic? (a) `GenerateDecisionPdf` command, (b) `CaseApproved` event needed by notifications, audit and billing, (c) `RecalculateRiskScore` for a single case.

**Exercise 2 (medium):** Events for a case must be processed in order, but you need to process 1,000 cases in parallel. Configure the entity, sender and processor.

**Exercise 3 (medium):** A consumer calls a partner API that is sometimes down for 30 minutes. Messages end up in the DLQ. Propose a better design.

### Answers

**1.** (a) Queue. (b) Topic with three subscriptions. (c) Queue (command).

**2.** Session-enabled queue (`requiresSession: true`); sender sets `SessionId = CaseId` (and a stable `MessageId`); `ServiceBusSessionProcessor` with `MaxConcurrentSessions` sized for desired parallelism (e.g. 32 per instance × instances) and `MaxConcurrentCallsPerSession = 1`; idempotent handler.

**3.** Distinguish transient vs permanent errors; wrap the partner call with a circuit breaker; when the circuit opens, pause the processor (stop receiving) or re-schedule the message with exponential backoff (`ScheduleMessageAsync` with a retry-count property, then complete the original) instead of immediate redelivery; increase `MaxDeliveryCount`; alert on circuit state; after recovery, resubmit any dead-lettered messages; idempotency makes it safe.

---

## Interview Questions

### Q1. ⭐ Queue vs topic in Service Bus?

> **Answer:** A queue delivers each message to one consumer among competing receivers (point-to-point, commands). A topic delivers a copy of each message to every subscription whose filter matches (publish/subscribe, events); each subscription behaves like its own queue with its own DLQ.

---

### Q2. ⭐ Explain peek-lock and message settlement.

> **Answer:** In peek-lock mode a received message is locked for the lock duration and stays in the queue until settled: Complete removes it, Abandon releases it for redelivery (incrementing DeliveryCount), DeadLetter moves it to the DLQ, Defer sets it aside. If the lock expires it's redelivered. ReceiveAndDelete removes on receipt and can lose messages.

---

### Q3. ⭐ What is the dead-letter queue and what sends messages there?

> **Answer:** A sub-queue for messages that can't be delivered or processed: exceeding MaxDeliveryCount, TTL expiration (if dead-lettering on expiration is enabled), filter evaluation errors, or explicit dead-lettering by the consumer. Messages remain until processed; you must monitor, investigate, fix and resubmit.

---

### Q4. ⭐ How do you guarantee ordering in Service Bus?

> **Answer:** Use sessions: set SessionId on messages (e.g. the entity ID) on a session-enabled entity. A session is locked to one receiver and messages are delivered FIFO; different sessions are processed in parallel. Single-threaded processing per session preserves order.

---

### Q5. Does duplicate detection give exactly-once processing?

> **Answer:** No. It discards messages with a MessageId already seen within the detection window, protecting against duplicate sends. Redelivery of the same message after a consumer failure still happens, so consumers must be idempotent.

---

### Q6. ⭐ What is the outbox pattern and why is it needed?

> **Answer:** It solves the dual-write problem when updating a database and publishing a message: the message is stored in an outbox table in the same database transaction as the business change, and a relay publishes outbox rows to the broker and marks them sent. It guarantees no lost events; duplicates are handled with duplicate detection and idempotent consumers.

---

### Q7. Why choose Premium tier?

> **Answer:** Dedicated resources with predictable latency and throughput, availability zones, private endpoints/VNet integration, large messages (up to 100 MB), geo-replication/DR, and scaling by messaging units - typical requirements for production enterprise workloads.

---

Prev: [Storage: Blob, Queue, Table, Files](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md) · Up: [Azure](README.md) · Next: [Event Grid, Event Hubs and Event-Driven Architecture](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md)

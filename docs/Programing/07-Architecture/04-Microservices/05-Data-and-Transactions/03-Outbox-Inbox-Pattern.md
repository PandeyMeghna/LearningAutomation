# Outbox / Inbox Pattern

Up: [Data & Transactions](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First: Dual Writes](#1-the-problem-first-dual-writes)
- [2. A Simple Analogy](#2-a-simple-analogy)
- [3. The Outbox Pattern](#3-the-outbox-pattern)
  - [Idea](#idea)
  - [The Outbox table](#the-outbox-table)
  - [Step 1: save data + message together](#step-1-save-data--message-together)
  - [Step 2: the relay publishes](#step-2-the-relay-publishes)
  - [Step-by-step trace](#step-by-step-trace)
  - [Note: the Outbox gives "at least once", not "exactly once"](#note-the-outbox-gives-at-least-once-not-exactly-once)
  - [Two ways to build the relay](#two-ways-to-build-the-relay)
- [4. The Inbox Pattern](#4-the-inbox-pattern)
  - [Idea](#idea-1)
  - [The Inbox table](#the-inbox-table)
  - [Handler code](#handler-code)
  - [Step-by-step trace](#step-by-step-trace-1)
- [5. Putting It Together](#5-putting-it-together)
- [6. Where It's Used in Real Projects](#6-where-its-used-in-real-projects)
- [7. Practical Tips](#7-practical-tips)
- [8. Interview Questions](#8-interview-questions)
  - [Q1. What is the dual-write problem?](#q1-what-is-the-dual-write-problem)
  - [Q2. How does the Outbox pattern solve it?](#q2-how-does-the-outbox-pattern-solve-it)
  - [Q3. Does the Outbox pattern guarantee exactly-once delivery?](#q3-does-the-outbox-pattern-guarantee-exactly-once-delivery)
  - [Q4. What is the Inbox pattern?](#q4-what-is-the-inbox-pattern)
  - [Q5. Polling vs CDC for the Outbox relay?](#q5-polling-vs-cdc-for-the-outbox-relay)
  - [Q6. Why not just publish to Kafka first, then save to the DB?](#q6-why-not-just-publish-to-kafka-first-then-save-to-the-db)
  - [Q7. Could you use a distributed transaction (2PC) between the DB and the broker instead?](#q7-could-you-use-a-distributed-transaction-2pc-between-the-db-and-the-broker-instead)
  - [Q8. What happens if the broker is down for an hour?](#q8-what-happens-if-the-broker-is-down-for-an-hour)

## What Is This About?

In microservices, a service very often has to do **two things together**:

1. **Save something in its own database** (e.g., insert an order).
2. **Tell other services about it** by publishing a message (e.g., `OrderCreated` to Kafka or RabbitMQ).

These are two different systems: a database and a message broker. You cannot put both in one transaction. So one can succeed while the other fails, and your system quietly becomes inconsistent. This is called the **dual-write problem**.

- The **Outbox pattern** fixes the **sending** side: "never lose a message, and never send a message for data that wasn't saved".
- The **Inbox pattern** fixes the **receiving** side: "if the same message arrives twice, process it only once".

Together they give you reliable messaging, which every [Saga](02-Saga-Choreography-vs-Orchestration.md) depends on.

---

## 1. The Problem First: Dual Writes

```csharp
public async Task PlaceOrder(Order order)
{
    _db.Orders.Add(order);
    await _db.SaveChangesAsync();                         // write #1: database

    await _bus.Publish(new OrderCreated(order.Id));       // write #2: broker
}
```

What can go wrong?

| Scenario | Result |
|---|---|
| DB save works, then the app **crashes** before publishing | Order exists, but Payment never hears about it. The order is stuck "Pending" forever. |
| DB save works, broker is **down** | Same: message lost. |
| You publish **first**, then the DB save fails | Payment charges the customer for an order that doesn't exist. |
| Publish times out but actually succeeded, so you retry | Message sent **twice**. |

Wrapping both in a `try/catch` doesn't help: a crash or power cut can happen between any two lines.

---

## 2. A Simple Analogy

**Outbox = the "outgoing letters" tray in an office.**
You don't run to the post office every time you write a letter. You put the letter in the outbox tray **together with** filing the copy in your records. A clerk empties the tray every few minutes and posts the letters. If the clerk is sick today, the letters are still in the tray tomorrow. Nothing is lost.

**Inbox = the receptionist's visitor register.**
When a parcel arrives, the receptionist checks the register: "Have we already received parcel #A123?" If yes, they ignore the duplicate. If no, they write it down and pass it on.

---

## 3. The Outbox Pattern

### Idea

Instead of publishing directly, write the message into an **Outbox table in the same database**, in the **same local transaction** as the business data. A separate background process (the *relay* or *publisher*) reads the Outbox table and publishes the messages to the broker.

```mermaid
flowchart LR
    subgraph Order Service
        A[API: PlaceOrder] -->|one DB transaction| DB[(Orders DB<br/>Orders table<br/>Outbox table)]
        R[Outbox Relay<br/>background worker] -->|reads unsent rows| DB
    end
    R -->|publish| K[(Kafka / RabbitMQ /<br/>Service Bus)]
    K --> P[Payment Service]
```

Because the order row and the outbox row are saved in **one** transaction, they are either both saved or both not saved. The dual-write problem is gone.

### The Outbox table

```sql
CREATE TABLE Outbox (
    Id            UNIQUEIDENTIFIER PRIMARY KEY,
    Type          NVARCHAR(200)  NOT NULL,   -- e.g. "OrderCreated"
    Payload       NVARCHAR(MAX)  NOT NULL,   -- JSON
    OccurredAt    DATETIME2      NOT NULL,
    ProcessedAt   DATETIME2      NULL        -- NULL = not sent yet
);
```

### Step 1: save data + message together

```csharp
public async Task PlaceOrder(Order order)
{
    _db.Orders.Add(order);

    _db.Outbox.Add(new OutboxMessage
    {
        Id         = Guid.NewGuid(),
        Type       = nameof(OrderCreated),
        Payload    = JsonSerializer.Serialize(new OrderCreated(order.Id, order.Total)),
        OccurredAt = DateTime.UtcNow
    });

    await _db.SaveChangesAsync();   // ONE transaction: both rows or neither
}
```

### Step 2: the relay publishes

```csharp
public class OutboxRelay : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using var scope = _scopes.CreateScope();
            var db  = scope.ServiceProvider.GetRequiredService<OrdersDbContext>();

            var pending = await db.Outbox
                .Where(m => m.ProcessedAt == null)
                .OrderBy(m => m.OccurredAt)
                .Take(50)
                .ToListAsync(ct);

            foreach (var msg in pending)
            {
                await _bus.Publish(msg.Type, msg.Payload, messageId: msg.Id);
                msg.ProcessedAt = DateTime.UtcNow;
                await db.SaveChangesAsync(ct);
            }

            await Task.Delay(TimeSpan.FromSeconds(2), ct);
        }
    }
}
```

### Step-by-step trace

```text
t=0  PlaceOrder: INSERT Orders(#101), INSERT Outbox(msg-A, ProcessedAt=NULL)  → COMMIT
t=1  App crashes 💥
t=5  App restarts. Relay runs.
t=5  Relay finds msg-A (ProcessedAt NULL) → publishes OrderCreated(#101)
t=5  Relay sets ProcessedAt = now
     ✅ Message was not lost even though the app crashed.
```

### Note: the Outbox gives "at least once", not "exactly once"

If the relay publishes msg-A and then crashes **before** setting `ProcessedAt`, it will publish msg-A again after restart. So the receiver **will** sometimes see duplicates. That's why you need the Inbox (or any [idempotent](04-Idempotency.md) handler) on the other side.

### Two ways to build the relay

| Way | How | Example tools |
|---|---|---|
| **Polling** | Background job queries the Outbox table every few seconds (like above). | MassTransit Outbox, NServiceBus Outbox, CAP (.NET), Wolverine |
| **Change Data Capture (CDC)** | A tool reads the database's transaction log and streams new Outbox rows to Kafka. No polling queries. | Debezium (with Kafka Connect), SQL Server CDC, AWS DMS |

---

## 4. The Inbox Pattern

### Idea

When a message arrives, first check an **Inbox table** to see whether this message ID was already processed. Record the message ID **in the same transaction** as the business change.

```mermaid
flowchart TD
    M[Message arrives<br/>Id = msg-A] --> C{msg-A in Inbox table?}
    C -->|Yes| S[Skip: already done<br/>just acknowledge]
    C -->|No| T["BEGIN TRANSACTION<br/>1. Do the business work (charge payment)<br/>2. INSERT msg-A into Inbox<br/>COMMIT"]
    T --> ACK[Acknowledge message to broker]
```

### The Inbox table

```sql
CREATE TABLE Inbox (
    MessageId    UNIQUEIDENTIFIER PRIMARY KEY,   -- PK stops duplicates
    Type         NVARCHAR(200) NOT NULL,
    ProcessedAt  DATETIME2     NOT NULL
);
```

### Handler code

```csharp
public async Task Handle(Envelope<OrderCreated> envelope)
{
    await using var tx = await _db.Database.BeginTransactionAsync();

    bool alreadyDone = await _db.Inbox.AnyAsync(i => i.MessageId == envelope.MessageId);
    if (alreadyDone) return;                              // duplicate → ignore

    _db.Payments.Add(new Payment(envelope.Body.OrderId, envelope.Body.Total));

    _db.Inbox.Add(new InboxMessage
    {
        MessageId   = envelope.MessageId,
        Type        = nameof(OrderCreated),
        ProcessedAt = DateTime.UtcNow
    });

    await _db.SaveChangesAsync();                         // primary key also guards races
    await tx.CommitAsync();
}
```

### Step-by-step trace

```text
1st delivery of msg-A:  Inbox has no msg-A → create payment → insert msg-A → commit ✅
2nd delivery of msg-A:  Inbox has msg-A    → skip                         ✅ (no double charge)
```

---

## 5. Putting It Together

```mermaid
flowchart LR
    subgraph Order Service
        O1[Save Order + Outbox row<br/>in one transaction] --> O2[Relay publishes]
    end
    O2 --> B[(Broker)]
    subgraph Payment Service
        P1[Check Inbox] --> P2[Save Payment + Inbox row<br/>in one transaction]
    end
    B --> P1
```

| Pattern | Solves | Guarantee |
|---|---|---|
| Outbox | Losing messages / sending messages for data that wasn't saved | **At-least-once** delivery |
| Inbox | Processing the same message twice | **Effectively once** processing |
| Both | Reliable messaging between services | "Exactly-once *effect*" |

---

## 6. Where It's Used in Real Projects

- **E-commerce order placement**: save the order and the `OrderCreated` event together, so Payment and Inventory always find out about every order.
- **Banking / wallets** (Paytm, PayPal style): save the debit and the `MoneyDebited` event together; the receiving service uses an Inbox so a retried message never credits twice.
- **User sign-up**: save the user and a `UserRegistered` message; email and CRM services pick it up reliably even if the broker was down for an hour.
- **Microsoft's eShop reference app** uses an "IntegrationEventLog" table, which is an Outbox.

---

## 7. Practical Tips

| Tip | Why |
|---|---|
| Use the **same** DB connection/transaction for data and Outbox | Otherwise you're back to dual writes |
| Give every message a stable **MessageId** | The receiver's Inbox needs it |
| Clean up old Outbox/Inbox rows (e.g., older than 7 days) | Tables grow forever otherwise |
| Keep order: publish by `OccurredAt`, one relay per partition | Consumers often expect `OrderCreated` before `OrderCancelled` |
| Prefer a library (MassTransit, NServiceBus, CAP, Wolverine) | Edge cases (locking, retries, multiple instances) are already handled |

---

## 8. Interview Questions

### Q1. What is the dual-write problem?

> **Answer:** When one operation writes to two separate systems (e.g., a database and a message broker) without a shared transaction. If the app crashes between the two writes, one succeeds and the other doesn't, leaving data inconsistent.

---

### Q2. How does the Outbox pattern solve it?

> **Answer:** The service writes the message into an Outbox table in the **same database transaction** as the business data. A separate relay later reads the table and publishes to the broker. Data and message are saved atomically; publishing is retried until it succeeds.

---

### Q3. Does the Outbox pattern guarantee exactly-once delivery?

> **Answer:** No. It guarantees **at-least-once**. The relay can publish and crash before marking the row as sent, so the message is published again. The consumer must handle duplicates (Inbox or idempotent handler).

---

### Q4. What is the Inbox pattern?

> **Answer:** The consumer stores each processed message ID in an Inbox table in the same transaction as its business change. Before processing a message, it checks the table; if the ID is already there, it skips the message.

---

### Q5. Polling vs CDC for the Outbox relay?

| | Polling | CDC (e.g., Debezium) |
|---|---|---|
| How | Query the table on a timer | Read the DB transaction log |
| Setup | Simple, just code | Needs Kafka Connect / extra infra |
| DB load | Extra queries | Very low |
| Latency | Polling interval (e.g., 1–5 s) | Near real-time |

---

### Q6. Why not just publish to Kafka first, then save to the DB?

> **Answer:** If the DB save then fails, other services have already reacted to an event for data that doesn't exist (e.g., Payment charged for a non-existent order). The order of the two writes doesn't fix the problem; only a single atomic write does.

---

### Q7. Could you use a distributed transaction (2PC) between the DB and the broker instead?

> **Answer:** In theory (MSDTC with MSMQ), but Kafka, RabbitMQ and most cloud brokers don't support XA. 2PC is also slow and reduces availability. The Outbox gets the same safety with only a local transaction.

---

### Q8. What happens if the broker is down for an hour?

> **Answer:** Nothing is lost. The API keeps working and keeps writing Outbox rows. When the broker comes back, the relay publishes the backlog in order.

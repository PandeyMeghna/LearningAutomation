# Event Sourcing

Up: [Data & Transactions](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First](#1-the-problem-first)
- [2. A Simple Analogy](#2-a-simple-analogy)
- [3. How It Works](#3-how-it-works)
  - [Core ideas](#core-ideas)
  - [Writing and reading](#writing-and-reading)
  - [The event store table (simple SQL version)](#the-event-store-table-simple-sql-version)
- [4. Example in C#](#4-example-in-c)
  - [Events](#events)
  - [Aggregate: rebuild state by applying events](#aggregate-rebuild-state-by-applying-events)
  - [Using it](#using-it)
  - [State trace](#state-trace)
- [5. Projections (Read Models)](#5-projections-read-models)
- [6. Snapshots](#6-snapshots)
- [7. Where It's Used in Real Projects](#7-where-its-used-in-real-projects)
- [8. Pros and Cons](#8-pros-and-cons)
  - [Handling event schema changes](#handling-event-schema-changes)
  - [Handling GDPR "right to be forgotten"](#handling-gdpr-right-to-be-forgotten)
- [9. Event Sourcing vs Event-Driven Architecture](#9-event-sourcing-vs-event-driven-architecture)
- [10. Tools](#10-tools)
- [11. Interview Questions](#11-interview-questions)
  - [Q1. What is Event Sourcing?](#q1-what-is-event-sourcing)
  - [Q2. How is it different from a normal CRUD database?](#q2-how-is-it-different-from-a-normal-crud-database)
  - [Q3. Why is Event Sourcing usually combined with CQRS?](#q3-why-is-event-sourcing-usually-combined-with-cqrs)
  - [Q4. What is a snapshot and why is it needed?](#q4-what-is-a-snapshot-and-why-is-it-needed)
  - [Q5. How do you fix a wrong event?](#q5-how-do-you-fix-a-wrong-event)
  - [Q6. How do you handle concurrent writes to the same aggregate?](#q6-how-do-you-handle-concurrent-writes-to-the-same-aggregate)
  - [Q7. How do you change the structure of an event that already exists in production?](#q7-how-do-you-change-the-structure-of-an-event-that-already-exists-in-production)
  - [Q8. What's the difference between Event Sourcing and event-driven architecture?](#q8-whats-the-difference-between-event-sourcing-and-event-driven-architecture)
  - [Q9. When would you NOT use Event Sourcing?](#q9-when-would-you-not-use-event-sourcing)
  - [Q10. How do you handle GDPR deletion in an event store?](#q10-how-do-you-handle-gdpr-deletion-in-an-event-store)

## What Is This About?

Most applications store only the **current state** of things. A bank account row says `Balance = 7,000`. When money moves, you overwrite the number. The old value is gone, and so is the story of *how* you got to 7,000.

**Event Sourcing** flips this around. Instead of storing the current state, you store **every change as an event**, in order, and never delete or update them:

```text
AccountOpened      (₹0)
MoneyDeposited     ₹10,000
MoneyWithdrawn     ₹2,000
MoneyWithdrawn     ₹1,000
```

The current balance (₹7,000) is **calculated** by replaying the events. The list of events is the **source of truth**; the balance is just a result.

This gives you a full history for free, the ability to rebuild state as of any date, and a natural stream of events for other microservices. In return, it adds real complexity, so it's used for specific domains, not everywhere.

---

## 1. The Problem First

A normal (CRUD) orders table:

| OrderId | Status | Total |
|---|---|---|
| 101 | Cancelled | ₹2,000 |

Questions the business asks that this table **can't answer**:

- When was it paid? When was it cancelled? By whom?
- Was an item removed before payment?
- What did this order look like last Tuesday at 3 PM?
- A customer complains "the price changed after I added it to my cart". Did it?

You could add audit tables and `UpdatedAt` columns, but they're extra code that is easy to forget and can drift away from the real data.

---

## 2. A Simple Analogy

**Your bank passbook / bank statement.**
The bank doesn't just keep "Balance: ₹7,000". It keeps every transaction line. The balance at the bottom is just the sum of the lines. If there's a mistake, the bank doesn't erase a line: it adds a **new** correcting line ("Reversal of charge").

**Git** works the same way. Commits are events; the files you see are the result of replaying all commits. You can check out any old version.

---

## 3. How It Works

### Core ideas

| Term | Meaning | Example |
|---|---|---|
| **Event** | A fact that happened, in past tense, never changed | `ItemAdded`, `OrderPaid` |
| **Event stream** | All events for one entity (aggregate), in order | All events of order #101 |
| **Event store** | The append-only database that holds the streams | EventStoreDB, Marten (PostgreSQL), Cosmos DB, a SQL table |
| **Aggregate** | The object whose state is rebuilt from its events | `Order`, `BankAccount` |
| **Rehydration / replay** | Loading events and applying them one by one to get the current state | `Apply(e1); Apply(e2); ...` |
| **Projection / read model** | A separate, query-friendly view built from events | "Orders list" table for the UI |
| **Snapshot** | A saved state at event N, so you don't replay from event 1 | Snapshot every 100 events |

### Writing and reading

```mermaid
flowchart LR
    CMD[Command:<br/>AddItem] --> AGG[Order aggregate<br/>rebuilt from events]
    AGG -->|validates, emits| EV[ItemAdded event]
    EV -->|append only| ES[(Event Store<br/>order-101 stream)]
    ES -->|subscribe| PR[Projection]
    PR --> RM[(Read model<br/>OrdersView table)]
    ES -->|publish| OTHER[Other services<br/>Shipping, Analytics]
    UI[UI / queries] --> RM
```

### The event store table (simple SQL version)

```sql
CREATE TABLE Events (
    StreamId     NVARCHAR(100) NOT NULL,   -- "order-101"
    Version      INT           NOT NULL,   -- 1, 2, 3 ... order within the stream
    Type         NVARCHAR(200) NOT NULL,   -- "ItemAdded"
    Data         NVARCHAR(MAX) NOT NULL,   -- JSON
    OccurredAt   DATETIME2     NOT NULL,
    PRIMARY KEY (StreamId, Version)        -- also gives optimistic concurrency
);
```

Rows are only ever **inserted**. No `UPDATE`, no `DELETE`.

---

## 4. Example in C#

### Events

```csharp
public record OrderCreated(Guid OrderId, Guid CustomerId);
public record ItemAdded(string Sku, int Qty, decimal Price);
public record ItemRemoved(string Sku);
public record OrderPaid(decimal Amount, DateTime PaidAt);
public record OrderCancelled(string Reason);
```

### Aggregate: rebuild state by applying events

```csharp
public class Order
{
    public Guid Id { get; private set; }
    public string Status { get; private set; } = "New";
    public Dictionary<string, (int Qty, decimal Price)> Items { get; } = new();
    public decimal Total => Items.Values.Sum(i => i.Qty * i.Price);
    public int Version { get; private set; }

    private readonly List<object> _newEvents = new();
    public IReadOnlyList<object> NewEvents => _newEvents;

    // ---- rebuild from history ----
    public static Order FromHistory(IEnumerable<object> events)
    {
        var order = new Order();
        foreach (var e in events) order.Apply(e);
        return order;
    }

    private void Apply(object e)
    {
        switch (e)
        {
            case OrderCreated c:   Id = c.OrderId; Status = "Open";        break;
            case ItemAdded a:      Items[a.Sku] = (a.Qty, a.Price);        break;
            case ItemRemoved r:    Items.Remove(r.Sku);                    break;
            case OrderPaid:        Status = "Paid";                        break;
            case OrderCancelled:   Status = "Cancelled";                   break;
        }
        Version++;
    }

    // ---- commands: check rules, then record a new event ----
    public void AddItem(string sku, int qty, decimal price)
    {
        if (Status != "Open") throw new InvalidOperationException("Order is closed");
        Raise(new ItemAdded(sku, qty, price));
    }

    public void Pay(decimal amount)
    {
        if (Status != "Open") throw new InvalidOperationException("Cannot pay");
        Raise(new OrderPaid(amount, DateTime.UtcNow));
    }

    private void Raise(object e) { Apply(e); _newEvents.Add(e); }
}
```

### Using it

```csharp
// Load
var history = await _eventStore.ReadStreamAsync("order-101");
var order   = Order.FromHistory(history);

// Change
order.AddItem("SHOE-42", 1, 2000);

// Save: append only the new events, expecting the version we loaded
await _eventStore.AppendAsync("order-101", order.NewEvents, expectedVersion: order.Version - order.NewEvents.Count);
```

### State trace

```text
Event                         Status     Items                 Total
--------------------------------------------------------------------
1 OrderCreated                Open       {}                    0
2 ItemAdded SHOE-42 x1 2000   Open       {SHOE-42}             2000
3 ItemAdded SOCK-01 x2 150    Open       {SHOE-42, SOCK-01}    2300
4 ItemRemoved SOCK-01         Open       {SHOE-42}             2000
5 OrderPaid 2000              Paid       {SHOE-42}             2000
```

The old CRUD table would only show the last row. Event Sourcing keeps all five, including the fact that the customer added socks and removed them (useful for marketing!).

---

## 5. Projections (Read Models)

Replaying events for every screen would be slow, and you can't easily run "show all orders over ₹5,000 from last week" against an event stream. So you build **projections**: handlers that listen to events and keep a normal, query-friendly table up to date.

```csharp
public class OrdersViewProjection
{
    public async Task On(OrderCreated e) =>
        await _db.ExecuteAsync("INSERT INTO OrdersView(Id, Status, Total) VALUES (@Id, 'Open', 0)", new { Id = e.OrderId });

    public async Task On(Guid orderId, ItemAdded e) =>
        await _db.ExecuteAsync("UPDATE OrdersView SET Total = Total + @Amt WHERE Id = @Id",
                               new { Id = orderId, Amt = e.Qty * e.Price });

    public async Task On(Guid orderId, OrderPaid e) =>
        await _db.ExecuteAsync("UPDATE OrdersView SET Status = 'Paid' WHERE Id = @Id", new { Id = orderId });
}
```

This is why Event Sourcing is almost always paired with **CQRS** (Command Query Responsibility Segregation): **writes** go to the event store, **reads** come from projections.

Nice bonus: if you need a **new** report next year, write a new projection and replay all events from the beginning. The report is filled with complete history from day one.

> Projections are updated **asynchronously**, so the read side is **eventually consistent**. The UI may show the old value for a moment after a write.

---

## 6. Snapshots

If an account has 50,000 events, replaying all of them on every load is slow. A **snapshot** saves the state at some version:

```text
Load account-9:
  1. Read latest snapshot → state at version 50,000 (Balance ₹7,000)
  2. Read events after 50,000 → only 3 events
  3. Apply those 3 → current state
```

Snapshots are an optimisation only; the events remain the source of truth.

---

## 7. Where It's Used in Real Projects

- **Banking and ledgers**: every debit and credit is an event; balance is derived. Regulators require full history anyway.
- **Accounting systems**: entries are never edited, only reversed with new entries, which is event sourcing by nature.
- **E-commerce carts and orders**: knowing items added and removed helps with analytics and abandoned-cart campaigns.
- **Trading platforms / stock exchanges**: order book changes are a stream of events; you can replay a trading day for audits.
- **Healthcare records**: every observation and correction must be kept with time and author.
- **Logistics / parcel tracking**: `PickedUp`, `ArrivedAtHub`, `OutForDelivery`, `Delivered` is literally a list of events.
- **Collaboration tools** (Google Docs-like editing, version history) store edits as a stream of changes.

**When NOT to use it:** simple CRUD screens (a product catalogue admin page, user settings, a blog). The extra complexity isn't worth it there.

---

## 8. Pros and Cons

| ✅ Benefits | ❌ Costs |
|---|---|
| Complete **audit trail** for free | More complex than CRUD; steep learning curve for the team |
| **Time travel**: state as of any date | Read side is **eventually consistent** |
| Build **new read models** later from old data | **Event schema changes** (versioning) are hard: old events live forever |
| Events naturally feed other services, analytics, ML | Querying across aggregates needs projections |
| Debugging: replay exactly what happened | "Delete my data" (GDPR) is tricky in an append-only store |
| Append-only writes are fast and avoid update conflicts | Long streams need snapshots |

### Handling event schema changes

Old events can't be edited, so when a shape changes:

| Technique | Example |
|---|---|
| Add **optional** fields only | `ItemAdded` gets `Discount` defaulting to 0 |
| **Versioned** event types | `ItemAddedV2` alongside `ItemAdded` |
| **Upcasting**: convert old events to the new shape when reading | Reader turns `ItemAdded` (v1) into `ItemAdded` (v2) in memory |

### Handling GDPR "right to be forgotten"

Common trick: **crypto-shredding**. Encrypt personal data in events with a per-customer key. To "forget" the customer, delete the key; the events stay but the personal data becomes unreadable.

---

## 9. Event Sourcing vs Event-Driven Architecture

These sound similar but are different things:

| | Event Sourcing | Event-Driven Architecture |
|---|---|---|
| What it is | A way to **store** a service's own data | A way for services to **communicate** |
| Events are | The service's internal source of truth | Messages sent to other services |
| Scope | Inside one service | Between services |
| Can exist without the other? | Yes | Yes |

A service can use Event Sourcing internally and publish a few selected events (e.g., `OrderPaid`) for others, often via the [Outbox](03-Outbox-Inbox-Pattern.md). Don't expose every internal event as a public contract.

---

## 10. Tools

| Tool | Notes |
|---|---|
| **EventStoreDB (KurrentDB)** | Purpose-built event store database |
| **Marten** | .NET library; uses PostgreSQL as an event store + projections |
| **Axon Framework** | Java/Spring |
| **Azure Cosmos DB + Change Feed** | Append events as documents; change feed drives projections |
| **Apache Kafka** | Often used to *distribute* events; can act as a log, but isn't a great per-aggregate event store on its own |
| **Plain SQL table** | Fine to start: `(StreamId, Version)` primary key |

---

## 11. Interview Questions

### Q1. What is Event Sourcing?

> **Answer:** A pattern where you store every state change as an immutable event in an append-only store, and compute the current state by replaying those events, instead of storing and overwriting the current state.

---

### Q2. How is it different from a normal CRUD database?

| | CRUD | Event Sourcing |
|---|---|---|
| Stores | Current state | All changes (events) |
| Updates | Overwrite rows | Append new events |
| History | Lost (unless you add audit tables) | Always available |
| Reads | Direct queries | Via projections / replay |

---

### Q3. Why is Event Sourcing usually combined with CQRS?

> **Answer:** Event streams are great for writing and for rebuilding one aggregate, but bad for queries like "all orders over ₹5,000 this month". CQRS lets you keep the event store for writes and build separate read models (projections) optimised for queries.

---

### Q4. What is a snapshot and why is it needed?

> **Answer:** A saved copy of an aggregate's state at a certain event version. When loading, you start from the snapshot and replay only the newer events, so long streams load quickly. It's an optimisation; events stay the source of truth.

---

### Q5. How do you fix a wrong event?

> **Answer:** You never edit or delete it. You append a **compensating event** that corrects it, e.g., `PaymentReversed` after a wrong `PaymentReceived`, just like an accounting reversal entry.

---

### Q6. How do you handle concurrent writes to the same aggregate?

> **Answer:** **Optimistic concurrency** using the stream version. When appending, you say "I expect the stream to be at version 5". If someone else already wrote version 6, the append fails and you reload and retry.

---

### Q7. How do you change the structure of an event that already exists in production?

> **Answer:** Add new optional fields, create a new versioned event type, or **upcast** old events into the new shape while reading. Old events are never rewritten.

---

### Q8. What's the difference between Event Sourcing and event-driven architecture?

> **Answer:** Event Sourcing is a **storage** pattern inside one service (events are the data). Event-driven architecture is a **communication** style between services (events are messages). You can use either without the other.

---

### Q9. When would you NOT use Event Sourcing?

> **Answer:** For simple CRUD domains with no need for history or audit, small teams unfamiliar with the pattern, or when you need strong, immediate consistency for reads everywhere. The complexity outweighs the benefits there.

---

### Q10. How do you handle GDPR deletion in an event store?

> **Answer:** Keep personal data out of events where possible (store a reference instead), or use **crypto-shredding**: encrypt personal data with a per-user key and delete the key when the user asks to be forgotten.

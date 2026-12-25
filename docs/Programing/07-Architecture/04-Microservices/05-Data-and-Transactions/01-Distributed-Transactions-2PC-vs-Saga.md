# Distributed Transactions: 2PC vs Saga

Up: [Data & Transactions](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First](#1-the-problem-first)
- [2. A Simple Analogy](#2-a-simple-analogy)
- [3. Two-Phase Commit (2PC)](#3-two-phase-commit-2pc)
  - [How it works](#how-it-works)
  - [Where 2PC is actually used](#where-2pc-is-actually-used)
  - [Why 2PC is a poor fit for microservices](#why-2pc-is-a-poor-fit-for-microservices)
- [4. Saga](#4-saga)
  - [How it works](#how-it-works-1)
  - [Important: compensation is not a rollback](#important-compensation-is-not-a-rollback)
  - [Where Sagas are used in real projects](#where-sagas-are-used-in-real-projects)
  - [A small Saga in C#](#a-small-saga-in-c)
  - [Downsides of Sagas](#downsides-of-sagas)
- [5. 2PC vs Saga Side by Side](#5-2pc-vs-saga-side-by-side)
  - [Which one do I pick?](#which-one-do-i-pick)
  - [In short: why Sagas win over 2PC in microservices](#in-short-why-sagas-win-over-2pc-in-microservices)
- [6. Saga vs Unit of Work](#6-saga-vs-unit-of-work)
- [7. Interview Questions](#7-interview-questions)
  - [Q1. What is a distributed transaction?](#q1-what-is-a-distributed-transaction)
  - [Q2. Explain Two-Phase Commit.](#q2-explain-two-phase-commit)
  - [Q3. Why is 2PC avoided in microservices?](#q3-why-is-2pc-avoided-in-microservices)
  - [Q4. What is a Saga?](#q4-what-is-a-saga)
  - [Q5. What is a compensating transaction? Is it the same as a rollback?](#q5-what-is-a-compensating-transaction-is-it-the-same-as-a-rollback)
  - [Q6. What if a compensation itself fails?](#q6-what-if-a-compensation-itself-fails)
  - [Q7. What does "Sagas lack isolation" mean?](#q7-what-does-sagas-lack-isolation-mean)
  - [Q8. Which steps should go last in a Saga?](#q8-which-steps-should-go-last-in-a-saga)
  - [Q9. Give a real-world example where 2PC is still reasonable.](#q9-give-a-real-world-example-where-2pc-is-still-reasonable)
  - [Q10. Is the Saga pattern the same as the Unit of Work pattern?](#q10-is-the-saga-pattern-the-same-as-the-unit-of-work-pattern)
  - [Q11. Give three real-life examples of the Saga pattern.](#q11-give-three-real-life-examples-of-the-saga-pattern)
- [8. Senior Scenario Questions](#8-senior-scenario-questions)
  - [Q12. The orchestrator crashes right after payment succeeds. How does it recover without charging twice?](#q12-the-orchestrator-crashes-right-after-payment-succeeds-how-does-it-recover-without-charging-twice)
  - [Q13. A compensation keeps failing because the payment provider is down. What do you do?](#q13-a-compensation-keeps-failing-because-the-payment-provider-is-down-what-do-you-do)
  - [Q14. Give an example of a saga step that can't really be undone.](#q14-give-an-example-of-a-saga-step-that-cant-really-be-undone)
  - [Q15. The order is saved but publishing OrderCreated fails. What is the problem and the fix?](#q15-the-order-is-saved-but-publishing-ordercreated-fails-what-is-the-problem-and-the-fix)
  - [Q16. Choreography or orchestration for a 7-step process that keeps changing?](#q16-choreography-or-orchestration-for-a-7-step-process-that-keeps-changing)
  - [Q17. Two sagas try to reserve the last item in stock. How do you prevent overselling?](#q17-two-sagas-try-to-reserve-the-last-item-in-stock-how-do-you-prevent-overselling)
  - [Q18. The same ChargePayment message arrives twice. How do you charge only once?](#q18-the-same-chargepayment-message-arrives-twice-how-do-you-charge-only-once)
  - [Q19. A team wants 2PC across three microservices to keep things simple. What do you say?](#q19-a-team-wants-2pc-across-three-microservices-to-keep-things-simple-what-do-you-say)
  - [Q20. The UI showed Order placed, then the saga failed. How should the API and UI handle this?](#q20-the-ui-showed-order-placed-then-the-saga-failed-how-should-the-api-and-ui-handle-this)
  - [Q21. How do you split a shared Order and Inventory database into two services safely?](#q21-how-do-you-split-a-shared-order-and-inventory-database-into-two-services-safely)

## What Is This About?

In a monolith, one action like "place an order" usually touches **one database**. You wrap the work in a single transaction: either everything is saved, or nothing is. If the payment step fails, the database rolls back the order and the stock change for you. Easy.

In microservices, each service **owns its own database**. The Order Service has the orders DB, the Payment Service has the payments DB, and the Inventory Service has the stock DB. Now "place an order" touches **three databases owned by three services**. There is no single `BEGIN TRANSACTION ... COMMIT` that covers all of them.

So the question becomes: **how do you keep data correct when one business action is spread across many services?** That's a *distributed transaction*. There are two main answers:

| Approach | Idea in one line |
|---|---|
| **2PC (Two-Phase Commit)** | A coordinator asks everyone "Are you ready?", and only if all say yes does it tell everyone "Commit". All or nothing, **right now**. |
| **Saga** | Do the steps one by one, each with its own local transaction. If a later step fails, run **undo steps** (compensations) for the earlier ones. All or nothing, **eventually**. |

Most modern microservice systems use **Sagas**. This note explains why.

---

## 1. The Problem First

Placing an order at an online shop needs three things to happen:

```text
1. Order Service      → create order (status = Pending)
2. Payment Service    → charge the customer ₹2,000
3. Inventory Service  → reserve 1 pair of shoes
```

What if step 3 fails because the shoes are out of stock?

```text
✅ Order created
✅ Customer charged ₹2,000
❌ No stock
```

Now the customer has paid for shoes they will never get. Each service did its own job correctly, but the **system as a whole** is wrong. We need a way to say "these three things belong together".

---

## 2. A Simple Analogy

**2PC is like a wedding ceremony.**
The priest (coordinator) asks the bride "Do you?" and the groom "Do you?". Nobody is married until **both** say "I do". If either says no, nothing happens. But while the priest is asking, everyone is stuck waiting at the altar.

**A Saga is like planning a trip.**
You book the flight, then the hotel, then the car. Each booking is done on its own. If the car booking fails, you don't "un-happen" the flight. You **cancel** it (and maybe pay a small fee). The trip is consistent in the end, but for a few minutes you held a flight with no hotel.

---

## 3. Two-Phase Commit (2PC)

### How it works

There is a **coordinator** (transaction manager) and several **participants** (the databases or services).

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant O as Order DB
    participant P as Payment DB
    participant I as Inventory DB

    Note over C,I: Phase 1: Prepare (voting)
    C->>O: Prepare?
    C->>P: Prepare?
    C->>I: Prepare?
    O-->>C: Yes (locked)
    P-->>C: Yes (locked)
    I-->>C: Yes (locked)

    Note over C,I: Phase 2: Commit
    C->>O: Commit
    C->>P: Commit
    C->>I: Commit
```

| Phase | What happens |
|---|---|
| **1. Prepare** | Each participant does the work, writes it to its log, **locks the rows**, and votes Yes or No. Nothing is final yet. |
| **2. Commit / Abort** | If **all** voted Yes, the coordinator says Commit. If **anyone** voted No (or didn't answer), it says Abort and everyone rolls back. |

### Where 2PC is actually used

- **Inside one database cluster**: SQL Server, PostgreSQL and Oracle use 2PC-style protocols between their own nodes.
- **XA transactions / MSDTC**: Older enterprise apps where one .NET or Java app writes to SQL Server and a message queue (like MSMQ or IBM MQ) in one transaction.
- **Banking core systems** where both systems are inside the same data center and strong consistency is a must.

In .NET it looks like this (it escalates to a distributed transaction when two connections are involved):

```csharp
using var scope = new TransactionScope();

using (var ordersDb = new SqlConnection(ordersConnStr))
{
    ordersDb.Open();
    // INSERT INTO Orders ...
}

using (var paymentsDb = new SqlConnection(paymentsConnStr))
{
    paymentsDb.Open();   // second connection → becomes a distributed (2PC) transaction
    // INSERT INTO Payments ...
}

scope.Complete();   // coordinator runs Prepare + Commit on both
```

### Why 2PC is a poor fit for microservices

| Problem | What it means in practice |
|---|---|
| **Blocking / locks** | Rows stay locked from Prepare until Commit. If one service is slow, every other service waits. |
| **Coordinator is a single point of failure** | If the coordinator crashes after Prepare, participants sit with locked rows, not knowing whether to commit or abort ("in-doubt" transactions). |
| **Needs all services up at the same time** | One service down = the whole business action fails. That kills availability. |
| **Tight coupling** | Every service must support the same transaction protocol (XA). HTTP APIs, Kafka, MongoDB, Cosmos DB, and most cloud services don't. |
| **Doesn't scale** | More participants → more network round-trips → more locking → slower for everyone. |

> **Rule of thumb:** 2PC gives **strong consistency** but costs **availability and speed**. Microservices usually prefer availability, so they use Sagas.

---

## 4. Saga

### How it works

A Saga splits the big transaction into a **sequence of local transactions**. Each service commits its own step right away and then triggers the next step. Every step that can be undone has a matching **compensating action**.

| Step | Action | Compensation (undo) |
|---|---|---|
| 1 | Order Service: create order (Pending) | Cancel order |
| 2 | Payment Service: charge ₹2,000 | Refund ₹2,000 |
| 3 | Inventory Service: reserve shoes | Release shoes |
| 4 | Order Service: mark order Confirmed | (none, last step) |

**Happy path:** 1 → 2 → 3 → 4. Done.

**Step 3 fails:**

```mermaid
flowchart LR
    A[1. Create order ✅] --> B[2. Charge card ✅] --> C[3. Reserve stock ❌]
    C -.compensate.-> D[Refund ₹2,000]
    D -.compensate.-> E[Cancel order]
```

The compensations run **in reverse order**. The final state is "order cancelled, money refunded". That's consistent, just reached a little later.

### Important: compensation is not a rollback

A database rollback makes it look like nothing ever happened. A compensation is a **new action** that cancels the effect:

- The customer may see "Charged ₹2,000" and then "Refunded ₹2,000" on their bank statement.
- An email "Your order is placed" might already be sent, so the compensation sends "Sorry, your order was cancelled".

Some steps **cannot** be undone (sending an email, shipping a parcel). Put those **at the end** of the saga, after all the risky steps have succeeded.

### Where Sagas are used in real projects

**1. Online shopping checkout (Amazon / Flipkart style)**

| Step | Service | Undo if a later step fails |
|---|---|---|
| Create order | Order | Cancel order |
| Charge card / UPI | Payment | Refund |
| Reserve item | Inventory | Release item |
| Book courier | Shipping | Cancel pickup |

If the item turns out to be out of stock after payment, you see "Order cancelled, refund started". That message is the Saga's compensation running.

**2. Travel booking (MakeMyTrip / Expedia / Booking.com)**

You book a flight, a hotel and a cab in one go, and each comes from a different supplier system. If the hotel booking fails, the flight already booked is **cancelled**, sometimes with a fee. It can't simply be "rolled back", because the airline's system already confirmed it.

**3. Food delivery (Swiggy / Zomato / Uber Eats)**

Place order → take payment → restaurant accepts → assign rider. If the restaurant rejects the order, or no rider is found within X minutes, the order is cancelled and the money refunded ("Restaurant couldn't accept your order, refund initiated").

**4. Ride hailing (Uber / Ola)**

Request ride → hold an amount on your card → match a driver → start trip → charge the final fare. If no driver is found, the hold is released. Uber built its workflow engine (Cadence, which later became Temporal) for flows like this.

**5. Money transfer between two banks (NEFT / IMPS / UPI)**

Debit your account → credit the other bank. If the credit fails, your account is credited back: the familiar "amount debited, will be reversed in 3–5 days" message.

**6. Loan or insurance approval**

KYC check → credit score → risk approval → disburse money. These steps can take days, and some need a human to approve. 2PC could never hold locks for days; a Saga just saves where it is and continues later.

### A small Saga in C#

```csharp
public class PlaceOrderSaga
{
    public async Task RunAsync(Order order)
    {
        await _orders.CreateAsync(order);                 // step 1

        try
        {
            await _payments.ChargeAsync(order.Id, order.Total);   // step 2
        }
        catch
        {
            await _orders.CancelAsync(order.Id);          // undo step 1
            throw;
        }

        try
        {
            await _inventory.ReserveAsync(order.Id, order.Items); // step 3
        }
        catch
        {
            await _payments.RefundAsync(order.Id);        // undo step 2
            await _orders.CancelAsync(order.Id);          // undo step 1
            throw;
        }

        await _orders.ConfirmAsync(order.Id);             // step 4
    }
}
```

> This is the idea only. A real saga must also survive crashes halfway (by saving its state), and every step and compensation must be safe to retry. See [Choreography vs Orchestration](02-Saga-Choreography-vs-Orchestration.md), [Outbox / Inbox](03-Outbox-Inbox-Pattern.md) and [Idempotency](04-Idempotency.md).

### Downsides of Sagas

| Downside | What to do about it |
|---|---|
| **No isolation**: other users can see half-done data (order is "Pending" while payment is running). | Use clear statuses like `Pending`, `PaymentDone`, `Confirmed`, and only show `Confirmed` things as final. |
| **You must write compensations by hand.** | Design each step with its undo from day one. |
| **Harder to debug** (many services, async). | Use a correlation ID / saga ID in every log and message. |
| **Retries can repeat a step** (charging twice). | Make every step idempotent. |

---

## 5. 2PC vs Saga Side by Side

| | 2PC | Saga |
|---|---|---|
| Consistency | Strong, immediate | Eventual |
| Isolation | Yes (locks) | No, intermediate states are visible |
| Availability | Low: all participants must be up | High: services work independently |
| Locks held | Across the whole transaction | Only during each local step |
| Rollback | Automatic | Manual compensating actions |
| Speed / scale | Slow, poor scaling | Fast, scales well |
| Works with HTTP / Kafka / NoSQL | Mostly no | Yes |
| Complexity lives in | The infrastructure (coordinator) | Your code (compensations, states) |
| Good for | A few databases inside one data center, short transactions | Microservices, long-running business processes |

### Which one do I pick?

```mermaid
flowchart TD
    A[Does one action change data in more than one service?] -->|No| B[Use a normal local DB transaction]
    A -->|Yes| C[Can you redraw the service boundary so it's one service?]
    C -->|Yes| B
    C -->|No| D[Must all changes be visible at the exact same instant, and are all participants XA-capable and in one data center?]
    D -->|Yes| E[2PC]
    D -->|No| F[Saga]
```

> **Tip:** If you need distributed transactions everywhere, your service boundaries may be wrong. Things that must always change together often belong in **one** service.

### In short: why Sagas win over 2PC in microservices

Most online businesses prefer "the order goes through even if one service is slow, and we fix things up automatically if something fails" over "everything is perfectly in sync at every instant, but the whole checkout stops when one service is down". 2PC gives the second; a Saga gives the first.

---

## 6. Saga vs Unit of Work

People often mix these up because both are about "saving things together". They work at **different levels**:

| | Unit of Work | Saga |
|---|---|---|
| **Scope** | **One service, one database** | **Many services, many databases** |
| **What it does** | Collects all changes in memory and saves them together in **one** DB transaction | Coordinates **several** separate transactions in a row |
| **Undo** | Automatic **rollback** by the database | Hand-written **compensations** (refund, release stock) |
| **Consistency** | Immediate | Eventual |
| **Typical code** | EF Core `DbContext` + `SaveChanges()` | MassTransit, NServiceBus, Temporal, Durable Functions, or events |

```csharp
// Unit of Work: inside ONE service, ONE database
_db.Orders.Add(order);
_db.OrderLines.AddRange(lines);
_db.Customers.Update(customer);
await _db.SaveChangesAsync();   // all 3 saved together, or none
```

**They work together.** Inside a Saga, each step usually uses a Unit of Work to save its own data. The Saga then links those steps across services.

```mermaid
flowchart LR
    subgraph Saga
        direction LR
        A["Order Service<br/>Unit of Work<br/>(Orders DB)"] --> B["Payment Service<br/>Unit of Work<br/>(Payments DB)"] --> C["Inventory Service<br/>Unit of Work<br/>(Stock DB)"]
    end
```

> Unit of Work = "save everything **in my database** together".
> Saga = "keep **several services' databases** in step, and undo if needed".

---

## 7. Interview Questions

### Q1. What is a distributed transaction?

> **Answer:** A single business operation that changes data in **more than one** database or service, and that must either fully succeed or be fully undone. Example: placing an order changes the orders, payments and inventory databases.

---

### Q2. Explain Two-Phase Commit.

> **Answer:** A coordinator first sends **Prepare** to every participant. Each one does the work, locks the data and votes Yes or No. If everyone votes Yes, the coordinator sends **Commit**; if anyone votes No or times out, it sends **Abort**.

```text
Phase 1: Prepare  →  all Yes?  →  Phase 2: Commit
                  →  any No?   →  Phase 2: Abort
```

---

### Q3. Why is 2PC avoided in microservices?

> **Answer:** It holds locks across services, needs every service to be up at the same moment, has a coordinator that can block everyone if it crashes, and most modern tools (REST, Kafka, NoSQL) don't support it. It trades availability for consistency, which is usually the wrong trade for microservices.

---

### Q4. What is a Saga?

> **Answer:** A sequence of local transactions, one per service. Each step publishes an event or command that triggers the next. If a step fails, previously completed steps are undone by **compensating transactions**, run in reverse order.

---

### Q5. What is a compensating transaction? Is it the same as a rollback?

> **Answer:** It's a new action that semantically cancels an earlier step (refund a charge, release reserved stock). It is **not** a rollback: the original change really happened and may have been seen by others; the compensation just reverses its effect.

| Rollback | Compensation |
|---|---|
| Done by the database | Written by you |
| Leaves no trace | Leaves a record (charge + refund) |
| Only before commit | After the step is already committed |

---

### Q6. What if a compensation itself fails?

> **Answer:** Retry it (with backoff) until it succeeds, because compensations must eventually complete. That's why they have to be **idempotent**. If it still fails after many retries, move it to a dead-letter queue and alert a human for manual fixing.

---

### Q7. What does "Sagas lack isolation" mean?

> **Answer:** Between steps, other requests can see half-finished data, e.g. a "Pending" order whose payment hasn't completed. Common fixes: semantic locks (a `Pending` status that other operations respect), re-reading values before acting, and ordering steps so risky ones come first.

---

### Q8. Which steps should go last in a Saga?

> **Answer:** Steps that **can't be compensated**, like sending an email, shipping goods, or calling an external partner that has no cancel API. Put the steps that can fail (payment, stock check) first, so you don't reach the irreversible step unless everything else has succeeded. These are often called *pivot* and *retriable* steps.

---

### Q9. Give a real-world example where 2PC is still reasonable.

> **Answer:** An older monolithic banking or ERP app that writes to SQL Server and IBM MQ in one `TransactionScope` with MSDTC, inside one data center, where both resources support XA and the transaction is very short.

---

### Q10. Is the Saga pattern the same as the Unit of Work pattern?

> **Answer:** No. **Unit of Work** groups changes inside **one service and one database** into a single local transaction (EF Core's `DbContext.SaveChanges()`), and the database rolls back on failure. A **Saga** coordinates **several services**, each committing its own local transaction, and uses compensations instead of rollback. Each Saga step usually uses a Unit of Work internally.

---

### Q11. Give three real-life examples of the Saga pattern.

> **Answer:**
> 1. **E-commerce checkout**: order → payment → stock → shipping; out of stock after payment → refund and cancel.
> 2. **Travel booking**: flight → hotel → cab; hotel fails → cancel the flight.
> 3. **Food delivery**: payment → restaurant accepts → rider assigned; restaurant rejects → refund.
>
> Others: bank transfers (reversal of a failed credit), ride hailing (release the card hold if no driver), loan approval (long-running, multi-day steps).

---

## 8. Senior Scenario Questions

These are tricky, scenario-based questions asked of senior candidates. Most of them test **one hidden concept**: noted under each question as *Tests:*.

---

### Q12. The orchestrator crashes right after payment succeeds. How does it recover without charging twice?

*Tests: saga state persistence + idempotency.* Nothing failed in the business sense, so this is **not** a compensation question.

> **Answer:** The orchestrator **saves the saga's state** in its own database before and after every step (e.g. `Step = ChargePayment, Status = Sent`). On restart it reloads unfinished sagas and **re-sends the last step**. The Payment service is **idempotent**: the command carries an idempotency key such as `sagaId + "charge"`, so a repeated request returns the earlier result instead of charging again.

```text
Saga 42: StockReserved ✔ → ChargePayment sent → 💥 orchestrator crashes
Restart:  load saga 42 → state says "ChargePayment sent, no reply" → send again
Payment:  key "42-charge" already processed → return "Charged, txn 9876" (no new charge)
Saga 42:  PaymentCharged ✔ → BookShipping
```

---

### Q13. A compensation keeps failing because the payment provider is down. What do you do?

*Tests: compensations must eventually succeed.* (A deeper version of Q6.)

> **Answer:**
> 1. **Retry with exponential backoff** (1s, 2s, 4s, ...), so you don't hammer a provider that's down.
> 2. Make the compensation **idempotent**, because it will run more than once.
> 3. After N failures, move the message to a **dead-letter queue** and mark the saga `CompensationFailed`.
> 4. **Alert** the support team. A person finishes it, for example by issuing the refund manually from an ops dashboard.
>
> The key point: a compensation must **never be silently skipped**. It ends either in success or with a person dealing with it.

---

### Q14. Give an example of a saga step that can't really be undone.

*Tests: compensation is semantic, not a rollback* (see [Q5](#q5-what-is-a-compensating-transaction-is-it-the-same-as-a-rollback) and [Q8](#q8-which-steps-should-go-last-in-a-saga)).

> **Answer:** An email or SMS already sent, a package already handed to the courier, a payment already sent to a partner bank. You can't unsend them, so you compensate with a **different business action**: a "sorry, your order was cancelled" email, a return process, a reversal payment. Also, a rollback is invisible to others, while a compensation runs **later**, after other users or services may already have seen or acted on the result. That's why irreversible steps are placed **last** in the saga.

---

### Q15. The order is saved but publishing OrderCreated fails. What is the problem and the fix?

*Tests: the dual-write problem and the Transactional Outbox.*

> **Answer:** This is the **dual-write problem**: the database and the broker can't be updated in one transaction. The order exists, but no other service ever hears about it, so the saga never starts. A dead-letter queue doesn't help, because the message never reached the broker.
>
> **Fix: Transactional Outbox.** Insert the order **and** an `OutboxMessages` row in the **same local transaction**. A background relay reads the outbox and publishes to the broker, retrying until it succeeds. This gives at-least-once delivery, so consumers must be idempotent (Q18).

```text
BEGIN TRAN
  INSERT Orders (...)
  INSERT OutboxMessages (Type = 'OrderCreated', Payload = ...)
COMMIT                          ← both or neither
Relay: SELECT unsent → publish → mark sent (retry on failure)
```

Details: [Outbox / Inbox Pattern](03-Outbox-Inbox-Pattern.md).

---

### Q16. Choreography or orchestration for a 7-step process that keeps changing?

*Tests: choosing a saga style.*

> **Answer:** **Orchestration.** With 7 steps and changing requirements, you want the whole flow in **one place** (the orchestrator's state machine), where it's easy to change, test, version and monitor. With choreography the flow is spread across event handlers in many services: every change touches several teams, and nobody can see the full flow. Choreography suits short flows (2–4 steps) that rarely change.

Details: [Saga: Choreography vs Orchestration](02-Saga-Choreography-vs-Orchestration.md).

---

### Q17. Two sagas try to reserve the last item in stock. How do you prevent overselling?

*Tests: sagas lack isolation, and the countermeasures* (see [Q7](#q7-what-does-sagas-lack-isolation-mean)).

> **Answer:** Both sagas may read "1 left" at the same moment. Countermeasures:
>
> | Countermeasure | How it works |
> |---|---|
> | **Atomic conditional update** | `UPDATE Stock SET Qty = Qty - 1 WHERE ProductId = @id AND Qty > 0`. 0 rows updated means the reservation failed. |
> | **Semantic lock** | Create the reservation as `Pending`, so other sagas can see the item is taken |
> | **Optimistic concurrency** | A `rowversion` column; the second writer gets a conflict and retries or fails |
> | **Step ordering** | Reserve stock **before** charging money, so a failure is cheap to undo |
>
> The loser saga gets "out of stock" and compensates its earlier steps.

---

### Q18. The same ChargePayment message arrives twice. How do you charge only once?

*Tests: idempotent consumers / the Inbox pattern.* A **correlation ID** is the wrong answer: it's for **tracing** a request across services, not for removing duplicates.

> **Answer:** Use an **idempotency key or message ID**. Store processed IDs in an **Inbox table** (`ProcessedMessages`) with a **unique constraint**, written in the **same transaction** as the payment record. A duplicate fails the insert and gets skipped. Also pass the idempotency key to the external payment provider (Stripe and others support this), so a retry to them doesn't charge twice either.

```text
BEGIN TRAN
  INSERT ProcessedMessages (MessageId = 'msg-77')   ← unique: 2nd time fails → skip
  INSERT Payments (...)
COMMIT
```

Details: [Idempotency](04-Idempotency.md).

---

### Q19. A team wants 2PC across three microservices to keep things simple. What do you say?

*Tests: why 2PC is avoided* (see [Q3](#q3-why-is-2pc-avoided-in-microservices)). "If you need consistency, use 2PC" is a weak answer for a senior role.

> **Answer:** 2PC **blocks**: locks are held across the network while waiting for every participant. The **coordinator is a single point of failure**: if it dies mid-commit, participants stay stuck holding locks. It hurts availability and latency, ties the services tightly together, and many modern technologies don't support it (REST APIs, most NoSQL databases, cloud brokers). I'd recommend a **saga plus the outbox**. And if three services truly need atomic consistency, question the design: they may belong in **one service** with one database.

---

### Q20. The UI showed Order placed, then the saga failed. How should the API and UI handle this?

*Tests: designing for eventual consistency.* A notification alone is only half the answer.

> **Answer:** Don't promise a final result before the saga finishes:
> - The API returns **`202 Accepted`** with the order in status `Pending` and a link to check it (`GET /orders/{id}`).
> - The UI shows "Order received, confirming..." and updates by polling or a push (SignalR / WebSocket).
> - It shows "Confirmed" **only when the saga completes**. On failure it shows "Cancelled, refund started" and sends an email/SMS.

```text
POST /orders            → 202 Accepted  { id: 42, status: "Pending" }
GET  /orders/42         → { status: "Confirmed" }  or  { status: "Cancelled", reason: "Out of stock" }
```

---

### Q21. How do you split a shared Order and Inventory database into two services safely?

*Tests: monolith-to-microservices migration.* "Take a backup" is good practice, but not a migration plan.

> **Answer:**
> 1. **Strangler Fig**: extract Inventory gradually behind its own API, while the monolith keeps working.
> 2. **Separate logically first**: give Inventory its own schema; remove cross-table joins and shared transactions.
> 3. Replace the single SQL transaction with a **saga**: create the order as `Pending` → reserve stock → confirm or cancel.
> 4. Use the **outbox** for events; during the transition keep data in sync (e.g. CDC, change data capture).
> 5. Use **feature flags** to switch between the old and new paths and roll back safely.
> 6. Migrate the data, switch traffic over, **then** physically split the database.
> 7. Add **monitoring and a reconciliation job** that finds orders and stock that don't match.

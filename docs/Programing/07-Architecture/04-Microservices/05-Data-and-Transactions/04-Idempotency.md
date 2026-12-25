# Idempotency

Up: [Data & Transactions](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First](#1-the-problem-first)
- [2. A Simple Analogy](#2-a-simple-analogy)
- [3. Naturally Idempotent vs Not](#3-naturally-idempotent-vs-not)
  - [HTTP methods](#http-methods)
  - [Operations in code](#operations-in-code)
- [4. Technique 1: Idempotency Key (for APIs)](#4-technique-1-idempotency-key-for-apis)
  - [Client side](#client-side)
  - [Server side (ASP.NET Core)](#server-side-aspnet-core)
  - [Details that matter](#details-that-matter)
- [5. Technique 2: Natural / Business Keys](#5-technique-2-natural--business-keys)
- [6. Technique 3: Idempotent Message Consumers](#6-technique-3-idempotent-message-consumers)
- [7. Technique 4: Design Operations as "Set" or "Check State First"](#7-technique-4-design-operations-as-set-or-check-state-first)
- [8. Which Technique When?](#8-which-technique-when)
- [9. Where It's Used in Real Projects](#9-where-its-used-in-real-projects)
- [10. Interview Questions](#10-interview-questions)
  - [Q1. What does idempotent mean?](#q1-what-does-idempotent-mean)
  - [Q2. Which HTTP methods are idempotent?](#q2-which-http-methods-are-idempotent)
  - [Q3. Why is idempotency important in microservices?](#q3-why-is-idempotency-important-in-microservices)
  - [Q4. How does an idempotency key work?](#q4-how-does-an-idempotency-key-work)
  - [Q5. Who generates the idempotency key, client or server?](#q5-who-generates-the-idempotency-key-client-or-server)
  - [Q6. How do you handle two identical requests arriving at the same time?](#q6-how-do-you-handle-two-identical-requests-arriving-at-the-same-time)
  - [Q7. Is DELETE really idempotent if the second call returns 404?](#q7-is-delete-really-idempotent-if-the-second-call-returns-404)
  - [Q8. What's the difference between idempotency and "exactly-once delivery"?](#q8-whats-the-difference-between-idempotency-and-exactly-once-delivery)
  - [Q9. How would you make "add ₹100 to wallet" idempotent?](#q9-how-would-you-make-add-100-to-wallet-idempotent)

## What Is This About?

An operation is **idempotent** if doing it **once or many times gives the same result**.

That sounds like a maths word, but it solves a very everyday problem. In distributed systems, **things get repeated** all the time:

- The user double-clicks "Pay Now".
- The mobile app loses network, doesn't get the response, and retries.
- A retry policy (Polly, HttpClient resilience) automatically re-sends a request after a timeout.
- A message broker delivers the same message twice ([Outbox](03-Outbox-Inbox-Pattern.md) gives *at-least-once* delivery).
- A [Saga](01-Distributed-Transactions-2PC-vs-Saga.md) retries a failed compensation.

If your "charge card" operation isn't idempotent, each repeat **charges the customer again**. Idempotency means you can safely retry without fear. It's what makes retries, sagas and messaging actually safe.

---

## 1. The Problem First

```text
Client ──POST /payments {₹500}──► Payment API ──► charges card ✅
Client ◄──── (response lost: network timeout) ────
Client: "No response… let me retry."
Client ──POST /payments {₹500}──► Payment API ──► charges card AGAIN ❌
```

The server did its job. The client did the right thing by retrying. **And the customer paid ₹1,000.** The fix isn't "don't retry"; it's "make the operation safe to repeat".

---

## 2. A Simple Analogy

**A lift (elevator) button is idempotent.** Press "5" once or ten times: the lift still goes to floor 5, once.

**A vending machine coin slot is not.** Insert a coin twice and you've paid twice.

Idempotency is about turning your "coin slot" operations into "lift button" operations.

---

## 3. Naturally Idempotent vs Not

### HTTP methods

| Method | Idempotent? | Why |
|---|---|---|
| `GET /orders/5` | ✅ Yes | Only reads |
| `PUT /orders/5 {status: "Shipped"}` | ✅ Yes | Sets a value; setting it again changes nothing |
| `DELETE /orders/5` | ✅ Yes | After the first delete, it's already gone (second call may return 404, but the **state** is the same) |
| `POST /orders` | ❌ No | Each call creates a **new** order |
| `PATCH /account {balance: +100}` | ❌ Usually no | "Add 100" twice = +200 |

### Operations in code

| Idempotent ✅ | Not idempotent ❌ |
|---|---|
| `SET status = 'Paid'` | `SET balance = balance - 500` |
| `UPSERT user WHERE id = 7` | `INSERT INTO payments ...` |
| "Reserve stock **for order #101**" | "Reduce stock by 1" |
| `x = 5` | `x++` |

**Lesson:** "Set to a value" is safe. "Change by an amount" or "create new" is not, unless you add protection.

---

## 4. Technique 1: Idempotency Key (for APIs)

The client generates a **unique key** for each logical action (not each attempt) and sends it in a header. The server remembers which keys it has already handled and returns the **saved result** on a repeat.

This is exactly how **Stripe**, **PayPal**, **Razorpay** and **Adyen** payment APIs work (`Idempotency-Key` header).

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Payment API
    participant DB as DB (IdempotencyKeys)

    C->>A: POST /payments (Idempotency-Key: abc-123)
    A->>DB: key abc-123 exists?
    DB-->>A: No
    A->>A: Charge card
    A->>DB: Save abc-123 + response
    A--xC: 201 Created (response lost)

    C->>A: POST /payments (Idempotency-Key: abc-123)  [retry]
    A->>DB: key abc-123 exists?
    DB-->>A: Yes, saved response
    A-->>C: 201 Created (same response, NO new charge)
```

### Client side

```csharp
var key = Guid.NewGuid().ToString();          // create ONCE per "Pay" click

var request = new HttpRequestMessage(HttpMethod.Post, "/payments")
{
    Content = JsonContent.Create(new { orderId = 101, amount = 500 })
};
request.Headers.Add("Idempotency-Key", key);

// Retries (by Polly or by hand) reuse the SAME key
var response = await _http.SendAsync(request);
```

### Server side (ASP.NET Core)

```csharp
app.MapPost("/payments", async (
    [FromHeader(Name = "Idempotency-Key")] string key,
    PaymentRequest req,
    PaymentsDb db) =>
{
    var existing = await db.IdempotencyKeys.FindAsync(key);
    if (existing is not null)
        return Results.Json(existing.ResponseBody, statusCode: existing.StatusCode);

    var payment = await _gateway.ChargeAsync(req.OrderId, req.Amount);

    db.IdempotencyKeys.Add(new IdempotencyRecord
    {
        Key          = key,                     // PRIMARY KEY → blocks concurrent duplicates
        StatusCode   = 201,
        ResponseBody = JsonSerializer.Serialize(payment),
        CreatedAt    = DateTime.UtcNow
    });
    await db.SaveChangesAsync();

    return Results.Created($"/payments/{payment.Id}", payment);
});
```

### Details that matter

| Detail | Why |
|---|---|
| Make the key column a **primary key / unique index** | Two identical requests arriving at the same millisecond: only one insert wins |
| Store the **response**, not just "seen" | The retry should get the same answer the first call got |
| Check the **request body matches** | Same key with a different amount is a client bug: return `422` |
| Handle "**in progress**" | If the first request is still running, the second should get `409 Conflict` or wait, not start a second charge |
| **Expire** old keys (e.g., 24 h) | Stripe keeps keys for 24 hours |

---

## 5. Technique 2: Natural / Business Keys

Often you don't need a separate key: the business data already has one.

```sql
-- Only one payment per order, ever
CREATE UNIQUE INDEX UX_Payments_OrderId ON Payments(OrderId);
```

```csharp
try
{
    db.Payments.Add(new Payment { OrderId = 101, Amount = 500 });
    await db.SaveChangesAsync();
}
catch (DbUpdateException ex) when (IsUniqueViolation(ex))
{
    // Already paid for order 101 → treat as success, return the existing payment
}
```

Real examples:

- **One payment per order** (`OrderId` unique).
- **One shipment per order line**.
- **One loyalty-points award per `OrderConfirmed` event**.

---

## 6. Technique 3: Idempotent Message Consumers

For messages, the "key" is the **MessageId**. Store it when you process the message (the [Inbox pattern](03-Outbox-Inbox-Pattern.md)), and skip messages you've already seen.

```csharp
public async Task Handle(Envelope<PaymentCompleted> msg)
{
    if (await _db.ProcessedMessages.AnyAsync(p => p.Id == msg.MessageId))
        return;                                        // duplicate

    var order = await _db.Orders.FindAsync(msg.Body.OrderId);
    order.Status = OrderStatus.Paid;                   // "set", not "change by"

    _db.ProcessedMessages.Add(new ProcessedMessage(msg.MessageId));
    await _db.SaveChangesAsync();                      // both in one transaction
}
```

---

## 7. Technique 4: Design Operations as "Set" or "Check State First"

Sometimes you can make the operation itself idempotent with no extra table.

```csharp
// ❌ Not idempotent
account.Balance -= 500;

// ✅ Idempotent: a state check guards the change
if (order.Status == OrderStatus.Pending)
{
    order.Status = OrderStatus.Paid;
    account.Balance -= 500;
}
// Second call: status is already Paid → nothing happens
```

Or use **optimistic concurrency** (a version / rowversion column) so a repeated update with an old version is rejected:

```sql
UPDATE Orders
SET Status = 'Paid', Version = Version + 1
WHERE Id = 101 AND Version = 3;     -- second attempt finds Version = 4 → 0 rows updated
```

---

## 8. Which Technique When?

| Situation | Use |
|---|---|
| Public API that creates something (payments, orders) | Idempotency-Key header |
| There's a natural "only one of these" rule | Unique constraint on the business key |
| Consuming messages from Kafka / RabbitMQ / Service Bus | Inbox / processed-message table |
| Status changes (Pending → Paid) | State check or optimistic concurrency |
| Saga steps and compensations | All steps and undo steps idempotent, keyed by saga/order ID |

---

## 9. Where It's Used in Real Projects

- **Payment gateways**: Stripe, Razorpay, PayPal and Adyen all accept an idempotency key so a retried "charge" never double-charges.
- **UPI / bank transfers**: every transaction has a unique transaction reference; the bank rejects a second request with the same reference.
- **Food delivery / ride apps**: "Place order" is retried on flaky mobile networks; the app sends the same request ID so only one order is created.
- **AWS APIs**: many (e.g., EC2 `RunInstances`) take a `ClientToken` so a retry doesn't launch extra servers.
- **Kafka consumers**: deduplicate by message key / offset because Kafka can redeliver after a rebalance.

---

## 10. Interview Questions

### Q1. What does idempotent mean?

> **Answer:** Performing the operation once or many times leaves the system in the same state. Example: `SET status = 'Paid'` is idempotent; `balance = balance - 500` is not.

---

### Q2. Which HTTP methods are idempotent?

> **Answer:** `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS` (and `TRACE`) are idempotent by definition. `POST` is not, and `PATCH` usually isn't.

| Idempotent | Not idempotent |
|---|---|
| GET, PUT, DELETE, HEAD, OPTIONS | POST, (usually) PATCH |

---

### Q3. Why is idempotency important in microservices?

> **Answer:** Because retries and duplicate messages are normal: network timeouts, client retries, at-least-once message delivery, saga retries. Without idempotency, each repeat can create duplicate orders or double charges.

---

### Q4. How does an idempotency key work?

> **Answer:** The client creates a unique key per logical operation and sends it with every attempt. The server stores the key with the result of the first successful attempt. When the same key arrives again, the server returns the stored result instead of running the operation again.

---

### Q5. Who generates the idempotency key, client or server?

> **Answer:** The **client**, because only the client knows that two requests are attempts of the *same* action. If the server generated it, a retry would look like a brand new request.

---

### Q6. How do you handle two identical requests arriving at the same time?

> **Answer:** Rely on a database **unique constraint** on the key (or take a lock). Only one insert wins; the other gets a unique-violation error and either waits for and returns the first result or returns `409 Conflict`.

---

### Q7. Is DELETE really idempotent if the second call returns 404?

> **Answer:** Yes. Idempotency is about the **server state**, not the response code. After one or many deletes, the resource is gone either way.

---

### Q8. What's the difference between idempotency and "exactly-once delivery"?

> **Answer:** Exactly-once *delivery* across a network is practically impossible. Systems deliver **at least once** and make the consumer **idempotent**, which gives an exactly-once **effect**.

---

### Q9. How would you make "add ₹100 to wallet" idempotent?

> **Answer:** Attach a unique transaction ID to the request, and store each applied transaction in a table with that ID as the primary key, in the same DB transaction as the balance update. A repeat with the same ID fails the unique check and is ignored.

```sql
BEGIN TRAN;
INSERT INTO WalletTransactions(TxnId, WalletId, Amount) VALUES ('txn-77', 9, 100);  -- fails if repeated
UPDATE Wallets SET Balance = Balance + 100 WHERE Id = 9;
COMMIT;
```

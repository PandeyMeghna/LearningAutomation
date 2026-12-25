# Saga: Choreography vs Orchestration

Up: [Data & Transactions](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. A Simple Analogy](#1-a-simple-analogy)
- [2. The Running Example](#2-the-running-example)
- [3. Choreography (Event-Driven)](#3-choreography-event-driven)
  - [Happy path](#happy-path)
  - [Failure path (no stock)](#failure-path-no-stock)
  - [What the code looks like](#what-the-code-looks-like)
  - [Pros and cons](#pros-and-cons)
  - [Where choreography is used](#where-choreography-is-used)
- [4. Orchestration (Command-Driven)](#4-orchestration-command-driven)
  - [Happy path and failure in one picture](#happy-path-and-failure-in-one-picture)
  - [The orchestrator is a state machine](#the-orchestrator-is-a-state-machine)
  - [What the code looks like](#what-the-code-looks-like-1)
  - [Pros and cons](#pros-and-cons-1)
  - [Where orchestration is used](#where-orchestration-is-used)
- [5. Side by Side](#5-side-by-side)
  - [How to choose](#how-to-choose)
  - [Simple rule](#simple-rule)
  - [Which one is used mostly in real production?](#which-one-is-used-mostly-in-real-production)
- [6. Interview Questions](#6-interview-questions)
  - [Q1. What is the difference between choreography and orchestration?](#q1-what-is-the-difference-between-choreography-and-orchestration)
  - [Q2. When would you choose choreography?](#q2-when-would-you-choose-choreography)
  - [Q3. When would you choose orchestration?](#q3-when-would-you-choose-orchestration)
  - [Q4. What are the risks of choreography as the system grows?](#q4-what-are-the-risks-of-choreography-as-the-system-grows)
  - [Q5. Isn't the orchestrator a single point of failure?](#q5-isnt-the-orchestrator-a-single-point-of-failure)
  - [Q6. How does an orchestrator handle a service that never replies?](#q6-how-does-an-orchestrator-handle-a-service-that-never-replies)
  - [Q7. Events vs commands: what's the difference?](#q7-events-vs-commands-whats-the-difference)
  - [Q8. Name some tools for orchestrated sagas in .NET.](#q8-name-some-tools-for-orchestrated-sagas-in-net)
  - [Q9. How do you trace a choreographed saga?](#q9-how-do-you-trace-a-choreographed-saga)
  - [Q10. Which style is used more in real production systems?](#q10-which-style-is-used-more-in-real-production-systems)

## What Is This About?

A [Saga](01-Distributed-Transactions-2PC-vs-Saga.md) is a business process split into steps across services: create order → charge payment → reserve stock → ship. Each step runs its own local transaction, and failed steps trigger compensations (refund, release stock).

That leaves one practical question: **who decides what happens next?**

| Style | Who is in charge | One-line idea |
|---|---|---|
| **Choreography** | Nobody. Each service reacts to events. | "When I hear *PaymentCompleted*, I reserve stock." |
| **Orchestration** | One central **orchestrator** service. | "Orchestrator tells Payment: charge. Then tells Inventory: reserve." |

Both give you the same end result. They differ in **where the workflow logic lives**, how easy it is to understand, and how tightly the services depend on each other.

---

## 1. A Simple Analogy

**Choreography = a dance troupe without a leader.**
Every dancer knows: "When the music hits this beat and my partner spins, I step left." No one gives orders. It looks great when everyone knows their part, but it's hard for an outsider to see the whole routine, and changing it means teaching every dancer.

**Orchestration = an orchestra with a conductor.**
The musicians just play when the conductor points at them. The conductor holds the whole score. It's easy to see and change the plan, but the conductor is now an important (and busy) person.

---

## 2. The Running Example

Order checkout with these steps and compensations:

| Step | Service | Do | Undo |
|---|---|---|---|
| 1 | Order | Create order (Pending) | Cancel order |
| 2 | Payment | Charge card | Refund |
| 3 | Inventory | Reserve stock | Release stock |
| 4 | Order | Mark Confirmed | — |

---

## 3. Choreography (Event-Driven)

Each service **publishes an event** after its step, and other services **subscribe** to the events they care about. Messages go through a broker such as Kafka, RabbitMQ, Azure Service Bus or AWS SNS/SQS.

### Happy path

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant P as Payment Service
    participant I as Inventory Service

    O->>B: OrderCreated
    B->>P: OrderCreated
    P->>B: PaymentCompleted
    B->>I: PaymentCompleted
    I->>B: StockReserved
    B->>O: StockReserved
    O->>O: Mark order Confirmed
```

### Failure path (no stock)

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant P as Payment Service
    participant I as Inventory Service

    I->>B: StockReservationFailed
    B->>P: StockReservationFailed
    P->>P: Refund
    P->>B: PaymentRefunded
    B->>O: PaymentRefunded
    O->>O: Mark order Cancelled
```

### What the code looks like

Each service only knows **which events it listens to** and **which events it publishes**:

```csharp
// Payment Service
public class OrderCreatedHandler : IHandle<OrderCreated>
{
    public async Task Handle(OrderCreated evt)
    {
        var ok = await _gateway.ChargeAsync(evt.CustomerId, evt.Total);

        if (ok) await _bus.Publish(new PaymentCompleted(evt.OrderId));
        else    await _bus.Publish(new PaymentFailed(evt.OrderId));
    }
}

// Payment Service also listens for failures further down the line
public class StockFailedHandler : IHandle<StockReservationFailed>
{
    public async Task Handle(StockReservationFailed evt)
    {
        await _gateway.RefundAsync(evt.OrderId);
        await _bus.Publish(new PaymentRefunded(evt.OrderId));
    }
}
```

### Pros and cons

| ✅ Good | ❌ Not so good |
|---|---|
| Simple to start with, no extra service | The workflow is **spread across many services**; nobody can read it in one place |
| Loose coupling: services don't call each other directly | Hard to answer "Where is order #123 stuck?" |
| No single point of failure | Risk of **cyclic dependencies** (A listens to B, B listens to A) |
| Easy to add a new listener (e.g. Analytics hears `OrderCreated`) | Adding or reordering steps means changing several services |
| | Testing the full flow needs all services running |

### Where choreography is used

- **Simple flows with 2–4 steps**, such as "user signed up" → send welcome email, create loyalty account, add to CRM.
- **Notification fan-out**: one `OrderShipped` event triggers SMS, email, push notification and analytics, each owned by a different team.
- Companies with strong event-driven cultures (e.g. Kafka-heavy platforms) where teams publish domain events and others react.

---

## 4. Orchestration (Command-Driven)

A dedicated **orchestrator** (sometimes called a *saga coordinator* or *process manager*) holds the workflow. It sends **commands** ("ChargePayment") to services and waits for their **replies** ("PaymentCompleted"). It stores the saga's current state in its own database so it can continue after a crash.

### Happy path and failure in one picture

```mermaid
sequenceDiagram
    participant S as Order Saga (Orchestrator)
    participant P as Payment Service
    participant I as Inventory Service
    participant O as Order Service

    S->>P: ChargePayment
    P-->>S: PaymentCompleted
    S->>I: ReserveStock
    I-->>S: StockReservationFailed
    Note over S: Decides to compensate
    S->>P: RefundPayment
    P-->>S: PaymentRefunded
    S->>O: CancelOrder
```

### The orchestrator is a state machine

```mermaid
stateDiagram-v2
    [*] --> PaymentPending
    PaymentPending --> StockPending: PaymentCompleted
    PaymentPending --> Cancelled: PaymentFailed
    StockPending --> Confirmed: StockReserved
    StockPending --> Refunding: StockReservationFailed
    Refunding --> Cancelled: PaymentRefunded
    Confirmed --> [*]
    Cancelled --> [*]
```

### What the code looks like

The whole flow lives in **one class**. Here it's a simplified version; libraries such as **MassTransit** (state machine sagas), **NServiceBus** (sagas), **Temporal**, **Azure Durable Functions**, **AWS Step Functions** and **Camunda** give you this with persistence and retries built in.

```csharp
public class OrderSaga
{
    public Guid OrderId { get; set; }
    public string State { get; set; } = "PaymentPending";   // saved in the saga DB

    public async Task Start(OrderCreated evt)
    {
        OrderId = evt.OrderId;
        await _bus.Send(new ChargePayment(OrderId, evt.Total));
    }

    public async Task Handle(PaymentCompleted _)
    {
        State = "StockPending";
        await _bus.Send(new ReserveStock(OrderId));
    }

    public async Task Handle(StockReserved _)
    {
        State = "Confirmed";
        await _bus.Send(new ConfirmOrder(OrderId));
    }

    public async Task Handle(StockReservationFailed _)
    {
        State = "Refunding";
        await _bus.Send(new RefundPayment(OrderId));
    }

    public async Task Handle(PaymentRefunded _)
    {
        State = "Cancelled";
        await _bus.Send(new CancelOrder(OrderId));
    }
}
```

The Payment and Inventory services become simple: they receive a command, do it, and reply. They don't need to know about each other.

A Durable Functions version reads almost like normal code:

```csharp
[Function(nameof(OrderOrchestrator))]
public static async Task Run([OrchestrationTrigger] TaskOrchestrationContext ctx)
{
    var order = ctx.GetInput<Order>();

    await ctx.CallActivityAsync("ChargePayment", order);
    try
    {
        await ctx.CallActivityAsync("ReserveStock", order);
    }
    catch (TaskFailedException)
    {
        await ctx.CallActivityAsync("RefundPayment", order);
        await ctx.CallActivityAsync("CancelOrder", order);
        return;
    }
    await ctx.CallActivityAsync("ConfirmOrder", order);
}
```

### Pros and cons

| ✅ Good | ❌ Not so good |
|---|---|
| The **whole workflow is in one place**: easy to read, change and test | One more service to build, deploy and keep running |
| Easy to see the current state of every order ("stuck in StockPending") | Risk of putting too much business logic in the orchestrator ("god service") |
| No cyclic dependencies; services only talk to the orchestrator | Services are coupled to the orchestrator's commands |
| Timeouts and retries are handled centrally ("if no payment reply in 5 min, cancel") | The orchestrator must be highly available and persist its state |

### Where orchestration is used

- **Long, complex business flows**: loan approval, insurance claims, employee onboarding, order fulfilment with 6+ steps.
- **Uber** built Cadence (now Temporal) to orchestrate trips and payments; **Netflix** built Conductor for media-processing workflows.
- **Payment processing** where you need clear audit of each step and timeouts.
- Any flow where the business asks "show me where each request is right now".

---

## 5. Side by Side

| | Choreography | Orchestration |
|---|---|---|
| Who decides the next step | Each service, by reacting to events | The orchestrator |
| Messages | Events ("X happened") | Commands ("do X") + replies |
| Workflow visible in | Many services (scattered) | One class / one definition |
| Coupling | Very loose | Services coupled to the orchestrator |
| Single point of failure | None | The orchestrator (must be made reliable) |
| Adding a step | Change several services | Change the orchestrator |
| Monitoring "where is order #123?" | Hard; needs tracing | Easy; read saga state |
| Best for | Few steps, simple flows | Many steps, complex rules, timeouts |
| Tools | Kafka, RabbitMQ, Service Bus, SNS/SQS | MassTransit, NServiceBus, Temporal, Durable Functions, Step Functions, Camunda |

### How to choose

```mermaid
flowchart TD
    A[New saga] --> B{More than ~4 steps, or branching rules / timeouts?}
    B -->|Yes| O[Orchestration]
    B -->|No| C{Does the business need to see each request's status?}
    C -->|Yes| O
    C -->|No| CH[Choreography]
```

> **Real life is often a mix.** The core checkout flow is orchestrated, and side effects (emails, analytics, loyalty points) simply listen to events like `OrderConfirmed` using choreography.

### Simple rule

- **Choreography** fits **short, simple flows** (about 2–4 steps) where teams want to stay independent. Examples: "user signed up → send welcome email, create wallet, add to CRM", or fanning one event out to email, SMS and analytics.
- **Orchestration** fits **core business flows** with many steps, branches, timeouts, retries or human approvals, and anywhere the business asks "show me the status of each request". Examples: checkout, payments, loan approval, onboarding.

### Which one is used mostly in real production?

This is from industry practice and the tools teams choose, not from a survey that counts it.

**Most production systems use both**, but **orchestration is the usual choice for the important, money-related flows**:

- **Orchestration** runs core flows like checkout, payments, bookings and approvals, because teams need to see, debug and audit them. That's why orchestration tools are so widely used: Uber's Cadence/Temporal, Netflix Conductor, AWS Step Functions, Azure Durable Functions, Camunda, and in .NET, MassTransit and NServiceBus sagas.
- **Choreography** sits around the edges for side effects. Once the orchestrated checkout publishes `OrderConfirmed`, email, SMS, loyalty points and analytics each just listen to it.

```mermaid
flowchart LR
    subgraph Orchestrated core flow
        O[Order Saga<br/>Orchestrator] --> P[Payment]
        O --> I[Inventory]
        O --> S[Shipping]
    end
    O -->|publishes OrderConfirmed| B[(Broker)]
    subgraph Choreographed side effects
        B --> E[Email]
        B --> M[SMS]
        B --> L[Loyalty points]
        B --> A[Analytics]
    end
```

Many teams **start with choreography** because it's quick to build. They **move the main flow to orchestration** once it grows past a few steps, when nobody can tell any more which event triggers what (often called "event spaghetti").

> **In one line:** use orchestration for the main business flow and choreography for the reactions around it.

---

## 6. Interview Questions

### Q1. What is the difference between choreography and orchestration?

> **Answer:** In **choreography**, services react to each other's events and there's no central controller. In **orchestration**, a central orchestrator sends commands to each service and decides the next step based on their replies.

---

### Q2. When would you choose choreography?

> **Answer:** When the flow is short (2–4 steps), stable, and the teams want maximum independence. Example: `UserRegistered` → send welcome email, create a wallet, add to the mailing list.

---

### Q3. When would you choose orchestration?

> **Answer:** When the flow is long, has branches, timeouts or human approval steps, or when you need to track the status of each instance. Example: loan approval, multi-step order fulfilment.

---

### Q4. What are the risks of choreography as the system grows?

> **Answer:** The workflow becomes invisible (spread across services), it's hard to debug where a request is stuck, cyclic event dependencies can appear, and changing the order of steps means updating several services. This is sometimes called "event spaghetti".

---

### Q5. Isn't the orchestrator a single point of failure?

> **Answer:** It can be, so you run several instances and **persist saga state** in a database. If an instance crashes, another one loads the saga state and continues from the last step. Tools like Temporal and Durable Functions do this for you.

---

### Q6. How does an orchestrator handle a service that never replies?

> **Answer:** It sets a **timeout** when it sends a command. If the reply doesn't arrive in time, it retries the command or starts compensation (e.g., "no payment confirmation in 10 minutes → cancel order").

---

### Q7. Events vs commands: what's the difference?

| | Event | Command |
|---|---|---|
| Meaning | Something **happened** | Please **do** something |
| Naming | Past tense: `PaymentCompleted` | Imperative: `ChargePayment` |
| Receivers | Zero or many | Exactly one |
| Used mostly in | Choreography | Orchestration |

---

### Q8. Name some tools for orchestrated sagas in .NET.

> **Answer:** MassTransit state machine sagas, NServiceBus sagas, Azure Durable Functions, Temporal (.NET SDK), Dapr Workflows, and AWS Step Functions.

---

### Q9. How do you trace a choreographed saga?

> **Answer:** Put a **correlation ID** (usually the order or saga ID) in every message, and use distributed tracing (OpenTelemetry + Jaeger / Zipkin / Application Insights) so all steps show up in one trace.

---

### Q10. Which style is used more in real production systems?

> **Answer:** Usually **both**. **Orchestration** is the common choice for the core, money-related flows (checkout, payments, bookings, approvals) because they need visibility, timeouts and auditing; tools like Temporal, Step Functions, Durable Functions, Camunda and MassTransit/NServiceBus sagas are built for this. **Choreography** is used for side effects that react to the core flow's events (emails, SMS, loyalty, analytics). Teams often start with choreography and move the main flow to orchestration as it grows.

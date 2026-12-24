# Azure Functions: Triggers, Bindings, Hosting Plans and Durable Functions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What Azure Functions Is and When to Use It](#1-what-azure-functions-is-and-when-to-use-it)
- [2. Triggers and Bindings](#2-triggers-and-bindings)
- [3. The .NET Isolated Worker Model](#3-the-net-isolated-worker-model)
- [4. Hosting Plans, Scaling and Cold Starts](#4-hosting-plans-scaling-and-cold-starts)
- [5. Reliability: Retries, Poison Messages and Idempotency](#5-reliability-retries-poison-messages-and-idempotency)
- [6. Durable Functions: Stateful Workflows](#6-durable-functions-stateful-workflows)
- [7. Configuration, Identity, Networking and Monitoring](#7-configuration-identity-networking-and-monitoring)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

**Azure Functions** is Azure's serverless compute service: you write small pieces of code (**functions**) that run in response to **events** - an HTTP request, a message on a queue, a new blob, a timer - and Azure handles servers, scaling and (on some plans) billing per execution. In the CPS, Functions do all the **background work**: process submitted cases, scan and classify documents, send notifications and run nightly clean-ups.

This note covers triggers and bindings, the modern **.NET isolated worker model**, hosting plans (**Flex Consumption**, **Premium**, **Dedicated**), scaling and cold starts, production reliability (retries, poison messages, idempotency) and **Durable Functions** for long-running stateful workflows such as "wait for a supervisor's approval for up to 5 days".

> **Remember:** A function = **one trigger** + optional **input/output bindings** + your code. Use the **isolated worker model** (the in-process model reached end of support in November 2026). Assume every message can be delivered **more than once** - make handlers **idempotent**.

**Before you read this:** [06 - App Service](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md) (plans, settings), [03 - Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md); async/await in C# ([01-CSharp/05-Async-and-Multithreading](../../01-CSharp/05-Async-and-Multithreading/README.md)). Service Bus basics help ([13](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md)).

---

## 1. What Azure Functions Is and When to Use It

### 🧭 In a Nutshell

A **Function App** is the deployment and scaling unit; it contains one or more **functions**. Each function has exactly one **trigger** (what starts it). The Functions **host** (runtime) listens to event sources, scales instances, and calls your code.

### 🎯 Why Do We Need It?

| Problem | Functions answer |
|---|---|
| Background work blocks API requests | Move it to a queue-triggered function |
| Bursty load (10 docs at night, 50,000 on deadline day) | Event-driven scale-out, scale to zero |
| Glue code between services ("when a blob arrives, do X") | Triggers + bindings remove boilerplate |
| Scheduled jobs (nightly cleanup) | Timer trigger with CRON |

### 🌍 Real-Life Analogy

Functions are like **on-call specialists**: nobody sits in the office waiting (no idle servers); when the phone rings (event), a specialist appears, does the job and leaves. On a busy day, the agency sends many specialists at once (scale-out).

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    ES["Event source<br/>(Service Bus, Blob, HTTP, Timer)"] --> SC["Scale controller<br/>watches queue length / event rate"]
    SC -->|add/remove instances| H1["Instance 1: Functions host + .NET worker"]
    SC --> H2["Instance 2"]
    ES --> H1 & H2
    H1 --> OUT["Output bindings / SDK calls<br/>(SQL, Cosmos, Blob, Service Bus)"]
```

- The **scale controller** monitors trigger sources (e.g. Service Bus queue length) and adds instances; each instance processes several events concurrently.
- Functions need a **storage account** (`AzureWebJobsStorage`) for internal state: trigger leases, timer locks, Durable Functions state, keys.

### 🔑 Key Takeaways

- Functions = event-driven code with automatic scaling. Ideal for background processing, integration and scheduled tasks; not for long-lived, steady HTTP APIs with complex middleware needs (use App Service/Container Apps).

---

## 2. Triggers and Bindings

### 🧭 In a Nutshell

- **Trigger:** the event that starts the function (exactly one per function).
- **Input binding:** declaratively reads data (e.g. a blob) and passes it as a parameter.
- **Output binding:** declaratively writes data (e.g. a message to a queue) from the return value.

| Trigger | Fires when | CPS use |
|---|---|---|
| HTTP | HTTP request | Small webhook endpoints, Durable starters |
| Timer | CRON schedule | Nightly purge of expired drafts |
| Service Bus | Message in queue/subscription | Process `CaseSubmitted` |
| Storage Queue | Message in a storage queue | Simple internal jobs |
| Blob | Blob created/updated (prefer **Event Grid-based** blob trigger) | Scan uploaded documents |
| Event Grid | Event Grid event pushed | React to blob created, resource events |
| Event Hubs | Batches of events from partitions | High-volume telemetry |
| Cosmos DB | Change feed changes | Update read models / search index |
| Durable (orchestration/activity/entity) | Durable Functions | Approval workflows |

### 🎯 Why Do We Need It?

Bindings remove repetitive client code (connect, read, write, dispose). For **complex logic** (transactions, custom retries, conditional writes), use the **Azure SDK clients via DI** instead - both styles are common in production.

### ⚙️ How It Actually Works

- Triggers/bindings come from **extension packages** (e.g. `Microsoft.Azure.Functions.Worker.Extensions.ServiceBus`).
- The `Connection` property names a **configuration prefix**. For identity-based connections you set `<prefix>__fullyQualifiedNamespace` (Service Bus/Event Hubs) or `<prefix>__serviceUri`/`__blobServiceUri` (Storage) instead of a connection string.
- **Blob trigger:** the classic polling-based trigger can be delayed on Consumption; use `Source = BlobTriggerSource.EventGrid` for low latency and reliability.

### 💻 Practical Implementation

**Simple - HTTP and timer:**

```csharp
public class Basics(ILogger<Basics> logger)
{
    [Function("Ping")]
    public IActionResult Ping([HttpTrigger(AuthorizationLevel.Function, "get")] HttpRequest req)
        => new OkObjectResult(new { status = "ok", at = DateTime.UtcNow });
    // Output (GET /api/Ping?code=...): {"status":"ok","at":"2026-12-24T10:00:00Z"}

    [Function("PurgeExpiredDrafts")]
    public void Purge([TimerTrigger("0 0 2 * * *")] TimerInfo timer)   // every day at 02:00 UTC (6-field CRON incl. seconds)
        => logger.LogInformation("Purge started. Next run: {Next}", timer.ScheduleStatus?.Next);
}
```

**Service Bus trigger with an output binding (identity-based connection):**

```csharp
public class CaseSubmittedFunction(ILogger<CaseSubmittedFunction> logger)
{
    [Function(nameof(CaseSubmittedFunction))]
    [ServiceBusOutput("case-notifications", Connection = "ServiceBus")]
    public NotificationRequested Run(
        [ServiceBusTrigger("case-submitted", Connection = "ServiceBus")] CaseSubmitted message)
    {
        logger.LogInformation("Processing case {CaseId}", message.CaseId);
        return new NotificationRequested(message.CaseId, message.ApplicantEmail, "CaseReceived");
    }
}

public record CaseSubmitted(string CaseId, string ApplicantEmail, DateTimeOffset SubmittedAt);
public record NotificationRequested(string CaseId, string To, string Template);
```

```json
// local.settings.json (never commit real values) - identity-based connection
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "ServiceBus__fullyQualifiedNamespace": "sb-cps-dev-weu.servicebus.windows.net"
  }
}
```

### 🔑 Key Takeaways

- One trigger per function; bindings for simple I/O, SDK clients for complex logic.
- Prefer **identity-based connections** (`__fullyQualifiedNamespace`) over connection strings.

---

## 3. The .NET Isolated Worker Model

### 🧭 In a Nutshell

In the **isolated worker model**, your function code runs in a **separate .NET process** from the Functions host, communicating via gRPC. You own `Program.cs`, choose any supported .NET version (.NET 8, 9, 10, and .NET Framework 4.8), use normal DI/middleware, and use the same patterns as ASP.NET Core. The older **in-process** model (code loaded into the host process) reached **end of support on 10 November 2026** - migrate any remaining in-process apps.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    HOST["Functions host process<br/>(triggers, scaling, bindings)"] <-- gRPC --> W["Your .NET worker process<br/>Program.cs, DI, middleware, functions"]
```

- **ASP.NET Core integration** (`ConfigureFunctionsWebApplication`) lets HTTP functions use `HttpRequest`/`IActionResult`.
- **Middleware** (`IFunctionsWorkerMiddleware`) for cross-cutting concerns: correlation, exception handling, auth checks.

### 💻 Practical Implementation

```csharp
// Program.cs
using Azure.Identity;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.Azure;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);
builder.ConfigureFunctionsWebApplication();

builder.Services
    .AddApplicationInsightsTelemetryWorkerService()
    .ConfigureFunctionsApplicationInsights();

builder.Services.AddAzureClients(c =>
{
    c.UseCredential(new DefaultAzureCredential());
    c.AddBlobServiceClient(new Uri(builder.Configuration["Storage:BlobEndpoint"]!));
});
builder.Services.AddDbContext<CasesDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Cases"),
                   sql => sql.EnableRetryOnFailure()));

builder.Build().Run();
```

### 🔑 Key Takeaways

- New .NET functions = **isolated worker**, with normal DI, middleware and modern .NET.

---

## 4. Hosting Plans, Scaling and Cold Starts

### 🧭 In a Nutshell

| Plan | Scaling | Scale to zero | VNet integration | Max execution time | Billing |
|---|---|---|---|---|---|
| **Flex Consumption** (recommended serverless) | Fast, per-function event-driven, up to 1,000 instances | ✅ (optional always-ready instances) | ✅ | Default 30 min, configurable (no hard cap) | Per execution + memory-time; always-ready baseline |
| Consumption (legacy, Windows; Linux Consumption is being phased out for new features) | Event-driven, up to 200 (Windows) | ✅ | ❌ | 5 min default, 10 max | Per execution + GB-s |
| **Premium (Elastic Premium EP1-EP3)** | Event-driven with **pre-warmed** instances | ❌ (min 1) | ✅ | Default 30 min, can be unbounded | Per instance-hour |
| **Dedicated (App Service plan)** | Manual/autoscale like App Service | ❌ | ✅ | Unbounded (Always On) | Plan cost |
| Container Apps hosting | KEDA-based | ✅ | ✅ | - | Container Apps pricing |

> HTTP-triggered functions still have the ~230-second front-end request limit regardless of plan - use the async pattern (Durable Functions or queue + status endpoint) for longer work.

### 🎯 Why Do We Need It?

The plan decides **cost model, latency, network access and limits**. Private networking (required in most enterprises) rules out legacy Consumption.

### ⚙️ How It Actually Works

- **Cold start:** when scaled to zero, the first event must allocate an instance, start the host and your worker, and JIT your code - typically a few hundred ms to several seconds for .NET. Mitigations: Flex Consumption **always-ready instances**, Premium pre-warmed instances, lighter startup, ReadyToRun.
- **Concurrency:** each instance processes multiple messages in parallel (`maxConcurrentCalls` for Service Bus, `batchSize` for Storage queues). **Total concurrency = instances × per-instance concurrency** - that's what hits your database.
- **Limit scale-out** when a downstream system can't keep up (`maximumInstanceCount` on Flex, `functionAppScaleLimit` on Premium/Consumption).

### 🏭 Real Production Example

`func-cps-processor-prod` runs on **Flex Consumption** with VNet integration (to reach private SQL/Service Bus/Cosmos), 2 always-ready instances for the Service Bus trigger group (no cold start for normal traffic), max 40 instances, `maxConcurrentCalls: 8`.

**Failure example - scaling overloads the database:** on deadline day, 40 instances × 16 concurrent messages = 640 concurrent SQL operations. Azure SQL hit its worker limit (error 10928), causing timeouts and retries → even more load. Fix: reduce `maxConcurrentCalls` to 8 and max instances to 25, add `EnableRetryOnFailure`, and SQL scale-up during the peak. Lesson: **cap serverless concurrency to what downstream can handle**; queues absorb the burst (queue-based load leveling).

### 💻 Practical Implementation

```bash
az functionapp create -g rg-cps-prod-weu -n func-cps-processor-prod \
  --storage-account stcpsfuncprodweu --flexconsumption-location westeurope \
  --runtime dotnet-isolated --runtime-version 8.0 \
  --assign-identity <uami-resource-id>
az functionapp scale config set -g rg-cps-prod-weu -n func-cps-processor-prod --maximum-instance-count 25
```

```json
// host.json
{
  "version": "2.0",
  "extensions": {
    "serviceBus": {
      "maxConcurrentCalls": 8,
      "autoCompleteMessages": true,
      "maxAutoLockRenewalDuration": "00:05:00"
    }
  },
  "logging": {
    "logLevel": { "default": "Information", "Host.Results": "Error", "Function": "Information" },
    "applicationInsights": { "samplingSettings": { "isEnabled": true, "excludedTypes": "Request;Exception" } }
  }
}
```

### 🔑 Key Takeaways

- New serverless apps: **Flex Consumption**. Need constant warm capacity: Premium. Already have a plan with spare capacity: Dedicated.
- Concurrency = instances × per-instance concurrency - cap it to protect downstream services.

---

## 5. Reliability: Retries, Poison Messages and Idempotency

### 🧭 In a Nutshell

- **At-least-once delivery:** queue/stream triggers can deliver the same message **more than once** (a crash after processing but before completion, a lock expiring, a retry).
- **Retries:** if your function throws, Service Bus **abandons** the message and redelivers it until `MaxDeliveryCount` (default 10), then moves it to the **dead-letter queue (DLQ)**. Storage queues move it to `<queue>-poison` after 5 attempts. Event Hubs/timer/Cosmos triggers don't redeliver automatically - use **function retry policies** (`[ExponentialBackoffRetry]`) or handle errors yourself.
- **Idempotency:** processing the same message twice must produce the same result as processing it once.

### 🎯 Why Do We Need It?

Without idempotency, duplicates cause double emails, double payments or duplicate database rows. Without DLQ monitoring, failed cases silently disappear from the workflow.

### 🌍 Real-Life Analogy

A postman who isn't sure you received a registered letter will **deliver it again**. Your mailbox must recognize "I already have letter #4711" and not pay the invoice twice.

### ⚙️ How It Actually Works

```mermaid
flowchart TD
    M[Message delivered] --> F{Function succeeds?}
    F -- yes --> C[Complete → removed from queue]
    F -- no / throws --> A[Abandon → DeliveryCount++]
    A --> D{DeliveryCount >= MaxDeliveryCount?}
    D -- no --> M
    D -- yes --> DLQ[Dead-letter queue]
    DLQ --> AL[Alert + investigate + resubmit]
```

Idempotency techniques:
- **Natural keys / upserts:** `MERGE` or unique constraint on `(CaseId, Step)`.
- **Processed-message table:** store `MessageId`; skip if already present (in the same transaction as the work).
- **Idempotency keys** to external APIs (many payment/email APIs accept them).
- **Service Bus duplicate detection** removes duplicate *sends* within a time window, but does **not** protect against duplicate *processing*.

### 🏭 Real Production Example

```csharp
public class SendCaseReceivedEmail(CasesDbContext db, IEmailSender email, ILogger<SendCaseReceivedEmail> logger)
{
    [Function(nameof(SendCaseReceivedEmail))]
    public async Task Run(
        [ServiceBusTrigger("case-notifications", Connection = "ServiceBus")] ServiceBusReceivedMessage msg,
        CancellationToken ct)
    {
        var request = msg.Body.ToObjectFromJson<NotificationRequested>()!;

        // Idempotency: unique index on ProcessedMessages.MessageId
        if (await db.ProcessedMessages.AnyAsync(p => p.MessageId == msg.MessageId, ct))
        {
            logger.LogInformation("Duplicate message {MessageId} skipped", msg.MessageId);
            return;
        }

        await email.SendAsync(request.To, request.Template, idempotencyKey: msg.MessageId, ct);
        db.ProcessedMessages.Add(new ProcessedMessage(msg.MessageId, DateTime.UtcNow));
        await db.SaveChangesAsync(ct);
    }
}
```

**Failure:** a bug in the template engine threw for cases with non-ASCII names. After 10 attempts, ~300 messages landed in the DLQ. An alert on **dead-lettered message count > 0** fired; the team fixed the bug, deployed, and **resubmitted** DLQ messages with Service Bus Explorer (Portal) / a small resubmit tool. Because the handler was idempotent, resubmitting everything was safe.

### 🔑 Key Takeaways

- Expect duplicates; make every handler idempotent.
- Monitor and alert on **DLQ / poison queues**; have a resubmit procedure.

---

## 6. Durable Functions: Stateful Workflows

### 🧭 In a Nutshell

**Durable Functions** is an extension that lets you write **long-running, stateful workflows** as normal C# code:

- **Orchestrator function:** defines the workflow (calls activities, waits for events/timers). Its state is checkpointed automatically.
- **Activity function:** does the actual work (I/O, calculations).
- **Entity function:** a small stateful object (e.g. a counter per case).
- **Client function:** starts/queries/terminates orchestrations.

### 🎯 Why Do We Need It?

Workflows like "validate documents in parallel, then wait up to 5 days for supervisor approval, escalate if no answer, then notify" would otherwise need many queues, state tables and timers glued together by hand.

### 🌍 Real-Life Analogy

An orchestrator is a **project manager with a notebook**: assigns tasks to workers (activities), writes down each result in the notebook, goes home (unloads from memory) while waiting, and the next morning reads the notebook to continue exactly where they stopped.

### ⚙️ How It Actually Works

- **Event sourcing + replay:** every action's result is stored in a history (Azure Storage tables/queues by default; alternatives: **Durable Task Scheduler** managed backend, MSSQL, Netherite). When an orchestrator resumes, it **replays** from the start, using recorded results instead of re-executing activities.
- Therefore **orchestrator code must be deterministic**: no `DateTime.UtcNow` (use `context.CurrentUtcDateTime`), no `Guid.NewGuid()` (use `context.NewGuid()`), no direct I/O, no `Task.Delay` (use `context.CreateTimer`), no random numbers, no non-durable async APIs.

**Common patterns:**

| Pattern | Example |
|---|---|
| Function chaining | Validate → Enrich → Store |
| Fan-out / fan-in | Scan 20 documents in parallel, wait for all |
| Async HTTP API | Start a long job, return 202 + status URL |
| Monitor | Poll an external system until done |
| Human interaction | Wait for approval event with a timeout |
| Aggregator (entities) | Count documents per case |

### 🏭 Real Production Example: Case Review Workflow

```mermaid
sequenceDiagram
    participant API as Case API
    participant C as Client function
    participant O as Orchestrator
    participant A as Activities
    participant S as Supervisor (UI)
    API->>C: Start review (caseId)
    C->>O: ScheduleNewOrchestrationInstance(instanceId = caseId)
    O->>A: Fan-out: ScanDocument × N
    A-->>O: results
    O->>A: CalculateRiskScore
    O->>O: WaitForExternalEvent("Approval") or 5-day timer
    S->>C: Approve → RaiseEvent(caseId, "Approval", true)
    C->>O: Approval event
    O->>A: UpdateCaseStatus + NotifyApplicant
```

```csharp
public static class CaseReviewWorkflow
{
    [Function(nameof(CaseReviewOrchestrator))]
    public static async Task<string> CaseReviewOrchestrator(
        [OrchestrationTrigger] TaskOrchestrationContext context)
    {
        var input = context.GetInput<CaseReviewInput>()!;
        var logger = context.CreateReplaySafeLogger(nameof(CaseReviewOrchestrator));

        // Fan-out / fan-in: scan all documents in parallel
        var scans = input.DocumentIds
            .Select(id => context.CallActivityAsync<ScanResult>(nameof(ScanDocument), id))
            .ToList();
        ScanResult[] results = await Task.WhenAll(scans);

        if (results.Any(r => r.Infected))
        {
            await context.CallActivityAsync(nameof(UpdateCaseStatus), new StatusUpdate(input.CaseId, "Rejected-Malware"));
            return "Rejected";
        }

        // Human interaction with timeout (durable timer - deterministic time)
        using var cts = new CancellationTokenSource();
        DateTime deadline = context.CurrentUtcDateTime.AddDays(5);
        Task timeout = context.CreateTimer(deadline, cts.Token);
        Task<bool> approval = context.WaitForExternalEvent<bool>("Approval");

        if (await Task.WhenAny(approval, timeout) == approval)
        {
            cts.Cancel();   // cancel the timer so the orchestration can complete
            string status = approval.Result ? "Approved" : "Rejected";
            await context.CallActivityAsync(nameof(UpdateCaseStatus), new StatusUpdate(input.CaseId, status));
            return status;
        }

        logger.LogWarning("Case {CaseId} escalated after timeout", input.CaseId);
        await context.CallActivityAsync(nameof(EscalateCase), input.CaseId);
        return "Escalated";
    }

    [Function(nameof(ScanDocument))]
    public static Task<ScanResult> ScanDocument([ActivityTrigger] string documentId, FunctionContext ctx)
        => Task.FromResult(new ScanResult(documentId, Infected: false));   // call scanner / Defender result here

    [Function(nameof(UpdateCaseStatus))]
    public static Task UpdateCaseStatus([ActivityTrigger] StatusUpdate update) => Task.CompletedTask;

    [Function(nameof(EscalateCase))]
    public static Task EscalateCase([ActivityTrigger] string caseId) => Task.CompletedTask;

    // Client: start the workflow
    [Function("StartCaseReview")]
    public static async Task<HttpResponseData> Start(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = "reviews/{caseId}")] HttpRequestData req,
        string caseId, [DurableClient] DurableTaskClient client)
    {
        var input = await req.ReadFromJsonAsync<CaseReviewInput>();
        string instanceId = await client.ScheduleNewOrchestrationInstanceAsync(
            nameof(CaseReviewOrchestrator), input, new StartOrchestrationOptions(InstanceId: $"review-{caseId}"));
        return await client.CreateCheckStatusResponseAsync(req, instanceId);   // 202 + status URLs
    }

    // Client: supervisor decision
    [Function("ApproveCase")]
    public static async Task<HttpResponseData> Approve(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = "reviews/{caseId}/approve")] HttpRequestData req,
        string caseId, [DurableClient] DurableTaskClient client)
    {
        await client.RaiseEventAsync($"review-{caseId}", "Approval", true);
        return req.CreateResponse(HttpStatusCode.Accepted);
    }
}

public record CaseReviewInput(string CaseId, string[] DocumentIds);
public record ScanResult(string DocumentId, bool Infected);
public record StatusUpdate(string CaseId, string Status);
```

Using a **deterministic instance ID** (`review-{caseId}`) prevents starting two workflows for the same case.

**Production concerns:**
- **Versioning:** changing orchestrator code while instances are in flight can break replay. Strategies: deploy new orchestrator names (`CaseReviewOrchestratorV2`), use side-by-side task hubs/apps, or wait for drain.
- **Monitoring:** Durable Functions Monitor / Durable Task Scheduler dashboard, `client.GetInstanceAsync`, App Insights traces; purge old history (`PurgeInstancesAsync`) to control storage growth.
- **Activities must be idempotent** - an activity may run again if the worker crashes after it ran but before the result was checkpointed.

### 🔑 Key Takeaways

- Durable Functions = workflows as code with checkpointing and replay. Orchestrators must be **deterministic**; activities do I/O and must be **idempotent**.

---

## 7. Configuration, Identity, Networking and Monitoring

### 🧭 In a Nutshell

- **App settings** work like App Service (environment variables, Key Vault references).
- **Identity:** use a managed identity for the host storage (`AzureWebJobsStorage__accountName` / `__blobServiceUri`), triggers (`__fullyQualifiedNamespace`) and SDK clients.
- **Function keys / authorization levels** (`Anonymous`, `Function`, `Admin`) are shared secrets for HTTP triggers - fine for simple webhooks, but production APIs should sit behind **APIM** with Entra ID JWT validation (or use App Service Authentication).
- **Networking:** VNet integration (Flex/Premium/Dedicated), private endpoints for inbound, and the host storage account can be private too.
- **Monitoring:** Application Insights - `requests` (one per invocation), `traces`, `exceptions`, `dependencies`; Live Metrics; host logs.

### 🏭 Real Production Example

`func-cps-processor-prod` settings:

```text
AzureWebJobsStorage__accountName      = stcpsfuncprodweu
AzureWebJobsStorage__credential       = managedidentity
AzureWebJobsStorage__clientId         = <uami-client-id>
ServiceBus__fullyQualifiedNamespace   = sb-cps-prod-weu.servicebus.windows.net
ServiceBus__credential                = managedidentity
ServiceBus__clientId                  = <uami-client-id>
APPLICATIONINSIGHTS_CONNECTION_STRING = @Microsoft.KeyVault(...)   (or plain; it's not a high-value secret)
```

The identity has Storage Blob Data Owner + Queue/Table Data Contributor on the host storage account (Functions host requirements), Service Bus Data Receiver/Sender, Cosmos data contributor.

**Troubleshooting a function that "doesn't trigger":**
1. Function App → **Diagnose and solve problems → Functions** detectors.
2. Is the trigger connection valid (identity has the receiver role, network path to Service Bus)? Host logs show listener errors like `Unauthorized` or `ServiceBusCommunicationException`.
3. Is the function disabled (`AzureWebJobs.<Name>.Disabled=true`)?
4. Is the scale limit 0 or the app stopped?
5. KQL: `traces | where message has "listener"` and `exceptions | where cloud_RoleName == "func-cps-processor-prod"`.

### 🔑 Key Takeaways

- Identity-based connections everywhere, including host storage. Put HTTP functions behind APIM for real APIs. Diagnose triggers via host logs and detectors.

---

## Where It's Used in Real Projects

**CPS background processing map**

```mermaid
flowchart LR
    API[Case API] -->|CaseSubmitted| SBQ[[SB queue: case-submitted]]
    SBQ --> F1[CaseSubmittedFunction<br/>validate, enrich, write audit]
    F1 -->|NotificationRequested| SBN[[SB queue: case-notifications]]
    SBN --> F2[SendCaseReceivedEmail]
    BLOB[(Blob: case-documents)] -->|BlobCreated via Event Grid| F3[DocumentUploadedFunction]
    F3 --> DUR[Durable: CaseReviewOrchestrator]
    T[Timer 02:00] --> F4[PurgeExpiredDrafts]
    F1 --> COS[(Cosmos: audit timeline)]
```

**Event Grid-based blob trigger** (fast, reliable document processing):

```csharp
[Function(nameof(DocumentUploaded))]
public async Task DocumentUploaded(
    [BlobTrigger("case-documents/{caseId}/{name}", Source = BlobTriggerSource.EventGrid, Connection = "DocsStorage")]
    BlobClient blob, string caseId, string name, CancellationToken ct)
{
    BlobProperties props = await blob.GetPropertiesAsync(cancellationToken: ct);
    logger.LogInformation("Case {CaseId}: document {Name} ({Size} bytes) uploaded", caseId, name, props.ContentLength);
}
```

---

## Which One Should I Use?

| Scenario | Choice |
|---|---|
| New serverless .NET app needing VNet | Flex Consumption, isolated worker |
| Must avoid cold starts entirely | Flex always-ready instances or Premium |
| Long-running workflow with waits/approvals | Durable Functions |
| Simple fire-and-forget background job | Service Bus/Storage queue trigger |
| Very complex, long-running containers or custom runtimes | Container Apps (jobs) |
| Full HTTP API with many endpoints/middleware | App Service / Container Apps, not Functions |
| Low-code integration workflows (connectors to SaaS) | Logic Apps |

**Functions vs Logic Apps vs WebJobs**

| | Functions | Logic Apps | WebJobs |
|---|---|---|---|
| Style | Code-first | Designer/low-code, 1,000+ connectors | Code in an App Service app |
| Best for | Developer-owned event processing | Integration workflows with SaaS (SharePoint, SAP, Outlook) | Background tasks alongside an existing App Service app |
| Scale | Event-driven | Event-driven (Consumption) / plan (Standard) | With the App Service plan |

---

## Common Mistakes

**Design**
- Long synchronous HTTP functions instead of async patterns.
- Functions calling functions over HTTP in chains (use queues or Durable).

**Reliability**
- Non-idempotent handlers; no DLQ alerts.
- Swallowing exceptions → message is completed and lost.

**Scaling**
- Unlimited scale-out overwhelming SQL or third-party APIs.
- Creating SDK clients per invocation (socket exhaustion); register singletons in DI.

**Durable**
- Non-deterministic code in orchestrators (`DateTime.UtcNow`, `Guid.NewGuid()`, direct I/O).
- Changing orchestrator logic with in-flight instances.

**Platform**
- Staying on the in-process model after end of support.
- Connection strings with account keys instead of identity-based connections.

---

## Try It Yourself

**Exercise 1 (easy):** Which trigger fits each case? (a) Every hour, recalculate SLA breaches. (b) When a case document is uploaded, extract text. (c) Process `CaseSubmitted` commands reliably in order per case. (d) Update a search index whenever a Cosmos DB audit document changes.

**Exercise 2 (medium):** Your queue-triggered function sends an email and then updates SQL. Occasionally users receive two emails. Explain why and propose a fix.

**Exercise 3 (medium):** Find the bugs in this orchestrator:

```csharp
[Function("Bad")]
public static async Task Bad([OrchestrationTrigger] TaskOrchestrationContext ctx)
{
    var id = Guid.NewGuid();
    if (DateTime.UtcNow.Hour > 17) await Task.Delay(TimeSpan.FromHours(12));
    var data = await new HttpClient().GetStringAsync("https://api/x");
    await ctx.CallActivityAsync("Save", data);
}
```

### Answers

**1.** (a) Timer trigger `0 0 * * * *`. (b) Blob trigger with `Source = EventGrid` (or Event Grid trigger). (c) Service Bus trigger on a **session-enabled** queue (`IsSessionsEnabled = true`, `SessionId = CaseId`). (d) Cosmos DB trigger (change feed).

**2.** At-least-once delivery: the function sent the email, then failed or the lock expired before completion, so the message was redelivered. Fix: idempotency - record the `MessageId` (or a business key) as processed, check before sending, pass an idempotency key to the email provider; consider storing the "email sent" fact in the same transaction as the status update (outbox pattern).

**3.** `Guid.NewGuid()` → `ctx.NewGuid()`; `DateTime.UtcNow` → `ctx.CurrentUtcDateTime`; `Task.Delay` → `ctx.CreateTimer(...)`; HTTP call directly in the orchestrator → move into an activity (and use `IHttpClientFactory`, not `new HttpClient()`). All of these break deterministic replay.

---

## Interview Questions

### Q1. ⭐ What are triggers and bindings?

> **Answer:** A trigger is the event that starts a function (HTTP, timer, Service Bus, Blob, Event Grid, Cosmos change feed); each function has exactly one. Bindings declaratively connect input and output data sources so you don't write client code; for complex logic you can use SDK clients via DI instead.

---

### Q2. ⭐ Compare the Functions hosting plans.

> **Answer:** Flex Consumption: serverless, scale to zero, fast event-driven scaling, VNet support, always-ready option - recommended for new serverless apps. Legacy Consumption: scale to zero, limited duration, no VNet. Premium: pre-warmed instances, no cold start, VNet, unbounded duration, billed per instance. Dedicated: runs on an App Service plan with predictable cost.

---

### Q3. ⭐ How do you handle failures and duplicates in queue-triggered functions?

> **Answer:** Exceptions cause the message to be retried until MaxDeliveryCount, then dead-lettered (Service Bus) or moved to a poison queue (Storage). Because delivery is at least once, handlers must be idempotent (processed-message tracking, upserts, idempotency keys). Monitor DLQs and have a resubmission process.

---

### Q4. ⭐ What is Durable Functions and why must orchestrators be deterministic?

> **Answer:** It's an extension for stateful workflows using orchestrator, activity, entity and client functions. Orchestrator progress is stored as event history and rebuilt by replaying the code; if code produces different decisions on replay (current time, random GUIDs, direct I/O), the history no longer matches. Use context APIs (CurrentUtcDateTime, NewGuid, CreateTimer) and put I/O in activities.

---

### Q5. What is a cold start and how do you reduce it?

> **Answer:** The delay when a new instance must be allocated and the host and app started, typically after scaling from zero. Reduce it with Flex Consumption always-ready instances, Premium pre-warmed instances, lighter startup and ReadyToRun compilation, or a Dedicated plan with Always On.

---

### Q6. Isolated worker vs in-process model?

> **Answer:** In-process ran function code inside the Functions host and tied you to the host's .NET version; it reached end of support in November 2026. The isolated worker model runs your code in its own process, supports current .NET versions, full DI and middleware, and is the only model for new development.

---

### Q7. How do you stop Functions from overwhelming a database?

> **Answer:** Limit maximum instance count and per-instance concurrency (maxConcurrentCalls, batch sizes), rely on the queue to buffer bursts, add retry with backoff for transient errors, and scale the database for known peaks.

---

Prev: [VMs, App Service, Deployment Slots and Scaling](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md) · Up: [Azure](README.md) · Next: [Container Apps, ACR and AKS](08-Azure-Containers-Container-Apps-ACR-and-AKS.md)

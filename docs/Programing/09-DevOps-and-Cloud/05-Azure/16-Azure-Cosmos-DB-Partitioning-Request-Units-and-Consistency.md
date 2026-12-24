# Azure Cosmos DB: Partitioning, Request Units and Consistency

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What Cosmos DB Is: Accounts, Databases, Containers, Items](#1-what-cosmos-db-is-accounts-databases-containers-items)
- [2. Partitioning: The Most Important Design Decision](#2-partitioning-the-most-important-design-decision)
- [3. Request Units and Capacity Modes](#3-request-units-and-capacity-modes)
- [4. Consistency Levels and Global Distribution](#4-consistency-levels-and-global-distribution)
- [5. Using Cosmos DB from .NET](#5-using-cosmos-db-from-net)
- [6. Change Feed, TTL, Indexing and Security](#6-change-feed-ttl-indexing-and-security)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

**Azure Cosmos DB** is Microsoft's globally distributed, multi-model **NoSQL** database with single-digit-millisecond latency at any scale, automatic indexing, elastic throughput, multi-region writes and SLAs on availability, latency, throughput and consistency. Unlike SQL, you design Cosmos DB around **access patterns** and a **partition key**, and you pay for throughput in **Request Units (RUs)**.

In the CPS, Cosmos DB stores the **case audit timeline** and **read models** (denormalized case views for fast screens), fed by events. This note explains the resource model, **partitioning** (the decision that makes or breaks your design), **RUs** and capacity modes, the five **consistency levels**, the .NET SDK best practices, the **change feed**, and production troubleshooting (429s, hot partitions, cross-partition queries).

> **Remember:** Pick a **high-cardinality partition key that matches your most frequent queries** (point reads by `id` + partition key cost ~1 RU per 1 KB). Use **one singleton `CosmosClient`**, **Session** consistency by default, handle **429 (throttling)**, and avoid **cross-partition queries** on hot paths.

**Before you read this:** [15 - Azure SQL](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md) (to compare), [14 - Event-driven architecture](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md); NoSQL basics in [05-Databases](../../05-Databases/README.md).

---

## 1. What Cosmos DB Is: Accounts, Databases, Containers, Items

### 🧭 In a Nutshell

| Level | Meaning |
|---|---|
| **Account** | Endpoint (`https://cosmos-cps-prod.documents.azure.com`), regions, consistency default, API choice |
| **Database** | Namespace of containers; can hold **shared throughput** |
| **Container** | The scalable unit: holds items, has a **partition key**, indexing policy, TTL, throughput |
| **Item** | A JSON document with `id` (unique within a logical partition) and the partition key property |

**APIs:** **NoSQL** (native, SQL-like queries - recommended for new .NET apps), MongoDB (vCore and RU), Apache Cassandra, Apache Gremlin (graph), Table. Azure Cosmos DB for PostgreSQL is a distributed relational offering.

### 🎯 Why Do We Need It?

- **Massive scale** with predictable low latency (reads/writes in < 10 ms at P99 in-region).
- **Global distribution:** replicate to any region with a click; multi-region writes.
- **Schema flexibility:** documents evolve without migrations.
- **Event-driven** via change feed.

Trade-offs: no joins across documents, limited multi-document transactions (only within a logical partition), costs grow with poor design, query flexibility depends on partitioning.

### 🌍 Real-Life Analogy

A container is a **huge library** split into **numbered shelves (partitions)** by a rule like "first letter of the author's last name". If you know the author (partition key) and title (id), you walk straight to the book - instant. If you only know the topic, a librarian must walk **every shelf** (cross-partition query) - slow and tiring (expensive RUs).

### 🔑 Key Takeaways

- Account → database → container (partition key, throughput) → JSON items. Use the NoSQL API for new .NET apps.

---

## 2. Partitioning: The Most Important Design Decision

### 🧭 In a Nutshell

- **Logical partition:** all items with the same partition key value (e.g. all audit events of `CASE-1001`). Max **20 GB** per logical partition.
- **Physical partition:** Cosmos DB's internal storage/compute unit hosting many logical partitions. Each provides up to **10,000 RU/s** and **50 GB**. Cosmos DB splits physical partitions automatically as data/throughput grows.
- Throughput is **distributed evenly across physical partitions** - so a single hot logical partition can be throttled even when the container has plenty of total RU/s.

**Good partition key:**
1. **High cardinality** (many distinct values).
2. **Even distribution** of storage and requests.
3. **Used in most queries' filters** (so queries target one partition).
4. Won't exceed 20 GB per value.

**Hierarchical partition keys** (up to 3 levels, e.g. `/tenantId` → `/caseId`) let large tenants exceed 20 GB while keeping queries scoped.

### 🎯 Why Do We Need It?

The partition key determines **scalability, cost and query performance** - and **cannot be changed** after container creation (you'd have to migrate data to a new container).

### ⚙️ How It Actually Works

```mermaid
flowchart TB
    C["Container: case-timeline (pk = /caseId), 20,000 RU/s"]
    C --> PP1["Physical partition 1 (≤10k RU/s)<br/>logical: CASE-1001, CASE-1007, ..."]
    C --> PP2["Physical partition 2 (≤10k RU/s)<br/>logical: CASE-1002, CASE-1010, ..."]
    Q1["Point read: id='evt-9', pk='CASE-1001'"] -->|routed directly, ~1 RU| PP1
    Q2["Query: WHERE c.caseId='CASE-1002'"] -->|single partition| PP2
    Q3["Query: WHERE c.action='Downloaded'"] -->|fan-out to ALL partitions| PP1 & PP2
```

| Candidate key for CPS audit timeline | Verdict |
|---|---|
| `/status` | ❌ Low cardinality (5 values) → hot partitions |
| `/date` (day) | ❌ All today's writes hit one partition (hot), queries by case cross partitions |
| `/userId` | ⚠️ Good for "my activity" but case screens query by case → cross-partition |
| **`/caseId`** | ✅ High cardinality, case screen reads one partition, writes spread |
| `/tenantId` + `/caseId` (hierarchical) | ✅ Multi-tenant version |

**Modeling tips:** embed data read together (case + its notes summary), reference data that grows unbounded or is shared; **denormalize** for reads; use different containers (or materialized views via change feed) for different access patterns.

### 🏭 Real Production Example

The first design used `/officeId` (12 regional offices). The capital's office generated 60% of traffic → **hot partition**, frequent 429s on one physical partition while overall RU usage was 35%. Migration to a new container with `/caseId` (via change feed copy) fixed it, and per-office reporting moved to a separate container partitioned by `/officeId`+`/month` fed by change feed.

**Diagnosis tool:** Insights → **Normalized RU Consumption by PartitionKeyRangeID** - one range at 100% while others are low = hot partition.

### 🔑 Key Takeaways

- Choose a high-cardinality key matching your main queries; it's permanent. Hot partitions throttle even with spare total RU/s.

---

## 3. Request Units and Capacity Modes

### 🧭 In a Nutshell

A **Request Unit (RU)** is Cosmos DB's currency for CPU, memory and IO. Every operation costs RUs, returned in the `x-ms-request-charge` header (`response.RequestCharge` in .NET).

| Operation | Approximate cost |
|---|---|
| **Point read** 1 KB item (id + partition key) | **1 RU** |
| Write 1 KB item | ~5-6 RUs (more with many indexed properties) |
| Single-partition query | Depends on results/index usage (often 3-10+ RUs) |
| Cross-partition query | Sum across partitions (can be 100s of RUs) |

**Capacity modes:**

| Mode | How | Best for |
|---|---|---|
| **Provisioned (manual)** | Fixed RU/s on database or container, billed hourly | Steady, predictable traffic |
| **Autoscale** | Set max RU/s; scales between 10% and 100% instantly; billed for highest per hour | Variable traffic (most production) ✅ |
| **Serverless** | Pay per RU consumed, no provisioning; limits on storage/throughput; single region | Dev/test, spiky low-volume apps |

**Throttling:** if requests exceed provisioned RU/s (per partition), Cosmos DB returns **429 Too Many Requests** with `x-ms-retry-after-ms`. The .NET SDK retries 429 automatically (default 9 times, up to 30 s total wait) before surfacing an exception.

### 🌍 Real-Life Analogy

RUs are a **prepaid phone plan**: you buy a number of minutes per second (RU/s). Short local calls (point reads) cost little; long international conference calls (cross-partition queries) cost a lot. If you exceed your plan, calls are rejected until the next second (429).

### 💻 Practical Implementation

```csharp
ItemResponse<AuditEvent> read = await container.ReadItemAsync<AuditEvent>("evt-9", new PartitionKey("CASE-1001"));
Console.WriteLine($"Point read: {read.RequestCharge} RU");      // Output: Point read: 1 RU

FeedIterator<AuditEvent> it = container.GetItemQueryIterator<AuditEvent>(
    new QueryDefinition("SELECT * FROM c WHERE c.caseId = @id ORDER BY c.timestamp DESC").WithParameter("@id", "CASE-1001"),
    requestOptions: new QueryRequestOptions { PartitionKey = new PartitionKey("CASE-1001"), MaxItemCount = 50 });
double total = 0;
while (it.HasMoreResults)
{
    FeedResponse<AuditEvent> page = await it.ReadNextAsync();
    total += page.RequestCharge;
}
Console.WriteLine($"Single-partition query: {total} RU");      // Output: Single-partition query: 4.3 RU
```

### 🏭 Real Production Example

`case-timeline` container: **autoscale max 20,000 RU/s** (scales between 2,000 and 20,000). Normal day ~3,000 RU/s; deadline day peaks ~15,000.

**Cost incident:** a new "search by action across all cases" feature issued cross-partition queries costing ~600 RU each; usage jumped to max autoscale all day (bill x3 - the anomaly alert from [note 11](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)). Fix: a dedicated container partitioned by `/action`+`/month` maintained by change feed, or Azure AI Search for free-text search.

### 🔑 Key Takeaways

- Measure `RequestCharge`; design for point reads and single-partition queries. Autoscale for variable prod load; serverless for dev. Handle 429s (SDK retries) and alert on them.

---

## 4. Consistency Levels and Global Distribution

### 🧭 In a Nutshell

Cosmos DB offers **five consistency levels** - a spectrum between strong guarantees and performance/availability:

| Level | Guarantee (reads see...) | Latency/RU cost | Typical use |
|---|---|---|---|
| **Strong** | Always the latest committed write (linearizable) | Highest; writes wait for replicas across regions | Financial balances (single-region or nearby regions) |
| **Bounded staleness** | At most K versions or T time behind | High | Global apps needing predictable lag |
| **Session** ✅ default | Your own writes, in order, within a session (read-your-writes) | Low | Most user-facing apps |
| **Consistent prefix** | Never out-of-order, may be stale | Lower | Social feeds |
| **Eventual** | Eventually converges, may be out of order | Lowest | Counters, likes, non-critical data |

**Global distribution:** add read regions; enable **multi-region writes** for active-active (conflicts resolved by last-writer-wins or custom policy). **Service-managed failover** promotes a read region if the write region fails. **Availability zones** within each region.

### 🎯 Why Do We Need It?

Physics: replicating across regions takes time. You choose between always-latest data and lower latency/higher availability (the **PACELC** trade-off: if Partitioned → Availability vs Consistency; Else → Latency vs Consistency).

### 🌍 Real-Life Analogy

**Session consistency** is like a **shared document you edit**: you always see your own changes immediately, while colleagues in other offices might see them a moment later. **Strong** is like everyone waiting until all offices confirm the save before anyone continues.

### ⚙️ How It Actually Works

- Session consistency uses a **session token** returned on writes; the SDK sends it on subsequent reads so a replica that hasn't caught up waits/redirects. In multi-instance APIs, the token is per `CosmosClient` instance - a user hitting another API instance may not see their write immediately unless you pass the session token (e.g. via response header/cookie) or read from the write region.
- You can **relax** consistency per request (e.g. Eventual for a dashboard) but not strengthen beyond the account default.

### 🏭 Real Production Example

CPS: account in **West Europe (write) + North Europe (read)**, zone-redundant, service-managed failover, **Session** consistency.

**Failure ("my comment disappeared"):** a case worker added a note and the page reload (served by another API instance) didn't show it. Cause: session token not shared across instances; read hit a lagging replica. Fix: API returns the session token in a response header after writes; the SPA sends it back on the next read (`ItemRequestOptions.SessionToken`) - or for this screen, read with `ConsistencyLevel` not relaxed and route reads to the write region (`ApplicationPreferredRegions` with write region first).

### 🔑 Key Takeaways

- Five levels; **Session** is the default sweet spot. Global distribution with read regions, optional multi-region writes, automatic failover.

---

## 5. Using Cosmos DB from .NET

### 🧭 In a Nutshell

Use **Microsoft.Azure.Cosmos** (SDK v3). Key practices:

| Practice | Why |
|---|---|
| **Singleton `CosmosClient`** per account per app | Expensive to create; manages connections, caches routing and metadata |
| **Direct mode** (TCP, default in v3) | Lower latency than Gateway (HTTPS); Gateway mode needed in some restricted networks |
| **`ApplicationPreferredRegions`** / `ApplicationRegion` | Read from the nearest region, fail over automatically |
| **Point reads** (`ReadItemAsync`) over queries when you know id + pk | ~1 RU, fastest |
| **Bulk mode** (`AllowBulkExecution`) for mass imports | Groups operations, maximizes throughput |
| **Entra ID auth** (managed identity) + disable keys | Passwordless |
| Log diagnostics when latency is high | `response.Diagnostics` shows retries, regions, timings |
| Use `Patch` for partial updates; ETags for optimistic concurrency | Lower RU, avoid lost updates |

### 💻 Practical Implementation

**Simple:**

```csharp
// dotnet add package Microsoft.Azure.Cosmos
using Microsoft.Azure.Cosmos;

var client = new CosmosClient("https://cosmos-cps-dev.documents.azure.com:443/", new DefaultAzureCredential());
Container container = client.GetContainer("cps", "case-timeline");

var evt = new AuditEvent(Id: Guid.NewGuid().ToString(), CaseId: "CASE-1001", Action: "Submitted",
                         By: "3f2c-oid", Timestamp: DateTimeOffset.UtcNow);
ItemResponse<AuditEvent> created = await container.CreateItemAsync(evt, new PartitionKey(evt.CaseId));
Console.WriteLine($"{created.StatusCode}, {created.RequestCharge} RU");   // Output: Created, 6.29 RU

public record AuditEvent(
    [property: JsonPropertyName("id")] string Id,
    [property: JsonPropertyName("caseId")] string CaseId,
    [property: JsonPropertyName("action")] string Action,
    [property: JsonPropertyName("by")] string By,
    [property: JsonPropertyName("timestamp")] DateTimeOffset Timestamp);
```

**Production registration and usage:**

```csharp
builder.Services.AddSingleton(sp =>
{
    var options = new CosmosClientOptions
    {
        ApplicationName = "cps-api",
        ApplicationPreferredRegions = ["West Europe", "North Europe"],
        ConnectionMode = ConnectionMode.Direct,
        UseSystemTextJsonSerializerWithOptions = new JsonSerializerOptions(JsonSerializerDefaults.Web),
        MaxRetryAttemptsOnRateLimitedRequests = 9,
        MaxRetryWaitTimeOnRateLimitedRequests = TimeSpan.FromSeconds(30)
    };
    return new CosmosClient(builder.Configuration["Cosmos:Endpoint"], new DefaultAzureCredential(), options);
});

public sealed class CaseViewRepository(CosmosClient client)
{
    private readonly Container _views = client.GetContainer("cps", "case-views");

    public async Task<CaseView?> GetAsync(string caseId, CancellationToken ct)
    {
        try
        {
            var r = await _views.ReadItemAsync<CaseView>(caseId, new PartitionKey(caseId), cancellationToken: ct);
            return r.Resource;
        }
        catch (CosmosException ex) when (ex.StatusCode == HttpStatusCode.NotFound) { return null; }
    }

    // Optimistic concurrency: fail if someone else changed the document
    public Task UpdateAsync(CaseView view, string etag, CancellationToken ct) =>
        _views.ReplaceItemAsync(view, view.Id, new PartitionKey(view.Id),
            new ItemRequestOptions { IfMatchEtag = etag }, ct);   // 412 PreconditionFailed on conflict

    // Partial update without read-modify-write
    public Task SetStatusAsync(string caseId, string status, CancellationToken ct) =>
        _views.PatchItemAsync<CaseView>(caseId, new PartitionKey(caseId),
            [PatchOperation.Set("/status", status), PatchOperation.Increment("/version", 1)], cancellationToken: ct);

    // Transactional batch: atomic within ONE logical partition
    public async Task AddNoteAsync(string caseId, Note note, CancellationToken ct)
    {
        TransactionalBatchResponse result = await _views.CreateTransactionalBatch(new PartitionKey(caseId))
            .CreateItem(note)
            .PatchItem(caseId, [PatchOperation.Increment("/noteCount", 1)])
            .ExecuteAsync(ct);
        if (!result.IsSuccessStatusCode) throw new InvalidOperationException($"Batch failed: {result.StatusCode}");
    }
}
```

### 🏭 Real Production Example

**Failure - latency spikes after deployment:** p99 rose from 15 ms to 900 ms. `Diagnostics` logged for slow calls showed many new TCP connections being opened - a developer had registered `CosmosClient` as **scoped** (new client per request). Fix: singleton. Rule: log `response.Diagnostics.ToString()` when latency > threshold or on exceptions.

**Failure - 403 after going passwordless:** `Request blocked by Auth cosmos-cps-prod: principal does not have required RBAC permissions`. Cosmos DB data-plane RBAC is **separate** from Azure RBAC; needed `az cosmosdb sql role assignment create` with the **Cosmos DB Built-in Data Contributor** role.

```bash
az cosmosdb sql role assignment create -g rg-cps-data-prod-weu -a cosmos-cps-prod \
  --role-definition-id 00000000-0000-0000-0000-000000000002 \
  --principal-id <uami-principal-id> --scope "/"
```

### 🔑 Key Takeaways

- Singleton client, Direct mode, preferred regions, point reads, Patch/ETags, transactional batch within a partition, Entra RBAC (Cosmos-specific), log diagnostics.

---

## 6. Change Feed, TTL, Indexing and Security

### 🧭 In a Nutshell

- **Change feed:** a persistent, ordered (per logical partition) log of inserts and updates in a container. Consumers: **Azure Functions Cosmos DB trigger**, change feed processor in the SDK, Spark. Uses a **lease container** to track progress. Default mode shows latest version of changed items (no deletes - use soft-delete flag or TTL); **all versions and deletes** mode available.
- **TTL (time to live):** items auto-delete after N seconds (per container default or per item `ttl`) - no RU cost for deletion.
- **Indexing policy:** by default **everything is indexed** (great for flexibility, costs RU on writes). Exclude paths you never query; add **composite indexes** for `ORDER BY` on multiple fields.
- **Security:** Entra RBAC (disable keys with `disableLocalAuth`), private endpoints, CMK, continuous backup (PITR up to 30 days) or periodic backup.

### ⚙️ How It Actually Works

**Read model via change feed (CQRS-style):**

```mermaid
flowchart LR
    W[Writes: case-timeline container] --> CF[Change feed]
    CF --> F[Function: Cosmos DB trigger<br/>lease container]
    F --> V[(case-views container<br/>pk=/id - fast screen reads)]
    F --> R[(office-stats container<br/>pk=/officeId+month)]
    F --> S[Azure AI Search index]
```

```csharp
[Function(nameof(TimelineToViews))]
public async Task TimelineToViews(
    [CosmosDBTrigger(databaseName: "cps", containerName: "case-timeline", Connection = "Cosmos",
        LeaseContainerName = "leases", CreateLeaseContainerIfNotExists = true)]
    IReadOnlyList<AuditEvent> changes, CancellationToken ct)
{
    foreach (var group in changes.GroupBy(c => c.CaseId))
        await views.ApplyAsync(group.Key, group.OrderBy(e => e.Timestamp), ct);   // idempotent upserts
}
```

Indexing policy that excludes a large unqueried property and adds a composite index:

```json
{
  "indexingMode": "consistent",
  "includedPaths": [ { "path": "/*" } ],
  "excludedPaths": [ { "path": "/payload/*" }, { "path": "/\"_etag\"/?" } ],
  "compositeIndexes": [
    [ { "path": "/caseId", "order": "ascending" }, { "path": "/timestamp", "order": "descending" } ]
  ]
}
```

### 🏭 Real Production Example

- `case-timeline`: TTL off (legal retention handled via Event Hubs Capture archive), `/payload/*` excluded from indexing (cut write RU by ~40%).
- `user-sessions` container: TTL 1 hour - auto-cleanup.
- **Continuous backup** (7-day tier) enabled: restored the `case-views` container to a point before a buggy projection corrupted documents (or simply rebuilt it from the change feed from the beginning - a benefit of event-driven read models).

### 🔑 Key Takeaways

- Change feed powers read models, search indexing and integrations. Tune indexing for write cost; TTL for automatic cleanup; continuous backup for restores.

---

## Where It's Used in Real Projects

**CPS: why both SQL and Cosmos DB?**

| Data | Store | Reason |
|---|---|---|
| Cases, applicants, assignments, decisions | Azure SQL | Relational integrity, transactions, complex reporting |
| Audit timeline (millions of events/month) | Cosmos DB `/caseId` | High write volume, per-case reads, schema flexibility |
| Case screen read model | Cosmos DB `/id` | 1-RU point read, denormalized |
| Office dashboards | Cosmos DB `/officeId`+`/month` | Pre-aggregated by change feed |

**Handling 429s in production**
- SDK retries automatically; if exceptions with 429 still surface, the workload exceeds capacity: increase autoscale max, fix hot partitions, reduce RU per operation.
- Monitor: `TotalRequests` split by `StatusCode=429`, **Normalized RU consumption** (per partition range), server-side latency, `Diagnostics` for slow calls.

```kusto
// Top expensive operations (diagnostic logs, resource-specific table)
CDBDataPlaneRequests
| where TimeGenerated > ago(1h)
| summarize totalRU = sum(RequestCharge), calls = count(), throttled = countif(StatusCode == 429)
    by OperationName, CollectionName
| order by totalRU desc
```

---

## Which One Should I Use?

| Scenario | Choice |
|---|---|
| Relational data, joins, multi-row transactions, reporting | Azure SQL |
| High-volume, low-latency key/document access at any scale | Cosmos DB for NoSQL |
| Global users with local reads/writes | Cosmos DB multi-region (multi-write if needed) |
| Existing MongoDB app | Cosmos DB for MongoDB (vCore for compatibility) |
| Cheap key-value without global features | Table Storage |
| Cache in front of a DB | Redis ([17](17-Azure-Cache-for-Redis-Caching-Patterns-and-Distributed-Sessions.md)) |
| Full-text search, facets | Azure AI Search (fed by change feed) |
| Vector search for AI apps | Cosmos DB vector search or Azure AI Search |
| Dev/test or spiky small workloads | Cosmos DB serverless |

---

## Common Mistakes

**Design**
- Low-cardinality or time-based partition keys → hot partitions.
- Modeling like SQL (normalized, many containers needing joins).
- Unbounded arrays inside documents (2 MB item limit, growing RU per update).

**SDK**
- `CosmosClient` per request; Gateway mode without reason; ignoring `Diagnostics`.
- Queries without partition key on hot paths; `SELECT *` when you need two fields.

**Operations**
- Not alerting on 429s/normalized RU; ignoring cost of indexing everything.
- Confusing Azure RBAC with Cosmos data-plane RBAC.
- Assuming Session consistency covers reads across different client instances.

---

## Try It Yourself

**Exercise 1 (easy):** Choose a partition key for (a) a multi-tenant SaaS storing tenants' documents, most queries within a tenant, some tenants huge; (b) IoT readings queried per device for the last 24 hours; (c) shopping carts read/written per user.

**Exercise 2 (medium):** A container has 30,000 RU/s autoscale max, but you see 429s while average usage is 30%. Explain likely causes and how to confirm.

**Exercise 3 (medium):** Write code to add a note and increment the note count on a case atomically in Cosmos DB. What constraint applies?

### Answers

**1.** (a) Hierarchical key `/tenantId` → `/documentId` (or `/tenantId`→`/userId`), avoiding the 20 GB limit for big tenants while keeping tenant-scoped queries efficient. (b) `/deviceId` (possibly hierarchical `/deviceId`→`/day` for very chatty devices) with TTL for old readings. (c) `/userId` (or cart id = user id; point reads).

**2.** Hot partition (one physical partition at 100% normalized RU while others idle), or bursts within a second exceeding per-partition share, or expensive cross-partition queries concentrated on some ranges. Confirm with Insights → Normalized RU Consumption by PartitionKeyRangeID and diagnostic logs (`CDBPartitionKeyRUConsumption` top keys). Fix with a better partition key/hierarchical keys, smoothing bursts, or targeted query changes.

**3.** Use `TransactionalBatch` with `CreateItem(note)` and `PatchItem(caseId, Increment("/noteCount", 1))` (see section 5). Constraint: all operations must be in the **same logical partition** (same partition key value), so notes must share the case's partition key (e.g. container partitioned by `/caseId` with the case document and notes inside it).

---

## Interview Questions

### Q1. ⭐ What makes a good partition key in Cosmos DB?

> **Answer:** High cardinality, even distribution of storage and requests, used in the filters of most queries so they hit a single partition, and values that won't exceed 20 GB of data. It can't be changed later, so it must match the main access patterns; hierarchical partition keys help multi-tenant scenarios.

---

### Q2. ⭐ What are Request Units?

> **Answer:** A normalized measure of the CPU, memory and IO an operation consumes. A 1 KB point read costs about 1 RU; writes and queries cost more depending on size, indexing and partitions touched. You provision RU/s (manual or autoscale) or pay per RU (serverless); exceeding capacity returns 429 with a retry-after.

---

### Q3. ⭐ Explain the five consistency levels.

> **Answer:** Strong (always latest, linearizable), Bounded staleness (lag bounded by versions or time), Session (read-your-own-writes and monotonic reads within a session - the default), Consistent prefix (no out-of-order reads, may be stale), Eventual (converges eventually, may be out of order). Stronger levels cost more latency/RU and availability.

---

### Q4. ⭐ What causes 429 errors and how do you fix them?

> **Answer:** Requests exceed provisioned throughput, either overall or on a hot physical partition. The SDK retries automatically; persistent 429s need higher autoscale max, a better partition key, cheaper operations (point reads, excluded index paths, avoid cross-partition queries), or smoothing bursts.

---

### Q5. What is the change feed used for?

> **Answer:** A persistent ordered log (per partition key) of item changes, consumed by Functions triggers or the change feed processor. Used for read models/materialized views, search indexing, cache invalidation, event-driven integrations and data movement; consumers must be idempotent.

---

### Q6. Cosmos DB vs Azure SQL - how do you choose?

> **Answer:** Azure SQL for relational data with joins, constraints, complex queries and multi-entity transactions. Cosmos DB for high-scale, low-latency document/key access with flexible schemas, global distribution and elastic throughput, designed around a partition key and access patterns. Many systems use both.

---

### Q7. Best practices for the .NET Cosmos SDK?

> **Answer:** Singleton CosmosClient, Direct mode, preferred regions, point reads with id and partition key, parameterized queries with partition key, Patch and ETags for updates, bulk mode for imports, Entra auth via managed identity, and logging Diagnostics for slow or failed requests.

---

Prev: [Azure SQL Database](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md) · Up: [Azure](README.md) · Next: [Azure Cache for Redis](17-Azure-Cache-for-Redis-Caching-Patterns-and-Distributed-Sessions.md)

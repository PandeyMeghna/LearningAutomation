# Azure SQL Database: Tiers, Security and High Availability

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Azure SQL Family](#1-the-azure-sql-family)
- [2. Purchasing Models and Service Tiers](#2-purchasing-models-and-service-tiers)
- [3. Connecting from .NET: Entra Auth, Pooling and Transient Faults](#3-connecting-from-net-entra-auth-pooling-and-transient-faults)
- [4. Security: Network, Identity, Encryption and Auditing](#4-security-network-identity-encryption-and-auditing)
- [5. High Availability, Backups and Disaster Recovery](#5-high-availability-backups-and-disaster-recovery)
- [6. Performance: Query Store, Scaling and Throttling](#6-performance-query-store-scaling-and-throttling)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

**Azure SQL Database** is SQL Server as a fully managed PaaS service: Microsoft handles patching, backups, high availability and the OS, while you get the same T-SQL engine, EF Core compatibility and tooling you know. In the CPS, Azure SQL is the **system of record** for cases, applicants, assignments and decisions - relational data with transactions and constraints.

This note explains the Azure SQL options (Database, Elastic Pool, Managed Instance, SQL on VMs), the **DTU vs vCore** models and tiers (**General Purpose, Business Critical, Hyperscale, Serverless**), passwordless connections from .NET with **managed identity**, handling **transient faults**, security (private endpoint, Entra-only auth, TDE, auditing), **HA/DR** (zone redundancy, geo-replication, failover groups, point-in-time restore) and production performance troubleshooting. SQL language and indexing fundamentals live in [05-Databases](../../05-Databases/README.md); EF Core in [04-Data-Access](../../04-Data-Access/README.md).

> **Remember:** Azure SQL is SQL Server without server management. Connect with **Entra ID (managed identity)**, **retry transient errors** (EF Core `EnableRetryOnFailure`), use a **private endpoint**, enable **zone redundancy**, and use **failover groups** with their listener endpoint for regional DR.

**Before you read this:** [03 - Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [04 - Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md); SQL basics and EF Core.

---

## 1. The Azure SQL Family

### 🧭 In a Nutshell

| Option | What it is | Use when |
|---|---|---|
| **Azure SQL Database (single)** | One managed database on a logical server | Most new cloud-native apps ✅ |
| **Elastic pool** | Many databases sharing a pool of resources | SaaS multi-tenant (database per tenant) with varying load |
| **Azure SQL Managed Instance** | Near-100% SQL Server instance compatibility (SQL Agent, cross-database queries, CLR, Service Broker, linked servers) in your VNet | Lift-and-shift of existing SQL Server estates |
| **SQL Server on Azure VMs** | Full SQL Server on IaaS | Need OS access, unsupported features, specific versions |

A **logical server** (`sql-cps-prod-weu.database.windows.net`) is a management and connection endpoint for databases - not a physical machine. Firewall rules, Entra admin, auditing and failover groups are configured at the server level.

### 🎯 Why Do We Need It?

Running SQL Server yourself means patching, backups, HA clusters, storage management and DR drills. Azure SQL Database does these as a service with a 99.99%+ SLA.

### 🌍 Real-Life Analogy

SQL on a VM is **owning a restaurant kitchen**; Managed Instance is **renting a fully equipped kitchen in a food hall**; Azure SQL Database is **ordering from a catering service** - you choose the menu (schema/queries), they run the kitchen.

### 🔑 Key Takeaways

- New apps → Azure SQL Database. Existing SQL Server with instance features → Managed Instance. Full control → VM.

---

## 2. Purchasing Models and Service Tiers

### 🧭 In a Nutshell

- **DTU model:** bundled measure of CPU/IO/memory (Basic, Standard, Premium). Simple but opaque. Legacy for new designs.
- **vCore model** ✅: choose vCores, memory and storage separately, hardware generation, Azure Hybrid Benefit and reservations.

| vCore tier | Architecture | Highlights | Use |
|---|---|---|---|
| **General Purpose** | Compute separate from remote premium storage; HA via spare compute nodes | Budget-friendly, slightly higher IO latency | Most business apps |
| **Business Critical** | Local SSD + Always On availability group with 3-4 replicas | Lowest latency, **free readable secondary**, faster failover, In-Memory OLTP | Latency-sensitive, high-IO OLTP |
| **Hyperscale** | Distributed architecture: page servers, log service, compute replicas | Up to 128 TB, fast scaling, fast backups/restore, named replicas for read scale-out | Large/growing databases, most new workloads needing scale |

**Compute options:**
- **Provisioned:** fixed vCores, billed per hour.
- **Serverless** (General Purpose/Hyperscale): auto-scales between min and max vCores, billed per second; GP serverless can **auto-pause** when idle (first connection after pause takes time - bad for prod APIs, great for dev).

### 🎯 Why Do We Need It?

Choosing correctly balances cost, latency, size limits and availability.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    subgraph GP["General Purpose"]
      C1[Compute node] --> RS[(Remote storage - Azure premium storage, 3 copies)]
    end
    subgraph BC["Business Critical"]
      P[Primary + local SSD] --> R1[Replica]
      P --> R2[Replica - readable]
      P --> R3[Replica]
    end
    subgraph HS["Hyperscale"]
      CMP[Compute primary] --> LOG[Log service]
      LOG --> PS1[Page server]
      LOG --> PS2[Page server]
      CMP -.-> HR[HA/named replicas]
    end
```

### 🏭 Real Production Example

| Environment | Choice |
|---|---|
| Dev/test | General Purpose **serverless**, 0.5-2 vCores, auto-pause after 1 hour |
| Prod | **Business Critical** 4 vCores, zone-redundant (read-only replica used by reporting via `ApplicationIntent=ReadOnly`) - chosen for low latency on the case search screen |
| Alternative considered | Hyperscale 4 vCores with 1 HA replica - cheaper for growth; chosen later when DB passed 2 TB |

### 💻 Practical Implementation

```bash
az sql server create -g rg-cps-data-prod-weu -n sql-cps-prod-weu -l westeurope \
  --enable-ad-only-auth --external-admin-principal-type Group \
  --external-admin-name grp-cps-sql-admins --external-admin-sid <group-object-id>

az sql db create -g rg-cps-data-prod-weu -s sql-cps-prod-weu -n sqldb-cps-cases \
  --edition BusinessCritical --family Gen5 --capacity 4 --zone-redundant true \
  --backup-storage-redundancy Zone
```

### 🔑 Key Takeaways

- vCore model; GP for most, BC for low latency + readable replica, Hyperscale for large/scale-out; serverless for dev/intermittent.

---

## 3. Connecting from .NET: Entra Auth, Pooling and Transient Faults

### 🧭 In a Nutshell

- Use **Microsoft.Data.SqlClient** (not the old System.Data.SqlClient).
- **Passwordless:** `Authentication=Active Directory Managed Identity` (prod) or `Active Directory Default` (dev, uses `DefaultAzureCredential`).
- **Connection pooling** is on by default - reuse connections by opening late, closing early (`await using`).
- **Transient faults:** cloud databases occasionally drop connections during failovers, reconfigurations or throttling (errors like **40613** database unavailable, **40501** service busy, **49918/49919/49920** cannot process request, **4060**, **10928/10929** resource limits). The app must **retry with backoff**.

### 🎯 Why Do We Need It?

Without retries, every planned maintenance event (a few seconds of failover) becomes user-visible errors. Without managed identity, you manage SQL passwords.

### ⚙️ How It Actually Works

- **Connection policy:** inside Azure, clients use **Redirect** (after the gateway handshake, traffic goes directly to the database node - lower latency; requires ports 11000-11999 open). Outside Azure, **Proxy** (all traffic through the gateway on 1433).
- Microsoft.Data.SqlClient has built-in **connection retry** (`ConnectRetryCount`, `ConnectRetryInterval`) for **idle connection resiliency**, but command-level retries need EF Core's execution strategy or Polly/your code.

### 💻 Practical Implementation

**Connection string (prod, user-assigned MI):**

```text
Server=tcp:sql-cps-prod-weu.database.windows.net,1433;Database=sqldb-cps-cases;
Authentication=Active Directory Managed Identity;User Id=<uami-client-id>;
Encrypt=True;TrustServerCertificate=False;Connect Timeout=30;
```

**EF Core with retry:**

```csharp
builder.Services.AddDbContext<CasesDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Cases"), sql =>
    {
        sql.EnableRetryOnFailure(
            maxRetryCount: 5,
            maxRetryDelay: TimeSpan.FromSeconds(30),
            errorNumbersToAdd: null);          // known transient Azure SQL errors are included by default
        sql.CommandTimeout(30);
    }));
```

**Explicit transactions with the retry strategy** (a user transaction must be retried as a whole):

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await using var tx = await db.Database.BeginTransactionAsync(ct);
    var c = await db.Cases.SingleAsync(x => x.Id == caseId, ct);
    c.Approve(approverOid);
    db.OutboxMessages.Add(OutboxMessage.From(new CaseApproved(caseId), nameof(CaseApproved)));
    await db.SaveChangesAsync(ct);
    await tx.CommitAsync(ct);
});
```

**Raw ADO.NET with managed identity:**

```csharp
await using var conn = new SqlConnection(connectionString);   // pooled
await conn.OpenAsync(ct);
await using var cmd = new SqlCommand("SELECT COUNT(*) FROM dbo.Cases WHERE Status = @s", conn);
cmd.Parameters.Add(new SqlParameter("@s", SqlDbType.NVarChar, 20) { Value = "Submitted" });   // parameterized - no SQL injection
int count = (int)(await cmd.ExecuteScalarAsync(ct))!;
Console.WriteLine($"Submitted cases: {count}");   // Output: Submitted cases: 1287
```

**Database user for the identity** (run once as Entra admin, typically from a pipeline step inside the VNet):

```sql
CREATE USER [id-cps-api-prod] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [id-cps-api-prod];
ALTER ROLE db_datawriter ADD MEMBER [id-cps-api-prod];
GRANT EXECUTE ON SCHEMA::dbo TO [id-cps-api-prod];
-- Migrations identity gets db_ddladmin only in the deployment pipeline
```

### 🏭 Real Production Example

**Failure:** every few weeks, ~20 errors `SqlException 40613: Database 'sqldb-cps-cases' on server 'sql-cps-prod-weu' is not currently available` appeared during Azure maintenance - only in the background Function, not the API. The API used `EnableRetryOnFailure`; the Function used raw Dapper without retries. Fix: Polly/`Microsoft.Extensions.Resilience` retry pipeline for Dapper calls with the same transient error list. Also configured a **maintenance window** for the database to move planned events to night hours.

### 🔑 Key Takeaways

- Microsoft.Data.SqlClient + managed identity, pooled connections, retries on transient errors (whole transactions via execution strategy).

---

## 4. Security: Network, Identity, Encryption and Auditing

### 🧭 In a Nutshell

| Layer | Recommendation |
|---|---|
| **Network** | Private endpoint, `publicNetworkAccess: Disabled`; avoid "Allow Azure services" (it allows **any** Azure customer's resources) |
| **Authentication** | **Microsoft Entra-only authentication** (SQL logins disabled); Entra group as server admin |
| **Authorization** | Least privilege database roles; separate identities for app (read/write) and migrations (DDL) |
| **Encryption at rest** | **TDE** on by default; customer-managed key optional |
| **Encryption in transit** | TLS 1.2+, `Encrypt=True` (default in recent SqlClient) |
| **Column protection** | **Always Encrypted** for highly sensitive columns (keys in Key Vault, DBAs can't see plaintext) |
| **Masking / row security** | **Dynamic Data Masking** (obfuscate for non-privileged users), **Row-Level Security** (tenant isolation) |
| **Auditing & threat detection** | Auditing to Log Analytics/Storage; **Defender for SQL** (SQL injection alerts, vulnerability assessment) |
| **Ledger** | Tamper-evident tables for audit-critical data |

### 🏭 Real Production Example

- CPS: Entra-only auth, private endpoint, TDE with CMK, Always Encrypted on `Applicants.NationalId` (deterministic encryption to allow equality lookups), Dynamic Data Masking on email/phone for the support role, auditing to `log-cps-prod-weu`, Defender for SQL on.
- **Defender alert:** "Potential SQL injection" from the reporting tool - a legacy report built SQL by string concatenation. Fixed with parameterized queries.
- **Failure:** after enabling Entra-only auth, an old SSIS package using a SQL login stopped working. It was migrated to a managed identity. Lesson: inventory all clients before disabling SQL auth.

```kusto
// Failed logins in the last day (auditing to Log Analytics)
AzureDiagnostics
| where Category == "SQLSecurityAuditEvents" and action_name_s == "DATABASE AUTHENTICATION FAILED"
| summarize attempts = count() by client_ip_s, server_principal_name_s
| order by attempts desc
```

### 🔑 Key Takeaways

- Private endpoint + Entra-only + least privilege + TDE + auditing + Defender is the production baseline; Always Encrypted/RLS/masking for sensitive data.

---

## 5. High Availability, Backups and Disaster Recovery

### 🧭 In a Nutshell

| Capability | What you get |
|---|---|
| **Built-in HA** | Automatic failover inside the region (spare compute in GP; AG replicas in BC); SLA 99.99% |
| **Zone redundancy** | Replicas spread across availability zones; survives a zone outage; SLA 99.995% for zone-redundant BC/Premium |
| **Automated backups** | Full weekly, differential every 12-24 h, log every 5-10 min; **point-in-time restore (PITR)** within 1-35 days (default 7) |
| **Long-term retention (LTR)** | Keep weekly/monthly/yearly full backups up to 10 years |
| **Geo-restore** | Restore from geo-replicated backups to any region (RPO ≈ 1 h, slow RTO) |
| **Active geo-replication** | Readable secondary database in another region (async), manual failover per database |
| **Failover groups** ✅ | Group of databases replicated to a secondary server with **listener endpoints** that don't change after failover; customer-managed or Microsoft-managed failover policy |

### 🎯 Why Do We Need It?

Hardware fails, zones fail, regions fail - and humans delete data. Each capability addresses a different failure: HA (node), zone redundancy (datacenter), failover groups (region), PITR/LTR (human error, corruption, compliance).

### 🌍 Real-Life Analogy

PITR is **"undo" with a time machine** for your database. A failover group is a **standby office in another city** with a phone number that automatically forwards to whichever office is open.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    APP[Case API] -->|"sql-cps-fog.database.windows.net (read-write listener)"| P[(Primary: sql-cps-prod-weu<br/>West Europe)]
    REP[Reporting] -->|"sql-cps-fog.secondary.database.windows.net (read-only listener)"| S[(Secondary: sql-cps-prod-neu<br/>North Europe)]
    P -. async geo-replication .-> S
```

- The **read-write listener** `<fog-name>.database.windows.net` always points to the current primary (DNS CNAME updated on failover). Apps use the listener, so connection strings don't change.
- **Planned failover** (no data loss, syncs first) vs **forced failover** (possible data loss = RPO, used during outages).
- Failover is **async replication**: RPO is typically seconds; configure grace period for Microsoft-managed failover or (recommended) use customer-managed failover with runbooks.
- Private endpoints and DNS must exist in **both** regions, and the secondary server needs the same Entra users (contained users replicate with the database).

### 🏭 Real Production Example

CPS: zone-redundant BC primary in West Europe, failover group `sql-cps-fog` to North Europe (customer-managed policy), PITR 35 days, LTR: monthly backups for 7 years.

**DR drill (quarterly):** planned failover via `az sql failover-group set-primary` → apps reconnect through the listener (EF Core retries absorb the 30-60 s switch) → smoke tests → fail back.

**Human error incident:** a migration script ran an `UPDATE` without `WHERE` on `Cases.Status` at 14:05. The team restored the database with **PITR to 14:04** as `sqldb-cps-cases-restore`, then copied the correct status values back with a targeted `UPDATE ... FROM` - no full rollback of the day's other data.

```bash
az sql db restore -g rg-cps-data-prod-weu -s sql-cps-prod-weu -n sqldb-cps-cases \
  --dest-name sqldb-cps-cases-restore --time "2026-12-24T14:04:00Z"

az sql failover-group create -g rg-cps-data-prod-weu -s sql-cps-prod-weu -n sql-cps-fog \
  --partner-server sql-cps-prod-neu --partner-resource-group rg-cps-data-prod-neu \
  --add-db sqldb-cps-cases --failover-policy Manual
```

### 🔑 Key Takeaways

- Zone redundancy for datacenter failures, failover groups (listener endpoint) for regional DR, PITR/LTR for human error and compliance. Practice drills.

---

## 6. Performance: Query Store, Scaling and Throttling

### 🧭 In a Nutshell

- **Resource limits:** each tier has limits on CPU, log write rate, IO, **workers (concurrent requests)** and **sessions**. Exceeding workers gives error **10928**; heavy log writes throttle inserts.
- **Query Store** (on by default) records query plans and runtime stats - find regressions and force good plans.
- **Automatic tuning:** force last good plan (on by default), optionally create/drop indexes.
- **Intelligent Insights / Query Performance Insight**: top resource-consuming queries.
- **Scaling:** change vCores/tier online (short connection drop at the end); **read scale-out** (BC/Hyperscale replicas) for reporting via `ApplicationIntent=ReadOnly`.

### 🏭 Real Production Example: "The case search is slow"

1. Application Insights: dependency `SQL: sqldb-cps-cases` p95 went from 40 ms to 2.5 s after a release.
2. Portal → **Query Performance Insight**: one query (`SELECT ... FROM Cases WHERE ApplicantLastName LIKE @p ...`) consumes 70% CPU.
3. **Query Store** → plan changed: new EF Core query added `ORDER BY SubmittedAt` causing a scan + sort.
4. Fix: covering index `IX_Cases_ApplicantLastName_SubmittedAt INCLUDE (Status, CaseType)`; projection to a DTO instead of loading full entities; pagination.
5. Prevention: alert on CPU > 80% and on DTU/worker % > 80%; load-test queries before release.

```sql
-- Top CPU queries in the last hour (Query Store)
SELECT TOP 5 qt.query_sql_text, SUM(rs.count_executions) AS execs,
       SUM(rs.avg_cpu_time * rs.count_executions) / 1000 AS total_cpu_ms
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_plan p ON p.plan_id = rs.plan_id
JOIN sys.query_store_query q ON q.query_id = p.query_id
JOIN sys.query_store_query_text qt ON qt.query_text_id = q.query_text_id
JOIN sys.query_store_runtime_stats_interval i ON i.runtime_stats_interval_id = rs.runtime_stats_interval_id
WHERE i.start_time > DATEADD(HOUR, -1, SYSUTCDATETIME())
GROUP BY qt.query_sql_text
ORDER BY total_cpu_ms DESC;

-- Current resource usage vs limits
SELECT TOP 10 end_time, avg_cpu_percent, avg_log_write_percent, max_worker_percent, max_session_percent
FROM sys.dm_db_resource_stats ORDER BY end_time DESC;
```

### 🔑 Key Takeaways

- Watch CPU/log/workers limits; use Query Store + Query Performance Insight; index and project; scale up or out (read replicas) when needed.

---

## Where It's Used in Real Projects

**CPS data access layer summary**

```csharp
// Read-write DbContext → failover group listener (primary)
builder.Services.AddDbContext<CasesDbContext>(o => o.UseSqlServer(
    builder.Configuration.GetConnectionString("Cases"), s => s.EnableRetryOnFailure()));

// Read-only DbContext for reports → readable secondary/replica, no tracking
builder.Services.AddDbContext<CasesReadDbContext>(o => o.UseSqlServer(
    builder.Configuration.GetConnectionString("CasesReadOnly"),   // ...;ApplicationIntent=ReadOnly
    s => s.EnableRetryOnFailure())
    .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```

**Deploying schema changes:** EF Core **migration bundles** (`dotnet ef migrations bundle`) executed by the pipeline with a dedicated deployment identity (`db_ddladmin`), using **expand/contract** to stay compatible with slots/rollbacks ([20](20-Azure-CI-CD-Azure-DevOps-Pipelines-Deployment-Strategies-and-Rollback.md)).

---

## Which One Should I Use?

| Scenario | Choice |
|---|---|
| New .NET app, relational data | Azure SQL Database, vCore GP (BC if latency-sensitive) |
| Database > 4 TB or rapid growth / fast restore | Hyperscale |
| Dev/test, intermittent use | Serverless with auto-pause |
| Many tenant databases | Elastic pool |
| Migrating SQL Server with Agent jobs, cross-DB queries | Managed Instance |
| Regional DR with stable connection string | Failover group listener |
| Reporting without loading primary | Readable secondary (`ApplicationIntent=ReadOnly`) |
| Global, schema-flexible, massive scale key-value/document | Cosmos DB ([16](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md)) |

---

## Common Mistakes

**Connectivity**
- No retry logic for transient errors; retrying single statements inside a user transaction.
- Connecting to the server name instead of the failover group listener → manual change after failover.
- Opening a new connection per row / not disposing connections → pool exhaustion.

**Security**
- "Allow Azure services and resources to access this server" left on.
- SQL admin password shared by the team; app uses `sa`-like admin.

**Cost/performance**
- Serverless with auto-pause in production APIs (first request waits for resume).
- Over-provisioned BC everywhere; or under-provisioned GP hitting worker limits.
- Ignoring Query Store and missing indexes.

**DR**
- Never testing restores or failovers; private endpoints/DNS missing in the secondary region.

---

## Try It Yourself

**Exercise 1 (easy):** Choose tier/compute: (a) dev database used 2 hours a day, (b) OLTP app needing lowest latency and a readable replica, (c) 20 TB database with fast restore needs.

**Exercise 2 (medium):** Write the connection string and EF Core registration for a .NET API using a user-assigned managed identity and transient retries, connecting via a failover group.

**Exercise 3 (medium):** At 10:32 someone deleted all rows of `dbo.CaseNotes`. Describe the recovery with minimal impact on other data.

### Answers

**1.** (a) General Purpose serverless with auto-pause. (b) Business Critical (zone-redundant), read-only replica via `ApplicationIntent=ReadOnly`. (c) Hyperscale.

**2.**

```text
Server=tcp:sql-cps-fog.database.windows.net,1433;Database=sqldb-cps-cases;
Authentication=Active Directory Managed Identity;User Id=<uami-client-id>;Encrypt=True;
```

```csharp
builder.Services.AddDbContext<CasesDbContext>(o => o.UseSqlServer(
    builder.Configuration.GetConnectionString("Cases"),
    s => s.EnableRetryOnFailure(5, TimeSpan.FromSeconds(30), null)));
```

Plus `CREATE USER [id-cps-api-prod] FROM EXTERNAL PROVIDER` with appropriate roles.

**3.** PITR restore of the database to 10:31 as a new database (`sqldb-cps-cases-restore`); copy `dbo.CaseNotes` rows back into production (`INSERT ... SELECT` via elastic query, BACPAC of one table, or a small copy script/ADF); validate; drop the restored DB. The live database keeps all other changes since 10:31.

---

## Interview Questions

### Q1. ⭐ Azure SQL Database vs Managed Instance vs SQL on VM?

> **Answer:** SQL Database is a fully managed single database/elastic pool with the least administration, ideal for new apps. Managed Instance offers near-full SQL Server instance compatibility (Agent, cross-database queries, CLR) inside a VNet for migrations. SQL on VMs gives full OS and SQL Server control at the cost of managing patches, backups and HA yourself.

---

### Q2. ⭐ Explain General Purpose vs Business Critical vs Hyperscale.

> **Answer:** General Purpose separates compute from remote storage - cost-effective with moderate IO latency. Business Critical uses local SSD and an Always On AG with multiple replicas for low latency, fast failover and a free readable secondary. Hyperscale uses a distributed architecture with page servers and log service for up to 128 TB, fast scaling, fast backup/restore and read scale-out replicas.

---

### Q3. ⭐ How do you connect to Azure SQL from .NET without passwords?

> **Answer:** Enable Entra authentication (ideally Entra-only), give the app a managed identity, create a contained user `FROM EXTERNAL PROVIDER` with least-privilege roles, and use Microsoft.Data.SqlClient with `Authentication=Active Directory Managed Identity` (or Default in development).

---

### Q4. ⭐ What are transient faults and how do you handle them?

> **Answer:** Temporary errors during failovers, reconfigurations or throttling (e.g. 40613, 40501, 49918, 10928). Handle them with retries and exponential backoff - EF Core `EnableRetryOnFailure`, wrapping explicit transactions in the execution strategy, or Polly for ADO.NET/Dapper - plus idempotent operations.

---

### Q5. Failover groups vs active geo-replication?

> **Answer:** Active geo-replication replicates individual databases to readable secondaries and requires per-database failover and connection string changes. Failover groups manage a group of databases between two servers, provide read-write and read-only listener endpoints that follow the primary, and support coordinated planned/forced failover - preferred for application DR.

---

### Q6. How would you recover from an accidental data deletion?

> **Answer:** Use point-in-time restore to create a copy of the database just before the incident, then copy the affected data back to production, keeping other recent changes. Long-term retention backups cover older points; soft-deleted (dropped) databases can be restored within retention.

---

### Q7. How do you troubleshoot a slow Azure SQL database?

> **Answer:** Check resource metrics (CPU, log IO, workers, sessions) and dm_db_resource_stats, find top queries with Query Performance Insight/Query Store, compare plans for regressions, add/adjust indexes or rewrite queries, enable automatic plan correction, use read replicas for reporting, and scale compute if genuinely resource-bound.

---

Prev: [Event Grid, Event Hubs and Event-Driven Architecture](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md) · Up: [Azure](README.md) · Next: [Cosmos DB: Partitioning, RUs and Consistency](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md)

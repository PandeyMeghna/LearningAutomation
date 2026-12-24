# Azure Storage: Blob, Queue, Table, Files, SAS, Tiers and Redundancy

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Storage Accounts: The Container for Everything](#1-storage-accounts-the-container-for-everything)
- [2. Redundancy: LRS, ZRS, GRS, GZRS](#2-redundancy-lrs-zrs-grs-gzrs)
- [3. Blob Storage: Containers, Blob Types and Access Tiers](#3-blob-storage-containers-blob-types-and-access-tiers)
- [4. Securing Storage: Entra ID, SAS and Network Rules](#4-securing-storage-entra-id-sas-and-network-rules)
- [5. Data Protection and Lifecycle Management](#5-data-protection-and-lifecycle-management)
- [6. Queue Storage, Table Storage and Azure Files](#6-queue-storage-table-storage-and-azure-files)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Almost every application stores **files** (documents, images, exports, backups) and often needs simple **queues** or **key-value tables**. **Azure Storage** provides these as massively scalable, durable, cheap services inside a **storage account**:

- **Blob Storage** - object storage for files of any size (the most used).
- **Queue Storage** - simple message queues.
- **Table Storage** - NoSQL key-value/attribute store.
- **Azure Files** - fully managed SMB/NFS file shares.

In the CPS, Blob Storage holds every uploaded case document, generated decision PDFs and exports. This note explains redundancy options, blob types and **access tiers** (hot/cool/cold/archive), secure access with **Entra ID** and **SAS** tokens (including the pattern of uploading directly from the browser), data protection, **lifecycle management**, and when Queue/Table/Files make sense.

> **Remember:** Use **Entra ID + managed identity** for apps and **user delegation SAS** (short-lived, narrow) for clients. Choose **ZRS/GZRS** for production. Use **lifecycle rules** to move old data to cheaper tiers. Disable **shared key** access and **public blob access**.

**Before you read this:** [03 - Managed Identities and RBAC](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [04 - Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md); C# async and streams.

---

## 1. Storage Accounts: The Container for Everything

### 🧭 In a Nutshell

A **storage account** is the top-level Azure resource that provides a unique namespace and endpoints for its services:

```text
https://stcpsdocsprodweu.blob.core.windows.net    (Blob)
https://stcpsdocsprodweu.queue.core.windows.net   (Queue)
https://stcpsdocsprodweu.table.core.windows.net   (Table)
https://stcpsdocsprodweu.file.core.windows.net    (Files)
https://stcpsdocsprodweu.dfs.core.windows.net     (Data Lake Gen2, if hierarchical namespace enabled)
```

| Account type | Use |
|---|---|
| **Standard general-purpose v2** | Default for almost everything (blobs, queues, tables, files) |
| Premium block blobs | Low-latency, high-transaction blob workloads |
| Premium file shares | High-performance SMB/NFS |
| Premium page blobs | Unmanaged disks (rare today) |

**Data Lake Storage Gen2** = a general-purpose v2 account with **hierarchical namespace** enabled (real directories, POSIX ACLs) for analytics.

### 🎯 Why Do We Need It?

Files don't belong in databases (expensive, bloats backups) or on app servers (lost on scale-in/redeploy, not shared). Object storage is cheap, durable (11+ nines), and accessible from anywhere with HTTP.

### 🌍 Real-Life Analogy

A storage account is a **warehouse building** with an address. Inside are different areas: shelving for boxes (blobs), a conveyor belt for tasks (queues), filing cabinets with index cards (tables), and a shared office drive (files).

### ⚙️ How It Actually Works

- Account names are **globally unique**, 3-24 lowercase letters/digits.
- Scalability targets per account (requests/sec, ingress/egress) are high but finite; very high-scale apps spread across multiple accounts. Partitioning in blob storage is by **account + container + blob name** - avoid timestamp-only prefixes for very high write rates.
- All data is encrypted at rest (Microsoft-managed keys by default; CMK optional, see [11](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)).

### 🔑 Key Takeaways

- A storage account = namespace + endpoints for blob/queue/table/file. Use Standard GPv2 unless you need Premium performance.

---

## 2. Redundancy: LRS, ZRS, GRS, GZRS

### 🧭 In a Nutshell

Azure Storage always keeps **multiple copies** of your data. You choose how they're spread:

| Option | Copies | Survives | Notes |
|---|---|---|---|
| **LRS** (locally redundant) | 3 in one datacenter | Disk/rack failure | Cheapest; not for important prod data |
| **ZRS** (zone-redundant) | 3 across availability zones | Datacenter (zone) failure | Recommended baseline for prod |
| **GRS** (geo-redundant) | LRS in primary + LRS in paired region (async) | Region disaster (after failover) | Secondary not readable |
| **RA-GRS** | GRS + read access to secondary | Region outage for reads | `...-secondary.blob.core.windows.net` |
| **GZRS** | ZRS in primary + LRS in secondary (async) | Zone + region | Best durability/availability |
| **RA-GZRS** | GZRS + read access to secondary | Zone + region, reads during outage | Highest |

### 🎯 Why Do We Need It?

To meet availability and disaster recovery requirements: a lost case document can mean a legal problem.

### ⚙️ How It Actually Works

- Replication to the secondary region is **asynchronous** - the **Last Sync Time** property shows how current it is (RPO typically under 15 minutes, not guaranteed).
- **Account failover** (customer-managed) promotes the secondary to primary during a regional disaster; data not yet replicated can be lost; after failover, the account is LRS until reconfigured.
- Read-access options let apps read from the secondary when the primary is down (`GeoRedundantSecondaryUri` in the SDK client options).

### 🏭 Real Production Example

CPS documents: **RA-GZRS** - zone failures are invisible; during a regional outage, case workers can still **view** documents from the secondary (SDK configured with `GeoRedundantSecondaryUri`), while uploads queue until failover or recovery.

```csharp
var options = new BlobClientOptions
{
    GeoRedundantSecondaryUri = new Uri("https://stcpsdocsprodweu-secondary.blob.core.windows.net/")
};
var service = new BlobServiceClient(new Uri("https://stcpsdocsprodweu.blob.core.windows.net/"), credential, options);
// Reads automatically retry against the secondary on failure (GET/HEAD only)
```

### 🔑 Key Takeaways

- Prod: **ZRS** minimum; **GZRS/RA-GZRS** when you need regional DR. Geo-replication is async - understand RPO and Last Sync Time.

---

## 3. Blob Storage: Containers, Blob Types and Access Tiers

### 🧭 In a Nutshell

- **Container** = a folder-like grouping of blobs inside an account (`case-documents`, `decisions`, `exports`). Access policies and RBAC can be scoped to a container.
- **Blob** = a file. Names can include `/` to simulate folders (`CASE-1001/passport.pdf`).
- **Blob types:**
  - **Block blobs** - files and documents (up to ~190 TiB), uploaded in blocks; the default.
  - **Append blobs** - append-only (logs).
  - **Page blobs** - random read/write 512-byte pages (VM disks).
- **Access tiers** (block blobs):

| Tier | Storage cost | Access cost | Minimum retention (early deletion fee) | Latency |
|---|---|---|---|---|
| **Hot** | Highest | Lowest | None | ms |
| **Cool** | Lower | Higher | 30 days | ms |
| **Cold** | Lower still | Higher still | 90 days | ms |
| **Archive** | Lowest | Highest + **rehydration** | 180 days | **Hours** (offline; rehydrate to hot/cool: up to 15 h standard, faster with high priority) |

- **Metadata** (key-value on a blob) and **blob index tags** (queryable key-values, e.g. `caseId=CASE-1001`, `scanResult=clean`) help organize and find blobs.

### 🎯 Why Do We Need It?

Documents are accessed heavily in the first weeks of a case, rarely after closure, and must be kept for years. Tiers can cut storage costs dramatically.

### 🌍 Real-Life Analogy

Hot = **your desk**, cool/cold = **the filing cabinet down the hall**, archive = **the offsite warehouse** - cheap, but you request a box and wait until tomorrow.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    U[Upload] --> HOT[Hot: active cases]
    HOT -->|"30 days after last modification"| COOL[Cool]
    COOL -->|"case closed + 180 days"| COLD[Cold]
    COLD -->|"2 years"| ARCH[Archive]
    ARCH -->|"7 years"| DEL[Delete]
    ARCH -. rehydrate on legal request .-> HOT
```

### 💻 Practical Implementation

**Simple - upload and download with managed identity:**

```csharp
// dotnet add package Azure.Storage.Blobs
using Azure.Identity;
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;

var service = new BlobServiceClient(new Uri("https://stcpsdocsdevweu.blob.core.windows.net/"), new DefaultAzureCredential());
BlobContainerClient container = service.GetBlobContainerClient("case-documents");

BlobClient blob = container.GetBlobClient("CASE-1001/passport.pdf");
await using (var file = File.OpenRead("passport.pdf"))
{
    await blob.UploadAsync(file, new BlobUploadOptions
    {
        HttpHeaders = new BlobHttpHeaders { ContentType = "application/pdf" },
        Metadata = new Dictionary<string, string> { ["uploadedBy"] = "3f2c-oid" },
        Tags = new Dictionary<string, string> { ["caseId"] = "CASE-1001", ["scanResult"] = "pending" }
    });
}

BlobDownloadResult result = await blob.DownloadContentAsync();
Console.WriteLine($"{result.Details.ContentType}, {result.Content.ToMemory().Length} bytes");
// Output: application/pdf, 482113 bytes
```

**Production - streaming, concurrency control and listing:**

```csharp
// Stream large files without loading into memory, with parallel block upload
await blob.UploadAsync(stream, new BlobUploadOptions
{
    TransferOptions = new Azure.Storage.StorageTransferOptions { MaximumConcurrency = 4, MaximumTransferSize = 8 * 1024 * 1024 },
    Conditions = new BlobRequestConditions { IfNoneMatch = Azure.ETag.All }   // fail if blob already exists (no overwrite)
}, ct);

// Optimistic concurrency when updating: only overwrite if unchanged since we read it
BlobProperties props = await blob.GetPropertiesAsync(cancellationToken: ct);
await blob.UploadAsync(newContent, new BlobUploadOptions
{
    Conditions = new BlobRequestConditions { IfMatch = props.ETag }   // 412 Precondition Failed if someone else changed it
}, ct);

// List one case's documents (prefix = virtual folder)
await foreach (BlobItem item in container.GetBlobsAsync(BlobTraits.Metadata, prefix: "CASE-1001/", cancellationToken: ct))
    Console.WriteLine($"{item.Name} {item.Properties.ContentLength} {item.Properties.AccessTier}");
// Output:
// CASE-1001/passport.pdf 482113 Hot
// CASE-1001/payslip.pdf 120332 Hot

// Find blobs by index tag across containers
await foreach (TaggedBlobItem t in service.FindBlobsByTagsAsync("\"scanResult\" = 'malicious'"))
    Console.WriteLine($"Quarantine: {t.BlobContainerName}/{t.BlobName}");
```

### 🔑 Key Takeaways

- Block blobs in containers; organize with prefixes, metadata and index tags. Tiers trade storage cost vs access cost/latency; archive needs hours to rehydrate.

---

## 4. Securing Storage: Entra ID, SAS and Network Rules

### 🧭 In a Nutshell

Ways to authorize requests to storage:

| Method | How | Recommendation |
|---|---|---|
| **Entra ID (RBAC)** | OAuth token; roles like Storage Blob Data Reader/Contributor | ✅ Default for apps and users |
| **Shared Key** (account keys) | Two 512-bit keys = full control of the account | ❌ Disable (`allowSharedKeyAccess: false`) |
| **SAS (Shared Access Signature)** | Signed URL granting limited permissions for limited time | ✅ For clients without Entra identity - use **user delegation SAS** |
| Anonymous public read | Container-level public access | ❌ Disable at account level (except deliberate public static content) |

**SAS types:**
- **User delegation SAS** - signed with an Entra-based **user delegation key**; respects RBAC of the signer; max 7 days; can be revoked by revoking delegation keys. ✅ Preferred.
- **Service SAS** / **Account SAS** - signed with the account key; revocation requires rotating the key (or using a stored access policy for service SAS). Avoid when possible.

### 🎯 Why Do We Need It?

Clients (browsers, partners) often need to upload/download files **directly** to storage - avoiding streaming large files through your API (which costs CPU, memory, bandwidth and hits request limits/WAF body limits). A SAS gives them a narrowly scoped, short-lived permission.

### 🌍 Real-Life Analogy

A SAS is a **valet key**: it starts the car and drives a few kilometers, but doesn't open the trunk or glovebox, and it stops working tonight. The **valet key pattern** is exactly the cloud design pattern name.

### ⚙️ How It Actually Works

**Direct browser upload (valet key pattern):**

```mermaid
sequenceDiagram
    participant B as Browser (case worker / citizen)
    participant API as Case API
    participant ST as Blob Storage
    participant EG as Event Grid
    participant F as Function
    B->>API: POST /cases/CASE-1001/documents/upload-url {fileName, size, type}
    API->>API: AuthZ: can user upload to this case? validate type/size
    API->>ST: Get user delegation key (managed identity)
    API-->>B: SAS URL (write-only, single blob, 10 min, HTTPS only)
    B->>ST: PUT blob directly (large file never touches API)
    ST->>EG: BlobCreated
    EG->>F: Process / scan / attach to case
```

### 💻 Practical Implementation

```csharp
using Azure.Storage.Sas;

public sealed class UploadUrlService(BlobServiceClient service)
{
    public async Task<Uri> CreateUploadUrlAsync(string caseId, string fileName, CancellationToken ct)
    {
        // User delegation key: signed with Entra identity (the API's managed identity), valid up to 7 days; cache it
        var now = DateTimeOffset.UtcNow;
        UserDelegationKey key = await service.GetUserDelegationKeyAsync(now.AddMinutes(-5), now.AddHours(1), ct);

        string blobName = $"incoming/{caseId}/{Guid.NewGuid():N}-{Path.GetFileName(fileName)}";
        var sas = new BlobSasBuilder
        {
            BlobContainerName = "case-documents",
            BlobName = blobName,
            Resource = "b",                                 // single blob
            StartsOn = now.AddMinutes(-5),                  // tolerate clock skew
            ExpiresOn = now.AddMinutes(10),                 // short-lived
            Protocol = SasProtocol.Https
        };
        sas.SetPermissions(BlobSasPermissions.Create | BlobSasPermissions.Write);   // no read, no delete, no list

        var uri = new BlobUriBuilder(service.Uri)
        {
            BlobContainerName = sas.BlobContainerName,
            BlobName = blobName,
            Sas = sas.ToSasQueryParameters(key, service.AccountName)
        };
        return uri.ToUri();
    }
}
// Output (example): https://stcpsdocsprodweu.blob.core.windows.net/case-documents/incoming/CASE-1001/9f2c...-passport.pdf?skoid=...&sv=2024-...&se=2026-12-24T10%3A20Z&sr=b&sp=cw&sig=...
```

The API's identity needs **Storage Blob Delegator** (to get delegation keys) plus a data role covering the permissions it delegates (e.g. Storage Blob Data Contributor on the container). The storage account needs **CORS** rules allowing the SPA origin for `PUT`.

**Network:** production accounts use private endpoints with public access disabled. But browsers on the internet must reach the account for direct uploads! Options: (1) a separate **"ingest" account** with public endpoint restricted to SAS-only, no shared key, malware scanning, and short-lived SAS; documents are moved to the private "documents" account after scanning; or (2) route uploads through Front Door to the storage origin. CPS uses option 1.

### 🏭 Real Production Example

**Failure:** a developer generated an **account SAS** with full permissions valid for one year for a partner "temporarily", and it was pasted in a support ticket. Since an account SAS is signed with the account key, the only way to revoke it was to **rotate the account key** - which broke two legacy services still using connection strings. After the incident: shared key disabled, only user delegation SAS (max 1 hour) allowed, and an Azure Policy audits accounts with shared key enabled.

### 🔑 Key Takeaways

- Apps: managed identity + data roles. Clients: **user delegation SAS**, minimal permissions, short expiry, HTTPS only. Disable shared key and anonymous access.

---

## 5. Data Protection and Lifecycle Management

### 🧭 In a Nutshell

| Feature | Protects against |
|---|---|
| **Soft delete for blobs/containers** | Accidental deletes/overwrites (restore within retention, e.g. 14 days) |
| **Blob versioning** | Overwrites - every change keeps the previous version |
| **Point-in-time restore** | Bulk corruption - restore block blobs to an earlier time |
| **Change feed** | Audit/processing of every change (ordered log) |
| **Immutable storage (WORM)** | Tampering/deletion - time-based retention or legal hold (compliance, ransomware) |
| **Resource lock** | Deleting the account |
| **Object replication** | Async copy of blobs to another account/region |

**Lifecycle management** policies automatically move blobs between tiers or delete them based on age (since creation, last modification or last access - if access tracking is enabled), prefixes and index tags.

### 🏭 Real Production Example

CPS decisions container uses **time-based immutability** (7 years, legal requirement) - not even admins can delete or modify. Documents container: versioning + soft delete (14 days). Lifecycle policy:

```json
{
  "rules": [
    {
      "name": "case-documents-tiering",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": { "blobTypes": [ "blockBlob" ], "prefixMatch": [ "case-documents/" ] },
        "actions": {
          "baseBlob": {
            "tierToCool":    { "daysAfterModificationGreaterThan": 30 },
            "tierToCold":    { "daysAfterModificationGreaterThan": 180 },
            "tierToArchive": { "daysAfterModificationGreaterThan": 730 },
            "delete":        { "daysAfterModificationGreaterThan": 2555 }
          },
          "version":  { "delete": { "daysAfterCreationGreaterThan": 90 } },
          "snapshot": { "delete": { "daysAfterCreationGreaterThan": 90 } }
        }
      }
    }
  ]
}
```

```bash
az storage account management-policy create -g rg-cps-data-prod-weu --account-name stcpsdocsprodweu --policy @lifecycle.json
```

**Failure:** a bug in a cleanup job deleted 2,000 documents. **Soft delete** allowed restoring them all (`UndeleteAsync` in a loop over deleted blobs) within an hour. Without versioning/soft delete, they'd have been gone.

**Cost gotcha:** versioning + frequent overwrites = many versions billed. The lifecycle rule above deletes old versions after 90 days.

### 🔑 Key Takeaways

- Turn on soft delete + versioning for important data; immutability for compliance. Automate tiering and deletion with lifecycle policies (including old versions).

---

## 6. Queue Storage, Table Storage and Azure Files

### 🧭 In a Nutshell

**Queue Storage:** simple, cheap queues inside a storage account. Messages up to **64 KB**, default TTL 7 days (can be infinite), at-least-once delivery with a **visibility timeout** (a received message is hidden for N seconds; if not deleted, it reappears), poison queue after max dequeue count (in Functions: 5).

**Table Storage:** schemaless NoSQL store of **entities** keyed by `PartitionKey` + `RowKey`, cheap and fast for key lookups; limited querying (no secondary indexes). **Cosmos DB for Table** offers the same API with global distribution and indexing.

**Azure Files:** managed file shares over **SMB** (Windows/Linux) and **NFS** (Linux, Premium), mountable by VMs, containers (Container Apps/AKS volumes), on-prem machines; **Azure File Sync** caches shares on Windows servers.

### ⚙️ How It Actually Works

**Storage Queue vs Service Bus** - a top interview question:

| | Storage Queue | Service Bus queue |
|---|---|---|
| Max message size | 64 KB | 256 KB (Standard) / up to 100 MB (Premium) |
| Ordering (FIFO) | Not guaranteed | Sessions give FIFO per session |
| Dead-letter queue | No (poison queue pattern by consumers/Functions) | Built-in DLQ |
| Duplicate detection | No | Yes |
| Transactions | No | Yes |
| Topics / pub-sub | No | Yes |
| Queue size | Up to the account capacity (huge) | Up to 80 GB (namespace limits) |
| Protocol | HTTP/REST | AMQP (+ HTTP) |
| Cost | Very cheap | Higher |
| Use | Simple background jobs, huge backlogs | Enterprise messaging, workflows, ordering |

### 💻 Practical Implementation

```csharp
// dotnet add package Azure.Storage.Queues
var queue = new QueueClient(new Uri("https://stcpsdocsdevweu.queue.core.windows.net/thumbnail-jobs"), new DefaultAzureCredential(),
    new QueueClientOptions { MessageEncoding = QueueMessageEncoding.Base64 });   // match Functions' default encoding
await queue.SendMessageAsync(JsonSerializer.Serialize(new { blob = "CASE-1001/passport.pdf" }));

QueueMessage[] msgs = await queue.ReceiveMessagesAsync(maxMessages: 10, visibilityTimeout: TimeSpan.FromMinutes(2));
foreach (var m in msgs)
{
    Console.WriteLine($"{m.MessageId} dequeued {m.DequeueCount}x");
    await queue.DeleteMessageAsync(m.MessageId, m.PopReceipt);   // must delete, otherwise it reappears
}

// dotnet add package Azure.Data.Tables
var table = new TableClient(new Uri("https://stcpsdocsdevweu.table.core.windows.net/"), "CaseCounters", new DefaultAzureCredential());
await table.UpsertEntityAsync(new TableEntity("2026-12", "WEB") { ["Submitted"] = 1520 });
TableEntity e = await table.GetEntityAsync<TableEntity>("2026-12", "WEB");
Console.WriteLine(e["Submitted"]);   // Output: 1520
```

### 🏭 Real Production Example

- CPS uses a Storage Queue for **thumbnail generation** (cheap, tolerant of delays and duplicates) but **Service Bus** for case workflow commands (needs DLQ, sessions, duplicate detection).
- The legacy OCR VM reads input files from an **Azure Files** share mounted via SMB over the private endpoint (the vendor software only supports file paths).

**Failure (encoding):** messages sent from a .NET app without Base64 encoding failed in the queue-triggered Function with "message is not a valid Base64 string" → poison queue. Fix: `QueueMessageEncoding.Base64` on the client (Functions expects Base64 by default) or configure the Functions extension's `messageEncoding`.

### 🔑 Key Takeaways

- Storage Queue = simple, cheap, 64 KB; Service Bus = enterprise features. Table Storage = cheap key-value; Azure Files = managed SMB/NFS shares.

---

## Where It's Used in Real Projects

**CPS storage layout**

| Account | Redundancy | Network | Containers / services | Protection |
|---|---|---|---|---|
| `stcpsingestprodweu` | ZRS | Public endpoint, SAS-only uploads, no shared key | `incoming` | Defender malware scanning, lifecycle delete after 2 days |
| `stcpsdocsprodweu` | RA-GZRS | Private endpoint only | `case-documents`, `decisions` (immutable), `exports` | Versioning, soft delete, CMK, lock |
| `stcpsfuncprodweu` | ZRS | Private endpoint | Functions host storage | - |

**Processing a clean upload (Function, Event Grid-triggered)**

```csharp
[Function(nameof(OnMalwareScanResult))]
public async Task OnMalwareScanResult([EventGridTrigger] EventGridEvent evt, CancellationToken ct)
{
    // Defender for Storage publishes scan results as Event Grid events
    var data = evt.Data.ToObjectFromJson<ScanResultData>()!;
    var source = new BlobClient(new Uri(data.BlobUri), credential);
    if (data.ScanResultType != "No threats found")
    {
        logger.LogWarning("Malicious upload {Blob}", data.BlobUri);
        return; // quarantine handled by a separate rule; notify case worker
    }

    string caseId = source.Name.Split('/')[1];
    var target = docs.GetBlobContainerClient("case-documents").GetBlobClient($"{caseId}/{Path.GetFileName(source.Name)}");
    await target.SyncCopyFromUriAsync(source.Uri, cancellationToken: ct);   // server-side copy (target identity needs read access on source)
    await source.DeleteIfExistsAsync(cancellationToken: ct);
}
public record ScanResultData(string BlobUri, string ScanResultType);
```

---

## Which One Should I Use?

| Need | Choice |
|---|---|
| Documents, images, backups, exports | Blob Storage (block blobs) |
| Big data analytics with directories/ACLs | Data Lake Storage Gen2 (hierarchical namespace) |
| Lift-and-shift app needing a file share | Azure Files |
| Simple background job queue, very large backlog | Storage Queue |
| Reliable enterprise messaging (DLQ, ordering, pub/sub) | Service Bus |
| Cheap key-value lookups | Table Storage (or Cosmos DB for Table for global/indexed) |
| Clients upload/download directly | Blob + user delegation SAS (valet key) |
| Static website (SPA) | Blob static website + Front Door |

---

## Common Mistakes

**Security**
- Account keys in connection strings; long-lived account SAS tokens.
- Public containers created "for testing".
- Forgetting CORS for browser direct uploads (or `*` origins in prod).

**Data**
- No soft delete/versioning on important containers.
- Archiving data that is still accessed (rehydration delays and costs, early deletion fees).
- Unbounded versions → surprise costs.

**Performance**
- Streaming large files through the API instead of SAS direct upload.
- Loading entire blobs into memory (`DownloadContentAsync` for GB-sized files) - use streams.

**Design**
- Using Storage Queues where you need DLQ/ordering/transactions.
- Not handling `DequeueCount`/poison messages.

---

## Try It Yourself

**Exercise 1 (easy):** Choose redundancy: (a) dev test data, (b) production documents with regional DR requirement and read access during outages, (c) Functions host storage in prod.

**Exercise 2 (medium):** Write a method that returns a **read-only** user delegation SAS URL for a single blob valid for 15 minutes.

**Exercise 3 (medium):** Design a lifecycle policy: exports deleted after 30 days; documents to cool after 60 days since last access, archive after 3 years, delete after 10 years.

### Answers

**1.** (a) LRS. (b) RA-GZRS. (c) ZRS.

**2.**

```csharp
public async Task<Uri> GetReadUrlAsync(BlobServiceClient svc, string container, string blobName, CancellationToken ct)
{
    var now = DateTimeOffset.UtcNow;
    var key = await svc.GetUserDelegationKeyAsync(now.AddMinutes(-5), now.AddMinutes(20), ct);
    var sas = new BlobSasBuilder
    {
        BlobContainerName = container, BlobName = blobName, Resource = "b",
        StartsOn = now.AddMinutes(-5), ExpiresOn = now.AddMinutes(15), Protocol = SasProtocol.Https
    };
    sas.SetPermissions(BlobSasPermissions.Read);
    return new BlobUriBuilder(svc.Uri) { BlobContainerName = container, BlobName = blobName,
        Sas = sas.ToSasQueryParameters(key, svc.AccountName) }.ToUri();
}
```

**3.**

```json
{
  "rules": [
    { "name": "exports-cleanup", "enabled": true, "type": "Lifecycle",
      "definition": { "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["exports/"] },
        "actions": { "baseBlob": { "delete": { "daysAfterModificationGreaterThan": 30 } } } } },
    { "name": "documents-tiering", "enabled": true, "type": "Lifecycle",
      "definition": { "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["case-documents/"] },
        "actions": { "baseBlob": {
          "tierToCool": { "daysAfterLastAccessTimeGreaterThan": 60 },
          "tierToArchive": { "daysAfterModificationGreaterThan": 1095 },
          "delete": { "daysAfterModificationGreaterThan": 3650 } } } } }
  ]
}
```

(Requires last access time tracking enabled on the account for `daysAfterLastAccessTimeGreaterThan`.)

---

## Interview Questions

### Q1. ⭐ Explain the storage redundancy options.

> **Answer:** LRS keeps 3 copies in one datacenter; ZRS spreads 3 copies across availability zones; GRS adds asynchronous replication to the paired region (LRS there); GZRS combines ZRS in the primary with geo-replication. RA- variants allow reading from the secondary. Geo-replication is async, so failover may lose recent writes (check Last Sync Time).

---

### Q2. ⭐ What are the blob access tiers and their trade-offs?

> **Answer:** Hot (highest storage cost, lowest access cost), Cool (30-day minimum), Cold (90-day minimum), Archive (lowest storage cost, offline, 180-day minimum, rehydration takes hours). Choose by access frequency and use lifecycle management to move data automatically.

---

### Q3. ⭐ What is a SAS and which type should you use?

> **Answer:** A Shared Access Signature is a signed URL granting specific permissions on storage resources for a limited time. Prefer a user delegation SAS, signed with Entra credentials, respecting RBAC and revocable via delegation keys; use minimal permissions, short expiry and HTTPS. Account/service SAS rely on account keys and are harder to revoke.

---

### Q4. ⭐ Storage Queue vs Service Bus?

> **Answer:** Storage Queue is simple and cheap: 64 KB messages, at-least-once, no ordering, no built-in DLQ, very large backlogs. Service Bus is enterprise messaging: larger messages, sessions/FIFO, DLQ, duplicate detection, transactions, topics/subscriptions, scheduled messages. Use Service Bus for business workflows.

---

### Q5. How do you let a browser upload a large file securely?

> **Answer:** Valet key pattern: the API authorizes the user and returns a short-lived, write-only user delegation SAS for one blob; the browser uploads directly to Blob Storage (CORS configured); a BlobCreated event triggers scanning and processing. The file never passes through the API.

---

### Q6. How do you protect blobs from accidental deletion or ransomware?

> **Answer:** Enable soft delete for blobs and containers, versioning, point-in-time restore, immutable storage (time-based retention/legal hold) for compliance data, resource locks on the account, disable shared key access, use least-privilege RBAC and Defender for Storage.

---

Prev: [Governance, Azure Policy, Defender for Cloud and Cost](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md) · Up: [Azure](README.md) · Next: [Service Bus: Queues, Topics, DLQ and Sessions](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md)

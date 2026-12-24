# Azure Fundamentals: Cloud Concepts, Subscriptions, Resource Groups and Regions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [The Case Processing System We Use in Every Note](#the-case-processing-system-we-use-in-every-note)
- [1. Cloud Concepts and the Shared Responsibility Model](#1-cloud-concepts-and-the-shared-responsibility-model)
- [2. IaaS, PaaS, Serverless and SaaS](#2-iaas-paas-serverless-and-saas)
- [3. The Azure Hierarchy: Tenant, Management Groups, Subscriptions, Resource Groups](#3-the-azure-hierarchy-tenant-management-groups-subscriptions-resource-groups)
- [4. Regions, Region Pairs and Availability Zones](#4-regions-region-pairs-and-availability-zones)
- [5. Azure Resource Manager (ARM)](#5-azure-resource-manager-arm)
- [6. Azure Portal, Azure CLI, PowerShell and Cloud Shell](#6-azure-portal-azure-cli-powershell-and-cloud-shell)
- [7. Naming, Tags, Quotas and SLAs](#7-naming-tags-quotas-and-slas)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

**Microsoft Azure** is Microsoft's public cloud: a huge set of data centers around the world from which you rent computing power, storage, databases, networking and hundreds of ready-made services, and pay only for what you use. Instead of buying servers, you send a request ("give me a web server with 2 CPUs in West Europe") and Azure creates it in seconds.

This note explains the **foundation everything else is built on**: what "cloud" really means, who is responsible for what, the different service models (IaaS/PaaS/serverless), how Azure organizes resources (tenant → management group → subscription → resource group → resource), where resources physically live (regions and availability zones), and the engine that creates every resource (**Azure Resource Manager**). You will also learn the tools you use every day: the Portal, the Azure CLI and Cloud Shell.

> **Remember:** Every Azure resource lives in **one resource group**, inside **one subscription**, inside **one Entra ID tenant**, and is deployed to a **region**. Every create/update/delete goes through **Azure Resource Manager**.

**Before you read this:** basic understanding of what a web application, a database and HTTP are. No Azure experience is needed. C# examples assume .NET 8 or later ([02-DotNet-and-ASP-NET-Core](../../02-DotNet-and-ASP-NET-Core/README.md)).

---

## The Case Processing System We Use in Every Note

To keep the notes connected, every file uses the same enterprise application: a **Case Processing System (CPS)**. Citizens or customers submit "cases" (for example an insurance claim or a permit application) with supporting documents. Case workers review them, and background processes validate documents, send notifications and keep an audit trail.

```mermaid
flowchart LR
    U[Client: Web / Mobile / Partner] --> FD[Azure Front Door + WAF]
    FD --> APIM[API Management]
    APIM --> API[".NET Case API (App Service / Container Apps)"]
    API --> SQL[(Azure SQL: cases)]
    API --> BLOB[(Blob Storage: documents)]
    API --> SB[[Service Bus: case-events]]
    SB --> FN[Azure Functions: processors]
    FN --> COSMOS[(Cosmos DB: audit timeline)]
    FN --> SQL
    API --> REDIS[(Redis cache)]
    API -.secrets.-> KV[Key Vault]
    API -.telemetry.-> AI[Application Insights]
    FN -.telemetry.-> AI
```

| Piece | Azure service | Covered in |
|---|---|---|
| Global entry, TLS, WAF | Azure Front Door | [05](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md) |
| API gateway, JWT validation, rate limits | API Management | [09](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md) |
| Case API (ASP.NET Core) | App Service / Container Apps | [06](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md), [08](08-Azure-Containers-Container-Apps-ACR-and-AKS.md) |
| Background processing | Azure Functions | [07](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md) |
| Users and app identities | Entra ID, managed identity | [02](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md), [03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md) |
| Private network | VNet, Private Endpoints | [04](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md) |
| Secrets and config | Key Vault, App Configuration | [10](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md) |
| Documents | Blob Storage | [12](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md) |
| Commands and events | Service Bus, Event Grid | [13](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md), [14](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md) |
| Data | Azure SQL, Cosmos DB, Redis | [15](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md), [16](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md), [17](17-Azure-Cache-for-Redis-Caching-Patterns-and-Distributed-Sessions.md) |
| Telemetry | Application Insights, Log Analytics | [18](18-Azure-Monitoring-Application-Insights-Azure-Monitor-Log-Analytics-and-KQL.md) |
| Deployment | Bicep, Azure DevOps | [19](19-Azure-Infrastructure-as-Code-ARM-Bicep-and-Terraform.md), [20](20-Azure-CI-CD-Azure-DevOps-Pipelines-Deployment-Strategies-and-Rollback.md) |

The complete picture, with request flows and failure handling, is in [22 - End-to-End Case Processing System](22-Azure-End-to-End-Case-Processing-System-Production-Architecture.md).

---

## 1. Cloud Concepts and the Shared Responsibility Model

### 🧭 In a Nutshell

**Cloud computing** means renting IT resources (servers, storage, databases, networks, software) over the internet, on demand, and paying per use. Azure owns the buildings, power, cooling, hardware and the virtualization layer; you consume capacity through an API.

Five characteristics define "real" cloud (from the NIST definition):

| Characteristic | Meaning in plain words |
|---|---|
| On-demand self-service | You create resources yourself in minutes, no ticket to an infrastructure team |
| Broad network access | Everything is reachable through standard networks and APIs |
| Resource pooling | Many customers share the same physical hardware, isolated from each other (**multi-tenancy**) |
| Rapid elasticity | Scale up/out when busy, scale down when quiet |
| Measured service | You pay per second/hour/GB/request used |

### 🎯 Why Do We Need It?

| On-premises problem | How the cloud helps |
|---|---|
| Buying servers takes weeks and large upfront money (**CapEx**, capital expenditure) | Pay monthly for usage (**OpEx**, operational expenditure) |
| You must size for peak load, so hardware sits idle most of the year | Scale with demand; pay less at night |
| One data center = one disaster away from downtime | Deploy to multiple zones and regions |
| Your team patches OS, hardware, databases | Managed (PaaS) services patch themselves |
| Global users suffer latency | Deploy close to users in 60+ regions |

### 🌍 Real-Life Analogy

Owning servers is like **owning a car**: you pay upfront, pay for insurance and repairs, and it sits in the garage 95% of the time. The cloud is like **using taxis and rental cars**: you pay per trip, pick the right vehicle for each journey (a van to move house, a small car for the city), and someone else handles the maintenance.

### ⚙️ How It Actually Works

Azure data centers contain racks of physical servers. A hypervisor (Azure's customized Hyper-V) splits each physical server into many isolated **virtual machines**. A control system called the **Fabric Controller** decides which physical machine runs your VM, watches hardware health and moves workloads away from failing hardware. Above that, PaaS services (App Service, Azure SQL, Functions) are just Microsoft-managed fleets of VMs and containers with automation for patching, scaling and failover.

**Shared responsibility model** - security and operations are split between Microsoft and you, and the split depends on the service model:

| Responsibility | On-prem | IaaS (VM) | PaaS (App Service, Azure SQL) | SaaS (Microsoft 365) |
|---|---|---|---|---|
| Physical data center, network, hosts | You | Microsoft | Microsoft | Microsoft |
| Operating system patching | You | **You** | Microsoft | Microsoft |
| Runtime / middleware (.NET, IIS, SQL engine) | You | **You** | Microsoft | Microsoft |
| Application code | You | You | **You** | Microsoft |
| Network controls (NSG, firewall rules, private access) | You | You | **You** (configuration) | Microsoft |
| Identity, access, data classification | **You** | **You** | **You** | **You** |

> Whatever the model, **your data, your identities and who can access them are always your responsibility.**

### 🏭 Real Production Example

The CPS team moved from two on-premises Windows servers (IIS + SQL Server) to Azure:

- **Before:** the infrastructure team patched Windows monthly; an end-of-month spike of case submissions caused timeouts; a failed RAID controller once caused 9 hours of downtime.
- **After:** the API runs on App Service (PaaS, OS patched by Microsoft, autoscale on CPU), data runs on Azure SQL (automatic backups, built-in high availability), and the team is still responsible for **code, Entra ID access, network rules and data protection**.
- **Failure handled differently:** when a host fails, App Service moves the app to another instance automatically. The team only sees a short blip in Application Insights.

### 🔑 Key Takeaways

- Cloud = on-demand, elastic, pay-per-use resources reached through APIs.
- The more managed the service, the less you operate - but **identity, data and access are always yours**.

---

## 2. IaaS, PaaS, Serverless and SaaS

### 🧭 In a Nutshell

The **service model** describes how much of the stack you manage:

- **IaaS (Infrastructure as a Service):** you rent virtual machines, disks and networks. You manage the OS and everything above. Example: Azure Virtual Machines.
- **PaaS (Platform as a Service):** you deploy your code or data; Azure manages OS, runtime, patching and scaling infrastructure. Example: App Service, Azure SQL Database.
- **Serverless:** a PaaS flavour where you don't think about servers at all - code runs in response to events, scales to zero, and you pay per execution. Example: Azure Functions (Consumption/Flex Consumption), Logic Apps, Container Apps scaled to zero.
- **SaaS (Software as a Service):** complete software you just use. Example: Microsoft 365, Dynamics 365.

### 🎯 Why Do We Need It?

Each model trades **control** for **convenience**. Picking the wrong one means either too much operations work (VMs for a simple API) or not enough control (serverless for a workload needing a custom OS driver).

### 🌍 Real-Life Analogy

**Pizza as a Service:**

| Model | Pizza version | You do |
|---|---|---|
| On-prem | Make pizza at home | Everything: oven, dough, toppings, table |
| IaaS | Rent a kitchen | Buy ingredients, cook, serve |
| PaaS | Take-and-bake pizza | Bake it and serve |
| Serverless | Pizza by the slice, pay per slice | Eat |
| SaaS | Dining out | Just enjoy |

### ⚙️ How It Actually Works

```mermaid
flowchart TB
    subgraph You manage
      A[Application code]
      B[Data]
    end
    subgraph "IaaS: you also manage"
      C[Runtime .NET]
      D[OS + patches]
    end
    subgraph "Azure always manages"
      E[Virtualization]
      F[Servers, storage, network]
      G[Data center]
    end
    A --> C --> D --> E --> F --> G
```

In **PaaS**, the "Runtime" and "OS" boxes move to Azure. In **serverless**, even the instance count moves to Azure: the platform watches the event source (queue length, HTTP rate) and adds or removes workers automatically.

### 🏭 Real Production Example

The CPS uses a mix, which is normal in enterprises:

| CPS component | Model | Why |
|---|---|---|
| Case API | PaaS (App Service) or containers (Container Apps) | Steady HTTP traffic, team wants zero OS patching |
| Document processor | Serverless (Functions on Flex Consumption) | Bursty: 10 documents at night, 50,000 on deadline day |
| Legacy OCR engine needing a Windows driver | IaaS (VM) | Requires custom software installed on the OS |
| Email / Teams notifications | SaaS (Microsoft 365) | Already licensed |

### 💻 Practical Implementation

The same ASP.NET Core app can run on any model. The code barely changes; the hosting and operations change:

```csharp
// Program.cs - identical whether it runs on a VM, App Service or a container
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new { status = "Healthy", host = Environment.MachineName }));

app.Run();
// Output (GET /health): {"status":"Healthy","host":"dw0sdwk0000F3"}  // App Service instance name
```

### ⚖️ Comparisons

| Need | Choose |
|---|---|
| Full OS control, legacy software, lift-and-shift | IaaS (VM) |
| Web apps/APIs with minimal ops | PaaS (App Service) |
| Containers without managing Kubernetes | Container Apps |
| Event-driven, bursty, short tasks | Serverless (Functions) |
| Full Kubernetes control, many microservices | AKS (managed Kubernetes - "managed IaaS-ish") |

### ⚠️ Common Mistakes

- Lifting everything to VMs ("lift and shift") and keeping the same patching burden, then wondering why the cloud is expensive.
- Choosing serverless for long-running CPU-heavy jobs that hit execution time limits.
- Assuming PaaS means "secure by default" - public endpoints are usually **on** until you turn them off.

### 🔑 Key Takeaways

- IaaS = you manage the OS. PaaS = you manage code and data. Serverless = you manage code; the platform manages scale. SaaS = you just use it.
- Prefer **PaaS/serverless** unless you have a concrete reason for VMs.

---

## 3. The Azure Hierarchy: Tenant, Management Groups, Subscriptions, Resource Groups

### 🧭 In a Nutshell

Azure organizes everything in a tree:

```mermaid
flowchart TD
    T["Microsoft Entra ID tenant (contoso.onmicrosoft.com)"] --> RMG[Root management group]
    RMG --> MG1[MG: Platform]
    RMG --> MG2[MG: Landing Zones]
    MG2 --> MGP[MG: Production]
    MG2 --> MGN[MG: Non-Production]
    MGP --> S1[Subscription: sub-cps-prod]
    MGN --> S2[Subscription: sub-cps-dev]
    S1 --> RG1[Resource group: rg-cps-prod-weu]
    S1 --> RG2[Resource group: rg-cps-shared-prod]
    RG1 --> R1[App Service: app-cps-api-prod]
    RG1 --> R2[SQL Database: sqldb-cps-prod]
    RG1 --> R3[Key Vault: kv-cps-prod]
```

| Level | What it is | Typical use |
|---|---|---|
| **Tenant** | Your organization's instance of **Microsoft Entra ID** (identity directory). | Holds users, groups, app identities. One per company usually. |
| **Management group** | A folder of subscriptions. | Apply policies and access to many subscriptions at once. |
| **Subscription** | A **billing and access boundary** plus a container for resource groups. Each has limits (quotas). | Separate prod/non-prod, separate teams or cost centers. |
| **Resource group (RG)** | A logical folder of resources that share a **lifecycle**. | Everything for "CPS production in West Europe". |
| **Resource** | One service instance: a VM, a database, a Key Vault. | The thing you actually use. |

### 🎯 Why Do We Need It?

- **Billing:** costs are invoiced per subscription and can be broken down per resource group and tag.
- **Access control:** permissions (RBAC, [note 03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)) granted at a level **inherit downward**. Grant "Reader" on a subscription and the person can read every RG inside.
- **Governance:** Azure Policy ([note 11](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)) assigned to a management group applies to all subscriptions below.
- **Lifecycle:** delete a resource group and everything in it is deleted. Great for test environments, dangerous for prod.

### 🌍 Real-Life Analogy

A **company office building**: the tenant is the company, management groups are departments, subscriptions are each department's budget account and floor keycard, resource groups are project rooms, and resources are the desks and computers in each room. Give someone the floor key and they can enter every room on that floor (inheritance).

### ⚙️ How It Actually Works

- Every resource has a globally unique **resource ID** that encodes the hierarchy:

```text
/subscriptions/1111-2222-.../resourceGroups/rg-cps-prod-weu/providers/Microsoft.Web/sites/app-cps-api-prod
             ^ subscription        ^ resource group           ^ provider namespace/type   ^ name
```

- A resource group has a **location** too, but only to store its metadata. Resources inside it can be in **other regions**.
- A resource belongs to exactly one RG. Some resources can be **moved** between RGs/subscriptions, but not all, and moves can take time - design up front.
- A subscription trusts exactly **one** Entra tenant for sign-in.

### 🏭 Real Production Example

The CPS organization layout:

| Subscription | Resource groups | Who has access |
|---|---|---|
| `sub-platform-connectivity` | `rg-hub-network` (hub VNet, Firewall, Private DNS zones) | Platform team only |
| `sub-cps-prod` | `rg-cps-prod-weu` (app), `rg-cps-data-prod-weu` (SQL, Cosmos - locked), `rg-cps-dr-neu` (DR region) | CI/CD pipeline identity: Contributor; developers: Reader; on-call: elevated via PIM |
| `sub-cps-nonprod` | `rg-cps-dev-weu`, `rg-cps-test-weu` | Developers: Contributor |

Why split data into its own RG? The data RG has a **CanNotDelete lock** and a different lifecycle - you redeploy the app many times a day but must never accidentally delete the database.

**Failure example:** a developer ran a cleanup script `az group delete -n rg-cps-test-weu` with the wrong subscription selected. Because prod resources were in a different subscription *and* the data RG had a delete lock, nothing in prod was lost. Lesson: separate subscriptions for prod, and always check `az account show` before destructive commands.

### 💻 Practical Implementation

```bash
# Who am I and which subscription is active?
az login
az account show --query "{name:name, id:id, tenant:tenantId}" -o table

# Switch subscription
az account set --subscription "sub-cps-nonprod"

# Create a resource group with tags
az group create --name rg-cps-dev-weu --location westeurope \
  --tags app=cps env=dev owner=team-cases costCenter=CC1234

# List resources inside it
az resource list --resource-group rg-cps-dev-weu -o table
```

Expected output of `az account show` (shape):

```text
Name             Id                                    Tenant
---------------  ------------------------------------  ------------------------------------
sub-cps-nonprod  1111aaaa-....                          72f988bf-....
```

### ⚖️ Comparisons

| Question | Resource group | Subscription |
|---|---|---|
| Main purpose | Lifecycle grouping | Billing, quota and security boundary |
| Delete it → | Deletes all resources in it | Cancels the subscription (after a grace period) |
| Typical split | By app + environment + region | By environment (prod / non-prod) or business unit |
| Has quotas? | No | Yes (e.g. vCPUs per region) |

### ⚠️ Common Mistakes

- One giant resource group for everything - impossible to secure or clean up.
- Prod and dev in the same subscription - one misclick or one over-broad role affects prod.
- Assuming RG location restricts resource location (it does not; use Azure Policy "Allowed locations").
- Granting Owner at subscription level to developers "to get unblocked".

### 🔑 Key Takeaways

- Tenant → management group → subscription → resource group → resource.
- Access and policy **inherit downward**.
- Group by **lifecycle**; separate **prod** into its own subscription.

---

## 4. Regions, Region Pairs and Availability Zones

### 🧭 In a Nutshell

- A **region** is a geographic area containing one or more data centers connected by a low-latency network, e.g. `westeurope` (Netherlands), `northeurope` (Ireland), `eastus2`.
- An **availability zone (AZ)** is a physically separate location **inside** a region, with independent power, cooling and networking. AZ-enabled regions have at least 3 zones.
- A **region pair** is a Microsoft-defined partnership of two regions in the same geography (e.g. West Europe ↔ North Europe) used for platform updates sequencing and geo-redundant replication of some services. Some newer regions have no pair.

```mermaid
flowchart LR
    subgraph WE["Region: West Europe"]
      Z1[Zone 1<br/>data center A]
      Z2[Zone 2<br/>data center B]
      Z3[Zone 3<br/>data center C]
    end
    subgraph NE["Region: North Europe (pair)"]
      N1[Zone 1]
      N2[Zone 2]
      N3[Zone 3]
    end
    WE <-. "geo-replication (hundreds of km)" .-> NE
```

### 🎯 Why Do We Need It?

| Failure | Protection |
|---|---|
| A single server/rack fails | Multiple instances (built into most PaaS) |
| A whole data center loses power | **Availability zones** (zone-redundant deployment) |
| A whole region has an outage or disaster | **Multi-region** with geo-replication and failover |

Regions also matter for **latency** (put resources near users), **data residency** (GDPR may require EU data to stay in the EU), **service availability** (not every service/SKU is in every region) and **price** (prices differ per region).

### 🌍 Real-Life Analogy

A bank with **three branches in the same city** (zones): if one branch floods, customers walk to another. The bank also has a **head office in another city** (paired region) holding copies of all records in case the whole city is hit.

### ⚙️ How It Actually Works

- **Zonal** deployment: you pin a resource to a specific zone (e.g. a VM in zone 1).
- **Zone-redundant** deployment: the service spreads replicas across zones automatically (e.g. zone-redundant App Service plan, ZRS storage, zone-redundant Azure SQL). If a zone fails, traffic continues from the other zones, usually with no action from you.
- **Zone numbers are logical per subscription:** "zone 1" in your subscription might be a different physical data center than "zone 1" in another subscription.
- Latency between zones is typically under 2 ms round trip, so synchronous replication across zones is practical; between regions it is tens of milliseconds, so replication is usually **asynchronous** (possible data loss = RPO > 0).

### 🏭 Real Production Example

CPS requirements: 99.95%+ availability, RPO 15 minutes, RTO 1 hour, data must stay in the EU.

- **Primary region West Europe**, everything **zone-redundant**: App Service plan (3 instances across zones), Azure SQL (zone-redundant), Storage (ZRS), Service Bus Premium (zone-redundant), Key Vault (zone-resilient by default in supported regions).
- **Secondary region North Europe** for disaster recovery: Azure SQL failover group, GZRS storage, a pre-provisioned smaller App Service plan, Front Door routing to it if West Europe is unhealthy.
- **Failure:** during a zone power incident, one App Service instance and one SQL replica were lost. Requests continued; Application Insights showed a 30-second rise in latency. No one was paged because the zone-redundant design handled it.

Details: [21 - Architecture, HA and DR](21-Azure-Architecture-Well-Architected-Framework-High-Availability-and-Disaster-Recovery.md).

### 💻 Practical Implementation

```bash
# List regions and whether they support zones
az account list-locations --query "[?metadata.regionType=='Physical'].{name:name, pair:metadata.pairedRegion[0].name}" -o table

# Check which VM sizes are available in which zones
az vm list-skus --location westeurope --size Standard_D2s --zone -o table

# Create a zone-redundant App Service plan (Premium v3, 3 instances)
az appservice plan create -g rg-cps-dev-weu -n asp-cps-dev --sku P1v3 --is-linux \
  --zone-redundant --number-of-workers 3
```

### ⚖️ Comparisons

| Option | Protects against | Cost | Data loss on failure |
|---|---|---|---|
| Single instance | Nothing | Lowest | Possible |
| Multiple instances, one zone | Server failure | Low | None |
| Zone-redundant | Data center failure | Medium (often small extra cost) | None (synchronous) |
| Multi-region active/passive | Region failure | High | Small (async replication, RPO > 0) |
| Multi-region active/active | Region failure, with no failover delay | Highest | Depends on data design |

### ⚠️ Common Mistakes

- Thinking "Azure is highly available" means **your app** is - you must choose zone-redundant SKUs and multiple instances.
- Picking a region without checking that every needed service/SKU exists there.
- Putting the app in one region and its database in another - every query pays cross-region latency and egress cost.
- Assuming the paired region automatically runs your app after a disaster. It doesn't; you must design the failover.

### 🔑 Key Takeaways

- Region = geography; zone = separate data center inside a region; pair = partner region for DR.
- **Zone-redundant** is the default target for production; **multi-region** for strict availability or DR requirements.

---

## 5. Azure Resource Manager (ARM)

### 🧭 In a Nutshell

**Azure Resource Manager (ARM)** is the single deployment and management service for Azure. The Portal, Azure CLI, PowerShell, SDKs, Bicep, Terraform and pipelines all send requests to the same ARM REST API at `https://management.azure.com`. ARM authenticates you, checks your permissions and policies, and forwards the request to the right **resource provider**.

### 🎯 Why Do We Need It?

- **Consistency:** whatever tool you use, the result is the same.
- **Security:** every operation is checked against RBAC and Azure Policy in one place.
- **Declarative deployments:** you describe *what* you want (templates) and ARM figures out *how*.
- **Auditing:** every write is recorded in the **Activity Log** (who changed what, when).

### 🌍 Real-Life Analogy

ARM is the **reception desk of a hotel**. Whether you call, email or walk in, every request goes through reception, which checks your ID (authentication), your booking (authorization), house rules (policy) and then sends the right staff (resource provider: housekeeping, kitchen) to do the work - and writes it in the log book.

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant Tool as Portal / CLI / Bicep / Terraform
    participant Entra as Entra ID
    participant ARM as Azure Resource Manager
    participant Pol as RBAC + Azure Policy
    participant RP as Resource Provider (Microsoft.Web)
    Tool->>Entra: Get token for management.azure.com
    Entra-->>Tool: Access token (JWT)
    Tool->>ARM: PUT /subscriptions/.../sites/app-cps-api?api-version=...
    ARM->>Pol: Is caller allowed? Does request comply with policy?
    Pol-->>ARM: Allowed
    ARM->>RP: Create/update the site
    RP-->>ARM: 201 Accepted (async operation)
    ARM-->>Tool: Operation status URL
    Note over ARM: Activity Log entry written
```

Key ideas:

- **Resource providers** are namespaces like `Microsoft.Web` (App Service), `Microsoft.Sql`, `Microsoft.KeyVault`. A subscription must have a provider **registered** before using it (most common ones are registered automatically).
- **Control plane vs data plane:**
  - *Control plane* = managing the resource (create a storage account, change its SKU) → goes through ARM at `management.azure.com`.
  - *Data plane* = using the resource (upload a blob, read a secret, run a SQL query) → goes **directly** to the resource endpoint (`https://stcps.blob.core.windows.net`). Different permissions apply (see [note 03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)).
- **Idempotent PUT:** sending the same template twice gives the same result; that is why infrastructure as code works.
- **ARM templates** (JSON) and **Bicep** (a friendlier language that compiles to ARM JSON) are ARM's native IaC languages ([note 19](19-Azure-Infrastructure-as-Code-ARM-Bicep-and-Terraform.md)).

### 🏭 Real Production Example

- CPS infrastructure is defined in Bicep. The pipeline runs `az deployment group what-if` (preview changes) and then `az deployment group create`. ARM applies only the differences.
- **Failure:** a deployment failed with `RequestDisallowedByPolicy`. The Activity Log showed the platform team's policy "Storage accounts must disable public network access" denied the new storage account. Fix: set `publicNetworkAccess: 'Disabled'` and add a private endpoint.
- **Troubleshooting:** Portal → Resource group → **Deployments** shows each deployment's operations and the exact failing resource and error message; **Activity Log** shows who triggered it.

### 💻 Practical Implementation

```bash
# Call ARM directly (what every tool does under the hood)
az rest --method get \
  --url "https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups?api-version=2021-04-01"

# Show recent failed operations for a resource group
az monitor activity-log list -g rg-cps-dev-weu --status Failed --offset 1d \
  --query "[].{op:operationName.localizedValue, who:caller, when:eventTimestamp}" -o table
```

Managing resources from .NET (control plane) uses the `Azure.ResourceManager.*` packages:

```csharp
// dotnet add package Azure.ResourceManager
// dotnet add package Azure.Identity
using Azure.Identity;
using Azure.ResourceManager;

var arm = new ArmClient(new DefaultAzureCredential());
var subscription = await arm.GetDefaultSubscriptionAsync();

await foreach (var rg in subscription.GetResourceGroups().GetAllAsync())
    Console.WriteLine($"{rg.Data.Name} ({rg.Data.Location})");

// Output:
// rg-cps-dev-weu (westeurope)
// rg-cps-test-weu (westeurope)
```

> Application code usually works with the **data plane** (`Azure.Storage.Blobs`, `Azure.Messaging.ServiceBus`), not ARM. Use `Azure.ResourceManager` for automation and tooling.

### ⚠️ Common Mistakes

- Making changes manually in the Portal in production ("click-ops") - the next IaC deployment overwrites them or drift appears.
- Confusing control-plane roles with data-plane roles: an Owner of a storage account cannot automatically read blobs with Entra auth.
- Forgetting the subscription must register a resource provider (`MissingSubscriptionRegistration` error).

### 🔑 Key Takeaways

- **Everything goes through ARM**: authentication, RBAC, policy, then the resource provider.
- Control plane (manage) vs data plane (use) are separate endpoints and separate permissions.

---

## 6. Azure Portal, Azure CLI, PowerShell and Cloud Shell

### 🧭 In a Nutshell

| Tool | What it is | Best for |
|---|---|---|
| **Azure Portal** (portal.azure.com) | Web UI | Exploring, learning, dashboards, troubleshooting |
| **Azure CLI** (`az`) | Cross-platform command-line tool | Scripts, pipelines, daily dev work |
| **Azure PowerShell** (`Az` module) | PowerShell cmdlets (`Get-AzResourceGroup`) | Windows/PowerShell-centric teams |
| **Cloud Shell** | Browser-based shell with CLI/PowerShell pre-installed and already signed in | Quick tasks from any machine |
| **Azure Developer CLI** (`azd`) | Opinionated tool to provision + deploy an app from a template | Getting a full app running quickly |
| **SDKs** (`Azure.*` NuGet packages) | Libraries for .NET and other languages | Application code |

### 🎯 Why Do We Need It?

The Portal is great for learning and investigating, but **repeatable** work (creating environments, deployments) must be scripted or declared in IaC so it can be reviewed and repeated exactly.

### 🌍 Real-Life Analogy

The Portal is a **car dashboard and steering wheel** - perfect when you drive yourself. The CLI is **cruise control and a route planner** - you describe the trip once and it repeats it identically.

### ⚙️ How It Actually Works

All tools obtain an Entra ID token and call ARM (control plane) or service endpoints (data plane). The CLI caches your tokens locally after `az login`. In pipelines, you log in as a **service principal** or with **workload identity federation** ([note 20](20-Azure-CI-CD-Azure-DevOps-Pipelines-Deployment-Strategies-and-Rollback.md)).

### 🏭 Real Production Example

- Developers use the CLI locally (`az login`) so `DefaultAzureCredential` in their .NET app picks up their identity to access dev Key Vault and Storage.
- On-call engineers use the Portal for Application Insights and Log Analytics during incidents.
- Production changes happen **only** via pipelines; developers have Reader in prod.

### 💻 Practical Implementation

**Simple:** common daily commands.

```bash
az login                                   # interactive sign-in (browser)
az account list -o table                   # subscriptions you can access
az group list -o table                     # resource groups
az webapp list -g rg-cps-dev-weu -o table  # web apps
az webapp log tail -g rg-cps-dev-weu -n app-cps-api-dev   # stream logs
```

**Useful CLI features:**

```bash
# --query uses JMESPath to filter JSON output
az webapp list --query "[?state=='Running'].{name:name, url:defaultHostName}" -o table

# -o json | table | tsv | yaml  - tsv is handy to capture values in scripts
KV_ID=$(az keyvault show -n kv-cps-dev --query id -o tsv)

# Find commands
az find "create storage account"
az storage account create --help
```

**PowerShell equivalent:**

```powershell
Connect-AzAccount
Get-AzResourceGroup | Select-Object ResourceGroupName, Location
New-AzResourceGroup -Name rg-cps-dev-weu -Location westeurope -Tag @{ app = 'cps'; env = 'dev' }
```

### ⚠️ Common Mistakes

- Running commands against the wrong subscription - always `az account show` first.
- Copying secrets printed by CLI commands into chats or tickets.
- Scripting in Bash on Windows and hitting quoting differences between Bash and PowerShell.

### 🔑 Key Takeaways

- Portal to explore, CLI/PowerShell to automate, IaC + pipelines for production.

---

## 7. Naming, Tags, Quotas and SLAs

### 🧭 In a Nutshell

- **Naming convention:** a consistent pattern such as `<type>-<app>-<env>-<region>` (e.g. `app-cps-api-prod-weu`). Microsoft's Cloud Adoption Framework (CAF) publishes recommended abbreviations (`rg`, `app`, `func`, `kv`, `sql`, `st`, `sb`, `log`, `appi`).
- **Tags:** key/value labels on resources (`env=prod`, `owner=team-cases`, `costCenter=CC1234`) for cost reporting, automation and ownership.
- **Quotas/limits:** each subscription has limits per region (e.g. total vCPUs per VM family). Some can be raised by a support request.
- **SLA (Service Level Agreement):** Microsoft's financially-backed uptime promise per service (e.g. 99.95%). Your app's overall availability is roughly the **product** of the SLAs of the services in its critical path.

### 🎯 Why Do We Need It?

- Names tell you *what* a resource is during an incident at 3 a.m.
- Tags answer *who owns it* and *who pays for it*.
- Quotas block deployments at the worst time (scaling during an event) if not planned.
- SLAs set realistic availability targets.

### ⚙️ How It Actually Works

- Naming rules differ per resource: storage account names must be 3-24 lowercase letters and digits, **globally unique** (they become `https://<name>.blob.core.windows.net`). Key Vault names are also globally unique (3-24 chars).
- Tags are **not inherited** from resource groups by default; use Azure Policy "Inherit a tag from the resource group" to enforce it.
- **Composite SLA example:** App Service 99.95% × Azure SQL 99.99% → 0.9995 × 0.9999 ≈ **99.94%** (about 26 minutes of downtime per month). Adding redundancy (two regions) increases it; adding more serial dependencies decreases it.

### 🏭 Real Production Example

CPS naming and tagging standard (enforced by Azure Policy in [note 11](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)):

| Resource | Name |
|---|---|
| Resource group | `rg-cps-prod-weu` |
| App Service | `app-cps-api-prod-weu` |
| Function App | `func-cps-processor-prod-weu` |
| Key Vault | `kv-cps-prod-weu` |
| Storage account | `stcpsdocsprodweu` (no dashes allowed) |
| Service Bus namespace | `sb-cps-prod-weu` |
| SQL server / DB | `sql-cps-prod-weu` / `sqldb-cps-cases` |
| Log Analytics / App Insights | `log-cps-prod-weu` / `appi-cps-prod-weu` |

Required tags: `app`, `env`, `owner`, `costCenter`, `dataClassification`.

**Quota failure:** on a deadline day the team tried to scale AKS nodes and got `QuotaExceeded` for the Dv5 vCPU family. Since then, quotas are reviewed quarterly and raised in advance via **Usage + quotas** in the Portal.

### 💻 Practical Implementation

```bash
# Check vCPU usage vs quota in a region
az vm list-usage --location westeurope -o table

# Find all resources missing an 'owner' tag
az resource list --query "[?tags.owner==null].{name:name, type:type, rg:resourceGroup}" -o table

# Add/merge tags on an existing resource
az tag update --resource-id $KV_ID --operation Merge --tags owner=team-cases
```

### ⚠️ Common Mistakes

- Random names (`myapp123`) that make incidents and cost reports painful.
- Forgetting storage/Key Vault names are global - a name used in another company's subscription is unavailable to you.
- Quoting a service's SLA as your app's SLA.

### 🔑 Key Takeaways

- Consistent names + mandatory tags = operable, auditable, chargeable cloud.
- Plan quotas before you need them; compute composite SLAs for the whole request path.

---

## Where It's Used in Real Projects

**Setting up a new environment for the CPS (non-production) with the CLI**

```bash
SUB="sub-cps-nonprod"; RG="rg-cps-dev-weu"; LOC="westeurope"
az account set --subscription "$SUB"
az group create -n $RG -l $LOC --tags app=cps env=dev owner=team-cases costCenter=CC1234

# Monitoring first, so everything else can send logs to it
az monitor log-analytics workspace create -g $RG -n log-cps-dev-weu -l $LOC
az monitor app-insights component create -g $RG -a appi-cps-dev-weu -l $LOC \
  --workspace log-cps-dev-weu

# Hosting
az appservice plan create -g $RG -n asp-cps-dev-weu --sku B1 --is-linux
az webapp create -g $RG -p asp-cps-dev-weu -n app-cps-api-dev-weu --runtime "DOTNETCORE:8.0"
```

In real teams this script becomes a **Bicep** template deployed by a pipeline ([note 19](19-Azure-Infrastructure-as-Code-ARM-Bicep-and-Terraform.md)), but the concepts - subscription, resource group, region, tags - are identical.

**Reading the current Azure context from a .NET app (useful in health/diagnostic endpoints)**

```csharp
// App Service sets these environment variables automatically
app.MapGet("/whereami", () => new
{
    Site = Environment.GetEnvironmentVariable("WEBSITE_SITE_NAME"),
    Instance = Environment.GetEnvironmentVariable("WEBSITE_INSTANCE_ID")?[..8],
    Region = Environment.GetEnvironmentVariable("REGION_NAME"),
    Slot = Environment.GetEnvironmentVariable("WEBSITE_SLOT_NAME")
});
// Output: {"site":"app-cps-api-dev-weu","instance":"9c1e7f3a","region":"West Europe","slot":"Production"}
```

---

## Which One Should I Use?

| Decision | Recommended default |
|---|---|
| Service model for a new .NET API | PaaS (App Service) or Container Apps |
| Background/event processing | Serverless (Functions) |
| How to split environments | Separate subscriptions for prod and non-prod |
| How to group resources | One RG per app + environment + region; separate RG for long-lived data |
| Availability target for prod | Zone-redundant in one region; add a second region for DR |
| How to create resources | IaC (Bicep/Terraform) through a pipeline; Portal only to explore |

---

## Common Mistakes

**Organization**
- Everything in one subscription and one resource group.
- Manual Portal changes in production causing configuration drift.

**Reliability**
- Assuming PaaS = highly available without choosing zone-redundant SKUs and multiple instances.
- App and database in different regions.

**Cost and limits**
- Leaving test resources running 24/7 with no owner tag; nobody knows if they can be deleted.
- Hitting vCPU quotas during a scale-out event.

**Security**
- Developers as Owner on production subscriptions.
- Forgetting the shared responsibility model: Microsoft secures the platform, **you** secure identities, data and network exposure.

---

## Try It Yourself

**Exercise 1 (easy):** Design the subscription and resource-group layout for the CPS with dev, test and prod environments, plus a DR region for prod. Where would you put the SQL database and why?

**Exercise 2 (medium):** The CPS critical path is Front Door (99.99%) → App Service (99.95%) → Azure SQL (99.99%) → Service Bus (99.9% Standard). Calculate the composite SLA. What could you change to improve it?

**Exercise 3 (easy):** Write Azure CLI commands that (a) create a resource group `rg-cps-sandbox-weu` with tags `env=sandbox` and `owner=<you>`, (b) list all resource groups that have the tag `env=sandbox`, and (c) delete the group without waiting for completion.

### Answers

**1.**

| Subscription | Resource groups |
|---|---|
| `sub-cps-nonprod` | `rg-cps-dev-weu`, `rg-cps-test-weu` (data inside each - fine to delete together) |
| `sub-cps-prod` | `rg-cps-prod-weu` (apps), `rg-cps-data-prod-weu` (SQL, Storage, Cosmos with a **CanNotDelete** lock), `rg-cps-prod-neu` + `rg-cps-data-prod-neu` (DR) |

SQL goes in a separate data RG in prod because its lifecycle (years) differs from the app's (deployed daily), and it needs a delete lock and tighter access. Prod is a separate subscription so non-prod roles and mistakes cannot touch it.

**2.** 0.9999 × 0.9995 × 0.9999 × 0.999 ≈ **0.9983 → 99.83%** (about 74 minutes/month). Improvements: use **Service Bus Premium** (higher SLA, zone redundancy), zone-redundant App Service, make Service Bus *not* part of the synchronous path (if publishing fails, store in an outbox table and retry), and add a second region behind Front Door.

**3.**

```bash
az group create -n rg-cps-sandbox-weu -l westeurope --tags env=sandbox owner=alex
az group list --tag env=sandbox -o table
az group delete -n rg-cps-sandbox-weu --yes --no-wait
```

---

## Interview Questions

### Q1. ⭐ Explain IaaS, PaaS and serverless with Azure examples.

> **Answer:** IaaS gives you virtual machines, disks and networks; you manage the OS and above (Azure VMs). PaaS gives you a managed platform where you deploy code or data and Azure manages OS, runtime and patching (App Service, Azure SQL). Serverless is PaaS where the platform also manages scaling, often down to zero, and you pay per execution (Azure Functions on Consumption/Flex Consumption). The trade-off is control vs operational effort.

---

### Q2. ⭐ What is the difference between a subscription and a resource group?

> **Answer:** A subscription is a billing, quota and access boundary trusted by one Entra tenant. A resource group is a logical container inside a subscription for resources that share a lifecycle; deleting it deletes everything inside. RBAC and policies assigned at either level inherit down to the resources.

---

### Q3. ⭐ What are availability zones and how do they differ from regions?

> **Answer:** A region is a geographic area with one or more data centers. Availability zones are at least three physically separate locations within a region, each with independent power, cooling and networking. Zone-redundant deployments survive a data-center failure with synchronous replication; surviving a region failure requires multi-region deployment with (usually asynchronous) replication.

---

### Q4. ⭐ What is Azure Resource Manager?

> **Answer:** ARM is Azure's single management layer. All tools (Portal, CLI, PowerShell, SDKs, Bicep, Terraform) call the ARM API, which authenticates the caller with Entra ID, authorizes with RBAC, evaluates Azure Policy, records the Activity Log and forwards the request to the resource provider. It enables idempotent declarative deployments through ARM templates and Bicep.

---

### Q5. What is the difference between control plane and data plane?

> **Answer:** The control plane manages resources (create a storage account, change a SKU) through ARM at management.azure.com. The data plane uses the resource (read a blob, get a secret, query a database) through the resource's own endpoint. They use different RBAC roles, which is why being Owner of a storage account doesn't automatically let you read blobs with Entra authentication.

---

### Q6. Explain the shared responsibility model.

> **Answer:** Microsoft is always responsible for physical data centers, hardware and the host infrastructure. With IaaS you manage the OS, runtime, app and data; with PaaS Microsoft also manages OS and runtime; with SaaS Microsoft manages almost everything. In every model, the customer is responsible for their data, identities, access management and configuration such as network exposure.

---

### Q7. How do you calculate a composite SLA and why does it matter?

> **Answer:** Multiply the SLAs of services that are all required in the request path (serial dependencies). For example 99.95% × 99.99% ≈ 99.94%. Each extra hard dependency lowers availability; redundancy (parallel paths such as two regions) raises it: 1 − (1 − A)². It matters because it tells you whether your architecture can meet the business target.

---

### Q8. How would you organize Azure subscriptions for a company with many teams?

> **Answer:** Use management groups (e.g. Platform, Landing Zones → Prod / Non-prod, Sandbox) and separate subscriptions per environment and often per workload or team (Azure landing zone model). Shared services such as hub networking and DNS go into platform subscriptions. Policies and RBAC are assigned at management-group level so new subscriptions inherit guardrails automatically.

---

Prev: — · Up: [Azure](README.md) · Next: [Entra ID, App Registrations, OAuth and JWT](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md)

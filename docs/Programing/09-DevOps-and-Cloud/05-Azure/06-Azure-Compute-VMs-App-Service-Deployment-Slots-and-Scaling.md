# Azure Compute: VMs, App Service, Deployment Slots and Scaling

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Choosing a Compute Service](#1-choosing-a-compute-service)
- [2. Azure Virtual Machines and Scale Sets](#2-azure-virtual-machines-and-scale-sets)
- [3. App Service: Plans, Apps and How Hosting Works](#3-app-service-plans-apps-and-how-hosting-works)
- [4. Configuration: App Settings, Connection Strings and Key Vault References](#4-configuration-app-settings-connection-strings-and-key-vault-references)
- [5. Deployment Slots and Zero-Downtime Releases](#5-deployment-slots-and-zero-downtime-releases)
- [6. Scaling: Scale Up, Scale Out, Autoscale](#6-scaling-scale-up-scale-out-autoscale)
- [7. Diagnostics and Troubleshooting App Service](#7-diagnostics-and-troubleshooting-app-service)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

"Compute" means **where your code runs**. Azure offers a spectrum from full control (**Virtual Machines**) to fully managed (**App Service**, **Functions**, **Container Apps**). This note covers the decision, VMs briefly (you need to know them, but .NET APIs rarely run on raw VMs today), and **Azure App Service** in depth - the most common home for ASP.NET Core APIs in enterprises: how plans and instances work, configuration and secrets, **deployment slots** for zero-downtime releases, **scaling**, and how to troubleshoot production issues.

Serverless functions are in [07](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md); containers (Container Apps, ACR, AKS) in [08](08-Azure-Containers-Container-Apps-ACR-and-AKS.md).

> **Remember:** In App Service you pay for the **plan** (the VMs), not the apps. **Scale up** = bigger instances, **scale out** = more instances. Use **slots** + **swap** for zero-downtime deployment and instant rollback, and keep slot-specific settings marked as **deployment slot settings**.

**Before you read this:** [01 - Fundamentals](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md), [03 - Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md); ASP.NET Core configuration and hosting ([02-DotNet-and-ASP-NET-Core](../../02-DotNet-and-ASP-NET-Core/README.md)).

---

## 1. Choosing a Compute Service

### 🧭 In a Nutshell

| Service | You deploy | You manage | Scales to zero | Best for |
|---|---|---|---|---|
| **Virtual Machines** | OS image + software | OS, patches, runtime, scaling | No | Legacy, custom OS needs, lift-and-shift |
| **App Service** | Code or container | App + config | No (min 1 instance) | Web apps and APIs |
| **Azure Functions** | Functions (code) | Code + triggers | Yes (Consumption/Flex) | Event-driven, background jobs |
| **Container Apps** | Containers | Container images | Yes | Microservices, APIs, workers, jobs without Kubernetes ops |
| **AKS** | Containers + Kubernetes manifests | Cluster config, upgrades, node pools | Partially (node autoscale, KEDA) | Large platforms, full Kubernetes control |
| **Azure Batch** | Jobs/tasks | Pools | Yes | Large parallel HPC/batch compute |

### 🎯 Why Do We Need It?

Choosing correctly determines operational effort, cost and scalability for years. A typical enterprise .NET estate uses **App Service** or **Container Apps** for APIs and **Functions** for background processing.

### 🔑 Key Takeaways

- Default for a .NET web API: **App Service** (or Container Apps if container-first). VMs only when you must.

---

## 2. Azure Virtual Machines and Scale Sets

### 🧭 In a Nutshell

An **Azure VM** is a virtual server (Windows or Linux) you fully control. A **Virtual Machine Scale Set (VMSS)** manages a group of identical VMs that can autoscale and spread across zones.

### 🎯 Why Do We Need It?

Software that needs OS-level access (drivers, Windows services, COM components, licensed third-party engines), lift-and-shift migrations, or special hardware (GPUs).

### 🌍 Real-Life Analogy

A VM is **renting an empty apartment**: you furnish it, clean it, fix the plumbing. App Service is a **serviced apartment**: furnished, cleaned, maintained - you just move in.

### ⚙️ How It Actually Works

| Concept | Details |
|---|---|
| **Size (SKU)** | Families: B (burstable, cheap), D (general purpose), E (memory optimized), F (compute optimized), N (GPU). E.g. `Standard_D4s_v5` = 4 vCPU, 16 GB RAM |
| **Managed disks** | OS + data disks: Standard HDD, Standard SSD, Premium SSD, Premium SSD v2, Ultra Disk. Temporary disk is lost on redeploy |
| **Availability** | Single VM with Premium SSD: 99.9% SLA; Availability Set (fault/update domains, one datacenter): 99.95%; across Availability Zones: 99.99% |
| **Pricing options** | Pay-as-you-go, Reserved Instances / Savings Plans (1-3 years, big discounts), **Spot** (cheap, can be evicted), Azure Hybrid Benefit (reuse Windows/SQL licenses) |
| **Operations** | Azure Update Manager (patching), Azure Monitor Agent (logs/metrics), Backup, Bastion for access, Defender for Servers |
| **Images** | Marketplace images, custom images in **Azure Compute Gallery**, cloud-init / Custom Script Extension for bootstrap |

### 🏭 Real Production Example

The CPS legacy OCR engine (Windows-only, licensed per machine) runs on a **VMSS** of `Standard_D4s_v5` across 3 zones behind an internal load balancer, image built monthly with patches baked in (immutable images), autoscale 2-6 instances on queue length via custom metric. No public IPs; Bastion for admin; Update Manager for emergency patches.

**Failure:** a VM ran out of disk because logs were written to C:\. Fix: logs shipped via Azure Monitor Agent to Log Analytics; disk-space alert at 80%.

### 💻 Practical Implementation

```bash
az vm create -g rg-cps-dev-weu -n vm-cps-ocr-dev --image Win2022Datacenter \
  --size Standard_D2s_v5 --zone 1 --vnet-name vnet-cps-dev-weu --subnet snet-jobs \
  --public-ip-address "" --admin-username azureadmin --assign-identity
```

### 🔑 Key Takeaways

- VMs = maximum control and maximum responsibility. Use scale sets + zones + immutable images when you must use them.

---

## 3. App Service: Plans, Apps and How Hosting Works

### 🧭 In a Nutshell

**Azure App Service** is a fully managed platform for hosting web apps, REST APIs and background jobs (WebJobs). You deploy your ASP.NET Core app (as code or a container); Azure provides the VMs, OS patching, load balancing across instances, TLS, custom domains, autoscaling, deployment slots and built-in authentication.

An **App Service plan** defines the **compute** (region, OS, pricing tier/size, instance count). One or more **apps** run on a plan and share its instances.

### 🎯 Why Do We Need It?

To run web APIs reliably without managing servers: no OS patching, built-in load balancer, easy scaling, slots for safe deployments, integrated with Key Vault, VNets, Entra ID and Application Insights.

### 🌍 Real-Life Analogy

The **plan** is a **rented office floor** (fixed monthly cost for a number of desks). **Apps** are teams sitting on that floor. Add more teams and they share the same desks; if the floor gets crowded, rent bigger desks (scale up) or more floors (scale out).

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    C[Client] --> FE["App Service front ends<br/>(load balancer, TLS)"]
    FE --> W1["Worker instance 1<br/>app-cps-api + app-cps-admin"]
    FE --> W2["Worker instance 2<br/>app-cps-api + app-cps-admin"]
    FE --> W3["Worker instance 3"]
    W1 & W2 & W3 --> FS["Shared content storage<br/>(/home)"]
```

- Every app on a plan runs on **every instance** of the plan (unless per-app scaling is used).
- Front ends route requests to instances; **ARR affinity** (sticky sessions cookie) is on by default - **turn it off** for stateless APIs so load spreads evenly.
- **Tiers:**

| Tier | Use | Key features |
|---|---|---|
| Free / Shared (F1, D1) | Learning | Shared VMs, no SLA, no custom scale |
| Basic (B1-B3) | Dev/test | Dedicated VMs, manual scale (up to 3), no slots |
| Standard (S1-S3) | Small prod | Autoscale, 5 slots, daily backups |
| **Premium v3 / v4** (P0v3-P5mv3, ...) | **Production** | Faster CPUs, more memory, zone redundancy, 20 slots, automatic scaling |
| Isolated v2 (App Service Environment v3) | Strict isolation/compliance | Single-tenant, deployed into your VNet |

- **Linux vs Windows:** both run .NET. Linux is usually cheaper and typical for containers; Windows needed for some legacy features.
- **Deployment methods:** ZIP deploy / Run From Package (`WEBSITE_RUN_FROM_PACKAGE=1`, read-only, atomic), container image from ACR, GitHub Actions / Azure Pipelines tasks.
- **Always On** keeps the app loaded (prevents idle unload after 20 minutes) - required for production APIs and WebJobs.
- **Health check** feature: App Service pings a path (e.g. `/health/live`) on each instance and removes unhealthy instances from the load balancer (and replaces them if they stay unhealthy).
- **Request timeout:** front ends time out requests after about **230 seconds** - long-running work must be async (queue + worker).
- **Built-in authentication ("Easy Auth"):** platform-level Entra sign-in without code; for APIs, most teams validate JWTs in code with Microsoft.Identity.Web for more control.

### 🏭 Real Production Example

`asp-cps-prod-weu`: **P1v3, Linux, zone-redundant, 3-10 instances**, hosting `app-cps-api-prod` (.NET 8). Settings: Always On, HTTP/2, ARR affinity **off**, HTTPS only, minimum TLS 1.2, FTP disabled, health check `/health/live`, VNet integration, public access disabled (Front Door Private Link), user-assigned MI, Application Insights via OpenTelemetry.

**Failure example - "noisy neighbor" inside the plan:** an admin reporting app was added to the same plan. A heavy report consumed 90% CPU on all instances and slowed the public API. Fix: moved the admin app to its own plan. Lesson: **apps on a plan share resources** - isolate critical workloads.

### 💻 Practical Implementation

**Simple:** create and deploy.

```bash
az appservice plan create -g rg-cps-dev-weu -n asp-cps-dev-weu --sku B1 --is-linux
az webapp create -g rg-cps-dev-weu -p asp-cps-dev-weu -n app-cps-api-dev-weu --runtime "DOTNETCORE:8.0"

dotnet publish -c Release -o ./publish
cd publish && zip -r ../app.zip . && cd ..
az webapp deploy -g rg-cps-dev-weu -n app-cps-api-dev-weu --src-path app.zip --type zip
```

**Production hardening:**

```bash
az webapp update -g rg-cps-prod-weu -n app-cps-api-prod --https-only true --client-affinity-enabled false
az webapp config set -g rg-cps-prod-weu -n app-cps-api-prod \
  --always-on true --http20-enabled true --min-tls-version 1.2 --ftps-state Disabled \
  --generic-configurations '{"healthCheckPath": "/health/live"}'
```

### 🔑 Key Takeaways

- Plan = compute you pay for; apps share it. Production: Premium v3+, zone-redundant, ≥ 3 instances, Always On, affinity off, health check on.

---

## 4. Configuration: App Settings, Connection Strings and Key Vault References

### 🧭 In a Nutshell

App Service **app settings** are injected into your app as **environment variables** and override `appsettings.json`. A setting named `ServiceBus__Namespace` maps to the .NET configuration key `ServiceBus:Namespace` (double underscore = section separator). **Key Vault references** let an app setting point to a Key Vault secret: `@Microsoft.KeyVault(SecretUri=https://kv-cps-prod.vault.azure.net/secrets/PartnerApiKey/)`.

### 🎯 Why Do We Need It?

Build once, deploy everywhere: the same artifact runs in dev/test/prod with different settings. Secrets stay in Key Vault, never in code or pipeline logs.

### ⚙️ How It Actually Works

Configuration precedence in ASP.NET Core (later wins): `appsettings.json` → `appsettings.{Environment}.json` → user secrets (dev) → **environment variables (App Service settings)** → command line. Add Key Vault / App Configuration providers for centralized config ([note 10](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md)).

- `ASPNETCORE_ENVIRONMENT` = `Production` selects `appsettings.Production.json`.
- Key Vault references are resolved by the platform using the app's managed identity (set `keyVaultReferenceIdentity` when using a user-assigned identity). Changes are picked up on restart or periodically (about every 24 hours) - restart to apply immediately, or reference without a version to get the latest.
- Changing app settings **restarts** the app.

### 🏭 Real Production Example

```bash
az webapp config appsettings set -g rg-cps-prod-weu -n app-cps-api-prod --settings \
  ASPNETCORE_ENVIRONMENT=Production \
  AZURE_CLIENT_ID=<uami-client-id> \
  ServiceBus__Namespace=sb-cps-prod-weu.servicebus.windows.net \
  Storage__BlobEndpoint=https://stcpsdocsprodweu.blob.core.windows.net \
  Partner__ApiKey="@Microsoft.KeyVault(VaultName=kv-cps-prod-weu;SecretName=PartnerApiKey)"
```

```csharp
public sealed class PartnerOptions { public required string ApiKey { get; init; } }

builder.Services.AddOptions<PartnerOptions>()
    .Bind(builder.Configuration.GetSection("Partner"))
    .ValidateDataAnnotations()
    .ValidateOnStart();   // fail fast at startup if the Key Vault reference didn't resolve
```

**Failure:** the partner integration failed with a 401 from the partner. The app setting showed a red "Key Vault reference error" in the Portal: the user-assigned identity wasn't set as `keyVaultReferenceIdentity`, so the literal string `@Microsoft.KeyVault(...)` was passed to code. `ValidateOnStart` + a format check now makes the app fail at startup instead.

### 🔑 Key Takeaways

- App settings = environment variables (`Section__Key`). Secrets via **Key Vault references** or the Key Vault config provider, resolved with managed identity.

---

## 5. Deployment Slots and Zero-Downtime Releases

### 🧭 In a Nutshell

A **deployment slot** is a live, separate app (with its own hostname, e.g. `app-cps-api-prod-staging.azurewebsites.net`) running on the **same plan**. You deploy the new version to the **staging** slot, warm it up and test it, then **swap** it with **production**. Swap exchanges the slots by switching routing - the warmed-up instances start receiving production traffic without a cold start. If something is wrong, **swap back** for an instant rollback.

### 🎯 Why Do We Need It?

Deploying directly to production restarts the app, causing errors and cold starts. Slots give **zero-downtime deployment**, **pre-production validation in the real environment**, and **fast rollback**.

### 🌍 Real-Life Analogy

A theatre with a **rotating stage**: the next scene is fully set up behind the curtain (staging slot), and when ready the stage rotates (swap). If the new scene has a problem, rotate back.

### ⚙️ How It Actually Works

Swap sequence:

```mermaid
sequenceDiagram
    participant Op as Pipeline
    participant S as Staging slot (v2)
    participant P as Production slot (v1)
    Op->>S: Deploy v2
    Op->>S: Apply production slot's settings to staging (sticky settings stay)
    S->>S: Restart, warm-up: hits / (or applicationInitialization paths)
    Op->>S: Smoke tests on staging hostname
    Op->>P: Swap: routing switches, staging instances now serve production hostname
    Note over P: v1 now lives in the staging slot (instant rollback = swap again)
```

- **Slot settings ("sticky" / deployment slot setting):** settings marked as slot-specific stay with the slot (e.g. `ASPNETCORE_ENVIRONMENT=Staging`, a staging DB connection, feature-flag label). Unmarked settings **travel with the code** during swap.
- **Swap with preview** (multi-phase): applies production settings to staging and pauses so you can validate before completing.
- **Warm-up:** set `WEBSITE_SWAP_WARMUP_PING_PATH=/health/ready` and `WEBSITE_SWAP_WARMUP_PING_STATUSES=200` so swap waits until the new code is ready.
- **Auto swap:** automatically swap after deployment to a slot (good for non-prod).
- **Traffic routing (testing in production):** route a percentage (e.g. 10%) of production traffic to the staging slot - a simple canary. Users are pinned via the `x-ms-routing-name` cookie.
- Slots are available from the **Standard** tier; they **share plan resources** (a staging slot under load slows production).

### 🏭 Real Production Example

CPS release pipeline ([note 20](20-Azure-CI-CD-Azure-DevOps-Pipelines-Deployment-Strategies-and-Rollback.md)):

1. Deploy package to `staging` slot (same user-assigned MI → same permissions).
2. Run EF Core migration bundle (backward-compatible "expand" migration only).
3. Warm-up + automated smoke tests against the staging hostname (private, from self-hosted agents).
4. Swap staging → production.
5. Watch Application Insights failure rate for 15 minutes; on alert, **swap back**.

**Failure example:** after a swap, the production API wrote to the **staging** Service Bus namespace. The `ServiceBus__Namespace` setting in staging wasn't marked as a slot setting, so it traveled with the code. Fix: mark environment-specific settings as **slot settings**; better, keep both slots pointing to production resources (slots are for *versions*, not *environments*) and use separate apps for test environments.

**Database gotcha:** slots share the production database. A migration that drops a column breaks v1 before the swap and prevents rollback. Use the **expand/contract** pattern: add new columns first (both versions work), remove old ones in a later release.

### 💻 Practical Implementation

```bash
az webapp deployment slot create -g rg-cps-prod-weu -n app-cps-api-prod --slot staging --configuration-source app-cps-api-prod

# Slot-specific setting (sticky)
az webapp config appsettings set -g rg-cps-prod-weu -n app-cps-api-prod --slot staging \
  --slot-settings SLOT_NAME=staging

# Deploy to staging, then swap
az webapp deploy -g rg-cps-prod-weu -n app-cps-api-prod --slot staging --src-path app.zip --type zip
az webapp deployment slot swap -g rg-cps-prod-weu -n app-cps-api-prod --slot staging --target-slot production

# Rollback = swap again
az webapp deployment slot swap -g rg-cps-prod-weu -n app-cps-api-prod --slot staging --target-slot production

# Canary: 10% of traffic to staging
az webapp traffic-routing set -g rg-cps-prod-weu -n app-cps-api-prod --distribution staging=10
```

### 🔑 Key Takeaways

- Deploy to staging → warm up → test → swap → monitor → swap back if needed.
- Mark environment-specific settings as **slot settings**; keep DB changes backward compatible.

---

## 6. Scaling: Scale Up, Scale Out, Autoscale

### 🧭 In a Nutshell

- **Scale up (vertical):** move to a bigger tier/size (P1v3 → P2v3). More CPU/RAM per instance. Causes a restart.
- **Scale out (horizontal):** add more instances (3 → 6). Requires a **stateless** app.
- **Autoscale (rule-based):** Azure Monitor rules like "if average CPU > 70% for 10 minutes, add 2 instances; if < 30% for 20 minutes, remove 1", with min/max and cool-down. Schedules for predictable peaks.
- **Automatic scaling** (Premium v2/v3+): platform-managed HTTP-based scaling with pre-warmed instances, no rules to write.

### 🎯 Why Do We Need It?

Traffic is uneven: CPS gets 5x more submissions on the last day of each month. Scaling keeps latency low at peak and costs low otherwise.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    M[Metrics: CPU, memory, HTTP queue, requests] --> AS[Autoscale engine]
    AS -->|"rule: CPU > 70% for 10 min"| OUT[+2 instances]
    AS -->|"rule: CPU < 30% for 20 min"| IN[-1 instance]
    S["Schedule: last day of month 06:00-22:00<br/>min = 8"] --> AS
```

- Scale-out adds instances in a few minutes (VM allocation + app start). Use **pre-warming**/minimum instances before known peaks.
- Design for scale-out: no in-memory session state, no local file storage, shared cache (Redis), idempotent background jobs, **ARR affinity off**.
- Avoid **flapping**: scale-in thresholds well below scale-out thresholds, longer scale-in windows.
- Instance limits per tier (e.g. Premium v3 up to 30 instances per plan by default).

### 🏭 Real Production Example

CPS plan autoscale: min 3 (one per zone), max 10; scale out +2 at CPU > 70% (10 min) or HTTP queue length > 50; scale in -1 at CPU < 35% (30 min); schedule min 6 on the last two days of each month.

**Failure example:** scale-out worked, but response times didn't improve. Application Insights showed **SQL dependency** duration rising - the database (General Purpose 4 vCores) was the bottleneck. More API instances just meant more concurrent queries. Fixes: query optimization, Redis caching for reference data, SQL scale-up for the peak, and limiting concurrency. Lesson: **scaling the front tier can overload the back tier**.

### 💻 Practical Implementation

```bash
az monitor autoscale create -g rg-cps-prod-weu --resource asp-cps-prod-weu \
  --resource-type Microsoft.Web/serverfarms -n autoscale-cps-api --min-count 3 --max-count 10 --count 3

az monitor autoscale rule create -g rg-cps-prod-weu --autoscale-name autoscale-cps-api \
  --condition "CpuPercentage > 70 avg 10m" --scale out 2
az monitor autoscale rule create -g rg-cps-prod-weu --autoscale-name autoscale-cps-api \
  --condition "CpuPercentage < 35 avg 30m" --scale in 1
```

### 🔑 Key Takeaways

- Scale **out** stateless apps; scale **up** when single requests need more resources.
- Watch downstream bottlenecks; use schedules for predictable peaks.

---

## 7. Diagnostics and Troubleshooting App Service

### 🧭 In a Nutshell

| Tool | Use it for |
|---|---|
| **Diagnose and solve problems** | Guided detectors: availability, high CPU/memory, crashes, SNAT ports, slow requests, swaps |
| **Application Insights** | Requests, failures, dependencies, exceptions, traces ([note 18](18-Azure-Monitoring-Application-Insights-Azure-Monitor-Log-Analytics-and-KQL.md)) |
| **Log stream** / App Service logs | Live stdout/stderr and platform logs |
| **Kudu / SCM site** (`<app>.scm.azurewebsites.net`) | Console, file system, process explorer, environment variables, memory dumps |
| **Diagnostic settings** | Send `AppServiceHTTPLogs`, `AppServiceConsoleLogs`, `AppServicePlatformLogs` to Log Analytics |
| **Profiler / Snapshot Debugger** | CPU hot paths and exception snapshots in production |
| **Metrics** | CPU, memory, HTTP 5xx, response time, connections per instance |

### 🏭 Real Production Example: "The API is slow and returns 503s"

1. **Metrics:** 5xx spike at 09:02; CPU normal; **memory 95%** on instance 2 only.
2. **Diagnose and solve problems → Memory analysis:** memory grows steadily on all instances → leak.
3. **Kudu → collect memory dump** (or `dotnet-dump` via SSH on Linux) → analysis shows thousands of `HttpClient` / `SqlConnection` objects not disposed.
4. **Immediate mitigation:** restart instance 2 (Advanced Application Restart, one instance at a time) / scale out.
5. **Root cause fix:** `IHttpClientFactory`, `await using` connections, deploy via slot.
6. **Prevent:** alert on memory > 85% for 10 minutes; Auto-Heal rule (recycle on memory threshold) as a safety net.

```csharp
// Common 503 causes in .NET on App Service and fixes
// 1) Thread pool starvation from sync-over-async
var result = httpClient.GetStringAsync(url).Result;     // ❌ blocks threads → requests queue up
var result2 = await httpClient.GetStringAsync(url);     // ✅

// 2) Startup too slow → instance never becomes healthy; keep startup light, warm caches lazily
```

### 🔑 Key Takeaways

- Start from **metrics + Application Insights**, use **Diagnose and solve problems**, then Kudu/dumps for deep dives. Mitigate (restart/scale/swap back) first, fix root cause second.

---

## Where It's Used in Real Projects

**Production-ready `Program.cs` for the CPS API on App Service**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry().UseAzureMonitor();          // Azure.Monitor.OpenTelemetry.AspNetCore
builder.Services.AddAuthentication().AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
builder.Services.AddAuthorization();
builder.Services.AddHealthChecks().AddSqlServer(builder.Configuration.GetConnectionString("Cases")!, tags: ["ready"]);
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownNetworks.Clear(); o.KnownProxies.Clear();
});
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseForwardedHeaders();
app.UseExceptionHandler();
app.UseAuthentication();
app.UseAuthorization();

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });          // process only
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
app.MapGet("/api/cases/{id}", (string id) => Results.Ok(new { id })).RequireAuthorization();

app.Run();
```

**Graceful shutdown during scale-in/swap:** App Service sends SIGTERM (Linux) and waits briefly. Long requests should honor `HttpContext.RequestAborted`, and background work belongs in queues, not `Task.Run` inside the API.

---

## Which One Should I Use?

| Scenario | Choice |
|---|---|
| ASP.NET Core API, team doesn't want containers | App Service (Linux, Premium v3) |
| Container-first microservices, scale to zero | Container Apps |
| Short event-driven tasks | Functions |
| Windows-only legacy software | VM Scale Set |
| Strict network isolation / single-tenant compliance | App Service Environment v3 or Container Apps with dedicated workload profiles |
| Zero-downtime deployment on App Service | Slots + swap (Standard+) |
| Unpredictable HTTP traffic on Premium | Automatic scaling; otherwise rule-based autoscale |

---

## Common Mistakes

**Hosting**
- ARR affinity left on for stateless APIs → uneven load.
- Always On off → cold starts after idle.
- Critical and heavy apps on the same plan.

**Configuration**
- Secrets as plain app settings instead of Key Vault references / managed identity.
- Environment-specific settings not marked as slot settings → wrong resources after swap.

**Scaling**
- Storing session/state in memory or local disk; then scaling out breaks users.
- Scale-in thresholds too close to scale-out → flapping.

**Code**
- Long-running work inside HTTP requests (230 s front-end timeout).
- `new HttpClient()` per call (SNAT exhaustion), `.Result`/`.Wait()` (thread pool starvation).

---

## Try It Yourself

**Exercise 1 (easy):** You need a production App Service setup for an API that must survive a datacenter failure and deploy with zero downtime. List tier, instance count and settings.

**Exercise 2 (medium):** After swapping, users see errors for ~30 seconds and the Application Insights shows the new instances' first requests took 20 s. What went wrong and how do you fix it?

**Exercise 3 (medium):** Write the configuration (app settings) for a staging slot where `FeatureFlags__Label=staging` must stay with the slot but `ServiceBus__Namespace` must be the production namespace in both slots. Which should be slot settings?

### Answers

**1.** Premium v3 (or v4) Linux plan, **zone-redundant**, at least **3 instances**; Always On, ARR affinity off, HTTPS only, TLS 1.2+, health check path, autoscale rules, a **staging slot** with warm-up settings, user-assigned managed identity, Key Vault references, App Insights.

**2.** Swap completed before the app was warmed (or warm-up pinged a path that didn't initialize caches/JIT/DB connections). Set `WEBSITE_SWAP_WARMUP_PING_PATH=/health/ready` + `WEBSITE_SWAP_WARMUP_PING_STATUSES=200`, or `applicationInitialization` paths; use swap with preview; make startup initialize lazily but quickly; consider ReadyToRun compilation.

**3.** `FeatureFlags__Label` → **slot setting** (sticky) in both slots with different values. `ServiceBus__Namespace` → **not** sticky, same value in both slots (production namespace), so it doesn't matter that it travels.

```bash
az webapp config appsettings set -g rg -n app-cps-api-prod --slot staging \
  --slot-settings FeatureFlags__Label=staging \
  --settings ServiceBus__Namespace=sb-cps-prod-weu.servicebus.windows.net
```

---

## Interview Questions

### Q1. ⭐ What is the difference between an App Service plan and an App Service app?

> **Answer:** The plan defines the compute resources - region, OS, tier, instance size and count - and is what you pay for. Apps are deployed onto a plan and share its instances; every app runs on all instances of the plan by default.

---

### Q2. ⭐ How do deployment slots work and what are sticky settings?

> **Answer:** Slots are separate live apps on the same plan. You deploy to a non-production slot, it warms up, then a swap switches routing so the warmed instances serve production. Rollback is swapping back. Settings marked as deployment slot settings stay with the slot; others move with the code during the swap.

---

### Q3. ⭐ Scale up vs scale out?

> **Answer:** Scale up changes instance size/tier (more CPU/RAM per instance) and restarts the app. Scale out adds instances and requires a stateless design. Autoscale adjusts instance count automatically by metrics or schedules.

---

### Q4. How do you store secrets for an App Service app?

> **Answer:** In Key Vault, accessed with the app's managed identity - either through Key Vault references in app settings (`@Microsoft.KeyVault(...)`) or the Key Vault configuration provider in code. Never in source control or plain app settings.

---

### Q5. Why should you disable ARR affinity for APIs?

> **Answer:** ARR affinity pins a client to an instance with a cookie. For stateless APIs this causes uneven load, hot instances and poor failover. Disable it and keep state in external stores like Redis or a database.

---

### Q6. How do you handle database migrations with slots?

> **Answer:** Both slots use the same database, so migrations must be backward compatible with the currently running version: expand/contract - add columns/tables first, deploy code that uses them, and remove old structures in a later release. This keeps swap-back rollback safe.

---

### Q7. How would you troubleshoot high memory on App Service?

> **Answer:** Check metrics per instance, use Diagnose and solve problems memory detectors, collect a memory dump via Kudu or dotnet-dump, analyze for leaks (undisposed objects, static caches). Mitigate with instance restart or scale-out; fix code; add alerts and Auto-Heal as a safety net.

---

Prev: [Load Balancer, Application Gateway, Front Door and WAF](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md) · Up: [Azure](README.md) · Next: [Azure Functions and Durable Functions](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md)

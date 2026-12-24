# Azure Traffic Routing: Load Balancer, Application Gateway, Front Door and WAF

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Load Balancing Basics: Layer 4 vs Layer 7, Regional vs Global](#1-load-balancing-basics-layer-4-vs-layer-7-regional-vs-global)
- [2. Azure Load Balancer](#2-azure-load-balancer)
- [3. Azure Application Gateway](#3-azure-application-gateway)
- [4. Azure Front Door](#4-azure-front-door)
- [5. Azure Traffic Manager](#5-azure-traffic-manager)
- [6. Web Application Firewall (WAF) and DDoS Protection](#6-web-application-firewall-waf-and-ddos-protection)
- [7. TLS Certificates, Custom Domains and Health Probes](#7-tls-certificates-custom-domains-and-health-probes)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

When your application runs on more than one instance - or in more than one region - something must decide **which instance receives each request**, stop unhealthy instances from getting traffic, terminate TLS (HTTPS), and block attacks. Azure offers four main services for this, and choosing between them is a favourite interview question:

- **Azure Load Balancer** - fast layer-4 (TCP/UDP) distribution inside a region.
- **Azure Application Gateway** - layer-7 (HTTP) reverse proxy inside a region, with optional WAF.
- **Azure Front Door** - global layer-7 entry point at Microsoft's edge, with CDN, WAF and multi-region failover.
- **Azure Traffic Manager** - global **DNS-based** routing for any protocol.

> **Remember:** **Global + HTTP → Front Door. Regional + HTTP → Application Gateway. Regional + any TCP/UDP → Load Balancer. Global + non-HTTP / DNS-level → Traffic Manager.** Put a **WAF** in front of every public web workload.

**Before you read this:** [04 - Networking](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md); HTTP, TLS and DNS basics.

---

## 1. Load Balancing Basics: Layer 4 vs Layer 7, Regional vs Global

### 🧭 In a Nutshell

- **Layer 4 (transport)** load balancers look only at IP addresses and ports (TCP/UDP). They can't see URLs, headers or cookies - they just forward packets very fast.
- **Layer 7 (application)** load balancers understand HTTP: they terminate TLS, read the path/host/headers, and can route `/api/*` to one backend and `/images/*` to another, rewrite headers and run a WAF.
- **Regional** services balance across instances in one region. **Global** services balance across regions.

### 🌍 Real-Life Analogy

- **Layer 4** = a postal sorting machine reading only the **postcode** on envelopes.
- **Layer 7** = a receptionist who **opens and reads** the letter, then forwards it to the right department, and throws away anything suspicious (WAF).
- **Global DNS routing (Traffic Manager)** = a phone directory that gives you the number of the **nearest open branch**; after that you call the branch directly.
- **Global proxy (Front Door)** = a nationwide **concierge desk** in every city: you always talk to the nearby concierge, who forwards your request over a private express network to the best branch.

### ⚙️ How It Actually Works

| Service | Layer | Scope | Proxy or DNS | WAF | Typical backend |
|---|---|---|---|---|---|
| Load Balancer | 4 | Regional (also cross-region tier) | Pass-through (no proxy) | ❌ | VMs, VM scale sets, AKS nodes |
| Application Gateway | 7 | Regional | Reverse proxy | ✅ | App Service, AKS, VMs, private IPs |
| Front Door | 7 | Global (edge) | Reverse proxy at edge | ✅ | App Service, APIM, App Gateway, Storage, Container Apps, any public or Private Link origin |
| Traffic Manager | DNS | Global | DNS only (client connects directly) | ❌ | Any public endpoint |

### 🔑 Key Takeaways

- Decide by **protocol (L4/L7)** and **scope (regional/global)**.

---

## 2. Azure Load Balancer

### 🧭 In a Nutshell

**Azure Load Balancer** distributes incoming TCP/UDP flows across healthy backend instances (VMs/VM scale sets) using a hash of source/destination IP, port and protocol. It can be **public** (internet-facing IP) or **internal** (private IP in a VNet).

### 🎯 Why Do We Need It?

For non-HTTP workloads (SQL Server Always On listeners on VMs, custom TCP services, gaming UDP), high-throughput low-latency forwarding, and as the building block under AKS `Service type: LoadBalancer`.

### ⚙️ How It Actually Works

- **Frontend IP** (public or private) → **load-balancing rules** (port mapping) → **backend pool** (NICs/IPs) with a **health probe** (TCP/HTTP/HTTPS).
- Flow-based: packets of the same connection go to the same backend. Optional **session persistence** by client IP.
- **Standard SKU** is zone-redundant, secure by default (closed unless an NSG allows) and has an SLA. The **Basic SKU was retired** (September 2025) - use Standard.
- **Outbound rules** provide SNAT for backends (NAT Gateway is generally preferred for outbound).
- **Gateway Load Balancer** chains third-party network virtual appliances transparently.

### 🏭 Real Production Example

The legacy OCR service runs on a VM scale set (3 instances across zones) behind an **internal Standard Load Balancer** on port 8443. Azure Functions call `https://10.20.5.10:8443` through VNet integration. A health probe on `/healthz` removes a VM that hangs.

**Failure:** all backends showed unhealthy after a hardening change - the NSG denied the `AzureLoadBalancer` service tag, so probes never arrived. Fix: allow `AzureLoadBalancer` inbound on the probe port.

### 💻 Practical Implementation

```bash
az network lb create -g rg-cps-prod-weu -n lbi-cps-ocr --sku Standard \
  --vnet-name vnet-cps-prod-weu --subnet snet-jobs --frontend-ip-name fe-ocr \
  --private-ip-address 10.20.5.10 --backend-pool-name be-ocr
az network lb probe create -g rg-cps-prod-weu --lb-name lbi-cps-ocr -n probe-ocr \
  --protocol Https --port 8443 --path /healthz
az network lb rule create -g rg-cps-prod-weu --lb-name lbi-cps-ocr -n rule-ocr \
  --protocol Tcp --frontend-port 8443 --backend-port 8443 \
  --frontend-ip-name fe-ocr --backend-pool-name be-ocr --probe-name probe-ocr
```

### 🔑 Key Takeaways

- L4, regional, very fast, no TLS termination or WAF. Use **Standard SKU**; allow probes in NSGs.

---

## 3. Azure Application Gateway

### 🧭 In a Nutshell

**Application Gateway** is a regional, managed **layer-7 reverse proxy**: it terminates TLS, routes by host name and URL path, supports cookie-based affinity, header rewrites, end-to-end TLS, autoscaling and an integrated **WAF** (WAF_v2 SKU). It lives **inside your VNet** in a dedicated subnet, so it can reach private backends.

### 🎯 Why Do We Need It?

- Single public (or private) entry for multiple regional web apps/APIs.
- Reach **private** backends (App Service with private endpoints, AKS, internal VMs).
- WAF protection when Front Door isn't used (e.g. internal-only apps reached over ExpressRoute).

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    C[Client] --> L["Listener<br/>(frontend IP, port 443, cert, hostname)"]
    L --> R["Routing rule<br/>(basic or path-based)"]
    R --> W{WAF policy}
    W --> BS["Backend settings<br/>(port, protocol, timeout, host override, affinity)"]
    BS --> BP1["Backend pool: cps-api<br/>(App Service PE IP)"]
    BS --> BP2["Backend pool: cps-admin"]
    HP[Health probe] -.-> BP1
```

Components: **frontend IP**, **listener** (port, protocol, certificate - often from Key Vault), **routing rules** (path maps like `/api/*` → pool A), **backend settings** (protocol, port, request timeout, *pick host name from backend* for App Service), **backend pools**, **health probes**, **rewrite rules**, **WAF policy**.

- **v2 SKU** (Standard_v2 / WAF_v2) supports autoscaling and zone redundancy; v1 is being retired.
- **Application Gateway for Containers** is a newer, Kubernetes-native L7 load balancer for AKS (Gateway API), successor to the AGIC ingress controller approach.

### 🏭 Real Production Example

The internal **CPS Admin portal** (used only from the corporate network over ExpressRoute) is exposed via a **private** Application Gateway WAF_v2 listener at `cps-admin.corp.contoso.com` → App Service private endpoint. Certificate pulled from Key Vault via the gateway's user-assigned identity.

**Failure:** after deploying, App Gateway returned **502 Bad Gateway**. Backend health showed "The Common Name of the leaf certificate doesn't match the host name" - the backend setting didn't override the host header, so App Service received the gateway's hostname. Fix: enable **"Override with new host name / pick host name from backend target"** (or use a custom domain on the app and pass the original host).

**Troubleshooting:** Portal → **Backend health** (shows exactly why a backend is unhealthy), access logs + WAF logs in Log Analytics (`AGWAccessLogs`, `AGWFirewallLogs` in resource-specific mode).

### 🔑 Key Takeaways

- Regional L7 proxy inside your VNet, with path routing, TLS and WAF. Check **Backend health** first for 502s.

---

## 4. Azure Front Door

### 🧭 In a Nutshell

**Azure Front Door** is Microsoft's **global** application delivery network. Clients connect to the nearest of Microsoft's 100+ **edge locations (POPs)** using **anycast**; Front Door terminates TLS there, applies WAF rules, serves cached content, and forwards the request over Microsoft's private backbone to the **best healthy origin** (lowest latency, by priority/weight). Tiers: **Standard** and **Premium** (Premium adds managed WAF rule sets, bot protection and **Private Link** to origins). Front Door (classic) is being retired - use Standard/Premium.

### 🎯 Why Do We Need It?

- **Global entry** with one hostname for users worldwide, with faster TLS handshakes at the edge.
- **Multi-region failover** in seconds-to-minutes based on health probes (no DNS TTL wait).
- **Edge WAF + DDoS absorption** before traffic reaches your region.
- **CDN caching** for static content (SPA files, images).

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    U1[User in Paris] --> E1[Edge POP Paris]
    U2[User in Dublin] --> E2[Edge POP Dublin]
    E1 & E2 --> WAF[WAF policy + rules engine]
    WAF --> RT{Route: cases.contoso.com/api/*}
    RT -->|priority 1| O1["Origin group: APIM West Europe"]
    RT -->|priority 2 failover| O2["Origin: APIM North Europe"]
    RT2{Route: /*} --> ST[Origin: Storage static website - SPA, cached]
```

Concepts:

| Concept | Meaning |
|---|---|
| **Endpoint** | `cps-xxxx.z01.azurefd.net` + custom domains like `cases.contoso.com` |
| **Route** | Matches domain + path patterns + protocols → origin group; caching on/off |
| **Origin group** | Set of origins with health probe settings and load-balancing (latency sensitivity, sample size) |
| **Origin** | Backend host with **priority** (failover order) and **weight** (traffic split) |
| **Rule set** | Rules engine: redirects, header changes, URL rewrite, cache overrides |
| **Security policy** | Attaches a WAF policy to domains |

Origin protection: an origin must accept traffic **only from your Front Door**. Options: Private Link (Premium) with public access disabled, or access restrictions using the `AzureFrontDoor.Backend` service tag **plus** checking the `X-Azure-FDID` header equals your Front Door profile ID (the service tag alone allows *any* customer's Front Door).

### 🏭 Real Production Example

CPS public entry: `cases.contoso.com` on **Front Door Premium**:

- `/*` → Storage static website (Angular SPA), cached at edge.
- `/api/*` → origin group with **APIM West Europe (priority 1)** and **APIM North Europe (priority 2)** via Private Link.
- WAF policy in **Prevention** mode with Microsoft managed Default Rule Set + Bot Manager + a custom rate-limit rule (max 1,000 requests per minute per IP to `/api/cases`).
- Managed TLS certificate for the custom domain (auto-renewed).

**Failure scenario (region outage):** West Europe APIM health probes fail → Front Door marks the origin unhealthy and sends traffic to North Europe automatically. The data layer fails over separately (SQL failover group), see [21](21-Azure-Architecture-Well-Architected-Framework-High-Availability-and-Disaster-Recovery.md).

**Troubleshooting:** responses include `X-Azure-Ref` - give it to support or search it in `FrontDoorAccessLog`/`FrontDoorWebApplicationFirewallLog`. A `403` with a WAF block page means a WAF rule matched; find the `ruleName` in WAF logs.

### 💻 Practical Implementation

Reading the real client IP in ASP.NET Core behind Front Door/APIM:

```csharp
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownNetworks.Clear();   // trust only because the app is reachable solely via Front Door/APIM (private)
    o.KnownProxies.Clear();
});

var app = builder.Build();
app.UseForwardedHeaders();     // before auth, logging, redirects

app.MapGet("/whoami", (HttpContext ctx) => new
{
    clientIp = ctx.Connection.RemoteIpAddress?.ToString(),
    scheme = ctx.Request.Scheme,
    fdRef = ctx.Request.Headers["X-Azure-Ref"].ToString()
});
// Output: {"clientIp":"203.0.113.24","scheme":"https","fdRef":"0Zb..."}
```

Validating the Front Door ID when the app is **not** private:

```csharp
app.Use(async (ctx, next) =>
{
    if (ctx.Request.Headers["X-Azure-FDID"] != builder.Configuration["FrontDoor:Id"])
    {
        ctx.Response.StatusCode = StatusCodes.Status403Forbidden;
        return;
    }
    await next();
});
// Prefer App Service access restrictions (service tag + X-Azure-FDID header filter) so blocked traffic never reaches your code.
```

### 🔑 Key Takeaways

- Global anycast edge, TLS + WAF + caching + fast multi-region failover. Lock origins down to **your** Front Door.

---

## 5. Azure Traffic Manager

### 🧭 In a Nutshell

**Traffic Manager** is a **DNS-based** global traffic router. When a client resolves `cps.trafficmanager.net`, Traffic Manager returns the address of the best endpoint based on a routing method (**priority, weighted, performance, geographic, multivalue, subnet**). The client then connects **directly** to that endpoint - Traffic Manager never sees the traffic.

### 🎯 Why Do We Need It?

Global routing for **non-HTTP** protocols, or when you need DNS-level failover across clouds/on-premises endpoints without a proxy.

### ⚙️ How It Actually Works

- Health monitoring of endpoints (HTTP/HTTPS/TCP probes).
- Failover speed limited by **DNS TTL** and client DNS caching (clients may keep using the failed endpoint until the record expires).
- No TLS termination, no WAF, no caching.

### 🏭 Real Production Example

A partner SFTP ingestion endpoint (TCP 22) runs in two regions; Traffic Manager with **priority** routing points `sftp.cps.contoso.com` to West Europe and fails over to North Europe. TTL is set to 30 seconds.

### 🔑 Key Takeaways

- DNS-only global routing; use when Front Door can't (non-HTTP). Failover depends on TTL.

---

## 6. Web Application Firewall (WAF) and DDoS Protection

### 🧭 In a Nutshell

- A **WAF** inspects HTTP requests and blocks common attacks: SQL injection, cross-site scripting (XSS), remote file inclusion, protocol violations, bad bots - based on the **OWASP** Core Rule Set / Microsoft Default Rule Set - plus your **custom rules** (geo-blocking, IP lists, rate limits). Azure WAF runs on **Front Door**, **Application Gateway** and **Application Gateway for Containers**.
- **Azure DDoS Protection:** every Azure public IP gets basic infrastructure protection; **DDoS Network/IP Protection** adds adaptive tuning, telemetry, rapid response support and cost protection for VNet public IPs. Front Door's edge absorbs volumetric attacks for HTTP.

### 🎯 Why Do We Need It?

Your code may have vulnerabilities you don't know about. A WAF is a safety net (not a replacement for secure code - parameterized queries, output encoding) and gives rate limiting/bot protection at the edge.

### ⚙️ How It Actually Works

- **Modes:** **Detection** (log only) and **Prevention** (block). Start in Detection, tune, then switch to Prevention.
- **Anomaly scoring** (DRS 2.x / CRS 3.x): each matched rule adds to a score; the request is blocked if the score crosses a threshold.
- **Exclusions:** exclude specific fields (e.g. a `description` JSON field that legitimately contains `<` or SQL-like text) instead of disabling whole rules.
- **Custom rules** evaluate first (priority order): allow/block/log, match on IP, geo, headers, query, rate limit.

### 🏭 Real Production Example

The CPS WAF ran in Detection mode for two weeks. Logs showed rule `942430` (SQL injection anomaly) firing on legitimate case descriptions containing many special characters. The team added an **exclusion** for `RequestBodyJsonArgNames: description` on that rule group, then switched to Prevention.

**Failure later:** partners reported random 403s on file uploads >128 KB. WAF request body inspection limit was being hit. Fix: adjust body size limits for that route / send large documents directly to Blob Storage with a SAS ([note 12](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md)) instead of through the API.

```kusto
// Which WAF rules block the most requests? (Front Door, resource-specific table)
AzureDiagnostics
| where Category == "FrontDoorWebApplicationFirewallLog" and action_s == "Block"
| summarize hits = count() by ruleName_s, requestUri_s
| top 20 by hits
```

### 🔑 Key Takeaways

- WAF in front of every public app: Detection → tune exclusions → Prevention. Use custom rate-limit and geo rules.

---

## 7. TLS Certificates, Custom Domains and Health Probes

### 🧭 In a Nutshell

- **TLS termination** = where HTTPS is decrypted. Typically at Front Door/App Gateway, then **re-encrypted** to the origin (end-to-end TLS) - recommended.
- **Custom domains:** add a CNAME (`cases.contoso.com` → Front Door endpoint) and validate ownership with a TXT record.
- **Certificates:** Front Door/App Service **managed certificates** (free, auto-renewed) or your own certificates stored in **Key Vault** (auto-rotation picks up new versions).
- **Health probes:** periodic requests to a health endpoint; failing backends stop receiving traffic.

### 🏭 Real Production Example

The CPS API exposes two endpoints with ASP.NET Core health checks:

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy())
    .AddSqlServer(builder.Configuration.GetConnectionString("Cases")!, tags: ["ready"]);   // AspNetCore.HealthChecks.SqlServer

app.MapHealthChecks("/health/live", new() { Predicate = r => r.Name == "self" });  // process alive
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") }); // dependencies OK
```

- Front Door / App Service health check probe **`/health/live`** - lightweight and fast.
- Readiness (with dependencies) is used by deployment smoke tests and Container Apps/AKS readiness probes.

**Failure (cascading):** the probe once checked SQL *and* Service Bus. A short Service Bus incident made **every** instance report unhealthy, so Front Door removed all origins and the API went fully down - although most endpoints didn't need Service Bus. Lesson: **liveness probes for load balancers should not depend on shared downstream services**.

### 🔑 Key Takeaways

- Terminate TLS at the edge, re-encrypt to origin, automate certificates with managed certs or Key Vault.
- Keep load-balancer probes **shallow**; use deep checks for readiness and monitoring.

---

## Where It's Used in Real Projects

**CPS layered entry architecture**

```mermaid
flowchart LR
    C[Clients worldwide] --> FD["Front Door Premium<br/>WAF, TLS, cache, global failover"]
    FD -->|Private Link| APIM1["APIM West Europe<br/>JWT, rate limit, routing"]
    FD -.failover.-> APIM2[APIM North Europe]
    APIM1 --> API["Case API (App Service, private)"]
    APIM1 --> DOCS["Document API (Container Apps, internal)"]
    CORP[Corporate network via ExpressRoute] --> AGW["App Gateway WAF_v2 (private)"] --> ADMIN[Admin portal]
    API --> ILB["Internal Load Balancer"] --> OCR["OCR VM scale set"]
```

Why this many layers?
- **Front Door:** global, edge WAF, failover across regions.
- **APIM:** API concerns - auth, quotas, versioning, transformations ([note 09](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md)).
- **App Gateway:** private regional entry for the internal admin app.
- **Internal Load Balancer:** L4 for the non-HTTP-friendly legacy VMs.

**Debugging a failed request across layers**

| Symptom | Likely layer | Where to look |
|---|---|---|
| 403 with WAF page | WAF | `FrontDoorWebApplicationFirewallLog` / `AGWFirewallLogs` |
| 502/503 from Front Door | Origin unreachable/unhealthy | Origin health, `FrontDoorAccessLog` (`httpStatusDetails`), Private Link approval |
| 401 | APIM `validate-jwt` or API auth | APIM `GatewayLogs`, App Insights |
| 429 | APIM rate limit or backend throttling | APIM logs, `Retry-After` header |
| 504 | Origin timeout (Front Door default 60 s, App Service ~230 s) | App Insights dependency durations |

---

## Which One Should I Use?

```mermaid
flowchart TD
    A[Incoming traffic] --> B{HTTP/HTTPS?}
    B -- No --> C{Global?}
    C -- Yes --> TM[Traffic Manager<br/>or cross-region Load Balancer]
    C -- No --> LB[Azure Load Balancer]
    B -- Yes --> D{Global users or multi-region?}
    D -- Yes --> FD[Front Door Std/Premium + WAF]
    D -- No --> E{Private/internal only or need VNet-native L7?}
    E -- Yes --> AGW[Application Gateway WAF_v2]
    E -- No --> FD2[Front Door is still a good default<br/>for public apps]
```

| Requirement | Choice |
|---|---|
| Public web/API, any scale | Front Door (+ APIM for APIs) |
| Internal web app over ExpressRoute | Application Gateway (private listener) |
| AKS ingress, Kubernetes-native | Application Gateway for Containers / ingress controllers |
| TCP/UDP within region | Load Balancer (Standard) |
| Non-HTTP global failover | Traffic Manager |
| Front Door + App Gateway together? | Yes, when you need edge global features **and** regional VNet-native routing/WAF |

---

## Common Mistakes

**Origin exposure**
- Leaving `*.azurewebsites.net` publicly reachable behind Front Door → attackers bypass WAF.
- Allowing the `AzureFrontDoor.Backend` tag without checking `X-Azure-FDID`.

**Health**
- Deep health probes that depend on shared services → total outage on a minor dependency blip.
- NSGs blocking probe traffic.

**WAF**
- Turning WAF on in Prevention mode on day one → blocks legitimate users.
- Disabling entire rule groups instead of precise exclusions.

**General**
- Using Traffic Manager for HTTP apps needing fast failover (DNS caching delays).
- Forgetting `UseForwardedHeaders` → wrong client IPs and http/https redirect loops.

---

## Try It Yourself

**Exercise 1 (easy):** Choose the service: (a) a public SPA + API used across Europe and Asia, (b) an internal HR web app only reachable from the corporate network, (c) a regional TCP service on VMs, (d) global failover for an MQTT broker on VMs.

**Exercise 2 (medium):** Front Door returns 503 for `/api/*` after you disabled public access on APIM and added a Private Link origin. What do you check?

**Exercise 3 (medium):** Design health endpoints for the CPS API so Front Door routes away from a broken region but doesn't take the whole API down when Redis has a 30-second blip.

### Answers

**1.** (a) Front Door Premium + WAF (+ APIM for the API). (b) Application Gateway WAF_v2 with private frontend. (c) Standard internal or public Load Balancer. (d) Traffic Manager (or cross-region Load Balancer for supported scenarios).

**2.** Is the Private Endpoint connection on APIM **approved** (Front Door Private Link requires approval on the origin)? Origin host name and host header correct? Health probe path reachable (returns 200) via the private link? Check origin health in Front Door and `FrontDoorAccessLog` error details; confirm APIM tier supports the inbound private endpoint.

**3.** `/health/live`: checks only the process (and maybe critical local state) → used by Front Door and App Service health check. `/health/ready`: checks SQL and critical dependencies → used for deployment validation/readiness. Redis is treated as non-critical (cache-aside falls back to DB), so it's reported as **Degraded**, not Unhealthy, and isn't in the probe Front Door uses. Region-wide failure (e.g. App Service down) still fails `/health/live` and triggers failover.

---

## Interview Questions

### Q1. ⭐ Compare Azure Load Balancer, Application Gateway, Front Door and Traffic Manager.

> **Answer:** Load Balancer is regional layer 4 (TCP/UDP), pass-through, for VMs. Application Gateway is a regional layer-7 reverse proxy in your VNet with TLS termination, path routing and WAF. Front Door is a global layer-7 edge proxy with anycast, WAF, caching and fast multi-region failover. Traffic Manager is global DNS-based routing for any protocol; failover depends on DNS TTL and it never sees traffic.

---

### Q2. ⭐ How do you make sure traffic can only reach your app through Front Door?

> **Answer:** Best: Front Door Premium with Private Link origins and public network access disabled on the origin. Otherwise restrict the origin to the `AzureFrontDoor.Backend` service tag and validate the `X-Azure-FDID` header matches your profile ID (App Service access restrictions support both).

---

### Q3. ⭐ What does a WAF protect against and how do you roll it out safely?

> **Answer:** OWASP-style attacks (SQLi, XSS, protocol attacks), bad bots, and abusive traffic via custom rules like rate limits and geo-filters. Roll out in Detection mode, analyze logs, add targeted exclusions for false positives, then switch to Prevention, and keep monitoring.

---

### Q4. Why can Traffic Manager failover be slower than Front Door?

> **Answer:** Traffic Manager only answers DNS queries; clients and resolvers cache answers for the TTL and some ignore TTL, so they keep connecting to the failed endpoint. Front Door is an in-path proxy that stops sending requests to unhealthy origins immediately based on its own probes.

---

### Q5. What's the difference between liveness and readiness health checks and which should a load balancer use?

> **Answer:** Liveness says the process is running; readiness says it can serve requests (dependencies ready). Load balancers should use a lightweight check that reflects whether this instance/region can serve traffic, avoiding shared dependencies that would make all instances fail together; deep dependency checks belong in readiness and monitoring.

---

### Q6. What causes a 502 from Application Gateway and how do you troubleshoot it?

> **Answer:** The gateway couldn't get a valid response from the backend: unhealthy backends (probe failures, NSG blocking, wrong port), TLS/host name mismatch, backend timeouts or DNS problems. Check Backend health in the portal (it gives the reason), access logs, backend settings (host name override, protocol), and NSG/UDR on the gateway subnet.

---

Prev: [VNet, Subnets, NSG, DNS and Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md) · Up: [Azure](README.md) · Next: [VMs, App Service, Deployment Slots and Scaling](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md)

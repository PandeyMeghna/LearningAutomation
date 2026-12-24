# Azure API Management: Gateway, Policies, Products and Security

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What an API Gateway Is and Why APIM Exists](#1-what-an-api-gateway-is-and-why-apim-exists)
- [2. APIM Components and Tiers](#2-apim-components-and-tiers)
- [3. APIs, Operations, Products and Subscriptions](#3-apis-operations-products-and-subscriptions)
- [4. Policies: The Request Pipeline](#4-policies-the-request-pipeline)
- [5. Security: JWT Validation, Managed Identity and mTLS](#5-security-jwt-validation-managed-identity-and-mtls)
- [6. Rate Limiting, Quotas, Caching and Backends](#6-rate-limiting-quotas-caching-and-backends)
- [7. Versioning, Revisions, Networking and APIOps](#7-versioning-revisions-networking-and-apiops)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

As soon as you have more than one API - or external consumers such as partners and mobile apps - you need a single, controlled front door for them: authenticate callers, limit how much they can call, route to the right backend, hide internal URLs, transform requests, publish documentation and collect analytics. **Azure API Management (APIM)** is Azure's fully managed **API gateway** and API platform that does this without changing your backend code.

This note explains APIM's architecture and tiers, how APIs are organized (**APIs, operations, products, subscriptions**), the **policy** pipeline (APIM's superpower), production security (**JWT validation**, managed identity to backends), rate limiting/quotas, caching, backend load balancing and circuit breakers, versioning, networking and **APIOps** (APIM as code).

> **Remember:** APIM sits between clients and backends. Every request passes through **inbound → backend → outbound** policies (and **on-error** if something fails). In production: validate JWTs at the gateway, rate-limit per client, call backends with **managed identity**, keep backends **private**, and manage APIM configuration **as code**.

**Before you read this:** [02 - OAuth and JWT](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md), [05 - Front Door](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md); REST API design ([03-Web-API](../../03-Web-API/README.md)).

---

## 1. What an API Gateway Is and Why APIM Exists

### 🧭 In a Nutshell

An **API gateway** is a reverse proxy dedicated to APIs. Clients call `https://api.contoso.com/cases/v1/cases/123`; the gateway authenticates, applies rules, forwards the request to the real backend (`https://app-cps-api-prod.azurewebsites.net/api/cases/123`), and returns the response.

### 🎯 Why Do We Need It?

Without a gateway, **every** backend must implement authentication, throttling, CORS, logging, versioning and documentation - inconsistently. A gateway centralizes these **cross-cutting concerns**:

| Concern | Without APIM | With APIM |
|---|---|---|
| Authentication | Each API validates tokens its own way | Uniform `validate-jwt` at the edge (API still validates for defense in depth) |
| Throttling | Custom middleware per API | `rate-limit-by-key`, `quota-by-key` |
| Consumer onboarding | Emails with URLs and keys | Developer portal, products, subscriptions |
| Backend changes | Clients must update URLs | Gateway hides backend topology |
| Analytics | Scattered logs | Central per-API/per-consumer analytics |
| Legacy APIs (SOAP) | Clients must speak SOAP | SOAP-to-REST transformation |

### 🌍 Real-Life Analogy

APIM is a **hotel reception**: guests (clients) never wander into the kitchen (backends). Reception checks the booking (authentication), enforces house rules (policies, rate limits), directs requests to the right department (routing), translates for foreign guests (transformation), and keeps a guest register (analytics).

### 🔑 Key Takeaways

- An API gateway centralizes security, traffic control, routing, transformation and observability for many APIs.

---

## 2. APIM Components and Tiers

### 🧭 In a Nutshell

| Component | Role |
|---|---|
| **Gateway (data plane)** | Receives API calls, runs policies, forwards to backends |
| **Management plane** | Configure APIs, policies, products, users (Portal, ARM/Bicep, REST, CLI) |
| **Developer portal** | Auto-generated website where API consumers read docs, try APIs and get subscription keys |
| **Self-hosted gateway** | Containerized gateway you run on-prem/other clouds/AKS, managed from Azure (hybrid) |
| **Workspaces** | Federated model: teams manage their own APIs in a shared APIM instance |

**Tiers** (check current docs for exact limits and features):

| Tier | Notes | Typical use |
|---|---|---|
| Consumption | Serverless, pay per call, limited features (no developer portal-hosted, limited caching/VNet) | Lightweight, serverless APIs |
| Developer | No SLA, single unit | Dev/test only |
| Basic / Standard | Classic tiers with SLA | Small to medium production |
| **Basic v2 / Standard v2 / Premium v2** | Newer v2 platform: fast provisioning, scaling; Standard v2 supports outbound VNet integration; Premium v2 adds full VNet injection and higher scale | Most new production deployments |
| Premium (classic) | Multi-region deployment, VNet injection, availability zones, self-hosted gateways | Large enterprise, multi-region |

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    C[Client] --> GW["APIM Gateway<br/>(inbound → backend → outbound policies)"]
    GW --> B1[Case API]
    GW --> B2[Document service]
    GW --> B3[Legacy SOAP service]
    DEV[Developers] --> DP[Developer portal]
    OPS[Pipeline / Portal] --> MP[Management plane] -.config.-> GW
    GW -.logs/metrics.-> AI[App Insights + Log Analytics]
```

Capacity is measured in **units** (classic) - each unit adds throughput; autoscale is possible on supported tiers.

### 🔑 Key Takeaways

- APIM = gateway + management plane + developer portal. For new production, consider v2 tiers; Premium for multi-region and full network isolation.

---

## 3. APIs, Operations, Products and Subscriptions

### 🧭 In a Nutshell

| Concept | Meaning | CPS example |
|---|---|---|
| **API** | A set of operations with a base path and backend (often imported from OpenAPI) | `Cases API`, path `cases`, backend Case API |
| **Operation** | One endpoint: method + URL template | `GET /cases/{id}`, `POST /cases` |
| **Product** | A bundle of APIs offered to consumers with its own policies (limits) and access rules | `Partner-Standard` (Cases API, 100 calls/min), `Internal` (all APIs) |
| **Subscription** | A consumer's access to a product (or API), identified by **subscription keys** (primary/secondary) | Partner "Acme Insurance" subscribed to `Partner-Standard` |
| **Groups / users** | Developer portal identities; control product visibility | `Partners`, `Developers` |

Clients send the key in the `Ocp-Apim-Subscription-Key` header (name configurable).

### 🎯 Why Do We Need It?

Products and subscriptions let you **package and monetize/limit** APIs differently per audience and **identify which consumer** is calling (analytics, per-consumer limits, revoke a single partner).

### ⚙️ How It Actually Works

- **Subscription keys identify, they don't strongly authenticate.** A key is a shared secret; combine it with **OAuth 2.0 JWTs** for real authentication and authorization.
- Policies apply at scopes: **Global → Workspace → Product → API → Operation**, combined with `<base />` (which inserts the parent scope's policies at that point).

### 🏭 Real Production Example

- The CPS **Angular SPA** uses the `Internal` product with **subscription required = off**; it relies on Entra JWTs only (a key in a SPA would be public anyway).
- **Partners** use the `Partner-Standard` product: subscription key (to identify the partner and apply per-partner quotas) **plus** client-credentials JWT with the `Cases.Ingest` role.
- When partner Acme leaked its key, the team **regenerated** Acme's primary key; Acme switched to its secondary key first (zero-downtime rotation) - no other partner affected.

### 💻 Practical Implementation

```bash
# Import an API from the backend's OpenAPI document
az apim api import -g rg-cps-prod-weu -n apim-cps-prod-weu --api-id cases-v1 \
  --path cases/v1 --display-name "Cases API v1" --specification-format OpenApi \
  --specification-url https://app-cps-api-dev-weu.azurewebsites.net/openapi/v1.json \
  --service-url https://app-cps-api-prod.azurewebsites.net/api
```

```csharp
// Client calling through APIM
var http = new HttpClient { BaseAddress = new Uri("https://api.contoso.com/cases/v1/") };
http.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", partnerKey);         // identifies the consumer
http.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken); // authenticates
var response = await http.GetAsync("cases/CASE-1001");
Console.WriteLine((int)response.StatusCode);   // Output: 200
```

### 🔑 Key Takeaways

- APIs contain operations; products bundle APIs; subscriptions grant consumers access with keys. Keys identify; **JWTs authenticate**.

---

## 4. Policies: The Request Pipeline

### 🧭 In a Nutshell

**Policies** are XML statements executed by the gateway in four sections:

```xml
<policies>
  <inbound>   <!-- before forwarding: auth, rate limit, rewrite, set headers, cache lookup -->
    <base />
  </inbound>
  <backend>   <!-- forwarding: retry, timeout, choose backend -->
    <base />
  </backend>
  <outbound>  <!-- before returning: transform, remove headers, cache store -->
    <base />
  </outbound>
  <on-error>  <!-- when anything above fails -->
    <base />
  </on-error>
</policies>
```

**Policy expressions** are C# snippets inside `@(...)` or `@{...}` with access to the `context` object (`context.Request`, `context.Response`, `context.Subscription`, `context.User`, `context.Variables`, `context.RequestId`).

### 🎯 Why Do We Need It?

Policies change behavior **without redeploying backends**: add auth, limits, CORS, caching, header changes, mock responses or routing logic in minutes.

### 🌍 Real-Life Analogy

Policies are **airport security checkpoints**: check-in (inbound validation), boarding (backend), arrival customs (outbound filtering), and an incident desk (on-error).

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant C as Client
    participant IN as Inbound policies
    participant BE as Backend section
    participant API as Backend API
    participant OUT as Outbound policies
    C->>IN: Request
    IN->>IN: validate-jwt, rate-limit, set-header, rewrite-uri
    IN->>BE: forward-request (timeout, retry)
    BE->>API: HTTP call
    API-->>OUT: Response
    OUT->>OUT: remove internal headers, transform, cache-store
    OUT-->>C: Response
    Note over IN,OUT: Any error → on-error section
```

Frequently used policies:

| Category | Policies |
|---|---|
| Access | `validate-jwt`, `validate-azure-ad-token`, `check-header`, `ip-filter`, `validate-client-certificate` |
| Traffic | `rate-limit`, `rate-limit-by-key`, `quota`, `quota-by-key`, `limit-concurrency` |
| Routing | `set-backend-service`, `rewrite-uri`, `forward-request`, `retry`, `choose` (if/else) |
| Transformation | `set-header`, `set-query-parameter`, `set-body`, `json-to-xml`, `find-and-replace` |
| Caching | `cache-lookup`, `cache-store`, `cache-lookup-value`, `cache-store-value` |
| Auth to backend | `authentication-managed-identity`, `authentication-certificate` |
| Validation | `validate-content`, `validate-parameters`, `validate-headers` (against OpenAPI schema) |
| Other | `cors`, `mock-response`, `return-response`, `send-request`, `log-to-eventhub`, `emit-metric` |
| AI gateway | `llm-token-limit`, `llm-emit-token-metric`, semantic caching (for Azure OpenAI / LLM APIs) |

### 🔑 Key Takeaways

- Inbound → backend → outbound → on-error; `<base />` composes scopes; C# expressions make policies dynamic.

---

## 5. Security: JWT Validation, Managed Identity and mTLS

### 🧭 In a Nutshell

- **Validate tokens at the gateway** with `validate-jwt` (generic OIDC) or `validate-azure-ad-token` (Entra-specific, simpler).
- **Call backends securely:** APIM's managed identity obtains a token for the backend (`authentication-managed-identity`), or mTLS with client certificates. Backends accept traffic **only from APIM** (private networking + token check).
- **Secrets** used in policies are stored as **named values** backed by **Key Vault**.

### 🎯 Why Do We Need It?

Rejecting invalid traffic at the edge protects backends from load and attacks; securing the APIM→backend hop prevents attackers from bypassing APIM.

### ⚙️ How It Actually Works

```xml
<!-- API-scope inbound policy for the Cases API -->
<inbound>
  <base />
  <validate-azure-ad-token tenant-id="{{tenant-id}}" header-name="Authorization"
                           failed-validation-httpcode="401" failed-validation-error-message="Unauthorized">
    <client-application-ids>
      <application-id>{{cps-spa-client-id}}</application-id>
      <application-id>{{partner-acme-client-id}}</application-id>
    </client-application-ids>
    <audiences>
      <audience>api://cps-api</audience>
    </audiences>
    <required-claims>
      <claim name="roles" match="any">
        <value>Case.Worker</value>
        <value>Cases.Ingest</value>
      </claim>
    </required-claims>
  </validate-azure-ad-token>

  <!-- Remove anything clients shouldn't control; pass correlation -->
  <set-header name="X-Forwarded-Client-Id" exists-action="override">
    <value>@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Claims.GetValueOrDefault("azp", "unknown"))</value>
  </set-header>
  <set-header name="X-Correlation-Id" exists-action="skip">
    <value>@(context.RequestId.ToString())</value>
  </set-header>
</inbound>
```

Generic `validate-jwt` equivalent (works with any OIDC provider, e.g. External ID):

```xml
<validate-jwt header-name="Authorization" failed-validation-httpcode="401" require-scheme="Bearer">
  <openid-config url="https://login.microsoftonline.com/{{tenant-id}}/v2.0/.well-known/openid-configuration" />
  <audiences><audience>api://cps-api</audience></audiences>
  <issuers><issuer>https://login.microsoftonline.com/{{tenant-id}}/v2.0</issuer></issuers>
</validate-jwt>
```

Backend authentication with APIM's managed identity:

```xml
<inbound>
  <base />
  <!-- Option A: forward the user's token (backend validates it again) -->
  <!-- Option B: replace it with APIM's own identity for service-to-service backends -->
  <authentication-managed-identity resource="api://cps-document-service" client-id="{{apim-uami-client-id}}" />
</inbound>
```

### 🏭 Real Production Example

- **CPS Case API**: APIM validates the user JWT and **forwards it** - the backend validates again and uses the user identity (`oid`) for auditing and fine-grained authorization (defense in depth; the backend never trusts "APIM said it's OK").
- **Document service** (internal): APIM calls it with **its managed identity**; the service only accepts tokens whose `azp`/`appid` is APIM's identity.
- Backends have **public access disabled**; APIM reaches them over the VNet/private endpoints.

**Failure:** after an Entra **signing key rollover**, nothing broke - because APIM and Microsoft.Identity.Web fetch keys from OpenID metadata dynamically. A team that had **hard-coded** the signing key in a `validate-jwt` `<issuer-signing-keys>` element had an outage. Lesson: always use `openid-config`.

**Troubleshooting 401s:** APIM **Trace** (request tracing in the test console, or debug via the `Ocp-Apim-Trace`-style tracing in supported tiers / VS Code extension) shows which policy rejected the request and why (e.g. "Audience mismatch").

### 🔑 Key Takeaways

- Validate JWTs at APIM **and** in the backend. Use managed identity for APIM→backend; keep backends private; never hard-code signing keys.

---

## 6. Rate Limiting, Quotas, Caching and Backends

### 🧭 In a Nutshell

- **Rate limit:** short-term burst control, e.g. 100 calls per 60 seconds → `429 Too Many Requests` with `Retry-After`.
- **Quota:** long-term volume, e.g. 100,000 calls per month.
- **By key:** limit per any expression - subscription, client app ID (`azp`), user (`oid`), IP.
- **Caching:** store GET responses (built-in cache or **external Azure Cache for Redis**) to reduce backend load.
- **Backends:** named backend entities with **load-balanced pools** (round robin, weighted, priority) and **circuit breaker** rules.

### 🎯 Why Do We Need It?

To protect backends from abusive or buggy clients (a partner's retry loop), guarantee fair usage between consumers, and enforce commercial plans.

### ⚙️ How It Actually Works

```xml
<inbound>
  <base />
  <!-- Per client app: 300 calls/min burst control -->
  <rate-limit-by-key calls="300" renewal-period="60"
      counter-key="@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Claims.GetValueOrDefault("azp", context.Request.IpAddress))"
      increment-condition="@(context.Response.StatusCode < 500)"
      remaining-calls-header-name="X-RateLimit-Remaining" retry-after-header-name="Retry-After" />

  <!-- Per subscription: 1M calls/month -->
  <quota-by-key calls="1000000" renewal-period="2592000" counter-key="@(context.Subscription.Id)" />

  <!-- Cache GET reference data for 10 minutes, vary by query param -->
  <cache-lookup vary-by-developer="false" vary-by-developer-groups="false" downstream-caching-type="none">
    <vary-by-query-parameter>category</vary-by-query-parameter>
  </cache-lookup>

  <set-backend-service backend-id="case-api-pool" />
</inbound>
<outbound>
  <base />
  <cache-store duration="600" />
</outbound>
```

- Rate-limit counters are approximate and kept **per gateway instance/region** in some tiers - treat them as protection, not exact billing.
- **Backend pool + circuit breaker** (configured on the backend entity): if a backend returns many 5xx/429 within a window, APIM "trips" and stops sending to it for a period, routing to others in the pool.

### 🏭 Real Production Example

The Case API backend runs in **two regions**. APIM backend `case-api-pool` uses **priority** routing: West Europe priority 1, North Europe priority 2, with a circuit breaker (trip after 5 server errors in 1 minute, 1 minute break). Partner `Acme` has 300 calls/min; the SPA has per-user limits (`oid`) to stop a misbehaving browser tab.

**Failure:** a partner's bug sent the same request in a tight loop. Without per-client limits, it would have consumed backend capacity for everyone; with `rate-limit-by-key`, only Acme received 429s. The partner's client honored `Retry-After` after the fix.

```csharp
// Client-side: honor 429 Retry-After (Microsoft.Extensions.Http.Resilience does this in the standard pipeline)
builder.Services.AddHttpClient<CpsClient>(c => c.BaseAddress = new Uri("https://api.contoso.com/cases/v1/"))
    .AddStandardResilienceHandler();   // retries 429/5xx with backoff, respects Retry-After
```

### 🔑 Key Takeaways

- Rate limit (bursts) + quota (volume), keyed per consumer. Use backend pools + circuit breakers for resilience and caching for read-heavy data.

---

## 7. Versioning, Revisions, Networking and APIOps

### 🧭 In a Nutshell

- **Versions:** breaking changes exposed side-by-side (`/cases/v1`, `/cases/v2`, or header/query versioning) - consumers choose when to migrate.
- **Revisions:** non-breaking changes to an API, tested on a revision URL (`;rev=3`) and then made **current**, with a change log.
- **Networking:**
  - Inbound private: **private endpoint** on APIM (supported tiers), or **VNet injection** in internal mode (Premium/Premium v2/Developer).
  - Outbound to private backends: **VNet integration** (Standard v2/Premium v2) or VNet injection (classic Premium/Developer).
  - Typical public setup: **Front Door (WAF) → APIM (private)** → private backends.
- **APIOps:** manage APIM configuration (APIs, policies, products, named values) **as code** in git, with pipelines to extract from dev and publish to test/prod (Microsoft's APIOps toolkit, Bicep, or Terraform).

### 🏭 Real Production Example

- `cases/v1` and `cases/v2` coexist for 6 months; v1 responses include a `Deprecation` and `Sunset` header via outbound policy, and analytics show which partners still call v1.
- APIM configuration lives in the `cps-apim` repo; a PR changing a policy is reviewed, deployed to dev APIM, tested, and promoted. Manual Portal edits in prod are disabled by RBAC (only the pipeline identity has write access).
- **Monitoring:** APIM diagnostic settings send `GatewayLogs` (resource-specific `ApiManagementGatewayLogs`) to Log Analytics, and requests to Application Insights for end-to-end traces (APIM appears as a node in the Application Map).

```kusto
// Top APIs by 5xx in the last hour
ApiManagementGatewayLogs
| where TimeGenerated > ago(1h) and ResponseCode >= 500
| summarize errors = count(), p95 = percentile(TotalTime, 95) by ApiId, OperationId, BackendResponseCode
| order by errors desc
```

### 🔑 Key Takeaways

- Versions for breaking changes, revisions for safe non-breaking ones. Keep APIM private behind Front Door and manage it with APIOps.

---

## Where It's Used in Real Projects

**Complete CPS Cases API policy (API scope)**

```xml
<policies>
  <inbound>
    <base />
    <cors allow-credentials="true">
      <allowed-origins><origin>https://cases.contoso.com</origin></allowed-origins>
      <allowed-methods><method>GET</method><method>POST</method><method>PUT</method></allowed-methods>
      <allowed-headers><header>Authorization</header><header>Content-Type</header></allowed-headers>
    </cors>
    <validate-azure-ad-token tenant-id="{{tenant-id}}">
      <audiences><audience>api://cps-api</audience></audiences>
    </validate-azure-ad-token>
    <rate-limit-by-key calls="300" renewal-period="60"
        counter-key="@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Claims.GetValueOrDefault("azp", "anon"))" />
    <validate-content unspecified-content-type-action="prevent" max-size="1048576" size-exceeded-action="prevent" errors-variable-name="bodyErrors">
      <content type="application/json" validate-as="json" action="prevent" />
    </validate-content>
    <set-header name="X-Correlation-Id" exists-action="skip"><value>@(context.RequestId.ToString())</value></set-header>
    <set-backend-service backend-id="case-api-pool" />
  </inbound>
  <backend>
    <forward-request timeout="30" />
  </backend>
  <outbound>
    <base />
    <set-header name="X-Powered-By" exists-action="delete" />
    <set-header name="X-AspNet-Version" exists-action="delete" />
  </outbound>
  <on-error>
    <base />
    <return-response>
      <set-status code="@(context.Response?.StatusCode ?? 500)" />
      <set-header name="Content-Type" exists-action="override"><value>application/problem+json</value></set-header>
      <set-body>@{
        return new JObject(
          new JProperty("title", context.LastError.Message),
          new JProperty("status", context.Response?.StatusCode ?? 500),
          new JProperty("traceId", context.RequestId.ToString())).ToString();
      }</set-body>
    </return-response>
  </on-error>
</policies>
```

**Reading the correlation ID in the .NET backend**

```csharp
app.Use(async (ctx, next) =>
{
    var correlationId = ctx.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? ctx.TraceIdentifier;
    using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = correlationId }))
    {
        ctx.Response.Headers["X-Correlation-Id"] = correlationId;
        await next();
    }
});
// With OpenTelemetry/App Insights, W3C traceparent is propagated automatically through APIM as well.
```

---

## Which One Should I Use?

| Need | Choose |
|---|---|
| Many APIs, external consumers, developer portal, per-consumer limits | APIM |
| Global edge WAF/caching/failover for web + API | Front Door (often **in front of** APIM) |
| Regional L7 routing to web apps, no API product features | Application Gateway |
| Lightweight reverse proxy inside your own .NET solution | YARP (in-app) |
| Serverless, low-volume APIs | APIM Consumption tier |
| Hybrid / on-prem APIs managed centrally | APIM self-hosted gateway |
| Governing LLM/Azure OpenAI usage (token limits, load balancing) | APIM AI gateway policies |

**APIM vs Front Door vs Application Gateway**

| | APIM | Front Door | App Gateway |
|---|---|---|---|
| Focus | API lifecycle & policies | Global edge delivery | Regional L7 load balancing |
| Auth (JWT) | ✅ rich | Limited (WAF rules only) | ❌ |
| Rate limit per consumer | ✅ | Per IP/rule (WAF) | Limited (WAF) |
| Developer portal / products | ✅ | ❌ | ❌ |
| WAF | ❌ (use FD/AGW in front) | ✅ | ✅ |

---

## Common Mistakes

**Security**
- Treating subscription keys as authentication; putting keys in SPAs/mobile apps.
- Validating JWTs only at APIM and trusting all traffic in the backend (which might be reachable directly).
- Hard-coded signing keys or secrets in policies instead of `openid-config` and Key Vault named values.

**Operations**
- Editing policies manually in the production Portal (no review, no history).
- No APIM diagnostics → impossible to trace 401/429/5xx.

**Design**
- Putting heavy business logic in policy expressions - keep policies for cross-cutting concerns.
- Ignoring per-region rate-limit counters and expecting exact global limits.

**Networking**
- APIM private but backends public (attackers bypass APIM) - or vice versa.

---

## Try It Yourself

**Exercise 1 (easy):** Write a policy that allows max **10 calls per minute per client IP** to `POST /cases` and returns a `Retry-After` header.

**Exercise 2 (medium):** Partners must use both a subscription key and an Entra JWT with role `Cases.Ingest`; internal SPA users must not need a key. How do you configure products/APIs?

**Exercise 3 (medium):** Write an `on-error` policy that hides internal error details and returns RFC 7807 problem JSON with a trace ID.

### Answers

**1.**

```xml
<inbound>
  <base />
  <rate-limit-by-key calls="10" renewal-period="60" counter-key="@(context.Request.IpAddress)"
                     retry-after-header-name="Retry-After" />
</inbound>
```

Apply it at the `POST /cases` **operation** scope.

**2.** Option: two APIs/products. `Partner-Standard` product with **subscription required**, containing the partner API (same backend) with `validate-azure-ad-token` requiring `roles` = `Cases.Ingest`. `Internal` product (or the internal API) with **subscription not required**, `validate-azure-ad-token` requiring the SPA client ID and user roles. Alternatively, one API with subscription optional and a `choose` policy - but separate products are clearer.

**3.** See the `on-error` block in [Where It's Used in Real Projects](#where-its-used-in-real-projects): `return-response` with `application/problem+json`, generic `title` (use a fixed message like "An error occurred" instead of `context.LastError.Message` in production if messages may leak internals), `status`, and `traceId = context.RequestId`.

---

## Interview Questions

### Q1. ⭐ What is Azure API Management and what problems does it solve?

> **Answer:** A managed API gateway and API platform. It centralizes cross-cutting concerns - authentication, rate limiting and quotas, routing, transformation, caching, versioning, analytics - and provides a developer portal with products and subscriptions, without changing backend code.

---

### Q2. ⭐ Explain the APIM policy pipeline and scopes.

> **Answer:** Policies run in inbound (before the backend), backend (forwarding), outbound (response) and on-error sections. They can be defined at global, workspace, product, API and operation scopes; `<base />` determines where parent-scope policies execute. Policy expressions use C# with the `context` object.

---

### Q3. ⭐ How do you secure APIs in APIM?

> **Answer:** Validate OAuth 2.0 JWTs with `validate-azure-ad-token`/`validate-jwt` (audience, issuer, required roles/scopes), use subscription keys only to identify consumers, rate-limit per client, authenticate to backends with APIM's managed identity or mTLS, keep backends private, store secrets as Key Vault-backed named values, and put a WAF (Front Door/App Gateway) in front.

---

### Q4. What's the difference between products and subscriptions?

> **Answer:** A product bundles one or more APIs with policies and visibility for an audience (e.g. Partner-Standard with limits). A subscription grants a specific consumer access to a product or API and provides primary/secondary keys used to identify the caller.

---

### Q5. Rate limit vs quota?

> **Answer:** Rate limits cap short-term bursts (calls per seconds/minutes) and return 429 with Retry-After; quotas cap total volume over long periods (day/month). Both can be keyed per subscription, client ID, user or IP.

---

### Q6. Versions vs revisions in APIM?

> **Answer:** Versions expose breaking changes side by side (v1, v2) so consumers migrate on their own schedule. Revisions are non-breaking changes to the same version, testable via a revision URL and then made current, with change logs.

---

### Q7. How would you deploy APIM changes safely?

> **Answer:** APIOps: keep APIs, policies, products and named values in git; extract from dev, review via PR, publish to test and prod through pipelines (Bicep/Terraform/APIOps tool); restrict manual changes; use revisions for non-breaking changes and monitor gateway logs after release.

---

Prev: [Container Apps, ACR and AKS](08-Azure-Containers-Container-Apps-ACR-and-AKS.md) · Up: [Azure](README.md) · Next: [Key Vault and App Configuration](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md)

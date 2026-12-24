# Azure Key Vault and App Configuration: Secrets, Certificates and Feature Flags

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Azure Key Vault: Secrets, Keys and Certificates](#1-azure-key-vault-secrets-keys-and-certificates)
- [2. Key Vault Security: RBAC, Networking, Soft Delete and Purge Protection](#2-key-vault-security-rbac-networking-soft-delete-and-purge-protection)
- [3. Using Key Vault from .NET](#3-using-key-vault-from-net)
- [4. Secret Rotation and Certificate Lifecycle](#4-secret-rotation-and-certificate-lifecycle)
- [5. Azure App Configuration: Centralized Settings](#5-azure-app-configuration-centralized-settings)
- [6. Feature Flags with Microsoft.FeatureManagement](#6-feature-flags-with-microsoftfeaturemanagement)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every application has **configuration** (URLs, timeouts, limits) and **secrets** (API keys, passwords, certificates, encryption keys). Putting them in `appsettings.json`, environment variables in pipelines or source control leads to leaks and painful environment management.

- **Azure Key Vault** is the secure store for **secrets, cryptographic keys and certificates**, with access control, auditing, rotation and hardware-backed protection.
- **Azure App Configuration** is the central store for **non-secret application settings and feature flags**, with labels per environment, dynamic refresh without restarts, snapshots and Key Vault references for secrets.

> **Remember:** With managed identity, many apps need **no secrets at all**. For the secrets that remain (third-party API keys, certificates), use **Key Vault** with **RBAC + private endpoint + purge protection**. Put normal settings and **feature flags** in **App Configuration**, and let it reference Key Vault for secrets.

**Before you read this:** [03 - Managed Identities and RBAC](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [06 - App Service configuration](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md); ASP.NET Core configuration and options pattern ([02-DotNet-and-ASP-NET-Core](../../02-DotNet-and-ASP-NET-Core/README.md)).

---

## 1. Azure Key Vault: Secrets, Keys and Certificates

### 🧭 In a Nutshell

Key Vault stores three kinds of objects:

| Object | What it is | CPS example | Can you read the value? |
|---|---|---|---|
| **Secret** | Any small string/blob (≤ 25 KB): API keys, passwords, connection strings | `PartnerAddressApiKey` | Yes (with permission) |
| **Key** | Cryptographic key (RSA/EC/AES-HSM) for encrypt/decrypt/sign/wrap | `cps-docs-cmk` used by Storage for customer-managed encryption | **No** - private key never leaves the vault; you send data to be signed/decrypted |
| **Certificate** | X.509 certificate with lifecycle (issuance, auto-renewal) - backed by a key + secret | `cases-contoso-com` TLS cert, `partner-mtls` client cert | Public part yes; private key via the backing secret if exportable |

Every object has **versions**; referencing without a version returns the latest.

**Tiers:** Standard (software-protected keys) and Premium (HSM-protected keys). **Azure Managed HSM** is a separate single-tenant FIPS 140-3 Level 3 HSM service for strict compliance.

### 🎯 Why Do We Need It?

- **Centralized, audited** secret storage (who read what, when).
- **No secrets in code, config files, images or pipeline variables.**
- **Rotation** without redeploying apps.
- **Crypto keys** that can't be exfiltrated (sign/decrypt happen inside the vault/HSM).

### 🌍 Real-Life Analogy

Key Vault is a **bank's safe-deposit box room**: you need ID (Entra identity) and authorization (RBAC role) to open a specific box; every visit is logged; for keys, it's like a **notary who stamps documents for you** - you never get to take the stamp home.

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant App as .NET app (managed identity)
    participant Entra as Entra ID
    participant KV as Key Vault (private endpoint)
    App->>Entra: token for https://vault.azure.net
    Entra-->>App: access token
    App->>KV: GET https://kv-cps-prod-weu.vault.azure.net/secrets/PartnerAddressApiKey
    KV->>KV: Network check (private endpoint / firewall) → RBAC check (Key Vault Secrets User)
    KV-->>App: { value, id (with version), attributes }
    KV-->>LA[(Log Analytics: AuditEvent)]
```

- Data-plane endpoint: `https://<vault-name>.vault.azure.net`.
- **Service limits/throttling:** Key Vault throttles at a few thousand operations per 10 seconds per vault (depends on operation type). Apps must **cache** secrets, not fetch them on every request.

### 🔑 Key Takeaways

- Secrets (readable values), keys (non-exportable crypto), certificates (lifecycle-managed). Versioned, audited, throttled - cache in the app.

---

## 2. Key Vault Security: RBAC, Networking, Soft Delete and Purge Protection

### 🧭 In a Nutshell

| Control | Recommendation |
|---|---|
| **Permission model** | **Azure RBAC** (recommended) instead of legacy **access policies** |
| **Data roles** | Key Vault Secrets User (read secrets), Secrets Officer (manage secrets), Crypto User, Crypto Service Encryption User, Certificates Officer, Key Vault Reader (metadata only), Key Vault Administrator |
| **Network** | Private endpoint + `publicNetworkAccess: Disabled` (prod); firewall + trusted Azure services when needed |
| **Soft delete** | Always on: deleted vaults/objects recoverable for 7-90 days (default 90) |
| **Purge protection** | Enable in prod: nobody (not even admins) can permanently delete during the retention period. Cannot be turned off once on |
| **Logging** | Diagnostic settings → `AuditEvent` logs to Log Analytics; alert on unusual access/denials |
| **Vault granularity** | **One vault per application per environment (and region)** - limits blast radius and throttling contention |

### 🎯 Why Do We Need It?

A single shared vault with "Get/List all secrets" for every app means one compromised app reads everyone's secrets. Purge protection prevents ransomware-style destruction of keys (if a customer-managed encryption key is purged, the data encrypted with it is **gone**).

### ⚙️ How It Actually Works

- **RBAC mode** uses standard Azure role assignments, at vault or **individual secret** scope, with PIM support. **Access policy mode** is vault-wide per principal and can be granted by anyone with Contributor on the vault (a privilege-escalation risk) - another reason to use RBAC.
- Assigning roles requires Owner/User Access Administrator/RBAC Administrator, **not** Contributor, which separates "manage the vault" from "read the secrets".

### 🏭 Real Production Example

`kv-cps-prod-weu`: RBAC mode, private endpoint, public access disabled, purge protection on, 90-day retention, diagnostic logs to `log-cps-prod-weu`, CanNotDelete resource lock.

| Principal | Role | Scope |
|---|---|---|
| `id-cps-api-prod` | Key Vault Secrets User | vault |
| `id-cps-processor-prod` | Key Vault Secrets User | secret `PartnerAddressApiKey` only |
| Storage account system identity | Key Vault Crypto Service Encryption User | key `cps-docs-cmk` |
| Pipeline identity | Key Vault Secrets Officer | vault (sets secrets during provisioning, from inside the VNet) |
| `grp-cps-oncall` | Key Vault Secrets Officer (PIM-eligible) | vault |

**Failure:** a teardown script deleted and recreated the vault with the same name → `VaultAlreadyExists / ConflictError` because the soft-deleted vault still reserved the name. Fix: **recover** the soft-deleted vault (`az keyvault recover`) instead of recreating; IaC should never delete prod vaults.

```kusto
// Who was denied access to Key Vault in the last 24h?
AZKVAuditLogs   // resource-specific table; or AzureDiagnostics | where ResourceProvider == "MICROSOFT.KEYVAULT"
| where TimeGenerated > ago(24h) and ResultSignature == "Forbidden"
| project TimeGenerated, OperationName, CallerIpAddress, Identity, RequestUri
```

### 🔑 Key Takeaways

- RBAC mode, one vault per app/env, private endpoint, purge protection, audit logs.

---

## 3. Using Key Vault from .NET

### 🧭 In a Nutshell

Three ways to consume secrets:

| Method | How | Best for |
|---|---|---|
| **App Service / Functions Key Vault references** | App setting `@Microsoft.KeyVault(...)` - platform resolves it | Few secrets, no code changes |
| **Configuration provider** (`Azure.Extensions.AspNetCore.Configuration.Secrets`) | Loads secrets into `IConfiguration` at startup (+ optional periodic reload) | Many secrets, options pattern |
| **`SecretClient`** (`Azure.Security.KeyVault.Secrets`) | Explicit calls at runtime | Dynamic secrets, admin tools |

Plus `CertificateClient` (certificates) and `CryptographyClient` (encrypt/sign with keys).

### 💻 Practical Implementation

**Simple - configuration provider:**

```csharp
// dotnet add package Azure.Extensions.AspNetCore.Configuration.Secrets
// dotnet add package Azure.Identity
using Azure.Identity;

var builder = WebApplication.CreateBuilder(args);

builder.Configuration.AddAzureKeyVault(
    new Uri(builder.Configuration["KeyVault:Uri"]!),         // https://kv-cps-prod-weu.vault.azure.net/
    new DefaultAzureCredential(),
    new Azure.Extensions.AspNetCore.Configuration.Secrets.AzureKeyVaultConfigurationOptions
    {
        ReloadInterval = TimeSpan.FromMinutes(30)            // pick up rotated secrets periodically
    });

// Secret named "Partner--ApiKey" becomes configuration key "Partner:ApiKey"
builder.Services.AddOptions<PartnerOptions>().BindConfiguration("Partner").ValidateOnStart();
```

`--` in secret names maps to `:` because Key Vault names allow only letters, digits and dashes.

**Production - prefix per app so a shared/legacy vault doesn't load everything:**

```csharp
public sealed class PrefixKeyVaultSecretManager(string prefix) : KeyVaultSecretManager
{
    private readonly string _prefix = $"{prefix}--";
    public override bool Load(SecretProperties secret) => secret.Name.StartsWith(_prefix);
    public override string GetKey(KeyVaultSecret secret)
        => secret.Name[_prefix.Length..].Replace("--", ConfigurationPath.KeyDelimiter);
}

builder.Configuration.AddAzureKeyVault(vaultUri, credential,
    new AzureKeyVaultConfigurationOptions { Manager = new PrefixKeyVaultSecretManager("CpsApi") });
// Secret "CpsApi--Partner--ApiKey" → "Partner:ApiKey"
```

**Signing with a key that never leaves the vault:**

```csharp
// dotnet add package Azure.Security.KeyVault.Keys
using Azure.Security.KeyVault.Keys.Cryptography;

var crypto = new CryptographyClient(new Uri("https://kv-cps-prod-weu.vault.azure.net/keys/cps-decision-signing"), credential);
byte[] digest = SHA256.HashData(Encoding.UTF8.GetBytes(decisionJson));
SignResult signed = await crypto.SignAsync(SignatureAlgorithm.RS256, digest);
Console.WriteLine(Convert.ToBase64String(signed.Signature)[..16] + "...");
// Output: kX3l9Qe2ZpL1aB8c...   (signature of the case decision document)
```

### 🏭 Real Production Example

CPS signs every final case decision PDF with an HSM key (Premium vault) so citizens and courts can verify authenticity. The private key can't be extracted - even by admins - and every sign operation is audited.

**Failure:** during a traffic spike, the API returned 500s with `429 Too Many Requests` from Key Vault. Someone had injected `SecretClient` and called `GetSecretAsync` **per HTTP request**. Fix: load via the configuration provider at startup (cached in memory) with periodic reload.

### 🔑 Key Takeaways

- Prefer Key Vault references or the configuration provider (cached). Use `SecretClient`/`CryptographyClient` for dynamic and crypto scenarios. Never fetch secrets per request.

---

## 4. Secret Rotation and Certificate Lifecycle

### 🧭 In a Nutshell

- **Rotation** = regularly replacing secrets so leaked values expire.
- Key Vault emits **Event Grid events** (`SecretNearExpiry`, `SecretExpired`, `CertificateNearExpiry`, `SecretNewVersionCreated`) - automate rotation with a Function.
- **Key rotation policy:** automatic rotation of keys on a schedule.
- **Certificates:** Key Vault can **auto-renew** certificates from integrated CAs (DigiCert, GlobalSign) or self-signed; services like App Service, Front Door and Application Gateway pick up new versions automatically when referencing the versionless certificate.

### ⚙️ How It Actually Works

**Two-key (dual secret) rotation pattern** for third-party API keys - zero downtime:

```mermaid
flowchart LR
    A[Day 0: app uses Key1] --> B[Generate Key2 at partner]
    B --> C[Store Key2 as new secret version]
    C --> D[Apps reload config → now use Key2]
    D --> E[Revoke Key1 at partner]
```

### 🏭 Real Production Example

- Partner API key: expiration date set to 90 days; `SecretNearExpiry` (30 days before) → Event Grid → rotation Function generates a new key via the partner's API, stores it as a new version; apps pick it up within the 30-minute reload interval; old key revoked after 24 hours.
- TLS certificate for `cases.contoso.com`: Front Door managed certificate (no work). Partner **mTLS client certificate**: Key Vault certificate with auto-renew at 80% lifetime, and an alert on `CertificateNearExpiry` as a safety net.

**Failure prevented:** a monitoring rule on `SecretNearExpiry` caught an unmanaged secret 30 days before expiry - the same kind that caused the 02:00 outage described in [note 02](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md).

### 🔑 Key Takeaways

- Set expiry dates, subscribe to near-expiry events, automate dual-key rotation, reference versionless certificates.

---

## 5. Azure App Configuration: Centralized Settings

### 🧭 In a Nutshell

**Azure App Configuration** is a managed store of **key-values** and **feature flags**.

| Concept | Meaning |
|---|---|
| **Key** | Hierarchical name, e.g. `Cps:Cases:MaxDocumentsPerCase` |
| **Label** | Variant of a key, typically the environment (`dev`, `test`, `prod`) or region |
| **Key Vault reference** | A key whose value points to a Key Vault secret (app resolves it with its own identity) |
| **Snapshot** | Immutable, named point-in-time set of key-values (for safe releases/rollback) |
| **Sentinel key** | A key you change to signal "configuration updated, refresh now" |
| **Replicas** | Read replicas in other regions for resilience |

### 🎯 Why Do We Need It?

- **One place** for settings shared by many services (API, Functions, Container Apps) instead of duplicating app settings.
- **Change settings without redeploy or restart** (dynamic refresh).
- **Environment differences** with labels, history and point-in-time restore.

### 🌍 Real-Life Analogy

App Configuration is a **company noticeboard**: everyone reads the same board; notices can be marked for a department (labels); when a notice changes, staff check the board at their next coffee break (refresh interval). Confidential notices just say "ask the safe room" (Key Vault references).

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant App as .NET app
    participant AC as App Configuration
    participant KV as Key Vault
    App->>AC: Startup: load keys (label null + label 'prod')
    AC-->>App: key-values (+ Key Vault reference URIs)
    App->>KV: resolve references with app's identity
    loop every refresh interval (on request activity)
        App->>AC: Check sentinel key (ETag)
        AC-->>App: changed? → reload all
    end
```

- Refresh is **pull-based** and triggered by request activity (`UseAzureAppConfiguration` middleware) or manually (`IConfigurationRefresher`). Push-based refresh is possible via Event Grid.
- Requests count against quotas per tier (Free, Developer, Standard, Premium) - use reasonable refresh intervals and a sentinel key instead of watching every key.

### 💻 Practical Implementation

```csharp
// dotnet add package Microsoft.Azure.AppConfiguration.AspNetCore
using Azure.Identity;
using Microsoft.Extensions.Configuration.AzureAppConfiguration;

var credential = new DefaultAzureCredential();

builder.Configuration.AddAzureAppConfiguration(options =>
{
    options.Connect(new Uri(builder.Configuration["AppConfig:Endpoint"]!), credential) // https://appcs-cps-prod-weu.azconfig.io
        .Select("Cps:*", LabelFilter.Null)                                   // shared defaults
        .Select("Cps:*", builder.Environment.EnvironmentName.ToLowerInvariant()) // environment overrides win
        .ConfigureKeyVault(kv => kv.SetCredential(credential))               // resolve Key Vault references
        .ConfigureRefresh(refresh => refresh
            .Register("Cps:Sentinel", refreshAll: true)
            .SetRefreshInterval(TimeSpan.FromMinutes(5)))
        .UseFeatureFlags(ff => ff.SetRefreshInterval(TimeSpan.FromMinutes(1)));
});

builder.Services.AddAzureAppConfiguration();
builder.Services.Configure<CaseOptions>(builder.Configuration.GetSection("Cps:Cases"));

var app = builder.Build();
app.UseAzureAppConfiguration();   // triggers refresh checks on incoming requests

app.MapGet("/limits", (IOptionsSnapshot<CaseOptions> opts) => opts.Value);
// Output: {"maxDocumentsPerCase":20,"maxUploadMb":25}
// After changing Cps:Cases:MaxDocumentsPerCase to 30 and updating Cps:Sentinel → within ~5 minutes:
// Output: {"maxDocumentsPerCase":30,"maxUploadMb":25}

public sealed class CaseOptions { public int MaxDocumentsPerCase { get; set; } public int MaxUploadMb { get; set; } }
```

Use `IOptionsSnapshot<T>` (per request) or `IOptionsMonitor<T>` (singletons) to see refreshed values; `IOptions<T>` never changes after startup.

### 🏭 Real Production Example

- `appcs-cps-prod-weu` (Standard tier, private endpoint, replica in North Europe, `disableLocalAuth: true` so only Entra auth works).
- Settings are stored in git as JSON and imported by the pipeline (`az appconfig kv import`) - configuration changes go through PR review too.
- **Failure:** a bad value (`MaxUploadMb = 0`) was pushed and all uploads failed. Rollback took one minute using **point-in-time restore** of the key; now releases create a **snapshot** first and options have validation (`[Range(1, 100)]` + `ValidateDataAnnotations`) so invalid values are rejected on reload.
- **Resilience:** if App Configuration is unreachable at startup, the provider can be configured with `optional: true` and startup retry settings; at refresh time, failures keep the last known values.

### 🔑 Key Takeaways

- App Configuration = central non-secret settings + feature flags with labels, Key Vault references, dynamic refresh via a sentinel key.

---

## 6. Feature Flags with Microsoft.FeatureManagement

### 🧭 In a Nutshell

A **feature flag** turns functionality on/off at runtime without deploying. **Microsoft.FeatureManagement** reads flags from configuration (App Configuration in production) and supports **filters**:

| Filter | Use |
|---|---|
| (none) | Simple on/off |
| `Microsoft.Percentage` | Enable for X% of requests |
| `Microsoft.TimeWindow` | Enable between dates |
| `Microsoft.Targeting` | Enable for specific users/groups and a percentage of the rest (sticky per user) |
| Custom | Your own logic (e.g. by tenant/region) |

**Variants** allow multiple values (A/B testing, e.g. `RiskModel = v1 | v2`).

### 🎯 Why Do We Need It?

- **Decouple deployment from release:** ship dark code, enable it later.
- **Gradual rollout and instant kill switch** without rollback deployments.
- **Trunk-based development:** unfinished features merged but disabled.

### 💻 Practical Implementation

```csharp
// dotnet add package Microsoft.FeatureManagement.AspNetCore
builder.Services.AddFeatureManagement()
    .WithTargeting<HttpContextTargetingContextAccessor>();   // maps the current user/groups for targeting

app.MapPost("/cases/{id}/risk", async (string id, IFeatureManager features, IRiskService risk) =>
{
    if (await features.IsEnabledAsync("NewRiskEngine"))
        return Results.Ok(await risk.ScoreV2Async(id));
    return Results.Ok(await risk.ScoreV1Async(id));
}).RequireAuthorization();

// MVC alternative: [FeatureGate("NewRiskEngine")] on a controller/action returns 404 when off

public sealed class HttpContextTargetingContextAccessor(IHttpContextAccessor http) : ITargetingContextAccessor
{
    public ValueTask<TargetingContext> GetContextAsync()
    {
        var user = http.HttpContext!.User;
        return ValueTask.FromResult(new TargetingContext
        {
            UserId = user.FindFirst("oid")?.Value ?? "anonymous",
            Groups = user.FindAll("roles").Select(c => c.Value).ToList()
        });
    }
}
```

Feature flag JSON (as stored in App Configuration under `.appconfig.featureflag/NewRiskEngine`):

```json
{
  "id": "NewRiskEngine",
  "enabled": true,
  "conditions": {
    "client_filters": [
      {
        "name": "Microsoft.Targeting",
        "parameters": {
          "Audience": {
            "Users": [ "3f2c...-pilot-user-oid" ],
            "Groups": [ { "Name": "Case.Approver", "RolloutPercentage": 100 } ],
            "DefaultRolloutPercentage": 10
          }
        }
      }
    ]
  }
}
```

### 🏭 Real Production Example

`NewRiskEngine` rollout: pilot users → all supervisors (100% of `Case.Approver`) → 10% of others → 50% → 100% over two weeks, while App Insights compares error rates and latency (custom dimension `riskEngine=v2`). When v2 threw timeouts on day 3, on-call **disabled the flag** in the Portal - mitigation in about a minute, no deployment.

**Hygiene:** every flag has an owner and removal date; stale flags are removed from code (they become technical debt and hidden branches).

### 🔑 Key Takeaways

- Feature flags separate deploy from release, enable gradual rollouts and kill switches. Remove flags once fully rolled out.

---

## Where It's Used in Real Projects

**CPS configuration architecture**

```mermaid
flowchart LR
    GIT[git: config/*.json + flags] -->|pipeline import| AC[App Configuration<br/>labels: dev/test/prod]
    PIPE[Pipeline / rotation Function] --> KV[Key Vault<br/>secrets, keys, certs]
    AC -. Key Vault references .-> KV
    API[Case API] --> AC
    FN[Functions] --> AC
    ACA[Container Apps] --> AC
    API & FN & ACA -->|managed identity| KV
    KV -->|NearExpiry events| EG[Event Grid] --> ROT[Rotation Function]
```

**What goes where**

| Item | Store |
|---|---|
| Service Bus namespace, Storage endpoint (no secret) | App Configuration (or app settings) |
| Connection to Azure SQL/Storage/Service Bus | **No secret** - managed identity + endpoint |
| Third-party API key | Key Vault (referenced from App Configuration) |
| TLS / mTLS certificates | Key Vault certificates |
| Document encryption key (CMK) | Key Vault keys (Premium/Managed HSM) |
| Feature flags | App Configuration |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | App settings (low sensitivity) |

---

## Which One Should I Use?

| Question | Answer |
|---|---|
| Secret value (password, API key)? | Key Vault |
| Cryptographic operations without exposing the key? | Key Vault keys / Managed HSM |
| Settings shared by many apps, changed at runtime? | App Configuration |
| Simple per-app setting for one App Service? | App settings (environment variables) |
| Feature flags / gradual rollout? | App Configuration + Microsoft.FeatureManagement |
| Secrets in Kubernetes? | Key Vault + Secrets Store CSI driver / workload identity |

---

## Common Mistakes

**Key Vault**
- One shared vault for all apps/environments with broad access.
- Access policy mode with Contributors able to grant themselves access.
- Fetching secrets per request → throttling (429).
- No purge protection on vaults holding encryption keys.
- Logging secret values (`logger.LogInformation("Key {Key}", apiKey)`).

**App Configuration**
- Storing secrets directly as plain key-values instead of Key Vault references.
- Watching dozens of keys with very short refresh intervals (quota/cost).
- Using `IOptions<T>` and wondering why refresh doesn't work.

**Feature flags**
- Never removing old flags; flags without owners.
- Using flags for security decisions without server-side enforcement.

---

## Try It Yourself

**Exercise 1 (easy):** Classify each item into Key Vault secret, Key Vault key, Key Vault certificate, App Configuration key-value, feature flag, or "no secret needed": (a) partner API key, (b) `MaxUploadMb`, (c) Azure SQL connection with managed identity, (d) TLS certificate for an internal API, (e) enable new PDF viewer for 5% of users, (f) RSA key to sign decisions.

**Exercise 2 (medium):** Configure a .NET app to load `Cps:*` from App Configuration with environment labels, resolve Key Vault references, and refresh everything when `Cps:Sentinel` changes. Which options interface should you inject?

**Exercise 3 (medium):** Design a zero-downtime rotation for a partner API key that the API and Functions both use.

### Answers

**1.** (a) Key Vault secret; (b) App Configuration key-value; (c) no secret needed (endpoint in config, MI auth); (d) Key Vault certificate; (e) feature flag (Percentage or Targeting filter); (f) Key Vault key (HSM-backed).

**2.** See section 5 code: `AddAzureAppConfiguration` with `.Select("Cps:*", LabelFilter.Null)` and `.Select("Cps:*", env)`, `.ConfigureKeyVault(kv => kv.SetCredential(credential))`, `.ConfigureRefresh(r => r.Register("Cps:Sentinel", refreshAll: true).SetRefreshInterval(...))`, `services.AddAzureAppConfiguration()` and `app.UseAzureAppConfiguration()`. Inject `IOptionsSnapshot<T>` (scoped) or `IOptionsMonitor<T>` (singletons).

**3.** Partner supports two active keys. (1) Generate Key2 at the partner. (2) Store as a new version of the Key Vault secret. (3) Apps reload (config provider `ReloadInterval` / App Configuration refresh with sentinel bump / restart via slot swap) and start using Key2. (4) Verify through logs/metrics that no calls use Key1 (partner dashboard). (5) Revoke Key1. Automate with `SecretNearExpiry` → Event Grid → Function.

---

## Interview Questions

### Q1. ⭐ What are the three object types in Key Vault?

> **Answer:** Secrets (arbitrary values like passwords and API keys, readable by authorized callers), keys (cryptographic keys used for encrypt/decrypt/sign/wrap inside the vault - the private key isn't exported), and certificates (X.509 with lifecycle management and auto-renewal, backed by a key and a secret).

---

### Q2. ⭐ How should a .NET app on Azure access Key Vault securely?

> **Answer:** Using a managed identity with the Key Vault Secrets User role (RBAC mode), through a private endpoint, via Key Vault references or the configuration provider with caching and reload, never storing vault credentials, and never fetching secrets on every request.

---

### Q3. ⭐ What are soft delete and purge protection?

> **Answer:** Soft delete keeps deleted vaults and objects recoverable for a retention period (7-90 days). Purge protection prevents permanent deletion during that period, even by administrators, protecting against accidental or malicious destruction - critical for customer-managed encryption keys. Purge protection can't be disabled once enabled.

---

### Q4. When would you use App Configuration instead of Key Vault?

> **Answer:** For non-secret settings and feature flags shared across apps and environments, with labels, history, snapshots and dynamic refresh. Key Vault is for secrets, keys and certificates. App Configuration can reference Key Vault secrets so apps have one configuration source.

---

### Q5. How does dynamic configuration refresh work in App Configuration?

> **Answer:** The provider caches values and, after the refresh interval, checks a registered sentinel key (or watched keys) when triggered by middleware or IConfigurationRefresher. If the sentinel changed, it reloads all configuration. Apps read new values through IOptionsSnapshot/IOptionsMonitor. Event Grid can push change notifications.

---

### Q6. ⭐ What are feature flags and why use them?

> **Answer:** Runtime switches that enable or disable features without deployment, often with targeting (users/groups/percentages) or time windows. They decouple deploy from release, allow gradual rollouts, A/B testing and instant kill switches. They must be cleaned up after rollout.

---

### Q7. Key Vault RBAC vs access policies?

> **Answer:** RBAC uses standard Azure role assignments with fine scopes (vault or individual object), PIM and consistent auditing, and separates vault management from data access. Access policies are vault-wide per principal and can be modified by anyone with Contributor, enabling privilege escalation. RBAC is recommended.

---

Prev: [API Management](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md) · Up: [Azure](README.md) · Next: [Governance, Azure Policy, Defender for Cloud and Cost](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)

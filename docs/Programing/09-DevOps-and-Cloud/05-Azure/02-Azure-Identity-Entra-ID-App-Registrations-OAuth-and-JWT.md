# Azure Identity: Entra ID, App Registrations, OAuth and JWT

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Authentication vs Authorization](#1-authentication-vs-authorization)
- [2. Microsoft Entra ID: Tenants, Users, Groups](#2-microsoft-entra-id-tenants-users-groups)
- [3. App Registrations and Enterprise Applications](#3-app-registrations-and-enterprise-applications)
- [4. OAuth 2.0 and OpenID Connect Flows](#4-oauth-20-and-openid-connect-flows)
- [5. JWT Access Tokens: Claims and Validation](#5-jwt-access-tokens-claims-and-validation)
- [6. Scopes vs App Roles](#6-scopes-vs-app-roles)
- [7. Conditional Access, MFA and External Identities](#7-conditional-access-mfa-and-external-identities)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every request in a cloud system must answer two questions: **who are you?** and **what are you allowed to do?** In Azure, the service that answers them is **Microsoft Entra ID** (called **Azure Active Directory / Azure AD** until 2023 - you will still see the old name in many articles, packages and error messages).

This note explains how users and applications prove their identity using the **OAuth 2.0** and **OpenID Connect (OIDC)** standards, how an **app registration** represents your .NET API or client in Entra ID, what is inside a **JWT access token**, and how ASP.NET Core validates tokens with **Microsoft.Identity.Web**. The next note ([03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)) covers how Azure resources themselves are protected (RBAC) and how apps authenticate to Azure services without secrets (**managed identities**).

> **Remember:** Entra ID issues **tokens**. Your API never sees a password; it **validates a signed JWT** (issuer, audience, signature, expiry) and then authorizes based on **scopes** (delegated) or **roles** (app/user roles).

**Before you read this:** [01 - Azure Fundamentals](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md); HTTP basics; ASP.NET Core authentication concepts ([08-Security](../../08-Security/README.md)).

---

## 1. Authentication vs Authorization

### 🧭 In a Nutshell

- **Authentication (AuthN)** = proving **who** you are (user signs in with password + MFA; an app proves itself with a certificate or managed identity).
- **Authorization (AuthZ)** = deciding **what** you can do (can this user approve cases? can this app write to the queue?).

### 🎯 Why Do We Need It?

Mixing them causes classic bugs: an API checks that a token is valid (authenticated) but forgets to check the caller has the `Cases.Approve` permission (authorization), so any signed-in user can approve any case.

### 🌍 Real-Life Analogy

At an airport, showing your **passport** is authentication (proves who you are). Your **boarding pass** for gate B12, seat 14C is authorization (what you may do). A valid passport doesn't let you board any plane.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    A[Caller] -->|1. Sign in / prove identity| E[Entra ID]
    E -->|2. Signed token with claims| A
    A -->|3. HTTP + Authorization: Bearer token| API[.NET API]
    API -->|4. AuthN: validate token| API
    API -->|5. AuthZ: check scope/role/policy| API
    API -->|6. 200 OK / 401 / 403| A
```

| HTTP status | Meaning |
|---|---|
| **401 Unauthorized** | Authentication failed: no token, expired token, wrong audience, bad signature |
| **403 Forbidden** | Authenticated, but not allowed (missing role/scope) |

### 🔑 Key Takeaways

- AuthN = identity, AuthZ = permissions. 401 vs 403.
- Entra ID handles AuthN and puts AuthZ information (scopes, roles, groups) into the token; your API enforces it.

---

## 2. Microsoft Entra ID: Tenants, Users, Groups

### 🧭 In a Nutshell

**Microsoft Entra ID** is Microsoft's cloud **identity provider (IdP)**: a directory of users, groups and applications plus a token service. A **tenant** is your organization's dedicated instance of Entra ID, identified by a **tenant ID** (a GUID) and a domain like `contoso.onmicrosoft.com`.

| Object | What it is | Example |
|---|---|---|
| User | A person's identity | `alex@contoso.com` |
| Group | A set of users (or other identities) | `grp-cps-caseworkers` |
| App registration | Definition of an application | `cps-api` |
| Service principal | The app's identity instance in a tenant | Used to sign in the app |
| Managed identity | Special service principal managed by Azure | Identity of `app-cps-api-prod` |

### 🎯 Why Do We Need It?

- **Single sign-on (SSO):** one corporate account for Azure Portal, Microsoft 365 and your own apps.
- **Centralized security:** MFA, Conditional Access, disabling a leaver's account in one place blocks everything.
- **Standard protocols:** OAuth 2.0/OIDC so any platform can integrate.

### 🌍 Real-Life Analogy

Entra ID is the **HR department + security office** of a company: HR keeps the staff register (directory), security prints badges (tokens) after checking ID, and every door (application) trusts badges printed by that office.

### ⚙️ How It Actually Works

- Entra ID is **not** classic on-premises Active Directory: no LDAP, Kerberos domain join or Group Policy by default. It speaks HTTP-based protocols (OAuth 2.0, OIDC, SAML). Companies often synchronize on-prem AD users into Entra ID with **Microsoft Entra Connect** (hybrid identity).
- Token endpoints (v2.0):
  - Authorize: `https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/authorize`
  - Token: `https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token`
  - Metadata (public signing keys, issuer): `https://login.microsoftonline.com/{tenantId}/v2.0/.well-known/openid-configuration`
- **Entra ID roles** (Global Administrator, Application Administrator) control the **directory**. They are different from **Azure RBAC roles** (Owner, Contributor) that control **Azure resources** ([note 03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)).

### 🏭 Real Production Example

CPS staff sign in with corporate accounts from the `contoso` tenant. Groups drive permissions:

| Entra group | Mapped to |
|---|---|
| `grp-cps-caseworkers` | App role `Case.Worker` on the CPS API |
| `grp-cps-supervisors` | App role `Case.Approver` |
| `grp-cps-devs` | Azure RBAC Reader on prod, Contributor on non-prod |
| `grp-cps-oncall` | Eligible (via PIM) for Contributor on prod |

When an employee leaves, HR disables their account; within minutes they can't get new tokens for the CPS (existing access tokens remain valid until expiry, typically 60-90 minutes - which is why access tokens are short-lived).

### 🔑 Key Takeaways

- Tenant = your directory. Entra roles manage the directory; Azure RBAC manages resources.
- Use **groups** to grant access, not individual users.

---

## 3. App Registrations and Enterprise Applications

### 🧭 In a Nutshell

To use Entra ID, an application must be **registered**. Registration creates two objects:

- **Application object (App registration):** the global *definition* of the app - its name, **client ID** (also called application ID), redirect URIs, exposed API scopes, app roles, credentials (secrets/certificates/federated credentials). Lives in the "home" tenant.
- **Service principal (Enterprise application):** the app's *instance* inside a specific tenant - used for sign-in, consent, role assignments and policies. Multi-tenant apps get one service principal in each tenant that uses them.

### 🎯 Why Do We Need It?

Entra ID only issues tokens for apps it knows. The registration tells Entra ID: "this is the CPS API, its identifier is `api://cps-api`, it exposes the scope `Cases.Read`, and only these redirect URIs are valid".

### 🌍 Real-Life Analogy

The **app registration** is a *company's registration certificate* at the chamber of commerce (one official definition). The **service principal** is the company's *local branch office* in each country where it operates - with local permissions and local rules.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    subgraph Home tenant
      APP["App registration: cps-api<br/>clientId: 7f1c...<br/>Expose API: api://cps-api<br/>Scopes, App roles"]
      SP1["Service principal (Enterprise app)<br/>assignments, consent"]
    end
    APP --> SP1
    APP -.multi-tenant.-> SP2["Service principal in partner tenant"]
```

Important settings in an app registration:

| Setting | Purpose |
|---|---|
| **Application (client) ID** | Identifies the app in token requests |
| **Directory (tenant) ID** | Which tenant the app belongs to |
| **Supported account types** | Single tenant, multi-tenant, personal accounts |
| **Redirect URIs** | Where Entra sends the user back after sign-in (must match exactly) |
| **Expose an API** | Application ID URI (`api://cps-api`) and delegated **scopes** |
| **App roles** | Roles that can be assigned to users, groups or apps |
| **Certificates & secrets** | Client secret, certificate, or **federated credential** (secretless) |
| **API permissions** | Which other APIs this app calls (e.g. Microsoft Graph `User.Read`, `cps-api/Cases.Read`) |
| **Token configuration** | Optional claims like `groups` |

**Credentials, from worst to best:**

1. **Client secret** - a password string. Expires (max 2 years), easily leaked. Avoid in production.
2. **Certificate** - private key stored in Key Vault. Better.
3. **Federated identity credential / managed identity** - **no secret at all**; Azure or an external IdP (GitHub, Azure DevOps, Kubernetes) proves the identity. Best.

### 🏭 Real Production Example

The CPS has three registrations:

| Registration | Type | Purpose |
|---|---|---|
| `cps-spa` | Single-page app (Angular) | Signs users in (auth code + PKCE), requests `api://cps-api/Cases.Read` |
| `cps-api` | Web API | Exposes scopes `Cases.Read`, `Cases.Write`; app roles `Case.Worker`, `Case.Approver`, `Cases.Ingest` (application role for partners) |
| `cps-partner-ingest` | Daemon (partner system) | Client credentials with a **certificate**; granted the `Cases.Ingest` app role |

**Failure example:** the partner integration stopped at 02:00 with `AADSTS7000222: The provided client secret keys are expired`. Root cause: a 12-month client secret. Fix: switched to a certificate stored in Key Vault with auto-renewal, plus an alert on credential expiry.

### 💻 Practical Implementation

```bash
# Create an API registration and expose it
az ad app create --display-name cps-api --sign-in-audience AzureADMyOrg
API_APPID=$(az ad app list --display-name cps-api --query "[0].appId" -o tsv)
az ad app update --id $API_APPID --identifier-uris "api://cps-api"
az ad sp create --id $API_APPID    # create the service principal (enterprise app)
```

Scopes and app roles are usually defined in the app manifest (or via IaC with the Microsoft Graph Bicep extension / Terraform `azuread` provider):

```json
"appRoles": [
  {
    "allowedMemberTypes": [ "User" ],
    "displayName": "Case Approver",
    "id": "5b7c0e0a-5a6e-4f0e-9f7b-1d2c3e4f5a6b",
    "isEnabled": true,
    "description": "Can approve or reject cases",
    "value": "Case.Approver"
  },
  {
    "allowedMemberTypes": [ "Application" ],
    "displayName": "Cases Ingest",
    "id": "a1b2c3d4-0000-4000-8000-000000000001",
    "isEnabled": true,
    "description": "Partner systems can submit cases",
    "value": "Cases.Ingest"
  }
]
```

### ⚠️ Common Mistakes

- Confusing **client ID** (public identifier) with **client secret** (a password).
- Long-lived client secrets in `appsettings.json` committed to git.
- Wildcard or `http://localhost` redirect URIs left in production registrations.
- Deleting the enterprise application thinking it's a duplicate - it breaks sign-in.

### 🔑 Key Takeaways

- App registration = definition (client ID, scopes, roles). Service principal = instance in a tenant.
- Prefer **managed identity / federated credentials** over certificates over secrets.

---

## 4. OAuth 2.0 and OpenID Connect Flows

### 🧭 In a Nutshell

- **OAuth 2.0** is an **authorization** framework: it lets a client obtain an **access token** to call an API on behalf of a user or as itself.
- **OpenID Connect (OIDC)** is a thin layer on top of OAuth 2.0 for **authentication**: it adds the **ID token** that tells the client who signed in.

Main flows (called **grants**):

| Flow | Who uses it | Token represents |
|---|---|---|
| **Authorization code + PKCE** | Web apps, SPAs, mobile/desktop apps with a signed-in user | The **user** (delegated) |
| **Client credentials** | Daemons, background services, service-to-service | The **application** itself |
| **On-behalf-of (OBO)** | An API that calls another API as the same user | The **user**, via the middle API |
| **Device code** | Devices without a browser (CLI tools, TVs) | The user |
| ~~Implicit~~, ~~password (ROPC)~~ | Legacy - **don't use** | - |

**PKCE** (Proof Key for Code Exchange, pronounced "pixy") protects the authorization code from interception: the client sends a hash of a random secret at the start and the secret itself when redeeming the code.

### 🎯 Why Do We Need It?

Without OAuth, every app would collect users' passwords and send them to every API. With OAuth, the user signs in **only at Entra ID**, and apps receive limited, short-lived tokens for specific APIs.

### 🌍 Real-Life Analogy

A **hotel key card**: you show your ID at reception once (sign-in at Entra ID). Reception gives you a key card (access token) that opens only your room and the gym (scopes), and stops working at checkout (expiry). The room door (API) never sees your passport - it just checks the card is valid.

### ⚙️ How It Actually Works

**Authorization code + PKCE (user signs in to the CPS Angular app):**

```mermaid
sequenceDiagram
    participant U as User browser (cps-spa)
    participant E as Entra ID
    participant API as CPS API
    U->>E: /authorize?client_id=cps-spa&scope=api://cps-api/Cases.Read&code_challenge=...
    E->>U: Sign-in page (password + MFA)
    U->>E: Credentials
    E-->>U: Redirect to SPA with ?code=abc
    U->>E: POST /token (code + code_verifier)
    E-->>U: access_token (aud=cps-api), id_token, refresh_token
    U->>API: GET /cases  Authorization: Bearer access_token
    API-->>U: 200 OK
```

**Client credentials (Case Processor Function calls the CPS API as itself):**

```mermaid
sequenceDiagram
    participant D as Daemon / Function
    participant E as Entra ID
    participant API as CPS API
    D->>E: POST /token grant_type=client_credentials scope=api://cps-api/.default (+ cert or MI)
    E-->>D: access_token with roles=["Cases.Ingest"]
    D->>API: POST /cases  Bearer token
```

Notes:
- For client credentials the scope is always `{resource}/.default` - meaning "all application permissions already granted to me".
- **Refresh tokens** let the client get new access tokens without the user signing in again. MSAL handles this for you.
- Use the **MSAL** libraries (`Microsoft.Identity.Client`, `@azure/msal-angular`) or **Microsoft.Identity.Web** - never hand-craft token requests in production.

### 🏭 Real Production Example

CPS request path with identity at every hop:

1. Case worker signs in to the Angular SPA → auth code + PKCE → token for `api://cps-api` with `scp=Cases.Read Cases.Write` and `roles=["Case.Worker"]`.
2. Request goes through Front Door to **API Management**, which pre-validates the JWT (`validate-jwt` policy, [note 09](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md)) and rejects bad tokens before they reach the backend.
3. The .NET API validates the token again (defense in depth) and checks role/scope.
4. The API calls Microsoft Graph to read the user's manager using **OBO** (so Graph sees the real user).
5. The API accesses SQL/Key Vault/Storage with its **managed identity** (not the user's token) - [note 03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md).

**Failure example:** after a release, the SPA got `AADSTS50011: The redirect URI ... does not match`. The new Front Door custom domain `https://cases.contoso.com` hadn't been added to the SPA registration. Fix: add it, keep redirect URIs in IaC.

### 💻 Practical Implementation

**Client credentials from .NET with a certificate (MSAL):**

```csharp
// dotnet add package Microsoft.Identity.Client
using Microsoft.Identity.Client;

var app = ConfidentialClientApplicationBuilder
    .Create("<partner-client-id>")
    .WithAuthority(AzureCloudInstance.AzurePublic, "<tenant-id>")
    .WithCertificate(certificate)       // X509Certificate2 loaded from Key Vault
    .Build();

AuthenticationResult result = await app
    .AcquireTokenForClient(["api://cps-api/.default"])
    .ExecuteAsync();                    // MSAL caches the token until near expiry

Console.WriteLine($"Expires: {result.ExpiresOn:u}");
// Output: Expires: 2026-12-24 11:42:10Z
```

**Even simpler with Azure.Identity** (works with managed identity, certificates, developer credentials):

```csharp
using Azure.Core;
using Azure.Identity;

TokenCredential credential = new DefaultAzureCredential();
AccessToken token = await credential.GetTokenAsync(
    new TokenRequestContext(["api://cps-api/.default"]), default);
// Use token.Token as Bearer
```

### ⚠️ Common Mistakes

- Using the **ID token** to call an API. ID tokens are for the client to know the user; APIs need **access tokens** with `aud` = the API.
- Using implicit flow or ROPC (password grant) in new apps.
- Requesting a token for every HTTP call instead of letting MSAL cache it (hits Entra throttling).
- Storing tokens in `localStorage` in SPAs without considering XSS; prefer MSAL's defaults or a backend-for-frontend (BFF) pattern for sensitive apps.

### 🔑 Key Takeaways

- User present → **auth code + PKCE**. No user → **client credentials**. API calling API as user → **OBO**.
- Use MSAL / Microsoft.Identity.Web / Azure.Identity, which handle caching and refresh.

---

## 5. JWT Access Tokens: Claims and Validation

### 🧭 In a Nutshell

Entra ID access tokens are **JWTs (JSON Web Tokens)**: three Base64URL parts `header.payload.signature`. The payload contains **claims** (facts about the caller), and the signature (RS256) proves Entra ID issued it and nobody changed it.

### 🎯 Why Do We Need It?

JWTs are **self-contained**: the API can validate a token locally using Entra ID's public keys, without calling Entra ID for every request. This makes validation fast and scalable.

### 🌍 Real-Life Analogy

A JWT is a **sealed concert wristband**: printed with your ticket type and date, and with a tamper-proof seal. Security staff can check it instantly without phoning the ticket office.

### ⚙️ How It Actually Works

Decoded payload of a CPS access token (from jwt.ms):

```json
{
  "aud": "api://cps-api",
  "iss": "https://login.microsoftonline.com/72f988bf-.../v2.0",
  "iat": 1766566930, "nbf": 1766566930, "exp": 1766571130,
  "azp": "9a1d...-cps-spa-client-id",
  "name": "Alex Smith",
  "oid": "3f2c...-user-object-id",
  "preferred_username": "alex@contoso.com",
  "roles": [ "Case.Worker" ],
  "scp": "Cases.Read Cases.Write",
  "tid": "72f988bf-...",
  "ver": "2.0"
}
```

| Claim | Meaning | Validate? |
|---|---|---|
| `iss` | Issuer (which tenant/authority issued it) | ✅ must match your tenant |
| `aud` | Audience - which API this token is for | ✅ must be **your** API |
| `exp` / `nbf` | Expiry / not-before | ✅ (with small clock skew) |
| signature | Signed with a key from the tenant's JWKS endpoint | ✅ |
| `scp` | Delegated scopes (user present) | ✅ authorization |
| `roles` | App roles (users/groups or applications) | ✅ authorization |
| `oid` | Stable, unique ID of the user/app in the tenant | Use as user key (not `name`/email) |
| `tid` | Tenant ID | Check in multi-tenant APIs |
| `azp`/`appid` | Client app that requested the token | Optional allow-list |

Validation steps in the API: download signing keys from the metadata endpoint (cached, auto-refreshed during key rollover) → verify signature → verify `iss`, `aud`, lifetime → build `ClaimsPrincipal` → run authorization policies.

### 🏭 Real Production Example

- CPS API uses `oid` to record `CreatedBy` on cases, because email addresses and names change.
- **Failure:** the API returned 401 to a new client. Logs showed `IDX10214: Audience validation failed. Audiences: 'https://graph.microsoft.com'`. The client requested a Graph token instead of one for `api://cps-api`. Fix: request scope `api://cps-api/Cases.Read`.
- **Troubleshooting tools:** paste the token into **jwt.ms** (Microsoft's decoder, runs client-side), enable `IdentityModelEventSource.ShowPII = true` **only locally** to see detailed validation errors, and check the `WWW-Authenticate` response header which contains the error.

### 💻 Practical Implementation

**Simple - validate Entra tokens in ASP.NET Core with Microsoft.Identity.Web:**

```csharp
// dotnet add package Microsoft.Identity.Web
using Microsoft.Identity.Web;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication()
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/cases", () => Results.Ok(new[] { "CASE-1001" }))
   .RequireAuthorization();

app.Run();
```

```json
// appsettings.json - no secrets needed to VALIDATE tokens
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "72f988bf-....",
    "ClientId": "7f1c....-cps-api-client-id",
    "Audience": "api://cps-api"
  }
}
```

**Full - authorization policies with scopes and roles:**

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("CanReadCases", p => p.RequireScopeOrAppPermission(
        allowedScopeValues: ["Cases.Read"],
        allowedAppPermissionValues: ["Cases.Ingest"]))
    .AddPolicy("CanApprove", p => p.RequireRole("Case.Approver"));

app.MapGet("/cases/{id}", (string id, ClaimsPrincipal user) => Results.Ok(new
    {
        id,
        requestedBy = user.GetObjectId(),   // 'oid' claim (Microsoft.Identity.Web helper)
        name = user.GetDisplayName()
    }))
   .RequireAuthorization("CanReadCases");

app.MapPost("/cases/{id}/approve", (string id) => Results.NoContent())
   .RequireAuthorization("CanApprove");
// Caller without Case.Approver role → 403 Forbidden
// Caller with expired/missing token   → 401 Unauthorized
```

### ⚠️ Common Mistakes

- Not validating `aud` - accepting any token from your tenant, including Graph tokens.
- Using `name` or email as the user's key instead of `oid`.
- Decoding tokens with a manual Base64 decode and trusting them without signature validation.
- Putting large group lists in tokens: users in more than ~200 groups get a "groups overage" claim instead; use **app roles** assigned to groups.

### 🔑 Key Takeaways

- Validate **signature, issuer, audience, lifetime** - Microsoft.Identity.Web does it for you.
- Authorize with `scp` (delegated) and `roles` (app roles); identify users by `oid`.

---

## 6. Scopes vs App Roles

### 🧭 In a Nutshell

- **Scopes (delegated permissions)** describe what a **client app** may do **on behalf of the signed-in user** (`Cases.Read`). The effective permission is the intersection of what the app was granted and what the user can do. Appear in the `scp` claim.
- **App roles** describe **what a user or application is**. Assigned to users/groups (appear in `roles` in user tokens) or to applications (appear in `roles` in client credentials tokens - also called **application permissions**).

### ⚙️ How It Actually Works

| | Scope (delegated) | App role (user) | App role (application) |
|---|---|---|---|
| Who | Client app acting for a user | The user/group | A daemon/service |
| Claim | `scp` | `roles` | `roles` |
| Granted by | User or admin **consent** | Assignment in Enterprise app | Admin consent to the app |
| CPS example | SPA may call `Cases.Write` for the user | Alex is `Case.Approver` | Partner system has `Cases.Ingest` |

**Consent:** when an app asks for scopes, the user (or an admin for the whole tenant) must agree. Enterprises usually disable user consent and require **admin consent**.

### 🏭 Real Production Example

The CPS API requires **both** for approvals: the SPA must have the `Cases.Write` scope (the app is allowed to do writes on behalf of users) **and** the user must have the `Case.Approver` role (the person is allowed to approve). A compromised low-privilege user can't approve, and a third-party app the user consented to can't either.

### 🔑 Key Takeaways

- Scopes limit the **app acting for a user**; roles describe the **user's or app's** permissions.
- Daemons only get **app roles** (application permissions), never scopes.

---

## 7. Conditional Access, MFA and External Identities

### 🧭 In a Nutshell

- **MFA (multi-factor authentication):** something you know (password) + something you have (Authenticator app, FIDO2 key) or are (biometrics).
- **Conditional Access (CA):** Entra ID's policy engine - "if user X signs in to app Y from location Z on an unmanaged device, require MFA / block / require compliant device". Requires Entra ID P1/P2 licensing.
- **Privileged Identity Management (PIM):** just-in-time, time-limited elevation to privileged roles with approval and audit.
- **External identities:**
  - **B2B collaboration:** invite partner users as guests into your tenant.
  - **Microsoft Entra External ID** (customer identity, CIAM): sign-up/sign-in for public customers with email or social accounts. It is the successor to **Azure AD B2C**, which is no longer offered to new customers.

### 🏭 Real Production Example

- CPS staff: CA policy requires MFA and a compliant device for the CPS app; sign-ins from outside the EU are blocked.
- CPS citizen portal: citizens sign up through Entra External ID in a separate external tenant; the API accepts tokens from both tenants (validating issuer per tenant).
- Production access for engineers: PIM-eligible Contributor role, max 4 hours, requires a ticket number.

**Troubleshooting sign-in failures:** Entra admin center → **Sign-in logs** shows each attempt with error code (`AADSTS...`), CA policies applied and why access was blocked.

### 🔑 Key Takeaways

- MFA + Conditional Access protect sign-in; PIM protects privileged roles.
- Use **External ID** for customer sign-in, B2B guests for partners.

---

## Where It's Used in Real Projects

**API calling a downstream API on behalf of the user (OBO) with Microsoft.Identity.Web**

```csharp
builder.Services.AddAuthentication()
    .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"))
    .EnableTokenAcquisitionToCallDownstreamApi()
    .AddDownstreamApi("Graph", builder.Configuration.GetSection("Graph"))  // BaseUrl + Scopes
    .AddInMemoryTokenCaches();   // use distributed cache (Redis) when scaled out

app.MapGet("/me/manager", async (IDownstreamApi api) =>
{
    var manager = await api.GetForUserAsync<JsonElement>("Graph", o => o.RelativePath = "me/manager");
    return Results.Ok(manager);
}).RequireAuthorization();
```

For OBO the API itself needs a credential (certificate or, best, a managed identity used as a **federated identity credential** - configured with `ClientCredentials` `SourceType: SignedAssertionFromManagedIdentity` in Microsoft.Identity.Web).

**Calling the CPS API from a Function with managed identity (service-to-service)**

```csharp
builder.Services.AddHttpClient("cps-api", c => c.BaseAddress = new Uri("https://apim-cps-prod.azure-api.net/cases/"))
    .AddHttpMessageHandler(sp => new BearerTokenHandler(new DefaultAzureCredential(), "api://cps-api/.default"));

public sealed class BearerTokenHandler(TokenCredential credential, string scope) : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        var token = await credential.GetTokenAsync(new TokenRequestContext([scope]), ct); // cached by Azure.Identity
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token.Token);
        return await base.SendAsync(request, ct);
    }
}
```

The Function's managed identity must be assigned the `Cases.Ingest` app role on the `cps-api` enterprise application (via Graph / `az rest` / IaC).

---

## Which One Should I Use?

| Scenario | Use |
|---|---|
| Staff sign in to an internal web app | Entra ID, auth code + PKCE, app roles via groups |
| Public customers sign up | Microsoft Entra External ID |
| Partner company users need access | B2B guest users |
| Backend service calls your API | Client credentials with **managed identity** (Azure-hosted) or certificate / federated credential |
| API calls another API as the user | On-behalf-of |
| Pipeline deploys to Azure | Workload identity federation (no secret) |
| Token validation in ASP.NET Core | Microsoft.Identity.Web |

---

## Common Mistakes

**Tokens**
- Sending ID tokens to APIs; not validating audience.
- Logging full tokens (they are bearer credentials - anyone holding one can use it until expiry).

**Registrations**
- Client secrets in source control or never rotated.
- Granting broad Graph application permissions (`Directory.ReadWrite.All`) "just in case".

**Authorization**
- Checking only `[Authorize]` (authenticated) and forgetting role/scope checks.
- Relying on the `groups` claim with users in hundreds of groups (overage).

---

## Try It Yourself

**Exercise 1 (easy):** For each caller, choose the OAuth flow: (a) Angular SPA used by case workers, (b) nightly .NET job running in Azure Container Apps that calls the CPS API, (c) the CPS API calling Microsoft Graph to read the signed-in user's profile, (d) a CLI tool used on a server with no browser.

**Exercise 2 (medium):** A client receives **401** with header `WWW-Authenticate: Bearer error="invalid_token", error_description="The audience 'api://cps-api-dev' is invalid"`. Another caller receives **403**. Explain each and how you would fix them.

**Exercise 3 (medium):** Write a minimal API endpoint `DELETE /cases/{id}` that requires the app role `Case.Admin` for users **or** the application permission `Cases.Purge` for daemons.

### Answers

**1.** (a) Authorization code + PKCE. (b) Client credentials using the app's **managed identity** (scope `api://cps-api/.default`), with the `Cases.Ingest` app role assigned. (c) On-behalf-of. (d) Device code flow.

**2.** The 401 means authentication failed: the token was issued for the **dev** API (`aud` mismatch) - the client is configured with the wrong scope/environment. Fix the client's scope to `api://cps-api/...`. The 403 means the token is valid but the caller lacks the required role/scope - assign the right app role (via a group) or request/consent to the scope.

**3.**

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("CanPurge", p => p.RequireAssertion(ctx =>
        ctx.User.IsInRole("Case.Admin") || ctx.User.IsInRole("Cases.Purge")));
// Both user app roles and application permissions arrive in the 'roles' claim,
// which Microsoft.Identity.Web maps to role claims.

app.MapDelete("/cases/{id}", (string id) => Results.NoContent())
   .RequireAuthorization("CanPurge");
```

---

## Interview Questions

### Q1. ⭐ What is the difference between authentication and authorization, and between 401 and 403?

> **Answer:** Authentication proves identity; authorization decides permissions. 401 means the request isn't authenticated (no/invalid/expired token or wrong audience). 403 means the caller is authenticated but not allowed to perform the action.

---

### Q2. ⭐ What is the difference between an app registration and a service principal?

> **Answer:** The app registration (application object) is the global definition of an app in its home tenant: client ID, redirect URIs, exposed scopes, app roles and credentials. A service principal (enterprise application) is the app's identity instance in a particular tenant, used for sign-in, consent, assignments and RBAC. A multi-tenant app has one application object and one service principal per tenant.

---

### Q3. ⭐ Which OAuth 2.0 flow would you use for a daemon and for a SPA?

> **Answer:** Daemon: client credentials, requesting `{api}/.default`, with a managed identity, certificate or federated credential; permissions come from application roles. SPA: authorization code flow with PKCE; permissions come from delegated scopes and user roles. Implicit flow and password grant should not be used.

---

### Q4. ⭐ How does an ASP.NET Core API validate an Entra ID JWT?

> **Answer:** Using Microsoft.Identity.Web/JwtBearer, it downloads the tenant's OpenID metadata and signing keys (cached and refreshed on rollover), verifies the RS256 signature, checks issuer, audience, expiry/not-before, then builds a ClaimsPrincipal. Authorization policies then check `scp` or `roles`.

---

### Q5. What is the difference between scopes and app roles?

> **Answer:** Scopes are delegated permissions describing what a client may do on behalf of a signed-in user (`scp` claim, requires consent). App roles are permissions assigned to users/groups or to applications and appear in the `roles` claim. Daemons can only use app roles (application permissions).

---

### Q6. What is the on-behalf-of flow?

> **Answer:** A middle-tier API receives a user's access token, exchanges it at Entra ID (authenticating itself with its own credential) for a new token to call a downstream API, preserving the user identity. It's used when downstream services must enforce the user's permissions, e.g. calling Microsoft Graph as the user.

---

### Q7. Why are access tokens short-lived and what happens when a user is disabled?

> **Answer:** Access tokens are bearer credentials validated locally without contacting Entra ID, so they can't be revoked easily; short lifetimes (about 60-90 minutes) limit the damage. When a user is disabled, refresh fails and no new tokens are issued, but existing access tokens remain valid until expiry (Continuous Access Evaluation can shorten this for supporting resources).

---

### Q8. Why should you use `oid` instead of email as a user key?

> **Answer:** `oid` is the immutable unique object ID of the user in the tenant. Email/UPN and display names can change (marriage, domain rename) and could be reassigned to another person, causing data to attach to the wrong user.

---

Prev: [Azure Fundamentals](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md) · Up: [Azure](README.md) · Next: [RBAC, Service Principals and Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)

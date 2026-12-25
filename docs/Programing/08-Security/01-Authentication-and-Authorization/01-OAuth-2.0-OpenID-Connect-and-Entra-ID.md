# OAuth 2.0, OpenID Connect and Microsoft Entra ID

Up: [Authentication & Authorization](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First: Sharing Passwords](#1-the-problem-first-sharing-passwords)
- [2. A Simple Analogy: The Hotel Key Card](#2-a-simple-analogy-the-hotel-key-card)
- [3. Authentication vs Authorization in 30 Seconds](#3-authentication-vs-authorization-in-30-seconds)
  - [MFA (Multi-Factor Authentication)](#mfa-multi-factor-authentication)
- [4. The Four Roles in OAuth](#4-the-four-roles-in-oauth)
- [5. Key Words You Must Know](#5-key-words-you-must-know)
  - [Tenant ID, Client ID and Audience explained](#tenant-id-client-id-and-audience-explained)
- [6. If JWT Already Exists, Why Do We Need OAuth?](#6-if-jwt-already-exists-why-do-we-need-oauth)
- [7. OAuth vs OpenID Connect (OIDC)](#7-oauth-vs-openid-connect-oidc)
- [8. OAuth Flows (Grant Types)](#8-oauth-flows-grant-types)
  - [Authorization Code + PKCE (users signing in)](#authorization-code--pkce-users-signing-in)
  - [Client Credentials (service to service)](#client-credentials-service-to-service)
  - [Other flows: On-Behalf-Of, Device Code, Refresh Token](#other-flows-on-behalf-of-device-code-refresh-token)
  - [Old flows you should not use](#old-flows-you-should-not-use)
  - [Which flow when?](#which-flow-when)
- [9. Microsoft Entra ID as the OAuth Provider](#9-microsoft-entra-id-as-the-oauth-provider)
  - [What Entra ID is](#what-entra-id-is)
  - [App registrations](#app-registrations)
  - [Important Entra ID endpoints](#important-entra-id-endpoints)
  - [Scopes vs app roles in Entra ID](#scopes-vs-app-roles-in-entra-id)
  - [What is inside an Entra ID access token](#what-is-inside-an-entra-id-access-token)
- [10. C# Examples](#10-c-examples)
  - [Example 1: Protect a Web API with Entra ID](#example-1-protect-a-web-api-with-entra-id)
  - [Example 2: Background service calling the API (Client Credentials)](#example-2-background-service-calling-the-api-client-credentials)
- [11. Step by Step: Entra ID in an Angular, .NET API and Database App](#11-step-by-step-entra-id-in-an-angular-net-api-and-database-app)
  - [The starting point](#the-starting-point)
  - [The big picture](#the-big-picture)
  - [The login flow](#the-login-flow)
  - [Step 1: Azure portal (Entra ID)](#step-1-azure-portal-entra-id)
  - [Step 2: Angular changes](#step-2-angular-changes)
  - [Step 3: .NET Web API changes](#step-3-net-web-api-changes)
  - [Step 4: Database changes](#step-4-database-changes)
  - [Summary of changes](#summary-of-changes)
  - [How to test it](#how-to-test-it)
- [12. Users, Passwords and the Database](#12-users-passwords-and-the-database)
  - [How passwords are stored without Entra ID](#how-passwords-are-stored-without-entra-id)
  - [Does Entra ID need access to my database?](#does-entra-id-need-access-to-my-database)
  - [New app with Entra ID: where does the password go?](#new-app-with-entra-id-where-does-the-password-go)
  - [Migrating an existing database to Entra ID](#migrating-an-existing-database-to-entra-id)
  - ["I want to keep the passwords in MY database"](#i-want-to-keep-the-passwords-in-my-database)
  - [Which OAuth providers exist?](#which-oauth-providers-exist)
  - [Which approach should I pick?](#which-approach-should-i-pick)
- [13. Where OAuth Is Used in Real Life](#13-where-oauth-is-used-in-real-life)
- [14. Common Mistakes and Best Practices](#14-common-mistakes-and-best-practices)
- [15. Try It Yourself: A Small Hands-On Project](#15-try-it-yourself-a-small-hands-on-project)
- [16. Interview Questions](#16-interview-questions)
  - [Q1. What is OAuth 2.0?](#q1-what-is-oauth-20)
  - [Q2. What are the four roles in OAuth?](#q2-what-are-the-four-roles-in-oauth)
  - [Q3. If we already have JWT, why do we need OAuth?](#q3-if-we-already-have-jwt-why-do-we-need-oauth)
  - [Q4. What is the difference between OAuth 2.0 and OpenID Connect?](#q4-what-is-the-difference-between-oauth-20-and-openid-connect)
  - [Q5. Access token vs ID token vs refresh token?](#q5-access-token-vs-id-token-vs-refresh-token)
  - [Q6. Which OAuth flow for a web app, a SPA and a background job?](#q6-which-oauth-flow-would-you-use-for-an-aspnet-core-web-app-a-react-spa-and-a-background-job)
  - [Q7. What is PKCE and why is it needed?](#q7-what-is-pkce-and-why-is-it-needed)
  - [Q8. Why is the Implicit flow no longer recommended?](#q8-why-is-the-implicit-flow-no-longer-recommended)
  - [Q9. What is Microsoft Entra ID?](#q9-what-is-microsoft-entra-id)
  - [Q10. What is an app registration, and what do you get from it?](#q10-what-is-an-app-registration-and-what-do-you-get-from-it)
  - [Q11. Scopes vs app roles in Entra ID?](#q11-scopes-vs-app-roles-in-entra-id)
  - [Q12. How does an ASP.NET Core API validate an Entra ID token?](#q12-how-does-an-aspnet-core-api-validate-an-entra-id-token)
  - [Q13. What is the On-Behalf-Of flow?](#q13-what-is-the-on-behalf-of-flow)
  - [Q14. What does .default mean in a scope?](#q14-what-does-default-mean-in-a-scope-like-apiorders-apidefault)
  - [Q15. 401 vs 403?](#q15-401-vs-403)
  - [Q16. How do you revoke access if an access token is a self-contained JWT?](#q16-how-do-you-revoke-access-if-an-access-token-is-a-self-contained-jwt)
  - [Q17. Where should a client secret be stored?](#q17-where-should-a-client-secret-be-stored)
  - [Q18. Describe an end-to-end OAuth setup with Entra ID that you would build.](#q18-describe-an-end-to-end-oauth-setup-with-entra-id-that-you-would-build)
  - [Q19. Name some OAuth / OpenID Connect providers.](#q19-name-some-oauth--openid-connect-providers)
  - [Q20. Does Entra ID need access to my database?](#q20-my-app-has-its-own-users-table-with-passwords-if-i-switch-to-entra-id-does-entra-id-need-access-to-my-database)
  - [Q21. How do you migrate existing users with passwords to Entra ID?](#q21-how-do-you-migrate-existing-users-with-passwords-to-entra-id)
  - [Q22. What is MFA, and who implements it when you use Entra ID?](#q22-what-is-mfa-and-who-implements-it-when-you-use-entra-id)
  - [Q23. What is the difference between Tenant ID and Client ID?](#q23-what-is-the-difference-between-tenant-id-and-client-id)
  - [Q24. What is the audience (aud) claim and why must an API check it?](#q24-what-is-the-audience-aud-claim-and-why-must-an-api-check-it)
  - [Q25. What changes in Angular, the .NET API and the database to add Entra ID login?](#q25-what-changes-in-angular-the-net-api-and-the-database-to-add-entra-id-login)

---

## What Is This About?

**OAuth 2.0** is an open standard that lets one application get **limited access** to something on behalf of a user (or on behalf of itself) **without ever seeing the user's password**. Instead of a password, the application receives an **access token**: a short-lived "pass" that says *who* it is for, *which* API it can call, and *what* it is allowed to do there.

**OpenID Connect (OIDC)** is a thin layer on top of OAuth 2.0 that adds **login**: it tells the application *who the user is*, using an **ID token**.

**Microsoft Entra ID** (the new name of **Azure Active Directory / Azure AD**, renamed in 2023) is Microsoft's cloud identity service. It is an **OAuth 2.0 / OIDC provider**: the trusted server that signs users in and hands out tokens.

**JWT** (JSON Web Token) is simply the **format** those tokens are usually written in. OAuth is the *process*; JWT is the *paper* the pass is printed on.

By the end of this note you should be able to explain:

- what problem OAuth solves and the four roles in it,
- the main flows and which one to use where,
- why OAuth is needed even though JWT exists,
- how Entra ID fits in (tenants, client IDs, audience, scopes, roles),
- and how a real **Angular + .NET API + database** app is changed to use it, including what happens to the passwords.

---

## 1. The Problem First: Sharing Passwords

Years ago, a photo-printing website that wanted your Google photos had to ask for your **Google password**. Then it could do *anything* as you.

| Problem | Why it's bad |
|---|---|
| The third-party app **knows your password** | If it is hacked, your whole account is gone |
| It gets **full access**, not just photos | No way to say "only photos, only read" |
| You **can't revoke** just this app | You must change your password, breaking every other app |
| No expiry | The app keeps your password forever |

The same problem exists **inside companies**: your Orders API should not ask for every employee's password, and a nightly job should not log in with a real person's account.

**OAuth fixes this** by replacing "give me your password" with "go to the trusted login page, approve what I asked for, and I'll get a limited, short-lived token".

---

## 2. A Simple Analogy: The Hotel Key Card

- You prove who you are at **reception** once (passport + booking). That's **authentication**.
- Reception gives you a **key card**. It opens **only** room 305 and the gym, and **stops working on Friday**. That's the **access token** with **scopes** and an **expiry**.
- The doors **don't know your passport details**. They just check that the card is genuine. That's the API **validating the token**.
- If you lose the card, reception can **cancel it** without changing your passport. That's **revocation**.

OAuth = the reception desk's rules for issuing key cards.
JWT = the technology the key card is made of (a chip the door can check by itself).

---

## 3. Authentication vs Authorization in 30 Seconds

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who are you?** | **What are you allowed to do?** |
| Example | Logging in with email + password + MFA | "Ravi can read orders but not delete them" |
| HTTP error when it fails | `401 Unauthorized` (really means "unauthenticated") | `403 Forbidden` |
| Standard | **OpenID Connect** (ID token) | **OAuth 2.0** (access token, scopes, roles) |

> **Important:** OAuth 2.0 by itself is an **authorization** (delegation) protocol. It was never designed to tell an app who the user is. That's why OpenID Connect was added on top of it.

### MFA (Multi-Factor Authentication)

**MFA** means the user must prove who they are in **more than one way**:

| Factor | Meaning | Example |
|---|---|---|
| Something you **know** | A secret in your head | Password, PIN |
| Something you **have** | A device you carry | Phone with Microsoft Authenticator, SMS code, hardware key (FIDO2) |
| Something you **are** | Your body | Fingerprint, face scan |

**Example:** you type your password, then approve a notification on your phone. Even if someone steals the password, they can't sign in without your phone.

**With Entra ID you don't build MFA at all.** An admin turns it on in Entra ID (security defaults or **Conditional Access** rules like "require MFA outside the office"). It happens on Entra ID's login page, so your Angular app and API code don't change.

---

## 4. The Four Roles in OAuth

| Role | Plain meaning | Example in an Entra ID project |
|---|---|---|
| **Resource Owner** | The person who owns the data | You, the employee |
| **Client** | The app that wants access | Angular SPA, MVC web app, mobile app, background job |
| **Authorization Server** | The trusted server that logs users in and issues tokens | **Microsoft Entra ID** (`login.microsoftonline.com`) |
| **Resource Server** | The API that holds the data and accepts tokens | Your Orders API, or Microsoft Graph |

The key point: **the password only ever goes to the Authorization Server.** The client and the API never see it.

---

## 5. Key Words You Must Know

| Term | Simple meaning | Example |
|---|---|---|
| **Access token** | The pass the client sends to the API. Short-lived (Entra ID: usually 60–90 min). | `Authorization: Bearer eyJ0eXAi...` |
| **Refresh token** | A longer-lived token used to get a **new** access token without logging in again. Never sent to the API. | Lets you stay signed in to Teams for days |
| **ID token** | (OIDC) A token for the **client** that says who the user is. Not for calling APIs. | Contains `name`, `email`, `oid` |
| **Scope** | A named permission the client asks for | `Orders.Read`, `User.Read` |
| **Consent** | The user (or an admin) agreeing to give the client those scopes | "This app wants to read your profile. Accept?" |
| **Client ID** | The app's public ID, given when you register it | `a1b2c3d4-...` (a GUID) |
| **Client secret / certificate** | The app's password, only for apps that can keep a secret (servers) | Stored in Key Vault, never in a browser |
| **Redirect URI** | Where Entra ID sends the user back after login | `http://localhost:4200` |
| **Authorization code** | A one-time code returned after login, swapped for tokens | `?code=0.AAAA...` |
| **PKCE** | "Pixie". A random proof that stops a stolen authorization code being used by someone else | `code_challenge` / `code_verifier` |
| **Audience (`aud`)** | **Which API** the token is meant for | `api://orders-api` |
| **Issuer (`iss`)** | **Who** created the token | `https://login.microsoftonline.com/<tenant-id>/v2.0` |
| **Tenant** | One organization's private space in Entra ID | `contoso.onmicrosoft.com` |
| **Bearer token** | "Whoever holds it can use it", like cash, so HTTPS only | |

### Tenant ID, Client ID and Audience explained

These three confuse almost everyone at first. Think of Entra ID as a big **office building**:

| Term | Meaning | Analogy |
|---|---|---|
| **Tenant ID** | The ID of **your organization's directory** in Entra ID (all your users, groups and apps). A GUID. | Your company's **floor** in the building |
| **Client ID** (= Application ID) | The ID of **one app registration**. Your Angular app has one; your API has a different one. | The **badge number** of one app |
| **Audience (`aud`)** | A field **inside the token** saying which API the token was issued for | A ticket that says "**valid only for Hall B**" |

**Why audience matters:** your .NET API checks `aud == api://<my-api-client-id>`. If someone sends a genuine token that was issued for **another** API (for example Microsoft Graph), your API rejects it with **401**. This stops a token for one service being replayed against another.

---

## 6. If JWT Already Exists, Why Do We Need OAuth?

This is the question most people get stuck on, and interviewers love it.

| | JWT | OAuth 2.0 |
|---|---|---|
| What it is | A **token format**: a signed JSON string `header.payload.signature` | A **protocol**: rules for **how** a client gets a token and how it's used |
| Answers | "What does this token say, and was it tampered with?" | "Who issues the token? How does the app get it without the password? What may it access? How is it renewed or revoked?" |
| Analogy | The **passport booklet** | The **passport office process** |
| Can exist without the other? | Yes (home-made login) | Yes (tokens can be opaque random strings) |

So they are **not alternatives**. In Entra ID, **OAuth is the process and the tokens it hands out happen to be JWTs**.

**What OAuth gives you that JWT alone doesn't:**

| Need | JWT alone | OAuth + a provider |
|---|---|---|
| App never sees the password | ❌ Your app collects it, then makes a JWT | ✅ Password goes only to Entra ID |
| Single Sign-On across many apps | ❌ Each app builds its own login | ✅ One central login |
| MFA, lockout, password reset | ❌ You build it | ✅ The provider does it |
| Third-party / delegated access with consent | ❌ | ✅ Scopes + consent |
| Refresh + revocation | ❌ You invent it | ✅ Standard refresh tokens; disable the user once |
| Service-to-service identity | ❌ | ✅ Client credentials flow |
| Key rotation | ❌ Shared secret rotated by hand | ✅ APIs download public keys automatically |

**The "home-made JWT login" problem:** a single API with its own `/login` that checks a password and signs a JWT works for one small app. With 15 APIs and 5 front-ends, you get 15 user tables (or one shared signing secret that, if leaked, lets anyone forge tokens), MFA has to be built everywhere, and a leaving employee must be disabled in 15 places. OAuth + Entra ID moves all of that to **one trusted place**.

> **One-line answer for interviews:** "JWT is just the token **format**. OAuth 2.0 is the **protocol** that defines how a client securely obtains a token from a trusted authorization server, with limited scopes, consent, expiry, refresh and revocation, without the client ever seeing the user's password. OpenID Connect adds login on top. In Entra ID, the tokens OAuth issues are JWTs."

---

## 7. OAuth vs OpenID Connect (OIDC)

| | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Purpose | **Authorization**: "this app may call this API" | **Authentication**: "this is who the user is" |
| Main token | **Access token** (for the API) | **ID token** (for the client app) |
| Built on | — | OAuth 2.0 (adds the `openid` scope) |
| Extras | — | `/userinfo` endpoint, standard claims (`name`, `email`, `sub`), discovery document |
| Real example | Your app calling Microsoft Graph to read the user's calendar | "Sign in with Microsoft" button |

In practice you almost always use **both together**: when your app asks for `scope=openid profile offline_access api://orders-api/Orders.Read`, Entra ID returns an **ID token** (who the user is), an **access token** (to call the API) and a **refresh token**.

| Token | Who reads it | Used for | Don't |
|---|---|---|---|
| ID token | The **client app** | Showing "Hello, Ravi", creating the login session | Don't send it to APIs |
| Access token | The **API** | Authorizing API calls | Client should treat it as opaque |
| Refresh token | The **Authorization Server** only | Getting new access tokens | Never send it to an API |

---

## 8. OAuth Flows (Grant Types)

A **flow** (or *grant type*) is the exact sequence of steps a client uses to get a token. Different apps need different flows, because some can keep a secret (servers) and some can't (browsers, phones).

### Authorization Code + PKCE (users signing in)

**Used by:** web apps, single-page apps (Angular, React), mobile and desktop apps. This is **the** flow whenever a human signs in.

```mermaid
sequenceDiagram
    participant U as User's Browser
    participant C as Client App
    participant AS as Entra ID
    participant API as Orders API

    C->>C: Create random code_verifier, hash it → code_challenge
    C->>U: Redirect to Entra ID /authorize?client_id&scope&redirect_uri&code_challenge
    U->>AS: User signs in (+ MFA), consents
    AS->>U: Redirect back to redirect_uri?code=XYZ
    C->>AS: POST /token  code=XYZ + code_verifier
    AS->>AS: Check hash(code_verifier) == code_challenge
    AS->>C: access_token + id_token + refresh_token
    C->>API: GET /orders  Bearer access_token
```

**Why two steps (code, then token)?** The code travels through the browser address bar, which is not very safe. On its own it's useless: it can be exchanged **once**, quickly, together with the PKCE `code_verifier` that never went through the address bar.

### Client Credentials (service to service)

**Used by:** background jobs, Azure Functions, microservices. **There is no user.** The app signs in **as itself** with its client ID + secret or certificate.

- The token has **`roles`** (application permissions) instead of **`scp`** (delegated scopes). An **admin** grants these once.
- The scope is always `<resource>/.default`: "all the application permissions an admin already granted me for this API".

### Other flows: On-Behalf-Of, Device Code, Refresh Token

| Flow | Used when | How it works |
|---|---|---|
| **On-Behalf-Of (OBO)** | Your API must call **another** API (e.g. Microsoft Graph) **as the same user** | The API swaps the incoming token (aud = your API) at Entra ID for a new token (aud = Graph). Never forward the original token. |
| **Device Code** | No browser or keyboard: smart TVs, IoT, `az login --use-device-code` | "Go to microsoft.com/devicelogin and enter ABCD-1234"; the device polls until you finish |
| **Refresh Token** | Access token expired | Client sends the refresh token to `/token` and gets a fresh access token. MSAL does this silently. |

### Old flows you should not use

| Flow | Why it's avoided now |
|---|---|
| **Implicit flow** (token returned in the URL) | Tokens leak via browser history and referrers. Replaced by Auth Code + PKCE. |
| **Resource Owner Password Credentials (ROPC)** (app collects the password) | The app sees the password again, and it can't do MFA. |

### Which flow when?

| App type | Has a user? | Flow |
|---|---|---|
| ASP.NET Core MVC / Razor / Blazor Server web app | Yes | Authorization Code (+ PKCE) with client secret/certificate |
| Angular / React / Blazor WASM SPA | Yes | Authorization Code + PKCE (no secret) |
| Mobile / desktop app | Yes | Authorization Code + PKCE |
| API calling another API as the user | Yes | On-Behalf-Of |
| Background job / microservice / Azure Function | No | Client Credentials (or **Managed Identity** in Azure) |
| Smart TV / CLI / IoT | Yes | Device Code |

---

## 9. Microsoft Entra ID as the OAuth Provider

### What Entra ID is

**Microsoft Entra ID** (formerly **Azure AD**) is what you sign in to when you use Outlook, Teams or the Azure portal at work. For developers it is an **OAuth 2.0 Authorization Server and OpenID Connect provider**.

| Entra ID concept | Meaning |
|---|---|
| **Tenant** | Your organization's private directory (users, groups, apps). Has a **Tenant ID** (GUID). |
| **User / Group** | Employees and groups like "Finance-Team" |
| **App registration** | The "identity card" of **your** application in Entra ID |
| **Enterprise application (service principal)** | The app's instance inside a tenant, where admins assign users and grant consent |
| **Managed identity** | An identity Azure gives an Azure resource so it can get tokens **without any secret** |
| **Conditional Access** | Rules like "require MFA outside the office" or "block old devices" |

> Not to be confused with **on-premises Active Directory (AD DS)**, which uses Kerberos/LDAP. Entra ID uses OAuth/OIDC/SAML over HTTPS. The two are often **synced** with Entra Connect.

### App registrations

Each application that takes part in OAuth must be registered. In a typical project you register **two**:

| App registration | What you configure |
|---|---|
| **The API** (resource) | **Expose an API** → Application ID URI `api://orders-api` → scope `Orders.Read`. **App roles** → `Orders.Read.All` (for daemons), `Orders.Admin` (for users/groups). |
| **The client** (Angular SPA / web app) | **Redirect URI**, a **client secret or certificate** (server apps only), **API permissions** → `Orders API / Orders.Read` |

For the portal click-through, see [Azure Identity: Entra ID, App Registrations, OAuth and JWT](../../09-DevOps-and-Cloud/05-Azure/02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md).

### Important Entra ID endpoints

| Endpoint | URL: `https://login.microsoftonline.com/{tenant}/...` | Used for |
|---|---|---|
| Authorize | `oauth2/v2.0/authorize` | Browser login + consent, returns the code |
| Token | `oauth2/v2.0/token` | Exchange code / refresh token / client credentials for tokens |
| Discovery | `v2.0/.well-known/openid-configuration` | Where the other endpoints and the **public signing keys** are |

**Why this matters:** your API needs **no shared secret** to validate tokens. Entra ID signs with its **private key**; your API downloads the **public keys** and picks up rotated keys automatically.

### Scopes vs app roles in Entra ID

| | Scopes (delegated permissions) | App roles |
|---|---|---|
| Meaning | "This **app** may act **for the signed-in user**, limited to X" | "This **user** (or **app**) has role X" |
| Claim in token | `scp` (e.g. `"Orders.Read Orders.Write"`) | `roles` (e.g. `["Orders.Admin"]`) |
| Who grants | The user (or an admin) via consent | An admin assigns users/groups/apps |
| Flow | Auth Code, OBO, Device Code | Any; **the only option** for Client Credentials |

### What is inside an Entra ID access token

Paste a token into [jwt.ms](https://jwt.ms) and you'll see something like:

```json
{
  "aud": "api://orders-api",                                  // which API it is for
  "iss": "https://login.microsoftonline.com/7f3c...e21/v2.0", // tenant that issued it
  "exp": 1767003900,                                          // expiry
  "tid": "7f3c...e21",                                        // tenant ID
  "oid": "4b2a...91d",                                        // user's unique object ID (your DB link)
  "name": "Ravi Kumar",
  "preferred_username": "ravi@contoso.com",
  "azp": "11111111-aaaa-bbbb-cccc-000000000001",              // client app that requested it
  "scp": "Orders.Read",                                       // delegated scopes
  "roles": [ "Orders.Admin" ]                                 // app roles
}
```

Your API **must** check: signature, `iss`, `aud`, `exp`, and then `scp` / `roles`. Microsoft.Identity.Web does the first four for you.

---

## 10. C# Examples

| Package | For |
|---|---|
| `Microsoft.Identity.Web` | ASP.NET Core web apps and APIs with Entra ID |
| `Microsoft.Identity.Client` (MSAL.NET) | Getting tokens from Entra ID in any .NET app |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | Plain JWT validation for any OIDC provider |
| `Azure.Identity` | `DefaultAzureCredential` / Managed Identity |

### Example 1: Protect a Web API with Entra ID

The `appsettings.json` and `Program.cs` setup is shown in [Step 3: .NET Web API changes](#step-3-net-web-api-changes) (`AddMicrosoftIdentityWebApi`, `UseAuthentication`, `UseAuthorization`). Add a role policy there with `AddAuthorization(o => o.AddPolicy("OrdersAdmin", p => p.RequireRole("Orders.Admin")))`.

**OrdersController.cs**

```csharp
[ApiController]
[Route("api/orders")]
[Authorize]                                      // no valid token → 401
public class OrdersController : ControllerBase
{
    [HttpGet]
    [RequiredScope("Orders.Read")]               // token must have scp = Orders.Read → else 403
    public IActionResult GetMyOrders()
    {
        string userId = User.GetObjectId()!;     // the "oid" claim: stable user ID
        return Ok(new { userId, orders = new[] { "ORD-101", "ORD-102" } });
    }

    [HttpDelete("{id}")]
    [Authorize(Policy = "OrdersAdmin")]          // user must have app role Orders.Admin
    public IActionResult Delete(string id) => NoContent();
}
```

**What happens on each request:**

```text
GET /api/orders   Authorization: Bearer eyJ...
  1. Is the signature valid (Entra ID public key)?          no → 401
  2. iss = our tenant? aud = api://orders-api? not expired? no → 401
  3. Is Orders.Read in "scp"?                               no → 403
  4. Controller runs                                           → 200
```

### Example 2: Background service calling the API (Client Credentials)

A nightly billing job. No user, so it uses its own identity with **MSAL.NET**.

```csharp
using Microsoft.Identity.Client;

var msal = ConfidentialClientApplicationBuilder
    .Create(cfg["Billing:ClientId"])
    .WithClientSecret(cfg["Billing:ClientSecret"])       // prefer a certificate or Managed Identity
    .WithAuthority(AzureCloudInstance.AzurePublic, cfg["Billing:TenantId"])
    .Build();

// MSAL caches the token and only calls Entra ID again when it's about to expire
var result = await msal.AcquireTokenForClient(new[] { "api://orders-api/.default" }).ExecuteAsync();

var request = new HttpRequestMessage(HttpMethod.Get, "https://orders-api.contoso.com/api/orders/daily");
request.Headers.Authorization = new("Bearer", result.AccessToken);
var response = await http.SendAsync(request);
```

On the API side, protect the daemon endpoint with an **app role** (client-credential tokens have no `scp`):

```csharp
[HttpGet("daily")]
[Authorize(Roles = "Orders.Read.All")]   // granted to the billing app by an admin
public IActionResult Daily() => Ok(/* ... */);
```

Under the hood this is a plain HTTP `POST /oauth2/v2.0/token` with `grant_type=client_credentials`, `client_id`, `client_secret` and `scope`.

**Two variations worth knowing:**

- **Any OIDC provider (Auth0, Okta, Keycloak):** use plain `AddJwtBearer` with `options.Authority = "<provider URL>"` and an expected audience. The handler downloads the provider's public keys from its discovery document, so there is **no secret key** in the API at all.
- **No secret in Azure:** when the job runs in Azure, use a **Managed Identity**: `new DefaultAzureCredential().GetTokenAsync(new TokenRequestContext(new[] { "api://orders-api/.default" }))`. Same client-credentials idea, but Azure handles the identity.

---

## 11. Step by Step: Entra ID in an Angular, .NET API and Database App

### The starting point

A simple app with three parts:

```text
Angular app  →  .NET Web API  →  SQL database
(login form)    (/login checks     (Users table with
                 the password)      PasswordHash)
```

Today the Angular page sends a username and password to the API, and the API checks them against the database. After the change:

- **Entra ID** checks who the user is (password + MFA) and issues tokens.
- **Angular** sends the user to Entra ID to log in, receives the tokens, and attaches the access token to every API call.
- **.NET API** checks the token is genuine and lets the request through.
- **Database** no longer stores passwords. It just links its users to the Entra user ID (`oid`).

### The big picture

```mermaid
flowchart LR
    A["Angular app<br/>(MSAL Angular)"] -->|1. login, get tokens| E["Microsoft Entra ID<br/>login + MFA + tokens"]
    A -->|2. API call with Bearer token| API[".NET Web API<br/>(Microsoft.Identity.Web)"]
    API -->|3. check signature with<br/>Entra public keys| E
    API -->|4. query by oid| DB[("Database<br/>Users linked by oid<br/>NO passwords")]
```

### The login flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant NG as Angular (MSAL)
    participant E as Entra ID
    participant API as .NET API
    participant DB as Database

    U->>NG: Opens app, clicks Sign in
    NG->>E: Redirect to Entra login page (Auth Code + PKCE)
    U->>E: Password + MFA (typed ONLY here)
    E->>NG: Redirect back with a one-time code
    NG->>E: Swap code (+ PKCE verifier) for tokens
    E-->>NG: ID token (who) + access token (for the API)
    NG->>API: GET /api/orders  Authorization: Bearer <access token>
    API->>API: Validate signature, iss, aud, exp, scope
    API->>DB: SELECT ... WHERE EntraObjectId = oid
    DB-->>API: User + orders
    API-->>NG: 200 OK + data
```

Steps 1–6 are **OIDC** (logging the user in, knowing who they are). Steps 7–11 are **OAuth** (using the access token to call the API).

### Step 1: Azure portal (Entra ID)

Create **two app registrations**:

1. **The API** (e.g. `MyApp-API`)
   - **Expose an API** → set the Application ID URI, e.g. `api://<api-client-id>`.
   - Add a scope, e.g. `access_as_user`.
   - Optional: **App roles** like `Admin`, `Reader`, then assign users/groups in *Enterprise applications*.
2. **The Angular app** (e.g. `MyApp-SPA`)
   - Platform: **Single-page application**, redirect URI `http://localhost:4200`.
   - **API permissions** → add `MyApp-API / access_as_user` → grant consent.
   - **No client secret**: a SPA can't keep one. It uses **PKCE**.
3. Write down: **Tenant ID**, **SPA Client ID**, **API Client ID**.

### Step 2: Angular changes

**Install MSAL:**

```bash
npm install @azure/msal-browser @azure/msal-angular
```

**Configure it** (`app.config.ts`, standalone Angular):

```ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptorsFromDi, HTTP_INTERCEPTORS } from '@angular/common/http';
import { PublicClientApplication, InteractionType, BrowserCacheLocation } from '@azure/msal-browser';
import { MsalService, MsalGuard, MsalBroadcastService, MsalInterceptor,
         MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { routes } from './app.routes';

const apiScope = 'api://<api-client-id>/access_as_user';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptorsFromDi()),

    // Who we are and where Entra ID is
    { provide: MSAL_INSTANCE, useFactory: () => new PublicClientApplication({
        auth: {
          clientId: '<spa-client-id>',
          authority: 'https://login.microsoftonline.com/<tenant-id>',
          redirectUri: 'http://localhost:4200'
        },
        cache: { cacheLocation: BrowserCacheLocation.SessionStorage }
    }) },

    // Guard: not signed in → send to Entra ID
    { provide: MSAL_GUARD_CONFIG, useValue: {
        interactionType: InteractionType.Redirect,
        authRequest: { scopes: [apiScope] }
    } },

    // Interceptor: attach the access token to calls to OUR API automatically
    { provide: HTTP_INTERCEPTORS, useClass: MsalInterceptor, multi: true },
    { provide: MSAL_INTERCEPTOR_CONFIG, useValue: {
        interactionType: InteractionType.Redirect,
        protectedResourceMap: new Map([['https://localhost:5001/api/', [apiScope]]])
    } },

    MsalService, MsalGuard, MsalBroadcastService
  ]
};
```

**Protect routes, add login/logout:**

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'orders', component: OrdersComponent, canActivate: [MsalGuard] }
];

// app.component.ts
constructor(private msal: MsalService) {}
ngOnInit()  { this.msal.handleRedirectObservable().subscribe(); } // finishes the login redirect
login()     { this.msal.loginRedirect(); }
logout()    { this.msal.logoutRedirect(); }
userName()  { return this.msal.instance.getAllAccounts()[0]?.name; } // from the ID token
```

**Remove:** your old login form, the code that posted the password, and any token you stored yourself.

> MSAL Angular's setup differs slightly between versions (NgModule vs standalone). Check the sample for your version; the pieces are always the same: **instance, guard, interceptor**.

### Step 3: .NET Web API changes

1. Install the package:

   ```bash
   dotnet add package Microsoft.Identity.Web
   ```

2. Add the settings to **appsettings.json**:

   ```json
   "AzureAd": {
     "Instance": "https://login.microsoftonline.com/",
     "TenantId": "<tenant-id>",
     "ClientId": "<api-client-id>",
     "Audience": "api://<api-client-id>"
   }
   ```

3. Update **Program.cs**: token validation, CORS for Angular, and "find or create the user" on each call:

   ```csharp
   builder.Services
       .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
       .AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));
   builder.Services.AddAuthorization();
   builder.Services.AddCors(o => o.AddPolicy("spa", p =>
       p.WithOrigins("http://localhost:4200").AllowAnyHeader().AllowAnyMethod()));

   var app = builder.Build();
   app.UseCors("spa");
   app.UseAuthentication();

   // Link the Entra user to OUR Users row (just-in-time provisioning)
   app.Use(async (ctx, next) =>
   {
       if (ctx.User.Identity?.IsAuthenticated == true)
       {
           var db   = ctx.RequestServices.GetRequiredService<AppDb>();
           var oid  = Guid.Parse(ctx.User.GetObjectId()!);
           var user = await db.Users.SingleOrDefaultAsync(u => u.EntraObjectId == oid);

           if (user is null)                       // first time we see this person
           {
               user = new AppUser
               {
                   EntraObjectId = oid,
                   Email = ctx.User.FindFirst("preferred_username")?.Value ?? "",
                   Name  = ctx.User.FindFirst("name")?.Value
               };
               db.Users.Add(user);
               await db.SaveChangesAsync();
           }
           ctx.Items["AppUserId"] = user.Id;      // controllers use OUR id from here on
       }
       await next();
   });

   app.UseAuthorization();
   app.MapControllers();
   ```

4. Put `[Authorize]` on controllers (and `[Authorize(Roles = "Admin")]` where roles matter).
5. **Remove** the old `/login` endpoint and password-checking code.

The library downloads Entra ID's public keys and checks signature, issuer, audience and expiry. You write none of that yourself.

### Step 4: Database changes

```sql
-- After (the PasswordHash column is gone)
CREATE TABLE Users (
    Id             INT IDENTITY PRIMARY KEY,   -- keep your own ID: other tables still use it
    EntraObjectId  UNIQUEIDENTIFIER NULL UNIQUE, -- "oid" claim from the token
    Email          NVARCHAR(256) NOT NULL,
    Name           NVARCHAR(200)
);
-- Orders, Preferences, etc. are unchanged: they still point to Users.Id
```

- **Drop** the password (and salt) columns. Entra ID owns credentials now.
- **Add** `EntraObjectId`. This is the link between "Entra knows who this person is" and "my app knows their orders".
- If your app accepts users from **several tenants**, also store `TenantId` (`tid`) and make `(TenantId, EntraObjectId)` unique.
- Link by **`oid`, not email**. Emails can change or be reused; `oid` never changes.
- The API → database connection itself doesn't change. Later you can move it to **Managed Identity**, so there's no DB password in config either.

### Summary of changes

| Layer | Add | Remove |
|---|---|---|
| **Entra ID** | 2 app registrations, a scope, optional app roles, MFA policy | — |
| **Angular** | MSAL config, `MsalGuard`, `MsalInterceptor`, login/logout buttons | Login form, password handling |
| **.NET API** | Microsoft.Identity.Web, `[Authorize]`, CORS, find-or-create user | `/login` endpoint, password checks |
| **Database** | `EntraObjectId` column | `PasswordHash` / salt columns |

### How to test it

- Log in and check you land on the protected page.
- In browser DevTools → **Network**, check API calls carry `Authorization: Bearer eyJ...`.
- Paste the token into **jwt.ms** and check `aud`, `scp`, `roles`, `exp`.
- Call the API with **no token**, an **expired** token or a **tampered** token → **401**.
- Call it as a user **without the right role** → **403**.

---

## 12. Users, Passwords and the Database

### How passwords are stored without Entra ID

If you build your own login, you **never store the password**, not even encrypted. You store a **salted, slow hash**:

```text
Sign-up:  password + random salt → Argon2id / bcrypt / PBKDF2 → store the hash string
Login:    entered password + stored salt → same algorithm → compare with stored hash
```

| UserId | Email | PasswordHash |
|---|---|---|
| 1 | meena@x.com | `$argon2id$v=19$m=65536,t=3,p=4$c2FsdA$h4sh...` |

The full explanation (why salt, why slow, C# code, mistakes) is in its own note: [Password Storage: Hashing, Salting and Modern Practice](02-Password-Storage-Hashing-and-Salting.md).

Even done right, you still own resets, lockout, MFA and breach handling. That's exactly why companies hand login over to Entra ID.

### Does Entra ID need access to my database?

**No. Entra ID never connects to your database.**

| Data | Before (own login) | After (Entra ID) |
|---|---|---|
| Password / MFA | Your `Users.PasswordHash` | **Entra ID only** (you delete the column) |
| Who the user is | Your `Users` row | Entra ID user, identified by **`oid`** (+ `tid`) |
| App data (orders, preferences) | Your DB | **Still your DB**, linked by `oid` |
| "Forgot password", lockout, MFA | Your code | Entra ID |

**The token is the bridge.** Entra ID says "this is user `oid = 4b2a...`, I've checked their password". Your API uses that `oid` to find its own data. Only your API talks to both Entra ID and the database; they never talk to each other.

### New app with Entra ID: where does the password go?

**The password lives only in Entra ID. Your database never sees it.**

| Your users are... | Where they sign up / exist | Who stores the password |
|---|---|---|
| **Employees** (internal app) | Already in your company's Entra ID (same login as Outlook, Teams) | Entra ID (often synced from on-prem AD) |
| **Customers** (public app) | They sign up on the hosted page of **Entra External ID** | Entra External ID |

Flow for a brand-new app:

1. User signs up or logs in on **Entra ID's page**, not yours.
2. Entra ID checks password + MFA and gives Angular the tokens.
3. Your API reads `oid` from the access token.
4. First call → no row found → API **inserts** a `Users` row (see Step 3 above). Next calls → row found.

Your `Users` table simply has **no password column** from day one:

| Id | EntraObjectId | Email | Name |
|---|---|---|---|
| 1 | `a1b2c3d4-...` | meena@x.com | Meena |

### Migrating an existing database to Entra ID

**You do not send your password hashes to Entra ID.** Hashes can't be turned back into passwords, and Entra ID uses its own hashing, so it can't take yours. Migration is about **moving or linking the users, not their passwords**.

**Case A: internal employees (most common in companies)**

The employees **already exist in Entra ID** (IT syncs them from Active Directory). You only **link** your existing rows to them:

1. Add the `EntraObjectId` column.
2. Match existing rows to Entra users, usually by **verified work email**: either a one-time script using the **Microsoft Graph API**, or on first sign-in ("token with email X arrived → find that row → save its `oid`").
3. Switch Angular and the API to Entra ID login.
4. Drop the `PasswordHash` column once everyone is linked.

Users just log in with their company account. Their old app password becomes irrelevant.

**Case B: external customers with app-specific passwords**

Move them into **Entra External ID**:

| Approach | How it works | User experience |
|---|---|---|
| **Bulk import + reset** | A script creates each user in Entra (via Microsoft Graph) with email and name, **without a password**. Users set a new password on first login, or use an email one-time code. | Simple; one extra step for users |
| **Just-in-time (seamless) migration** | On a user's first login, the provider calls **your old system** to check the password against your old hash **once**. If correct, it stores the password in its own store and never asks you again. | Invisible to users; more setup (check current Entra External ID docs) |
| **Run both for a while** | Keep your own login and add "Sign in with Microsoft" as an extra option; users link it from their profile | Gradual |

After migration, each row has its `EntraObjectId`, the old login is switched off, and after a transition period you delete the hashes for good.

**Before:**

| UserId | Email | PasswordHash |
|---|---|---|
| 1 | meena@x.com | `$2b$12$...` |

**After:**

| UserId | Email | EntraObjectId |
|---|---|---|
| 1 | meena@x.com | `a1b2c3d4-...` |

Your `UserId` stays the same, so Orders, Preferences and every other table keep working.

> **Careful with auto-linking by email.** Only link automatically when the email is **verified** and owned by the same person. A safe pattern is a one-time "link my account" step where the user proves they own the old account.

### "I want to keep the passwords in MY database"

Then **Entra ID is not the right tool for login**, because it only checks passwords it stores itself. Instead, **you become the OAuth provider**: run **Duende IdentityServer** or **OpenIddict** (on top of ASP.NET Core Identity and your users table) or **Keycloak**. Your apps and APIs then use standard OAuth/OIDC against **your** server, exactly as they would with Entra ID. You can still add "Sign in with Microsoft" as an external login. This is more work, and **you** are responsible for security, MFA, patching and key rotation.

### Which OAuth providers exist?

- **Hosted (they store the passwords):** Microsoft Entra ID (employees), Entra External ID, formerly Azure AD B2C (customers), Google, Apple, GitHub, Auth0, Okta, AWS Cognito.
- **Self-hosted (can use your database):** Keycloak, Duende IdentityServer, OpenIddict.

### Which approach should I pick?

```mermaid
flowchart TD
    A[Who are your users?] -->|Employees of a company using Microsoft 365| B["Entra ID<br/>(passwords in Entra; your DB keeps app data, linked by oid)"]
    A -->|Public customers| C{OK to let a cloud provider store passwords?}
    C -->|Yes| D["Entra External ID / Auth0 / Cognito<br/>(+ Google / Apple login)"]
    C -->|No, must stay in my DB| E["Self-host: Duende IdentityServer / OpenIddict / Keycloak"]
    A -->|Both, or migrating slowly| F["Keep own login + add Entra / Google as external logins"]
```

---

## 13. Where OAuth Is Used in Real Life

| Where | What's happening | Flow |
|---|---|---|
| **"Sign in with Google / Microsoft / Apple"** | The site never sees your password; it gets an ID token | OIDC + Auth Code |
| **Company internal apps** (HR portal, internal APIs) | Employees sign in once with their work account (SSO via Entra ID) | Auth Code + PKCE, OBO |
| **Microsoft 365 integrations** (Teams app, Outlook add-in) | App gets a token for **Microsoft Graph** (`Mail.Read`, `Files.Read`) | Auth Code / OBO / Client Credentials |
| **Third-party integrations** (Zoom adding meetings to Google Calendar) | "Allow Zoom to manage your calendar?" consent screen | Auth Code |
| **Microservices inside a company** | Service A calls Service B with its own Entra identity | Client Credentials / Managed Identity |
| **CLIs and smart TVs** (`az login`, Netflix on TV) | Browser login or "enter this code on your phone" | Auth Code / Device Code |

---

## 14. Common Mistakes and Best Practices

| ❌ Mistake | ✅ Do this instead |
|---|---|
| Sending the **ID token** to your API | Send the **access token**; ID tokens are for the client |
| Not validating **audience** | Always check `aud`, otherwise a token issued for another API would work on yours |
| Using the **Implicit** or **Password (ROPC)** flow | Use **Authorization Code + PKCE** |
| Putting a **client secret in a SPA or mobile app** | Public clients have no secret; use PKCE. Secrets only on servers |
| Client secrets in `appsettings.json` / Git | **Key Vault**, certificates, or better **Managed Identity** |
| Long-lived access tokens (days) | Keep them short (≈1 h) and use refresh tokens |
| Storing tokens in `localStorage` in a SPA | Let MSAL.js manage them (session storage / memory), or use a **Backend-for-Frontend (BFF)** with cookies |
| Using `email` / `name` as the user's key | Use `oid` (+ `tid`). Emails can change |
| Forwarding the user's token to another API | Use **On-Behalf-Of** to get a token for that API |
| Checking only `[Authorize]` | Also check **scopes** (`scp`) and **roles** per endpoint |
| Writing your own login + JWT signing for many apps | Use a provider (Entra ID, Auth0, Okta, Keycloak, Duende) |

---

## 15. Try It Yourself: A Small Hands-On Project

It takes an evening with a free Azure account (a free Entra ID tenant comes with it).

1. **Register the API** → *App registrations* → New → `Orders API`. *Expose an API* → `api://orders-api` → scope `Orders.Read`. *App roles* → `Orders.Read.All` (Applications) and `Orders.Admin` (Users/Groups).
2. **Build the API** from [Example 1](#example-1-protect-a-web-api-with-entra-id).
3. **Register and build the Angular app** following [section 11](#11-step-by-step-entra-id-in-an-angular-net-api-and-database-app). Sign in and call `/api/orders`.
4. **Register a console client** with a client secret, grant it `Orders.Read.All` (admin consent), and call `/daily` using [Example 2](#example-2-background-service-calling-the-api-client-credentials).
5. Paste both tokens into **jwt.ms**: the Angular one has `scp`, the console one has `roles`.
6. **Break it on purpose:** remove the `Authorization` header → `401`; change the API's `Audience` → `401`; remove the role → `403`.
7. **Extra:** add the `Users` table with `EntraObjectId` and watch your row get created on first sign-in.

---

## 16. Interview Questions

### Q1. What is OAuth 2.0?

> **Answer:** An open **authorization** framework that lets a client application get **limited, delegated access** to a protected resource (an API) on behalf of a user or itself, using **access tokens** issued by a trusted **authorization server**, without the client ever seeing the user's password.

---

### Q2. What are the four roles in OAuth?

| Role | Example |
|---|---|
| Resource Owner | The user |
| Client | React app, MVC web app, mobile app, background job |
| Authorization Server | Microsoft Entra ID |
| Resource Server | Orders API, Microsoft Graph |

---

### Q3. If we already have JWT, why do we need OAuth?

> **Answer:** They solve different things. **JWT is a token format**: a signed JSON that an API can verify on its own. **OAuth is the protocol** for **how** a client obtains a token from a trusted server: login without sharing the password, consent and scopes, different flows for web/mobile/daemon apps, refresh and revocation, SSO across apps, and key discovery. JWT alone has none of that. In Entra ID, OAuth is the process and the tokens it issues are JWTs. OAuth tokens don't even have to be JWTs; they can be opaque strings.

---

### Q4. What is the difference between OAuth 2.0 and OpenID Connect?

> **Answer:** OAuth 2.0 is for **authorization** (access tokens to call APIs). OpenID Connect is a layer on top of OAuth for **authentication**: it adds the `openid` scope, the **ID token** (who the user is), the `/userinfo` endpoint and a standard discovery document. "Sign in with Microsoft" is OIDC; calling Graph with the resulting access token is OAuth.

---

### Q5. Access token vs ID token vs refresh token?

| Token | For | Contains | Lifetime |
|---|---|---|---|
| Access token | The **API** | Audience, scopes/roles, user/app IDs | Short (~1 h) |
| ID token | The **client** | User identity (name, email, oid) | Short |
| Refresh token | The **authorization server** | Opaque to apps | Long (hours to days/months), can be revoked |

---

### Q6. Which OAuth flow would you use for an ASP.NET Core web app, a React SPA, and a background job?

> **Answer:** Web app: **Authorization Code** (with a client secret or certificate, plus PKCE). React SPA: **Authorization Code + PKCE** without a secret (MSAL.js). Background job: **Client Credentials**, or **Managed Identity** when it runs in Azure.

---

### Q7. What is PKCE and why is it needed?

> **Answer:** *Proof Key for Code Exchange.* The client creates a random `code_verifier`, sends its hash (`code_challenge`) with the authorize request, and later sends the original `code_verifier` when exchanging the code. If an attacker steals the authorization code, they can't use it without the verifier. It's required for SPAs and mobile apps (which can't keep secrets) and recommended for all clients.

---

### Q8. Why is the Implicit flow no longer recommended?

> **Answer:** It returned tokens directly in the browser URL fragment, where they could leak through browser history, logs or referrer headers, and it had no refresh tokens or code-exchange protection. Authorization Code + PKCE gives SPAs the same capability more safely.

---

### Q9. What is Microsoft Entra ID?

> **Answer:** Microsoft's cloud identity and access management service, formerly called **Azure Active Directory (Azure AD)**. It stores users, groups and app registrations for a tenant, and acts as the **OAuth 2.0 authorization server and OpenID Connect provider** for Microsoft 365, Azure and your own apps. It also provides MFA, Conditional Access and SSO.

---

### Q10. What is an app registration, and what do you get from it?

> **Answer:** The definition of your application in Entra ID. You get a **Client ID** and use the **Tenant ID**. You configure redirect URIs, client secrets or certificates, the API's **Application ID URI** and **scopes** (Expose an API), **app roles**, and the **API permissions** the client needs. Usually you register the API and each client separately.

---

### Q11. Scopes vs app roles in Entra ID?

> **Answer:** **Scopes** (`scp` claim) are delegated permissions: the app acts for a signed-in user within what the user consented to. **App roles** (`roles` claim) are assigned by an admin to users, groups or applications. Client-credential (daemon) tokens only have roles, never scopes.

---

### Q12. How does an ASP.NET Core API validate an Entra ID token?

> **Answer:** With `AddMicrosoftIdentityWebApi` (or `AddJwtBearer` with an `Authority`), the API downloads Entra ID's OIDC metadata and **public signing keys** (JWKS). For each request it checks the **signature**, **issuer**, **audience** and **expiry**, then `[RequiredScope]` / `[Authorize(Roles=...)]` check `scp` and `roles`. No shared secret is needed.

---

### Q13. What is the On-Behalf-Of flow?

> **Answer:** A middle-tier API that received a user's access token exchanges it at Entra ID for a **new** token, for a downstream API (e.g., Microsoft Graph), for the **same user**. You must not forward the original token, because its audience is your API, not the downstream one.

---

### Q14. What does `.default` mean in a scope like `api://orders-api/.default`?

> **Answer:** "Give me all the permissions already granted to this app for this resource." It's required in the client credentials flow, where there's no user to consent to individual scopes. The granted application permissions appear in the token's `roles` claim.

---

### Q15. 401 vs 403?

> **Answer:** **401 Unauthorized**: no token, or the token is invalid (bad signature, wrong audience, expired). **403 Forbidden**: the token is valid, but it doesn't have the required scope or role.

---

### Q16. How do you revoke access if an access token is a self-contained JWT?

> **Answer:** You can't "un-sign" a JWT, so access tokens are kept **short-lived**. Revocation happens at the authorization server: disable the user, revoke their sessions/refresh tokens, or remove the app's consent. No new access tokens are issued, and existing ones expire soon. Entra ID also supports **Continuous Access Evaluation (CAE)**, which lets services like Exchange and SharePoint reject tokens almost immediately after critical events.

---

### Q17. Where should a client secret be stored?

> **Answer:** Never in source code, a SPA or a mobile app. Store it in **Azure Key Vault** (or use a **certificate**), and in Azure prefer a **Managed Identity** so there's no secret at all. Secrets also need rotation before they expire.

---

### Q18. Describe an end-to-end OAuth setup with Entra ID that you would build.

> **Answer (example structure):** "Two app registrations: the **Orders API** exposes `api://orders-api` with the `Orders.Read` scope and `Orders.Admin` / `Orders.Read.All` app roles; the **React portal** is a SPA client using MSAL.js with Authorization Code + PKCE. The .NET API uses Microsoft.Identity.Web to validate tokens and `[RequiredScope]` / role policies per endpoint. It calls Microsoft Graph with On-Behalf-Of to get the user's manager. A nightly Azure Function uses its **managed identity** (client credentials) with the `Orders.Read.All` role. Secrets live in Key Vault; MFA is enforced through Conditional Access."
>
> Only describe parts you have actually built. Section 15 is a quick way to build them.

---

### Q19. Name some OAuth / OpenID Connect providers.

> **Answer:** Hosted: **Microsoft Entra ID** (employees), **Entra External ID / Azure AD B2C** (customers), **Google**, **Apple**, **GitHub**, **Auth0**, **Okta**, **AWS Cognito**. Self-hosted: **Keycloak**, **Duende IdentityServer**, **OpenIddict**.

---

### Q20. My app has its own Users table with passwords. If I switch to Entra ID, does Entra ID need access to my database?

> **Answer:** No. Entra ID never connects to your database. The **passwords move to Entra ID**, which becomes the only place that checks them (plus MFA). Your database keeps the app data (profile, history, roles specific to your app) and stores the user's **`oid` + `tid`** from the token to link the Entra user to your own `Users` row. If the passwords must stay in your database, run your own OAuth server instead (Duende IdentityServer, OpenIddict or Keycloak).

---

### Q21. How do you migrate existing users with passwords to Entra ID?

> **Answer:** You can't copy password hashes into Entra ID. Options: for employees, link their existing Entra account to the old row on first sign-in; for customers, ask them to reset/re-register in Entra External ID, use just-in-time migration (the provider verifies the old password once against your legacy API), or run both logins side by side for a while. Avoid blindly auto-linking accounts by unverified email.

---

### Q22. What is MFA, and who implements it when you use Entra ID?

> **Answer:** **Multi-Factor Authentication** requires two or more different proofs: something you **know** (password), something you **have** (phone / Authenticator app / hardware key) and something you **are** (fingerprint, face). A stolen password alone is then not enough. With Entra ID, MFA is **turned on by an admin** (security defaults or Conditional Access) and enforced on Entra ID's login page, so the application code doesn't change.

---

### Q23. What is the difference between Tenant ID and Client ID?

> **Answer:** The **Tenant ID** identifies your **organization's directory** in Entra ID (all its users, groups and apps). The **Client ID** (Application ID) identifies **one app registration** inside that tenant. One tenant has many client IDs: for example the Angular SPA has one and the .NET API has another. Both are GUIDs and are not secrets.

| | Tenant ID | Client ID |
|---|---|---|
| Identifies | The organization | One application |
| How many | One per organization | One per app registration |
| Used in | The authority URL `login.microsoftonline.com/<tenant-id>` | MSAL / API config, and the `aud` / `azp` claims |

---

### Q24. What is the audience (`aud`) claim and why must an API check it?

> **Answer:** `aud` says **which API the token was issued for** (e.g. `api://orders-api` or the API's client ID). The API must accept only tokens whose `aud` is itself. Otherwise a genuine token issued for a different service (say Microsoft Graph) could be replayed against your API. A wrong audience means **401**.

---

### Q25. What changes in Angular, the .NET API and the database to add Entra ID login?

> **Answer:**
>
> | Layer | Change |
> |---|---|
> | Entra ID | Register the API (expose a scope, optional app roles) and the SPA (redirect URI, API permission, no secret) |
> | Angular | Add MSAL: configure client ID + tenant authority, protect routes with `MsalGuard`, attach tokens with `MsalInterceptor`, replace the login form with `loginRedirect()` |
> | .NET API | Add Microsoft.Identity.Web to validate tokens, `[Authorize]` / scopes / roles, CORS, remove the `/login` endpoint |
> | Database | Drop password columns, add `EntraObjectId` (the `oid` claim) and create the user row on first call |
>
> The password and MFA move to Entra ID; the database keeps only app data linked by `oid`.

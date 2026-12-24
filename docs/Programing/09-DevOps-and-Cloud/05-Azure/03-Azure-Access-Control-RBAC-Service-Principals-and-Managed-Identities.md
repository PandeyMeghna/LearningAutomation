# Azure Access Control: RBAC, Service Principals and Managed Identities

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Azure RBAC: Roles, Scopes and Assignments](#1-azure-rbac-roles-scopes-and-assignments)
- [2. Control Plane vs Data Plane Roles](#2-control-plane-vs-data-plane-roles)
- [3. Service Principals for Non-Human Access](#3-service-principals-for-non-human-access)
- [4. Managed Identities: System-Assigned vs User-Assigned](#4-managed-identities-system-assigned-vs-user-assigned)
- [5. Azure.Identity and DefaultAzureCredential in .NET](#5-azureidentity-and-defaultazurecredential-in-net)
- [6. Workload Identity Federation](#6-workload-identity-federation)
- [7. Least Privilege, PIM and Access Reviews](#7-least-privilege-pim-and-access-reviews)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The previous note covered how **users and apps sign in** with Entra ID. This note covers how Azure decides **what an identity may do to Azure resources** - with **Azure role-based access control (RBAC)** - and how your .NET code running in Azure can access Key Vault, Storage, SQL or Service Bus **without any password or connection-string secret**, using **managed identities** and the `Azure.Identity` library.

This is one of the most important topics for production: the majority of real-world cloud breaches involve leaked credentials or excessive permissions. "Passwordless + least privilege" is the modern Azure standard.

> **Remember:** RBAC = **who** (security principal) + **what** (role definition) + **where** (scope). Apps in Azure should authenticate with a **managed identity** through `DefaultAzureCredential` (or `ManagedIdentityCredential`) and get only the **data-plane roles** they need.

**Before you read this:** [01 - Fundamentals](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md) (hierarchy, control vs data plane), [02 - Entra ID and OAuth](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md).

---

## 1. Azure RBAC: Roles, Scopes and Assignments

### 🧭 In a Nutshell

**Azure RBAC** controls access to Azure resources. A **role assignment** connects three things:

| Part | Meaning | Example |
|---|---|---|
| **Security principal** (who) | User, group, service principal or managed identity | `grp-cps-devs`, managed identity of `app-cps-api-prod` |
| **Role definition** (what) | A set of allowed actions | `Reader`, `Contributor`, `Key Vault Secrets User` |
| **Scope** (where) | Management group, subscription, resource group or single resource | `/subscriptions/.../resourceGroups/rg-cps-prod-weu` |

### 🎯 Why Do We Need It?

Without fine-grained roles, everyone would be an admin. RBAC lets developers read production logs without being able to delete the database, and lets the API read secrets without being able to change them.

### 🌍 Real-Life Analogy

An office **keycard system**: the person (principal) gets a card profile (role: "cleaner" opens all doors after 6 p.m. but not the safe) for a specific building or floor (scope). Access to a floor includes every room on it (inheritance).

### ⚙️ How It Actually Works

```mermaid
flowchart TD
    MG[Management group] --> SUB[Subscription]
    SUB --> RG[Resource group rg-cps-prod-weu]
    RG --> KV[Key Vault kv-cps-prod]
    RG --> ST[Storage stcpsdocsprod]
    A1["Reader on Subscription<br/>(grp-cps-devs)"] -.inherits to.-> RG
    A2["Key Vault Secrets User on KV<br/>(MI of app-cps-api)"] -.-> KV
    A3["Storage Blob Data Contributor on ST<br/>(MI of app-cps-api)"] -.-> ST
```

- **Role definitions** list `Actions` / `NotActions` (control plane) and `DataActions` / `NotDataActions` (data plane), e.g. `Microsoft.KeyVault/vaults/secrets/getSecret/action`.
- **Built-in roles you must know:**

| Role | Can do |
|---|---|
| **Owner** | Everything, including granting access |
| **Contributor** | Create/manage all resources, **cannot** grant access |
| **Reader** | View resources (control plane), cannot change |
| **User Access Administrator** | Manage access only |
| **Role Based Access Control Administrator** | Manage role assignments, can be restricted with conditions to specific roles |

- **Assignments are additive:** effective permissions = union of all assignments at the resource and its parents. A **deny assignment** (created by Azure, e.g. by deployment stacks or managed apps) blocks actions even if a role allows them.
- **Evaluation:** ARM checks your token's identity against assignments on every control-plane call; data-plane services check data actions.
- **Propagation delay:** new assignments usually apply within minutes but can take longer; also, a token already issued may need refreshing. Many "403 right after deployment" errors are this delay.
- **Custom roles** are possible when built-in roles don't fit; prefer built-in roles where possible.
- **ABAC conditions** can refine some assignments (e.g. Storage Blob Data Reader only for blobs with tag `project=cps`).

### 🏭 Real Production Example

CPS production RBAC matrix (assigned to **groups and managed identities**, never individuals):

| Principal | Role | Scope |
|---|---|---|
| `grp-cps-devs` | Reader | `sub-cps-prod` |
| `grp-cps-devs` | Monitoring Reader + Log Analytics Reader | `rg-cps-prod-weu` |
| `grp-cps-oncall` | Contributor (**PIM-eligible**, 4h) | `rg-cps-prod-weu` |
| Pipeline identity `id-cps-deploy-prod` | Contributor | `rg-cps-prod-weu` |
| Pipeline identity | Role Based Access Control Administrator (condition: only data roles listed) | `rg-cps-prod-weu` |
| MI `app-cps-api-prod` | Key Vault Secrets User, Storage Blob Data Contributor, Azure Service Bus Data Sender | specific resources |
| MI `func-cps-processor-prod` | Azure Service Bus Data Receiver, Storage Blob Data Reader | specific resources |

**Failure example:** an engineer granted the API's identity **Contributor** on the RG "to fix a 403 quickly". A later security review flagged it: if the API were compromised, an attacker could delete the whole environment. Fix: replace with the precise data-plane roles.

### 💻 Practical Implementation

```bash
# Who has access to the resource group?
az role assignment list -g rg-cps-prod-weu --include-inherited -o table

# Grant a group Reader at subscription scope
az role assignment create --assignee-object-id <group-object-id> --assignee-principal-type Group \
  --role "Reader" --scope /subscriptions/<sub-id>

# Inspect a role's permissions
az role definition list --name "Key Vault Secrets User" --query "[0].permissions" -o json
```

### 🔑 Key Takeaways

- Assignment = principal + role + scope; permissions inherit down and add up.
- Assign to **groups and identities**, at the **narrowest scope**.

---

## 2. Control Plane vs Data Plane Roles

### 🧭 In a Nutshell

- **Control-plane roles** (Owner, Contributor, Reader, "Storage Account Contributor") let you **manage** the resource through ARM.
- **Data-plane roles** ("Storage Blob Data Reader", "Key Vault Secrets User", "Azure Service Bus Data Sender", "Cosmos DB Built-in Data Contributor") let you **use** the data inside it.

### 🎯 Why Do We Need It?

Separation of duties: the platform team manages infrastructure without reading confidential documents; the app reads documents without being able to delete the storage account.

### ⚙️ How It Actually Works

| Service | Control-plane example | Data-plane role examples |
|---|---|---|
| Storage | Storage Account Contributor | Storage Blob Data Reader/Contributor/Owner, Storage Queue Data Message Sender/Processor |
| Key Vault (RBAC mode) | Key Vault Contributor | Key Vault Secrets User, Secrets Officer, Crypto User, Certificates Officer, Administrator |
| Service Bus | Contributor | Azure Service Bus Data Sender / Receiver / Owner |
| Event Hubs | Contributor | Azure Event Hubs Data Sender / Receiver |
| App Configuration | Contributor | App Configuration Data Reader / Owner |
| Cosmos DB | DocumentDB Account Contributor | Cosmos DB Built-in Data Reader / Contributor (Cosmos-specific SQL role assignments) |
| Azure SQL | SQL Server Contributor | **Not RBAC** - you create a database user `FROM EXTERNAL PROVIDER` and grant SQL roles |

> **Gotcha:** "Contributor" on a storage account can **list the account keys** (a control-plane action) and thereby read everything. That's why disabling shared-key access (`allowSharedKeyAccess: false`) matters when you go passwordless.

### 🏭 Real Production Example

The CPS API's identity has **Storage Blob Data Contributor on the `case-documents` container only** (not on the whole account), and **Storage Queue Data Message Sender** on one queue. The storage account has **shared key access disabled**, so even Contributors can't use account keys to read documents.

### 🔑 Key Takeaways

- Managing ≠ using. Give apps **data-plane** roles; give humans control-plane roles only as needed.
- Azure SQL uses database users/roles mapped to Entra identities, not Azure RBAC, for data access.

---

## 3. Service Principals for Non-Human Access

### 🧭 In a Nutshell

A **service principal** is the identity of an **application** in a tenant (see app registrations in [note 02](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md)). It can receive RBAC roles like a user. It authenticates with a **secret**, **certificate**, or **federated credential**. Managed identities are a special kind of service principal where Azure manages the credential.

### 🎯 Why Do We Need It?

Automation (pipelines, scripts, external systems, apps hosted outside Azure) must not use a human's account: humans leave, use MFA, and have broader rights than needed.

### ⚙️ How It Actually Works

| Kind | Credential | Typical use |
|---|---|---|
| App registration + secret | Client secret (expires) | Legacy; avoid |
| App registration + certificate | X.509 cert | Apps outside Azure without federation support |
| App registration + federated credential | Token from GitHub / Azure DevOps / Kubernetes / other IdP | CI/CD, multi-cloud, AKS |
| **Managed identity** | Managed by Azure, invisible to you | Code running **in** Azure |

### 🏭 Real Production Example

An on-premises scanning system uploads paper documents into CPS Blob Storage. It can't use a managed identity (not in Azure), so it uses a service principal with a **certificate** from the corporate PKI, rotated yearly by automation, with only **Storage Blob Data Contributor** on the `scanned-inbox` container.

### 💻 Practical Implementation

```bash
# Create a service principal with a role at a narrow scope (certificate auto-created into Key Vault)
az ad sp create-for-rbac --name sp-cps-scanner \
  --role "Storage Blob Data Contributor" \
  --scopes /subscriptions/<sub>/resourceGroups/rg-cps-prod-weu/providers/Microsoft.Storage/storageAccounts/stcpsdocsprod/blobServices/default/containers/scanned-inbox \
  --create-cert --keyvault kv-cps-prod --cert sp-cps-scanner-cert
```

```csharp
// On-prem app authenticating with a certificate
var credential = new ClientCertificateCredential(tenantId, clientId, certificate);
var container = new BlobContainerClient(
    new Uri("https://stcpsdocsprod.blob.core.windows.net/scanned-inbox"), credential);
```

### 🔑 Key Takeaways

- Never use human accounts for automation. Service principal outside Azure; **managed identity** inside Azure.

---

## 4. Managed Identities: System-Assigned vs User-Assigned

### 🧭 In a Nutshell

A **managed identity (MI)** is an Entra ID identity that Azure creates and manages **for an Azure resource**. Your code asks the local Azure platform for a token, and Azure handles credentials, rotation and storage. **No secret ever appears in your code or configuration.**

| | System-assigned | User-assigned |
|---|---|---|
| Created | As part of the resource (toggle "Identity: On") | As a standalone resource (`Microsoft.ManagedIdentity/userAssignedIdentities`) |
| Lifecycle | Deleted with the resource | Independent; survives resource deletion |
| Sharing | One resource only | Can be attached to many resources |
| Best for | Simple, single-resource access | Pre-granting roles before deployment, shared identity across scaled/blue-green resources, AKS workload identity |

### 🎯 Why Do We Need It?

Connection strings and keys are the #1 source of cloud secret leaks (committed to git, pasted into tickets, never rotated). Managed identity removes the secret entirely.

### 🌍 Real-Life Analogy

Instead of giving each employee a physical key they could copy or lose (a secret), the building **recognizes the employee's face** at the door (platform-verified identity). Nothing to steal, nothing to rotate.

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant Code as .NET code in App Service
    participant IMDS as Local identity endpoint (IDENTITY_ENDPOINT / IMDS 169.254.169.254)
    participant Entra as Entra ID
    participant KV as Key Vault
    Code->>IMDS: GET token for https://vault.azure.net (with platform header)
    IMDS->>Entra: Request token using platform-held credential
    Entra-->>IMDS: Access token for the MI
    IMDS-->>Code: Access token (cached)
    Code->>KV: GET /secrets/x  Bearer token
    KV->>KV: Check RBAC: MI has Key Vault Secrets User?
    KV-->>Code: Secret value
```

- On VMs the endpoint is the **Instance Metadata Service (IMDS)** at `169.254.169.254`; on App Service/Functions/Container Apps it's exposed through `IDENTITY_ENDPOINT` + `IDENTITY_HEADER` environment variables. You never call these yourself - `Azure.Identity` does.
- Tokens are cached by the platform and SDK. A token can be valid for up to ~24 hours, so **RBAC changes may take time to take effect** for an already-running app (restart can help when testing).
- The MI has an **object (principal) ID** (used for role assignments) and a **client ID** (used to select a specific user-assigned identity in code).

### 🏭 Real Production Example

CPS uses **user-assigned** identities created by the platform Bicep before the apps:

- `id-cps-api-prod` → attached to App Service (all slots) - has Key Vault Secrets User, Blob Data Contributor, Service Bus Data Sender, SQL `db_datareader`/`db_datawriter`.
- `id-cps-processor-prod` → attached to the Function App - Service Bus Data Receiver, Cosmos DB data contributor, Blob Data Reader.

Why user-assigned? Roles can be granted **before** the app exists (no chicken-and-egg in IaC), the identity survives app re-creation, and deployment slots/blue-green copies share the same permissions.

**Failure example:** after enabling a **user-assigned** identity, the app still failed with `ManagedIdentityCredential authentication unavailable... multiple identities`. The app had both a system- and user-assigned identity and the code didn't specify which. Fix: set `AZURE_CLIENT_ID` (or `ManagedIdentityClientId`) to the user-assigned identity's client ID.

### 💻 Practical Implementation

```bash
# Create a user-assigned identity and attach it to a web app
az identity create -g rg-cps-prod-weu -n id-cps-api-prod
ID_RES=$(az identity show -g rg-cps-prod-weu -n id-cps-api-prod --query id -o tsv)
ID_PRINCIPAL=$(az identity show -g rg-cps-prod-weu -n id-cps-api-prod --query principalId -o tsv)
ID_CLIENT=$(az identity show -g rg-cps-prod-weu -n id-cps-api-prod --query clientId -o tsv)
az webapp identity assign -g rg-cps-prod-weu -n app-cps-api-prod --identities $ID_RES
az webapp config appsettings set -g rg-cps-prod-weu -n app-cps-api-prod --settings AZURE_CLIENT_ID=$ID_CLIENT

# Grant data-plane role on a single Key Vault
az role assignment create --assignee-object-id $ID_PRINCIPAL --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" --scope $(az keyvault show -n kv-cps-prod --query id -o tsv)
```

**Azure SQL** - create a contained database user for the identity (run in the database as an Entra admin):

```sql
CREATE USER [id-cps-api-prod] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [id-cps-api-prod];
ALTER ROLE db_datawriter ADD MEMBER [id-cps-api-prod];
```

### ⚖️ Comparisons

| Option | Secret to manage? | Works outside Azure? | Rotation |
|---|---|---|---|
| Connection string / account key | Yes | Yes | Manual, risky |
| Service principal + secret | Yes | Yes | Manual, expires |
| Service principal + certificate | Yes (cert) | Yes | Semi-automatic |
| Federated credential | No | Yes (with supported IdP) | N/A |
| **Managed identity** | **No** | No (Azure-hosted only; Azure Arc for hybrid servers) | Automatic |

### 🔑 Key Takeaways

- Managed identity = **no secrets** for Azure-hosted code.
- Use **user-assigned** for production IaC; set `AZURE_CLIENT_ID` when multiple identities exist.

---

## 5. Azure.Identity and DefaultAzureCredential in .NET

### 🧭 In a Nutshell

`Azure.Identity` is the .NET library that obtains Entra tokens for all Azure SDK clients. All modern Azure SDKs (`BlobServiceClient`, `SecretClient`, `ServiceBusClient`, `CosmosClient`, Microsoft.Data.SqlClient with `Active Directory Default`) accept a `TokenCredential`.

`DefaultAzureCredential` tries a **chain** of credentials in order until one works:

1. **Environment** (`AZURE_CLIENT_ID` + `AZURE_TENANT_ID` + `AZURE_CLIENT_SECRET`/certificate)
2. **Workload Identity** (AKS federated tokens)
3. **Managed Identity**
4. Developer credentials: Visual Studio, Azure CLI (`az login`), Azure PowerShell, Azure Developer CLI, (optionally) interactive browser

(The exact order varies slightly by version - check the docs for your package version.)

### 🎯 Why Do We Need It?

The **same code** works on a developer laptop (uses your `az login` identity against dev resources) and in Azure (uses the managed identity) - no `if (isLocal)` branches and no secrets in `appsettings.json`.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    C[DefaultAzureCredential] --> E{Env vars?}
    E -- no --> W{Workload identity?}
    W -- no --> M{Managed identity endpoint?}
    M -- yes --> T[Token]
    M -- no --> V{Visual Studio / az login?}
    V -- yes --> T
    V -- no --> X[CredentialUnavailableException]
```

Production guidance:

- `DefaultAzureCredential` is ideal for development. In production, many teams use a **specific** credential (e.g. `ManagedIdentityCredential`) or exclude developer credentials, so startup is faster and behavior is deterministic. Newer `Azure.Identity` versions also support the `AZURE_TOKEN_CREDENTIALS` environment variable (e.g. `prod` or `dev`) to restrict the chain.
- Create **one credential instance** and reuse it (it caches tokens). Register SDK clients as **singletons**.

### 🏭 Real Production Example

The CPS API registers all Azure clients once with `Microsoft.Extensions.Azure`. Locally, developers are in `grp-cps-devs`, which has data roles on **dev** resources only; in Azure, the user-assigned MI is used.

**Troubleshooting:** set the log level of `Azure.Identity` to `Information`/`Verbose`; the `CredentialUnavailableException`/`AuthenticationFailedException` message lists every credential tried and why each failed.

### 💻 Practical Implementation

**Simple:**

```csharp
// dotnet add package Azure.Identity
// dotnet add package Azure.Security.KeyVault.Secrets
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var client = new SecretClient(new Uri("https://kv-cps-dev.vault.azure.net/"), new DefaultAzureCredential());
KeyVaultSecret secret = await client.GetSecretAsync("PartnerApiKey");
Console.WriteLine(secret.Name);   // Output: PartnerApiKey  (never print the Value)
```

**Production - register clients with DI and a deterministic credential:**

```csharp
// dotnet add package Microsoft.Extensions.Azure
using Azure.Core;
using Azure.Identity;
using Microsoft.Extensions.Azure;

var builder = WebApplication.CreateBuilder(args);

TokenCredential credential = builder.Environment.IsDevelopment()
    ? new DefaultAzureCredential()                                     // az login / Visual Studio
    : new ManagedIdentityCredential(
          ManagedIdentityId.FromUserAssignedClientId(builder.Configuration["AZURE_CLIENT_ID"]!));

builder.Services.AddAzureClients(clients =>
{
    clients.UseCredential(credential);
    clients.AddBlobServiceClient(new Uri(builder.Configuration["Storage:BlobEndpoint"]!));
    clients.AddSecretClient(new Uri(builder.Configuration["KeyVault:Uri"]!));
    clients.AddServiceBusClientWithNamespace(builder.Configuration["ServiceBus:Namespace"]!); // sb-cps-prod.servicebus.windows.net
});
```

**Azure SQL with managed identity (no password):**

```text
Server=tcp:sql-cps-prod-weu.database.windows.net,1433;Database=sqldb-cps-cases;
Authentication=Active Directory Default;Encrypt=True;User Id=<user-assigned-client-id>;
```

`Microsoft.Data.SqlClient` uses `DefaultAzureCredential` internally for `Active Directory Default`; with a user-assigned identity use `Authentication=Active Directory Managed Identity;User Id=<client-id>` in production.

### ⚠️ Common Mistakes

- Creating `new DefaultAzureCredential()` per request - slow, re-runs the chain.
- Developer logged into the wrong tenant in Visual Studio → `AADSTS` tenant mismatch; set `TenantId` in `DefaultAzureCredentialOptions` or `az login --tenant`.
- Forgetting the developer needs data-plane roles too - Owner on the subscription doesn't grant blob read.

### 🔑 Key Takeaways

- One `TokenCredential`, singleton SDK clients, no secrets.
- `DefaultAzureCredential` for dev; deterministic `ManagedIdentityCredential` (or restricted chain) for prod.

---

## 6. Workload Identity Federation

### 🧭 In a Nutshell

**Workload identity federation** lets an external system that already issues identity tokens (GitHub Actions, Azure DevOps, Kubernetes, another cloud) exchange **its** token for an Entra ID token - no Azure secret stored anywhere. You configure a **federated identity credential** on an app registration or user-assigned managed identity that says "trust tokens from issuer X with subject Y".

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant P as Azure DevOps pipeline / GitHub Actions
    participant E as Entra ID
    participant ARM as Azure
    P->>P: Platform issues OIDC token (sub = repo:contoso/cps:environment:prod)
    P->>E: Exchange token (client assertion) for Azure token
    E->>E: Matches federated credential (issuer + subject + audience)?
    E-->>P: Access token for the identity
    P->>ARM: Deploy
```

### 🏭 Real Production Example

- **Azure DevOps service connections** for CPS use "Workload identity federation" - no service principal secret that expires every year.
- **AKS:** pods in namespace `cps` with service account `cps-api` use **Microsoft Entra Workload ID** federated to `id-cps-api-prod` ([note 08](08-Azure-Containers-Container-Apps-ACR-and-AKS.md)).

```bash
az identity federated-credential create -g rg-cps-prod-weu --identity-name id-cps-deploy-prod \
  --name github-prod --issuer https://token.actions.githubusercontent.com \
  --subject repo:contoso/cps:environment:prod --audiences api://AzureADTokenExchange
```

### 🔑 Key Takeaways

- Federation removes secrets for **pipelines, Kubernetes and multi-cloud** workloads.

---

## 7. Least Privilege, PIM and Access Reviews

### 🧭 In a Nutshell

- **Least privilege:** give the minimum permissions, at the narrowest scope, for the shortest time.
- **PIM (Privileged Identity Management):** makes roles **eligible** rather than permanent; users activate them just-in-time with justification/approval, for a limited duration.
- **Access reviews:** periodic checks where owners confirm who still needs access.

### 🏭 Real Production Example

During an incident, the on-call engineer activates "Contributor on rg-cps-prod-weu" in PIM for 2 hours with the incident number, restarts the app, and the elevation expires automatically. Every activation is audited. Quarterly access reviews remove people who changed teams.

### 🔑 Key Takeaways

- Standing admin access is a risk. Use PIM for humans, managed identities with data roles for apps.

---

## Where It's Used in Real Projects

**Bicep: user-assigned identity + Key Vault role assignment (idempotent, deterministic GUID name)**

```bicep
resource apiIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'id-cps-api-${env}'
  location: location
}

resource kv 'Microsoft.KeyVault/vaults@2023-07-01' existing = {
  name: 'kv-cps-${env}'
}

var keyVaultSecretsUser = '4633458b-17de-408a-b874-0445c86b69e6' // built-in role definition ID

resource kvSecretsUser 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(kv.id, apiIdentity.id, keyVaultSecretsUser)  // same inputs → same name → idempotent
  scope: kv
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', keyVaultSecretsUser)
    principalId: apiIdentity.properties.principalId
    principalType: 'ServicePrincipal'  // avoids replication-delay errors for new identities
  }
}
```

**Diagnosing a 403 from Key Vault in production**

1. Read the error: `Caller is not authorized to perform action on resource. Action: 'Microsoft.KeyVault/vaults/secrets/getSecret/action'... Caller: appid=...;oid=<principal-id>`.
2. Confirm which identity is calling (`oid`) - is it the user-assigned or system-assigned one?
3. `az role assignment list --assignee <oid> --all -o table` - is the data role there, on the right scope?
4. Is the vault in **RBAC** mode or legacy **access policy** mode? Roles don't apply in access-policy mode.
5. Wait for propagation / restart the app to refresh cached tokens.
6. If it's a network error instead (`403 ForbiddenByFirewall`), it's a firewall/private endpoint issue ([note 04](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md)).

---

## Which One Should I Use?

| Scenario | Identity |
|---|---|
| App in App Service/Functions/Container Apps accessing Azure services | Managed identity (user-assigned for production IaC) |
| Pod in AKS | Entra Workload ID (federated to user-assigned MI) |
| Pipeline deploying to Azure | Workload identity federation service connection |
| App outside Azure (on-prem) | Service principal + certificate (or Azure Arc + MI) |
| Developer locally | `az login` / Visual Studio via `DefaultAzureCredential`, dev-only data roles |
| Humans with prod admin needs | PIM-eligible roles via groups |

---

## Common Mistakes

**Over-permission**
- Giving apps Owner/Contributor instead of data-plane roles.
- Assigning roles at subscription scope when a single resource would do.

**Identity setup**
- Multiple identities on a resource without specifying `AZURE_CLIENT_ID`.
- Key Vault in access-policy mode while assigning RBAC roles (or vice versa).
- Forgetting Azure SQL needs `CREATE USER ... FROM EXTERNAL PROVIDER`.

**Secrets**
- Keeping storage account keys enabled after moving to Entra auth - anyone with Contributor can still list keys.
- Client secrets in pipeline variables instead of workload identity federation.

---

## Try It Yourself

**Exercise 1 (easy):** The CPS Function reads messages from Service Bus, reads blobs, and writes audit documents to Cosmos DB. List the minimal roles and scopes for its managed identity.

**Exercise 2 (medium):** A developer with **Owner** on the dev subscription runs the API locally and gets `403 AuthorizationPermissionMismatch` when reading a blob. Explain why and fix it.

**Exercise 3 (medium):** Explain why the CPS team chose a **user-assigned** identity over system-assigned for the API with deployment slots, and write the CLI to create the identity and grant it Service Bus Data Sender on the namespace.

### Answers

**1.** Azure Service Bus Data Receiver on the specific queue/subscription (or namespace); Storage Blob Data Reader on the `case-documents` container; Cosmos DB Built-in Data Contributor (Cosmos SQL role assignment) scoped to the audit database/container. No control-plane roles.

**2.** Owner is a control-plane role; reading blobs with Entra auth needs a **data-plane** role. Grant `Storage Blob Data Reader` (or Contributor) to the developer's group on the dev storage account, then `az login` again / wait a few minutes.

**3.** Slots and re-created apps share the same identity and permissions; roles can be assigned before the app exists in IaC; the identity survives app deletion.

```bash
az identity create -g rg-cps-prod-weu -n id-cps-api-prod
PID=$(az identity show -g rg-cps-prod-weu -n id-cps-api-prod --query principalId -o tsv)
SB_ID=$(az servicebus namespace show -g rg-cps-prod-weu -n sb-cps-prod-weu --query id -o tsv)
az role assignment create --assignee-object-id $PID --assignee-principal-type ServicePrincipal \
  --role "Azure Service Bus Data Sender" --scope $SB_ID
```

---

## Interview Questions

### Q1. ⭐ What is Azure RBAC and what are its three components?

> **Answer:** Azure RBAC is the authorization system for Azure resources. A role assignment combines a security principal (user, group, service principal, managed identity), a role definition (allowed actions/data actions) and a scope (management group, subscription, resource group, resource). Permissions are inherited downward and are additive.

---

### Q2. ⭐ What is a managed identity and what's the difference between system- and user-assigned?

> **Answer:** A managed identity is an Entra identity for an Azure resource whose credentials Azure manages, so code can get tokens without secrets. System-assigned is tied to one resource's lifecycle. User-assigned is a standalone resource that can be shared across resources, pre-granted roles and survives resource deletion.

---

### Q3. ⭐ How does `DefaultAzureCredential` work?

> **Answer:** It tries a chain of credentials - environment variables, workload identity, managed identity, then developer tools like Visual Studio and Azure CLI - and uses the first that succeeds. The same code works locally and in Azure. In production it's common to use a specific credential or restrict the chain for deterministic behavior, and to reuse one instance.

---

### Q4. ⭐ Why might an Owner get 403 when reading a blob?

> **Answer:** Owner is a control-plane role. Data access with Entra auth requires a data-plane role like Storage Blob Data Reader. Also check propagation delay, the scope of assignment and network/firewall rules.

---

### Q5. What is workload identity federation?

> **Answer:** A trust between Entra ID and an external OIDC issuer (GitHub, Azure DevOps, Kubernetes) configured as a federated credential with issuer, subject and audience. The workload exchanges its platform token for an Entra token, so no secret is stored.

---

### Q6. How does an app authenticate to Azure SQL without a password?

> **Answer:** Enable Entra authentication on the server, create a contained database user for the managed identity with `CREATE USER [name] FROM EXTERNAL PROVIDER`, grant database roles, and use `Authentication=Active Directory Managed Identity` (or Default) in the Microsoft.Data.SqlClient connection string.

---

### Q7. What is PIM and why use it?

> **Answer:** Privileged Identity Management provides just-in-time, time-bound, approved and audited activation of privileged Entra or Azure roles. It removes standing admin access, reducing the impact of compromised accounts.

---

Prev: [Entra ID, App Registrations, OAuth and JWT](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md) · Up: [Azure](README.md) · Next: [VNet, Subnets, NSG, DNS and Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md)

# Azure Governance and Security: Azure Policy, Defender for Cloud, Tags and Cost

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Governance Foundations: Landing Zones, Management Groups and Locks](#1-governance-foundations-landing-zones-management-groups-and-locks)
- [2. Azure Policy: Guardrails as Code](#2-azure-policy-guardrails-as-code)
- [3. Microsoft Defender for Cloud](#3-microsoft-defender-for-cloud)
- [4. Encryption, Data Protection and Security Baselines](#4-encryption-data-protection-and-security-baselines)
- [5. Tags and Cost Management](#5-tags-and-cost-management)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

In a company with dozens of teams creating Azure resources, someone must make sure that nobody deploys a public database, a VM in a non-approved country, or a resource without an owner - **without** becoming a bottleneck that approves every change by hand. That's **governance**: automated guardrails, continuous security assessment and cost control.

This note covers **landing zones** and **management groups**, **resource locks**, **Azure Policy** (rules that audit or block non-compliant resources), **Microsoft Defender for Cloud** (security posture and threat protection), encryption and data protection, and **tags + Cost Management** for cost visibility and control.

> **Remember:** **RBAC** controls *who* can act; **Azure Policy** controls *what* can be deployed (and how it must be configured); **Defender for Cloud** continuously checks *how secure* it is and detects threats; **Cost Management** shows *what it costs*. All are assigned high in the hierarchy so every new subscription inherits them.

**Before you read this:** [01 - Hierarchy and ARM](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md), [03 - RBAC](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [04 - Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md).

---

## 1. Governance Foundations: Landing Zones, Management Groups and Locks

### 🧭 In a Nutshell

- An **Azure landing zone** is a pre-configured, governed environment (subscriptions, networking, identity, policies, monitoring) that application teams deploy into. Microsoft's **Cloud Adoption Framework (CAF)** provides a reference architecture and IaC (Azure Verified Modules / ALZ accelerators).
- **Management groups** apply policies and RBAC to many subscriptions at once.
- **Resource locks** prevent accidental changes: **CanNotDelete** (can modify, cannot delete) or **ReadOnly** (cannot modify or delete). Locks apply to everyone, including Owners, until removed.

### 🎯 Why Do We Need It?

Without a landing zone, every team reinvents networking, logging and security - inconsistently. Locks stop the classic "deleted the production database by mistake" incident.

### 🌍 Real-Life Analogy

A landing zone is a **serviced industrial park**: roads, electricity, security gates and fire codes are already in place, so each company (application team) can build its factory quickly - but must follow the park rules.

### ⚙️ How It Actually Works

```mermaid
flowchart TD
    ROOT[Tenant root group] --> ORG[MG: Contoso]
    ORG --> PLAT[MG: Platform]
    ORG --> LZ[MG: Landing Zones]
    ORG --> SBX[MG: Sandbox]
    ORG --> DEC[MG: Decommissioned]
    PLAT --> CONN[sub-connectivity: hub, firewall, DNS]
    PLAT --> MGMT[sub-management: central Log Analytics]
    PLAT --> IDN[sub-identity]
    LZ --> CORP[MG: Corp - private only]
    LZ --> ONLINE[MG: Online - internet-facing allowed]
    CORP --> CPSP[sub-cps-prod]
    ONLINE --> PORTAL[sub-citizen-portal-prod]
```

- Policies on **Corp** deny public IPs and public PaaS access; policies on **Online** allow internet-facing apps but require WAF.
- **Locks gotchas:** a ReadOnly lock on a storage account blocks listing keys (a POST operation) and can break tools; a CanNotDelete lock on a resource group blocks deleting the group and its resources. Some deployments (e.g. App Service plan scale) can fail under ReadOnly.

### 🏭 Real Production Example

`rg-cps-data-prod-weu` (SQL, Storage, Cosmos, Key Vault) has a **CanNotDelete** lock. When an engineer accidentally targeted it with a Terraform `destroy`, ARM refused: `ScopeLocked`. Removing a lock requires `Microsoft.Authorization/locks/delete`, held only by the platform team via PIM.

```bash
az lock create -n lock-cps-data-nodelete -g rg-cps-data-prod-weu --lock-type CanNotDelete \
  --notes "Production data - remove only via change request"
```

### 🔑 Key Takeaways

- Landing zones give teams governed, ready-made environments. Management groups scale governance; locks protect critical resources.

---

## 2. Azure Policy: Guardrails as Code

### 🧭 In a Nutshell

**Azure Policy** evaluates resources against rules (**policy definitions**) during create/update **and** continuously afterwards, then applies an **effect**.

| Term | Meaning |
|---|---|
| **Policy definition** | A JSON rule: condition (`if`) + effect (`then`) |
| **Initiative (policy set)** | Group of definitions (e.g. "Microsoft cloud security benchmark", "ISO 27001") |
| **Assignment** | Applying a definition/initiative to a scope (MG, subscription, RG) with parameters |
| **Exemption** | Waiver for a specific resource/scope with expiry and justification |
| **Compliance** | Dashboard of compliant/non-compliant resources |
| **Remediation task** | Fixes existing resources for `DeployIfNotExists`/`Modify` policies |

**Effects:**

| Effect | What happens | Example |
|---|---|---|
| **Deny** | Request rejected (`RequestDisallowedByPolicy`) | Deny storage accounts with public network access |
| **Audit** | Allowed, flagged non-compliant | Audit VMs without backup |
| **Modify** | Changes properties/tags during deployment | Add `env` tag inherited from RG |
| **Append** | Adds fields | Add an IP rule |
| **DeployIfNotExists (DINE)** | Deploys a related resource after creation | Create diagnostic settings, private DNS records |
| **AuditIfNotExists** | Audits missing related resource | Audit SQL without auditing enabled |
| **DenyAction** | Blocks specific actions (e.g. delete) | Prevent deleting a resource with a tag |
| **Disabled** | Turns the rule off | Parameterized on/off |

### 🎯 Why Do We Need It?

To enforce standards **automatically and consistently** - locations, SKUs, tags, private networking, encryption, diagnostics - shifting compliance from manual reviews to code.

### 🌍 Real-Life Analogy

Azure Policy is **building codes enforced by the city**: you can't get a permit for a house without fire exits (Deny); inspectors flag older houses without smoke detectors (Audit); and some requirements are installed automatically, like a meter on every new house (DeployIfNotExists).

### ⚙️ How It Actually Works

```mermaid
sequenceDiagram
    participant Dev as Pipeline / user
    participant ARM as Azure Resource Manager
    participant POL as Azure Policy
    participant RP as Resource provider
    Dev->>ARM: PUT storage account (publicNetworkAccess: Enabled)
    ARM->>POL: Evaluate assigned policies
    POL-->>ARM: Deny: "Storage accounts should disable public network access"
    ARM-->>Dev: 403 RequestDisallowedByPolicy (policy name + assignment)
    Note over POL: Existing resources re-evaluated about every 24h → compliance view
```

Example custom definition - require a `costCenter` tag on resource groups:

```json
{
  "properties": {
    "displayName": "Require costCenter tag on resource groups",
    "mode": "All",
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "type", "equals": "Microsoft.Resources/subscriptions/resourceGroups" },
          { "field": "tags['costCenter']", "exists": "false" }
        ]
      },
      "then": { "effect": "deny" }
    }
  }
}
```

- `DeployIfNotExists`/`Modify` assignments need a **managed identity** with roles to perform the remediation.
- Rollout safely: assign with `enforcementMode: DoNotEnforce` (what-if style) or Audit first, review compliance, then switch to Deny.

### 🏭 Real Production Example

Policies inherited by `sub-cps-prod` from the **Corp** MG:

| Policy | Effect |
|---|---|
| Allowed locations: West Europe, North Europe | Deny |
| PaaS services must disable public network access (Storage, SQL, Key Vault, Cosmos, Service Bus, App Config) | Deny |
| Private endpoints → create DNS records in hub private DNS zones | DeployIfNotExists |
| Diagnostic settings to central Log Analytics for all supported resources | DeployIfNotExists |
| Require tags `app`, `env`, `owner`, `costCenter` on RGs; inherit to resources | Deny / Modify |
| Key Vaults must have purge protection | Deny |
| App Service: HTTPS only, minimum TLS 1.2, remote debugging off | Deny/Audit |
| Microsoft cloud security benchmark initiative | Audit |

**Failure (developer view):** the pipeline failed with `RequestDisallowedByPolicy` on the new Redis cache. The error included the policy assignment "Azure Cache for Redis should disable public network access". The fix was in the Bicep template - not a ticket to the platform team. That's the point: **fast feedback, self-service compliance**.

**Exemption example:** a temporary public endpoint for a partner migration test was approved with a 14-day **exemption** (category: Waiver), visible in compliance reports and auto-expiring.

### 💻 Practical Implementation

```bash
# Find built-in policies
az policy definition list --query "[?contains(displayName,'public network access')].{name:name, display:displayName}" -o table

# Assign a built-in policy (allowed locations) to a subscription
az policy assignment create -n allowed-locations --scope /subscriptions/<sub-id> \
  --policy e56962a6-4747-49cd-b67b-bf8b01975c4c \
  --params '{ "listOfAllowedLocations": { "value": ["westeurope","northeurope"] } }'

# Compliance summary
az policy state summarize --subscription <sub-id> --query "results.nonCompliantResources"
```

### 🔑 Key Takeaways

- Policy = automated guardrails (Deny/Audit/Modify/DINE) assigned at MG/subscription scope; roll out Audit → Deny; use exemptions with expiry.

---

## 3. Microsoft Defender for Cloud

### 🧭 In a Nutshell

**Microsoft Defender for Cloud** is Azure's **Cloud-Native Application Protection Platform (CNAPP)** with two halves:

- **Cloud Security Posture Management (CSPM):** continuously assesses resources against the **Microsoft cloud security benchmark (MCSB)** and other standards, produces **recommendations** and a **secure score**. Foundational CSPM is free; **Defender CSPM** (paid) adds attack-path analysis, cloud security explorer, agentless scanning, data-aware posture.
- **Cloud Workload Protection (CWP)** - paid **Defender plans** that detect threats: Defender for Servers, App Service, SQL, Storage (incl. **malware scanning** of uploaded blobs), Key Vault, Containers, Resource Manager, APIs, AI services.

### 🎯 Why Do We Need It?

Misconfigurations (public storage, missing MFA, exposed management ports) are the most common cause of cloud breaches. Defender finds them, prioritizes them, and alerts on active attacks (suspicious Key Vault access, SQL injection attempts, crypto-mining on containers).

### 🌍 Real-Life Analogy

CSPM is a **building inspector** checking every door, window and alarm daily and giving you a safety score. Workload protection is the **security guard with cameras** who calls you when someone actually tries to break in.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    RES[Azure resources + AWS/GCP + on-prem via Arc] --> CSPM[Posture assessment<br/>MCSB recommendations]
    CSPM --> SS[Secure score]
    CSPM --> AP[Attack paths - Defender CSPM]
    RES --> CWP[Defender plans: threat detection]
    CWP --> AL[Security alerts]
    AL --> SENT[Microsoft Sentinel SIEM / SOC]
    AL --> AG[Email / Logic App / ITSM]
```

- Recommendations link to remediation steps and often a "Fix" button or Azure Policy.
- **Microsoft Sentinel** (SIEM/SOAR) collects alerts and logs across the organization for the Security Operations Center.

### 🏭 Real Production Example

CPS enables: Defender CSPM, Defender for App Service, Defender for SQL, **Defender for Storage with malware scanning** on `stcpsdocsprodweu`, Defender for Key Vault, Defender for Resource Manager, Defender for Containers (ACR image scanning).

- **Malware scanning flow:** citizen uploads a PDF → Defender for Storage scans it on upload → result written as blob index tag (`Malware Scanning scan result = No threats found / Malicious`) and an Event Grid event → the CPS Function only moves "clean" documents to the case; malicious ones go to quarantine and the case worker is notified. (This replaced a self-hosted antivirus VM.)
- **Alert example:** "Access from a suspicious IP to Key Vault" → security team investigates; it was a developer's personal VPN. The team still tightened Key Vault to private endpoint only.
- **Secure score** reviewed monthly; target ≥ 85%.

### 🔑 Key Takeaways

- Defender for Cloud = posture (recommendations, secure score, attack paths) + threat protection (Defender plans). Feed alerts to Sentinel/SOC.

---

## 4. Encryption, Data Protection and Security Baselines

### 🧭 In a Nutshell

| Layer | Azure default | Stronger option |
|---|---|---|
| **Encryption at rest** | All Azure Storage, SQL, Cosmos, disks encrypted with **Microsoft-managed keys** (AES-256) | **Customer-managed keys (CMK)** in Key Vault/Managed HSM; double encryption; confidential computing |
| **Encryption in transit** | TLS for service endpoints | Enforce TLS 1.2+, HTTPS-only, disable non-TLS ports (Redis 6379), end-to-end TLS through gateways |
| **Database data** | Transparent Data Encryption (TDE) for Azure SQL | TDE with CMK; **Always Encrypted** for column-level protection from DBAs |
| **Backup** | Service-specific backups | Immutable backups, soft delete, Azure Backup vaults with multi-user authorization |
| **Data discovery** | - | Microsoft Purview: data classification, sensitivity labels, lineage |

**Zero Trust** principles: verify explicitly (strong identity), least privilege, assume breach (segment, encrypt, monitor).

### 🏭 Real Production Example

CPS handles personal data (GDPR): Storage and SQL use **CMK** from `kv-cps-prod-weu` (key rotation policy yearly, purge protection on); the `NationalId` column uses **Always Encrypted** (only the API's identity can decrypt via the column master key in Key Vault); all services TLS 1.2+; blob **soft delete** (14 days) + **versioning**; SQL long-term retention backups for 7 years (legal requirement).

**Risk of CMK:** if the key is deleted/disabled or the storage identity loses access, **data becomes inaccessible** - which is exactly why purge protection, locks and alerting on key access failures are mandatory.

### 🔑 Key Takeaways

- Azure encrypts at rest and in transit by default; use CMK and Always Encrypted when compliance requires control over keys or protection from privileged admins.

---

## 5. Tags and Cost Management

### 🧭 In a Nutshell

- **Tags** (`app`, `env`, `owner`, `costCenter`) enable **cost allocation** (showback/chargeback), automation (shutdown schedules) and ownership.
- **Microsoft Cost Management:** cost analysis by subscription/RG/tag/service, **budgets** with alerts (actual and forecast), anomaly detection, exports to storage.
- **Azure Advisor:** recommendations for cost (idle resources, right-sizing), security, reliability, performance, operational excellence.
- **Commitment discounts:** **Reservations** (specific SKU/region, 1-3 years) and **Savings plans for compute** (hourly spend commitment across services/regions). **Azure Hybrid Benefit** reuses Windows Server/SQL Server licenses. **Dev/Test pricing** for non-prod subscriptions.

### 🎯 Why Do We Need It?

Cloud cost grows silently: forgotten test environments, oversized SKUs, unlimited log ingestion, egress. FinOps (financial operations) makes teams accountable for their spend.

### ⚙️ How It Actually Works

Typical cost drivers for a .NET workload and how to control them:

| Driver | Control |
|---|---|
| Compute (App Service plans, AKS nodes, VMs) | Right-size, autoscale, scale to zero (Functions/ACA), reservations/savings plans, shut down non-prod at night |
| Databases (SQL vCores, Cosmos RU/s) | Serverless SQL for dev, autoscale RU/s, elastic pools, reserved capacity |
| **Log Analytics ingestion** | Sampling in App Insights, basic/auxiliary log tables, daily cap (carefully), drop noisy logs, commitment tiers |
| Networking (egress, Private Link, Firewall, Front Door) | Keep traffic in-region, cache at edge, consolidate private endpoints |
| Storage | Lifecycle management to cool/cold/archive tiers, delete old versions |
| Premium SKUs everywhere | Use Premium only where features (zones, private networking) are required |

### 🏭 Real Production Example

- Budget on `sub-cps-prod`: €12,000/month, alerts at 80% actual and 100% forecast to the team and the product owner.
- Monthly FinOps review found: (1) Log Analytics was 28% of the bill because debug-level logs were enabled in prod → fixed log levels + sampling (-60% on that line); (2) dev App Service plans running 24/7 → automation scales them down at night and weekends; (3) bought a 1-year compute savings plan for the baseline.
- **Anomaly alert:** Cosmos DB cost tripled in two days → a new query did cross-partition scans; fixed the query and partition key usage ([note 16](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md)).

### 💻 Practical Implementation

```bash
az consumption budget create --budget-name budget-cps-prod --amount 12000 --time-grain Monthly \
  --start-date 2026-01-01 --end-date 2027-12-31 --category Cost \
  --resource-group-filter rg-cps-prod-weu
az advisor recommendation list --category Cost -o table
```

```kusto
// Which tables drive Log Analytics cost?
Usage
| where TimeGenerated > ago(30d) and IsBillable == true
| summarize GB = sum(Quantity) / 1024 by DataType
| order by GB desc
```

### 🔑 Key Takeaways

- Enforce tags with Policy, set budgets and anomaly alerts, act on Advisor, commit to baseline usage, and watch **log ingestion**.

---

## Where It's Used in Real Projects

**Governance flow when the CPS team deploys a change**

```mermaid
sequenceDiagram
    participant Dev as Developer PR
    participant CI as Pipeline (Bicep what-if)
    participant ARM as ARM
    participant POL as Azure Policy
    participant DEF as Defender for Cloud
    participant COST as Cost Management
    Dev->>CI: Change: add Redis cache
    CI->>ARM: what-if + deploy
    ARM->>POL: evaluate (deny public access? tags? location?)
    POL-->>ARM: compliant (or deny with clear message)
    ARM-->>CI: deployed; DINE adds diagnostics + DNS record
    DEF->>DEF: assess Redis config → recommendations
    COST->>COST: cost appears under tag app=cps
```

**Pre-deployment policy check in the pipeline** - run what-if and fail early:

```bash
az deployment group what-if -g rg-cps-prod-weu -f main.bicep -p env=prod
# Policy violations for Deny effects surface during validation/what-if and stop the deployment.
```

---

## Which One Should I Use?

| Goal | Tool |
|---|---|
| Who can do what | Azure RBAC + PIM |
| What can be deployed and how it must be configured | Azure Policy |
| Prevent deletion of critical resources | Resource locks (+ DenyAction policy) |
| Continuous security assessment | Defender for Cloud CSPM |
| Threat detection on workloads | Defender plans |
| Organization-wide SIEM/SOAR | Microsoft Sentinel |
| Cost visibility and budgets | Cost Management + tags |
| Optimization ideas | Azure Advisor |
| Ready-made governed environment | Azure landing zone (CAF) |

---

## Common Mistakes

**Policy**
- Rolling out Deny policies without an Audit phase → blocks all teams' deployments.
- Assigning policies per subscription manually instead of at management group level.
- DINE policies without a managed identity/role → remediation silently fails.

**Security**
- Ignoring Defender recommendations because "it's just dev" - dev often has prod data copies.
- Enabling CMK without purge protection and key-access monitoring.

**Locks**
- ReadOnly locks breaking operations (listing keys, scaling).
- Removing locks permanently "to unblock" a pipeline.

**Cost**
- No tags → nobody knows who owns half the resources.
- Debug logging in production; unlimited log ingestion.
- Premium/zone-redundant SKUs in every dev environment.

---

## Try It Yourself

**Exercise 1 (easy):** Pick the effect: (a) block resources outside EU regions, (b) automatically add diagnostic settings to new SQL databases, (c) report VMs without backup, (d) add the RG's `costCenter` tag to every resource.

**Exercise 2 (medium):** Your pipeline fails with `RequestDisallowedByPolicy`. Describe how you find which policy blocked it and the right ways to resolve it.

**Exercise 3 (medium):** The CPS bill rose 40% this month. Outline an investigation using Azure tools.

### Answers

**1.** (a) Deny (Allowed locations). (b) DeployIfNotExists. (c) AuditIfNotExists (VM backup). (d) Modify (inherit tag from resource group).

**2.** The error message contains the policy definition and assignment names/IDs; also check Activity Log and Policy → Compliance for that resource. Resolve by changing the template to comply (preferred), or - if the requirement is legitimate and temporary - request a time-limited **exemption** with justification. Never ask to remove the assignment for one team.

**3.** Cost Management → Cost analysis grouped by service and resource, compare with last month, filter by tags; check anomaly alerts; look at top movers (e.g. Log Analytics ingestion with the `Usage` table query, Cosmos RU/s, egress, scaled-out plans that never scaled in); check Advisor cost recommendations; correlate with recent deployments in the Activity Log; then fix (sampling, autoscale rules, right-size, lifecycle policies) and set/adjust budgets.

---

## Interview Questions

### Q1. ⭐ What's the difference between Azure Policy and Azure RBAC?

> **Answer:** RBAC controls which identities can perform which actions on which scopes. Azure Policy controls what resources and configurations are allowed regardless of who deploys them - e.g. even an Owner can't create a public storage account if a Deny policy exists. They complement each other.

---

### Q2. ⭐ Name Azure Policy effects and when you'd use them.

> **Answer:** Deny (block non-compliant deployments), Audit (flag only), Modify/Append (change properties or tags), DeployIfNotExists (deploy a related resource such as diagnostic settings or private DNS records), AuditIfNotExists, DenyAction (block actions like delete) and Disabled. Roll out new rules as Audit first, then Deny.

---

### Q3. ⭐ What is Microsoft Defender for Cloud?

> **Answer:** A CNAPP that provides security posture management (recommendations, secure score, compliance against benchmarks, attack-path analysis) and workload protection through Defender plans for servers, App Service, SQL, Storage (including malware scanning), Key Vault, containers and more, generating security alerts that can feed a SIEM like Sentinel.

---

### Q4. What are resource locks and their pitfalls?

> **Answer:** CanNotDelete and ReadOnly locks applied to subscriptions, resource groups or resources that block deletion or modification for all users. Pitfalls: ReadOnly can block operations implemented as POSTs (listing keys) or scaling; locks must be managed carefully in IaC and removal should be restricted.

---

### Q5. How do you control Azure costs for a production workload?

> **Answer:** Tag resources and enforce tags with Policy; set budgets and anomaly alerts; right-size and autoscale; use serverless/scale-to-zero where possible; buy reservations or savings plans for the steady baseline; control log ingestion with sampling and table plans; apply storage lifecycle policies; use Dev/Test pricing and schedules for non-prod; review Advisor regularly.

---

### Q6. What is an Azure landing zone?

> **Answer:** A pre-configured, governed environment following the Cloud Adoption Framework: management group hierarchy, platform subscriptions for connectivity/identity/management, policies, RBAC, networking (hub-spoke or Virtual WAN), and central monitoring, into which application teams deploy workloads in their own subscriptions.

---

Prev: [Key Vault and App Configuration](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md) · Up: [Azure](README.md) · Next: [Storage: Blob, Queue, Table, Files](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md)

# Azure

Up: [DevOps & Cloud](../README.md)

Azure services (home for everything Azure-specific), from beginner to production level, explained for .NET developers.

## What You Will Learn

After working through these notes you should be able to explain, for every major Azure service:

**What it is → Why it exists → How it works → How to use it in .NET → How it works in production → What can go wrong → How to troubleshoot it.**

Learning objectives:

1. Understand cloud fundamentals and how Azure organizes resources (tenant, subscriptions, resource groups, regions, ARM).
2. Secure apps with Microsoft Entra ID, OAuth 2.0/JWT, RBAC and **passwordless** access with managed identities.
3. Design private networks with VNets, NSGs, private endpoints and DNS, and choose the right traffic entry (Front Door, App Gateway, Load Balancer, WAF).
4. Choose and operate compute: App Service, Azure Functions, Container Apps, AKS and VMs.
5. Expose APIs safely with API Management.
6. Manage secrets, configuration and feature flags with Key Vault and App Configuration, and enforce guardrails with Azure Policy and Defender for Cloud.
7. Store files and data with Blob Storage, Azure SQL, Cosmos DB and Redis.
8. Build reliable event-driven systems with Service Bus, Event Grid and Event Hubs.
9. Monitor and troubleshoot with Application Insights, Azure Monitor and KQL.
10. Deploy with Bicep/Terraform and Azure DevOps pipelines, and design for high availability, disaster recovery and cost.

## How Each Note Is Organized

Every note has a table of contents, a "What Is This About?" introduction with prerequisites, and each topic follows the same structure:

🧭 In a Nutshell → 🎯 Why Do We Need It? → 🌍 Real-Life Analogy → ⚙️ How It Actually Works → 🏭 Real Production Example → 💻 Practical Implementation → ⚖️ Comparisons → ⚠️ Common Mistakes → 🔑 Key Takeaways

Each note ends with exercises (with answers), interview questions (important ones marked ⭐) and Prev/Next links.

## The Running Example: Case Processing System (CPS)

All notes use the same enterprise .NET application, so every service is seen in context:

```mermaid
flowchart LR
    U[Client: Web / Mobile / Partner] --> FD[Azure Front Door + WAF]
    FD --> APIM[API Management]
    APIM --> API[".NET Case API (App Service / Container Apps)"]
    API --> SQL[(Azure SQL: cases)]
    API --> BLOB[(Blob Storage: documents)]
    API --> SB[[Service Bus: case events]]
    SB --> FN[Azure Functions: processors]
    FN --> COSMOS[(Cosmos DB: audit timeline)]
    API --> REDIS[(Redis cache)]
    API -.managed identity.-> KV[Key Vault]
    API -.telemetry.-> AI[Application Insights]
```

Citizens submit cases (claims, permit applications) with documents. The API stores the case in Azure SQL, documents in Blob Storage, and publishes events to Service Bus. Azure Functions validate documents, send notifications and write the audit trail. Everything authenticates with managed identities, runs on private networking and is monitored with Application Insights.

## Learning Roadmap

```mermaid
flowchart TD
    B["Beginner<br/>01 Fundamentals"] --> I1["Identity & Security<br/>02 Entra ID/OAuth · 03 RBAC/Managed Identity"]
    I1 --> N["Networking<br/>04 VNet/Private Endpoints · 05 Front Door/App Gateway/WAF"]
    N --> C["Compute<br/>06 App Service · 07 Functions · 08 Containers"]
    C --> A["Integration<br/>09 API Management · 10 Key Vault/App Config · 11 Governance"]
    A --> D["Data & Messaging<br/>12 Storage · 13 Service Bus · 14 Event Grid/Event Hubs<br/>15 Azure SQL · 16 Cosmos DB · 17 Redis"]
    D --> O["Operations<br/>18 Monitoring · 19 IaC · 20 CI/CD"]
    O --> X["Advanced<br/>21 Architecture, HA/DR · 22 End-to-end CPS"]
```

| Level | Notes | Goal |
|---|---|---|
| 🟢 Beginner | 01-03 | Understand Azure's structure, sign-in and access control |
| 🟡 Intermediate | 04-12 | Host, connect and secure a .NET application |
| 🟠 Advanced | 13-18 | Build reliable event-driven, data-heavy systems and operate them |
| 🔴 Expert | 19-22 | Automate delivery and design for availability, DR and cost |

## Recommended Learning Order

### Part 1 - Fundamentals

1. [Azure Fundamentals: Cloud Concepts, Subscriptions, Resource Groups and Regions](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md)

### Part 2 - Identity and Access

2. [Azure Identity: Entra ID, App Registrations, OAuth and JWT](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md)
3. [Azure Access Control: RBAC, Service Principals and Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md)

### Part 3 - Networking

4. [Azure Networking: VNet, Subnets, NSG, DNS and Private Endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md)
5. [Azure Traffic Routing: Load Balancer, Application Gateway, Front Door and WAF](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md)

### Part 4 - Compute

6. [Azure Compute: VMs, App Service, Deployment Slots and Scaling](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md)
7. [Azure Functions: Triggers, Bindings, Hosting Plans and Durable Functions](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md)
8. [Azure Containers: Container Apps, ACR and AKS](08-Azure-Containers-Container-Apps-ACR-and-AKS.md)

### Part 5 - APIs, Configuration and Governance

9. [Azure API Management: Gateway, Policies, Products and Security](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md)
10. [Azure Key Vault and App Configuration: Secrets, Certificates and Feature Flags](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md)
11. [Azure Governance and Security: Azure Policy, Defender for Cloud, Tags and Cost](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md)

### Part 6 - Storage and Messaging

12. [Azure Storage: Blob, Queue, Table, Files, SAS, Tiers and Redundancy](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md)
13. [Azure Service Bus: Queues, Topics, DLQ, Retries and Sessions](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md)
14. [Azure Event Grid, Event Hubs and Event-Driven Architecture](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md)

### Part 7 - Databases and Caching

15. [Azure SQL Database: Tiers, Security and High Availability](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md)
16. [Azure Cosmos DB: Partitioning, Request Units and Consistency](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md)
17. Azure Cache for Redis: Caching Patterns and Distributed Sessions *(planned)*

### Part 8 - Monitoring and Deployment *(planned)*

18. Azure Monitoring: Application Insights, Azure Monitor, Log Analytics and KQL *(planned)*
19. Azure Infrastructure as Code: ARM, Bicep and Terraform *(planned)*
20. Azure CI/CD: Azure DevOps Pipelines, Deployment Strategies and Rollback *(planned)*

### Part 9 - Architecture *(planned)*

21. Azure Architecture: Well-Architected Framework, High Availability and Disaster Recovery *(planned)*
22. Azure End-to-End: Case Processing System Production Architecture *(planned)*

## Topics

### Fundamentals

- [ ] [Cloud concepts and shared responsibility](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#1-cloud-concepts-and-the-shared-responsibility-model)
- [ ] [IaaS, PaaS, serverless, SaaS](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#2-iaas-paas-serverless-and-saas)
- [ ] [Tenant, management groups, subscriptions, resource groups](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#3-the-azure-hierarchy-tenant-management-groups-subscriptions-resource-groups)
- [ ] [Regions, region pairs, availability zones](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#4-regions-region-pairs-and-availability-zones)
- [ ] [Azure Resource Manager (ARM), control vs data plane](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#5-azure-resource-manager-arm)
- [ ] [Portal, Azure CLI, PowerShell, Cloud Shell](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#6-azure-portal-azure-cli-powershell-and-cloud-shell)
- [ ] [Naming, tags, quotas, SLAs](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md#7-naming-tags-quotas-and-slas)

### Identity and Access

- [ ] [Authentication vs authorization](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#1-authentication-vs-authorization)
- [ ] [Microsoft Entra ID: tenants, users, groups](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#2-microsoft-entra-id-tenants-users-groups)
- [ ] [App registrations and enterprise applications](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#3-app-registrations-and-enterprise-applications)
- [ ] [OAuth 2.0 / OpenID Connect flows](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#4-oauth-20-and-openid-connect-flows)
- [ ] [JWT claims and validation](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#5-jwt-access-tokens-claims-and-validation)
- [ ] [Scopes vs app roles](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#6-scopes-vs-app-roles)
- [ ] [Conditional Access, MFA, External ID](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md#7-conditional-access-mfa-and-external-identities)
- [ ] [Azure RBAC: roles, scopes, assignments](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#1-azure-rbac-roles-scopes-and-assignments)
- [ ] [Control plane vs data plane roles](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#2-control-plane-vs-data-plane-roles)
- [ ] [Service principals](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#3-service-principals-for-non-human-access)
- [ ] [Managed identities: system vs user-assigned](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#4-managed-identities-system-assigned-vs-user-assigned)
- [ ] [Azure.Identity and DefaultAzureCredential](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#5-azureidentity-and-defaultazurecredential-in-net)
- [ ] [Workload identity federation](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#6-workload-identity-federation)
- [ ] [Least privilege, PIM, access reviews](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md#7-least-privilege-pim-and-access-reviews)

### Networking

- [ ] [VNets and subnets](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#1-virtual-networks-and-subnets)
- [ ] [NSGs and ASGs](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#2-network-security-groups-and-application-security-groups)
- [ ] [Routing, NAT Gateway, Azure Firewall, hub-spoke](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#3-routing-nat-gateway-azure-firewall-and-hub-spoke)
- [ ] [Azure DNS and private DNS zones](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#4-azure-dns-and-private-dns-zones)
- [ ] [Service endpoints vs private endpoints](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#5-service-endpoints-vs-private-endpoints)
- [ ] [VNet integration for App Service and Functions](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#6-vnet-integration-for-app-service-and-functions)
- [ ] [VPN, ExpressRoute, Bastion](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md#7-connecting-to-on-premises-and-secure-admin-access)
- [ ] [Layer 4 vs layer 7, regional vs global](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#1-load-balancing-basics-layer-4-vs-layer-7-regional-vs-global)
- [ ] [Azure Load Balancer](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#2-azure-load-balancer)
- [ ] [Application Gateway](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#3-azure-application-gateway)
- [ ] [Azure Front Door](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#4-azure-front-door)
- [ ] [Traffic Manager](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#5-azure-traffic-manager)
- [ ] [WAF and DDoS protection](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#6-web-application-firewall-waf-and-ddos-protection)
- [ ] [TLS certificates, custom domains, health probes](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md#7-tls-certificates-custom-domains-and-health-probes)

### Compute

- [ ] [Choosing a compute service](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#1-choosing-a-compute-service)
- [ ] [Virtual Machines and scale sets](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#2-azure-virtual-machines-and-scale-sets)
- [ ] [App Service plans and hosting](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#3-app-service-plans-apps-and-how-hosting-works)
- [ ] [App settings and Key Vault references](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#4-configuration-app-settings-connection-strings-and-key-vault-references)
- [ ] [Deployment slots and zero-downtime releases](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#5-deployment-slots-and-zero-downtime-releases)
- [ ] [Scale up, scale out, autoscale](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#6-scaling-scale-up-scale-out-autoscale)
- [ ] [Troubleshooting App Service](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md#7-diagnostics-and-troubleshooting-app-service)
- [ ] [Functions triggers and bindings](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md#2-triggers-and-bindings)
- [ ] [.NET isolated worker model](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md#3-the-net-isolated-worker-model)
- [ ] [Hosting plans, scaling, cold starts](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md#4-hosting-plans-scaling-and-cold-starts)
- [ ] [Retries, poison messages, idempotency](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md#5-reliability-retries-poison-messages-and-idempotency)
- [ ] [Durable Functions](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md#6-durable-functions-stateful-workflows)
- [ ] [Azure Container Registry](08-Azure-Containers-Container-Apps-ACR-and-AKS.md#2-azure-container-registry-acr)
- [ ] [Container Apps](08-Azure-Containers-Container-Apps-ACR-and-AKS.md#3-azure-container-apps)
- [ ] [Container Apps scaling, revisions, jobs](08-Azure-Containers-Container-Apps-ACR-and-AKS.md#4-container-apps-scaling-revisions-and-jobs)
- [ ] [AKS](08-Azure-Containers-Container-Apps-ACR-and-AKS.md#5-azure-kubernetes-service-aks)
- [ ] [AKS in production](08-Azure-Containers-Container-Apps-ACR-and-AKS.md#6-aks-in-production-identity-networking-scaling-and-upgrades)

### API Management

- [ ] [API gateway concepts](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#1-what-an-api-gateway-is-and-why-apim-exists)
- [ ] [APIM components and tiers](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#2-apim-components-and-tiers)
- [ ] [APIs, operations, products, subscriptions](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#3-apis-operations-products-and-subscriptions)
- [ ] [Policies pipeline](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#4-policies-the-request-pipeline)
- [ ] [JWT validation, managed identity, mTLS](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#5-security-jwt-validation-managed-identity-and-mtls)
- [ ] [Rate limiting, quotas, caching, backends](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#6-rate-limiting-quotas-caching-and-backends)
- [ ] [Versioning, revisions, networking, APIOps](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md#7-versioning-revisions-networking-and-apiops)

### Configuration, Security and Governance

- [ ] [Key Vault: secrets, keys, certificates](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#1-azure-key-vault-secrets-keys-and-certificates)
- [ ] [Key Vault security: RBAC, soft delete, purge protection](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#2-key-vault-security-rbac-networking-soft-delete-and-purge-protection)
- [ ] [Using Key Vault from .NET](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#3-using-key-vault-from-net)
- [ ] [Secret rotation and certificates](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#4-secret-rotation-and-certificate-lifecycle)
- [ ] [App Configuration](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#5-azure-app-configuration-centralized-settings)
- [ ] [Feature flags](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md#6-feature-flags-with-microsoftfeaturemanagement)
- [ ] [Landing zones, management groups, locks](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md#1-governance-foundations-landing-zones-management-groups-and-locks)
- [ ] [Azure Policy](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md#2-azure-policy-guardrails-as-code)
- [ ] [Defender for Cloud](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md#3-microsoft-defender-for-cloud)
- [ ] [Encryption and data protection](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md#4-encryption-data-protection-and-security-baselines)
- [ ] [Tags and cost management](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md#5-tags-and-cost-management)

### Storage

- [ ] [Storage accounts](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#1-storage-accounts-the-container-for-everything)
- [ ] [Redundancy: LRS, ZRS, GRS, GZRS](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#2-redundancy-lrs-zrs-grs-gzrs)
- [ ] [Blob types and access tiers](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#3-blob-storage-containers-blob-types-and-access-tiers)
- [ ] [Entra ID, SAS, network rules](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#4-securing-storage-entra-id-sas-and-network-rules)
- [ ] [Data protection and lifecycle management](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#5-data-protection-and-lifecycle-management)
- [ ] [Queue, Table and Files](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md#6-queue-storage-table-storage-and-azure-files)

### Messaging

- [ ] [Why messaging](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#1-why-messaging-decoupling-load-leveling-and-reliability)
- [ ] [Service Bus queues, topics, subscriptions](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#2-namespaces-queues-topics-and-subscriptions)
- [ ] [Peek-lock and settlement](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#3-sending-and-receiving-peek-lock-settlement-and-locks)
- [ ] [Retries, DLQ, poison messages](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#4-retries-dead-letter-queues-and-poison-messages)
- [ ] [Sessions, ordering, duplicate detection](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#5-sessions-ordering-duplicate-detection-and-scheduling)
- [ ] [Transactions and the outbox pattern](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#6-reliable-publishing-transactions-and-the-outbox-pattern)
- [ ] [Service Bus tiers, security, monitoring](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md#7-tiers-security-networking-and-monitoring)
- [ ] [Event-driven architecture basics](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#1-event-driven-architecture-basics)
- [ ] [Event Grid](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#2-azure-event-grid-reactive-event-routing)
- [ ] [Event Grid delivery, retries, dead-lettering](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#3-event-grid-delivery-retries-dead-lettering-and-security)
- [ ] [Event Hubs](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#4-azure-event-hubs-event-streaming)
- [ ] [Consumer groups, checkpoints, scaling](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#5-consuming-event-hubs-consumer-groups-checkpoints-and-scaling)
- [ ] [Service Bus vs Event Grid vs Event Hubs](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md#6-service-bus-vs-event-grid-vs-event-hubs)

### Databases and Caching

- [ ] [Azure SQL family](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#1-the-azure-sql-family)
- [ ] [Purchasing models and tiers](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#2-purchasing-models-and-service-tiers)
- [ ] [Connecting from .NET, transient faults](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#3-connecting-from-net-entra-auth-pooling-and-transient-faults)
- [ ] [Azure SQL security](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#4-security-network-identity-encryption-and-auditing)
- [ ] [HA, backups, failover groups](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#5-high-availability-backups-and-disaster-recovery)
- [ ] [Query Store and performance](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md#6-performance-query-store-scaling-and-throttling)
- [ ] [Cosmos DB resource model](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#1-what-cosmos-db-is-accounts-databases-containers-items)
- [ ] [Partitioning](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#2-partitioning-the-most-important-design-decision)
- [ ] [Request Units and capacity modes](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#3-request-units-and-capacity-modes)
- [ ] [Consistency levels and global distribution](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#4-consistency-levels-and-global-distribution)
- [ ] [Cosmos DB .NET SDK](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#5-using-cosmos-db-from-net)
- [ ] [Change feed, TTL, indexing](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md#6-change-feed-ttl-indexing-and-security)
- [ ] Azure Cache for Redis: cache-aside, HybridCache, distributed sessions *(planned)*

### Monitoring, Deployment and Architecture *(planned)*

- [ ] Application Insights, Azure Monitor, Log Analytics, KQL, distributed tracing, alerts
- [ ] ARM templates, Bicep, Terraform
- [ ] Azure DevOps pipelines, deployment strategies, rollback
- [ ] Well-Architected Framework, high availability, disaster recovery, cost optimization
- [ ] End-to-end Case Processing System architecture

## Production Architecture Learning Path

To follow one request through the CPS, read the notes in this order:

| Step | What happens in the CPS | Read |
|---|---|---|
| 1 | A user signs in and gets a JWT | [02](02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md) |
| 2 | The request enters through Front Door + WAF | [05](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md) |
| 3 | API Management validates the token and applies rate limits | [09](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md) |
| 4 | The .NET API runs on App Service / Container Apps on a private network | [06](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md), [08](08-Azure-Containers-Container-Apps-ACR-and-AKS.md), [04](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md) |
| 5 | The API reads secrets and config without passwords | [03](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [10](10-Azure-Key-Vault-App-Configuration-Secrets-Certificates-and-Feature-Flags.md) |
| 6 | The case is saved to Azure SQL; documents go to Blob via SAS | [15](15-Azure-SQL-Database-Tiers-Security-and-High-Availability.md), [12](12-Azure-Storage-Blob-Queue-Table-Files-SAS-Tiers-and-Redundancy.md) |
| 7 | `CaseSubmitted` is published reliably (outbox → Service Bus) | [13](13-Azure-Service-Bus-Queues-Topics-DLQ-Retries-and-Sessions.md) |
| 8 | Functions process events; Event Grid reacts to uploads | [07](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md), [14](14-Azure-Event-Grid-Event-Hubs-and-Event-Driven-Architecture.md) |
| 9 | The audit timeline and read models are written to Cosmos DB | [16](16-Azure-Cosmos-DB-Partitioning-Request-Units-and-Consistency.md) |
| 10 | Guardrails, security posture and cost are enforced | [11](11-Azure-Governance-and-Security-Azure-Policy-Defender-for-Cloud-Tags-and-Cost.md) |
| 11 | Caching, monitoring, deployment, HA/DR | *Notes 17-22 (planned)* |

## Additional Topics Covered Beyond the Original List

Beyond the topics you asked for, the notes also cover:

- Shared responsibility model, composite SLAs, quotas, naming conventions (01)
- PIM, access reviews, workload identity federation, Conditional Access, External ID (02, 03)
- Hub-spoke, NAT Gateway, Azure Firewall, SNAT exhaustion, DNS Private Resolver, Bastion, ExpressRoute (04)
- Traffic Manager, DDoS protection, health probe design, forwarded headers (05)
- Container Apps jobs, KEDA scaling, workload identity on AKS (08)
- Outbox pattern, claim-check pattern, valet key pattern, competing consumers (12, 13, 14)
- Landing zones, resource locks, encryption (CMK, Always Encrypted), Defender malware scanning (11)
- Query Store, point-in-time restore, failover groups, change feed, hierarchical partition keys (15, 16)

## See Also

- [03-Kubernetes](../03-Kubernetes/README.md): Kubernetes concepts (AKS specifics are in note 08)
- [04-CICD-and-Deployment](../04-CICD-and-Deployment/README.md): CI/CD concepts and deployment strategies
- [06-Observability](../06-Observability/README.md): Logging, tracing, metrics (vendor-neutral)
- [08-Security](../../08-Security/README.md): Authentication and authorization concepts
- [07-Architecture](../../07-Architecture/README.md): Messaging, microservices and system design patterns

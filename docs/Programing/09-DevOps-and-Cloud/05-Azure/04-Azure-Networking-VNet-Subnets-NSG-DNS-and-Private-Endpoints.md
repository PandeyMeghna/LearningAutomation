# Azure Networking: VNet, Subnets, NSG, DNS and Private Endpoints

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Virtual Networks and Subnets](#1-virtual-networks-and-subnets)
- [2. Network Security Groups and Application Security Groups](#2-network-security-groups-and-application-security-groups)
- [3. Routing, NAT Gateway, Azure Firewall and Hub-Spoke](#3-routing-nat-gateway-azure-firewall-and-hub-spoke)
- [4. Azure DNS and Private DNS Zones](#4-azure-dns-and-private-dns-zones)
- [5. Service Endpoints vs Private Endpoints](#5-service-endpoints-vs-private-endpoints)
- [6. VNet Integration for App Service and Functions](#6-vnet-integration-for-app-service-and-functions)
- [7. Connecting to On-Premises and Secure Admin Access](#7-connecting-to-on-premises-and-secure-admin-access)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

By default, most Azure PaaS services (Storage, SQL, Key Vault, Service Bus) have **public endpoints** reachable from the internet, protected only by authentication. In production, enterprises want their databases and secrets **unreachable from the internet** and only accessible over a **private network**.

This note explains Azure's private networking building blocks: **Virtual Networks (VNets)** and **subnets**, the firewall rules on them (**NSGs**), how traffic is routed, how **DNS** resolution works (the part that breaks most often), and the two ways to reach PaaS services privately - **service endpoints** and **private endpoints**. It also covers how App Service and Functions reach into a VNet (**VNet integration**). Load balancers, Application Gateway, Front Door and WAF (inbound traffic routing) are in the [next note](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md).

> **Remember:** **Inbound** to your app: Front Door / App Gateway / private endpoint on the app. **Outbound** from your app into the VNet: **VNet integration**. Reaching PaaS privately: **private endpoint + private DNS zone**. When a private endpoint "doesn't work", check **DNS first**.

**Before you read this:** [01 - Fundamentals](01-Azure-Fundamentals-Cloud-Concepts-Subscriptions-Resource-Groups-and-Regions.md); basic networking: IP addresses, CIDR notation (`10.0.0.0/16`), ports, DNS ([11-CS-Fundamentals](../../11-CS-Fundamentals/README.md)).

---

## 1. Virtual Networks and Subnets

### 🧭 In a Nutshell

- A **Virtual Network (VNet)** is your own **private, isolated network** in Azure, with an address space you choose, such as `10.20.0.0/16` (65,536 addresses). Resources inside it talk to each other using private IPs.
- A **subnet** is a slice of the VNet's address space (e.g. `10.20.1.0/24` = 256 addresses) where you place a group of resources with similar security needs.

**CIDR crash course:** `/16` = 65,536 addresses, `/24` = 256, `/27` = 32, `/28` = 16. Smaller suffix = bigger network.

### 🎯 Why Do We Need It?

- **Isolation:** databases and internal services are not exposed to the internet.
- **Segmentation:** web tier, app tier and data tier in separate subnets with rules between them.
- **Hybrid connectivity:** connect Azure to the corporate network.

### 🌍 Real-Life Analogy

A VNet is a **gated office campus** with its own internal streets (private IPs). Subnets are **buildings** on the campus (reception, offices, server room). Security guards (NSGs) at each building's door decide who can enter.

### ⚙️ How It Actually Works

- A VNet lives in **one region** and one subscription, but spans all availability zones in that region.
- Azure reserves **5 IPs** in every subnet (first four and last one), so a `/24` gives 251 usable addresses.
- Address spaces of VNets that will be connected (peered, or with on-premises) **must not overlap**. Plan an IP address scheme centrally.
- Some services require a **dedicated or delegated subnet**: App Service VNet integration (delegated to `Microsoft.Web/serverFarms`), Container Apps environment, Application Gateway, Azure Bastion (`AzureBastionSubnet`), Azure Firewall (`AzureFirewallSubnet`), VPN gateway (`GatewaySubnet`).
- **VNet peering** connects two VNets (same or different regions) over Microsoft's backbone with low latency. Peering is **not transitive**: if A↔B and B↔C, A cannot reach C unless you route through a hub appliance.
- **Default outbound access:** historically, VMs without an explicit outbound method got an implicit public IP for internet egress. Azure is retiring this; new VNets now create **private subnets** by default (no implicit outbound) - use a **NAT Gateway**, a load balancer outbound rule or Azure Firewall for explicit egress. Check current docs for the exact behavior in your API version.

### 🏭 Real Production Example

CPS spoke VNet `vnet-cps-prod-weu` `10.20.0.0/16`:

| Subnet | CIDR | Contents |
|---|---|---|
| `snet-appgw` | 10.20.0.0/24 | Application Gateway (if used) |
| `snet-app-integration` | 10.20.1.0/26 | App Service VNet integration (delegated) |
| `snet-func-integration` | 10.20.1.64/26 | Function App VNet integration (delegated) |
| `snet-aca` | 10.20.2.0/23 | Container Apps environment (workload profiles, min /27) |
| `snet-private-endpoints` | 10.20.4.0/24 | Private endpoints for SQL, Storage, Key Vault, Service Bus, Cosmos, Redis, App Config |
| `snet-jobs` | 10.20.5.0/24 | VMs (legacy OCR) |

The VNet is **peered** to the platform team's hub VNet (`10.0.0.0/16`) that hosts Azure Firewall, DNS resolver and the VPN/ExpressRoute gateway.

**Failure example:** the Function App's integration subnet was a `/28` (16 addresses). On deadline day, scale-out stopped at ~10 instances with "subnet is full" errors because each instance consumes an IP. Fix: resize to `/26` (subnet resize needs planning; integration may need to be disconnected). Lesson: size integration subnets for **max scale-out + upgrades** (Microsoft recommends at least `/26` for App Service integration).

### 💻 Practical Implementation

```bash
az network vnet create -g rg-cps-prod-weu -n vnet-cps-prod-weu \
  --address-prefixes 10.20.0.0/16 --location westeurope

az network vnet subnet create -g rg-cps-prod-weu --vnet-name vnet-cps-prod-weu \
  -n snet-app-integration --address-prefixes 10.20.1.0/26 --delegations Microsoft.Web/serverFarms

az network vnet subnet create -g rg-cps-prod-weu --vnet-name vnet-cps-prod-weu \
  -n snet-private-endpoints --address-prefixes 10.20.4.0/24
```

### ⚠️ Common Mistakes

- Overlapping address spaces with on-premises or other VNets → peering/VPN impossible without re-IP.
- Subnets too small for scale-out.
- Expecting peering to be transitive.

### 🔑 Key Takeaways

- VNet = private network in one region; subnets segment it. Plan non-overlapping IP ranges early and size subnets for growth.

---

## 2. Network Security Groups and Application Security Groups

### 🧭 In a Nutshell

A **Network Security Group (NSG)** is a stateful **layer-4 firewall** (IP addresses, ports, protocols) attached to a **subnet** or a **network interface**. It contains prioritized allow/deny rules for inbound and outbound traffic. An **Application Security Group (ASG)** is a label you put on VMs' network interfaces so rules can say "from `asg-web` to `asg-db` on 1433" instead of listing IPs.

### 🎯 Why Do We Need It?

Even inside a private network, the web tier shouldn't reach the database tier on every port. NSGs enforce **segmentation** (limiting "lateral movement" if one component is compromised).

### 🌍 Real-Life Analogy

An NSG is the **guest list at a building's door**: rules are checked from the top (lowest number) down, and the first matching line decides "let in" or "turn away".

### ⚙️ How It Actually Works

- Rules have **priority 100-4096**; lower number = evaluated first; first match wins.
- **Stateful:** if outbound traffic is allowed, the response is automatically allowed back in.
- **Default rules** (priority 65000+) allow traffic within the VNet and from the Azure Load Balancer, allow outbound internet, and deny all other inbound.
- **Service tags** are Microsoft-maintained IP groups: `Internet`, `VirtualNetwork`, `AzureLoadBalancer`, `AzureFrontDoor.Backend`, `Sql`, `Storage.WestEurope`, `ApiManagement`. Use them instead of hard-coding IP ranges.
- If NSGs are on both subnet and NIC, traffic must pass **both**.
- **NSG flow logs / VNet flow logs** + Traffic Analytics record allowed/denied flows for troubleshooting.

| Priority | Name | Direction | Source | Destination | Port | Action |
|---|---|---|---|---|---|---|
| 100 | Allow-AppGw-Https | Inbound | `GatewayManager`/AppGw subnet | `snet-app` | 443 | Allow |
| 200 | Allow-Web-To-Db | Inbound | `asg-web` | `asg-db` | 1433 | Allow |
| 4000 | Deny-All-Inbound | Inbound | Any | Any | Any | Deny |
| 65000 | AllowVnetInBound (default) | Inbound | VirtualNetwork | VirtualNetwork | Any | Allow |

### 🏭 Real Production Example

- `snet-private-endpoints` NSG allows inbound 1433 (SQL), 443 (Storage/Key Vault/Service Bus/Cosmos), 6380 (Redis TLS) **only** from the integration subnets. Private endpoint network policies are enabled on the subnet so NSG rules apply to private endpoints.
- **Troubleshooting:** "VM can't reach SQL" → Network Watcher **IP flow verify** shows which NSG rule denies it; **Connection troubleshoot** tests the full path; **Effective security rules** on the NIC shows the merged rules.

### 💻 Practical Implementation

```bash
az network nsg create -g rg-cps-prod-weu -n nsg-cps-pe
az network nsg rule create -g rg-cps-prod-weu --nsg-name nsg-cps-pe -n Allow-App-To-Sql \
  --priority 100 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes 10.20.1.0/26 10.20.1.64/26 --destination-port-ranges 1433
az network vnet subnet update -g rg-cps-prod-weu --vnet-name vnet-cps-prod-weu \
  -n snet-private-endpoints --network-security-group nsg-cps-pe \
  --private-endpoint-network-policies Enabled
```

### ⚠️ Common Mistakes

- Opening RDP/SSH (3389/22) to `Internet` - use Bastion or just-in-time access.
- Blocking `AzureLoadBalancer` inbound → health probes fail → backend marked unhealthy.
- Forgetting NSGs are layer 4; for HTTP inspection you need a WAF/Firewall.

### 🔑 Key Takeaways

- NSG = stateful L4 allow/deny rules by priority, on subnet or NIC. Use service tags and ASGs, and log flows.

---

## 3. Routing, NAT Gateway, Azure Firewall and Hub-Spoke

### 🧭 In a Nutshell

- **System routes:** Azure automatically routes traffic within a VNet, between peered VNets, and to the internet.
- **User-defined routes (UDR)** in a **route table** override them, e.g. "send all `0.0.0.0/0` traffic to the firewall at 10.0.1.4".
- **NAT Gateway:** gives a subnet a **static outbound public IP** and scalable SNAT ports for internet egress.
- **Azure Firewall:** a managed, stateful L3-L7 firewall with FQDN filtering, threat intelligence and TLS inspection (Premium), usually in a hub.
- **Hub-spoke topology:** a central **hub** VNet (firewall, gateways, DNS) peered with many **spoke** VNets (one per workload). Azure **Virtual WAN** is a Microsoft-managed version of this.

### 🎯 Why Do We Need It?

- Partners often whitelist your **outbound IP** - NAT Gateway gives a stable one.
- Security teams require **all egress** to be inspected/logged by a central firewall.
- **SNAT port exhaustion** (too many outbound connections from one IP) causes random timeouts; NAT Gateway solves it.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    subgraph Hub["Hub VNet 10.0.0.0/16"]
      FW[Azure Firewall 10.0.1.4]
      GW[VPN / ExpressRoute Gateway]
      DNSR[DNS Private Resolver]
    end
    subgraph Spoke["Spoke vnet-cps-prod 10.20.0.0/16"]
      APP[App integration subnet<br/>UDR 0.0.0.0/0 → 10.0.1.4]
      PE[Private endpoints]
    end
    APP -- peering --> FW
    FW --> NET((Internet / partner APIs))
    GW --- ONP[On-premises]
```

### 🏭 Real Production Example

The CPS calls an external government address-validation API that allows only whitelisted IPs. All egress from the app subnets is routed to the hub **Azure Firewall**, which allows only `api.address.gov.example` (FQDN rule) and uses a fixed public IP. A NAT Gateway is used in the dev environment where no firewall exists.

**Failure:** "intermittent `SocketException` timeouts calling the partner API under load" - App Service outbound connections exhausted SNAT ports because `new HttpClient()` was created per request (no connection reuse). Fix: `IHttpClientFactory` (connection pooling) + NAT Gateway/Firewall for more SNAT capacity.

### 🔑 Key Takeaways

- UDRs steer traffic; NAT Gateway = stable egress IP; Azure Firewall = central inspection; hub-spoke = shared networking services.

---

## 4. Azure DNS and Private DNS Zones

### 🧭 In a Nutshell

- **DNS** translates names (`sql-cps-prod.database.windows.net`) into IP addresses.
- **Azure-provided DNS** (`168.63.129.16`) resolves names automatically for resources in a VNet.
- **Azure DNS public zones** host your public domains (`contoso.com`).
- **Azure Private DNS zones** hold records resolvable **only from linked VNets** - essential for private endpoints (e.g. zone `privatelink.database.windows.net`).
- **Azure DNS Private Resolver** lets on-premises DNS servers resolve Azure private zones and vice versa (inbound/outbound endpoints and forwarding rules).

### 🎯 Why Do We Need It?

Your code connects to `sql-cps-prod-weu.database.windows.net` - the **same name** in all environments. With a private endpoint, that name must resolve to the **private IP** (`10.20.4.5`) from inside the VNet, while still resolving to the public IP elsewhere. Private DNS zones make that happen without changing connection strings.

### 🌍 Real-Life Analogy

DNS is the **phone book**. A private DNS zone is the **internal company phone book**: calling "IT helpdesk" from inside the office connects to extension 4410; from outside, the public number.

### ⚙️ How It Actually Works

Resolution chain for an Azure SQL private endpoint, from inside the VNet:

```mermaid
sequenceDiagram
    participant App as App (in VNet)
    participant DNS as Azure DNS 168.63.129.16
    participant PZ as Private zone privatelink.database.windows.net (linked to VNet)
    App->>DNS: sql-cps-prod-weu.database.windows.net?
    DNS-->>App: CNAME sql-cps-prod-weu.privatelink.database.windows.net
    App->>DNS: sql-cps-prod-weu.privatelink.database.windows.net?
    DNS->>PZ: lookup A record
    PZ-->>DNS: 10.20.4.5
    DNS-->>App: 10.20.4.5 (private IP)
```

From the internet, the `privatelink` CNAME resolves through public DNS to the public endpoint (which is usually **disabled**, so the connection is refused).

Common private DNS zones:

| Service | Private DNS zone |
|---|---|
| Azure SQL | `privatelink.database.windows.net` |
| Blob storage | `privatelink.blob.core.windows.net` (one zone per sub-service: `queue`, `table`, `file`, `dfs`) |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Service Bus / Event Hubs | `privatelink.servicebus.windows.net` |
| Cosmos DB (NoSQL) | `privatelink.documents.azure.com` |
| App Configuration | `privatelink.azconfig.io` |
| Azure Cache for Redis | `privatelink.redis.cache.windows.net` |
| App Service / Functions | `privatelink.azurewebsites.net` |
| Container Registry | `privatelink.azurecr.io` |

### 🏭 Real Production Example

- Private DNS zones live **centrally** in the hub subscription and are linked to every spoke VNet. Azure Policy (`DeployIfNotExists`) automatically creates the DNS record when someone creates a private endpoint - this avoids duplicate zones per team.
- On-premises users (case workers on the corporate network) resolve CPS private names via conditional forwarders to the **DNS Private Resolver** inbound endpoint.

**Classic failure:** after adding a private endpoint and disabling public access, the API got `SqlException: ... Reason: An instance-specific error occurred... Deny Public Network Access is set to Yes`. `nslookup` from the App Service **Kudu console** showed the **public IP**: the private DNS zone wasn't linked to the spoke VNet, so the name resolved publicly and hit the disabled public endpoint. Fix: link the zone to the VNet.

### 💻 Practical Implementation

```bash
# From App Service Kudu/SSH console or a VM in the VNet:
nslookup sql-cps-prod-weu.database.windows.net
# Expected (correct):
#   Name:    sql-cps-prod-weu.privatelink.database.windows.net
#   Address: 10.20.4.5
# Wrong (public): Address: 20.x.x.x

# App Service has a built-in helper too:
nameresolver sql-cps-prod-weu.database.windows.net
tcpping sql-cps-prod-weu.database.windows.net:1433
```

### ⚠️ Common Mistakes

- Creating a private endpoint without linking the private DNS zone to the VNet the client is in.
- Several teams creating their own `privatelink.*` zones → conflicting answers.
- Custom DNS servers on the VNet that don't forward to `168.63.129.16`.
- Changing connection strings to the private IP instead of keeping the normal FQDN (breaks TLS certificate validation).

### 🔑 Key Takeaways

- Keep the **normal FQDN**; private DNS zones make it resolve to the private IP inside the network.
- Debug private connectivity with `nslookup` **from where the client runs**.

---

## 5. Service Endpoints vs Private Endpoints

### 🧭 In a Nutshell

Both let VNet resources reach PaaS services without traversing the public internet in the traditional sense, but they work differently:

- **Service endpoint:** extends the subnet's identity to the PaaS service. Traffic goes to the service's **public IP** over the Azure backbone, and the service's firewall allows "traffic from subnet X". The service is still reachable publicly by others unless its firewall blocks them.
- **Private endpoint (Azure Private Link):** creates a **network interface with a private IP in your subnet** that maps to **one specific resource** (e.g. one storage account). You can then **disable public network access** entirely.

### 🎯 Why Do We Need It?

To meet requirements like "the database must not be reachable from the internet" and to prevent **data exfiltration** (an attacker can't use your network to send data to *their* storage account, because a private endpoint maps only to *your* resource).

### 🌍 Real-Life Analogy

- **Service endpoint:** your building gets a **dedicated lane** on the public highway to the bank; the bank recognizes cars from your building. The bank still has a public entrance.
- **Private endpoint:** the bank opens a **private teller window inside your building**. The bank's public entrance can be closed entirely for you.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    subgraph VNet
      APP[App subnet]
      PEP["Private endpoint NIC 10.20.4.6<br/>→ stcpsdocsprod (blob)"]
    end
    APP -->|"private IP, via private DNS"| PEP --> ST[(Storage account<br/>public access: Disabled)]
    X[Internet client] -. blocked .-> ST
```

| | Service endpoint | Private endpoint |
|---|---|---|
| Destination IP | Service public IP | Private IP in your VNet |
| Granularity | Whole service type in region (e.g. all Storage) - narrowed by service firewall | One specific resource (and sub-resource like `blob`) |
| Public access can be disabled? | Must keep public endpoint (restricted by firewall) | ✅ Yes |
| On-premises / peered VNet access | ❌ No (only from the subnet) | ✅ Yes (via VPN/ExpressRoute/peering + DNS) |
| DNS changes | None | Needs private DNS zone |
| Exfiltration protection | Weak (service endpoint policies help for Storage) | Strong |
| Cost | Free | Hourly + per-GB |

### 🏭 Real Production Example

CPS production uses **private endpoints for all data services** with `publicNetworkAccess: Disabled`: SQL, Storage (blob + queue), Key Vault, Service Bus Premium, Cosmos DB, App Configuration, Redis, ACR. Dev uses service endpoints/firewall rules to save cost.

**Deployment gotcha:** after disabling Key Vault public access, the **pipeline** (running on Microsoft-hosted agents on the internet) could no longer set secrets. Fix: use **self-hosted agents / Managed DevOps Pools inside the VNet** for data-plane operations ([note 20](20-Azure-CI-CD-Azure-DevOps-Pipelines-Deployment-Strategies-and-Rollback.md)).

### 💻 Practical Implementation

```bash
ST_ID=$(az storage account show -g rg-cps-prod-weu -n stcpsdocsprod --query id -o tsv)

az network private-endpoint create -g rg-cps-prod-weu -n pe-stcpsdocsprod-blob \
  --vnet-name vnet-cps-prod-weu --subnet snet-private-endpoints \
  --private-connection-resource-id $ST_ID --group-id blob \
  --connection-name stcpsdocsprod-blob

az network private-dns zone create -g rg-hub-dns -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g rg-hub-dns -z privatelink.blob.core.windows.net \
  -n link-cps-prod --virtual-network <spoke-vnet-resource-id> --registration-enabled false
az network private-endpoint dns-zone-group create -g rg-cps-prod-weu \
  --endpoint-name pe-stcpsdocsprod-blob -n default \
  --private-dns-zone <zone-resource-id> --zone-name blob

az storage account update -g rg-cps-prod-weu -n stcpsdocsprod --public-network-access Disabled
```

The **.NET code doesn't change** - it still uses `https://stcpsdocsprod.blob.core.windows.net`.

### 🔑 Key Takeaways

- Private endpoint = private IP for **one resource** + disable public access + private DNS. The production default for sensitive data.
- Service endpoints are simpler/cheaper but keep the public endpoint.

---

## 6. VNet Integration for App Service and Functions

### 🧭 In a Nutshell

App Service and Functions run on Microsoft-managed multi-tenant infrastructure, **outside** your VNet. Two separate features connect them:

- **VNet integration (outbound):** lets your app make calls **into** the VNet (to private endpoints, VMs, on-premises). Requires a delegated subnet.
- **Private endpoint on the app (inbound):** gives the app a private IP so clients reach it **privately** (e.g. only Application Gateway/Front Door Premium via Private Link).
- **Access restrictions (inbound):** allow-list rules on the app (IP ranges, service tags like `AzureFrontDoor.Backend` + header check of the Front Door ID, or a subnet with service endpoints).

### 🎯 Why Do We Need It?

Without outbound VNet integration, the API can't reach SQL behind a private endpoint. Without inbound restriction, attackers could bypass Front Door/WAF and hit `app-cps-api-prod.azurewebsites.net` directly.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    FD[Front Door Premium] -->|Private Link| APE["Private endpoint of app<br/>(inbound)"]
    APE --> APP[App Service app-cps-api]
    APP -->|"VNet integration (outbound)<br/>snet-app-integration"| PE[Private endpoints: SQL, KV, Storage, SB]
    INET((Internet)) -. "public access disabled / access restrictions" .-> APP
```

Key settings:
- `vnetRouteAllEnabled` (Route All, now default for new apps) - all outbound traffic goes through the VNet so UDRs/NSGs/firewall apply, not just private (RFC1918) destinations.
- The integration subnet must be dedicated to one App Service plan (multiple apps in that plan share it).
- Functions on **Flex Consumption**, Premium and Dedicated plans support VNet integration; the classic Consumption plan doesn't.

### 🏭 Real Production Example

`app-cps-api-prod` has VNet integration into `snet-app-integration` (Route All), public network access **disabled**, and a private endpoint used by Front Door Premium (Private Link origin). The SCM/Kudu site is also private, so deployments run from agents inside the network.

**Troubleshooting:** App Service → **Diagnose and solve problems → Network troubleshooter**; Kudu console `nameresolver`/`tcpping`; check the app's outbound goes via the firewall (firewall logs).

### 🔑 Key Takeaways

- VNet integration = **outbound** into the VNet. Private endpoint/access restrictions = **inbound** control. You usually need both.

---

## 7. Connecting to On-Premises and Secure Admin Access

### 🧭 In a Nutshell

| Option | What | When |
|---|---|---|
| **Site-to-site VPN** (VPN Gateway) | Encrypted IPsec tunnel over the internet | Small/medium hybrid, quick setup |
| **Point-to-site VPN** | Individual laptops connect via VPN | Developers/admins |
| **ExpressRoute** | Private dedicated circuit via a connectivity provider, not over the internet | Large enterprises, predictable latency, high bandwidth |
| **Azure Bastion** | Browser/native-client RDP/SSH to VMs without public IPs | Admin access to VMs |
| **Just-in-time VM access** (Defender for Cloud) | Opens management ports only temporarily | VMs that need occasional admin |

### 🏭 Real Production Example

Case workers in regional offices reach the internal CPS admin UI over **ExpressRoute** (with VPN as backup). Engineers reach the legacy OCR VM via **Bastion** only; the VM has no public IP.

### 🔑 Key Takeaways

- VPN for quick encrypted hybrid links, ExpressRoute for private enterprise links, Bastion instead of public RDP/SSH.

---

## Where It's Used in Real Projects

**End-to-end private flow of a CPS case submission**

```mermaid
sequenceDiagram
    participant C as Client (internet)
    participant FD as Front Door Premium + WAF
    participant API as App Service (private endpoint inbound, VNet integration outbound)
    participant DNS as Private DNS
    participant SQL as Azure SQL (private endpoint)
    participant SB as Service Bus Premium (private endpoint)
    C->>FD: HTTPS POST /cases
    FD->>API: via Private Link (no public exposure)
    API->>DNS: resolve sql-cps-prod-weu.database.windows.net
    DNS-->>API: 10.20.4.5
    API->>SQL: TDS 1433 over VNet (Entra token auth)
    API->>SB: AMQP 5671 to 10.20.4.8
    API-->>FD: 201 Created
    FD-->>C: 201 Created
```

**Network troubleshooting checklist (in order)**

1. **DNS:** does the FQDN resolve to the private IP *from the client's location*?
2. **Routing:** is the traffic leaving through VNet integration (Route All) / through the firewall? Check UDRs (Network Watcher **Next hop**).
3. **NSG:** IP flow verify / effective rules.
4. **Firewall:** Azure Firewall logs for denied FQDNs/IPs.
5. **Service firewall:** is public access disabled, and is the private endpoint connection **Approved**?
6. **Identity:** only after network works - check RBAC (403 vs connection timeout tells you which layer failed).

**.NET resilience for transient network errors**

```csharp
// Microsoft.Extensions.Http.Resilience - retries, timeouts, circuit breaker for outbound HTTP
builder.Services.AddHttpClient<AddressValidationClient>(c => c.BaseAddress = new Uri("https://api.address.gov.example/"))
    .AddStandardResilienceHandler();
// Reuses connections (fewer SNAT ports) and retries transient failures with backoff.
```

---

## Which One Should I Use?

| Need | Use |
|---|---|
| Private access to PaaS data services in prod | Private endpoint + private DNS zone + public access disabled |
| Cheap restriction in dev/test | Service endpoints + service firewall |
| App Service/Functions calling private resources | VNet integration (Route All) |
| Only Front Door may reach the app | Front Door Premium Private Link, or access restrictions with `AzureFrontDoor.Backend` + `X-Azure-FDID` header check |
| Stable outbound IP | NAT Gateway (or Azure Firewall) |
| Central egress inspection | Azure Firewall in hub with UDRs |
| On-prem users/systems | VPN Gateway or ExpressRoute + DNS Private Resolver |
| Admin access to VMs | Azure Bastion |

---

## Common Mistakes

**DNS**
- Private endpoint created, private DNS zone not linked → still resolves public IP.
- Hard-coding private IPs in connection strings.

**Design**
- Overlapping CIDRs; subnets too small; assuming transitive peering.
- Forgetting pipelines/agents also need network access after public access is disabled.

**Security**
- App still reachable on `*.azurewebsites.net`, bypassing the WAF.
- RDP/SSH open to the internet.

**Performance**
- Creating `HttpClient` per request → SNAT port exhaustion on App Service.

---

## Try It Yourself

**Exercise 1 (easy):** Plan subnets for a VNet `10.30.0.0/16` that needs: App Service integration (up to 30 instances), Function integration (up to 50 instances), private endpoints (~20), and a Container Apps environment. Give CIDRs.

**Exercise 2 (medium):** After a private endpoint for Key Vault was added and public access disabled, the API logs `ForbiddenByConnection` / connection refused, while it worked locally. List the checks in order.

**Exercise 3 (easy):** Explain why a private endpoint gives better data exfiltration protection than a service endpoint.

### Answers

**1.** Example: `snet-app-integration` 10.30.1.0/26 (64 IPs, 59 usable, room for 30 instances + upgrades), `snet-func-integration` 10.30.1.128/25 (128 IPs for 50 instances + headroom), `snet-private-endpoints` 10.30.2.0/26 (59 usable; private endpoints need one IP each, some services more), `snet-aca` 10.30.4.0/23 (Container Apps workload-profiles minimum is /27; /23 gives growth). Leave free space for future subnets.

**2.** (1) From the App Service console run `nameresolver kv-cps-prod.vault.azure.net` - private IP? If public: link `privatelink.vaultcore.azure.net` to the VNet / fix DNS zone group. (2) Is VNet integration configured and Route All enabled? (3) NSG on the PE subnet allows 443 from the integration subnet? (4) Private endpoint connection status **Approved**? (5) Then RBAC (Key Vault Secrets User). Locally it worked because developer access used a different network path (dev vault or allowed IP).

**3.** A service endpoint allows the subnet to reach the whole service type (any storage account in the region, including an attacker's) unless further restricted by service endpoint policies. A private endpoint maps to one specific resource, so traffic from the VNet via that endpoint can only reach your resource, and you can block public egress to storage entirely.

---

## Interview Questions

### Q1. ⭐ What is the difference between a service endpoint and a private endpoint?

> **Answer:** A service endpoint lets a subnet reach a PaaS service's public endpoint over the Azure backbone and lets the service firewall allow that subnet; the public endpoint remains. A private endpoint is a NIC with a private IP in your VNet mapped to one specific resource via Private Link; you can disable public access, reach it from peered and on-premises networks, but must configure private DNS.

---

### Q2. ⭐ Why does DNS matter so much for private endpoints?

> **Answer:** Clients keep using the normal FQDN. A CNAME to the `privatelink` zone plus a private DNS zone linked to the VNet makes the name resolve to the private IP. If the zone isn't linked, or custom DNS doesn't forward to Azure DNS, the name resolves to the public IP and the connection fails when public access is disabled.

---

### Q3. ⭐ What's the difference between VNet integration and a private endpoint for App Service?

> **Answer:** VNet integration is outbound: it lets the app call resources inside or through the VNet using a delegated subnet. A private endpoint on the app is inbound: it gives the app a private IP so clients can reach it privately and public access can be disabled.

---

### Q4. What is an NSG and how are rules evaluated?

> **Answer:** A stateful layer-4 firewall on a subnet or NIC. Rules are evaluated by priority from lowest number to highest; the first match allows or denies. Default rules allow intra-VNet and load balancer traffic and deny other inbound. If both subnet and NIC NSGs exist, both must allow the traffic.

---

### Q5. What is SNAT port exhaustion and how do you fix it?

> **Answer:** Outbound connections from a shared public IP use SNAT ports; too many new connections exhaust them, causing intermittent timeouts. Fix by reusing connections (IHttpClientFactory, singleton SDK clients), using private endpoints for Azure services, and adding a NAT Gateway for more SNAT capacity.

---

### Q6. Explain hub-spoke topology.

> **Answer:** A central hub VNet hosts shared services (Azure Firewall, VPN/ExpressRoute gateways, DNS resolver, Bastion) and is peered with workload spoke VNets. UDRs send spoke traffic through the hub firewall. It centralizes security and connectivity; Azure Virtual WAN offers a managed variant.

---

Prev: [RBAC, Service Principals and Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md) · Up: [Azure](README.md) · Next: [Load Balancer, Application Gateway, Front Door and WAF](05-Azure-Traffic-Routing-Load-Balancer-Application-Gateway-Front-Door-and-WAF.md)

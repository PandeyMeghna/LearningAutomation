# Azure Containers: Container Apps, ACR and AKS

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Containers on Azure: The Big Picture](#1-containers-on-azure-the-big-picture)
- [2. Azure Container Registry (ACR)](#2-azure-container-registry-acr)
- [3. Azure Container Apps](#3-azure-container-apps)
- [4. Container Apps Scaling, Revisions and Jobs](#4-container-apps-scaling-revisions-and-jobs)
- [5. Azure Kubernetes Service (AKS)](#5-azure-kubernetes-service-aks)
- [6. AKS in Production: Identity, Networking, Scaling and Upgrades](#6-aks-in-production-identity-networking-scaling-and-upgrades)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

A **container** packages your app with everything it needs (runtime, libraries, config defaults) into an **image** that runs the same way everywhere. Azure offers several places to run containers. This note focuses on the three you will meet most in .NET enterprise work:

- **Azure Container Registry (ACR)** - a private registry that stores your images.
- **Azure Container Apps (ACA)** - serverless containers: you give it an image, it handles scaling (including to zero), HTTPS ingress, revisions and traffic splitting, built on Kubernetes but **without** you managing Kubernetes.
- **Azure Kubernetes Service (AKS)** - managed Kubernetes when you need full control of the orchestration platform.

Docker and Kubernetes concepts themselves (Dockerfile, pods, deployments) are covered in [02-Docker](../02-Docker/README.md) and [03-Kubernetes](../03-Kubernetes/README.md); this note covers the **Azure-specific** parts and production practices.

> **Remember:** Build the image once → push to **ACR** → pull with a **managed identity** (`AcrPull`, no admin user) → run on **Container Apps** (default) or **AKS** (when you need Kubernetes itself). Use **revisions** (ACA) or **rolling/canary deployments** (AKS) for safe releases.

**Before you read this:** [06 - App Service](06-Azure-Compute-VMs-App-Service-Deployment-Slots-and-Scaling.md), [03 - Managed Identities](03-Azure-Access-Control-RBAC-Service-Principals-and-Managed-Identities.md), [04 - Networking](04-Azure-Networking-VNet-Subnets-NSG-DNS-and-Private-Endpoints.md); basic Docker.

---

## 1. Containers on Azure: The Big Picture

### 🧭 In a Nutshell

| Service | What it is | Use when |
|---|---|---|
| App Service (containers) | Run a single container image as a web app | You like App Service features (slots) and have one web container |
| **Container Apps** | Serverless container platform (Kubernetes + KEDA + Envoy + Dapr under the hood, fully managed) | Microservices, APIs, background workers, event-driven jobs |
| **AKS** | Managed Kubernetes control plane; you manage node pools, add-ons, manifests | Large platforms, custom operators, service mesh, strict K8s portability |
| Container Instances (ACI) | Run a single container group on demand, no orchestration | Short tasks, simple sidecar-free jobs, burst for AKS (virtual nodes) |
| Azure Functions on Container Apps | Functions programming model in containers | Functions + containers |

### 🌍 Real-Life Analogy

A container image is a **shipping container**: standard size, works on any ship/truck/train. **ACR** is the **port warehouse** storing containers. **Container Apps** is a **logistics company** you hand containers to - they handle ships and routes. **AKS** is **owning your own fleet of ships** with a managed harbor master: more control, more work.

### 🔑 Key Takeaways

- Default to **Container Apps** for containerized .NET services; choose **AKS** for platform-level control.

---

## 2. Azure Container Registry (ACR)

### 🧭 In a Nutshell

**ACR** is a managed, private, OCI-compliant registry for container images and Helm charts. Image reference: `acrcpsprod.azurecr.io/cps/case-api:1.4.2`.

### 🎯 Why Do We Need It?

Public registries (Docker Hub) have rate limits and aren't private. ACR keeps images close to your compute (fast pulls), integrates with Entra ID, private endpoints, geo-replication and vulnerability scanning (Defender for Containers).

### ⚙️ How It Actually Works

| Feature | Tier | Purpose |
|---|---|---|
| Basic / Standard / Premium SKUs | - | Storage/throughput; Premium adds private endpoints, geo-replication, zone redundancy, content trust |
| **ACR Tasks** (`az acr build`) | All | Build images in Azure (no local Docker), base image update triggers |
| Geo-replication | Premium | One registry name, replicas in multiple regions |
| Private endpoint | Premium | Pull images privately |
| Retention / purge policies | - | Delete old untagged images |
| Artifact cache | - | Cache upstream images (e.g. `mcr.microsoft.com`) in ACR |

**Authentication:** disable the **admin user**; compute pulls with a **managed identity** that has the `AcrPull` role; pipelines push with `AcrPush` via workload identity federation.

**Tagging:** use **immutable, unique tags** (`1.4.2`, git SHA `a1b2c3d`) for deployments, never `latest` in production - `latest` makes rollbacks and audits ambiguous.

### 🏭 Real Production Example

`acrcpsprod` (Premium, geo-replicated to North Europe for DR, private endpoint, admin user disabled). The pipeline builds once, tags with the build number and git SHA, scans with Defender for Containers, and the **same image digest** is promoted dev → test → prod.

**Failure:** Container Apps revision failed with `ImagePullBackOff`/"unauthorized". The new environment used a system-assigned identity that didn't have `AcrPull` yet (created in the same deployment, role not propagated). Fix: use a **user-assigned identity** with `AcrPull` granted beforehand.

### 💻 Practical Implementation

```bash
az acr create -g rg-cps-prod-weu -n acrcpsprod --sku Premium --admin-enabled false
az acr build -r acrcpsprod -t cps/case-api:1.4.2 -t cps/case-api:$(git rev-parse --short HEAD) ./src/Cps.Api
az acr repository show-tags -n acrcpsprod --repository cps/case-api -o table
```

A production-grade .NET Dockerfile:

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Cps.Api/Cps.Api.csproj", "Cps.Api/"]
RUN dotnet restore "Cps.Api/Cps.Api.csproj"
COPY . .
RUN dotnet publish "Cps.Api/Cps.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Runtime stage - small image, non-root user
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "Cps.Api.dll"]
```

.NET 8+ can also build images **without a Dockerfile**: `dotnet publish -t:PublishContainer -p:ContainerRepository=cps/case-api`.

### 🔑 Key Takeaways

- ACR + managed identity (`AcrPull`) + immutable tags + vulnerability scanning. Build once, promote the same digest.

---

## 3. Azure Container Apps

### 🧭 In a Nutshell

**Azure Container Apps (ACA)** runs containers without managing servers or Kubernetes. Key building blocks:

| Concept | Meaning |
|---|---|
| **Environment** | Secure boundary (shared VNet, Log Analytics) for a group of container apps - like a mini-cluster |
| **Container app** | A service: one or more containers (+ sidecars/init containers), ingress, scale rules, secrets, identity |
| **Revision** | Immutable snapshot of an app's template (image + settings). New image/template = new revision |
| **Replica** | A running instance (pod) of a revision |
| **Ingress** | Built-in HTTPS endpoint (external or internal-only), TLS, custom domains, traffic splitting |
| **Workload profiles** | Consumption (serverless) or Dedicated (fixed VM sizes, GPUs) compute within the environment |
| **Dapr** (optional) | Sidecar APIs for service invocation, pub/sub, state, bindings |
| **Jobs** | Containers that run to completion: manual, scheduled or event-driven |

### 🎯 Why Do We Need It?

Teams want Kubernetes benefits (containers, scale to zero, service discovery, KEDA event-driven scale, revisions) **without** cluster upgrades, node patching, ingress controller setup and YAML sprawl.

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    subgraph ENV["Container Apps environment (VNet-integrated, internal)"]
      API["case-api<br/>ingress: internal, 2-10 replicas"]
      DOC["document-service<br/>ingress: internal"]
      W["case-worker<br/>no ingress, KEDA Service Bus scaler 0-30"]
      J["Job: nightly-report (cron)"]
    end
    APIM[APIM] -->|https://case-api.internal...| API
    API -->|http://document-service| DOC
    SB[[Service Bus]] --> W
    ENV -.logs.-> LA[Log Analytics]
```

- Apps in the same environment call each other by name (`http://document-service`) via built-in service discovery (Envoy).
- **Secrets** can reference Key Vault (`keyVaultUrl` + identity) and be exposed as env vars or volumes.
- **Health probes:** liveness, readiness, startup (like Kubernetes).
- Environment can be **VNet-integrated** and **internal-only** (no public IP), reachable through APIM/App Gateway/Front Door Private Link.

### 🏭 Real Production Example

The CPS **document-service** (needs a native PDF library, container-first) and the **case-worker** (Service Bus processor) run in `cae-cps-prod-weu` (workload profiles, internal, zone-redundant, VNet `snet-aca`). Both use `id-cps-processor-prod` for ACR pull, Key Vault, Service Bus and Blob.

### 💻 Practical Implementation

```bash
az containerapp env create -g rg-cps-prod-weu -n cae-cps-prod-weu -l westeurope \
  --infrastructure-subnet-resource-id <snet-aca-id> --internal-only true \
  --logs-workspace-id <law-customer-id> --logs-workspace-key <key> --zone-redundant

az containerapp create -g rg-cps-prod-weu -n document-service --environment cae-cps-prod-weu \
  --image acrcpsprod.azurecr.io/cps/document-service:1.4.2 \
  --registry-server acrcpsprod.azurecr.io --registry-identity <uami-resource-id> \
  --user-assigned <uami-resource-id> \
  --ingress internal --target-port 8080 \
  --min-replicas 2 --max-replicas 10 --cpu 1.0 --memory 2Gi \
  --env-vars AZURE_CLIENT_ID=<uami-client-id> ASPNETCORE_ENVIRONMENT=Production
```

### 🔑 Key Takeaways

- ACA = Kubernetes power with serverless operations: environments, apps, revisions, ingress, KEDA scaling, jobs.

---

## 4. Container Apps Scaling, Revisions and Jobs

### 🧭 In a Nutshell

- **Scaling** uses **KEDA** (Kubernetes Event-Driven Autoscaling) rules: HTTP concurrency, TCP connections, CPU/memory, or event sources (Service Bus queue length, Event Hubs lag, Storage queue, Kafka, cron...). Apps can scale to **zero** (except some profiles/settings).
- **Revisions modes:**
  - **Single:** new revision replaces the old automatically once healthy (rolling).
  - **Multiple:** several revisions active simultaneously with **traffic weights** (blue-green / canary) and **revision labels** (`https://case-api---green.<env-domain>`).
- **Jobs:** run-to-completion containers - **manual**, **scheduled** (cron) or **event-driven** (e.g. start one job execution per batch of queue messages).

### ⚙️ How It Actually Works

```mermaid
flowchart LR
    I[Ingress case-api] -->|90%| R1["Revision case-api--v14 (blue)"]
    I -->|10%| R2["Revision case-api--v15 (green, canary)"]
```

KEDA Service Bus scaler for a worker (with managed identity):

```yaml
# Fragment of containerapp YAML (az containerapp update --yaml)
properties:
  template:
    scale:
      minReplicas: 0
      maxReplicas: 30
      rules:
        - name: sb-case-submitted
          custom:
            type: azure-servicebus
            metadata:
              namespace: sb-cps-prod-weu
              queueName: case-submitted
              messageCount: "20"          # target messages per replica
            identity: <uami-resource-id>
```

### 🏭 Real Production Example

- **Canary release of case-api:** deploy revision v15 with 0% traffic → smoke test via its label URL → 10% → watch App Insights (failure rate, latency by `cloud_RoleInstance`/revision) → 50% → 100% → deactivate v14 after 24h. Rollback = set v14 back to 100%.
- **Event-driven job:** large bulk imports from partners arrive as messages on `bulk-import`; an **event-driven job** starts a container per message (up to 10 parallel), runs for up to 2 hours, and exits - better than a long-running HTTP request or a function hitting time limits.

**Failure:** the worker scaled to zero and **never scaled up** after a configuration change. KEDA logs (system logs in Log Analytics, `ContainerAppSystemLogs_CL`) showed `unauthorized` from the Service Bus scaler - the scale rule identity lacked **Azure Service Bus Data Owner/Receiver** permissions needed to read queue metrics. Fix: grant the right role to the identity used by the scaler.

```bash
# Canary
az containerapp revision set-mode -g rg-cps-prod-weu -n case-api --mode multiple
az containerapp update -g rg-cps-prod-weu -n case-api --image acrcpsprod.azurecr.io/cps/case-api:1.5.0 --revision-suffix v15
az containerapp ingress traffic set -g rg-cps-prod-weu -n case-api --revision-weight case-api--v14=90 case-api--v15=10
```

### 🔑 Key Takeaways

- KEDA-based scaling (to zero), revisions with traffic splitting for safe releases, jobs for run-to-completion work.

---

## 5. Azure Kubernetes Service (AKS)

### 🧭 In a Nutshell

**AKS** is Azure's managed Kubernetes. Microsoft runs the **control plane** (API server, etcd, scheduler) - free tier or paid **Standard tier** with an uptime SLA. You run **node pools** (VM scale sets) where your pods execute, and you're responsible for workloads, add-ons, upgrades scheduling and much of the configuration. **AKS Automatic** is a more opinionated mode where Azure manages node provisioning, scaling and many best-practice defaults.

### 🎯 Why Do We Need It?

- Many services with complex networking (service mesh, network policies), custom operators/CRDs, GPU workloads, or a central platform team providing Kubernetes to many app teams.
- Portability with Kubernetes in other environments.

### ⚙️ How It Actually Works

```mermaid
flowchart TB
    subgraph CP["Control plane (managed by Azure)"]
      APIS[API server] --- ETCD[(etcd)] --- SCH[Scheduler]
    end
    subgraph NP1["System node pool (VMSS, zones 1-3)"]
      CORE[CoreDNS, metrics, konnectivity]
    end
    subgraph NP2["User node pool (VMSS, autoscale)"]
      P1[Pod: case-api] --- P2[Pod: case-api] --- P3[Pod: worker]
    end
    APIS --> NP1 & NP2
    ING["Ingress: App Gateway for Containers / NGINX / Istio gateway"] --> P1 & P2
```

Key Azure-specific pieces:

| Area | AKS option |
|---|---|
| Networking | **Azure CNI Overlay** (recommended default: pods get overlay IPs, saves VNet space), Azure CNI (VNet IPs for pods), Azure CNI powered by Cilium (network policy + observability) |
| Ingress | Application Gateway for Containers, managed NGINX (application routing add-on), Istio-based service mesh add-on |
| Identity for pods | **Microsoft Entra Workload ID** (federated service account → user-assigned MI) |
| Cluster access | Entra ID integration + Kubernetes RBAC or Azure RBAC for Kubernetes; local accounts disabled |
| Secrets | **Key Vault Secrets Store CSI driver** add-on |
| Scaling | Horizontal Pod Autoscaler (HPA), **KEDA add-on**, cluster autoscaler / node auto-provisioning |
| Monitoring | Container Insights, Managed Prometheus + Managed Grafana |
| Policy | Azure Policy for AKS (Gatekeeper) |

### 🏭 Real Production Example

The wider enterprise runs a shared AKS platform; the CPS team considered it but chose Container Apps because they have 4 services and no Kubernetes expertise. Another team (with 60 microservices and a platform team) runs on AKS. This is the typical decision.

### 💻 Practical Implementation

```bash
az aks create -g rg-platform-aks -n aks-platform-prod --tier standard \
  --network-plugin azure --network-plugin-mode overlay \
  --enable-oidc-issuer --enable-workload-identity \
  --enable-aad --enable-azure-rbac --disable-local-accounts \
  --zones 1 2 3 --node-count 3 --enable-cluster-autoscaler --min-count 3 --max-count 10 \
  --attach-acr acrcpsprod --enable-addons monitoring,azure-keyvault-secrets-provider
az aks get-credentials -g rg-platform-aks -n aks-platform-prod
```

### 🔑 Key Takeaways

- AKS = managed control plane + your node pools and workloads. Powerful, but you own upgrades, add-ons and cluster security posture.

---

## 6. AKS in Production: Identity, Networking, Scaling and Upgrades

### 🧭 In a Nutshell

Running AKS in production means getting these right: **workload identity**, **network policies and private cluster**, **resource requests/limits**, **probes**, **pod disruption budgets**, **autoscaling**, and **regular upgrades**.

### ⚙️ How It Actually Works

**Workload identity** (no secrets in pods):

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: case-api
  namespace: cps
  annotations:
    azure.workload.identity/client-id: "<uami-client-id>"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: case-api
  namespace: cps
spec:
  replicas: 3
  selector: { matchLabels: { app: case-api } }
  template:
    metadata:
      labels:
        app: case-api
        azure.workload.identity/use: "true"     # webhook injects federated token + env vars
    spec:
      serviceAccountName: case-api
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app: case-api } }
      containers:
        - name: case-api
          image: acrcpsprod.azurecr.io/cps/case-api:1.4.2
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { memory: "512Mi" }
          readinessProbe: { httpGet: { path: /health/ready, port: 8080 }, periodSeconds: 10 }
          livenessProbe:  { httpGet: { path: /health/live,  port: 8080 }, periodSeconds: 20 }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: case-api, namespace: cps }
spec:
  minAvailable: 2
  selector: { matchLabels: { app: case-api } }
```

```bash
# Federate the service account with the user-assigned identity
az identity federated-credential create -g rg-cps-prod-weu --identity-name id-cps-api-prod \
  --name aks-cps-case-api --issuer "$(az aks show -g rg-platform-aks -n aks-platform-prod --query oidcIssuerProfile.issuerUrl -o tsv)" \
  --subject system:serviceaccount:cps:case-api --audiences api://AzureADTokenExchange
```

In .NET, `DefaultAzureCredential` automatically uses `WorkloadIdentityCredential` (via injected `AZURE_FEDERATED_TOKEN_FILE`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`).

**Upgrades:** Kubernetes minor versions are supported for about a year; AKS requires you to keep up. Use auto-upgrade channels (`patch`/`stable`) + planned maintenance windows + node surge, and test in non-prod first. Node OS images update separately (node OS auto-upgrade channel).

### 🏭 Real Production Example (the AKS team)

**Failure:** during a node pool upgrade, the API had a short outage. Cause: no **PodDisruptionBudget** and all replicas on the same node; draining that node killed all pods at once. Fix: PDB `minAvailable: 2`, topology spread across zones, readiness probes so traffic only goes to ready pods.

**Another failure:** pods were **OOMKilled** under load. Container memory limit 512Mi but .NET server GC heap grew larger. Fix: proper requests/limits based on load tests, `DOTNET_GCHeapHardLimit` or container-aware GC settings (.NET respects cgroup limits), and alerting on restarts (`kube_pod_container_status_restarts_total`).

**Troubleshooting toolbox:** `kubectl get events -n cps`, `kubectl describe pod`, `kubectl logs --previous`, Container Insights, AKS **Diagnose and solve problems**, Managed Prometheus/Grafana dashboards.

### 🔑 Key Takeaways

- Workload identity, requests/limits, probes, PDBs, zone spreading, and a disciplined upgrade process are the production baseline for AKS.

---

## Where It's Used in Real Projects

**CPS container pipeline**

```mermaid
flowchart LR
    DEV[git push] --> CI["CI: build, test, dotnet publish container"]
    CI --> SCAN[Defender / Trivy image scan]
    SCAN --> ACR[(ACR: cps/case-api:1.5.0@sha256:...)]
    ACR --> DEVENV[Container Apps dev: single revision]
    DEVENV --> TEST[Container Apps test]
    TEST --> PROD["Container Apps prod: new revision 0% → 10% → 100%"]
```

**Graceful shutdown in .NET containers** (scale-in, revision deactivation, node drain send SIGTERM):

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(30));

public sealed class CaseWorker(ServiceBusClient sb, ILogger<CaseWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await using var processor = sb.CreateProcessor("case-submitted", new() { MaxConcurrentCalls = 8 });
        processor.ProcessMessageAsync += async args =>
        {
            logger.LogInformation("Processing {Id}", args.Message.MessageId);
            await args.CompleteMessageAsync(args.Message, args.CancellationToken);
        };
        processor.ProcessErrorAsync += args => { logger.LogError(args.Exception, "SB error"); return Task.CompletedTask; };

        await processor.StartProcessingAsync(stoppingToken);
        try { await Task.Delay(Timeout.Infinite, stoppingToken); }
        catch (OperationCanceledException) { }
        await processor.StopProcessingAsync();   // finish in-flight messages before exit
    }
}
```

---

## Which One Should I Use?

| Question | Container Apps | AKS | App Service (container) |
|---|---|---|---|
| Kubernetes knowledge needed | Low | High | None |
| Scale to zero | ✅ | Partial (KEDA, node autoscale) | ❌ |
| Access Kubernetes API / CRDs / operators | ❌ | ✅ | ❌ |
| Traffic splitting | Revisions | Ingress/mesh (Istio, Gateway API) | Slots |
| Background workers / jobs | ✅ (KEDA, Jobs) | ✅ | Limited (WebJobs) |
| Ops effort | Low | High | Low |
| Typical team | App teams, few-to-dozens of services | Platform team, many services | Single web app |

---

## Common Mistakes

**Registry**
- ACR admin user enabled and its password shared in pipelines.
- Deploying `:latest` → no traceability, rollbacks pull the wrong image.

**Container Apps**
- Missing scaler identity permissions → workers never scale from zero.
- Ingress set to external when the app should only be reachable via APIM.

**AKS**
- No requests/limits, no PDBs, everything on one node/zone.
- Falling behind on Kubernetes versions until forced upgrades.
- Secrets in plain Kubernetes Secrets/ConfigMaps instead of Key Vault CSI + workload identity.

**.NET in containers**
- Running as root; huge SDK-based runtime images.
- Ignoring SIGTERM → in-flight messages lost during scale-in.

---

## Try It Yourself

**Exercise 1 (easy):** The CPS team has 4 .NET services, no Kubernetes experience, and needs scale-to-zero workers on Service Bus. Pick a platform and justify.

**Exercise 2 (medium):** Describe how to run a canary release of `case-api` on Container Apps and how to roll back.

**Exercise 3 (medium):** A pod in AKS fails to read a Key Vault secret with `DefaultAzureCredential` → "WorkloadIdentityCredential authentication unavailable". List what to check.

### Answers

**1.** Azure Container Apps: managed Kubernetes-based platform without cluster ops, KEDA Service Bus scaler with scale to zero, internal ingress, revisions for safe releases, VNet integration and managed identity support.

**2.** Switch to multiple revision mode; deploy the new image as a new revision with 0% traffic; test it via its revision label/URL; shift 10% traffic; monitor failure rate/latency in Application Insights per revision; increase to 50%/100%; deactivate the old revision later. Rollback: set the old revision back to 100% traffic (it's still running).

**3.** OIDC issuer and workload identity enabled on the cluster; service account annotated with the correct `client-id`; pod labeled `azure.workload.identity/use: "true"` and using that service account (restart pods after changes); federated credential subject exactly `system:serviceaccount:<ns>:<sa>` with the right issuer URL; the identity has **Key Vault Secrets User**; network access to Key Vault (private endpoint/DNS).

---

## Interview Questions

### Q1. ⭐ When would you choose Azure Container Apps over AKS?

> **Answer:** When you want to run containers (APIs, workers, jobs) with autoscaling, scale to zero, revisions and ingress without operating Kubernetes. Choose AKS when you need direct Kubernetes API access, custom operators/CRDs, service mesh control, specific networking, or a platform team serving many workloads.

---

### Q2. ⭐ How should compute services authenticate to ACR?

> **Answer:** With a managed identity (or AKS kubelet identity via `--attach-acr`) granted the `AcrPull` role. Disable the admin user. Pipelines push using workload identity federation with `AcrPush`.

---

### Q3. ⭐ What are revisions in Container Apps?

> **Answer:** Immutable snapshots of a container app's template. In multiple-revision mode several revisions can be active with traffic weights and labels, enabling blue-green and canary releases and instant rollback by shifting traffic.

---

### Q4. What is Microsoft Entra Workload ID in AKS?

> **Answer:** A federation between a Kubernetes service account (via the cluster's OIDC issuer) and an Entra identity (user-assigned managed identity or app registration). Pods exchange their projected service-account token for Entra tokens, so no secrets are stored in the cluster.

---

### Q5. How does Container Apps scale on Service Bus messages?

> **Answer:** With a KEDA `azure-servicebus` scale rule that reads queue/subscription message counts and targets a number of messages per replica, scaling between min and max replicas (including zero). The rule needs credentials (preferably managed identity) with permission to read the entity metrics.

---

### Q6. What production settings are essential for AKS workloads?

> **Answer:** Resource requests/limits, readiness/liveness/startup probes, PodDisruptionBudgets, topology spread across zones, HPA/KEDA autoscaling with cluster autoscaler, workload identity with Key Vault CSI, network policies, private cluster or restricted API access, and a regular upgrade process.

---

Prev: [Azure Functions and Durable Functions](07-Azure-Functions-Triggers-Bindings-Hosting-Plans-and-Durable-Functions.md) · Up: [Azure](README.md) · Next: [API Management](09-Azure-API-Management-Gateway-Policies-Products-and-Security.md)

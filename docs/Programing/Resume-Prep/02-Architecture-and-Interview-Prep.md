# DSA (Dell Sales Application): Architecture Deep Dive and Interview Prep

Sources:
- **DSA Arch with MFEs.png**: the ecosystem diagram (gateways, coordinators, microservices, infrastructure, dependencies).
- **DSA flow.png**: the business flow (quote → order → exception management).
- **Dell.docx**: Customer Details features, interlocks and APIs, plus the Customer High-Level Architecture with **Templates**, **Lookup** and **Security**, and the embedded **Customer Aggregator** diagram.

Every diagram has a tag that says how sure it is:
- **[From PNG]** / **[From doc]**: taken directly from your files.
- **[Illustrative]**: I filled in a realistic implementation detail that isn't in your files. Check these against what you remember before an interview, and drop or adjust anything that doesn't match. These are the parts an interviewer is most likely to probe.

> These diagrams use Mermaid. They render in VS Code (with the "Markdown Preview Mermaid Support" extension), GitHub, Obsidian and Notion.

---

## Table of contents

1. The 60-second pitch
2. Big picture: who uses DSA and what surrounds it
3. The layered architecture (from the MFE diagram)
4. Micro Frontends: how the UI is composed
5. Business flow: quote to order (from the DSA flow diagram)
6. One request end to end: "Create Quote"
7. Customer domain: your area
8. Template-driven forms (Customer Templates)
9. Business rules you implemented (flowcharts)
10. Cross-cutting: security, feature toggles, audit, caching, resilience
11. Messaging: Kafka and RabbitMQ
12. Deployment: CI/CD and PCF
13. VnR / Policy API: frictionless small-dollar returns
14. Technology map: where each tech lives and how you touched it
15. Interview questions with answer points
16. Prep plan

---

## 1. The 60-second pitch

> "I've spent the last four years at EY on Dell's global sales platform, DSA. It's the quote-to-order system for Dell sales reps, order processors, care agents and channel partners across many countries and business units.
>
> The architecture has three tiers. About 80 Angular micro frontends make up the UI. They talk through Nginx to an API Gateway, a Web Gateway and a Payment Gateway. Behind those sits a BFF layer of about 12 orchestrators we call Coordinators, such as the Cart, Quote and Customer Coordinators. The Coordinators call around 80 .NET Core domain microservices, plus Dell enterprise systems like DCQO for quotes and sales orders, OMCS/GCMP for orders, and CPD/CMX for customer master data. Infrastructure is SQL Server, MongoDB and Redis, with Kafka and RabbitMQ for async messaging, all deployed on Pivotal Cloud Foundry.
>
> I worked mainly in the Customer domain. I built the Customer Details MFE on top of a Customer Aggregator API, plus the Address Book, Store and Store Group management, Partner Track validation, and template-driven forms where country and BU rules come from a Template Service instead of being hard-coded. Later I moved to Reverse Commerce, Dell's returns policy platform, where I implemented frictionless small-dollar returns."

---

## 2. Big picture: who uses DSA and what surrounds it

**[From PNG]** Both diagrams show the same structure. Many kinds of users come in through several channels and all end up in the DSA ecosystem, which depends on Dell enterprise systems.

```mermaid
flowchart LR
    subgraph Users["Users"]
        SR["Sales Rep"]
        OP["Order Processor"]
        CA["Care Agent"]
        CP["Channel Partner"]
        CU["Customer<br/>(email / phone)"]
    end

    subgraph Channels["Entry Channels"]
        DSAUX["DSA UX<br/>(Angular shell + MFEs)"]
        CPP["Channel Partner Portal"]
        PREM["Premier<br/>(B2B storefront)"]
        OSC["OSC / DSC"]
    end

    subgraph DSA["DSA Ecosystem (185 of 210 components)"]
        GW["Nginx + Gateways"]
        COORD["Coordinators (BFF)"]
        MS["Domain Microservices"]
        INFRA[("Kafka | RabbitMQ<br/>Redis | MongoDB | SQL Server")]
    end

    subgraph Core["Core Dependencies"]
        DCQO["DCQO Quote / SalesOrder / OBGateway"]
        OMCS["OMCS / GCMP<br/>(order mgmt)"]
        PRICE["GPP / Transact Pricer / DPE"]
    end

    subgraph Support["Supporting Dependencies"]
        CPD["CPD / CMX<br/>(customer master)"]
        CIL["CIL<br/>(Elasticsearch customer index)"]
        SFDC["SFDC<br/>(opportunities)"]
        SAB["Sabrix<br/>(tax)"]
        PCS["PCS<br/>(std configs)"]
    end

    CU -->|calls / emails| SR & CA
    SR & OP & CA --> DSAUX
    CP --> CPP
    DSAUX & CPP & PREM & OSC --> GW
    GW --> COORD --> MS --> INFRA
    MS --> Core
    MS --> Support
```

**How to explain it:** "DSA is the hub. Quotes and orders also come in from other Dell sales tools (Premier, B2B, Nexus, Dell.com, Global Portal), so DSA has to load, view and act on quotes and orders it didn't create. That's why so much of the work is integration."

**Reading the numbers on the PNG**
**[Illustrative]** The labels "185/210", "12/18", "80/100" and "81/91" are most likely *migrated or live components vs total planned*. Check this before you quote the numbers.

---

## 3. The layered architecture (from the MFE diagram)

**[From PNG]** This is your MFE diagram redrawn as layers. Learn to draw it from memory in about 3 minutes.

```mermaid
flowchart TB
    subgraph L1["1 - Presentation: MFEs + UX apps (81 of 91)"]
        direction LR
        M1["Shipment"] --- M2["Contact"] --- M3["Quote"] --- M4["Contract"] --- M5["Goal"]
        M6["MCC Item"] --- M7["Quote Checkout Price"] --- M8["CDS"] --- M9["Item Price"] --- M10["SFDC"]
        M11["DFS"] --- M12["Quote UX"] --- M13["Sales Order UX"] --- M14["POM UX"] --- M15["Bulk UX"]
    end

    subgraph L2["2 - Edge: Nginx + Entry Gates"]
        direction LR
        NG["Nginx<br/>reverse proxy / TLS / routing"]
        APIGW["API Gateway<br/>(system and partner APIs)"]
        WEBGW["Web Gateway<br/>(UX traffic, auth, feature flags)"]
        PAYGW["Payment Gateway<br/>(isolated, PCI)"]
        NG --> APIGW & WEBGW & PAYGW
    end

    subgraph L3["3 - Orchestration: Coordinators / BFF (12 of 18)"]
        direction LR
        C1{{"Cart"}} --- C2{{"Quote"}} --- C3{{"SalesOrder"}} --- C4{{"Order"}}
        C5{{"Bulk"}} --- C6{{"Customer"}} --- C7{{"Payment"}} --- C8{{"POM"}}
    end

    subgraph L4["4 - Core Domain Microservices (80 of 100)"]
        direction LR
        D1{{"Cart"}} --- D2{{"Quote"}} --- D3{{"Sales Order"}} --- D4{{"Pricing"}} --- D5{{"Shipping"}} --- D6{{"Special Pricing"}}
        D7{{"Product"}} --- D8{{"Customer"}} --- D9{{"CFO"}} --- D10{{"Contract"}} --- D11{{"Order Workflow"}} --- D12{{"Commerce"}}
        D13{{"Payment"}} --- D14{{"Cust Account"}} --- D15{{"Order"}} --- D16{{"Flex Billing"}} --- D17{{"APOS"}}
    end

    subgraph L5["5 - Cross-Cutting Services"]
        direction LR
        X1["BCT"] --- X2["Lector"] --- X3["Stow"] --- X4["Int. Msg"] --- X5["Content"] --- X6["Global Info"] --- X7["Security"] --- X8["Notifications"]
    end

    subgraph L6["6 - Infrastructure"]
        direction LR
        K[["Kafka"]] --- R[["RabbitMQ"]] --- RD[("Redis")] --- MG[("MongoDB")] --- SQ[("SQL Server")]
    end

    L1 -->|HTTPS| L2
    L2 --> L3
    L3 --> L4
    L3 -.-> L5
    L4 -.-> L5
    L4 --> L6

    NONDSA["Non-DSA services:<br/>DSC, Nexus, BidBuilder, CCP"] --> APIGW
```

### What each layer does and why it exists

| Layer | Responsibility | Why it's separate | Interview line |
|---|---|---|---|
| **MFEs** | Self-contained UI features, built and deployed independently | 15+ teams ship without waiting on each other | "Each MFE is its own Angular app with its own pipeline, loaded into a host shell at runtime." |
| **Nginx** | Single entry point: TLS, routing to gateways, serving static MFE bundles | Keeps gateways free of edge concerns | "Nginx routes `/api/*` to the gateways and serves the MFE `remoteEntry` bundles." |
| **API Gateway** | Entry for system-to-system and non-DSA callers (DSC, Nexus, BidBuilder, CCP) | Different auth (service credentials), throttling | "External Dell tools hit DSA through the API Gateway, never the coordinators directly." |
| **Web Gateway** | Entry for the DSA UX: auth/session, **feature toggles (FT1/FT2)** | One place for UI concerns | "Feature flags are evaluated at the Web Gateway, so the UI and services stay flag-free." **[From doc]** |
| **Payment Gateway** | Isolated path for payment calls | PCI scope reduction | "Payment traffic is isolated so the rest of DSA stays out of PCI scope." |
| **Coordinators (BFF)** | Aggregate many domain calls into one UI-shaped response | UI makes 1 call instead of 6–8; domain services stay pure | "The Customer Coordinator / Aggregator fans out to Customer, Account, MyAccount and Financial APIs in parallel." |
| **Domain microservices** | One business capability each, owning its own data | Independent scaling, deploys, ownership | "Pricing scales differently from Customer, so they're separate services." |
| **Cross-cutting** | Security (rights), Notifications, Content, Global Info, BCT (settings) | Shared, not duplicated | "Every service calls Security for rights; Global Info serves country/BU metadata." |
| **Infrastructure** | Messaging (Kafka, RabbitMQ), cache (Redis), storage (Mongo, SQL) | Polyglot persistence: right store for each job | See section 14. |

### MFEs from other teams hosted inside DSA

**[From PNG]** The bottom-left of the diagram shows that DSA's shell also hosts MFEs owned by *other* Dell apps:

```mermaid
flowchart LR
    subgraph OSC["MFEs from DSC (OSC)"]
        A1["Add Item"]
        A2["Product Search"]
        A3["Product Configuration"]
    end
    subgraph PRE["MFEs from Premier"]
        B1["Std. Config / Product Config"]
        B2["Collab Connect"]
    end
    subgraph OTH["Other MFEs"]
        C1["OEP"]
        C2["CARDS MFE"]
    end
    SHELL["DSA UX Shell<br/>(host application)"]
    A1 & A2 & A3 --> SHELL
    B1 & B2 --> SHELL
    C1 & C2 --> SHELL
    SHELL -->|"DSA MFEs exposed outward"| CPP["Channel Partner Portal"]
```

**Key point:** reuse works both ways. DSA consumes other teams' MFEs, and DSA's MFEs (Customer Details, Create Customer/Address/Contact) are hosted in OSC, Premier and the Partner Portal. That's why the doc says: *"Ensure that the MFE can be hosted in multiple applications."*

---

## 4. Micro Frontends: how the UI is composed

**[Illustrative]** The usual Angular MFE setup is Webpack Module Federation, or Native Federation on Angular 17. Confirm which one DSA used.

```mermaid
flowchart TB
    subgraph Browser
        SHELL["Host Shell (Angular)<br/>- top nav, left menu<br/>- auth context<br/>- router"]
        subgraph Loaded["Remotes loaded at runtime"]
            CD["Customer Details MFE"]
            AB["Address Book MFE"]
            ST["Store & Track MFE"]
            QT["Quote MFE"]
        end
        BUS(["Shared event bus / shared service<br/>(e.g. customerSelected$)"])
    end

    MANIFEST["mfe-manifest.json<br/>(name to remoteEntry URL, per env)"]
    CDN["Nginx / static hosting<br/>remoteEntry.js per MFE"]

    SHELL -->|1. read| MANIFEST
    SHELL -->|2. loadRemoteModule| CDN
    CDN --> CD & AB & ST & QT
    CD <-->|events| BUS
    AB <-->|events| BUS
    ST <-->|events| BUS
    QT <-->|events| BUS
```

**How to explain it:**
1. The shell reads a manifest that maps each MFE name to its `remoteEntry.js` URL, per environment.
2. When the route activates, the shell lazy-loads the remote module.
3. **Shared singletons** (Angular core, RxJS, the design-system library) load once so versions don't clash.
4. MFEs never import each other. They communicate through **inputs/outputs**, **custom DOM events** or a **shared RxJS service** (for example `customerSelected$` emitted by Customer Search and consumed by Quote).
5. Each MFE has its own repo/pipeline and its own PCF deployment.

**Pros vs cons (interviewers love this):**

| Pros | Cons and how DSA handled them |
|---|---|
| Independent deploys, team autonomy | Version drift. Fix: shared singletons + a common design library |
| Reuse across DSA / Premier / OSC | Host-specific security. Fix: NTLM vs DI auth, rights checked in both host and DSA |
| Smaller blast radius | E2E testing is harder. Fix: Playwright suites at shell level |
| Incremental migration from legacy (Account Details, CPM were "Legacy") | Duplicate code. Fix: shared libraries |

---

## 5. Business flow: quote to order (from the DSA flow diagram)

**[From PNG]** This is your DSA flow image as a flowchart.

```mermaid
flowchart LR
    CUST(["Customer"]) -->|email/phone| REPS
    subgraph REPS["Internal users"]
        SR["Sales Rep"]
        OPR["Order Processor"]
        CAG["Care Agent"]
    end
    CHP(["Channel Partner"]) --> CPP["Channel Partner Portal"] --> CPQ["DSA CPQ API"]

    REPS --> DRAFT
    OBG["DCQO OBGateway"] -->|New Quote| DRAFT

    subgraph DRAFT["DSA Draft Quote"]
        direction TB
        SRC["Quote types:<br/>POS | MCC | NPOS | ARB<br/>Nexus | APOS | Fed | Upgrade"]
    end

    DRAFT -->|Save Quote| DCQO["DCQO Quote Service"]
    CPQ -->|Create / Save Quote| DCQO
    OTHER["Quotes from other sales tools:<br/>Nexus Tracker | B2B | Premier"] --> DCQO

    DCQO --> QQ

    subgraph QQ["DSA Quoted Quote"]
        direction TB
        LOAD["Loads quotes from:<br/>DSA, DSA Partner, B2B, Premier, Nexus"]
        ACT["Copy as new version | Copy as new quote<br/>Split quote | Merge quote"]
    end

    QQ -->|New Quote| DRAFT
    QQ -->|Export as Std Config| PCS["PCS"]
    PCS <-->|Save / Edit Std Config| STD["DSA Std Config<br/>Price & Product Config"]
    QQ -->|Share Quote / PQTO| PREM["Premier"]
    PREM -.->|View shared quotes| CUST
    PREM -->|Checkout| PCHK["Premier Checkout"]
    QQ -->|Online partner & offline checkout| CHK["DSA Checkout<br/>Online & Offline"]

    CHK --> SO["DCQO SalesOrder"]
    PCHK --> SO
    SO --> OM["GCMP / OMCS"]
    OTHO["Orders from other tools:<br/>B2B | Dell.com | Premier<br/>Global Portal | Nexus Tracker"] --> OM
    OM --> OD

    subgraph OD["DSA Order Details"]
        direction TB
        OLOAD["Loads orders from:<br/>DSA, DSA Partner, B2B, Premier,<br/>Dell.com, Global Portal, Nexus"]
        EXC["Exception management:<br/>Update | Cancel-ReEnter | Cancel-ReBook<br/>Edit | Release Hold | Cancel"]
    end
    EXC -->|Cancel-ReBook creates new quote| OBG
```

### Quote and order lifecycle as a state machine

**[Illustrative]** The state names are my reading of the flow. Check them against the real statuses.

```mermaid
stateDiagram-v2
    [*] --> Draft: Create quote
    Draft --> Draft: Add items / config / customer
    Draft --> Quoted: Save to DCQO
    Quoted --> Draft: Copy as new version
    Quoted --> Quoted: Split / Merge / Copy
    Quoted --> Shared: Share to Premier (PQTO)
    Quoted --> CheckoutStarted: Online / offline checkout
    Shared --> CheckoutStarted: Premier checkout
    CheckoutStarted --> SalesOrder: DCQO SalesOrder created
    SalesOrder --> Order: Booked in OMCS/GCMP
    Order --> OnHold: Credit / compliance hold
    OnHold --> Order: Release hold
    Order --> Order: Update / Edit order
    Order --> Cancelled: Cancel
    Order --> Rebooked: Cancel and rebook
    Rebooked --> Draft: New quote via OBGateway
    Order --> Fulfilled
    Fulfilled --> [*]
    Cancelled --> [*]
```

**Interview line:** "The hard part is that DSA shows quotes and orders created by seven different sales channels, so every screen has to normalize several source formats and still enforce DSA's rules."

---

## 6. One request end to end: "Create Quote"

**[Illustrative]** The exact service calls aren't in your files, but the components are. Use this to show you understand the runtime.

```mermaid
sequenceDiagram
    autonumber
    actor Rep as Sales Rep
    participant UX as Quote MFE (Angular)
    participant NG as Nginx
    participant WG as Web Gateway
    participant QC as Quote Coordinator (BFF)
    participant SEC as Security Service
    participant CUS as Customer Service
    participant PRC as Pricing Service
    participant RD as Redis
    participant DCQO as DCQO Quote
    participant K as Kafka

    Rep->>UX: Click "Create Quote"
    UX->>NG: POST /api/quote (Bearer / NTLM)
    NG->>WG: route
    WG->>WG: Validate session, evaluate feature flags
    WG->>QC: forward + user context
    QC->>SEC: Has right "CreateQuote" for BU?
    SEC-->>QC: allowed
    par Fan-out in parallel
        QC->>CUS: Get customer, store, billing (non-primary fallback)
        CUS->>RD: cache lookup (country/BU rules)
        RD-->>CUS: hit
        CUS-->>QC: customer + billing site
    and
        QC->>PRC: Price items for segment/BU
        PRC-->>QC: prices
    end
    QC->>DCQO: Create quote
    DCQO-->>QC: quoteNumber
    QC-)K: publish QuoteCreated event
    QC-->>WG: 201 quote summary
    WG-->>UX: response
    UX-->>Rep: Navigate to Draft Quote
```

**Talking points:**
- **Parallel fan-out** in the coordinator (`Task.WhenAll` in .NET) keeps latency close to the slowest call instead of the sum of all calls.
- **Security is checked server-side** even though the UI hides the buttons.
- **The cache** covers reference data, never transactional data.
- **The event** lets downstream consumers (reporting, notifications, SFDC sync) react without slowing the user's request.

---

## 7. Customer domain: your area

### 7.1 Customer domain map

**[From doc]** These are the three "paths" from the Customer High-Level Architecture section.

```mermaid
flowchart TB
    subgraph MA["Manage Account path"]
        MA1["All MA MFE components"]
        MA2["MA Customer Search"]
        MA3["Address + Contact creation MFEs + templates"]
        MA4["New End User"]
        MA5["Manage Partner Favorites"]
    end

    subgraph CS["DSA Customer Search path"]
        CS1["Customer search via CIL Elasticsearch"]
        CS2["Select / Change Customer on Quote"]
        CS3["Select / Change Address on Quote"]
    end

    subgraph CDT["DSA Customer Details / Templates (your area)"]
        CD1["Customer Details Vertical UX app<br/>(default host)"]
        CD2["Integrations: AVS, PMC, StrikeIron,<br/>Financial, Funders"]
        CD3["DSA Customer Templates:<br/>Add Customer, Add Address,<br/>Add/Edit Contact MFEs + templates"]
    end

    CIL[("CIL<br/>Elasticsearch index")] --> CS1
    CS2 --> CD1
    CD1 --> CD2
    CD1 --> CD3
    MA3 --> CD3
```

What the integrations do:
- **AVS:** Address Verification Service.
- **StrikeIron:** third-party address/email/phone validation.
- **PMC:** **[Illustrative]** probably Preference Management. Confirm.
- **Funders:** the leasing/financing relationship (DFS).

### 7.2 Customer Details page: Aggregator pattern

**[From doc: embedded diagram]** The Customer Details component calls **one** endpoint on the Web Gateway (Customer Aggregator API). The aggregator fans out to four APIs, and Customer Service calls the **CIL Gateway**.

```mermaid
flowchart LR
    subgraph UX["UX: Customer Details Component"]
        S1["Customer Info"]
        S2["Address Info"]
        S3["Financial Info"]
        S4["My Account Info"]
        S5["Quotes Info"]
        S6["Orders Info"]
        S7["Solutions Info"]
        S8["Notes Info"]
    end

    WG["Web Gateway<br/>route: Customer Aggregator API"]
    AGG(("Customer<br/>Aggregator API"))
    CSA(("Customer<br/>Service API"))
    MYA(("MyAccount API"))
    FIN(("Financial API"))
    ACC(("Account API"))
    CIL(("CIL Gateway"))

    UX -->|single call| WG --> AGG
    AGG --> CSA --> CIL
    AGG --> MYA
    AGG --> FIN
    AGG --> ACC
```

```mermaid
sequenceDiagram
    autonumber
    participant CD as Customer Details MFE
    participant WG as Web Gateway
    participant AG as Customer Aggregator API
    participant CS as Customer Service API
    participant CIL as CIL Gateway
    participant MA as MyAccount API
    participant FI as Financial API
    participant AC as Account API

    CD->>WG: GET /customer-aggregator/{partyId}?bu=...
    WG->>AG: forward (user, BU, flags)
    par
        AG->>CS: Get customer
        CS->>CIL: party, sites, contacts
        CIL-->>CS: customer master data
        CS-->>AG: customer + addresses
    and
        AG->>MA: My Account carts
        MA-->>AG: carts
    and
        AG->>FI: credit limit, balance, currency
        FI-->>AG: financials
    and
        AG->>AC: billing accounts + status
        AC-->>AG: accounts
    end
    AG->>AG: Merge, apply non-primary billing fallback, map BU labels
    AG-->>CD: One view model (sections)
    Note over CD: Each section renders independently.<br/>If Financial fails, only that card shows a warning.
```

**Why an aggregator? (a likely interview question)**
- **Fewer round trips:** one call instead of eight from the browser, which matters for partners on slow networks.
- **UI-shaped response:** the aggregator maps backend models into section view models.
- **Partial failure:** if the Financial API times out, the aggregator returns the other sections with `financial: { error: true }`, and the UI shows an inline warning. *"Show inline warnings instead of silent failures"* is literally in your doc.
- **One place for cross-cutting rules** such as the non-primary billing fallback and BU-specific labels.

### 7.3 Customer Details page structure

**[From doc]**

```mermaid
flowchart TB
    CDP["Customer Details (New MFE)"]
    CDP --> CI["Customer Information<br/>status badge: Active / Hold / Suspended / Deactive<br/>dual-language name (CN/JP/KR)<br/>English company name editable once"]
    CDP --> FI["Financial Information<br/>credit limit, remaining balance,<br/>currency code + symbol"]
    CDP --> LOC["Location Section<br/>Address Book: Billing | Shipping | Delivery | Mailing"]
    CDP --> FUN["Funder<br/>GET /{buId}/customer/{no}/relationship/FUNDER"]
    CDP --> MAC["My Account Carts"]
    CDP --> SET["Settings<br/>(BCT to Store Settings migration)"]
    CDP --> QOS["Quote / Order / Solution<br/>(MFE owned by DSA Reporting team)"]
    CDP --> LEG["Legacy: Account Details,<br/>Customer Preference Management"]
    CDP --> MORE["More Details<br/>(technical IDs hidden by default)"]
```

### 7.4 Customer data relationships (CPD / VCID / Store)

**[From doc + Illustrative]** The terms come from the doc. The cardinalities are my interpretation.

```mermaid
erDiagram
    PARTY ||--o{ PARTY_SITE : has
    PARTY ||--o{ CUSTOMER_ACCOUNT : owns
    CUSTOMER_ACCOUNT ||--o{ BILLING_SITE : has
    BILLING_SITE ||--o{ BILLING_CONTACT : has
    VCID ||--o{ VCID_RELATIONSHIP : contains
    VCID_RELATIONSHIP }o--|| PARTY : references
    STORE ||--|| VCID : "backed by"
    STORE ||--o{ STORE_GROUP : groups
    STORE_GROUP ||--|| CHILD_VCID : "shared COMM-LPUB"
    STORE ||--|| ANCHOR_PARTY : "country-defining"
    STORE ||--o{ PARTNER_TRACK : "Tier1 / Tier2"
    STORE ||--o{ AUDIT_LOG : "changes (Mongo)"
```

**Interview line:** "The Store Address Book is *relationship-driven, not hierarchy-driven*. If a relationship isn't in the VCID it doesn't render, and whether an address is Standard or Related comes from the relationship metadata, not the UI."

---

## 8. Template-driven forms (Customer Templates)

**[From doc]** The doc's design for **DSA Customer Templates**:
- Add Customer / Add Address / Add/Edit Contact MFEs **plus templates**.
- *"Do not hard code any country/BU business logic in the MFE directly. All of it should be data driven."*
- *"Import/Sync the Lookup. Import/Sync the Rules. Transformation from CIL Rules to DSA Rules."*
- *"Template Service to Expose & Serve to the UX/consumers."*
- *"CMDM doesn't Pub/Sub yet, so we need a polling mechanism: ASP.NET Core HostedService / Hangfire."*
- *"SQL, needed for referential integrity. MongoDB for templates if not stored in SQL."*
- *"Near cache: Redis, MemoryCache."*
- Plus: group-level validations, account types, transformations per BU/country, and UX masking.

### 8.1 What "template-driven" means here (two meanings, know both)

| Meaning | What it is | Where it fits in DSA |
|---|---|---|
| **Angular template-driven forms** | Forms defined in the HTML with `ngModel`, `FormsModule`, validators as directives (`required`, `pattern`) | Fine for simple, static forms (search box, notes). |
| **Template/metadata-driven dynamic forms (DSA Customer Templates)** | The **server** sends a JSON template describing fields, labels, order, validators, masks and visibility per country/BU. Angular builds the form at runtime, usually with **Reactive Forms** (`FormGroup` built in code). | Add Customer / Address / Contact across 50+ countries. |

> Interview tip: if they ask "template-driven vs reactive forms?", answer the Angular question first, then say: "In DSA we went further: *server-driven templates*. The form definition itself came from a Template Service, so adding a country meant a data change, not a code release."
>
> **[Check]** Confirm which Angular form API the Customer Template MFEs used. My examples use Reactive Forms because that's the norm for dynamic forms.

### 8.2 Template pipeline: rules from CIL to a rendered form

```mermaid
flowchart LR
    subgraph SRC["Source of truth"]
        CMDM[("CMDM / CIL<br/>rules + lookups")]
    end

    subgraph SYNC["Template Sync (backend)"]
        HS["ASP.NET Core HostedService<br/>or Hangfire recurring job<br/>(polling: CMDM has no pub/sub)"]
        TR["Transformer<br/>CIL rules to DSA rules<br/>(per BU / country / all)"]
    end

    subgraph STORE["Storage"]
        SQL[("SQL Server<br/>referential lookups:<br/>countries, states")]
        MDB[("MongoDB<br/>form templates<br/>(JSON documents)")]
    end

    subgraph SERVE["Serving"]
        TS["Template Service API<br/>GET /templates/{form}?country=&bu="]
        CACHE[("Redis + MemoryCache<br/>near cache")]
    end

    subgraph UXL["UX"]
        MFE["Add Customer / Address / Contact MFE"]
        DF["Dynamic Form Renderer<br/>(Reactive Forms)"]
    end

    CMDM -->|poll every N min| HS --> TR
    TR --> SQL
    TR --> MDB
    TS --> CACHE
    CACHE -.->|miss| MDB
    CACHE -.->|miss| SQL
    MFE -->|country + BU| TS
    TS -->|JSON template| MFE --> DF
```

**Why templates and referential lookups are kept separate (the doc asks this explicitly):**
- **Referential lookups** (countries, states, provinces) need **referential integrity**, so they go in SQL. Many of them are data the UX doesn't need to manage.
- **Templates** are nested, versioned and vary by country, so they fit a **document store** (Mongo).
- Separating them keeps concerns apart: changing a form layout never risks corrupting reference data.

### 8.3 Runtime: rendering the Add Address form for Brazil

```mermaid
sequenceDiagram
    autonumber
    actor U as Sales Rep (BU = Brazil)
    participant MFE as Add Address MFE
    participant TS as Template Service
    participant RC as Redis
    participant MG as MongoDB
    participant LK as Lookup Service (SQL)
    participant AVS as AVS / StrikeIron

    U->>MFE: Open "Add Billing Address"
    MFE->>TS: GET /templates/address?country=BR&bu=BRA&type=BILLING
    TS->>RC: get template:address:BR:BILLING
    alt cache hit
        RC-->>TS: template JSON
    else cache miss
        TS->>MG: find template
        MG-->>TS: template JSON
        TS->>RC: set (TTL)
    end
    TS-->>MFE: fields, labels, validators, masks
    MFE->>LK: GET states for BR (cached)
    LK-->>MFE: states list
    MFE->>MFE: Build FormGroup dynamically
    U->>MFE: Fill form, Save
    MFE->>AVS: Verify address
    AVS-->>MFE: normalized / suggestions
    MFE->>MFE: Client validation from template rules
    Note over MFE: Server re-validates the same rules.<br/>Never trust the client alone.
```

### 8.4 What a template looks like

**[Illustrative]** The shape is realistic, but the exact field names aren't from your files.

```json
{
  "formId": "address.billing",
  "country": "BR",
  "bu": "BRA",
  "version": 7,
  "fields": [
    { "key": "addressLine1", "label": "Address Line 1", "type": "text", "required": true, "maxLength": 60 },
    { "key": "city",         "label": "City",           "type": "text", "required": true },
    { "key": "state",        "label": "State",          "type": "lookup", "lookup": "states", "required": true },
    { "key": "postalCode",   "label": "CEP",            "type": "text", "required": true,
      "pattern": "^\\d{5}-?\\d{3}$", "mask": "00000-000" },
    { "key": "cnpj",         "label": "CNPJ (Federal Tax ID)", "type": "text", "required": true,
      "mask": "00.000.000/0000-00", "sensitive": true },
    { "key": "suframa",      "label": "Suframa",        "type": "text", "required": false,
      "visibleWhen": { "field": "state", "in": ["AM", "RR", "AP", "AC", "RO"] } }
  ],
  "groupValidations": [
    { "rule": "atLeastOne", "fields": ["stateTaxId", "stateTaxExempt"] }
  ]
}
```

The same `formId` for **Japan** would label `state` as "Prefecture" and add "Branch Name". **China** would add District / City / Province. That's exactly what your doc's **Tax & Regional Compliance** section lists.

### 8.5 Angular dynamic form renderer (simplified)

**[Illustrative]** This is code you could write on a whiteboard.

```typescript
// dynamic-form.component.ts
@Component({
  selector: 'dsa-dynamic-form',
  standalone: true,
  imports: [ReactiveFormsModule, NgFor, NgIf, NgSwitch, NgSwitchCase],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <ng-container *ngFor="let f of visibleFields(); trackBy: trackKey">
        <label [for]="f.key">{{ f.label }}</label>
        <ng-container [ngSwitch]="f.type">
          <select *ngSwitchCase="'lookup'" [id]="f.key" [formControlName]="f.key">
            <option *ngFor="let o of lookups[f.lookup!]" [value]="o.code">{{ o.name }}</option>
          </select>
          <input *ngSwitchDefault [id]="f.key" [formControlName]="f.key" [attr.maxlength]="f.maxLength" />
        </ng-container>
        <small *ngIf="form.get(f.key)?.invalid && form.get(f.key)?.touched">{{ f.label }} is invalid</small>
      </ng-container>
      <button type="submit" [disabled]="form.invalid">Save</button>
    </form>`
})
export class DynamicFormComponent implements OnInit {
  @Input({ required: true }) template!: FormTemplate;
  @Input() lookups: Record<string, LookupItem[]> = {};
  @Output() saved = new EventEmitter<Record<string, unknown>>();
  form = new FormGroup({});

  ngOnInit(): void {
    for (const f of this.template.fields) {
      const validators = [
        ...(f.required ? [Validators.required] : []),
        ...(f.pattern ? [Validators.pattern(f.pattern)] : []),
        ...(f.maxLength ? [Validators.maxLength(f.maxLength)] : []),
      ];
      this.form.addControl(f.key, new FormControl('', validators));
    }
  }

  visibleFields(): FieldDef[] {
    return this.template.fields.filter(f =>
      !f.visibleWhen || f.visibleWhen.in.includes(this.form.get(f.visibleWhen.field)?.value));
  }

  trackKey = (_: number, f: FieldDef) => f.key;
  submit() { if (this.form.valid) this.saved.emit(this.form.getRawValue()); }
}
```

### 8.6 Template sync job in .NET (simplified)

**[Illustrative]**

```csharp
public class TemplateSyncService : BackgroundService
{
    private readonly ICmdmClient _cmdm;
    private readonly IRuleTransformer _transformer;
    private readonly ITemplateRepository _repo;      // MongoDB
    private readonly IDistributedCache _cache;       // Redis
    private readonly ILogger<TemplateSyncService> _log;

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(15));
        while (await timer.WaitForNextTickAsync(ct))
        {
            try
            {
                var lastSync = await _repo.GetLastSyncAsync(ct);
                var changedRules = await _cmdm.GetRulesChangedSinceAsync(lastSync, ct); // delta, not full pull
                foreach (var rule in changedRules)
                {
                    var template = _transformer.ToDsaTemplate(rule);   // CIL rule to DSA template
                    await _repo.UpsertAsync(template, ct);             // version++
                    await _cache.RemoveAsync(template.CacheKey, ct);   // invalidate near cache
                }
                await _repo.SetLastSyncAsync(DateTime.UtcNow, ct);
            }
            catch (Exception ex)
            {
                _log.LogError(ex, "Template sync failed; will retry next tick");
            }
        }
    }
}
```

**Trade-off talking point:** polling vs events. "CMDM had no pub/sub, so we polled for deltas with a HostedService/Hangfire. If CMDM later publishes to Kafka, we'd swap the poller for a consumer and keep the same transformer and repository. That's why they're separate classes."

---

## 9. Business rules you implemented (flowcharts)

### 9.1 Non-primary billing fallback (your best story)

**[From doc]**

```mermaid
flowchart TD
    A["Load customer for logged-in BU"] --> B{"Primary billing site<br/>exists in this BU?"}
    B -- Yes --> C["Use primary billing site<br/>Label: 'Primary Billing Address'"]
    B -- No --> D["Fetch non-primary billing sites<br/>GET /api/v1/transact/customer"]
    D --> E{"Any site with Billing Acct No +<br/>Billing Site ID + Billing Contact ID?"}
    E -- No --> F["Disable quote/store actions<br/>show inline warning"]
    E -- Yes --> G["Pick latest created valid site"]
    G --> H["Label: 'Billing Address'"]
    C --> I["Enable: Customer Details, Create Quote,<br/>Create Solution, APOS, Service Card,<br/>Store creation pre-check"]
    H --> I
```

**STAR**
- **S:** Cross-BU customers had no primary billing site in the rep's BU, so reps couldn't quote. Revenue was blocked.
- **T:** Make them transactable without breaking billing rules.
- **A:** Fallback logic in the aggregator/customer layer, applied consistently across 6 flows, released behind a feature toggle BU by BU.
- **R:** `[FILL: blocked-quote tickets down X% / N customers unblocked]`.

### 9.2 Address Book: BU-specific behavior

**[From doc]**

```mermaid
flowchart TD
    AB["Address Book (Store-level)"] --> BT["Billing tab"]
    AB --> ST["Shipping tab"]
    AB --> DT["Delivery tab"]
    AB --> MT["Mailing tab"]

    BT --> BT1["Requires Billing Acct No + Site ID + Contact ID<br/>else row disabled + warning"]
    BT --> BT2["Set billing contact / site as primary"]
    BT --> BT3["Anchor party primary cannot be removed (CPD rule)"]

    ST --> ST1{"MIB BU?<br/>India / Malaysia / Brazil"}
    ST1 -- Yes --> ST2["Customer Account Site level<br/>billing identifiers required"]
    ST1 -- No --> ST3["Party Site level"]
    ST --> ST4["Missing primary: pick valid non-primary"]

    DT --> DT0{"BU in USA4, USA6, PRI, Brazil?"}
    DT0 -- No --> DTX["Tab hidden"]
    DT0 -- Yes --> DT1["Always 'Related' (Standard hidden)<br/>created via quote flow or open search<br/>billing IDs mandatory for Brazil"]

    MT --> MT0{"Japan / Korea / China?"}
    MT0 -- No --> MTX["Tab hidden"]
    MT0 -- Yes --> MT1["Add / remove mailing contacts only<br/>independent of billing/shipping"]

    BT1 & ST2 & DT1 & MT1 --> AUD["Every add / remove: POST /api/v1/auditlog (MongoDB)"]
```

### 9.3 Add billing contact

**[From doc]**

```mermaid
sequenceDiagram
    actor U as User
    participant CD as Customer Details
    participant AB as Address Book (Billing tab)
    participant FL as Add Billing Contact flyout
    participant API as Customer API
    participant AU as Audit Log API (Mongo)

    U->>CD: Open customer
    CD->>AB: Billing tab
    U->>AB: Click "Add Billing Contact"
    AB->>FL: Open flyout
    FL->>FL: Validate billing identifiers present
    alt identifiers missing
        FL-->>U: Inline warning, Save disabled
    else valid
        U->>FL: Save
        FL->>API: Save contact
        API-->>FL: OK
        FL->>AB: Refresh store address book
        API-)AU: POST /api/v1/auditlog (action, user, store, before/after)
    end
```

### 9.4 Create Store pre-check

**[From doc]**

```mermaid
flowchart TD
    A["User clicks Create Store"] --> P["POST /api/v1/store/precheck (CMX)"]
    P --> B{"User has permission?"}
    B -- No --> X1["Blocked: no permission"]
    B -- Yes --> C{"Party country allowed for BU?<br/>GET /lookUp/countryBusinessUnit"}
    C -- No --> X2["Blocked: explicit 'country not supported by BU'"]
    C -- Yes --> D{"Store status<br/>GET /stores/{id}/status"}
    D -- "Active store exists" --> X3["Blocked / use existing"]
    D -- "None, or single deactive store" --> E{"Segment compatible AND<br/>billing or fallback billing site?"}
    E -- No --> X4["Blocked with message"]
    E -- Yes --> OK["Allow Store Creation"]
```

### 9.5 COMM–LPUB linked store groups

**[From doc]**

```mermaid
sequenceDiagram
    actor U as User
    participant SD as Store Details (Groups tab)
    participant SG as Store Group API
    participant VC as Virtual Customer API (CPD)
    participant AU as Audit Log

    U->>SD: Create Store Group (COMM)
    SD->>SG: create(storeId, addresses = all by default)
    U->>SD: Deselect some addresses, Save
    SG->>VC: POST /api/v1/virtualCustomer/create (child VCID)
    VC-->>SG: childVcid
    SG->>SG: Create COMM group (childVcid)
    SG->>SG: Auto-create linked LPUB group (same childVcid)
    SG-)AU: log create
    Note over SG: Later: address change in one group is reflected in the other.<br/>New store address appears unchecked in groups.<br/>Removed store address is removed from all groups.
```

### 9.6 Partner track selection

**[From doc]**

```mermaid
flowchart TD
    A["Click Create Quote"] --> B["Store & Track MFE"]
    B --> C["GET /v1/account/{accountId}/partnertracks (ARD)"]
    C --> D{"Opportunity has a track?"}
    D -- Yes --> E["POST /api/v1/store-track/validate"]
    E --> E1{"Exists in ARD?"}
    E1 -- Yes --> AUTO["Auto-patch track"]
    E1 -- No --> QT["Quote team validation"]
    D -- No --> F{"How many eligible tracks?"}
    F -- "Multiple" --> SEL["User selects (Tier-2 disabled with reason)"]
    F -- "Single Tier-1" --> AUTO
    F -- "Only Tier-2" --> BLK["Create Quote hidden + info message"]
    F -- "Only GSP partner-led stores" --> GSP["Store selector visible, CTAs disabled + explanation"]
```

### 9.7 End-user segment validation

**[From doc]**

```mermaid
flowchart LR
    A["Draft Quote: search end user"] --> B["Load end-user customer details"]
    B --> C["POST /api/v1/customers/settings/hierarchy<br/>(allowed segments for store)"]
    C --> D{"End-user segment allowed?<br/>LPUB to LPUB | COMM to COMM/CNSR | NGOV to NGOV"}
    D -- Yes --> E["Show 'Use in Quote as End User', patch party to quote"]
    D -- No --> F["Hide button + warning"]
```

**Key point:** the allowed-segment matrix comes from the **Store Settings API**, not from code, so the business can change it without a release.

---

## 10. Cross-cutting: security, feature toggles, audit, caching, resilience

### 10.1 Security: one MFE, many hosts

**[From doc]** *"If the MFE is used by Partners, we need to use DI, not NTLM."* and *"OSC → Create Customer permission in OSC → Load Create Customer MFE → DSA Rights Check → API Call → DSA Permission Checks."*

```mermaid
sequenceDiagram
    autonumber
    actor U as User in OSC (or Partner in Partner Portal)
    participant HOST as Host app (OSC / Premier / DSA)
    participant MFE as Create Customer MFE
    participant WG as Web Gateway
    participant SDC as Security DC (rights)
    participant API as Customer API

    U->>HOST: Click "Create Customer"
    HOST->>HOST: Host permission check (OSC owns this)
    alt internal user
        HOST->>MFE: load with NTLM / Windows identity
    else partner
        HOST->>MFE: load with DI (Dell Identity) token
    end
    MFE->>SDC: DSA rights check (CreateCustomer for BU)
    SDC-->>MFE: rights
    MFE->>WG: POST /customer (token)
    WG->>API: forward
    API->>SDC: server-side permission check (never trust UI)
    API-->>MFE: 201 Created
```

Rights from the doc: **Create / Edit Customer, Create / Edit Address, Create / Edit Contact**. There were open questions about **Activate/Deactivate** and **separate partner permissions**, which make a good "design discussion" story: who should own permissions when an MFE is embedded in another app?

**Other security points to mention:**
- Tax data **encrypted at rest, decrypted only when an explicit control flag is passed** [From doc].
- Technical IDs hidden from the default view (moved to "More Details") [From doc].
- **UX masking** for sensitive fields [From doc, Todo list].
- Payment Gateway isolated for PCI [From PNG].
- Audit trail for every change [From doc].
- Angular: built-in XSS sanitization, no `bypassSecurityTrust*` on user data, an HTTP interceptor adds the auth header.
- Secrets (DB connection strings, API keys) come from **PCF service bindings / CredHub (`VCAP_SERVICES`)** and are never committed in `appsettings.json` **[Illustrative: confirm whether CredHub or Vault]**.

### 10.2 Feature toggles (FT1 / FT2) at the Web Gateway

**[From doc]** *"Feature flag evaluated in WebGateway layer. Not a single API, cross-cutting concern."* Used for Delivery flows, audit logs, non-primary logic and MFE enablement.

```mermaid
flowchart LR
    REQ["Request from MFE<br/>(user, BU, country)"] --> WG["Web Gateway"]
    WG --> FF{"Evaluate flags<br/>FT1: NonPrimaryBilling<br/>FT2: DeliveryAddress<br/>... per BU"}
    FF -->|headers / context| DOWN["Coordinator / Service"]
    FF -->|flags payload| MFE["MFE shows / hides features"]
    CFG[("Flag config<br/>per BU / env")] --> FF
```

**Interview line:** "Feature toggles separate *deploy* from *release*. We deployed the non-primary billing code dark, enabled it for one BU, watched errors, then rolled it out BU by BU. Rollback meant flipping a flag, not redeploying."

### 10.3 Audit logging

**[From doc]** `POST /api/v1/auditlog` and `GET /api/v1/auditlog?storeId=`, stored in **MongoDB**, viewable in **Store Details → Audit Log**.

```mermaid
flowchart LR
    A1["Add/remove account"] --> AL
    A2["Add/remove billing / shipping /<br/>delivery / mailing"] --> AL
    A3["Store & store group actions"] --> AL
    A4["Add/remove party to VCID"] --> AL
    AL["Audit Log API"] --> MG[("MongoDB<br/>audit collection<br/>indexed by storeId + timestamp")]
    MG --> UI["Store Details: Audit Log tab"]
```

**Why MongoDB?** Append-only, high write volume, a different payload shape per action type (flexible schema), and queries are simple (by storeId and date). An index on `{ storeId: 1, createdAt: -1 }` covers the read path.

### 10.4 Caching: near cache (MemoryCache + Redis)

**[From doc]** "Near cache: Redis, MemoryCache." The two-level read path below is **[Illustrative]**.

```mermaid
flowchart LR
    REQ["Get lookup / template"] --> L1{"L1: in-process<br/>MemoryCache?"}
    L1 -- hit --> RET["Return (microseconds)"]
    L1 -- miss --> L2{"L2: Redis?"}
    L2 -- hit --> SETL1["Store in L1 (short TTL)"] --> RET
    L2 -- miss --> DB[("SQL / Mongo")]
    DB --> SETL2["Store in Redis (longer TTL)"] --> SETL1
    SYNC["Template sync job"] -.->|invalidate key| L2
```

**What to cache:** countries, states, BU/country rules, templates, settings hierarchy. **What not to cache:** credit balance, order status, anything transactional.

### 10.5 Resilience

**[Illustrative]** These are the standard patterns for this architecture. Present them as "the platform used…" unless you configured them yourself.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures exceed threshold (e.g. 50% in 30s)
    Open --> HalfOpen: after break duration (e.g. 30s)
    HalfOpen --> Closed: trial call succeeds
    HalfOpen --> Open: trial call fails
    note right of Open: Calls fail fast and the fallback runs<br/>(cached data / partial response)
```

| Pattern | Where in DSA | Example |
|---|---|---|
| **Timeout** | Coordinator to CPD/CMX/ARD calls | 2–5 s per downstream call |
| **Retry + exponential backoff** | Idempotent GETs | 3 retries: 200 ms, 400 ms, 800 ms |
| **Circuit breaker** | Flaky dependencies (Financial / AR Credit) | Fail fast, stop hammering the dependency |
| **Fallback / partial response** | Customer Aggregator | Financial card shows a warning, the rest of the page loads |
| **Business fallback** | Non-primary billing | Primary missing, use the latest valid non-primary |
| **Bulkhead** | Payment Gateway isolated | Payment slowness doesn't starve the UI threads |
| **Idempotency** | Create/save quote, returns credit | Idempotency key so a retry doesn't double-create |
| **Graceful UI** | All MFEs | *"Show inline warnings instead of silent failures"* [From doc] |

```csharp
// Program.cs: typed HttpClient with Polly (Microsoft.Extensions.Http.Resilience on .NET 8)
builder.Services.AddHttpClient<IFinancialClient, FinancialClient>(c =>
        c.BaseAddress = new Uri(builder.Configuration["Services:Financial"]!))
    .AddStandardResilienceHandler(o =>
    {
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(3);
        o.Retry.MaxRetryAttempts = 3;
        o.CircuitBreaker.FailureRatio = 0.5;
        o.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(30);
    });
```

---

## 11. Messaging: Kafka and RabbitMQ

**[From PNG]** Both are in DSA's Infrastructure Services. **[From doc]** The Customer team asked *"Do we need eventing/messaging?"*, and CMDM had no pub/sub, which is why the team polled.
**[Illustrative]** The event names and consumers below are typical for this kind of platform. Before an interview, confirm which events existed and say honestly whether your own services produced or consumed any.

```mermaid
flowchart LR
    subgraph Producers
        QS["Quote Service"]
        OS["Order Workflow"]
        CS["Customer Service"]
    end

    subgraph KAFKA["Kafka (event streams, replayable)"]
        T1[["topic: quote-events<br/>QuoteCreated, QuoteUpdated"]]
        T2[["topic: order-status<br/>OrderBooked, OnHold, Cancelled"]]
        T3[["topic: customer-changes<br/>AddressAdded, StoreCreated"]]
    end

    subgraph RABBIT["RabbitMQ (task queues)"]
        Q1[["queue: notifications.email"]]
        Q2[["queue: bulk-quote.jobs"]]
    end

    subgraph Consumers
        RPT["DSA Reporting"]
        SF["SFDC sync"]
        NT["Notification Service"]
        BK["Bulk Coordinator workers"]
    end

    QS --> T1
    OS --> T2
    CS --> T3
    T1 --> RPT & SF
    T2 --> RPT & NT
    T3 --> RPT
    NT --> Q1
    BK --> Q2
```

**Kafka vs RabbitMQ: when to use which**

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed **log**: messages stay after they're read | **Broker/queue**: a message is removed once acked |
| Best for | Event streams, many consumers, replay, high volume (order status, reporting feeds) | Work queues, commands, routing (emails, bulk jobs) |
| Ordering | Per partition (key = quoteNumber keeps one quote's events ordered) | Per queue |
| Scaling consumers | Consumer groups, one consumer per partition | Competing consumers |
| Retry | Retry topic + DLT | Dead-letter exchange |

**Concepts to know:** topics, partitions, partition key, consumer groups, offsets/commit, at-least-once delivery, so **consumers must be idempotent**, the outbox pattern (write the DB row and the event atomically), DLQ.

**Honest framing:** "Kafka and RabbitMQ were part of DSA's infrastructure. Most of my Customer-domain work was synchronous REST through the aggregator, and for CMDM we had to poll because it had no pub/sub. Here's how I'd move that to events…" Then walk through the outbox and an idempotent consumer.

---

## 12. Deployment: CI/CD and PCF

**[From resume/your message]** PCF, production deployments.
**[Illustrative]** The pipeline tools and stages below are typical. Replace them with the real ones (Jenkins, GitLab CI, Concourse or Azure DevOps).

```mermaid
flowchart LR
    DEV["Feature branch"] --> PR["Pull request<br/>code review"]
    PR --> CI["CI build"]
    subgraph CI_STEPS["CI stages"]
        direction TB
        S1["npm ci / dotnet restore"]
        S2["Lint + build"]
        S3["Unit tests: Jest / xUnit"]
        S4["SonarQube quality gate"]
        S5["Security scan (SAST / deps)"]
        S6["Package artifact"]
        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end
    CI --> CI_STEPS
    S6 --> D1["cf push to DEV"] --> D2["QA (Playwright E2E)"] --> D3["Stage / UAT"] --> D4["PROD<br/>blue-green, flag off"]
    D4 --> FLAG["Enable feature flag per BU"]
```

### PCF topology

```mermaid
flowchart TB
    subgraph PCF["Pivotal Cloud Foundry"]
        subgraph ORG["Org: DSA"]
            subgraph SPACE["Space: prod"]
                R["Router / route<br/>customer-aggregator.dsa.dell.com"]
                I1["App instance 1"]
                I2["App instance 2"]
                I3["App instance 3"]
                R --> I1 & I2 & I3
            end
        end
        SB[("Service bindings<br/>Redis | Mongo | SQL | CredHub")]
        I1 & I2 & I3 -.-> SB
    end
    LOG["Logs: cf logs / Splunk / ELK"] -.-> I1
```

```yaml
# manifest.yml  [Illustrative]
applications:
  - name: customer-aggregator-api
    instances: 3
    memory: 1G
    buildpacks: [dotnet_core_buildpack]
    routes:
      - route: customer-aggregator.dsa.example.com
    env:
      ASPNETCORE_ENVIRONMENT: Production
    services:
      - dsa-redis
      - dsa-mongo
      - dsa-credhub-secrets
```

### PCF vs Docker / Kubernetes (you'll get asked this)

| PCF | Kubernetes / Docker |
|---|---|
| `cf push` + buildpack builds the container for you | You write a `Dockerfile` and build/push the image |
| App instance | Pod |
| `manifest.yml` | Deployment + Service YAML |
| `cf scale -i 5` / autoscaler | `replicas` / HorizontalPodAutoscaler |
| Route + Gorouter | Service + Ingress (often Nginx ingress) |
| Service binding, `VCAP_SERVICES`, CredHub | Secret / ConfigMap / external secret store |
| Org / Space | Namespace |
| Health check | Liveness / readiness probes |
| Blue-green with two apps + route swap | Rolling update / blue-green with labels |

**Line:** "PCF is an opinionated PaaS on top of containers. It handles image building, routing and scaling. On Kubernetes I'd own the Dockerfile and manifests myself, but the concepts map one to one."

---

## 13. VnR / Policy API: frictionless small-dollar returns

**[From your message]** VerifyAndReview, aka Policy API, aka Streamliner. It handles cancellations and returns for consumer and commercial orders: Return / Credit / Exchange. Your feature: **orders under $50 get full credit (frictionless)**.
**[Illustrative]** Everything else in this section is a realistic design to discuss. Replace it with the real rules and services.

### 13.1 Context

```mermaid
flowchart LR
    C(["Customer (consumer / commercial)"]) --> CH["Dell.com returns page<br/>or Care Agent tool"]
    CH --> VNR["VnR / Policy API<br/>(Streamliner)"]
    VNR --> OD["Order Service<br/>(order value, items, delivery date)"]
    VNR --> RULES[("Policy rules<br/>config per region / segment")]
    VNR --> DEC{"Decision"}
    DEC --> RET["Return<br/>(label + RMA)"]
    DEC --> CR["Credit / Refund<br/>(payment / credit service)"]
    DEC --> EX["Exchange<br/>(new order)"]
    DEC --> MR["Manual review queue"]
    RET & CR & EX --> NOTIF["Notification"]
```

### 13.2 Policy decision with the small-dollar rule

```mermaid
flowchart TD
    A["Return / cancel request"] --> B["Load order: value, segment, region,<br/>delivery date, items"]
    B --> C{"Within return window?"}
    C -- No --> REJ["Reject with reason"]
    C -- Yes --> D{"Feature flag: SmallDollar ON<br/>for this region?"}
    D -- No --> STD["Standard policy evaluation"]
    D -- Yes --> E{"Order / line value under threshold?<br/>(USD 50, configurable per currency)"}
    E -- No --> STD
    E -- Yes --> F{"Guardrails OK?<br/>customer not over N frictionless<br/>returns in X days"}
    F -- No --> STD
    F -- Yes --> G["FRICTIONLESS:<br/>full credit, no manual review"]
    STD --> H{"Rule result"}
    H --> R1["Return"]
    H --> R2["Credit"]
    H --> R3["Exchange"]
    H --> R4["Manual review"]
    G --> AUD["Audit + metrics<br/>(auto-approved count, value)"]
```

### 13.3 Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Cu as Customer
    participant UI as Returns UI
    participant VNR as Policy API (VnR)
    participant ORD as Order Service
    participant CFG as Rules / Config
    participant CRD as Credit Service
    participant N as Notification

    Cu->>UI: Request return for order line
    UI->>VNR: POST /returns/evaluate (Idempotency-Key)
    VNR->>ORD: Get order details
    ORD-->>VNR: value = 32.99 USD, consumer, delivered 5 days ago
    VNR->>CFG: Get thresholds + guardrails (cached)
    CFG-->>VNR: threshold = 50, maxPer90d = 3
    VNR->>VNR: Evaluate: under threshold, guardrails OK, FRICTIONLESS
    VNR->>CRD: Issue full credit (idempotent)
    CRD-->>VNR: creditId
    VNR-)N: Send confirmation
    VNR-->>UI: decision = CREDIT, frictionless = true
    UI-->>Cu: "Refund issued, no need to ship the item"
```

**Design points to talk about:**
- **The threshold is config, not code.** It can vary by currency/region and changes without a release.
- **Idempotency key:** a double-click or retry never issues credit twice.
- **Guardrails:** stop abuse (frequency cap per customer).
- **Feature flag** for a staged rollout by region.
- **Metrics:** auto-approval rate and dollars auto-credited, which feed the business case.
- **Business reason:** handling a sub-$50 return manually (agent time + reverse logistics) costs about as much as the item itself.

**Result line for the resume:** `[FILL: X% of returns auto-approved, Y agent hours/month saved, resolution time from N days to minutes]`.

---

## 14. Technology map: where each tech lives and how you touched it

Fill in the last column honestly. It's your script for "have you used X?"

| Technology | Where it is in DSA | Source | Your touchpoint (fill in) |
|---|---|---|---|
| Angular 14–17 | All MFEs | Resume | Built 10+ MFEs: Customer Details, Address Book, Store & Track, My Customers |
| Micro Frontends | 81 MFEs, cross-app hosting | PNG | Customer MFEs hosted in DSA / OSC / Premier |
| Reactive / dynamic forms | Customer Templates | Doc | `[FILL]` |
| RxJS | MFE state, events | Resume | `[FILL]` |
| .NET Core Web API | Aggregator + domain services | Resume, doc | Customer Aggregator / Customer APIs `[FILL: confirm]` |
| BFF / Aggregator | Coordinators, Customer Aggregator API | PNG, doc | `[FILL]` |
| Nginx | Edge proxy | PNG | Aware / config? `[FILL]` |
| API / Web / Payment Gateway | Entry gates | PNG | Web Gateway routes + feature flags `[FILL]` |
| Redis + MemoryCache | Near cache for lookups/templates | PNG, doc | `[FILL]` |
| MongoDB | Audit logs, templates | Doc | Audit log integration `[FILL]` |
| SQL Server | Referential lookups | PNG, doc, resume | `[FILL]` |
| Elasticsearch (CIL) | Customer search | Doc | Consumed via CIL Gateway |
| Kafka / RabbitMQ | Infra messaging | PNG | `[FILL: honest: consumer/producer/none]` |
| HostedService / Hangfire | Template / lookup sync polling | Doc | `[FILL]` |
| Feature toggles | Web Gateway FT1/FT2 | Doc | Non-primary billing rollout `[FILL]` |
| PCF | Hosting | Resume | Prod deployments |
| Security (NTLM / DI / rights) | Security DC, host vs DSA permissions | Doc | `[FILL]` |
| Jest / Jasmine / Playwright | Testing | Resume | `[FILL]` |
| Encryption of tax data | Customer API | Doc | `[FILL]` |

---

## 15. Interview questions with answer points

### Architecture
| Question | Answer points |
|---|---|
| Walk me through your architecture | Draw section 3 top to bottom, then trace "Create Quote" (section 6) |
| Why a BFF / aggregator? | Fewer round trips, UI-shaped models, partial failure, one place for rules (7.2) |
| How do MFEs communicate? | Inputs/outputs, custom events, shared RxJS service, never direct imports (section 4) |
| How do you share dependencies across MFEs? | Federation shared singletons, common design library |
| How is an MFE hosted in another app securely? | NTLM vs DI, rights checked in both host and DSA (10.1) |
| SQL vs Mongo, how did you decide? | Referential integrity vs flexible documents; templates/audit in Mongo (8.2, 10.3) |
| How did you avoid hard-coding 50 countries' rules? | Template Service + settings hierarchy + cache (section 8) |
| Polling vs events? | CMDM had no pub/sub, so HostedService/Hangfire delta poll; would move to Kafka + outbox |

### Angular
| Question | Answer points |
|---|---|
| Template-driven vs reactive forms | ngModel/HTML vs FormGroup in code; reactive for dynamic/complex, which is why our server-driven templates used it (8.1) |
| Build a form from JSON | Section 8.5 code |
| Change detection | Default vs OnPush, signals (v16+), `trackBy`, async pipe |
| switchMap vs mergeMap vs concatMap vs exhaustMap | Search (cancel previous) / parallel / ordered / ignore while busy (e.g. Save button) |
| Interceptors | Auth header, error toast, correlation ID |
| Performance with big address lists | Pagination (doc: differs by address type), virtual scroll, OnPush |

### Backend / distributed
| Question | Answer points |
|---|---|
| A downstream API is down | Timeout, retry, circuit breaker, fallback, inline warning (10.5) |
| Parallel calls in .NET | `Task.WhenAll`, a cancellation token per request |
| Idempotency | Idempotency key on create quote / credit issue |
| Caching strategy | Two-level near cache, TTL, invalidate on sync (10.4) |
| Kafka basics | Topics, partitions, keys, consumer groups, at-least-once, outbox, DLQ (section 11) |
| Feature flags | Decouple deploy from release, per-BU rollout, kill switch (10.2) |

### DevOps / security
| Question | Answer points |
|---|---|
| How do you deploy? | Pipeline + PCF `cf push` + blue-green + flags (section 12) |
| PCF vs Kubernetes | Mapping table (section 12) |
| Where are secrets kept? | Service bindings / CredHub / Vault, never in git, rotated, least privilege |
| Protecting PII and tax data | Encrypt at rest, decrypt on explicit flag, masking, audit, hide IDs |

### Behavioral (STAR)
- **Hardest problem:** non-primary billing fallback (9.1).
- **Design disagreement:** who owns permissions when an MFE is embedded in OSC (10.1).
- **Business impact:** frictionless returns (section 13) with your real numbers.
- **Production issue:** `[FILL: a real incident you handled during a release]`.

### AI (what you can truthfully say)
1. **Dialogflow NLP chatbot** at FreshBox: intents, entities, webhook fulfillment in ASP.NET Web API. This is real.
2. **AI-assisted development:** only the tools you actually used (Copilot / ChatGPT / Claude) for Jest tests, Playwright scripts, refactoring.
3. **Design proposals** (present them as ideas, not shipped work):
   - Fraud/risk score in the Policy API, so frictionless returns could safely go above $50.
   - An LLM that maps CIL rules to DSA templates (section 8), with human review before publishing.
   - Natural-language customer/quote search over the CIL Elasticsearch index (RAG).
   - A care-agent copilot that summarizes order history and suggests Return / Credit / Exchange.

---

## 16. Prep plan (2 weeks)

1. **Days 1–2:** Go through every **[Illustrative]** and `[FILL]` tag. Fix anything that differs from what DSA really did, and collect real numbers (file 01, section 4).
2. **Days 3–4:** Draw sections 3, 5 and 7.2 from memory, 3 minutes each. Say the "Create Quote" sequence (section 6) out loud.
3. **Days 5–6:** Build the dynamic form renderer (8.5) in a small Angular app from a JSON file. Then you have hands-on proof for template-driven forms.
4. **Days 7–9:** A .NET Kafka producer/consumer with Docker Compose, deployed to local Kubernetes (Docker Desktop or kind). That makes Kafka, Docker and K8s hands-on for you.
5. **Days 10–11:** A small AI project, an LLM API + RAG in .NET/Angular (your `12-AI-for-Developers` folder).
6. **Days 12–14:** Mock interviews on section 15.

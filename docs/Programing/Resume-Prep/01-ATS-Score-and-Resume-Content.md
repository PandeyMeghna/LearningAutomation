# ATS Score and Resume Content

Source files read: Resume.pdf, Dell.docx, DSA Arch with MFEs.png, DSA flow.png.

Nothing here changes your resume. This file has (1) an ATS score with the reasons for it, and (2) the content to use when the resume is rebuilt.

Two ground rules used throughout:

- Everything written as "I did" is something you did, going by your resume, the Dell doc or your message. Where I didn't know a detail, there's a `[FILL: ...]` placeholder instead of a guess.
- Impact numbers are `[X]%` placeholders with a note on where to get the real figure. Section 4 shows how to get the numbers in a day or two.

---

## 1. ATS score

No job description was given, so I scored against a typical **Senior Full Stack Engineer (Angular + .NET Core)** posting for 8+ years of experience.

**Current score: about 58 / 100**

| Area | Weight | Score | Why |
|---|---|---|---|
| Keyword match (hard skills) | 30 | 17 | Angular, .NET Core, C#, TypeScript, RxJS and MFE are all there. Missing: Microservices, REST API design, Redis, MongoDB, Kafka/RabbitMQ, Nginx, API Gateway, CI/CD, Feature Flags, OAuth/SSO, Elasticsearch, NgRx/state management, Agile/Scrum (only on page 2). |
| Quantified impact | 20 | 4 | Only "10+ MFEs" and "7+ apps". No %, time saved, users, transactions, tickets reduced. |
| Experience relevance and depth | 20 | 12 | EY covers 4+ years, the most important stretch, in 5 generic bullets. The VnR / Returns project isn't mentioned at all. |
| Summary strength | 10 | 5 | "Good conceptual understanding", "Good awareness" tell both the ATS and the recruiter that you *haven't* used these. They work against you. |
| Formatting and parseability | 10 | 7 | One column is good. Skills sit in a table (some older ATS mangle tables). Symbols (♦) in the contact line. No LinkedIn. |
| Consistency and errors | 10 | 6 | "externalsources" (missing space), "Angular17" (missing space), CitiusTech "Oct 2020 – Present" while the job ended Nov 2021, "Nov 21" vs "Nov 2021", "SQL Server 2020" (no such version: 2019 or 2022). |

**Expected score after the changes below: about 82–88 / 100** (the exact figure depends on the real impact numbers and the JD).

### Fixes by priority

1. Expand the EY section into **two projects** (DSA Customer Details and VnR Returns) with 5–7 strong bullets each.
2. Add **real impact numbers** (Section 4).
3. Rewrite the summary. Remove "awareness" and "conceptual understanding". Describe only what you've worked with in the platform; leave out things you only read about.
4. Expand Technical Skills with the tech that is **in the architecture you worked on** (Redis, MongoDB, SQL Server, Kafka/RabbitMQ, Nginx, API Gateway, PCF, feature flags, Elasticsearch via CIL), listing only what you can talk about (see file 02).
5. Fix the typos and date inconsistencies.
6. Add your LinkedIn URL. Replace ♦ with `|`.
7. Use plain text for skills instead of a table (safer for ATS).

---

## 2. Resume content (ready to use when the resume is built)

### Header

```
RAJNEESH CHAUBEY
Senior Full Stack Engineer | Angular | .NET Core | Micro Frontends
Mumbai, India | +91 8424959898 | rajneesh.chaubey1@hotmail.com | [FILL: LinkedIn URL]
```

### Summary

- Senior Full Stack Engineer with 8.5+ years building enterprise web applications using **Angular (14–17), .NET Core Web API, C#, TypeScript and RxJS**.
- 4+ years at **EY on Dell's global sales platform (DSA)**, a **Micro Frontend + microservices** ecosystem of 180+ services used by Dell sales reps, channel partners and care agents across multiple countries and business units.
- Built and owned **10+ Angular Micro Frontends** and the supporting **.NET Core APIs** for Customer Details, Address Book, Store and Partner Track management, and Reporting.
- Worked on Dell's **Reverse Commerce (Returns, Credit and Exchange) policy platform**, and implemented the **frictionless small-dollar returns** feature.
- Experienced with **BFF/orchestrator patterns, API gateways, Redis caching, MongoDB and SQL Server, feature toggles, audit logging** and **PCF** deployments.
- Strong in **unit testing (Jest, Jasmine)** and **E2E automation (Playwright)**, plus production release management.

### Technical skills (plain text, no table)

```
Frontend:      Angular 8–17, TypeScript, JavaScript, RxJS, Micro Frontends (Module Federation [FILL: confirm]), Ionic, HTML5, SCSS
Backend:       C#, .NET Core Web API, ASP.NET Web API, Node.js (Express), REST APIs, Entity Framework
Architecture:  Microservices, Micro Frontends, BFF / Orchestrator pattern, API Gateway, Feature Toggles, Audit Logging
Data:          SQL Server, MongoDB, Redis (caching) [only list the ones you touched]
Messaging:     Kafka / RabbitMQ [only if you can explain how your services used them — see file 02]
Cloud/DevOps:  Pivotal Cloud Foundry (PCF), Nginx, [FILL: CI/CD tool – Jenkins / GitLab CI / Azure DevOps], Git, Bitbucket
Testing:       Jest, Jasmine, Karma, Playwright
Tools:         VS Code, Visual Studio 2022, Jira, Confluence, SourceTree
Practices:     Agile/Scrum, Code Reviews, Production Support, Release Management
```

### Ernst & Young LLP: Senior Technology Consultant (Nov 2021 – Present)
Client: Dell Technologies

#### Project 1: Dell Sales Application (DSA): Customer Details and Reporting

*DSA is Dell's global quote-to-order platform for sales reps, order processors, care agents and channel partners. It's built as 80+ Angular MFEs on top of 100+ .NET Core domain microservices, coordinated through BFF orchestrators behind API/Web gateways.*

- Developed and maintained **10+ Angular (14–17) Micro Frontends**, including the new **Customer Details** MFE (Customer Info, Financial Info, Locations, Funder, Account Carts, Settings), **Address Book**, **Store & Track** and **My Customers** home page. All of them are hosted in multiple apps (DSA, Premier, OSC).
- Built the **Non-Primary Billing fallback**: when a customer had no primary billing site in the logged-in BU, the system automatically picked the latest valid non-primary site. This unblocked quote, solution, APOS and Service Card creation for cross-BU customers and cut related blocked-transaction tickets by **[X]%**.
- Implemented the **Address Book** for Billing, Shipping, Delivery and Mailing with **BU-specific compliance rules** (India, Brazil, Malaysia, Japan, China, Korea, LATAM tax IDs) and billing-identifier validation, which reduced invalid quote and billing failures downstream by **[X]%**.
- Delivered **Store & Store Group management** with Anchor Party enforcement and **COMM–LPUB linked store groups** sharing a child VCID, replacing **[FILL: manual step, e.g., ops team creating paired groups by hand]**.
- Built **Partner Track and End-User segment validation** (Tier-2 restriction, auto-selection of a single valid track) using data-driven Store Settings APIs instead of hard-coded rules, preventing non-compliant partner quotes.
- Developed **.NET Core APIs and orchestration** (BFF layer) that consolidate customer data from CPD, CMX, CDC, ARD and AR Credit services. Added **audit logging in MongoDB** for all address and store changes.
- Used **feature toggles at the Web Gateway layer** for BU-by-BU rollouts, and managed **[X] production releases** with **[FILL: zero / minimal]** rollbacks.
- Integrated quote, order, billing and shipping data from multiple sales channels (DSA, Premier, B2B, Nexus, Dell.com) into **DSA Reporting** views.

#### Project 2: Reverse Commerce: VerifyAndReview (VnR) / Policy API / Streamliner

*Dell's returns platform. It decides whether a consumer or commercial customer's cancellation or return qualifies for Return, Credit or Exchange, and under which policy.*

- Implemented **frictionless small-dollar returns**: orders under **$50** qualify for **full credit automatically, without manual review [FILL: and without needing the item returned? confirm]**. This cut manual agent reviews by **[X]%** and average return resolution time from **[X] days to [Y]**.
- Built and extended **policy rules in the Policy API** to evaluate return eligibility by **[FILL: order value, segment (consumer/commercial), region, product type, days since delivery]**.
- Worked on the **Return / Credit / Exchange** flows across **[FILL: Angular UI / .NET Core services]**, integrating with **[FILL: order, payment, credit services]**.
- **[FILL: one more real bullet, e.g., unit test coverage raised from X% to Y%, a production issue you fixed, a performance improvement]**

### CitiusTech Healthcare Technology Pvt. Ltd.: Software Developer (Sep 2019 – Nov 2021)

- **Drive Margin Application** (Oct 2020 – Nov 2021): Built a gross-margin analytics web app for management with Angular 11, Node.js (TypeScript) and SQL Server, including **Excel data ingestion** that replaced **[FILL: manual spreadsheet consolidation, X hours/month]**.
- **Patient Access Solution** (Apr 2020 – Sep 2020): Developed a patient-charge estimation tool with Angular 8, ASP.NET Web API and Entity Framework.
- **Location Hierarchy Application** (Sep 2019 – Apr 2020): Built configuration and grouping of healthcare facility hierarchies (sites, buildings, floors, rooms) with Angular 8, Node.js and .NET Core.
- Delivered features end to end, wrote unit tests in **Jest and Jasmine** and presented demos to senior stakeholders.

### FreshBox Media Pvt. Ltd.: Software Developer (Jan 2018 – Aug 2019)

- Delivered **7+ web and mobile apps** (Angular, Ionic 4, .NET, Node.js) across healthcare, marketing and AR.
- Built a **conversational AI chatbot** with the **Dialogflow NLP API** and a WhatsApp webhook listener (ASP.NET Web API) for brand campaigns.
- Built a **Geo-Tagging** app (Ionic and Google Maps SDK) for field medical reps, plus a **marker-based AR** product demo (Unity and Vuforia).
- Designed SQL Server schemas, stored procedures and Node.js/Express APIs.

### Education

- MSc Computer Science, Ramnarain Ruia College, Mumbai University, 2017
- BSc Information Technology, KES College, Mumbai University, 2015

---

## 3. Things to fix in the current resume (checklist)

- [ ] "externalsources" → "external sources"
- [ ] "Angular17" → "Angular 17"
- [ ] "SQL Server 2008/2012/2020" → "SQL Server 2012/2019" (use the versions you really used)
- [ ] CitiusTech "Drive Margin (Oct 2020 – Present)" → "Oct 2020 – Nov 2021"
- [ ] "Nov 21" → "Nov 2021"
- [ ] Remove "Good awareness of Docker, Kubernetes" and "Good conceptual understanding of PCF". Replace them with what you did on PCF (deployments, manifests, logs). If you haven't used Docker or K8s, leave them out of the summary. If you've built containers on your own, put them under a "Personal / Learning" line.
- [ ] Add the VnR project
- [ ] Add LinkedIn
- [ ] Skills as plain text, not a table

---

## 4. How to get real impact numbers (do this before the rebuild)

Interviewers at product companies often ask "how did you measure that?" Real numbers survive that question; invented ones fall apart in follow-ups. Here's where to find yours:

| Feature | Metric | Where to find it |
|---|---|---|
| Small-dollar frictionless returns | % of returns auto-approved, reduction in manual reviews, avg resolution time before vs after | Ask your PO/BA. They usually present this to Dell leadership. Check Jira epic descriptions, sprint demo decks, Confluence release notes, Splunk/Kibana/AppDynamics dashboards if you had access. |
| Non-Primary Billing fallback | # of customers/BUs unblocked, drop in "cannot create quote" tickets | Jira/ServiceNow ticket counts before vs after release. The Confluence page by Sridevi B. that the Dell doc comes from may have this. |
| Address Book validations | Drop in downstream billing/quote failures | Prod defect tickets, order-fallout reports |
| Store Group (COMM–LPUB auto-link) | Manual steps removed, time saved per store | Ask ops/business users how long it took before |
| MFE work | # of MFEs, # of host apps reusing them, # of BUs/countries live | You know this one. Count them. |
| Releases | # of prod releases, rollback count | Release calendar / deployment tool history |
| Unit tests | Coverage before → after | SonarQube or Jest coverage report |

**If you can't get an exact figure**, use a defensible estimate and phrase it that way, e.g. "reduced manual review effort by roughly 30% (based on volume of sub-$50 returns)". You can explain how you arrived at an estimate. You can't explain a made-up number.

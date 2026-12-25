# 9-Day Interview Roadmap (26 Dec – 3 Jan)

## Table of Contents
- [What Is This About?](#what-is-this-about)
- [The Honest Truth First](#the-honest-truth-first)
- [Daily Warm-Up: The 3 Topics From the Manager Call](#daily-warm-up-the-3-topics-from-the-manager-call)
- [How Each Day Works](#how-each-day-works)
- [What Senior Interviews Actually Test](#what-senior-interviews-actually-test)
- [The 9 Days at a Glance](#the-9-days-at-a-glance)
- [Day 1 – C# Core + Resume Draft](#day-1--c-core--resume-draft)
- [Day 2 – ASP.NET Core + Web API](#day-2--aspnet-core--web-api)
- [Day 3 – EF Core, LINQ and SQL](#day-3--ef-core-linq-and-sql)
- [Day 4 – Microservices + Messaging](#day-4--microservices--messaging)
- [Day 5 – Security + Design Patterns](#day-5--security--design-patterns)
- [Day 6 – Azure + DevOps / CI-CD](#day-6--azure--devops--ci-cd)
- [Day 7 – Angular](#day-7--angular)
- [Day 8 – System Design + AI for Developers](#day-8--system-design--ai-for-developers)
- [Day 9 – Mock Interview, Stories, Resume Final](#day-9--mock-interview-stories-resume-final)
- [How Claude Helps Each Day](#how-claude-helps-each-day)
- [What to Skip or Postpone](#what-to-skip-or-postpone)
- [My Weak List](#my-weak-list)

---

## What Is This About?

This is a 9-day plan to get interview-ready as a senior .NET developer (10 years). It is built for **2–3 hours a day**, with a **1-hour minimum version** for days that go wrong. The goal is not to "finish learning everything" — nobody finishes that list. The goal is that after 9 days you can **confidently answer the questions that come up in 80% of senior .NET interviews**, and honestly say "I know the concept, I haven't used it in production" for the rest.

Order follows your priority: core first (C#, .NET Core, data, microservices), then the "nowadays everyone asks" topics (Azure, DevOps, patterns, AI), then practice.

---

## The Honest Truth First

1. **Stop writing long notes for the next 9 days.** Your C#, ASP.NET Core, Azure and Microservices notes are already big (Azure alone is ~480 KB). Re-reading them end to end will eat all 9 days. Read only the **intro + headings + Interview Q&A** of each note.
2. **Speaking beats reading.** In an interview you have to *say* the answer. Every day ends with 15 minutes of answering questions out loud (or ask Claude to quiz you).
3. **Depth over breadth.** A senior candidate who explains *why* and *trade-offs* on 10 topics beats one who lists definitions on 30.
4. **Python and React are not part of these 9 days.** See [What to Skip or Postpone](#what-to-skip-or-postpone).
5. **Each day's question list is a menu, not a must-finish list.** Questions marked ⭐ are the ones to get right. If you finish only the ⭐ ones, the day is done. With 2 hours a day and some topics being new, expect to cover about 60–70% of each list well. That is normal and enough.
6. **New topics (Azure, AI, DevOps, Kubernetes): aim for "can explain the concept and when to use it",** not "can build it". Interviewers accept "I know how it works, I haven't run it in production" — they don't accept a wrong or memorised-sounding answer.

---

## Daily Warm-Up: The 3 Topics From the Manager Call

On the call with your manager you got stuck on **tokens (JWT/OAuth)**, **the Saga pattern**, and **how microservices communicate**. These are the most likely questions to come up again, so they are **not** left for Day 4–5. Instead:

- **Every day, first 15 minutes:** explain one of the three out loud, without notes, in 2 minutes. Rotate: Day 1 tokens → Day 2 saga → Day 3 communication → repeat.
- If you can't explain it smoothly, ask Claude: *"Explain [topic] simply with an analogy, then ask me 3 follow-up questions."*
- By Day 9 you will have explained each one 3 times. That repetition is what makes it stick.

What "good" sounds like for each:

| Topic | You should be able to say, in your own words |
|---|---|
| Tokens | What's inside a JWT (header, payload/claims, signature); how the API validates it without calling the auth server; access vs refresh token; expiry; how Authorization Code + PKCE and Client Credentials flows work; where tokens are stored |
| Saga | Why you can't use one DB transaction across services; saga = chain of local transactions + **compensating actions** if one step fails; choreography (events) vs orchestration (a coordinator); a real example (Order → Payment → Inventory → refund on failure) |
| Service communication | Sync (REST/gRPC: simple, but caller waits and fails if the other is down) vs async (queue/events: decoupled, resilient, eventually consistent); when you'd pick each; API gateway; retries, timeouts, circuit breaker; correlation ID for tracing a request across services |

---

## How Each Day Works

| Block | Time | What you do |
|---|---|---|
| 0. Warm-up | 15 min | Explain one manager-call topic out loud (see above) |
| 1. Revise | 60–80 min | Skim your notes for the day's topics (headings + Q&A only) |
| 2. Fill gaps | 30–40 min | Topics where your notes are empty — learn just the "must-answer" questions listed below |
| 3. Say it out loud | 15–20 min | Answer 5 questions aloud, as if to an interviewer. Anything you stumble on → [My Weak List](#my-weak-list) |
| 4. Resume / story | 10–15 min | One small resume or project-story task |

**Bad day (only 1 hour)?** Do only the **"Minimum"** line of that day. Don't skip the day.

---

## What Senior Interviews Actually Test

At 10 years, interviewers care less about "what is an interface" and more about:

| They ask | What they really want |
|---|---|
| "Walk me through your current project's architecture" | Can you draw it and explain *why* it's built that way? |
| "Why X and not Y?" (Kafka vs RabbitMQ, SQL vs Cosmos) | Trade-off thinking |
| "What went wrong in production and how did you fix it?" | Real experience, debugging, ownership |
| "How would you design ..." | System design basics: scale, failure, data |
| "How do you ensure code quality?" | Code reviews, tests, CI/CD, mentoring |
| "How do you use AI in your work?" | That you are current (Copilot, LLM APIs, RAG concept) |

**Your project story is the most important thing.** You already have `DSA Arch with MFEs.png` and `DSA flow.png` in this folder — that diagram is your best interview tool. Practise explaining it in 3 minutes.

---

## The 9 Days at a Glance

| Day | Date | Topic | Resume / story task |
|---|---|---|---|
| 1 | Fri 26 Dec | C# core | Resume draft: summary + skills |
| 2 | Sat 27 Dec | ASP.NET Core + Web API | Resume: latest project bullets |
| 3 | Sun 28 Dec | EF Core, LINQ, SQL | Resume: older projects |
| 4 | Mon 29 Dec | Microservices + RabbitMQ/Kafka | Practise 3-min project walkthrough |
| 5 | Tue 30 Dec | Security/Auth + Design Patterns | Write 2 STAR stories |
| 6 | Wed 31 Dec | Azure + DevOps/CI-CD | Write 2 more STAR stories |
| 7 | Thu 1 Jan | Angular | Resume: ATS check |
| 8 | Fri 2 Jan | System Design + AI | Prepare "questions for the interviewer" |
| 9 | Sat 3 Jan | Mock interview + revision | Resume final |

---

## Day 1 – C# Core + Resume Draft

**Notes:** [01-CSharp](01-CSharp/) — focus on `03-Types-and-Memory`, `05-Async-and-Multithreading`, `04-Collections-and-Generics`, `07-Modern-CSharp`, `10-Interview-Questions`.

**Must be able to answer:**
- ⭐ Value vs reference types; stack vs heap; boxing/unboxing
- `class` vs `struct` vs `record`; when to use each
- ⭐ How garbage collection works (generations, `IDisposable`, `using`)
- ⭐ `async/await` — what actually happens; `Task` vs `Thread`; why `async void` is bad; deadlocks with `.Result`
- ⭐ `IEnumerable` vs `IQueryable` vs `List`; deferred execution
- Delegates, `Func`/`Action`, events
- `Dictionary` internals (hashing), when to use `HashSet`, `ConcurrentDictionary`
- Abstract class vs interface (incl. default interface methods)
- Exception handling best practices
- What's new in C# 10–13 (records, pattern matching, primary constructors, `required`, collection expressions)

**Resume task:** Write a 3-line summary and a grouped skills list (use [Resume-Prep](Resume-Prep/)).

**Minimum:** async/await + memory/GC + IEnumerable vs IQueryable.

---

## Day 2 – ASP.NET Core + Web API

**Notes:** [02-DotNet-and-ASP-NET-Core](02-DotNet-and-ASP-NET-Core/) (`03-Dependency-Injection`, `04-Middleware-and-Filters`, `06-Background-Services`, `07-Performance-and-Caching`, `09-Interview-Questions`) and [03-Web-API](03-Web-API/).

**Must be able to answer:**
- ⭐ Request pipeline; middleware order; custom middleware; `Use` vs `Run` vs `Map`
- ⭐ Middleware vs filters; filter types and order
- ⭐ DI lifetimes (Singleton/Scoped/Transient) and the captive-dependency problem
- `Program.cs` / hosting model; configuration & options pattern; environments
- `IHostedService` / `BackgroundService`
- Caching: in-memory vs distributed (Redis); response caching
- REST principles; status codes; PUT vs PATCH; idempotency
- API versioning; global exception handling; validation
- ⭐ `HttpClientFactory` and why `new HttpClient()` is a problem; Polly retries/circuit breaker
- Minimal APIs vs controllers; .NET Framework vs .NET Core differences

**Resume task:** 4–6 bullets for your latest project. Each bullet = action + tech + result (numbers if possible).

**Minimum:** Middleware pipeline + DI lifetimes + HttpClientFactory.

---

## Day 3 – EF Core, LINQ and SQL

**Notes:** [04-Data-Access](04-Data-Access/) and [05-Databases](05-Databases/) are mostly empty — so today is mostly **gap filling**. Don't write long notes; learn the questions below (ask Claude for short answers to any you can't explain).

**EF Core / LINQ:**
- Code-first vs database-first; migrations
- ⭐ Change tracking; `AsNoTracking`; `DbContext` lifetime (why scoped)
- ⭐ Lazy vs eager (`Include`) vs explicit loading; the **N+1 problem**
- Optimistic concurrency (`RowVersion`)
- When to use raw SQL / Dapper instead of EF
- Repository + Unit of Work — and the argument that `DbContext` already is one
- LINQ: `First` vs `Single` vs `FirstOrDefault`; `Select` vs `SelectMany`; `GroupBy`; deferred execution

**SQL:**
- Joins (inner/left/right/full/cross/self); `WHERE` vs `HAVING`
- ⭐ Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `PARTITION BY` (classic: "2nd highest salary", "remove duplicates")
- CTEs; stored procedure vs function; views
- ⭐ Clustered vs non-clustered index; covering index; when indexes hurt
- ⭐ How you tune a slow query (execution plan, missing index, SARGability)
- Transactions, ACID, isolation levels, deadlocks
- Normalization basics; SQL vs NoSQL — when to pick each

**Resume task:** Bullets for 1–2 older projects (keep them short — 2–3 bullets each).

**Minimum:** N+1 + AsNoTracking + indexes + window functions.

---

## Day 4 – Microservices + Messaging

**Notes:** [07-Architecture/04-Microservices](07-Architecture/04-Microservices/) — your `05-Data-and-Transactions` notes (Saga, Outbox, Idempotency, Event Sourcing) are strong; revise them. Other sub-folders are empty, so fill the gaps below.

**Must be able to answer:**
- ⭐ Monolith vs microservices — when microservices are a **bad** idea
- How you split services (bounded context / business capability); strangler-fig migration
- ⭐ Sync (REST/gRPC) vs async (messaging) communication *(manager-call topic)*
- ⭐ API Gateway (YARP / Ocelot / Azure APIM); service discovery
- ⭐ Resilience: retry, circuit breaker, timeout, bulkhead (Polly)
- ⭐ Database per service; distributed transactions — 2PC vs Saga; choreography vs orchestration *(manager-call topic)*
- ⭐ Outbox pattern; idempotent consumers
- CQRS (+ MediatR); event sourcing — when worth it
- Observability: correlation IDs, distributed tracing
- **RabbitMQ vs Kafka vs Azure Service Bus** — the key comparison:

| | RabbitMQ / Service Bus | Kafka / Event Hubs |
|---|---|---|
| Model | Message queue / broker | Distributed log (stream) |
| After read | Message removed | Message kept (retention), can replay |
| Best for | Commands, tasks, workflows | High-volume events, streaming, analytics |
| Ordering | Per queue / session | Per partition |

**Story task:** Practise the 3-minute walkthrough of your project diagram (`DSA Arch with MFEs.png`): services, how they talk, where data lives, one problem you solved.

**Minimum:** Saga + Outbox + RabbitMQ vs Kafka + your project walkthrough.

---

## Day 5 – Security + Design Patterns

**Notes:** [08-Security](08-Security/) and [09-DevOps-and-Cloud/05-Azure](09-DevOps-and-Cloud/05-Azure/) file `02-Azure-Identity-Entra-ID-App-Registrations-OAuth-and-JWT.md`. [07-Architecture/02-Design-Patterns](07-Architecture/02-Design-Patterns/) is empty — learn the short list below.

**Security / Auth:**
- ⭐ Authentication vs authorization
- ⭐ JWT structure; how validation works; access vs refresh tokens *(manager-call topic)*
- ⭐ OAuth 2.0 flows (Authorization Code + PKCE, Client Credentials); OAuth vs OpenID Connect *(manager-call topic)*
- ⭐ Role-based vs claims vs policy-based authorization in ASP.NET Core
- Securing service-to-service calls (managed identity / client credentials)
- OWASP basics: SQL injection, XSS, CSRF, CORS
- Secrets: never in code → Key Vault

**SOLID + Design patterns** (know each with **one .NET example you actually used**):

| Pattern | Where you see it in .NET |
|---|---|
| Singleton | DI singleton lifetime, `ILogger` |
| Factory | `IHttpClientFactory`, `ILoggerFactory` |
| Builder | `WebApplication.CreateBuilder`, `StringBuilder` |
| Strategy | Swapping implementations via DI (e.g. payment providers) |
| Decorator | Adding caching/logging around a service |
| Adapter | Wrapping a 3rd-party API behind your interface |
| Observer | Events, `IObservable`, message subscribers |
| Mediator | MediatR in CQRS |
| Repository / Unit of Work | Data access layer |

Also: Clean Architecture / Onion layers — be ready to sketch it.

**Story task:** Write 2 STAR stories (Situation, Task, Action, Result): a production issue you fixed, and a technical decision you led.

**Minimum:** JWT + OAuth flows + SOLID + 5 patterns.

---

## Day 6 – Azure + DevOps / CI-CD

**Notes:** [09-DevOps-and-Cloud/05-Azure](09-DevOps-and-Cloud/05-Azure/) — **do not read all 16 files.** Read only the Q&A of: 06 App Service, 07 Functions, 08 Containers/AKS, 09 APIM, 10 Key Vault, 13 Service Bus, 03 RBAC/Managed Identity, 16 Cosmos DB.

**Azure — must be able to answer:**
- ⭐ App Service vs Functions vs Container Apps vs AKS — when each
- Deployment slots; scaling (up vs out, autoscale)
- Functions: triggers/bindings, consumption vs premium, Durable Functions
- ⭐ Managed identity vs service principal; RBAC
- ⭐ Service Bus queue vs topic; dead-letter queue
- Key Vault + App Configuration
- Application Insights / monitoring

**DevOps / CI-CD** (your Git/Docker/K8s/CI-CD notes are near-empty — learn these):
- ⭐ Your CI/CD pipeline end-to-end: commit → build → test → artifact → deploy (Azure DevOps YAML or GitHub Actions)
- Build vs release pipeline; stages, environments, approvals
- ⭐ Docker: image vs container; Dockerfile basics; multi-stage build
- Kubernetes basics: pod, deployment, service, ingress; why use it
- ⭐ Deployment strategies: blue-green, canary, rolling; rollback
- Infrastructure as Code (Bicep / Terraform) — concept level
- Git branching strategy you used (GitFlow / trunk-based)

**Story task:** 2 more STAR stories: a conflict/disagreement in the team, and mentoring a junior.

**Minimum:** App Service vs Functions vs AKS + your pipeline explained end-to-end.

---

## Day 7 – Angular

**Notes:** [06-Frontend/04-Angular](06-Frontend/04-Angular/) (mostly empty) — you have used Angular, so this is **recall + vocabulary**, not new learning.

**Must be able to answer:**
- Components, modules vs standalone components
- Lifecycle hooks (`ngOnInit`, `ngOnChanges`, `ngOnDestroy`)
- Data binding types; `@Input`/`@Output`; component communication options
- Services & DI in Angular; `providedIn: 'root'`
- ⭐ Change detection; `OnPush`; **Signals** (new, frequently asked)
- ⭐ RxJS: Observable vs Promise; `switchMap` vs `mergeMap` vs `concatMap`; `Subject` vs `BehaviorSubject`; unsubscribing
- Routing: lazy loading, guards, resolvers
- ⭐ HTTP interceptors (auth token, error handling)
- Reactive vs template-driven forms
- Performance: `trackBy`, lazy loading, `OnPush`
- Micro-frontends (you have an MFE architecture — explain why you used it)

**Resume task:** Run an ATS check against a real job description (see [Resume-Prep/01-ATS-Score-and-Resume-Content.md](Resume-Prep/01-ATS-Score-and-Resume-Content.md)); add missing keywords you genuinely know.

**Minimum:** Change detection + RxJS operators + interceptors.

---

## Day 8 – System Design + AI for Developers

**System design** — [07-Architecture/06-System-Design](07-Architecture/06-System-Design/). Learn a simple **answer framework** and use it for every design question:

1. Clarify requirements (functional + scale numbers)
2. High-level diagram (client → gateway → services → data)
3. Data model and storage choice
4. Scaling: caching, load balancing, async queues, partitioning
5. Failure handling, security, monitoring
6. Trade-offs you made

Practise one: "Design an order-processing system" or "Design a URL shortener".

**AI for developers** — [12-AI-for-Developers](12-AI-for-Developers/). Concept level is enough:
- What an LLM is; tokens; context window; temperature; hallucination
- Prompt engineering basics (system prompt, few-shot)
- Calling an LLM from .NET (Azure OpenAI SDK / Semantic Kernel)
- Embeddings + vector database → **RAG** (retrieve relevant docs, add them to the prompt)
- AI agents & tool calling; MCP — one-line explanation each
- Responsible AI: data privacy, prompt injection
- **"How do you use AI in your daily work?"** — have a real answer (Copilot / Claude for code, tests, reviews, docs — and how you check its output)

**Task:** Prepare 3 questions to ask the interviewer (team, architecture, how they measure success).

**Minimum:** System-design framework + RAG explained in 1 minute + your "how I use AI" answer.

---

## Day 9 – Mock Interview, Stories, Resume Final

- **Mock interview (60 min):** Ask Claude: *"Act as a senior .NET interviewer. Ask me 15 mixed questions one at a time, then score me."* Answer out loud or in short text.
- **Weak list (30 min):** Go through [My Weak List](#my-weak-list) and fix the top items.
- **Behavioral (15 min):** Run through your 4 STAR stories + "Tell me about yourself" (2 minutes: years, stack, current role, one big achievement, why this job).
- **Resume final (15 min):** One last read, export PDF.

**Minimum:** "Tell me about yourself" + project walkthrough + 10 mock questions.

---

## How Claude Helps Each Day

Copy-paste these prompts into a new chat in this folder. One daily session of 20–30 minutes with Claude is enough.

| When | Prompt to use | What you get |
|---|---|---|
| Start of day | *"Day N of my roadmap. Quiz me on the ⭐ questions, one at a time. Don't give the answer until I try."* | A check of what you already know, so you only study what's missing |
| Stuck on a concept | *"Explain [topic] simply, with an analogy and a small .NET example, in under 300 words."* | A short explanation instead of a long note |
| After you answer | *"Here's my answer: ... Grade it like a senior interviewer. What's missing, what's wrong, what would impress?"* | Honest feedback on your answer |
| Follow-ups | *"Ask me the 3 follow-up questions an interviewer would ask after this answer."* | Practice for the "why?" questions where people get stuck |
| Resume | *"Review this resume section for a senior .NET role: ..."* | Bullet rewrites and keyword gaps |
| Day 9 | *"Act as a senior .NET interviewer for 45 minutes, mixed topics, then score me."* | A mock interview |

**What Claude can't do for you:**
- **Remember you between chats** unless you say "Day N of my roadmap": that line points it to this file.
- **Hear you speak.** Say the answer out loud first, then type a short version for feedback.
- **Make it stick.** Only repeating it does that, which is why the daily warm-up exists.
- **Be 100% right every time.** If an answer looks off, check it against Microsoft Docs.

---

## What to Skip or Postpone

| Topic | Decision for these 9 days | What to say in interview if asked |
|---|---|---|
| Python | Skip | "I'm learning Python for AI work — basics, scripting." |
| React | Skip (Angular is your strength) | "Used Angular in production; I understand React's component/hooks model." |
| Kafka deep dive | Concept only (Day 4 table) | Explain log vs queue, partitions, consumer groups |
| Kubernetes deep dive | Concept only | Pod / deployment / service / ingress |
| DSA / LeetCode | Only if a company is known for it | Revise arrays, strings, hash maps |
| Testing | 10 min on Day 2 or 6: unit vs integration, xUnit, Moq, test pyramid | |

Pick these up **after** the interviews start — you'll know from real interviews which ones matter.

---

## My Weak List

Add anything you stumbled on while saying answers out loud. Revise this list on Day 9.

| Day | Topic / question | Fixed? |
|---|---|---|
| Manager call | Tokens: JWT structure, validation, OAuth flows | |
| Manager call | Saga pattern: compensation, choreography vs orchestration | |
| Manager call | How microservices communicate (sync vs async, gateway, resilience) | |
| | | |

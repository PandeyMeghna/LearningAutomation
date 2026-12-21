# Scheduling with Hangfire and Quartz.NET

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Job Scheduling and Cron Expressions](#1-job-scheduling-and-cron-expressions)
- [2. Hangfire](#2-hangfire)
- [3. Quartz.NET](#3-quartznet)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

A `BackgroundService` with a `PeriodicTimer` is perfect for "do this every 5 minutes while the app is running". Real business jobs usually need more: "send the invoice reminder at 09:00 every weekday in the customer's time zone", "retry the payment export 3 times if it fails", "run the monthly report exactly once even though we have four servers", "show me which jobs failed last night". Writing all of that yourself means building a database of jobs, retry logic, distributed locks and a UI. **Job scheduling libraries** do it for you. In .NET the two most used are **Hangfire** and **Quartz.NET**, and interviewers often ask when you would pick each one over a plain hosted service.

This note covers:
- **Job scheduling and cron expressions**: what a scheduler adds on top of hosted services, and how to read cron schedules.
- **Hangfire**: fire-and-forget, delayed, recurring and continuation jobs stored in a database, with a built-in dashboard.
- **Quartz.NET**: a full scheduler built on jobs and triggers, with rich calendars, cron with seconds and clustering.

**Summary to remember:** both libraries **store jobs in a database** so they survive restarts, **retry** failures and make sure a scheduled job runs **once across many servers**. **Hangfire** = "call this method later" with a dashboard, very easy. **Quartz.NET** = "this job, these triggers" with fine control over schedules.

**Before you read this:** [IHostedService, BackgroundService and Worker Services](01-IHostedService-BackgroundService-and-Worker-Services.md), and DI lifetimes ([Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md)).

---

## 1. Job Scheduling and Cron Expressions

### 🧭 In a Nutshell

A **job** is a piece of work you want to run outside an HTTP request. A **scheduler** decides **when** each job runs, **where** (which server), and what to do if it fails.

Kinds of jobs you'll meet:

| Job kind | Meaning | Example |
|---|---|---|
| ⭐ **Fire-and-forget** | Run once, as soon as possible, in the background | Send a welcome email after sign-up |
| **Delayed** | Run once, after a delay or at a set time | Send "your cart is waiting" in 2 hours |
| ⭐ **Recurring** | Run on a schedule, again and again | Nightly report at 02:00 |
| **Continuation** | Run after another job finishes | Email the report after it is generated |

A **cron expression** ⭐ is a short text that describes a schedule. Standard (Unix) cron has 5 fields:

```text
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, Sunday = 0)
│ │ │ │ │
0 2 * * *      -> every day at 02:00
*/15 * * * *   -> every 15 minutes
0 9 * * 1-5    -> 09:00 Monday to Friday
0 0 1 * *      -> midnight on the 1st of every month
```

`*` means "every", `*/15` means "every 15th", `1-5` is a range, `1,15` is a list. **Hangfire uses this 5-field format** (6 fields if you add seconds at the front). **Quartz.NET uses its own format with seconds first** (covered in section 3).

### 🎯 Why Do We Need It?

A scheduler library gives you:
1. **Persistence**: jobs are saved in a database (SQL Server, PostgreSQL, Redis...), so a deploy or crash doesn't lose them.
2. **Retries**: failed jobs are retried automatically, often with a growing delay.
3. **Run once across many servers**: with a shared store, four API instances still run the 02:00 job **once**.
4. **Visibility**: a dashboard or API shows what ran, what failed and why.
5. **Rich schedules**: cron, time zones, "last weekday of the month", holiday calendars.

With a plain `BackgroundService` you would have to build each of these yourself, and the usual result is jobs lost on restart, jobs running N times on N servers, and nobody noticing failures.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a sticky note vs a shared office calendar.** A `PeriodicTimer` is a **sticky note on one person's desk**: "check the mail every hour". If that person goes home sick, the note is useless, and if four people have the same note they all check the mail. A scheduler is a **shared office calendar with a receptionist**: the appointment is written down (persistence), the receptionist gives each appointment to exactly one free person (run once), and if the meeting fails it is rebooked (retry).

**Real project view:** a SaaS billing system runs Hangfire inside its API with SQL Server storage. Sign-up queues a welcome email (fire-and-forget), a free trial schedules "trial ends tomorrow" (delayed), and invoices are generated monthly (recurring). Support staff open `/hangfire` to retry a failed invoice job with one click.

What goes wrong without one:
- **Lost jobs:** an in-memory queue or timer loses all pending work when the pod restarts during a deploy.
- **Duplicates:** three API instances each run the "charge subscriptions" timer, and customers are charged three times.
- **Silent failures:** a nightly job throws, the log line is lost in thousands of others, and nobody notices for a week.

### 💻 Code Examples

**Simplest example: a recurring job with a plain hosted service (good enough for simple cases).**

```csharp
public class NightlyCleanup(ILogger<NightlyCleanup> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromHours(24));
        while (await timer.WaitForNextTickAsync(stoppingToken))
            logger.LogInformation("Cleanup ran at {Time}", DateTime.Now);
    }
}
// Output (log, every 24 h after startup): Cleanup ran at 22/12/2026 10:00:00
```

Notice the problems: it runs 24 hours **after startup** (not at 02:00), it runs in **every** instance, and a restart **resets** the clock.

**The same job with a scheduler (Hangfire shown; Quartz is similar):**

```csharp
RecurringJob.AddOrUpdate<CleanupJob>(
    "nightly-cleanup",              // stable id: one job, even across servers
    job => job.RunAsync(),
    "0 2 * * *");                   // 02:00 every day, stored in the database
// Output (dashboard): nightly-cleanup  Next execution: in 15 hours  Last: Succeeded
```

**Reading cron with a small helper** (the `Cronos` library, which Hangfire uses internally):

```csharp
using Cronos;

var cron = CronExpression.Parse("0 9 * * 1-5");                 // 09:00 Mon-Fri
DateTime? next = cron.GetNextOccurrence(new DateTime(2026, 12, 19, 10, 0, 0, DateTimeKind.Utc)); // a Saturday
Console.WriteLine(next);
// Output: 21/12/2026 09:00:00   (Monday)
```

### 📋 Methods Explained

**Common cron patterns**

| Cron (5-field) | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour on the hour |
| ⭐ `0 2 * * *` | Every day at 02:00 |
| `30 8 * * 1` | Every Monday at 08:30 |
| `0 0 1 * *` | First day of every month at midnight |
| `0 9-17 * * 1-5` | Every hour from 09:00 to 17:00 on weekdays |

**Key scheduling terms**

| Term | What it means (plain words) |
|---|---|
| ⭐ **Job store / storage** | The database where jobs, schedules and results are saved. |
| **Worker / server** | The process that picks jobs from the store and runs them. |
| ⭐ **Idempotent** | Running the job twice has the same effect as once. Jobs can be retried, so they should be. |
| **Misfire** | A scheduled time was missed (the app was down). The scheduler decides to run now or skip. |
| **Time zone** | Schedules run in UTC by default; set a time zone for "09:00 local time". |

### 🤔 Which One Should I Use?

| Need | Plain `BackgroundService` | Hangfire | Quartz.NET |
|---|---|---|---|
| Simple loop while app runs | ⭐ ✅ | Overkill | Overkill |
| Jobs survive restart | ❌ | ✅ | ✅ (with persistent store) |
| Fire-and-forget from code | `Channel<T>` (in memory) | ⭐ ✅ very easy | Possible, more code |
| Exact cron schedule | DIY | ✅ | ⭐ ✅ (seconds, calendars) |
| Run once across servers | DIY lock | ✅ | ✅ (clustering) |
| Built-in dashboard | ❌ | ⭐ ✅ | ❌ (third-party UIs) |
| Licence | Free | Free (LGPL), paid Pro features | Free (Apache 2.0) |

### 🔑 Key Takeaway

Use a hosted service for simple in-process loops. Use a scheduler when jobs must **survive restarts, retry, run once across servers or follow a real calendar**.

**Memory hook:** "**Timer** = while I'm awake. **Scheduler** = written in the calendar."

---

## 2. Hangfire

### 🧭 In a Nutshell

**Hangfire** ⭐ is an open-source library that lets you run background jobs by **pointing at a method call**. You write `BackgroundJob.Enqueue(() => emailService.SendWelcome(userId))`; Hangfire **serializes** the call (saves the type, method name and arguments as JSON) into **storage** (SQL Server, PostgreSQL, Redis and others). A **Hangfire server** (a hosted service running in your app or a separate worker) polls the storage, picks up the job, creates the class through DI, and calls the method. A web **dashboard** shows every job.

```mermaid
flowchart LR
    A["Your code: BackgroundJob.Enqueue(...)"] -->|"serialize call to JSON"| S[("Storage: SQL Server / Redis")]
    S -->|"poll for work"| W["Hangfire server (in API or worker)"]
    W -->|"resolve class via DI, call method"| J["Your job method"]
    J -->|"Succeeded / Failed + retry"| S
    D["Dashboard /hangfire"] --> S
```

### 🎯 Why Do We Need It?

Hangfire gives you **reliable background jobs with almost no code**: one line to queue a job, one line for a recurring job, automatic retries (10 by default), and a dashboard where you can see failures, stack traces, and re-run jobs. Because state lives in a database, jobs survive restarts and are shared by all servers.

It removes the pain of building your own "jobs table + polling worker + retry counter + admin page", which teams often end up writing badly.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant order ticket.** The waiter (your API) writes the order on a **ticket** (serialized job) and pins it on the **rail** (storage). Any free cook (Hangfire server) takes the next ticket and cooks it. If a dish is burnt, the ticket goes back on the rail (retry). The manager can look at the rail at any time (dashboard).

**Real project view:** an online learning platform uses Hangfire with SQL Server storage. The API enqueues "generate certificate PDF" jobs; a separate worker service runs `AddHangfireServer()` with 20 worker threads; the dashboard is mapped in the admin app behind an admin-only authorization filter.

What goes wrong if done carelessly:
- **Huge or complex arguments:** passing a whole `Order` object serializes it into the database; if the class changes, old jobs fail to deserialize. Pass **IDs** and load fresh data in the job.
- **Non-idempotent jobs:** a job charges a card, then crashes before marking success; Hangfire retries and charges again. Make jobs safe to repeat.
- **Open dashboard:** the dashboard allows deleting and re-running jobs. It is local-only by default; exposing it publicly without authorization is a security hole.

### 💻 Code Examples

**Simplest example: set up Hangfire and enqueue a job.**

```csharp
// NuGet: Hangfire.Core, Hangfire.AspNetCore, Hangfire.SqlServer
using Hangfire;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHangfire(cfg => cfg
    .UseSqlServerStorage(builder.Configuration.GetConnectionString("Hangfire")));
builder.Services.AddHangfireServer();              // the hosted service that runs jobs
builder.Services.AddScoped<IEmailService, EmailService>();

var app = builder.Build();
app.UseHangfireDashboard("/hangfire");             // web UI (local requests only by default)

app.MapPost("/signup/{userId:int}", (int userId, IBackgroundJobClient jobs) =>
{
    string id = jobs.Enqueue<IEmailService>(s => s.SendWelcomeAsync(userId));
    return Results.Accepted(value: new { jobId = id });
});

app.Run();

public interface IEmailService { Task SendWelcomeAsync(int userId); }
public class EmailService(ILogger<EmailService> logger) : IEmailService
{
    public Task SendWelcomeAsync(int userId)
    {
        logger.LogInformation("Welcome email sent to user {UserId}", userId);
        return Task.CompletedTask;
    }
}
// Output (HTTP): 202 { "jobId": "1" }
// Output (log):  Welcome email sent to user 42
```

**A fuller example: every job type, retries and cancellation.**

```csharp
public class BillingJobs(IBackgroundJobClient jobs, IRecurringJobManager recurring)
{
    public void Setup(int customerId)
    {
        // 1. Fire-and-forget
        jobs.Enqueue<InvoiceService>(s => s.CreateDraftAsync(customerId));

        // 2. Delayed: run once in 14 days
        jobs.Schedule<TrialService>(s => s.SendTrialEndingAsync(customerId), TimeSpan.FromDays(14));

        // 3. Continuation: email the PDF only after it has been generated
        string pdfJob = jobs.Enqueue<PdfService>(s => s.GenerateAsync(customerId));
        jobs.ContinueJobWith<EmailService>(pdfJob, s => s.SendInvoiceAsync(customerId));

        // 4. Recurring: 02:00 every day, Amsterdam time
        recurring.AddOrUpdate<ReportService>(
            "daily-revenue-report",
            s => s.BuildAsync(CancellationToken.None),          // 5
            "0 2 * * *",
            new RecurringJobOptions { TimeZone = TimeZoneInfo.FindSystemTimeZoneById("Europe/Amsterdam") });
    }
}

public class ReportService(AppDbContext db, ILogger<ReportService> logger)
{
    [AutomaticRetry(Attempts = 3)]                              // 6
    [DisableConcurrentExecution(timeoutInSeconds: 600)]         // 7
    public async Task BuildAsync(CancellationToken ct)
    {
        var total = await db.Orders.SumAsync(o => o.Total, ct);
        logger.LogInformation("Revenue today: {Total}", total);
    }
}
// Output (log, 02:00): Revenue today: 15320.50
```

Step by step:
1. `Enqueue` stores the job as "Enqueued"; a server runs it within seconds.
2. `Schedule` stores it as "Scheduled" with a run time; it moves to the queue when that time comes.
3. `ContinueJobWith` waits for the parent job to **succeed** before running.
4. `AddOrUpdate` creates or updates a recurring job by **id**. Call it at startup; running it on every instance is fine because the id makes it one job.
5. Pass `CancellationToken.None` in the expression; Hangfire replaces it with a real token that is cancelled when the server shuts down.
6. `[AutomaticRetry]` overrides the default 10 retries.
7. `[DisableConcurrentExecution]` uses a distributed lock so two servers never run this method at the same time.

**DI and scopes:** with `Hangfire.AspNetCore`, each job is resolved from a **new DI scope**, so injecting a scoped `AppDbContext` into `ReportService` is safe. (Compare the manual scope pattern in [the previous note](01-IHostedService-BackgroundService-and-Worker-Services.md#3-using-scoped-services-inside-background-services).)

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AddHangfire(cfg => ...)` | Registers Hangfire and chooses the storage (`UseSqlServerStorage`, `UsePostgreSqlStorage`, `UseRedisStorage`...). |
| ⭐ `AddHangfireServer(o => ...)` | Adds the hosted service that executes jobs. Options: `WorkerCount`, `Queues`. Leave it out in apps that only **enqueue**. |
| `UseHangfireDashboard("/hangfire", options)` | Maps the web dashboard. Set `Authorization` filters for non-local access. |
| ⭐ `IBackgroundJobClient.Enqueue(...)` | Queue a fire-and-forget job. Returns the job id. |
| `Schedule(..., TimeSpan / DateTimeOffset)` | Queue a job to run once later. |
| `ContinueJobWith(parentId, ...)` | Run a job after another one succeeds. |
| ⭐ `IRecurringJobManager.AddOrUpdate(id, ..., cron)` | Create or update a recurring job. |
| `RecurringJob.TriggerJob(id)` | Run a recurring job now, outside its schedule. |
| `RecurringJob.RemoveIfExists(id)` | Delete a recurring job. |
| `BackgroundJob.Delete(id)` / `Requeue(id)` | Cancel or re-run a single job. |
| `[AutomaticRetry(Attempts = n)]` | Number of retries (default 10, with growing delays). `Attempts = 0` = no retry. |
| `[DisableConcurrentExecution(seconds)]` | Only one execution of this method at a time across all servers. |
| `[Queue("critical")]` | Put the job on a named queue; servers can listen to specific queues. |
| `Cron.Daily(2)`, `Cron.Hourly()`, `Cron.Weekly(...)` | Helpers that build cron strings. |

`BackgroundJob` / `RecurringJob` are **static** shortcuts; `IBackgroundJobClient` / `IRecurringJobManager` are the **injectable** versions. Prefer the interfaces: they are easy to mock in unit tests.

**State trace of one job's life:**

```text
Enqueue()          -> Enqueued   (row saved in Hangfire tables)
server picks it    -> Processing (server id + worker recorded)
method throws      -> Failed -> Scheduled (retry 1 in ~30 s)
retry runs, OK     -> Succeeded  (kept for 1 day by default, then removed)
```

### 🏢 Where It's Used in Real Projects

**1. Securing the dashboard in production.**

```csharp
app.UseHangfireDashboard("/hangfire", new DashboardOptions
{
    Authorization = [new AdminOnlyFilter()],
    IsReadOnlyFunc = ctx => !ctx.GetHttpContext().User.IsInRole("Ops")   // view-only for non-ops
});

public class AdminOnlyFilter : IDashboardAuthorizationFilter
{
    public bool Authorize(DashboardContext context) =>
        context.GetHttpContext().User.IsInRole("Admin");
}
```

**2. API enqueues, separate worker executes.** The API has `AddHangfire(...)` but **no** `AddHangfireServer()`; the worker service has both. Heavy jobs never slow down user requests.

```csharp
// Worker Program.cs
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHangfire(cfg => cfg.UseSqlServerStorage(cs));
builder.Services.AddHangfireServer(o => { o.WorkerCount = 20; o.Queues = ["critical", "default"]; });
builder.Services.AddScoped<PdfService>();
builder.Build().Run();
```

### 🤔 Which One Should I Use?

| Hangfire job type | Use when |
|---|---|
| ⭐ `Enqueue` | "Do this soon, but not inside the request" (emails, webhooks, image resize) |
| `Schedule` | "Do this once at a later time" (reminders, trial expiry) |
| `ContinueJobWith` | Simple workflows: B after A |
| ⭐ `AddOrUpdate` (recurring) | Daily, hourly, monthly jobs |
| Batches (Hangfire Pro, paid) | Many jobs as one unit with a callback when all finish |

### 🔑 Key Takeaway

Hangfire turns **a method call into a stored, retried, visible job**. Pass IDs not objects, make jobs idempotent, and protect the dashboard.

**Memory hook:** "**Hang** the job on the **fire** rail: Enqueue, Schedule, Continue, Recur."

---

## 3. Quartz.NET

### 🧭 In a Nutshell

**Quartz.NET** ⭐ is a full-featured scheduler (a .NET port of Java's Quartz). It separates **what** to run from **when** to run it:

| Concept | What it is |
|---|---|
| ⭐ **Job** (`IJob`) | A class with one method, `Execute(IJobExecutionContext)`. The work. |
| **JobDetail / JobKey** | A named, registered instance of a job class, with optional data (`JobDataMap`). |
| ⭐ **Trigger** | The schedule: "every 10 seconds", "cron 0 0 2 * * ?", "once at 14:00 tomorrow". One job can have many triggers. |
| **Scheduler** (`IScheduler`) | The engine that fires triggers and runs jobs. |
| **Job store** | `RAMJobStore` (in memory, default) or **ADO.NET job store** (database, supports **clustering**). |

`Quartz.Extensions.Hosting` runs the scheduler as a hosted service, and jobs are created through DI.

```mermaid
flowchart LR
    T1["Trigger: cron 0 0 2 * * ?"] --> J["JobDetail: report-job"]
    T2["Trigger: every Monday 08:00"] --> J
    J --> C["ReportJob : IJob (resolved via DI)"]
    S["IScheduler (hosted service)"] --> T1
    S --> T2
    S --- DB[("Job store: RAM or database")]
```

### 🎯 Why Do We Need It?

Quartz.NET gives you **precise, flexible scheduling**: cron with **seconds**, many triggers per job, calendars that skip holidays, misfire rules (what to do when a run was missed), job data, listeners for every event, and **clustering** so many nodes share one schedule safely. It is free (Apache 2.0) with no paid tier.

It solves the pain of complex calendars ("every 30 seconds during business hours except public holidays") that are awkward or impossible with a timer or with a simple "call this method" scheduler.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an alarm clock app.** The **job** is "what the alarm does" (play music, turn on the lights). The **trigger** is "when it rings" (07:00 on weekdays, 09:00 at weekends). You can attach several alarms (triggers) to the same action (job), and set a "holiday mode" (calendar) that silences them.

**Real project view:** a logistics company runs Quartz.NET in two worker pods with the ADO.NET job store and clustering on. A `RouteOptimizationJob` runs every 15 minutes between 05:00 and 22:00; a `CarrierSyncJob` runs every 30 seconds. If one pod dies, the other pod picks up its triggers.

What goes wrong if done carelessly:
- **RAMJobStore in a scaled-out app:** each instance has its own in-memory scheduler, so every job runs once **per instance**, and schedules are lost on restart.
- **Overlapping runs:** a job that takes 40 seconds with a 30-second trigger runs twice at the same time unless marked `[DisallowConcurrentExecution]`.
- **Wrong cron format:** pasting a 5-field Unix cron into Quartz fails; Quartz needs seconds first and `?` in one day field.

### 💻 Code Examples

**Simplest example: one job, one trigger, in-memory store.**

```csharp
// NuGet: Quartz.Extensions.Hosting
using Quartz;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddQuartz(q =>
{
    var jobKey = new JobKey("hello-job");
    q.AddJob<HelloJob>(opts => opts.WithIdentity(jobKey));

    q.AddTrigger(t => t
        .ForJob(jobKey)
        .WithIdentity("hello-trigger")
        .WithSimpleSchedule(s => s.WithIntervalInSeconds(5).RepeatForever()));
});
builder.Services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);  // graceful shutdown

builder.Build().Run();

public class HelloJob(ILogger<HelloJob> logger) : IJob
{
    public Task Execute(IJobExecutionContext context)
    {
        logger.LogInformation("Hello at {Time}", context.FireTimeUtc);
        return Task.CompletedTask;
    }
}
// Output (log, every 5 s):
// info: HelloJob[0] Hello at 21/12/2026 10:00:00 +00:00
// info: HelloJob[0] Hello at 21/12/2026 10:00:05 +00:00
```

**A fuller example: cron trigger, job data, no overlap, database store with clustering.**

```csharp
builder.Services.AddQuartz(q =>
{
    q.SchedulerName = "LogisticsScheduler";

    // 1. Persistent, clustered store (tables created from Quartz's SQL scripts)
    q.UsePersistentStore(s =>
    {
        s.UseSqlServer(builder.Configuration.GetConnectionString("Quartz")!);
        s.UseSystemTextJsonSerializer();
        s.UseClustering();                                   // many nodes, one schedule
    });

    // 2. Job with data
    var jobKey = new JobKey("route-optimization", "logistics");
    q.AddJob<RouteOptimizationJob>(j => j
        .WithIdentity(jobKey)
        .UsingJobData("region", "EU")
        .StoreDurably());

    // 3. Cron trigger: every 15 min, 05:00-22:59, Mon-Fri, Amsterdam time
    q.AddTrigger(t => t
        .ForJob(jobKey)
        .WithIdentity("route-optimization-weekdays", "logistics")
        .WithCronSchedule("0 0/15 5-22 ? * MON-FRI", c => c
            .InTimeZone(TimeZoneInfo.FindSystemTimeZoneById("Europe/Amsterdam"))
            .WithMisfireHandlingInstructionDoNothing()));   // 4
});
builder.Services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);

[DisallowConcurrentExecution]                                // 5
public class RouteOptimizationJob(RoutesDbContext db, ILogger<RouteOptimizationJob> logger) : IJob
{
    public async Task Execute(IJobExecutionContext context)
    {
        string region = context.MergedJobDataMap.GetString("region")!;   // 6
        int routes = await db.Routes.CountAsync(r => r.Region == region, context.CancellationToken);
        logger.LogInformation("Optimized {Count} routes in {Region}", routes, region);
    }
}
// Output (log, 05:00, 05:15, ...): Optimized 312 routes in EU
```

Step by step:
1. `UsePersistentStore` switches from RAM to the ADO.NET job store; `UseClustering` makes nodes coordinate through database locks so each trigger fires on **one** node.
2. `UsingJobData` stores a value with the job; `StoreDurably` keeps the job even if it has no triggers.
3. Quartz cron: `sec min hour day-of-month month day-of-week`. `?` means "no specific value" and must be used in one of the two day fields.
4. Misfire rule: if the app was down at a scheduled time, skip the missed runs and wait for the next one.
5. `[DisallowConcurrentExecution]` stops a second run of the **same JobKey** from starting while one is still running.
6. `MergedJobDataMap` combines the job's and the trigger's data.

**DI and scopes:** with the Microsoft DI integration (the default in Quartz 3.x), each job execution gets its **own scope**, so injecting `RoutesDbContext` into the job is safe.

**Triggering a job on demand from an API:**

```csharp
app.MapPost("/routes/optimize", async (ISchedulerFactory factory) =>
{
    IScheduler scheduler = await factory.GetScheduler();
    await scheduler.TriggerJob(new JobKey("route-optimization", "logistics"));
    return Results.Accepted();
});
// Output (HTTP): 202 Accepted; job runs within a second
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AddQuartz(q => ...)` | Registers Quartz and lets you configure jobs, triggers and the store. |
| ⭐ `AddQuartzHostedService(o => ...)` | Runs the scheduler as a hosted service. `WaitForJobsToComplete = true` lets running jobs finish at shutdown. |
| ⭐ `IJob.Execute(IJobExecutionContext)` | The method Quartz calls. Return a `Task`. |
| `q.AddJob<T>(j => j.WithIdentity(key))` | Registers a job class under a `JobKey` (name + optional group). |
| ⭐ `q.AddTrigger(t => t.ForJob(key)...)` | Adds a schedule for a job. |
| `WithSimpleSchedule(...)` | Fixed interval: every N seconds/minutes, optional repeat count. |
| ⭐ `WithCronSchedule("...")` | Cron schedule in **Quartz format** (seconds first). |
| `StartAt(...)` / `StartNow()` | When the trigger becomes active. |
| `UsingJobData(key, value)` | Stores data with the job or trigger. |
| `context.MergedJobDataMap` | Reads job + trigger data inside `Execute`. |
| `context.CancellationToken` | Cancelled when the scheduler shuts down. |
| `[DisallowConcurrentExecution]` | No two runs of the same job at the same time. |
| `[PersistJobDataAfterExecution]` | Save changes to `JobDataMap` after each run (for counters, last-run markers). |
| `UsePersistentStore(s => ...)` | Use a database job store (`UseSqlServer`, `UsePostgres`...) and optionally `UseClustering()`. |
| `ISchedulerFactory.GetScheduler()` | Gets the scheduler so you can trigger, pause or add jobs at runtime. |
| `scheduler.TriggerJob(key)` / `PauseJob(key)` / `ResumeJob(key)` | Run now, pause, resume a job. |

**Quartz cron format (6 or 7 fields):**

```text
┌──────────── second (0-59)
│ ┌────────── minute (0-59)
│ │ ┌──────── hour (0-23)
│ │ │ ┌────── day of month (1-31, ? = no specific value)
│ │ │ │ ┌──── month (1-12 or JAN-DEC)
│ │ │ │ │ ┌── day of week (1-7 or SUN-SAT, ? = no specific value)
│ │ │ │ │ │ ┌ year (optional)
0 0 2 * * ?           -> every day at 02:00:00
0/30 * * * * ?        -> every 30 seconds
0 30 8 ? * MON        -> every Monday at 08:30
0 0 12 L * ?          -> noon on the last day of every month
```

| Unix cron (Hangfire) | Quartz cron |
|---|---|
| `0 2 * * *` | `0 0 2 * * ?` |
| `*/15 * * * *` | `0 0/15 * * * ?` |
| `0 9 * * 1-5` | `0 0 9 ? * MON-FRI` |

### 🏢 Where It's Used in Real Projects

**1. A job with several triggers** (normal schedule plus an extra month-end run):

```csharp
var key = new JobKey("invoice-export");
q.AddJob<InvoiceExportJob>(j => j.WithIdentity(key));
q.AddTrigger(t => t.ForJob(key).WithIdentity("nightly").WithCronSchedule("0 0 1 * * ?"));     // 01:00 daily
q.AddTrigger(t => t.ForJob(key).WithIdentity("month-end").WithCronSchedule("0 0 18 L * ?"));  // 18:00 last day
```

**2. Loading schedules from configuration** so ops can change times without a code change:

```csharp
// appsettings.json: "Quartz": { "CleanupJob": "0 0 3 * * ?" }
string cron = builder.Configuration["Quartz:CleanupJob"]!;
var key = new JobKey(nameof(CleanupJob));
q.AddJob<CleanupJob>(j => j.WithIdentity(key));
q.AddTrigger(t => t.ForJob(key).WithCronSchedule(cron));
```

### 🤔 Which One Should I Use?

| Question | Hangfire | Quartz.NET |
|---|---|---|
| Main idea | "Run this **method call** later" | "Run this **job** on these **triggers**" |
| Fire-and-forget from app code | ⭐ One line | Possible, more ceremony |
| Complex calendars, seconds, many triggers per job | Basic cron | ⭐ Very rich |
| Persistence | Always (needs storage) | Optional (RAM or database) |
| Multi-server | Shared storage, built in | Clustering with ADO.NET store |
| Dashboard | ⭐ Built in | Not built in (community UIs) |
| Retries | Automatic (10 by default) | You handle it (rethrow, `JobExecutionException`, listeners) |
| Licence | LGPL + paid Pro | Apache 2.0, fully free |

```mermaid
flowchart TD
    A["Need background jobs"] --> B{"Must survive restart or run once across servers?"}
    B -->|"No"| C["BackgroundService + PeriodicTimer"]
    B -->|"Yes"| D{"Mostly enqueue-from-code jobs, want a dashboard and auto retry?"}
    D -->|"Yes"| E["Hangfire"]
    D -->|"No, mostly complex time-based schedules"| F["Quartz.NET"]
```

### 🔑 Key Takeaway

Quartz.NET = **Job (what) + Trigger (when) + Scheduler (engine)**. Use a persistent, clustered store when you run more than one instance, and `[DisallowConcurrentExecution]` for jobs that must not overlap.

**Memory hook:** "Quartz is a **watch**: precise ticking (seconds, calendars). Hangfire is a **queue**: drop a call in, it gets done."

---

## Common Mistakes and Gotchas

### Job Scheduling and Cron Expressions

- Assuming schedules run in local time. Both libraries default to **UTC**; set a time zone explicitly.
- Writing jobs that are not idempotent. Every scheduler can run a job twice (retry, crash, misfire), so design for it.
- Using a scheduler library for a tiny in-process loop. A `BackgroundService` is simpler.

### Hangfire

- Passing large objects as arguments; they are serialized into the database and break when the class changes.

```csharp
// ❌ Whole entity serialized into the job
jobs.Enqueue<Mailer>(m => m.SendOrderMail(order));

// ✅ Pass the id, load fresh data inside the job
jobs.Enqueue<Mailer>(m => m.SendOrderMail(order.Id));
```

- Enqueuing a lambda that captures local services: `jobs.Enqueue(() => _service.Do())` stores a call on the service's **type**, not that instance; dependencies come from DI at run time. Prefer `Enqueue<IService>(s => s.Do())`.
- Exposing `/hangfire` without an authorization filter, or adding `AddHangfireServer()` to every app when only one should process jobs.
- Calling `AddOrUpdate` with a changing id (for example including a date). That creates a new recurring job every deploy.

### Quartz.NET

- Using the default `RAMJobStore` with several instances: jobs run once per instance and schedules are lost on restart.
- Using Unix 5-field cron: Quartz needs seconds first and `?` in one day field.

```csharp
// ❌ Throws FormatException in Quartz
.WithCronSchedule("0 2 * * *")

// ✅ Quartz format
.WithCronSchedule("0 0 2 * * ?")
```

- Forgetting `[DisallowConcurrentExecution]` on long jobs with short intervals, so runs overlap.
- Not setting `WaitForJobsToComplete = true`, so shutdown interrupts running jobs.

---

## Try It Yourself

1. **(Easy)** Convert these schedules to both Unix (Hangfire) and Quartz cron: (a) every day at 06:30, (b) every 10 minutes, (c) every Friday at 17:00.
2. **(Easy)** In a minimal API with Hangfire, add an endpoint `POST /reminders/{userId}` that schedules a reminder job to run 1 hour later and returns the job id.
3. **(Medium)** With Quartz.NET, create a `HeartbeatJob` that runs every 10 seconds and logs a counter that increases on each run and is kept between runs (use the `JobDataMap`). Make sure two runs can never overlap.

### Answers

1.

| Schedule | Unix / Hangfire | Quartz |
|---|---|---|
| (a) Daily 06:30 | `30 6 * * *` | `0 30 6 * * ?` |
| (b) Every 10 min | `*/10 * * * *` | `0 0/10 * * * ?` |
| (c) Friday 17:00 | `0 17 * * 5` | `0 0 17 ? * FRI` |

2.
```csharp
app.MapPost("/reminders/{userId:int}", (int userId, IBackgroundJobClient jobs) =>
{
    string id = jobs.Schedule<IReminderService>(s => s.SendAsync(userId), TimeSpan.FromHours(1));
    return Results.Ok(new { jobId = id });
});
// Output (HTTP): 200 { "jobId": "17" }
// Dashboard: job 17 in "Scheduled", runs in 1 hour
```

3.
```csharp
builder.Services.AddQuartz(q =>
{
    var key = new JobKey("heartbeat");
    q.AddJob<HeartbeatJob>(j => j.WithIdentity(key).UsingJobData("count", 0));
    q.AddTrigger(t => t.ForJob(key)
        .WithSimpleSchedule(s => s.WithIntervalInSeconds(10).RepeatForever()));
});
builder.Services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);

[DisallowConcurrentExecution]          // never two runs at once
[PersistJobDataAfterExecution]         // save JobDataMap changes after each run
public class HeartbeatJob(ILogger<HeartbeatJob> logger) : IJob
{
    public Task Execute(IJobExecutionContext context)
    {
        int count = context.JobDetail.JobDataMap.GetInt("count") + 1;
        context.JobDetail.JobDataMap.Put("count", count);
        logger.LogInformation("Heartbeat #{Count}", count);
        return Task.CompletedTask;
    }
}
// Output: Heartbeat #1, Heartbeat #2, Heartbeat #3 ... (every 10 s)
```

Note: write to `JobDetail.JobDataMap` (not `MergedJobDataMap`) so the change is persisted.

---

## Interview Questions

### Q1. When would you use Hangfire or Quartz.NET instead of a BackgroundService? ⭐

> **Answer:** When jobs must **survive restarts**, **retry** on failure, run **once across multiple servers**, follow a **real calendar** (cron, time zones) or need **monitoring**. A `BackgroundService` is in-memory and per-process: fine for simple loops while the app runs, but each instance runs its own copy and nothing is persisted.

---

### Q2. What is the difference between Hangfire and Quartz.NET? ⭐

> **Answer:** Hangfire serializes **method calls** into persistent storage and runs them later, with automatic retries and a built-in dashboard; it is best for fire-and-forget and simple recurring jobs. Quartz.NET is a **scheduler** built on **jobs and triggers**, with cron including seconds, calendars, misfire rules and clustering; it is best for complex time-based schedules.

| | Hangfire | Quartz.NET |
|---|---|---|
| Model | Method call as a job | Job + Trigger |
| Dashboard | Built in | None built in |
| Retries | Automatic | Manual |
| Storage | Required | RAM or database |

---

### Q3. What job types does Hangfire support? ⭐

> **Answer:** **Fire-and-forget** (`Enqueue`), **delayed** (`Schedule`), **recurring** (`RecurringJob.AddOrUpdate` with cron) and **continuations** (`ContinueJobWith`). Hangfire Pro adds **batches**.

```csharp
jobs.Enqueue(() => Console.WriteLine("now"));
jobs.Schedule(() => Console.WriteLine("later"), TimeSpan.FromMinutes(5));
RecurringJob.AddOrUpdate("daily", () => Console.WriteLine("daily"), Cron.Daily);
```

---

### Q4. How does Hangfire make sure a job is not lost if the server crashes?

> **Answer:** Every job is stored in persistent storage before it runs, and its state (Enqueued, Processing, Succeeded, Failed) is updated there. If a server dies while processing, the job's fetch lock times out and another server picks it up again. That is also why jobs should be **idempotent**: they can run more than once.

---

### Q5. Why should Hangfire job arguments be small and simple?

> **Answer:** Arguments are serialized to JSON and stored in the database. Large objects bloat storage, and if the class shape changes, old queued jobs fail to deserialize. Data can also be stale by the time the job runs. Pass **IDs** and load fresh data inside the job.

---

### Q6. What are a job and a trigger in Quartz.NET? ⭐

> **Answer:** A **job** is a class implementing `IJob` with `Execute(IJobExecutionContext)`: the work to do. A **trigger** is the schedule that fires it (simple interval, cron, one-off). Jobs and triggers are separate, so one job can have several triggers and you can change the schedule without touching the job.

---

### Q7. How is Quartz cron different from Unix cron?

> **Answer:** Quartz cron has **seconds as the first field** (6 or optional 7 fields with year), and one of day-of-month or day-of-week must be `?`. It also supports `L` (last), `W` (nearest weekday) and `#` (nth weekday of month). Example: Unix `0 2 * * *` = Quartz `0 0 2 * * ?`.

---

### Q8. How do you stop a scheduled job from running twice at the same time?

> **Answer:** In Quartz, put `[DisallowConcurrentExecution]` on the job class. In Hangfire, use `[DisableConcurrentExecution(timeoutInSeconds)]`, which takes a distributed lock in storage. Across multiple servers this only works with a **shared** store (Hangfire storage, Quartz ADO.NET store with clustering).

---

### Q9. How do you run Quartz.NET safely on multiple instances?

> **Answer:** Use the **ADO.NET persistent job store** (`UsePersistentStore` with `UseSqlServer`/`UsePostgres`) and enable **clustering** (`UseClustering`). All nodes share the same tables and use database locks so each trigger fires on exactly one node; if a node dies, others recover its jobs. All nodes' clocks should be in sync.

---

### Q10. Can you use scoped services like DbContext inside Hangfire or Quartz jobs?

> **Answer:** Yes. With `Hangfire.AspNetCore` and Quartz's Microsoft DI integration, each job execution is resolved from its **own DI scope**, which is disposed after the job. So you can inject `DbContext` into the job class constructor. This is different from a `BackgroundService`, where you create scopes yourself (see [IHostedService, BackgroundService and Worker Services](01-IHostedService-BackgroundService-and-Worker-Services.md)).

---

### Q11. What is a misfire in Quartz.NET?

> **Answer:** A scheduled fire time that was missed, for example because the app was down or all threads were busy. The trigger's **misfire instruction** decides what happens: fire once now (`WithMisfireHandlingInstructionFireAndProceed`), skip to the next scheduled time (`DoNothing`), or fire all missed runs (`IgnoreMisfires`).

---

### Q12. How do you secure the Hangfire dashboard?

> **Answer:** By default it only allows **local** requests. For remote access, pass `DashboardOptions.Authorization` with your own `IDashboardAuthorizationFilter` (for example "user is in Admin role"), and optionally `IsReadOnlyFunc` to make it view-only for some users. Never expose it publicly without authorization, because it can delete and re-run jobs.

---

Prev: [IHostedService, BackgroundService and Worker Services](01-IHostedService-BackgroundService-and-Worker-Services.md)

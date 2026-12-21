# IHostedService, BackgroundService and Worker Services

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. IHostedService vs BackgroundService](#1-ihostedservice-vs-backgroundservice)
- [2. Worker Services](#2-worker-services)
- [3. Using Scoped Services Inside Background Services](#3-using-scoped-services-inside-background-services)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Not every piece of work in an application starts with an HTTP request. A shop needs to send queued emails, a bank needs to sync exchange rates every five minutes, a factory system needs to read messages from a queue all day long. This work runs **in the background**, for as long as the application is alive, and it must start when the app starts and stop cleanly when the app shuts down. .NET gives you one standard way to do that: **hosted services**, run by the **Generic Host** (the object that starts your app, owns the DI container, configuration and logging, and controls startup and shutdown). The same model works inside an ASP.NET Core web app and in a stand-alone **worker service** with no web server at all.

This note covers:
- **IHostedService vs BackgroundService**: the low-level start/stop contract, and the helper base class that gives you one long-running loop.
- **Worker services**: the project template for apps that only do background work, and how to run them as a Windows Service, a Linux systemd service or a container.
- **Using scoped services inside background services**: how to safely use `DbContext` and other scoped services from a singleton background service.

**Summary to remember:** a hosted service is a class the host **starts at app startup and stops at shutdown**. `IHostedService` gives you `StartAsync`/`StopAsync`; `BackgroundService` implements them for you and asks you to write one method, `ExecuteAsync`, that loops until the `stoppingToken` is cancelled. Hosted services are **singletons**, so create a **scope** for every unit of work that needs scoped services.

**Before you read this:** `async`/`await` and `CancellationToken`, DI basics and lifetimes ([Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md)), and how scopes work ([IServiceProvider, Scopes and Keyed Services](../03-Dependency-Injection/03-IServiceProvider-Scopes-and-Keyed-Services.md)). `Program.cs` and the builder are covered in [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md).

---

## 1. IHostedService vs BackgroundService

### 🧭 In a Nutshell

| Type | What it is | You write |
|---|---|---|
| ⭐ **`IHostedService`** | An interface with two methods. The host calls `StartAsync` when the app starts and `StopAsync` when it stops. | Both methods yourself. |
| ⭐ **`BackgroundService`** | An abstract class that **implements `IHostedService` for you**. Its `StartAsync` starts your `ExecuteAsync` as a background task; its `StopAsync` cancels a token and waits for that task. | Only `ExecuteAsync(CancellationToken stoppingToken)`. |
| **`IHostedLifecycleService`** (.NET 8+) | Extends `IHostedService` with extra hooks: `StartingAsync`, `StartedAsync`, `StoppingAsync`, `StoppedAsync`. | Only when you need to run code at a precise moment of startup/shutdown. |

You register either kind with `AddHostedService<T>()`. The host creates **one instance** (a singleton) and drives its lifetime.

```mermaid
sequenceDiagram
    participant Host
    participant Svc as "Your BackgroundService"
    Host->>Svc: StartAsync(token)
    Svc-->>Host: returns quickly (ExecuteAsync keeps running)
    Note over Svc: ExecuteAsync loops: do work, wait, repeat
    Host->>Host: app runs, serves requests
    Host->>Svc: StopAsync(token) on Ctrl+C / SIGTERM
    Svc->>Svc: stoppingToken is cancelled
    Svc-->>Host: ExecuteAsync finishes, StopAsync returns
```

### 🎯 Why Do We Need It?

Hosted services give you:

1. **A managed lifetime.** Your background work starts with the app and gets a clear "please stop now" signal at shutdown, so it can finish the current item instead of being killed mid-write.
2. **Full access to DI, configuration and logging.** The service is created by the same container as the rest of the app, so you inject `ILogger<T>`, `IOptions<T>`, `IServiceScopeFactory` and so on.
3. **One standard pattern** that works in a web app, a console worker, a Windows Service and a Kubernetes pod.

Without it, people start work with `Task.Run(...)` in `Program.cs` or use a `System.Threading.Timer` stored in a static field. Nobody waits for that work at shutdown, nobody logs its exceptions, and it can't use DI cleanly.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a shop's night cleaner.**
- `IHostedService` is the **contract**: "come in when the shop opens (`StartAsync`), leave when it closes (`StopAsync`)". How you spend the day is up to you.
- `BackgroundService` is a **ready-made job description**: "when the shop opens, start your cleaning round (`ExecuteAsync`) and keep going until the manager rings the closing bell (`stoppingToken`)".
- The **host** is the shop manager who opens and closes the doors for everyone.

**Real project view:** an e-commerce API has three hosted services: one warms the product cache at startup (`IHostedService`, work done in `StartAsync`), one reads the "order placed" queue all day (`BackgroundService`), and one deletes expired carts every hour (`BackgroundService` with `PeriodicTimer`).

What goes wrong if done the other way:
- **Slow or stuck startup:** doing long work directly in `StartAsync` blocks the app; the web server doesn't start listening until all `StartAsync` calls have returned.
- **Lost work at shutdown:** ignoring the `stoppingToken` means the host waits for its shutdown timeout (30 seconds by default) and then just stops, possibly in the middle of saving data.
- **App suddenly exits:** since .NET 6, an **unhandled exception in `ExecuteAsync` stops the whole host** by default. A single missing `try/catch` can take down the web API.

### 💻 Code Examples

**Simplest example: a `BackgroundService` that ticks every second.**

```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHostedService<TickService>();
builder.Build().Run();

public class TickService(ILogger<TickService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("Tick at {Time}", DateTimeOffset.Now);
            await Task.Delay(TimeSpan.FromSeconds(1), stoppingToken);
        }
    }
}
// Output:
// info: TickService[0] Tick at 21/12/2026 10:00:00
// info: TickService[0] Tick at 21/12/2026 10:00:01
// (Ctrl+C) -> Task.Delay throws OperationCanceledException, the loop ends, host stops cleanly
```

**The same idea written with plain `IHostedService`** (you manage the timer and the stop logic yourself):

```csharp
public class TimerHostedService(ILogger<TimerHostedService> logger) : IHostedService, IDisposable
{
    private Timer? _timer;

    public Task StartAsync(CancellationToken cancellationToken)
    {
        logger.LogInformation("Starting");
        _timer = new Timer(_ => logger.LogInformation("Tick"), null,
                           TimeSpan.Zero, TimeSpan.FromSeconds(1));
        return Task.CompletedTask;           // return fast so startup continues
    }

    public Task StopAsync(CancellationToken cancellationToken)
    {
        logger.LogInformation("Stopping");
        _timer?.Change(Timeout.Infinite, 0); // stop firing
        return Task.CompletedTask;
    }

    public void Dispose() => _timer?.Dispose();
}
// Output: Starting, Tick, Tick, ... Stopping
```

**A fuller, production-style `BackgroundService` with `PeriodicTimer` and error handling:**

```csharp
public class ExchangeRateSyncService(
    ILogger<ExchangeRateSyncService> logger,
    IRateClient rates) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));   // 1

        do
        {
            try
            {
                await rates.SyncAsync(stoppingToken);                     // 2
                logger.LogInformation("Rates synced");
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                break;                                                    // 3
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Rate sync failed, will retry next tick"); // 4
            }
        }
        while (await timer.WaitForNextTickAsync(stoppingToken));          // 5
    }
}
// Output (log):
// info: Rates synced
// fail: Rate sync failed, will retry next tick   (when the API is down)
// info: Rates synced
```

Step by step:
1. `PeriodicTimer` (.NET 6+) is an async-friendly timer. It never runs two ticks at once, unlike `System.Threading.Timer`.
2. Pass `stoppingToken` to every async call so shutdown can interrupt it.
3. Cancellation during shutdown is normal, so exit quietly.
4. Any other exception is logged and swallowed, so one failure does not stop the host.
5. `WaitForNextTickAsync` waits for the next tick and returns `false` (or throws on cancellation) when the app is stopping.

**`IHostedLifecycleService` (.NET 8+): code that must run before other services start.**

```csharp
public class MigrationRunner(ILogger<MigrationRunner> logger) : IHostedLifecycleService
{
    public Task StartingAsync(CancellationToken ct) { logger.LogInformation("1. Starting"); return Task.CompletedTask; }
    public Task StartAsync(CancellationToken ct)    { logger.LogInformation("2. Start");    return Task.CompletedTask; }
    public Task StartedAsync(CancellationToken ct)  { logger.LogInformation("3. Started");  return Task.CompletedTask; }
    public Task StoppingAsync(CancellationToken ct) { logger.LogInformation("4. Stopping"); return Task.CompletedTask; }
    public Task StopAsync(CancellationToken ct)     { logger.LogInformation("5. Stop");     return Task.CompletedTask; }
    public Task StoppedAsync(CancellationToken ct)  { logger.LogInformation("6. Stopped");  return Task.CompletedTask; }
}
// Output: 1. Starting, 2. Start, 3. Started ... (Ctrl+C) ... 4. Stopping, 5. Stop, 6. Stopped
```

The host runs **all** services' `StartingAsync` before **any** `StartAsync`, then all `StartedAsync`. That is useful for "run migrations before anyone else starts".

### 📋 Methods Explained

**`IHostedService` and `IHostedLifecycleService`**

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `StartAsync(CancellationToken)` | Called once at startup. Kick off work and **return quickly**; the token is cancelled if startup is aborted. |
| ⭐ `StopAsync(CancellationToken)` | Called once at graceful shutdown. Stop work and clean up; the token is cancelled when the shutdown timeout runs out. |
| `StartingAsync` / `StartedAsync` | (.NET 8+) Run before / after every service's `StartAsync`. |
| `StoppingAsync` / `StoppedAsync` | (.NET 8+) Run before / after every service's `StopAsync`. |

**`BackgroundService`**

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `ExecuteAsync(CancellationToken stoppingToken)` | The method you override. Your long-running loop lives here. |
| ⭐ `stoppingToken` | Cancelled when the host starts shutting down. Check it and pass it to every async call. |
| `ExecuteTask` | The `Task` returned by `ExecuteAsync`, so you can see if it finished or faulted. |
| `StartAsync` / `StopAsync` | Already implemented: start `ExecuteAsync`; cancel the token and wait for the task. Override only if you also call `base`. |

**Host settings that affect hosted services (`HostOptions`)**

| Option | What it does (plain words) |
|---|---|
| ⭐ `ShutdownTimeout` | How long the host waits for all `StopAsync` calls (default **30 seconds** since .NET 6; it was 5 before). |
| ⭐ `BackgroundServiceExceptionBehavior` | `StopHost` (default since .NET 6): an unhandled exception in `ExecuteAsync` stops the app. `Ignore`: log it and keep the app running (the failed service stays dead). |
| `ServicesStartConcurrently` / `ServicesStopConcurrently` | (.NET 8+) Start/stop all hosted services in parallel instead of one by one. |

**State trace of a graceful shutdown (Ctrl+C or Docker SIGTERM):**

```text
1. OS signal arrives           -> host starts stopping, IHostApplicationLifetime.ApplicationStopping fires
2. Host calls StopAsync         -> on each hosted service, in REVERSE registration order
3. BackgroundService.StopAsync  -> cancels stoppingToken
4. Your loop sees cancellation  -> finishes current item, returns from ExecuteAsync
5. StopAsync completes          -> or the ShutdownTimeout (30 s) expires and the host stops anyway
6. Host disposes the container  -> singletons (and your service) are disposed, process exits
```

> **Startup note:** a `BackgroundService` only lets startup continue once `ExecuteAsync` reaches its first real `await`. Synchronous code at the top of `ExecuteAsync` (a long `while` without `await`, a `.Result` call) blocks every service registered after it and the web server. Start with an `await` (or `await Task.Yield();`) to be safe. .NET 10 changed `BackgroundService` to run the whole of `ExecuteAsync` on a background task, which removes this trap, but the habit is still good for older versions.

### 🏢 Where It's Used in Real Projects

**1. A queue of background work fed by API requests.** The API returns `202 Accepted` at once, and a `BackgroundService` does the slow work. `Channel<T>` is a thread-safe, async in-memory queue.

```csharp
builder.Services.AddSingleton(Channel.CreateBounded<string>(100));   // max 100 queued items
builder.Services.AddHostedService<EmailSender>();

app.MapPost("/signup", async (string email, Channel<string> queue) =>
{
    await queue.Writer.WriteAsync(email);   // fast: just queue it
    return Results.Accepted();
});

public class EmailSender(Channel<string> queue, ILogger<EmailSender> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var email in queue.Reader.ReadAllAsync(stoppingToken))
            logger.LogInformation("Sending welcome mail to {Email}", email);
    }
}
// Output (log): Sending welcome mail to ana@example.com
```

> An in-memory queue is lost if the process crashes. For work that must never be lost, use a real message broker or a persistent scheduler (see [Scheduling with Hangfire and Quartz.NET](02-Scheduling-Hangfire-and-Quartz.md)).

**2. Warming a cache at startup.** Work that **must** finish before traffic arrives goes in `StartAsync` of a plain `IHostedService`, because the server waits for it.

```csharp
public class CacheWarmup(IProductCache cache) : IHostedService
{
    public Task StartAsync(CancellationToken ct) => cache.LoadAllAsync(ct);   // server waits for this
    public Task StopAsync(CancellationToken ct) => Task.CompletedTask;
}
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Need work tied to app lifetime?"] --> B{"Long-running loop or queue consumer?"}
    B -->|"Yes"| C["BackgroundService (override ExecuteAsync)"]
    B -->|"No, just something at start/stop"| D{"Need exact order vs other services?"}
    D -->|"No"| E["IHostedService (StartAsync / StopAsync)"]
    D -->|"Yes, .NET 8+"| F["IHostedLifecycleService"]
    A --> G{"Must survive restarts, run on a schedule, retry?"}
    G -->|"Yes"| H["Hangfire / Quartz.NET (see next note)"]
```

| | `IHostedService` | `BackgroundService` |
|---|---|---|
| You implement | `StartAsync` + `StopAsync` | `ExecuteAsync` only |
| Cancellation | You build it | `stoppingToken` given to you |
| Best for | Short start/stop work, timers you manage | ⭐ Loops, polling, queue consumers |
| Blocks startup? | Yes, until `StartAsync` returns | Only until the first `await` in `ExecuteAsync` |

### 🔑 Key Takeaway

`IHostedService` = "tell me when to start and stop". `BackgroundService` = "give me a loop and a stop token". Always honour `stoppingToken` and catch exceptions inside the loop.

**Memory hook:** "**I**HostedService is the **I**nterface (start/stop), **B**ackgroundService is the **B**ody (one loop)."

---

## 2. Worker Services

### 🧭 In a Nutshell

A **worker service** ⭐ is a .NET app that **only runs hosted services**: no web server, no controllers, no pages. You create one with `dotnet new worker`. It uses the **Generic Host** (`Host.CreateApplicationBuilder`), so it gets the same DI, configuration (`appsettings.json`, environment variables), logging and graceful shutdown as an ASP.NET Core app.

The template gives you:
- A project using the `Microsoft.NET.Sdk.Worker` SDK.
- `Program.cs` that builds a host and registers one `Worker` class.
- `Worker.cs`, a `BackgroundService` that logs every second.

You can run the same worker as a console app, a **Windows Service**, a **Linux systemd service**, or a **container** (Docker, Kubernetes).

### 🎯 Why Do We Need It?

A worker service gives you a **small, focused process for background work** that you can deploy, scale and restart separately from your web API. A queue consumer that needs 10 instances doesn't force you to run 10 copies of the website, and a crash in the consumer doesn't affect user requests.

Before worker services, teams wrote a raw console app with a `while (true)` loop and their own config and logging, or used the old .NET Framework `ServiceBase` class, which only worked on Windows and was hard to test. The worker template replaces both with one cross-platform model.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant kitchen vs the dining room.** The web API is the **dining room**, where guests (requests) are served right away. The worker service is the **kitchen prep team** working behind the scenes: chopping, baking bread for tomorrow. They share the same company rules (DI, config, logging) but work in a separate room, so a busy kitchen doesn't block the front door.

**Real project view:** an insurance company has an `Orders.Api` (ASP.NET Core) and an `Orders.Worker` (worker service) in the same solution. Both reference a shared `Orders.Core` library. The API publishes "policy created" messages to a queue; the worker consumes them, generates PDFs and emails customers. In Kubernetes the API runs 3 pods and the worker runs 5 pods, scaled on queue length.

What goes wrong if done the other way:
- **Running heavy background jobs inside the web API:** they compete for CPU and memory with user requests, so the API slows down under load. Every API instance also runs the job, which can cause **duplicate processing**.
- **A hand-made console loop:** no graceful shutdown, so a deploy kills the process mid-message; no standard config or logging.

### 💻 Code Examples

**Simplest example: what `dotnet new worker` creates.**

```powershell
dotnet new worker -n Orders.Worker
cd Orders.Worker
dotnet run
# Output:
# info: Orders.Worker.Worker[0] Worker running at: 12/21/2026 10:00:00 +00:00
# info: Microsoft.Hosting.Lifetime[0] Application started. Press Ctrl+C to shut down.
```

```csharp
// Program.cs
var builder = Host.CreateApplicationBuilder(args);   // Generic Host: DI, config, logging
builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

```csharp
// Worker.cs
public class Worker(ILogger<Worker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            logger.LogInformation("Worker running at: {time}", DateTimeOffset.Now);
            await Task.Delay(1000, stoppingToken);
        }
    }
}
```

```xml
<!-- Orders.Worker.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Worker">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Hosting" Version="9.0.0" />
  </ItemGroup>
</Project>
```

**A fuller worker: typed options, a second service, and running as a Windows Service or systemd service.**

```csharp
var builder = Host.CreateApplicationBuilder(args);

// 1. Options from appsettings.json "Queue" section
builder.Services.Configure<QueueOptions>(builder.Configuration.GetSection("Queue"));

// 2. Normal DI registrations
builder.Services.AddSingleton<IQueueClient, AzureQueueClient>();
builder.Services.AddHostedService<OrderConsumer>();

// 3. Integrate with the OS service manager (each does nothing when run as a plain console app)
builder.Services.AddWindowsService(o => o.ServiceName = "Orders Worker");  // NuGet: Microsoft.Extensions.Hosting.WindowsServices
builder.Services.AddSystemd();                                             // NuGet: Microsoft.Extensions.Hosting.Systemd

builder.Build().Run();

public class QueueOptions
{
    public string Name { get; set; } = "orders";
    public int BatchSize { get; set; } = 10;
}

public class OrderConsumer(IQueueClient queue, IOptions<QueueOptions> options,
                           ILogger<OrderConsumer> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var opt = options.Value;
        while (!stoppingToken.IsCancellationRequested)
        {
            var messages = await queue.ReceiveAsync(opt.Name, opt.BatchSize, stoppingToken);
            logger.LogInformation("Got {Count} messages from {Queue}", messages.Count, opt.Name);
            if (messages.Count == 0)
                await Task.Delay(TimeSpan.FromSeconds(2), stoppingToken);   // back off when idle
        }
    }
}
// Output (log): Got 10 messages from orders
```

Step by step:
1. `Host.CreateApplicationBuilder` (.NET 7+) reads `appsettings.json`, `appsettings.{Environment}.json`, environment variables and command-line args, and sets up console logging.
2. Services are registered exactly like in a web app.
3. `AddWindowsService` makes the host talk to the Windows Service Control Manager (start/stop events, logging to Event Log, content root set to the exe folder). `AddSystemd` does the same for Linux systemd (ready notification, journal-friendly logs).
4. `Run()` blocks until shutdown is requested, then stops every hosted service gracefully.

**Installing it as a Windows Service:**

```powershell
dotnet publish -c Release -o C:\services\orders
sc.exe create "Orders Worker" binPath= "C:\services\orders\Orders.Worker.exe" start= auto
sc.exe start "Orders Worker"
# Output: SERVICE_NAME: Orders Worker  STATE: 2 START_PENDING
```

**Running it on Linux with systemd** (`/etc/systemd/system/orders.service`):

```ini
[Unit]
Description=Orders Worker

[Service]
Type=notify
ExecStart=/opt/orders/Orders.Worker
Restart=always

[Install]
WantedBy=multi-user.target
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `Host.CreateApplicationBuilder(args)` | (.NET 7+) Creates a Generic Host builder with default config, logging and DI. The non-web twin of `WebApplication.CreateBuilder`. |
| `Host.CreateDefaultBuilder(args)` | The older callback style (`.ConfigureServices(...)`). Still works; you'll see it in older code. |
| ⭐ `builder.Services.AddHostedService<T>()` | Registers `T` as a singleton hosted service the host will start and stop. |
| `builder.Build()` | Builds the host and the DI container. |
| `host.Run()` / `RunAsync()` | Starts all hosted services and blocks until shutdown. |
| `AddWindowsService()` | Lets the app run as a Windows Service. |
| `AddSystemd()` | Lets the app run as a systemd service on Linux. |
| `IHostApplicationLifetime` | Inject it to get `ApplicationStarted` / `ApplicationStopping` / `ApplicationStopped` events, or call `StopApplication()` to shut down yourself. |
| `IHostEnvironment` | Tells you the environment name (`Development`, `Production`) and content root. |

**Generic Host vs Web Host builders:**

| | Worker (`Host.CreateApplicationBuilder`) | Web app (`WebApplication.CreateBuilder`) |
|---|---|---|
| DI, config, logging | ✅ | ✅ |
| Hosted services | ✅ | ✅ |
| Kestrel, middleware, routing | ❌ | ✅ |
| SDK in csproj | `Microsoft.NET.Sdk.Worker` | `Microsoft.NET.Sdk.Web` |

### 🏢 Where It's Used in Real Projects

**1. A container worker that stops cleanly when Kubernetes scales down.** Kubernetes sends `SIGTERM` and waits (30 seconds by default) before killing the pod. The Generic Host turns `SIGTERM` into a graceful shutdown, so the worker finishes its current message.

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25)); // < pod's grace period
```

```dockerfile
FROM mcr.microsoft.com/dotnet/runtime:9.0
COPY out/ /app
ENTRYPOINT ["dotnet", "/app/Orders.Worker.dll"]
```

Note the base image is `dotnet/runtime`, not `dotnet/aspnet`: a worker doesn't need ASP.NET Core.

**2. A worker that stops itself when its job is done** (for example a nightly import run by a scheduler or a Kubernetes CronJob):

```csharp
public class ImportOnce(IImporter importer, IHostApplicationLifetime lifetime) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await importer.RunAsync(stoppingToken);
        lifetime.StopApplication();          // ends the process with exit code 0
    }
}
// Output: Application is shutting down...
```

### 🤔 Which One Should I Use?

| Situation | Put the background work in... |
|---|---|
| Small, light job closely tied to the API (cache refresh, cleanup) | ✅ A `BackgroundService` inside the web app |
| Heavy or long jobs, queue consumers, needs its own scaling | ⭐ A separate worker service |
| Must run on a Windows server as a service | Worker service + `AddWindowsService` |
| Runs once on a schedule, then exits | Worker + `StopApplication()`, started by a Kubernetes CronJob or Task Scheduler; or a scheduler library |
| Needs persistence, retries, a dashboard | Hangfire or Quartz.NET ([next note](02-Scheduling-Hangfire-and-Quartz.md)) |

### 🔑 Key Takeaway

A worker service is "ASP.NET Core without the web part": Generic Host + DI + config + logging + hosted services, deployable as a console app, Windows Service, systemd service or container.

**Rule of thumb:** "If it serves users, put it in the API. If it serves the queue, put it in a worker."

---

## 3. Using Scoped Services Inside Background Services

### 🧭 In a Nutshell

Hosted services are **singletons**: one instance for the whole life of the app. Many services you want to use inside them, like an EF Core `DbContext` or a repository, are **scoped**: one instance per unit of work (in a web app, per HTTP request). A background service has **no HTTP request**, so there is no scope until you **create one yourself**.

The pattern ⭐:
1. Inject **`IServiceScopeFactory`** (a singleton, safe to inject anywhere).
2. For **each unit of work** (one loop iteration, one message, one job), call `CreateAsyncScope()`.
3. Resolve the scoped services from `scope.ServiceProvider`.
4. Dispose the scope when the unit of work is done (`await using`), which disposes the `DbContext` with it.

How scopes and `IServiceProvider` work in general is explained in [IServiceProvider, Scopes and Keyed Services](../03-Dependency-Injection/03-IServiceProvider-Scopes-and-Keyed-Services.md). This section is about the **full worker pattern**.

### 🎯 Why Do We Need It?

Creating a scope per unit of work gives you:
- **A fresh `DbContext` every time**, so its change tracker doesn't grow forever and one failed save doesn't poison the next one.
- **Correct disposal**: database connections go back to the pool at the end of each unit of work.
- **The same behaviour as a web request**, so your existing scoped services (repositories, unit of work, `IOptionsSnapshot`) work unchanged.

If you inject a scoped service straight into the hosted service's constructor, you get the **captive dependency** problem: the scoped service is captured by a singleton and lives forever. See [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) for why that is harmful. In Development, ASP.NET Core's scope validation turns this into a startup error instead.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel housekeeper and the cleaning trolley.** The housekeeper (singleton background service) works all day. For **each room** (unit of work) they take a **fresh set of towels and sheets** (a new scope with a new `DbContext`) and drop the used set in the laundry when the room is done (dispose the scope). Using the same towels in every room all day would be the captive-dependency bug.

**Real project view:** an order-processing worker reads 50 messages per batch. For each message it creates a scope, resolves `OrdersDbContext` and `IPaymentService`, processes the order and saves. If one message fails, only that scope's `DbContext` is affected; the next message starts clean.

What goes wrong if done the other way:
- **One scope for the whole service lifetime** (created once at the top of `ExecuteAsync`): the `DbContext` tracks every entity ever loaded, memory grows for days, queries slow down, and you read stale data.
- **`DbContext` injected into the constructor**: startup error in Development; in Production (where validation is off by default) a long-lived context shared by everything, with memory growth and thread-safety bugs.
- **No scope disposal**: connections are not returned to the pool and you eventually hit "Timeout expired. The timeout period elapsed prior to obtaining a connection from the pool".

### 💻 Code Examples

**Simplest example: one scope per loop iteration.**

```csharp
public class CleanupService(IServiceScopeFactory scopeFactory, ILogger<CleanupService> logger)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromHours(1));
        do
        {
            await using (var scope = scopeFactory.CreateAsyncScope())          // new scope
            {
                var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>(); // scoped
                int deleted = await db.Carts
                    .Where(c => c.ExpiresAt < DateTime.UtcNow)
                    .ExecuteDeleteAsync(stoppingToken);
                logger.LogInformation("Deleted {Count} expired carts", deleted);
            }                                                                    // DbContext disposed here
        }
        while (await timer.WaitForNextTickAsync(stoppingToken));
    }
}
// Output (log): Deleted 42 expired carts
```

**A fuller version: scope per message, with a dedicated "processor" class.** Keeping the real work in a scoped class means the background service stays tiny and the logic is easy to unit test.

```csharp
// Program.cs
builder.Services.AddDbContext<OrdersDbContext>(o => o.UseSqlServer(cs));   // scoped
builder.Services.AddScoped<IOrderProcessor, OrderProcessor>();             // scoped
builder.Services.AddHostedService<OrderConsumer>();                        // singleton

// 1. The scoped class that does the real work
public interface IOrderProcessor { Task ProcessAsync(OrderMessage msg, CancellationToken ct); }

public class OrderProcessor(OrdersDbContext db, ILogger<OrderProcessor> logger) : IOrderProcessor
{
    public async Task ProcessAsync(OrderMessage msg, CancellationToken ct)
    {
        db.Orders.Add(new Order { Id = msg.OrderId, Total = msg.Total });
        await db.SaveChangesAsync(ct);
        logger.LogInformation("Saved order {Id}", msg.OrderId);
    }
}

// 2. The singleton background service: only loops and creates scopes
public class OrderConsumer(IQueueClient queue, IServiceScopeFactory scopeFactory,
                           ILogger<OrderConsumer> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var msg in queue.ReadAllAsync(stoppingToken))
        {
            try
            {
                await using var scope = scopeFactory.CreateAsyncScope();        // 3
                var processor = scope.ServiceProvider.GetRequiredService<IOrderProcessor>();
                await processor.ProcessAsync(msg, stoppingToken);              // 4
                await queue.CompleteAsync(msg, stoppingToken);                 // 5
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                logger.LogError(ex, "Order {Id} failed", msg.OrderId);         // 6
                await queue.AbandonAsync(msg, stoppingToken);
            }
        }
    }
}
// Output (log):
// info: Saved order 1001
// info: Saved order 1002
// fail: Order 1003 failed  (the next message still gets a fresh DbContext)
```

Step by step:
3. A new scope is created **for each message**. `CreateAsyncScope` (.NET 6+) returns an `AsyncServiceScope` that supports `await using`, so services with async disposal (like `DbContext`) are disposed correctly.
4. `IOrderProcessor` and its `OrdersDbContext` are resolved **from the scope**, so they are new for this message.
5. The message is marked done only after a successful save.
6. On failure the message goes back to the queue, and the scope (with its broken `DbContext`) is disposed at the end of the `try` block.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `IServiceScopeFactory` | A singleton that can create new scopes. Safe to inject into a hosted service. |
| ⭐ `CreateAsyncScope()` | (.NET 6+) Creates a scope you can `await using`. Preferred in async code. |
| `CreateScope()` | Older sync version; returns `IServiceScope` for `using`. Fine if nothing needs async disposal. |
| `scope.ServiceProvider` | The provider for **this** scope. Scoped services resolved from it live until the scope is disposed. |
| `GetRequiredService<T>()` | Resolves `T`, throwing a clear error if it isn't registered. |
| `IServiceProvider.CreateAsyncScope()` | Extension method doing the same as the factory; works if you injected `IServiceProvider`. |

**State trace for one message:**

```text
msg 1001 arrives
  CreateAsyncScope()                -> scope A created
  resolve IOrderProcessor           -> OrderProcessor#A + OrdersDbContext#A created
  SaveChangesAsync                  -> 1 row inserted
  end of block (await using)        -> OrdersDbContext#A disposed, connection back to pool
msg 1002 arrives
  CreateAsyncScope()                -> scope B, brand-new OrdersDbContext#B (empty change tracker)
```

### 🏢 Where It's Used in Real Projects

**1. Sending a daily digest email with scoped services.**

```csharp
public class DigestService(IServiceScopeFactory scopes) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromDays(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            await using var scope = scopes.CreateAsyncScope();
            var users  = scope.ServiceProvider.GetRequiredService<IUserRepository>();
            var mailer = scope.ServiceProvider.GetRequiredService<IMailer>();
            foreach (var u in await users.GetSubscribersAsync(stoppingToken))
                await mailer.SendDigestAsync(u, stoppingToken);
        }
    }
}
```

**2. Processing messages in parallel, one scope per message.** `DbContext` is **not thread-safe**, so each parallel item needs its own scope.

```csharp
await Parallel.ForEachAsync(messages,
    new ParallelOptions { MaxDegreeOfParallelism = 4, CancellationToken = stoppingToken },
    async (msg, ct) =>
    {
        await using var scope = scopeFactory.CreateAsyncScope();     // one per parallel item
        var processor = scope.ServiceProvider.GetRequiredService<IOrderProcessor>();
        await processor.ProcessAsync(msg, ct);
    });
```

### 🤔 Which One Should I Use?

| What you need inside the background service | How to get it |
|---|---|
| Singleton (`ILogger<T>`, `IOptions<T>`, `HttpClient` factory, `Channel<T>`) | ✅ Constructor injection |
| ⭐ Scoped (`DbContext`, repositories, unit of work) | `IServiceScopeFactory` + one scope per unit of work |
| Transient that holds resources (disposable) | Resolve it from a scope too, so it gets disposed |
| Config that changes at runtime | `IOptionsMonitor<T>` (singleton-safe), see [Options Pattern](../02-ASP-NET-Core-Basics/04-Options-Pattern.md) |

### 🔑 Key Takeaway

Background services are singletons with no request scope. Inject `IServiceScopeFactory` and create **one scope per unit of work**; never inject a `DbContext` into the constructor.

**Memory hook:** "**One job, one scope, one DbContext.**"

---

## Common Mistakes and Gotchas

### IHostedService vs BackgroundService

- Long or blocking work in `StartAsync` (or before the first `await` in `ExecuteAsync`) delays app startup. Return quickly.
- Ignoring `stoppingToken`, so shutdown waits for the full timeout and then kills the work.
- No `try/catch` in the loop: since .NET 6, one unhandled exception **stops the entire host**.

```csharp
// ❌ One failed call ends ExecuteAsync and stops the whole app
while (!stoppingToken.IsCancellationRequested)
{
    await client.SyncAsync();               // throws -> host stops
    await Task.Delay(5000);                 // no token -> slow shutdown
}

// ✅ Catch per iteration, pass the token everywhere
while (!stoppingToken.IsCancellationRequested)
{
    try { await client.SyncAsync(stoppingToken); }
    catch (Exception ex) when (ex is not OperationCanceledException) { logger.LogError(ex, "Sync failed"); }
    await Task.Delay(5000, stoppingToken);
}
```

- Registering the service with `AddSingleton<MyService>()` instead of `AddHostedService<MyService>()`. It is created but **never started**.

### Worker Services

- Using `dotnet/aspnet` as the Docker base image for a worker. `dotnet/runtime` is enough and smaller.
- Running the same scheduled job in every instance of a scaled-out web API, so it runs N times. Run it in one worker or use a scheduler with distributed locking.
- Relative file paths in a Windows Service: the working directory is `C:\Windows\System32`. Use `AddWindowsService` (which sets the content root) and `IHostEnvironment.ContentRootPath`.
- `ShutdownTimeout` longer than the container's grace period: the pod is killed before your cleanup finishes.

### Using Scoped Services Inside Background Services

- Injecting `DbContext` (or any scoped service) into the hosted service constructor: the captive dependency bug.
- Creating **one** scope at the top of `ExecuteAsync` and reusing it forever. That is the same bug in disguise.

```csharp
// ❌ One scope for the whole lifetime: DbContext lives for days
await using var scope = scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>();
while (!stoppingToken.IsCancellationRequested) { /* use db forever */ }

// ✅ New scope per iteration
while (!stoppingToken.IsCancellationRequested)
{
    await using var scope = scopeFactory.CreateAsyncScope();
    var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>();
    /* one unit of work */
}
```

- Sharing one scope's `DbContext` across parallel tasks. `DbContext` is not thread-safe; give each task its own scope.
- Forgetting `using`/`await using` on the scope, so nothing in it is disposed.

---

## Try It Yourself

1. **(Easy)** Create a worker with `dotnet new worker`. Change `Worker` so it logs "Heartbeat" every 3 seconds using `PeriodicTimer`, and logs "Worker stopping" when shutdown starts. Press Ctrl+C and check the order of the log lines.
2. **(Easy)** Make `ExecuteAsync` throw an exception after 5 seconds. Run it and see the app stop. Then set `BackgroundServiceExceptionBehavior` to `Ignore` and run again. What changes?
3. **(Medium)** You have a scoped `ICounterService` that counts how many times `Increment()` was called on its instance. Write a `BackgroundService` that, every second, creates a scope, resolves `ICounterService` twice from the same scope, calls `Increment()` on each, and logs the count. What number is logged each time, and why?

### Answers

1.
```csharp
public class Worker(ILogger<Worker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        stoppingToken.Register(() => logger.LogInformation("Worker stopping"));
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(3));
        try
        {
            while (await timer.WaitForNextTickAsync(stoppingToken))
                logger.LogInformation("Heartbeat");
        }
        catch (OperationCanceledException) { /* normal at shutdown */ }
    }
}
// Output:
// info: Heartbeat
// info: Heartbeat
// info: Microsoft.Hosting.Lifetime[0] Application is shutting down...
// info: Worker stopping
```

2. With the default (`StopHost`) the host logs the exception ("BackgroundService failed") and the whole app stops. With `Ignore` the exception is logged, the app keeps running, but that background service is **dead** (it won't restart by itself).

```csharp
builder.Services.Configure<HostOptions>(o =>
    o.BackgroundServiceExceptionBehavior = BackgroundServiceExceptionBehavior.Ignore);
```

3.
```csharp
public interface ICounterService { int Increment(); }
public class CounterService : ICounterService { private int _n; public int Increment() => ++_n; }

builder.Services.AddScoped<ICounterService, CounterService>();

public class CounterWorker(IServiceScopeFactory scopes, ILogger<CounterWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            await using var scope = scopes.CreateAsyncScope();
            var a = scope.ServiceProvider.GetRequiredService<ICounterService>();
            var b = scope.ServiceProvider.GetRequiredService<ICounterService>();
            a.Increment();
            logger.LogInformation("Count: {Count}", b.Increment());
        }
    }
}
// Output: Count: 2   (every second)
```

It logs **2** every time. Inside one scope, `a` and `b` are the **same** instance, so it is incremented twice. Each tick creates a **new** scope, so the counter starts again from 0.

---

## Interview Questions

### Q1. What is a hosted service in .NET? ⭐

> **Answer:** A class implementing `IHostedService` that the **Generic Host** starts when the app starts (`StartAsync`) and stops on graceful shutdown (`StopAsync`). You register it with `AddHostedService<T>()`. It is used for background work that lives as long as the app: queue consumers, timers, cache warm-up.

---

### Q2. What is the difference between IHostedService and BackgroundService? ⭐

> **Answer:** `IHostedService` is the interface with `StartAsync` and `StopAsync`; you write both. `BackgroundService` is an abstract class that implements that interface for you: it runs your `ExecuteAsync` as a background task and gives it a `stoppingToken` that is cancelled at shutdown.

| | `IHostedService` | `BackgroundService` |
|---|---|---|
| Kind | Interface | Abstract base class |
| You write | `StartAsync`, `StopAsync` | `ExecuteAsync` |
| Best for | Short start/stop logic | Long-running loops |

---

### Q3. What happens if ExecuteAsync throws an unhandled exception? ⭐

> **Answer:** Since .NET 6, the host logs the error and **stops the whole application** (`BackgroundServiceExceptionBehavior.StopHost`, the default). Before .NET 6 the exception was silently swallowed and the service just died. You can switch to `Ignore`, but the better fix is a `try/catch` inside the loop so one failure doesn't end the service.

---

### Q4. How does graceful shutdown work for background services?

> **Answer:** On Ctrl+C, `SIGTERM` or `StopApplication()`, the host calls `StopAsync` on each hosted service (in reverse registration order). `BackgroundService.StopAsync` cancels the `stoppingToken` and waits for `ExecuteAsync` to finish, up to `HostOptions.ShutdownTimeout` (30 seconds by default). Your code must watch the token and pass it to async calls to stop quickly.

---

### Q5. Why can't you inject a DbContext directly into a BackgroundService? ⭐

> **Answer:** Hosted services are **singletons** and `DbContext` is **scoped**. Injecting it would capture one context for the whole app lifetime (captive dependency), causing memory growth, stale data and thread-safety bugs; in Development, scope validation throws at startup. Inject `IServiceScopeFactory` and create a scope per unit of work instead.

```csharp
await using var scope = scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

---

### Q6. What is a worker service and when would you use one? ⭐

> **Answer:** A .NET app created with `dotnet new worker` that runs only hosted services on the Generic Host, with no web server. It gets DI, configuration, logging and graceful shutdown. Use it for queue consumers, batch processing, or any background work you want to deploy and scale separately from the web API. It can run as a console app, Windows Service, systemd service or container.

---

### Q7. How do you run a worker service as a Windows Service or on Linux with systemd?

> **Answer:** Add `Microsoft.Extensions.Hosting.WindowsServices` and call `builder.Services.AddWindowsService()`, publish, and register the exe with `sc.exe create`. For Linux add `Microsoft.Extensions.Hosting.Systemd`, call `AddSystemd()`, and write a `.service` unit file with `Type=notify`. Both calls do nothing when the app runs as a normal console app, so you can keep both.

---

### Q8. Why use PeriodicTimer instead of Task.Delay or System.Threading.Timer?

> **Answer:** `PeriodicTimer` (.NET 6+) is designed for async loops: `await timer.WaitForNextTickAsync(token)` waits for the next tick, supports cancellation, and **never overlaps** ticks. `System.Threading.Timer` fires callbacks on the thread pool even if the previous one is still running, and its callbacks are not async-friendly. `Task.Delay` drifts because it waits *after* the work instead of keeping a fixed rhythm.

---

### Q9. Does a hosted service block application startup?

> **Answer:** Yes, partly. The host calls `StartAsync` on each hosted service one after another and the web server starts listening only after they have all returned. For `BackgroundService`, `StartAsync` returns when `ExecuteAsync` hits its first real `await` (in .NET 10 the whole `ExecuteAsync` runs on a background task). So keep `StartAsync` short and don't put blocking code at the top of `ExecuteAsync`. Since .NET 8 you can set `HostOptions.ServicesStartConcurrently = true`.

---

### Q10. What is IHostedLifecycleService?

> **Answer:** A .NET 8 interface that extends `IHostedService` with `StartingAsync`, `StartedAsync`, `StoppingAsync` and `StoppedAsync`. The host runs all services' `Starting` hooks before any `StartAsync`, and so on, so you can run code at an exact point, for example run database migrations before any other service starts.

---

### Q11. How would you queue background work from an API request?

> **Answer:** Register a `Channel<T>` (a thread-safe async queue) as a singleton. The endpoint writes an item and returns `202 Accepted`; a `BackgroundService` reads with `ReadAllAsync(stoppingToken)` and does the work, creating a scope per item if it needs scoped services. Use a bounded channel to apply back-pressure. If the work must survive a crash, use a message broker or Hangfire instead, because the channel lives in memory.

---

### Q12. Your background job runs three times every hour in production. Why?

> **Answer:** The web API is scaled to **three instances**, and each instance runs its own copy of the hosted service. Hosted services are per-process. Fixes: move the job to a single worker instance, use a distributed lock, or use a scheduler with a shared store (Hangfire, Quartz.NET clustering) that guarantees one run per schedule.

---

Next: [Scheduling with Hangfire and Quartz.NET](02-Scheduling-Hangfire-and-Quartz.md)

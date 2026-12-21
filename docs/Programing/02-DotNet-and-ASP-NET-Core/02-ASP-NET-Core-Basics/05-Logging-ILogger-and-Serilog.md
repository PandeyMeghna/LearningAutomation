# Logging: ILogger, Serilog and Log Levels

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. ILogger and Logging Providers](#1-ilogger-and-logging-providers)
- [2. Log Levels and Filtering](#2-log-levels-and-filtering)
- [3. Structured Logging, Scopes and High-Performance Logging](#3-structured-logging-scopes-and-high-performance-logging)
- [4. Serilog](#4-serilog)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

When something breaks in production, you can't attach a debugger to a server serving thousands of users. **Logs** are your record of what the app did: which requests came in, which order failed, which exception was thrown and with what data. Good logging is the difference between fixing a bug in ten minutes and guessing for a week. ASP.NET Core has a built-in logging **abstraction** (`ILogger`) that your code writes to, and pluggable **providers** that decide where logs go (console, files, Seq, Elasticsearch, Application Insights). **Serilog** is the most popular third-party library that plugs into it. Interviewers ask about log levels, structured logging, and "how do you set up logging in a real app?".

This note covers:
- **ILogger and providers**: how to write logs, what a category is, and where logs go.
- **Log levels and filtering**: Trace to Critical, and controlling noise per category from `appsettings.json`.
- **Structured logging, scopes, high-performance logging**: message templates, `BeginScope`, and the `[LoggerMessage]` source generator.
- **Serilog**: setup, sinks, enrichers, request logging and configuration.

**Summary to remember:** inject **`ILogger<T>`** and write with **message templates** (`"Order {OrderId} placed", id`), never string interpolation. Levels go **Trace < Debug < Information < Warning < Error < Critical**; set the minimum per category in the **`Logging:LogLevel`** config section. **Serilog** replaces the providers with **sinks** but your code still uses `ILogger<T>`.

**Before you read this:** [Program.cs and WebApplicationBuilder](01-Program-cs-and-WebApplicationBuilder.md) and [Configuration](03-launchSettings-Environments-and-Configuration.md). Centralized logging, tracing and dashboards are covered in [09-DevOps-and-Cloud/06-Observability](../../09-DevOps-and-Cloud/06-Observability/README.md).

---

## 1. ILogger and Logging Providers

### 🧭 In a Nutshell

The logging system (in `Microsoft.Extensions.Logging`) has three parts:

| Part | What it is |
|---|---|
| ⭐ **`ILogger<T>`** | What your code uses to write a log entry. `T` sets the **category** (the full class name, e.g. `Shop.Orders.OrderService`). |
| **`ILoggerFactory`** | Creates loggers; used when you want a custom category name. |
| ⭐ **Logging providers** | Decide **where** logs go: Console, Debug, EventSource, EventLog (Windows), Application Insights, Serilog... |

```mermaid
flowchart LR
    A["OrderService: _logger.LogInformation(...)"] --> B["ILogger&lt;OrderService&gt;"]
    B --> C["Filtering by level and category"]
    C --> D["Console provider"]
    C --> E["Debug provider"]
    C --> F["Application Insights / Serilog / ..."]
```

`WebApplication.CreateBuilder` registers Console, Debug and EventSource providers (plus EventLog on Windows) automatically.

### 🎯 Why Do We Need It?

It gives you **one logging API for every library and every destination**. Your code, ASP.NET Core itself, EF Core and third-party packages all write to `ILogger`, and you decide in **one place** where everything goes. Switching from console logs to Application Insights or Serilog doesn't change a single line in your services.

Without an abstraction, every library would bring its own logger, you'd configure five different systems, and changing destinations would mean editing code everywhere. `Console.WriteLine` has no levels, no categories, no filtering and no structure.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a building's mail room.** Every office (class) drops letters (log entries) into the same internal mailbox (`ILogger`), labelled with their office name (category). The mail room (providers) decides which letters go to the archive, which to the manager, and which to the shredder (filtering).

**Real project view:** a web API logs to the **console** in containers (the platform collects stdout), and to **Application Insights** or **Seq/Elasticsearch** for search and alerts. Developers see colourful console logs locally.

What goes wrong without proper logging:
- **Blind debugging:** an error in production with no logs means reproducing it locally by guesswork.
- **Console.WriteLine in production code:** no levels to turn down, no structure to search, and it's slow under load because console output is synchronized.

### 💻 Code Examples

**Simplest example: inject and log.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/hello/{name}", (string name, ILogger<Program> logger) =>
{
    logger.LogInformation("Saying hello to {Name}", name);
    return $"Hello {name}";
});
app.Run();
// Output (console):
// info: Program[0]
//       Saying hello to Asha
```

**Logging in a service, with exceptions**, step by step:

```csharp
public class OrderService(ILogger<OrderService> logger, IOrderRepository repo)   // 1
{
    public async Task<bool> PlaceAsync(Order order)
    {
        logger.LogInformation("Placing order {OrderId} for {CustomerId}", order.Id, order.CustomerId);  // 2
        try
        {
            await repo.SaveAsync(order);
            return true;
        }
        catch (DbUpdateException ex)
        {
            logger.LogError(ex, "Failed to save order {OrderId}", order.Id);                           // 3
            return false;
        }
    }
}
// Output (console):
// info: Shop.OrderService[0]
//       Placing order 1042 for C-77
// fail: Shop.OrderService[0]
//       Failed to save order 1042
//       Microsoft.EntityFrameworkCore.DbUpdateException: ...
```

1. DI gives you `ILogger<OrderService>`; the category becomes the full class name.
2. A **message template** with named placeholders; values are passed separately (section 3).
3. Pass the **exception object as the first argument**, so its type, message and stack trace are logged.

**Custom category and app-level logging:**

```csharp
public class ReportJob(ILoggerFactory factory)
{
    private readonly ILogger _logger = factory.CreateLogger("Jobs.Reports");   // custom category
}

var app = builder.Build();
app.Logger.LogInformation("Starting in {Env}", app.Environment.EnvironmentName);   // logger on WebApplication
```

**Choosing providers:**

```csharp
builder.Logging.ClearProviders();       // remove the defaults
builder.Logging.AddConsole();           // add back only what you want
builder.Logging.AddJsonConsole();       // or one JSON object per line, good for containers
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ILogger<T>` ⭐ | A logger whose category is `T`'s full name. Inject it. |
| `LogTrace / LogDebug / LogInformation / LogWarning / LogError / LogCritical` ⭐ | Write a log entry at that level. |
| `LogError(ex, "message {X}", x)` | Log with an exception attached. |
| `Log(LogLevel, EventId, ...)` | The general method the others call. |
| `IsEnabled(LogLevel)` | True if that level would actually be written (to skip expensive work). |
| `ILoggerFactory.CreateLogger("Name")` | Logger with a custom category. |
| `builder.Logging.ClearProviders()` | Removes all default providers. |
| `AddConsole()`, `AddDebug()`, `AddEventLog()`, `AddJsonConsole()` | Add a built-in provider. |

**Built-in providers:**

| Provider | Writes to |
|---|---|
| Console | Terminal / container stdout |
| Debug | Visual Studio output window (debugger attached) |
| EventSource | ETW / EventPipe, readable with `dotnet-trace` |
| EventLog | Windows Event Log (Windows only) |

### 🏢 Where It's Used in Real Projects

**1. Logging business events with IDs** so support can search them:

```csharp
logger.LogInformation("Payment {PaymentId} captured for order {OrderId}: {Amount} {Currency}",
    payment.Id, order.Id, payment.Amount, payment.Currency);
```

**2. JSON console logs in Kubernetes**, collected by the cluster's log agent and shipped to a central store:

```csharp
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o => o.IncludeScopes = true);
// Output: {"Timestamp":"...","EventId":0,"LogLevel":"Information","Category":"Shop.OrderService","Message":"Placing order 1042 for C-77", "State":{"OrderId":1042,"CustomerId":"C-77",...}}
```

### 🔑 Key Takeaway

Code writes to **`ILogger<T>`**; **providers** decide where logs go. Log exceptions by passing the exception first.

**Memory hook:** "Write to the **mailbox** (`ILogger`), let the **mail room** (providers) deliver."

---

## 2. Log Levels and Filtering

### 🧭 In a Nutshell

Every log entry has a **level** that says how important it is:

| Level | Value | Use it for | Example |
|---|---|---|---|
| `Trace` | 0 | Very detailed, step-by-step internals; may contain sensitive data | "Entering CalculateTax with ..." |
| `Debug` | 1 | Developer diagnostics | "Cache miss for key products:42" |
| ⭐ `Information` | 2 | Normal app flow, business events | "Order 1042 placed" |
| ⭐ `Warning` | 3 | Unexpected but handled; might need attention | "Retrying payment call (attempt 2)" |
| ⭐ `Error` | 4 | A failure in the current operation | "Failed to save order 1042" |
| `Critical` | 5 | The whole app or a key part is failing | "Database unreachable, shutting down" |
| `None` | 6 | Used only in filters: log nothing | |

A **filter** sets the **minimum level** per **category**: entries below the minimum are dropped. The most specific category prefix wins.

### 🎯 Why Do We Need It?

Levels give you **control over noise and cost**: lots of detail when debugging, only what matters in production. You can turn up one noisy area (`Microsoft.EntityFrameworkCore.Database.Command` to see SQL) without flooding everything else, and change it **without redeploying code** through configuration.

Without levels you'd either log too little (blind in production) or too much (huge bills for log storage, slower app, important errors lost in the noise).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hospital alert system.** Routine notes (Information) go in the chart, a fever (Warning) gets a nurse's attention, a failed procedure (Error) pages the doctor, a power failure (Critical) wakes up everyone. Each ward (category) can choose how much detail it records.

**Real project view:** production runs at `Information` for app code and `Warning` for `Microsoft.AspNetCore` (to skip per-request framework chatter). During an incident, ops set `Logging__LogLevel__Shop.Payments=Debug` for that one service, then revert.

What goes wrong:
- **Cost and speed:** `Debug` or `Trace` in production can produce gigabytes per hour; storage costs explode and I/O slows the app.
- **Wrong level choice:** logging handled validation failures as `Error` triggers false alerts; logging real failures as `Information` hides them.

### 💻 Code Examples

**Simplest example: filters in appsettings.json.**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information",
      "Shop.Payments": "Debug"
    }
  }
}
```

How the filter is chosen for an entry from category `Shop.Payments.StripeClient`:
1. Find the **longest matching prefix**: `Shop.Payments` matches.
2. Its minimum is `Debug`, so `Debug` and above are written; `Trace` is dropped.
3. A category like `Shop.Orders.OrderService` matches no specific rule, so `Default` (`Information`) applies.

**Per-provider levels:**

```json
{
  "Logging": {
    "LogLevel": { "Default": "Information" },
    "Console":  { "LogLevel": { "Default": "Warning" } },
    "Debug":    { "LogLevel": { "Default": "Trace" } }
  }
}
```

Console shows only warnings and above; the debug window shows everything.

**Filters in code:**

```csharp
builder.Logging.SetMinimumLevel(LogLevel.Warning);                        // global minimum
builder.Logging.AddFilter("Microsoft", LogLevel.Warning);                 // by category prefix
builder.Logging.AddFilter<ConsoleLoggerProvider>("Shop", LogLevel.Debug); // by provider + category
```

**Seeing what happens with each level:**

```csharp
// Config: "Default": "Information"
logger.LogDebug("Debug message");           // dropped
logger.LogInformation("Info message");      // written
logger.LogWarning("Warning message");       // written
// Output:
// info: Program[0] Info message
// warn: Program[0] Warning message
```

### 📋 Methods Explained

| Method / Setting | What it does (plain words) |
|---|---|
| `Logging:LogLevel:Default` ⭐ | Minimum level for categories without their own rule. |
| `Logging:LogLevel:{Category}` ⭐ | Minimum level for categories starting with that prefix. |
| `Logging:{Provider}:LogLevel` | Rules for one provider only (`Console`, `Debug`, `EventLog`...). |
| `SetMinimumLevel(level)` | Global minimum in code. |
| `AddFilter(category, level)` | Category rule in code. |
| `logger.IsEnabled(level)` | Ask whether a level would be written. |

### 🏢 Where It's Used in Real Projects

**1. Seeing EF Core's SQL during development** only:

```json
// appsettings.Development.json
{ "Logging": { "LogLevel": { "Microsoft.EntityFrameworkCore.Database.Command": "Information" } } }
// Output: info: Microsoft.EntityFrameworkCore.Database.Command[20101]
//         Executed DbCommand (3ms) SELECT [o].[Id], ... FROM [Orders] AS [o]
```

**2. Turning up one area in production** without a code change (environment variable on the container):

```powershell
Logging__LogLevel__Shop.Payments=Debug
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Something to log"] --> B{"Did the operation fail?"}
    B -->|"Yes, the whole app or a key dependency"| C["Critical"]
    B -->|"Yes, this request or job"| D["Error"]
    B -->|"No"| E{"Unexpected but handled?"}
    E -->|"Yes"| F["Warning"]
    E -->|"No"| G{"Useful for support or business tracking?"}
    G -->|"Yes"| H["Information"]
    G -->|"No, developer detail"| I["Debug (or Trace for very fine detail)"]
```

### 🔑 Key Takeaway

Six levels, Trace (0) to Critical (5). Set minimums per category prefix in `Logging:LogLevel`; most specific prefix wins.

**Memory hook:** "**T**he **D**og **I**s **W**alking **E**very **C**orner" → Trace, Debug, Information, Warning, Error, Critical.

---

## 3. Structured Logging, Scopes and High-Performance Logging

### 🧭 In a Nutshell

- **Structured logging** ⭐: you write a **message template** with named placeholders, `"Order {OrderId} placed"`, and pass the values as arguments. The logger keeps **both** the readable message and the values as **named properties** (`OrderId = 1042`). Log stores can then search and filter by `OrderId`, not just by text.
- **Scopes**: `logger.BeginScope(...)` attaches properties (like `OrderId` or a correlation ID) to **every log entry written inside a block**, without repeating them.
- **High-performance logging** with **`[LoggerMessage]`** (source generator): you declare a logging method once; the compiler writes fast code that avoids boxing and parsing the template on every call.

### 🎯 Why Do We Need It?

Structured logs give you **queries instead of text searches**: "all errors where `OrderId = 1042`", "average `ElapsedMs` by `Endpoint`", "count of `PaymentFailed` by `Country`". Dashboards and alerts are built on those properties.

Scopes give you **context for free**: every entry during a request or a job carries the same IDs, so you can follow one operation across many classes.

`[LoggerMessage]` gives you **near-zero overhead** on hot paths: no allocations when the level is disabled, no template parsing at runtime.

Without these: string interpolation produces unique strings that can't be grouped, you repeat IDs in every message (and forget some), and logging in tight loops allocates a lot of garbage.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** a plain-text log is a **handwritten diary**; a structured log is a **spreadsheet** with columns. Both say "order 1042 failed", but only the spreadsheet lets you filter the "OrderId" column. A scope is like **stamping the job number** on every page you write while working on that job.

**Real project view:** in Seq, Kibana or Application Insights, a support engineer searches `OrderId = 1042` and sees every entry from the API, the payment worker and the email service in order, because all used the same property name.

What goes wrong with string interpolation:
- `$"Order {id} placed"` creates a **different message each time**, so the log store can't group "the same event", and there is no `OrderId` property to filter.
- The string is built **even when the level is disabled**, wasting CPU and memory.

### 💻 Code Examples

**Simplest example: template vs interpolation.**

```csharp
int orderId = 1042;

logger.LogInformation($"Order {orderId} placed");          // ❌ just text, always allocates
logger.LogInformation("Order {OrderId} placed", orderId);  // ✅ text + property OrderId=1042
// Output (both, console): info: Program[0] Order 1042 placed
// But in a structured store only the second has: { "OrderId": 1042, "MessageTemplate": "Order {OrderId} placed" }
```

Placeholders are matched **by position**, not by name: the first argument fills the first placeholder. The names become the property names, so use clear PascalCase names and keep them consistent across the app.

**Scopes**, step by step:

```csharp
builder.Logging.AddSimpleConsole(o => o.IncludeScopes = true);    // 1. show scopes in console output

public class ShipmentService(ILogger<ShipmentService> logger)
{
    public void Ship(int orderId, string warehouse)
    {
        using (logger.BeginScope("Order {OrderId} from {Warehouse}", orderId, warehouse))   // 2
        {
            logger.LogInformation("Packing started");                                       // 3
            logger.LogInformation("Label printed");
        }                                                                                   // 4
        logger.LogInformation("Done");
    }
}
// Output:
// info: ShipmentService[0]
//       => Order 1042 from Pune
//       Packing started
// info: ShipmentService[0]
//       => Order 1042 from Pune
//       Label printed
// info: ShipmentService[0]
//       Done
```

1. Scopes are only shown by providers that support them, when enabled.
2. `BeginScope` adds `OrderId` and `Warehouse` to every entry inside the `using`.
3. These entries carry the scope properties without repeating them.
4. Disposing the scope removes them. ASP.NET Core already adds a request scope with `RequestId`, `RequestPath` and the trace ID.

**Scope with a dictionary** (clean properties, no message):

```csharp
using var _ = logger.BeginScope(new Dictionary<string, object> { ["TenantId"] = "acme", ["UserId"] = 7 });
```

**High-performance logging with `[LoggerMessage]`:**

```csharp
public static partial class Log
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information, Message = "Order {OrderId} placed in {ElapsedMs} ms")]
    public static partial void OrderPlaced(ILogger logger, int orderId, long elapsedMs);

    [LoggerMessage(EventId = 1002, Level = LogLevel.Error, Message = "Order {OrderId} failed")]
    public static partial void OrderFailed(ILogger logger, Exception ex, int orderId);
}

Log.OrderPlaced(logger, 1042, 35);
// Output: info: Shop.OrderService[1001] Order 1042 placed in 35 ms
```

The source generator writes the method body: it checks `IsEnabled` first, and stores values without boxing. It also gives each event a stable **EventId** you can alert on.

### 📋 Methods Explained

| Method / Concept | What it does (plain words) |
|---|---|
| Message template ⭐ | A message with `{Name}` placeholders; values become named properties. |
| `{@Order}` (Serilog) | Log the object's properties (destructure) instead of `ToString()`. |
| `logger.BeginScope(template, args)` ⭐ | Adds properties to all entries inside a `using` block. |
| `IncludeScopes = true` | Makes the console provider print scope data. |
| `EventId` | A number (and optional name) identifying the kind of event. |
| `[LoggerMessage(...)]` ⭐ | Source generator for fast, strongly typed log methods (.NET 6+). |
| `LoggerMessage.Define<T1,...>()` | The older, manual way to make cached, fast log delegates. |

### 🏢 Where It's Used in Real Projects

**1. Correlation across services:** a middleware puts the incoming `X-Correlation-Id` in a scope, so every log of that request carries it.

```csharp
app.Use(async (ctx, next) =>
{
    var id = ctx.Request.Headers["X-Correlation-Id"].FirstOrDefault() ?? ctx.TraceIdentifier;
    var logger = ctx.RequestServices.GetRequiredService<ILogger<Program>>();
    using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        await next(ctx);
});
```

(Distributed tracing with OpenTelemetry does this more completely; see [Observability](../../09-DevOps-and-Cloud/06-Observability/README.md).)

**2. Hot path logging in a message consumer** handling thousands of messages per second uses `[LoggerMessage]` methods to keep allocations near zero.

### 🔑 Key Takeaway

Use **templates, not interpolation**: the values become searchable properties. Use **scopes** for shared context, and **`[LoggerMessage]`** on hot paths.

**Rule of thumb:** "If you see a `$` in a log call, it's a bug."

---

## 4. Serilog

### 🧭 In a Nutshell

**Serilog** ⭐ is a popular open-source structured logging library for .NET. In ASP.NET Core it **plugs in behind `ILogger`**: your code keeps using `ILogger<T>`, and Serilog takes over the job of formatting and sending logs.

Serilog words:

| Term | Meaning |
|---|---|
| **Sink** | A destination: Console, File, Seq, Elasticsearch, Application Insights, SQL Server... |
| **Enricher** | Adds properties to every event: machine name, thread ID, environment, `LogContext` values. |
| **Minimum level + overrides** | Like `Logging:LogLevel`, configured in the `Serilog` section. |
| **Destructuring** | `{@Order}` logs an object's properties as structured data. |

Serilog levels: `Verbose`, `Debug`, `Information`, `Warning`, `Error`, `Fatal` (`Verbose` = Trace, `Fatal` = Critical).

### 🎯 Why Do We Need It?

It gives you **production-grade features the built-in providers don't have**: writing to rolling files, dozens of sinks (Seq, Elasticsearch, Splunk, Datadog), rich enrichers, object destructuring, per-sink levels, and a single readable config section. It also logs **startup failures** (with a bootstrap logger), which the built-in system can miss when the host fails to build.

Without it you'd write your own file provider (there isn't a built-in file logger), or use separate libraries per destination.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the built-in providers are a **basic post office counter**. Serilog is a **courier company** with more destinations (sinks), tracking labels (enrichers), and packaging options (formatters), but you still drop letters in the same mailbox (`ILogger`).

**Real project view:** a typical service uses Serilog with Console (JSON for containers), a rolling File sink as a fallback, and Seq or Elasticsearch for search. `UseSerilogRequestLogging()` replaces ASP.NET Core's several noisy per-request entries with **one** clean summary line per request.

What goes wrong:
- **Lost logs on shutdown:** the File or Seq sink buffers in memory. If you don't call `Log.CloseAndFlush()`, the last entries (often the crash reason) are lost.
- **Double configuration:** setting levels in both `Logging` and `Serilog` sections and wondering which applies. With Serilog, the **`Serilog` section** controls levels; the `Logging` section is ignored by Serilog.

### 💻 Code Examples

**Simplest example** (package `Serilog.AspNetCore`, which includes Console and File sinks):

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSerilog(cfg => cfg.WriteTo.Console());   // Serilog replaces the default providers

var app = builder.Build();
app.MapGet("/", (ILogger<Program> logger) =>
{
    logger.LogInformation("Home page hit at {Time}", DateTime.UtcNow);
    return "Hi";
});
app.Run();
// Output: [10:15:02 INF] Home page hit at 12/21/2026 10:15:02
```

**Production-style setup with two-stage initialization**, step by step:

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()                    // 1. bootstrap logger for startup errors
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Services.AddSerilog((services, cfg) => cfg    // 2. the real logger
        .ReadFrom.Configuration(builder.Configuration)    //    levels and sinks from appsettings.json
        .ReadFrom.Services(services)                      //    lets sinks/enrichers use DI
        .Enrich.FromLogContext()
        .Enrich.WithProperty("Application", "Shop.Api"));

    var app = builder.Build();
    app.UseSerilogRequestLogging();                       // 3. one summary line per request
    app.MapGet("/orders/{id:int}", (int id, ILogger<Program> log) =>
    {
        log.LogInformation("Fetching order {OrderId}", id);
        return Results.Ok(new { id });
    });
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly"); // 4. logs crashes during startup
}
finally
{
    Log.CloseAndFlush();                                  // 5. flush buffered sinks
}
// Output:
// [10:20:11 INF] Fetching order 7
// [10:20:11 INF] HTTP GET /orders/7 responded 200 in 4.2311 ms
```

1. A simple logger exists **before** the host is built, so config or DI errors are still logged.
2. `AddSerilog` builds the final logger once services and configuration are ready.
3. Request logging writes method, path, status code and elapsed time in one structured event.
4. Anything that kills startup ends up in the logs.
5. Without flushing, buffered entries may be lost.

> Older code uses `builder.Host.UseSerilog((ctx, services, cfg) => ...)`. It does the same thing.

**Configuration in appsettings.json:**

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": { "Microsoft.AspNetCore": "Warning", "System": "Warning" }
    },
    "WriteTo": [
      { "Name": "Console" },
      { "Name": "File", "Args": { "path": "logs/shop-.log", "rollingInterval": "Day", "retainedFileCountLimit": 14 } },
      { "Name": "Seq",  "Args": { "serverUrl": "http://seq:5341" } }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName" ]
  }
}
```

(`WithMachineName` needs `Serilog.Enrichers.Environment`; `Seq` needs `Serilog.Sinks.Seq`.)

**Destructuring and LogContext:**

```csharp
var order = new { Id = 1042, Total = 99.50m, Items = 3 };
logger.LogInformation("Order created {@Order}", order);
// Output (JSON sink): "Order": { "Id": 1042, "Total": 99.50, "Items": 3 }

using (Serilog.Context.LogContext.PushProperty("TenantId", "acme"))   // like BeginScope, Serilog style
{
    logger.LogInformation("Inside tenant work");                       // carries TenantId=acme
}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `builder.Services.AddSerilog(...)` ⭐ | Plugs Serilog in as the logging provider (Serilog.AspNetCore 8+). |
| `builder.Host.UseSerilog(...)` | Older way to do the same. |
| `CreateBootstrapLogger()` | A temporary logger for startup that the real one replaces. |
| `ReadFrom.Configuration(config)` ⭐ | Reads levels, sinks, enrichers from the `Serilog` section. |
| `WriteTo.Console()` / `WriteTo.File(path, rollingInterval: ...)` | Adds sinks in code. |
| `Enrich.FromLogContext()` ⭐ | Includes properties pushed with `LogContext.PushProperty` and `BeginScope`. |
| `app.UseSerilogRequestLogging()` ⭐ | One summary log event per HTTP request. |
| `Log.CloseAndFlush()` ⭐ | Flushes and closes sinks on shutdown. |
| `{@Obj}` / `{$Obj}` | Destructure an object / force `ToString()`. |

### 🏢 Where It's Used in Real Projects

**1. Adding user and tenant info to the request summary line:**

```csharp
app.UseSerilogRequestLogging(o =>
{
    o.EnrichDiagnosticContext = (diag, http) =>
    {
        diag.Set("UserId", http.User.FindFirst("sub")?.Value ?? "anonymous");
        diag.Set("ClientIp", http.Connection.RemoteIpAddress?.ToString());
    };
});
// Output: HTTP GET /orders/7 responded 200 in 4.2 ms   { UserId: "u-77", ClientIp: "203.0.113.7" }
```

**2. Centralized logs:** all services send to Seq or Elasticsearch with the same `Application` and `Environment` enrichers, so one search covers the whole system. The platform side (ELK, Grafana Loki, Application Insights, OpenTelemetry) is covered in [Observability](../../09-DevOps-and-Cloud/06-Observability/README.md).

### 🤔 Which One Should I Use?

| Option | Strengths | Use it when |
|---|---|---|
| Built-in providers (Console, JSON console) | Zero dependencies, fast, AOT-friendly | Containers that ship stdout to a platform collector; small services |
| ⭐ **Serilog** | Rich sinks, enrichers, files, destructuring, great config | Most business apps needing file/Seq/Elasticsearch output |
| **NLog** | Mature, very configurable, XML/JSON config | Teams already using NLog |
| **OpenTelemetry logging** | Vendor-neutral, correlates logs with traces and metrics | Distributed systems with an OTel backend |

Your application code stays on `ILogger<T>` in every case, so you can switch later.

### 🔑 Key Takeaway

Serilog plugs in behind `ILogger`: configure it with `AddSerilog` + `ReadFrom.Configuration`, add `UseSerilogRequestLogging`, use a bootstrap logger, and always `Log.CloseAndFlush()`.

**Memory hook:** "Serilog = **S**inks, **E**nrichers, **R**equest logging. Code still talks to `ILogger`."

---

## Common Mistakes and Gotchas

### ILogger and Logging Providers

- Using `Console.WriteLine` instead of `ILogger`: no levels, no structure, slow.
- Logging an exception as text instead of passing it:

```csharp
// ❌ Loses the stack trace and exception type
logger.LogError("Error: " + ex.Message);
// ✅ Exception first, then template
logger.LogError(ex, "Failed to process order {OrderId}", orderId);
```

- Logging sensitive data (passwords, tokens, full card numbers, personal data). Mask or omit it.

### Log Levels and Filtering

- Running `Debug`/`Trace` in production for everything; cost and speed suffer.
- Logging expected situations (validation failures, 404s) as `Error`; this causes alert fatigue.
- Forgetting that `Microsoft.AspNetCore` at `Information` is very chatty; set it to `Warning`.

### Structured Logging, Scopes and High-Performance Logging

- String interpolation or concatenation in log calls.

```csharp
// ❌ No properties, always allocates
logger.LogInformation($"User {userId} logged in");
// ✅ Structured
logger.LogInformation("User {UserId} logged in", userId);
```

- Mismatched placeholder count and arguments (analyzer CA2017 warns about this).
- Different property names for the same thing (`OrderId`, `orderID`, `Order_Id`); queries miss entries.
- Expensive work in arguments without checking `IsEnabled` (or use `[LoggerMessage]`).

### Serilog

- Forgetting `Log.CloseAndFlush()`; the last logs before a crash are lost.
- Configuring levels in `Logging:LogLevel` and expecting Serilog to honour them; use `Serilog:MinimumLevel`.
- Forgetting to install the sink package named in config (`Serilog.Sinks.Seq`); Serilog silently skips it. Turn on `Serilog.Debugging.SelfLog.Enable(Console.Error)` to see why.

---

## Try It Yourself

1. **(Easy)** Write an endpoint `/divide/{a}/{b}` that logs the inputs at `Information` and, if `b` is 0, logs an `Error` with the exception and returns 400.
2. **(Easy)** Configure `appsettings.json` so that your app's own classes log at `Debug`, but `Microsoft.AspNetCore` logs only `Warning` and above.
3. **(Medium)** Add Serilog with Console and a daily rolling File sink, configured from `appsettings.json`, plus request logging.

### Answers

1.
```csharp
app.MapGet("/divide/{a:int}/{b:int}", (int a, int b, ILogger<Program> logger) =>
{
    logger.LogInformation("Dividing {A} by {B}", a, b);
    try
    {
        return Results.Ok(a / b);
    }
    catch (DivideByZeroException ex)
    {
        logger.LogError(ex, "Division failed for {A}/{B}", a, b);
        return Results.BadRequest("b must not be 0");
    }
});
// Output (GET /divide/10/0):
// info: Program[0] Dividing 10 by 0
// fail: Program[0] Division failed for 10/0
//       System.DivideByZeroException: Attempted to divide by zero.
```

2.
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Warning",
      "Microsoft.AspNetCore": "Warning",
      "System": "Warning"
    }
  }
}
```

3.
```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSerilog((sp, cfg) => cfg.ReadFrom.Configuration(builder.Configuration));
var app = builder.Build();
app.UseSerilogRequestLogging();
app.MapGet("/", () => "ok");
app.Run();
```
```json
{
  "Serilog": {
    "MinimumLevel": { "Default": "Information", "Override": { "Microsoft.AspNetCore": "Warning" } },
    "WriteTo": [
      { "Name": "Console" },
      { "Name": "File", "Args": { "path": "logs/app-.log", "rollingInterval": "Day" } }
    ]
  }
}
```
```text
Output: logs/app-20261221.log contains
2026-12-21 10:30:00.123 +00:00 [INF] HTTP GET / responded 200 in 1.8 ms
```

---

## Interview Questions

### Q1. How does logging work in ASP.NET Core? ⭐

> **Answer:** Code writes to the `ILogger<T>` abstraction (from `Microsoft.Extensions.Logging`), injected by DI. Each logger has a **category** (usually the class name). The logging system filters entries by level and category, then passes them to one or more **providers** (Console, Debug, EventSource, EventLog, Application Insights, Serilog) that write them to their destination.

---

### Q2. What are the log levels, in order? ⭐

> **Answer:**

| Level | Value | Typical use |
|---|---|---|
| Trace | 0 | Very detailed internals |
| Debug | 1 | Developer diagnostics |
| Information | 2 | Normal flow, business events |
| Warning | 3 | Unexpected but handled |
| Error | 4 | Current operation failed |
| Critical | 5 | App-wide failure |
| None | 6 | Disable logging (filters only) |

---

### Q3. What is structured logging and why is it better than string interpolation? ⭐

> **Answer:** Structured logging uses a **message template** with named placeholders, and stores the values as **named properties** next to the message. Log stores can filter, group and aggregate by those properties (`OrderId = 1042`). With interpolation, the values are baked into a unique string: no properties, no grouping by template, and the string is built even when the level is disabled.

---

### Q4. How do you configure log levels per category? ⭐

> **Answer:** In the `Logging:LogLevel` section of `appsettings.json`: `"Default"` plus category prefixes such as `"Microsoft.AspNetCore": "Warning"`. The **longest matching prefix** wins. You can also set per-provider rules (`Logging:Console:LogLevel`) or use `builder.Logging.AddFilter(...)` in code. Environment variables like `Logging__LogLevel__Default=Debug` override them per deployment.

---

### Q5. What is a log scope?

> **Answer:** A set of properties attached to every log entry written inside a `using (logger.BeginScope(...))` block, for example an order ID or correlation ID. Providers that support scopes (console with `IncludeScopes`, Serilog with `Enrich.FromLogContext`, Application Insights) include them automatically.

---

### Q6. What is Serilog and how does it integrate with ASP.NET Core? ⭐

> **Answer:** Serilog is a structured logging library with many **sinks** (destinations) and **enrichers**. With `Serilog.AspNetCore`, you call `builder.Services.AddSerilog(...)` (or `builder.Host.UseSerilog(...)`), and Serilog becomes the provider behind `ILogger<T>`. Application code doesn't change. Common extras are `ReadFrom.Configuration`, `UseSerilogRequestLogging()` and a bootstrap logger.

---

### Q7. What is UseSerilogRequestLogging?

> **Answer:** A middleware that writes **one** structured event per HTTP request (method, path, status code, elapsed time), replacing several noisy framework entries. You can enrich it with extra properties (user ID, client IP) via `EnrichDiagnosticContext`.

---

### Q8. Why call Log.CloseAndFlush()?

> **Answer:** Many sinks (File, Seq, Elasticsearch) buffer events and write them in batches. `CloseAndFlush` writes everything still in memory and closes the sinks. Without it, the last entries, often the ones explaining a crash, can be lost. Put it in a `finally` block in `Program.cs`.

---

### Q9. What is the [LoggerMessage] attribute?

> **Answer:** A source generator (since .NET 6) that creates strongly typed, high-performance logging methods from a declaration. The generated code checks `IsEnabled` first, avoids boxing and template parsing at runtime, and assigns a fixed `EventId`. Use it on hot paths.

```csharp
[LoggerMessage(EventId = 1, Level = LogLevel.Warning, Message = "Cache miss for {Key}")]
static partial void CacheMiss(ILogger logger, string key);
```

---

### Q10. What is a log category?

> **Answer:** A name attached to each logger, normally the full type name from `ILogger<T>` (e.g. `Shop.Orders.OrderService`). Filters use it to set levels per area (`Shop.Orders` at Debug), and log stores use it to find which component wrote an entry.

---

### Q11. What should you never log?

> **Answer:** Passwords, access tokens, API keys, connection strings, full card numbers, and personal data beyond what's needed (GDPR and similar rules). Mask or omit them; be careful with destructuring whole objects (`{@User}`) that may contain such fields.

---

### Q12. Is there a built-in file logger in ASP.NET Core?

> **Answer:** **No.** Built-in providers are Console, Debug, EventSource and EventLog. For files, use a library such as Serilog (`Serilog.Sinks.File`) or NLog. In containers, the usual practice is to log to stdout (console) and let the platform collect the logs.

---

Prev: [The Options Pattern: IOptions, IOptionsSnapshot, IOptionsMonitor](04-Options-Pattern.md) · Next: [Static Files](06-Static-Files.md)

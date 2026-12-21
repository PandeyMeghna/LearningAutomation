# The Options Pattern: IOptions, IOptionsSnapshot, IOptionsMonitor

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Options Pattern and IOptions](#1-the-options-pattern-and-ioptions)
- [2. IOptionsSnapshot](#2-ioptionssnapshot)
- [3. IOptionsMonitor](#3-ioptionsmonitor)
- [4. Named Options](#4-named-options)
- [5. Validating Options](#5-validating-options)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Your services need settings: an email service needs the SMTP host and port, a payment client needs a base URL and timeout. You could inject `IConfiguration` and read `config["Smtp:Host"]` everywhere, but then every class depends on string keys, typos fail silently, and unit tests need a full configuration. The **Options pattern** fixes this: you describe a group of settings as a small **C# class**, bind it once to a config section, and inject a **typed** object into any class. ASP.NET Core gives you three interfaces for this, which differ in **when they read the values** and **whether they see changes while the app runs**. "IOptions vs IOptionsSnapshot vs IOptionsMonitor" is one of the most common ASP.NET Core interview questions.

This note covers:
- **IOptions&lt;T&gt;**: the basic pattern, values read once.
- **IOptionsSnapshot&lt;T&gt;**: fresh values per request (scoped).
- **IOptionsMonitor&lt;T&gt;**: live values and change notifications (singleton).
- **Named options**: several configurations of the same class.
- **Validation**: catch bad settings at startup instead of at 3 a.m.

**Summary to remember:** **IOptions** = singleton, read once, never changes. **IOptionsSnapshot** = scoped, re-read **per request**, can't be injected into singletons. **IOptionsMonitor** = singleton, always the **current** value via `CurrentValue`, plus `OnChange` events. Add `ValidateDataAnnotations()` + `ValidateOnStart()` so bad config stops the app at startup.

**Before you read this:** [launchSettings.json, Environments and Configuration](03-launchSettings-Environments-and-Configuration.md) and service lifetimes in [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).

---

## 1. The Options Pattern and IOptions

### 🧭 In a Nutshell

The **Options pattern** ⭐ has three steps:

1. **Define** a plain class whose properties match a config section (an "options class").
2. **Register** it: `builder.Services.Configure<SmtpOptions>(builder.Configuration.GetSection("Smtp"))`.
3. **Inject** `IOptions<SmtpOptions>` and read `.Value`.

```mermaid
flowchart LR
    A["appsettings.json: Smtp section"] -->|"Configure&lt;SmtpOptions&gt;"| B["Options system (DI)"]
    B -->|"inject IOptions&lt;SmtpOptions&gt;"| C["EmailService reads .Value.Host"]
```

`IOptions<T>` is registered as a **singleton**: the object is built **once**, the first time someone reads `.Value`, and stays the same for the life of the app.

### 🎯 Why Do We Need It?

It gives you **typed, grouped, testable settings**:
- **Typed:** `int Port` is an `int`; no parsing, IntelliSense works, renames are safe.
- **Grouped:** each class holds only the settings one feature needs (the **Interface Segregation** idea applied to config).
- **Testable:** in a unit test, `Options.Create(new SmtpOptions { Host = "test" })` is all you need.
- **Decoupled:** classes don't know whether values came from JSON, environment variables or Key Vault.

It removes the pain of `IConfiguration` everywhere: magic strings, silent `null`s from typos, and every class depending on the whole app's configuration.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** instead of giving every employee the **entire company handbook** (`IConfiguration`) and saying "find your bit", you give each one a **small printed card** with only their instructions (`IOptions<SmtpOptions>`). `IOptions` prints the card **once** on the first day.

**Real project view:** each feature folder has its options class (`SmtpOptions`, `StorageOptions`, `JwtOptions`) with a `SectionName` constant. Program.cs binds them all; services inject only what they need.

What goes wrong without it:
- **Maintainability:** renaming a config key means searching for strings across the codebase.
- **Late failures:** a missing value becomes `null`, and the app crashes on the first email sent, not at startup.

### 💻 Code Examples

**Simplest example:**

```json
// appsettings.json
{ "Smtp": { "Host": "smtp.example.com", "Port": 587, "From": "noreply@example.com" } }
```

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<SmtpOptions>(builder.Configuration.GetSection("Smtp"));
var app = builder.Build();

app.MapGet("/smtp", (IOptions<SmtpOptions> opts) => $"{opts.Value.Host}:{opts.Value.Port}");
app.Run();
// Output (GET /smtp): smtp.example.com:587

public class SmtpOptions
{
    public string Host { get; set; } = "";
    public int Port { get; set; } = 25;
    public string From { get; set; } = "";
}
```

**A fuller, production-style version, step by step:**

```csharp
// 1. Options class with its section name
public sealed class SmtpOptions
{
    public const string SectionName = "Smtp";
    public string Host { get; set; } = "";
    public int Port { get; set; } = 25;
    public string From { get; set; } = "";
}

// 2. Registration (Program.cs) using the OptionsBuilder API
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration(SmtpOptions.SectionName);          // same as .Bind(config.GetSection("Smtp"))

builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();

// 3. Consumer
public sealed class SmtpEmailSender(IOptions<SmtpOptions> options) : IEmailSender
{
    private readonly SmtpOptions _smtp = options.Value;    // read once; IOptions never changes

    public Task SendAsync(string to, string subject)
    {
        Console.WriteLine($"Sending '{subject}' to {to} via {_smtp.Host}:{_smtp.Port}");
        return Task.CompletedTask;
    }
}
// Output: Sending 'Welcome' to asha@example.com via smtp.example.com:587
```

1. A `SectionName` constant avoids repeating the string.
2. `AddOptions<T>()` returns an **OptionsBuilder**, which lets you chain binding and validation (section 5).
3. The consumer depends only on `SmtpOptions`, not on `IConfiguration`.

**Setting values in code (with or without config):**

```csharp
builder.Services.Configure<SmtpOptions>(o => o.Port = 2525);           // runs after binding, overrides Port
builder.Services.PostConfigure<SmtpOptions>(o => o.Host = o.Host.Trim()); // runs after all Configure calls
```

**Unit test without any configuration:**

```csharp
var sender = new SmtpEmailSender(Options.Create(new SmtpOptions { Host = "fake", Port = 1 }));
await sender.SendAsync("t@test.com", "Hi");
// Output: Sending 'Hi' to t@test.com via fake:1
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `services.Configure<T>(section)` ⭐ | Binds a config section to `T` for the options system. |
| `services.Configure<T>(o => ...)` | Sets values in code. Several calls run in order. |
| `services.PostConfigure<T>(o => ...)` | Runs **after** all `Configure` calls; good for defaults and clean-up. |
| `services.AddOptions<T>()` | Starts an `OptionsBuilder<T>` for chaining. |
| `.Bind(section)` / `.BindConfiguration("Path")` | Binds config to the options. |
| `IOptions<T>.Value` ⭐ | The options object. Created once, cached forever. |
| `Options.Create(obj)` | Wraps an object as `IOptions<T>`, mainly for tests. |

**Options class rules:** non-abstract, a public parameterless constructor, public read-write properties. Properties are matched by name, case-insensitive. Fields are not bound.

### 🏢 Where It's Used in Real Projects

**1. Typed HTTP client settings** (base URL and timeout for an external API):

```csharp
public sealed class PaymentApiOptions
{
    public string BaseUrl { get; set; } = "";
    public int TimeoutSeconds { get; set; } = 30;
}

builder.Services.AddOptions<PaymentApiOptions>().BindConfiguration("PaymentApi");
builder.Services.AddHttpClient<PaymentClient>((sp, http) =>
{
    var o = sp.GetRequiredService<IOptions<PaymentApiOptions>>().Value;
    http.BaseAddress = new Uri(o.BaseUrl);
    http.Timeout = TimeSpan.FromSeconds(o.TimeoutSeconds);
});
```

HttpClient details are in [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md).

**2. JWT settings** shared by token creation and validation code (`JwtOptions` with `Issuer`, `Audience`, `SigningKey`, the key itself coming from a vault).

### 🔑 Key Takeaway

Define a settings class, bind it with `Configure<T>` / `AddOptions<T>().BindConfiguration(...)`, inject `IOptions<T>`. `IOptions` is a **singleton that never reloads**.

**Memory hook:** "Options = **one printed card per feature**. IOptions prints it **once**."

---

## 2. IOptionsSnapshot

### 🧭 In a Nutshell

`IOptionsSnapshot<T>` ⭐ is registered as **scoped**: a new options object is built **once per scope**, which in a web app means **once per HTTP request**. If `appsettings.json` changes while the app runs, the **next request** sees the new values. Within a single request, the values stay the same (a consistent "snapshot").

```csharp
app.MapGet("/smtp", (IOptionsSnapshot<SmtpOptions> opts) => opts.Value.Host);
```

It also supports **named options** with `Get(name)` (section 4).

### 🎯 Why Do We Need It?

It gives you **reloaded settings without restarting the app**, with **consistency inside a request**: if the file changes halfway through a request, that request keeps using the old values, so it never mixes old and new settings.

It solves the `IOptions` limitation: with `IOptions`, a config change (a feature flag, a timeout) needs an app restart.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** a **daily newspaper**. Each morning (each request) you get a fresh copy. During the day, your copy doesn't change, even if news breaks; tomorrow's copy will have it.

**Real project view:** a feature-flag or pricing setting that ops change in `appsettings.json` (or a reloadable provider like Azure App Configuration) without a restart. Controllers and scoped services inject `IOptionsSnapshot` and pick up the change on the next request.

What goes wrong:
- **Injecting into a singleton:** a singleton lives forever, so holding a scoped snapshot would freeze it (a **captive dependency**). In Development, the DI container throws "Cannot consume scoped service 'IOptionsSnapshot' from singleton". See [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).
- **Performance:** it re-binds the options **every request**. For large options classes on hot paths this costs CPU and allocations. Use `IOptionsMonitor` if you need reload on hot paths.

### 💻 Code Examples

**Simplest example: see the change on the next request.**

```json
// appsettings.json
{ "Banner": { "Message": "Welcome!" } }
```

```csharp
builder.Services.Configure<BannerOptions>(builder.Configuration.GetSection("Banner"));
var app = builder.Build();

app.MapGet("/banner", (IOptionsSnapshot<BannerOptions> o) => o.Value.Message);
app.Run();
// Output (GET /banner): Welcome!
// ... edit appsettings.json: "Message": "Big sale today!" and save ...
// Output (GET /banner): Big sale today!

public class BannerOptions { public string Message { get; set; } = ""; }
```

**Consistent within one request**, step by step:

```csharp
public class CheckoutService(IOptionsSnapshot<PricingOptions> pricing)   // scoped service
{
    public decimal Total(decimal subtotal)
    {
        var p = pricing.Value;            // 1. built once for this request
        var tax = subtotal * p.TaxRate;   // 2. uses the same snapshot...
        var fee = p.ServiceFee;           // 3. ...even if the file changes now
        return subtotal + tax + fee;
    }
}
builder.Services.AddScoped<CheckoutService>();   // must be scoped or transient, not singleton
```

1. The first `.Value` in a request binds the options from the current configuration.
2. Further reads in the same request return the same object.
3. A file change affects only the next request.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IOptionsSnapshot<T>.Value` ⭐ | Options for this request (default name), re-bound per request. |
| `IOptionsSnapshot<T>.Get(name)` | Named options for this request. |
| Lifetime | **Scoped**: inject into scoped/transient services, controllers, endpoints. |

**State trace across requests:**

| Time | File says | Request | `Value.Message` |
|---|---|---|---|
| 10:00 | Welcome! | Request A | Welcome! |
| 10:01 | (edited) Big sale today! | Request A still running | Welcome! (same snapshot) |
| 10:02 | Big sale today! | Request B | Big sale today! |

### 🏢 Where It's Used in Real Projects

**1. Tunable business rules in a controller:**

```csharp
[ApiController, Route("api/orders")]
public class OrdersController(IOptionsSnapshot<OrderLimits> limits) : ControllerBase
{
    [HttpPost]
    public IActionResult Create(OrderDto dto) =>
        dto.Quantity > limits.Value.MaxQuantity
            ? BadRequest($"Max {limits.Value.MaxQuantity} items")
            : Ok();
}
```

**2. Multi-tenant settings per request** using named options (`snapshot.Get(tenantId)`), see section 4.

### 🔑 Key Takeaway

`IOptionsSnapshot<T>` = **scoped**, re-read **per request**, consistent inside a request, never in singletons.

**Memory hook:** "Snapshot = **a photo per request**."

---

## 3. IOptionsMonitor

### 🧭 In a Nutshell

`IOptionsMonitor<T>` ⭐ is a **singleton** that always knows the **latest** values:
- `CurrentValue` returns the current options. When config reloads, the monitor rebuilds the cached object, so the next read gets the new values.
- `OnChange(listener)` lets you **run code when settings change** (for example, rebuild a client or log the change).
- `Get(name)` returns named options.

Because it's a singleton, you **can** inject it into singletons and background services.

### 🎯 Why Do We Need It?

It gives **live settings anywhere**, including long-lived objects: singletons, `BackgroundService` workers, caches and clients that are created once. It also gives **change notifications**, so you can react instead of polling.

It fills the gap left by the other two: `IOptions` never reloads, and `IOptionsSnapshot` can't be used in singletons.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** a **live news ticker** on the wall. Look at it any time and you see the latest headline (`CurrentValue`). It can also **ring a bell** when news changes (`OnChange`).

**Real project view:** a background worker that polls a queue reads `monitor.CurrentValue.PollIntervalSeconds` on every loop, so ops can slow it down during an incident by changing config, no restart. (Background workers: [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md).)

What goes wrong:
- **Caching `CurrentValue` in a field** in the constructor: you get a frozen copy, the same as `IOptions`. Read `CurrentValue` each time you need it.
- **Not disposing the `OnChange` registration** in objects that are created and thrown away: listeners pile up (a memory leak).
- **Inconsistent reads:** two reads of `CurrentValue` during one operation might return different values if a reload happens between them. Read it once into a local per operation.

### 💻 Code Examples

**Simplest example: a singleton that sees changes.**

```csharp
builder.Services.Configure<BannerOptions>(builder.Configuration.GetSection("Banner"));
builder.Services.AddSingleton<BannerService>();
var app = builder.Build();

app.MapGet("/banner", (BannerService s) => s.Get());
app.Run();
// Output: Welcome!   ... edit file ...   Output: Big sale today!

public class BannerService(IOptionsMonitor<BannerOptions> monitor)
{
    public string Get() => monitor.CurrentValue.Message;   // read every time
}
```

**Reacting to changes in a background worker, step by step:**

```csharp
public sealed class QueuePoller : BackgroundService
{
    private readonly IOptionsMonitor<PollerOptions> _monitor;
    private readonly ILogger<QueuePoller> _logger;
    private readonly IDisposable? _changeToken;

    public QueuePoller(IOptionsMonitor<PollerOptions> monitor, ILogger<QueuePoller> logger)
    {
        _monitor = monitor;
        _logger = logger;
        _changeToken = monitor.OnChange(o =>                                    // 1
            _logger.LogInformation("Poll interval changed to {Seconds}s", o.IntervalSeconds));
    }

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var options = _monitor.CurrentValue;                                // 2
            _logger.LogInformation("Polling (batch {Size})", options.BatchSize);
            await Task.Delay(TimeSpan.FromSeconds(options.IntervalSeconds), ct); // 3
        }
    }

    public override void Dispose()
    {
        _changeToken?.Dispose();                                                // 4
        base.Dispose();
    }
}

public sealed class PollerOptions
{
    public int IntervalSeconds { get; set; } = 10;
    public int BatchSize { get; set; } = 50;
}
// Output (log): Polling (batch 50)
// ... change IntervalSeconds to 30 in appsettings.json ...
// Output (log): Poll interval changed to 30s
```

1. `OnChange` registers a callback that runs after each reload. It returns an `IDisposable`.
2. Read `CurrentValue` once per loop iteration: a consistent value for this pass.
3. The next iteration automatically uses any new interval.
4. Dispose the registration when the worker is disposed.

> Note: `OnChange` can fire **more than once** for a single file save (file watchers often report several events). Make the handler safe to run repeatedly.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `CurrentValue` ⭐ | The latest options (default name). Updated after a config reload. |
| `Get(name)` | The latest named options. |
| `OnChange(Action<T, string?>)` ⭐ | Runs your code when the options change; returns an `IDisposable` to unsubscribe. |
| Lifetime | **Singleton**: safe anywhere, including singletons and hosted services. |

### 🏢 Where It's Used in Real Projects

**1. Rebuilding an expensive client when credentials rotate:**

```csharp
public sealed class StorageClientProvider : IDisposable
{
    private BlobServiceClient _client;
    private readonly IDisposable? _sub;

    public StorageClientProvider(IOptionsMonitor<StorageOptions> monitor)
    {
        _client = new BlobServiceClient(monitor.CurrentValue.ConnectionString);
        _sub = monitor.OnChange(o => _client = new BlobServiceClient(o.ConnectionString));
    }

    public BlobServiceClient Client => _client;
    public void Dispose() => _sub?.Dispose();
}
```

**2. Feature flags read in middleware** (middleware is created once, so it must not take a scoped snapshot in its constructor):

```csharp
app.Use(async (ctx, next) =>
{
    var flags = ctx.RequestServices.GetRequiredService<IOptionsMonitor<FeatureFlags>>().CurrentValue;
    if (flags.MaintenanceMode) { ctx.Response.StatusCode = 503; return; }
    await next(ctx);
});
```

### 🤔 Which One Should I Use?

| | ⭐ `IOptions<T>` | ⭐ `IOptionsSnapshot<T>` | ⭐ `IOptionsMonitor<T>` |
|---|---|---|---|
| DI lifetime | Singleton | **Scoped** | Singleton |
| Sees config changes? | ❌ No (read once) | ✅ Yes, per request | ✅ Yes, immediately |
| Inject into singletons? | ✅ | ❌ (captive dependency) | ✅ |
| Named options | ❌ | ✅ `Get(name)` | ✅ `Get(name)` |
| Change notification | ❌ | ❌ | ✅ `OnChange` |
| Read with | `.Value` | `.Value` | `.CurrentValue` |
| Cost | Cheapest | Re-binds every request | Cheap reads, rebind on change |

```mermaid
flowchart TD
    A["Do the settings need to change without a restart?"] -->|"No"| O["IOptions&lt;T&gt;"]
    A -->|"Yes"| B["Is the consumer a singleton or background service, or do you need OnChange?"]
    B -->|"Yes"| M["IOptionsMonitor&lt;T&gt;"]
    B -->|"No, scoped or per request"| S["IOptionsSnapshot&lt;T&gt;"]
```

### 🔑 Key Takeaway

`IOptionsMonitor<T>` = singleton, **always current** (`CurrentValue`), with `OnChange`. Use it for reloadable settings in singletons and workers.

**Memory hook:** "**O**ptions = **O**nce. **S**napshot = per **S**cope. **M**onitor = **M**inute-by-minute."

---

## 4. Named Options

### 🧭 In a Nutshell

**Named options** let you register **several configurations of the same options class**, each under a name. Example: two storage accounts ("Images" and "Documents") both described by `StorageOptions`.

```csharp
builder.Services.Configure<StorageOptions>("Images",    builder.Configuration.GetSection("Storage:Images"));
builder.Services.Configure<StorageOptions>("Documents", builder.Configuration.GetSection("Storage:Documents"));
```

You read them with `IOptionsSnapshot<T>.Get(name)` or `IOptionsMonitor<T>.Get(name)`. Plain `IOptions<T>` only gives the **default (unnamed)** instance.

### 🎯 Why Do We Need It?

It gives you **reuse of one class for many similar things** without creating `ImagesStorageOptions`, `DocumentsStorageOptions` and so on, each with identical properties. ASP.NET Core itself uses this: each authentication scheme's options (`JwtBearerOptions` for "Bearer", "AzureAd") are named options.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the same **form template** ("Delivery address") filled in twice, labelled "Home" and "Office". Same fields, different values, picked by label.

**Real project view:** a document service talks to two blob containers, or an integration service calls two partner APIs with the same shape of settings (base URL, API key, timeout). Each partner gets a named options entry.

### 💻 Code Examples

**Simplest example:**

```json
{
  "Storage": {
    "Images":    { "Container": "images",    "MaxSizeMb": 5 },
    "Documents": { "Container": "documents", "MaxSizeMb": 50 }
  }
}
```

```csharp
builder.Services.Configure<StorageOptions>("Images",    builder.Configuration.GetSection("Storage:Images"));
builder.Services.Configure<StorageOptions>("Documents", builder.Configuration.GetSection("Storage:Documents"));
var app = builder.Build();

app.MapGet("/limits", (IOptionsMonitor<StorageOptions> m) =>
    $"Images: {m.Get("Images").MaxSizeMb} MB, Documents: {m.Get("Documents").MaxSizeMb} MB");
app.Run();
// Output: Images: 5 MB, Documents: 50 MB

public class StorageOptions
{
    public string Container { get; set; } = "";
    public int MaxSizeMb { get; set; }
}
```

**Configure all names at once with `ConfigureAll`:**

```csharp
builder.Services.ConfigureAll<StorageOptions>(o => o.MaxSizeMb = Math.Min(o.MaxSizeMb, 100));  // cap for every name
```

**Using name constants** to avoid typos:

```csharp
public static class StorageNames
{
    public const string Images = nameof(Images);
    public const string Documents = nameof(Documents);
}
var images = monitor.Get(StorageNames.Images);
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Configure<T>(name, section)` ⭐ | Registers options under a name. |
| `AddOptions<T>(name)` | `OptionsBuilder` for a named instance (for chaining validation). |
| `ConfigureAll<T>(...)` / `PostConfigureAll<T>(...)` | Applies to every name. |
| `IOptionsSnapshot<T>.Get(name)` / `IOptionsMonitor<T>.Get(name)` ⭐ | Reads a named instance. |
| `Options.DefaultName` | The empty string `""`: the name used when you don't give one. |

### 🏢 Where It's Used in Real Projects

**1. Two partner APIs with the same settings shape:**

```csharp
builder.Services.AddOptions<PartnerApiOptions>("FedEx").BindConfiguration("Partners:FedEx");
builder.Services.AddOptions<PartnerApiOptions>("Dhl").BindConfiguration("Partners:Dhl");

public class ShippingService(IOptionsMonitor<PartnerApiOptions> partners)
{
    public string BaseUrlFor(string carrier) => partners.Get(carrier).BaseUrl;
}
```

**2. Authentication schemes** in ASP.NET Core are named options internally: `AddJwtBearer("Internal", ...)` and `AddJwtBearer("Partner", ...)` each configure a named `JwtBearerOptions`.

### 🔑 Key Takeaway

Named options = **one class, many labelled configurations**. Read with `Get(name)` from Snapshot or Monitor; `IOptions` only has the default.

**Memory hook:** "Same form, **different labels**."

---

## 5. Validating Options

### 🧭 In a Nutshell

**Options validation** checks your settings and fails if they are wrong (missing host, port out of range). Add it with the `OptionsBuilder`:

- `ValidateDataAnnotations()` ⭐: uses attributes like `[Required]`, `[Range]`, `[Url]` on the options class.
- `Validate(o => condition, "message")`: a custom rule in a lambda.
- `ValidateOnStart()` ⭐: runs validation **when the app starts**, not on first use.

Without `ValidateOnStart`, validation runs lazily, the first time `.Value` is read, which may be hours after deployment.

### 🎯 Why Do We Need It?

It gives you **fail-fast startup**: a misconfigured deployment stops immediately with a clear message ("Smtp:Host is required"), the orchestrator (Kubernetes, App Service) marks it unhealthy, and the old version keeps serving. That is far better than a "healthy" app that crashes on the first password-reset email.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** a **pre-flight checklist**. Pilots check fuel and instruments **before** takeoff (`ValidateOnStart`), not when the engine coughs mid-flight.

**Real project view:** every options class in a service has validation attributes, and every registration ends with `.ValidateDataAnnotations().ValidateOnStart()`. A typo in a Kubernetes ConfigMap is caught by the failed rollout, not by customers.

### 💻 Code Examples

**Simplest example: data annotations + validate on start.**

```csharp
using System.ComponentModel.DataAnnotations;

public sealed class SmtpOptions
{
    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 25;
    [Required, EmailAddress] public string From { get; set; } = "";
}

builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .ValidateDataAnnotations()
    .ValidateOnStart();
// Output (if "Smtp:Host" is missing, at startup):
// Microsoft.Extensions.Options.OptionsValidationException:
//   DataAnnotation validation failed for 'SmtpOptions' members: 'Host' with the error: 'The Host field is required.'
```

**Custom rules and a validator class**, step by step:

```csharp
// 1. Inline rule for cross-property checks
builder.Services.AddOptions<RetryOptions>()
    .BindConfiguration("Retry")
    .Validate(o => o.MaxDelayMs >= o.BaseDelayMs, "MaxDelayMs must be >= BaseDelayMs")
    .ValidateOnStart();

// 2. Reusable validator class (can use DI)
public sealed class RetryOptionsValidator : IValidateOptions<RetryOptions>
{
    public ValidateOptionsResult Validate(string? name, RetryOptions o)
    {
        if (o.MaxAttempts is < 1 or > 10)
            return ValidateOptionsResult.Fail("MaxAttempts must be between 1 and 10");
        return ValidateOptionsResult.Success;
    }
}
builder.Services.AddSingleton<IValidateOptions<RetryOptions>, RetryOptionsValidator>();

public sealed class RetryOptions
{
    public int MaxAttempts { get; set; } = 3;
    public int BaseDelayMs { get; set; } = 200;
    public int MaxDelayMs { get; set; } = 5000;
}
```

1. `Validate(...)` is quick for one or two rules, and good for rules involving several properties.
2. `IValidateOptions<T>` keeps complex rules in a testable class, and can receive other services.

**Source-generated validator (.NET 8+, reflection-free, Native AOT friendly):**

```csharp
[OptionsValidator]
public partial class SmtpOptionsValidator : IValidateOptions<SmtpOptions> { }   // code generated from the attributes

builder.Services.AddSingleton<IValidateOptions<SmtpOptions>, SmtpOptionsValidator>();
```

**Reloads are validated too:** if a reloaded file contains invalid values, reading `CurrentValue` / `.Value` throws `OptionsValidationException`, so bad values are never silently used.

### 📋 Methods Explained

| Method / Type | What it does (plain words) |
|---|---|
| `.ValidateDataAnnotations()` ⭐ | Checks `[Required]`, `[Range]` and other attributes on the options class. |
| `.Validate(predicate, message)` | Custom rule; fails with your message when the predicate returns false. |
| `.ValidateOnStart()` ⭐ | Validates when the host starts, so the app refuses to start with bad config. |
| `IValidateOptions<T>` | Interface for a validator class. |
| `ValidateOptionsResult.Success` / `.Fail(msg)` | Results returned by a validator. |
| `OptionsValidationException` | Thrown when validation fails; `.Failures` lists the messages. |
| `[OptionsValidator]` | .NET 8 source generator that writes a validator from your attributes. |
| `[ValidateObjectMembers]` / `[ValidateEnumeratedItems]` | Validate nested objects and list items too (they are skipped otherwise). |

### 🏢 Where It's Used in Real Projects

**1. Standard registration helper** used for every options class in a codebase:

```csharp
public static class OptionsExtensions
{
    public static OptionsBuilder<T> AddValidatedOptions<T>(this IServiceCollection services, string section)
        where T : class =>
        services.AddOptions<T>().BindConfiguration(section).ValidateDataAnnotations().ValidateOnStart();
}

builder.Services.AddValidatedOptions<SmtpOptions>("Smtp");
builder.Services.AddValidatedOptions<StorageOptions>("Storage");
```

**2. Safer deployments:** with `ValidateOnStart`, a Kubernetes rolling update with a broken ConfigMap fails its readiness check, and the rollout stops while old pods keep running.

### 🔑 Key Takeaway

Add `.ValidateDataAnnotations().ValidateOnStart()` to every options registration so wrong settings stop the app at startup with a clear message.

**Memory hook:** "**Pre-flight check**: validate on start, not mid-flight."

---

## Common Mistakes and Gotchas

### The Options Pattern and IOptions

- Expecting `IOptions<T>` to reload. It's built once; restart or switch to Snapshot/Monitor.
- Misspelled section name: `GetSection("Stmp")` binds nothing, and you get default values silently. Add validation.
- Using fields or get-only properties; the binder needs public `get; set;` (or `init;`) properties.

```csharp
// ❌ Field: never bound
public class SmtpOptions { public string Host = ""; }
// ✅ Public read-write property
public class SmtpOptions2 { public string Host { get; set; } = ""; }
```

### IOptionsSnapshot

- Injecting it into a singleton; it's scoped (captive dependency, exception in Development).

```csharp
// ❌ Singleton holding a scoped service
builder.Services.AddSingleton<PriceCache>();   // PriceCache(IOptionsSnapshot<PricingOptions> o)
// ✅ Use IOptionsMonitor in singletons
public class PriceCache(IOptionsMonitor<PricingOptions> o) { }
```

- Using it on very hot paths with big options classes; it re-binds every request.

### IOptionsMonitor

- Storing `CurrentValue` in a field in the constructor; it becomes frozen.
- Forgetting to dispose the `OnChange` registration in short-lived objects.
- Assuming `OnChange` fires once per save; it can fire multiple times.

### Named Options

- Reading named options from `IOptions<T>`; it only returns the default (unnamed) instance, which may be empty.
- Typos in names return a default-filled object, not an error. Use constants.

### Validating Options

- Adding validation without `ValidateOnStart()`: errors appear only on first use.
- Expecting nested objects to be validated automatically; add `[ValidateObjectMembers]`.

---

## Try It Yourself

1. **(Easy)** Create `CacheOptions { int DurationSeconds }`, bind it from `"Cache": { "DurationSeconds": 60 }`, and return the value from an endpoint using `IOptions`.
2. **(Medium)** Change the endpoint so that editing `DurationSeconds` in `appsettings.json` while the app runs changes the response. Do it once with `IOptionsSnapshot` and once with a singleton service using `IOptionsMonitor`.
3. **(Medium)** Make the app refuse to start if `DurationSeconds` is not between 1 and 3600.

### Answers

1.
```csharp
builder.Services.Configure<CacheOptions>(builder.Configuration.GetSection("Cache"));
var app = builder.Build();
app.MapGet("/cache", (IOptions<CacheOptions> o) => o.Value.DurationSeconds);
app.Run();
// Output: 60

public class CacheOptions { public int DurationSeconds { get; set; } }
```

2.
```csharp
// a) Snapshot: fresh per request
app.MapGet("/cache-snap", (IOptionsSnapshot<CacheOptions> o) => o.Value.DurationSeconds);

// b) Monitor in a singleton
builder.Services.AddSingleton<CacheInfo>();
app.MapGet("/cache-mon", (CacheInfo info) => info.Duration);

public class CacheInfo(IOptionsMonitor<CacheOptions> m)
{
    public int Duration => m.CurrentValue.DurationSeconds;   // read every time
}
// Output: 60 ... edit file to 120 ... Output: 120
```

3.
```csharp
public class CacheOptions
{
    [Range(1, 3600)] public int DurationSeconds { get; set; }
}

builder.Services.AddOptions<CacheOptions>()
    .BindConfiguration("Cache")
    .ValidateDataAnnotations()
    .ValidateOnStart();
// Output (DurationSeconds = 0): OptionsValidationException at startup:
// 'DurationSeconds' with the error: 'The field DurationSeconds must be between 1 and 3600.'
```

---

## Interview Questions

### Q1. What is the Options pattern and why use it instead of IConfiguration? ⭐

> **Answer:** The Options pattern binds a configuration section to a strongly typed class and injects it as `IOptions<T>` (or Snapshot/Monitor). It gives type safety, groups settings per feature, keeps classes independent of `IConfiguration` and string keys, supports validation, and is easy to unit test with `Options.Create(...)`.

---

### Q2. What is the difference between IOptions, IOptionsSnapshot and IOptionsMonitor? ⭐

> **Answer:**

| | IOptions | IOptionsSnapshot | IOptionsMonitor |
|---|---|---|---|
| Lifetime | Singleton | Scoped | Singleton |
| Reload | No | Per request | Immediately |
| Named options | No | Yes | Yes |
| Change callback | No | No | `OnChange` |
| Use in singletons | Yes | No | Yes |

---

### Q3. Why can't you inject IOptionsSnapshot into a singleton? ⭐

> **Answer:** `IOptionsSnapshot<T>` is **scoped**. A singleton lives for the whole app, so it would capture one scope's snapshot forever (a **captive dependency**), and with scope validation (on in Development) the container throws an exception. Use `IOptionsMonitor<T>` in singletons.

---

### Q4. How do you register options? ⭐

> **Answer:** Either `services.Configure<T>(configuration.GetSection("Name"))`, or the builder style `services.AddOptions<T>().BindConfiguration("Name")`, which also allows chaining `.ValidateDataAnnotations().ValidateOnStart()`.

---

### Q5. What does ValidateOnStart do? ⭐

> **Answer:** It runs the options validation when the host starts. Without it, validation runs only the first time the options are resolved, so a bad setting might surface hours later. With it, the app fails to start with an `OptionsValidationException` that lists the problems.

---

### Q6. What are named options?

> **Answer:** Several instances of the same options type, each registered under a name: `Configure<T>("Images", section)`. They are read with `IOptionsSnapshot<T>.Get(name)` or `IOptionsMonitor<T>.Get(name)`. `IOptions<T>` returns only the default unnamed instance. Authentication schemes use named options internally.

---

### Q7. What is the difference between Configure and PostConfigure?

> **Answer:** All `Configure` actions run first, in registration order; then all `PostConfigure` actions run. Use `PostConfigure` to apply defaults or fixes **after** everything else, for example trimming strings or filling a value left empty by config.

---

### Q8. When does IOptions&lt;T&gt;.Value get created?

> **Answer:** Lazily, the first time `.Value` is read; then it's cached for the life of the app. That's why validation without `ValidateOnStart` happens on first use, and why `IOptions` never sees later config changes.

---

### Q9. How do you react to configuration changes in a background service?

> **Answer:** Inject `IOptionsMonitor<T>`, read `CurrentValue` each time you need the setting (for example once per loop), and optionally subscribe with `OnChange(...)` to log or rebuild resources. Dispose the `IDisposable` returned by `OnChange` when the service stops.

---

### Q10. How do you unit test a class that depends on IOptions&lt;T&gt;?

> **Answer:** Use `Options.Create(new MyOptions { ... })`, which returns an `IOptions<MyOptions>`. No configuration or DI container is needed. For `IOptionsMonitor<T>`, use a small fake implementation or a mocking library.

---

### Q11. What is IValidateOptions&lt;T&gt; used for?

> **Answer:** It's the interface for a validator class with complex or reusable rules. You register it as a singleton; the options system calls `Validate(name, options)` and fails if it returns `ValidateOptionsResult.Fail(...)`. In .NET 8+, `[OptionsValidator]` can generate one from data annotations without reflection.

---

### Q12. Does IOptionsSnapshot have a performance cost?

> **Answer:** Yes. It re-creates and re-binds the options object for **every request** (every scope). That's usually small, but for big option classes on hot paths it adds allocations and CPU. `IOptionsMonitor` caches the value and only rebinds when the configuration actually changes.

---

Prev: [launchSettings.json, Environments and Configuration](03-launchSettings-Environments-and-Configuration.md) · Next: [Logging: ILogger, Serilog and Log Levels](05-Logging-ILogger-and-Serilog.md)

# IServiceProvider, Scopes and Keyed Services

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. IServiceProvider and Resolving Services](#1-iserviceprovider-and-resolving-services)
- [2. Scopes and IServiceScopeFactory in Background Services](#2-scopes-and-iservicescopefactory-in-background-services)
- [3. Keyed Services](#3-keyed-services)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Most of the time you never touch the DI container directly: you write a constructor, and ASP.NET Core fills it. But some code lives **outside** the normal request flow: a background worker that runs every minute, a message consumer, startup code that seeds the database, a factory that must pick an implementation at runtime. There, you need to talk to the container yourself through **`IServiceProvider`**, and you need to create **scopes** so scoped services like `DbContext` still work. And when you have several implementations of the same interface (email, SMS, push), **keyed services** (.NET 8+) let you pick one by name without writing your own factory.

This note covers:
- **IServiceProvider**: the object that actually builds services, the root provider vs request providers, and `GetService` vs `GetRequiredService`.
- **Scopes in background services**: `IServiceScopeFactory`, `CreateScope` / `CreateAsyncScope`, with one short worker example.
- **Keyed services**: registering and resolving several implementations of one interface by key.

**Summary to remember:** `IServiceProvider` **resolves** services. The **root** provider lives for the whole app; ASP.NET Core creates a **child scope per request**. Outside a request, create your own scope with `IServiceScopeFactory.CreateAsyncScope()` and dispose it when the unit of work ends. Keyed services = "give me the `INotifier` registered as `"sms"`".

**Before you read this:** [DI vs IoC vs DIP and Injection Types](01-DI-IoC-DIP-and-Injection-Types.md) and [Service Lifetimes and Captive Dependency](02-Service-Lifetimes-and-Captive-Dependency.md). The full worker pattern is in [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md).

---

## 1. IServiceProvider and Resolving Services

### 🧭 In a Nutshell

- `IServiceCollection` is the **list of registrations** (the recipe book) you fill in `Program.cs`.
- `IServiceProvider` ⭐ is the **object that creates services** from those recipes. It is built by `builder.Build()`.
- **Resolving** means "asking the provider for an object": it looks up the registration, creates the object and all of its dependencies, and applies the lifetime rule.

There are two kinds of provider:

| Provider | Where you get it | Lives | Holds |
|---|---|---|---|
| ⭐ **Root provider** | `app.Services`, or injected into a singleton | Whole app | Singletons (and disposable transients resolved from it!) |
| ⭐ **Scoped provider** | `HttpContext.RequestServices`, `scope.ServiceProvider` | One request or one scope | Scoped services and that scope's disposable transients |

```mermaid
flowchart TD
    R["Root IServiceProvider (app.Services)"] --> S1["Request 1 scope (HttpContext.RequestServices)"]
    R --> S2["Request 2 scope"]
    R --> S3["Background job scope (CreateAsyncScope)"]
    R -.->|"owns"| SG["Singletons"]
    S1 -.->|"owns"| SC1["Scoped: DbContext #1"]
    S2 -.->|"owns"| SC2["Scoped: DbContext #2"]
    S3 -.->|"owns"| SC3["Scoped: DbContext #3"]
```

### 🎯 Why Do We Need It?

Knowing `IServiceProvider` gives you:

1. **Access to DI where constructors don't reach:** startup code, factories, plugin loaders, tests.
2. **Runtime choices:** create an object whose type is only known at runtime (for example a handler per message type).
3. **Understanding error messages** like "No service for type X has been registered" or "Cannot resolve scoped service from root provider".

Without it, code outside the request pipeline would have to `new` everything by hand, losing lifetimes, disposal and configuration.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a warehouse with branch counters.**
- The **root provider** is the **central warehouse**: it keeps the long-term stock (singletons) for everybody.
- Each **scope** is a **branch counter** opened for one customer visit (one request). It hands out items for that visit (scoped services) and clears the counter when the visit ends.
- `GetRequiredService` is **asking the counter for an item by name**: if it's not in the catalogue, the clerk says "we don't stock that" (exception). `GetService` gets you "nothing" (null) instead of an error.

**Real project view:** an API seeds reference data at startup. The seeding code runs before any request exists, so it creates a scope from `app.Services`, gets the `DbContext`, seeds, and disposes the scope.

What goes wrong if done the other way:
- `app.Services.GetRequiredService<AppDbContext>()` (no scope) → in Development: `Cannot resolve scoped service 'AppDbContext' from root provider`. In Production: a context that lives forever (memory leak and stale data).
- Using `IServiceProvider` everywhere in business classes (**service locator**) hides dependencies and makes tests painful.

### 💻 Code Examples

**Simplest example: build a provider and resolve services (console app).**

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<IGreeter, EnglishGreeter>();

IServiceProvider sp = services.BuildServiceProvider();

var greeter = sp.GetRequiredService<IGreeter>();
Console.WriteLine(greeter.Hello("Ana"));
// Output: Hello, Ana

var missing = sp.GetService<IClock>();         // not registered
Console.WriteLine(missing is null);
// Output: True

public interface IGreeter { string Hello(string name); }
public class EnglishGreeter : IGreeter { public string Hello(string n) => $"Hello, {n}"; }
public interface IClock { }
```

**Fuller example: seeding at startup with a scope, step by step.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<ShopDbContext>(o => o.UseSqlite("Data Source=shop.db"));
var app = builder.Build();

await using (var scope = app.Services.CreateAsyncScope())                      // (1)
{
    var db  = scope.ServiceProvider.GetRequiredService<ShopDbContext>();       // (2)
    var log = scope.ServiceProvider.GetRequiredService<ILogger<Program>>();
    await db.Database.MigrateAsync();                                          // (3)
    if (!await db.Categories.AnyAsync())
    {
        db.Categories.Add(new Category { Name = "Books" });
        await db.SaveChangesAsync();
        log.LogInformation("Seeded default categories");
    }
}                                                                              // (4)

app.Run();
// Output (log, first run): Seeded default categories
```

1. `app.Services` is the root provider. `CreateAsyncScope()` opens a new scope (like a fake request).
2. The `DbContext` is resolved from **the scope's** provider, never from the root.
3. Use it normally.
4. Leaving the `await using` block disposes the scope and the `DbContext` with it.

**Getting all implementations of one interface:**

```csharp
services.AddSingleton<IRule, MinLengthRule>();
services.AddSingleton<IRule, HasDigitRule>();

var sp = services.BuildServiceProvider();
var all  = sp.GetServices<IRule>();            // both, in registration order
var last = sp.GetRequiredService<IRule>();     // only the LAST registered one
Console.WriteLine($"{all.Count()} rules, single = {last.GetType().Name}");
// Output: 2 rules, single = HasDigitRule
```

You can also inject `IEnumerable<IRule>` in a constructor. This is how validation pipelines and plugin lists are built.

**Creating an unregistered class with DI help:**

```csharp
// ReportJob is NOT registered; its constructor is (ILogger<ReportJob> log, string reportName)
var job = ActivatorUtilities.CreateInstance<ReportJob>(sp, "Monthly");
// ILogger comes from DI, "Monthly" comes from you.
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `GetService<T>()` | Returns the service, or **null** if not registered. |
| ⭐ `GetRequiredService<T>()` | Returns the service, or **throws** `InvalidOperationException: No service for type 'T' has been registered.` Prefer this. |
| `GetServices<T>()` | Returns **all** registered implementations of `T`. |
| `CreateScope()` / ⭐ `CreateAsyncScope()` | Opens a new scope from any provider (extension on `IServiceProvider` and `IServiceScopeFactory`). |
| `scope.ServiceProvider` | The provider for that scope; resolve scoped services from here. |
| `app.Services` | The root provider of a built `WebApplication`. |
| `HttpContext.RequestServices` | The current request's scoped provider. |
| `ActivatorUtilities.CreateInstance<T>(sp, args)` | Builds an unregistered type, mixing DI services and your own arguments. |
| `IServiceProviderIsService.IsService(type)` | Asks "is this type registered?" without creating it (used by minimal APIs). |
| `BuildServiceProvider()` | Turns an `IServiceCollection` into a provider. Call it **once** (see gotchas). |

**State trace: resolving `OrderService(IOrderRepository repo, ILogger<OrderService> log)` in a request scope.**

```text
1. Request scope asked for OrderService       -> registration found: Scoped
2. Not yet in this scope's cache               -> must create it
3. Needs IOrderRepository                     -> Scoped, create in this scope, cache it
4.   IOrderRepository needs ShopDbContext     -> Scoped, create in this scope, cache it
5. Needs ILogger<OrderService>                -> Singleton, get from root (create once)
6. new OrderService(repo, log)                -> cache it in this scope, return it
7. Request ends                               -> scope disposes OrderService, repo, DbContext
```

### 🏢 Where It's Used in Real Projects

**1. A message dispatcher that picks a handler type at runtime.**

```csharp
public class Dispatcher(IServiceProvider sp)
{
    public Task DispatchAsync<TMessage>(TMessage msg)
    {
        var handler = sp.GetRequiredService<IHandler<TMessage>>();   // type known only at runtime
        return handler.HandleAsync(msg);
    }
}

builder.Services.AddScoped<IHandler<OrderPlaced>, OrderPlacedHandler>();
builder.Services.AddScoped<Dispatcher>();
// Output (log): Handling OrderPlaced for order 42
```

This is infrastructure code (like MediatR does internally), the one place where using `IServiceProvider` directly is acceptable.

**2. Integration tests replacing a registration.**

```csharp
var factory = new WebApplicationFactory<Program>().WithWebHostBuilder(b =>
    b.ConfigureServices(services =>
    {
        services.RemoveAll<IEmailSender>();
        services.AddSingleton<IEmailSender, FakeEmailSender>();
    }));

using var scope = factory.Services.CreateScope();
var sender = scope.ServiceProvider.GetRequiredService<IEmailSender>();
Console.WriteLine(sender.GetType().Name);
// Output: FakeEmailSender
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| Normal class needs a service | ⭐ Constructor injection (no `IServiceProvider` at all) |
| Service must exist, else it's a bug | `GetRequiredService<T>()` |
| Service is truly optional | `GetService<T>()` and check for null |
| All implementations of an interface | Inject `IEnumerable<T>` or call `GetServices<T>()` |
| Scoped service outside a request | `CreateAsyncScope()` then resolve from `scope.ServiceProvider` |
| Type with extra runtime arguments | `ActivatorUtilities.CreateInstance<T>` |

### 🔑 Key Takeaway

`IServiceProvider` resolves services; the **root** holds singletons, **scopes** hold scoped services. Prefer constructor injection, use `GetRequiredService` when you must resolve manually, and never resolve scoped services from the root.

**Memory hook:** "**Root for the long haul, scope for the visit.**"

---

## 2. Scopes and IServiceScopeFactory in Background Services

### 🧭 In a Nutshell

A **background service** (`BackgroundService` / `IHostedService`) is registered as a **singleton** and runs outside any HTTP request. So there is **no request scope** around it. If it needs a scoped service (`DbContext`, a repository), it must:

1. Inject `IServiceScopeFactory` (a singleton, safe to hold).
2. Create a **new scope for each unit of work** (each loop iteration, each message, each job).
3. Resolve the scoped services from that scope, use them, and dispose the scope.

```text
Worker (singleton, runs for hours)
 ├─ iteration 1: [ scope ─ DbContext #1 ─ disposed ]
 ├─ iteration 2: [ scope ─ DbContext #2 ─ disposed ]
 └─ iteration 3: [ scope ─ DbContext #3 ─ disposed ]
```

### 🎯 Why Do We Need It?

This pattern gives background code the **same safety a request has**: fresh scoped objects per unit of work, automatic disposal, and no captive dependencies. Without it, a worker that injects `DbContext` directly would either fail at startup (`Cannot consume scoped service from singleton`) or, worse, use one context for days, growing in memory and returning stale data.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a night-shift cleaner with a daily toolkit.** The cleaner (worker) works for years, but takes a **fresh toolkit from the store room each night** (new scope) and **returns it in the morning** (dispose). Keeping one toolkit forever means worn-out, dirty tools (stale, bloated `DbContext`).

**Real project view:** an outbox worker reads unsent messages every 10 seconds and publishes them. Each poll uses a new scope so the `DbContext` change tracker starts empty and the database connection is returned to the pool between polls.

### 💻 Code Examples

**Short example: a worker using a scoped service per iteration.**

```csharp
public class OutboxWorker(IServiceScopeFactory scopeFactory, ILogger<OutboxWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using (var scope = scopeFactory.CreateAsyncScope())
            {
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                int pending = await db.OutboxMessages.CountAsync(m => !m.Sent, stoppingToken);
                log.LogInformation("Pending outbox messages: {Count}", pending);
            }                                            // DbContext disposed every loop

            await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);
        }
    }
}

builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(cs));
builder.Services.AddHostedService<OutboxWorker>();
// Output (log every 10 s): Pending outbox messages: 3
```

Step by step:
1. `AddHostedService` registers `OutboxWorker` as a singleton and starts it with the app.
2. The constructor only takes singletons (`IServiceScopeFactory`, `ILogger<T>`), so no captive dependency.
3. Each loop opens a scope, gets a fresh `AppDbContext`, uses it, and disposes it at the end of the `await using` block.

The full worker pattern (error handling, `PeriodicTimer`, graceful shutdown, `IHostedService` vs `BackgroundService`, worker service projects) is in [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IServiceScopeFactory` | Singleton that makes new scopes. Inject this into singletons. |
| `CreateScope()` | Returns `IServiceScope`; dispose with `using`. |
| ⭐ `CreateAsyncScope()` | Returns `AsyncServiceScope`; dispose with `await using`. Needed when a scoped service implements only `IAsyncDisposable` (calling sync `Dispose` on it throws). |
| `IServiceScope.ServiceProvider` | The provider to resolve scoped services from. |
| `AddHostedService<T>()` | Registers a background service (singleton) that starts and stops with the host. |

`CreateScope` vs `CreateAsyncScope`:

| | `CreateScope()` | `CreateAsyncScope()` |
|---|---|---|
| Dispose with | `using` | `await using` |
| Async-only disposables (e.g. some EF Core / Azure clients) | ❌ Throws on dispose | ✅ Disposed correctly |
| Use in | Sync code | ⭐ Async code (almost always in workers) |

### 🏢 Where It's Used in Real Projects

**One scope per message in a queue consumer**, so a failing message doesn't poison the `DbContext` for the next one:

```csharp
foreach (var message in batch)
{
    await using var scope = scopeFactory.CreateAsyncScope();
    var handler = scope.ServiceProvider.GetRequiredService<IOrderMessageHandler>();
    try   { await handler.HandleAsync(message, ct); }
    catch (Exception ex) { log.LogError(ex, "Message {Id} failed", message.Id); }
}   // each message: fresh scope, fresh DbContext, clean change tracker
// Output (log): Message 17 failed: ... (next message still processes normally)
```

### 🔑 Key Takeaway

Background services are singletons with no request scope. Inject `IServiceScopeFactory`, create one scope per unit of work with `CreateAsyncScope()`, and never keep scoped objects in fields.

**Rule of thumb:** "**One unit of work = one scope.**"

---

## 3. Keyed Services

### 🧭 In a Nutshell

**Keyed services** ⭐ (added in **.NET 8**) let you register **several implementations of the same interface**, each with a **key** (a string, enum or any object), and ask for a specific one by that key.

```csharp
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

// Ask for one by key:
public class AlertService([FromKeyedServices("sms")] INotifier notifier) { }
```

Before .NET 8 you had to write a factory, inject `IEnumerable<T>` and filter, or use Autofac's named services.

### 🎯 Why Do We Need It?

Keyed services give you a **clean, built-in way to choose between implementations**:
- Different storage per tenant or region (`"eu"` vs `"us"` blob storage).
- Different payment gateways (`"stripe"`, `"paypal"`).
- Two caches with different settings (`"fast"` memory vs `"shared"` Redis).

Without them, the common workarounds were a hand-written `INotifierFactory` with a `switch`, or marker interfaces like `IEmailNotifier : INotifier` that exist only to tell implementations apart. Both add boilerplate.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: labelled power sockets.** A wall has several sockets that all have the **same shape** (the interface), but each is **labelled**: "UPS", "Normal", "Generator". You plug the server into "UPS" and the kettle into "Normal". Same plug type, different supply, chosen by label (key).

**Real project view:** a notification service sends order updates by email, SMS or push depending on the customer's preference stored in the database. The key comes from data at runtime, so the service resolves `INotifier` by the customer's chosen channel.

What goes wrong if done the other way:
- A big `switch` factory must be edited every time a channel is added (breaks Open/Closed).
- Registering three `INotifier`s **without** keys means `GetRequiredService<INotifier>()` silently returns only the **last** one, so all notifications go by push even when the customer chose email.

### 💻 Code Examples

**Simplest example: register and resolve by key.**

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");
var sp = services.BuildServiceProvider();

sp.GetRequiredKeyedService<INotifier>("email").Send("Order shipped");
sp.GetRequiredKeyedService<INotifier>("sms").Send("Order shipped");
// Output:
// EMAIL: Order shipped
// SMS: Order shipped

public interface INotifier { void Send(string msg); }
public class EmailNotifier : INotifier { public void Send(string m) => Console.WriteLine($"EMAIL: {m}"); }
public class SmsNotifier   : INotifier { public void Send(string m) => Console.WriteLine($"SMS: {m}"); }
```

**Injecting by key: constructors, minimal APIs and controllers.**

```csharp
// Constructor
public class ShippingService([FromKeyedServices("email")] INotifier notifier)
{
    public void Ship(int id) => notifier.Send($"Order {id} shipped");
}

// Minimal API
app.MapPost("/alert", ([FromKeyedServices("sms")] INotifier n) => { n.Send("Server down"); return Results.Ok(); });
// POST /alert -> Output: SMS: Server down

// Controller action
public IActionResult Notify([FromKeyedServices("email")] INotifier n) { n.Send("Hi"); return Ok(); }
```

**Fuller example: choosing the key at runtime, step by step.**

```csharp
public enum Channel { Email, Sms, Push }

builder.Services.AddKeyedScoped<INotifier, EmailNotifier>(Channel.Email);   // enum keys avoid typos
builder.Services.AddKeyedScoped<INotifier, SmsNotifier>(Channel.Sms);
builder.Services.AddKeyedScoped<INotifier, PushNotifier>(Channel.Push);
builder.Services.AddScoped<CustomerNotifier>();

public class CustomerNotifier(IServiceProvider sp, ICustomerRepository customers)
{
    public async Task NotifyAsync(int customerId, string message)
    {
        var customer = await customers.GetAsync(customerId);                  // (1)
        var notifier = sp.GetRequiredKeyedService<INotifier>(customer.PreferredChannel);  // (2)
        notifier.Send(message);                                               // (3)
    }
}
// customer 7 prefers Sms -> Output: SMS: Your order is ready
```

1. The key (preferred channel) is only known after reading the customer from the database.
2. `GetRequiredKeyedService` resolves the implementation registered with that key, respecting its lifetime (scoped here). `sp` is the request's scoped provider, because `CustomerNotifier` itself is scoped.
3. The caller never knows which concrete class it got.

**Knowing your own key with `[ServiceKey]`:**

```csharp
public class BlobStore([ServiceKey] string region) : IBlobStore
{
    public string Describe() => $"Blob store for {region}";
}

services.AddKeyedSingleton<IBlobStore, BlobStore>("eu");
services.AddKeyedSingleton<IBlobStore, BlobStore>("us");
Console.WriteLine(sp.GetRequiredKeyedService<IBlobStore>("us").Describe());
// Output: Blob store for us
```

**Keyed factory registration** (custom setup per key):

```csharp
services.AddKeyedSingleton<IBlobStore>("eu", (sp, key) =>
    new BlobStore((string)key!) { /* EU connection string */ });
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `AddKeyedSingleton/Scoped/Transient<I, T>(key)` | Register `T` for `I` under a key, with that lifetime. |
| `AddKeyed...<I>(key, (sp, key) => ...)` | Keyed factory registration; the lambda receives the key. |
| `[FromKeyedServices(key)]` | On a constructor, handler or action parameter: inject the service with this key. |
| `GetKeyedService<T>(key)` | Resolve by key, or null if not found. |
| ⭐ `GetRequiredKeyedService<T>(key)` | Resolve by key, or throw if not found. |
| `GetKeyedServices<T>(key)` | All implementations registered under that key. |
| `[ServiceKey]` | On a constructor parameter of the implementation: receive the key it was resolved with. |
| `KeyedService.AnyKey` | Register a fallback that matches **any** key (key-specific registrations still win). |
| `IKeyedServiceProvider` | The interface behind keyed resolution; the built-in provider implements it. |

**Important rule:** keyed and non-keyed registrations are **separate**. `GetService<INotifier>()` does **not** return a keyed `INotifier`, and `GetKeyedService<INotifier>("email")` does not return a non-keyed one.

### 🏢 Where It's Used in Real Projects

**1. Two caches with different purposes.**

```csharp
builder.Services.AddKeyedSingleton<ICacheStore, MemoryCacheStore>("local");
builder.Services.AddKeyedSingleton<ICacheStore, RedisCacheStore>("shared");

public class ProductService(
    [FromKeyedServices("local")]  ICacheStore local,     // tiny, per instance
    [FromKeyedServices("shared")] ICacheStore shared)    // shared across all pods
{ /* ... */ }
```

**2. Payment gateway per country.**

```csharp
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>("US");
builder.Services.AddKeyedScoped<IPaymentGateway, AdyenGateway>("NL");
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>(KeyedService.AnyKey);   // default for others

app.MapPost("/pay/{country}", (string country, decimal amount, IServiceProvider sp) =>
{
    var gateway = sp.GetRequiredKeyedService<IPaymentGateway>(country);
    return gateway.Charge(amount);
});
// POST /pay/NL -> Output: Charged 49.99 via Adyen
// POST /pay/DE -> Output: Charged 49.99 via Stripe (AnyKey fallback)
```

### 🤔 Which One Should I Use?

| Situation | Use |
|---|---|
| One implementation | ⭐ Plain `AddScoped<I, T>()`, no key |
| Several implementations, consumer knows which one at compile time | `[FromKeyedServices("key")]` |
| Several implementations, chosen from data at runtime | `GetRequiredKeyedService<T>(key)` (or a small factory around it) |
| Run **all** implementations (rules, validators, plugins) | Inject `IEnumerable<T>`, no keys |
| On .NET 6/7, or need named + decorators + more | Factory delegate, or Autofac `Keyed<T>()` / `IIndex<K, T>` ([Autofac](04-Third-Party-Containers-Autofac.md)) |

### 🔑 Key Takeaway

Keyed services (.NET 8+) = several implementations of one interface, picked by key with `[FromKeyedServices]` or `GetRequiredKeyedService`. Keyed and non-keyed registrations don't mix.

**Memory hook:** "**Same socket, different label.**"

---

## Common Mistakes and Gotchas

### IServiceProvider and Resolving Services

- Resolving a scoped service from `app.Services` (the root) without a scope. Create a scope first.
- Calling `services.BuildServiceProvider()` inside `ConfigureServices` or `Program.cs` to "get a service early". It builds a **second container** with its **own singletons** (duplicates, warning ASP0000). Use a factory registration or `IOptions` configuration instead.

```csharp
// ❌ Second container, duplicate singletons
var temp = builder.Services.BuildServiceProvider();
var cfg = temp.GetRequiredService<IMyConfig>();

// ✅ Resolve lazily inside a factory registration
builder.Services.AddSingleton<IMyClient>(sp => new MyClient(sp.GetRequiredService<IMyConfig>()));
```

- Using `GetService` and forgetting the null check. Prefer `GetRequiredService` so a missing registration fails loudly with a clear message.
- Registering several implementations and expecting `GetRequiredService<T>()` to return the first one. It returns the **last**.

### Scopes and IServiceScopeFactory in Background Services

- Injecting `DbContext` directly into a `BackgroundService` constructor. It is a captive dependency (see [Captive Dependency](02-Service-Lifetimes-and-Captive-Dependency.md)).
- Creating **one** scope at the start of `ExecuteAsync` and using it for the whole loop. That is the same as a captive `DbContext`. Create one scope **per iteration**.
- Using `using var scope = CreateScope()` with services that are only `IAsyncDisposable`. Use `await using` with `CreateAsyncScope()`.

### Keyed Services

- Typos in string keys (`"emial"`) fail only at runtime. Use an enum or `const string` keys.
- Expecting `GetService<INotifier>()` to find a keyed registration. Keyed and non-keyed are separate.
- Using keys when you actually want **all** implementations. Use `IEnumerable<T>` for pipelines.
- Using keyed services on .NET 7 or earlier. The API exists only from **.NET 8** (`Microsoft.Extensions.DependencyInjection` 8.0).

---

## Try It Yourself

1. **(Easy)** In a console app, register two `IRule` implementations and print how many `GetServices<IRule>()` returns and which class `GetRequiredService<IRule>()` returns.
2. **(Medium)** Write a `BackgroundService` that every 30 seconds logs the number of rows in `Users` using the scoped `AppDbContext`, with a new scope each time.
3. **(Medium)** Register `IExporter` as keyed services `"csv"` and `"json"`, and write a minimal API endpoint `/export/{format}` that uses the right one.

### Answers

1.
```csharp
var services = new ServiceCollection();
services.AddSingleton<IRule, RuleA>();
services.AddSingleton<IRule, RuleB>();
var sp = services.BuildServiceProvider();
Console.WriteLine(sp.GetServices<IRule>().Count());            // Output: 2
Console.WriteLine(sp.GetRequiredService<IRule>().GetType().Name); // Output: RuleB

interface IRule { } class RuleA : IRule { } class RuleB : IRule { }
```

2.
```csharp
public class UserCountWorker(IServiceScopeFactory scopes, ILogger<UserCountWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(30));
        while (await timer.WaitForNextTickAsync(ct))
        {
            await using var scope = scopes.CreateAsyncScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            log.LogInformation("Users: {Count}", await db.Users.CountAsync(ct));
        }
    }
}
builder.Services.AddHostedService<UserCountWorker>();
// Output (log every 30 s): Users: 1024
```

3.
```csharp
public interface IExporter { string Export(); }
public class CsvExporter  : IExporter { public string Export() => "id,name\n1,Ana"; }
public class JsonExporter : IExporter { public string Export() => "[{\"id\":1,\"name\":\"Ana\"}]"; }

builder.Services.AddKeyedTransient<IExporter, CsvExporter>("csv");
builder.Services.AddKeyedTransient<IExporter, JsonExporter>("json");

app.MapGet("/export/{format}", (string format, IServiceProvider sp) =>
    sp.GetKeyedService<IExporter>(format) is { } exporter
        ? Results.Text(exporter.Export())
        : Results.BadRequest($"Unknown format '{format}'"));
// GET /export/csv -> Output: id,name 1,Ana
// GET /export/xml -> Output: 400 Unknown format 'xml'
```

---

## Interview Questions

### Q1. What is `IServiceProvider`? ⭐

> **Answer:** The interface of the DI container that **resolves** services. It is built from the `IServiceCollection` registrations by `builder.Build()`. It creates objects with their dependencies, caches singletons (root) and scoped services (per scope), and disposes what it created.

---

### Q2. What is the difference between `GetService` and `GetRequiredService`? ⭐

> **Answer:** `GetService<T>()` returns **null** when `T` is not registered. `GetRequiredService<T>()` **throws** `InvalidOperationException` with a clear message. Prefer `GetRequiredService` so missing registrations fail fast instead of causing a `NullReferenceException` later.

---

### Q3. What is the root provider and why shouldn't you resolve scoped services from it?

> **Answer:** The root provider (`app.Services`) lives for the whole application and owns singletons. A scoped service resolved from it is never disposed until shutdown, effectively becoming a singleton (stale data, memory growth, thread-safety bugs). With scope validation on, ASP.NET Core throws `Cannot resolve scoped service from root provider`. Always create a scope first.

---

### Q4. How do you use a scoped service in a background service? ⭐

> **Answer:** Inject `IServiceScopeFactory` (singleton) into the hosted service, create a scope with `CreateAsyncScope()` for each unit of work, resolve the scoped service from `scope.ServiceProvider`, and dispose the scope with `await using`. Never inject the scoped service into the constructor or keep it in a field.

```csharp
await using var scope = _scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

Full pattern: [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md).

---

### Q5. What is the difference between `CreateScope` and `CreateAsyncScope`?

> **Answer:** Both create a new scope. `CreateAsyncScope()` (.NET 6+) returns an `AsyncServiceScope` that you dispose with `await using`, which calls `DisposeAsync` on services. Use it in async code, because disposing a service that only implements `IAsyncDisposable` from a sync `Dispose` throws.

---

### Q6. What does `HttpContext.RequestServices` give you?

> **Answer:** The scoped `IServiceProvider` for the current HTTP request. Services resolved from it share the same scoped instances as the ones injected into that request's controllers and handlers, and are disposed when the request ends. Prefer constructor or method injection over using it directly.

---

### Q7. What are keyed services? ⭐

> **Answer:** A .NET 8 feature to register several implementations of one service type, each under a key, and resolve a specific one by key. Register with `AddKeyedSingleton/Scoped/Transient<I, T>(key)`, inject with `[FromKeyedServices(key)]`, or resolve with `GetRequiredKeyedService<T>(key)`.

---

### Q8. How did you choose between multiple implementations before .NET 8?

> **Answer:** Common options: inject `IEnumerable<T>` and pick by a property; register a `Func<string, T>` factory delegate or a custom factory class with a `switch`; create marker interfaces per implementation; or use a third-party container's named services (Autofac `Keyed<T>()` with `IIndex<K, T>`).

---

### Q9. What happens if you register the same interface twice without keys?

> **Answer:** Both registrations are kept. `GetRequiredService<T>()` (and constructor injection of `T`) returns the **last** one registered; `IEnumerable<T>` / `GetServices<T>()` returns **all** of them in registration order. `TryAdd...` avoids adding a second one.

---

### Q10. What is `[ServiceKey]` and `KeyedService.AnyKey`?

> **Answer:** `[ServiceKey]` on an implementation's constructor parameter injects the **key** it was resolved with, so one class can serve several keys. `KeyedService.AnyKey` registers a fallback implementation used for any key that has no specific registration.

---

### Q11. Why is calling `BuildServiceProvider()` in `Program.cs` a problem?

> **Answer:** It creates a **separate container** with its own singleton instances, so you end up with two copies of singletons (two caches, two connection multiplexers) and the extra provider is often never disposed. The analyzer warns with ASP0000. Use factory registrations (`sp => ...`), options configuration, or resolve after `builder.Build()` from `app.Services`.

---

### Q12. What is `ActivatorUtilities.CreateInstance` used for?

> **Answer:** To create an object of a type that is **not registered** in the container, filling its constructor parameters from DI while you pass the remaining arguments yourself. Frameworks use it to build middleware, controllers and hosted services; you use it for things like jobs with runtime parameters.

---

Prev: [Service Lifetimes and Captive Dependency](02-Service-Lifetimes-and-Captive-Dependency.md) · Next: [Third-Party Containers (Autofac)](04-Third-Party-Containers-Autofac.md)

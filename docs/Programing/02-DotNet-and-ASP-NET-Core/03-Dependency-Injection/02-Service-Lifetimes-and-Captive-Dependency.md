# Service Lifetimes and the Captive Dependency Problem

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Singleton, Scoped and Transient Lifetimes](#1-singleton-scoped-and-transient-lifetimes)
- [2. The Captive Dependency Problem](#2-the-captive-dependency-problem)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

When you register a service, the container must answer two questions every time someone asks for it: **"Do I make a new object, or reuse one I already have?"** and **"When do I throw it away?"** The answer is the service's **lifetime**. Get it right and your app is fast and correct: one shared cache for everyone, one database context per request, fresh lightweight helpers where needed. Get it wrong and you see some of the nastiest production bugs in ASP.NET Core: one user seeing another user's data, `ObjectDisposedException` at random, "a second operation was started on this context" errors, and memory that grows until the pod restarts. Lifetimes and the **captive dependency** problem are among the most asked DI interview questions.

This note covers:
- **Singleton, Scoped, Transient**: what each lifetime means, when the object is created and disposed, and when to use which.
- **The captive dependency problem**: what happens when a long-lived service holds on to a shorter-lived one, how ASP.NET Core detects it, and how to fix it.

**Summary to remember:** **Singleton** = one object for the whole app. **Scoped** = one object per scope (per HTTP request in ASP.NET Core). **Transient** = a new object every time it is requested. A service must **never depend on a service with a shorter lifetime**, or the short-lived one becomes "captive" and lives far too long.

**Before you read this:** [DI vs IoC vs DIP and Injection Types](01-DI-IoC-DIP-and-Injection-Types.md) (how registration and constructor injection work).

---

## 1. Singleton, Scoped and Transient Lifetimes

### 🧭 In a Nutshell

| Lifetime | Register with | Created | Disposed | Shared between |
|---|---|---|---|---|
| ⭐ **Singleton** | `AddSingleton<I, T>()` | Once, the first time it is requested (or when you pass an instance) | When the app shuts down | Everyone, every request, every thread |
| ⭐ **Scoped** | `AddScoped<I, T>()` | Once per **scope** | When the scope ends (end of the HTTP request) | Everything inside the same request |
| ⭐ **Transient** | `AddTransient<I, T>()` | **Every time** it is requested | When the scope that created it ends | Nobody, each consumer gets its own |

A **scope** is a "bubble" of time with its own set of scoped objects. ASP.NET Core creates one scope per HTTP request automatically. In background services and console apps you create scopes yourself (see [IServiceProvider and Scopes](03-IServiceProvider-Scopes-and-Keyed-Services.md)).

```text
App start ──────────────────────────────────────────────────────── App stop
Singleton:  [================== one object for the whole app ==================]

Request 1:  [ Scoped A ]                Request 2:  [ Scoped B ]
Transient:   t1  t2  t3                              t4  t5
            (new every time it is asked for)
```

### 🎯 Why Do We Need It?

Lifetimes let you match **how long an object lives** with **what it holds**:

1. **Performance:** expensive, thread-safe objects (caches, configuration, `HttpClient` handlers) are built **once** as singletons instead of on every request.
2. **Correct per-request state:** a `DbContext` tracks changes for **one unit of work**. Scoped gives every request its own, so users never share tracked entities.
3. **Safety for stateful helpers:** a lightweight object with mutable state is transient, so no two consumers step on each other.
4. **Automatic cleanup:** the container calls `Dispose()` on objects it created at the right time, so connections and files are released.

Without lifetimes you would either create everything on every call (slow, wasteful) or share everything (data leaks and threading bugs).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel.**
- **Singleton = the hotel lobby and reception.** There is one, built when the hotel opens, shared by every guest, and closed only when the hotel shuts down. It must handle many guests at once (thread-safe).
- **Scoped = your hotel room.** You get one room for your stay (the request). Everything you do during the stay uses the same room. When you check out, it is cleaned (disposed) and the next guest gets a fresh one.
- **Transient = paper cups.** Every time you want a drink you take a new cup. Nobody shares cups.

**Real project view (typical .NET 8/9 API):**

| Service | Lifetime | Why |
|---|---|---|
| `AppDbContext` (via `AddDbContext`) | Scoped | One unit of work per request; not thread-safe |
| Repositories, `OrderService` | Scoped | They use `DbContext`, so they match it |
| `IMemoryCache`, `IConfiguration`, `ILogger<T>` | Singleton | Shared, thread-safe, expensive to build |
| `IOptions<T>` | Singleton | Read once at startup |
| `IOptionsSnapshot<T>` | Scoped | Re-reads config per request ([Options Pattern](../02-ASP-NET-Core-Basics/04-Options-Pattern.md)) |
| Validators, mappers, small calculators | Transient | Cheap, maybe stateful |
| Typed `HttpClient` classes | Transient (managed by `IHttpClientFactory`) | Handlers are pooled for you ([HttpClientFactory](../../03-Web-API/03-Communication-and-Clients/README.md)) |

What goes wrong with the wrong lifetime:
- **`DbContext` as singleton:** every request shares one context. Two requests at once → `InvalidOperationException: A second operation was started on this context instance`. The change tracker also grows forever (memory leak) and returns stale data.
- **Stateful service as singleton:** a `ShoppingCart` singleton means **every user shares one cart**. That is a data leak and a security bug.
- **Huge object as transient:** building a big rules engine on every request wastes CPU and puts pressure on the garbage collector.

### 💻 Code Examples

**Simplest example: see the lifetimes with GUIDs.**

```csharp
public interface ISingletonOp { Guid Id { get; } }
public interface IScopedOp    { Guid Id { get; } }
public interface ITransientOp { Guid Id { get; } }

public class Operation : ISingletonOp, IScopedOp, ITransientOp
{
    public Guid Id { get; } = Guid.NewGuid();
}

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<ISingletonOp, Operation>();
builder.Services.AddScoped<IScopedOp, Operation>();
builder.Services.AddTransient<ITransientOp, Operation>();
var app = builder.Build();

app.MapGet("/ids", (ISingletonOp s1, ISingletonOp s2,
                    IScopedOp sc1, IScopedOp sc2,
                    ITransientOp t1, ITransientOp t2) => new
{
    singletonSame = s1.Id == s2.Id,
    scopedSame    = sc1.Id == sc2.Id,
    transientSame = t1.Id == t2.Id,
    singleton = s1.Id.ToString()[..8],
    scoped    = sc1.Id.ToString()[..8]
});

app.Run();
// GET /ids (1st request):
// Output: { singletonSame: true, scopedSame: true, transientSame: false, singleton: "a1b2c3d4", scoped: "11112222" }
// GET /ids (2nd request):
// Output: { singletonSame: true, scopedSame: true, transientSame: false, singleton: "a1b2c3d4", scoped: "99998888" }
```

Read the output:
- **Singleton** ID is the same in both requests.
- **Scoped** ID is the same **within** a request but different **between** requests.
- **Transient** IDs differ even inside one request.

**Fuller example: lifetimes and disposal, step by step, in a console app.**

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<Single>();
services.AddScoped<Scoped>();
services.AddTransient<Trans>();

using var root = services.BuildServiceProvider(validateScopes: true);

using (var scope1 = root.CreateScope())
{
    var sp = scope1.ServiceProvider;
    sp.GetRequiredService<Single>();
    sp.GetRequiredService<Scoped>();
    sp.GetRequiredService<Scoped>();      // same object again, no new "created" line
    sp.GetRequiredService<Trans>();
    sp.GetRequiredService<Trans>();       // new object
}                                         // scope ends: scoped + transient disposed

Console.WriteLine("--- scope 1 ended ---");
// root.Dispose() at the end of the program disposes the singleton

abstract class Tracked : IDisposable
{
    protected Tracked() => Console.WriteLine($"{GetType().Name} created");
    public void Dispose() => Console.WriteLine($"{GetType().Name} disposed");
}
class Single : Tracked { }
class Scoped : Tracked { }
class Trans  : Tracked { }

// Output:
// Single created
// Scoped created
// Trans created
// Trans created
// Trans disposed
// Trans disposed
// Scoped disposed
// --- scope 1 ended ---
// Single disposed
```

Step by step:
1. `Single` is created on first request and stored in the **root** provider.
2. `Scoped` is created once and cached **inside scope1**; the second call returns the same object.
3. `Trans` is created on each call. Because it is `IDisposable`, scope1 **remembers** it so it can dispose it later.
4. When scope1 is disposed, it disposes everything it created, in reverse order.
5. The singleton is disposed only when the root provider is disposed (app shutdown).

**Registering with factories and existing instances:**

```csharp
builder.Services.AddSingleton<IClock>(new SystemClock());               // you created it: container will NOT dispose it
builder.Services.AddScoped<IUserContext>(sp =>                          // factory runs once per scope
{
    var http = sp.GetRequiredService<IHttpContextAccessor>();
    return new UserContext(http.HttpContext?.User.Identity?.Name ?? "anonymous");
});
builder.Services.TryAddSingleton<ICache, MemoryCacheWrapper>();          // only adds if nothing registered yet
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `AddSingleton<I, T>()` | One `T` for the whole app, created on first use. |
| `AddSingleton<I>(instance)` | Use this exact object for everyone. The container does **not** dispose it. |
| `AddScoped<I, T>()` | One `T` per scope (per request). |
| `AddTransient<I, T>()` | New `T` every time. |
| `Add{Lifetime}<I>(sp => ...)` | Factory registration: you build the object, the container keeps the lifetime rule. |
| `TryAdd{Lifetime}<I, T>()` | Register only if `I` has no registration yet (used by libraries so your registration wins). |
| `Replace(ServiceDescriptor)` | Swap an existing registration (handy in tests). |
| `ServiceDescriptor.Lifetime` | The `ServiceLifetime` enum: `Singleton`, `Scoped`, `Transient`. |
| `BuildServiceProvider(validateScopes: true)` | Build a provider that throws on captive scoped dependencies. |

**Who may depend on whom ⭐** (a service may depend on services with the **same or longer** lifetime):

| Consumer ↓ / Dependency → | Singleton | Scoped | Transient |
|---|---|---|---|
| **Singleton** | ✅ | ❌ Captive (error in Development) | ⚠️ Captive (no error, becomes a singleton) |
| **Scoped** | ✅ | ✅ | ✅ (lives for the scope) |
| **Transient** | ✅ | ✅ | ✅ |

### 🏢 Where It's Used in Real Projects

**1. Standard e-commerce API registration.**

```csharp
builder.Services.AddDbContext<ShopDbContext>(o =>                 // scoped by default
    o.UseSqlServer(builder.Configuration.GetConnectionString("Shop")));

builder.Services.AddScoped<IOrderRepository, OrderRepository>();   // uses DbContext → scoped
builder.Services.AddScoped<IOrderService, OrderService>();

builder.Services.AddSingleton<IProductCatalogCache, ProductCatalogCache>();   // shared, thread-safe
builder.Services.AddTransient<IPriceCalculator, PriceCalculator>();           // cheap, stateless
```

**2. Per-request user context.** A scoped `ICurrentUser` is filled once from the JWT and used by services and the audit log during the same request.

```csharp
public class CurrentUser(IHttpContextAccessor accessor) : ICurrentUser
{
    public string Id => accessor.HttpContext?.User.FindFirst("sub")?.Value ?? "anonymous";
}

builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<ICurrentUser, CurrentUser>();
// Every service in the same request sees the same user. Output in log: "Order 42 created by user-123"
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["New service to register"] --> B{"Holds per-request or per-user state, or uses DbContext?"}
    B -->|"Yes"| S["Scoped"]
    B -->|"No"| C{"Expensive to create and thread-safe to share?"}
    C -->|"Yes"| G["Singleton"]
    C -->|"No"| D{"Has mutable state that must not be shared?"}
    D -->|"Yes"| T["Transient"]
    D -->|"No, stateless and cheap"| E["Transient or Singleton (both fine; Singleton saves allocations)"]
```

| | Singleton | Scoped | Transient |
|---|---|---|---|
| Must be thread-safe? | ⭐ Yes | No (one request) | No |
| Memory use | Lowest | Medium | Highest (many objects) |
| Good for | Caches, config, clients, loggers | `DbContext`, unit of work, user context | Lightweight, stateful helpers |
| Danger | Captive dependencies, shared state | Resolving from root, use after request ends | Disposable transients piling up in long scopes |

### 🔑 Key Takeaway

Singleton = one per app, Scoped = one per request, Transient = one per ask. Pick the lifetime by **what the object holds** and **whether it is thread-safe**.

**Memory hook:** "**S**ingleton = **S**ame forever, **Sc**oped = same per **Sc**ene (request), **T**ransient = **T**hrow-away."

---

## 2. The Captive Dependency Problem

### 🧭 In a Nutshell

A **captive dependency** ⭐ happens when a service with a **long** lifetime holds a reference to a service with a **shorter** lifetime. The short-lived object is "captured": it lives as long as its owner, much longer than it was designed to.

The classic case: a **singleton** takes a **scoped** `DbContext` in its constructor. The singleton is created once, so it gets **one** `DbContext` from the first scope and keeps using it in every later request, even after that first scope was disposed.

```text
Singleton CacheService  ──holds──►  DbContext #1 (from request 1)
Request 1: uses DbContext #1  ✅
Request 1 ends: DbContext #1 disposed
Request 2: CacheService still uses DbContext #1  ❌ ObjectDisposedException / stale data
Request 3 + 4 at the same time: both use DbContext #1  ❌ "second operation started on this context"
```

ASP.NET Core protects you with **scope validation** ⭐: in the Development environment it is on by default and throws at startup or first use:

```text
System.InvalidOperationException: Cannot consume scoped service 'ShopDbContext' from singleton 'ICacheService'.
```

### 🎯 Why Do We Need It?

Understanding captive dependencies gives you:

1. **Correct data:** every request gets its own fresh `DbContext`, user context and tenant info, never a leftover from another user.
2. **Stable apps:** no random `ObjectDisposedException` or threading errors that appear only under load.
3. **No slow memory leaks:** a captured `DbContext` keeps tracking every entity it ever loaded, so memory grows forever.
4. **Fast diagnosis:** when you see "Cannot consume scoped service from singleton", you know exactly what to fix.

These bugs are dangerous because they often **work fine in local testing** (one user, one request at a time) and break only in production under concurrent traffic.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: the hotel lobby that kept a guest's room key.**

Remember the hotel: the **lobby** is the singleton, **rooms** are scoped (one per guest stay).

Imagine the reception desk (singleton, there forever) is built with **Guest #1's room key card glued to it** (captured on day one). From then on:
- Every new guest who asks reception for help is sent to **Guest #1's room**. They see Guest #1's belongings (**data leak between users**).
- After Guest #1 checks out, the room is cleaned and locked (**disposed**). Reception still uses that key; the door won't open (**`ObjectDisposedException`**).
- Two guests sent to the same room at the same time bump into each other (**concurrency error**, `DbContext` is not thread-safe).

The fix: reception should **not keep a key**. It should **ask for the current guest's key each time** (create a scope or receive the scoped service per call). The rule: **something permanent must never keep something temporary.**

**Real project view:** a team builds a singleton `ProductCatalogCache` that refreshes products every 5 minutes. A developer injects `ShopDbContext` into its constructor. Locally it works. In production:
- The first refresh works. The request that created the context ends, and the context is disposed.
- The next refresh throws `ObjectDisposedException`, or (if the scope was the root) the context lives forever, tracks thousands of entities and memory climbs until Kubernetes kills the pod.

The fix was to inject `IServiceScopeFactory` and create a fresh scope for each refresh, or to use `IDbContextFactory<ShopDbContext>`.

### 💻 Code Examples

**Simplest example: the captive dependency and the startup error.**

```csharp
public class RequestCounter            // meant to be scoped: counts work in ONE request
{
    public int Count { get; set; }
}

public class ReportService(RequestCounter counter)   // singleton holding a scoped service
{
    public int Hit() => ++counter.Count;
}

var builder = WebApplication.CreateBuilder(args);    // Development environment
builder.Services.AddScoped<RequestCounter>();
builder.Services.AddSingleton<ReportService>();
var app = builder.Build();
// Output (at startup, Development):
// System.AggregateException: Some services are not able to be constructed
//  (Error while validating the service descriptor 'ServiceType: ReportService Lifetime: Singleton':
//   Cannot consume scoped service 'RequestCounter' from singleton 'ReportService'.)
```

**What happens in Production (validation off by default):**

```csharp
app.MapGet("/hit", (ReportService r) => r.Hit());
// GET /hit -> 1
// GET /hit -> 2   ❌ should be 1 again: the "scoped" counter was captured and shared by all requests
// GET /hit -> 3
```

**The silent case: a transient captured by a singleton.** The container does **not** warn about this.

```csharp
public class Formatter { public Guid Id { get; } = Guid.NewGuid(); }   // transient
public class Printer(Formatter f) { public Guid FormatterId => f.Id; } // singleton

builder.Services.AddTransient<Formatter>();
builder.Services.AddSingleton<Printer>();
// Every request: Printer.FormatterId is the same GUID. The "transient" Formatter is now effectively a singleton.
// If Formatter is not thread-safe, concurrent requests corrupt its state.
```

**Fix 1: change the lifetime of the consumer** (simplest and often right).

```csharp
builder.Services.AddScoped<RequestCounter>();
builder.Services.AddScoped<ReportService>();       // now same or shorter lifetime → no capture
// GET /hit -> 1, GET /hit -> 1, GET /hit -> 1  ✅
```

**Fix 2: create a scope when the singleton needs the scoped service** (when the consumer must stay a singleton).

```csharp
public class ProductCatalogCache(IServiceScopeFactory scopeFactory) : IProductCatalogCache
{
    private List<Product> _products = new();

    public async Task RefreshAsync()
    {
        await using var scope = scopeFactory.CreateAsyncScope();             // fresh bubble
        var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>();  // fresh DbContext
        _products = await db.Products.AsNoTracking().ToListAsync();
    }                                                                         // scope + DbContext disposed here

    public IReadOnlyList<Product> All => _products;
}
// Output (log): Catalog refreshed: 1250 products   (every 5 minutes, no errors)
```

**Fix 3: use a factory made for this.** EF Core's `IDbContextFactory<T>` is a singleton-safe way to create short-lived contexts.

```csharp
builder.Services.AddDbContextFactory<ShopDbContext>(o => o.UseSqlServer(cs));

public class ProductCatalogCache(IDbContextFactory<ShopDbContext> factory)
{
    public async Task<int> CountAsync()
    {
        await using var db = await factory.CreateDbContextAsync();   // you own and dispose it
        return await db.Products.CountAsync();
    }
}
```

**Fix 4: for configuration, use the right options interface.** `IOptionsSnapshot<T>` is scoped, so it can't go into a singleton. Use `IOptionsMonitor<T>` (singleton) instead.

```csharp
// ❌ public class Mailer(IOptionsSnapshot<SmtpSettings> o)   // Mailer is singleton → captive
// ✅
public class Mailer(IOptionsMonitor<SmtpSettings> o)
{
    public string Host => o.CurrentValue.Host;   // always the latest value
}
```

Step by step, why fix 2 works:
1. `IServiceScopeFactory` is a **singleton**, so a singleton may safely hold it.
2. Each call to `CreateAsyncScope()` makes a **new scope**, just like a new HTTP request.
3. The `DbContext` comes from that scope, used, then disposed with the scope.
4. Nothing short-lived is stored in a field of the singleton.

The full pattern for background workers (`BackgroundService` loops) is in [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md), and scope basics are in [IServiceProvider, Scopes and Keyed Services](03-IServiceProvider-Scopes-and-Keyed-Services.md).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ServiceProviderOptions.ValidateScopes` | Throws when a scoped service is consumed by a singleton, or resolved from the root provider. On in Development by default. |
| `ServiceProviderOptions.ValidateOnBuild` | Checks **all** registrations at `Build()` time, so errors show at startup instead of on first use. On in Development by default. |
| `builder.Host.UseDefaultServiceProvider(o => ...)` | Lets you turn these checks on in every environment. |
| `IServiceScopeFactory.CreateScope()` | Makes a new scope (bubble) from a singleton. |
| `CreateAsyncScope()` | Same, returns `AsyncServiceScope` for `await using` (disposes async services correctly). |
| `IDbContextFactory<T>.CreateDbContextAsync()` | Creates a fresh `DbContext` you dispose yourself. Safe in singletons. |
| `IOptionsMonitor<T>.CurrentValue` | Latest config value; singleton-safe alternative to `IOptionsSnapshot<T>`. |

Turning validation on everywhere (recommended in CI and staging):

```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
```

**Error messages to recognize:**

| Message | Meaning |
|---|---|
| `Cannot consume scoped service 'X' from singleton 'Y'.` | Captive dependency: singleton Y wants scoped X. |
| `Cannot resolve scoped service 'X' from root provider.` | You called `app.Services.GetRequiredService<X>()` outside any scope. Create a scope first. |
| `ObjectDisposedException: Cannot access a disposed context instance.` | A captured or leaked `DbContext` is used after its scope ended. |
| `A second operation was started on this context instance before a previous operation completed.` | Two threads share one `DbContext` (often a captured one). |

### 🏢 Where It's Used in Real Projects

**1. A singleton message consumer that saves to the database.** A RabbitMQ or Service Bus consumer is a singleton. It creates a scope **per message**, so each message gets its own `DbContext`.

```csharp
public class OrderMessageHandler(IServiceScopeFactory scopes, ILogger<OrderMessageHandler> log)
{
    public async Task HandleAsync(OrderPlaced msg)
    {
        await using var scope = scopes.CreateAsyncScope();
        var service = scope.ServiceProvider.GetRequiredService<IOrderService>();   // scoped
        await service.ConfirmAsync(msg.OrderId);
        log.LogInformation("Order {Id} confirmed", msg.OrderId);
    }
}
// Output (log): Order 42 confirmed
```

**2. A code review catch: a singleton `HttpClient` wrapper capturing a typed client.** A typed client registered with `AddHttpClient<GitHubClient>()` is transient. Injecting it into a singleton captures its handler forever, so DNS changes are never picked up. Fix: inject `IHttpClientFactory` and call `CreateClient()` per use, or make the consumer transient/scoped. See [HttpClientFactory](../../03-Web-API/03-Communication-and-Clients/README.md).

```csharp
public class WeatherFeed(IHttpClientFactory factory)            // singleton-safe
{
    public Task<string> GetAsync() => factory.CreateClient("weather").GetStringAsync("/today");
}
```

### 🤔 Which One Should I Use?

How to fix a captive dependency:

```mermaid
flowchart TD
    A["Singleton depends on a shorter-lived service"] --> B{"Does the consumer really need to be a singleton?"}
    B -->|"No"| C["Make the consumer Scoped (simplest fix)"]
    B -->|"Yes"| D{"Is the dependency a DbContext?"}
    D -->|"Yes"| E["Inject IDbContextFactory&lt;T&gt;"]
    D -->|"No"| F{"Is it options/config?"}
    F -->|"Yes"| G["Use IOptionsMonitor&lt;T&gt;"]
    F -->|"No"| H["Inject IServiceScopeFactory and create a scope per operation"]
```

| Fix | Best when | Watch out |
|---|---|---|
| ⭐ Shorten the consumer's lifetime | The consumer has no reason to be a singleton | Its own consumers must then not be singletons either |
| `IServiceScopeFactory` | Background work, message handlers, timers | Always dispose the scope; don't store scoped objects in fields |
| `IDbContextFactory<T>` | Only the `DbContext` is the problem | You must dispose each context |
| `IOptionsMonitor<T>` | Config read by a singleton | Use `CurrentValue` each time, don't cache it in a field |

### 🔑 Key Takeaway

Never let a longer-lived service keep a shorter-lived one. Singleton → Scoped is caught in Development; Singleton → Transient is **not** caught. Fix by shortening the consumer's lifetime or by creating a scope per operation.

**Rule of thumb:** "**Dependencies must live at least as long as their owner.**" Or: "Something permanent must never keep something temporary."

---

## Common Mistakes and Gotchas

### Singleton, Scoped and Transient Lifetimes

- Registering `DbContext` (or a repository using it) as a **singleton**. It is not thread-safe and grows forever. Keep it scoped (`AddDbContext` does this).
- Storing **per-user state** in a singleton (carts, current user, tenant id). Every user sees the same values.
- Making singletons **non-thread-safe**. A singleton with a plain `Dictionary` field that is written by requests will corrupt under load. Use `ConcurrentDictionary` or locks.

```csharp
// ❌ Singleton with unsafe shared state
public class Counter { private Dictionary<string, int> _hits = new(); public void Hit(string k) => _hits[k] = _hits.GetValueOrDefault(k) + 1; }

// ✅ Thread-safe
public class Counter { private ConcurrentDictionary<string, int> _hits = new(); public void Hit(string k) => _hits.AddOrUpdate(k, 1, (_, v) => v + 1); }
```

- Resolving **disposable transients from the root provider** (`app.Services.GetService<T>()` in a loop). The root keeps a reference to dispose them at shutdown, so they are never freed until then: a memory leak.
- Expecting the container to dispose an instance you passed with `AddSingleton(instance)`. It won't; you created it, you dispose it.

### The Captive Dependency Problem

- Assuming "it works locally" means it's fine. Captive bugs show up under **concurrent** traffic and after scopes end.
- Forgetting that scope validation is **off in Production** by default. Turn it on in CI or staging with `UseDefaultServiceProvider`.
- Thinking Singleton → Transient is safe. It is **not detected**, and the transient silently becomes a singleton.
- Creating a scope but **storing** the resolved service in a field. The scope ends, the field still points to a disposed object.

```csharp
// ❌ Scope disposed, field keeps a dead DbContext
public void Init() { using var s = _factory.CreateScope(); _db = s.ServiceProvider.GetRequiredService<AppDbContext>(); }

// ✅ Create, use and dispose inside the same operation
public async Task WorkAsync()
{
    await using var s = _factory.CreateAsyncScope();
    var db = s.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.SaveChangesAsync();
}
```

---

## Try It Yourself

1. **(Easy)** For each service, pick a lifetime: (a) `AppDbContext`, (b) an in-memory cache of country codes loaded once, (c) a `PasswordHasher` with no state, (d) a `CurrentTenant` filled from a request header.
2. **(Easy)** This throws at startup in Development. Explain why and fix it without changing `AuditLog`'s lifetime.
   ```csharp
   builder.Services.AddScoped<AuditLog>();
   builder.Services.AddSingleton<AuditReporter>();   // AuditReporter(AuditLog log)
   ```
3. **(Medium)** A singleton `NightlyCleanup` must delete old rows using the scoped `AppDbContext`. Write its `RunAsync` method correctly.

### Answers

1. (a) **Scoped**, one unit of work per request. (b) **Singleton**, loaded once and read-only (thread-safe). (c) **Singleton** or **Transient**; stateless and cheap, singleton saves allocations. (d) **Scoped**, per-request data.

2. `AuditReporter` is a singleton holding the scoped `AuditLog`, a captive dependency, so scope validation throws `Cannot consume scoped service 'AuditLog' from singleton 'AuditReporter'`. Fix: make `AuditReporter` scoped (or transient).
   ```csharp
   builder.Services.AddScoped<AuditLog>();
   builder.Services.AddScoped<AuditReporter>();   // ✅ same lifetime, no capture
   ```

3.
```csharp
public class NightlyCleanup(IServiceScopeFactory scopes, ILogger<NightlyCleanup> log)
{
    public async Task RunAsync(CancellationToken ct)
    {
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        var cutoff = DateTime.UtcNow.AddDays(-30);
        int deleted = await db.Logs.Where(l => l.CreatedAt < cutoff).ExecuteDeleteAsync(ct);
        log.LogInformation("Deleted {Count} old rows", deleted);
    }
}
// Output (log): Deleted 312 old rows
```

---

## Interview Questions

### Q1. What are the three service lifetimes in ASP.NET Core? ⭐

> **Answer:** **Singleton**: one instance for the whole application lifetime. **Scoped**: one instance per scope, which is one HTTP request in ASP.NET Core. **Transient**: a new instance every time the service is requested.

| | Singleton | Scoped | Transient |
|---|---|---|---|
| Instances | 1 per app | 1 per request | 1 per resolution |
| Disposed | At app shutdown | At end of request | At end of the scope that created it |
| Example | `IMemoryCache` | `DbContext` | Lightweight validator |

---

### Q2. Why is `DbContext` registered as scoped? ⭐

> **Answer:** A `DbContext` is a **unit of work**: it tracks changes for one business operation and is **not thread-safe**. Scoped gives each request its own context, so requests don't share tracked entities or run concurrent queries on one instance, and it is disposed (connection released) when the request ends.

---

### Q3. What is a captive dependency? ⭐

> **Answer:** When a longer-lived service holds a shorter-lived one, for example a singleton that takes a scoped `DbContext` in its constructor. The scoped object is captured and lives as long as the singleton, so it is shared across requests and threads and may be used after it was disposed. Results: data leaks between users, `ObjectDisposedException`, concurrency errors and memory growth.

---

### Q4. How does ASP.NET Core detect captive dependencies?

> **Answer:** Through **scope validation** (`ValidateScopes`) and **build validation** (`ValidateOnBuild`), both on by default in the Development environment. They throw `Cannot consume scoped service 'X' from singleton 'Y'` or `Cannot resolve scoped service from root provider`. You can enable them everywhere with `builder.Host.UseDefaultServiceProvider(o => { o.ValidateScopes = true; o.ValidateOnBuild = true; })`.

---

### Q5. Is injecting a transient into a singleton a problem? ⭐

> **Answer:** It can be. The container does **not** report it, but the transient is created once and lives as long as the singleton, so it effectively becomes a singleton. If it is stateless and thread-safe, that is harmless. If it holds state, a `DbContext`, or is not thread-safe, you get the same bugs as a scoped captive dependency.

---

### Q6. How do you use a scoped service inside a singleton? ⭐

> **Answer:** Don't inject it directly. Inject `IServiceScopeFactory`, create a scope per operation (`CreateAsyncScope()`), resolve the scoped service from `scope.ServiceProvider`, use it, and let the scope dispose it. For EF Core, `IDbContextFactory<T>` is an alternative. For config, use `IOptionsMonitor<T>` instead of `IOptionsSnapshot<T>`.

```csharp
await using var scope = _scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

---

### Q7. What is the rule for which lifetimes can depend on which?

> **Answer:** A service may depend only on services with the **same or a longer** lifetime. Transient may depend on anything, Scoped on Scoped and Singleton (and transients, which then live for the scope), Singleton only on Singleton.

---

### Q8. When does the container dispose services?

> **Answer:** It disposes `IDisposable`/`IAsyncDisposable` services **it created**: scoped and transient ones when their scope is disposed (end of request), singletons when the root provider is disposed (app shutdown). It does **not** dispose instances you registered yourself with `AddSingleton(instance)`.

---

### Q9. Why can resolving transients from the root provider cause a memory leak?

> **Answer:** If a transient implements `IDisposable`, the provider that created it keeps a reference so it can dispose it later. The root provider only disposes at app shutdown, so every disposable transient resolved from it stays in memory until then. Always resolve from a scope that ends soon.

---

### Q10. What is the difference between `IOptions`, `IOptionsSnapshot` and `IOptionsMonitor` lifetimes?

> **Answer:** `IOptions<T>` and `IOptionsMonitor<T>` are **singletons**; `IOptionsSnapshot<T>` is **scoped** (recomputed per request). So a singleton must not inject `IOptionsSnapshot<T>`; it should use `IOptionsMonitor<T>.CurrentValue` to get fresh values. Details in [Options Pattern](../02-ASP-NET-Core-Basics/04-Options-Pattern.md).

---

### Q11. Must a singleton be thread-safe? Why?

> **Answer:** Yes. ASP.NET Core serves many requests in parallel on thread pool threads, and all of them share the same singleton. Any mutable state inside it must be protected (immutable data, `ConcurrentDictionary`, `Interlocked`, locks), or it will be corrupted under load.

---

### Q12. What does `TryAddSingleton` do and when is it used?

> **Answer:** It registers the service **only if** no registration for that service type exists yet. Libraries use it in their `AddXyz()` extension methods so the application can register its own implementation first and the library won't overwrite it.

---

Prev: [DI vs IoC vs DIP and Injection Types](01-DI-IoC-DIP-and-Injection-Types.md) · Next: [IServiceProvider, Scopes and Keyed Services](03-IServiceProvider-Scopes-and-Keyed-Services.md)

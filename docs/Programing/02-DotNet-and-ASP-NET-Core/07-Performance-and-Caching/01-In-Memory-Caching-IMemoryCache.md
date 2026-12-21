# In-Memory Caching with IMemoryCache

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. IMemoryCache Basics](#1-imemorycache-basics)
- [2. Expiration, Priority and Size Limits](#2-expiration-priority-and-size-limits)
- [3. Invalidation, Change Tokens and Eviction Callbacks](#3-invalidation-change-tokens-and-eviction-callbacks)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Most web apps ask the same questions again and again: "give me the list of countries", "what are today's exchange rates", "load the product with id 42". If every request goes to the database or a remote API, the app is slower than it needs to be and the database works much harder than it should. A **cache** is a fast, temporary store that keeps the answer to an expensive question so the next caller gets it almost for free. The simplest cache in .NET lives **inside your app's own memory**, and you use it through the `IMemoryCache` interface. It is the first caching tool every .NET developer should know, and interviewers love asking about expiration, eviction and its limits when you run more than one server.

This note covers:
- **IMemoryCache basics**: registering it, reading, writing and the `GetOrCreateAsync` helper.
- **Expiration, priority and size limits**: absolute vs sliding expiration, how the cache decides what to throw away, and how to stop it eating all your memory.
- **Invalidation, change tokens and eviction callbacks**: removing stale data on purpose, removing whole groups at once, and reacting when an entry leaves the cache.

**Summary to remember:** `IMemoryCache` stores **live .NET objects** in the memory of **one process**. It is the fastest cache you can have (no network, no serialization), but each server has its **own copy**, and the data is lost when the app restarts. Always give entries an **expiration**, and set a **size limit** if the data can grow.

**Before you read this:** dependency injection and service lifetimes ([03-Dependency-Injection/02](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md)), async/await basics ([01-CSharp/05-Async-and-Multithreading](../../01-CSharp/05-Async-and-Multithreading/README.md)). Caching strategies in general (cache-aside, write-through, invalidation theory) are covered in [07-Architecture/06-System-Design/01-Concepts](../../07-Architecture/06-System-Design/01-Concepts/README.md).

---

## 1. IMemoryCache Basics

### 🧭 In a Nutshell

- ⭐ **`IMemoryCache`** is a key/value store kept in your app's RAM. You put an object in under a **key** (usually a string like `"product:42"`), and later you ask for it back by the same key.
- It lives in the package `Microsoft.Extensions.Caching.Memory`, which ASP.NET Core already references.
- You register it once with `builder.Services.AddMemoryCache()` and inject `IMemoryCache` wherever you need it. It is registered as a **singleton** (one shared instance for the whole app).
- The usual way to use it is the **cache-aside** pattern ⭐: look in the cache first; on a **miss** (not found) load from the real source, store the result, and return it; on a **hit** (found) return the cached value straight away.

```mermaid
flowchart LR
    R["Request"] --> C{"In cache?"}
    C -->|"Hit"| H["Return cached object"]
    C -->|"Miss"| D["Load from DB or API"]
    D --> S["Store in cache with expiration"]
    S --> H
```

### 🎯 Why Do We Need It?

It gives you:

1. **Speed.** Reading an object from memory takes nanoseconds. A database call takes milliseconds, which is thousands of times slower.
2. **Less load on shared systems.** If 1,000 requests a second all need the country list, the database answers once a minute instead of 1,000 times a second.
3. **Resilience to slow dependencies.** A slow third-party API hurts only the first caller; the rest are served from the cache.
4. **No extra infrastructure.** No Redis server, no network, no serialization. It is just an object in RAM.

Without it, you would repeat the same expensive work on every request, pay for a bigger database, and give users slower pages.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a sticky note on your monitor.** You look up the Wi-Fi password once in the IT portal and write it on a sticky note. Next time you just glance at the note. The note is fast, but it is only on **your** monitor (other desks don't see it), and if the password changes, the note is wrong until you replace it (expiration and invalidation).

**Real project view:** an e-commerce API caches product categories, feature flags, tax rates and the result of "get product by id" for 1–10 minutes. The cache is used through a small service class so controllers don't know about caching at all.

What goes wrong if done the other way:
- **No caching at all:** the same queries run thousands of times; the database CPU climbs and pages get slow under load.
- **Caching with no expiration:** data never refreshes, and the cache grows forever until the process runs out of memory.
- **Running several servers behind a load balancer:** each server has its own `IMemoryCache`. Server A may show the old price while server B shows the new one. For shared data across servers you need a distributed cache (next note).

### 💻 Code Examples

**Simplest example: a console app with the cache.**

```csharp
using Microsoft.Extensions.Caching.Memory;

var cache = new MemoryCache(new MemoryCacheOptions());

cache.Set("greeting", "Hello from cache", TimeSpan.FromMinutes(5));

if (cache.TryGetValue("greeting", out string? text))
    Console.WriteLine(text);
// Output: Hello from cache

Console.WriteLine(cache.Get<string>("missing") ?? "not found");
// Output: not found
```

**Fuller version: cache-aside in an ASP.NET Core service.**

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMemoryCache();                       // 1. register IMemoryCache (singleton)
builder.Services.AddScoped<IProductService, ProductService>();
var app = builder.Build();

app.MapGet("/products/{id:int}", async (int id, IProductService svc) =>
    await svc.GetAsync(id) is { } p ? Results.Ok(p) : Results.NotFound());

app.Run();

public record Product(int Id, string Name, decimal Price);

public interface IProductService { Task<Product?> GetAsync(int id); }

public class ProductService(IMemoryCache cache, ILogger<ProductService> log) : IProductService
{
    public async Task<Product?> GetAsync(int id)
    {
        return await cache.GetOrCreateAsync($"product:{id}", async entry =>   // 2. key per product
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);  // 3. always expire
            log.LogInformation("Cache miss for product {Id}", id);
            await Task.Delay(200);                                            // 4. pretend DB call
            return new Product(id, $"Product {id}", 9.99m);
        });
    }
}
// First call  GET /products/42 -> log: Cache miss for product 42 (about 200 ms)
// Second call GET /products/42 -> no log, answered from memory (under 1 ms)
```

Step by step:
1. `AddMemoryCache()` registers one `MemoryCache` instance for the whole app.
2. The key includes the id so each product has its own entry. A good key is **unique and predictable**, e.g. `"product:42"`.
3. `GetOrCreateAsync` looks up the key. On a hit it returns the value and **does not run** the lambda.
4. On a miss it runs the lambda (the **factory**), stores the returned value with the options you set on `entry`, and returns it.

**Writing and reading explicitly (when you need more control):**

```csharp
if (!cache.TryGetValue("rates", out Dictionary<string, decimal>? rates))
{
    rates = await LoadRatesFromApiAsync();
    cache.Set("rates", rates, new MemoryCacheEntryOptions
    {
        AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
    });
}
Console.WriteLine(rates!["EUR"]);
// Output: 0.92
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `services.AddMemoryCache()` | Registers `IMemoryCache` as a singleton. Optional lambda sets `MemoryCacheOptions`. |
| ⭐ `TryGetValue(key, out value)` | Looks up the key. Returns `true` and the value on a hit, `false` on a miss. |
| `Get<T>(key)` | Returns the value or `default` (null) on a miss. |
| ⭐ `Set(key, value, options)` | Stores (or overwrites) a value. Overloads accept a `TimeSpan`, a `DateTimeOffset` or full options. |
| ⭐ `GetOrCreate` / `GetOrCreateAsync(key, factory)` | Cache-aside in one call: returns the cached value or runs the factory and caches its result. |
| `Remove(key)` | Deletes an entry right now. |
| `CreateEntry(key)` | Low-level: creates an entry; it is committed when you `Dispose` it. `Set` uses this internally. |
| `MemoryCache.Compact(0.25)` | Removes about 25% of entries now (lowest priority, then soonest to expire). Only on the concrete `MemoryCache` class. |
| `MemoryCache.GetCurrentStatistics()` | Hits, misses, entry count and size (.NET 7+). Needs `TrackStatistics = true` in options. |

**Real-life comparison:** `TryGetValue` is "look at the sticky note"; `Set` is "write a new sticky note"; `GetOrCreateAsync` is "look at the note, and if it isn't there, go find the answer and write it down".

### 🏢 Where It's Used in Real Projects

**1. Caching reference data that rarely changes** (countries, currencies, categories):

```csharp
public class CountryService(IMemoryCache cache, AppDbContext db)
{
    public Task<List<Country>?> GetAllAsync() =>
        cache.GetOrCreateAsync("countries:all", entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1);
            return db.Countries.AsNoTracking().OrderBy(c => c.Name).ToListAsync();
        });
}
```

**2. Caching a token from an identity provider** until just before it expires:

```csharp
public async Task<string> GetAccessTokenAsync()
{
    return (await cache.GetOrCreateAsync("idp:token", async entry =>
    {
        var token = await _idp.RequestTokenAsync();               // e.g. expires in 3600 s
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(token.ExpiresIn - 60);
        return token.AccessToken;                                 // refresh 1 minute early
    }))!;
}
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| One server, or data that may differ slightly per server for a few minutes | ⭐ `IMemoryCache` |
| Several servers must see the same cached value, or cache must survive restarts | `IDistributedCache` (Redis), see [the next note](02-Distributed-Caching-and-HybridCache.md) |
| Want both: fast local copy **and** shared copy, plus stampede protection | `HybridCache`, see [the next note](02-Distributed-Caching-and-HybridCache.md#3-hybridcache) |
| Cache the whole HTTP response, not just data | Output caching, see [note 03](03-Response-Caching-Output-Caching-and-Compression.md) |

### 🔑 Key Takeaway

`IMemoryCache` = a fast, per-process dictionary with expiration. Register with `AddMemoryCache()`, use `GetOrCreateAsync`, and always set an expiration.

**Memory hook:** "Memory cache is **my** cache": fast, but only **my** server sees it.

---

## 2. Expiration, Priority and Size Limits

### 🧭 In a Nutshell

A cache must decide **when** an entry is too old (expiration) and **what** to throw away when memory is tight (eviction). `MemoryCacheEntryOptions` controls both:

| Option | Meaning |
|---|---|
| ⭐ **Absolute expiration** | "Remove this entry at a fixed time" (e.g. 10 minutes after it was added), no matter how often it is read. |
| ⭐ **Sliding expiration** | "Remove this entry if nobody has read it for X time." Every read resets the timer. |
| **Priority** | When the cache must shrink, `Low` entries go first, `NeverRemove` entries are never removed by compaction. |
| **Size** | A number **you** choose for each entry (e.g. 1 per entry, or approximate bytes). Only matters if the cache has a `SizeLimit`. |

### 🎯 Why Do We Need It?

Expiration gives you **fresh enough** data automatically: you decide how stale data may be (5 seconds for stock prices, 1 hour for country lists) and the cache refreshes itself. Size limits give you **predictable memory**: the cache can never grow past the budget you set, so a burst of unique keys can't crash the process.

Without them, cached data becomes wrong over time, and a cache keyed by user input (search terms, ids) can quietly grow until the server runs out of memory.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a fridge.**
- **Absolute expiration** is the **"use by" date** on milk: it goes off on that day even if you drink from it daily.
- **Sliding expiration** is **leftovers**: you keep them while you keep eating them; if nobody touches them for 3 days, out they go.
- **Size limit** is the **fridge's shelf space**: when it is full, something has to leave.
- **Priority** is **what you throw out first**: old sauces (`Low`) before the birthday cake (`High`).

**Real project view:** a team uses sliding expiration for user session-like data (keep it while the user is active) but **combines** it with an absolute expiration so a very active user still gets fresh data every hour. A multi-tenant API sets `SizeLimit = 10_000` and `Size = 1` per entry so the cache holds at most 10,000 items.

What goes wrong if done the other way:
- **Sliding only, on popular keys:** an entry that is read every second never expires, so it never refreshes. Users see data that is days old.
- **No size limit with user-driven keys:** a crawler hits `/search?q=random-text-1`, `...-2`, `...-3`, each creating a new entry. Memory climbs until the pod is killed (out of memory).

### 💻 Code Examples

**Simplest example: absolute vs sliding expiration.**

```csharp
using Microsoft.Extensions.Caching.Memory;

var cache = new MemoryCache(new MemoryCacheOptions());

cache.Set("absolute", "A", new MemoryCacheEntryOptions
{
    AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(2)   // gone 2 s after Set
});

cache.Set("sliding", "S", new MemoryCacheEntryOptions
{
    SlidingExpiration = TimeSpan.FromSeconds(2)                 // gone after 2 s of no reads
});

for (int i = 0; i < 3; i++)
{
    await Task.Delay(1000);
    Console.WriteLine($"{i + 1}s absolute={cache.Get("absolute") ?? "-"} sliding={cache.Get("sliding") ?? "-"}");
}
// Output:
// 1s absolute=A sliding=S
// 2s absolute=- sliding=S     (absolute expired; sliding was read at 1s, timer reset)
// 3s absolute=- sliding=S     (still being read every second, so it stays)
```

**Fuller version: combining expirations, priority and a size limit.**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMemoryCache(o =>
{
    o.SizeLimit = 1_000;                                  // 1. total "units" allowed
    o.TrackStatistics = true;                             // 2. enable hit/miss stats
});

var app = builder.Build();

app.MapGet("/search", (string q, IMemoryCache cache) =>
{
    var result = cache.GetOrCreate($"search:{q.ToLowerInvariant()}", entry =>
    {
        entry.Size = 1;                                   // 3. REQUIRED when SizeLimit is set
        entry.SlidingExpiration = TimeSpan.FromMinutes(2);           // 4. drop if unused
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30); // 5. hard cap
        entry.Priority = CacheItemPriority.Low;           // 6. evict these first
        return $"Results for {q}";
    });
    return Results.Ok(result);
});

app.MapGet("/cache-stats", (IMemoryCache cache) =>
{
    var s = ((MemoryCache)cache).GetCurrentStatistics();
    return new { s?.CurrentEntryCount, s?.TotalHits, s?.TotalMisses, s?.CurrentEstimatedSize };
});
// Output (GET /cache-stats after a few searches):
// {"currentEntryCount":3,"totalHits":5,"totalMisses":3,"currentEstimatedSize":3}

app.Run();
```

Step by step:
1. `SizeLimit` has **no unit**. It is just a number; you decide what one unit means.
2. `TrackStatistics` turns on counters you can read with `GetCurrentStatistics()`.
3. Once `SizeLimit` is set, **every** entry must have a `Size`, otherwise `Set` throws `InvalidOperationException`.
4. Sliding expiration removes searches nobody repeats.
5. The absolute cap makes sure even a popular search refreshes every 30 minutes.
6. When the cache is full, new entries are **not added** and a background compaction removes low-priority, soon-to-expire entries first.

**How expiration actually happens (state trace):**

| Time | Event | What the cache does |
|---|---|---|
| 0:00 | `Set("x", ..., 1 min)` | Stores entry with expiry 0:01 |
| 0:01:10 | Nobody touches the cache | Nothing yet. Expiration is **lazy**: there is no timer per entry. |
| 0:01:30 | `Get("x")` | Sees the entry is expired, removes it, returns null |
| or ~0:02 | Any cache access after `ExpirationScanFrequency` (default 1 min) | Scans and removes all expired entries in the background |

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AbsoluteExpirationRelativeToNow` | Expire after this `TimeSpan` from now. Most common choice. |
| `AbsoluteExpiration` | Expire at this exact `DateTimeOffset` (e.g. midnight). |
| ⭐ `SlidingExpiration` | Expire if not read for this `TimeSpan`. Each read resets the timer. |
| `Priority` | `Low`, `Normal` (default), `High`, `NeverRemove`. Order of removal during compaction. |
| `Size` | Cost of this entry in your chosen unit. Required when `SizeLimit` is set. |
| `MemoryCacheOptions.SizeLimit` | Maximum total `Size` of all entries. `null` (default) = no limit. |
| `MemoryCacheOptions.CompactionPercentage` | How much to remove when the limit is hit (default 0.05 = 5%). |
| `MemoryCacheOptions.ExpirationScanFrequency` | Minimum time between background scans for expired entries (default 1 minute). |
| `SetAbsoluteExpiration(...)`, `SetSlidingExpiration(...)`, `SetSize(...)`, `SetPriority(...)` | Fluent helper versions of the properties above. |

### 🏢 Where It's Used in Real Projects

**1. Daily data that should refresh at midnight** (e.g. a "deal of the day"):

```csharp
var midnight = DateTimeOffset.Now.Date.AddDays(1);
cache.Set("deal-of-the-day", deal, new MemoryCacheEntryOptions { AbsoluteExpiration = midnight });
```

**2. A shared size budget configured from appsettings** so ops can tune it without a code change:

```csharp
builder.Services.AddMemoryCache(o =>
    o.SizeLimit = builder.Configuration.GetValue<long>("Cache:MaxEntries", 5_000));
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does the data change on a known schedule?"] -->|"Yes"| B["AbsoluteExpiration at that time"]
    A -->|"No"| C{"Is it read very often by many users?"}
    C -->|"Yes"| D["AbsoluteExpirationRelativeToNow (e.g. 5 min)"]
    C -->|"No, only some keys are popular"| E["SlidingExpiration + an absolute cap"]
    E --> F{"Can the number of keys grow without limit?"}
    D --> F
    F -->|"Yes"| G["Set SizeLimit and Size on every entry"]
    F -->|"No"| H["No size limit needed"]
```

### 🔑 Key Takeaway

Absolute = fixed deadline; sliding = expire when unused. Combine sliding with an absolute cap, and set `SizeLimit` when keys come from user input.

**Rule of thumb:** "**Sliding** alone never **dies** if it's popular, so always add an **absolute** cap."

---

## 3. Invalidation, Change Tokens and Eviction Callbacks

### 🧭 In a Nutshell

- **Invalidation** means removing a cached entry **because the real data changed**, instead of waiting for it to expire. The simplest way is `cache.Remove(key)` right after you update the database.
- A ⭐ **change token** (`IChangeToken`) is a small object that can signal "something changed". If you attach a token to entries, then when the token fires, **all** those entries expire together. This gives you **group invalidation** (e.g. "remove everything about tenant 7").
- An **eviction callback** (`PostEvictionCallbacks`) is a method the cache calls **after** an entry is removed, with the reason (expired, removed, replaced, capacity, token expired). Useful for logging and for disposing cached resources.

### 🎯 Why Do We Need It?

It gives you **fresh data right after writes** without making expiration very short. You can cache for an hour and still show a price change instantly, because the update code removes the old entry. Change tokens give you a clean way to clear **related** entries without tracking every key, and callbacks let you **observe** your cache (why are entries leaving?).

Without invalidation, you must choose between long expirations (users see stale data after edits) and short expirations (the cache helps much less).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant menu board.**
- `Remove(key)` is **wiping one dish off the board** when the kitchen runs out.
- A **change token** is the **"new menu" switch**: flip it and every dish on the board linked to the old menu disappears at once.
- An **eviction callback** is the waiter **writing in the log** "removed lasagne at 8 pm, reason: sold out".

**Real project view:** an admin panel edits product prices. The `UpdatePrice` method writes to the database and then calls `cache.Remove($"product:{id}")`. A multi-tenant app links each tenant's entries to one `CancellationTokenSource`; when tenant settings change, one `Cancel()` clears all of that tenant's cached data.

What goes wrong if done the other way:
- **Forgetting to invalidate on update:** the admin saves the new price, refreshes the page, and still sees the old one. Users file bugs saying "saving doesn't work".
- **Invalidating on only one server:** with several servers, `Remove` clears only the local copy. The other servers keep the old value until it expires. You need a distributed cache or a message (e.g. Redis pub/sub) to tell the other servers. See [the next note](02-Distributed-Caching-and-HybridCache.md).

### 💻 Code Examples

**Simplest example: remove on update.**

```csharp
public async Task UpdatePriceAsync(int id, decimal price)
{
    await _db.Products.Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, price));

    _cache.Remove($"product:{id}");     // next read will reload the fresh value
}
```

**Fuller version: group invalidation with a change token, plus an eviction callback.**

```csharp
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Primitives;
using System.Collections.Concurrent;

var cache = new MemoryCache(new MemoryCacheOptions());
var tenantTokens = new ConcurrentDictionary<int, CancellationTokenSource>();

CancellationTokenSource TokenFor(int tenantId) =>
    tenantTokens.GetOrAdd(tenantId, _ => new CancellationTokenSource());   // 1. one source per tenant

void CacheForTenant(int tenantId, string key, object value)
{
    var options = new MemoryCacheEntryOptions()
        .SetAbsoluteExpiration(TimeSpan.FromMinutes(30))
        .AddExpirationToken(new CancellationChangeToken(TokenFor(tenantId).Token))  // 2. link entry
        .RegisterPostEvictionCallback((k, v, reason, state) =>
            Console.WriteLine($"Evicted {k}: {reason}"));                           // 3. observe

    cache.Set($"t{tenantId}:{key}", value, options);
}

void ClearTenant(int tenantId)
{
    if (tenantTokens.TryRemove(tenantId, out var cts))
    {
        cts.Cancel();                                                    // 4. fire the token
        cts.Dispose();
    }
}

CacheForTenant(7, "settings", "dark-mode");
CacheForTenant(7, "menu", "items...");
CacheForTenant(8, "settings", "light-mode");

ClearTenant(7);
await Task.Delay(100);   // callbacks run on a background thread

Console.WriteLine(cache.Get("t7:settings") ?? "-");
Console.WriteLine(cache.Get("t8:settings") ?? "-");
// Output:
// Evicted t7:settings: TokenExpired
// Evicted t7:menu: TokenExpired
// -
// light-mode
```

Step by step:
1. Each tenant gets its own `CancellationTokenSource` (a .NET object that can signal cancellation).
2. `CancellationChangeToken` wraps its token as an `IChangeToken`, and every tenant-7 entry is linked to it.
3. The callback prints the key and the `EvictionReason` whenever an entry leaves.
4. `Cancel()` fires the token, so every linked entry expires at once. Tenant 8 is untouched.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `Remove(key)` | Deletes one entry immediately. |
| ⭐ `AddExpirationToken(IChangeToken)` / `ExpirationTokens` | Links an entry to a token; when it fires, the entry expires. |
| `CancellationChangeToken(token)` | Turns a `CancellationToken` into an `IChangeToken`. Cancel the source to expire linked entries. |
| `IFileProvider.Watch(path)` | Returns a change token that fires when a file changes. Good for caching file content. |
| `RegisterPostEvictionCallback(callback)` | Runs your method after an entry is removed. |
| `EvictionReason` | Why it left: `Removed`, `Replaced`, `Expired`, `TokenExpired`, `Capacity`. |

**State trace for `ClearTenant(7)`:**

| Step | t7:settings | t7:menu | t8:settings |
|---|---|---|---|
| After the three `Set` calls | cached | cached | cached |
| `cts.Cancel()` for tenant 7 | expired | expired | cached |
| Next access / callbacks run | removed (`TokenExpired`) | removed (`TokenExpired`) | cached |

### 🏢 Where It's Used in Real Projects

**1. Caching a file and reloading it when it changes** (e.g. email templates on disk):

```csharp
public string GetTemplate(string name) =>
    _cache.GetOrCreate($"tpl:{name}", entry =>
    {
        entry.AddExpirationToken(_env.ContentRootFileProvider.Watch($"Templates/{name}.html"));
        return File.ReadAllText(Path.Combine(_env.ContentRootPath, "Templates", $"{name}.html"));
    })!;
```

**2. Logging why entries leave**, to tune `SizeLimit` (lots of `Capacity` evictions means the limit is too small):

```csharp
entry.RegisterPostEvictionCallback((key, _, reason, _) =>
    _logger.LogDebug("Cache entry {Key} evicted: {Reason}", key, reason));
```

### 🔑 Key Takeaway

Remove the key when you update the data; use a change token to clear a whole group; use eviction callbacks to log or clean up. In-memory invalidation only affects **this** server.

**Memory hook:** "**Write, then wipe**": every update path should remove the cached copy.

---

## Common Mistakes and Gotchas

### IMemoryCache Basics

- Mutating a cached object. The cache stores a **reference**, so changing the object changes it for every request. Cache immutable objects (records) or copy before editing.

```csharp
// ❌ Changes the cached object for everyone
var p = cache.Get<Product>("product:1")!; p.Price = 0;

// ✅ Cache immutable records and create a modified copy
var p2 = cache.Get<ProductRecord>("product:1")! with { Price = 0 };
```

- Expecting `GetOrCreateAsync` to run the factory only once under load. It does **not** lock: 100 simultaneous misses can run the factory 100 times (a **cache stampede**). Use `HybridCache` (which protects against this) or your own `SemaphoreSlim`.
- Using `new MemoryCache(...)` inside a service. Each instance is a separate cache. Inject the shared `IMemoryCache` instead.
- Using vague keys such as `"data"` in two places. Prefix keys: `"product:42"`, `"user:7:orders"`.

### Expiration, Priority and Size Limits

- Caching with no expiration at all. Entries stay until the process restarts or memory pressure removes them.
- Setting `SizeLimit` but forgetting `Size` on an entry: `InvalidOperationException` at runtime.

```csharp
// ❌ Throws when SizeLimit is configured
cache.Set("k", value, TimeSpan.FromMinutes(1));

// ✅ Every entry declares its size
cache.Set("k", value, new MemoryCacheEntryOptions().SetSize(1).SetAbsoluteExpiration(TimeSpan.FromMinutes(1)));
```

- Thinking `SizeLimit` is in bytes. It has no unit; the cache trusts whatever `Size` numbers you give.
- Relying on sliding expiration alone for popular data: it may never refresh.

### Invalidation, Change Tokens and Eviction Callbacks

- Updating the database but forgetting to call `Remove` in one of the update paths (e.g. a bulk import job).
- Expecting `Remove` on server A to clear server B. It doesn't. Use a distributed cache or a broadcast message.
- Doing heavy work inside eviction callbacks. They run on a thread-pool thread; keep them short.

---

## Try It Yourself

1. **(Easy)** In a console app, cache the current time under key `"now"` with a 3-second absolute expiration. Print the cached value every second for 5 seconds and see when it changes.
2. **(Easy)** Create a cache with `SizeLimit = 2`. Add three entries, each with `Size = 1`. Which ones are in the cache afterwards?
3. **(Medium)** Write a `WeatherService` with `GetAsync(string city)` that caches results for 10 minutes and a `Refresh(string city)` method that invalidates one city.

### Answers

1.
```csharp
using Microsoft.Extensions.Caching.Memory;

var cache = new MemoryCache(new MemoryCacheOptions());
for (int i = 0; i < 5; i++)
{
    var now = cache.GetOrCreate("now", e =>
    {
        e.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(3);
        return DateTime.Now.ToString("HH:mm:ss");
    });
    Console.WriteLine(now);
    await Task.Delay(1000);
}
// Output (example):
// 10:00:00
// 10:00:00
// 10:00:00
// 10:00:03   <- the entry expired and was recreated
// 10:00:03
```

2. Only the **first two**. When the third `Set` would exceed `SizeLimit`, the cache **does not add** it and starts a background compaction. Reading `c` returns null.

```csharp
var cache = new MemoryCache(new MemoryCacheOptions { SizeLimit = 2 });
cache.Set("a", 1, new MemoryCacheEntryOptions { Size = 1 });
cache.Set("b", 2, new MemoryCacheEntryOptions { Size = 1 });
cache.Set("c", 3, new MemoryCacheEntryOptions { Size = 1 });
Console.WriteLine($"{cache.Get("a")} {cache.Get("b")} {cache.Get("c") ?? "null"}");
// Output: 1 2 null
```

3.
```csharp
public class WeatherService(IMemoryCache cache, IWeatherApi api)
{
    private static string Key(string city) => $"weather:{city.ToLowerInvariant()}";

    public Task<Forecast?> GetAsync(string city) =>
        cache.GetOrCreateAsync(Key(city), e =>
        {
            e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
            return api.GetForecastAsync(city);
        });

    public void Refresh(string city) => cache.Remove(Key(city));
}
```

---

## Interview Questions

### Q1. What is IMemoryCache and how do you use it in ASP.NET Core? ⭐

> **Answer:** `IMemoryCache` is an in-process key/value cache that stores .NET objects in the app's memory. Register it with `builder.Services.AddMemoryCache()`, inject `IMemoryCache`, and use `GetOrCreateAsync` (or `TryGetValue` + `Set`) to implement cache-aside. It is registered as a singleton.

---

### Q2. What is the difference between absolute and sliding expiration? ⭐

> **Answer:** **Absolute** expiration removes the entry at a fixed time, however often it is read. **Sliding** expiration removes it only if it hasn't been read for the given period; each read resets the timer. Combine them so popular entries still refresh.

| | Absolute | Sliding |
|---|---|---|
| Timer resets on read | No | Yes |
| Popular key ever refreshes | Yes | Not without an absolute cap |
| Typical use | Reference data, prices | Rarely used, per-user data |

---

### Q3. What are the limitations of in-memory caching in a web farm? ⭐

> **Answer:** Each server has its **own** cache, so servers can return different values, invalidation on one server doesn't reach the others, and all data is lost on restart or redeploy. It also uses the app's own memory. For shared data use `IDistributedCache` (e.g. Redis) or `HybridCache`.

---

### Q4. Is IMemoryCache thread-safe?

> **Answer:** Yes, reads and writes are thread-safe. But `GetOrCreate`/`GetOrCreateAsync` are **not atomic**: several threads that miss at the same time can all run the factory. And the cached **objects** themselves are not made thread-safe; if you mutate them, you need your own locking (or better, cache immutable objects).

---

### Q5. What is a cache stampede and how do you prevent it?

> **Answer:** When a popular entry expires, many requests miss at the same moment and all hit the database together. Prevent it with a lock per key (`SemaphoreSlim`), with `HybridCache` (built-in protection), by refreshing entries early in the background, or by adding random jitter to expirations so keys don't all expire at once.

---

### Q6. What does SizeLimit do and what unit is it in?

> **Answer:** `SizeLimit` caps the total of all entries' `Size` values. It has **no unit**; you decide (count, approximate bytes, etc.). When it is set, every entry must specify `Size` or `Set` throws. When the limit would be exceeded, new entries are not added and compaction removes low-priority entries.

---

### Q7. How does the cache decide what to remove under pressure?

> **Answer:** Compaction removes expired entries first, then by **priority** (`Low` before `Normal` before `High`; `NeverRemove` is never compacted), and within the same priority, the entries least recently used or soonest to expire. You can trigger it manually with `MemoryCache.Compact(percentage)`.

---

### Q8. When does an expired entry actually get removed?

> **Answer:** Expiration is **lazy**. There is no timer per entry. An expired entry is removed when someone reads it, or during a background scan that runs on cache activity at most every `ExpirationScanFrequency` (default 1 minute). This is why eviction callbacks may run some time after the expiry moment.

---

### Q9. How do you invalidate many related cache entries at once?

> **Answer:** Link the entries to the same **change token**, e.g. a `CancellationChangeToken` from one `CancellationTokenSource`. Calling `Cancel()` expires every linked entry. Alternatives: keep a list of keys per group, or use `HybridCache` tags (`RemoveByTagAsync`).

---

### Q10. What is a PostEvictionCallback used for?

> **Answer:** It is a method the cache calls after an entry is removed, with the key, value and `EvictionReason`. Typical uses: logging/metrics to tune the cache, disposing a cached `IDisposable` object, or reloading data in the background.

---

### Q11. What should you cache, and what should you not cache?

> **Answer:** Cache data that is **read often, changes rarely, and is expensive** to get (reference data, computed results, remote API answers). Avoid caching data that must always be exact (account balances during a transfer), highly personal data without per-user keys, and huge objects that crowd out everything else.

---

### Q12. Why is mutating a cached object dangerous?

> **Answer:** `IMemoryCache` stores a **reference**, not a copy. If one request changes the object, every other request sees the change, and two threads may change it at the same time. Cache immutable types (records, read-only collections) or clone before modifying.

---

Next: [Distributed Caching and HybridCache](02-Distributed-Caching-and-HybridCache.md)

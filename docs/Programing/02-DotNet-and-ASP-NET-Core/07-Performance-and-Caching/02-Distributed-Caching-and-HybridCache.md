# Distributed Caching and HybridCache

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. IDistributedCache](#1-idistributedcache)
- [2. Redis as a Distributed Cache](#2-redis-as-a-distributed-cache)
- [3. HybridCache](#3-hybridcache)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

As soon as your app runs on more than one server (several containers behind a load balancer, or an app service scaled out to 4 instances), an in-memory cache stops being enough. Each server has its own copy, they disagree with each other, and every deploy throws the cache away. A **distributed cache** is a cache that lives **outside** your app, in a shared service such as Redis, so every server reads and writes the same data and the cache survives restarts. .NET gives you one interface for this, `IDistributedCache`, and since .NET 9 a smarter library, **`HybridCache`**, that combines a fast local memory cache with a shared distributed cache and solves the classic problems for you.

This note covers:
- **IDistributedCache**: the common interface, its byte-array API, and the built-in implementations.
- **Redis as a distributed cache**: wiring up `AddStackExchangeRedisCache`, storing objects as JSON, and what it costs.
- **HybridCache**: two-level (L1 memory + L2 distributed) caching, stampede protection, tags, and when to choose it.

**Summary to remember:** `IDistributedCache` = a **shared** cache reached over the network, storing **bytes**. Redis is the usual backend. `HybridCache` = `IMemoryCache` speed **plus** distributed sharing **plus** stampede protection in one `GetOrCreateAsync` call. For new code on .NET 9+, start with `HybridCache`.

**Before you read this:** [In-Memory Caching with IMemoryCache](01-In-Memory-Caching-IMemoryCache.md). Redis itself (data types, eviction policies, persistence, clustering) is covered in [05-Databases/07-NoSQL-and-Redis](../../05-Databases/07-NoSQL-and-Redis/README.md). Caching strategies and invalidation theory are in [07-Architecture/06-System-Design/01-Concepts](../../07-Architecture/06-System-Design/01-Concepts/README.md).

---

## 1. IDistributedCache

### 🧭 In a Nutshell

- ⭐ **`IDistributedCache`** is an interface in `Microsoft.Extensions.Caching.Abstractions` for a cache **shared by many app instances**.
- Its API stores **`byte[]`** values under string keys: `GetAsync`, `SetAsync`, `RefreshAsync`, `RemoveAsync`. Helper extensions `GetStringAsync` / `SetStringAsync` work with strings.
- Because values travel over the network, you must **serialize** objects (turn them into bytes, usually JSON) before storing and **deserialize** them when reading.
- You choose the storage by registering one implementation:

| Registration | Where data lives | Real distributed? |
|---|---|---|
| `AddDistributedMemoryCache()` | In this process's memory | ❌ No. For dev/tests only. |
| ⭐ `AddStackExchangeRedisCache(...)` | Redis server | ✅ Yes, the most common choice |
| `AddDistributedSqlServerCache(...)` | A SQL Server table | ✅ Yes, slower than Redis |
| Others (NCache, Cosmos DB, Postgres packages) | Their own stores | ✅ Yes |

```mermaid
flowchart LR
    LB["Load balancer"] --> A["App instance 1"]
    LB --> B["App instance 2"]
    LB --> C["App instance 3"]
    A --> R[("Shared cache (Redis)")]
    B --> R
    C --> R
    R -.->|"miss"| DB[("Database")]
```

### 🎯 Why Do We Need It?

It gives you:

1. **One truth for all servers.** Every instance sees the same cached value, and one `RemoveAsync` invalidates it for everybody.
2. **Survives deploys and restarts.** The cache lives in Redis, not in your process, so a new deploy starts "warm".
3. **Shared state for scaled-out apps.** ASP.NET Core **session** state and some data protection or rate-limit scenarios use it so a user can hit any server.
4. **Swap storage without code changes.** Your services depend only on the interface; dev uses memory, production uses Redis.

Without it, scaled-out apps show inconsistent data, every server hammers the database separately, and every deploy causes a burst of cache misses.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a shared office whiteboard vs personal sticky notes.** `IMemoryCache` is a sticky note on your own desk. `IDistributedCache` is the **whiteboard in the corridor**: everyone reads and writes the same board, it stays there when you go home, but you have to **walk to it** (network call), and you can only write **text** on it (serialized bytes), not leave real objects there.

**Real project view:** an API runs as 6 pods in Kubernetes. Product details are cached in Azure Cache for Redis for 10 minutes. Local development uses `AddDistributedMemoryCache()` so developers don't need Redis installed.

What goes wrong if done the other way:
- **Using `AddDistributedMemoryCache` in production** with several pods: it compiles and looks fine, but each pod has its own cache, exactly like `IMemoryCache`.
- **Treating the distributed cache as free:** each call is a network round trip (often 0.5–2 ms). Calling it 50 times in a loop per request adds real latency.
- **Not handling cache outages:** if Redis is down and every call throws, your whole site goes down with it. A cache should make things faster, not become a single point of failure.

### 💻 Code Examples

**Simplest example: strings in a distributed cache.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedMemoryCache();     // dev-only implementation, same interface
var app = builder.Build();

app.MapGet("/hello", async (IDistributedCache cache) =>
{
    var value = await cache.GetStringAsync("hello");
    if (value is null)
    {
        value = $"Created at {DateTime.Now:HH:mm:ss}";
        await cache.SetStringAsync("hello", value, new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(30)
        });
    }
    return value;
});
// Output (first call):  Created at 10:00:00
// Output (within 30 s): Created at 10:00:00

app.Run();
```

**Fuller version: a typed wrapper that serializes objects as JSON.**

```csharp
using System.Text.Json;
using Microsoft.Extensions.Caching.Distributed;

public static class DistributedCacheExtensions
{
    public static async Task<T?> GetOrSetAsync<T>(
        this IDistributedCache cache, string key, Func<Task<T>> factory,
        TimeSpan ttl, CancellationToken ct = default)
    {
        var bytes = await cache.GetAsync(key, ct);                       // 1. network call
        if (bytes is not null)
            return JsonSerializer.Deserialize<T>(bytes);                 // 2. hit: bytes -> object

        var value = await factory();                                     // 3. miss: load
        await cache.SetAsync(key, JsonSerializer.SerializeToUtf8Bytes(value),  // 4. object -> bytes
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = ttl }, ct);
        return value;
    }
}

// Usage in a service
public class ProductService(IDistributedCache cache, AppDbContext db)
{
    public Task<ProductDto?> GetAsync(int id, CancellationToken ct) =>
        cache.GetOrSetAsync($"product:{id}",
            () => db.Products.Where(p => p.Id == id)
                    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
                    .FirstOrDefaultAsync(ct),
            TimeSpan.FromMinutes(10), ct);
}
```

Step by step:
1. `GetAsync` asks the cache server for the bytes under the key.
2. On a hit, `JsonSerializer.Deserialize` rebuilds a **new** object from the bytes (a copy, unlike `IMemoryCache`).
3. On a miss, the factory loads from the database.
4. The result is serialized to UTF-8 JSON bytes and stored with an expiration.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `GetAsync(key)` | Returns the stored `byte[]`, or `null` on a miss. Also resets a sliding expiration. |
| ⭐ `SetAsync(key, bytes, options)` | Stores bytes with expiration options. Overwrites existing values. |
| `RefreshAsync(key)` | Resets the sliding expiration timer without reading the value. |
| ⭐ `RemoveAsync(key)` | Deletes the entry for **all** app instances. |
| `GetStringAsync` / `SetStringAsync` | Extension helpers that convert strings to/from UTF-8 bytes. |
| `DistributedCacheEntryOptions` | `AbsoluteExpiration`, `AbsoluteExpirationRelativeToNow`, `SlidingExpiration`. No size or priority (the server handles memory). |
| `AddDistributedMemoryCache()` | In-process implementation for development and tests. |
| `AddDistributedSqlServerCache(o => ...)` | SQL Server implementation (needs a table created with `dotnet sql-cache create`). |

**Compared with `IMemoryCache`:**

| | `IMemoryCache` | `IDistributedCache` |
|---|---|---|
| Stores | Live objects (references) | `byte[]` (you serialize) |
| Location | Inside this process | External server |
| Speed | Nanoseconds | About 1 ms (network) |
| Shared across servers | ❌ | ✅ |
| Survives restart | ❌ | ✅ |
| Size limit / priority | ✅ | Handled by the cache server |

### 🏢 Where It's Used in Real Projects

**1. Session state in a scaled-out app** (session data is stored through `IDistributedCache`):

```csharp
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = builder.Configuration.GetConnectionString("Redis"));
builder.Services.AddSession(o => o.IdleTimeout = TimeSpan.FromMinutes(20));
// ...
app.UseSession();
app.MapGet("/visit", (HttpContext ctx) =>
{
    var n = (ctx.Session.GetInt32("visits") ?? 0) + 1;
    ctx.Session.SetInt32("visits", n);
    return $"Visits: {n}";       // same count whichever server answers
});
```

**2. Different implementations per environment**:

```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddDistributedMemoryCache();
else
    builder.Services.AddStackExchangeRedisCache(o =>
        o.Configuration = builder.Configuration.GetConnectionString("Redis"));
```

### 🔑 Key Takeaway

`IDistributedCache` is a shared, byte-based cache behind one interface. Serialize your objects, expect a network hop, and use Redis (not `AddDistributedMemoryCache`) in production.

**Memory hook:** "**Distributed** = the **corridor whiteboard**: everyone sees it, but you pay the walk (network) and write only text (bytes)."

---

## 2. Redis as a Distributed Cache

### 🧭 In a Nutshell

- ⭐ **Redis** is a very fast in-memory key/value server. It is the most common backend for `IDistributedCache` in .NET.
- The package `Microsoft.Extensions.Caching.StackExchangeRedis` provides `AddStackExchangeRedisCache`, built on the **StackExchange.Redis** client library.
- You give it a **connection string** (host, port, password, SSL) and an optional **`InstanceName`**, a prefix added to every key so several apps can share one Redis without key clashes.
- In the cloud you typically use a managed service: **Azure Cache for Redis / Azure Managed Redis**, **AWS ElastiCache**, or a Redis container for local dev.

This note only covers **using** Redis from ASP.NET Core. How Redis stores data, its data types, eviction policies and persistence are in [05-Databases/07-NoSQL-and-Redis](../../05-Databases/07-NoSQL-and-Redis/README.md).

### 🎯 Why Do We Need It?

Redis gives you a shared cache that is **fast enough** (sub-millisecond on the server, about 1 ms with the network), **scales** to millions of keys, and handles expiration and memory limits **on the server**. Plugging it in through `IDistributedCache` means your code doesn't change when you move from a local container to a managed cloud instance.

Without a real shared store, you are back to per-server caches, or to caching in the main database, which is slower and adds load to the very thing you were trying to protect.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** Redis is the **corridor whiteboard** from the previous section, but a **giant, very fast** one with a caretaker who rubs out old notes on schedule (expiration) and when the board is full (eviction).

**Real project view:** a team runs Redis in Docker for local development and Azure Cache for Redis in production. The connection string lives in configuration (Key Vault in production). `InstanceName` is set to `"orders-api:"` so the shared Redis can also serve the `catalog-api` without key collisions.

What goes wrong if done the other way:
- **Hard-coding the connection string** with the password in source control: a security incident waiting to happen. Use configuration and secrets.
- **Storing huge values** (several MB of JSON): every read moves that data over the network and blocks Redis's single thread. Cache smaller, focused objects.
- **No timeout or fallback:** when Redis is slow, every request waits. Set sensible timeouts and treat cache errors as misses.

### 💻 Code Examples

**Simplest example: run Redis locally and register it.**

```powershell
docker run -d --name redis -p 6379:6379 redis:7
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

```json
// appsettings.Development.json
{ "ConnectionStrings": { "Redis": "localhost:6379" } }
```

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "orders-api:";       // every key becomes "orders-api:<your key>"
});
```

Any code that injects `IDistributedCache` now talks to Redis. Check it from the Redis CLI:

```powershell
docker exec -it redis redis-cli KEYS "orders-api:*"
# Output: 1) "orders-api:product:42"
```

**Fuller version: a resilient cache service that treats Redis errors as misses.**

```csharp
public class SafeCache(IDistributedCache cache, ILogger<SafeCache> log)
{
    public async Task<T?> GetOrSetAsync<T>(string key, Func<CancellationToken, Task<T>> factory,
        TimeSpan ttl, CancellationToken ct)
    {
        try
        {
            var bytes = await cache.GetAsync(key, ct);                 // 1. try Redis
            if (bytes is not null) return JsonSerializer.Deserialize<T>(bytes);
        }
        catch (Exception ex) when (ex is RedisConnectionException or RedisTimeoutException)
        {
            log.LogWarning(ex, "Cache read failed for {Key}, using source", key);   // 2. degrade
        }

        var value = await factory(ct);                                 // 3. always works without cache

        try
        {
            await cache.SetAsync(key, JsonSerializer.SerializeToUtf8Bytes(value),
                new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = ttl }, ct);
        }
        catch (Exception ex) when (ex is RedisConnectionException or RedisTimeoutException)
        {
            log.LogWarning(ex, "Cache write failed for {Key}", key);   // 4. don't fail the request
        }
        return value;
        // RedisConnectionException and RedisTimeoutException come from StackExchange.Redis.
    }
}
// Output when Redis is stopped (log): warn: Cache read failed for product:42, using source
// The API still answers, just slower.
```

Step by step:
1. Normal path: read from Redis.
2. If Redis is unreachable or slow, log a warning instead of failing.
3. Load from the real source so the user still gets an answer.
4. A failed write is also only a warning: the cache is an **optimization**, not a dependency the request must have.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AddStackExchangeRedisCache(o => ...)` | Registers a Redis-backed `IDistributedCache` (singleton). |
| ⭐ `RedisCacheOptions.Configuration` | Connection string, e.g. `"myredis:6380,password=...,ssl=true,abortConnect=false"`. |
| `RedisCacheOptions.InstanceName` | Prefix for every key, to separate apps sharing one Redis. |
| `RedisCacheOptions.ConfigurationOptions` | Full StackExchange.Redis options object (timeouts, retry, SSL) instead of a string. |
| `RedisCacheOptions.ConnectionMultiplexerFactory` | Supply your own shared `IConnectionMultiplexer` (one connection reused for everything). |
| `abortConnect=false` (in connection string) | Don't crash at startup if Redis isn't reachable yet; keep retrying in the background. |

**Connection string parts:**

| Part | Example | Meaning |
|---|---|---|
| Host and port | `mycache.redis.cache.windows.net:6380` | Where Redis is |
| `password=` | `password=****` | Access key (keep it in secrets) |
| `ssl=true` | | Encrypt traffic (required by most cloud Redis) |
| `abortConnect=false` | | Keep retrying instead of failing fast |
| `connectTimeout=` / `syncTimeout=` | `syncTimeout=2000` | Timeouts in milliseconds |

### 🏢 Where It's Used in Real Projects

**1. Caching an expensive aggregation shared by all pods** (dashboard totals refreshed every minute):

```csharp
app.MapGet("/dashboard", (SafeCache cache, ReportService reports, CancellationToken ct) =>
    cache.GetOrSetAsync("dashboard:totals", reports.CalculateTotalsAsync, TimeSpan.FromMinutes(1), ct));
```

**2. Sharing one Redis connection** between the cache and other Redis features (pub/sub, counters):

```csharp
var mux = await ConnectionMultiplexer.ConnectAsync(builder.Configuration.GetConnectionString("Redis")!);
builder.Services.AddSingleton<IConnectionMultiplexer>(mux);
builder.Services.AddStackExchangeRedisCache(o =>
    o.ConnectionMultiplexerFactory = () => Task.FromResult<IConnectionMultiplexer>(mux));
```

### 🤔 Which One Should I Use?

| Backend | Use it when |
|---|---|
| ⭐ Redis (`AddStackExchangeRedisCache`) | Almost always for production distributed caching |
| SQL Server cache | You can't run Redis and the load is light |
| `AddDistributedMemoryCache` | Local development and unit tests only |
| `HybridCache` on top of Redis | New code on .NET 9+ (see next section) |

### 🔑 Key Takeaway

Register Redis with `AddStackExchangeRedisCache`, keep the connection string in configuration, set an `InstanceName`, keep values small, and never let a cache failure take the site down.

**Rule of thumb:** "The cache is a **turbo**, not the **engine**": the app must still run when it is off.

---

## 3. HybridCache

### 🧭 In a Nutshell

- ⭐ **`HybridCache`** is a newer caching library (package `Microsoft.Extensions.Caching.Hybrid`, released with the .NET 9 wave and also usable on .NET 8) that gives you **one simple API** on top of **two cache levels**:
  - **L1** (level 1): an in-memory cache in each app instance (fast, like `IMemoryCache`).
  - **L2** (level 2): the registered `IDistributedCache`, e.g. Redis (shared). L2 is optional.
- One call, `GetOrCreateAsync(key, factory)`, does everything: check L1, then L2, then run the factory, then fill both levels.
- ⭐ **Stampede protection** is built in: if 100 requests miss the same key at once, the factory runs **once** and the other 99 wait for that result.
- It **serializes for you** (System.Text.Json by default) and supports **tags**, so you can remove a group of entries with `RemoveByTagAsync("products")`.

```mermaid
flowchart TD
    R["GetOrCreateAsync(key)"] --> L1{"L1 memory has it?"}
    L1 -->|"Yes"| OUT["Return value"]
    L1 -->|"No"| L2{"L2 Redis has it?"}
    L2 -->|"Yes"| F1["Copy into L1"] --> OUT
    L2 -->|"No"| LOCK["Only ONE caller runs the factory, others wait"]
    LOCK --> DB["Factory loads from DB"]
    DB --> W["Write to L2 and L1"] --> OUT
```

### 🎯 Why Do We Need It?

It gives you the **speed of a memory cache**, the **sharing of a distributed cache**, and **safe behaviour under load**, with less code than either one alone:

- No more hand-written "check memory, then Redis, then DB" code.
- No more hand-written JSON serialization helpers.
- No more `SemaphoreSlim` tricks to stop stampedes.
- Group invalidation with tags instead of tracking keys yourself.

Without it, teams write their own two-level cache wrapper, usually with subtle bugs (no stampede protection, different expirations per level, serialization errors swallowed).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a pocket notebook plus the office whiteboard, with one helpful assistant.** You check your **pocket notebook** first (L1). If it isn't there, you check the **corridor whiteboard** (L2) and copy it into your notebook. If it isn't there either, **one** assistant goes to the archive (database), while everyone else asking the same question waits for that assistant instead of all running to the archive.

**Real project view:** a product catalog API on .NET 9 registers Redis and `HybridCache`. Product pages use `GetOrCreateAsync` with a 10-minute distributed expiration and a 1-minute local expiration, tagged `"product:{id}"` and `"category:{catId}"`. When an admin changes a category, the API calls `RemoveByTagAsync("category:5")`.

What goes wrong if done the other way:
- **Plain `IMemoryCache` under a traffic spike:** when a hot key expires, hundreds of requests run the same SQL at once, and the database spikes to 100% CPU.
- **Plain Redis for very hot keys:** every request pays a network hop and Redis bandwidth, even for data that hasn't changed in hours.
- **Long L1 expiration with several servers:** each server keeps its local copy until L1 expires, so after an update some servers can be stale for that long. Keep `LocalCacheExpiration` short.

### 💻 Code Examples

**Simplest example: HybridCache with only the in-memory level.**

```powershell
dotnet add package Microsoft.Extensions.Caching.Hybrid
```

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHybridCache();                 // L1 only (no IDistributedCache registered)
var app = builder.Build();

app.MapGet("/time", async (HybridCache cache, CancellationToken ct) =>
    await cache.GetOrCreateAsync("time", async cancel =>
    {
        await Task.Delay(100, cancel);             // pretend slow work
        return DateTime.Now.ToString("HH:mm:ss");
    }, cancellationToken: ct));
// Output (first call):      10:00:00
// Output (calls within 5 min, the default expiration): 10:00:00

app.Run();
```

**Fuller version: L1 + Redis L2, entry options, tags and invalidation.**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddStackExchangeRedisCache(o =>                       // 1. L2 backend
    o.Configuration = builder.Configuration.GetConnectionString("Redis"));

builder.Services.AddHybridCache(o =>                                   // 2. HybridCache uses it automatically
{
    o.MaximumPayloadBytes = 1024 * 1024;                               //    1 MB max per entry
    o.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(10),                         //    L2 (and overall) lifetime
        LocalCacheExpiration = TimeSpan.FromMinutes(1)                 //    L1 lifetime, keep it short
    };
});
builder.Services.AddScoped<ProductService>();

var app = builder.Build();
app.MapGet("/products/{id:int}", (int id, ProductService s, CancellationToken ct) => s.GetAsync(id, ct));
app.MapPut("/categories/{id:int}", (int id, ProductService s, CancellationToken ct) => s.CategoryChangedAsync(id, ct));
app.Run();

public record ProductDto(int Id, string Name, int CategoryId, decimal Price);

public class ProductService(HybridCache cache, AppDbContext db, ILogger<ProductService> log)
{
    public async Task<ProductDto?> GetAsync(int id, CancellationToken ct)
    {
        return await cache.GetOrCreateAsync(
            $"product:{id}",                                           // 3. key
            async cancel =>                                            // 4. factory (runs once per miss)
            {
                log.LogInformation("Loading product {Id} from DB", id);
                return await db.Products.Where(p => p.Id == id)
                    .Select(p => new ProductDto(p.Id, p.Name, p.CategoryId, p.Price))
                    .FirstOrDefaultAsync(cancel);
            },
            tags: [$"product:{id}", "products"],                       // 5. tags for group removal
            cancellationToken: ct);
    }

    public async Task CategoryChangedAsync(int categoryId, CancellationToken ct)
    {
        await cache.RemoveByTagAsync("products", ct);                  // 6. invalidate the whole group
    }
}
// 100 parallel GET /products/7 on a cold cache -> log shows "Loading product 7 from DB" ONCE
```

Step by step:
1. Registering `IDistributedCache` (Redis) makes it HybridCache's **L2**. No extra wiring is needed.
2. `AddHybridCache` registers the `HybridCache` service (singleton) with global defaults.
3. Keys work as before: unique and predictable.
4. The factory receives a `CancellationToken`. Concurrent callers for the same key share **one** factory run.
5. Tags label the entry so it can be removed with others that share the tag.
6. `RemoveByTagAsync` invalidates every entry with that tag. `RemoveAsync(key)` removes one key from L1 and L2.

**State trace: two servers, one update.**

| Step | Server A L1 | Server B L1 | Redis L2 |
|---|---|---|---|
| A reads product 7 (miss everywhere) | v1 | – | v1 |
| B reads product 7 | v1 | v1 (copied from L2) | v1 |
| Price changes, A calls `RemoveAsync("product:7")` | – | v1 (stale!) | – |
| B reads within `LocalCacheExpiration` | – | v1 (served stale) | – |
| After B's L1 entry expires | – | v2 (reloaded) | v2 |

This is why `LocalCacheExpiration` should be short when several servers share the data.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `services.AddHybridCache(o => ...)` | Registers `HybridCache`. Uses any registered `IDistributedCache` as L2. |
| ⭐ `GetOrCreateAsync(key, factory, options, tags, ct)` | Check L1, then L2, else run the factory once and store in both. |
| `GetOrCreateAsync(key, state, factory, ...)` | Overload that passes a `state` object to a static lambda to avoid closure allocations. |
| `SetAsync(key, value, options, tags)` | Write a value directly to both levels. |
| ⭐ `RemoveAsync(key)` | Remove one key from L1 (this server) and L2. |
| ⭐ `RemoveByTagAsync(tag)` | Invalidate all entries with that tag. |
| `HybridCacheEntryOptions.Expiration` | Overall lifetime (used for L2). |
| `HybridCacheEntryOptions.LocalCacheExpiration` | Lifetime of the L1 copy. Defaults to `Expiration` if not set. |
| `HybridCacheEntryOptions.Flags` | Turn levels off per call, e.g. `DisableLocalCache`, `DisableDistributedCache`. |
| `HybridCacheOptions.MaximumPayloadBytes` / `MaximumKeyLength` | Safety limits: oversize entries are not cached and are logged. |
| `.AddSerializer<T, TSerializer>()` | Plug in a custom serializer (e.g. protobuf) instead of System.Text.Json. |

### 🏢 Where It's Used in Real Projects

**1. Migrating from `IMemoryCache` with almost no code change:**

```csharp
// Before
var p = await _memoryCache.GetOrCreateAsync($"product:{id}", e =>
{
    e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
    return LoadAsync(id);
});

// After: same shape, plus stampede protection, and Redis sharing once L2 is registered
var p2 = await _hybridCache.GetOrCreateAsync($"product:{id}",
    async ct => await LoadAsync(id),
    new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(5) });
```

**2. Per-tenant invalidation with tags:**

```csharp
await cache.GetOrCreateAsync($"t{tenantId}:settings", async ct => await LoadSettings(tenantId, ct),
    tags: [$"tenant:{tenantId}"]);

// When tenant settings change:
await cache.RemoveByTagAsync($"tenant:{tenantId}");
```

### 🤔 Which One Should I Use?

| Need | `IMemoryCache` | `IDistributedCache` | ⭐ `HybridCache` |
|---|---|---|---|
| Fastest reads | ✅ | ❌ (network) | ✅ (L1) |
| Shared across servers | ❌ | ✅ | ✅ (with L2) |
| Survives restart | ❌ | ✅ | ✅ (with L2) |
| Stampede protection | ❌ | ❌ | ✅ |
| Serialization handled for you | n/a (objects) | ❌ | ✅ |
| Tag-based invalidation | ❌ (change tokens) | ❌ | ✅ |
| Available | All .NET | All .NET | .NET 8+ via package |

```mermaid
flowchart TD
    A["New code on .NET 8 or later?"] -->|"Yes"| H["HybridCache (add Redis as L2 when you scale out)"]
    A -->|"No"| B{"More than one server?"}
    B -->|"Yes"| D["IDistributedCache with Redis"]
    B -->|"No"| M["IMemoryCache"]
```

### 🔑 Key Takeaway

`HybridCache` = L1 memory + optional L2 distributed + stampede protection + tags, behind one `GetOrCreateAsync`. Keep the local expiration short when you run several servers.

**Memory hook:** "**Hybrid** = **H**ere first (L1), **then** there (L2), **then** the database, and only **one** goes to the database."

---

## Common Mistakes and Gotchas

### IDistributedCache

- Using `AddDistributedMemoryCache()` in a multi-server production setup. It is not shared.
- Forgetting that values are copies. Changing a deserialized object does **not** change the cache; you must `SetAsync` again.
- Making many small cache calls per request in a loop. Batch them, or cache one bigger object.
- Forgetting `CancellationToken`s: a slow cache can keep requests alive after the client has gone.

### Redis as a Distributed Cache

- Putting the Redis password in `appsettings.json` in source control. Use user secrets, environment variables or Key Vault.
- Not setting `InstanceName` when several apps share one Redis, then wiping or overwriting another app's keys.
- Letting cache exceptions bubble up. A Redis outage should mean "slower", not "down".

```csharp
// ❌ Redis down = HTTP 500 for every request
var bytes = await cache.GetAsync(key);

// ✅ Treat cache errors as misses (or use HybridCache, which logs and falls back)
byte[]? bytes2 = null;
try { bytes2 = await cache.GetAsync(key, ct); }
catch (Exception ex) when (ex is RedisException or TimeoutException) { log.LogWarning(ex, "cache miss"); }
```

### HybridCache

- Expecting `RemoveAsync` on server A to clear server B's **L1** copy immediately. It clears L2 and A's L1; B's L1 lives until `LocalCacheExpiration`.
- Caching types that can't be serialized by System.Text.Json (no public constructor, cycles). Use simple DTOs or add a custom serializer.
- Capturing variables in the factory lambda in very hot paths. Use the `state` overload with a `static` lambda to avoid allocations.
- Forgetting the cost of copies. By default HybridCache keeps the serialized bytes and gives each caller a **fresh deserialized copy** (safe, but extra CPU). If your type is `sealed` and marked `[ImmutableObject(true)]`, it may reuse one instance for all callers, so then you must **never** mutate it.

---

## Try It Yourself

1. **(Easy)** Register `AddDistributedMemoryCache()` and write an endpoint that caches a `WeatherDto` record as JSON in `IDistributedCache` for 30 seconds.
2. **(Medium)** Run Redis in Docker, switch the registration to `AddStackExchangeRedisCache` with `InstanceName = "lab:"`, and use `redis-cli` to see your key and its time to live.
3. **(Medium)** Use `HybridCache` and prove stampede protection: fire 50 parallel requests at a cold key and count how many times the factory runs.

### Answers

1.
```csharp
builder.Services.AddDistributedMemoryCache();
// ...
app.MapGet("/weather", async (IDistributedCache cache) =>
{
    var bytes = await cache.GetAsync("weather");
    if (bytes is not null) return JsonSerializer.Deserialize<WeatherDto>(bytes);

    var dto = new WeatherDto("Pune", 31);
    await cache.SetAsync("weather", JsonSerializer.SerializeToUtf8Bytes(dto),
        new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(30) });
    return dto;
});

public record WeatherDto(string City, int TempC);
// Output: {"city":"Pune","tempC":31}
```

2.
```powershell
docker run -d --name redis -p 6379:6379 redis:7
docker exec -it redis redis-cli KEYS "lab:*"
# Output: 1) "lab:weather"
docker exec -it redis redis-cli TTL "lab:weather"
# Output: (integer) 27
```
The Redis cache stores each entry as a Redis hash, so use `HGETALL "lab:weather"` (not `GET`) to see the stored fields.

3.
```csharp
int factoryRuns = 0;
var services = new ServiceCollection().AddHybridCache().Services.BuildServiceProvider();
var cache = services.GetRequiredService<HybridCache>();

var tasks = Enumerable.Range(0, 50).Select(_ => cache.GetOrCreateAsync("cold-key", async ct =>
{
    Interlocked.Increment(ref factoryRuns);
    await Task.Delay(200, ct);
    return 42;
}).AsTask());

await Task.WhenAll(tasks);
Console.WriteLine($"Factory ran {factoryRuns} time(s)");
// Output: Factory ran 1 time(s)
```

---

## Interview Questions

### Q1. What is IDistributedCache and when do you need it? ⭐

> **Answer:** An abstraction for a cache shared by all instances of an app, stored outside the process (Redis, SQL Server, etc.). You need it when the app runs on more than one server, when cached data must survive restarts, or for shared state like session. It stores `byte[]`, so you serialize objects.

---

### Q2. What is the difference between IMemoryCache and IDistributedCache? ⭐

> **Answer:**

| | IMemoryCache | IDistributedCache |
|---|---|---|
| Location | In-process RAM | External server |
| Data | Object references | Serialized bytes |
| Speed | Fastest | Network latency |
| Shared / survives restart | No | Yes |
| Size limits, priorities | Yes | Handled by the server |

---

### Q3. How do you configure Redis caching in ASP.NET Core? ⭐

> **Answer:** Add `Microsoft.Extensions.Caching.StackExchangeRedis`, call `AddStackExchangeRedisCache(o => { o.Configuration = connStr; o.InstanceName = "app:"; })`, and inject `IDistributedCache`. Keep the connection string in configuration/secrets.

```csharp
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");
    o.InstanceName = "orders-api:";
});
```

---

### Q4. Is AddDistributedMemoryCache a real distributed cache?

> **Answer:** No. It implements `IDistributedCache` but stores data in the local process. It exists for development and tests, so code written against the interface runs without Redis.

---

### Q5. What is HybridCache? ⭐

> **Answer:** A caching library from the .NET 9 wave (`Microsoft.Extensions.Caching.Hybrid`, works on .NET 8+) that combines an in-memory L1 cache with an optional distributed L2 cache behind one `GetOrCreateAsync` API. It adds stampede protection, automatic serialization, configurable payload limits, and tag-based invalidation.

---

### Q6. How does HybridCache prevent a cache stampede? ⭐

> **Answer:** When several callers miss the same key at the same time, HybridCache lets only **one** of them run the factory. The others await that same result. So a cold or expired hot key causes one database call instead of hundreds.

---

### Q7. What are L1 and L2 in HybridCache, and what is LocalCacheExpiration?

> **Answer:** **L1** is the local in-memory cache in each instance; **L2** is the shared `IDistributedCache` (e.g. Redis). `Expiration` is the overall (L2) lifetime, and `LocalCacheExpiration` is how long the L1 copy lives. A short L1 lifetime limits how long other servers can serve stale data after an update.

---

### Q8. How do you invalidate a group of related entries?

> **Answer:** With `HybridCache`, add tags in `GetOrCreateAsync(..., tags: ["products"])` and call `RemoveByTagAsync("products")`. With `IMemoryCache` use change tokens. With plain `IDistributedCache` you track keys yourself or use a versioned key prefix (e.g. `"v5:product:7"`, then bump the version).

---

### Q9. What happens to your app if Redis goes down?

> **Answer:** If cache calls are not protected, every request that touches the cache fails or times out. A good design treats cache failures as misses: log, go to the source, and keep serving (slower). Use `abortConnect=false`, sensible timeouts, and a try/catch around cache calls (HybridCache already logs and falls back to the factory).

---

### Q10. Why should you keep cached values small?

> **Answer:** Every distributed read moves the whole value over the network and must be deserialized. Large values add latency, use Redis bandwidth and memory, and can block Redis (which handles commands on a single main thread). Cache focused DTOs, not whole object graphs.

---

### Q11. Where is ASP.NET Core session state stored in a scaled-out app?

> **Answer:** In the registered `IDistributedCache`. With Redis registered, `AddSession` + `UseSession` store session data in Redis, so any server can serve the user. With only `AddDistributedMemoryCache`, session works only with sticky sessions (the same user always hits the same server).

---

### Q12. Should you use HybridCache or IMemoryCache for new code?

> **Answer:** For new code on .NET 8/9+, prefer **HybridCache**: it is as easy to use, protects against stampedes, and lets you add Redis later with no code changes. Plain `IMemoryCache` is still fine for tiny, local, non-critical caches or when you need its size/priority controls.

---

Prev: [In-Memory Caching with IMemoryCache](01-In-Memory-Caching-IMemoryCache.md) · Next: [Response Caching, Output Caching and Compression](03-Response-Caching-Output-Caching-and-Compression.md)

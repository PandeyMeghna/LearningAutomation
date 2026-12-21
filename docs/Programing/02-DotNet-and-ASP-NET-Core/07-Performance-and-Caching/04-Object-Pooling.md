# Object Pooling

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Object Pooling with ObjectPool](#1-object-pooling-with-objectpool)
- [2. ArrayPool and MemoryPool](#2-arraypool-and-memorypool)
- [3. Built-in Pools in .NET (DbContext and Connection Pooling)](#3-built-in-pools-in-net-dbcontext-and-connection-pooling)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Creating objects in .NET is cheap, but not free. Every `new` uses memory on the heap, and the **garbage collector (GC)** has to clean it up later. For most objects this is fine. But some objects are **expensive to create** (a database connection, a big buffer, a `StringBuilder` with a large capacity) or are created **thousands of times per second** on a hot path. Creating and throwing them away over and over makes the GC work hard and can cause pauses. **Object pooling** means keeping a small set of ready-made objects and **reusing** them: borrow one, use it, give it back. .NET has pooling built into many places you already use, and gives you tools to pool your own objects.

This note covers:
- **ObjectPool\<T\>**: the general pool from `Microsoft.Extensions.ObjectPool`, pooled policies, and `StringBuilder` pooling.
- **ArrayPool\<T\> and MemoryPool\<T\>**: renting and returning buffers instead of allocating new arrays.
- **Built-in pools**: `DbContext` pooling, ADO.NET connection pooling, and where `HttpClient` handler pooling fits.

**Summary to remember:** a pool = **Get, use, Return**. Pool only objects that are **expensive to create or very frequently allocated**, always **reset** them before reuse, and never use an object after you returned it. Measure first; pooling cheap objects can make code slower.

**Before you read this:** how the GC and the heap work ([01-CSharp/03-Types-and-Memory](../../01-CSharp/03-Types-and-Memory/README.md)), allocation basics ([01-CSharp/09-Performance](../../01-CSharp/09-Performance/01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md)), and service lifetimes ([03-Dependency-Injection/02](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md)).

---

## 1. Object Pooling with ObjectPool

### 🧭 In a Nutshell

- ⭐ An **object pool** is a container of reusable objects. Instead of `new`, you call **`pool.Get()`**; when you are done, you call **`pool.Return(obj)`** so the next caller can reuse it.
- .NET's general-purpose pool is **`ObjectPool<T>`** in the package `Microsoft.Extensions.ObjectPool` (ASP.NET Core uses it internally).
- A **policy** (`IPooledObjectPolicy<T>`) tells the pool **how to create** a new object and **how to reset** it on return (and whether to keep it at all).
- The pool keeps only a limited number of idle objects (by default `Environment.ProcessorCount * 2`). Extra returned objects are simply dropped and collected by the GC.

```mermaid
flowchart LR
    P[("Pool of ready objects")] -->|"Get()"| U["Your code uses the object"]
    U -->|"Reset, then Return()"| P
    P -.->|"pool empty"| N["Policy.Create() makes a new one"]
    N --> U
```

### 🎯 Why Do We Need It?

It gives you **fewer allocations** on hot paths, which means **less GC work**, fewer GC pauses, and steadier response times under load. For objects that are slow to set up (large buffers, parsers with internal tables), it also saves the **setup time**.

Without pooling, a high-traffic endpoint that builds a big `StringBuilder` per request allocates (and throws away) megabytes per second, and the GC runs much more often.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: shopping trolleys at a supermarket.** Nobody builds a new trolley for every shopper. You take one from the rack (`Get`), use it, and bring it back (`Return`). The shop keeps enough trolleys for normal traffic; if the rack is empty, they bring out another (`Create`). Before the next shopper takes it, any leftover receipts are thrown out (reset). If you forget to return it, the shop slowly runs out.

**Real project view:** an API that generates large CSV exports uses a pooled `StringBuilder`; a message-processing service pools heavy parser objects. ASP.NET Core itself pools `HttpContext` pieces, buffers and Kestrel memory.

What goes wrong if done the other way:
- **Not resetting the object:** the next user gets the previous user's data (a classic "data from another request" bug).
- **Using the object after `Return`:** another thread is already using it; you get corrupted output that is very hard to reproduce.
- **Pooling cheap, small objects:** the pool's bookkeeping costs more than `new`, so code gets slower and harder to read.

### 💻 Code Examples

**Simplest example: a StringBuilder pool.**

```csharp
using Microsoft.Extensions.ObjectPool;
using System.Text;

var provider = new DefaultObjectPoolProvider();
ObjectPool<StringBuilder> pool = provider.CreateStringBuilderPool();

var sb = pool.Get();                       // borrow
try
{
    sb.Append("Hello").Append(", ").Append("pool");
    Console.WriteLine(sb.ToString());
}
finally
{
    pool.Return(sb);                       // give back (the policy clears it)
}
// Output: Hello, pool

var sb2 = pool.Get();
Console.WriteLine($"Length after reuse: {sb2.Length}");
// Output: Length after reuse: 0
```

**Fuller version: a custom pooled type with a policy, registered in DI.**

```csharp
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.ObjectPool;

public sealed class ReportBuffer
{
    public List<string> Lines { get; } = new(capacity: 10_000);   // expensive: big list
    public static int Created;
    public ReportBuffer() => Interlocked.Increment(ref Created);
}

public sealed class ReportBufferPolicy : IPooledObjectPolicy<ReportBuffer>
{
    public ReportBuffer Create() => new();                          // 1. how to make one

    public bool Return(ReportBuffer obj)                            // 2. how to reset one
    {
        if (obj.Lines.Capacity > 100_000) return false;             // 3. too big, don't keep it
        obj.Lines.Clear();
        return true;                                                //    true = keep in pool
    }
}

var builder = WebApplication.CreateBuilder(args);
builder.Services.TryAddSingleton<ObjectPoolProvider, DefaultObjectPoolProvider>();   // 4.
builder.Services.TryAddSingleton(sp =>
    sp.GetRequiredService<ObjectPoolProvider>().Create(new ReportBufferPolicy()));    // 5.

var app = builder.Build();

app.MapGet("/report", (ObjectPool<ReportBuffer> pool) =>
{
    var buf = pool.Get();                                           // 6.
    try
    {
        for (int i = 1; i <= 3; i++) buf.Lines.Add($"Line {i}");
        return string.Join(" | ", buf.Lines);
    }
    finally
    {
        pool.Return(buf);                                           // 7. always in finally
    }
});

app.MapGet("/created", () => $"ReportBuffer instances created: {ReportBuffer.Created}");
app.Run();
// After 1,000 sequential GET /report calls:
// GET /created -> ReportBuffer instances created: 1
```

Step by step:
1. `Create` runs only when the pool is empty.
2. `Return` resets the object so the next user starts clean.
3. Returning `false` tells the pool to drop the object (useful when it has grown huge).
4. `DefaultObjectPoolProvider` builds pools; `MaximumRetained` defaults to `ProcessorCount * 2`.
5. The pool is a **singleton**, shared by all requests. It is thread-safe.
6. `Get` returns a pooled object or creates a new one.
7. `Return` in `finally` guarantees it goes back even if an exception happens.

**Simpler reset with `IResettable` (.NET 8+):** if your type implements `IResettable`, `DefaultPooledObjectPolicy<T>` calls `TryReset()` for you.

```csharp
public sealed class Parser : IResettable
{
    public List<string> Tokens { get; } = [];
    public bool TryReset() { Tokens.Clear(); return true; }
}

var parserPool = new DefaultObjectPoolProvider().Create<Parser>();   // uses DefaultPooledObjectPolicy<Parser>
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `ObjectPool<T>.Get()` | Borrow an object (reuses an idle one or creates a new one). |
| ⭐ `ObjectPool<T>.Return(obj)` | Give it back. The policy decides whether to keep it. |
| `DefaultObjectPoolProvider` | Factory that creates pools. `MaximumRetained` sets how many idle objects to keep. |
| `provider.Create<T>()` | Pool for a type with a parameterless constructor (uses `DefaultPooledObjectPolicy<T>`). |
| `provider.Create(policy)` | Pool with your custom policy. |
| `provider.CreateStringBuilderPool()` | Ready-made `StringBuilder` pool that clears builders and drops huge ones. |
| `IPooledObjectPolicy<T>.Create()` | How to make a new object. |
| `IPooledObjectPolicy<T>.Return(obj)` | Reset logic; return `true` to keep, `false` to discard. |
| `IResettable.TryReset()` (.NET 8+) | Let the object reset itself; used by the default policy. |

**State trace (pool max 2 idle, three concurrent requests):**

| Step | Idle in pool | Action |
|---|---|---|
| Start | 0 | – |
| Req A `Get` | 0 | creates #1 |
| Req B `Get` | 0 | creates #2 |
| Req C `Get` | 0 | creates #3 |
| A, B `Return` | 2 | #1 and #2 kept |
| C `Return` | 2 | pool full, #3 dropped (GC collects it) |
| Req D `Get` | 1 | reuses #2, nothing new created |

### 🏢 Where It's Used in Real Projects

**1. Building large strings on a hot path** (e.g. CSV or log formatting):

```csharp
public class CsvWriter(ObjectPool<StringBuilder> pool)
{
    public string Write(IEnumerable<Order> orders)
    {
        var sb = pool.Get();
        try
        {
            foreach (var o in orders) sb.Append(o.Id).Append(',').Append(o.Total).AppendLine();
            return sb.ToString();
        }
        finally { pool.Return(sb); }
    }
}
```

**2. Reusing heavy helper objects in a background worker** (e.g. a regex-heavy tokenizer), registered as a singleton pool like the `ReportBuffer` example above.

### 🤔 Which One Should I Use?

| Situation | Choice |
|---|---|
| Small, cheap objects (DTOs, records) | ✅ Just use `new` |
| Large or slow-to-create objects used very often | ⭐ `ObjectPool<T>` |
| Temporary arrays/buffers | `ArrayPool<T>` (next section) |
| Database connections / DbContext | Built-in pooling (section 3) |
| HTTP connections | `IHttpClientFactory` (see [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md)) |

### 🔑 Key Takeaway

`ObjectPool<T>` = borrow with `Get`, reset and give back with `Return` (in `finally`). Use it only where measurements show allocation or creation cost matters.

**Memory hook:** "Pool like **trolleys**: take, use, **clean**, return."

---

## 2. ArrayPool and MemoryPool

### 🧭 In a Nutshell

- ⭐ **`ArrayPool<T>`** (in `System.Buffers`, part of the base library) is a pool of **arrays**. You **rent** an array of at least a given length and **return** it when finished.
- `ArrayPool<T>.Shared` is a ready-made, thread-safe, app-wide pool. You can also create a private one with `ArrayPool<T>.Create(...)`.
- ⭐ The rented array may be **larger** than you asked for, and it may still contain **old data**. Always track the length you actually use.
- **`MemoryPool<T>`** is similar but hands out `IMemoryOwner<T>` (a disposable owner of a `Memory<T>`), which fits async code and `using` blocks nicely.

### 🎯 Why Do We Need It?

It gives you **temporary buffers without garbage**. Reading files, streams, network data or building bytes often needs a buffer (say 64 KB) for a few milliseconds. Renting it from a pool avoids a new allocation every time. Arrays of **85,000 bytes or more** go to the **Large Object Heap (LOH)**, which is collected only in expensive full (gen 2) collections, so pooling large buffers matters even more.

Without it, a file-upload endpoint that does `new byte[1_000_000]` per request fills the LOH and triggers frequent full GCs, causing latency spikes.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: renting a moving box.** You ask the rental shop for "a box that fits at least 30 books". They might give you a box for 50 (bigger than requested). It might still have a few leaflets from the last customer at the bottom (old data), so you only look at the part you filled. When you are done, you return it.

**Real project view:** ASP.NET Core, Kestrel, `System.Text.Json` and `Stream.CopyToAsync` all rent buffers from `ArrayPool<byte>.Shared` internally. In application code it is used in file processing, image resizing, custom serializers and protocol parsers.

What goes wrong if done the other way:
- **Using `array.Length` instead of the requested length:** you process garbage bytes from a previous rent.
- **Forgetting to return:** the pool simply allocates new arrays, so you lose the benefit (not a leak, but wasted effort).
- **Returning the same array twice, or using it after returning:** two callers share one buffer and corrupt each other's data.

### 💻 Code Examples

**Simplest example: rent, use, return.**

```csharp
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(100);    // ask for at least 100
try
{
    Console.WriteLine($"Asked 100, got {buffer.Length}");
    for (int i = 0; i < 100; i++) buffer[i] = (byte)i;   // use only the first 100
    Console.WriteLine(buffer[99]);
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
// Output:
// Asked 100, got 128
// 99
```

**Fuller version: hashing a stream with a pooled buffer and Span.**

```csharp
using System.Buffers;
using System.Security.Cryptography;

static async Task<string> HashFileAsync(string path, CancellationToken ct = default)
{
    const int BufferSize = 81_920;                               // 1. just under the LOH limit
    byte[] buffer = ArrayPool<byte>.Shared.Rent(BufferSize);
    try
    {
        using var sha = IncrementalHash.CreateHash(HashAlgorithmName.SHA256);
        await using var fs = File.OpenRead(path);

        int read;
        while ((read = await fs.ReadAsync(buffer.AsMemory(0, BufferSize), ct)) > 0)
            sha.AppendData(buffer.AsSpan(0, read));              // 2. only the bytes actually read

        return Convert.ToHexString(sha.GetHashAndReset());
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer, clearArray: false); // 3. clear if it held secrets
    }
}

File.WriteAllText("demo.txt", "hello");
Console.WriteLine(await HashFileAsync("demo.txt"));
// Output: 2CF24DBA5FB0A30E26E83B2AC5B9E29E1B161E5C1FA7425E73043362938B9824
```

Step by step:
1. Rent a buffer once for the whole file instead of allocating per read.
2. `AsSpan(0, read)` uses **only** the valid part. The rest of the array may hold old data.
3. Return it. Pass `clearArray: true` when it held passwords, keys or personal data so the next renter can't see them.

**`MemoryPool<T>` with `using`:**

```csharp
using System.Buffers;

using IMemoryOwner<char> owner = MemoryPool<char>.Shared.Rent(16);
Memory<char> mem = owner.Memory[..5];          // use only what you need
"Hello".AsSpan().CopyTo(mem.Span);
Console.WriteLine(mem.Span.ToString());
// Output: Hello
// Disposing the owner returns the memory to the pool.
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `ArrayPool<T>.Shared` | The app-wide, thread-safe array pool. |
| ⭐ `Rent(minimumLength)` | Get an array of **at least** that length (often rounded up to a power of 2). |
| ⭐ `Return(array, clearArray)` | Give it back; optionally zero it first. |
| `ArrayPool<T>.Create(maxArrayLength, maxArraysPerBucket)` | A private pool with your own limits. |
| `MemoryPool<T>.Shared.Rent(size)` | Get an `IMemoryOwner<T>`; disposing it returns the memory. |
| `IMemoryOwner<T>.Memory` | The rented `Memory<T>` (may be longer than requested; slice it). |
| `buffer.AsSpan(0, length)` | A view of just the part you use. |

**Real-life comparison:** `Rent` = "a box that fits at least N", `Return` = "box goes back on the shelf", `clearArray: true` = "empty it out before returning".

### 🏢 Where It's Used in Real Projects

**1. Copying an upload to storage without allocating a buffer per request:**

```csharp
app.MapPost("/upload", async (HttpRequest req, CancellationToken ct) =>
{
    var buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);
    try
    {
        await using var target = File.Create(Path.GetTempFileName());
        int n;
        while ((n = await req.Body.ReadAsync(buffer.AsMemory(), ct)) > 0)
            await target.WriteAsync(buffer.AsMemory(0, n), ct);
        return Results.Ok();
    }
    finally { ArrayPool<byte>.Shared.Return(buffer); }
});
```

**2. Temporary working arrays in a calculation** (e.g. a moving average over a window) inside a hot loop, rented once per call instead of `new double[window]`.

### 🔑 Key Takeaway

`ArrayPool<T>.Shared.Rent` / `Return` gives you reusable buffers. Use only the length you asked for, return in `finally`, clear if sensitive.

**Rule of thumb:** "**Rented** arrays are **bigger and dirty**: slice what you need, return when done."

---

## 3. Built-in Pools in .NET (DbContext and Connection Pooling)

### 🧭 In a Nutshell

You already use pooling every day, often without knowing:

| Pool | What it reuses | How you turn it on |
|---|---|---|
| ⭐ **ADO.NET connection pooling** | Open database connections (TCP + login) | On by default; tune in the connection string |
| ⭐ **`DbContext` pooling** (EF Core) | `DbContext` instances | `AddDbContextPool<T>()` instead of `AddDbContext<T>()` |
| **`IHttpClientFactory`** | `HttpMessageHandler`s and their TCP connections | `AddHttpClient()` (covered in [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md)) |
| **ThreadPool** | Threads for async work and `Task.Run` | Always on |
| **Kestrel memory pool / `ArrayPool`** | Request and response buffers | Always on |

- **Connection pooling:** when you `Dispose()` a `SqlConnection`, the real network connection is **not closed**; it goes back to a pool keyed by the **exact connection string**. The next `Open()` with the same string reuses it.
- **DbContext pooling:** EF Core keeps a pool of `DbContext` objects; each request gets one, and when the scope ends it is **reset** and put back instead of being thrown away.

### 🎯 Why Do We Need It?

It gives you **fast "open"** operations: opening a real database connection means a TCP handshake, TLS and authentication, which can take tens of milliseconds. Reusing one takes microseconds. `DbContext` pooling saves the cost of setting up the context's internal services on every request, which matters at high request rates.

Without these pools, every request would pay connection setup time, the database would be flooded with logins, and you would run out of ports or connections under load.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a taxi rank.** Instead of building a new car for every passenger (new connection), taxis wait at the rank (pool). You take one, ride, and it returns to the rank. If all taxis are busy, you **wait** in line, up to a timeout. Different destinations (different connection strings) have **different ranks**.

**Real project view:** an API uses `AddDbContextPool<AppDbContext>()` and the default SQL Server connection pooling (max 100 connections per pool). Under a traffic spike, the team sees `InvalidOperationException: Timeout expired... all pooled connections were in use`. The cause is not the pool size, it is **connection leaks** (connections not disposed) and slow queries holding connections too long.

What goes wrong if done the other way:
- **Not disposing connections:** they never return to the pool; it fills up and requests time out.
- **Building a slightly different connection string each time** (e.g. adding a random value): every string gets its own pool, so nothing is reused.
- **Storing per-request state in a pooled `DbContext`** (custom fields set in the constructor or by the caller): the next request gets the previous request's state.

### 💻 Code Examples

**Simplest example: connection pooling happens automatically.**

```csharp
using Microsoft.Data.SqlClient;

var cs = "Server=.;Database=Shop;Trusted_Connection=True;TrustServerCertificate=True;Max Pool Size=100;Min Pool Size=0";

for (int i = 0; i < 3; i++)
{
    var sw = System.Diagnostics.Stopwatch.StartNew();
    using (var conn = new SqlConnection(cs))
    {
        conn.Open();                         // 1st time: real connect; next times: from pool
    }                                        // Dispose returns it to the pool
    Console.WriteLine($"Open #{i + 1}: {sw.ElapsedMilliseconds} ms");
}
// Output (example):
// Open #1: 45 ms
// Open #2: 0 ms
// Open #3: 0 ms
```

**Fuller version: DbContext pooling in ASP.NET Core.**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContextPool<AppDbContext>(            // 1. pooled registration
    o => o.UseSqlServer(builder.Configuration.GetConnectionString("Shop")),
    poolSize: 256);                                         // 2. max contexts kept (default 1024)

var app = builder.Build();

app.MapGet("/products/count", async (AppDbContext db) =>    // 3. injected as usual (scoped)
    await db.Products.CountAsync());

app.Run();

public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    // 4. Don't add constructor parameters for per-request services (e.g. current user):
    //    the same instance is reused across requests.
}
public class Product { public int Id { get; set; } public string Name { get; set; } = ""; }
// Output: GET /products/count -> 42
```

Step by step:
1. `AddDbContextPool` registers the context so instances come from a pool.
2. `poolSize` caps how many idle contexts are kept; beyond that, extra contexts are created and disposed normally.
3. Your code doesn't change: inject `AppDbContext` as before. At the end of the request scope EF Core **resets** its change tracker and returns it to the pool.
4. A pooled context must take only `DbContextOptions` in its constructor and must not hold per-request state.

### 📋 Methods Explained

| Method / Setting | What it does (plain words) |
|---|---|
| ⭐ `AddDbContextPool<T>(options, poolSize)` | Register a pooled `DbContext` (default pool size 1024). |
| `AddPooledDbContextFactory<T>(...)` | Pooled `IDbContextFactory<T>` for singletons or background services that create contexts themselves. |
| ⭐ `Max Pool Size=` (connection string) | Max open connections per pool (SQL Server default 100). |
| `Min Pool Size=` | Connections kept open even when idle (default 0). |
| `Pooling=false` | Turn connection pooling off (rarely a good idea). |
| `Connection Timeout=` | How long `Open()` waits for a free connection or a new connect (default 15 s). |
| `SqlConnection.ClearPool(conn)` / `ClearAllPools()` | Drop pooled connections, e.g. after a failover. |

### 🏢 Where It's Used in Real Projects

**1. A background job that needs contexts from a singleton**, using a pooled factory:

```csharp
builder.Services.AddPooledDbContextFactory<AppDbContext>(o => o.UseSqlServer(cs));

public class CleanupJob(IDbContextFactory<AppDbContext> factory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            await using var db = await factory.CreateDbContextAsync(ct);   // from the pool
            await db.Database.ExecuteSqlRawAsync("DELETE FROM Sessions WHERE Expires < GETUTCDATE()", ct);
            await Task.Delay(TimeSpan.FromMinutes(10), ct);
        }
    }
}
```

See [06-Background-Services/01](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) for the full worker pattern.

**2. Diagnosing pool exhaustion:** the error "Timeout expired. The timeout period elapsed prior to obtaining a connection from the pool" means all `Max Pool Size` connections are in use. Check for missing `using`, long-running transactions and sync-over-async blocking first; watch active connections with `dotnet-counters` (see [Diagnostics](05-Diagnostics-dotnet-trace-counters-dump.md)).

### 🤔 Which One Should I Use?

| Situation | Use |
|---|---|
| Normal web API with EF Core | ⭐ `AddDbContextPool` (if your context has no per-request constructor state), else `AddDbContext` |
| Singleton or background service needs contexts | `AddPooledDbContextFactory` |
| Raw ADO.NET | Default connection pooling, always `using` the connection |
| Outgoing HTTP calls | `IHttpClientFactory`, see [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md) |

### 🔑 Key Takeaway

.NET pools connections, `DbContext`s, HTTP handlers, threads and buffers for you. Your job: **dispose promptly** so things return to the pool, keep connection strings identical, and keep pooled objects free of per-request state.

**Memory hook:** "**Dispose** doesn't destroy, it **returns to the rank**."

---

## Common Mistakes and Gotchas

### Object Pooling with ObjectPool

- Forgetting `Return`, or not putting it in `finally`. The pool keeps creating new objects and you lose the benefit.
- Using the object after returning it.

```csharp
// ❌ sb may already be used by another request
pool.Return(sb);
return sb.ToString();

// ✅ Read what you need first, then return
var result = sb.ToString();
pool.Return(sb);
return result;
```

- Not resetting state in the policy, so data leaks between requests.
- Pooling cheap objects without measuring. Benchmark with [BenchmarkDotNet](../../01-CSharp/09-Performance/03-Benchmarking-with-BenchmarkDotNet.md) first.

### ArrayPool and MemoryPool

- Assuming `Rent(100)` returns exactly 100 elements. It can be larger; use your own length.
- Reading old data from a rented array because you didn't track how much you wrote.
- Returning an array that did not come from that pool, or returning it twice.
- Not clearing buffers that held secrets (`clearArray: true`).

### Built-in Pools in .NET (DbContext and Connection Pooling)

- Raising `Max Pool Size` to "fix" timeouts caused by leaked connections. Fix the leak instead.
- Injecting per-request services into a pooled `DbContext` constructor. Use `AddDbContext` in that case.
- Creating `new HttpClient()` per request instead of using `IHttpClientFactory` (socket exhaustion). See [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md).

---

## Try It Yourself

1. **(Easy)** Create a `StringBuilder` pool, get a builder, append your name, print it, return it, then get one again and print its `Length`.
2. **(Easy)** Rent `ArrayPool<int>.Shared.Rent(10)` and print the actual length. Then rent 1000 and print it.
3. **(Medium)** Write a pooled `JsonBuffer` class that wraps a `MemoryStream`, implements `IResettable`, and is used through `DefaultObjectPoolProvider().Create<JsonBuffer>()` to serialize an object.

### Answers

1.
```csharp
var pool = new DefaultObjectPoolProvider().CreateStringBuilderPool();
var sb = pool.Get();
sb.Append("Asha");
Console.WriteLine(sb);              // Output: Asha
pool.Return(sb);
Console.WriteLine(pool.Get().Length); // Output: 0
```

2.
```csharp
var a = ArrayPool<int>.Shared.Rent(10);
Console.WriteLine(a.Length);        // Output: 16
ArrayPool<int>.Shared.Return(a);

var b = ArrayPool<int>.Shared.Rent(1000);
Console.WriteLine(b.Length);        // Output: 1024
ArrayPool<int>.Shared.Return(b);
```
(The exact sizes are an implementation detail: buckets are powers of two.)

3.
```csharp
using System.Text.Json;
using Microsoft.Extensions.ObjectPool;

public sealed class JsonBuffer : IResettable
{
    public MemoryStream Stream { get; } = new(capacity: 4096);
    public bool TryReset() { Stream.SetLength(0); return true; }
}

var pool = new DefaultObjectPoolProvider().Create<JsonBuffer>();
var buf = pool.Get();
try
{
    JsonSerializer.Serialize(buf.Stream, new { Id = 1, Name = "Pen" });
    Console.WriteLine(System.Text.Encoding.UTF8.GetString(buf.Stream.ToArray()));
}
finally { pool.Return(buf); }
// Output: {"Id":1,"Name":"Pen"}
```

---

## Interview Questions

### Q1. What is object pooling and when should you use it? ⭐

> **Answer:** Keeping a set of reusable objects and lending them out (`Get`) and taking them back (`Return`) instead of creating new ones. Use it for objects that are **expensive to create** or **allocated very frequently** on hot paths, after measuring. Don't use it for small, cheap objects.

---

### Q2. How does ObjectPool\<T\> work in .NET? ⭐

> **Answer:** `ObjectPool<T>` (package `Microsoft.Extensions.ObjectPool`) holds idle objects. `Get()` returns one or creates a new one via the policy's `Create()`. `Return(obj)` calls the policy's `Return()` to reset it; if that returns `true` and the pool isn't full, it is kept, otherwise it is dropped. `DefaultObjectPoolProvider` creates pools; default max retained is `ProcessorCount * 2`.

---

### Q3. What is ArrayPool\<T\> and why use it? ⭐

> **Answer:** A thread-safe pool of arrays (`ArrayPool<T>.Shared`). `Rent(n)` returns an array of at least `n` elements, and `Return` gives it back. It avoids allocating temporary buffers repeatedly, which reduces GC pressure, especially for large buffers that would land on the Large Object Heap.

---

### Q4. What are the pitfalls of ArrayPool?

> **Answer:** The array can be bigger than requested and may contain old data, so track the used length; never use it after returning; never return it twice; clear it if it held sensitive data; and always return it (in `finally`) or you lose the benefit.

---

### Q5. What is connection pooling in ADO.NET? ⭐

> **Answer:** The data provider keeps opened physical connections in a pool keyed by the exact connection string. `Close`/`Dispose` returns the connection to the pool; `Open` reuses one if available. This avoids the cost of TCP, TLS and login per request. SQL Server's default `Max Pool Size` is 100.

---

### Q6. What causes "Timeout expired ... obtaining a connection from the pool"?

> **Answer:** All pooled connections are in use and none was returned within `Connection Timeout`. Usual causes: connections not disposed (missing `using`), long transactions or slow queries holding connections, or sync-over-async blocking threads that hold connections. Fix the leak or slowness rather than just raising `Max Pool Size`.

---

### Q7. What is DbContext pooling and what are its limitations? ⭐

> **Answer:** `AddDbContextPool<T>()` reuses `DbContext` instances across requests; EF Core resets them when the scope ends. It saves per-request setup cost. Limitations: the context's constructor should take only `DbContextOptions`, and you must not keep per-request state (e.g. current tenant set in fields) unless you reset it yourself.

---

### Q8. What's the difference between AddDbContext and AddDbContextPool?

> **Answer:**

| | AddDbContext | AddDbContextPool |
|---|---|---|
| Instance per request | New, disposed at end | Taken from pool, reset and returned |
| Constructor injection of other services | Allowed | Avoid (only options) |
| Performance at high load | Good | Slightly better |

---

### Q9. Does pooling always improve performance?

> **Answer:** No. For small, short-lived objects the GC's gen 0 allocations are extremely cheap, and the pool's bookkeeping (and the risk of bugs) can make things slower. Pooling pays off for large, expensive or very hot allocations. Always benchmark.

---

### Q10. How does pooling relate to the garbage collector?

> **Answer:** Fewer allocations mean the GC runs less often, and reused objects tend to live in gen 2 instead of being created and collected repeatedly. Pooling large arrays avoids filling the Large Object Heap, which is only collected in expensive full collections. See [01-CSharp/03-Types-and-Memory](../../01-CSharp/03-Types-and-Memory/README.md) for GC details.

---

### Q11. What other pools does .NET provide out of the box?

> **Answer:** The ThreadPool, ADO.NET connection pools, EF Core `DbContext` pooling, `IHttpClientFactory` handler pooling, Kestrel's memory pool and `ArrayPool<byte>.Shared` used by streams and `System.Text.Json`, and the ASP.NET Core `StringBuilder`/`HttpContext` pooling internally.

---

Prev: [Response Caching, Output Caching and Compression](03-Response-Caching-Output-Caching-and-Compression.md) · Next: [Diagnostics with dotnet-trace, dotnet-counters and dotnet-dump](05-Diagnostics-dotnet-trace-counters-dump.md)

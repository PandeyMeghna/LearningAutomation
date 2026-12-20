# Async Performance: Avoid Blocking and Run Work in Parallel

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Avoid Blocking Calls](#1-avoid-blocking-calls)
- [2. Run Independent Work in Parallel](#2-run-independent-work-in-parallel)
- [3. Limit Concurrency](#3-limit-concurrency)
- [4. I/O-Bound vs CPU-Bound Work](#4-io-bound-vs-cpu-bound-work)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

In server apps, the biggest performance wins usually come not from faster loops but from **not wasting time waiting**. A web API spends most of each request waiting for a database, another HTTP service or a file. If a thread sits blocked during that wait (`.Result`, `.Wait()`), the server runs out of threads under load and requests start queuing - even though the CPU is almost idle. And if a request needs three independent pieces of data, fetching them one after another triples the waiting time. This note covers how to **avoid blocking calls** (and why they cause **thread pool exhaustion**), how to **run independent work in parallel** with `Task.WhenAll` (and when you must *not*), how to **limit concurrency** so you don't overload other systems, and the difference between **I/O-bound** and **CPU-bound** work.

> **Remember:** **`await`, never `.Result`/`.Wait()`.** Start independent tasks first, then `await Task.WhenAll(...)`. Parallel is only safe when the work is **independent** and the resources are **thread-safe**.

**Before you read this:** [Processes, Threads and ThreadPool](../05-Async-and-Multithreading/01-Processes-Threads-and-ThreadPool.md), [Tasks, WhenAll, WhenAny and ValueTask](../05-Async-and-Multithreading/02-Tasks-WhenAll-WhenAny-and-ValueTask.md), [Async/Await Internals, ConfigureAwait and Deadlocks](../05-Async-and-Multithreading/03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md).

---

## 1. Avoid Blocking Calls

### 🧭 In a Nutshell

A **blocking call** makes the current thread stop and wait: `task.Result`, `task.Wait()`, `task.GetAwaiter().GetResult()`, `Thread.Sleep`, or synchronous I/O like `File.ReadAllText` in a server. `await` instead **releases** the thread while waiting and continues later on any free thread.

### 🎯 Why Do We Need It?

Using `await` lets a small number of threads serve thousands of concurrent requests, because no thread is held hostage during I/O waits. Blocking ties up a **thread pool** thread (the shared set of worker threads .NET uses to run tasks and requests) for the whole wait. Under load, all pool threads end up blocked, new requests queue up, response times explode, and the pool only adds new threads slowly (roughly one or two per second). This is called **thread pool starvation** or **exhaustion**. In UI apps and old ASP.NET, blocking on async code can also cause a **deadlock** (the app freezes forever).

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A restaurant with 10 waiters. A blocking waiter takes your order to the kitchen and **stands there** until the food is ready. An async waiter hands in the order and serves other tables meanwhile. With blocking waiters, the 11th table waits even though the kitchen is half-empty.
- **Real project:** An API calls a payment service with `.Result`. It works fine in testing. On Black Friday, 500 concurrent requests block 500 threads, the pool can't grow fast enough, health checks time out, and the load balancer marks the servers as dead - a full outage caused by a few `.Result` calls.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ blocks the thread until the download finishes
string html1 = httpClient.GetStringAsync(url).Result;

// ✅ frees the thread while waiting
string html2 = await httpClient.GetStringAsync(url);
```

**Full** - async all the way down:

```csharp
// ❌ Sync-over-async: blocking at every level
public class OrderControllerBad(IOrderService service) : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id)
    {
        var order = service.GetAsync(id).Result;        // blocks a pool thread
        Thread.Sleep(100);                              // blocks again
        return Ok(order);
    }
}

// ✅ Async all the way: controller → service → repository → driver
public class OrderController(IOrderService service) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id, CancellationToken ct)
    {
        var order = await service.GetAsync(id, ct);
        await Task.Delay(100, ct);                      // async wait, no thread held
        return Ok(order);
    }
}

public class OrderService(AppDbContext db) : IOrderService
{
    public Task<Order?> GetAsync(int id, CancellationToken ct) =>
        db.Orders.AsNoTracking().FirstOrDefaultAsync(o => o.Id == id, ct);  // async driver call
}
```

What happens to the thread:

```
Blocking (.Result)                         Async (await)
-------------------------------------      -------------------------------------
Thread 7: start request                    Thread 7: start request
Thread 7: call DB ........ WAITING ....    Thread 7: call DB → returns to pool
Thread 7: ......... WAITING (200 ms) ..    (Thread 7 serves other requests)
Thread 7: DB done → continue               Thread 3: DB done → continue
1 thread busy for the full 200 ms          0 threads busy during the 200 ms wait
```

| Blocking ❌ | Async replacement ✅ |
|---|---|
| `task.Result`, `task.Wait()` | `await task` |
| `task.GetAwaiter().GetResult()` | `await task` (only acceptable in `Main` of very old code) |
| `Thread.Sleep(ms)` | `await Task.Delay(ms, ct)` |
| `File.ReadAllText` (in servers) | `await File.ReadAllTextAsync` |
| `db.Orders.ToList()` | `await db.Orders.ToListAsync()` |
| `Task.WaitAll(t1, t2)` | `await Task.WhenAll(t1, t2)` |

### 🔑 Key Takeaway

**Async all the way.** One `.Result` in the call chain brings back all the problems.

> **Memory hook:** "**await** = waiter **walks away**; **.Result** = waiter **waits there**."

---

## 2. Run Independent Work in Parallel

### 🧭 In a Nutshell

If two operations don't depend on each other, **start both first**, then wait for both with `await Task.WhenAll(...)`. The total time becomes roughly the time of the **slowest** one, not the **sum**.

### 🎯 Why Do We Need It?

Running independent I/O concurrently cuts response time. A dashboard that needs orders (300 ms), users (200 ms) and stats (400 ms) takes **900 ms** sequentially but about **400 ms** concurrently - with no extra threads, because the waiting happens in the network/database, not on threads.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Putting the rice on the stove and *then* chopping vegetables while it cooks, instead of watching the rice and only then starting to chop.
- **Real project:** An API gateway or "backend for frontend" endpoint that calls 3-4 microservices to build one page. ⚠ **Important correction:** this only works when each call uses a **thread-safe** resource. A single EF Core `DbContext` is **not** thread-safe: starting two queries on the same context at the same time throws `InvalidOperationException` ("A second operation was started on this context instance..."). Use separate contexts (`IDbContextFactory<T>`) or different services/HttpClients.

### 💻 Code: Simple First, Then Full

**Simple** - sequential vs parallel:

```csharp
using System.Diagnostics;

static async Task<string> GetOrdersAsync() { await Task.Delay(1000); return "orders"; }
static async Task<string> GetUsersAsync()  { await Task.Delay(1000); return "users"; }

var sw = Stopwatch.StartNew();
var o1 = await GetOrdersAsync();               // waits 1 s
var u1 = await GetUsersAsync();                // then waits another 1 s
Console.WriteLine($"Sequential: {sw.Elapsed.TotalSeconds:F0} s");   // Output: Sequential: 2 s

sw.Restart();
var t1 = GetOrdersAsync();                     // start both...
var t2 = GetUsersAsync();
await Task.WhenAll(t1, t2);                    // ...then wait for both
Console.WriteLine($"Parallel: {sw.Elapsed.TotalSeconds:F0} s");     // Output: Parallel: 1 s
Console.WriteLine($"{t1.Result}, {t2.Result}");                     // Output: orders, users
```

`t1.Result` after `await Task.WhenAll` is safe - the tasks are already complete, so nothing blocks. Using `await t1` is equally fine.

**Full** - typed results, separate DbContexts and error handling:

```csharp
public class DashboardService(
    IDbContextFactory<AppDbContext> dbFactory,
    IWeatherClient weather)
{
    public async Task<Dashboard> BuildAsync(int userId, CancellationToken ct)
    {
        // Each DB task gets ITS OWN DbContext (DbContext is not thread-safe)
        Task<int> orderCount = CountOrdersAsync(userId, ct);
        Task<decimal> balance = GetBalanceAsync(userId, ct);
        Task<string> forecast = weather.GetForecastAsync(ct);       // different resource (HTTP)

        try
        {
            await Task.WhenAll(orderCount, balance, forecast);
        }
        catch
        {
            // await rethrows only the FIRST exception; inspect all if you need to
            var errors = new[] { orderCount, balance, forecast }
                .Where(t => t.IsFaulted).Select(t => t.Exception!.InnerException!);
            throw new AggregateException(errors);
        }

        return new Dashboard(await orderCount, await balance, await forecast);
    }

    private async Task<int> CountOrdersAsync(int userId, CancellationToken ct)
    {
        await using var db = await dbFactory.CreateDbContextAsync(ct);
        return await db.Orders.CountAsync(o => o.UserId == userId, ct);
    }

    private async Task<decimal> GetBalanceAsync(int userId, CancellationToken ct)
    {
        await using var db = await dbFactory.CreateDbContextAsync(ct);
        return await db.Accounts.Where(a => a.UserId == userId).SumAsync(a => a.Balance, ct);
    }
}
public record Dashboard(int Orders, decimal Balance, string Forecast);
```

Timeline:

```
Sequential:  [orders 300ms][users 200ms][stats 400ms]        = 900 ms
Parallel:    [orders 300ms]
             [users 200ms]
             [stats 400ms]                                    ≈ 400 ms (slowest one)
```

| API | Behaviour |
|---|---|
| `Task.WhenAll(tasks)` ⭐ | Completes when all finish; `await` throws the first exception |
| `Task.WhenAll<T>(tasks)` | Returns `T[]` of results in the same order |
| `Task.WhenAny(tasks)` | Completes when the first one finishes (timeouts, "fastest wins") |
| `Task.WaitAll` / `WaitAny` | ❌ Blocking versions - avoid in async code |

### 🔑 Key Takeaway

**Start first, await later.** Only for work that is **independent** and uses **thread-safe or separate** resources.

---

## 3. Limit Concurrency

### 🧭 In a Nutshell

When you have **many** items (hundreds or thousands of calls), don't fire them all at once. Limit how many run at the same time with `Parallel.ForEachAsync` (`MaxDegreeOfParallelism`) or a `SemaphoreSlim`.

### 🎯 Why Do We Need It?

A limit gives you most of the speed-up while protecting other systems. `Task.WhenAll(10_000 calls)` opens thousands of connections at once, hits rate limits (HTTP 429), exhausts the database connection pool, and can crash the service you're calling.

### 💻 Code: Simple First, Then Full

**Simple** - `Parallel.ForEachAsync` (.NET 6+):

```csharp
int[] ids = Enumerable.Range(1, 100).ToArray();

await Parallel.ForEachAsync(ids,
    new ParallelOptions { MaxDegreeOfParallelism = 8 },      // at most 8 at a time
    async (id, ct) =>
    {
        await Task.Delay(50, ct);                            // simulate an HTTP call
    });
Console.WriteLine("Done");                                    // Output: Done
```

**Full** - `SemaphoreSlim` when you also need the results:

```csharp
public static async Task<IReadOnlyList<Product>> FetchAllAsync(
    HttpClient http, IEnumerable<int> ids, int maxConcurrency, CancellationToken ct)
{
    using var gate = new SemaphoreSlim(maxConcurrency);

    var tasks = ids.Select(async id =>
    {
        await gate.WaitAsync(ct);                 // wait for a free slot
        try
        {
            return await http.GetFromJsonAsync<Product>($"products/{id}", ct);
        }
        finally
        {
            gate.Release();                       // free the slot, even on error
        }
    });

    var results = await Task.WhenAll(tasks);
    return results.OfType<Product>().ToList();   // drops nulls
}
```

| Approach | Limits concurrency | Returns results | Use for |
|---|---|---|---|
| `Task.WhenAll` on all items | ❌ | ✅ | A few (2-10) independent calls |
| `Parallel.ForEachAsync` | ✅ | ❌ (collect into a concurrent collection) | Many items, side effects |
| `SemaphoreSlim` + `WhenAll` | ✅ | ✅ | Many items, need results |
| `Channel<T>` producer/consumer | ✅ | ✅ | Streams / pipelines - see [Channels](../05-Async-and-Multithreading/07-Channels-Producer-Consumer-and-Async-Streams.md) |

### 🔑 Key Takeaway

**A few calls → `WhenAll`. Many calls → limit concurrency.**

---

## 4. I/O-Bound vs CPU-Bound Work

### 🧭 In a Nutshell

**I/O-bound** work waits for something external (database, network, disk) - use `async`/`await`. **CPU-bound** work keeps the processor busy (image resizing, calculations) - use multiple cores with `Parallel.For`/PLINQ, or offload with `Task.Run` in client apps.

### 🎯 Why Do We Need It?

Picking the right tool avoids two classic mistakes: wrapping I/O in `Task.Run` (wastes a thread for nothing) and using `async` alone for heavy computation (it doesn't make math faster).

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// I/O-bound: just await the async API
string text = await File.ReadAllTextAsync("data.txt");

// CPU-bound: spread across cores
long[] squares = new long[1_000_000];
Parallel.For(0, squares.Length, i => squares[i] = (long)i * i);
Console.WriteLine(squares[999_999]);    // Output: 999998000001
```

**Full** - `Task.Run` rules:

```csharp
// ✅ Desktop/UI app: move heavy CPU work off the UI thread so the window stays responsive
private async void OnResizeClick(object sender, EventArgs e)
{
    var result = await Task.Run(() => ResizeImage(_image));   // runs on a pool thread
    _preview.Image = result;                                   // back on UI thread
}

// ❌ ASP.NET Core: Task.Run around an async call - adds a thread hop, gains nothing
public Task<Order?> GetBad(int id) => Task.Run(() => _db.Orders.FindAsync(id).AsTask());

// ✅
public async Task<Order?> GetGood(int id) => await _db.Orders.FindAsync(id);
```

| Work type | Examples | Tool |
|---|---|---|
| I/O-bound | DB queries, HTTP calls, file/network streams | `async`/`await`, `Task.WhenAll` |
| CPU-bound (client app) | Image processing, parsing big files | `await Task.Run(...)` to keep UI responsive |
| CPU-bound (data parallel) | Process millions of items | `Parallel.For/ForEach`, PLINQ - see [Parallel, PLINQ and TPL](../05-Async-and-Multithreading/06-Parallel-PLINQ-and-TPL.md) |
| CPU-bound (server request) | Heavy calc per request | Just run it; or move to a background queue |

### 🔑 Key Takeaway

**Waiting → `await`. Computing → more cores.** `Task.Run` in ASP.NET Core is almost never the answer.

---

## Where It's Used in Real Projects

**1. Product page aggregating several services**

```csharp
app.MapGet("/products/{id:int}/page", async (int id, CatalogClient catalog,
    ReviewsClient reviews, StockClient stock, CancellationToken ct) =>
{
    var product = catalog.GetAsync(id, ct);
    var rating  = reviews.GetAverageAsync(id, ct);
    var inStock = stock.GetQuantityAsync(id, ct);
    await Task.WhenAll(product, rating, inStock);

    return Results.Ok(new { Product = await product, Rating = await rating, Stock = await inStock });
});
```

**2. Nightly job syncing 20,000 customers to a CRM with a rate limit**

```csharp
await Parallel.ForEachAsync(customers,
    new ParallelOptions { MaxDegreeOfParallelism = 10, CancellationToken = ct },
    async (customer, token) => await crm.UpsertAsync(customer, token));
```

---

## Which One Should I Use?

```mermaid
flowchart TD
    A[Slow operation] --> B{Waiting on I/O?}
    B -- Yes --> C[Use async API + await]
    C --> D{Several independent calls?}
    D -- 2-10 --> E[Start all, await Task.WhenAll]
    D -- Many --> F[Parallel.ForEachAsync / SemaphoreSlim]
    D -- No --> G[Plain await]
    B -- No, CPU heavy --> H{UI app?}
    H -- Yes --> I[await Task.Run]
    H -- No --> J[Parallel.For / PLINQ or background job]
```

| Situation | Use |
|---|---|
| Waiting for one result | `await` |
| A few independent calls | `Task.WhenAll` |
| Many calls / rate limits | `Parallel.ForEachAsync` / `SemaphoreSlim` |
| First result wins / timeout | `Task.WhenAny`, `CancellationTokenSource.CancelAfter` |
| Heavy CPU in UI app | `Task.Run` |
| Heavy CPU over big data | `Parallel.For`, PLINQ |

---

## Common Mistakes

**Blocking**
- `.Result`/`.Wait()` "just here" in a controller or constructor - causes thread pool starvation under load.
- `async void` methods (except UI event handlers) - exceptions crash the process.
- `Thread.Sleep` in async code - use `await Task.Delay`.

**Parallel work**
- Awaiting each task right after starting it - that's still sequential:

```csharp
// ❌ sequential (awaits before starting the next)
var a = await GetOrdersAsync();
var b = await GetUsersAsync();
// ✅ concurrent
var ta = GetOrdersAsync();
var tb = GetUsersAsync();
await Task.WhenAll(ta, tb);
```

- Running two queries concurrently on the **same `DbContext`** - throws. Use separate contexts or run them sequentially.
- Parallelizing **dependent** steps (step 2 needs step 1's result).
- Sharing a non-thread-safe collection (`List<T>`, `Dictionary`) between parallel tasks - use `ConcurrentBag`/`ConcurrentDictionary` or return results instead.

**Concurrency / CPU**
- `Task.WhenAll` over 10,000 HTTP calls - overloads the target; limit concurrency.
- Wrapping async I/O in `Task.Run` on the server.

---

## Try It Yourself

**Exercise 1 (easy):** Fix this controller action:

```csharp
public IActionResult Get(int id)
{
    var user = _users.GetAsync(id).Result;
    var orders = _orders.GetForUserAsync(id).Result;
    return Ok(new { user, orders });
}
```

**Exercise 2 (medium):** Download 500 URLs, at most 5 at a time, and return the total number of characters.

**Exercise 3 (easy):** Why does this throw, and how do you fix it?

```csharp
var t1 = _db.Orders.CountAsync();
var t2 = _db.Customers.CountAsync();
await Task.WhenAll(t1, t2);
```

### Answers

```csharp
// 1 - async + run the two independent calls concurrently (different services/contexts)
public async Task<IActionResult> Get(int id, CancellationToken ct)
{
    var userTask = _users.GetAsync(id, ct);
    var ordersTask = _orders.GetForUserAsync(id, ct);
    await Task.WhenAll(userTask, ordersTask);
    return Ok(new { user = await userTask, orders = await ordersTask });
}

// 2
static async Task<long> TotalLengthAsync(HttpClient http, IEnumerable<string> urls, CancellationToken ct)
{
    long total = 0;
    await Parallel.ForEachAsync(urls, new ParallelOptions { MaxDegreeOfParallelism = 5, CancellationToken = ct },
        async (url, token) =>
        {
            var text = await http.GetStringAsync(url, token);
            Interlocked.Add(ref total, text.Length);     // thread-safe add
        });
    return total;
}
```

**3:** Both queries run at the same time on **one** `DbContext`, which isn't thread-safe → `InvalidOperationException`. Fix: run them sequentially (`var a = await ...; var b = await ...;`), or create two contexts with `IDbContextFactory<AppDbContext>` if the parallel speed-up really matters.

---

## Interview Questions

### Q1. ⭐ Why is `.Result` or `.Wait()` bad in ASP.NET Core?

> **Answer:** It blocks a thread pool thread for the entire I/O wait. Under load, many blocked threads cause thread pool starvation: new requests queue, latency spikes and the app may stop responding. In UI apps or classic ASP.NET with a synchronization context, it can also deadlock. Use `await` all the way.

---

### Q2. ⭐ What is thread pool starvation?

> **Answer:** A state where all thread pool threads are busy (often blocked waiting on I/O), so queued work items and requests can't start. The pool injects new threads slowly, so throughput collapses even though the CPU is mostly idle. Common causes are sync-over-async (`.Result`) and synchronous I/O.

---

### Q3. ⭐ How do you run two independent async operations concurrently?

> **Answer:** Start both without awaiting, then `await Task.WhenAll(t1, t2)` and read the results with `await t1` / `t1.Result`. Total time ≈ the slowest operation. Only do this when the operations are independent and use thread-safe resources.

---

### Q4. Can you run two queries in parallel on the same EF Core `DbContext`?

> **Answer:** No. `DbContext` is not thread-safe; a second concurrent operation throws `InvalidOperationException`. Use separate `DbContext` instances (e.g. via `IDbContextFactory<T>`) or run the queries sequentially.

---

### Q5. How does `Task.WhenAll` handle exceptions?

> **Answer:** The returned task faults if any task faults. `await` rethrows only the first exception; all exceptions are available in the `Task.WhenAll` task's `Exception.InnerExceptions` (or on each task).

---

### Q6. How do you limit the number of concurrent async operations?

> **Answer:** Use `Parallel.ForEachAsync` with `MaxDegreeOfParallelism`, a `SemaphoreSlim` around each call combined with `Task.WhenAll`, or a bounded `Channel<T>` with a fixed number of consumers.

---

### Q7. When should you use `Task.Run`?

> **Answer:** To offload CPU-bound work from a UI thread in client apps. Not to wrap I/O-bound async calls, and generally not in ASP.NET Core request code, where it just moves work to another pool thread with extra overhead.

---

### Q8. Does `async` make code faster?

> **Answer:** Not for a single operation - it adds a small overhead. It improves **scalability** (more concurrent requests with fewer threads) and enables **concurrency** (overlapping independent waits), which reduces total latency.

---

Prev: [Performance Tips: Allocations, StringBuilder and LINQ Cost](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md) · Up: [Performance](README.md) · Next: [Benchmarking with BenchmarkDotNet](03-Benchmarking-with-BenchmarkDotNet.md)

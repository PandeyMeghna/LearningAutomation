# Parallel.For / ForEach, PLINQ and the TPL

## What Is This About?

Modern CPUs have 4, 8, 16 or more cores, but a normal `for` loop runs on just **one**. When you have a lot of **CPU-heavy, independent** work (resizing 5,000 images, hashing a million records, running a simulation), you can split it across all cores and finish several times faster. This is called **data parallelism**: the same operation on many items at once.

The **Task Parallel Library (TPL)** is the set of .NET types that make this easy: `Task`, the `Parallel` class (`For`, `ForEach`, `Invoke`, `ForEachAsync`) and **PLINQ** (Parallel LINQ, `AsParallel()`). This note covers how each one splits the work, how to control and stop it, how to avoid bugs with shared data, and when parallel code is actually **slower**.

| Tool | One-line summary |
|---|---|
| **TPL** | The whole family: Task, Parallel, PLINQ, TaskScheduler, Dataflow |
| **`Parallel.For` / `ForEach`** | A parallel `for` / `foreach` loop for CPU work; **blocks** until all items are done |
| **`Parallel.Invoke`** | Run a few different methods in parallel |
| **`Parallel.ForEachAsync`** (.NET 6+) | Parallel loop for **async / I/O** work with a limit on how many run at once |
| **PLINQ** | Add `.AsParallel()` to a LINQ query to run it on all cores |

> **Remember:** Parallel loops are for **CPU-bound, independent** items. They're a bad fit for tiny work items, shared data, or I/O (use async for I/O). `Parallel.For` **blocks** the caller, so don't call it on the UI thread.

---

## 1. The TPL at a Glance

The TPL lives in `System.Threading.Tasks`. All of its parts schedule work on the **ThreadPool**.

```
                Task Parallel Library (System.Threading.Tasks)
 +-----------------+--------------------+------------------+---------------------+
 | Task / Task<T>  | Parallel class     | PLINQ            | TPL Dataflow        |
 | (different jobs | For, ForEach,      | AsParallel(),    | (NuGet) pipelines   |
 |  at once)       | Invoke,            | WithDegreeOf...  | of processing blocks|
 |                 | ForEachAsync       |                  |                     |
 +-----------------+--------------------+------------------+---------------------+
                     all run on: TaskScheduler.Default -> ThreadPool
```

| Kind | Meaning | Tool |
|---|---|---|
| **Task parallelism** | **Different** operations at the same time | `Task.Run` + `Task.WhenAll`, `Parallel.Invoke` |
| **Data parallelism** | The **same** operation on many items | `Parallel.For/ForEach`, PLINQ |

---

## 2. Parallel.For and Parallel.ForEach

`Parallel.For` and `Parallel.ForEach` are parallel versions of `for` and `foreach`. They split the items into groups and run the loop body on several ThreadPool threads at once. The call returns only when **every** item has been processed.

**Tech comparison:** It's like a **MapReduce / Spark** job, which splits a big dataset across many machines. `Parallel.ForEach` does the same thing across the cores of one machine.

```csharp
foreach (var file in imageFiles)          // normal loop: 1 core busy, the rest idle
    ResizeImage(file);

Parallel.ForEach(imageFiles, file =>      // parallel loop: all cores busy
    ResizeImage(file));
```

### How it works internally

- The input is split into **partitions** (chunks of items).
- Chunks run on ThreadPool threads, **and the calling thread helps too**.
- Idle workers take more chunks (work stealing), so fast workers do more.
- **The order is not guaranteed**: item 7 may finish before item 2.

```
Parallel.For(0, 12, ...) on 4 cores

Caller thread: [0][1][2]
Pool thread 1: [3][4][5]
Pool thread 2: [6][7][8]
Pool thread 3: [9][10][11]
                  -> returns when all 12 are done
```

### Code: easy way

```csharp
Parallel.For(0, 10, i =>                         // like for (int i = 0; i < 10; i++)
{
    Console.WriteLine($"Item {i} on thread {Environment.CurrentManagedThreadId}");
});                                              // order of output is random
```

### Code: full way (limit, cancel, stop early)

```csharp
using var cts = new CancellationTokenSource();
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 4,                   // at most 4 items at the same time
    CancellationToken = cts.Token                 // allows canceling the whole loop
};

try
{
    Parallel.ForEach(orders, options, (order, state) =>
    {
        if (order.IsCorrupt)
        {
            state.Stop();                         // don't start any new items
            return;
        }
        Process(order);
    });
}
catch (OperationCanceledException) { Console.WriteLine("Canceled"); }
catch (AggregateException ae)                     // errors from the loop body
{
    foreach (var e in ae.InnerExceptions) Log(e);
}
```

### Summing safely with a local value per worker

A shared total updated with a lock is **correct but slow**, because threads keep waiting for each other:

```csharp
long total = 0;
Parallel.For(0, 10_000_000, i => { lock (gate) total += i; });   // millions of lock waits
```

Better: each worker keeps its **own subtotal** and adds it to the total **once** at the end:

```csharp
long total = 0;
Parallel.For(0, 10_000_000,
    () => 0L,                                    // localInit: each worker starts at 0
    (i, state, subtotal) => subtotal + i,        // body: add to MY subtotal (no locking)
    subtotal => Interlocked.Add(ref total, subtotal)); // localFinally: merge once per worker
```

```
4 workers, numbers 0..7
W1: 0 + 1 = 1   -> total = 1
W2: 2 + 3 = 5   -> total = 6
W3: 4 + 5 = 9   -> total = 15
W4: 6 + 7 = 13  -> total = 28
Only 4 atomic adds instead of 8 lock waits
```

### Methods explained

| Method | What it does in simple words |
|---|---|
| `Parallel.For(from, to, body)` | Parallel `for (i = from; i < to; i++)` |
| `Parallel.For(from, to, localInit, body, localFinally)` | Same, with a private running value per worker |
| `Parallel.ForEach(items, body)` | Parallel `foreach` |
| `Parallel.Invoke(a, b, c)` | Run a few different methods in parallel, wait for all |
| `Parallel.ForEachAsync(items, options, asyncBody)` | Parallel **async** loop; returns a `Task` |

| Option / state | What it does |
|---|---|
| `MaxDegreeOfParallelism` | Max items running at once (`-1` = let .NET decide, the default) |
| `CancellationToken` | Cancel the whole loop (`OperationCanceledException`) |
| `state.Stop()` | Stop as soon as possible; running items finish, no new ones start |
| `state.Break()` | Finish all items with a **lower index**, then stop (like `break` in a normal loop) |
| `ParallelLoopResult.IsCompleted` | `true` if the loop ran over every item |

### Parallel.Invoke

```csharp
Parallel.Invoke(                     // three different jobs at the same time
    () => BuildSearchIndex(),
    () => GenerateThumbnails(),
    () => ComputeStatistics());      // returns when all three are done
```

### Parallel.ForEachAsync: for I/O work

```csharp
await Parallel.ForEachAsync(urls,
    new ParallelOptions { MaxDegreeOfParallelism = 8 },   // at most 8 downloads at once
    async (url, ct) =>
    {
        string html = await http.GetStringAsync(url, ct); // no thread blocked while waiting
        await SaveAsync(url, html, ct);
    });
```

> Never pass an `async` lambda to the normal `Parallel.ForEach`. It turns into `async void`: the loop finishes immediately and exceptions crash the app. Use `ForEachAsync`.

### Where it's used in real projects

- **Batch image / document processing**: thumbnails, PDF rendering, OCR.
- **Financial / scientific calculations**: risk numbers for thousands of portfolios.

```csharp
var results = new ConcurrentBag<RiskResult>();            // thread-safe collection for results
Parallel.ForEach(portfolios, p =>
    results.Add(RiskEngine.Calculate(p)));                // CPU-heavy, independent per portfolio
```

---

## 3. PLINQ (Parallel LINQ)

PLINQ runs a LINQ query on **several cores**. You add `.AsParallel()` to the source, and the operators after it (`Where`, `Select`, `Sum`, ...) run in parallel. It's the easiest way to parallelize code that is already written as a LINQ query.

### How it works

1. **Partition**: split the source into chunks.
2. Each worker runs the query operators on its chunk.
3. **Merge**: combine the results (and restore the order if you asked for it).

```mermaid
flowchart LR
    S[Source] --> P{Partition}
    P --> W1["Worker 1: Where + Select"]
    P --> W2["Worker 2: Where + Select"]
    P --> W3["Worker 3: Where + Select"]
    W1 --> M[Merge]
    W2 --> M
    W3 --> M
    M --> R[Result]
```

### Code: easy way

```csharp
List<int> primes = Enumerable.Range(1, 5_000_000)
    .AsParallel()                 // from here on, run on all cores
    .Where(IsPrime)               // IsPrime runs in parallel
    .ToList();                    // order is NOT guaranteed
```

### Code: full way

```csharp
var scores = customers
    .AsParallel()
    .AsOrdered()                                  // keep the original order in the result
    .WithDegreeOfParallelism(4)                   // use at most 4 cores
    .WithCancellation(token)                      // allow canceling
    .Where(c => c.IsActive)
    .Select(c => new { c.Id, Score = ComputeScore(c) }) // CPU-heavy part
    .ToList();

// ForAll: run an action on each result in parallel, without merging (fastest)
customers.AsParallel()
         .Where(c => c.NeedsEmail)
         .ForAll(c => emailQueue.Enqueue(c));     // emailQueue must be thread-safe
```

### Methods explained

| Method | What it does in simple words |
|---|---|
| `AsParallel()` | Make the rest of the query parallel |
| `AsSequential()` | Go back to normal single-thread LINQ |
| `AsOrdered()` | Keep the original order (costs some speed) |
| `WithDegreeOfParallelism(n)` | Use at most `n` cores |
| `WithCancellation(token)` | Allow canceling the query |
| `WithExecutionMode(ForceParallelism)` | Always run in parallel, even if PLINQ thinks sequential is faster |
| `ForAll(action)` | Run an action on every item in parallel, no merge step |

### Common mistakes

```csharp
// 1. Adding to a normal List from parallel code
var list = new List<int>();
numbers.AsParallel().ForAll(n => list.Add(n));       // RACE: List is not thread-safe
var safe = numbers.AsParallel().Select(n => n).ToList(); // OK: PLINQ builds the list safely

// 2. Very cheap work: splitting and merging costs more than it saves
var sum = Enumerable.Range(1, 100).AsParallel().Sum(); // slower than without AsParallel

// 3. On an EF Core query, AsParallel loads all rows into memory first. It doesn't make SQL parallel.
```

### Where it's used in real projects

**Processing data already in memory**, such as big log files or in-memory analytics:

```csharp
var errorsPerService = File.ReadLines("app.log")
    .AsParallel()
    .Select(ParseLine)                          // parse lines on all cores
    .Where(l => l.Level == "ERROR")
    .GroupBy(l => l.Service)
    .ToDictionary(g => g.Key, g => g.Count());  // { "Orders": 12, "Payments": 3 }
```

---

## 4. When Parallel Code Is Slower

| Situation | Why it hurts | Better |
|---|---|---|
| Very small work per item | Overhead of splitting is bigger than the work | Normal loop |
| A lock in the loop body | Threads keep waiting for each other | Local subtotal (`localInit`/`localFinally`) |
| I/O work (HTTP, DB) | Blocks pool threads while waiting | `Task.WhenAll` / `Parallel.ForEachAsync` |
| Inside an ASP.NET Core request | Takes threads away from other requests | Usually keep it sequential |
| Called on the UI thread | `Parallel.For` blocks until done, so the UI freezes | `await Task.Run(() => Parallel.For(...))` |

**Amdahl's law** in simple words: if 20% of the work must stay sequential, even unlimited cores can make it at most 5x faster. Always **measure** before and after:

```csharp
var sw = Stopwatch.StartNew();
Parallel.ForEach(items, Work);
Console.WriteLine($"Parallel: {sw.ElapsedMilliseconds} ms");  // compare with the normal loop
```

---

## 5. Which One Should I Use?

```mermaid
flowchart TD
    A[Many items to process] --> B{CPU-bound or I/O-bound?}
    B -- I/O --> C{Need a limit on concurrent calls?}
    C -- Yes --> D[Parallel.ForEachAsync]
    C -- No, few items --> E[Task.WhenAll]
    B -- CPU --> F{Already a LINQ query that returns results?}
    F -- Yes --> G["PLINQ (AsParallel)"]
    F -- No --> H{Index-based?}
    H -- Yes --> I[Parallel.For]
    H -- No --> J[Parallel.ForEach]
```

| | `Parallel.For/ForEach` | PLINQ | `Parallel.ForEachAsync` | `Task.WhenAll` |
|---|---|---|---|---|
| Work type | CPU | CPU | I/O (async) | I/O or mixed |
| Blocks the caller | Yes | Yes | No | No |
| Returns results | No (use a concurrent collection) | Yes | No | Yes |
| Concurrency limit | `MaxDegreeOfParallelism` | `WithDegreeOfParallelism` | `MaxDegreeOfParallelism` | None |
| Order | Not guaranteed | Optional (`AsOrdered`) | Not guaranteed | Results in input order |

---

## 6. Interview Questions

### Q1. What is the TPL?

> **Answer:** The Task Parallel Library: `Task`, `Parallel`, `TaskScheduler`, PLINQ and Dataflow. It gives high-level ways to run work in parallel on top of the ThreadPool.

---

### Q2. What is the difference between `Parallel.ForEach` and `Task.WhenAll`?

> **Answer:** `Parallel.ForEach` is for CPU work. It splits the data across cores, blocks until done, and can limit parallelism. `Task.WhenAll` awaits many already-started tasks (usually I/O) without blocking, and has no built-in limit.

---

### Q3. Is the order of iterations guaranteed in `Parallel.For`?

> **Answer:** No. Items run on different threads in any order. If you need ordered results, write them into an array by index, or use PLINQ with `AsOrdered()`.

---

### Q4. What's the difference between `Stop()` and `Break()`?

> **Answer:** `Stop()` stops as soon as possible; no new items start. `Break()` makes sure all items with a lower index than the current one still run, like `break` in a normal loop.

---

### Q5. Why shouldn't you pass an async lambda to `Parallel.ForEach`?

> **Answer:** It becomes `async void`. Each item counts as done at its first `await`, the loop returns too early, and exceptions can't be caught. Use `Parallel.ForEachAsync`.

---

### Q6. How do you safely compute a sum with `Parallel.For`?

> **Answer:** Use the overload with `localInit` and `localFinally`. Each worker adds to its own subtotal without locking, and the subtotals are combined once with `Interlocked.Add`. Or simply use PLINQ `.Sum()`.

---

### Q7. When is PLINQ slower than normal LINQ?

> **Answer:** When each item's work is cheap, the collection is small, or you need ordering. The cost of splitting and merging is then larger than the gain. Always measure.

---

### Q8. What does `MaxDegreeOfParallelism` do and why set it?

> **Answer:** It limits how many items run at the same time. Set it to protect shared resources (DB, API rate limits) or to leave CPU for other work on a server.

---

### Q9. What exception does a failing `Parallel.For` throw?

> **Answer:** An `AggregateException` containing every exception thrown by the items. When one item fails, no new items start; running ones finish and then the exception is thrown. Cancellation throws `OperationCanceledException`.

---

### Q10. Should you use `Parallel.For` inside an ASP.NET Core request?

> **Answer:** Usually not. The server already uses the ThreadPool to handle many requests at once, so a parallel loop in one request takes threads from other requests and can lower total throughput. Move heavy CPU work to a background job instead.

---

Prev: [lock, Monitor, Mutex, Semaphore, Interlocked and volatile](05-Locks-Semaphores-Interlocked-and-volatile.md) · Up: [Async & Multithreading](README.md) · Next: [Channels, Producer-Consumer and Async Streams](07-Channels-Producer-Consumer-and-Async-Streams.md)

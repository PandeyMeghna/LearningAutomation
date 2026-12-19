# Tasks, Task.Run, WhenAll, WhenAny and ValueTask

## What Is This About?

Threads let code run at the same time, but they are hard to use directly: a thread can't return a value, its exceptions crash the app, and waiting for it blocks the caller. The **Task Parallel Library (TPL)** fixes this with `Task` and `Task<T>`: an object that represents **an operation that will finish in the future**, with its result or its error. A Task can be CPU work running on the ThreadPool, or an I/O operation (an HTTP call, a DB query) that uses **no thread at all** while it waits.

This note covers what a Task is and how it differs from a Thread, how to start CPU work with `Task.Run`, how to combine tasks with `Task.WhenAll` and `Task.WhenAny`, and when to use the lighter `ValueTask`.

| Concept | One-line summary |
|---|---|
| **`Task` / `Task<T>`** | A **promise** of a future result (or exception). It is not a thread |
| **`Task.Run`** | Run CPU-bound code on a ThreadPool thread |
| **`Task.WhenAll`** | A task that finishes when **all** given tasks finish |
| **`Task.WhenAny`** | A task that finishes when the **first** given task finishes |
| **`ValueTask<T>`** | A struct version of `Task<T>` that avoids memory allocation when the result is usually ready immediately |

> **Remember:** A Thread is a **worker**; a Task is a **piece of work** with a result. `Task` is C#'s version of JavaScript's `Promise`: `Task.WhenAll` = `Promise.all`, `Task.WhenAny` = `Promise.race`.

---

## 1. What Is a Task?

A `Task` is an object that tracks an operation: is it still running, did it finish, what is the result, and did it fail? You start the operation, get the Task back immediately, and later `await` it to get the result. Methods that return a Task are usually named with the `Async` suffix, like `GetStringAsync`.

**Why not just use a Thread?** Compare getting one number back:

```csharp
// With a Thread: manual result variable, manual error handling, blocking wait
int result = 0;
var t = new Thread(() => result = Compute());
t.Start();
t.Join();                                     // blocks the caller until done

// With a Task: result, errors and non-blocking wait are built in
int result2 = await Task.Run(() => Compute()); // exceptions are rethrown here too
```

### How it works internally

A Task object holds:

| Part | Meaning |
|---|---|
| **Status** | `WaitingToRun`, `Running`, `RanToCompletion`, `Faulted`, `Canceled` ... |
| **Result** | The value, for `Task<T>`, once finished |
| **Exception** | The error, if it failed |
| **Continuations** | A list of "code to run when I finish"; this is what `await` adds to |

```mermaid
stateDiagram-v2
    [*] --> WaitingToRun: Task.Run
    [*] --> WaitingForActivation: async method / I/O
    WaitingToRun --> Running
    Running --> RanToCompletion: success
    Running --> Faulted: exception
    Running --> Canceled: canceled
    WaitingForActivation --> RanToCompletion
    WaitingForActivation --> Faulted
    WaitingForActivation --> Canceled
```

There are two kinds of tasks:

| Kind | Example | Uses a thread while running? |
|---|---|---|
| **CPU-bound** | `Task.Run(() => CalculatePrimes())` | **Yes**, a ThreadPool thread runs the code |
| **I/O-bound** | `http.GetStringAsync(url)` | **No**. The OS tells .NET when the data arrives |

### Code

```csharp
Task<int> t = Task.Run(() => Enumerable.Range(1, 1000).Sum()); // start CPU work on the pool

Console.WriteLine(t.Status);    // WaitingToRun or Running
int sum = await t;              // wait without blocking, then get the result
Console.WriteLine(t.Status);    // RanToCompletion

Task<int> ready = Task.FromResult(5);  // a task that is already finished (no thread used)
Task done = Task.CompletedTask;        // an already finished task with no result
await Task.Delay(1000);                // a task that finishes after 1 second (no thread blocked)
```

### TaskCompletionSource: create your own Task

`TaskCompletionSource<T>` lets **you** decide when a Task finishes. It's used to turn old event-based or callback-based APIs into something you can `await`.

```csharp
Task<string> WaitForMessageAsync(MessageBus bus)
{
    var tcs = new TaskCompletionSource<string>();      // creates an unfinished Task
    bus.MessageReceived += (s, msg) => tcs.TrySetResult(msg); // finish it when the event fires
    return tcs.Task;                                   // caller can now: await WaitForMessageAsync(bus)
}
```

### Methods explained

| Member | What it does in simple words |
|---|---|
| `await task` | Wait **without blocking** and get the result (or the exception) |
| `Task.Run(func)` | Run code on a ThreadPool thread |
| `Task.FromResult(x)` | A task that is already finished with value `x` |
| `Task.CompletedTask` | An already finished task without a value |
| `Task.Delay(ms)` | A task that finishes after a time; no thread is blocked |
| `task.Status`, `IsCompleted`, `IsFaulted`, `IsCanceled` | Check the state |
| `task.Result` / `task.Wait()` | **Blocking** wait. Avoid (see [deadlocks](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)) |
| `task.WaitAsync(timeout)` (.NET 6+) | Await with a time limit |
| `tcs.TrySetResult / TrySetException / TrySetCanceled` | Finish a `TaskCompletionSource` task |

---

## 2. Thread vs Task

| | `Thread` | `Task` |
|---|---|---|
| What it is | An OS worker | A piece of work with a result |
| Return value | No | Yes, `Task<T>` |
| Exceptions | Crash the process if unhandled | Stored and rethrown on `await` |
| Waiting | `Join()` blocks | `await` doesn't block |
| Combining | Manual | `WhenAll`, `WhenAny` |
| Cancellation | Manual flags | `CancellationToken` |
| Cost | ~1 MB stack, slow to create | Small object, runs on pooled threads |
| I/O waits | Blocks the thread | Uses **no thread** while waiting |
| Use for | Dedicated long-running loops | Almost everything else |

---

## 3. Task.Run

`Task.Run` puts a method on the **ThreadPool** queue and returns a Task for it. Use it to move **CPU-heavy** work off a thread that must stay free, mainly the **UI thread** in desktop apps, so the window doesn't freeze.

```csharp
private async void OnCalculateClick(object sender, EventArgs e)
{
    resultLabel.Text = "Working...";                              // runs on the UI thread
    long primes = await Task.Run(() => CountPrimes(10_000_000));  // heavy work runs on a pool thread
    resultLabel.Text = $"Found {primes}";                         // back on the UI thread
}
```

### Task.Run vs Task.Factory.StartNew

| | `Task.Run` | `Task.Factory.StartNew` |
|---|---|---|
| Scheduler | Always the ThreadPool | `TaskScheduler.Current` (can surprise you) |
| Async lambdas | Handled correctly | Returns `Task<Task<T>>`; needs `.Unwrap()` |
| Extra options | None | `LongRunning` (own thread), etc. |
| Use | **Default choice** | Only when you need options like `LongRunning` |

### Common mistakes

```csharp
// Wrapping I/O in Task.Run: uses a pool thread for nothing
var data = await Task.Run(() => http.GetStringAsync(url));  // pointless
var data2 = await http.GetStringAsync(url);                 // correct

// In ASP.NET Core you're already on a pool thread; Task.Run only adds overhead.
```

### Where it's used in real projects

**Desktop apps** (WPF, WinForms, MAUI): image processing, PDF generation and big calculations are pushed off the UI thread.

```csharp
var thumbnails = await Task.Run(() => images.Select(ResizeToThumbnail).ToList());
```

---

## 4. Task.WhenAll

`Task.WhenAll(tasks)` returns one Task that finishes when **all** the given tasks have finished. It's how you run several independent async operations **at the same time** and wait for all of them. It's the C# version of JavaScript's `Promise.all`.

### The problem it solves

```csharp
var user    = await GetUserAsync(id);     // 1s
var orders  = await GetOrdersAsync(id);   // 1s, starts only after user is loaded
var reviews = await GetReviewsAsync(id);  // 1s
// Total: 3 seconds, even though the three calls don't depend on each other
```

### Code

```csharp
Task<User>         userTask    = GetUserAsync(id);    // start all three (no await yet)
Task<List<Order>>  ordersTask  = GetOrdersAsync(id);
Task<List<Review>> reviewsTask = GetReviewsAsync(id);

await Task.WhenAll(userTask, ordersTask, reviewsTask); // wait for all: ~1 second in total

var user = userTask.Result;      // safe: the task is already finished, so .Result doesn't block
```

```csharp
// Same result type: WhenAll returns all results as an array, in the SAME order as the input
int[] ids = { 1, 2, 3 };
Product[] products = await Task.WhenAll(ids.Select(id => GetProductAsync(id)));
```

```
Sequential:  [User 1s][Orders 1s][Reviews 1s]   = 3s
WhenAll:     [User 1s   ]
             [Orders 1s ]
             [Reviews 1s]                       = 1s (time of the slowest)
```

### Exceptions

- `WhenAll` waits for **all** tasks, even if one fails early.
- `await` rethrows only the **first** exception. All of them are in the WhenAll task's `.Exception`.

```csharp
Task all = Task.WhenAll(t1, t2, t3);
try { await all; }
catch
{
    foreach (var ex in all.Exception!.InnerExceptions) Log(ex);  // every failure
}
```

> `WhenAll` over 10,000 HTTP calls starts **all 10,000 at once**. To limit it, use `Parallel.ForEachAsync` or `SemaphoreSlim` (see [Synchronization](05-Locks-Semaphores-Interlocked-and-volatile.md)).

### Where it's used in real projects

A **dashboard API** that calls several microservices at the same time, or **uploading many files** at once:

```csharp
await Task.WhenAll(files.Select(f => blobClient.UploadAsync(f.Name, f.Stream))); // all uploads in parallel
```

---

## 5. Task.WhenAny

`Task.WhenAny(tasks)` finishes as soon as **any one** task finishes (success, failure or cancel), and gives you back **that task**. The other tasks **keep running** unless you cancel them. It's the C# version of JavaScript's `Promise.race`.

```csharp
// 1. Timeout: whichever finishes first wins
Task<string> work = http.GetStringAsync(url);
Task winner = await Task.WhenAny(work, Task.Delay(3000));  // HTTP call vs a 3s timer

if (winner == work)
    Console.WriteLine(await work);   // await the winner to get the result (or its exception)
else
    Console.WriteLine("Timed out");  // note: the HTTP call is still running

// Simpler in .NET 6+:
string s = await http.GetStringAsync(url).WaitAsync(TimeSpan.FromSeconds(3)); // throws TimeoutException
```

```csharp
// 2. Handle results in the order they finish (not the order they started)
var tasks = ids.Select(GetPriceAsync).ToList();
while (tasks.Count > 0)
{
    Task<decimal> done = await Task.WhenAny(tasks); // the next one to finish
    tasks.Remove(done);                              // don't wait for it again
    Console.WriteLine(await done);                   // its result
}
```

### Methods explained

| Method | What it does | Returns |
|---|---|---|
| `Task.WhenAll(tasks)` | Finishes when **all** are done | `Task` or `Task<T[]>` (results in input order) |
| `Task.WhenAny(tasks)` | Finishes when the **first** is done | The task that finished first |
| `Task.WaitAll(tasks)` | **Blocking** version of WhenAll. Avoid in async code | `void` |
| `Task.WaitAny(tasks)` | **Blocking** version of WhenAny | Index of the first task |
| `Task.WhenEach(tasks)` (.NET 9) | Gives the tasks one by one as they finish | `IAsyncEnumerable<Task<T>>` |

### Where it's used in real projects

- **Timeouts** around a third-party call that doesn't accept a `CancellationToken`.
- **Calling two replicas** of a service and using the faster answer (then cancel the slower one).

---

## 6. ValueTask

`ValueTask<T>` is a **struct** alternative to `Task<T>`. It's meant for methods that **usually finish immediately** (for example, return from a cache) and only sometimes need to really wait.

### The problem it solves

`Task<T>` is a **class**, so every call creates a new object on the heap, even when the result is already known. On a hot path called millions of times, this creates a lot of garbage for the Garbage Collector (GC) to clean up.

```csharp
public async Task<Product> GetAsync(int id)
{
    if (_cache.TryGetValue(id, out var p)) return p; // 99% of calls end here, but still allocate a Task
    return await _db.LoadAsync(id);
}
```

### How it works

`ValueTask<T>` holds **either** the result directly (no allocation) **or** a real `Task<T>` (when it has to wait).

```csharp
public async ValueTask<Product> GetAsync(int id)     // only the return type changed
{
    if (_cache.TryGetValue(id, out var p)) return p; // cache hit: no heap allocation
    return await _db.LoadAsync(id);                  // cache miss: wraps a real Task
}

var product = await _repo.GetAsync(5);               // the caller awaits it like a normal Task
```

### Rules (important)

| Rule | Why |
|---|---|
| **Await it only once** | The object behind it may be reused for another call |
| **Don't await it from two places at once** | Same reason |
| Need `WhenAll` or several awaits? Call **`.AsTask()`** | Converts it to a normal `Task<T>` |

```csharp
ValueTask<int> vt = ReadAsync();
int a = await vt;
int b = await vt;          // WRONG: second await of the same ValueTask

await Task.WhenAll(ReadAsync().AsTask(), ReadAsync().AsTask()); // RIGHT: convert first
```

### Task vs ValueTask

| | `Task<T>` | `ValueTask<T>` |
|---|---|---|
| Type | Class (heap) | Struct |
| Allocates when result is ready immediately | Yes | **No** |
| Await multiple times | Yes | **No** |
| `WhenAll` / `WhenAny` | Yes | Only via `.AsTask()` |
| Default choice | **Yes** | Only on measured hot paths |

### Where it's used in real projects

- **.NET itself**: `Stream.ReadAsync(Memory<byte>)`, `ChannelReader.ReadAsync`, `IAsyncDisposable.DisposeAsync`.
- **Caching layers** where most calls are served from memory.

---

## 7. Which One Should I Use?

```mermaid
flowchart TD
    A[What are you doing?] --> B[I/O: HTTP, DB, file]
    A --> C[CPU-heavy calculation]
    A --> D[Several independent async operations]
    B --> B1["await the Async method directly (no Task.Run)"]
    C --> C1["Task.Run (to keep UI free)"]
    D --> D1{What do you need?}
    D1 -- All results --> D2[Task.WhenAll]
    D1 -- First result / timeout --> D3["Task.WhenAny or WaitAsync"]
    D1 -- Thousands, with a limit --> D4[Parallel.ForEachAsync]
```

| Situation | Use |
|---|---|
| Normal async method | `Task` / `Task<T>` |
| Hot path that usually returns immediately | `ValueTask<T>` |
| Turn an event/callback API into a Task | `TaskCompletionSource<T>` |
| Wait for all results | `await Task.WhenAll` |
| First result or timeout | `Task.WhenAny`, `WaitAsync` |
| Never in async code | `.Result`, `.Wait()`, `Task.WaitAll` |

---

## 8. Interview Questions

### Q1. What is the difference between a Thread and a Task?

> **Answer:** A Thread is an OS worker. A Task is an object representing an operation that finishes in the future. It may run on a ThreadPool thread (CPU work) or use no thread at all (I/O). Tasks support return values, exceptions, cancellation, `await` and combining with `WhenAll`, and they're much cheaper.

---

### Q2. Does every Task run on a separate thread?

> **Answer:** No. `Task.Run` uses a pool thread, but I/O tasks like `GetStringAsync` use no thread while waiting. `Task.FromResult` runs nothing. An `async` method runs on the caller's thread until its first `await` of an unfinished task.

---

### Q3. When should you use `Task.Run`?

> **Answer:** To move CPU-heavy work off a thread that must stay free, mainly the UI thread. Don't wrap I/O calls in it, and avoid it in ASP.NET Core request code, where you're already on a pool thread.

---

### Q4. What is the difference between `Task.Run` and `Task.Factory.StartNew`?

> **Answer:** `Task.Run` always uses the ThreadPool and handles async lambdas correctly. `StartNew` uses the current scheduler by default and returns `Task<Task<T>>` for async lambdas. Use `StartNew` only for options like `LongRunning`.

---

### Q5. What is the difference between `Task.WhenAll` and `Task.WaitAll`?

> **Answer:** `WhenAll` returns a Task you `await` (non-blocking) and gives the results as an array. `WaitAll` **blocks** the thread and throws `AggregateException`. In async code always use `WhenAll`.

---

### Q6. If two tasks fail inside `Task.WhenAll`, what does `await` throw?

> **Answer:** Only the first exception. All exceptions are available in the WhenAll task's `Exception.InnerExceptions`, so keep a reference to that task if you need them all.

---

### Q7. Does `Task.WhenAny` cancel the other tasks?

> **Answer:** No, they keep running. Cancel them yourself with a shared `CancellationTokenSource`. Also, `WhenAny` doesn't throw; you must `await` the returned task to get its result or exception.

---

### Q8. What is `ValueTask` and when should you use it?

> **Answer:** A struct that holds either a ready result or a Task. It avoids a heap allocation when a method usually completes immediately (e.g. cache hits). Use it only on measured hot paths; `Task` is the default.

---

### Q9. What are the rules for using `ValueTask`?

> **Answer:** Await it only once, never from two places at the same time, and don't call `.Result` before it's finished. If you need more, call `.AsTask()` once and use the Task.

---

### Q10. How do you run 3 independent async calls faster?

> **Answer:** Start all three without awaiting, then `await Task.WhenAll(...)`. The total time becomes the time of the slowest call instead of the sum.

```csharp
var a = GetAAsync(); var b = GetBAsync(); var c = GetCAsync(); // all three start now
await Task.WhenAll(a, b, c);                                    // wait for all
```

---

### Q11. Why should you avoid `async void`?

> **Answer:** The caller can't await it, can't know when it finishes, and can't catch its exceptions; an exception crashes the process. Use `async Task`, except for event handlers.

---

Prev: [Processes, Threads and the ThreadPool](01-Processes-Threads-and-ThreadPool.md) · Up: [Async & Multithreading](README.md) · Next: [async/await Internals, ConfigureAwait and Deadlocks](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)

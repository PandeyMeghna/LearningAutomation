# Cancellation, Timeouts and Async Exceptions

## What Is This About?

Async work often needs to **stop early**: the user clicks "Cancel", the browser closes the HTTP connection, the app shuts down, or a call to another service takes too long. .NET handles this with **cooperative cancellation**: you pass a `CancellationToken` down through your methods, and the code checks it and stops at a safe point. Async work can also **fail**, and exceptions behave differently in Tasks than in normal code: they are stored inside the Task, sometimes wrapped in an `AggregateException`, and can even be lost if nobody awaits the Task.

This note covers `CancellationTokenSource` and `CancellationToken`, how to add timeouts, how exceptions travel through `await`, `.Result`, `WhenAll` and `async void`, and how to work with `AggregateException`.

| Concept | One-line summary |
|---|---|
| **`CancellationTokenSource` (CTS)** | The object that **requests** cancellation with `Cancel()` |
| **`CancellationToken`** | Passed to methods so they can **check** whether cancellation was requested |
| **Timeout** | A CTS that cancels itself after some time (`CancelAfter`) |
| **`OperationCanceledException`** | The exception thrown when work stops because of cancellation |
| **`AggregateException`** | One exception that holds a **list** of exceptions from Tasks |

> **Remember:** Cancellation is a **request**, not a kill switch: the source asks, the token carries the request, your code decides when to stop. `await` gives you the **real** exception; `.Result` / `.Wait()` give you an **AggregateException** wrapper.

---

## 1. CancellationToken

A `CancellationToken` is a small struct that methods receive as a parameter. It answers one question: **"has someone asked me to stop?"** The token is created by a `CancellationTokenSource`, and only the source can actually request cancellation. Almost every async .NET API (`HttpClient`, EF Core, `Task.Delay`, `File.ReadAllTextAsync`) accepts a token.

### Tech comparison: a stop flag, done properly

Without tokens, you'd write your own shared flag:

```csharp
private volatile bool _stopRequested;          // shared flag between threads

void Work()
{
    while (!_stopRequested) DoStep();          // check the flag in the loop
}
void Stop() => _stopRequested = true;          // another thread sets it
```

This works for your own loop, but `HttpClient` or a DB query can't see your flag. A `CancellationToken` is a **standard, thread-safe stop flag** that every .NET library understands, and it can also **run callbacks** (e.g. abort the socket) at the moment of cancellation.

### How it works internally

- A `CancellationTokenSource` holds a "canceled" flag and a list of registered callbacks.
- `source.Token` gives out tokens that can only **read** the flag.
- `source.Cancel()` sets the flag and runs all callbacks (e.g. `HttpClient` registers one that aborts the request).
- Your code calls `token.ThrowIfCancellationRequested()` or checks `token.IsCancellationRequested`.

```mermaid
flowchart LR
    CTS["CancellationTokenSource"] -- ".Token" --> A[Your method]
    A -- "pass token" --> B[Your other method]
    B -- "pass token" --> C["HttpClient / EF Core"]
    CTS -- "Cancel()" --> F["flag = true, run callbacks"]
    F -. seen by .-> A
    F -. seen by .-> B
    F -. seen by .-> C
```

### Code: easy way

```csharp
using var cts = new CancellationTokenSource();          // the "cancel button"

Task work = DownloadAsync("https://example.com/big.zip", cts.Token); // pass the token in
cts.Cancel();                                           // request cancellation

try { await work; }
catch (OperationCanceledException) { Console.WriteLine("Download canceled"); }

async Task DownloadAsync(string url, CancellationToken ct)
{
    using var http = new HttpClient();
    byte[] bytes = await http.GetByteArrayAsync(url, ct); // HttpClient stops when ct is canceled
}
```

### Code: full way (your own loops)

```csharp
public async Task ProcessOrdersAsync(List<Order> orders, CancellationToken ct = default)
{
    foreach (var order in orders)
    {
        ct.ThrowIfCancellationRequested();   // safe point: between two orders
        await SaveOrderAsync(order, ct);     // always pass the token further down
    }
}

// CPU loop: check the flag and stop gracefully
void Crunch(CancellationToken ct)
{
    for (int i = 0; i < 1_000_000; i++)
    {
        if (ct.IsCancellationRequested) return;   // stop without an exception
        DoStep(i);
    }
}

// Run code at the moment of cancellation (e.g. for an old API without token support)
using var reg = ct.Register(() => legacyClient.Abort());
```

### Methods explained

| Member | Type | What it does in simple words |
|---|---|---|
| `new CancellationTokenSource()` | CTS | Create a new source |
| `new CancellationTokenSource(TimeSpan)` | CTS | Create one that cancels itself after the time |
| `Token` | CTS | The token to pass to methods |
| `Cancel()` | CTS | Request cancellation now |
| `CancelAfter(time)` | CTS | Request cancellation automatically after a delay |
| `CreateLinkedTokenSource(t1, t2)` | CTS | A new source that cancels when **any** of the given tokens cancels |
| `Dispose()` | CTS | Free its timer and callbacks. Always use `using` |
| `IsCancellationRequested` | Token | `true` once canceled; check it in loops |
| `ThrowIfCancellationRequested()` | Token | Throws `OperationCanceledException` if canceled |
| `Register(callback)` | Token | Run code when canceled |
| `CancellationToken.None` | Token | A token that is never canceled |

### Linked tokens: caller's token + your own timeout

```csharp
public async Task<string> CallServiceAsync(CancellationToken callerToken)
{
    using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));   // my 5s limit
    using var linked = CancellationTokenSource.CreateLinkedTokenSource(callerToken, timeout.Token);

    return await _http.GetStringAsync(_url, linked.Token);  // stops if the caller cancels OR 5s pass
}
```

### Best practices

| Do | Don't |
|---|---|
| Accept `CancellationToken ct = default` as the **last** parameter | Ignore the token you received |
| Pass the token **down** to every async call | Check the token after a half-finished write |
| Throw `OperationCanceledException` to signal cancel | Return `null` / `false` to signal cancel |
| `Dispose` the CTS you created | Cancel a CTS you didn't create |

### Where it's used in real projects

**ASP.NET Core** binds a `CancellationToken` action parameter to `HttpContext.RequestAborted`, which is canceled when the client disconnects. Passing it to EF Core stops the DB query:

```csharp
[HttpGet("report")]
public async Task<IActionResult> GetReport(CancellationToken ct)      // canceled if the client leaves
{
    var rows = await _db.Orders.Where(o => o.Year == 2026).ToListAsync(ct); // query stops too
    return Ok(rows);
}
```

**Worker services**: `BackgroundService` gets a `stoppingToken` that is canceled when the app shuts down:

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    while (!stoppingToken.IsCancellationRequested)           // run until shutdown
    {
        await PollQueueAsync(stoppingToken);
        await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken); // wait, but wake up on shutdown
    }
}
```

---

## 2. Timeouts

A timeout is just **cancellation triggered by time**. The best way is a `CancellationTokenSource` that cancels itself, because the underlying operation (HTTP, DB) is really stopped. If an API has no token parameter, you can only stop **waiting** for it.

```csharp
// 1. CTS with a time limit: really stops the work
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(3));
var data = await http.GetStringAsync(url, cts.Token);       // canceled after 3s

// 2. WaitAsync (.NET 6+): stops WAITING, but the operation keeps running in the background
var result = await OldApiWithoutTokenAsync().WaitAsync(TimeSpan.FromSeconds(3)); // TimeoutException

// 3. Built-in client timeout
var client = new HttpClient { Timeout = TimeSpan.FromSeconds(10) };  // applies to every request
```

| Method | Really stops the work? | Exception | Use when |
|---|---|---|---|
| `new CTS(timeout)` / `CancelAfter` | **Yes** | `OperationCanceledException` | The API accepts a token (most do) |
| `WaitAsync(timeout)` | No, only stops waiting | `TimeoutException` | The API has no token parameter |
| `Task.WhenAny(work, Task.Delay(t))` | No | You decide | Older code (before .NET 6) |
| `HttpClient.Timeout` | Yes | `TaskCanceledException` | One limit for all calls of a client |
| Polly / `Microsoft.Extensions.Http.Resilience` | Yes | `TimeoutRejectedException` | Production: timeout + retries |

### Where it's used in real projects

A **health check** that must answer within 2 seconds, even if the database hangs:

```csharp
using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct); // respect the caller's token
cts.CancelAfter(TimeSpan.FromSeconds(2));                           // plus a 2s limit
try
{
    await _db.Database.ExecuteSqlRawAsync("SELECT 1", cts.Token);
    return HealthCheckResult.Healthy();
}
catch (OperationCanceledException) { return HealthCheckResult.Unhealthy("DB timeout"); }
```

---

## 3. Exceptions in Async Code

In an `async Task` method, an exception is **not thrown to the caller right away**. The state machine catches it and stores it in the returned Task (status `Faulted`). It's thrown again only when someone **awaits** the Task.

```csharp
async Task FailAsync()
{
    await Task.Delay(10);
    throw new InvalidOperationException("Boom");
}

Task t = FailAsync();          // no exception here, you just get a Task back
try
{
    await t;                   // the exception is thrown HERE
}
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); } // "Boom"
```

### How each way of waiting reports errors

| How you wait | What is thrown |
|---|---|
| `await task` | The **real** exception (first one), original stack trace |
| `task.Result` / `task.Wait()` | `AggregateException` wrapping it |
| `task.GetAwaiter().GetResult()` | The real exception (but it blocks) |
| `await Task.WhenAll(...)` | The **first** error; all are in the WhenAll task's `.Exception` |
| Nobody waits (fire-and-forget) | Nothing; the error is **silently lost** |
| `async void` method | Thrown on the thread/context directly: **crashes the process** |

### Canceled vs faulted

| Task status | Caused by | `await` throws |
|---|---|---|
| `RanToCompletion` | Normal finish | Nothing |
| `Faulted` | Any exception | That exception |
| `Canceled` | `OperationCanceledException` for the token | `OperationCanceledException` / `TaskCanceledException` |

> `TaskCanceledException` inherits from `OperationCanceledException`. **Catch `OperationCanceledException`** to handle both.

### async void: the dangerous case

```csharp
async void SaveAndForget()                 // no Task is returned
{
    await Task.Delay(10);
    throw new Exception("nobody can catch me");
}

try { SaveAndForget(); }                   // returns at the first await
catch { }                                  // never reached; the exception crashes the app later
```

Use `async void` **only** for event handlers, and put a `try/catch` inside them.

### Fire-and-forget without losing errors

```csharp
_ = SendEmailAsync(user);                  // bad: if it fails, nobody knows

_ = SendEmailAsync(user).ContinueWith(     // better: log the failure
        t => _logger.LogError(t.Exception, "Email failed"),
        TaskContinuationOptions.OnlyOnFaulted);

// Best in ASP.NET Core: put the job in a background queue (see the Channels note)
```

---

## 4. AggregateException

`AggregateException` is one exception that holds **a list of other exceptions** in `InnerExceptions`. Tasks use it because one Task can stand for several operations (`WhenAll`, `Parallel.For`), and several of them can fail at once.

**Tech comparison:** It's like a validation result such as ASP.NET's `ModelState`: one object that contains **all** the errors instead of stopping at the first one.

### Code

```csharp
// Blocking waits and Parallel throw AggregateException
try
{
    Parallel.For(0, 3, i => throw new InvalidOperationException($"Item {i}"));
}
catch (AggregateException ae)
{
    foreach (var ex in ae.InnerExceptions)  // every failure, not just the first
        Console.WriteLine(ex.Message);      // Item 0, Item 1, Item 2 (any order)
}
```

```csharp
// See ALL errors from WhenAll while still using await
Task all = Task.WhenAll(CallAAsync(), CallBAsync());
try
{
    await all;                              // throws only the first error
}
catch
{
    foreach (var ex in all.Exception!.InnerExceptions) // all.Exception is the AggregateException
        _logger.LogError(ex, "Call failed");
}
```

```csharp
// Handle(): deal with some exception types, rethrow the rest
catch (AggregateException ae)
{
    ae.Handle(ex =>
    {
        if (ex is HttpRequestException) { Log(ex); return true; }  // handled
        return false;                                              // not handled: rethrown
    });
}
```

### Methods explained

| Member | What it does in simple words |
|---|---|
| `InnerExceptions` | The list of **all** wrapped exceptions |
| `InnerException` | Just the **first** one |
| `Flatten()` | If it contains other AggregateExceptions, returns one flat list |
| `Handle(predicate)` | Runs `predicate` for each; those returning `false` are rethrown |
| `GetBaseException()` | The innermost original exception |

### Flatten trace

```
AggregateException                  InnerExceptions.Count = 2
 |- HttpRequestException
 |- AggregateException              (from a nested WhenAll / WaitAll)
     |- TimeoutException
     |- IOException

ae.Flatten().InnerExceptions = [HttpRequestException, TimeoutException, IOException]
```

### Where it's used in real projects

A **batch job** with `Parallel.ForEach` logs every failed record instead of only the first one. A **health page** that pings several services reports which ones failed:

```csharp
var tasks = services.Select(s => s.PingAsync()).ToArray(); // ping all services
try { await Task.WhenAll(tasks); }
catch
{
    var failed = tasks.Where(t => t.IsFaulted).Count();    // check each task's own status
    _logger.LogWarning("{Count} services failed", failed);
}
```

---

## 5. Which One Should I Use?

```mermaid
flowchart TD
    A[How do I wait for the task?] --> B{In async code?}
    B -- Yes --> C["await + try/catch"]
    C --> D{WhenAll and need ALL errors?}
    D -- Yes --> E["read whenAllTask.Exception.InnerExceptions"]
    B -- No, must block --> F["GetAwaiter().GetResult() gives the real exception"]
    F --> G{Using Wait / Result / Parallel?}
    G -- Yes --> H["catch AggregateException"]
```

| Need | Use |
|---|---|
| Stop work on request | `CancellationToken` passed down |
| Stop after X seconds (API takes a token) | `new CancellationTokenSource(timeout)` |
| Stop waiting (API has no token) | `WaitAsync(timeout)` |
| Caller's token + own timeout | `CreateLinkedTokenSource` |
| Catch cancellation | `catch (OperationCanceledException)` |
| See all errors from many tasks | `whenAllTask.Exception.InnerExceptions` |

---

## 6. Interview Questions

### Q1. How does cancellation work in .NET?

> **Answer:** It's cooperative. A `CancellationTokenSource` creates a token that you pass to methods. `Cancel()` sets a flag and runs registered callbacks. Methods check `IsCancellationRequested` or call `ThrowIfCancellationRequested()` and stop at a safe point, usually by throwing `OperationCanceledException`.

---

### Q2. Why are the token and the source separate types?

> **Answer:** Only the owner of the operation should be able to cancel it. The owner keeps the source; the methods it calls only get the token, so they can see the cancellation but can't cancel anything themselves.

---

### Q3. `OperationCanceledException` vs `TaskCanceledException`?

> **Answer:** `TaskCanceledException` inherits from `OperationCanceledException` and is thrown by things like `HttpClient` and `Task.Delay`. Catch `OperationCanceledException` to handle both.

---

### Q4. How do you add a timeout to an async call?

> **Answer:** Prefer a `CancellationTokenSource` with a timeout passed to the API, so the work really stops. If the API takes no token, use `task.WaitAsync(timeout)`, which only stops waiting. Combine with the caller's token using `CreateLinkedTokenSource`.

---

### Q5. What happens to an exception thrown inside an `async Task` method?

> **Answer:** It's caught and stored in the returned Task, which becomes `Faulted`. It's thrown again when the Task is awaited. If nobody ever awaits it, the error is lost.

---

### Q6. What is `AggregateException` and when do you get it?

> **Answer:** An exception that contains a list of exceptions. You get it from `.Result`, `.Wait()`, `Task.WaitAll`, `Parallel.For/ForEach`, PLINQ and `task.Exception`. `await` unwraps it and throws the first inner exception.

---

### Q7. With `await Task.WhenAll`, how do you get every exception?

> **Answer:** Keep a reference to the task returned by `WhenAll`. In the `catch`, read `whenAllTask.Exception.InnerExceptions`, or check each original task's `IsFaulted`.

---

### Q8. Why is `async void` dangerous?

> **Answer:** It returns no Task, so callers can't await it or catch its exceptions. An exception is thrown straight on the thread and usually crashes the process. Use it only for event handlers.

---

### Q9. Should you dispose a `CancellationTokenSource`?

> **Answer:** Yes. It can hold a timer (for `CancelAfter`) and callback registrations. Not disposing linked or timed sources created per request can leak memory.

---

### Q10. When is an argument exception thrown from an async method?

> **Answer:** Inside an `async` method, even a check at the very top is stored in the Task and only thrown on `await`. To throw immediately, validate in a non-async wrapper method and call an async inner method.

```csharp
Task<string> ReadAsync(string path)
{
    ArgumentNullException.ThrowIfNull(path);    // thrown immediately to the caller
    return Inner(path);
    static async Task<string> Inner(string p) => await File.ReadAllTextAsync(p);
}
```

---

Prev: [async/await Internals, ConfigureAwait and Deadlocks](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md) · Up: [Async & Multithreading](README.md) · Next: [lock, Monitor, Mutex, Semaphore, Interlocked and volatile](05-Locks-Semaphores-Interlocked-and-volatile.md)

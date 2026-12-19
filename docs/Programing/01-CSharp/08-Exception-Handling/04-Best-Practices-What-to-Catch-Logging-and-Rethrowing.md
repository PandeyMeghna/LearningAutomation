# Best Practices: What to Catch, Logging and Rethrowing

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What to Catch and Where](#1-what-to-catch-and-where)
- [2. Never Swallow Exceptions](#2-never-swallow-exceptions)
- [3. Logging Exceptions](#3-logging-exceptions)
- [4. Rethrowing Rules](#4-rethrowing-rules)
- [5. Global Exception Handling](#5-global-exception-handling)
- [6. Exceptions in Async Code](#6-exceptions-in-async-code)
- [7. Exceptions vs Return Values](#7-exceptions-vs-return-values)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Knowing the syntax of `try`, `catch` and `throw` is easy; using them well is what separates stable production systems from ones that crash randomly or - worse - fail silently. Poor exception handling shows up as empty `catch` blocks that hide bugs, the same error logged five times with no useful context, stack traces destroyed by `throw ex;`, `async void` methods that crash the whole process, and exceptions used as normal control flow that slow everything down. This note collects the rules senior developers follow: **what** to catch and **where**, why you must never swallow errors, how to **log** exceptions properly with structured logging, the **rethrowing** rules in one place, how to set up a **global handler** as a safety net, how exceptions behave in **async** code, and when to return a value instead of throwing.

> **Remember:** Catch **only what you can handle**, **where** you can handle it. Let everything else bubble up to **one global handler** that logs it **once** with full details. Rethrow with `throw;`, wrap with an inner exception, filter with `when`.

**Before you read this:** the previous notes in this folder ([01](01-Exception-Hierarchy-and-try-catch-finally.md), [02](02-Throwing-Rethrowing-and-Exception-Filters.md), [03](03-Custom-Exceptions.md)) and async/await basics ([Async Await Internals](../05-Async-and-Multithreading/03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)).

```mermaid
flowchart TD
    A[Exception thrown deep in code] --> B{Can this layer handle it?<br/>retry / fallback / user message}
    B -- Yes --> C[Catch specific type, handle, maybe log as Warning]
    B -- No --> D{Need cleanup or context?}
    D -- Cleanup --> E[using / finally - don't catch]
    D -- Context --> F["catch + throw new X(msg, ex)"]
    D -- No --> G[Don't catch at all]
    E --> H[Global handler]
    F --> H
    G --> H
    H --> I[Log ONCE with ex + context<br/>return safe error response]
```

---

## 1. What to Catch and Where

### 🧭 In a Nutshell

Catch an exception **only** in a place where you can do something meaningful about it (retry, use a fallback, show a message, translate it) and catch the **most specific type** possible. Everywhere else, let it pass.

### 🎯 Why Do We Need It?

This rule keeps error handling in a few deliberate places instead of everywhere. Catching too broadly (`catch (Exception)`) hides real bugs under "handled" errors; catching too early (in a low-level helper) forces a decision without enough context to make it - so the code usually just logs and continues with bad data.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A company escalation path. A cashier handles "card declined" (they know what to do: ask for another card). A fire in the building is **not** handled by the cashier - it goes straight to the emergency procedure.
- **Real project:** A payment service catches `HttpRequestException` with a filter for 503 and retries; the controller does **not** catch anything; the global handler turns everything else into a logged HTTP 500. If the repository had `catch (Exception) { return null; }`, a database outage would look like "order not found", users would see 404s, and no alert would ever fire.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ catches bugs too (NullReferenceException, typos...) and hides them
try { config = LoadConfig(path); }
catch (Exception) { config = Defaults; }

// ✅ catches only the case we can handle
try { config = LoadConfig(path); }
catch (FileNotFoundException) { config = Defaults; }
```

**Full** - who catches what in a layered app:

```csharp
// Infrastructure: handles transient failures it understands
public async Task<Rate> GetRateAsync(string currency)
{
    for (int attempt = 1; ; attempt++)
    {
        try
        {
            return await _http.GetFromJsonAsync<Rate>($"rates/{currency}")
                   ?? throw new InvalidOperationException("Empty rate response");
        }
        catch (HttpRequestException ex) when (attempt < 3 && (int?)ex.StatusCode >= 500)
        {
            await Task.Delay(200 * attempt);           // retry: we CAN handle this
        }
    }
}

// Service: no try/catch - it has nothing useful to do with failures
public async Task<decimal> ConvertAsync(decimal amount, string currency)
{
    Rate rate = await _rates.GetRateAsync(currency);
    return amount * rate.Value;
}

// Controller / endpoint: no try/catch - the global handler does logging + 500
app.MapGet("/convert", (decimal amount, string currency, CurrencyService svc)
    => svc.ConvertAsync(amount, currency));
```

| Where | Catch? | What |
|---|---|---|
| Low-level helpers/utilities | Rarely | Only to wrap with context |
| Infrastructure (HTTP, DB, files) | Sometimes | Specific transient errors → retry/fallback |
| Business/service layer | Rarely | Translate technical → domain exception if useful |
| UI event handler / background job loop | ✅ | Show message / log and continue with next item |
| App boundary (global handler, `Main`) | ✅ `Exception` | Log once, return safe response, exit cleanly |

When `catch (Exception)` is **OK**: at the top level of a request, a message handler, a background-job iteration, a UI event handler or `Main` - places where the alternative is crashing the whole process.

### 🔑 Key Takeaway

**Specific types, few places.** `catch (Exception)` belongs only at boundaries.

> **Memory hook:** "Catch it if you can **fix** it; otherwise let it **fly**."

---

## 2. Never Swallow Exceptions

### 🧭 In a Nutshell

**Swallowing** means catching an exception and doing nothing (or almost nothing) with it, so the program continues as if all is fine.

### 🎯 Why Do We Need It?

Not swallowing keeps failures **visible**. A crash is loud and gets fixed; a swallowed exception lets the app continue with missing or corrupt data, and the real problem surfaces days later somewhere unrelated, with no log entry pointing to the cause.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ the classic silent killer
try { SaveOrder(order); }
catch { }

// ✅ if you really must continue, at least log it with context
try { SaveOrder(order); }
catch (Exception ex)
{
    _logger.LogError(ex, "Saving order {OrderId} failed", order.Id);
    throw;
}
```

**Full** - the rare *legitimate* "ignore" cases, done honestly:

```csharp
// 1. Best-effort cleanup where failure truly doesn't matter
try
{
    File.Delete(tempFile);
}
catch (IOException ex)
{
    _logger.LogDebug(ex, "Could not delete temp file {File}; will be cleaned later", tempFile);
}

// 2. Expected cancellation during shutdown
try
{
    await Task.Delay(Timeout.Infinite, stoppingToken);
}
catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
{
    // shutdown requested - this is the normal path, not an error
}
```

| Swallowing variant | Problem |
|---|---|
| `catch { }` | Hides everything, including bugs |
| `catch (Exception) { return null; }` | Turns outages into "not found" |
| `catch (Exception ex) { Console.WriteLine(ex.Message); }` | Message only, no stack trace, nobody reads the console in production |
| `catch (Exception) { }` around a loop body | One bad item silently skipped forever |

### 🔑 Key Takeaway

If you catch and don't rethrow, you must **handle** it (with a clear reason) **and** usually log it. An empty `catch` is almost always a bug.

---

## 3. Logging Exceptions

### 🧭 In a Nutshell

Log the **exception object** (not just its message) together with **context** (IDs, inputs, operation name) using **structured logging** - logging with named fields that can be searched, like `{OrderId}` - and log each exception **once**.

### 🎯 Why Do We Need It?

Good logs let you find and fix a production bug from the log alone. Logging only `ex.Message` loses the stack trace and inner exceptions; logging the same exception in every layer floods the log with duplicates and makes it impossible to see how many failures really happened.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A police report. You need **one** complete report with who, what, where and when - not five partial notes from five officers who each saw part of it.
- **Real project:** With `ILogger` + Serilog/Application Insights/Seq, a log entry like `Payment for order {OrderId} failed` stores `OrderId = 42` as a field. Support can search "all failures for order 42" in seconds. With string concatenation (`"failed for " + id`), every message is unique text, you can't group or filter them, and dashboards can't count error types.

### 💻 Code: Simple First, Then Full

**Simple** - the correct `ILogger` call:

```csharp
try
{
    await _payments.ChargeAsync(order);
}
catch (PaymentDeclinedException ex)
{
    // exception FIRST, then a message template with named placeholders
    _logger.LogWarning(ex, "Payment declined for order {OrderId}, amount {Amount}",
        order.Id, order.Total);
}
```

**Full** - log once, with scopes for context:

```csharp
public async Task ProcessAsync(Order order, CancellationToken ct)
{
    // Every log line inside this scope automatically gets OrderId and CustomerId
    using var scope = _logger.BeginScope(new Dictionary<string, object>
    {
        ["OrderId"] = order.Id,
        ["CustomerId"] = order.CustomerId
    });

    _logger.LogInformation("Processing started");
    await _inventory.ReserveAsync(order, ct);   // may throw - NOT logged here
    await _payments.ChargeAsync(order, ct);     // may throw - NOT logged here
    _logger.LogInformation("Processing finished");
}

// One place logs unexpected errors: the global handler (see section 5)
```

"Log and throw" vs "log once":

```
❌ Log and throw in every layer          ✅ Log once at the boundary
--------------------------------         --------------------------------
Repository: ERROR SqlException ...       Repository: (no log)  → throw
Service:    ERROR SqlException ...       Service:    (no log)  → throw
Controller: ERROR SqlException ...       Global:     ERROR SqlException + full stack
→ 3 errors in the dashboard for 1 bug    → 1 error, full details, correct count
```

Log levels for exceptions:

| Level | Use for | Example |
|---|---|---|
| `Critical` | App can't continue | Can't connect to DB at startup |
| `Error` ⭐ | Unexpected failure of an operation | Unhandled exception in a request |
| `Warning` | Handled problem worth watching | Retry succeeded after a timeout, payment declined |
| `Information` / `Debug` | Expected, harmless cases | Temp file couldn't be deleted |

What to include / never include:

| Include ✅ | Never include ❌ |
|---|---|
| The exception object (`LogError(ex, ...)`) | Passwords, tokens, API keys |
| IDs: order, user, correlation/trace ID | Full credit card numbers, personal data beyond what's allowed |
| The operation name and key inputs | Huge payloads (log size/IDs instead) |

### 🔑 Key Takeaway

`logger.LogError(ex, "Template {Id}", id)` - **exception first, template with placeholders, log once**.

> **Memory hook:** "**One** error, **one** log, **whole** exception."

---

## 4. Rethrowing Rules

### 🧭 In a Nutshell

When an exception passes through code that can't fully handle it, there are exactly four correct moves: don't catch it, rethrow with `throw;`, wrap it with `throw new X(..., ex)`, or filter with `when` so you never catch it in the first place.

### 🎯 Why Do We Need It?

These rules guarantee that the stack trace and root cause **always reach the log intact**. Every other variant (`throw ex;`, a new exception without inner, logging only the message) destroys part of the evidence.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
catch (SqlException ex)
{
    transaction.Rollback();     // do the cleanup you need
    throw;                      // pass it on untouched
}
```

**Full** - all four correct options side by side:

```csharp
// 1. Don't catch - cleanup via using/finally
using var tx = await db.Database.BeginTransactionAsync();
await SaveAllAsync();
await tx.CommitAsync();                         // tx disposed (rolled back) if anything throws

// 2. Rethrow unchanged after a side effect
catch (Exception)
{
    _metrics.Increment("orders.failed");
    throw;
}

// 3. Wrap with context (keep the inner exception!)
catch (JsonException ex)
{
    throw new InvalidDataException($"Invoice file '{path}' is not valid JSON", ex);
}

// 4. Don't catch what you can't handle - filter instead
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    return null;
}
```

| Do ✅ | Don't ❌ |
|---|---|
| `throw;` | `throw ex;` (resets stack trace) |
| `throw new X("context", ex);` | `throw new X("context");` (loses root cause) |
| `catch (X) when (cond)` | `catch (X) { if (!cond) throw; ... }` |
| Let it bubble up | Log + rethrow in every layer |

### 🔑 Key Takeaway

**Don't catch → `throw;` → wrap with inner → `when` filter.** Nothing else. Details in [02](02-Throwing-Rethrowing-and-Exception-Filters.md).

---

## 5. Global Exception Handling

### 🧭 In a Nutshell

A **global exception handler** is one central place that catches every exception nobody else handled, logs it, and returns a safe response (or shuts down cleanly). It is the safety net under all your code.

### 🎯 Why Do We Need It?

A global handler gives you consistent logging and consistent error responses without a `try`/`catch` in every controller. It also stops internal details (stack traces, SQL, file paths) from leaking to users, which is a security risk.

### 💻 Code: Simple First, Then Full

**Simple** - ASP.NET Core (.NET 8) built-in handler with ProblemDetails:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();          // RFC 7807 error JSON

var app = builder.Build();
app.UseExceptionHandler();                     // catches unhandled exceptions, returns 500 ProblemDetails
app.UseStatusCodePages();
app.MapGet("/boom", () => { throw new InvalidOperationException("Secret detail"); });
app.Run();

// GET /boom → 500
// { "type": "...", "title": "An error occurred while processing your request.", "status": 500 }
// (no stack trace or "Secret detail" sent to the client in production)
```

**Full** - custom `IExceptionHandler` that logs once, plus console / background app safety nets:

```csharp
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger,
                                           IProblemDetailsService problemDetails)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext http, Exception ex, CancellationToken ct)
    {
        logger.LogError(ex, "Unhandled exception for {Method} {Path}",
            http.Request.Method, http.Request.Path);          // the ONE log entry

        http.Response.StatusCode = StatusCodes.Status500InternalServerError;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = http,
            Exception = ex,
            ProblemDetails = { Title = "Something went wrong", Status = 500,
                               Extensions = { ["traceId"] = http.TraceIdentifier } }
        });
    }
}

// Program.cs
builder.Services.AddExceptionHandler<DomainExceptionHandler>();  // 4xx mapping first (see 03)
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();  // then the catch-all 500
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

```csharp
// Console app / desktop: last-chance logging before the process dies
AppDomain.CurrentDomain.UnhandledException += (_, e) =>
    Console.Error.WriteLine($"FATAL: {e.ExceptionObject}");

// Faulted tasks that nobody awaited
TaskScheduler.UnobservedTaskException += (_, e) =>
{
    Console.Error.WriteLine($"Unobserved: {e.Exception}");
    e.SetObserved();
};
```

| App type | Global handler |
|---|---|
| ASP.NET Core | `UseExceptionHandler()` + `IExceptionHandler` (.NET 8), ProblemDetails |
| ASP.NET Core (MVC only) | Exception filters (`IExceptionFilter`) - see [Middleware and Filters](../../02-DotNet-and-ASP-NET-Core/04-Middleware-and-Filters/README.md) |
| Worker / `BackgroundService` | `try`/`catch` around each loop iteration + logging |
| Console app | `try`/`catch` in `Main` + `AppDomain.UnhandledException` |
| WPF / WinForms | `DispatcherUnhandledException` / `Application.ThreadException` |

### 🔑 Key Takeaway

Every app needs **one** safety net that logs with full details and returns a **safe, generic** message to users. `UnhandledException` can log, but it can't keep the process alive.

---

## 6. Exceptions in Async Code

### 🧭 In a Nutshell

In `async` methods, an exception is stored in the returned `Task` and rethrown when you `await` it. `async void` methods have no `Task`, so their exceptions crash the process.

### 🎯 Why Do We Need It?

Knowing these rules prevents two of the worst production bugs: silent failures from **un-awaited tasks**, and process crashes from **`async void`**.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
static async Task FailAsync()
{
    await Task.Delay(10);
    throw new InvalidOperationException("Async failure");
}

try
{
    await FailAsync();              // exception is rethrown here, at the await
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);  // Output: Async failure
}
```

**Full** - `async void`, `Task.WhenAll` and blocking calls:

```csharp
// ❌ async void: exception can't be caught by the caller → process crash
async void FireAndForget() => throw new Exception("crash");
// ✅ return Task (async void only for UI event handlers, with try/catch inside)

// Task.WhenAll: await throws the FIRST exception; all of them are on the task
static async Task FailWith(Exception error) { await Task.Delay(10); throw error; } // throws a NEW exception, not a rethrow
var t1 = FailWith(new InvalidOperationException("A"));
var t2 = FailWith(new TimeoutException("B"));
Task all = Task.WhenAll(t1, t2);
try
{
    await all;
}
catch (Exception ex)
{
    Console.WriteLine($"Caught: {ex.GetType().Name}");          // Output: Caught: InvalidOperationException
    foreach (var inner in all.Exception!.InnerExceptions)
        Console.WriteLine($"  - {inner.Message}");
    // Output:
    //   - A
    //   - B
}

// Blocking: .Result / .Wait() wrap in AggregateException
try { FailAsync().Wait(); }
catch (AggregateException ex) { Console.WriteLine(ex.InnerException!.Message); } // Output: Async failure
```

| Situation | What you get |
|---|---|
| `await task` | The original exception (first one for `WhenAll`) |
| `task.Wait()` / `task.Result` | `AggregateException` wrapping it (and can deadlock - avoid) |
| `task.GetAwaiter().GetResult()` | The original exception (still blocking) |
| Task never awaited | Exception lost (→ `UnobservedTaskException`) |
| `async void` method throws | Process crash (in ASP.NET Core / console) |
| Cancelled token | `OperationCanceledException` / `TaskCanceledException` - treat as normal |

### 🔑 Key Takeaway

**Always `await` your tasks, never `async void`** (except UI event handlers). Cancellation is not an error - don't log it as one.

---

## 7. Exceptions vs Return Values

### 🧭 In a Nutshell

Exceptions are for **exceptional** situations. For **expected** outcomes (invalid user input, item not found in a search), return a value: `bool TryXxx(out T)`, `null`, or a Result object.

### 🎯 Why Do We Need It?

Returning values for expected outcomes keeps code fast and makes the "unhappy path" visible in the method signature. Throwing and catching costs much more than returning a `bool` (capturing the stack trace and unwinding take microseconds, thousands of times slower than a normal return), and code that uses exceptions for control flow is hard to follow.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
string input = "12x";

// ❌ exception as control flow for normal user input
int value;
try { value = int.Parse(input); } catch (FormatException) { value = 0; }

// ✅ Try pattern
int value2 = int.TryParse(input, out var parsed) ? parsed : 0;
Console.WriteLine(value2);   // Output: 0
```

**Full** - a simple Result type for business validation:

```csharp
public readonly record struct Result<T>(T? Value, string? Error)
{
    public bool IsSuccess => Error is null;
    public static Result<T> Ok(T value) => new(value, null);
    public static Result<T> Fail(string error) => new(default, error);
}

static Result<decimal> ParsePrice(string text) =>
    !decimal.TryParse(text, out var p) ? Result<decimal>.Fail("Not a number")
    : p < 0                            ? Result<decimal>.Fail("Price can't be negative")
    :                                    Result<decimal>.Ok(p);

var r = ParsePrice("-5");
Console.WriteLine(r.IsSuccess ? $"OK {r.Value}" : $"Error: {r.Error}");
// Output: Error: Price can't be negative
```

| Built-in "Try" APIs | Instead of |
|---|---|
| `int.TryParse`, `decimal.TryParse`, `DateTime.TryParse`, `Enum.TryParse` | `Parse` + catch `FormatException` |
| `dict.TryGetValue(key, out v)` | `dict[key]` + catch `KeyNotFoundException` |
| `list.FirstOrDefault()` / `SingleOrDefault()` | `First()` + catch `InvalidOperationException` |
| `File.Exists` (then still handle `IOException`) | catch `FileNotFoundException` for an expected case |
| `queue.TryDequeue`, `ConcurrentDictionary.TryAdd` | catch on empty/duplicate |

### 🔑 Key Takeaway

**Expected → return value. Exceptional → exception.** If you'd catch it in the very next line every time, it shouldn't be an exception.

---

## Where It's Used in Real Projects

**1. Background worker that survives bad messages**

```csharp
public class OrderWorker(IQueue queue, IOrderProcessor processor, ILogger<OrderWorker> logger)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var message in queue.ReadAllAsync(ct))
        {
            try
            {
                await processor.ProcessAsync(message, ct);
                await queue.AckAsync(message, ct);
            }
            catch (OperationCanceledException) when (ct.IsCancellationRequested)
            {
                break;                                       // shutting down
            }
            catch (Exception ex)                             // boundary: one message
            {
                logger.LogError(ex, "Message {MessageId} failed, moving to dead-letter", message.Id);
                await queue.DeadLetterAsync(message, ct);    // keep processing the rest
            }
        }
    }
}
```

**2. Resilient HTTP calls with the standard resilience handler (instead of hand-written retry loops)**

```csharp
// Microsoft.Extensions.Http.Resilience (built on Polly)
builder.Services.AddHttpClient<RatesClient>(c => c.BaseAddress = new Uri("https://rates.example.com"))
    .AddStandardResilienceHandler();   // retries transient errors, timeouts, circuit breaker
```

---

## Which One Should I Use?

| Situation | Best practice |
|---|---|
| Bug-type exception (`NullReference`, `Argument*`) | Don't catch - fix the code |
| Transient error (network, timeout, deadlock) | Catch specifically / resilience policy, retry |
| Expected business outcome | Return value / Result / `TryXxx` |
| Rare business rule violation | Custom exception → mapped by global handler |
| Need cleanup | `using` / `finally` |
| Need context | Wrap with inner exception |
| Unknown/unexpected | Let it reach the global handler, log once |
| Cancellation | Catch `OperationCanceledException` with `when (token.IsCancellationRequested)`, don't log as error |

---

## Common Mistakes

**What to catch**
- `catch (Exception)` deep inside business code, returning defaults - hides outages and bugs.
- Catching `NullReferenceException` instead of fixing the null.

**Swallowing / logging**
- Empty `catch { }`.
- Logging only the message:

```csharp
// ❌ no stack trace, no inner exception, not structured
_logger.LogError("Error: " + ex.Message);
// ✅
_logger.LogError(ex, "Import of file {FileName} failed", fileName);
```

- Logging in every layer and rethrowing - duplicate log entries for one failure.
- Logging sensitive data (passwords, tokens) in exception messages.

**Rethrowing / async**
- `throw ex;` or wrapping without `innerException`.
- `async void` methods outside UI event handlers.
- Starting a task and never awaiting it - its exception disappears.
- Returning stack traces or exception messages to API clients in production.

---

## Try It Yourself

**Exercise 1 (easy):** Review this code and list everything wrong with it:

```csharp
public User? GetUser(int id)
{
    try
    {
        return _db.Users.First(u => u.Id == id);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
        return null;
    }
}
```

**Exercise 2 (medium):** A loop imports 1,000 CSV rows. One bad row must not stop the import, but every bad row must be logged with its line number, and a database outage **must** stop the import. Write the loop.

**Exercise 3 (medium):** Rewrite to avoid exceptions for control flow:

```csharp
int GetStock(Dictionary<string, int> stock, string sku)
{
    try { return stock[sku]; }
    catch (KeyNotFoundException) { return 0; }
}
```

### Answers

**1:** (1) `catch (Exception)` hides DB outages and bugs as "user not found". (2) `First` + exception for a normal "not found" case - use `FirstOrDefault`/`SingleOrDefault`. (3) Logs only `ex.Message` to the console - no stack trace, not structured. Fixed:

```csharp
public User? GetUser(int id) => _db.Users.SingleOrDefault(u => u.Id == id);
// DB failures now bubble up to the global handler, which logs them once.
```

```csharp
// 2
int line = 0;
foreach (var row in rows)
{
    line++;
    try
    {
        var record = CsvParser.Parse(row);          // may throw FormatException
        await _repo.InsertAsync(record);            // DB errors are NOT caught below
    }
    catch (FormatException ex)
    {
        _logger.LogWarning(ex, "Skipping invalid row at line {Line}", line);
    }
}

// 3
int GetStock(Dictionary<string, int> stock, string sku) =>
    stock.TryGetValue(sku, out var qty) ? qty : 0;
// or: stock.GetValueOrDefault(sku);
```

---

## Interview Questions

### Q1. ⭐ What are the main best practices for exception handling in .NET?

> **Answer:** Catch only exceptions you can handle and catch specific types; don't swallow exceptions; use `using`/`finally` for cleanup; rethrow with `throw;`; wrap with an inner exception to add context; use `when` filters; log once with the full exception and context; have a global handler; don't use exceptions for normal control flow; never use `async void` except for event handlers.

---

### Q2. ⭐ When is it acceptable to catch `System.Exception`?

> **Answer:** At application boundaries: global exception handlers, the top of `Main`, a background job's per-item loop, UI event handlers, or a message handler - places where you log and convert the error into a safe outcome instead of crashing. Not deep inside business logic.

---

### Q3. ⭐ What's wrong with "log and rethrow" in every layer?

> **Answer:** The same exception is logged multiple times, inflating error counts and making logs noisy and confusing. Log once, usually at the boundary/global handler, and add context with scopes or by wrapping exceptions.

---

### Q4. ⭐ How should you log an exception with `ILogger`?

> **Answer:** Pass the exception object as the first argument and use a message template with named placeholders: `logger.LogError(ex, "Order {OrderId} failed", id)`. This records the stack trace and inner exceptions and stores `OrderId` as a searchable field.

---

### Q5. How do exceptions behave with `async`/`await`?

> **Answer:** An exception in an async method is captured in the returned `Task` and rethrown at `await` with its original stack trace. `Task.WhenAll` rethrows the first exception; all are in `task.Exception.InnerExceptions`. `.Wait()`/`.Result` wrap it in `AggregateException`. Exceptions from `async void` can't be caught by the caller and crash the process.

---

### Q6. Why shouldn't exceptions be used for control flow?

> **Answer:** Throwing is expensive (stack trace capture and unwinding), it hides the normal logic, and it confuses debugging and monitoring. Use `TryXxx` methods, null/default returns or Result types for expected outcomes.

---

### Q7. How do you implement global exception handling in ASP.NET Core?

> **Answer:** Register `AddProblemDetails()`, implement `IExceptionHandler` (.NET 8+) to log and map exceptions to responses, register it with `AddExceptionHandler<T>()`, and call `app.UseExceptionHandler()`. Older apps use custom middleware or MVC exception filters. Never return stack traces to clients in production.

---

### Q8. How should you handle `OperationCanceledException`?

> **Answer:** As an expected outcome, not an error. Catch it with a filter like `when (token.IsCancellationRequested)` to stop gracefully, and don't log it at Error level. If the token wasn't cancelled, it may be a real timeout and should be treated as a failure.

---

Prev: [Custom Exceptions](03-Custom-Exceptions.md) · Up: [Exception Handling](README.md)

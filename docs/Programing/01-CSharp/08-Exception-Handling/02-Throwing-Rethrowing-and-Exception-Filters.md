# Throwing, Rethrowing and Exception Filters

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Throwing Exceptions](#1-throwing-exceptions)
- [2. throw vs throw ex](#2-throw-vs-throw-ex)
- [3. Wrapping with an Inner Exception](#3-wrapping-with-an-inner-exception)
- [4. ExceptionDispatchInfo](#4-exceptiondispatchinfo)
- [5. Exception Filters with when](#5-exception-filters-with-when)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Catching exceptions is only half the story. Your own code must also **raise** errors clearly when it's given bad input or is in the wrong state, and when you catch an exception you often need to **pass it on** - after logging it, cleaning up or adding context. Done wrong, this destroys the most valuable debugging information you have: the **stack trace** (the list of method calls that shows exactly where the error started). This note covers how to throw exceptions (including the modern one-line guard helpers), the famous `throw` vs `throw ex` difference, wrapping exceptions with an `InnerException`, rethrowing across threads with `ExceptionDispatchInfo`, and **exception filters** (`catch ... when (condition)`) that let you catch an exception only when a condition is true.

> **Remember:** Use `throw;` to rethrow - **never** `throw ex;`. Use `throw new X("context", ex)` to add context. Use `when` to decide **whether** to catch, without unwinding the stack.

**Before you read this:** [Exception Hierarchy and try / catch / finally](01-Exception-Hierarchy-and-try-catch-finally.md).

---

## 1. Throwing Exceptions

### 🧭 In a Nutshell

`throw new SomeException("message");` creates an exception object and starts the stack unwinding process. Since C# 7 you can also throw inside expressions (`?? throw`, `? : throw`), and since .NET 6 the BCL has one-line **guard helpers** like `ArgumentNullException.ThrowIfNull(x)`.

### 🎯 Why Do We Need It?

Throwing lets a method refuse to continue when its rules are broken, instead of producing a wrong result. This is called **fail fast**: the error is reported at the exact place the bad value enters, with a clear message, rather than as a `NullReferenceException` three layers deeper where nobody can tell where the `null` came from.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A bank teller who checks your ID before processing a withdrawal. Refusing at the counter is much better than discovering the fraud a week later.
- **Real project:** Public methods of services and domain objects validate their arguments and state at the top. Without guards, an `Order` with quantity `-5` gets saved, invoices get a negative total, and the bug is found by the finance team a month later.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
static decimal Withdraw(decimal balance, decimal amount)
{
    if (amount <= 0)
        throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");
    if (amount > balance)
        throw new InvalidOperationException("Insufficient funds.");
    return balance - amount;
}

try { Withdraw(100m, 500m); }
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }
// Output: Insufficient funds.
```

**Full** - throw expressions and guard helpers:

```csharp
public class Customer
{
    public string Name { get; }
    public string Email { get; }
    public int Age { get; }

    public Customer(string name, string email, int age)
    {
        // Guard helpers (.NET 6/7/8): one line, correct parameter name automatically
        ArgumentException.ThrowIfNullOrWhiteSpace(name);
        ArgumentOutOfRangeException.ThrowIfNegative(age);

        Name = name;
        Age = age;
        // Throw expression (C# 7): throw inside ?? or ?:
        Email = email ?? throw new ArgumentNullException(nameof(email));
    }
}

try
{
    new Customer("Ada", "ada@x.com", -1);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine(ex.ParamName);     // Output: age
}
```

| Guard helper ⭐ | Throws when | Since |
|---|---|---|
| `ArgumentNullException.ThrowIfNull(x)` | `x` is `null` | .NET 6 |
| `ArgumentException.ThrowIfNullOrEmpty(s)` | `s` is `null` or `""` | .NET 7 |
| `ArgumentException.ThrowIfNullOrWhiteSpace(s)` | `s` is `null`, `""` or spaces | .NET 8 |
| `ArgumentOutOfRangeException.ThrowIfNegative(n)` | `n < 0` | .NET 8 |
| `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(n)` | `n <= 0` | .NET 8 |
| `ArgumentOutOfRangeException.ThrowIfZero(n)` | `n == 0` | .NET 8 |
| `ArgumentOutOfRangeException.ThrowIfGreaterThan(n, max)` | `n > max` | .NET 8 |
| `ArgumentOutOfRangeException.ThrowIfLessThan(n, min)` | `n < min` | .NET 8 |
| `ObjectDisposedException.ThrowIf(disposed, this)` | Object already disposed | .NET 7 |

These helpers use `[CallerArgumentExpression]`, so the parameter name is filled in for you - no `nameof` typos.

Which exception to throw:

| Situation | Throw |
|---|---|
| Argument is `null` | `ArgumentNullException` |
| Argument outside allowed range | `ArgumentOutOfRangeException` |
| Argument has a bad value/format | `ArgumentException` |
| Object's current state doesn't allow this call | `InvalidOperationException` |
| Object was disposed | `ObjectDisposedException` |
| Operation will never be supported by this type | `NotSupportedException` |
| Business rule broken (domain-specific) | Your custom exception (see [03](03-Custom-Exceptions.md)) |
| **Never throw yourself** | `Exception`, `SystemException`, `NullReferenceException`, `IndexOutOfRangeException` |

### 🔑 Key Takeaway

Validate at the **entry** of public methods and throw the **most specific** standard exception. Prefer the `ThrowIf...` helpers.

---

## 2. throw vs throw ex

### 🧭 In a Nutshell

Inside a `catch` block, `throw;` ⭐ rethrows the **same** exception and **keeps its original stack trace**. `throw ex;` also rethrows it, but **resets the stack trace** so it looks like the error started in the `catch` block.

### 🎯 Why Do We Need It?

`throw;` lets you do something when an error passes through (log it, roll back, clean up) and still give the next handler - and your logs - the full path back to the real line that failed. With `throw ex;`, that path is cut off, and you lose the one piece of information you need to find the bug.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Forwarding an email (`throw;`) keeps the original sender and full history. Copying the text into a new email from yourself (`throw ex;`) makes it look like *you* wrote it - nobody can trace where it really came from.
- **Real project:** A repository catches a DB error, rolls back a transaction and rethrows. With `throw ex;`, the production log shows the error starting at the repository's `catch` line, and the actual failing query line deep inside is gone. Engineers spend hours guessing. Code analyzers flag this as **CA2200**.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
try
{
    DoWork();
}
catch (Exception ex)
{
    Console.WriteLine($"Logging: {ex.Message}");
    throw;          // ✅ same exception, original stack trace kept
    // throw ex;    // ❌ stack trace now starts here (CA2200)
}
```

**Full** - comparing the stack traces:

```csharp
static void Level3() => throw new InvalidOperationException("Real error in Level3");
static void Level2() => Level3();

static void RethrowGood()
{
    try { Level2(); }
    catch (Exception) { throw; }
}

static void RethrowBad()
{
    try { Level2(); }
    catch (Exception ex) { throw ex; }
}

try { RethrowGood(); }
catch (Exception ex) { Console.WriteLine("throw;\n" + ex.StackTrace + "\n"); }

try { RethrowBad(); }
catch (Exception ex) { Console.WriteLine("throw ex;\n" + ex.StackTrace); }

// Output (simplified):
// throw;
//    at Program.Level3()          ← the real origin is still visible ✅
//    at Program.Level2()
//    at Program.RethrowGood()
//
// throw ex;
//    at Program.RethrowBad()      ← starts at the catch block; Level3/Level2 lost ❌
```

| Statement | Same exception object? | Stack trace | Use it when |
|---|---|---|---|
| `throw;` ⭐ | ✅ | **Preserved** | Rethrowing after logging/cleanup |
| `throw ex;` | ✅ | **Reset** to this line | Never (CA2200) |
| `throw new X("msg", ex);` | ❌ new one | New trace; original kept in `InnerException` | Adding context / translating the error |
| `ExceptionDispatchInfo.Capture(ex).Throw();` | ✅ | Preserved + rethrow point appended | Rethrowing a stored exception outside its `catch` |

### 🔑 Key Takeaway

Inside `catch`, rethrow with a bare `throw;`. `throw ex;` is almost always a bug.

> **Memory hook:** "**throw;** keeps the **trail**. **throw ex;** wipes the **trail**."

---

## 3. Wrapping with an Inner Exception

### 🧭 In a Nutshell

**Wrapping** means catching a low-level exception and throwing a new, more meaningful one, passing the original as the **inner exception**: `throw new OrderSaveException("Could not save order 42", ex);`.

### 🎯 Why Do We Need It?

Wrapping adds **context** ("which order? which file?") and lets each layer speak its own language: a service can throw `PaymentFailedException` instead of leaking `SqlException` to its callers. Because the original is kept in `InnerException`, no detail is lost.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
try
{
    try { int.Parse("12x"); }
    catch (FormatException ex)
    {
        throw new InvalidOperationException("Config value 'MaxUsers' is not a number", ex);
    }
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);                         // Output: Config value 'MaxUsers' is not a number
    Console.WriteLine(ex.InnerException!.GetType().Name);  // Output: FormatException
}
```

**Full** - layered wrapping and walking the chain:

```csharp
static void ReadFile() => throw new IOException("Disk read failed");

static void LoadReport(int id)
{
    try { ReadFile(); }
    catch (IOException ex)
    {
        throw new InvalidOperationException($"Report {id} could not be loaded", ex);
    }
}

try { LoadReport(7); }
catch (Exception ex)
{
    for (Exception? e = ex; e is not null; e = e.InnerException)
        Console.WriteLine($"{e.GetType().Name}: {e.Message}");
}
// Output:
// InvalidOperationException: Report 7 could not be loaded
// IOException: Disk read failed
```

```
InvalidOperationException  "Report 7 could not be loaded"   ← what the caller sees
   └── InnerException: IOException "Disk read failed"         ← root cause (GetBaseException)
```

### 🔑 Key Takeaway

When you throw a new exception from a `catch`, **always** pass the caught one as `innerException`. Otherwise the root cause is lost - which is just as bad as `throw ex;`.

---

## 4. ExceptionDispatchInfo

### 🧭 In a Nutshell

`ExceptionDispatchInfo` (namespace `System.Runtime.ExceptionServices`) captures an exception so you can rethrow it **later or on another thread** without losing its original stack trace.

### 🎯 Why Do We Need It?

`throw;` only works inside the `catch` block. If you store an exception (for example, from a background thread or a callback) and want to rethrow it later, `throw storedEx;` would reset the trace. `ExceptionDispatchInfo` is what `await` uses internally to rethrow a task's exception with its original trace.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
using System.Runtime.ExceptionServices;

ExceptionDispatchInfo? captured = null;

var worker = new Thread(() =>
{
    try { throw new TimeoutException("Worker timed out"); }
    catch (Exception ex) { captured = ExceptionDispatchInfo.Capture(ex); }
});
worker.Start();
worker.Join();

try
{
    captured?.Throw();       // rethrow on the main thread, original trace kept
}
catch (TimeoutException ex)
{
    Console.WriteLine(ex.Message);   // Output: Worker timed out
}
```

| Method | What it does |
|---|---|
| `ExceptionDispatchInfo.Capture(ex)` | Saves the exception and its current stack trace |
| `.Throw()` | Rethrows it, keeping the original trace (adds a "--- End of stack trace from previous location ---" marker) |
| `ExceptionDispatchInfo.Throw(ex)` | Shortcut: capture + throw in one call (.NET Core 2.0+) |
| `.SourceException` | The captured exception object |

### 🔑 Key Takeaway

`throw;` inside a `catch`; `ExceptionDispatchInfo` for rethrowing a **stored** exception anywhere else.

---

## 5. Exception Filters with when

### 🧭 In a Nutshell

An **exception filter** ⭐ (C# 6) adds a condition to a `catch`: `catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)`. The `catch` only runs if the type matches **and** the condition is `true`; otherwise the exception keeps searching for another handler as if this `catch` wasn't there.

### 🎯 Why Do We Need It?

Filters let you catch **only the cases you can handle**, based on data inside the exception (status code, SQL error number, a property), without catching everything and rethrowing the rest. They also run **before the stack is unwound**, so if the exception is not caught, the crash dump and debugger still show the exact original state.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A nightclub bouncer checks the guest list **at the door**. If you're not on it, you never enter - you don't go inside, get looked at, then get thrown back out.
- **Real project:** An HTTP client treats 404 as "not found → return null", retries on 503, and lets everything else bubble up. With `catch (HttpRequestException ex) { if (...) ... else throw; }`, every non-matching error is caught, unwound and rethrown - the debugger's first-chance break and crash dumps point at your rethrow line, not the real failure, and `finally` blocks deeper in the stack have already run.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
static string Describe(int code)
{
    try
    {
        throw new HttpRequestException("Request failed", null, (System.Net.HttpStatusCode)code);
    }
    catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.NotFound)
    {
        return "Not found - returning null";
    }
    catch (HttpRequestException ex) when ((int?)ex.StatusCode >= 500)
    {
        return "Server error - will retry";
    }
}

Console.WriteLine(Describe(404));   // Output: Not found - returning null
Console.WriteLine(Describe(503));   // Output: Server error - will retry
// Describe(401) → no filter matches → exception bubbles up to the caller
```

**Full** - filters run *before* unwinding (proved by output order), and the logging trick:

```csharp
static bool Log(Exception ex, string where)
{
    Console.WriteLine($"[filter] {where}: {ex.Message}");
    return false;                        // false = "don't catch, just observe"
}

static void Inner()
{
    try
    {
        throw new InvalidOperationException("Inner failed");
    }
    finally
    {
        Console.WriteLine("Inner finally");
    }
}

try
{
    try
    {
        Inner();
    }
    catch (Exception ex) when (Log(ex, "middle"))   // logs, never catches
    {
        Console.WriteLine("never printed");
    }
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Outer caught: {ex.Message}");
}

// Output:
// [filter] middle: Inner failed   ← filter runs FIRST (stack not unwound yet)
// Inner finally                   ← then unwinding runs the finally blocks
// Outer caught: Inner failed
```

How .NET handles an exception - **two passes**:

```mermaid
sequenceDiagram
    participant R as Runtime
    participant F as catch filters (when)
    participant FI as finally blocks
    participant H as chosen catch
    R->>F: Pass 1: walk up the stack, test types + filters
    F-->>R: first match found (stack still intact)
    R->>FI: Pass 2: unwind, run finally blocks below the handler
    R->>H: run the matching catch block
```

| Approach | Stack unwound for non-matching errors? | Debugger/crash dump shows | Readability |
|---|---|---|---|
| `catch (X ex) when (cond)` ⭐ | ❌ No | Original throw location | Condition next to the catch |
| `catch (X ex) { if (!cond) throw; ... }` | ✅ Yes | The rethrow line | Extra nesting |

Rules to remember:

1. The filter is any `bool` expression; it can use `ex` and local variables.
2. If the filter **throws**, that exception is swallowed and the filter counts as `false`.
3. Filters can call methods with side effects (like logging), but keep them fast and safe.
4. Several `catch` blocks of the **same type** with different filters are allowed.

### 🔑 Key Takeaway

`when` decides **whether** to catch, without touching the stack. Prefer it over "catch, check, rethrow".

> **Memory hook:** "**when** = bouncer at the door; **if + throw;** = let them in, then kick them out."

---

## Where It's Used in Real Projects

**1. Retry only on transient SQL errors (filter on error number)**

```csharp
static readonly int[] TransientErrors = [-2, 1205, 40501, 40613]; // timeout, deadlock, Azure throttling

for (int attempt = 1; ; attempt++)
{
    try
    {
        await SaveAsync(order);
        break;
    }
    catch (SqlException ex) when (TransientErrors.Contains(ex.Number) && attempt < 3)
    {
        await Task.Delay(TimeSpan.FromMilliseconds(200 * attempt));
    }
}
```

**2. Repository that adds context while preserving the cause**

```csharp
public async Task<Order> GetAsync(int id)
{
    try
    {
        return await _db.Orders.SingleAsync(o => o.Id == id);
    }
    catch (InvalidOperationException ex)          // SingleAsync: no row
    {
        throw new OrderNotFoundException(id, ex); // custom exception + inner
    }
}
```

**3. Ignoring cancellation during shutdown**

```csharp
try
{
    await worker.RunAsync(stoppingToken);
}
catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
{
    // normal shutdown, not an error
}
```

---

## Which One Should I Use?

| I want to... | Use |
|---|---|
| Reject bad arguments | `ArgumentXxxException.ThrowIfXxx(...)` / `throw new ArgumentXxxException` |
| Signal wrong object state | `throw new InvalidOperationException(...)` |
| Log/clean up and pass the error on unchanged | `throw;` |
| Add context or translate to my layer's exception | `throw new MyException("context", ex);` |
| Rethrow a stored exception later/elsewhere | `ExceptionDispatchInfo.Capture(ex).Throw()` |
| Catch only some cases of one exception type | `catch (X ex) when (condition)` |
| Log every exception passing through without catching | `catch (Exception ex) when (Log(ex))` returning `false` |

```mermaid
flowchart TD
    A[Inside a catch block] --> B{Can you fully handle it here?}
    B -- Yes --> C[Handle, don't rethrow]
    B -- No --> D{Need to add context or<br/>change the exception type?}
    D -- Yes --> E["throw new X(msg, ex)"]
    D -- No --> F["throw;"]
    A --> G{Should you have caught it at all?}
    G -- Only some cases --> H[Add a when filter instead]
```

---

## Common Mistakes

**Throwing**
- Throwing the base `Exception` type - callers can't catch it specifically:

```csharp
// ❌
throw new Exception("User not found");
// ✅
throw new KeyNotFoundException($"User {id} not found");   // or a custom UserNotFoundException
```

- Hard-coding parameter names as strings (`"nmae"`) - use `nameof` or the `ThrowIf...` helpers.
- Using exceptions for normal control flow (e.g. to exit a loop or signal "not found" in a hot path) - exceptions are slow.

**throw vs throw ex**
- `throw ex;` - resets the stack trace (CA2200).
- `throw new X("msg");` inside a catch **without** passing `ex` as inner - loses the root cause.

```csharp
// ❌ root cause lost
catch (SqlException ex) { throw new DataException("Save failed"); }
// ✅
catch (SqlException ex) { throw new DataException("Save failed", ex); }
```

**Filters**
- Putting slow or risky code in a filter (DB calls, code that can throw). If the filter throws, it silently counts as `false`.
- Returning `true` from a "logging" filter by accident - then you swallow the exception.
- Writing `catch (X ex) { if (!cond) throw; }` when `when (cond)` would be cleaner and keep the stack intact.

---

## Try It Yourself

**Exercise 1 (easy):** Write `void SetDiscount(decimal percent)` that throws `ArgumentOutOfRangeException` if `percent` is below 0 or above 50, using the .NET 8 guard helpers.

**Exercise 2 (medium):** This code loses information. Fix both problems:

```csharp
try { _repo.Save(order); }
catch (Exception ex)
{
    _logger.LogError(ex.Message);
    throw ex;
}
```

**Exercise 3 (medium):** Write a `catch` that handles `HttpRequestException` only for status 429 (Too Many Requests) and prints `"Rate limited"`. Any other status must bubble up untouched.

### Answers

```csharp
// 1
static void SetDiscount(decimal percent)
{
    ArgumentOutOfRangeException.ThrowIfNegative(percent);
    ArgumentOutOfRangeException.ThrowIfGreaterThan(percent, 50m);
    Console.WriteLine($"Discount set to {percent}%");
}
SetDiscount(20);   // Output: Discount set to 20%

// 2 - log the full exception (not just Message) and keep the stack trace
try { _repo.Save(order); }
catch (Exception ex)
{
    _logger.LogError(ex, "Saving order {OrderId} failed", order.Id);
    throw;
}

// 3
try
{
    await client.GetStringAsync(url);
}
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.TooManyRequests)
{
    Console.WriteLine("Rate limited");
}
```

---

## Interview Questions

### Q1. ⭐ What is the difference between `throw` and `throw ex`?

> **Answer:** Both rethrow the same exception object. `throw;` preserves the original stack trace. `throw ex;` resets the stack trace to the current line, hiding where the error really started. Always use `throw;` (analyzer rule CA2200).

| | `throw;` | `throw ex;` |
|---|---|---|
| Stack trace | Preserved | Reset |
| Allowed outside `catch` | ❌ | ✅ |
| Recommended | ✅ | ❌ |

---

### Q2. ⭐ What are exception filters, and how do they differ from catching and rethrowing?

> **Answer:** `catch (X ex) when (condition)` catches only when the condition is true. Filters run during the first pass of exception handling, before the stack is unwound. If the filter is false, the stack and `finally` blocks are untouched and the search continues, so debuggers and crash dumps see the original location. Catch-and-rethrow unwinds the stack first.

---

### Q3. ⭐ When should you wrap an exception, and how?

> **Answer:** When you can add useful context or need to translate a low-level exception into your layer's abstraction (e.g. `SqlException` → `OrderSaveException`). Always pass the original as the `innerException` constructor argument so the root cause is kept.

---

### Q4. What happens if an exception filter throws?

> **Answer:** The exception from the filter is swallowed and the filter is treated as `false`. The original exception continues looking for a handler.

---

### Q5. What is `ExceptionDispatchInfo` used for?

> **Answer:** To capture an exception and rethrow it later or on a different thread while preserving its original stack trace. `await` uses it to rethrow a faulted task's exception.

---

### Q6. What is a throw expression?

> **Answer:** A C# 7 feature that allows `throw` in expression contexts: `x ?? throw new ArgumentNullException(nameof(x))`, `cond ? value : throw ...`, and in expression-bodied members.

---

### Q7. Which exceptions should you never throw yourself?

> **Answer:** `Exception`, `SystemException`, `ApplicationException` (too general), and `NullReferenceException`, `IndexOutOfRangeException`, `AccessViolationException`, `StackOverflowException`, `OutOfMemoryException` (reserved for the runtime). Throw a specific standard exception or a custom one instead.

---

### Q8. How can you log an exception without catching it?

> **Answer:** Use a filter that logs and returns `false`: `catch (Exception ex) when (Log(ex)) { }`. The exception is observed with the stack intact and continues to the real handler.

---

Prev: [Exception Hierarchy and try / catch / finally](01-Exception-Hierarchy-and-try-catch-finally.md) · Up: [Exception Handling](README.md) · Next: [Custom Exceptions](03-Custom-Exceptions.md)

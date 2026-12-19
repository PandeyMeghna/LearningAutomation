# Exception Hierarchy and try / catch / finally

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What an Exception Is](#1-what-an-exception-is)
- [2. The Exception Hierarchy](#2-the-exception-hierarchy)
- [3. The Exception Class Members](#3-the-exception-class-members)
- [4. try and catch](#4-try-and-catch)
- [5. finally](#5-finally)
- [6. using as a Shortcut for finally](#6-using-as-a-shortcut-for-finally)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Programs meet situations they can't handle in the normal flow: a file is missing, the network drops, a user types "abc" where a number was expected, a database row doesn't exist. C# reports these situations with **exceptions** - objects that describe what went wrong and that travel up the call stack until some code handles them. If nobody handles one, the program crashes. This note explains what an exception is, how the built-in exception types are organized in a **class hierarchy** (so you know which ones to catch), what information an exception carries, and how `try`, `catch` and `finally` let you handle errors and always clean up resources.

> **Remember:** `try` = "attempt this". `catch` = "if *this kind* of error happens, do that". `finally` = "always run this, error or not". Catch **specific** types first, general types last.

**Before you read this:** classes and inheritance ([02-OOP](../02-OOP/README.md)), methods and the call stack ([Methods and Parameters](../01-Basics/03-Methods-and-Parameters.md)), and `IDisposable` basics ([Stack vs Heap and Garbage Collection](../03-Types-and-Memory/02-Stack-vs-Heap-and-Garbage-Collection.md)).

---

## 1. What an Exception Is

### 🧭 In a Nutshell

An **exception** ⭐ is an object (an instance of `System.Exception` or a class derived from it) that is **thrown** when an operation can't complete. Throwing stops the current method immediately, and the runtime searches **up the call stack** (the chain of methods that called each other) for a matching `catch` block. This search-and-exit process is called **stack unwinding**.

### 🎯 Why Do We Need It?

Exceptions give you one consistent way to report failure that **cannot be ignored by accident** and that carries rich details (message, type, stack trace). The old style - returning error codes like `-1` or `false` - is easy to forget to check, so the program continues with bad data and fails later in a confusing place. Error codes also have to be passed manually through every layer.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A fire alarm. When it goes off on floor 3, it doesn't wait for floor 3 to "return a status". Everybody stops what they're doing, and the alarm reaches whoever is responsible (the fire warden). If nobody responds, the building is evacuated (the app crashes).
- **Real project:** A web request calls a controller → service → repository → database driver. The driver throws `SqlException`. No layer in between needs `if (error) return error;` code; the exception travels straight up to a global handler that logs it and returns HTTP 500. With error codes, every layer would need to check and pass the error, and one forgotten check would silently save half an order.

### 💻 Code: Simple First, Then Full

**Simple** - an unhandled exception:

```csharp
int[] numbers = [1, 2, 3];
Console.WriteLine(numbers[5]);
// Output (crash):
// Unhandled exception. System.IndexOutOfRangeException: Index was outside the bounds of the array.
//    at Program.<Main>$(String[] args) in Program.cs:line 2
```

**Full** - how an exception travels up the stack:

```csharp
static void Main()
{
    try
    {
        A();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine($"Main caught: {ex.Message}");
    }
    Console.WriteLine("Program continues");
}

static void A() { Console.WriteLine("A start"); B(); Console.WriteLine("A end"); }
static void B() { Console.WriteLine("B start"); throw new InvalidOperationException("Boom in B"); }

// Output:
// A start
// B start
// Main caught: Boom in B
// Program continues
```

Step by step (notice "A end" never prints):

```
Call stack while running        What happens on throw
---------------------------     --------------------------------------------
B()   ← throw here              1. B stops immediately. No catch in B.
A()                             2. A stops immediately ("A end" skipped). No catch.
Main() ← try/catch              3. Main has a matching catch → handler runs.
                                4. Execution continues after the try/catch.
```

### 🔑 Key Takeaway

An exception **jumps** up the call stack to the nearest matching `catch`, skipping the rest of every method in between. No matching `catch` anywhere = crash.

---

## 2. The Exception Hierarchy

### 🧭 In a Nutshell

All exceptions inherit from `System.Exception` ⭐. .NET groups them in a family tree: general types at the top, specific types below. A `catch` for a base type also catches **all** its derived types.

### 🎯 Why Do We Need It?

The hierarchy lets you choose how broadly to catch: `catch (FileNotFoundException)` handles exactly one problem, `catch (IOException)` handles every I/O problem, and `catch (Exception)` handles everything. Knowing the tree tells you which exceptions you'll catch and in which order to write your `catch` blocks.

### 💻 Code: Simple First, Then Full

**The tree (most important types):**

```mermaid
flowchart TD
    O[System.Object] --> E[System.Exception ⭐]
    E --> S[SystemException]
    E --> AE[AggregateException]
    E --> HR[HttpRequestException]
    E --> JE[JsonException]
    E --> APP[ApplicationException<br/>legacy - don't use]
    S --> ARG[ArgumentException ⭐]
    ARG --> ANE[ArgumentNullException ⭐]
    ARG --> AOR[ArgumentOutOfRangeException ⭐]
    S --> IOE[InvalidOperationException ⭐]
    IOE --> ODE[ObjectDisposedException]
    S --> NRE[NullReferenceException]
    S --> IDX[IndexOutOfRangeException]
    S --> IC[InvalidCastException]
    S --> FE[FormatException]
    S --> AR[ArithmeticException]
    AR --> DBZ[DivideByZeroException]
    AR --> OF[OverflowException]
    S --> IO[IOException]
    IO --> FNF[FileNotFoundException]
    IO --> DNF[DirectoryNotFoundException]
    S --> OCE[OperationCanceledException]
    OCE --> TCE[TaskCanceledException]
    S --> KNF[KeyNotFoundException]
    S --> NSE[NotSupportedException]
    S --> NIE[NotImplementedException]
    S --> TE[TimeoutException]
    S --> UAE[UnauthorizedAccessException]
```

**Simple** - a base-type catch catches derived types:

```csharp
try
{
    File.ReadAllText("missing.txt");          // throws FileNotFoundException
}
catch (IOException ex)                        // FileNotFoundException IS-A IOException
{
    Console.WriteLine(ex.GetType().Name);
}
// Output: FileNotFoundException
```

**Full** - common exceptions and what causes them:

| Exception ⭐ | Typical cause | Usually means |
|---|---|---|
| `ArgumentNullException` | Passing `null` to a method that needs a value | Caller bug |
| `ArgumentOutOfRangeException` | Negative quantity, index past the end of a list | Caller bug |
| `ArgumentException` | Argument has a bad value/format | Caller bug |
| `InvalidOperationException` | Object is in the wrong state (e.g. `.First()` on empty list, modifying a collection during `foreach`) | Logic bug |
| `NullReferenceException` | Using a member on a `null` reference | Bug - never throw it yourself |
| `IndexOutOfRangeException` | `array[10]` on a 3-item array | Bug |
| `KeyNotFoundException` | `dict["missing"]` | Use `TryGetValue` |
| `FormatException` | `int.Parse("abc")` | Use `TryParse` for user input |
| `InvalidCastException` | `(string)(object)42` | Bug / use `as` or `is` |
| `DivideByZeroException` | Integer `/ 0` | Validate input |
| `IOException`, `FileNotFoundException` | Missing/locked file, disk issues | Environment problem - handle |
| `HttpRequestException` | Network failure, DNS, non-success with `EnsureSuccessStatusCode` | Transient - retry/handle |
| `TimeoutException` | Operation took too long | Transient - retry/handle |
| `OperationCanceledException` | A `CancellationToken` was cancelled | Expected - usually not an error |
| `NotImplementedException` | Placeholder method not written yet | Must never reach production |
| `NotSupportedException` | Operation not supported by this type (e.g. writing to a read-only stream) | Design limit |
| `OutOfMemoryException`, `StackOverflowException` | Runtime fatal problems | Don't catch (stack overflow can't be caught) |

### 🔑 Key Takeaway

Two big groups: **usage errors** (`Argument*`, `InvalidOperation`, `NullReference`) mean a bug - fix the code, don't catch them. **Environment errors** (`IOException`, `HttpRequestException`, `TimeoutException`) can happen in correct code - those are the ones you handle.

> **Memory hook:** "Catch the **weather**, fix the **bugs**." (Network/files are weather; null/argument errors are bugs.)

---

## 3. The Exception Class Members

### 🧭 In a Nutshell

Every exception carries the same core information, defined on `System.Exception`: a message, a stack trace, an optional inner exception and a few more properties.

### 🎯 Why Do We Need It?

These properties are what you log and read when diagnosing a production bug at 2 a.m. Knowing them helps you log the right thing (`ex.ToString()`, not just `ex.Message`).

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
try
{
    int.Parse("abc");
}
catch (FormatException ex)
{
    Console.WriteLine(ex.Message);
}
// Output (.NET 8): The input string 'abc' was not in a correct format.
```

**Full** - all the useful members:

```csharp
try
{
    try
    {
        int zero = 0;
        Console.WriteLine(10 / zero);
    }
    catch (DivideByZeroException inner)
    {
        // Wrap with more context, keep the original as InnerException
        throw new InvalidOperationException("Could not calculate average price", inner);
    }
}
catch (Exception ex)
{
    ex.Data["OrderId"] = 42;                              // attach extra info
    Console.WriteLine(ex.GetType().Name);                 // Output: InvalidOperationException
    Console.WriteLine(ex.Message);                        // Output: Could not calculate average price
    Console.WriteLine(ex.InnerException?.Message);        // Output: Attempted to divide by zero.
    Console.WriteLine(ex.GetBaseException().GetType().Name); // Output: DivideByZeroException
    Console.WriteLine(ex.Data["OrderId"]);                // Output: 42
    Console.WriteLine(ex.StackTrace is not null);         // Output: True
}
```

| Member ⭐ | What it gives you in plain words |
|---|---|
| `Message` | Human-readable description of the error |
| `StackTrace` | The chain of method calls (with file/line in debug builds) where it was thrown |
| `InnerException` | The original exception this one wraps (or `null`) |
| `GetBaseException()` | Follows `InnerException` to the root cause |
| `ToString()` ⭐ | Type + message + stack trace + all inner exceptions - **log this** |
| `Data` | A dictionary for extra key/value details |
| `Source` | Name of the assembly/app that threw it |
| `HResult` | Numeric error code (mostly for COM/Win32 interop) |
| `TargetSite` | The method that threw it |
| `HelpLink` | Optional URL to documentation |

### 🔑 Key Takeaway

`Message` is for humans, `ToString()` is for logs. Always keep the original error as `InnerException` when you wrap.

---

## 4. try and catch

### 🧭 In a Nutshell

`try { }` wraps code that may throw. One or more `catch (SomeException ex) { }` blocks follow it; the runtime runs the **first** one whose type matches the thrown exception.

### 🎯 Why Do We Need It?

`try`/`catch` lets you **recover** from errors you expect (retry, show a friendly message, use a fallback value) instead of crashing. It also lets you treat different errors differently: a missing file might mean "use default settings", while a permission error means "tell the admin".

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A hospital triage desk. Patients (exceptions) are checked against the list top to bottom: "heart attack → cardiology", "broken bone → orthopaedics", "anything else → general doctor". The specific rules must come before the general one, or everyone goes to the general doctor.
- **Real project:** Reading an optional config file: catch `FileNotFoundException` and use defaults, but let other errors bubble up. If you wrote `catch (Exception)` instead, a typo-caused `NullReferenceException` or a corrupt-JSON error would also silently fall back to defaults - your app would run with the wrong settings and nobody would know.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
string input = "abc";                    // pretend the user typed this

try
{
    int age = int.Parse(input);
    Console.WriteLine($"Age: {age}");
}
catch (FormatException)
{
    Console.WriteLine("Please enter a number.");
}
// Output: Please enter a number.
```

**Full** - multiple catches, order and the catch forms:

```csharp
static string LoadSettings(string path)
{
    try
    {
        return File.ReadAllText(path);
    }
    catch (FileNotFoundException)                    // 1. most specific first
    {
        return "{}";                                 //    recover: default settings
    }
    catch (UnauthorizedAccessException ex)           // 2. another specific case
    {
        Console.WriteLine($"No permission: {ex.Message}");
        throw;                                       //    can't recover → rethrow
    }
    catch (IOException ex)                           // 3. more general (parent type)
    {
        Console.WriteLine($"I/O problem: {ex.Message}");
        throw;
    }
    // No catch (Exception): anything else (bugs) should bubble up
}

Console.WriteLine(LoadSettings("does-not-exist.json"));   // Output: {}
```

How the runtime picks a `catch`:

```mermaid
flowchart TD
    T[Exception thrown in try] --> C1{Is it FileNotFoundException?}
    C1 -- yes --> H1[run catch 1]
    C1 -- no --> C2{Is it UnauthorizedAccessException?}
    C2 -- yes --> H2[run catch 2]
    C2 -- no --> C3{Is it IOException or derived?}
    C3 -- yes --> H3[run catch 3]
    C3 -- no --> UP[go up to the caller]
```

| `catch` form | Meaning |
|---|---|
| `catch (FormatException ex)` | Catch this type (and derived), use the object as `ex` |
| `catch (FormatException)` | Catch this type, don't need the object |
| `catch (Exception ex)` | Catch everything (use only at app boundaries) |
| `catch { }` | Catch everything, no object (avoid) |
| `catch (Exception ex) when (...)` | Catch only if a condition is true - see [02](02-Throwing-Rethrowing-and-Exception-Filters.md) |

### 🔑 Key Takeaway

Order catches from **most specific to most general** (the compiler gives error CS0160 if a general catch hides a specific one). Only catch what you can actually handle.

---

## 5. finally

### 🧭 In a Nutshell

A `finally { }` block runs **after** the `try` (and any `catch`), **whether or not** an exception happened - even if the `try` returns early or a `catch` rethrows.

### 🎯 Why Do We Need It?

`finally` guarantees cleanup: closing files, releasing locks, stopping timers, resetting a "busy" flag. Without it, any exception between "open" and "close" skips the close line, leaving a file locked, a database connection leaked or a UI spinner spinning forever.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Leaving a hotel room. Whether your trip went well or you're rushing out because of an emergency, you return the key card at the desk.
- **Real project:** Database connections come from a **pool** (a limited set of reusable connections, e.g. 100). If an exception skips `connection.Close()` on every failed request, the pool empties after 100 errors and the whole site starts timing out - even for requests that would succeed.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
try
{
    Console.WriteLine("Working");
    throw new Exception("oops");
}
catch (Exception ex)
{
    Console.WriteLine($"Caught {ex.Message}");
}
finally
{
    Console.WriteLine("Cleanup");
}
// Output:
// Working
// Caught oops
// Cleanup
```

**Full** - `finally` with `return` and with no `catch`:

```csharp
static int GetValue()
{
    int x = 1;
    try
    {
        return x;            // return value (1) is decided here...
    }
    finally
    {
        x = 99;              // ...finally still runs, but doesn't change the returned 1
        Console.WriteLine("finally ran");
    }
}
Console.WriteLine(GetValue());
// Output:
// finally ran
// 1

static void Process(bool fail)
{
    Console.WriteLine("Lock taken");
    try
    {
        if (fail) throw new InvalidOperationException("bad state");
        Console.WriteLine("Work done");
    }
    finally                                   // try/finally with NO catch
    {
        Console.WriteLine("Lock released");   // runs, then the exception keeps going up
    }
}

try { Process(fail: true); }
catch (InvalidOperationException ex) { Console.WriteLine($"Caller: {ex.Message}"); }
// Output:
// Lock taken
// Lock released
// Caller: bad state
```

Execution order in every case:

| Case | Runs |
|---|---|
| No exception | `try` → `finally` |
| Exception, caught | `try` (until throw) → matching `catch` → `finally` |
| Exception, not caught here | `try` (until throw) → `finally` → exception goes up |
| `return` inside `try` | `try` (value computed) → `finally` → method returns |
| `catch` rethrows | `try` → `catch` → `finally` → exception goes up |

When `finally` does **not** run: `Environment.FailFast(...)`, the process is killed, a `StackOverflowException`, or (often) an unhandled exception that terminates the process before unwinding.

### 🔑 Key Takeaway

`finally` = **guaranteed cleanup**. You can't `return` from it (CS0157), and you shouldn't throw from it - that would hide the original exception.

---

## 6. using as a Shortcut for finally

### 🧭 In a Nutshell

`using` on an `IDisposable` object (a class with a `Dispose()` method that frees resources) is compiled into `try { ... } finally { obj.Dispose(); }`.

### 🎯 Why Do We Need It?

`using` gives you the safety of `finally` in one line, so you never forget to dispose files, streams, DB connections or HTTP responses.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
using var writer = new StreamWriter("log.txt");   // C# 8 using declaration
writer.WriteLine("Hello");
// writer.Dispose() runs automatically at the end of the scope, even on exception
```

**Full** - what the compiler generates:

```csharp
// You write
using (var conn = new SqlConnection(cs))
{
    conn.Open();
    // ... may throw ...
}

// Compiler generates (simplified)
var conn = new SqlConnection(cs);
try
{
    conn.Open();
    // ...
}
finally
{
    conn?.Dispose();          // closes the connection and returns it to the pool
}
```

| Form | Disposed when | Version |
|---|---|---|
| `using (var x = ...) { }` | At the closing brace | C# 1 |
| `using var x = ...;` | At the end of the enclosing scope | C# 8 |
| `await using var x = ...;` | Calls `DisposeAsync()` at end of scope | C# 8 |

### 🔑 Key Takeaway

For anything `IDisposable`, prefer `using` over a hand-written `finally`.

---

## Where It's Used in Real Projects

**1. Optional file with fallback (catch a specific exception)**

```csharp
public AppSettings Load()
{
    try
    {
        return JsonSerializer.Deserialize<AppSettings>(File.ReadAllText("settings.json"))
               ?? new AppSettings();
    }
    catch (FileNotFoundException)
    {
        _logger.LogInformation("settings.json not found, using defaults");
        return new AppSettings();
    }
}
```

**2. UI busy indicator that must always reset (finally)**

```csharp
public async Task SaveAsync()
{
    IsBusy = true;
    try
    {
        await _api.SaveAsync(Model);
        Status = "Saved";
    }
    catch (HttpRequestException)
    {
        Status = "Network error, please retry";
    }
    finally
    {
        IsBusy = false;          // spinner stops in every case
    }
}
```

**3. Releasing a semaphore (try/finally without catch)**

```csharp
await _semaphore.WaitAsync();
try
{
    await DoLimitedWorkAsync();
}
finally
{
    _semaphore.Release();        // forgetting this deadlocks every later caller
}
```

---

## Which One Should I Use?

| Goal | Use |
|---|---|
| Recover from an expected error | `try` + specific `catch` |
| Always clean up, but let the error continue | `try` + `finally` (no catch) |
| Clean up an `IDisposable` | `using` / `using var` / `await using` |
| Recover **and** clean up | `try` + `catch` + `finally` |
| Expected invalid input (parsing, lookups) | `TryParse` / `TryGetValue` - no exception at all |

```mermaid
flowchart TD
    A[Code that may fail] --> B{Can you avoid the exception<br/>with a check or TryXxx?}
    B -- Yes --> C[Use TryParse / TryGetValue / if]
    B -- No --> D{Can you do something useful<br/>when it fails here?}
    D -- Yes --> E[try + specific catch]
    D -- No --> F{Need cleanup?}
    F -- IDisposable --> G[using]
    F -- Other cleanup --> H[try + finally]
    F -- No --> I[No try at all - let it bubble up]
```

---

## Common Mistakes

**Hierarchy**
- Catching `NullReferenceException` or `IndexOutOfRangeException` - they signal bugs; fix the code instead.
- Deriving your own exceptions from `ApplicationException` - Microsoft recommends deriving from `Exception`.

**try / catch**
- Putting a general catch before a specific one:

```csharp
// ❌ CS0160: the IOException catch can never run
try { } catch (Exception) { } catch (IOException) { }
// ✅ specific first
try { } catch (IOException) { } catch (Exception) { }
```

- Empty catch blocks (`catch { }`) - the error disappears and the program continues in a broken state.
- Wrapping every line in its own `try`/`catch` - noisy and usually wrong. Catch where you can act.

**finally / using**
- Declaring a variable inside `try` and trying to use it in `finally` - it's out of scope. Declare it before `try`.
- Throwing inside `finally` - it replaces (hides) the original exception.
- Writing `try/finally { x.Dispose(); }` by hand when `using` does it safely, including the null check.

---

## Try It Yourself

**Exercise 1 (easy):** Write a method `int SafeDivide(int a, int b)` that returns `a / b`, but prints `"Cannot divide by zero"` and returns `0` when `b` is `0`. Use `try`/`catch`.

**Exercise 2 (easy):** Predict the output:

```csharp
try
{
    Console.WriteLine("1");
    throw new ArgumentNullException("name");
    Console.WriteLine("2");
}
catch (ArgumentException) { Console.WriteLine("3"); }
catch (Exception)         { Console.WriteLine("4"); }
finally                   { Console.WriteLine("5"); }
Console.WriteLine("6");
```

**Exercise 3 (medium):** Write `string ReadFirstLine(string path)` that returns the first line of a file, returns `""` if the file doesn't exist, lets other errors bubble up, and always closes the file.

### Answers

```csharp
// 1
static int SafeDivide(int a, int b)
{
    try { return a / b; }
    catch (DivideByZeroException)
    {
        Console.WriteLine("Cannot divide by zero");
        return 0;
    }
}
Console.WriteLine(SafeDivide(10, 0));
// Output:
// Cannot divide by zero
// 0
// (In real code, prefer: if (b == 0) ... - avoid exceptions you can predict.)
```

**2:** Output is `1`, `3`, `5`, `6`. `"2"` is skipped (the compiler warns it's unreachable). `ArgumentNullException` derives from `ArgumentException`, so the first catch matches, then `finally` runs, then execution continues.

```csharp
// 3
static string ReadFirstLine(string path)
{
    try
    {
        using var reader = new StreamReader(path);   // always disposed
        return reader.ReadLine() ?? "";
    }
    catch (FileNotFoundException)
    {
        return "";
    }
}
```

---

## Interview Questions

### Q1. ⭐ What is an exception and what happens when one is thrown?

> **Answer:** An exception is an object derived from `System.Exception` that represents an error. When thrown, the current method stops, and the runtime unwinds the call stack looking for a matching `catch`. `finally` blocks run along the way. If no handler is found, the process crashes with an unhandled exception.

---

### Q2. ⭐ What is the base class of all exceptions? What is the difference between `SystemException` and `ApplicationException`?

> **Answer:** `System.Exception`. `SystemException` is the base of most exceptions thrown by the runtime and BCL. `ApplicationException` was originally meant for app-defined exceptions but adds no value; Microsoft now recommends deriving custom exceptions directly from `Exception`.

---

### Q3. ⭐ Why does the order of catch blocks matter?

> **Answer:** The runtime picks the first `catch` whose type matches, and a base type matches all derived types. Specific types must come first; if a general catch comes first, the compiler reports CS0160 because the later one is unreachable.

---

### Q4. ⭐ Does `finally` always run?

> **Answer:** It runs after `try`/`catch` in all normal cases, including `return`, `break` and rethrows. It does not run if the process is terminated: `Environment.FailFast`, process kill, `StackOverflowException`, or an unhandled exception that ends the process before unwinding.

---

### Q5. If `try` has `return x;` and `finally` changes `x`, what is returned?

> **Answer:** The value computed at the `return` statement. `finally` runs afterwards but can't change an already-evaluated return value (for value types; for a reference type, it can still mutate the object the reference points to). You also can't `return` from inside `finally`.

```csharp
int x = 1; try { return x; } finally { x = 99; }   // returns 1
```

---

### Q6. How is `using` related to `finally`?

> **Answer:** `using` is syntactic sugar for `try { ... } finally { obj?.Dispose(); }`. It guarantees `Dispose` runs even when an exception is thrown.

---

### Q7. What's the difference between `Message` and `ToString()`?

> **Answer:** `Message` is just the description. `ToString()` includes the exception type, message, stack trace and all inner exceptions - it's what you should log.

---

### Q8. Can you catch a `StackOverflowException`?

> **Answer:** No. Since .NET 2.0 a stack overflow terminates the process. `OutOfMemoryException` can technically be caught but the app is usually in an unreliable state, so you shouldn't try to recover from it.

---

Up: [Exception Handling](README.md) · Next: [Throwing, Rethrowing and Exception Filters](02-Throwing-Rethrowing-and-Exception-Filters.md)

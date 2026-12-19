# Custom Exceptions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. When to Create a Custom Exception](#1-when-to-create-a-custom-exception)
- [2. Writing a Custom Exception](#2-writing-a-custom-exception)
- [3. Designing an Exception Hierarchy for Your App](#3-designing-an-exception-hierarchy-for-your-app)
- [4. Serialization and Legacy Patterns](#4-serialization-and-legacy-patterns)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The built-in exceptions describe **technical** problems: a null argument, a missing file, a bad cast. But your application also has **business** failures: "insufficient funds", "order already shipped", "product out of stock". If you report those with a generic `Exception` or `InvalidOperationException`, callers can't tell them apart from real bugs, can't catch them specifically and can't read structured details like *which* order or *how much* money was missing. A **custom exception** is your own class derived from `Exception` that names a specific failure and carries the data needed to handle it. This note covers when a custom exception is worth creating (and when it isn't), how to write one correctly, how to organize a small exception hierarchy for an application, and which old patterns (like `[Serializable]`) you no longer need.

> **Remember:** Create a custom exception when a caller needs to **catch it specifically** or needs **extra data** to handle it. Derive from `Exception`, end the name with `Exception`, provide the standard constructors, and add read-only properties for the details.

**Before you read this:** [Exception Hierarchy and try / catch / finally](01-Exception-Hierarchy-and-try-catch-finally.md) and [Throwing, Rethrowing and Exception Filters](02-Throwing-Rethrowing-and-Exception-Filters.md); inheritance and constructors ([02-OOP](../02-OOP/README.md)).

---

## 1. When to Create a Custom Exception

### 🧭 In a Nutshell

A custom exception is justified when the failure is **specific to your domain** and someone will **handle it differently** from other errors. If a standard exception already describes the problem exactly, use the standard one.

### 🎯 Why Do We Need It?

Custom exceptions make business failures **catchable by type** and **self-describing**. A `catch (InsufficientFundsException ex)` that reads `ex.Shortfall` is clear and safe. The alternative - catching `InvalidOperationException` and checking whether `ex.Message` contains "funds" - breaks the moment someone rewords the message or translates it.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Hospital codes. "Code Blue" means cardiac arrest, "Code Red" means fire. Staff react instantly to the code, without reading a long description. A generic "something is wrong" alarm would make everyone stop and investigate.
- **Real project:** An API maps `NotFoundException` → 404, `ValidationException` → 400, `ConflictException` → 409 in one global handler. Services just throw; controllers stay clean. Without custom types, every controller needs its own `try`/`catch` and status-code logic, and they drift apart.

### 💻 Code: Simple First, Then Full

**Simple** - the decision in code:

```csharp
// ✅ Standard exception describes it exactly → use it
ArgumentNullException.ThrowIfNull(customer);

// ✅ Domain failure, caller handles it specially and needs data → custom exception
if (account.Balance < amount)
    throw new InsufficientFundsException(account.Id, amount - account.Balance);
```

**Full** - decision checklist:

```mermaid
flowchart TD
    A[Need to report a failure] --> B{Does a standard exception<br/>describe it exactly?}
    B -- Yes --> C[Use ArgumentException,<br/>InvalidOperationException, ...]
    B -- No --> D{Will a caller catch this type<br/>or need extra data?}
    D -- No --> C
    D -- Yes --> E{Is it an expected, frequent outcome?<br/>e.g. 'not found' in a search}
    E -- Yes --> F[Return a result instead:<br/>null, bool TryXxx, Result type]
    E -- No --> G[Create a custom exception ⭐]
```

| Situation | Custom exception? | Better choice |
|---|---|---|
| Null argument | ❌ | `ArgumentNullException` |
| Method called in the wrong state | ❌ (usually) | `InvalidOperationException` |
| "Insufficient funds", "order already shipped" | ✅ | `InsufficientFundsException`, `OrderStateException` |
| Entity not found, mapped to HTTP 404 | ✅ | `NotFoundException` |
| User typed an invalid number | ❌ | `int.TryParse` |
| Search returned no rows (common) | ❌ | Return `null` / empty list |

### 🔑 Key Takeaway

A custom exception is an **API**: create one only when someone will catch it or read its data.

---

## 2. Writing a Custom Exception

### 🧭 In a Nutshell

A custom exception ⭐ is a class that inherits from `Exception`, has a name ending in `Exception`, provides the **three standard constructors**, and adds **read-only properties** for domain data.

### 🎯 Why Do We Need It?

Following the standard shape makes your exception behave like every other .NET exception: it can carry a message, wrap an inner exception, work with logging frameworks, and be understood instantly by other developers.

### 💻 Code: Simple First, Then Full

**Simple** - the minimum correct custom exception:

```csharp
public class OrderNotFoundException : Exception
{
    public OrderNotFoundException() { }
    public OrderNotFoundException(string message) : base(message) { }
    public OrderNotFoundException(string message, Exception innerException)
        : base(message, innerException) { }
}

try { throw new OrderNotFoundException("Order 42 not found"); }
catch (OrderNotFoundException ex) { Console.WriteLine(ex.Message); }
// Output: Order 42 not found
```

**Full** - with domain data and a helpful default message:

```csharp
public sealed class InsufficientFundsException : Exception
{
    public string AccountId { get; }
    public decimal Requested { get; }
    public decimal Available { get; }
    public decimal Shortfall => Requested - Available;

    // Main constructor: domain data → automatic, consistent message
    public InsufficientFundsException(string accountId, decimal requested, decimal available,
                                      Exception? innerException = null)
        : base($"Account {accountId} has {available:C} but {requested:C} was requested.",
               innerException)
    {
        AccountId = accountId;
        Requested = requested;
        Available = available;
    }

    // Standard constructors (keep for consistency with framework guidelines)
    public InsufficientFundsException() { AccountId = ""; }
    public InsufficientFundsException(string message) : base(message) { AccountId = ""; }
    public InsufficientFundsException(string message, Exception innerException)
        : base(message, innerException) { AccountId = ""; }
}

public class Account(string id, decimal balance)
{
    public decimal Balance { get; private set; } = balance;

    public void Withdraw(decimal amount)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        if (amount > Balance)
            throw new InsufficientFundsException(id, amount, Balance);
        Balance -= amount;
    }
}

try
{
    new Account("ACC-1", 50m).Withdraw(80m);
}
catch (InsufficientFundsException ex)
{
    Console.WriteLine($"Short by {ex.Shortfall}");   // Output: Short by 30
}
```

Step by step:

1. **Inherit from `Exception`** - not `ApplicationException`, not `SystemException`.
2. **Name ends with `Exception`** - a .NET naming rule (CA1710).
3. **Standard constructors** - empty, `(message)`, `(message, inner)` - so it works like any other exception (CA1032).
4. **Domain properties are read-only** (`get;` only) - an exception describes something that already happened; it shouldn't change.
5. **Build the message from data** - consistent wording, and the data is available separately for code to use.
6. **`sealed`** if you don't plan subclasses - simpler and slightly faster type checks.

Members you get from `Exception` and may override:

| Member | Override? | Why |
|---|---|---|
| `Message` | Rarely | Pass the message to `base(...)` instead |
| `ToString()` | Optional | Include custom properties in logs |
| `Data` | No - use it | Ad-hoc extra info without new properties |
| `StackTrace`, `InnerException` | No | Set by the runtime / constructor |

### 🔑 Key Takeaway

**Inherit `Exception`, name it `...Exception`, three constructors, read-only data properties.** Put the data in properties, not only inside the message string.

> **Memory hook:** "**I-N-C-P**": **I**nherit, **N**ame, **C**onstructors, **P**roperties.

---

## 3. Designing an Exception Hierarchy for Your App

### 🧭 In a Nutshell

In a larger application, create **one base exception** for your domain (e.g. `DomainException`) and a **few** derived types grouped by how they are handled (not found, validation, conflict, forbidden).

### 🎯 Why Do We Need It?

A small hierarchy lets a global handler catch "all business errors" with one `catch (DomainException)` and still treat categories differently. It also clearly separates **expected business failures** (show the user a message) from **unexpected technical failures** (log, return 500, alert the team).

### 💻 Code: Simple First, Then Full

**Simple** - the shape:

```mermaid
flowchart TD
    E[Exception] --> D[DomainException<br/>abstract base]
    D --> NF[NotFoundException → 404]
    D --> V[ValidationException → 400]
    D --> C[ConflictException → 409]
    D --> F[ForbiddenException → 403]
    NF --> ONF[OrderNotFoundException]
    C --> OAS[OrderAlreadyShippedException]
```

**Full:**

```csharp
public abstract class DomainException : Exception
{
    public string ErrorCode { get; }
    protected DomainException(string errorCode, string message, Exception? inner = null)
        : base(message, inner) => ErrorCode = errorCode;
}

public class NotFoundException(string entity, object key)
    : DomainException("not_found", $"{entity} '{key}' was not found.")
{
    public string Entity { get; } = entity;
    public object Key { get; } = key;
}

public class ValidationException(IReadOnlyDictionary<string, string[]> errors)
    : DomainException("validation_failed", "One or more validation errors occurred.")
{
    public IReadOnlyDictionary<string, string[]> Errors { get; } = errors;
}

public class ConflictException(string message) : DomainException("conflict", message);

// Usage
try
{
    throw new NotFoundException("Order", 42);
}
catch (DomainException ex)                    // catches every business error
{
    Console.WriteLine($"{ex.ErrorCode}: {ex.Message}");
}
// Output: not_found: Order '42' was not found.
```

Guidelines:

| Do ✅ | Don't ❌ |
|---|---|
| Group by **how callers react** (404/400/409) | One exception class per error message |
| Keep the hierarchy shallow (2-3 levels) | Deep trees nobody remembers |
| Put a stable `ErrorCode` on the base for clients/logs | Make clients parse `Message` text |
| Keep technical exceptions (`SqlException`, `HttpRequestException`) as-is or wrapped with `inner` | Derive business exceptions from technical ones |

### 🔑 Key Takeaway

**One base, a handful of categories.** The category decides the response; the concrete type and properties give the detail.

---

## 4. Serialization and Legacy Patterns

### 🧭 In a Nutshell

Older guidance (and many tutorials) told you to mark exceptions `[Serializable]` and add a protected constructor taking `SerializationInfo` and `StreamingContext`. In modern .NET this is **obsolete** - don't add it to new code.

### 🎯 Why Do We Need It?

Knowing this saves you from copying outdated boilerplate and explains warnings you'll see. That old pattern existed for `BinaryFormatter` and .NET Remoting (sending exceptions between processes), which are insecure and removed or disabled in modern .NET.

### 💻 Code: Simple First, Then Full

```csharp
// ❌ Legacy pattern (.NET Framework era) - produces SYSLIB0051 warnings in .NET 8+
[Serializable]
public class LegacyException : Exception
{
    public LegacyException() { }
    protected LegacyException(SerializationInfo info, StreamingContext context)
        : base(info, context) { }
}

// ✅ Modern .NET: no attribute, no serialization constructor
public class ModernException : Exception
{
    public ModernException() { }
    public ModernException(string message) : base(message) { }
    public ModernException(string message, Exception inner) : base(message, inner) { }
}
```

| Item | .NET Framework | .NET 8+ |
|---|---|---|
| `[Serializable]` on exceptions | Recommended | Not needed |
| `(SerializationInfo, StreamingContext)` constructor | Recommended | Obsolete (SYSLIB0051) |
| `ApplicationException` base | Once recommended | Don't use; derive from `Exception` |
| Sending errors across services | Remoting / binary serialization | Return ProblemDetails JSON (RFC 7807) |

### 🔑 Key Takeaway

Modern custom exceptions are **plain classes**. Errors crossing a network boundary should become **data** (like ProblemDetails JSON), not serialized exception objects.

---

## Where It's Used in Real Projects

**1. Global mapping of domain exceptions to HTTP responses (ASP.NET Core 8 `IExceptionHandler`)**

```csharp
public sealed class DomainExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext http, Exception ex, CancellationToken ct)
    {
        if (ex is not DomainException domain) return false;   // let other handlers deal with it

        var (status, title) = domain switch
        {
            NotFoundException   => (StatusCodes.Status404NotFound, "Not Found"),
            ValidationException => (StatusCodes.Status400BadRequest, "Validation Failed"),
            ConflictException   => (StatusCodes.Status409Conflict, "Conflict"),
            _                   => (StatusCodes.Status400BadRequest, "Bad Request")
        };

        http.Response.StatusCode = status;
        await http.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = status,
            Title = title,
            Detail = domain.Message,
            Extensions = { ["errorCode"] = domain.ErrorCode }
        }, ct);
        return true;
    }
}

// Program.cs
builder.Services.AddExceptionHandler<DomainExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

**2. Domain rule in an entity**

```csharp
public class Order
{
    public int Id { get; init; }
    public OrderStatus Status { get; private set; }

    public void Cancel()
    {
        if (Status == OrderStatus.Shipped)
            throw new ConflictException($"Order {Id} is already shipped and cannot be cancelled.");
        Status = OrderStatus.Cancelled;
    }
}
```

---

## Which One Should I Use?

| Option | Best for | Downside |
|---|---|---|
| Standard exception | Technical/usage errors (`Argument*`, `InvalidOperation`) | Can't carry domain data |
| Custom exception ⭐ | Rare business failures that callers catch specifically | More types to maintain |
| `Exception.Data` | Adding a few diagnostic values to any exception | Untyped, easy to misuse |
| Return value / `TryXxx` / Result type | **Expected, frequent** outcomes (not found, validation in a hot path) | Callers must check the result |

> Rule of thumb: **exceptional → exception; expected → return value.**

---

## Common Mistakes

**When to create**
- Creating a custom exception for every error message (`EmailEmptyException`, `EmailTooLongException`, ...). Group them (`ValidationException` with an `Errors` dictionary).
- Using exceptions for expected outcomes like "user not found" in a login check that runs thousands of times a minute - exceptions are slow; return a result.

**Writing**
- Forgetting the `innerException` constructor, so callers can't wrap with context.
- Putting important data only in the message:

```csharp
// ❌ callers must parse text
throw new PaymentException($"Payment {paymentId} declined: code 51");
// ✅ data in properties, message for humans
throw new PaymentDeclinedException(paymentId, declineCode: "51");
```

- Name without the `Exception` suffix (`OrderNotFound`) - breaks convention (CA1710).

**Hierarchy / legacy**
- Deriving from `ApplicationException` or copying the obsolete `[Serializable]` + serialization constructor pattern.
- Putting sensitive data (passwords, card numbers, tokens) in messages or properties - they end up in logs and error responses.

---

## Try It Yourself

**Exercise 1 (easy):** Create `ProductOutOfStockException` with a `Sku` and `Requested` quantity, a generated message, and the standard constructors.

**Exercise 2 (medium):** Create a small hierarchy: abstract `AppException` with an `ErrorCode`, and derived `NotFoundException` and `ValidationException`. Write a method `int ToStatus(Exception ex)` returning 404, 400 or 500.

**Exercise 3 (easy):** What's wrong with this exception? List three problems.

```csharp
[Serializable]
public class UserError : ApplicationException
{
    public int UserId;
    public UserError(string msg) : base(msg) { }
}
```

### Answers

```csharp
// 1
public sealed class ProductOutOfStockException : Exception
{
    public string Sku { get; } = "";
    public int Requested { get; }

    public ProductOutOfStockException(string sku, int requested)
        : base($"Product '{sku}' does not have {requested} items in stock.")
        => (Sku, Requested) = (sku, requested);

    public ProductOutOfStockException() { }
    public ProductOutOfStockException(string message) : base(message) { }
    public ProductOutOfStockException(string message, Exception inner) : base(message, inner) { }
}
// new ProductOutOfStockException("PEN-1", 5).Message
// → Product 'PEN-1' does not have 5 items in stock.

// 2
public abstract class AppException(string code, string message) : Exception(message)
{
    public string ErrorCode { get; } = code;
}
public class NotFoundException(string what) : AppException("not_found", $"{what} not found");
public class ValidationException(string message) : AppException("invalid", message);

static int ToStatus(Exception ex) => ex switch
{
    NotFoundException   => 404,
    ValidationException => 400,
    _                   => 500
};
Console.WriteLine(ToStatus(new NotFoundException("User 7")));   // Output: 404
```

**3:** (1) Name doesn't end with `Exception` → `UserException` (or better, a specific name). (2) Derives from `ApplicationException` → derive from `Exception`. (3) `UserId` is a public mutable field → make it a read-only property set via the constructor. Also: missing the parameterless and `(message, inner)` constructors, and `[Serializable]` is unnecessary in modern .NET.

---

## Interview Questions

### Q1. ⭐ When should you create a custom exception?

> **Answer:** When a failure is specific to your domain and callers need to catch it specifically or need structured data about it (e.g. `InsufficientFundsException` with `Shortfall`). If a standard exception describes the problem exactly, use it. If the outcome is expected and frequent, return a result instead.

---

### Q2. ⭐ What are the guidelines for writing a custom exception?

> **Answer:** Derive from `System.Exception`; end the name with `Exception`; provide the parameterless, `(string message)` and `(string message, Exception inner)` constructors; add read-only properties for extra data; make it `sealed` unless designed for inheritance; don't put sensitive data in it.

---

### Q3. Should custom exceptions derive from `ApplicationException`?

> **Answer:** No. It was the original guidance but added no value, since it can't be used to distinguish app exceptions reliably. Microsoft recommends deriving from `Exception`.

---

### Q4. Do custom exceptions still need `[Serializable]` and a serialization constructor?

> **Answer:** Not in modern .NET. That pattern supported `BinaryFormatter` and Remoting; the serialization constructor is obsolete in .NET 8 (SYSLIB0051). Send errors across processes as data, such as ProblemDetails JSON.

---

### Q5. ⭐ How do you design exceptions for a large application?

> **Answer:** A shallow hierarchy: one abstract base like `DomainException` with a stable `ErrorCode`, and a few categories (not found, validation, conflict, forbidden) based on how they're handled. A global handler maps categories to responses; unexpected exceptions become a logged 500.

---

### Q6. Why put data in properties instead of only in the message?

> **Answer:** Code can act on properties reliably (retry, show a field error, return a code). Messages are for humans, may be reworded or localized, and parsing them is fragile.

---

### Q7. Exceptions vs a Result type - when to use each?

> **Answer:** Use exceptions for unexpected or exceptional failures that the immediate caller usually can't handle. Use a Result/`TryXxx` return for expected outcomes (validation, not found in a search) - it's faster and forces the caller to handle both cases.

---

Prev: [Throwing, Rethrowing and Exception Filters](02-Throwing-Rethrowing-and-Exception-Filters.md) · Up: [Exception Handling](README.md) · Next: [Best Practices: What to Catch, Logging and Rethrowing](04-Best-Practices-What-to-Catch-Logging-and-Rethrowing.md)

# C# Code Best Practices

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Single Responsibility](#1-single-responsibility)
- [2. Reuse Code Without Duplication](#2-reuse-code-without-duplication)
- [3. Exception Handling: Catch What You Can Handle](#3-exception-handling-catch-what-you-can-handle)
- [4. Always Release Resources](#4-always-release-resources)
- [5. Prefer using over try-finally](#5-prefer-using-over-try-finally)
- [6. Use Enums Instead of Magic Values](#6-use-enums-instead-of-magic-values)
- [7. Meaningful Names and Conventions](#7-meaningful-names-and-conventions)
- [8. Small Methods, Guard Clauses and Early Returns](#8-small-methods-guard-clauses-and-early-returns)
- [9. Constants and Configuration Instead of Magic Numbers](#9-constants-and-configuration-instead-of-magic-numbers)
- [10. Dependency Injection and Interfaces](#10-dependency-injection-and-interfaces)
- [11. Immutability and Null Safety](#11-immutability-and-null-safety)
- [12. Let Tools Enforce the Rules](#12-let-tools-enforce-the-rules)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Code is read far more often than it is written: by teammates in code reviews, by you six months later, and by whoever is debugging a production incident at night. Code that "works" but mixes five jobs in one method, copies the same logic into ten places, hides errors in empty `catch` blocks, leaks database connections and is full of mysterious numbers like `if (status == 3)` becomes slow and risky to change. **Best practices** are the habits that keep code **readable, safe and easy to change**. This note covers the practices every C# developer should follow: single responsibility, reusing code without creating a "Utils" mess, correct exception handling, always releasing resources (`finally` and `using`), enums instead of magic values, naming conventions, small methods with guard clauses, constants and configuration, dependency injection, immutability and null safety, and letting tools enforce the rules.

> **Remember:** **One job per method/class. No duplication. Catch only what you can handle. `using` for anything disposable. Names and enums instead of magic values. Let analyzers check the rest.**

**Before you read this:** classes and interfaces ([02-OOP](../02-OOP/README.md)), [Exception Handling](../08-Exception-Handling/README.md), [Enums, Structs and Arrays](../01-Basics/05-Enums-Structs-and-Arrays.md). For broader design principles (SOLID, clean architecture) see [Principles and Architecture Styles](../../07-Architecture/01-Principles-and-Architecture-Styles/README.md).

---

## 1. Single Responsibility

### 🧭 In a Nutshell

Each **method** should do **one job**, and each **class** should have **one reason to change**. This is the **Single Responsibility Principle** (SRP), the "S" in SOLID.

### 🎯 Why Do We Need It?

Single responsibility makes code easy to read (the name tells you everything), easy to test (one behaviour per test), and safe to change (a change in email formatting can't break the price calculation). A method that validates, calculates, saves to the database and sends an email is hard to test and every change risks breaking an unrelated part.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A restaurant has a chef, a waiter and a cashier. If one person did all three jobs, every new menu item would also disturb billing.
- **Real project:** An `OrderService.PlaceOrder` method of 300 lines is split into `OrderValidator`, `PriceCalculator`, `OrderRepository` and `INotificationService`. Now the pricing team changes discounts without touching email code, and each part has focused unit tests.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ one method, four jobs
public void Register(string email, string password)
{
    if (!email.Contains('@')) throw new ArgumentException("Invalid email");   // validate
    var hash = Convert.ToBase64String(SHA256.HashData(Encoding.UTF8.GetBytes(password))); // hash
    _db.Users.Add(new User(email, hash)); _db.SaveChanges();                   // save
    _smtp.Send(email, "Welcome!");                                             // notify
}

// ✅ one job each; the top method just coordinates
public async Task RegisterAsync(string email, string password)
{
    _validator.EnsureValid(email, password);
    var user = new User(email, _hasher.Hash(password));
    await _users.AddAsync(user);
    await _notifier.SendWelcomeAsync(user);
}
```

**Full** - signs a method or class does too much:

| Smell | Fix |
|---|---|
| Name contains "And" (`ValidateAndSave`) | Split into two methods |
| Method longer than one screen (~30-40 lines) | Extract smaller methods |
| Many comments separating "sections" | Each section → its own method |
| Class with 10+ dependencies in its constructor | Split by responsibility |
| Hard to name / hard to unit test | It's doing several jobs |

### 🔑 Key Takeaway

> **Memory hook:** "If you need **'and'** to describe it, it does **too much**."

---

## 2. Reuse Code Without Duplication

### 🧭 In a Nutshell

**DRY - Don't Repeat Yourself.** When the same logic appears in several places, put it in **one** place (a method, extension method, service or shared library) and call it.

### 🎯 Why Do We Need It?

One copy of a rule means one place to fix bugs and one place to change behaviour. With copies, a bug fix in one place leaves the other copies broken, and they slowly drift apart.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A company policy document stored in one shared folder vs printed copies on every desk - after an update, half the desks have the old rules.
- **Real project:** VAT calculation copied into checkout, invoices and reports. The rate changes; two of three places are updated; invoices and reports no longer match. ⚠ **Refinement of "make utility classes":** reuse is good, but a giant `Utils`/`Helpers` static class becomes a dumping ground with unrelated methods. Group reusable code by **purpose** (`PriceCalculator`, `StringExtensions`), and prefer injectable services for anything with dependencies or business rules.

### 💻 Code: Simple First, Then Full

**Simple** - extract a method:

```csharp
// ❌ same formatting logic in two places
Console.WriteLine($"{order.Total:0.00} {order.Currency}".ToUpper());
Console.WriteLine($"{invoice.Amount:0.00} {invoice.Currency}".ToUpper());

// ✅ one place
static string FormatMoney(decimal amount, string currency) => $"{amount:0.00} {currency}".ToUpper();
Console.WriteLine(FormatMoney(12.5m, "eur"));   // Output: 12.50 EUR
```

**Full** - the right "home" for reusable code:

```csharp
// 1. Extension methods: small, pure helpers on a type
public static class StringExtensions
{
    public static string Truncate(this string value, int max) =>
        value.Length <= max ? value : value[..max] + "…";
}
Console.WriteLine("Hello modern C#".Truncate(5));   // Output: Hello…

// 2. Business rules: an injectable service (testable, replaceable)
public interface ITaxCalculator { decimal Vat(decimal net); }
public class TaxCalculator(IOptions<TaxOptions> options) : ITaxCalculator
{
    public decimal Vat(decimal net) => Math.Round(net * options.Value.VatRate, 2);
}

// 3. Shared behaviour across types: base class or interface default / generic method
public static T Clamp<T>(T value, T min, T max) where T : IComparable<T> =>
    value.CompareTo(min) < 0 ? min : value.CompareTo(max) > 0 ? max : value;
```

| Reusable code is... | Put it in |
|---|---|
| A small pure helper on a type | Extension method in a focused static class |
| A business rule / needs dependencies | Service + interface, registered in DI |
| Shared by several projects | Shared class library / NuGet package |
| Similar algorithm for many types | Generic method |

### 🔑 Key Takeaway

Remove **real** duplication of **logic** - but don't force unrelated code together just because it looks similar. A common rule: **duplicate once, extract on the third time** ("rule of three").

---

## 3. Exception Handling: Catch What You Can Handle

### 🧭 In a Nutshell

> ⚠ **Correction to "try catch block should be used":** don't wrap code in `try`/`catch` by default. Use `try`/`catch` **only where you can do something useful** (retry, fallback, user message, add context), catch **specific** exception types, and let everything else reach a **global handler**.

### 🎯 Why Do We Need It?

Targeted exception handling keeps errors **visible** and **logged once** with full details. `try`/`catch` everywhere hides bugs (empty catches, `return null`), duplicates logs and makes the real failure hard to find.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ try/catch "just in case" - hides every problem
public Customer? Get(int id)
{
    try { return _db.Customers.Find(id); }
    catch (Exception) { return null; }        // DB down looks like "not found"
}

// ✅ no try/catch here: failures go to the global handler
public Customer? Get(int id) => _db.Customers.Find(id);

// ✅ catch where you CAN handle it, specifically
try { settings = LoadFromFile(path); }
catch (FileNotFoundException) { settings = Settings.Default; }
```

**Full** - the rules in one table:

| Do ✅ | Don't ❌ |
|---|---|
| Catch specific types (`FileNotFoundException`, `HttpRequestException`) | `catch (Exception)` deep in business code |
| Rethrow with `throw;` | `throw ex;` (destroys stack trace) |
| Wrap with context: `throw new X("msg", ex)` | Lose the inner exception |
| Use `when` filters for conditional catches | Catch, check, rethrow |
| Log once with `logger.LogError(ex, "...")` | Log in every layer / log only `ex.Message` |
| Use `TryParse` / `TryGetValue` for expected cases | Exceptions as normal control flow |
| One global handler at the app boundary | Empty `catch { }` |

Full explanation: [Exception Handling Best Practices](../08-Exception-Handling/04-Best-Practices-What-to-Catch-Logging-and-Rethrowing.md).

### 🔑 Key Takeaway

> **Memory hook:** "Catch it if you can **fix** it; otherwise let it **fly**."

---

## 4. Always Release Resources

### 🧭 In a Nutshell

Database connections, file streams, sockets, HTTP responses, locks and semaphores are **limited resources**. Always release them - even when an exception happens - by putting the release in a `finally` block (or, better, a `using` statement - next section).

### 🎯 Why Do We Need It?

Guaranteed release keeps the app healthy under errors. If an exception skips `connection.Close()`, the connection stays "in use"; after enough failures, the **connection pool** (a limited set of reusable connections, 100 by default for SQL Server) is empty and every request starts timing out - even ones that would have succeeded. Unreleased files stay locked; unreleased locks cause deadlocks.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A library book. Whether you finished it or gave up halfway, you must return it, or the next person can't borrow it.
- **Real project:** A report job opens a `SqlConnection`, and a malformed row throws halfway. With `Close()` at the end of the `try`, each failed run leaks a connection; after a few hours the web app sharing the same database pool goes down.

### 💻 Code: Simple First, Then Full

**Simple** - `finally` always runs:

```csharp
SqlConnection? conn = null;                  // declared OUTSIDE try so finally can see it
try
{
    conn = new SqlConnection(connectionString);
    conn.Open();
    // ... work that may throw ...
}
finally
{
    conn?.Dispose();                          // runs on success AND on exception
}
```

**Full** - non-disposable resources (locks, flags, semaphores):

```csharp
await _semaphore.WaitAsync();
try
{
    await ProcessAsync();
}
finally
{
    _semaphore.Release();                     // forgetting this blocks all later callers
}

IsBusy = true;
try { await SaveAsync(); }
finally { IsBusy = false; }                   // UI spinner always stops
```

Extra rule: **open late, close early** - open a connection right before you need it and dispose it as soon as you're done; don't keep connections in fields.

| Resource | Release with |
|---|---|
| `SqlConnection`, `DbContext` (manual), `FileStream`, `StreamReader`, `HttpResponseMessage` | `using` (calls `Dispose`) |
| `SemaphoreSlim.WaitAsync` | `finally { Release(); }` |
| `Monitor.Enter` | `lock` statement (generates `try/finally`) |
| Temporary state flags | `finally` |
| `ArrayPool` buffers | `finally { Return(buffer); }` |

### 🔑 Key Takeaway

If you **acquire** something, release it in **`finally`** - or let **`using`** do it for you.

---

## 5. Prefer using over try-finally

### 🧭 In a Nutshell

If the only thing your `finally` block does is call `Dispose()`, replace the whole `try`/`finally` with a **`using`** statement. The compiler generates the same `try`/`finally` for you, including the null check.

### 🎯 Why Do We Need It?

`using` is shorter, can't be forgotten in one branch, and makes resource lifetime obvious at a glance.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ verbose manual version
StreamReader? reader = null;
try
{
    reader = new StreamReader("data.txt");
    Console.WriteLine(reader.ReadLine());
}
finally
{
    reader?.Dispose();
}

// ✅ same behaviour (C# 8 using declaration)
using var reader2 = new StreamReader("data.txt");
Console.WriteLine(reader2.ReadLine());
// reader2.Dispose() runs at the end of the enclosing scope
```

**Full** - all forms:

```csharp
// Block form: disposed at the closing brace (use when you want it released early)
using (var conn = new SqlConnection(cs))
{
    await conn.OpenAsync();
    // ...
}   // disposed here

// Declaration form (C# 8): disposed at the end of the method/scope
using var file = File.OpenRead("big.bin");

// Async disposal (C# 8): for IAsyncDisposable (DbContext, streams, Utf8JsonWriter...)
await using var db = await _dbFactory.CreateDbContextAsync();

// Several resources
using var input = File.OpenRead("in.txt");
using var output = File.Create("out.txt");
await input.CopyToAsync(output);      // both disposed in reverse order: output, then input
```

| Form | Disposed when | Since |
|---|---|---|
| `using (var x = ...) { }` | End of the block | C# 1 |
| `using var x = ...;` | End of enclosing scope | C# 8 |
| `await using var x = ...;` | End of scope, via `DisposeAsync()` | C# 8 |

Note: objects injected by **dependency injection** (e.g. a scoped `DbContext` in a controller) are disposed by the container - **don't** wrap them in `using`.

### 🔑 Key Takeaway

**`IDisposable` → `using`.** Write `finally` by hand only for things that aren't disposable (locks, flags, pooled buffers).

---

## 6. Use Enums Instead of Magic Values

### 🧭 In a Nutshell

An **enum** gives names to a fixed set of related constants: `OrderStatus.Shipped` instead of `3` or `"S"`.

### 🎯 Why Do We Need It?

Enums make code **self-explaining** and **type-safe**: the compiler stops you from passing a `PaymentMethod` where an `OrderStatus` is expected, IntelliSense lists valid options, and a switch expression warns you about unhandled values. With magic numbers or strings, `if (status == 3)` means nothing to the reader, and a typo like `"Shiped"` compiles fine and fails silently.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ magic numbers
if (order.Status == 3) SendTrackingEmail(order);

// ✅ enum
public enum OrderStatus { Pending = 0, Paid = 1, Shipped = 2, Cancelled = 3 }
if (order.Status == OrderStatus.Shipped) SendTrackingEmail(order);
```

**Full** - explicit values, flags, validation and switch expressions:

```csharp
// Explicit values: safe to store in a database (reordering names won't change meaning)
public enum OrderStatus { Pending = 0, Paid = 1, Shipped = 2, Cancelled = 3 }

// [Flags]: combine several options in one value (use powers of two)
[Flags]
public enum Permissions { None = 0, Read = 1, Write = 2, Delete = 4, Admin = Read | Write | Delete }

var p = Permissions.Read | Permissions.Write;
Console.WriteLine(p);                              // Output: Read, Write
Console.WriteLine(p.HasFlag(Permissions.Write));   // Output: True

// Switch expression: readable mapping + compiler warns about missing cases
static string Label(OrderStatus s) => s switch
{
    OrderStatus.Pending   => "Waiting for payment",
    OrderStatus.Paid      => "Preparing",
    OrderStatus.Shipped   => "On the way",
    OrderStatus.Cancelled => "Cancelled",
    _ => throw new ArgumentOutOfRangeException(nameof(s))
};
Console.WriteLine(Label(OrderStatus.Shipped));     // Output: On the way

// Validate values coming from outside (an enum can hold ANY int)
var fromApi = (OrderStatus)99;
Console.WriteLine(Enum.IsDefined(fromApi));        // Output: False

// Parse safely
if (Enum.TryParse<OrderStatus>("Paid", ignoreCase: true, out var parsed))
    Console.WriteLine((int)parsed);                // Output: 1
```

| Enum API | What it does |
|---|---|
| `Enum.TryParse<T>(text, ignoreCase, out v)` | Text → enum safely |
| `Enum.IsDefined(value)` | Is this a named value? (validate input) |
| `Enum.GetValues<T>()` / `GetNames<T>()` | All values / names (e.g. for dropdowns) |
| `value.HasFlag(flag)` | For `[Flags]` enums: is this bit set? |
| `value.ToString()` | Name as text (`"Shipped"`) |

### 🔑 Key Takeaway

Fixed set of named options → **enum** with **explicit values**. Validate enums received from outside, and map them with switch expressions.

---

## 7. Meaningful Names and Conventions

### 🧭 In a Nutshell

Use names that say **what** something is or does, and follow the standard .NET casing conventions.

### 🎯 Why Do We Need It?

Good names are the cheapest documentation. `var d = Calc(x, 3);` forces the reader to open `Calc`; `var deliveryDate = AddBusinessDays(orderDate, 3);` explains itself.

### 💻 Code: Simple First, Then Full

```csharp
// ❌
int d; List<Customer> lst; bool flag; void Process2(Order o) { }

// ✅
int daysUntilExpiry; List<Customer> activeCustomers; bool isEligibleForDiscount;
void ApplyLoyaltyDiscount(Order order) { }
```

| Element | Convention | Example |
|---|---|---|
| Class, record, struct, enum, method, property, namespace | PascalCase | `OrderService`, `CalculateTotal`, `FirstName` |
| Interface | `I` + PascalCase | `IOrderRepository` |
| Local variable, parameter | camelCase | `orderTotal`, `customerId` |
| Private field | `_camelCase` | `_logger`, `_repository` |
| Constant | PascalCase | `MaxRetryCount` |
| Async method | `Async` suffix | `GetOrderAsync` |
| Boolean | Question form: `is/has/can/should` | `isActive`, `hasStock`, `canEdit` |
| Generic type parameter | `T` or `T` + name | `T`, `TKey`, `TResult` |

### 🔑 Key Takeaway

Name things by **intent**, not type or position. Avoid abbreviations (except well-known ones like `Id`, `Url`, `Http`).

---

## 8. Small Methods, Guard Clauses and Early Returns

### 🧭 In a Nutshell

Check invalid input at the **start** of a method and exit immediately (**guard clauses**), so the main logic isn't buried inside nested `if` blocks.

### 🎯 Why Do We Need It?

Flat code is easier to read and less error-prone than "arrow code" (deeply nested `if`s that drift to the right). Guard clauses also make the method's rules visible in the first few lines.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ arrow code
public decimal Discount(Customer? c)
{
    if (c != null)
    {
        if (c.IsActive)
        {
            if (c.Orders > 10) return 0.1m;
            else return 0.05m;
        }
    }
    return 0m;
}

// ✅ guard clauses + early returns
public decimal Discount(Customer? c)
{
    if (c is null || !c.IsActive) return 0m;
    return c.Orders > 10 ? 0.1m : 0.05m;
}
```

**Full** - guarding public method arguments:

```csharp
public Invoice CreateInvoice(Order order, DateOnly dueDate)
{
    ArgumentNullException.ThrowIfNull(order);
    if (order.Lines.Count == 0)
        throw new InvalidOperationException("Cannot invoice an empty order.");
    if (dueDate < DateOnly.FromDateTime(DateTime.Today))
        throw new ArgumentOutOfRangeException(nameof(dueDate), "Due date is in the past.");

    // happy path, not indented
    return new Invoice(order.Id, order.Lines.Sum(l => l.Total), dueDate);
}
```

### 🔑 Key Takeaway

**Validate first, exit early, keep the happy path flat.**

---

## 9. Constants and Configuration Instead of Magic Numbers

### 🧭 In a Nutshell

Replace unexplained literal values (`0.18`, `3`, `"https://..."`) with **named constants** for values that never change, and **configuration** (`appsettings.json` + the options pattern) for values that may differ per environment.

### 🎯 Why Do We Need It?

Named values explain themselves and live in one place. Hard-coded values are copied around, can't be changed without redeploying, and URLs or keys in code are a security risk.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌
if (password.Length < 8) { }
for (int retry = 0; retry < 3; retry++) { }

// ✅
public static class Limits
{
    public const int MinPasswordLength = 8;
    public const int MaxRetries = 3;
}
if (password.Length < Limits.MinPasswordLength) { }
```

**Full** - environment-specific values via the options pattern:

```json
// appsettings.json
{ "Payment": { "BaseUrl": "https://pay.example.com", "TimeoutSeconds": 30 } }
```

```csharp
public class PaymentOptions
{
    public required string BaseUrl { get; init; }
    public int TimeoutSeconds { get; init; } = 30;
}

builder.Services.Configure<PaymentOptions>(builder.Configuration.GetSection("Payment"));

public class PaymentClient(HttpClient http, IOptions<PaymentOptions> options)
{
    private readonly PaymentOptions _o = options.Value;
}
```

| Value | Use |
|---|---|
| Never changes (math, protocol limits) | `const` |
| Computed once at startup / non-primitive | `static readonly` |
| Fixed set of named options | `enum` |
| Differs per environment (URLs, timeouts, feature flags) | `appsettings.json` + options pattern |
| Secrets (passwords, keys) | User secrets / Key Vault / environment variables - never in code |

### 🔑 Key Takeaway

**No unexplained literals.** Constants for facts, configuration for settings, secret stores for secrets.

---

## 10. Dependency Injection and Interfaces

### 🧭 In a Nutshell

Instead of creating dependencies with `new` inside a class, **receive them through the constructor** (dependency injection, DI), typically as **interfaces**. The DI container creates and wires objects for you.

### 🎯 Why Do We Need It?

DI makes classes **loosely coupled** (they don't know concrete implementations), **testable** (you can pass a fake in unit tests) and centrally configured (lifetime and implementation chosen in one place). `new SqlOrderRepository()` inside a service makes it impossible to test without a real database.

### 💻 Code: Simple First, Then Full

```csharp
// ❌ hard-wired dependency
public class OrderService
{
    private readonly SqlOrderRepository _repo = new();      // can't swap or mock
}

// ✅ injected abstraction (C# 12 primary constructor)
public class OrderService(IOrderRepository repo, ILogger<OrderService> logger)
{
    public Task<Order?> GetAsync(int id) => repo.GetAsync(id);
}

// Program.cs
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<OrderService>();

// Unit test
var fakeRepo = Substitute.For<IOrderRepository>();          // NSubstitute / Moq
var service = new OrderService(fakeRepo, NullLogger<OrderService>.Instance);
```

Details: [Dependency Injection](../../02-DotNet-and-ASP-NET-Core/03-Dependency-Injection/README.md).

### 🔑 Key Takeaway

**Depend on abstractions, receive them in the constructor.** Avoid `new` for services and avoid static classes that hide dependencies.

---

## 11. Immutability and Null Safety

### 🧭 In a Nutshell

Make data **unchangeable** where possible (`readonly` fields, `init` properties, records) and turn on **nullable reference types** so the compiler warns about possible `null` problems.

### 🎯 Why Do We Need It?

Immutable objects can't be changed by surprise from another part of the code or another thread, so they're easier to reason about and safe to share. Nullable reference types catch `NullReferenceException` bugs at compile time.

### 💻 Code: Simple First, Then Full

```csharp
// <Nullable>enable</Nullable> in the .csproj

public record Address(string Street, string City);          // immutable, value equality

public class Customer
{
    public required string Name { get; init; }               // must be set, then read-only
    public string? MiddleName { get; init; }                 // explicitly optional
    private readonly List<Address> _addresses = [];          // field can't be reassigned
    public IReadOnlyList<Address> Addresses => _addresses;   // callers can't modify the list
}
```

Details: [Records, init, with, required](../07-Modern-CSharp/01-Records-Init-Required-and-Primary-Constructors.md) and [Nullable Reference Types](../07-Modern-CSharp/04-Nullable-Reference-Types.md).

### 🔑 Key Takeaway

**Immutable by default, mutable by choice.** Expose read-only views of collections.

---

## 12. Let Tools Enforce the Rules

### 🧭 In a Nutshell

Use `.editorconfig`, Roslyn analyzers, "treat warnings as errors", formatters and code reviews so best practices are checked **automatically**, not remembered.

### 🎯 Why Do We Need It?

Tools give consistent style across the team, catch issues (like `throw ex;` - CA2200, or missing `Dispose` - CA2000) in the IDE before review, and free code reviews to focus on design and logic.

### 💻 Code: Simple First, Then Full

```xml
<!-- Directory.Build.props (applies to every project in the repo) -->
<Project>
  <PropertyGroup>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

```ini
# .editorconfig
[*.cs]
csharp_style_namespace_declarations = file_scoped:warning
dotnet_style_prefer_conditional_expression_over_return = true:suggestion
dotnet_diagnostic.CA2200.severity = error    # rethrow to preserve stack details
dotnet_diagnostic.CA2000.severity = warning  # dispose objects before losing scope
```

```bash
dotnet format          # apply .editorconfig formatting rules
```

### 🔑 Key Takeaway

**If a rule matters, automate it.** Humans review design; tools review style.

---

## Where It's Used in Real Projects

**1. Refactoring a "god method" in a code review**

```csharp
// Before: 1 method doing validation, pricing, saving and email
// After:
public class CheckoutService(
    IOrderValidator validator, IPriceCalculator pricing,
    IOrderRepository orders, INotificationService notifier)
{
    public async Task<int> CheckoutAsync(Cart cart, CancellationToken ct)
    {
        validator.EnsureValid(cart);
        var order = Order.From(cart, pricing.Calculate(cart));
        await orders.AddAsync(order, ct);
        await notifier.OrderPlacedAsync(order, ct);
        return order.Id;
    }
}
```

**2. Data access helper with correct resource handling (ADO.NET / Dapper)**

```csharp
public async Task<IReadOnlyList<ProductDto>> GetProductsAsync(ProductCategory category, CancellationToken ct)
{
    await using var conn = new SqlConnection(_options.ConnectionString);   // open late
    var rows = await conn.QueryAsync<ProductDto>(
        new CommandDefinition(
            "SELECT Id, Name, Price FROM Products WHERE Category = @category",
            new { category = (int)category }, cancellationToken: ct));
    return rows.AsList();
}   // connection disposed (returned to the pool) here, even on exception
```

---

## Which One Should I Use?

| Situation | Best practice |
|---|---|
| Method does several things | Split it (SRP) |
| Same logic in 3+ places | Extract method / extension / service |
| Error you can recover from here | Specific `catch` |
| Error you can't handle here | Don't catch - global handler |
| Disposable resource | `using` / `await using` |
| Non-disposable resource (lock, flag, semaphore) | `try`/`finally` |
| Fixed set of options | `enum` |
| Unexplained number/string | `const` or configuration |
| Class creates its own dependencies | Constructor injection + interface |
| Data shouldn't change after creation | `record`, `init`, `readonly` |

---

## Common Mistakes

**Responsibility / reuse**
- Giant `Helpers`/`Utils` classes with unrelated static methods.
- Copy-paste "just this once" - it never stays once.
- Over-engineering: extracting interfaces and layers for code that has one simple use. Keep it simple until there's a real need (YAGNI - "You Aren't Gonna Need It").

**Exceptions / resources**
- `try`/`catch` around everything, empty catches, `throw ex;`.
- Closing connections at the end of `try` instead of in `finally`/`using`.

```csharp
// ❌ Close() is skipped if Execute throws
var conn = new SqlConnection(cs); conn.Open(); Execute(conn); conn.Close();
// ✅
using var conn2 = new SqlConnection(cs); conn2.Open(); Execute(conn2);
```

- Wrapping DI-injected objects in `using` - the container disposes them; you'd dispose them too early.

**Enums / naming**
- Enums without explicit values stored in a database - reordering members silently changes stored data.
- Trusting enum values from APIs without `Enum.IsDefined` validation.
- Names like `data`, `temp`, `obj`, `Manager`, `Process2`.

---

## Try It Yourself

**Exercise 1 (easy):** Refactor using an enum and a switch expression:

```csharp
string GetShippingText(int type)
{
    if (type == 1) return "Standard (5 days)";
    if (type == 2) return "Express (1 day)";
    if (type == 3) return "Pickup";
    return "Unknown";
}
```

**Exercise 2 (medium):** Find at least five best-practice problems:

```csharp
public class mgr
{
    public void DoIt(int id)
    {
        try
        {
            var c = new SqlConnection("Server=prod;Password=123");
            c.Open();
            var cmd = new SqlCommand("UPDATE Orders SET Status=3 WHERE Id=" + id, c);
            cmd.ExecuteNonQuery();
            new SmtpClient().Send("a@b.com", "x@y.com", "Done", "Order shipped");
            c.Close();
        }
        catch { }
    }
}
```

**Exercise 3 (easy):** Replace this `try`/`finally` with the shortest correct alternative:

```csharp
FileStream? fs = null;
try { fs = File.OpenRead(path); Process(fs); }
finally { if (fs != null) fs.Dispose(); }
```

### Answers

```csharp
// 1
public enum ShippingType { Standard = 1, Express = 2, Pickup = 3 }

static string GetShippingText(ShippingType type) => type switch
{
    ShippingType.Standard => "Standard (5 days)",
    ShippingType.Express  => "Express (1 day)",
    ShippingType.Pickup   => "Pickup",
    _ => "Unknown"
};
Console.WriteLine(GetShippingText(ShippingType.Express));   // Output: Express (1 day)
```

**2:** (1) Class/method names `mgr`/`DoIt` say nothing → `OrderShippingService.MarkShippedAsync`. (2) One method does DB update **and** email → split responsibilities. (3) Connection string with a password hard-coded → configuration + secret store. (4) SQL built by string concatenation → **SQL injection**; use parameters. (5) Magic number `Status=3` → `OrderStatus.Shipped`. (6) `catch { }` swallows all errors. (7) Connection, command and `SmtpClient` not disposed; `Close()` skipped on exception → `using`. (8) Synchronous I/O → async methods. (9) `new` dependencies inside the method → inject them.

```csharp
// 3
using var fs = File.OpenRead(path);
Process(fs);
```

---

## Interview Questions

### Q1. ⭐ What is the Single Responsibility Principle?

> **Answer:** A class (or method) should have one reason to change, i.e. one job. It makes code easier to understand, test and modify, because changes to one concern don't affect others.

---

### Q2. ⭐ When should you use `try`/`catch`?

> **Answer:** Only where you can handle the exception meaningfully - retry, fallback, user-friendly message, or adding context - and with specific exception types. Otherwise let exceptions propagate to a global handler that logs them once. Avoid empty catches and `throw ex;`.

---

### Q3. ⭐ Why close resources in `finally`, and how does `using` relate?

> **Answer:** `finally` runs whether or not an exception occurs, so resources like connections and files are always released, preventing leaks and pool exhaustion. `using` is shorthand for `try { } finally { x?.Dispose(); }` and should be preferred for any `IDisposable`.

---

### Q4. ⭐ Why use enums instead of numbers or strings?

> **Answer:** Enums give meaningful names, type safety, IntelliSense and compiler checks in switch expressions. Magic numbers/strings are unreadable and typos compile silently. Give persisted enums explicit values and validate external input with `Enum.IsDefined`.

---

### Q5. What is DRY, and can it be overdone?

> **Answer:** "Don't Repeat Yourself": each piece of knowledge/logic should have one authoritative place. It can be overdone by merging code that only looks similar but changes for different reasons, creating coupling. The "rule of three" is a pragmatic guideline.

---

### Q6. What are guard clauses?

> **Answer:** Checks at the start of a method that validate input/state and exit early (return or throw). They keep the main logic un-nested and make preconditions obvious, e.g. `ArgumentNullException.ThrowIfNull(order);`.

---

### Q7. Why prefer dependency injection over `new` inside classes?

> **Answer:** DI decouples classes from concrete implementations, makes them unit-testable with fakes, and centralizes object lifetimes and configuration. `new` hard-wires dependencies and hides them.

---

### Q8. How do you enforce coding standards in a team?

> **Answer:** `.editorconfig` for style, Roslyn/.NET analyzers with `AnalysisLevel` and `EnforceCodeStyleInBuild`, `TreatWarningsAsErrors` in a shared `Directory.Build.props`, `dotnet format` in CI, and code reviews focused on design.

---

Prev: [Benchmarking with BenchmarkDotNet](03-Benchmarking-with-BenchmarkDotNet.md) · Up: [Performance](README.md)

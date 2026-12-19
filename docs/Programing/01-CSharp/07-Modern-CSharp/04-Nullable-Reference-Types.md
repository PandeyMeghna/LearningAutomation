# Nullable Reference Types

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Nullable Reference Types](#1-nullable-reference-types)
- [2. Enabling and Controlling the Feature](#2-enabling-and-controlling-the-feature)
- [3. Flow Analysis and the Null-Forgiving Operator](#3-flow-analysis-and-the-null-forgiving-operator)
- [4. Nullable Attributes](#4-nullable-attributes)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

`NullReferenceException` is the most common crash in .NET apps. Its inventor, Tony Hoare, called `null` his "billion-dollar mistake". The root cause is that, in classic C#, every reference type variable (`string`, `Customer`, `List<T>`) can silently be `null`, and nothing in the type tells you whether it might be. **Nullable reference types** (NRT, C# 8) fix this at **compile time**: you mark which references *may* be null (`string?`) and which must *never* be null (`string`), and the compiler tracks values through your code and warns you before you dereference a possible null. This note covers what NRT is, how to turn it on, how the compiler's flow analysis works, the `!` operator and the attributes you need for real APIs.

> **Remember:** `string` = "never null, promise". `string?` = "might be null, check first". It's only **warnings at compile time** - nothing changes at runtime.

**Before you read this:** nullable value types and null operators (`?.`, `??`, `??=`) in [Nullable Value Types and Null Operators](../01-Basics/08-Nullable-Value-Types-and-Null-Operators.md), and pattern matching (`is null`, `is not null`) from [03](03-Pattern-Matching-and-Switch-Expressions.md).

---

## 1. Nullable Reference Types

### 🧭 In a Nutshell

With NRT enabled ⭐, a plain reference type like `string` means **non-nullable**, and `string?` means **nullable**. The compiler analyzes your code and warns when you might assign `null` to a non-nullable variable or use a nullable one without checking.

### 🎯 Why Do We Need It?

NRT makes "can this be null?" part of the type, so the compiler can catch null bugs before your users do. Without it, you either sprinkle defensive `if (x == null)` checks everywhere (noise) or forget one and crash in production with a `NullReferenceException` that gives no hint where the `null` came from.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Food labels. A label that says "may contain nuts" (`string?`) tells you to check before eating. "Nut-free" (`string`) is a promise you can rely on. Before NRT, nothing had a label, so you had to check everything or take a risk.
- **Real project:** All new .NET 6+ templates have `<Nullable>enable</Nullable>`. ASP.NET Core uses it for model validation (a non-nullable property is treated as required). Libraries annotate their APIs so callers see, for example, that `FirstOrDefault()` may return `null`. Teams that skip it see null crashes in edge paths: an optional header, a missing DB row, an empty config value.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
#nullable enable

string name = "Ada";
string? nickname = null;           // ✅ allowed: declared nullable

// name = null;                    // ⚠ CS8600/CS8625: null to non-nullable
// Console.WriteLine(nickname.Length); // ⚠ CS8602: possible null dereference

Console.WriteLine(name.Length);              // Output: 3
Console.WriteLine(nickname?.Length ?? 0);    // Output: 0
```

**Full** - a class designed with NRT:

```csharp
#nullable enable

public class Customer
{
    public required string Name { get; init; }   // never null
    public string? MiddleName { get; init; }     // optional
    public List<string> Tags { get; } = new();   // never null, starts empty

    public string FullName() =>
        MiddleName is null ? Name : $"{Name} {MiddleName}";
}

public class CustomerRepository
{
    private readonly Dictionary<int, Customer> _db = new()
    {
        [1] = new Customer { Name = "Ada" }
    };

    // "?" on the return type tells callers: check the result!
    public Customer? Find(int id) => _db.GetValueOrDefault(id);
}

var repo = new CustomerRepository();
Customer? c = repo.Find(2);

// Console.WriteLine(c.Name);       // ⚠ CS8602
if (c is not null)
    Console.WriteLine(c.Name);       // ✅ compiler knows c is not null here

Console.WriteLine(repo.Find(1)?.FullName() ?? "not found"); // Output: Ada
Console.WriteLine(repo.Find(2)?.FullName() ?? "not found"); // Output: not found
```

`string?` vs `int?` - they look alike but are different:

| | `int?` (nullable value type, C# 2) | `string?` (nullable reference type, C# 8) |
|---|---|---|
| Runtime type | `Nullable<int>` - a different type | Still `string` - just an annotation |
| `.HasValue` / `.Value` | ✅ | ❌ |
| Enforced at runtime | Yes (`.Value` throws if empty) | No - warnings only |

### 🔑 Key Takeaway

NRT doesn't stop `null` from existing; it makes your **intent** visible and lets the compiler check it. Treat its warnings like errors.

---

## 2. Enabling and Controlling the Feature

### 🧭 In a Nutshell

NRT is controlled by a **nullable context**: a project-wide setting in the `.csproj`, which you can override per file or per block with `#nullable` directives.

### 🎯 Why Do We Need It?

Big existing codebases can't fix thousands of warnings in one day. The context settings let you turn NRT on for new code first and migrate old files gradually.

### 💻 Code: Simple First, Then Full

**Simple** - project file:

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <!-- Optional: make nullable warnings fail the build -->
  <WarningsAsErrors>nullable</WarningsAsErrors>
</PropertyGroup>
```

**Full** - per-file control and the four settings:

```csharp
#nullable disable      // old behaviour for the code below (legacy file)
string legacy = null;  // no warning

#nullable enable       // full NRT
string modern = "ok";

#nullable restore      // back to whatever the project setting is
```

| Setting | `?` annotations allowed | Warnings shown | Typical use |
|---|---|---|---|
| `enable` | ✅ | ✅ | New projects (default in .NET 6+ templates) |
| `warnings` | ❌ (no `?` meaning) | ✅ | First migration step: find risky code |
| `annotations` | ✅ | ❌ | Annotate a library's API before fixing internals |
| `disable` | ❌ | ❌ | Legacy code (default when not set) |

Migration path for an existing project:

```mermaid
flowchart LR
    A[disable] --> B[enable in new files<br/>#nullable enable]
    B --> C[project: enable<br/>#nullable disable in old files]
    C --> D[fix file by file]
    D --> E[enable everywhere<br/>+ WarningsAsErrors]
```

### 🔑 Key Takeaway

Turn it on project-wide for new code. For old code, enable it file by file. Warnings are the whole point - don't silence them in bulk.

---

## 3. Flow Analysis and the Null-Forgiving Operator

### 🧭 In a Nutshell

The compiler follows your code line by line and tracks a **null-state** for each variable: *maybe-null* or *not-null*. A check like `if (x is not null)` switches it to not-null inside that branch. The **null-forgiving operator** `!` tells the compiler "trust me, this isn't null" and silences the warning.

### 🎯 Why Do We Need It?

Flow analysis means you don't need a different type after checking for null - the same variable becomes "safe" automatically. The `!` operator exists for the rare cases where you know more than the compiler (e.g. a value set by a framework).

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
string? input = Console.ReadLine();     // ReadLine returns string?

if (string.IsNullOrEmpty(input)) return;
Console.WriteLine(input.Length);         // ✅ no warning: state is now not-null
```

**Full** - what changes the null-state:

```csharp
#nullable enable

void Demo(string? s)
{
    // state of s: maybe-null
    if (s is null) return;              // early return
    // state of s: not-null
    Console.WriteLine(s.ToUpper());

    s = GetMaybe();                     // assignment resets state: maybe-null
    s ??= "default";                    // now not-null
    Console.WriteLine(s.Length);

    ArgumentNullException.ThrowIfNull(s); // also proves not-null after this line
}

string? GetMaybe() => null;

// The null-forgiving operator '!'
public class PageModel
{
    // Set by the framework before use, so we promise it's not null
    public string Title { get; set; } = null!;
}
```

Null-state trace inside `Demo` (what the compiler believes after each line):

| Line | Code | Compiler's null-state of `s` |
|---|---|---|
| 1 | parameter `string? s` | maybe-null |
| 2 | `if (s is null) return;` | not-null after this line |
| 3 | `s = GetMaybe();` | maybe-null |
| 4 | `s ??= "default";` | not-null |

| Operator | Meaning | Runtime effect |
|---|---|---|
| `?.` | Call only if not null, else `null` | Yes, real check |
| `??` | Use right side if left is null | Yes, real check |
| `??=` | Assign if currently null | Yes, real check |
| `!` (postfix) | "I promise it's not null" | **None** - compile-time only |

### 🔑 Key Takeaway

`!` is a promise, not a check. Every `!` is a place where a `NullReferenceException` can still happen, so use it rarely and only when you can prove the value is set.

> **Memory hook:** "`?` asks, `!` insists."

---

## 4. Nullable Attributes

### 🧭 In a Nutshell

Attributes in `System.Diagnostics.CodeAnalysis` describe null behaviour that `?` alone can't express, like "this returns non-null **when** the method returns `true`".

### 🎯 Why Do We Need It?

They let your own helper methods teach the compiler what they guarantee, so callers don't get false warnings or need `!`. That's how `string.IsNullOrEmpty` and `Dictionary.TryGetValue` work without warnings.

### 💻 Code: Simple First, Then Full

**Simple** - a `Try` method:

```csharp
using System.Diagnostics.CodeAnalysis;

bool TryGetUser(int id, [NotNullWhen(true)] out string? user)
{
    user = id == 1 ? "Ada" : null;
    return user is not null;
}

if (TryGetUser(1, out var u))
    Console.WriteLine(u.Length);       // ✅ no warning; Output: 3
```

**Full** - the most used attributes:

```csharp
using System.Diagnostics.CodeAnalysis;
using System.Runtime.CompilerServices;

public static class Guard
{
    // After this call returns, 'value' is known to be not null
    public static void NotNull([NotNull] object? value,
        [CallerArgumentExpression(nameof(value))] string? name = null)
    {
        if (value is null) throw new ArgumentNullException(name);
    }
}

public class Service
{
    private string? _connection;

    [MemberNotNull(nameof(_connection))]
    private void Init() => _connection = "Server=.";

    public Service() => Init();        // no CS8618 warning for _connection

    [return: NotNullIfNotNull(nameof(input))]
    public static string? Trim(string? input) => input?.Trim();
}
```

| Attribute | Put it on | It tells the compiler... |
|---|---|---|
| `[NotNullWhen(true)]` | `out`/parameter | Not null if the method returns `true` |
| `[MaybeNullWhen(false)]` | `out` parameter | May be null if the method returns `false` |
| `[NotNull]` | Parameter/return | Not null after the call (or the method throws) |
| `[MaybeNull]` | Return/generic `T` | May be null even if `T` isn't nullable |
| `[AllowNull]` | Property setter/param | Null may be passed in (e.g. setter resets to default) |
| `[DisallowNull]` | Property/param | Null must not be passed in, even if type is `T?` |
| `[NotNullIfNotNull("p")]` | Return | Not null when parameter `p` is not null |
| `[MemberNotNull("f")]` | Method | Field `f` is not null after this method runs |
| `[DoesNotReturn]` | Method | This method always throws (code after is unreachable) |

### 🔑 Key Takeaway

If your helpers force callers to use `!`, add an attribute instead. Annotate the method once; every caller benefits.

---

## Where It's Used in Real Projects

**1. ASP.NET Core request models** - non-nullable properties are treated as required by model validation:

```csharp
public class RegisterRequest
{
    public required string Email { get; init; }     // missing → 400 Bad Request
    public string? ReferralCode { get; init; }      // optional
}
```

**2. Repository / service boundaries** - make "not found" explicit:

```csharp
public async Task<IResult> GetUser(int id, AppDbContext db)
{
    User? user = await db.Users.FindAsync(id);      // FindAsync returns T?
    return user is null ? Results.NotFound() : Results.Ok(user);
}
```

**3. EF Core entities** - nullability decides column nullability:

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";     // NOT NULL column
    public string? Description { get; set; }   // NULL column
    public Category Category { get; set; } = null!; // navigation set by EF Core
}
```

---

## Which One Should I Use?

| Situation | Use |
|---|---|
| Value is always present | `string` (non-nullable) + initialize it |
| Value is optional | `string?` and check before use |
| Must be set by caller at creation | `required string` |
| Framework sets it later (EF navigation, DI property) | `= null!;` (documented exception) |
| Need a real runtime guard at public API entry | `ArgumentNullException.ThrowIfNull(x)` |
| Helper proves non-null to the compiler | Nullable attributes |

```mermaid
flowchart TD
    A[Warning CS8602 / CS8618] --> B{Can the value really be null?}
    B -- Yes --> C[Handle it: is null check, ?., ??]
    B -- No --> D{Can you initialize it?}
    D -- Yes --> E[Initialize / required / constructor]
    D -- No --> F{Set by framework or helper?}
    F -- Helper --> G[Add NotNull / MemberNotNull attribute]
    F -- Framework --> H["= null! (last resort)"]
```

---

## Common Mistakes

**NRT basics**
- Thinking NRT adds runtime checks. A caller with NRT disabled (or using reflection/JSON) can still pass `null` into a `string` parameter. Validate public API inputs:

```csharp
// ❌ trusts the annotation only
public void Send(string email) => _smtp.Send(email.Trim());
// ✅ runtime guard at the boundary
public void Send(string email)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(email);
    _smtp.Send(email.Trim());
}
```

- Marking everything `?` to make warnings go away - you lose all the benefit and push checks onto every caller.

**Null-forgiving `!`**
- Using `!` everywhere (`user!.Name!`) instead of fixing the design. Each `!` is a hidden crash point.
- Using `default!` or `null!` for values that really can be missing.

**Context / attributes**
- Turning on NRT and adding `<NoWarn>CS8600;CS8602;CS8618</NoWarn>` - that's the same as disabling it.
- Forgetting that JSON deserialization can leave a non-nullable property `null` if the field is missing; use `required` (System.Text.Json respects it from .NET 7) or validate.

---

## Try It Yourself

**Exercise 1 (easy):** Fix all warnings without using `!`:

```csharp
public class Person
{
    public string Name { get; set; }
    public string Email { get; set; }
}
string? GetCity() => null;
Console.WriteLine(GetCity().ToUpper());
```

(`Name` must always be set by the caller; `Email` is optional.)

**Exercise 2 (medium):** Write `bool TryParseAge(string? text, out int age)` and `bool TryFindName(int id, [NotNullWhen(true)] out string? name)` and show caller code with no warnings.

**Exercise 3 (medium):** A field `_cache` is set in a private `Load()` method called from the constructor. The compiler warns CS8618. Fix it properly.

### Answers

```csharp
// 1
public class Person
{
    public required string Name { get; set; }
    public string? Email { get; set; }
}
string? GetCity() => null;
Console.WriteLine(GetCity()?.ToUpper() ?? "unknown");   // Output: unknown

// 2
bool TryParseAge(string? text, out int age) => int.TryParse(text, out age) && age >= 0;

bool TryFindName(int id, [NotNullWhen(true)] out string? name)
{
    name = id == 7 ? "Bond" : null;
    return name is not null;
}
if (TryFindName(7, out var n)) Console.WriteLine(n.ToUpper()); // Output: BOND

// 3
public class Catalog
{
    private Dictionary<string, decimal> _cache;
    public Catalog() => Load();

    [MemberNotNull(nameof(_cache))]
    private void Load() => _cache = new() { ["pen"] = 1.5m };
}
```

---

## Interview Questions

### Q1. ⭐ What are nullable reference types?

> **Answer:** A C# 8 feature that makes reference types non-nullable by default when enabled. You write `T?` to allow null. The compiler uses static flow analysis to warn about possible null assignments and dereferences. It's compile-time only.

---

### Q2. ⭐ Does NRT change runtime behaviour?

> **Answer:** No. `string` and `string?` are the same runtime type; the compiler only emits metadata attributes and warnings. Null can still arrive from code with NRT disabled, reflection, deserialization or `!`, so validate public inputs.

---

### Q3. ⭐ What is the difference between `int?` and `string?`?

> **Answer:** `int?` is `Nullable<int>`, a real struct with `HasValue` and `Value`. `string?` is still `System.String` with a nullability annotation for the compiler.

---

### Q4. What does the `!` (null-forgiving) operator do?

> **Answer:** It suppresses the nullable warning for an expression, telling the compiler "this is not null". It generates no runtime check. Overusing it hides real bugs.

---

### Q5. How do you enable NRT?

> **Answer:** `<Nullable>enable</Nullable>` in the project file (default in .NET 6+ templates), or `#nullable enable` at the top of a file. Other options are `disable`, `warnings` and `annotations`, and `#nullable restore` returns to the project setting.

---

### Q6. What does `[NotNullWhen(true)]` do?

> **Answer:** It goes on a parameter (usually `out`) and tells the compiler the value is not null when the method returns `true`. This is how `TryGetValue`-style methods avoid warnings for callers.

---

### Q7. What is warning CS8618 and how do you fix it?

> **Answer:** "Non-nullable property/field must contain a non-null value when exiting constructor." Fix it by initializing the member, setting it in the constructor, marking it `required`, making it nullable if it's truly optional, or using `[MemberNotNull]` on a helper the constructor calls.

---

### Q8. How do you migrate a large legacy codebase to NRT?

> **Answer:** Enable it gradually: `#nullable enable` in new or touched files, or enable it project-wide and add `#nullable disable` to old files, then fix file by file. Start with leaf libraries and public APIs, annotate with attributes, and finally use `WarningsAsErrors` for nullable warnings.

---

Prev: [Pattern Matching and Switch Expressions](03-Pattern-Matching-and-Switch-Expressions.md) · Up: [Modern CSharp](README.md) · Next: [Top-Level Statements, Usings and File-Scoped Namespaces](05-Top-Level-Statements-Usings-and-File-Scoped-Namespaces.md)

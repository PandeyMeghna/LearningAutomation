---
tags: [csharp, basics, interview, const, readonly]
---

# const vs readonly vs static readonly

> `const` is a **compile-time** value that gets copied into every caller. `readonly` is a **runtime** value fixed once per object. `static readonly` is a **runtime** value fixed once per type. Most of the senior interview questions on this topic are about **versioning** and **"readonly doesn't mean immutable"**.

## Table of Contents

- [[#1. The Three Side by Side]]
- [[#2. const in Depth]]
- [[#3. readonly in Depth]]
- [[#4. static readonly in Depth]]
- [[#5. readonly Is Not Immutable]]
- [[#6. Choosing the Right One]]
- [[#7. Interview Questions]]
- [[#8. Key Takeaways and Cheat Sheet]]

---

## 1. The Three Side by Side

```csharp
public class PaymentSettings
{
    public const int MaxRetries = 3;                                   // compile-time, implicitly static
    public static readonly TimeSpan Timeout = TimeSpan.FromSeconds(30); // runtime, once per TYPE
    public readonly Guid InstanceId;                                    // runtime, once per OBJECT

    public PaymentSettings() => InstanceId = Guid.NewGuid();            // readonly fields can be set in the ctor
}
```

| | `const` | `readonly` | `static readonly` |
|---|---|---|---|
| Value known at | **Compile time** | Runtime | Runtime |
| Assigned in | The declaration only | The declaration **or any instance constructor** | The declaration **or the static constructor** |
| Scope | Implicitly `static` (per type) | Per **instance** | Per **type** |
| Allowed types | Primitives, `string`, `enum`, `decimal`, or `null` for other reference types | **Any** type | **Any** type |
| Stored where | Not stored at runtime: **inlined into the IL** of every use | A field in each object | A static field on the type |
| Can be a local variable | ✅ `const int x = 5;` | ❌ (no readonly locals) | ❌ |
| Usable in attributes, `case` labels, default parameter values | ✅ | ❌ | ❌ |
| Changing it in a library affects compiled callers | ❌ **Not until they recompile** | ✅ Immediately | ✅ Immediately |
| Settable via reflection | N/A | ✅ (an anti-pattern) | ❌ Throws in .NET Core 3.0+ once the type is initialized |

> 🧠 **Memory Tip:** **const** = "**C**opied into **C**allers at **C**ompile time". **readonly** = "**R**untime, set at construction".

---

## 2. const in Depth

### How it compiles

```csharp
// Library.dll
public static class Limits { public const int MaxItems = 100; }

// App.dll
if (cart.Count > Limits.MaxItems) { … }
```

```text
App.dll IL:   ldc.i4.s 100        ← the literal 100 is embedded. App.dll has NO reference to Limits.MaxItems
```

### ⚠️ The versioning trap

```text
1. Library v1: MaxItems = 100. App compiled → IL contains 100
2. Library v2: MaxItems = 500. Only Library.dll is redeployed
3. App still compares against 100 ⚠️  (silently wrong until App is rebuilt)
```

> 🔥 **Real-world scenario:** a shared NuGet package exposed `public const string ApiVersion = "v1"`. The package was upgraded to `"v2"`, but services that weren't rebuilt kept sending `v1`, and the gateway rejected them. The fix was `public static readonly string ApiVersion = "v2";`, which every caller reads at runtime.

### Rules and features

```csharp
const double Pi = 3.14159;
const string Greeting = "Hello";
const string Message = $"{Greeting}, world";   // ✅ C# 10: interpolation of const strings only
const int Mask = 1 << 4;                       // ✅ constant expressions are fine
// const DateTime Epoch = new DateTime(1970,1,1);  ❌ CS0133: not a compile-time constant
// const int[] Primes = { 2, 3, 5 };              ❌ arrays aren't allowed
const object? Nothing = null;                   // the only possible value for a reference type other than string
```

### Where only `const` works

```csharp
[Obsolete(Messages.UseV2)]                                    // attribute arguments
public void OldMethod() { }

switch (code) { case StatusCodes.NotFound: … }               // case labels

public void Retry(int attempts = Defaults.Retries) { }        // optional parameter defaults
```

> ⭐ **Important:** `public const` is safe only for values that will **never change**: mathematical constants, protocol-defined values, enum-like flags. Anything business- or config-related should be `static readonly`, or better, real **configuration** (`IOptions<T>`).

---

## 3. readonly in Depth

```csharp
public sealed class OrderService
{
    private readonly IOrderRepository _repository;   // ⭐ the most common use: injected dependencies
    private readonly ILogger<OrderService> _logger;
    private readonly DateTime _createdAt = DateTime.UtcNow;   // initializer

    public OrderService(IOrderRepository repository, ILogger<OrderService> logger)
    {
        _repository = repository;
        _logger = logger;
        _createdAt = DateTime.UtcNow;                // ✅ may be reassigned any number of times INSIDE the ctor
    }

    public void Reset() { /* _repository = null; */ }  // ❌ CS0191: can't assign outside the ctor
}
```

**Lifecycle:**

```text
new OrderService(...)
   │
   ├── field initializers run      (_createdAt = UtcNow)
   ├── base constructor runs
   ├── constructor body runs       (readonly fields still writable)
   ▼
Object published → readonly fields are frozen for the object's lifetime
```

### Related `readonly` features

| Feature | Meaning |
|---|---|
| `readonly struct` | **All** fields are readonly, so the struct is immutable and the compiler skips defensive copies |
| `readonly` member on a struct (C# 8) | `public readonly double Length() => …`: promises not to change state |
| `init` accessor (C# 9) | Property settable in an object initializer, then read-only: `public string Name { get; init; }` |
| `ref readonly` | A read-only reference (returns, locals, parameters) |
| Primary constructor parameter (C# 12) | ⚠️ **Not** readonly: it's a captured mutable variable. Assign it to a `readonly` field if that matters |

```csharp
// ⚠️ C# 12 primary constructor parameters are mutable
public class Service(ILogger logger)
{
    public void Bug() => logger = null!;          // compiles!
}

// ✅ Make it explicit
public class SafeService(ILogger logger)
{
    private readonly ILogger _logger = logger;
}
```

---

## 4. static readonly in Depth

```csharp
public static class Http
{
    public static readonly HttpClient Shared = new() { Timeout = TimeSpan.FromSeconds(10) };
    public static readonly IReadOnlyList<string> AllowedSchemes = ["https"];
    private static readonly Regex Email = new(@"^[^@\s]+@[^@\s]+\.[^@\s]+$", RegexOptions.Compiled);
}
```

### Initialization

- It's assigned in the declaration or in the **static constructor**, which runs **once**, **thread-safely**, before first use of the type (the runtime guarantees this).
- Exceptions thrown there surface as `TypeInitializationException`, and **the type is unusable for the rest of the process**. ⚠️ Keep static initialization simple and unable to fail.

```text
First access to Http.Shared
     │
     ▼
CLR checks: is the type initialized? ── no ──► take the init lock ──► run static field initializers and the static ctor
     │                                                    │
     yes ◄─────────────────────────────────────────────────┘
     ▼
Return the field value
```

### 💡 Performance insight: the JIT treats it like a constant

With **tiered compilation** (.NET Core 3.0+), by the time a method is recompiled at Tier 1 the type is already initialized. The JIT then knows the `static readonly` value and **folds it like a constant**: dead branches are removed and known types are devirtualized.

```csharp
static readonly bool FeatureEnabled = Environment.GetEnvironmentVariable("FEATURE_X") == "1";

void Handle()
{
    if (FeatureEnabled) DoNewThing();   // Tier 1 JIT may delete this whole branch when it's false
}
```

So `static readonly` gives you the **runtime flexibility of a field** with **performance close to `const`**.

---

## 5. readonly Is Not Immutable

`readonly` freezes the **variable** (the reference), not the **object** it points to.

```csharp
public class Catalog
{
    public readonly List<string> Items = new();          // the reference is frozen
}

var c = new Catalog();
c.Items.Add("hack");        // ✅ compiles: the list itself is mutable ⚠️
// c.Items = new();         // ❌ only reassignment is blocked
```

### Getting real immutability

| Need | Use |
|---|---|
| Expose read-only access | `IReadOnlyList<T>` / `IReadOnlyDictionary<K,V>` (⚠️ callers could cast back to `List<T>`) |
| A read-only wrapper over a mutable list | `list.AsReadOnly()` → `ReadOnlyCollection<T>` (it still reflects later changes to the source) |
| Truly immutable | `ImmutableArray<T>`, `ImmutableList<T>` (`System.Collections.Immutable`) |
| Immutable and fast for read-heavy lookups | `FrozenDictionary` / `FrozenSet` (.NET 8) |
| Immutable data objects | `record` with `init` properties, `readonly struct`, `readonly record struct` |

```csharp
public sealed class Catalog
{
    private static readonly FrozenSet<string> Countries =
        new[] { "IN", "US", "UK" }.ToFrozenSet(StringComparer.OrdinalIgnoreCase);

    public static bool IsSupported(string code) => Countries.Contains(code);
}
```

### ⚠️ Trap: a `readonly` field holding a mutable struct

```csharp
struct Counter { public int Value; public void Increment() => Value++; }

class Holder
{
    public readonly Counter C;
    public void Bump() => C.Increment();     // operates on a DEFENSIVE COPY
}

var h = new Holder();
h.Bump(); h.Bump();
Console.WriteLine(h.C.Value);                // 0 ⚠️
```

Because `C` is readonly, the compiler can't let `Increment()` change it, so it copies the struct and changes the copy. ✅ Fix: make structs immutable (`readonly struct`), or drop `readonly` if the field really needs to change.

---

## 6. Choosing the Right One

```text
Is the value a true universal constant (math, protocol spec) of a primitive/string type?
   ├── Yes ──► Is it public in a library consumed by other assemblies?
   │             ├── Yes, and it could EVER change ──► static readonly
   │             └── No / never changes ──► const ✅
   └── No
        ├── Computed at runtime / non-primitive (TimeSpan, Regex, collections) ──► static readonly
        ├── Different per instance / injected (DI dependencies) ──► readonly
        └── Environment- or tenant-specific (URLs, limits, feature flags) ──► configuration: IOptions<T>, not code
```

| Scenario | Choice |
|---|---|
| `Math.PI`, bytes per KB, HTTP header names | `const` |
| Cache key prefixes used only inside one assembly | `private const` / `internal const` |
| A `Regex`, `JsonSerializerOptions`, `HttpClient` instance | `static readonly` (shared, created once) |
| Injected services in a class | `private readonly` |
| Retry counts, timeouts, URLs | `IOptions<T>` configuration |
| A lookup table built at startup | `static readonly FrozenDictionary` |

> 💡 **Insight:** a `static readonly JsonSerializerOptions` is a standard performance fix. Creating a new `JsonSerializerOptions` per call throws away its metadata cache and can be **10x+ slower**.

---

## 7. Interview Questions

### 🟢 Beginner

**Q1. What's the difference between `const` and `readonly`?**
`const` is a compile-time constant, implicitly static, set at the declaration and limited to primitives and strings. `readonly` is set at runtime (in the declaration or a constructor), can be per instance and can be any type.

**Q2. Can a `const` be an object such as `DateTime`?**
No. Only primitives, `string`, `decimal`, enums, or `null` for other reference types. Use `static readonly` for `DateTime`, `TimeSpan` and objects.

**Q3. Is `const` static?**
Yes, implicitly. You access it through the type (`Limits.MaxItems`), and writing `static const` is an error.

### 🟡 Intermediate

**Q4. Why can changing a `public const` in a library cause bugs?**
Its value is copied into the consumers' IL at compile time. Consumers that aren't recompiled keep the old value. `static readonly` is read at runtime, so it doesn't have this problem.

**Q5. Can you assign a `readonly` field more than once?**
Yes, but only inside constructors (and initializers) of the same class, before construction finishes. After that it's frozen.

**Q6. Does `readonly List<T>` make the list immutable?**
No. Only the reference is frozen, and you can still `Add`/`Remove`. Use `IReadOnlyList<T>`, `ImmutableArray<T>` or `FrozenSet<T>` for real read-only data.

### 🔴 Advanced

**Q7. Is `static readonly` slower than `const`?**
Usually not in practice. With tiered compilation the Tier 1 JIT knows the initialized value and can fold it like a constant. Remaining differences are negligible outside micro-benchmarks.

**Q8. What happens if a static field initializer throws?**
A `TypeInitializationException` wraps it, and every later access to the type throws again for the lifetime of the process (or AppDomain). The service effectively can't run until it restarts.

**Q9. Can reflection change a `readonly` field?**
Instance `readonly` fields: yes, with `FieldInfo.SetValue`, but it breaks invariants and the JIT may already have assumed the value. `static readonly` fields: since .NET Core 3.0, setting them after type initialization throws `FieldAccessException`.

### 🟣 Expert / Scenario

**Q10. Scenario: after a hotfix, half of your microservices use the new tax rate and half use the old one. The rate was `public const decimal GstRate` in a shared package. Explain and prevent it.**
The services that weren't rebuilt still had the old literal compiled into their IL. To prevent it: business values must never be `const`. Put them in configuration or a database, with a `static readonly` or options binding as a fallback, and enforce it with analyzers or a code review rule against `public const` in shared contracts.

**Q11. How do you design an immutable domain value object?**
Use a `readonly record struct` or a `sealed record` with `init`-only (or get-only) properties. Validate in the constructor or factory, avoid exposing mutable collections (use `ImmutableArray<T>`), and give it value equality (records provide it). Example: `public readonly record struct Money(decimal Amount, string Currency);`.

**Q12. A C# 12 primary-constructor service has a bug where a dependency becomes `null` later. Why?**
Primary constructor parameters are **mutable** captured state, not `readonly` fields, so some method reassigned it. Assign them to `private readonly` fields when immutability matters, and make that a team coding rule.

---

## 8. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- `const` values are **inlined into callers**. Never use `public const` for values that might change.
- `readonly` = set once at construction, **per instance**. `static readonly` = set once **per type**, thread-safely.
- `readonly` freezes the **reference**, not the object. Use immutable or frozen collections for real immutability.
- `static readonly` performs about as well as `const` under the tiered JIT.
- A `readonly` field holding a mutable struct causes silent defensive copies.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `const` vs `static readonly` | Inlined compile-time literal vs runtime field read |
| `readonly` vs immutable | Variable can't be reassigned vs object can't change |
| `readonly` field vs `init` property | Set in the ctor vs set in the ctor **or an object initializer** |
| `IReadOnlyList<T>` vs `ImmutableArray<T>` | Read-only view (the source may change) vs truly immutable |
| Primary ctor parameter vs readonly field | Mutable capture vs frozen after construction |

### ⚡ Quick revision cheat sheet

```text
const: compile-time, implicitly static, primitives/string/enum/decimal/null, inlined into callers
       ✅ attributes, case labels, default params, local consts, const string interpolation (C# 10)
       ⚠️ public const in a library → stale values in non-recompiled callers
readonly: runtime, per instance, set in the declaration or ANY ctor (many times inside the ctor)
static readonly: runtime, per type, static ctor (once, thread-safe); JIT folds it like a const at Tier 1
       ⚠️ throws in the initializer → TypeInitializationException forever
readonly List<T> → still mutable contents; use ImmutableArray / FrozenSet / IReadOnlyList
readonly field + mutable struct → defensive copy → changes lost
Reflection: static readonly set → FieldAccessException (.NET Core 3.0+)
Business values → IOptions<T>, not const
```

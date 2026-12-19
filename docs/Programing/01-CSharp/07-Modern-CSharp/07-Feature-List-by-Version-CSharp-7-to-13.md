# Feature List by Version (C# 7 to 13)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. How C# Versions Map to .NET](#1-how-c-versions-map-to-net)
- [2. C# 7.0 to 7.3](#2-c-70-to-73)
- [3. C# 8](#3-c-8)
- [4. C# 9](#4-c-9)
- [5. C# 10](#5-c-10)
- [6. C# 11](#6-c-11)
- [7. C# 12](#7-c-12)
- [8. C# 13](#8-c-13)
- [9. After C# 13](#9-after-c-13)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

C# has changed more since 2017 than in the ten years before. When you read code, review a pull request or answer an interview question, you need to know **which feature came from which version** - both to understand unfamiliar syntax and to know whether you can use it in a project that targets an older framework (for example, a .NET Framework 4.8 app is stuck on C# 7.3 by default). This note is a map: it shows how C# versions line up with .NET versions, then walks through each version from 7 to 13 with its key features, a short example of the ones not covered in the earlier notes, and links to the detailed notes for the rest.

> **Remember:** Each new .NET version (every November) ships a new C# version. The **target framework decides the default C# version**: .NET 6 → C# 10, .NET 8 → C# 12, .NET 9 → C# 13.

**Before you read this:** the earlier notes in this folder ([01](01-Records-Init-Required-and-Primary-Constructors.md) to [06](06-Collection-Expressions-and-Raw-String-Literals.md)). This note links back to them.

```mermaid
timeline
    title C# versions
    2017 : C# 7.0 tuples, patterns, local functions : 7.1 async Main : 7.2 Span, in, readonly struct
    2018 : C# 7.3 tuple ==, generic constraints
    2019 : C# 8 nullable refs, switch expressions, ranges, async streams
    2020 : C# 9 records, init, top-level statements
    2021 : C# 10 global usings, file-scoped namespaces, record struct
    2022 : C# 11 raw strings, required, list patterns, generic math
    2023 : C# 12 primary constructors, collection expressions
    2024 : C# 13 params collections, Lock, partial properties
```

---

## 1. How C# Versions Map to .NET

### 🧭 In a Nutshell

The **C# language version** is what the compiler understands. The **target framework** (`<TargetFramework>` in the `.csproj`) is the runtime and libraries your app runs on. The SDK picks a default C# version from the target framework.

### 🎯 Why Do We Need It?

Knowing the mapping tells you which syntax you're allowed to use in a given project and explains errors like "Feature 'records' is not available in C# 7.3". Some features are pure compiler tricks and work anywhere; others need types or runtime support that only newer .NET versions have.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** The C# version is the **language** you speak; the .NET version is the **country** you're in. You can learn new words (newer C#), but some of them only make sense if the country has the thing they describe (runtime support).
- **Real project:** A company with a .NET Framework 4.8 monolith and new .NET 8 microservices. Developers moving between them must remember that records, `required` and file-scoped namespaces don't "just work" in the old code. Forcing `<LangVersion>latest</LangVersion>` there compiles some features with polyfills (small hand-added attribute classes) but others (default interface methods, static abstract members) fail at runtime or don't compile.

### 💻 Code: Simple First, Then Full

**Simple** - check your version:

```csharp
#error version   // put this in any file and build: the compiler prints the C# version, then remove it
```

**Full** - version mapping and setting it:

| C# | Released | Ships with | Default for target framework |
|---|---|---|---|
| 7.0 / 7.1 / 7.2 | 2017 | VS 2017 | - |
| 7.3 | 2018 | VS 2017 15.7 | .NET Framework (all), .NET Standard 2.0 |
| 8.0 | Sep 2019 | .NET Core 3.0 | .NET Core 3.x, .NET Standard 2.1 |
| 9 | Nov 2020 | .NET 5 | .NET 5 |
| 10 | Nov 2021 | .NET 6 (LTS) | .NET 6 |
| 11 | Nov 2022 | .NET 7 | .NET 7 |
| 12 | Nov 2023 | .NET 8 (LTS) | .NET 8 |
| 13 | Nov 2024 | .NET 9 | .NET 9 |
| 14 | Nov 2025 | .NET 10 (LTS) | .NET 10 |

```xml
<PropertyGroup>
  <TargetFramework>net8.0</TargetFramework>
  <!-- Usually leave LangVersion unset so it matches the framework -->
  <!-- <LangVersion>12</LangVersion>  or  latest / preview -->
</PropertyGroup>
```

| Feature type | Example | Works on older frameworks? |
|---|---|---|
| Pure syntax | Switch expressions, file-scoped namespaces, raw strings, `??=` | ✅ with newer `LangVersion` |
| Needs a marker type (polyfill possible) | `init`, records (`IsExternalInit`), `required` | ⚠ only if you add the missing attribute classes |
| Needs library types | Ranges/indices (`Index`, `Range`), async streams (`IAsyncEnumerable<T>`) | ⚠ via NuGet packages / polyfills |
| Needs runtime support | Default interface methods, static abstract members, ref fields | ❌ |

### 🔑 Key Takeaway

Leave `LangVersion` at the default for your target framework unless you know exactly which features need polyfills. Upgrade the **framework** to get the language.

---

## 2. C# 7.0 to 7.3

### 🧭 In a Nutshell

C# 7 started the "less ceremony, more data-oriented" direction: tuples, deconstruction, the first pattern matching, local functions, plus many small conveniences. The 7.x point releases added performance features (`Span<T>`, `ref struct`, `in`).

### 🎯 Why Do We Need It?

C# 7 made everyday code shorter (`out var`, throw expressions, discards) and gave high-performance libraries a way to avoid allocations (`Span<T>`, `ref` returns) - the base for the speed of modern .NET.

### 💻 Code: Simple First, Then Full

**Simple** - `out var`, discards and throw expressions:

```csharp
if (int.TryParse("42", out var n)) Console.WriteLine(n);   // Output: 42
_ = int.TryParse("x", out _);                               // ignore both results

string Name(string? s) => s ?? throw new ArgumentNullException(nameof(s));
int million = 1_000_000;                                    // digit separator
int mask = 0b_1010_1010;                                    // binary literal
```

**Full** - other 7.x features:

```csharp
// 7.1: async Main and default literal
static async Task Main() { await Task.Delay(1); }
int zero = default;

// 7.2: in parameters (read-only by reference), readonly struct, ref struct
readonly struct Vector
{
    public double X { get; }
    public double Y { get; }
    public Vector(double x, double y) { X = x; Y = y; }
}
static double Length(in Vector v) => Math.Sqrt(v.X * v.X + v.Y * v.Y);

Span<int> buffer = stackalloc int[3];        // ref struct, no heap allocation
buffer[0] = 7;

// 7.0: ref returns and ref locals
static ref int FindFirst(int[] arr, int value)
{
    for (int i = 0; i < arr.Length; i++)
        if (arr[i] == value) return ref arr[i];
    throw new InvalidOperationException();
}
int[] data = [1, 2, 3];
ref int slot = ref FindFirst(data, 2);
slot = 20;
Console.WriteLine(string.Join(",", data));   // Output: 1,20,3

// 7.3: tuple equality and new generic constraints
Console.WriteLine((1, "a") == (1, "a"));     // Output: True
static T ParseEnum<T>(string s) where T : struct, Enum => Enum.Parse<T>(s);
```

| Version | Features (⭐ = must know) | Details |
|---|---|---|
| 7.0 | ⭐ Tuples, ⭐ deconstruction, ⭐ pattern matching (`is` type, `switch` with `when`), ⭐ local functions, ⭐ `out var`, discards `_`, throw expressions, ref locals/returns, more expression-bodied members, binary literals, digit separators, generalized async return types (`ValueTask`) | [02](02-Tuples-Deconstruction-and-Local-Functions.md), [03](03-Pattern-Matching-and-Switch-Expressions.md) |
| 7.1 | `async Main`, `default` literal, inferred tuple element names | [02](02-Tuples-Deconstruction-and-Local-Functions.md) |
| 7.2 | ⭐ `Span<T>` support: `ref struct`, `readonly struct`, `in` parameters, `ref readonly` returns, `private protected`, non-trailing named arguments | [Performance](../09-Performance/README.md) |
| 7.3 | Tuple `==`/`!=`, `Enum`/`Delegate`/`unmanaged` constraints, `stackalloc` initializers, attributes on backing fields (`[field: ...]`), `ref` reassignment | |

### 🔑 Key Takeaway

C# 7 = **tuples, patterns, local functions** + **Span for performance**. It's the highest version .NET Framework supports by default.

---

## 3. C# 8

### 🧭 In a Nutshell

C# 8 (with .NET Core 3.0) brought **nullable reference types**, **switch expressions** with richer patterns, **ranges and indices**, **async streams**, `using` declarations and default interface methods.

### 🎯 Why Do We Need It?

C# 8 attacked the biggest source of crashes (null) and made common code - slicing arrays, disposing resources, streaming data asynchronously - much shorter.

### 💻 Code: Simple First, Then Full

**Simple** - indices, ranges and `??=`:

```csharp
int[] a = [10, 20, 30, 40, 50];
Console.WriteLine(a[^1]);                       // Output: 50   (^1 = last)
Console.WriteLine(string.Join(",", a[1..3]));   // Output: 20,30 (end is exclusive)

List<string>? cache = null;
cache ??= new List<string>();                   // assign only if null
```

**Full** - `using` declarations, async streams, default interface methods:

```csharp
// using declaration: disposed at the end of the enclosing scope
static string FirstLine(string path)
{
    using var reader = new StreamReader(path);
    return reader.ReadLine() ?? "";
}   // reader.Dispose() runs here

// async streams: produce and consume items asynchronously
static async IAsyncEnumerable<int> CountAsync()
{
    for (int i = 1; i <= 3; i++) { await Task.Delay(10); yield return i; }
}
await foreach (var i in CountAsync()) Console.Write(i);   // Output: 123

// default interface method (needs .NET Core 3.0+ runtime)
public interface ILogger
{
    void Log(string msg);
    void LogError(string msg) => Log($"ERROR: {msg}");     // default body
}
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ Nullable reference types | [04](04-Nullable-Reference-Types.md) |
| ⭐ Switch expressions; property, tuple and positional patterns | [03](03-Pattern-Matching-and-Switch-Expressions.md) |
| ⭐ Indices `^` and ranges `..` | above |
| ⭐ Async streams (`IAsyncEnumerable<T>`, `await foreach`) | [Async Streams](../05-Async-and-Multithreading/07-Channels-Producer-Consumer-and-Async-Streams.md) |
| ⭐ `using` declarations, null-coalescing assignment `??=` | above |
| Default interface methods, static local functions, readonly struct members, disposable `ref struct`s, `$@` / `@$` both allowed | |

### 🔑 Key Takeaway

C# 8 = **null safety + switch expressions + ranges + async streams**.

---

## 4. C# 9

### 🧭 In a Nutshell

C# 9 (.NET 5) introduced **records**, **init-only setters**, **top-level statements**, **target-typed `new`** and pattern-matching improvements (`and`, `or`, `not`, `<`, `>`).

### 🎯 Why Do We Need It?

C# 9 made immutable data types a one-liner and removed the `Main` boilerplate - the two biggest sources of "ceremony" in typical business code.

### 💻 Code: Simple First, Then Full

**Simple** - target-typed `new`:

```csharp
List<string> names = new();                     // type inferred from the left
Dictionary<string, List<int>> map = new();
Point p = new(1, 2);
record Point(int X, int Y);
```

**Full** - covariant returns and static lambdas:

```csharp
// Covariant return types: an override can return a more specific type
abstract class Animal { public abstract Animal Clone(); }
class Dog : Animal { public override Dog Clone() => new(); }

Dog copy = new Dog().Clone();                   // no cast needed

// static lambda: cannot capture locals (avoids hidden allocations)
Func<int, int> square = static x => x * x;
Console.WriteLine(square(4));                   // Output: 16

// pattern combinators
static bool IsLetter(char c) => c is (>= 'a' and <= 'z') or (>= 'A' and <= 'Z');
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ Records, ⭐ `init` setters, ⭐ `with` expressions | [01](01-Records-Init-Required-and-Primary-Constructors.md) |
| ⭐ Top-level statements | [05](05-Top-Level-Statements-Usings-and-File-Scoped-Namespaces.md) |
| ⭐ Relational and logical patterns (`<`, `and`, `or`, `not`) | [03](03-Pattern-Matching-and-Switch-Expressions.md) |
| ⭐ Target-typed `new()` | above |
| Covariant return types, static anonymous functions, lambda discard parameters `(_, _) =>`, native-sized ints `nint`/`nuint`, function pointers, module initializers, partial method extensions, attributes on local functions | |

### 🔑 Key Takeaway

C# 9 = **records + init + top-level statements + `new()`**.

---

## 5. C# 10

### 🧭 In a Nutshell

C# 10 (.NET 6, LTS) focused on **reducing file-level noise** (global usings, file-scoped namespaces) and filled gaps: **record structs**, `with` on structs, extended property patterns, better lambdas.

### 🎯 Why Do We Need It?

C# 10 made every file shorter and made lambdas behave like normal typed values, which minimal APIs (`app.MapGet(...)`) rely on.

### 💻 Code: Simple First, Then Full

**Simple** - lambda natural type:

```csharp
var parse = (string s) => int.Parse(s);        // inferred Func<string, int>
Console.WriteLine(parse("12") + 1);            // Output: 13
```

**Full** - `CallerArgumentExpression`, constant interpolated strings, mixed deconstruction:

```csharp
using System.Runtime.CompilerServices;

static void Check(bool condition,
    [CallerArgumentExpression(nameof(condition))] string? expr = null)
{
    if (!condition) throw new ArgumentException($"Failed: {expr}");
}
try { Check(1 + 1 == 3); }
catch (ArgumentException ex) { Console.WriteLine(ex.Message); }
// Output: Failed: 1 + 1 == 3

const string Api = "api";
const string Users = $"/{Api}/users";          // const interpolated string
Console.WriteLine(Users);                      // Output: /api/users

int x;
(x, var y) = (1, 2);                           // mix existing + new
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ Global usings (+ SDK implicit usings), ⭐ file-scoped namespaces | [05](05-Top-Level-Statements-Usings-and-File-Scoped-Namespaces.md) |
| ⭐ `record struct`, `with` on structs and anonymous types | [01](01-Records-Init-Required-and-Primary-Constructors.md) |
| ⭐ Extended property patterns `{ A.B: 1 }` | [03](03-Pattern-Matching-and-Switch-Expressions.md) |
| ⭐ Lambda improvements: natural type, explicit return type, attributes | above |
| `CallerArgumentExpression`, constant interpolated strings, mixed deconstruction, parameterless struct constructors, `sealed ToString()` in records | |

### 🔑 Key Takeaway

C# 10 = **global usings + file-scoped namespaces + record struct + better lambdas**.

---

## 6. C# 11

### 🧭 In a Nutshell

C# 11 (.NET 7) added **raw string literals**, **`required` members**, **list patterns** and **static abstract interface members**, which power **generic math** (writing one algorithm for all number types).

### 🎯 Why Do We Need It?

C# 11 made object creation safer (`required`), text handling painless (raw strings) and let library authors write numeric code once instead of once per type.

### 💻 Code: Simple First, Then Full

**Simple** - generic math:

```csharp
using System.Numerics;

static T Sum<T>(IEnumerable<T> items) where T : INumber<T>
{
    T total = T.Zero;                          // static abstract member on the interface
    foreach (var i in items) total += i;
    return total;
}
Console.WriteLine(Sum(new[] { 1, 2, 3 }));     // Output: 6
Console.WriteLine(Sum(new[] { 1.5, 2.5 }));    // Output: 4
```

**Full** - generic attributes, file-local types, UTF-8 literals:

```csharp
// Generic attribute
public class ValidatorAttribute<T> : Attribute { }
[Validator<OrderValidator>] public class Order { }
public class OrderValidator { }

// file-local type: visible only in this .cs file (great for generators/helpers)
file class Helper { public static int Twice(int x) => x * 2; }

// UTF-8 string literal: ReadOnlySpan<byte>, no runtime encoding cost
ReadOnlySpan<byte> header = "Content-Type"u8;
Console.WriteLine(header.Length);              // Output: 12

// Unsigned right shift
Console.WriteLine(-8 >>> 28);                  // Output: 15
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ Raw string literals | [06](06-Collection-Expressions-and-Raw-String-Literals.md) |
| ⭐ `required` members | [01](01-Records-Init-Required-and-Primary-Constructors.md) |
| ⭐ List and slice patterns | [03](03-Pattern-Matching-and-Switch-Expressions.md) |
| ⭐ Static abstract interface members / generic math | above |
| Generic attributes, `file` types, UTF-8 literals `u8`, newlines in interpolation holes, `>>>`, `ref` fields and `scoped`, auto-default structs, checked user-defined operators, pattern match `Span<char>` on string constants | |

### 🔑 Key Takeaway

C# 11 = **raw strings + required + list patterns + generic math**.

---

## 7. C# 12

### 🧭 In a Nutshell

C# 12 (.NET 8, LTS) delivered **primary constructors** for all classes and structs, **collection expressions**, type aliases for any type, and default values for lambda parameters.

### 🎯 Why Do We Need It?

C# 12 removed the last big pieces of repetitive code in service classes (constructor plumbing) and collection creation.

### 💻 Code: Simple First, Then Full

**Simple** - alias any type and default lambda parameters:

```csharp
using Point = (int X, int Y);                  // alias a tuple type

Point p = (3, 4);
Console.WriteLine(p.X + p.Y);                  // Output: 7

var add = (int a, int b = 10) => a + b;
Console.WriteLine(add(5));                     // Output: 15
```

**Full** - primary constructor + collection expression together:

```csharp
public class Cart(string owner)
{
    private readonly List<string> _items = [];
    public void Add(params string[] items) => _items.AddRange(items);
    public override string ToString() => $"{owner}: [{string.Join(", ", _items)}]";
}

var cart = new Cart("Ada");
cart.Add("pen", "book");
Console.WriteLine(cart);                       // Output: Ada: [pen, book]
int[] merged = [..new[] { 1, 2 }, 3];
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ Primary constructors for classes and structs | [01](01-Records-Init-Required-and-Primary-Constructors.md) |
| ⭐ Collection expressions and spread `..` | [06](06-Collection-Expressions-and-Raw-String-Literals.md) |
| Alias any type (`using X = (int, int);`), default lambda parameters, inline arrays, `ref readonly` parameters, `[Experimental]` attribute, interceptors (preview) | above |

### 🔑 Key Takeaway

C# 12 = **primary constructors + collection expressions**.

---

## 8. C# 13

### 🧭 In a Nutshell

C# 13 (.NET 9) is a smaller release: **`params` collections** (not just arrays), a dedicated **`System.Threading.Lock`** type, **partial properties**, the `\e` escape and more freedom for `ref struct`s.

### 🎯 Why Do We Need It?

C# 13 removed hidden allocations (`params Span<T>` needs no array), made locking faster and clearer, and let source generators implement properties, not just methods.

### 💻 Code: Simple First, Then Full

**Simple** - `params` collections:

```csharp
static int Sum(params ReadOnlySpan<int> values)   // no array allocated for the call
{
    int total = 0;
    foreach (var v in values) total += v;
    return total;
}
Console.WriteLine(Sum(1, 2, 3));               // Output: 6

static void Show(params List<string> names) => Console.WriteLine(names.Count);
Show("a", "b");                                // Output: 2
```

**Full** - the new `Lock`, partial properties and `\e`:

```csharp
public class Counter
{
    private readonly Lock _gate = new();       // System.Threading.Lock (.NET 9)
    private int _value;

    public void Increment()
    {
        lock (_gate) { _value++; }             // compiler uses _gate.EnterScope()
    }
    public int Value => _value;
}

// Partial property: declaration here, implementation (often generated) elsewhere
public partial class ViewModel
{
    public partial string Title { get; set; }
}
public partial class ViewModel
{
    private string _title = "";
    public partial string Title { get => _title; set => _title = value; }
}

Console.WriteLine("\e[1mBold\e[0m");          // \e = ESC (U+001B) for terminal colors
```

| Features (⭐ = must know) | Details |
|---|---|
| ⭐ `params` collections (`Span<T>`, `ReadOnlySpan<T>`, `List<T>`, `IEnumerable<T>`, ...) | above |
| ⭐ New `Lock` type with `lock` statement | [Locks](../05-Async-and-Multithreading/05-Locks-Semaphores-Interlocked-and-volatile.md) |
| Partial properties and indexers | above |
| `\e` escape, implicit index `^` in object initializers, `ref`/`unsafe` in iterators and async methods, `ref struct` can implement interfaces, `allows ref struct` generic anti-constraint, `[OverloadResolutionPriority]`, `field` keyword (preview) | |

### 🔑 Key Takeaway

C# 13 = **params collections + `Lock` + partial properties**.

---

## 9. After C# 13

### 🧭 In a Nutshell

C# 14 shipped with .NET 10 (November 2025, LTS). It's outside this note's scope (7 to 13), but it's worth knowing the headline features so you recognize them.

### 🎯 Why Do We Need It?

It shows where the language is going: fewer backing fields, more powerful extensions.

### 💻 Code: Simple First, Then Full

```csharp
// field keyword: access the auto-generated backing field
public string Name { get; set => field = value.Trim(); }

// null-conditional assignment
customer?.Address = newAddress;   // assigns only if customer is not null
```

| C# 14 headline features |
|---|
| Extension members (extension properties and static extension members), `field` keyword, null-conditional assignment `?.=`, implicit span conversions, `nameof` with unbound generics (`nameof(List<>)`), modifiers on simple lambda parameters, partial constructors and events, user-defined compound assignment operators |

### 🔑 Key Takeaway

Check the official "What's new in C#" page each November - one new version per year.

---

## Where It's Used in Real Projects

**1. Upgrading a service from .NET Core 3.1 to .NET 8** - typical modernization of one class:

```csharp
// .NET Core 3.1 / C# 8
namespace Shop.Services
{
    public class PriceService
    {
        private readonly ITaxProvider _tax;
        public PriceService(ITaxProvider tax) { _tax = tax; }

        public decimal Total(Order order)
        {
            switch (order.Type)
            {
                case OrderType.Retail: return order.Net * (1 + _tax.Rate);
                case OrderType.Wholesale: return order.Net;
                default: throw new ArgumentOutOfRangeException();
            }
        }
    }
}

// .NET 8 / C# 12
namespace Shop.Services;                                    // C# 10

public class PriceService(ITaxProvider tax)                 // C# 12
{
    public decimal Total(Order order) => order.Type switch   // C# 8
    {
        OrderType.Retail    => order.Net * (1 + tax.Rate),
        OrderType.Wholesale => order.Net,
        _ => throw new ArgumentOutOfRangeException(nameof(order))
    };
}
```

**2. Multi-targeting a library** - use newer syntax but keep old framework support:

```xml
<PropertyGroup>
  <TargetFrameworks>netstandard2.0;net8.0</TargetFrameworks>
  <LangVersion>12</LangVersion>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

Pure-syntax features compile for both targets; for `init`/`required` on `netstandard2.0`, add a polyfill package (for example `PolySharp`) or the attribute classes yourself.

---

## Which One Should I Use?

| Your target framework | Safe to use | Avoid / needs polyfill |
|---|---|---|
| .NET Framework 4.x | Everything up to C# 7.3 | Records, `init`, `required`, default interface methods, ranges |
| .NET Core 3.1 | Up to C# 8 | Records, `init`, top-level statements |
| .NET 6 (LTS) | Up to C# 10 | Raw strings, `required`, list patterns |
| .NET 8 (LTS) | Up to C# 12 | `params` spans, `Lock` |
| .NET 9 / 10 | Up to C# 13 / 14 | Preview features in production |

```mermaid
flowchart TD
    A[Want to use feature F] --> B{F's C# version <= project default?}
    B -- Yes --> C[Use it]
    B -- No --> D{Can you upgrade the target framework?}
    D -- Yes --> E[Upgrade TFM - best option]
    D -- No --> F{Is F pure syntax?}
    F -- Yes --> G[Raise LangVersion carefully]
    F -- No --> H[Polyfill if possible, else don't use]
```

---

## Common Mistakes

**Versions and frameworks**
- Setting `<LangVersion>latest</LangVersion>` on .NET Framework and expecting everything to work - runtime-dependent features fail.
- Using `preview` in production code; preview features can change or be removed.

```xml
<!-- ❌ production app -->
<LangVersion>preview</LangVersion>
<!-- ✅ leave unset; upgrade the TargetFramework instead -->
```

- Confusing the C# version with the .NET version in interviews ("C# 8 is .NET 8" - no, .NET 8 ships C# 12).

**Feature adoption**
- Rewriting an entire codebase to new syntax in one PR - huge diffs, hard reviews, merge conflicts. Use `.editorconfig` rules and modernize files as you touch them.
- Mixing styles randomly (some files file-scoped, some not). Agree on team conventions and enforce them with analyzers.

---

## Try It Yourself

**Exercise 1 (easy):** Match each feature to its C# version: records, switch expressions, tuples, raw string literals, primary constructors for classes, global usings, `params Span<T>`.

**Exercise 2 (medium):** Rewrite this C# 7.3 code using C# 12 features (file-scoped namespace, primary constructor, collection expression, switch expression, target-typed `new`):

```csharp
namespace Hr
{
    public class Payroll
    {
        private readonly List<string> _log;
        private readonly decimal _base;
        public Payroll(decimal baseSalary) { _base = baseSalary; _log = new List<string>(); }

        public decimal Bonus(string level)
        {
            switch (level)
            {
                case "senior": return _base * 0.2m;
                case "mid": return _base * 0.1m;
                default: return 0m;
            }
        }
    }
}
```

**Exercise 3 (easy):** A .NET Framework 4.8 project fails to compile `public record User(string Name);`. Why, and what are two options?

### Answers

**1:** Tuples → 7.0, switch expressions → 8, records → 9, global usings → 10, raw string literals → 11, primary constructors for classes → 12, `params Span<T>` → 13.

```csharp
// 2
namespace Hr;

public class Payroll(decimal baseSalary)
{
    private readonly List<string> _log = [];

    public decimal Bonus(string level) => level switch
    {
        "senior" => baseSalary * 0.2m,
        "mid"    => baseSalary * 0.1m,
        _        => 0m
    };
}
Console.WriteLine(new Payroll(1000m).Bonus("senior"));   // Output: 200.0
```

**3:** .NET Framework defaults to C# 7.3, and records are C# 9. Options: (a) migrate the project to modern .NET (best), or (b) set `<LangVersion>9</LangVersion>` or higher and add an `IsExternalInit` polyfill class (`namespace System.Runtime.CompilerServices { internal static class IsExternalInit { } }`).

---

## Interview Questions

### Q1. ⭐ Which C# version ships with each .NET version?

> **Answer:** .NET Core 3.x → C# 8, .NET 5 → 9, .NET 6 → 10, .NET 7 → 11, .NET 8 → 12, .NET 9 → 13, .NET 10 → 14. .NET Framework defaults to C# 7.3.

---

### Q2. ⭐ Name the headline features of C# 8, 9, 10, 11 and 12.

> **Answer:**

| Version | Headline features |
|---|---|
| 8 | Nullable reference types, switch expressions, ranges/indices, async streams, `using` declarations |
| 9 | Records, `init`, top-level statements, target-typed `new`, `and`/`or`/`not` patterns |
| 10 | Global usings, file-scoped namespaces, record structs, extended property patterns |
| 11 | Raw string literals, `required`, list patterns, generic math |
| 12 | Primary constructors, collection expressions, alias any type |

---

### Q3. Can you use C# 12 features in a .NET Framework project?

> **Answer:** Partly. Pure syntax features compile if you raise `LangVersion`. Features needing marker types (`init`, `required`) need polyfills. Features needing runtime support (default interface methods, static abstract interface members, ref fields) don't work. Microsoft only supports the default version, so upgrading the framework is the recommended path.

---

### Q4. What is generic math and which feature enables it?

> **Answer:** Writing one generic algorithm for all numeric types using interfaces like `INumber<T>`. It's enabled by C# 11 static abstract interface members (e.g. `T.Zero`, `operator +` on the interface) and .NET 7 library interfaces.

---

### Q5. What changed for `params` in C# 13?

> **Answer:** `params` can now be any supported collection type - `Span<T>`, `ReadOnlySpan<T>`, `List<T>`, `IEnumerable<T>` and other collection-expression-compatible types - not only arrays. `params ReadOnlySpan<T>` avoids allocating an array per call.

---

### Q6. What is the C# 13 `Lock` type and why use it?

> **Answer:** `System.Threading.Lock` (.NET 9) is a dedicated lock object. When you `lock` on it, the compiler uses its `EnterScope()` API instead of `Monitor`, which is faster and makes intent explicit. Use `private readonly Lock _gate = new();` instead of `private readonly object _gate = new();`.

---

### Q7. ⭐ What are indices and ranges?

> **Answer:** C# 8 syntax: `^n` means "n from the end" (`a[^1]` is the last item), and `a..b` is a range from `a` (inclusive) to `b` (exclusive), e.g. `arr[1..3]`, `arr[..2]`, `arr[^2..]`. Backed by the `System.Index` and `System.Range` types.

---

### Q8. What does `<LangVersion>` do and when should you set it?

> **Answer:** It sets the C# version the compiler accepts. Normally leave it unset so it matches the target framework. Set it explicitly only for multi-targeted libraries using polyfills or to pin a version; avoid `preview` in production.

---

Prev: [Collection Expressions and Raw String Literals](06-Collection-Expressions-and-Raw-String-Literals.md) · Up: [Modern CSharp](README.md)

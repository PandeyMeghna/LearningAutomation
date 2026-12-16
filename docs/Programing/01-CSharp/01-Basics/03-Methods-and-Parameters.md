---
tags: [csharp, basics, interview, methods, parameters]
---

# Methods and Parameters: ref, out, in, params, Optional, Named

> Everything in C# is **passed by value by default**, references included. `ref`, `out` and `in` switch a parameter to **pass by reference**. Most interview confusion comes from mixing up "reference type" with "passed by reference".

## Table of Contents

- [[#1. Pass by Value Is the Default]]
- [[#2. ref, out and in]]
- [[#3. ref Returns and ref Locals]]
- [[#4. params]]
- [[#5. Optional and Named Arguments]]
- [[#6. Overload Resolution Rules]]
- [[#7. Method Design for Senior Engineers]]
- [[#8. Interview Questions]]
- [[#9. Key Takeaways and Cheat Sheet]]

---

## 1. Pass by Value Is the Default

```text
                 Passed BY VALUE (default)              Passed BY REFERENCE (ref/out/in)
Value type       copy of the data                       alias to the caller's variable
Reference type   copy of the REFERENCE (same object)    alias to the caller's variable (can repoint it)
```

```csharp
void Mutate(List<int> list)            => list.Add(42);                 // changes the SHARED object
void Reassign(List<int> list)          => list = new List<int> { 99 };  // changes only the local copy of the reference
void ReassignRef(ref List<int> list)   => list = new List<int> { 99 };  // changes the CALLER's variable

var numbers = new List<int> { 1 };
Mutate(numbers);          // numbers = [1, 42]
Reassign(numbers);        // numbers = [1, 42]   (unchanged!)
ReassignRef(ref numbers); // numbers = [99]
```

**What happens in `Reassign`, step by step:**

```text
Caller:  numbers ──► [List object A]
Call:    list (copy) ──► [List object A]     both point to A
Inside:  list ──► [List object B]            only the copy is repointed
Return:  numbers ──► [List object A]         the caller is unaffected
```

> 🧠 **Memory Tip:** "**A reference type passed by value gives the method a copy of the address.** The method can change the house, but not which house the caller has."

---

## 2. ref, out and in

### Comparison

| | `ref` | `out` | `in` | `ref readonly` (C# 12) |
|---|---|---|---|---|
| Caller must initialize | ✅ Yes | ❌ No | ✅ Yes | ✅ Yes |
| Callee must assign | ❌ No | ✅ **Yes**, before every return | ❌ Can't assign | ❌ Can't assign |
| Callee can read | ✅ | ❌ Not before assigning | ✅ | ✅ |
| Keyword at the call site | Required: `ref x` | Required: `out x` | **Optional**: `x` or `in x` | `ref`/`in` expected (warning otherwise) |
| Accepts literals/temporaries | ❌ | ❌ | ✅ (the compiler creates a temp) | ⚠️ Warning |
| Typical use | Swap; modify the caller's variable | `TryParse`-style extra outputs | Pass a **large struct** without copying | APIs that need a real variable, not a temp |

### `ref`: two-way

```csharp
static void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);

int x = 1, y = 2;
Swap(ref x, ref y);   // x = 2, y = 1
```

### `out`: an extra return value (the Try pattern)

```csharp
public bool TryGetCustomer(int id, [NotNullWhen(true)] out Customer? customer)
{
    customer = _cache.GetValueOrDefault(id);
    return customer is not null;
}

if (TryGetCustomer(42, out var c))   // inline declaration (C# 7)
    Console.WriteLine(c.Name);       // no null warning, thanks to [NotNullWhen(true)]

_ = int.TryParse("123", out _);      // discard when you don't need the value
```

### `in`: read-only by reference, for large structs

```csharp
public readonly struct Matrix4x4Data            // 64 bytes
{
    public readonly double M11, M12, /* … */ M44;
    public double Determinant() { /* … */ return 0; }
}

static double Analyze(in Matrix4x4Data m)       // passes an 8-byte pointer, not 64 bytes of data
    => m.Determinant();
```

> ⚠️ **Trap: defensive copies.** If the struct is **not** `readonly`, the compiler can't know whether `m.Determinant()` changes `m`. To guarantee `in` semantics, it **silently copies the struct** before every member call, which removes the benefit. ✅ Rule: **use `in` only with `readonly struct`** (or `readonly` members).

> 💡 Don't use `in` for small types (`int`, `DateTime`, `Guid`). Passing an 8-byte pointer plus an indirection is no cheaper than copying ≤16 bytes, and can be slower.

### Restrictions (asked in interviews)

| Not allowed | Why |
|---|---|
| `ref`/`out`/`in` parameters in `async` methods | The method's locals move into a heap state machine, and a ref to the caller's stack can't outlive it |
| `ref`/`out`/`in` parameters in iterators (`yield`) | Same reason: the state machine lives on the heap |
| Capturing `ref`/`out`/`in` parameters in lambdas | A closure may outlive the stack frame (CS1628) |
| Overloads that differ **only** by `ref` vs `out` vs `in` | Same signature in IL (CS0663). By-value vs `ref` **is** allowed |
| Properties as `ref`/`out` arguments | A property is a method call, not a storage location (CS0206) |

---

## 3. ref Returns and ref Locals

Returns a **reference to storage**, not a copy. High-performance code uses it to change elements in place.

```csharp
static ref int FindMax(int[] values)
{
    int idx = 0;
    for (int i = 1; i < values.Length; i++)
        if (values[i] > values[idx]) idx = i;
    return ref values[idx];             // a reference INTO the array
}

int[] data = { 4, 9, 2 };
ref int max = ref FindMax(data);
max = 0;                                // data is now { 4, 0, 2 }
```

- ❌ You can't `return ref` a local variable (CS8168), because the stack frame disappears.
- ✅ The compiler's **ref-safety rules** guarantee that a reference never outlives what it points to.
- Used widely in `Span<T>`, `CollectionsMarshal.GetValueRefOrAddDefault`, and game and high-performance libraries.

```csharp
// Real-world: update a dictionary value in place with ONE hash lookup
ref int count = ref CollectionsMarshal.GetValueRefOrAddDefault(wordCounts, word, out _);
count++;
```

---

## 4. params

```csharp
static int Sum(params int[] numbers) => numbers.Sum();

Sum();                 // numbers = empty array
Sum(1, 2, 3);          // the compiler builds new int[] { 1, 2, 3 }
Sum(new[] { 1, 2 });   // the array is passed as is
```

| Rule | Detail |
|---|---|
| Must be the **last** parameter | `void Log(string msg, params object[] args)` |
| Only **one** `params` per method | |
| Array allocation | Each call with loose arguments allocates an array (⚠️ in hot paths) |
| C# 13 **params collections** | `params ReadOnlySpan<T>`, `params IEnumerable<T>`, `params List<T>`, … `ReadOnlySpan<T>` can live on the stack, so there's no allocation |

```csharp
static int SumFast(params ReadOnlySpan<int> numbers)   // C# 13
{
    int total = 0;
    foreach (var n in numbers) total += n;
    return total;
}
```

### `null` traps with `params object[]`

```csharp
static void Show(params object?[]? items) => Console.WriteLine(items is null ? "null array" : items.Length);

Show(null);             // "null array"   ⚠️ null is converted to object[] itself
Show(null, null);       // 2
Show((object?)null);    // 1              the cast forces "one null element"
```

> 💡 **Insight:** the BCL adds non-`params` overloads for 1, 2 and 3 arguments (for example `string.Concat`, `Task.WhenAll`) precisely to avoid the array allocation. The same technique is useful in your own hot APIs.

---

## 5. Optional and Named Arguments

### Optional parameters

```csharp
public Task<Report> GenerateAsync(
    DateOnly from,
    DateOnly to,
    bool includeDrafts = false,
    int pageSize = 100,
    CancellationToken ct = default)
```

- Defaults must be **compile-time constants**, `default(T)`, or `new S()` for a struct.
- Optional parameters must come **after** all required ones.
- ⭐ **The default value is copied into the CALLER's IL at compile time.**

### Versioning trap (a senior favourite)

```text
Library v1:   void Send(int retries = 3)
App compiled against v1  →  IL at the call site: Send(3)

Library v2:   void Send(int retries = 5)      (DLL replaced, app NOT recompiled)
App still calls Send(3)  ⚠️   the new default is ignored until the app is recompiled
```

Also: **adding** an optional parameter to an existing public method changes its signature, so already-compiled callers fail with `MissingMethodException`. That's a **binary breaking change**. ✅ For public libraries, **add an overload** instead.

### Optional parameters + interfaces: the static type wins

```csharp
interface ILogger            { void Log(string msg = "from interface"); }
class FileLogger : ILogger   { public void Log(string msg = "from class") => Console.WriteLine(msg); }

ILogger a = new FileLogger();
FileLogger b = new FileLogger();
a.Log();   // "from interface"   ⚠️ the default comes from the STATIC type
b.Log();   // "from class"
```

### Named arguments

```csharp
// ❌ What do true and false mean?
await GenerateAsync(from, to, true, 50);

// ✅ Self-documenting, and you can skip optional parameters
await GenerateAsync(from, to, includeDrafts: true, pageSize: 50);
await GenerateAsync(to: end, from: start);                 // any order
await GenerateAsync(from, to, pageSize: 20, ct: token);    // skip includeDrafts
```

- C# 7.2: named arguments can come **before** positional ones if they're in the correct position.
- ⚠️ Renaming a parameter in a public API is a **source-breaking change** for callers that use named arguments.

---

## 6. Overload Resolution Rules

The compiler picks the **most specific applicable** method at **compile time**.

```csharp
void M(int x)                      => Console.WriteLine("int");
void M(int x, int y = 0)           => Console.WriteLine("int, optional");
void M(params int[] xs)            => Console.WriteLine("params");
void M(long x)                     => Console.WriteLine("long");
void M(double x)                   => Console.WriteLine("double");

M(1);        // "int": an exact match without optional/params filling beats everything
M(1, 2);     // "int, optional"
M(1, 2, 3);  // "params": only the expanded params form applies
M(1L);       // "long"
```

If `M(int)` didn't exist, `M(1)` would pick **`long`** over `double`. An `int` converts implicitly to both, but `long` also converts implicitly to `double` (not the reverse), so `long` is the more specific target.

```text
Resolution order (simplified):
1. Collect applicable candidates (argument count and implicit conversions).
2. Prefer better conversions (identity > numeric widening to a "closer" type > to object).
3. Tie-breakers: non-generic over generic, normal form over expanded params,
   no optional filling over optional filling, more specific parameter types.
4. Still a tie → CS0121 ambiguous call.
```

> ⚠️ Overloads are chosen from **static** types and don't take the runtime type into account. `object o = "hi"; Print(o);` calls `Print(object)` even if `Print(string)` exists. Virtual methods give runtime dispatch; overloads don't.

---

## 7. Method Design for Senior Engineers

| Guideline | Example |
|---|---|
| **Validate at the boundary** with throw helpers | `ArgumentNullException.ThrowIfNull(order);` `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(qty);` (.NET 8) |
| Avoid **boolean parameters** in public APIs | `Export(Format.Csv)` instead of `Export(true)` |
| More than 4–5 parameters → use a **parameter object** | `Search(SearchCriteria criteria)` (a record with `init` properties) |
| `CancellationToken` goes **last**, `= default` | `Task<T> GetAsync(int id, CancellationToken ct = default)` |
| Prefer **tuples or result types** over multiple `out` params | `(bool ok, Customer? c)` or `Result<Customer>`; `out` is fine for the classic Try pattern |
| Async methods can't use `out` | Return a tuple or record |
| Public libraries: **overloads over optional params** | Avoids binary breaking changes |
| Hot path with large structs | `readonly struct` + `in` / `ref readonly` |
| Hot path with variable arguments | Fixed-arity overloads or `params ReadOnlySpan<T>` |
| Use expression-bodied members for one-liners | `public decimal Total => Items.Sum(i => i.Price);` |
| Mark helpers that don't capture state as `static` local functions | Prevents accidental captures and closure allocations |

### Before vs after

```csharp
// ❌ Hard to read, error-prone, impossible to extend
public List<Order> Find(string c, DateTime? f, DateTime? t, bool p, bool d, int s, int n) { … }

// ✅ Intention-revealing
public sealed record OrderSearch(string? Customer = null, DateRange? Period = null,
                                 OrderState State = OrderState.Any, int Page = 1, int PageSize = 50);

public Task<PagedResult<OrderDto>> FindAsync(OrderSearch search, CancellationToken ct = default);
```

---

## 8. Interview Questions

### 🟢 Beginner

**Q1. What's the difference between `ref` and `out`?**
A `ref` argument must be initialized by the caller, and the method may read and change it. An `out` argument needn't be initialized, and the method **must** assign it before returning. `out` means "an extra output", `ref` means "two-way".

**Q2. Are objects passed by reference in C#?**
No. **References are passed by value.** The method gets a copy of the reference, so it can change the object but can't repoint the caller's variable unless the parameter is `ref`.

**Q3. What are the rules for `params`?**
It must be the last parameter, only one is allowed, and the caller can pass zero or more arguments or an array. C# 13 also allows span and collection types.

### 🟡 Intermediate

**Q4. When would you use `in`?**
For large `readonly struct` values passed often in performance-critical code, to avoid copying. It isn't worth it for small types, and with non-readonly structs it causes defensive copies.

**Q5. Why can't async methods have `ref` or `out` parameters?**
Async methods are rewritten into state machines whose locals live on the heap and continue after the caller's frame has returned. A reference to the caller's stack variable could dangle. Return a tuple instead.

**Q6. Can you overload methods that differ only by `ref` and `out`?**
No (CS0663). They have the same IL signature, because both are managed pointers. You **can** overload by-value against `ref`.

### 🔴 Advanced

**Q7. Explain the versioning problem with optional parameters.**
Default values are compiled into the caller's IL. Changing the default in a library has no effect until callers recompile, and adding an optional parameter breaks already-compiled callers (`MissingMethodException`). Public APIs should use overloads.

**Q8. An interface and its implementation declare different default values. Which one is used?**
The one on the **static (compile-time) type** of the reference used for the call. Defaults are resolved at compile time, not through virtual dispatch.

**Q9. What is a defensive copy and how do you avoid it?**
When a non-readonly struct is accessed through a read-only reference (an `in` parameter or a `readonly` field), the compiler copies it before calling members that might change it. Avoid it by declaring the struct `readonly` or marking members `readonly`.

### 🟣 Expert / Scenario

**Q10. Scenario: profiling shows a logging method `Log(string format, params object[] args)` is the top allocator in a high-throughput API. How do you fix it?**
Every call allocates an `object[]` and boxes value-type arguments, even when the log level is disabled. Fixes:
- Check `logger.IsEnabled(level)` first.
- Use the **`[LoggerMessage]` source generator** (strongly typed, no boxing, cached templates).
- Add fixed-arity generic overloads `Log<T1,T2>(…)`, or use `params ReadOnlySpan<object?>` (C# 13).

**Q11. Design a `TryXxx` API correctly for nullable analysis.**
`bool TryGet(int id, [NotNullWhen(true)] out T? value)`. Always assign `value` (`default` on failure), never throw for an expected failure, and pair it with a throwing `Get` for callers who expect success.

**Q12. When would you use `ref` returns in production?**
To change elements of large struct arrays or buffers in place without copying them: game loops, parsers, high-performance caches (`CollectionsMarshal.GetValueRefOrAddDefault`, which does one hash lookup instead of two). It's rarely needed in business code. Readability comes first.

---

## 9. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- **Everything is passed by value by default.** For reference types, the value passed is the reference.
- `ref` = two-way, `out` = must assign, `in` = read-only reference (only with `readonly struct`).
- `params` allocates an array per call; C# 13 `params ReadOnlySpan<T>` avoids that.
- **Optional defaults are baked into the caller** at compile time, so use overloads in public libraries.
- Overload resolution is **compile-time** and uses **static types**.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| Reference type vs passing by reference | What's stored vs how the argument is passed |
| `ref` vs `out` | Caller initializes, two-way vs callee must assign, output only |
| `in` vs `ref readonly` | Both read-only references; `in` accepts temporaries, `ref readonly` expects a variable |
| Optional parameters vs overloads | Value baked into the caller vs real separate methods (binary compatible) |
| Overloading vs overriding | Compile-time choice by signature vs runtime virtual dispatch |

### ⚡ Quick revision cheat sheet

```text
Default = by value (a reference type → copy of the reference)
Mutate the object ✅ visible to the caller | reassign the parameter ❌ not visible (unless ref)
ref: init before, read/write | out: must assign, inline out var, out _ | in: readonly, use with readonly struct
No ref/out/in in async, iterators or lambdas (captured); no overload by ref vs out only
ref return: return ref arr[i]; never ref to a local
params: last, single, allocates; C# 13 params ReadOnlySpan<T>
Show(null) with params object[] → the array is null
Optional: constants only, after required, baked into the caller → public API: use overloads
Interface default vs class default → the static type wins
Named args: readability, skip optionals; renaming a parameter = source-breaking
M(1) picks M(int) > M(int, y = 0) > M(params int[]); int → long preferred over int → double
CancellationToken last; >4 params → parameter object; ThrowIfNull at the boundary
```

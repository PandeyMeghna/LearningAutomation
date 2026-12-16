---
tags: [csharp, basics, interview, control-flow, loops]
---

# Control Flow, Loops, and for vs foreach

> Control flow looks trivial, but senior interviews test what the compiler **lowers it into**: enumerators, `try/finally`, closures, jump tables. They also test the bugs that hide there.

## Table of Contents

- [[#1. Branching with if and switch]]
- [[#2. The Four Loops]]
- [[#3. How foreach Really Works]]
- [[#4. for vs foreach]]
- [[#5. Closures in Loops]]
- [[#6. Modifying Collections While Looping]]
- [[#7. Writing Clean Control Flow]]
- [[#8. Interview Questions]]
- [[#9. Key Takeaways and Cheat Sheet]]

---

## 1. Branching with if and switch

### `if` / `else`

- The condition **must be `bool`**. Unlike C, `if (count)` doesn't compile, which removes a whole class of bugs.
- `if (x = 5)` fails to compile for the same reason. The accidental-assignment bug is impossible.

### `switch` statement

```csharp
switch (status)
{
    case OrderStatus.New:
    case OrderStatus.Pending:              // stacked labels share one body ✅
        Queue(order);
        break;

    case OrderStatus.Shipped when order.IsInternational:   // case guard (C# 7)
        NotifyCustoms(order);
        NotifyCustomer(order);
        break;

    case OrderStatus.Shipped:
        NotifyCustomer(order);
        break;

    default:
        throw new ArgumentOutOfRangeException(nameof(status), status, "Unknown status");
}

// Explicit "fall-through" with goto case: the only way to continue into another section
switch (level)
{
    case 2:
        GrantAdmin();
        goto case 1;
    case 1:
        GrantUser();
        break;
}
```

| Rule | Why |
|---|---|
| ⭐ **No implicit fall-through.** Every non-empty section must end with `break`, `return`, `throw`, `goto` or `continue` | Prevents the classic C bug of a forgotten `break` (CS0163) |
| Case labels must be **constants** or **patterns** | Lets the compiler build efficient lookups |
| `default` can appear anywhere | It's evaluated last regardless of position |

### How the compiler implements `switch`

```text
Dense int / enum cases  ──► IL "switch" jump table: O(1)
Sparse ints             ──► binary search over the ranges
Strings (many cases)    ──► compute the string hash, jump, then confirm with string equality
Patterns / when guards  ──► sequential tests in source order (order matters!)
```

### `switch` expression (C# 8) for value-returning decisions

```csharp
decimal shipping = order switch
{
    { Total: >= 500 }                    => 0m,
    { Country: "IN", Weight: < 2 }       => 49m,
    { Country: "IN" }                    => 99m,
    _                                    => 499m       // discard arm. Without it: warning CS8509 + SwitchExpressionException at runtime
};
```

> 💡 Prefer the switch **expression** when every branch produces a value: it's exhaustive, has no `break` noise and works as a single expression. Patterns are covered in [Modern C#](../07-Modern-CSharp/README.md).

---

## 2. The Four Loops

| Loop | Checks the condition | Runs at least once? | Best for |
|---|---|---|---|
| `for` | Before each iteration | No | You need the **index**, step size or reverse order |
| `while` | Before each iteration | No | Unknown count, e.g. reading a stream or polling |
| `do … while` | **After** each iteration | ✅ Yes | Retry or menu loops: "try once, then decide" |
| `foreach` | Calls `MoveNext()` before each iteration | No | Reading every element of a sequence |

```csharp
for (int i = 0; i < items.Length; i++) { }          // index-based
while (reader.Read()) { }                            // condition-driven
do { attempt++; } while (!TryConnect() && attempt < 3);
foreach (var item in items) { }                      // sequence-driven
await foreach (var evt in stream.ReadAllAsync(ct)) { }  // async streams (IAsyncEnumerable<T>)
```

### Jump statements

| Statement | Effect |
|---|---|
| `break` | Exits the **innermost** loop or switch |
| `continue` | Skips to the next iteration of the innermost loop |
| `return` | Exits the method (runs `finally` blocks first) |
| `goto label` | Jumps to a label. Legitimate only for breaking out of nested loops, and even then prefer a method with `return` |
| `throw` | Exits through exception handling |

> ⚠️ C# has **no labeled `break`** (unlike Java). To exit nested loops, extract the loops into a method and `return`, or use a flag. `goto` works but is rarely acceptable in code review.

---

## 3. How foreach Really Works

`foreach` is **syntactic sugar**. The compiler rewrites it into one of these shapes.

### Over a `List<T>` (pattern-based, struct enumerator)

```csharp
foreach (var x in list) { Console.WriteLine(x); }
```

```csharp
// What the compiler generates (simplified)
List<int>.Enumerator e = list.GetEnumerator();   // a STRUCT, so no heap allocation
try
{
    while (e.MoveNext())
    {
        int x = e.Current;                        // a fresh variable per iteration (C# 5+)
        Console.WriteLine(x);
    }
}
finally
{
    e.Dispose();                                  // always runs, even on break, return or exception
}
```

### Over an array (no enumerator at all)

```csharp
foreach (var x in array) { }
// becomes:
for (int i = 0; i < array.Length; i++) { var x = array[i]; }
```

### Execution flow

```text
GetEnumerator() ──► MoveNext()? ──yes──► Current ──► body ──┐
                       │  ▲                                 │
                       │  └─────────────────────────────────┘
                       no
                       ▼
                  Dispose() (finally) ──► exit
```

> ⭐ **Important: duck typing.** `foreach` doesn't need `IEnumerable`. Any type with a public `GetEnumerator()` method that returns something with `MoveNext()` and `Current` works. That's how `List<T>` and `Span<T>` avoid boxing their struct enumerators.

> ⚠️ **Hidden allocation:** if you loop through the **interface** (`IEnumerable<int> seq = list; foreach (var x in seq)`), the compiler must call `IEnumerable<T>.GetEnumerator()`, which **boxes** the struct enumerator on the heap. In hot paths, loop over the concrete type.

> ⚠️ `foreach` over a `null` collection throws `NullReferenceException`. Return **empty collections, never null**, from your APIs (`Array.Empty<T>()`, `[]`).

---

## 4. for vs foreach

| Aspect | `for` | `foreach` |
|---|---|---|
| Needs an index | ✅ Built in | ❌ Track one yourself, or use `Select((x, i) => …)` |
| Works on | Indexable types (arrays, `List<T>`, `Span<T>`) | Anything enumerable: `IEnumerable`, LINQ, generators, `HashSet`, `Dictionary` |
| Modify the collection during the loop | ✅ Possible (carefully, e.g. iterating backward) | ❌ `InvalidOperationException` for most collections |
| Assign to the loop variable | ✅ | ❌ It's read-only (CS1656) |
| Off-by-one bugs | Possible | Impossible |
| Performance on arrays | Same: the JIT turns both into the same loop | Same |
| Performance on `List<T>` | Slightly faster in tight loops (no enumerator version check) | Near-equal in modern .NET |
| Performance on `IEnumerable<T>` | N/A | Interface dispatch plus enumerator allocation |
| Readability | Lower | ⭐ Higher: states intent |

### Bounds-check elimination

```csharp
for (int i = 0; i < arr.Length; i++) sum += arr[i];   // ✅ JIT recognizes this pattern and removes the bounds checks
```

> 💡 **Insight:** in modern .NET the real performance difference is **concrete type vs interface** and **allocation**, not `for` vs `foreach`. For hot paths over contiguous memory, use `Span<T>`: `foreach (ref readonly var x in span)` has no allocation, no copying and no bounds-check overhead.

> 🧠 **Memory Tip:** "**foreach to read, for to write.**" Use `for` when you need the index or need to change the collection. Use `foreach` for everything else.

### `List<T>.ForEach` is not a loop keyword

```csharp
list.ForEach(x => Console.WriteLine(x));   // a method that takes a delegate
```

- You can't `break` or `continue` (only `return` from the lambda, which acts like `continue`).
- `await` inside it creates an **async void** lambda: fire-and-forget, exceptions are lost. ⚠️ Never do this.

---

## 5. Closures in Loops

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
    actions.Add(() => Console.Write(i));
foreach (var a in actions) a();            // prints 333  ⚠️

actions.Clear();
foreach (var n in new[] { 0, 1, 2 })
    actions.Add(() => Console.Write(n));
foreach (var a in actions) a();            // prints 012 ✅
```

**Why the difference:**

```text
for:      ONE variable i, declared once for the whole loop
          all 3 lambdas capture the SAME variable → it reads 3 after the loop ends

foreach:  (since C# 5) a NEW variable n per iteration
          each lambda captures its own copy → 0, 1, 2
```

**Fix for `for`:** copy the value into a local inside the loop body.

```csharp
for (int i = 0; i < 3; i++)
{
    int copy = i;
    actions.Add(() => Console.Write(copy));   // 012
}
```

> 🔥 **Real-world scenario:** `for (int i = 0; i < 10; i++) tasks.Add(Task.Run(() => Process(items[i])));` throws `ArgumentOutOfRangeException` intermittently. Some tasks start after the loop has finished, when `i == 10`. The bug is timing-dependent, which makes it hard to reproduce.

---

## 6. Modifying Collections While Looping

```csharp
var list = new List<int> { 1, 2, 3, 4 };
foreach (var x in list)
    if (x % 2 == 0) list.Remove(x);   // 💥 InvalidOperationException: Collection was modified
```

**Why:** `List<T>` keeps a `_version` counter that every mutation increments. The enumerator stores the version at creation and compares it on each `MoveNext()`.

### Correct alternatives

```csharp
list.RemoveAll(x => x % 2 == 0);                 // ✅ best: one O(n) pass

for (int i = list.Count - 1; i >= 0; i--)        // ✅ iterate BACKWARD so removals don't shift unvisited items
    if (list[i] % 2 == 0) list.RemoveAt(i);

foreach (var x in list.ToList())                 // ✅ iterate over a copy (allocates)
    if (x % 2 == 0) list.Remove(x);
```

> ⚠️ **Forward `for` with `RemoveAt` skips elements.** After removing index `i`, the next item shifts down into slot `i`, and `i++` then jumps over it.

> 💡 **Insight:** since .NET Core 3.0, `Dictionary<TKey,TValue>.Remove` and `Clear` **don't** invalidate an active enumerator, so removing entries during a `foreach` over a dictionary is allowed. Adding entries still throws. Arrays have no version check: you can overwrite elements while looping over them.

> ⚠️ **Thread safety:** none of these are thread-safe. Use `ConcurrentDictionary<TKey,TValue>` (its enumerator is safe while other threads write, but it is **not** a snapshot) or a lock. See [Concurrent collections](../04-Collections-and-Generics/README.md).

---

## 7. Writing Clean Control Flow

### Guard clauses instead of nesting

```csharp
// ❌ Arrow code
public decimal Calculate(Order? order)
{
    if (order != null)
    {
        if (order.Items.Count > 0)
        {
            if (!order.IsCancelled)
            {
                return order.Items.Sum(i => i.Price);
            }
        }
    }
    return 0;
}

// ✅ Guard clauses: fail fast, happy path left-aligned
public decimal Calculate(Order? order)
{
    ArgumentNullException.ThrowIfNull(order);
    if (order.IsCancelled || order.Items.Count == 0) return 0;

    return order.Items.Sum(i => i.Price);
}
```

### Senior-level guidelines

| Smell | Better |
|---|---|
| A long `if/else if` chain on a type or enum | `switch` expression, polymorphism or a strategy dictionary |
| A loop that builds a filtered list | LINQ `Where`/`Select` (readability) or a plain loop (hot path) |
| A flag variable to exit nested loops | Extract a method and `return` |
| `while (true)` with no exit strategy | Add a `CancellationToken`, a timeout or a max-attempt count |
| Exceptions used for normal flow (e.g. `int.Parse` in `try`) | The `TryXxx` pattern |
| Long-running loops in request handlers | Pagination, batching, `IAsyncEnumerable`, background jobs |

> 🔥 **Production scenario:** a polling loop `while (true) { Check(); Thread.Sleep(1000); }` inside an ASP.NET Core app blocked a thread-pool thread forever and ignored shutdown. The fix:
> ```csharp
> protected override async Task ExecuteAsync(CancellationToken stoppingToken)
> {
>     using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
>     while (await timer.WaitForNextTickAsync(stoppingToken))
>         await CheckAsync(stoppingToken);
> }
> ```
> It doesn't block, it stops cleanly on shutdown and it doesn't drift. See [Background Services](../../02-DotNet-and-ASP-NET-Core/06-Background-Services/README.md).

---

## 8. Interview Questions

### 🟢 Beginner

**Q1. What's the difference between `while` and `do-while`?**
`do-while` checks the condition **after** the body, so the body always runs at least once. `while` may run zero times.

**Q2. Does C# `switch` allow fall-through?**
Not implicitly. Every non-empty case must end with a jump statement. You can stack empty labels, or explicitly `goto case X`.

**Q3. Can you change the loop variable in `foreach`?**
No, it's read-only (CS1656). If it's a reference type you can still change the object's **members**. If it's a struct you can't change its fields either (CS1654).

### 🟡 Intermediate

**Q4. Which is faster, `for` or `foreach`?**
On arrays they compile to the same loop. On `List<T>`, `for` is marginally faster in tight loops. Through `IEnumerable<T>`, `foreach` pays for interface calls and allocates a boxed enumerator. Choose `foreach` for readability and measure (BenchmarkDotNet) before optimizing.

**Q5. Why do you get "Collection was modified" and how do you fix it?**
The enumerator compares the list's version counter on each `MoveNext`. Fix it with `RemoveAll`, a backward `for` loop or a loop over a copy. For concurrent access, use concurrent collections.

**Q6. Does `foreach` require `IEnumerable`?**
No. It's pattern-based: any type with a public `GetEnumerator()` method that returns something with `MoveNext()` and `Current` works. Extension `GetEnumerator` methods are also supported (C# 9).

### 🔴 Advanced

**Q7. Explain the output of closures captured in a `for` loop vs a `foreach` loop.**
`for` declares a single variable that every lambda captures, so they all see its final value. Since C# 5, `foreach` creates a new variable per iteration. Under the hood, captured variables are hoisted into a compiler-generated "display class" on the heap.

**Q8. What does `foreach` compile to, and why does it use `try/finally`?**
`GetEnumerator`, then a `MoveNext`/`Current` loop, then `Dispose` in `finally`. Enumerators may hold resources: iterator methods with `using` blocks, database readers, locks. `finally` guarantees cleanup on `break`, `return` or an exception.

**Q9. How does the compiler optimize a `switch` on strings?**
With few cases it compares the strings one after another. With many cases it computes a hash of the input, jumps to a bucket and confirms with a string equality check. That's close to O(1).

### 🟣 Expert / Scenario

**Q10. Scenario: a nightly job loops over 2 million rows loaded with `ToList()` and runs out of memory. How do you redesign it?**
Stream the rows instead of materializing them: use `IAsyncEnumerable` / `AsAsyncEnumerable()` with `await foreach`, or keyset pagination in batches of 1–5K. Process and commit each batch, pass a `CancellationToken`, record a checkpoint so the job can resume, and keep memory flat with no tracking (`AsNoTracking`).

**Q11. A teammate wrote `items.ForEach(async x => await SendAsync(x));`. What's wrong?**
`List<T>.ForEach` takes an `Action<T>`, so the lambda becomes `async void`. Nothing awaits it, exceptions crash the process or get lost, and all the sends run concurrently without limit. Use `foreach` + `await` (sequential), `Task.WhenAll` (concurrent), or `Parallel.ForEachAsync` with `MaxDegreeOfParallelism` (bounded).

**Q12. How would you replace a 15-branch `if/else` on payment types?**
For data mapping, use a `switch` expression. For behaviour, use the **Strategy pattern**: `IPaymentHandler` implementations resolved from DI, keyed by type (keyed services in .NET 8). That gives the Open/Closed principle: a new payment type is a new class, not another edited branch.

---

## 9. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- `foreach` is lowered to `GetEnumerator` / `MoveNext` / `Current` / `Dispose` in `finally`. Arrays get a plain `for` loop.
- `for` vs `foreach` performance is mostly a **myth**. Interface enumeration and allocation are what actually cost you.
- **`for` shares a single variable; `foreach` gets a new one per iteration** (C# 5+). This drives the closure behaviour.
- Never change a `List<T>` during `foreach`. Use `RemoveAll` or iterate backward.
- Prefer guard clauses, `switch` expressions and strategies over deep nesting.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `break` vs `continue` | Leave the loop vs skip to the next iteration |
| `switch` statement vs expression | Runs statements, no value vs returns a value, exhaustive, uses `_` |
| `foreach` vs `List<T>.ForEach` | Language loop vs delegate method (no `break`, async void danger) |
| `foreach` vs `await foreach` | `IEnumerable<T>` vs `IAsyncEnumerable<T>` |
| Remove during foreach: `List` vs `Dictionary` | Throws vs allowed for Remove (.NET Core 3.0+) |

### ⚡ Quick revision cheat sheet

```text
if needs bool; switch: no fall-through, goto case X, case ... when guard
switch on string → hash jump; patterns evaluated in order
do-while runs ≥ 1 time; no labeled break in C#
foreach = GetEnumerator + while(MoveNext) + Current + finally Dispose
foreach over array → for loop; over List<T> → struct enumerator (no alloc)
foreach over IEnumerable<T> → boxed enumerator (alloc)
for shares 1 variable → closures print the last value; foreach = new var per iteration
Modify List during foreach → InvalidOperationException; use RemoveAll / backward for
Dictionary.Remove during foreach OK (.NET Core 3.0+)
List.ForEach(async …) = async void ⚠️
Hot path → Span<T>; long loops → CancellationToken
```

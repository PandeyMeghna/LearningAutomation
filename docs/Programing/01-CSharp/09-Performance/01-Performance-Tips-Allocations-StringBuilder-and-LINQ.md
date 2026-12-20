# Performance Tips: Allocations, StringBuilder and LINQ Cost

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Measure Before You Optimize](#1-measure-before-you-optimize)
- [2. Avoid Unnecessary Allocations](#2-avoid-unnecessary-allocations)
- [3. Avoid Boxing and Unboxing](#3-avoid-boxing-and-unboxing)
- [4. StringBuilder for Concatenation in Loops](#4-stringbuilder-for-concatenation-in-loops)
- [5. LINQ Cost](#5-linq-cost)
- [6. for vs foreach](#6-for-vs-foreach)
- [7. Select Only the Fields You Need](#7-select-only-the-fields-you-need)
- [8. Cache Expensive Results](#8-cache-expensive-results)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Most slow C# code is not slow because of the language - it's slow because it does **more work than needed**: it creates millions of short-lived objects that keep the garbage collector busy, copies strings again and again, wraps numbers in objects (boxing), runs a LINQ chain three times by accident, loads 40 database columns to show 2, or recalculates the same expensive result on every request. This note covers the everyday techniques that remove that wasted work: reducing **allocations** (memory requests on the heap), avoiding **boxing**, using **`StringBuilder`** correctly, understanding the real **cost of LINQ**, the truth about **`for` vs `foreach`**, **projecting** only required fields, and **caching**. Each tip explains *when* it matters, because optimizing code that isn't a bottleneck just makes it harder to read.

> **Remember:** **Measure first.** Then: fewer allocations, no boxing, `StringBuilder` in loops, LINQ outside hot paths, select only what you need, cache what's expensive and reused.

**Before you read this:** [Stack vs Heap and Garbage Collection](../03-Types-and-Memory/02-Stack-vs-Heap-and-Garbage-Collection.md), [Boxing and Unboxing](../03-Types-and-Memory/03-Boxing-and-Unboxing.md), [Strings and StringBuilder](../01-Basics/06-Strings-and-StringBuilder.md), and basic LINQ ([04-Data-Access/02-LINQ](../../04-Data-Access/02-LINQ/README.md)).

```mermaid
flowchart LR
    A[Slow code?] --> B[Measure: profiler / BenchmarkDotNet]
    B --> C{Where is the time / memory?}
    C --> D[Allocations & GC]
    C --> E[Database / network]
    C --> F[Repeated expensive work]
    D --> D1[Reuse objects, pre-size, Span, no boxing, StringBuilder]
    E --> E1[Projection, AsNoTracking, async, parallel I/O]
    F --> F1[Cache results]
```

---

## 1. Measure Before You Optimize

### 🧭 In a Nutshell

Find the real bottleneck with a tool (profiler, BenchmarkDotNet, Application Insights) **before** changing code, and measure again after the change.

### 🎯 Why Do We Need It?

Measuring tells you where the time actually goes, so you spend effort where it pays off. Developers are famously bad at guessing: a "slow loop" often takes 0.1 ms while the database call next to it takes 300 ms. Optimizing the wrong part makes code harder to read and gains nothing.

### 💻 Code: Simple First, Then Full

**Simple** - quick timing with `Stopwatch` (fine for rough checks, not for micro-benchmarks):

```csharp
using System.Diagnostics;

var sw = Stopwatch.StartNew();
var data = Enumerable.Range(0, 1_000_000).Select(i => i * 2).ToList();
sw.Stop();
Console.WriteLine($"Took {sw.ElapsedMilliseconds} ms");   // Output: Took 8 ms (varies)
```

**Full** - the right tool for each question:

| Question | Tool |
|---|---|
| Which of two small code versions is faster / allocates less? | **BenchmarkDotNet** - see [03](03-Benchmarking-with-BenchmarkDotNet.md) |
| Where does my app spend CPU time? | Visual Studio Profiler, `dotnet-trace`, JetBrains dotTrace |
| Who allocates the most memory? Is GC running too often? | VS memory profiler, `dotnet-counters`, `dotnet-gcdump` |
| Which requests/SQL queries are slow in production? | Application Insights / OpenTelemetry, EF Core logging |

### 🔑 Key Takeaway

> **Memory hook:** "**Measure, change, measure.**" No numbers, no optimization.

---

## 2. Avoid Unnecessary Allocations

### 🧭 In a Nutshell

Every `new` of a class (and every string, array, lambda that captures variables, boxed value) **allocates** memory on the heap. The **garbage collector (GC)** later pauses work to clean it up. Fewer allocations = less GC work = faster, smoother code.

### 🎯 Why Do We Need It?

Reducing allocations in **hot paths** (code that runs very often: loops over big data, per-request code in a busy API) lowers CPU usage, GC pauses and memory. In a web API handling thousands of requests per second, a few unnecessary objects per request becomes millions per minute, causing frequent GCs and latency spikes.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Using a new paper cup for every sip of water instead of refilling one glass. Each cup is cheap, but someone has to keep emptying the bin (the GC).
- **Real project:** Creating a `new JsonSerializerOptions()` or `new HttpClient()` inside a method that's called per request. `JsonSerializerOptions` rebuilds its internal metadata cache each time (very slow); `new HttpClient()` per call can exhaust sockets. Both should be created **once** and reused.

### 💻 Code: Simple First, Then Full

**Simple** - hoist objects that don't change out of the loop:

```csharp
// ❌ a new Random and a new list on every iteration
for (int i = 0; i < 1000; i++)
{
    var rnd = new Random();
    var buffer = new List<int>();
    buffer.Add(rnd.Next());
}

// ✅ create once, reuse
var rnd2 = new Random();               // or Random.Shared (.NET 6)
var buffer2 = new List<int>(capacity: 1000);
for (int i = 0; i < 1000; i++)
    buffer2.Add(rnd2.Next());
```

> ⚠ **Correction to "don't create objects inside loops":** creating an object in a loop is fine when each iteration **needs its own object** (e.g. building one DTO per row). The problem is creating objects that could be **reused** or **avoided** (helpers, buffers, options, regexes, clients).

**Full** - the most common allocation fixes:

```csharp
using System.Buffers;
using System.Text.Json;
using System.Text.RegularExpressions;

public static partial class Tips
{
    // 1. Expensive, reusable objects: create once
    private static readonly JsonSerializerOptions JsonOptions = new() { PropertyNameCaseInsensitive = true };

    [GeneratedRegex(@"^\d{5}$")]                    // compiled at build time (.NET 7+)
    private static partial Regex ZipRegex();

    // 2. Pre-size collections when you know the count (avoids repeated resize + copy)
    public static List<string> ToNames(IReadOnlyList<User> users)
    {
        var names = new List<string>(users.Count);
        foreach (var u in users) names.Add(u.Name);
        return names;
    }

    // 3. Span<T>: slice without creating new strings/arrays
    public static int ParseYear(string isoDate) =>
        int.Parse(isoDate.AsSpan(0, 4));            // "2024-05-01" → 2024, no substring allocated

    // 4. ArrayPool: rent a temporary buffer instead of new byte[] every call
    public static async Task CopyAsync(Stream from, Stream to)
    {
        byte[] buffer = ArrayPool<byte>.Shared.Rent(81920);
        try
        {
            int read;
            while ((read = await from.ReadAsync(buffer)) > 0)
                await to.WriteAsync(buffer.AsMemory(0, read));
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(buffer);  // always give it back
        }
    }

    // 5. Return cached empty results instead of new empty collections
    public static IReadOnlyList<int> Empty() => Array.Empty<int>();

    public static bool IsZip(string s) => ZipRegex().IsMatch(s);
    public static T? Read<T>(string json) => JsonSerializer.Deserialize<T>(json, JsonOptions);
}
public record User(string Name);
```

| Technique | Saves | Use when |
|---|---|---|
| Hoist/reuse objects (`static readonly`, DI singletons) | Repeated creation cost | Object is stateless or thread-safe |
| Pre-size `List<T>`, `Dictionary`, `StringBuilder` | Resize + copy cycles | You know (roughly) the final size |
| `Span<T>` / `ReadOnlySpan<char>` / `AsSpan()` | Substrings, sub-arrays | Parsing, slicing in hot paths |
| `ArrayPool<T>.Shared` | Large temporary arrays | Buffers in I/O loops |
| `Array.Empty<T>()` / `[]` | Empty collections | Returning "no results" |
| `struct` / `record struct` for tiny data | Heap allocation | Small (≤ ~16 bytes), short-lived values |
| `static` lambdas, avoid captures in hot paths | Closure + delegate objects | LINQ/callbacks called millions of times |

### 🔑 Key Takeaway

Don't allocate what you can **reuse**, **pre-size** or **slice**. Focus on hot paths only.

---

## 3. Avoid Boxing and Unboxing

### 🧭 In a Nutshell

**Boxing** wraps a value type (`int`, `double`, a `struct`) in a heap object so it can be treated as `object` or an interface. **Unboxing** extracts it again with a cast. Both cost time, and boxing allocates.

### 🎯 Why Do We Need It?

Avoiding boxing removes hidden allocations and type checks that you can't see in the code. One boxing is cheap; boxing inside a loop over a million items creates a million garbage objects.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
int n = 42;
object boxed = n;          // boxing: heap allocation
int back = (int)boxed;     // unboxing: type check + copy
Console.WriteLine(back);   // Output: 42
```

**Full** - where boxing hides, and the fix:

```csharp
using System.Collections;

// ❌ Non-generic collections box every value
var list = new ArrayList();
for (int i = 0; i < 1000; i++) list.Add(i);        // 1000 boxes

// ✅ Generic collections store ints directly
var good = new List<int>();
for (int i = 0; i < 1000; i++) good.Add(i);        // no boxing

// ❌ Struct used through an interface → boxed
IComparable c = 5;                                 // boxing

// ✅ Generic constraint keeps it unboxed
static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
Console.WriteLine(Max(3, 7));                      // Output: 7

// ❌ Struct without Equals/GetHashCode override as a Dictionary key → slow reflection-based equality
struct PointBad { public int X, Y; }
// ✅ record struct generates efficient, non-boxing equality
record struct Point(int X, int Y);
```

| Hidden boxing source | Fix |
|---|---|
| `ArrayList`, `Hashtable`, non-generic APIs | `List<T>`, `Dictionary<TKey,TValue>` |
| Passing a struct as `object` or an interface | Generics with constraints (`where T : IFoo`) |
| Struct without `Equals`/`GetHashCode` overrides | Override them, implement `IEquatable<T>`, or use `record struct` |
| `string.Format("{0}", 5)` / old logging APIs with `object[]` | Interpolated strings (`$"{n}"` uses no boxing in .NET 6+), `LoggerMessage` source generator |

### 🔑 Key Takeaway

Generics are the cure for boxing. If you see `object` with value types in a loop, that's a red flag.

---

## 4. StringBuilder for Concatenation in Loops

### 🧭 In a Nutshell

Strings are **immutable** (can't change), so `s += "x"` creates a brand-new string and copies all the old characters each time. `StringBuilder` keeps a growable buffer and appends into it.

### 🎯 Why Do We Need It?

`StringBuilder` turns building a large string from **quadratic** work (copy everything on every append) into **linear** work. Building a 10,000-line report with `+=` copies gigabytes of characters in total and can take seconds; `StringBuilder` takes milliseconds.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
using System.Text;

// ❌ O(n²): each += copies the whole string so far
string csv = "";
for (int i = 0; i < 5; i++) csv += i + ",";

// ✅ O(n)
var sb = new StringBuilder();
for (int i = 0; i < 5; i++) sb.Append(i).Append(',');

Console.WriteLine(csv);              // Output: 0,1,2,3,4,
Console.WriteLine(sb.ToString());    // Output: 0,1,2,3,4,
```

**Full** - pick the right tool:

```csharp
string first = "Ada", last = "Lovelace";
int[] ids = [1, 2, 3];

// Few, fixed pieces → interpolation or + is BEST (compiler optimizes it)
string full = $"{first} {last}";

// Joining a collection → string.Join (simplest, efficient)
string joined = string.Join(", ", ids);           // "1, 2, 3"

// Loop with conditions / unknown number of parts → StringBuilder (pre-size if you can)
var report = new StringBuilder(capacity: 256);
foreach (var id in ids)
{
    if (id % 2 == 1)
        report.AppendLine($"Odd id: {id}");        // .NET 6+: interpolation appends directly
}
Console.Write(report);
// Output:
// Odd id: 1
// Odd id: 3
```

Trace of `s += "x"` five times (characters copied):

| Step | New string | Characters copied |
|---|---|---|
| 1 | `x` | 1 |
| 2 | `xx` | 2 |
| 3 | `xxx` | 3 |
| 4 | `xxxx` | 4 |
| 5 | `xxxxx` | 5 → total 15 (grows like n²/2) |

| `StringBuilder` method | What it does |
|---|---|
| `Append(x)` | Adds text/value to the end |
| `AppendLine(x)` | Adds text + newline |
| `AppendJoin(sep, items)` | Adds items with a separator |
| `Insert(i, x)` / `Remove(i, n)` / `Replace(a, b)` | Edit the buffer in place |
| `Clear()` | Empties it (keeps capacity, good for reuse) |
| `ToString()` | Creates the final string (call once, at the end) |

### 🔑 Key Takeaway

**Loop → `StringBuilder`. Collection → `string.Join`. A few pieces → interpolation.** `StringBuilder` for 2-3 pieces is *slower* and less readable.

---

## 5. LINQ Cost

### 🧭 In a Nutshell

LINQ to Objects is convenient but not free: each operator creates an **iterator object**, each lambda is a **delegate call**, and lambdas that capture variables allocate a **closure**. Also, a LINQ query is **lazy** - it runs every time you enumerate it.

### 🎯 Why Do We Need It?

Knowing LINQ's cost lets you keep its readability in normal code and avoid its traps in hot paths. The biggest LINQ performance bugs aren't the small overhead - they're **multiple enumeration**, `Count()` instead of `Any()`, and calling `ToList()` too early on a database query.

### 💻 Code: Simple First, Then Full

**Simple** - multiple enumeration:

```csharp
int calls = 0;
IEnumerable<int> query = Enumerable.Range(1, 3).Select(x => { calls++; return x * 2; });

Console.WriteLine(query.Count());  // runs the query
Console.WriteLine(query.Sum());    // runs it AGAIN
Console.WriteLine(calls);          // Output: 6  (3 + 3)

var list = query.ToList();         // ✅ materialize once if you need it several times
```

**Full** - common LINQ performance fixes:

```csharp
List<Order> orders = GetOrders();

// ❌ counts everything just to check "is there any?"
if (orders.Where(o => o.IsPaid).Count() > 0) { }
// ✅ stops at the first match
if (orders.Any(o => o.IsPaid)) { }

// ❌ sorts the whole list to get one item: O(n log n)
var newest1 = orders.OrderByDescending(o => o.Date).First();
// ✅ single pass: O(n) (.NET 6+)
var newest2 = orders.MaxBy(o => o.Date);

// ❌ Contains on a List inside a loop: O(n × m)
var vipIds = new List<int> { 1, 5, 9 };
var vipOrders1 = orders.Where(o => vipIds.Contains(o.CustomerId)).ToList();
// ✅ HashSet lookup is O(1): O(n + m)
var vipSet = new HashSet<int>(vipIds);
var vipOrders2 = orders.Where(o => vipSet.Contains(o.CustomerId)).ToList();

// ❌ Database: ToList() first loads the WHOLE table, then filters in memory
// var paid = db.Orders.ToList().Where(o => o.IsPaid);
// ✅ Filter in the query (IQueryable) → SQL WHERE
// var paid = db.Orders.Where(o => o.IsPaid).ToList();

// Hot path (millions of items): a plain loop avoids iterator/delegate overhead
decimal total = 0;
foreach (var o in orders) if (o.IsPaid) total += o.Amount;

record Order(int CustomerId, DateTime Date, bool IsPaid, decimal Amount);
static List<Order> GetOrders() => [new(1, DateTime.Today, true, 10m)];
```

| Pattern | Cost | Better |
|---|---|---|
| `Count() > 0` | Scans all | `Any()` |
| `OrderBy(...).First()` | Full sort | `MinBy` / `MaxBy` |
| `list.Contains` in a filter | O(n) per check | `HashSet<T>` |
| Enumerating a query twice | Runs twice | `ToList()` once |
| `ToList()` on `IQueryable` before `Where` | Loads entire table | Filter/project before `ToList()` |
| `Where(...).First()` | Fine (lazy) | `First(predicate)` - same, shorter |
| LINQ in a tight loop over millions of items | Delegate + iterator overhead | Plain `for`/`foreach` |

### 🔑 Key Takeaway

LINQ is fine for most code (and much faster in .NET 7-9 than it used to be). Watch for **multiple enumeration**, **wrong operator choice** and **client-side evaluation** of database queries.

---

## 6. for vs foreach

### 🧭 In a Nutshell

> ⚠ **Correction to "prefer `for` over `foreach` because of IEnumerator overhead":** this is only true in specific cases. For **arrays**, the compiler turns `foreach` into the same code as `for`. For **`List<T>`**, `foreach` uses a **struct enumerator** (no heap allocation) and is almost as fast as `for`. The overhead appears mainly when you loop through an **interface** like `IEnumerable<T>` (boxed enumerator + interface calls).

### 🎯 Why Do We Need It?

Knowing the real cost lets you write the more readable `foreach` by default and switch to `for` only where it actually matters, instead of making all code harder to read for no gain.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
int[] arr = [1, 2, 3];

foreach (var x in arr) Console.Write(x);           // compiled like a for loop
for (int i = 0; i < arr.Length; i++) Console.Write(arr[i]);
// Output: 123123
```

**Full** - where the difference is real:

```csharp
using System.Runtime.InteropServices;

List<int> list = Enumerable.Range(0, 1_000).ToList();
IEnumerable<int> seq = list;

// 1. Array or List<T>: foreach ≈ for. Pick foreach for readability.
foreach (var x in list) { }

// 2. Through IEnumerable<T>: enumerator is boxed, every MoveNext/Current is an interface call
foreach (var x in seq) { }                         // slower in hot paths

// 3. Hottest paths over List<T>: loop over its internal array as a span (.NET 5+)
foreach (ref readonly int x in CollectionsMarshal.AsSpan(list)) { }   // don't modify the list while doing this

// 4. You need the index, or you modify elements → for
for (int i = 0; i < list.Count; i++) list[i] *= 2;
```

| Loop over... | `foreach` cost | Recommendation |
|---|---|---|
| Array `T[]` | Same as `for` | `foreach` |
| `List<T>` (concrete type) | Struct enumerator, tiny version check | `foreach` (or `for` / span in very hot code) |
| `IEnumerable<T>` / `IList<T>` interface | Allocation + interface calls | Fine normally; use concrete type in hot paths |
| `Span<T>` | Same as `for` | `foreach` |
| Need index / modify items | n/a | `for` |

### 🔑 Key Takeaway

**`foreach` by default.** Use `for` when you need the index or modify elements, and avoid looping through interfaces in performance-critical code.

---

## 7. Select Only the Fields You Need

### 🧭 In a Nutshell

When querying a database with EF Core, use `.Select(...)` (**projection**) to load only the columns you need, instead of loading whole entities.

### 🎯 Why Do We Need It?

Projection reduces the data read from disk, sent over the network, and turned into objects. Loading a `Product` with 30 columns (including a big `Description` and image URL) to display a list of names and prices wastes database I/O, bandwidth and memory, and EF Core also **tracks** every loaded entity for change detection, which costs more CPU and memory.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Asking a librarian for "the titles of all books by this author" vs asking them to bring every book to your desk so you can read the covers.
- **Real project:** A product list page. Loading full entities with `Include(p => p.Reviews)` for 1,000 products can pull megabytes per request. A projection to a small DTO becomes a narrow `SELECT Id, Name, Price` and is often 5-10x faster.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// ❌ SELECT * (all columns), entities tracked
var products = await db.Products.Where(p => p.IsActive).ToListAsync();

// ✅ SELECT Id, Name, Price only, nothing tracked
var items = await db.Products
    .Where(p => p.IsActive)
    .Select(p => new ProductListItem(p.Id, p.Name, p.Price))
    .ToListAsync();

public record ProductListItem(int Id, string Name, decimal Price);
```

**Full** - read-only queries and paging:

```csharp
public async Task<IReadOnlyList<OrderSummary>> GetPageAsync(int customerId, int page, int size)
{
    return await db.Orders
        .AsNoTracking()                                   // read-only: skip change tracking
        .Where(o => o.CustomerId == customerId)
        .OrderByDescending(o => o.CreatedAt)
        .Skip((page - 1) * size).Take(size)               // never load "all rows"
        .Select(o => new OrderSummary(
            o.Id,
            o.CreatedAt,
            o.Lines.Sum(l => l.Quantity * l.UnitPrice)))  // computed in SQL
        .ToListAsync();
}
public record OrderSummary(int Id, DateTime CreatedAt, decimal Total);
```

| Technique | Effect |
|---|---|
| `.Select(x => new Dto(...))` | Only needed columns in SQL; no tracking |
| `.AsNoTracking()` | Skips change tracking for read-only entity queries |
| Filter/sort/page **before** `ToList()` | Work done in the database, fewer rows returned |
| Avoid unnecessary `Include` | Fewer joins and duplicated rows |

### 🔑 Key Takeaway

**Ask the database for exactly what the screen needs** - filter, page and project in the query, then materialize.

---

## 8. Cache Expensive Results

### 🧭 In a Nutshell

**Caching** stores the result of an expensive operation (a slow query, an external API call, a heavy calculation) so later requests reuse it instead of recomputing it.

### 🎯 Why Do We Need It?

Caching turns repeated expensive work into a fast memory lookup, reducing latency and load on databases and external services. Without it, a popular page that shows the same exchange rates or product categories hits the database thousands of times a minute for identical data.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Writing a phone number on a sticky note instead of looking it up in the directory every time - but you must replace the note when the number changes.
- **Real project:** Caching reference data (countries, categories, feature flags, rates) for a few minutes. The hard parts are **invalidation** (when to refresh), **memory limits**, and **per-user data** (never cache user A's data under a key user B can hit).

### 💻 Code: Simple First, Then Full

**Simple** - compute once, lazily:

```csharp
public static class Config
{
    private static readonly Lazy<Dictionary<string, string>> _settings =
        new(() => LoadFromDisk());                 // runs only on first access, thread-safe

    public static string Get(string key) => _settings.Value[key];
    private static Dictionary<string, string> LoadFromDisk() => new() { ["Theme"] = "Dark" };
}
Console.WriteLine(Config.Get("Theme"));            // Output: Dark
```

**Full** - `IMemoryCache` in an ASP.NET Core service:

```csharp
using Microsoft.Extensions.Caching.Memory;

public class CategoryService(IMemoryCache cache, AppDbContext db)
{
    public async Task<IReadOnlyList<Category>> GetAllAsync()
    {
        return await cache.GetOrCreateAsync("categories:all", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10); // max age
            entry.SlidingExpiration = TimeSpan.FromMinutes(2);                // drop if unused
            entry.Size = 1;                                                   // if a SizeLimit is set
            return await db.Categories.AsNoTracking().ToListAsync();
        }) ?? [];
    }

    public void Invalidate() => cache.Remove("categories:all");   // call after categories change
}

// Program.cs
builder.Services.AddMemoryCache();
```

| Cache option | Scope | Use for |
|---|---|---|
| `static readonly` / `Lazy<T>` | Process, forever | Data that never changes after startup |
| `IMemoryCache` | One server's memory | Per-instance caching with expiration |
| `IDistributedCache` (Redis) | Shared by all servers | Multiple instances, survives restarts |
| `HybridCache` (.NET 9) | Memory + distributed, stampede protection | Modern default for app caching |
| Output/response caching | HTTP responses | Whole pages/API responses |

### 🔑 Key Takeaway

Cache data that is **expensive, read often and changes rarely**, always with an **expiration** and a plan for **invalidation**.

> **Memory hook:** "Cache = **speed now**, **stale data later** - so set an expiry."

---

## Where It's Used in Real Projects

**1. CSV export endpoint (StringBuilder + projection + no tracking)**

```csharp
app.MapGet("/export/customers", async (AppDbContext db) =>
{
    var rows = await db.Customers.AsNoTracking()
        .Select(c => new { c.Id, c.Name, c.Email })
        .ToListAsync();

    var sb = new StringBuilder(rows.Count * 64);
    sb.AppendLine("Id,Name,Email");
    foreach (var r in rows) sb.AppendLine($"{r.Id},{r.Name},{r.Email}");

    return Results.File(Encoding.UTF8.GetBytes(sb.ToString()), "text/csv", "customers.csv");
});
```

**2. Hot-path parsing without allocations**

```csharp
// Parse "key=value" pairs from a log line without creating substrings
static int CountErrors(ReadOnlySpan<char> line)
{
    int count = 0;
    foreach (var range in line.Split(' '))           // .NET 9 span Split
        if (line[range].StartsWith("level=error")) count++;
    return count;
}
```

---

## Which One Should I Use?

| Symptom | Likely fix |
|---|---|
| High GC count / memory churn | Reuse objects, pre-size, `Span`, `ArrayPool`, remove boxing |
| String building in a loop is slow | `StringBuilder` / `string.Join` |
| LINQ query slow | Check multiple enumeration, `Any` vs `Count`, `HashSet` lookups |
| DB query slow / large | Projection, `AsNoTracking`, filter/page in SQL, indexes |
| Same expensive result computed repeatedly | Cache (`Lazy`, `IMemoryCache`, `HybridCache`) |
| Request threads blocked, throughput low | `async`/`await`, no `.Result` - see [02](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md) |

---

## Common Mistakes

**Allocations / boxing**
- Micro-optimizing code that runs once per request while ignoring the N+1 database query next to it.
- `new HttpClient()` per call → socket exhaustion. Use `IHttpClientFactory` or one shared instance.
- Using `ArrayList`/`Hashtable` in new code.

**StringBuilder**
- Using `StringBuilder` for two or three pieces - slower and harder to read than `$"..."`.
- Calling `sb.ToString()` inside the loop - defeats the purpose.

**LINQ / loops**
- Enumerating the same lazy query multiple times.
- Rewriting every `foreach` to `for` "for performance" with no measurement.

```csharp
// ❌ two database round-trips: Count runs the query, then ToList runs it again
var q = db.Orders.Where(o => o.IsPaid);
if (q.Count() > 0) { var list = q.ToList(); }
// ✅ one round-trip
var list2 = await db.Orders.Where(o => o.IsPaid).ToListAsync();
if (list2.Count > 0) { }
```

**Projection / caching**
- `ToList()` before `Where`/`Select` on an EF query - loads the whole table.
- Caching without expiration or size limit → stale data and memory growth.
- Caching per-user data under a shared key → data leaks between users.

---

## Try It Yourself

**Exercise 1 (easy):** Rewrite efficiently:

```csharp
string result = "";
foreach (var name in names) result += name.ToUpper() + "; ";
```

**Exercise 2 (medium):** Find three performance problems:

```csharp
var all = db.Products.ToList();
var cheap = all.Where(p => p.Price < 10);
Console.WriteLine(cheap.Count());
foreach (var p in cheap) Console.WriteLine(p.Name);
```

**Exercise 3 (medium):** `IsBlocked(string ip)` is called on every request and checks a `List<string>` of 50,000 blocked IPs loaded from a file each time. Improve it.

### Answers

```csharp
// 1
var sb = new StringBuilder();
foreach (var name in names) sb.Append(name.ToUpper()).Append("; ");
string result = sb.ToString();
// or: string result = string.Join("; ", names.Select(n => n.ToUpper())) + "; ";
```

**2:** (1) `ToList()` loads the entire table before filtering - filter in SQL. (2) All columns are loaded but only `Name` is used - project. (3) `cheap` is enumerated twice (`Count()` + `foreach`). Fixed:

```csharp
var names = await db.Products.Where(p => p.Price < 10).Select(p => p.Name).ToListAsync();
Console.WriteLine(names.Count);
foreach (var n in names) Console.WriteLine(n);
```

```csharp
// 3 - load once, use a HashSet (O(1) lookup), reuse forever (or cache with expiry)
public class IpBlocker
{
    private static readonly Lazy<HashSet<string>> Blocked =
        new(() => new HashSet<string>(File.ReadLines("blocked.txt")));

    public bool IsBlocked(string ip) => Blocked.Value.Contains(ip);
}
```

---

## Interview Questions

### Q1. ⭐ Why are allocations bad for performance?

> **Answer:** Each heap allocation costs time, and the garbage collector must later find and free those objects, pausing or slowing application threads. Many short-lived allocations in hot paths cause frequent Gen0 collections; large or long-lived ones promote to Gen1/Gen2 and cause expensive full GCs.

---

### Q2. ⭐ When should you use `StringBuilder` instead of string concatenation?

> **Answer:** When building a string in a loop or from an unknown/large number of parts, because strings are immutable and each `+=` copies the whole string (O(n²)). For a few fixed pieces, `+` or interpolation is faster and clearer; for a collection, `string.Join`.

---

### Q3. ⭐ Is `for` faster than `foreach`?

> **Answer:** Not in general. For arrays and spans they compile to the same code; for `List<T>`, `foreach` uses a struct enumerator and is nearly identical. `foreach` over an interface type (`IEnumerable<T>`) has extra cost from the boxed enumerator and interface calls. Use `for` when you need the index or modify elements.

---

### Q4. What are common LINQ performance pitfalls?

> **Answer:** Multiple enumeration of a lazy query, `Count() > 0` instead of `Any()`, `OrderBy().First()` instead of `MinBy/MaxBy`, `List.Contains` inside filters instead of a `HashSet`, calling `ToList()` on `IQueryable` before filtering (loading the whole table), and LINQ in very hot loops.

---

### Q5. ⭐ How do you avoid boxing?

> **Answer:** Use generic collections and generic methods with constraints instead of `object`/non-generic APIs, override `Equals`/`GetHashCode` (or implement `IEquatable<T>`) on structs, and avoid passing structs through interfaces in hot code.

---

### Q6. ⭐ How do you make EF Core read queries faster?

> **Answer:** Project to DTOs with `Select` to load only needed columns, use `AsNoTracking` for read-only queries, filter/sort/page in the database before materializing, avoid unnecessary `Include`s and N+1 queries, and make sure the right indexes exist.

---

### Q7. What should you consider when caching?

> **Answer:** Cache only expensive, frequently read, rarely changing data. Set expiration (absolute and/or sliding), plan invalidation when data changes, limit size, use a distributed cache when running multiple instances, and never mix per-user data under shared keys.

---

### Q8. What are `Span<T>` and `ArrayPool<T>` used for?

> **Answer:** `Span<T>` is a stack-only view over contiguous memory that lets you slice arrays/strings without allocating copies. `ArrayPool<T>.Shared` rents and returns reusable arrays to avoid allocating large temporary buffers repeatedly.

---

Up: [Performance](README.md) · Next: [Async Performance: Avoid Blocking and Run Work in Parallel](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md)

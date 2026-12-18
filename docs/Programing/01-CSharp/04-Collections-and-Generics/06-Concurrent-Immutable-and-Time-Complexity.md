# Concurrent Collections, Immutable and Frozen Collections, Time Complexity

## What Is This About?

So far we used collections from **one thread**. Real apps often have **many threads** touching the same data at once: a web API handling 100 requests together, background workers processing a queue, a shared in-memory cache. Normal collections like `List` and `Dictionary` **break** when several threads change them at the same time.

This note covers three ways to deal with shared data, and then compares how fast each collection is:

| Approach | Idea | Use when |
|---|---|---|
| **Concurrent collections** | Built-in thread safety, many threads can add and remove safely | Data is shared **and changes** |
| **Immutable collections** | Data never changes; "changing" it returns a new copy | You want safety by **never changing** anything |
| **Frozen collections** (.NET 8+) | Built once, then super-fast to read, never changes | Data is loaded **once** and read **millions** of times |
| **Time complexity (Big-O)** | How fast each operation is on each collection | Choosing the right collection |

---

## 1. Why Normal Collections Break With Threads

`List<T>` and `Dictionary<K,V>` are **not thread-safe**. If two threads write at the same time, you can lose data, get exceptions, or corrupt the internal state.

```csharp
var dict = new Dictionary<int, int>();
Parallel.For(0, 1000, i => dict[i] = i);   // may throw or corrupt data

// Option 1: lock (simple, but threads wait for each other)
var gate = new object();
Parallel.For(0, 1000, i => { lock (gate) dict[i] = i; });

// Option 2: a concurrent collection (built for this)
var cd = new ConcurrentDictionary<int, int>();
Parallel.For(0, 1000, i => cd[i] = i);     // safe
```

The concurrent collections live in `System.Collections.Concurrent`.

| Collection | Like | Use for |
|---|---|---|
| `ConcurrentDictionary<K,V>` | Dictionary | Shared cache or lookup |
| `ConcurrentQueue<T>` | Queue (FIFO) | Work items in order |
| `ConcurrentStack<T>` | Stack (LIFO) | |
| `ConcurrentBag<T>` | Unordered bag | Same thread adds and takes (object pools) |
| `BlockingCollection<T>` | Wrapper with blocking | Producer / consumer |

---

## 2. ConcurrentDictionary\<TKey, TValue>

Reads don't take a lock, and writes lock only a **small part** of the dictionary (fine-grained locking), so many threads can work at once.

```csharp
var cache = new ConcurrentDictionary<string, int>();

cache.TryAdd("a", 1);                          // false if key exists
cache.TryGetValue("a", out int v);
cache.TryUpdate("a", 2, comparisonValue: 1);   // only if current value is 1
cache.TryRemove("a", out _);

// Atomic "get or create"
int len = cache.GetOrAdd("hello", key => key.Length);

// Atomic "add or update", e.g. a thread-safe counter
cache.AddOrUpdate("hits", 1, (key, old) => old + 1);
```

### Methods explained

| Method | What it does in simple words |
|---|---|
| `TryAdd(key, value)` | Add only if the key is new. Returns `false` if it already exists |
| `TryGetValue(key, out v)` | Safe read |
| `TryRemove(key, out v)` | Remove and give back the old value |
| `TryUpdate(key, new, expected)` | Change the value **only if** it is still `expected` (nobody changed it meanwhile) |
| `GetOrAdd(key, factory)` | "Give me the value. If it's not there, create it with `factory` and store it." All in one safe step |
| `AddOrUpdate(key, addValue, updateFunc)` | "Add it if it's new, otherwise update it using the old value." All in one safe step |
| `dict[key] = value` | Add or overwrite (safe) |

**Don't do "check then act" with two separate calls:**

```csharp
if (!cache.ContainsKey(k))      // thread A checks
    cache[k] = Compute(k);      // thread B may already have added k in between
// Use GetOrAdd / AddOrUpdate instead: they are a single atomic step
```

Gotchas:
- In `GetOrAdd` and `AddOrUpdate`, **the factory delegate can run more than once** when threads race, but only one result is stored. If the factory is expensive or has side effects, store a `Lazy<T>`:
  ```csharp
  var lazyCache = new ConcurrentDictionary<string, Lazy<Data>>();
  var data = lazyCache.GetOrAdd(key, k => new Lazy<Data>(() => Load(k))).Value;
  ```
- `Count`, `Keys` and `Values` lock the **whole** dictionary, so they are slow if you call them often.
- Looping with `foreach` is safe while other threads write, but it isn't a frozen snapshot.

### Where ConcurrentDictionary is used in real projects

- **An in-memory cache in a web API**, shared by all requests (for example, product details by ID or tokens by user).
- **Counting or tracking across threads**, like requests per user for rate limiting, or active connections per server.

```csharp
// Rate limiting: count requests per user, from many request threads at once
private static readonly ConcurrentDictionary<string, int> _requestCount = new();

public bool IsAllowed(string userId)
{
    int count = _requestCount.AddOrUpdate(userId, 1, (_, old) => old + 1);
    return count <= 100;
}
```

---

## 3. BlockingCollection\<T>: Producer / Consumer

It wraps a concurrent collection (`ConcurrentQueue` by default) and adds **blocking**:
- `Take()` **waits** while the collection is empty.
- `Add()` **waits** while it's full (if you set a capacity limit).

```mermaid
flowchart LR
    P1["Producer 1"] -->|Add| Q["BlockingCollection<br/>(bounded: 100)"]
    P2["Producer 2"] -->|Add| Q
    Q -->|"Take (waits if empty)"| C1["Consumer 1"]
    Q -->|Take| C2["Consumer 2"]
```

### Methods explained

| Method | What it does in simple words |
|---|---|
| `Add(item)` | Put an item in. If the collection is full, **wait** until there is room |
| `Take()` | Take an item out. If it's empty, **wait** until one arrives |
| `TryAdd` / `TryTake(out x, timeout)` | Same, but give up after a timeout instead of waiting forever |
| `CompleteAdding()` | Producer says: "I'm done, no more items will come" |
| `GetConsumingEnumerable()` | Loop that keeps taking items and **ends** once `CompleteAdding` was called and the collection is empty |
| `IsCompleted` | `true` when adding is finished **and** everything has been taken |

```csharp
using var queue = new BlockingCollection<int>(boundedCapacity: 100);

var producer = Task.Run(() =>
{
    for (int i = 0; i < 10; i++) queue.Add(i);   // blocks when 100 items are waiting
    queue.CompleteAdding();                       // "no more items coming"
});

var consumer = Task.Run(() =>
{
    foreach (var item in queue.GetConsumingEnumerable())  // waits, ends after CompleteAdding
        Console.WriteLine($"Processed {item}");
});

await Task.WhenAll(producer, consumer);
```

### Where it's used in real projects

- **Background processing pipelines**: one thread reads files or messages (the producer), and several worker threads process them (the consumers).
- **Logging**: app threads add log entries quickly, and one background thread writes them to a file or database.

> **Modern alternative:** `System.Threading.Channels` (`Channel<T>`) does the same job **asynchronously** (`await reader.ReadAsync()`) without blocking threads. Prefer it in async / ASP.NET Core code. `BlockingCollection` blocks a thread while it waits.

---

## 4. Immutable Collections

`System.Collections.Immutable`. An immutable collection **never changes**. "Changing" it returns a **new** collection, and the original stays as it was.

```csharp
using System.Collections.Immutable;

var v1 = ImmutableList.Create(1, 2, 3);
var v2 = v1.Add(4);           // returns a NEW list

Console.WriteLine(v1.Count);  // 3  (original untouched)
Console.WriteLine(v2.Count);  // 4
```

> **Common mistake:** writing `list.Add(4);` without storing the result. Nothing happens, because the new list is thrown away. Always write `list = list.Add(4);`.

**Structural sharing:** the new version reuses most of the old one's internal nodes, so it doesn't copy everything.

```text
v1:      [1]─[2]─[3]
v2:      [1]─[2]─[3]─[4]      ← shares nodes 1,2,3 (tree internally)
```

| Type | Internally | Notes |
|---|---|---|
| `ImmutableList<T>` | Balanced (AVL) tree | Add/remove/index O(log n) |
| `ImmutableArray<T>` | A plain array (struct wrapper) | **Fast reads** O(1), but every add copies the whole array, O(n) |
| `ImmutableDictionary<K,V>` | Tree | O(log n) |
| `ImmutableHashSet<T>`, `ImmutableQueue<T>`, `ImmutableStack<T>` ... | | |

**Building many items? Use a builder** (mutable while you build, then frozen):

```csharp
var builder = ImmutableList.CreateBuilder<int>();
for (int i = 0; i < 1000; i++) builder.Add(i);
ImmutableList<int> list = builder.ToImmutable();

var fromList = new List<int> { 1, 2 }.ToImmutableList();
```

Why use immutable collections:
- **Thread-safe for free.** Nobody can change them, so no locks are needed.
- They are safe to share or return without anyone changing them behind your back.
- They make it easy to keep history or undo (old versions still exist).

### Where they are used in real projects

- **Settings or state shared across threads.** When the settings change, build a new immutable copy and swap the reference. Readers never see half-updated data.
- **State management**, as in Redux-style UI state or event-sourcing systems, where each change creates a new version and you can keep the old ones for undo or history.

---

## 5. Frozen Collections (.NET 8+)

`System.Collections.Frozen`: `FrozenDictionary<K,V>` and `FrozenSet<T>`.
They are **slow to create** (they spend time optimizing the internal layout) but **very fast to read**. They can never be changed.

```csharp
using System.Collections.Frozen;

FrozenDictionary<string, int> codes = new Dictionary<string, int>
{
    ["IN"] = 91, ["US"] = 1, ["UK"] = 44
}.ToFrozenDictionary();

int c = codes["IN"];   // faster lookup than Dictionary
// codes.Add(...)      // not allowed, there is no Add
```

| Method | What it does |
|---|---|
| `.ToFrozenDictionary()` / `.ToFrozenSet()` | Build the frozen version from an existing collection (do this once) |
| `[key]`, `TryGetValue`, `ContainsKey`, `Contains` | Very fast reads |
| (no Add / Remove) | It can't be changed after it's built |

### Where they are used in real projects

- **Lookup tables loaded at app startup**, like country codes, currency symbols, feature flags or permission names, that are read on every request.
- **Allowed-value checks on hot paths**, like a `FrozenSet<string>` of allowed file extensions or blocked words that you check constantly.

---

## 6. Read-only vs Immutable vs Frozen

| | `IReadOnlyList` / `ReadOnlyCollection` | Immutable | Frozen |
|---|---|---|---|
| Can the data change? | **Yes**, through the original list | No | No |
| "Add" | Not allowed through the view | Returns a new collection | Not allowed |
| Create cost | Free (a wrapper) | Normal | **High** |
| Read speed | Same as the original | Slower than List/Dictionary (trees) | **Fastest** |
| Best for | Exposing your list safely | Data that changes by creating new versions | Build once, read forever |

```mermaid
flowchart TD
    A{"Will the data change?"} -->|"Yes, by many threads"| B["Concurrent collection"]
    A -->|"Yes, by one thread"| C["List / Dictionary<br/>(expose as IReadOnly*)"]
    A -->|"Only as new versions"| D["Immutable collection"]
    A -->|"Never, after startup"| E["Frozen collection"]
```

---

## 7. Time Complexity of Common Collections

**Big-O** describes how the cost grows as the number of items (n) grows.

```text
O(1)        constant      instant, size doesn't matter     ★ best
O(log n)    logarithmic   1M items ≈ 20 steps
O(n)        linear        1M items = 1M steps
O(n log n)  sorting
```

| Collection | Access by index/key | Search (Contains) | Add | Insert / Remove (middle) | Notes |
|---|---|---|---|---|---|
| `T[]` Array | O(1) | O(n) | n/a (fixed) | n/a | Fastest, fixed size |
| `List<T>` | O(1) | O(n) | O(1)\* end | O(n) | \*O(n) when it resizes |
| `LinkedList<T>` | O(n) | O(n) | O(1) at ends | O(1) with node | No indexer |
| `Dictionary<K,V>` | O(1) | O(1) by key, O(n) by value | O(1)\* | O(1) remove | Worst case O(n) with bad hashes |
| `HashSet<T>` | n/a | O(1) | O(1)\* | O(1) remove | |
| `SortedDictionary<K,V>` | O(log n) | O(log n) | O(log n) | O(log n) | Red-black tree |
| `SortedList<K,V>` | O(log n) | O(log n) | O(n) (O(1) if appended in order) | O(n) | Arrays, less memory |
| `SortedSet<T>` | n/a | O(log n) | O(log n) | O(log n) | Min / Max O(log n) |
| `Queue<T>` / `Stack<T>` | Peek O(1) | O(n) | O(1)\* | n/a | Ends only |
| `PriorityQueue<T,P>` | Peek O(1) | n/a | O(log n) | Dequeue O(log n) | Min-heap |
| `ConcurrentDictionary<K,V>` | O(1) | O(1) | O(1) | O(1) | `Count` is slow |
| `ImmutableList<T>` | O(log n) | O(n) | O(log n) | O(log n) | AVL tree |
| `ImmutableArray<T>` | O(1) | O(n) | **O(n)** (copies) | O(n) | Fast reads |
| `FrozenDictionary<K,V>` | O(1) (very fast) | O(1) | n/a | n/a | O(n) to create, costly |

\* = amortized: usually instant, sometimes O(n) when the internal array grows.

Sorting: `List.Sort()` / `Array.Sort()` is **O(n log n)** (introsort, **not stable**). LINQ `OrderBy` is O(n log n) and **stable**.

---

## 8. Interview Questions

### Q1. Is Dictionary thread-safe? What do you use instead?

> **Answer:** **No.** Use `ConcurrentDictionary` (or wrap access in a `lock`) when several threads write to it.

```csharp
var safe = new ConcurrentDictionary<int, string>();
Parallel.For(0, 100, i => safe[i] = $"Item {i}");   // safe
```

---

### Q2. How does ConcurrentDictionary achieve thread safety?

> **Answer:** **Reads are lock-free.** Writes lock only **one small segment** (lock striping), not the whole dictionary, so threads rarely wait for each other.

---

### Q3. Can the GetOrAdd factory run more than once?

> **Answer:** **Yes.** Under a race, several threads may run the factory, but only one value is stored. Wrap the value in `Lazy<T>` if the factory must run only once.

```csharp
var cache = new ConcurrentDictionary<string, Lazy<Report>>();
var report = cache.GetOrAdd(id, k => new Lazy<Report>(() => BuildReport(k))).Value;
```

---

### Q4. Why is "ContainsKey then add" a bug in multi-threaded code?

> **Answer:** Another thread can add the key **between** the two calls. That's a **race condition**. Use the atomic methods instead.

```csharp
// Wrong (race):
if (!dict.ContainsKey(k)) dict[k] = v;

// Right (one atomic step):
dict.TryAdd(k, v);
```

---

### Q5. What is BlockingCollection used for?

> **Answer:** **Producer/consumer** scenarios. `Take` waits when the collection is empty, `Add` waits when a bounded collection is full, and `CompleteAdding` plus `GetConsumingEnumerable` end the loop cleanly. In async code, prefer `Channel<T>`.

---

### Q6. ConcurrentBag vs ConcurrentQueue?

| | ConcurrentBag\<T> | ConcurrentQueue\<T> |
|---|---|---|
| Order | None | FIFO |
| Optimized for | The same thread adding and taking (thread-local lists) | Any thread, in order |
| Typical use | Object pools | Work queues |

---

### Q7. Read-only vs immutable collection?

> **Answer:** A **read-only** collection is a view: the underlying data can still change. An **immutable** collection can never change, and "modifying" it returns a new instance.

```csharp
var list = new List<int> { 1 };
IReadOnlyList<int> ro = list;   list.Add(2);   // ro now shows 2 items
var im = ImmutableList.Create(1); var im2 = im.Add(2);   // im still has 1 item
```

---

### Q8. ImmutableList vs ImmutableArray?

| | ImmutableList\<T> | ImmutableArray\<T> |
|---|---|---|
| Internals | AVL tree | Plain array |
| Read by index | O(log n) | **O(1)** |
| Add / Remove | **O(log n)** | O(n), copies everything |
| Best for | Data that changes often | Data that you mostly read |

---

### Q9. When would you use FrozenDictionary?

> **Answer:** For lookup data that is **built once** (usually at startup) and **read very often**. Creating it is expensive, but lookups are faster than with `Dictionary`.

---

### Q10. What is the time complexity of List.Insert(0, x)?

> **Answer:** **O(n).** Every existing item shifts one position to the right.

```text
Before: [A][B][C]       Insert(0, X)       After: [X][A][B][C]   (A, B, C all moved)
```

---

### Q11. Why is Dictionary lookup O(1) but sometimes O(n)?

> **Answer:** On average, hashing jumps straight to the right bucket, which is **O(1)**. If many keys collide (a bad `GetHashCode`), one bucket holds many items, and lookup becomes **O(n)**.

---

### Q12. Is List.Sort stable?

> **Answer:** **No.** It uses introsort, so equal items may swap places. LINQ `OrderBy` **is** stable.

---

Prev: [Generics and Variance](05-Generics-and-Variance.md) · Up: [Collections & Generics](README.md)

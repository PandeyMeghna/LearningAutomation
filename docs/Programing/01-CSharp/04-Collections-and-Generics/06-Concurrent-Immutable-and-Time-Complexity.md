# Concurrent Collections, Immutable and Frozen Collections, Time Complexity

**In one line:** use **concurrent** collections when many threads *change* shared data, **immutable** collections when data must *never change* (changes give you a new copy), **frozen** collections for data that is built once and *read very often*, and know the **Big-O** of each collection so you pick the right one.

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

Best for data you **load once at startup** and read millions of times: config, lookup tables, allowed values.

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

**Q1. Is Dictionary thread-safe? What do you use instead?**
No. Use `ConcurrentDictionary` (or a `lock`) when several threads write to it.

**Q2. How does ConcurrentDictionary achieve thread safety?**
Reads are lock-free, and writes lock only one segment (lock striping), so threads rarely wait for each other.

**Q3. Can the GetOrAdd factory run more than once?**
Yes. Under a race, several threads may run the factory, but only one value is stored. Wrap the value in `Lazy<T>` if the factory must run only once.

**Q4. Why is "ContainsKey then add" a bug in multi-threaded code?**
Another thread can add the key between the two calls. That's a race condition. Use the atomic `GetOrAdd`, `TryAdd` or `AddOrUpdate` methods.

**Q5. What is BlockingCollection used for?**
Producer/consumer scenarios. `Take` blocks when the collection is empty, `Add` blocks when a bounded collection is full, and `CompleteAdding` plus `GetConsumingEnumerable` end the loop cleanly. In async code, prefer `Channel<T>`.

**Q6. ConcurrentBag vs ConcurrentQueue?**
A bag is unordered and optimized for the same thread adding and taking items (thread-local storage). A queue keeps FIFO order.

**Q7. Read-only vs immutable collection?**
A read-only collection is a view: the underlying data can still change. An immutable collection can never change, and "modifying" it returns a new instance.

**Q8. ImmutableList vs ImmutableArray?**
`ImmutableList` is a tree: O(log n) for everything and cheap to modify. `ImmutableArray` is an array: O(1) reads, but every modification copies the whole array. Use `ImmutableArray` for data that you mostly read.

**Q9. When would you use FrozenDictionary?**
For lookup data that is built once (usually at startup) and read very often. Creating it is expensive, but lookups are faster than with `Dictionary`.

**Q10. Time complexity of List.Insert(0, x)?**
O(n). Every existing item shifts one position to the right.

**Q11. Why is Dictionary lookup O(1) but sometimes O(n)?**
On average, hashing jumps straight to the right bucket. If many keys collide (a bad `GetHashCode`), one bucket holds many items and lookup becomes O(n).

**Q12. Is List.Sort stable?**
No. It uses introsort, so equal items may swap places. LINQ `OrderBy` is stable.

---

Prev: [Generics and Variance](05-Generics-and-Variance.md) · Up: [Collections & Generics](README.md)

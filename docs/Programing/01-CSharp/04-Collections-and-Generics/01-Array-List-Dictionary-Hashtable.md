# Array vs ArrayList vs List\<T>, Dictionary vs Hashtable

**In one line:** use **`List<T>`** when you need a growable list and **`Dictionary<TKey, TValue>`** when you need fast lookup by key. `ArrayList` and `Hashtable` are old, non-generic versions that you should avoid in new code.

---

## 1. The Big Picture

```mermaid
flowchart LR
    A["Old way (.NET 1.0)<br/>non-generic, stores object"] --> B["ArrayList"]
    A --> C["Hashtable"]
    D["Modern way (.NET 2.0+)<br/>generic, type-safe"] --> E["List&lt;T&gt;"]
    D --> F["Dictionary&lt;TKey,TValue&gt;"]
    B -. replaced by .-> E
    C -. replaced by .-> F
```

---

## 2. Array

An array is a **fixed-size** block of items of the same type, stored **next to each other** in memory.

```csharp
int[] nums = new int[3];          // size fixed at 3
nums[0] = 10;
int[] primes = { 2, 3, 5, 7 };

Console.WriteLine(primes.Length); // 4
// primes[4] = 11;                // IndexOutOfRangeException
```

```text
primes:  ┌───┬───┬───┬───┐
         │ 2 │ 3 │ 5 │ 7 │   one continuous block
         └───┴───┴───┴───┘
index:     0   1   2   3
```

Key points:
- The size can't change. `Array.Resize` actually creates a **new** array and copies the items.
- Accessing an item by index is **O(1)**: memory address = start + index × item size.
- An array is always a **reference type**, even `int[]`. It lives on the heap.
- It is the fastest and lightest collection. `List<T>` uses an array internally.

---

## 3. ArrayList (old, avoid)

`ArrayList` is a growable list that stores everything as **`object`**.

```csharp
using System.Collections;

ArrayList list = new ArrayList();
list.Add(1);          // int is boxed into object
list.Add("hello");    // mixed types allowed, no error
int x = (int)list[0]; // you must cast
int y = (int)list[1]; // InvalidCastException at runtime
```

Problems:
- **No type safety.** Mistakes show up at runtime, not compile time.
- **Boxing** for value types makes it slow and creates GC work (see [Boxing and Unboxing](../03-Types-and-Memory/03-Boxing-and-Unboxing.md)).
- You must cast every time you read an item.

---

## 4. List\<T>

`List<T>` is a **growable array that is type-safe**. It is the collection you will use most.

```csharp
var names = new List<string> { "Ana", "Bob" };
names.Add("Cid");
names.Insert(0, "Zed");      // shifts the others right
names.Remove("Bob");
bool has = names.Contains("Ana");
string first = names[0];     // no cast needed
// names.Add(5);             // compile error
```

### How it grows internally

`List<T>` holds an internal array. When that array is full, it creates a **new array twice the size** and copies the items over.

```text
Count=4, Capacity=4   [A][B][C][D]
Add("E")  -> full! allocate 8, copy
Count=5, Capacity=8   [A][B][C][D][E][ ][ ][ ]
```

| Term | Meaning |
|---|---|
| `Count` | How many items are actually in the list |
| `Capacity` | Size of the internal array (room before it has to grow) |

- Growing costs O(n), but it happens rarely, so `Add` is **O(1) on average** (amortized).
- If you know the size up front, set it: `new List<int>(10_000)`. This avoids repeated resizing.
- `Insert` and `Remove` in the middle are **O(n)** because the items after them shift.

---

## 5. Array vs ArrayList vs List\<T>

| Feature | Array `T[]` | ArrayList | List\<T> |
|---|---|---|---|
| Size | Fixed | Grows | Grows |
| Type safe | Yes | No (`object`) | Yes |
| Boxing for value types | No | Yes | No |
| Namespace | `System` | `System.Collections` | `System.Collections.Generic` |
| Speed | Fastest | Slowest | Fast |
| Use when | Size is known and fixed, performance matters | Never in new code | Default choice for a list |

---

## 6. Dictionary\<TKey, TValue>

A dictionary stores **key → value** pairs and finds a value by key in **O(1)** on average.

```csharp
var ages = new Dictionary<string, int>
{
    ["Ana"] = 30,
    ["Bob"] = 25
};

ages["Cid"] = 40;               // add or overwrite
ages.Add("Dan", 35);            // Add throws if the key already exists

int a = ages["Ana"];            // 30
// int z = ages["Zed"];         // KeyNotFoundException

if (ages.TryGetValue("Zed", out int z))   // safe lookup
    Console.WriteLine(z);

foreach (var (name, age) in ages)
    Console.WriteLine($"{name}: {age}");
```

### How it works internally (hash table)

```mermaid
flowchart LR
    K["Key: 'Ana'"] --> H["GetHashCode()<br/>→ 8734521"]
    H --> M["% bucket count<br/>→ bucket 2"]
    M --> B["Bucket 2"]
    B --> E1["Entry: Ana → 30"]
    E1 -->|"next (collision)"| E2["Entry: Eve → 22"]
```

1. It calls `key.GetHashCode()` to get a number.
2. It turns that number into a **bucket** index (hash % bucket count).
3. If two keys land in the same bucket (a **collision**), they are chained together. It then uses `Equals` to find the exact key.
4. When it gets too full, it **resizes** (more buckets) and re-places every item.

Key points:
- Keys must be **unique** and **not null**.
- A good `GetHashCode` spreads keys across buckets. If every key had the same hash, each lookup would become O(n).
- **Don't change a key object after adding it.** Its hash changes and the dictionary can no longer find it.
- **Don't rely on order.** It is not guaranteed. Use `SortedDictionary` if you need sorted keys.

---

## 7. Hashtable (old, avoid)

`Hashtable` is the non-generic version. Keys and values are `object`.

```csharp
using System.Collections;

Hashtable ht = new Hashtable();
ht["Ana"] = 30;            // 30 is boxed
int a = (int)ht["Ana"];    // cast needed
object z = ht["Zed"];      // returns null, no exception
```

---

## 8. Dictionary vs Hashtable

| Feature | Dictionary\<TKey,TValue> | Hashtable |
|---|---|---|
| Generic / type safe | Yes | No (`object`) |
| Boxing | No | Yes for value types |
| Missing key with `[key]` | Throws `KeyNotFoundException` | Returns `null` |
| Thread safety | Not thread-safe | Safe for many readers + **one** writer |
| Collision handling | Chaining (linked entries) | Rehashing (probing) |
| Speed | Faster | Slower |
| Use when | Always in new code | Only in legacy code |

> Need thread safety? Use `ConcurrentDictionary`, not `Hashtable`. See [06-Concurrent-Immutable-and-Time-Complexity](06-Concurrent-Immutable-and-Time-Complexity.md).

---

## 9. Which One Should I Use?

```mermaid
flowchart TD
    A{"Look up by key?"} -->|Yes| B["Dictionary&lt;TKey,TValue&gt;"]
    A -->|No| C{"Size fixed and known?"}
    C -->|Yes| D["T[] array"]
    C -->|No| E["List&lt;T&gt;"]
```

---

## 10. Interview Questions

**Q1. What is the difference between Array, ArrayList and List\<T>?**
An array has a fixed size and is type-safe. `ArrayList` grows but stores `object`, so it boxes and needs casts. `List<T>` grows and is type-safe with no boxing. Use `List<T>` by default.

**Q2. How does List\<T> grow?**
It uses an internal array. When `Count` reaches `Capacity`, it allocates a new array of double the size and copies the items over. That's why `Add` is amortized O(1).

**Q3. What is the difference between Count and Capacity?**
`Count` is the number of items. `Capacity` is the size of the internal array. Capacity is always greater than or equal to Count.

**Q4. Why prefer Dictionary over Hashtable?**
Dictionary is type-safe, needs no boxing or casting, and is faster. Hashtable exists only for backward compatibility.

**Q5. How does Dictionary find a value in O(1)?**
It hashes the key with `GetHashCode` to pick a bucket, then uses `Equals` to find the exact key among the few entries in that bucket.

**Q6. What happens if two keys have the same hash code?**
That's a collision. Both entries go in the same bucket, and `Equals` tells them apart. Lots of collisions make lookups slower, up to O(n) in the worst case.

**Q7. What happens with `dict["missing"]` and with `hashtable["missing"]`?**
Dictionary throws `KeyNotFoundException`. Hashtable returns `null`. With a dictionary, use `TryGetValue` to look up safely.

**Q8. What's the difference between `dict.Add(k, v)` and `dict[k] = v`?**
`Add` throws if the key already exists. The indexer adds the key, or overwrites its value if it exists.

**Q9. Is Dictionary thread-safe?**
No. Use `ConcurrentDictionary` when several threads write to it.

**Q10. Is the order of items in a Dictionary guaranteed?**
No. Don't rely on it. Use `SortedDictionary` for sorted keys.

---

Up: [Collections & Generics](README.md) · Next: [Sets, Sorted Collections, Queue, Stack, LinkedList](02-Sets-Sorted-Queue-Stack-LinkedList.md)

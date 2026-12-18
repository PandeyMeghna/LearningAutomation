# Array vs ArrayList vs List\<T>, Dictionary vs Hashtable

## What Is This About?

When a program has to keep **many items together** (a list of orders, a set of users, a table of prices), it stores them in a **collection**. C# has many collections, and this note covers the five most basic ones, in two groups:

- **Items by position** (first, second, third...): `Array`, `ArrayList`, `List<T>`
- **Items by key** (find the price of product "P101"): `Hashtable`, `Dictionary<TKey, TValue>`

`ArrayList` and `Hashtable` come from .NET 1.0, before C# had **generics**. They store everything as `object`, so they are slow and not type-safe. `List<T>` and `Dictionary<TKey, TValue>` are their modern replacements.

**Short version:** use an **array** when the size is fixed, **`List<T>`** for a list that grows, and **`Dictionary`** for fast lookup by key. You'll only meet `ArrayList` and `Hashtable` in old code.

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

An array is a **fixed-size** block of items of the same type, stored **next to each other** in memory. You choose the size when you create it, and that size never changes.

```csharp
int[] nums = new int[3];          // size fixed at 3, all values start at 0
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

### Common methods

| Method / Property | What it does in simple words |
|---|---|
| `arr.Length` | How many slots the array has |
| `arr[i]` | Read or write the item at position `i` |
| `Array.Sort(arr)` | Sorts the items in place |
| `Array.IndexOf(arr, x)` | Position of `x`, or `-1` if not found |
| `Array.Reverse(arr)` | Reverses the order |
| `Array.Resize(ref arr, n)` | Makes a new array of size `n` and copies the items |

### Where arrays are used in real projects

- **Reading files and network data.** `File.ReadAllBytes("photo.jpg")` returns a `byte[]`. Buffers for streams are arrays.
- **Fixed data and built-in APIs.** `string.Split(',')` returns `string[]`, `Main(string[] args)` receives the command-line arguments, and lookup tables of known size, like `string[] months = { "Jan", "Feb", ... }`, are arrays.

```csharp
string csvLine = "101,Laptop,55000";
string[] parts = csvLine.Split(',');   // ["101", "Laptop", "55000"]
string productName = parts[1];         // "Laptop"
```

---

## 3. ArrayList (old, avoid)

`ArrayList` is a growable list that stores everything as **`object`**, so you can put anything in it.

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

### Where you'll see ArrayList in real projects

- **Old .NET Framework code** (written around 2002–2005) that you have to maintain. When you touch it, replacing `ArrayList` with `List<T>` is usually a safe improvement.
- **Old APIs that return it.** Some older libraries and WinForms or WebForms code still pass `ArrayList` around.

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

### Common methods

| Method | What it does in simple words | Example (`names = [Ana, Bob]`) |
|---|---|---|
| `Add(x)` | Put `x` at the **end** | `Add("Cid")` → `[Ana, Bob, Cid]` |
| `Insert(i, x)` | Put `x` at position `i`, push the rest right | `Insert(0, "Zed")` → `[Zed, Ana, Bob]` |
| `Remove(x)` | Remove the **first** `x` found. Returns `true`/`false` | `Remove("Ana")` → `[Bob]` |
| `RemoveAt(i)` | Remove the item at position `i` | `RemoveAt(0)` → `[Bob]` |
| `Contains(x)` | Is `x` in the list? (checks one by one) | `Contains("Bob")` → `true` |
| `IndexOf(x)` | Position of `x`, or `-1` | `IndexOf("Bob")` → `1` |
| `Find(predicate)` | First item that matches a condition | `Find(n => n.StartsWith("B"))` → `"Bob"` |
| `Sort()` | Sort in place | |
| `Count` | How many items are in the list | `2` |
| `Clear()` | Remove everything | `[]` |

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

### Where List\<T> is used in real projects

- **Data from a database or API**, like a list of orders, customers or products: `List<Order> orders = await db.Orders.ToListAsync();`
- **Building results step by step**, like collecting validation errors or the items in a shopping cart.

```csharp
var errors = new List<string>();
if (string.IsNullOrEmpty(user.Email)) errors.Add("Email is required");
if (user.Age < 18)                    errors.Add("Must be 18 or older");

if (errors.Count > 0) return BadRequest(errors);
```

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

A dictionary stores **key → value** pairs, like a real dictionary that maps a word to its meaning. Given the key, it finds the value in **O(1)** on average, without checking every item.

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

### Common methods

| Method / Property | What it does in simple words |
|---|---|
| `dict[key] = value` | Add the key, or **overwrite** it if it exists |
| `dict[key]` | Get the value. **Throws** if the key is missing |
| `Add(key, value)` | Add a new key. **Throws** if the key already exists |
| `TryAdd(key, value)` | Add only if the key is new. Returns `true`/`false`, never throws |
| `TryGetValue(key, out v)` | Safe get: returns `true` and the value, or `false` |
| `ContainsKey(key)` | Is this key present? (fast, O(1)) |
| `ContainsValue(v)` | Is this value present? (slow, O(n), checks all values) |
| `Remove(key)` | Delete the key and its value |
| `Keys` / `Values` | All the keys / all the values |
| `Count` | Number of key-value pairs |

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

### Where Dictionary is used in real projects

- **In-memory cache or lookup table.** Keep products by ID, so you don't call the database again and again.
- **Speeding up "match two lists".** Instead of a nested loop (O(n²)), turn one list into a dictionary first (O(n)).

```csharp
// Find each order's customer. 10,000 orders × 10,000 customers
// Slow: nested search, about 100 million checks
foreach (var o in orders)
    o.Customer = customers.First(c => c.Id == o.CustomerId);

// Fast: build the dictionary once, then each lookup is O(1)
Dictionary<int, Customer> customersById = customers.ToDictionary(c => c.Id);
foreach (var o in orders)
    o.Customer = customersById[o.CustomerId];
```

- **Counting things**, like how many times each word appears, or how many orders each status has:

```csharp
var counts = new Dictionary<string, int>();
foreach (var word in words)
    counts[word] = counts.GetValueOrDefault(word) + 1;
```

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

### Where you'll see Hashtable in real projects

- **Old .NET Framework code** and old libraries written before generics. Replace it with `Dictionary` when you can.
- **Old "thread-safe" code.** Some old code used `Hashtable.Synchronized(...)` for thread safety. Today you'd use `ConcurrentDictionary` instead.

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

### Q1. What is the difference between Array, ArrayList and List\<T>?

> **Answer:** An **array** has a fixed size. **ArrayList** grows, but it stores `object`, so it boxes values and needs casts. **List\<T>** grows and is type-safe with no boxing. Use `List<T>` by default.

```csharp
int[] arr = new int[3];          // fixed size 3
ArrayList al = new ArrayList();  // al.Add(1) boxes, al.Add("x") is also allowed
List<int> list = new List<int>(); // list.Add("x") is a compile error
```

---

### Q2. How does List\<T> grow internally?

> **Answer:** It keeps an internal array. When `Count` reaches `Capacity`, it allocates a new array **twice the size** and copies the items over. That's why `Add` is amortized O(1).

```text
Capacity 4 [A][B][C][D]  → Add(E) →  Capacity 8 [A][B][C][D][E][ ][ ][ ]
```

---

### Q3. What is the difference between Count and Capacity?

> **Answer:** `Count` is the number of items you added. `Capacity` is the size of the internal array. Capacity is always greater than or equal to Count.

```csharp
var list = new List<int>(10);  // Capacity = 10, Count = 0
list.Add(1);                   // Capacity = 10, Count = 1
```

---

### Q4. Why prefer Dictionary over Hashtable?

> **Answer:** Dictionary is **type-safe**, needs **no boxing or casting**, and is **faster**. Hashtable exists only for backward compatibility.

---

### Q5. How does Dictionary find a value in O(1)?

> **Answer:** It hashes the key with `GetHashCode()` to jump directly to a **bucket**, then uses `Equals()` to find the exact key among the few entries in that bucket. It never scans the whole collection.

---

### Q6. What happens if two keys have the same hash code?

> **Answer:** That's a **collision**. Both entries go in the same bucket, and `Equals` tells them apart. Lots of collisions make lookups slower, up to O(n) in the worst case.

---

### Q7. What happens with a missing key?

> **Answer:** Dictionary **throws** `KeyNotFoundException`. Hashtable **returns `null`**. With a dictionary, use `TryGetValue` to look up safely.

```csharp
var d = new Dictionary<string, int>();
// int x = d["missing"];                 // KeyNotFoundException

if (d.TryGetValue("missing", out int v))  // safe: no exception
    Console.WriteLine(v);
```

---

### Q8. `dict.Add(k, v)` vs `dict[k] = v`?

| | `Add(k, v)` | `dict[k] = v` |
|---|---|---|
| Key is new | Adds | Adds |
| Key already exists | **Throws** `ArgumentException` | **Overwrites** the value |

---

### Q9. Is Dictionary thread-safe?

> **Answer:** **No.** Use `ConcurrentDictionary` when several threads write to it.

---

### Q10. Is the order of items in a Dictionary guaranteed?

> **Answer:** **No.** Don't rely on it. Use `SortedDictionary` for sorted keys.

---

### Q11. How would you speed up matching items between two big lists?

> **Answer:** Convert one list to a dictionary with `ToDictionary`, then look each item up in O(1). That changes O(n × m) into O(n + m).

```csharp
var byId = customers.ToDictionary(c => c.Id);
foreach (var o in orders) o.Customer = byId[o.CustomerId];
```

---

Up: [Collections & Generics](README.md) · Next: [Sets, Sorted Collections, Queue, Stack, LinkedList](02-Sets-Sorted-Queue-Stack-LinkedList.md)

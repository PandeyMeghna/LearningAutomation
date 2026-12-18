# IEnumerable vs ICollection vs IList vs IReadOnly\*, IEnumerator, Iterators and yield return

## What Is This About?

All collections in .NET (`List`, `HashSet`, `Dictionary`, arrays...) implement a shared set of **interfaces**. Each interface describes **what you are allowed to do** with a collection:

- **`IEnumerable<T>`**: "you can loop over me"
- **`ICollection<T>`**: "...and you can count, add and remove"
- **`IList<T>`**: "...and you can use an index like `[0]`"
- **`IReadOnly*`**: "you can read, but not change"

Why care? Choosing the right interface for **method parameters and return types** makes your code flexible and safe, and interviewers ask about it a lot.

The second half explains **how `foreach` actually works**. It uses a cursor called **`IEnumerator`**, and the `yield return` keyword lets you build your own sequences in a few lines, producing items **one at a time, only when asked** (lazy).

---

## 1. The Interface Ladder

Each level adds more abilities on top of the one below it.

```mermaid
flowchart BT
    A["IEnumerable&lt;T&gt;<br/>loop with foreach"] 
    B["ICollection&lt;T&gt;<br/>+ Count, Add, Remove, Contains, Clear"] --> A
    C["IList&lt;T&gt;<br/>+ this[index], IndexOf, Insert, RemoveAt"] --> B
    D["IDictionary&lt;K,V&gt;<br/>+ this[key], ContainsKey, TryGetValue"] --> B
    E["IReadOnlyCollection&lt;T&gt;<br/>+ Count"] --> A
    F["IReadOnlyList&lt;T&gt;<br/>+ this[index] (get only)"] --> E
    G["IReadOnlyDictionary&lt;K,V&gt;<br/>+ this[key], TryGetValue (read only)"] --> E
```

| Interface | Can loop | Count | Add/Remove | Index `[i]` | Implemented by |
|---|---|---|---|---|---|
| `IEnumerable<T>` | ✔ | ✘ (LINQ `Count()` loops) | ✘ | ✘ | Everything, LINQ results, `yield` methods |
| `ICollection<T>` | ✔ | ✔ | ✔ | ✘ | List, HashSet, Dictionary, LinkedList |
| `IList<T>` | ✔ | ✔ | ✔ | ✔ | List, arrays |
| `IReadOnlyCollection<T>` | ✔ | ✔ | ✘ | ✘ | List, HashSet, Queue, Stack |
| `IReadOnlyList<T>` | ✔ | ✔ | ✘ | ✔ (get) | List, arrays, ImmutableList |
| `IReadOnlyDictionary<K,V>` | ✔ | ✔ | ✘ | by key (get) | Dictionary, FrozenDictionary |

---

## 2. Which Type Should a Method Use?

**Rule:** accept the *smallest* interface you need and return the *most useful* type you can promise.

```csharp
// Parameter: I only loop, so accept IEnumerable<T>.
// Now callers can pass List, array, HashSet, LINQ query...
decimal Total(IEnumerable<decimal> prices) => prices.Sum();

// Return: callers may need Count and index, but must not modify it.
public IReadOnlyList<Order> GetOrders() => _orders;

// Return IEnumerable when the result is lazy/streamed.
public IEnumerable<string> ReadLines(string path) { ... }
```

### Where this is used in real projects

- **Service and repository methods.** `IEnumerable<Product> GetActiveProducts()`, or `IReadOnlyList<Order>` when callers need `Count` or an index.
- **Protecting internal lists.** A class exposes its items as read-only, so outside code can't add to them directly:

```csharp
public class Cart
{
    private readonly List<CartItem> _items = new();
    public IReadOnlyList<CartItem> Items => _items;   // read only from outside

    public void AddItem(CartItem item)                 // the only way to add
    {
        if (item.Quantity <= 0) throw new ArgumentException("Invalid quantity");
        _items.Add(item);
    }
}
```

> **IReadOnly\* means a read-only *view*, not immutable.** The owner can still change the underlying list, and a caller could cast it back to `List<T>`. For data that truly never changes, see [Immutable and Frozen](06-Concurrent-Immutable-and-Time-Complexity.md).

```csharp
var list = new List<int> { 1, 2 };
IReadOnlyList<int> view = list;
list.Add(3);
Console.WriteLine(view.Count);   // 3, the view sees the change
((List<int>)view).Add(4);        // compiles and works, so this is not real protection
// Safer: return list.AsReadOnly()  (a ReadOnlyCollection<T> wrapper)
```

---

## 3. IEnumerator: How foreach Really Works

`IEnumerable<T>` has one method, `GetEnumerator()`. It returns an `IEnumerator<T>`, a **cursor** that walks the items one by one, like your finger moving down a list.

```csharp
public interface IEnumerator<T> : IDisposable
{
    T Current { get; }   // item at the cursor
    bool MoveNext();     // move to next item, false when finished
    void Reset();        // rarely used
}
```

| Member | Simple meaning |
|---|---|
| `MoveNext()` | "Move my finger to the next item." Returns `false` when there are no more |
| `Current` | "What item is my finger on right now?" |
| `Dispose()` | "I'm done, clean up." `foreach` calls it automatically |

The compiler turns `foreach` into this:

```csharp
foreach (var x in list) Console.WriteLine(x);

// becomes roughly:
using (var e = list.GetEnumerator())
{
    while (e.MoveNext())
    {
        var x = e.Current;
        Console.WriteLine(x);
    }
}
```

```text
 [ 10 | 20 | 30 ]
 ^ start (before first)
MoveNext() → true,  Current = 10
MoveNext() → true,  Current = 20
MoveNext() → true,  Current = 30
MoveNext() → false  → loop ends
```

Key points:
- `foreach` doesn't strictly need the interface. Any type with a public `GetEnumerator()` method works ("duck typing"). `List<T>` returns a **struct** enumerator, which means no allocation.
- **You can't modify a collection during `foreach`.** It throws `InvalidOperationException: Collection was modified`. The list keeps a version number and the enumerator checks it.

```csharp
foreach (var n in nums)
    if (n < 0) nums.Remove(n);       // throws

nums.RemoveAll(n => n < 0);          // fix 1
for (int i = nums.Count - 1; i >= 0; i--)   // fix 2: loop backward
    if (nums[i] < 0) nums.RemoveAt(i);
```

---

## 4. yield return: Iterators Made Easy

Writing an `IEnumerator` class by hand is long. `yield return` makes the **compiler write it for you**.

```csharp
IEnumerable<int> GetEvens(int max)
{
    for (int i = 0; i <= max; i += 2)
        yield return i;      // hand back one item, pause here
}

foreach (var n in GetEvens(6))
    Console.Write(n + " ");  // 0 2 4 6
```

### It is lazy (deferred execution)

The method body **doesn't run when you call it**. It runs piece by piece, each time `foreach` asks for the next item.

```csharp
IEnumerable<int> Numbers()
{
    Console.WriteLine("start");
    yield return 1;
    Console.WriteLine("after 1");
    yield return 2;
    Console.WriteLine("end");
}

var seq = Numbers();          // prints NOTHING yet
foreach (var n in seq)
    Console.WriteLine($"got {n}");
```

```text
Output:
start
got 1
after 1
got 2
end
```

```mermaid
sequenceDiagram
    participant F as foreach
    participant M as Numbers()
    F->>M: MoveNext()
    M-->>F: runs until yield return 1 (pause)
    F->>M: MoveNext()
    M-->>F: resumes, runs until yield return 2 (pause)
    F->>M: MoveNext()
    M-->>F: resumes to the end → false
```

Behind the scenes, the compiler generates a hidden class: a **state machine** that remembers where it paused and the values of its local variables.

### yield break: stop early

```csharp
IEnumerable<int> UntilNegative(IEnumerable<int> src)
{
    foreach (var x in src)
    {
        if (x < 0) yield break;   // end the sequence
        yield return x;
    }
}
```

### Why use yield?

- **Memory.** Items are produced one at a time, so the whole list is never stored. This is great for big files or endless sequences.
- **Speed to first result.** The caller can start working right away.
- **Stop early.** With `.Take(5)` or a `break`, the rest is never computed.

### Where yield is used in real projects

- **Reading big files line by line**, like a 2 GB log or CSV file, without loading it all into memory.
- **Paging through an API**: fetch page 1, hand out its items, then fetch page 2 only if the caller wants more.

```csharp
IEnumerable<string> ReadErrorLines(string path)
{
    foreach (var line in File.ReadLines(path))   // File.ReadLines is lazy too
        if (line.Contains("ERROR"))
            yield return line;
}

var firstTen = ReadErrorLines("app.log").Take(10).ToList(); // stops reading after 10 matches
```

### Gotchas

| Gotcha | Explanation |
|---|---|
| Runs again on each loop | Enumerating twice runs the method twice. Call `.ToList()` if you need the results more than once. |
| Validation is delayed | `throw` for bad arguments only fires when looping starts, not when the method is called. Put the checks in a non-iterator wrapper method. |
| No `yield` in a `try` that has a `catch` | `try/finally` is allowed (the finally runs when the loop ends or is disposed). |
| No `ref` / `out` parameters | Iterator methods can't have them. |
| Return types | Must be `IEnumerable<T>`, `IEnumerator<T>` or `IAsyncEnumerable<T>` (the async version is consumed with `await foreach`). |

---

## 5. Multiple Enumeration Trap

```csharp
IEnumerable<User> users = db.Users.Where(u => u.Active); // query, not data!

if (users.Any())                 // run #1
    Console.WriteLine(users.Count()); // run #2 (database hit twice)

var list = users.ToList();       // run once, store the results
```

---

## 6. Interview Questions

### Q1. IEnumerable vs ICollection vs IList?

| | IEnumerable\<T> | ICollection\<T> | IList\<T> |
|---|---|---|---|
| Loop (`foreach`) | ✔ | ✔ | ✔ |
| `Count`, `Add`, `Remove`, `Contains` | ✘ | ✔ | ✔ |
| Index `[i]`, `Insert`, `RemoveAt` | ✘ | ✘ | ✔ |

> **Answer:** Each one adds abilities to the one before it: **loop** → **count/add/remove** → **index**.

---

### Q2. Which type should a method parameter be?

> **Answer:** The **smallest** interface you need, usually `IEnumerable<T>`. Then the method accepts any collection.

```csharp
void PrintAll(IEnumerable<string> items) { foreach (var i in items) Console.WriteLine(i); }

PrintAll(new List<string> { "a" });   // works
PrintAll(new[] { "b" });              // works
PrintAll(new HashSet<string> { "c" }); // works
```

---

### Q3. Is IReadOnlyList\<T> immutable?

> **Answer:** **No.** It's a read-only **view**. The original list can still change, and the caller can cast it back. Use immutable or frozen collections for true immutability.

```csharp
var list = new List<int> { 1 };
IReadOnlyList<int> ro = list;
list.Add(2);                 // ro.Count is now 2
```

---

### Q4. How does foreach work internally?

> **Answer:** It calls `GetEnumerator()`, then loops `while (MoveNext())`, reading `Current` each time, and disposes the enumerator at the end.

```csharp
using var e = list.GetEnumerator();
while (e.MoveNext()) Console.WriteLine(e.Current);
```

---

### Q5. Can you remove items inside foreach?

> **Answer:** **No.** It throws `InvalidOperationException` because the collection's version changed. Use `RemoveAll`, a backward `for` loop, or loop over a copy.

```csharp
nums.RemoveAll(n => n < 0);                 // best
foreach (var n in nums.ToList()) nums.Remove(n);   // loop over a copy
```

---

### Q6. What does yield return do?

> **Answer:** It returns **one item** and **pauses** the method. The method resumes on the next `MoveNext()`. The compiler generates a state-machine class that implements `IEnumerator`.

---

### Q7. What is deferred execution?

> **Answer:** The code doesn't run until you **start looping**. LINQ queries and `yield` methods are deferred. `ToList()`, `Count()` and `First()` force execution.

```csharp
var query = nums.Where(n => n > 5);  // nothing runs yet
nums.Add(10);
var result = query.ToList();         // runs now, and includes 10
```

---

### Q8. yield return vs returning a List?

| | `yield return` | `return list` |
|---|---|---|
| When work happens | As items are requested (lazy) | All at once, up front |
| Memory | One item at a time | Whole list in memory |
| Can stop early | Yes | No, everything is computed already |
| Looping twice | Runs the code again | Reuses the stored list |

---

### Q9. What is yield break?

> **Answer:** It ends the iterator early, like `return` in a normal method.

---

### Q10. IEnumerable vs IQueryable?

> **Answer:** `IEnumerable` runs LINQ **in memory**, using C# code. `IQueryable` builds an **expression tree** that a provider like EF Core translates to **SQL**, so the filtering happens in the database. See [LINQ](../../04-Data-Access/02-LINQ/README.md).

```csharp
IQueryable<User> q = db.Users.Where(u => u.Active);  // WHERE runs in SQL
IEnumerable<User> e = db.Users.AsEnumerable().Where(u => u.Active); // loads ALL users, then filters in memory
```

---

Prev: [Sets, Sorted, Queue, Stack, LinkedList](02-Sets-Sorted-Queue-Stack-LinkedList.md) · Next: [IComparable, IComparer, IEqualityComparer](04-Comparers-and-Equality.md)

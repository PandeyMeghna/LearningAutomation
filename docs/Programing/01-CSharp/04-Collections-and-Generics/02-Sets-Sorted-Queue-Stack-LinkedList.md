# HashSet, SortedSet, SortedDictionary, SortedList, Queue, Stack, LinkedList

## What Is This About?

`List<T>` and `Dictionary` cover most needs, but sometimes you need a collection with a **special rule**:

- **No duplicates allowed.** "Keep a list of unique email addresses." → **Sets** (`HashSet`, `SortedSet`)
- **Always kept in sorted order.** "Show the leaderboard sorted by score." → **Sorted collections** (`SortedSet`, `SortedDictionary`, `SortedList`)
- **A fixed order of taking items out.** "Process orders in the order they arrived" or "Undo the last action first." → **Queue**, **Stack**, **LinkedList**, **PriorityQueue**

Each of these collections is built for its rule, so it does that job faster and more clearly than a plain `List<T>`. This note shows how each one works, what its methods do, and where it's used in real projects.

---

## 1. The Big Picture

| Collection | What it is | Internally | Ordered? | Duplicates? |
|---|---|---|---|---|
| `HashSet<T>` | Unique items | Hash table | No | No |
| `SortedSet<T>` | Unique items, sorted | Red-black tree | Yes | No |
| `SortedDictionary<K,V>` | Key → value, sorted by key | Red-black tree | Yes | No duplicate keys |
| `SortedList<K,V>` | Key → value, sorted by key | Two sorted arrays | Yes | No duplicate keys |
| `Queue<T>` | First In, First Out | Circular array | Insertion order | Yes |
| `Stack<T>` | Last In, First Out | Array | Insertion order | Yes |
| `LinkedList<T>` | Chain of nodes | Doubly linked list | Insertion order | Yes |
| `PriorityQueue<T,P>` | Lowest priority out first | Min-heap | By priority | Yes |

---

## 2. HashSet\<T>

A set of **unique** items with **O(1)** add, remove and `Contains`. It works like a dictionary that has keys only. If you add something that's already there, it is simply ignored.

```csharp
var tags = new HashSet<string> { "c#", "dotnet" };
bool added = tags.Add("c#");     // false: already there, nothing is added
tags.Add("linq");
bool has = tags.Contains("linq"); // O(1), much faster than List.Contains (O(n))
```

### Methods explained

| Method | What it does in simple words | Example (`a = {1,2,3}`, `b = {2,3,4}`) |
|---|---|---|
| `Add(x)` | Add `x` if it's not already there. Returns `true` if added, `false` if it was a duplicate | `a.Add(3)` → `false` |
| `Remove(x)` | Take `x` out | `a.Remove(1)` → `{2,3}` |
| `Contains(x)` | Is `x` in the set? (very fast) | `a.Contains(2)` → `true` |
| `UnionWith(b)` | Add everything from `b` (A ∪ B) | `a` → `{1,2,3,4}` |
| `IntersectWith(b)` | Keep only the items in **both** (A ∩ B) | `a` → `{2,3}` |
| `ExceptWith(b)` | Remove the items that are in `b` (A − B) | `a` → `{1}` |
| `SymmetricExceptWith(b)` | Keep items in one set but **not both** | `a` → `{1,4}` |
| `IsSubsetOf(b)` | Is every item of `a` also in `b`? | `{2,3}.IsSubsetOf(b)` → `true` |
| `Overlaps(b)` | Do they share at least one item? | `true` |

> These methods **change the set in place**. LINQ's `Union` / `Intersect` return a **new** sequence instead.

### Where HashSet is used in real projects

- **Removing duplicates**, like unique emails from an imported Excel file.
- **Fast "have I seen this already?" checks**, like skipping already-processed order IDs or visited pages in a web crawler.

```csharp
var processedIds = new HashSet<int>();
foreach (var msg in messages)
{
    if (!processedIds.Add(msg.Id))   // Add returns false = duplicate
        continue;                    // skip messages we already handled
    Process(msg);
}
```

---

## 3. SortedSet\<T>

Unique items that are **always kept sorted**. It is built on a balanced binary tree (a red-black tree), so operations are **O(log n)**.

```csharp
var scores = new SortedSet<int> { 50, 10, 40, 10 };
// scores = {10, 40, 50}   (sorted, duplicate removed)

Console.WriteLine(scores.Min);   // 10
Console.WriteLine(scores.Max);   // 50
var range = scores.GetViewBetween(20, 50); // {40, 50}
```

```text
        40
       /  \
     10    50      balanced tree, so in-order walk = sorted
```

### Methods explained

| Method / Property | What it does in simple words |
|---|---|
| `Add`, `Remove`, `Contains` | Same as HashSet, but O(log n) |
| `Min` / `Max` | Smallest / largest item |
| `GetViewBetween(low, high)` | Only the items between `low` and `high` |
| `Reverse()` | Walk the items from largest to smallest |

### Where SortedSet is used in real projects

- **Unique values that must always be shown sorted**, like the distinct categories or tags in a dropdown.
- **"Top" or range queries**, like time slots between 10:00 and 12:00, or the lowest available seat number.

---

## 4. SortedDictionary vs SortedList

Both are **key → value** collections that keep their **keys sorted**. The difference is how they store them.

```csharp
var sd = new SortedDictionary<string, int> { ["b"] = 2, ["a"] = 1 };
var sl = new SortedList<string, int>       { ["b"] = 2, ["a"] = 1 };

foreach (var kv in sd) Console.WriteLine(kv.Key); // a, b
Console.WriteLine(sl.Keys[0]);                    // "a"  (index access, SortedList only)
```

```text
SortedDictionary (tree)        SortedList (two arrays)
        "b"                    Keys:   [ "a" | "b" | "c" ]
       /   \                   Values: [  1  |  2  |  3  ]
     "a"   "c"                 lookup = binary search
```

The methods are the same as `Dictionary` (`Add`, `TryGetValue`, `Remove`, `ContainsKey`, `[key]`). The only difference is that looping returns the keys **in sorted order**. `SortedList` also has `Keys[i]`, `Values[i]` and `IndexOfKey(key)`.

| | SortedDictionary | SortedList |
|---|---|---|
| Internal structure | Red-black tree | Two sorted arrays |
| Lookup | O(log n) | O(log n), binary search |
| Insert / remove (random) | **O(log n)** | **O(n)** (items shift) |
| Memory | More (a node per item) | **Less** |
| Access by index | No | Yes: `Keys[i]`, `Values[i]` |
| Best when | Lots of inserts and removes | Data is mostly read, or added in sorted order |

### Where they are used in real projects

- **Reports grouped by date or name**, like daily sales totals that must print in date order: `SortedDictionary<DateTime, decimal>`.
- **Small, mostly read-only sorted lookups**, like tax slabs or price tiers loaded once: `SortedList<decimal, decimal>`.

---

## 5. Queue\<T>: FIFO (First In, First Out)

Like a line at a ticket counter: the first person in is the first person served. New items join at the **back**, and items leave from the **front**.

```csharp
var queue = new Queue<string>();
queue.Enqueue("A");   // add to back
queue.Enqueue("B");
queue.Enqueue("C");

string next = queue.Peek();     // "A" (look, don't remove)
string served = queue.Dequeue(); // "A" (remove from front)
queue.TryDequeue(out var x);    // safe: false if empty
```

### Methods explained

| Method | Simple meaning | Real-life version |
|---|---|---|
| `Enqueue(x)` | Add `x` at the **back** of the line | A new person joins the end of the line |
| `Dequeue()` | **Remove and return** the item at the **front** | The person at the front is served and leaves |
| `Peek()` | **Look at** the front item, without removing it | "Who's next?" without serving them |
| `TryDequeue(out x)` | Like `Dequeue`, but returns `false` instead of crashing when empty | "Serve the next person, if there is anyone" |
| `TryPeek(out x)` | Safe `Peek` | |
| `Count` | How many items are waiting | Length of the line |
| `Contains(x)` | Is `x` somewhere in the line? (O(n)) | |
| `Clear()` | Empty the queue | |

### Step by step

```text
Enqueue("A")   →  front [ A ] back
Enqueue("B")   →  front [ A | B ] back
Enqueue("C")   →  front [ A | B | C ] back
Peek()         →  returns "A"            front [ A | B | C ] back  (unchanged)
Dequeue()      →  returns "A"            front [ B | C ] back
Dequeue()      →  returns "B"            front [ C ] back
```

Internally it uses a **circular array** (head and tail indexes wrap around), so both ends are O(1).

### Where Queue is used in real projects

- **Processing jobs in arrival order**, like print jobs, emails to send, or uploaded files to convert.
- **Breadth-first search (BFS)**, like finding the shortest path in a graph or walking a tree level by level.

```csharp
var emailQueue = new Queue<Email>();
emailQueue.Enqueue(welcomeMail);
emailQueue.Enqueue(invoiceMail);

while (emailQueue.TryDequeue(out var mail))
    Send(mail);                 // sent in the same order they were added
```

---

## 6. Stack\<T>: LIFO (Last In, First Out)

Like a pile of plates: the last plate placed on top is the first one taken. You only ever work with the **top**.

```csharp
var stack = new Stack<string>();
stack.Push("A");
stack.Push("B");
stack.Push("C");

string top = stack.Peek(); // "C"
string popped = stack.Pop(); // "C"
stack.TryPop(out var y);   // safe version
```

### Methods explained

| Method | Simple meaning | Real-life version |
|---|---|---|
| `Push(x)` | Put `x` on **top** | Put a plate on the pile |
| `Pop()` | **Remove and return** the **top** item | Take the top plate |
| `Peek()` | **Look at** the top item, without removing it | Look at the top plate |
| `TryPop(out x)` / `TryPeek(out x)` | Safe versions, return `false` when empty | |
| `Count` | How many items | Height of the pile |

### Step by step

```text
Push("A")  →  [A]          (top is on the right)
Push("B")  →  [A, B]
Push("C")  →  [A, B, C]
Peek()     →  "C"          [A, B, C]  unchanged
Pop()      →  "C"          [A, B]
Pop()      →  "B"          [A]
```

```text
   Push ↓   ↑ Pop
      │ C │  ← top
      │ B │
      │ A │
      └───┘
```

### Where Stack is used in real projects

- **Undo / back navigation**, like Ctrl+Z in an editor or the browser back button.
- **Checking nested structure**, like validating that brackets `({[ ]})` or HTML tags are balanced. The method call stack works the same way.

```csharp
var undo = new Stack<string>();
undo.Push("typed 'Hello'");
undo.Push("made text bold");

Console.WriteLine($"Undo: {undo.Pop()}");  // "made text bold", the last action is undone first
```

> `Dequeue()` / `Pop()` / `Peek()` on an empty collection throw `InvalidOperationException`. Use the `Try...` versions.

---

## 7. LinkedList\<T>

A **doubly linked list**: each item sits in a **node**, and each node points to the **previous** and **next** node. The items are not stored next to each other in memory.

```text
null ◄─ [prev|A|next] ⇄ [prev|B|next] ⇄ [prev|C|next] ─► null
         First                              Last
```

```csharp
var list = new LinkedList<string>();
list.AddLast("A");
list.AddLast("C");
LinkedListNode<string> nodeA = list.First!;
list.AddAfter(nodeA, "B");    // O(1) because we already have the node
list.AddFirst("Start");
list.Remove(nodeA);           // O(1) with a node reference
// list[1]  -> no indexer! You must walk the nodes: O(n)
```

### Methods explained

| Method / Property | What it does in simple words |
|---|---|
| `AddFirst(x)` / `AddLast(x)` | Add at the start / end. O(1) |
| `AddAfter(node, x)` / `AddBefore(node, x)` | Add right next to a node you already have. O(1) |
| `Remove(node)` | Remove that node. O(1) |
| `Remove(x)` | Find `x` first, then remove it. O(n) |
| `RemoveFirst()` / `RemoveLast()` | Remove from either end. O(1) |
| `First` / `Last` | The first / last **node** |
| `node.Next` / `node.Previous` / `node.Value` | Move along the chain / read the value |
| `Find(x)` | Walk the list to find the node holding `x`. O(n) |

| | List\<T> | LinkedList\<T> |
|---|---|---|
| Access by index | O(1) | O(n), no indexer |
| Insert/remove at the **ends** | O(1) end / O(n) start | O(1) |
| Insert/remove in the **middle** | O(n) (shift) | O(1) **if you have the node** |
| Memory | Compact | Extra 2 pointers per node |
| CPU cache-friendly | Yes | No (nodes are scattered) |

> In practice `List<T>` is usually faster, even for inserts, because of CPU caching. Use `LinkedList<T>` only when you hold node references and do lots of middle inserts and removes.

### Where LinkedList is used in real projects

- **LRU cache** (least recently used). Move an item to the front on every use and drop the last one when the cache is full (see Q9 below).
- **Playlists or ordered steps** where items are often moved or inserted next to the current one.

---

## 8. PriorityQueue\<TElement, TPriority> (.NET 6+)

Items come out by **priority** (lowest number first), not by insertion order. Think of a hospital emergency room: the most urgent patient is treated first, whoever arrived first.

```csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low", 5);
pq.Enqueue("urgent", 1);
pq.Enqueue("normal", 3);

Console.WriteLine(pq.Dequeue()); // "urgent"
Console.WriteLine(pq.Dequeue()); // "normal"
```

| Method | What it does in simple words |
|---|---|
| `Enqueue(item, priority)` | Add an item with a priority number |
| `Dequeue()` | Remove and return the item with the **lowest** priority number |
| `Peek()` | See that item without removing it |
| `TryDequeue(out item, out priority)` | Safe version |

It is a min-heap: Enqueue and Dequeue are O(log n).
**Real-world uses:** job schedulers (urgent jobs first), shortest-path algorithms (Dijkstra), and support tickets ordered by severity.

---

## 9. Which One Should I Use?

```mermaid
flowchart TD
    A{"What do you need?"} --> B["Unique items"]
    A --> C["Sorted key/value"]
    A --> D["Order of processing"]
    B --> B1{"Need sorted?"}
    B1 -->|No| B2["HashSet&lt;T&gt;"]
    B1 -->|Yes| B3["SortedSet&lt;T&gt;"]
    C --> C1{"Many inserts/removes?"}
    C1 -->|Yes| C2["SortedDictionary"]
    C1 -->|"No, mostly reads"| C3["SortedList"]
    D --> D1["First in first out → Queue&lt;T&gt;"]
    D --> D2["Last in first out → Stack&lt;T&gt;"]
    D --> D3["By priority → PriorityQueue"]
    D --> D4["Insert in middle via node → LinkedList&lt;T&gt;"]
```

---

## 10. Interview Questions

### Q1. List.Contains vs HashSet.Contains?

> **Answer:** `List.Contains` checks every item one by one, so it is **O(n)**. `HashSet.Contains` jumps to the item using its hash, so it is **O(1)**. Use a HashSet for frequent lookups.

```csharp
var list = Enumerable.Range(0, 1_000_000).ToList();
var set  = list.ToHashSet();

list.Contains(999_999);  // checks up to 1,000,000 items
set.Contains(999_999);   // about 1 step
```

---

### Q2. HashSet vs SortedSet?

| | HashSet\<T> | SortedSet\<T> |
|---|---|---|
| Unique items | Yes | Yes |
| Order | None | Always sorted |
| Speed | O(1) | O(log n) |
| Internals | Hash table | Red-black tree |

---

### Q3. SortedDictionary vs SortedList?

> **Answer:** Both keep keys sorted. **SortedDictionary** is a tree: inserts and removes are O(log n), but it uses more memory. **SortedList** is two sorted arrays: it uses less memory and supports index access, but random inserts are O(n).

---

### Q4. How do you remove duplicates from a list?

```csharp
var nums = new List<int> { 1, 1, 2, 3, 3 };

var unique1 = new HashSet<int>(nums);     // {1, 2, 3}
var unique2 = nums.Distinct().ToList();   // [1, 2, 3], keeps the original order
```

---

### Q5. Queue vs Stack?

| | Queue\<T> | Stack\<T> |
|---|---|---|
| Rule | FIFO: First In, First Out | LIFO: Last In, First Out |
| Add | `Enqueue` (to the back) | `Push` (on top) |
| Remove | `Dequeue` (from the front) | `Pop` (from the top) |
| Real-world example | Print jobs, order processing | Undo, back button |

---

### Q6. What is the difference between Peek and Dequeue (or Pop)?

> **Answer:** `Peek` only **looks** at the next item and leaves it in place. `Dequeue` / `Pop` **remove** it.

```csharp
var q = new Queue<int>(new[] { 1, 2 });
q.Peek();     // 1, Count is still 2
q.Dequeue();  // 1, Count is now 1
```

---

### Q7. What happens if you Pop an empty Stack?

> **Answer:** It throws `InvalidOperationException`. Use `TryPop` instead.

```csharp
var s = new Stack<int>();
// s.Pop();                       // InvalidOperationException
if (s.TryPop(out int top)) { }    // safe: returns false
```

---

### Q8. When would you use LinkedList over List?

> **Answer:** When you keep **references to nodes** and need many O(1) inserts or removes in the middle, as in an LRU cache. Otherwise `List<T>` is faster thanks to cache-friendly memory. Also note that LinkedList has **no indexer**: reaching the nth item is O(n).

---

### Q9. How would you implement an LRU cache?

> **Answer:** Use a `Dictionary` for O(1) lookup, plus a `LinkedList` that keeps the order of use. On access, move the node to the front. When the cache is full, remove the last node.

```csharp
class LruCache<K, V> where K : notnull
{
    private readonly int _capacity;
    private readonly Dictionary<K, LinkedListNode<(K Key, V Val)>> _map = new();
    private readonly LinkedList<(K Key, V Val)> _order = new();

    public LruCache(int capacity) => _capacity = capacity;

    public V? Get(K key)
    {
        if (!_map.TryGetValue(key, out var node)) return default;
        _order.Remove(node);          // O(1)
        _order.AddFirst(node);        // most recently used goes to the front
        return node.Value.Val;
    }

    public void Put(K key, V val)
    {
        if (_map.TryGetValue(key, out var old)) _order.Remove(old);
        else if (_map.Count == _capacity)
        {
            _map.Remove(_order.Last!.Value.Key);   // evict the least recently used
            _order.RemoveLast();
        }
        _map[key] = _order.AddFirst((key, val));
    }
}
```

---

### Q10. How do you process items by priority?

> **Answer:** Use `PriorityQueue<TElement, TPriority>` (.NET 6+). The item with the lowest priority value comes out first.

---

Prev: [Array, List, Dictionary, Hashtable](01-Array-List-Dictionary-Hashtable.md) · Next: [Collection Interfaces, IEnumerator and yield](03-Collection-Interfaces-and-Iterators.md)

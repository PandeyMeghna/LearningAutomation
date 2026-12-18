# HashSet, SortedSet, SortedDictionary, SortedList, Queue, Stack, LinkedList

**In one line:** **sets** hold unique items, **sorted** collections keep items in order, and **Queue / Stack / LinkedList** control the order you add and remove items in.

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

A set of **unique** items with **O(1)** add, remove and `Contains`. It works like a dictionary that has keys only.

```csharp
var tags = new HashSet<string> { "c#", "dotnet" };
bool added = tags.Add("c#");     // false: already there, nothing is added
tags.Add("linq");
bool has = tags.Contains("linq"); // O(1), much faster than List.Contains (O(n))
```

### Set operations

```csharp
var a = new HashSet<int> { 1, 2, 3 };
var b = new HashSet<int> { 2, 3, 4 };

a.UnionWith(b);          // a = {1,2,3,4}       (A ∪ B)
// a.IntersectWith(b);   // a = {2,3}           (A ∩ B)
// a.ExceptWith(b);      // a = {1}             (A − B)
// a.SymmetricExceptWith(b); // a = {1,4}       (in one but not both)
bool sub = new HashSet<int>{2,3}.IsSubsetOf(b); // true
```

> These methods **change the set in place**. LINQ's `Union` / `Intersect` return a **new** sequence instead.

Use it to remove duplicates, to make fast "have I seen this?" checks, or for set math.

```csharp
var unique = new HashSet<int>(new[] { 1, 1, 2, 3, 3 }); // {1,2,3}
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

---

## 4. SortedDictionary vs SortedList

Both keep **keys sorted**. The difference is how they store them.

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

| | SortedDictionary | SortedList |
|---|---|---|
| Internal structure | Red-black tree | Two sorted arrays |
| Lookup | O(log n) | O(log n), binary search |
| Insert / remove (random) | **O(log n)** | **O(n)** (items shift) |
| Memory | More (a node per item) | **Less** |
| Access by index | No | Yes: `Keys[i]`, `Values[i]` |
| Best when | Lots of inserts and removes | Data is mostly read, or added in sorted order |

---

## 5. Queue\<T>: FIFO (First In, First Out)

Like a line at a ticket counter: the first person in is the first person served.

```csharp
var queue = new Queue<string>();
queue.Enqueue("A");   // add to back
queue.Enqueue("B");
queue.Enqueue("C");

string next = queue.Peek();     // "A" (look, don't remove)
string served = queue.Dequeue(); // "A" (remove from front)
queue.TryDequeue(out var x);    // safe: false if empty
```

```text
 Dequeue ◄── [ A | B | C ] ◄── Enqueue
            front      back
```

Internally it uses a **circular array** (head and tail indexes wrap around), so both ends are O(1).
Use it for task processing, BFS (breadth-first search), and message buffers.

---

## 6. Stack\<T>: LIFO (Last In, First Out)

Like a pile of plates: the last plate placed is the first one taken.

```csharp
var stack = new Stack<string>();
stack.Push("A");
stack.Push("B");
stack.Push("C");

string top = stack.Peek(); // "C"
string popped = stack.Pop(); // "C"
stack.TryPop(out var y);   // safe version
```

```text
   Push ↓   ↑ Pop
      │ C │  ← top
      │ B │
      │ A │
      └───┘
```

Use it for undo/redo, matching brackets, DFS (depth-first search), and expression evaluation.

> `Dequeue()` / `Pop()` / `Peek()` on an empty collection throw `InvalidOperationException`. Use the `Try...` versions.

---

## 7. LinkedList\<T>

A **doubly linked list**: each node points to the **previous** and **next** node. The items are not stored next to each other in memory.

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

| | List\<T> | LinkedList\<T> |
|---|---|---|
| Access by index | O(1) | O(n), no indexer |
| Insert/remove at the **ends** | O(1) end / O(n) start | O(1) |
| Insert/remove in the **middle** | O(n) (shift) | O(1) **if you have the node** |
| Memory | Compact | Extra 2 pointers per node |
| CPU cache-friendly | Yes | No (nodes are scattered) |

> In practice `List<T>` is usually faster, even for inserts, because of CPU caching. Use `LinkedList<T>` only when you hold node references and do lots of middle inserts and removes. LRU caches are a good example.

---

## 8. Bonus: PriorityQueue\<TElement, TPriority> (.NET 6+)

Items come out by **priority** (lowest value first), not by insertion order.

```csharp
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low", 5);
pq.Enqueue("urgent", 1);
pq.Enqueue("normal", 3);

Console.WriteLine(pq.Dequeue()); // "urgent"
```

It is a min-heap: Enqueue and Dequeue are O(log n).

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

**Q1. List.Contains vs HashSet.Contains?**
`List.Contains` checks every item, so it is O(n). `HashSet.Contains` uses hashing, so it is O(1). Use a HashSet for frequent lookups.

**Q2. HashSet vs SortedSet?**
Both hold unique items. HashSet is unordered with O(1) operations. SortedSet keeps items sorted using a red-black tree, with O(log n) operations.

**Q3. SortedDictionary vs SortedList?**
SortedDictionary is a tree, so inserts and removes are O(log n), but it uses more memory. SortedList is two sorted arrays, so it uses less memory and supports index access, but random inserts are O(n).

**Q4. How do you remove duplicates from a list?**
`new HashSet<T>(list)` or `list.Distinct().ToList()`.

**Q5. Queue vs Stack?**
Queue is FIFO (`Enqueue` / `Dequeue`). Stack is LIFO (`Push` / `Pop`).

**Q6. What happens if you Pop an empty Stack?**
It throws `InvalidOperationException`. Use `TryPop` instead.

**Q7. When would you use LinkedList over List?**
When you keep references to nodes and need many O(1) inserts or removes in the middle, as in an LRU cache. Otherwise `List<T>` is faster thanks to cache-friendly memory.

**Q8. Does LinkedList have an indexer?**
No. To reach the nth item you have to walk the nodes, which is O(n).

**Q9. How would you implement an LRU cache?**
Use a `Dictionary<key, LinkedListNode>` for O(1) lookup, plus a `LinkedList` that keeps usage order. On access, move the node to the front. When the cache is full, remove the last node.

**Q10. How do you get items by priority?**
`PriorityQueue<TElement, TPriority>` (.NET 6+). The lowest priority value comes out first.

---

Prev: [Array, List, Dictionary, Hashtable](01-Array-List-Dictionary-Hashtable.md) · Next: [Collection Interfaces, IEnumerator and yield](03-Collection-Interfaces-and-Iterators.md)

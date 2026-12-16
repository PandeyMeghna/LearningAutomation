# Stack vs Heap, and How the GC Cleans Up

**In one line:** the **stack** is small, fast memory for method calls that cleans itself. The **heap** is big memory for objects, cleaned by the **Garbage Collector (GC)**.

---

## 1. A Simple Analogy

- **Stack = a pile of plates.** You only add or remove from the top. When a method finishes, its plate is removed right away.
- **Heap = a big storeroom.** You can keep boxes there as long as someone knows where they are. A cleaner (the GC) comes from time to time and throws out boxes nobody needs.

---

## 2. What Goes Where

| Stack | Heap |
|---|---|
| Local variables and parameters | Objects created with `new` (class instances) |
| Value-type data of those locals (`int`, `bool`, structs) | Arrays and strings |
| The **address** part of reference variables | Boxed values |

```csharp
void Demo()
{
    int count = 1;                 // stack
    var c = new Customer();        // c (the address) on stack, Customer object on heap
}
```

```mermaid
flowchart LR
    subgraph STACK["Stack"]
        A["count = 1"]
        B["c = 0x1000"]
    end
    subgraph HEAP["Heap"]
        O["Customer object at 0x1000"]
    end
    B --> O
```

---

## 3. How the Stack Works

Every method call gets a **frame** on the stack. When the method returns, the frame is removed and its local variables are gone.

```csharp
static void Main()
{
    int a = 5;
    int result = Square(a);
}

static int Square(int n)
{
    int sq = n * n;
    return sq;
}
```

```text
 1. Main starts      2. Square called      3. Square returns
┌──────────────┐    ┌──────────────┐      ┌──────────────┐
│              │    │ Square       │      │              │
│              │    │ n = 5        │      │              │
│              │    │ sq = 25      │      │              │
├──────────────┤    ├──────────────┤      ├──────────────┤
│ Main         │    │ Main         │      │ Main         │
│ a = 5        │    │ a = 5        │      │ a = 5        │
│              │    │              │      │ result = 25  │
└──────────────┘    └──────────────┘      └──────────────┘
                                          Square frame removed
```

No cleanup work is needed. That's why the stack is so fast.

---

## 4. How the Heap Works

```csharp
Customer c1 = new Customer();   // object created on heap
Customer c2 = c1;               // c2 points to the same object
c1 = null;                      // object still used by c2
c2 = null;                      // nobody points to it now -> garbage
```

```text
After c2 = c1:          c1 ──► [Customer] ◄── c2

After both are null:    c1 = null, c2 = null
                        [Customer]   <- nobody points here, GC will remove it
```

You never delete heap objects yourself. The GC does it.

---

## 5. Advantages and Disadvantages

| | Advantages | Disadvantages |
|---|---|---|
| **Stack** | Very fast. Cleans itself automatically. Each thread has its own, so it's thread-safe. | Small (about 1 MB per thread). Data is lost when the method ends. Too deep recursion causes `StackOverflowException`. |
| **Heap** | Large. Objects can live after the method ends. Objects can be shared between methods and threads. | Slower to manage. Needs the GC, which takes time and can pause the app. |

**Why both?** Temporary data that dies with the method goes on the fast stack. Data that must live longer, be shared, or is big goes on the heap.

---

## 6. How the Garbage Collector Works

The GC looks for objects that **nothing in the program can reach anymore**, and frees them.

It starts from **roots**: local variables on the stack, static fields, and a few others. Anything it can reach from a root is alive. Everything else is garbage.

```mermaid
flowchart LR
    A["1. Mark<br/>Find all objects reachable<br/>from roots"] --> B["2. Sweep<br/>Unreached objects<br/>are garbage"]
    B --> C["3. Compact<br/>Move live objects together<br/>to remove gaps"]
```

```text
Before:   [A][B dead][C][D dead][E]
After:    [A][C][E][.... free space ....]
```

**When does it run?** Automatically, mostly when the heap area for new objects fills up. You don't control the exact time.

---

## 7. Generations: Why the GC Is Fast

Most objects are used for a very short time (a temp string, a DTO in a request). So the GC splits the heap into **generations**:

| Generation | What's in it | How often cleaned |
|---|---|---|
| Gen 0 | New objects | Very often (cheap) |
| Gen 1 | Survived one GC | Often |
| Gen 2 | Long-lived objects (caches, singletons) | Rarely (expensive) |

```mermaid
flowchart LR
    N["new object"] --> G0["Gen 0"]
    G0 -->|survives| G1["Gen 1"]
    G1 -->|survives| G2["Gen 2"]
```

There is also the **Large Object Heap (LOH)** for big objects (85,000 bytes or more, e.g. big arrays). It is cleaned only with Gen 2.

---

## 8. What the GC Does Not Clean

The GC frees **memory** only. Files, database connections and network sockets must be closed by you. These classes implement `IDisposable`, and you use `using` to close them automatically:

```csharp
using var file = new StreamWriter("log.txt");
file.WriteLine("Hello");
// file is closed here automatically
```

### Can .NET apps still have memory leaks?

Yes, when you **keep references by mistake**, so the GC thinks the objects are still needed:
- Subscribing to an event and never unsubscribing
- Adding to a `static` list and never removing
- A cache that never removes old items

---

## 9. Interview Questions

**Q1. What is the difference between stack and heap?**
The stack stores method frames (local variables, parameters) per thread; it's fast and cleaned automatically when a method returns. The heap stores objects; it's shared, larger, and cleaned by the garbage collector.

**Q2. Where is a reference type stored?**
The object is on the heap. The variable that holds its address is usually on the stack (if it's a local variable).

**Q3. What is the garbage collector?**
It automatically frees heap memory used by objects that are no longer reachable from the program.

**Q4. What are GC generations?**
Gen 0, 1 and 2. New objects start in Gen 0, which is cleaned often. Objects that survive move to older generations, which are cleaned less often. This makes GC faster because most objects die young.

**Q5. Should you call `GC.Collect()`?**
Almost never. The GC decides the best time itself. Forcing it usually hurts performance.

**Q6. What causes `StackOverflowException`?**
Usually infinite recursion (a method calling itself without stopping). It can't be caught; the app crashes.

**Q7. What is the difference between `Dispose` and a finalizer?**
`Dispose` is called by your code (or `using`) and frees resources immediately. A finalizer (`~MyClass()`) is called by the GC at some unknown later time. Prefer `Dispose`.

**Q8. Can a .NET application leak memory?**
Yes, if objects stay referenced by mistake: event handlers not removed, growing static collections, caches without limits.

---

Prev: [Value vs Reference Types](01-Value-vs-Reference-Types.md) · Next: [Boxing & Unboxing](03-Boxing-and-Unboxing.md)

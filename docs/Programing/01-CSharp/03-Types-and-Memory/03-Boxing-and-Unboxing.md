# Boxing and Unboxing

**In one line:** **boxing** puts a value type (like `int`) inside an object on the heap. **Unboxing** takes the value back out.

---

## 1. A Simple Analogy

You have a coin (`int`). A counter only accepts boxes (`object`). So you put the coin in a box (**boxing**). Later someone opens the box and takes the coin out (**unboxing**).

```mermaid
flowchart LR
    A["int i = 42<br/>(stack)"] -->|"boxing<br/>object o = i;"| B["Box on heap<br/>holds 42"]
    B -->|"unboxing<br/>int j = (int)o;"| C["int j = 42<br/>(stack)"]
```

---

## 2. Simple Example

```csharp
int i = 42;

object o = i;      // boxing   (automatic)
int j = (int)o;    // unboxing (you must cast)

i = 100;
Console.WriteLine(o);  // 42  -> the box has its own copy
Console.WriteLine(j);  // 42
```

| Line | What happens |
|---|---|
| `object o = i;` | A new object is created on the heap and 42 is **copied** into it |
| `int j = (int)o;` | C# checks the box holds an `int`, then **copies** 42 out |
| `i = 100;` | Only `i` changes. The box is a separate copy. |

```text
 STACK               HEAP
┌──────────┐
│ i = 42   │        ┌──────────────┐
│ o = ─────┼──────► │ Box: int 42  │
│ j = 42   │        └──────────────┘
└──────────┘
```

---

## 3. Why Do We Need Boxing?

In C#, **everything is an `object`**, even `int`. But an `int` is just a plain value, not a real object on the heap. When some code expects an `object`, C# wraps the value in a box so it fits.

So boxing lets you pass **any value** to code that works with `object`.

Common places where this happens:

| Situation | Example |
|---|---|
| Assigning to `object` | `object o = 5;` |
| Old collections (before generics) | `ArrayList list = new(); list.Add(5);` |
| Methods that take `object` | `string.Format("{0}", 5);` |
| Treating a struct as an interface | `IComparable c = 5;` |

---

## 4. Why Boxing Is Bad for Performance

Each box:
- creates a new object on the heap,
- copies the value,
- later must be cleaned by the GC.

In a loop this adds up fast:

```csharp
// Bad: 1,000,000 boxes created
ArrayList list = new ArrayList();
for (int i = 0; i < 1_000_000; i++)
    list.Add(i);              // boxing every time

// Good: no boxing
List<int> list2 = new List<int>();
for (int i = 0; i < 1_000_000; i++)
    list2.Add(i);             // stored as plain ints
```

**The fix is generics.** `List<int>` knows it holds ints, so it never needs to box. That's one of the main reasons generics were added to C#. They also give type safety:

```csharp
ArrayList old = new ArrayList();
old.Add("hello");             // compiles, no error
int x = (int)old[0];          // crashes at runtime

List<int> nums = new List<int>();
// nums.Add("hello");         // compile error, caught early
```

---

## 5. Unboxing Rule: Use the Exact Type

You must unbox to the **same type** that was boxed.

```csharp
object o = 42;                // boxed int

int a = (int)o;               // OK
long b = (long)o;             // InvalidCastException: box holds int, not long
long c = (long)(int)o;        // OK: unbox to int first, then convert

object n = null;
int d = (int)n;               // NullReferenceException
```

```mermaid
flowchart TD
    A["(int)o"] --> B{"Is o null?"}
    B -->|Yes| C["NullReferenceException"]
    B -->|No| D{"Does the box hold an int?"}
    D -->|Yes| E["OK, value copied out"]
    D -->|No| F["InvalidCastException"]
```

---

## 6. How to Avoid Boxing

- Use generic collections: `List<T>`, `Dictionary<TKey, TValue>` instead of `ArrayList`, `Hashtable`.
- Use generic methods instead of `object` parameters.
- Use string interpolation `$"Total: {count}"` instead of `string.Format`.
- For your own structs, implement `IEquatable<T>` so comparisons don't box.

---

## 7. Interview Questions

**Q1. What is boxing and unboxing?**
Boxing converts a value type to `object` by creating a heap object and copying the value into it. Unboxing extracts the value back with an explicit cast.

**Q2. Which is implicit and which is explicit?**
Boxing is implicit (`object o = 5;`). Unboxing is explicit (`int x = (int)o;`).

**Q3. Why do we need boxing?**
Because in C# every type derives from `object`. Boxing lets value types be used where an `object` (or interface) is expected.

**Q4. Why should we avoid boxing?**
It creates heap objects and copies data, which costs time and memory and makes the GC work more. In loops it can noticeably slow the app.

**Q5. What happens: `object o = 10; long l = (long)o;`?**
`InvalidCastException`. You must unbox to the exact type: `(long)(int)o`.

**Q6. How do generics help?**
`List<int>` stores ints directly without converting them to `object`, so there's no boxing. Generics also catch type mistakes at compile time.

**Q7. What's the output?**
```csharp
int x = 10;
object o = x;
x = 20;
Console.WriteLine(o);
```
`10`. The box holds a copy made at the time of boxing.

**Q8. Does casting a struct to an interface cause boxing?**
Yes. `IComparable c = 5;` boxes, because interfaces are reference types.

---

Prev: [Stack vs Heap & GC](02-Stack-vs-Heap-and-Garbage-Collection.md) · Next: [Pass by Value, ref, out](04-Pass-by-Value-ref-out.md)

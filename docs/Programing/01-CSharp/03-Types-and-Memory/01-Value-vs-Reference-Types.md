# Value Types vs Reference Types

**In one line:** a **value type** variable holds the **data itself**. A **reference type** variable holds an **address** that points to the data.

---

## 1. A Simple Analogy

- **Value type = a photocopy.** You give a friend a copy of your notes. They scribble on it. Your notes are fine.
- **Reference type = a house address.** You give a friend your address. They go and paint the house. Your house is painted too.

```mermaid
flowchart LR
    subgraph V["Value type"]
        A["a = 10"]
        B["b = 10 (separate copy)"]
    end
    subgraph R["Reference type"]
        P1["p1"] --> OBJ["Person object<br/>Name = Asha"]
        P2["p2"] --> OBJ
    end
```

---

## 2. Which Types Are Which

| Value types | Reference types |
|---|---|
| `int`, `long`, `double`, `decimal` | `class` (your own classes) |
| `bool`, `char`, `byte` | `string` |
| `struct` (`DateTime`, `Guid`, your structs) | `object` |
| `enum` | Arrays (`int[]`, `string[]`) |
| `int?` (nullable) | `interface`, `delegate` |
| Tuples like `(int, string)` | `record` |

Note: `int[]` is a **reference type**, even though `int` is a value type. Every array is an object.

---

## 3. The Key Difference: What Happens When You Copy

### Value type: the copy is independent

```csharp
struct Point { public int X; }

Point a = new Point { X = 1 };
Point b = a;          // copies the data
b.X = 100;

Console.WriteLine(a.X); // 1    -> a did not change
Console.WriteLine(b.X); // 100
```

### Reference type: both variables share one object

```csharp
class PointClass { public int X; }

PointClass a = new PointClass { X = 1 };
PointClass b = a;     // copies only the address
b.X = 100;

Console.WriteLine(a.X); // 100  -> a changed too (same object)
Console.WriteLine(b.X); // 100
```

The two examples are identical except `struct` vs `class`. That one word changes the result.

---

## 4. How It Looks in Memory

```csharp
int age = 30;
Point pt = new Point { X = 5 };
PointClass pc = new PointClass { X = 5 };
```

```text
   STACK                              HEAP
┌──────────────────┐
│ age  = 30        │   value stored directly
├──────────────────┤
│ pt.X = 5         │   struct data stored directly
├──────────────────┤             ┌───────────────────┐
│ pc   = 0x2000 ───┼───────────► │ PointClass object │
└──────────────────┘             │ X = 5             │
                                 └───────────────────┘
```

- `age` and `pt` hold their values directly.
- `pc` holds only an address. The real object is on the heap.
- Heap objects also carry some extra hidden info (type info and a header, 16 bytes on 64-bit). Value types don't have this, so they're lighter.

More on stack and heap: [Stack vs Heap & GC](02-Stack-vs-Heap-and-Garbage-Collection.md)

---

## 5. A Common Myth

**Myth:** "Value types always live on the stack."

**Truth:** value types live **where they are declared**.

| Where the value type is declared | Where it lives |
|---|---|
| Local variable in a method | Stack |
| Field inside a class | Heap (inside that object) |
| Element of an array | Heap (inside the array) |

```csharp
class Order
{
    public int Quantity;   // int, but it lives on the heap inside the Order object
}
```

Objects of reference types are always on the heap.

---

## 6. Special Case: `string`

`string` is a **reference type**, but it *behaves* like a value type because it can't be changed (immutable). Every "change" creates a new string.

```csharp
string s1 = "hello";
string s2 = s1;       // both point to the same string
s2 = s2 + " world";   // creates a NEW string for s2

Console.WriteLine(s1); // hello  -> s1 not affected
```

Also, `==` on strings compares the **text**, not the address.

---

## 7. Other Differences

| | Value type | Reference type |
|---|---|---|
| Default value | `0`, `false`, etc. | `null` |
| Can be `null`? | No (only with `int?`) | Yes |
| Inheritance | No (can only implement interfaces) | Yes |
| Cleaned up by | Goes away with its container | Garbage Collector |
| `==` by default | Compares values | Compares addresses (same object?) |

```csharp
var p1 = new PointClass { X = 1 };
var p2 = new PointClass { X = 1 };
Console.WriteLine(p1 == p2);  // False: two different objects, even with same data
```

---

## 8. When to Use struct vs class

Use a **struct** when the type is:
- small (a few fields),
- a single value (like a point, money, colour),
- not changed after creation.

Use a **class** for everything else, especially things with an identity like `Customer` or `Order`.

---

## 9. Interview Questions

**Q1. What is the difference between value type and reference type?**
A value type stores the data directly; copying it creates an independent copy. A reference type stores an address to an object on the heap; copying it copies the address, so both variables point to the same object.

**Q2. Is `string` a value type?**
No, it's a reference type. It behaves like a value type because it's immutable and `==` compares content.

**Q3. Is `int[]` a value type?**
No. All arrays are reference types.

**Q4. Are value types always stored on the stack?**
No. Local value-type variables are usually on the stack, but a value-type field inside a class lives on the heap with that object. Array elements are on the heap too.

**Q5. Can a struct inherit from another struct or class?**
No. Structs can't inherit, but they can implement interfaces.

**Q6. What's the output?**
```csharp
struct S { public int V; }
var list = new List<S> { new S { V = 1 } };
var item = list[0];
item.V = 5;
Console.WriteLine(list[0].V);
```
`1`. `list[0]` returns a copy of the struct, so changing `item` doesn't change the list.

**Q7. When would you choose a struct over a class?**
For small, simple, immutable values (like coordinates or money) where you want to avoid heap allocations.

---

Next: [Stack vs Heap & GC](02-Stack-vs-Heap-and-Garbage-Collection.md)

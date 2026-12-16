# struct vs class (and record)

**In one line:** a `struct` is a **value type** (copying it copies the data). A `class` is a **reference type** (copying it copies the address, so both variables share one object).

Background: [Value vs Reference Types](01-Value-vs-Reference-Types.md)

---

## 1. Quick Comparison

| | struct | class |
|---|---|---|
| Type kind | Value type | Reference type |
| Where it lives | Where it is declared (local variable = stack, field in a class = inside that object) | Object on the heap, variable holds a reference |
| Assignment `b = a` | Copies the data | Copies the reference (same object) |
| Default value | Never null (all fields zeroed) | `null` |
| Inheritance | Cannot inherit (can implement interfaces) | Can inherit and be inherited |
| Parameterless constructor | Always exists (you can't remove it) | Only if you don't write another constructor |
| Cleaned up by | Goes away with its container | Garbage Collector |
| Best for | Small, simple values | Objects with identity and behavior |

---

## 2. The Key Difference: Copy vs Share

```csharp
struct PointS { public int X, Y; }
class  PointC { public int X, Y; }

var s1 = new PointS { X = 1, Y = 1 };
var s2 = s1;                 // COPY of the data
s2.X = 99;
Console.WriteLine(s1.X);     // 1   -> s1 unchanged

var c1 = new PointC { X = 1, Y = 1 };
var c2 = c1;                 // same object, two names
c2.X = 99;
Console.WriteLine(c1.X);     // 99  -> c1 changed too
```

It also matters when passing to a method:

```csharp
void MoveS(PointS p) { p.X += 10; }   // changes a copy, caller sees nothing
void MoveC(PointC p) { p.X += 10; }   // changes the real object
```

---

## 3. Why Do We Need Both?

- **class** models things that have an **identity** and change over time: `Customer`, `BrowserSession`, `TestRunner`. You usually want one shared object.
- **struct** models a small **value**: a coordinate, a colour, an amount of money. Two structs with the same data are "the same thing", and there is no heap allocation per instance. That means less work for the Garbage Collector when you create many of them.

---

## 4. When to Use Which

**Use a struct when ALL of these are true:**
- It represents a single value (point, colour, money, date range).
- It is small (guideline: about 16 bytes or less).
- It does not change after creation (immutable).
- You don't need inheritance.

**Use a class when:**
- It has behavior or lots of data.
- It changes over time.
- You need inheritance or polymorphism.
- You need to share one instance in many places.
- It is large (copying a big struct on every assignment or method call is slow).

**Default to `class`.** Use `struct` only for small immutable values, ideally when you have a reason (like performance).

---

## 5. Realistic Example

```csharp
// struct: tiny immutable value
public readonly struct Coordinate
{
    public double Lat { get; }
    public double Lon { get; }

    public Coordinate(double lat, double lon)
    {
        Lat = lat;
        Lon = lon;
    }
}

// class: has identity, state and behavior
public class TestRun
{
    public string Name { get; set; }
    public List<string> Results { get; } = new();
    public Coordinate Location { get; set; }

    public void AddResult(string result) => Results.Add(result);
}
```

`readonly struct` tells the compiler the struct can never change, which avoids the bugs in section 6.

---

## 5b. Real-World Uses of Structs

**Built into .NET (you already use these):**

| Struct | What it represents |
|---|---|
| `int`, `double`, `bool`, `char`, `decimal` | Basic number and flag types |
| `DateTime`, `DateTimeOffset`, `TimeSpan` | Dates and durations |
| `Guid` | Unique IDs |
| `Nullable<T>` (`int?`) | A value that may be missing |
| `KeyValuePair<K,V>` | One entry when looping over a `Dictionary` |
| `Span<T>`, `ReadOnlySpan<T>` | A view over memory, no copying, no allocation |
| `ValueTuple` `(int, string)` | Returning multiple values from a method |
| `CancellationToken` | Passed everywhere in async code |
| `enum` types | Every enum is a struct underneath |

**Where you would write your own:**

1. **Money, units, measurements** (small values where same data = same thing)

```csharp
public readonly record struct Money(decimal Amount, string Currency);
public readonly record struct Temperature(double Celsius);
```

2. **Strongly typed IDs** (very common in modern C#, no heap allocation)

```csharp
public readonly record struct OrderId(Guid Value);
public readonly record struct CustomerId(Guid Value);

void Ship(OrderId order, CustomerId customer) { }
// Ship(customerId, orderId);   // compile error: can't mix them up
```

3. **Coordinates, sizes, colors**, like `System.Drawing.Point`, `Color`, or Unity's `Vector3`.

4. **High-volume data.** An array of structs is stored in one contiguous block. An array of class objects is an array of pointers to scattered heap objects.

```csharp
struct Tick { public long Time; public double Price; }
Tick[] ticks = new Tick[1_000_000];   // one block, no per-item objects
```

Games (millions of vectors per second), trading and telemetry, and parsers (`Span<T>`, `ValueTask`) use this to avoid garbage.

5. **Returning several values without a class**

```csharp
(int Passed, int Failed) RunTests() => (8, 2);
var (passed, failed) = RunTests();
```

**In an automation project:**
- A step result: `readonly record struct StepResult(string Name, bool Passed, TimeSpan Duration)`
- Screen positions for clicks or image comparison: a `Pixel` or `Rect` struct
- Strongly typed IDs for test cases or users
- Retry settings: `readonly record struct RetryPolicy(int Count, TimeSpan Delay)`

Page objects, drivers and test runners stay as classes.

**Don't use a struct for** anything with identity or behavior (`Customer`, `HttpClient`, `DbContext`), or anything large or mutable.

---

## 6. Gotchas

**1. Changing a struct inside a list does not work**

```csharp
var list = new List<PointS> { new PointS { X = 1 } };
// list[0].X = 5;        // compile error: it would change a temporary copy

var p = list[0];         // copy
p.X = 5;
list[0] = p;             // put the changed copy back
```

**2. Mutable structs cause confusing bugs.** Prefer `readonly struct`.

**3. Boxing.** Putting a struct into an `object` or an interface variable allocates it on the heap (boxing). You lose the benefit and add cost. See [Boxing and Unboxing](03-Boxing-and-Unboxing.md).

**4. Big structs are slow.** Every assignment and every by-value method call copies all the fields.

What this means:

```csharp
class  BigClass  { public long A, B, C, D, E, F, G, H; }   // 64 bytes of data
struct BigStruct { public long A, B, C, D, E, F, G, H; }   // 64 bytes of data

void ProcessC(BigClass x) { }
void ProcessS(BigStruct x) { }

ProcessC(obj);   // copies only the reference (8 bytes), however big the class is
ProcessS(s);     // copies all 64 bytes into the method
var t = s;       // copies all 64 bytes again
```

It adds up in loops, return values and collections:

```csharp
for (int i = 0; i < 10_000_000; i++)
    ProcessS(s);               // 10 million copies of 64 bytes

BigStruct Get() => s;          // copies on return
var item = list[0];            // copies the struct out of the list
foreach (var x in bigStructs)  // copies each element into x
```

A small struct like `Point { int X, Y }` (8 bytes) is as cheap to copy as a reference. That is where the "about 16 bytes or less" guideline comes from. Past that size, copying can cost more than the heap allocation you were trying to avoid.

How to avoid it:
- Make it a class if it is large (simplest fix).
- Pass by reference with `in` (works best with `readonly struct`): `void Process(in BigStruct x)` passes a pointer, so nothing is copied.
- Keep structs small (two `int`s, one `Guid`).

---

## 7. Where record Fits

A `record` is a class (or struct) designed for **data that compares by content**.

```csharp
public record Person(string Name, int Age);          // record class (reference type)
public readonly record struct Money(decimal Amount); // record struct (value type)

var a = new Person("Asha", 30);
var b = new Person("Asha", 30);

Console.WriteLine(a == b);              // True  -> compares the values
var c = a with { Age = 31 };            // makes a changed copy, a is untouched
```

| | class | struct | record (class) |
|---|---|---|---|
| Type kind | Reference | Value | Reference |
| `==` by default | Same object? | Not defined for `==` (`Equals` compares fields, slowly) | Same values? |
| Good for | Entities with identity | Small values | DTOs, immutable data |

---

## 8. Interview Questions

**Q1. What is the difference between a struct and a class?**
A struct is a value type: copying it copies the data. A class is a reference type: copying it copies the reference, so both variables point to the same object. Structs can't inherit; classes can.

**Q2. When would you use a struct?**
For a small, immutable, single-value type like a coordinate, colour or money amount, where avoiding heap allocations helps.

**Q3. Does a struct always live on the stack?**
No. It lives where it is declared. A struct field inside a class lives on the heap with that object.

**Q4. Can a struct be null?**
Not by itself. Use `int?` / `Nullable<T>` (for your own struct, `MyStruct?`) if you need null.

**Q5. Can a struct inherit from a class or another struct?**
No, but it can implement interfaces.

**Q6. Why is a mutable struct a bad idea?**
Because every assignment and method call works on a copy, so changes are lost silently. Example: `list[0].X = 5` doesn't even compile for a `List<struct>`.

**Q7. What is the output?**

```csharp
struct S { public int V; }
class  C { public int V; }

void Change(S s, C c) { s.V = 10; c.V = 10; }

var s = new S { V = 1 };
var c = new C { V = 1 };
Change(s, c);
Console.WriteLine($"{s.V} {c.V}");
```

`1 10`. The struct was copied into the method, the class was shared.

**Q8. What is the difference between a record and a class?**
A record (class) compares by value, has a built-in `with` copy and a nice `ToString`. It's meant for immutable data. A normal class compares by reference unless you write your own equality.

---

Previous: [Pass by Value vs ref/out](04-Pass-by-Value-ref-out.md)

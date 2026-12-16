---
tags: [csharp, basics, interview, enums, structs, arrays]
---

# Enums, Structs and Arrays

> These three are grouped together because they're the basic **"shaped data"** types: **enums** name a set of integers, **structs** are lightweight value objects, and **arrays** are fixed-size contiguous blocks. Each has sharp edges that senior interviews like to test.

## Table of Contents

- [[#1. Enums Fundamentals]]
- [[#2. Flags Enums]]
- [[#3. Enum Pitfalls in Real Systems]]
- [[#4. Structs Fundamentals]]
- [[#5. Struct Pitfalls and Advanced Structs]]
- [[#6. Arrays Fundamentals]]
- [[#7. Arrays Advanced and Performance]]
- [[#8. Interview Questions]]
- [[#9. Key Takeaways and Cheat Sheet]]

---

## 1. Enums Fundamentals

```csharp
public enum OrderStatus : byte     // underlying type: int by default; any integral type is allowed
{
    Unknown   = 0,                 // ⭐ always define a meaningful 0 (it's the default value)
    Pending   = 1,
    Paid      = 2,
    Shipped   = 3,
    Cancelled = 99
}
```

**What it is internally:** a **value type** that derives from `System.Enum` (which derives from `ValueType`). At runtime it's **just its underlying integer**. The names exist only as metadata.

| Operation | Code | Notes |
|---|---|---|
| To the number | `(int)OrderStatus.Paid` → `2` | Explicit cast |
| From a number | `(OrderStatus)2` → `Paid` | ⚠️ **No validation**: `(OrderStatus)42` is legal |
| Check that it's defined | `Enum.IsDefined(status)` (.NET 5+ generic overload) | Not valid for flag combinations |
| To a string | `status.ToString()` → `"Paid"` | An undefined value prints as `"42"` |
| Parse | `Enum.TryParse<OrderStatus>("paid", ignoreCase: true, out var s)` | ⚠️ Also accepts numeric strings such as `"42"` |
| All values | `Enum.GetValues<OrderStatus>()` (.NET 5+) | Generic, no cast needed |
| Name | `nameof(OrderStatus.Paid)` | Compile-time, no reflection |

```csharp
// ⚠️ Classic trap: TryParse accepts any number
bool ok = Enum.TryParse("42", out OrderStatus s);   // ok == true, s == (OrderStatus)42
bool valid = ok && Enum.IsDefined(s);               // ✅ validate when the input is untrusted
```

---

## 2. Flags Enums

```csharp
[Flags]
public enum Permissions
{
    None    = 0,
    Read    = 1 << 0,   // 1
    Write   = 1 << 1,   // 2
    Delete  = 1 << 2,   // 4
    Admin   = 1 << 3,   // 8
    Editor  = Read | Write              // named combination
}
```

```text
Bits:   Admin Delete Write Read
         8     4      2     1
Editor = 0     0      1     1   = 3
```

### Bit operations

```csharp
var p = Permissions.Read | Permissions.Write;     // add       → Read, Write
bool canWrite = p.HasFlag(Permissions.Write);     // check     → true
bool canWrite2 = (p & Permissions.Write) != 0;    // check (classic)
p |= Permissions.Delete;                          // grant
p &= ~Permissions.Write;                          // revoke
p ^= Permissions.Admin;                           // toggle

Console.WriteLine(p);                             // "Read, Delete, Admin"
```

| | With `[Flags]` | Without `[Flags]` |
|---|---|---|
| `((Permissions)3).ToString()` | `"Editor"` (or `"Read, Write"` if there were no `Editor` member) | `"3"` |
| Bitwise operations | Work | Also work (the attribute only affects formatting and parsing) |

> ⚠️ **Trap:** `p.HasFlag(Permissions.None)` is **always true**, because `(p & 0) == 0`. Never test for `None` with `HasFlag`. Use `p == Permissions.None`.

> 💡 **Insight:** `HasFlag` used to **box** both operands (slow). Since .NET Core 2.1 it's a **JIT intrinsic** and compiles to a single `AND`, so it's fine to use in modern code.

> 🔥 **Real-world uses:** permissions, feature toggles per tenant, `FileAttributes`, `RegexOptions`, `BindingFlags`. You can store them in a single `int`/`bigint` DB column. For more than 64 flags, or flags that change often, switch to a join table.

---

## 3. Enum Pitfalls in Real Systems

| Pitfall | Consequence | Prevention |
|---|---|---|
| Relying on implicit numbering and then inserting a member in the middle | **Every stored value shifts meaning** (DB rows, message queues) | ⭐ Always give **explicit values** to persisted enums. Never renumber |
| No meaningful `0` member | `default(T)` produces an unnamed value | Define `Unknown = 0` / `None = 0` |
| Trusting casts from external input | Invalid states slip into the domain | Validate with `Enum.IsDefined` at the API boundary |
| Serializing as numbers in public APIs | Clients break when values change; hard to read | `JsonStringEnumConverter` (System.Text.Json) |
| Serializing as strings, then renaming a member | Old payloads no longer parse | Treat names as a contract; use `[JsonStringEnumMemberName]` (.NET 9) to decouple |
| A `switch` expression "covers every enum member" | Still warns **CS8524**, because unnamed values like `(Status)42` are possible | Add `_ => throw new UnreachableException()` |
| Enums with behaviour spread across `switch` statements everywhere | Shotgun surgery when a member is added | Use a **smart enum** (class with static instances) or polymorphism |
| `ToString()` / `Enum.Parse` in hot paths | Reflection-like costs | Cache names, write a `switch`, or use an enum source generator |

```csharp
// Smart enum: behaviour lives with the value
public sealed record ShippingMethod(string Name, decimal BaseCost, int Days)
{
    public static readonly ShippingMethod Standard = new("Standard", 49m, 5);
    public static readonly ShippingMethod Express  = new("Express", 199m, 1);
    public static IReadOnlyList<ShippingMethod> All { get; } = [Standard, Express];
}
```

---

## 4. Structs Fundamentals

```csharp
public readonly struct Point(double x, double y)     // C# 12 primary ctor
{
    public double X { get; } = x;
    public double Y { get; } = y;
    public double DistanceTo(Point other) => Math.Sqrt(Math.Pow(X - other.X, 2) + Math.Pow(Y - other.Y, 2));
}
```

### Struct vs class

| | `struct` | `class` |
|---|---|---|
| Kind | **Value type** | Reference type |
| Assignment / passing | **Copies all the data** | Copies the reference |
| Stored | Inline: on the stack, inside an array, inside another object | On the heap, as a separate object |
| `null` | ❌ (unless `Nullable<T>`) | ✅ |
| Inheritance | ❌ (sealed; can implement interfaces) | ✅ |
| Default equality | **Value-based** (field by field) | **Reference-based** |
| Allocation / GC | None when not boxed | A heap allocation that the GC tracks |
| Parameterless ctor | ✅ C# 10+ (but `default` and `new T[n]` bypass it) | ✅ |

### When to choose a struct (Framework Design Guidelines)

```text
✅ Represents a single small VALUE (Point, Money, DateRange, Color)
✅ Instance size ≤ ~16 bytes (a rule of thumb, because larger structs are expensive to copy)
✅ Immutable
✅ Rarely boxed
❌ Otherwise → class or record
```

### `new S()` vs `default(S)`

```csharp
public struct Config
{
    public int Retries;
    public Config() { Retries = 3; }   // C# 10 explicit parameterless ctor
}

var a = new Config();      // Retries = 3   (ctor runs)
var b = default(Config);   // Retries = 0   (zeroed memory, NO ctor)
var arr = new Config[2];   // both Retries = 0 (no ctor)
```

---

## 5. Struct Pitfalls and Advanced Structs

### ⚠️ Pitfall 1: changing a copy

```csharp
public struct MutablePoint { public int X; }

var list = new List<MutablePoint> { new() };
// list[0].X = 5;                // ❌ CS1612: the indexer returns a COPY
var tmp = list[0]; tmp.X = 5; list[0] = tmp;   // the manual fix

var array = new MutablePoint[1];
array[0].X = 5;                   // ✅ works: an array element is a storage location, not a copy
```

> 🧠 **Memory Tip:** "**Mutable structs are evil.**" Make structs `readonly`, and most of these bugs can't happen.

### ⚠️ Pitfall 2: boxing

```csharp
object o = new Point(1, 2);                                   // boxing: a heap copy of the struct
IFormattable f = 42;                                          // boxing: a struct seen through an interface
void Process<T>(T value) where T : IComparable<T> { }         // ✅ generics avoid boxing (constrained calls)
```

### ⚠️ Pitfall 3: default `Equals` and `GetHashCode` are slow or weak

- `ValueType.Equals` compares the raw bytes when the struct contains no references. Otherwise it uses **reflection**, which is slow.
- `ValueType.GetHashCode` may be based on only **one field**, which causes many hash collisions in dictionaries.
- ✅ Implement `IEquatable<T>` and override `GetHashCode` (`HashCode.Combine(X, Y)`), or just use a **`readonly record struct`**, which generates them.

```csharp
public readonly record struct Money(decimal Amount, string Currency);   // equality, hash code and ToString generated
```

### Advanced struct kinds

| Kind | Purpose | Restrictions |
|---|---|---|
| `readonly struct` | Immutable; no defensive copies | All fields readonly |
| `record struct` (C# 10) | Value object with generated equality and `with` | |
| `ref struct` | **Stack-only** (e.g. `Span<T>`), safe pointers to stack or native memory | Can't be boxed, can't be a field in a class, can't be captured by lambdas, can't live across `await` |
| `readonly ref struct` | `ReadOnlySpan<T>` | Both sets of rules |

> 💡 **Insight:** `ref struct` is what makes `Span<T>` safe. Because it can't escape to the heap, the runtime can let it point at stack memory (`stackalloc`) without the GC ever seeing a dangling pointer.

---

## 6. Arrays Fundamentals

```csharp
int[] a = new int[3];                 // [0, 0, 0]: zero-initialized
int[] b = { 1, 2, 3 };
int[] c = [1, 2, 3];                  // C# 12 collection expression
int[,] grid = new int[3, 4];          // multi-dimensional (rectangular)
int[][] jagged = [[1], [2, 3], [4, 5, 6]];   // array of arrays
```

**What it is:** a **reference type** (`System.Array`) with a **fixed length**, a **zero-based** index and **contiguous** memory, plus a header that stores the length. Every access is **bounds-checked** (`IndexOutOfRangeException`).

```text
int[] { 10, 20, 30 } on the heap:
┌──────────┬──────────┬────────┬────┬────┬────┐
│ ObjHeader│ MethodTbl│ Length │ 10 │ 20 │ 30 │
└──────────┴──────────┴────────┴────┴────┴────┘

Person[] { p1, p2 } (reference types): the array holds REFERENCES
┌────────┬────┬────┐
│ Length │ ●  │ ●  │──► Person objects scattered on the heap (pointer chasing)
└────────┴────┴────┘
```

### Rectangular vs jagged

| | `int[,]` rectangular | `int[][]` jagged |
|---|---|---|
| Memory | One contiguous block | An outer array plus separate inner arrays |
| Row lengths | All equal | Can differ |
| Performance | Element access goes through general array-access helpers, slower in older runtimes | ⭐ Usually **faster**: each row is an optimized single-dimension array |
| Use | Matrices, game boards | Most real code, sparse data |

### Indices and ranges (C# 8)

```csharp
int[] n = [10, 20, 30, 40, 50];
int last = n[^1];            // 50
int[] mid = n[1..4];         // [20, 30, 40]  ⚠️ ALLOCATES a new array (a copy)
Span<int> view = n.AsSpan(1..4);   // ✅ no copy: a view over the same memory
view[0] = 99;                // n[1] is now 99
```

---

## 7. Arrays Advanced and Performance

### ⚠️ Array covariance: a runtime type hole

```csharp
object[] objects = new string[2];   // compiles: string[] converts to object[]
objects[0] = 42;                    // 💥 ArrayTypeMismatchException at RUNTIME
```

- It's a legacy design (inherited from Java). Every store into a reference-type array pays for a **hidden type check**.
- Generic collections (`List<T>`, `IReadOnlyList<out T>`) are type-safe instead.

### ⚠️ Arrays implement `IList<T>`, but…

```csharp
IList<int> list = new int[3];
list.Add(4);                        // 💥 NotSupportedException: fixed size
```

### Copying

| Method | Depth | Notes |
|---|---|---|
| `arr.Clone()` | **Shallow** | Returns `object`, so a cast is needed |
| `Array.Copy` / `arr.CopyTo` | Shallow | Handles overlapping ranges |
| `span.CopyTo(other)` | Shallow | Fastest (vectorized memmove) |
| `Array.Resize(ref arr, n)` | Allocates a new array and copies | The reference changes |

### Performance toolbox

```csharp
// 1) Avoid allocating empty arrays
return Array.Empty<Order>();                 // a cached singleton (or return [];)

// 2) Rent big temporary buffers instead of allocating them (avoids LOH churn for ≥ 85,000 bytes)
byte[] buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);
try
{
    int read = await stream.ReadAsync(buffer.AsMemory(0, 64 * 1024), ct);
    Process(buffer.AsSpan(0, read));         // ⚠️ use only the part you asked for; Rent may return a bigger array
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);   // ⚠️ never touch it after returning it
}

// 3) Small temporary buffers on the stack
Span<char> tmp = stackalloc char[64];
```

> 💡 **Data-oriented insight:** an **array of structs** is one contiguous block, which is CPU-cache friendly. An **array of classes** is an array of pointers, and every element is a cache miss away. That's why high-performance code (games, trading, parsers) uses struct arrays and `Span<T>`.

> ⚠️ **API design:** returning an internal array from a public property lets callers change your state. Return `IReadOnlyList<T>`, `ReadOnlySpan<T>`, `ImmutableArray<T>`, or a copy.

---

## 8. Interview Questions

### 🟢 Beginner

**Q1. What is the default underlying type of an enum?**
`int`. You can specify any integral type (`byte`, `short`, `long`, …), for example `enum Status : byte`.

**Q2. Struct vs class: what's the main difference?**
A struct is a value type (copied on assignment, stored inline, no inheritance). A class is a reference type (shared through references, heap-allocated, supports inheritance).

**Q3. Are arrays value types or reference types?**
Always reference types, even `int[]`. The **elements** are stored inline when they're value types.

### 🟡 Intermediate

**Q4. What does `[Flags]` do?**
It changes only `ToString` and `Parse`, so combinations display as `"Read, Write"`. You still have to give the members power-of-two values yourself. Bitwise operations work with or without it.

**Q5. Why does `list[0].X = 5` fail for a struct, while `array[0].X = 5` works?**
The `List<T>` indexer returns a **copy** of the struct, and changing a temporary is meaningless (CS1612). An array element is a real storage location, so it's changed in place.

**Q6. Jagged vs multi-dimensional arrays: which and why?**
Jagged arrays are usually faster (each row is an optimized single-dimension array) and allow variable row lengths. Multi-dimensional arrays are one contiguous block with simpler syntax. They fit matrices that are always rectangular.

**Q7. How do you validate an enum coming from an API request?**
`Enum.IsDefined(value)` after binding, or `JsonStringEnumConverter` with strict parsing plus a validation attribute. Never trust a raw cast, because `(Status)999` is legal.

### 🔴 Advanced

**Q8. Why should structs be immutable?**
Copies are everywhere: assignment, passing arguments, indexers, `readonly` fields, `in` parameters. Changing a copy silently does nothing, and defensive copies cost performance. Immutable `readonly struct`s remove both problems.

**Q9. What is array covariance and why is it considered a mistake?**
`string[]` can be treated as `object[]`, so writing a wrong type compiles but throws `ArrayTypeMismatchException`. It breaks static type safety, and every write into a reference-type array pays for a type check.

**Q10. What's special about a `ref struct`?**
It can live only on the stack: no boxing, no class fields, no lambda capture, no crossing `await`. That guarantee is what lets `Span<T>` safely point at stack or native memory.

### 🟣 Expert / Scenario

**Q11. Scenario: after a deployment, orders show the wrong status. A developer added `Refunded` between `Paid` and `Shipped` in the enum. What happened, and what policy do you put in place?**
Implicit numbering shifted `Shipped` and everything after it, and the database stores integers, so existing rows now map to the wrong names. Policy: persisted or serialized enums must have **explicit values**, new members are **appended** only, values are never reused, and a unit test fixes the name-to-value mapping (a snapshot test).

**Q12. Your hot path processes 50 million `Point` objects (class) and the GC dominates CPU time. What do you change?**
Turn `Point` into a `readonly struct` and store the data in a `Point[]` (or `Span<Point>`). That's one allocation, contiguous memory and no per-object GC tracking. Pass large structs with `in`, avoid boxing (use generics, not interfaces), and rent buffers from `ArrayPool`. Measure with BenchmarkDotNet and `dotnet-counters` (GC heap size, gen0 count).

**Q13. When would you NOT use a struct even though the data is small?**
When it's frequently boxed (stored as `object` or interface, e.g. in non-generic collections), needs identity or reference semantics, needs inheritance, is changed in shared ways, or is captured in async code and copied a lot. A class or record is clearer there.

---

## 9. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- An enum is **just an integer**: casts aren't validated, so **validate external input** and give persisted members **explicit values**.
- `[Flags]` uses power-of-two values and `None = 0`; never `HasFlag(None)`.
- Structs: **small, immutable, value-like**. Use `readonly record struct` for value objects.
- Mutable structs + copies = lost updates. Default struct equality may use reflection.
- Arrays are fixed-size reference types. Watch for **covariance**, `n[1..3]` **copies**, and use `Span`/`ArrayPool` in hot paths.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `new S()` vs `default(S)` | Runs the parameterless ctor vs zeroed memory |
| `struct` vs `record struct` | Manual equality vs generated equality, `with` and `ToString` |
| `int[,]` vs `int[][]` | One rectangular block vs an array of arrays (usually faster) |
| `arr[1..3]` vs `arr.AsSpan(1..3)` | New array (copy) vs a view (no copy) |
| `Enum.TryParse` vs `Enum.IsDefined` | Parses (accepts any number) vs checks that the value is named |

### ⚡ Quick revision cheat sheet

```text
enum: int default, : byte allowed, value type, names = metadata only
(Status)42 legal; TryParse("42") true → validate with IsDefined
Define 0 (Unknown/None); explicit values for persisted enums; append only
[Flags]: 1 << n values; |= add; &= ~x remove; ^= toggle; HasFlag(None) always true
switch expression on enum → CS8524 → add _ => throw
struct: value type, copy semantics, ≤16B, immutable, no inheritance
list[0].X = 5 ❌ (copy) | array[0].X = 5 ✅
default(S) / new S[n] skip the parameterless ctor
Default Equals may use reflection → readonly record struct / IEquatable<T>
ref struct: stack only (Span<T>), no box / field / lambda / await
Array: reference type, fixed size, bounds-checked, covariant (ArrayTypeMismatchException)
IList<T>.Add on an array → NotSupportedException
n[^1] last; n[1..4] copies; AsSpan(1..4) no copy
Array.Empty<T>(), ArrayPool<T>.Shared.Rent/Return, stackalloc for small buffers
```

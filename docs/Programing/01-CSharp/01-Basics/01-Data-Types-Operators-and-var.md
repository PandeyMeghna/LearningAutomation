---
tags: [csharp, basics, interview, data-types, operators]
---

# Data Types, Operators and Type Inference (var)

> The C# type system is **static, strong and unified**. Every type ultimately derives from `System.Object`, every variable has one compile-time type, and `var` changes none of that.

## Table of Contents

- [[#1. The Type System at a Glance]]
- [[#2. Built-in Types and Their Real Sizes]]
- [[#3. Integer Arithmetic, Overflow and checked]]
- [[#4. Floating Point vs decimal]]
- [[#5. Operators That Matter in Interviews]]
- [[#6. Type Inference with var]]
- [[#7. Interview Questions]]
- [[#8. Key Takeaways and Cheat Sheet]]

---

## 1. The Type System at a Glance

```text
                         System.Object
                               │
          ┌────────────────────┴─────────────────────┐
   System.ValueType                           Reference types
          │                                   (class, interface, delegate,
  ┌───────┼──────────┬──────────┐              array, string, record)
 int    double     struct     enum
 bool   decimal    (user)     (System.Enum)
 char   DateTime   Nullable<T>
```

| Category | Stored as | Assignment copies | Default | Examples |
|---|---|---|---|---|
| **Value type** | The value itself (inline: on the stack, or inside the object that contains it) | The **whole value** | All bits zero (`0`, `false`, `'\0'`) | `int`, `double`, `bool`, `struct`, `enum` |
| **Reference type** | A **reference** (pointer) to an object on the managed heap | The **reference only** | `null` | `class`, `string`, `object`, arrays, delegates |

- **Static typing**: the compiler knows every variable's type, so type errors are caught at compile time.
- **Strong typing**: no silent reinterpretation of memory. Narrowing conversions need an explicit cast.
- **Unified type system (CTS)**: `int` is just an alias for `System.Int32`, a struct that derives from `ValueType`, which derives from `Object`. That's why `5.ToString()` works.

> 💡 **Insight:** "Value types live on the stack" is only half true. A value type lives **wherever its container lives**. A local `int` is on the stack (or in a register). An `int` field of a class lives **on the heap**, inside that object. Senior interviewers check whether you know this. Details are in [Types and Memory](../03-Types-and-Memory/README.md).

---

## 2. Built-in Types and Their Real Sizes

| C# keyword | .NET type | Size | Range / precision | Notes |
|---|---|---|---|---|
| `bool` | `Boolean` | 1 byte | `true` / `false` | Not convertible to/from `int` |
| `byte` / `sbyte` | `Byte` / `SByte` | 1 byte | 0..255 / -128..127 | `byte` is **unsigned** by default |
| `short` / `ushort` | `Int16` / `UInt16` | 2 bytes | ±32K / 0..65K | |
| `int` / `uint` | `Int32` / `UInt32` | 4 bytes | ±2.1 billion | ⭐ Default integer literal type |
| `long` / `ulong` | `Int64` / `UInt64` | 8 bytes | ±9.2 × 10¹⁸ | Suffix `L` / `UL` |
| `nint` / `nuint` | `IntPtr` / `UIntPtr` | 4 or 8 bytes | Platform size | Interop, low-level code |
| `float` | `Single` | 4 bytes | ~6–9 significant digits | Suffix `F`, binary floating point |
| `double` | `Double` | 8 bytes | ~15–17 significant digits | ⭐ Default real literal type |
| `decimal` | `Decimal` | 16 bytes | 28–29 significant digits | Suffix `M`, **base-10**, for money |
| `char` | `Char` | 2 bytes | One UTF-16 code unit | Not always a full "character" (emoji = 2 chars) |
| `string` | `String` | Reference | Immutable UTF-16 sequence | See [[06-Strings-and-StringBuilder]] |
| `object` | `Object` | Reference | Base of everything | Value types get **boxed** when assigned to it |

### Literals

```csharp
int    million = 1_000_000;     // digit separators (C# 7)
int    hex     = 0xFF;          // 255
int    binary  = 0b1010_1010;   // 170
long   big     = 5_000_000_000L;
uint   u       = 42U;
float  f       = 3.14F;         // without F → error: double can't implicitly become float
decimal price  = 19.99M;        // without M → error: double can't implicitly become decimal
double d       = 1e-3;          // 0.001
```

### Default values

```csharp
int i = default;        // 0
bool b = default;       // false
string s = default;     // null
DateTime dt = default;  // 01/01/0001 00:00:00
```

> ⚠️ **Common Mistake:** a C# **local** variable has no default value. It must be definitely assigned before you read it (error CS0165). Only **fields** and **array elements** are zero-initialized automatically.

---

## 3. Integer Arithmetic, Overflow and checked

### Integer division and remainder

```csharp
Console.WriteLine(7 / 2);    // 3     (truncates toward zero)
Console.WriteLine(-7 / 2);   // -3    (toward zero, NOT -4)
Console.WriteLine(-7 % 3);   // -1    (sign follows the dividend)
Console.WriteLine(7 / 2.0);  // 3.5   (one operand is double → double division)
```

### Numeric promotion: arithmetic on small types gives `int`

```csharp
byte a = 10, b = 20;
// byte c = a + b;        // ❌ CS0266: a + b is int
byte c = (byte)(a + b);   // ✅ explicit cast
a += 5;                   // ✅ compound assignment includes an implicit cast
a++;                      // ✅
```

> 🧠 **Memory Tip:** "Anything smaller than `int` is promoted to `int` before arithmetic." That applies to `byte`, `sbyte`, `short`, `ushort` and `char`.

### Overflow: silent by default

```csharp
int max = int.MaxValue;
int wrapped = max + 1;                  // -2147483648: silent wrap-around (unchecked)

int safe = checked(max + 1);            // 💥 OverflowException
checked
{
    int x = max * 2;                    // 💥 OverflowException
}

// int compileTime = int.MaxValue + 1;  // ❌ CS0220: overflow in a constant expression is a compile error
```

**Execution flow:**

```text
max + 1 ──► unchecked context (default) ──► bits wrap ──► int.MinValue, no error
max + 1 ──► checked context              ──► CPU overflow flag tested ──► OverflowException
```

- Project-wide: `<CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>` in the `.csproj` file.
- `checked` costs a little (one overflow-flag test per operation). Most teams enable it only where it matters: **money, quantities, IDs, buffer sizes**.

> 🔥 **Real-world scenario:** an inventory service stored quantities in `int`. A bulk import multiplied quantity × pack size, overflowed silently and wrote **negative stock** to the database. The fix: `checked` arithmetic plus `long` for aggregates. "Silent overflow corrupts data, it doesn't crash" is the key point to make in an interview.

---

## 4. Floating Point vs decimal

```csharp
double x = 0.1 + 0.2;
Console.WriteLine(x == 0.3);           // False
Console.WriteLine(x);                  // 0.30000000000000004

decimal m = 0.1M + 0.2M;
Console.WriteLine(m == 0.3M);          // True
```

**Why:** `double` is **binary** (IEEE 754). It can't represent 0.1 exactly, just as 1/3 can't be written exactly in decimal. `decimal` stores a **base-10 mantissa plus a scale**, so 0.1 is exact.

| | `float` / `double` | `decimal` |
|---|---|---|
| Base | Binary (base 2) | Decimal (base 10) |
| Precision | ~7 / ~15–17 digits | 28–29 digits |
| Range | Huge (±1.7 × 10³⁰⁸ for double) | Smaller (±7.9 × 10²⁸) |
| Speed | **Hardware** FPU / SIMD, very fast | **Software**, much slower |
| Division by zero | `Infinity` / `NaN`, **no exception** | `DivideByZeroException` |
| Use for | Science, graphics, ML, measurements | ⭐ **Money**, invoices, tax, exact decimal quantities |

### Special values and traps

```csharp
Console.WriteLine(1.0 / 0);                       // ∞ (PositiveInfinity)
Console.WriteLine(0.0 / 0);                       // NaN
// Console.WriteLine(1 / 0);                      // ❌ compile error (constant); at runtime with variables → DivideByZeroException

double nan = double.NaN;
Console.WriteLine(nan == nan);                    // False  ⚠️ NaN is never equal to anything
Console.WriteLine(nan.Equals(nan));               // True   ⚠️ Equals is reflexive by contract
Console.WriteLine(double.IsNaN(nan));             // True   ✅ the correct check

Console.WriteLine(-0.0 == 0.0);                   // True
```

### Comparing doubles correctly

```csharp
static bool NearlyEqual(double a, double b, double epsilon = 1e-9)
    => Math.Abs(a - b) <= epsilon * Math.Max(1.0, Math.Max(Math.Abs(a), Math.Abs(b)));
```

> ⚠️ **Common Mistake:** using `double` for currency. Rounding errors add up across millions of transactions and produce reconciliation failures. Use `decimal` in C# and `DECIMAL(p,s)` in SQL, and keep both consistent.

> 💡 **Insight:** casting a `double` to an `int` **truncates** (`(int)3.9 == 3`). Out-of-range casts in an unchecked context historically gave platform-dependent results. Since .NET 9 they **saturate** (clamp to `int.MinValue` / `int.MaxValue`) consistently on all platforms, and `NaN` becomes `0`. Use `checked((int)value)` if you want an exception instead.

---

## 5. Operators That Matter in Interviews

### Precedence (high → low, simplified)

```text
Primary      x.y  x?.y  f(x)  a[i]  x++  x--  new  typeof  nameof  default
Unary        +x  -x  !x  ~x  ++x  --x  (T)x  await
Multiplicative  *  /  %
Additive        +  -
Shift           <<  >>  >>>
Relational      <  >  <=  >=  is  as
Equality        ==  !=
Logical         &   then  ^   then  |
Conditional     &&  then  ||
Null-coalescing ??
Conditional     ?:
Assignment      =  +=  ??=  =>  ...
```

### Short-circuit `&&` / `||` vs non-short-circuit `&` / `|`

```csharp
if (order != null && order.Total > 100) { }   // ✅ the right side runs only when order != null
if (order != null &  order.Total > 100) { }   // 💥 NullReferenceException when order is null: & evaluates BOTH sides
```

| Operator | On `bool` | On integers | Short-circuits? |
|---|---|---|---|
| `&&` / `\|\|` | Logical AND / OR | ❌ not allowed | ✅ Yes |
| `&` / `\|` | Logical AND / OR | Bitwise AND / OR | ❌ No |
| `^` | XOR | Bitwise XOR | ❌ No |

> 💡 Use `&` deliberately only when **both** sides must run, for example two validation methods that each log their own errors.

### Pre- vs post-increment

```csharp
int i = 5;
int a = i++;   // a = 5, i = 6   (use the value, then increment)
int b = ++i;   // b = 7, i = 7   (increment, then use the value)

int j = 5;
j = j++;       // j is still 5!  The old value (5) is saved, j becomes 6, then 5 is assigned back
```

Step by step for `j = j++`:

```text
1. Evaluate j++  → temp = 5, j = 6
2. Assign temp   → j = 5
```

### String concatenation is evaluated left to right

```csharp
Console.WriteLine(1 + 2 + "3");   // "33"   (1+2 = 3, then 3 + "3")
Console.WriteLine("1" + 2 + 3);   // "123"  ("1"+2 = "12", then "12"+3)
Console.WriteLine('a' + 1);       // 98     (char is promoted to int)
Console.WriteLine((char)('a' + 1)); // b
```

### Shift-count masking

```csharp
int one = 1;
Console.WriteLine(one << 32);   // 1, not 0: for int the shift count is masked with & 31
Console.WriteLine(-8 >> 1);     // -4  arithmetic shift (keeps the sign)
Console.WriteLine(-8 >>> 1);    // 2147483644  unsigned right shift (C# 11)
```

### Type-testing and other operators

| Operator | Purpose | Example |
|---|---|---|
| `is` | Type test or pattern match | `if (shape is Circle { Radius: > 10 } c)` |
| `as` | Safe cast to a reference or nullable type; gives `null` on failure | `var s = obj as string;` |
| `typeof` | Compile-time `Type` | `typeof(List<int>)` |
| `GetType()` | Runtime type | `obj.GetType()` |
| `nameof` | Name as a compile-time string, safe to refactor | `throw new ArgumentNullException(nameof(order));` |
| `sizeof` | Size of an unmanaged type | `sizeof(int) == 4` |
| `??` / `?.` | Null handling | See [[08-Nullable-Value-Types-and-Null-Operators]] |

### `==` behaves differently depending on the type

```csharp
object o1 = new string("hi".ToCharArray());
object o2 = new string("hi".ToCharArray());
Console.WriteLine(o1 == o2);                 // False: object's == compares references
Console.WriteLine((string)o1 == (string)o2); // True:  string overloads == to compare values
Console.WriteLine(o1.Equals(o2));            // True:  virtual Equals is overridden by string
```

> ⭐ **Important:** operator overloads are resolved at **compile time** from the **static** type, while `Equals` is **virtual** and dispatched at **runtime**. This explains most equality interview puzzles.

---

## 6. Type Inference with var

### What `var` is and isn't

```csharp
var count = 10;                  // int, fixed at compile time
// count = "ten";                // ❌ CS0029: still statically typed

var customers = new Dictionary<int, List<Customer>>();   // avoids repeating the type
var anon = new { Id = 1, Name = "Asha" };                // ⭐ anonymous types REQUIRE var
var query = orders.Where(o => o.Total > 100);            // IEnumerable<Order> or IQueryable<Order>; it matters!
```

**How it works:** the compiler takes the type of the initializer expression and writes that exact type into the IL. At runtime there's **zero difference** between `var x = 5;` and `int x = 5;`.

### Rules

| Rule | Example | Result |
|---|---|---|
| Must be initialized | `var x;` | ❌ CS0818 |
| Can't initialize with `null` alone | `var x = null;` | ❌ CS0815 |
| Local variables only | `class A { var x = 1; }` | ❌ Not for fields, parameters or return types |
| One variable per declaration | `var a = 1, b = 2;` | ❌ CS0819 |
| Literal type rules apply | `var x = 5;` → `int`, `var y = 5L;` → `long`, `var z = 1.0;` → `double`, `var m = 1.0M;` → `decimal` | |

### `var` vs `dynamic` vs `object`

| | `var` | `object` | `dynamic` |
|---|---|---|---|
| Type decided | Compile time (inferred) | Compile time (`object`) | **Runtime** |
| IntelliSense | ✅ Full | Only `object` members | ❌ None |
| Errors found | Compile time | Compile time (cast needed) | **Runtime** (`RuntimeBinderException`) |
| Boxing a value type | No | Yes | Yes |
| Use for | Readability | Truly heterogeneous data | COM interop, dynamic JSON, scripting |

### Target-typed `new` (C# 9): the reverse of `var`

```csharp
Dictionary<string, int> scores = new();            // type on the left, new() infers it
List<Order> Load() => new();                       // also works in returns and arguments
```

### When to use `var` (a senior team guideline)

```text
Is the type obvious from the right-hand side?   new Foo(), cast, literal, Foo.Create()
   ├── Yes ──► var ✅
   └── No  ──► Would the reader need the type to understand the code?  (e.g. var x = service.Process();)
                  ├── Yes ──► write the explicit type ✅
                  └── No  ──► team convention (.editorconfig: csharp_style_var_*)
```

> ⚠️ **Interview trap: `var` with LINQ in EF Core.**
> ```csharp
> IEnumerable<Order> q1 = db.Orders;          // ⚠️ later .Where() runs IN MEMORY after loading the whole table
> var q2 = db.Orders.Where(o => o.Paid);      // IQueryable<Order>: filtering is translated to SQL ✅
> ```
> Here `var` actually **protects** you: it keeps the most specific type (`IQueryable`), whereas an explicit `IEnumerable` declaration silently switches to LINQ-to-Objects. See [LINQ](../../04-Data-Access/02-LINQ/README.md).

> ⚠️ **Trap:** `var` takes the **concrete** type. `var list = new List<int>();` gives you `List<int>`, not `IList<int>`. That's usually fine for locals, but don't confuse it with "programming to an interface".

> 💡 **Insight: generic math (.NET 7+).** Interfaces such as `INumber<T>` let you write a single `Sum<T>` that works for `int`, `double` and `decimal`. This is powered by **static abstract interface members**, a common "what's new" senior question.
> ```csharp
> static T Sum<T>(IEnumerable<T> values) where T : INumber<T>
> {
>     T total = T.Zero;
>     foreach (var v in values) total += v;
>     return total;
> }
> ```

---

## 7. Interview Questions

### 🟢 Beginner

**Q1. What is the difference between value types and reference types?**
A value type holds its data directly, and assignment copies the whole value. A reference type holds a reference to a heap object, and assignment copies the reference, so both variables point to the same object. Value types can't be `null` (unless you use `Nullable<T>`). Reference types default to `null`.

**Q2. Is `int` the same as `System.Int32`?**
Yes. C# keywords are aliases for CTS types. `int` = `System.Int32` on every platform. Unlike C/C++, its size never changes.

**Q3. What is the result of `7 / 2` and `7 / 2.0`?**
`3` (integer division truncates) and `3.5` (one operand is `double`, so the division is done in floating point).

### 🟡 Intermediate

**Q4. Why does `0.1 + 0.2 == 0.3` return false?**
`double` is binary floating point. 0.1 and 0.2 have no exact binary representation, so their sum is `0.30000000000000004`. Compare with a tolerance, or use `decimal` when you need exact decimal arithmetic.

**Q5. Why does `byte c = a + b;` not compile, while `a += b;` does?**
Arithmetic on types smaller than `int` promotes the operands to `int`, so `a + b` is an `int` and narrowing it needs an explicit cast. Compound assignment (`+=`) is defined to include an implicit cast back to the left-hand type.

**Q6. What happens on integer overflow?**
In the default unchecked context the bits wrap around silently (`int.MaxValue + 1 == int.MinValue`). In a `checked` context it throws `OverflowException`. An overflow in a constant expression is a compile-time error.

**Q7. Does `var` make C# dynamically typed?**
No. `var` is compile-time inference, and the IL contains the concrete type. `dynamic` is what defers binding to runtime.

### 🔴 Advanced

**Q8. Where is an `int` field of a class stored?**
On the heap, inline inside the object. Value types are stored wherever their container lives. Locals may be in registers or on the stack, but captured locals (closures, async state machines) move to the heap.

**Q9. `double.NaN == double.NaN` gives false, but `double.NaN.Equals(double.NaN)` gives true. Why?**
`==` follows IEEE 754, where NaN is unordered and unequal to everything. `Equals` must be reflexive (`x.Equals(x)` is true) so that NaN works as a dictionary key and in collections.

**Q10. When would you use `&` instead of `&&` with booleans?**
When both operands have side effects that must always run, such as validators that each record errors. Otherwise use `&&`, which is safer and faster because it short-circuits.

### 🟣 Expert / Scenario

**Q11. Scenario: a reporting service sums 10 million `double` amounts and the total differs from SQL Server by a few cents. Diagnose it and fix it.**
- **Cause:** binary floating-point rounding errors accumulate, and the summation order differs between C# and SQL.
- **Fix:** use `decimal` end to end (C# `decimal` ↔ SQL `DECIMAL(19,4)`), round only at defined business points (`MidpointRounding.AwayFromZero` if finance requires it), and add reconciliation tests.
- **Trade-off:** `decimal` is slower. If performance is critical, store amounts as `long` minor units (cents), which is exact and fast.

**Q12. Your team argues about `var` everywhere vs never. What's your position as a lead?**
Readability decides, not dogma. Use `var` when the type is obvious from the right-hand side or when it's an anonymous type. Use explicit types when the type carries meaning the reader needs. Enforce the choice in `.editorconfig` (`csharp_style_var_when_type_is_apparent = true`) so the debate doesn't come up again in every code review.

**Q13. How would you make overflow bugs impossible in a payments module?**
Enable `CheckForOverflowUnderflow` for that project, use `decimal` or `long` minor units, keep amounts in a `Money` value object that validates its invariants, and add property-based tests at the boundaries (`int.MaxValue`, negative values, zero).

---

## 8. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- C# is **statically and strongly typed**, and `var` doesn't change that.
- A value type is stored **inline where its container lives**, not always on the stack.
- **Integer overflow is silent by default.** Use `checked` where correctness matters.
- **`double` is binary.** Never use it for money; use `decimal` or integer minor units.
- `&&` / `||` short-circuit; `&` / `|` don't.
- Operator overloads are chosen from the **static type**, while `Equals` is chosen at **runtime**.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `var` vs `dynamic` | Compile-time inference vs runtime binding |
| `/` on ints vs doubles | Truncates toward zero vs true division |
| `i++` vs `++i` | Returns the old value vs the new value |
| `==` vs `Equals` | Static, overloadable operator vs virtual method |
| `float` vs `double` vs `decimal` | 4B/~7 digits vs 8B/~15 digits vs 16B/28 base-10 digits |
| `typeof(T)` vs `GetType()` | Compile-time type vs runtime type |

### ⚡ Quick revision cheat sheet

```text
int 4B | long 8B | double 8B | decimal 16B | char 2B (UTF-16) | bool 1B
Literal defaults: 5 → int, 5.0 → double;  suffixes: L U F D M
byte + byte → int        |  x += y includes an implicit cast
int.MaxValue + 1 → MinValue (unchecked) | OverflowException (checked)
-7 / 2 = -3 ; -7 % 3 = -1   (truncate toward zero)
1/0 int → DivideByZeroException ; 1.0/0 → Infinity ; 0.0/0 → NaN
NaN == NaN → false ; NaN.Equals(NaN) → true ; use double.IsNaN
1 + 2 + "3" = "33" ; "1" + 2 + 3 = "123"
1 << 32 == 1 (shift count masked)
var: local, initialized, not null, compile-time type
Money → decimal / long cents, never double
```

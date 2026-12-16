---
tags: [csharp, basics, interview, nullable, null-operators]
---

# Nullable Value Types and the ?? and ?. Operators

> `int?` is **`Nullable<int>`**, a struct with two fields: `HasValue` and `Value`. The null operators (`??`, `??=`, `?.`, `?[]`) are compiler shortcuts for null checks. **Nullable reference types** (`string?`) are a separate, compile-time-only feature, covered in [Modern C#](../07-Modern-CSharp/README.md).

## Table of Contents

- [[#1. Nullable Value Types Internals]]
- [[#2. Working with Nullable Values]]
- [[#3. Lifted Operators and Three-Valued Logic]]
- [[#4. Null-Coalescing Operators]]
- [[#5. Null-Conditional Operators]]
- [[#6. Null in Real Systems]]
- [[#7. Interview Questions]]
- [[#8. Key Takeaways and Cheat Sheet]]

---

## 1. Nullable Value Types Internals

```csharp
// Simplified definition from the BCL
public struct Nullable<T> where T : struct
{
    private readonly bool hasValue;
    internal T value;

    public bool HasValue => hasValue;
    public T Value => hasValue ? value : throw new InvalidOperationException("Nullable object must have a value.");
    public T GetValueOrDefault() => value;
    public T GetValueOrDefault(T defaultValue) => hasValue ? value : defaultValue;
}
```

```text
int? x = 5;     ┌──────────┬───────┐            int? y = null;  ┌──────────┬───────┐
                │ hasValue │ value │                            │ hasValue │ value │
                │   true   │   5   │                            │  false   │   0   │
                └──────────┴───────┘                            └──────────┴───────┘
Size: sizeof(int) + bool, padded → 8 bytes (vs 4 for int)
```

| Fact | Detail |
|---|---|
| It's a **struct** | `int?` is a value type that never allocates by itself; "null" is just `hasValue == false` |
| `T` must be a non-nullable value type | `Nullable<string>` and `Nullable<int?>` are both compile errors |
| `= null` | The compiler turns it into `default(Nullable<T>)` |
| `x == null` | The compiler turns it into `!x.HasValue` |

### ⭐ Special boxing rules (the runtime knows about `Nullable<T>`)

```csharp
int? some = 5;
int? none = null;

object a = some;          // boxes a plain int, NOT a Nullable<int>
object b = none;          // b == null: no box at all!

Console.WriteLine(a.GetType());          // System.Int32
// Console.WriteLine(none.GetType());    // 💥 NullReferenceException (GetType boxes first → null)

int? back = (int?)a;      // ✅ unboxing an int box into int? works
```

> 💡 **Why it was designed this way:** `object o = (int?)null; o == null` should be **true**. Without special boxing you'd get a non-null box holding an "empty" nullable, which breaks every null check.

---

## 2. Working with Nullable Values

```csharp
int? discount = GetDiscount();

if (discount.HasValue) Use(discount.Value);       // explicit
if (discount is int d) Use(d);                    // ✅ pattern matching: tests and unwraps
if (discount is { } d2) Use(d2);                  // property pattern: "not null"

int a = discount ?? 0;                            // ✅ idiomatic fallback
int b = discount.GetValueOrDefault();             // 0 when null; fastest (no branch)
int c = discount.GetValueOrDefault(10);           // custom default
// int bad = discount.Value;                      // 💥 InvalidOperationException when null
// int bad2 = (int)discount;                      // 💥 same: an explicit cast calls .Value
int? sum = discount + 5;                          // lifted operator → null if discount is null
```

> ⚠️ **Common Mistake:** using `.Value` without checking it. The `InvalidOperationException` message ("Nullable object must have a value") is a top-10 production error in .NET apps.

### `is null` vs `== null`

```csharp
if (order is null) { }        // ✅ always a true null check; can't be overridden
if (order == null) { }        // calls a user-defined == if the type overloads it
if (order is not null) { }    // ✅ C# 9
```

---

## 3. Lifted Operators and Three-Valued Logic

The compiler "lifts" the operators of `T` to `T?`.

### Arithmetic: null propagates

```csharp
int? a = 10, n = null;
Console.WriteLine(a + n);   // (null)
Console.WriteLine(a * 2);   // 20
```

### Comparison: null is not comparable

```csharp
int? n = null;
Console.WriteLine(n < 5);      // False
Console.WriteLine(n >= 5);     // False   ⚠️ both are false!
Console.WriteLine(n == null);  // True
Console.WriteLine(n != 5);     // True
```

> ⚠️ **Trap:** `!(n < 5)` is **not** the same as `n >= 5` when `n` is null. Code like `if (!(age < 18)) AllowAccess();` lets **null ages** through.

### `bool?` uses three-valued logic (as in SQL)

| `x` | `y` | `x & y` | `x \| y` |
|---|---|---|---|
| true | null | **null** | **true** |
| false | null | **false** | **null** |
| null | null | null | null |

```csharp
bool? flag = null;
// if (flag) { }                // ❌ CS0266: bool? isn't bool
if (flag == true) { }            // ✅ true only when it has a value AND that value is true
if (flag ?? false) { }           // ✅ same meaning
// bool? && bool?                // ❌ && and || aren't defined for bool?
```

---

## 4. Null-Coalescing Operators

### `??` returns the left side unless it's null

```csharp
string name = user?.DisplayName ?? user?.Email ?? "Anonymous";   // chains, right-associative
int pageSize = request.PageSize ?? 20;
```

**Evaluation:** `a ?? b` → evaluate `a` **once**. If it isn't null, return it **and never evaluate `b`** (short-circuit).

```csharp
var cfg = cached ?? LoadFromDisk();   // LoadFromDisk() runs only when cached is null
```

### `??=` assigns if null (C# 8)

```csharp
private List<string>? _tags;
public List<string> Tags => _tags ??= new List<string>();   // lazy initialization

// ⚠️ NOT thread-safe: two threads can both see null and both create a list.
// Thread-safe alternatives: Lazy<T>, or LazyInitializer.EnsureInitialized(ref _tags)
```

### Throw expressions (C# 7)

```csharp
public OrderService(IOrderRepository repo)
    => _repo = repo ?? throw new ArgumentNullException(nameof(repo));
```

### ⚠️ Precedence trap

`??` has **lower** precedence than arithmetic and comparison operators.

```csharp
int? count = null;
int total = count ?? 0 + 10;      // = count ?? (0 + 10) → 10    (when count = 5 → 5, not 15!)
int fixedTotal = (count ?? 0) + 10;   // ✅ explicit parentheses
```

### Result type rules

| Left | Right | Result type |
|---|---|---|
| `int?` | `int` | `int` |
| `int?` | `int?` | `int?` |
| `string?` | `string` | `string` |

---

## 5. Null-Conditional Operators

### `?.` and `?[]` (C# 6)

```csharp
string? city = order?.Customer?.Address?.City;
int? firstQty = order?.Lines?[0]?.Quantity;
int? len = name?.Length;                    // int becomes int? because the chain might end in null
```

**What the compiler generates for `order?.Customer?.Address?.City`:**

```csharp
string? city;
var t1 = order;
if (t1 is null) city = null;
else
{
    var t2 = t1.Customer;                 // each part is evaluated ONCE and stored in a temp
    if (t2 is null) city = null;
    else
    {
        var t3 = t2.Address;
        city = t3 is null ? null : t3.City;
    }
}
```

**Short-circuiting:** when any link is null, **the rest of the chain doesn't run**, method calls and arguments included.

```csharp
logger?.Log(ExpensiveFormat());   // ExpensiveFormat() is NOT called when logger is null
```

### ⭐ Thread-safe event invocation

```csharp
// ❌ Race: a subscriber can unsubscribe between the check and the call → NRE
if (PriceChanged != null) PriceChanged(this, args);

// ✅ ?. reads the delegate ONCE into a temp, then invokes it
PriceChanged?.Invoke(this, args);
```

### Null-conditional assignment (C# 14)

```csharp
customer?.Address = newAddress;          // C# 14: assigns only when customer isn't null
// Equivalent before C# 14:
if (customer is not null) customer.Address = newAddress;
```

### Combining operators

```csharp
int count = order?.Lines?.Count ?? 0;                       // ⭐ the most common idiom
string label = product?.Name?.Trim().ToUpperInvariant() ?? "UNKNOWN";
```

> ⚠️ **Overuse smell:** `a?.b?.c?.d?.e` everywhere means nulls aren't controlled at the boundaries. Validate at the edges (constructors, API models with `required`), enable **nullable reference types** and use `?.` only where null is a **legitimate** state.

> ⚠️ **Gotcha:** `?.` and `??` bypass user-defined `==` operators. Some frameworks overload `==` to treat "destroyed" objects as null, and with those types `obj?.Method()` can still call a destroyed object.

---

## 6. Null in Real Systems

### Databases and EF Core

| SQL column | C# property | Notes |
|---|---|---|
| `INT NOT NULL` | `int` | |
| `INT NULL` | `int?` | EF Core maps nullability automatically |
| `NVARCHAR NULL` | `string?` (with NRT enabled) | |
| ADO.NET null | `DBNull.Value` | ⚠️ Not `null`. Check `reader.IsDBNull(i)` |

```csharp
// LINQ to Entities: C# null comparisons are translated to SQL IS NULL
var unpaid = db.Orders.Where(o => o.PaidAt == null);   // WHERE PaidAt IS NULL ✅
```

### APIs and JSON

```csharp
public sealed record UpdateProductRequest
{
    public decimal? Price { get; init; }      // null = "not sent / don't change"
    public required string Name { get; init; }
}
```

> 💡 **Insight: "null" vs "absent" vs "explicitly null"** is a real API design problem for **PATCH**. `decimal?` can't tell "the client didn't send it" from "the client sent null". Use JSON Merge Patch / JSON Patch, or an `Optional<T>` wrapper with a "was set" flag.

### Design guidelines

| Do | Don't |
|---|---|
| Return **empty collections**, not null | Return `null` lists (every caller then needs `?? []`) |
| Use `T?` only when "no value" is a real business state (e.g. `ShippedAt`) | Make everything nullable "just in case" |
| Guard at the boundary: `ArgumentNullException.ThrowIfNull(x)` | Scatter `?.` through domain logic |
| Use `TryGet(out T)` or `T?` returns for "not found" | Throw for an expected "not found" |
| Consider the Null Object pattern (`NullLogger.Instance`) | Use null checks for optional behaviour |

---

## 7. Interview Questions

### 🟢 Beginner

**Q1. What is `int?`?**
Shorthand for `Nullable<int>`, a struct that holds an `int` plus a `HasValue` flag, so value types can represent "no value".

**Q2. What does `??` do?**
It returns the left operand if it isn't null, and otherwise evaluates and returns the right operand. `??=` assigns the right side only when the left is null.

**Q3. What does `?.` do?**
It accesses a member only if the receiver isn't null. Otherwise the whole expression evaluates to null and the rest of the chain is skipped.

### 🟡 Intermediate

**Q4. What happens when you access `.Value` on a null `int?`?**
`InvalidOperationException`. Use `??`, `GetValueOrDefault()` or pattern matching (`is int v`).

**Q5. What is the type of `customer?.Age` if `Age` is `int`?**
`int?`. The null-conditional operator lifts the result type, because the chain might produce null.

**Q6. Why is `handler?.Invoke(this, e)` considered thread-safe?**
The delegate field is read **once** into a temporary, and the temporary is checked and invoked. Another thread unsubscribing between the check and the call can't cause an NRE.

**Q7. With `int? n = null;`, what are `n < 5` and `n >= 5`?**
Both are `false`. Lifted comparisons with null always return false, except `==` and `!=`.

### 🔴 Advanced

**Q8. How is a nullable value type boxed?**
A null nullable boxes to a **null reference**. A non-null one boxes to a box of the **underlying `T`**, so `((object)(int?)5).GetType()` is `Int32`. Calling `GetType()` on a null `int?` throws an NRE because of this.

**Q9. Is `x ??= new()` thread-safe?**
No. It's a non-atomic read-check-write sequence. Use `Lazy<T>`, `LazyInitializer.EnsureInitialized` or `Interlocked.CompareExchange(ref field, new T(), null)`.

**Q10. What does `count ?? 0 + 10` evaluate to when `count = 5`?**
`5`. `??` has lower precedence than `+`, so it parses as `count ?? (0 + 10)`. Use parentheses.

### 🟣 Expert / Scenario

**Q11. Scenario: production logs show many "Nullable object must have a value" errors in a pricing service. How do you eliminate the whole class of bug?**
- Find the `.Value` / `(T)` casts on nullables (an analyzer or a search) and replace them with pattern matching or explicit defaults that the business has agreed on.
- Push null handling to the **boundaries**: validate DTOs (`required`, validation attributes) and map them to domain types that aren't nullable.
- Enable `<Nullable>enable</Nullable>` and treat nullable warnings as errors, so the compiler enforces the rules.
- Add tests for missing or optional fields.

**Q12. Design a PATCH endpoint where clients can clear a field (set it to null) or leave it unchanged. How?**
`T?` alone can't tell "absent" from "null". Options: JSON Merge Patch (`application/merge-patch+json`) parsed with `JsonDocument` to check whether the property exists, JSON Patch operations (`replace` / `remove`), or a custom `Optional<T>` with `IsSet` plus a converter. Document the semantics in OpenAPI.

**Q13. A security check reads `if (!(user.Age < 18)) GrantAccess();`. What's wrong?**
If `Age` is `int?` and null, then `user.Age < 18` is false, so `!false` grants access. Write the positive condition explicitly, `if (user.Age >= 18)`, which is false for null. Better still, make age required in the model.

---

## 8. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- `T?` for value types = the **`Nullable<T>` struct**, with special boxing: null → a null reference, a value → a boxed `T`.
- Lifted operators: arithmetic with null → null; comparisons with null → **false** (except `==`/`!=`).
- `??` short-circuits, chains to the right and has **low precedence**. `??=` is **not atomic**.
- `?.` evaluates each link **once**, short-circuits the rest of the chain and lifts the result to nullable.
- `PriceChanged?.Invoke(...)` is the thread-safe event pattern.
- Handle null at the **boundaries**, and return empty collections rather than null.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `int?` vs `string?` | A runtime `Nullable<T>` struct vs a compile-time NRT annotation |
| `.Value` vs `GetValueOrDefault()` | Throws when null vs returns `default` |
| `is null` vs `== null` | Can't be overloaded vs may call a user-defined `==` |
| `??` vs `?:` | Null check only vs any condition |
| `null` vs `DBNull.Value` | C# null vs an ADO.NET sentinel object |
| `!(n < 5)` vs `n >= 5` | True for null vs false for null |

### ⚡ Quick revision cheat sheet

```text
int? = Nullable<int> struct {hasValue, value}; 8 bytes; T must be a non-nullable struct
.Value on null → InvalidOperationException ; (int)nullable same ; use ?? / GetValueOrDefault / is int v
Boxing: null int? → null object ; 5 → boxed Int32 ; null int?.GetType() → NRE
Lifted: null + 5 = null ; null < 5 = false ; null >= 5 = false ; null == null = true
bool?: true | null = true ; false & null = false ; if (flag == true) ; no && / ||
a ?? b: b only if a is null ; right-assoc ; LOW precedence (x ?? 0 + 1 = x ?? (0+1))
x ??= v: lazy init, NOT thread-safe → Lazy<T> / LazyInitializer
?? throw new ArgumentNullException(nameof(x))
a?.b?.c: each part evaluated once, short-circuit (arguments not evaluated), result lifted to T?
Event?.Invoke(this, e) → thread-safe pattern
C# 14: obj?.Prop = value (null-conditional assignment)
Return empty collections; guard at boundaries; is null / is not null
```

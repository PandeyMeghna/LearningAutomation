---
tags: [csharp, basics, interview, type-conversion, parsing]
---

# Type Conversion: Parse, TryParse, Convert, Casting, ToString vs Convert.ToString

> Conversion bugs are **data bugs**: silent truncation, culture-dependent parsing and exceptions used as control flow. A senior answer explains **which API fails how**, and picks one based on **whether the input is trusted**.

## Table of Contents

- [[#1. The Conversion Landscape]]
- [[#2. Implicit and Explicit Casting]]
- [[#3. Reference Conversions, is and as]]
- [[#4. Parse vs TryParse]]
- [[#5. The Convert Class]]
- [[#6. ToString vs Convert.ToString]]
- [[#7. Choosing the Right Conversion]]
- [[#8. Interview Questions]]
- [[#9. Key Takeaways and Cheat Sheet]]

---

## 1. The Conversion Landscape

```text
                        ┌── Implicit (widening, safe)        int → long, int → double
          Numeric ──────┤
                        └── Explicit cast (narrowing)       (int)3.9 → 3, (byte)300 → 44
Conversions
          Reference ────── upcast (implicit), downcast (explicit / as / is)
          Boxing ───────── value type ⇄ object/interface
          Text → value ─── Parse / TryParse / Convert.ToXxx
          Value → text ─── ToString / Convert.ToString / interpolation
          User-defined ─── implicit/explicit operator, IConvertible, TypeConverter
```

---

## 2. Implicit and Explicit Casting

### Implicit: the compiler allows it because it's "safe"

```csharp
int i = 42;
long l = i;          // ✅ widening
double d = i;        // ✅ exact for int
float f = 16_777_217;          // ⚠️ compiles, but stores 16777216: precision LOST implicitly
double big = long.MaxValue;    // ⚠️ compiles, 9223372036854775807 → 9.223372036854776E+18
```

> ⚠️ **Trap:** "implicit = lossless" is **false**. `int → float`, `long → float` and `long → double` are implicit but can **lose precision** (no loss of magnitude, but lower digits get rounded).

### Explicit: you take responsibility

```csharp
double price = 9.99;
int whole = (int)price;               // 9: TRUNCATES toward zero (doesn't round)
int neg = (int)-9.99;                 // -9
byte b = (byte)300;                   // 44: wraps (300 - 256) in an unchecked context
byte safe = checked((byte)300);       // 💥 OverflowException
long id = 5_000_000_000;
int bad = (int)id;                    // 705032704: silent data corruption
```

**Execution of `(byte)300`:**

```text
300 = 0b1_0010_1100  (9 bits)
byte keeps the low 8 bits → 0b0010_1100 = 44
```

### Rounding is a separate decision

| Expression | Result | Rule |
|---|---|---|
| `(int)2.5` | 2 | Truncate |
| `(int)-2.5` | -2 | Truncate toward zero |
| `Math.Round(2.5)` | **2** | ⚠️ Banker's rounding (to even) by default |
| `Math.Round(3.5)` | 4 | To even |
| `Math.Round(2.5, MidpointRounding.AwayFromZero)` | 3 | "School" rounding |
| `Convert.ToInt32(2.5)` | **2** | Banker's rounding |
| `Math.Floor(-2.5)` / `Math.Ceiling(-2.5)` | -3 / -2 | |

> 🔥 **Finance scenario:** invoice totals didn't match the ERP because C# used banker's rounding while the ERP rounded away from zero. **Always choose `MidpointRounding` explicitly** in money code.

### Boxing and unboxing casts

```csharp
object boxed = 42;                // boxes an int
int ok = (int)boxed;              // ✅ unbox to the EXACT type
// long wrong = (long)boxed;      // 💥 InvalidCastException: unboxing needs the exact type
long right = (long)(int)boxed;    // ✅ unbox, then convert
long viaConvert = Convert.ToInt64(boxed);   // ✅ Convert handles it through IConvertible
```

> ⭐ **Important:** an unboxing cast is **not** a numeric conversion. It only checks "is this box exactly an `int`?". This is one of the most common senior interview traps.

---

## 3. Reference Conversions, is and as

```csharp
Animal a = new Dog();          // upcast: implicit, always safe
Dog d1 = (Dog)a;               // downcast: InvalidCastException if a isn't a Dog
Dog? d2 = a as Dog;            // null if a isn't a Dog (reference/nullable types only)
if (a is Dog d3) d3.Bark();    // ✅ pattern matching: test and cast in one step
```

| | `(T)x` cast | `x as T` | `x is T t` |
|---|---|---|---|
| On failure | `InvalidCastException` | `null` | `false` |
| Value types | ✅ | ❌ only for nullable `T?` | ✅ |
| User-defined conversion operators | ✅ Applied | ❌ **Ignored** | ❌ Ignored |
| Best when | Failure is a **bug** (fail fast) | Legacy code / optional | ⭐ Modern default when the type is uncertain |

> ⚠️ **Anti-pattern:** `if (x is Dog) { var d = (Dog)x; }` checks the type twice. Use `if (x is Dog d)`.
> ⚠️ **Anti-pattern:** `var d = x as Dog; d.Bark();` with no null check turns a clear `InvalidCastException` into a vague `NullReferenceException` later. If you expect it to succeed, **cast**.

### User-defined conversions

```csharp
public readonly record struct Celsius(double Value)
{
    public static explicit operator Fahrenheit(Celsius c) => new(c.Value * 9 / 5 + 32);
}
public readonly record struct Fahrenheit(double Value)
{
    public static implicit operator double(Fahrenheit f) => f.Value;
}

var f = (Fahrenheit)new Celsius(100);   // 212
double raw = f;                         // implicit
```

> 💡 Guideline: use `implicit` only when the conversion **can't fail and loses no information**. Otherwise use `explicit`, or a named method (`ToFahrenheit()`), which is more discoverable.

---

## 4. Parse vs TryParse

### Parse: throws on bad input

```csharp
int a = int.Parse("123");        // 123
int.Parse("12.5");               // 💥 FormatException
int.Parse("99999999999");        // 💥 OverflowException
int.Parse((string)null!);        // 💥 ArgumentNullException
int.Parse(" 42 ");               // ✅ 42: leading/trailing whitespace allowed by default
```

### TryParse: returns `bool`, never throws for bad input

```csharp
if (int.TryParse(input, out int qty) && qty > 0)
    AddToCart(qty);
else
    return Results.BadRequest("Quantity must be a positive whole number");
// On failure: returns false and qty = 0 (default)
```

### Why TryParse matters (performance and design)

```text
Exception path (Parse in try/catch):  allocate the exception → capture the stack trace → unwind frames
                                       → often 1000x+ slower than a TryParse failure
TryParse path:                         a simple bool return, no allocation
```

- **Exceptions are for exceptional situations.** Bad user input is **expected**, so use `TryParse`.
- **Parse** is right when bad data means a **bug or a corrupted system** (for example a value your own code wrote).

### ⭐ Culture: the silent killer

```csharp
// Server running with the de-DE culture (',' is the decimal separator)
double x = double.Parse("1.5");                                 // 15 ⚠️ '.' treated as a thousands separator
double y = double.Parse("1.5", CultureInfo.InvariantCulture);   // 1.5 ✅

decimal.TryParse(input, NumberStyles.Number, CultureInfo.InvariantCulture, out var amount);
```

| Data source | Culture to use |
|---|---|
| JSON, CSV files, config, DB strings, APIs, logs | `CultureInfo.InvariantCulture` |
| Text the user typed in a UI | The **user's** culture (`CultureInfo.CurrentCulture` set per request) |

### Dates

```csharp
DateTime.TryParseExact("2024-06-15", "yyyy-MM-dd",
    CultureInfo.InvariantCulture, DateTimeStyles.None, out var dt);

DateTimeOffset.Parse("2024-06-15T10:00:00Z", CultureInfo.InvariantCulture);   // keeps the offset ✅
```

> ⚠️ `DateTime.Parse("03/04/2024")` is **3 April or 4 March** depending on the server culture. Use ISO 8601 and `ParseExact`.

### Modern APIs

```csharp
int.TryParse(span, out var n);                        // parse ReadOnlySpan<char>: no substring allocation
static T ParseAny<T>(string s) where T : IParsable<T> // .NET 7 generic parsing
    => T.Parse(s, CultureInfo.InvariantCulture);
```

---

## 5. The Convert Class

```csharp
Convert.ToInt32("123");      // 123
Convert.ToInt32(null);       // 0   ⚠️ NOT an exception (null string → 0)
Convert.ToInt32("");         // 💥 FormatException
Convert.ToInt32(2.5);        // 2   (banker's rounding)
Convert.ToInt32(3.5);        // 4
Convert.ToInt32(true);       // 1
Convert.ToInt32('A');        // 65
Convert.ToBoolean("TRUE");   // true (case-insensitive)
Convert.ToInt32("ff", 16);   // 255 (base conversion)
Convert.ToBase64String(bytes);
Convert.ChangeType("42", typeof(int), CultureInfo.InvariantCulture);  // dynamic target type
```

**How it works:** most `Convert.ToXxx(object)` overloads call `IConvertible` on the value, which the primitives implement. String inputs are passed to `XXX.Parse` with the current culture.

### Comparison of conversion APIs

| | Cast `(int)x` | `int.Parse(s)` | `int.TryParse(s, out v)` | `Convert.ToInt32(x)` |
|---|---|---|---|---|
| Input | Numeric / boxed | `string` / span | `string` / span | Almost anything (`object`, `string`, `bool`, `double` …) |
| `null` | N/A (unboxing null → NRE) | `ArgumentNullException` | `false` | **`0`** |
| Bad format | N/A | `FormatException` | `false` | `FormatException` |
| Overflow | Wraps (unchecked) | `OverflowException` | `false` | `OverflowException` |
| From `double` | **Truncates** | N/A | N/A | **Rounds** (banker's) |
| Best for | Known numeric types | Trusted text | ⭐ Untrusted text | Mixed or `object` input, DB values, base conversion |

> ⚠️ **Trap:** `Convert.ToInt32(null)` returning `0` can hide missing data. A missing `quantity` field silently becomes 0 items. For required data, a `TryParse` + validation error is safer.

---

## 6. ToString vs Convert.ToString

```csharp
object? o = null;
// o.ToString();                      // 💥 NullReferenceException
Convert.ToString(o);                  // ""   (object overload: null → string.Empty)

string? s = null;
Convert.ToString(s);                  // null ⚠️ (string overload returns its input unchanged)

int? n = null;
n.ToString();                         // ""   ⚠️ no exception: Nullable<T>.ToString handles null
o?.ToString() ?? "N/A";               // ✅ explicit, readable null handling
```

| | `x.ToString()` | `Convert.ToString(x)` |
|---|---|---|
| `x` is a null object reference | 💥 NRE | `""` (object overload) |
| `x` is a null `string` | 💥 NRE | `null` (string overload) |
| `x` is a null `Nullable<T>` | `""` | `""` |
| Virtual / overridable | ✅ Uses the type's override | Calls `ToString` / `IConvertible` internally |
| Formats | `x.ToString("N2", culture)` | `Convert.ToString(x, culture)` |

### Formatting values correctly

```csharp
decimal amount = 1234.5m;
amount.ToString("C", new CultureInfo("en-IN"));   // ₹1,234.50
amount.ToString("N2", CultureInfo.InvariantCulture);   // 1,234.50
DateTime.UtcNow.ToString("O");                    // ISO 8601 round-trip: 2024-06-15T10:00:00.0000000Z
3.0.ToString();                                    // "3" (shortest round-trippable since .NET Core 3.0)
Guid.NewGuid().ToString("N");                      // no hyphens
```

> 💡 **Insight:** since .NET Core 3.0, `double.ToString()` produces the **shortest string that round-trips**, so `"R"` is no longer needed for that purpose.

---

## 7. Choosing the Right Conversion

```text
What are you converting?
│
├── Text from OUTSIDE (user, HTTP, file, queue)?
│      └── TryParse + explicit culture (+ NumberStyles / ParseExact) → validation error on failure
│
├── Text your OWN system wrote (must be valid)?
│      └── Parse with InvariantCulture → an exception = a bug, fail fast
│
├── object of unknown type (DataReader, reflection, config)?
│      └── pattern matching (o is int i) or Convert.ToXxx (watch null → 0)
│
├── Numeric → smaller numeric?
│      └── explicit cast inside checked(...) or Math.Clamp, with an explicit rounding mode
│
├── Base type → derived type?
│      ├── failure = bug        → (Derived)x
│      └── failure is possible  → x is Derived d
│
└── Value → text?
       └── ToString(format, CultureInfo.InvariantCulture) for machines, the user's culture for UI
```

### ADO.NET / database values

```csharp
object raw = reader["DiscountPercent"];
decimal? discount = raw is DBNull ? null : Convert.ToDecimal(raw);   // DBNull.Value ≠ null
// or, better:
decimal? d2 = reader.IsDBNull(ordinal) ? null : reader.GetDecimal(ordinal);   // typed, no boxing
```

> ⚠️ `Convert.ToDecimal(DBNull.Value)` throws `InvalidCastException`. `DBNull` isn't `null`.

---

## 8. Interview Questions

### 🟢 Beginner

**Q1. What's the difference between implicit and explicit conversion?**
Implicit conversions are allowed automatically when they're considered safe (widening, such as `int → long`). Explicit conversions need a cast because data may be lost (narrowing, such as `double → int`, which truncates).

**Q2. `Parse` vs `TryParse`?**
`Parse` throws (`FormatException`, `OverflowException`, `ArgumentNullException`). `TryParse` returns `false` and sets the out value to `default`. Use `TryParse` for untrusted input.

**Q3. What does `(int)3.99` give?**
`3`. Casts truncate toward zero and don't round.

### 🟡 Intermediate

**Q4. `ToString()` vs `Convert.ToString()`?**
`ToString()` on a null reference throws an NRE. `Convert.ToString(object)` returns `""` for null (but the `string` overload returns `null`). For a null `Nullable<T>`, `ToString()` returns `""`.

**Q5. `Convert.ToInt32(null)` vs `int.Parse(null)`?**
`Convert` returns `0`. `Parse` throws `ArgumentNullException`. And `Convert.ToInt32("")` throws `FormatException`.

**Q6. `as` vs a cast?**
A cast throws `InvalidCastException` on failure and applies user-defined conversions. `as` returns `null`, works only with reference or nullable types and ignores user-defined conversions. In modern code, prefer `is T t`.

**Q7. Why does `(int)2.5` give 2, but `Convert.ToInt32(3.5)` give 4?**
A cast truncates. `Convert` rounds to the nearest value, with ties going to the even number (banker's rounding), so 2.5 → 2 and 3.5 → 4.

### 🔴 Advanced

**Q8. `object o = 5; long l = (long)o;` What happens?**
`InvalidCastException`. Unboxing must target the exact boxed type. Use `(long)(int)o` or `Convert.ToInt64(o)`.

**Q9. Why can `double.Parse("1.5")` return 15 on a production server?**
`Parse` uses the **current culture**. In cultures such as de-DE, `.` is the thousands separator. Machine-readable data must use `CultureInfo.InvariantCulture`. Enable analyzer CA1305 to enforce it.

**Q10. Is implicit conversion always lossless?**
No. `int/long → float` and `long → double` are implicit but can lose precision. They keep the magnitude but round the low digits.

### 🟣 Expert / Scenario

**Q11. Scenario: a bulk-import API takes 40 seconds for 1 million rows, and 30% of the rows are invalid. Profiling shows exceptions everywhere. Fix it.**
`int.Parse` inside `try/catch` throws about 300K exceptions, and each one costs a stack trace and an unwind. Switch to `TryParse` on `ReadOnlySpan<char>` with `InvariantCulture`, collect validation errors per row (row number, field, reason) and return them as a report. That gives an order-of-magnitude speed-up and better error messages for users.

**Q12. How would you design conversions for a `Money` value object?**
No implicit conversion from `decimal` (it would lose the currency). Provide `explicit` or named factory methods (`Money.FromDecimal(amount, "INR")`), `TryParse(string, IFormatProvider, out Money)` through `IParsable<Money>`, and `ToString(format, provider)` through `IFormattable`. Always use an explicit `MidpointRounding`.

**Q13. A teammate uses `Convert.ToInt32(request.Quantity)` where `Quantity` is a `string?`. Review it.**
A missing quantity silently becomes `0`. Culture applies to the parsing. Overflow and bad format throw raw exceptions that turn into 500s. Bind the request to an `int` with validation attributes, or use `TryParse` with `InvariantCulture`, and return a 400 with `ProblemDetails`.

---

## 9. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- **Casts truncate, `Convert` rounds (banker's), `Math.Round` needs an explicit `MidpointRounding`.**
- An unboxing cast must use the **exact** type.
- **Untrusted text → `TryParse` + `InvariantCulture`** (or the user's culture for UI). Never `Parse` in `try/catch` for normal flow.
- `Convert.ToXxx(null) → 0`/`""` can **hide missing data**. `DBNull` isn't `null`.
- Prefer `is T t` over `as` + null check; prefer a cast when failure means a bug.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `(int)2.7` vs `Convert.ToInt32(2.7)` | 2 (truncate) vs 3 (round) |
| `Parse` vs `TryParse` | Throws vs returns `false` |
| `Convert.ToInt32(null)` vs `int.Parse(null)` | 0 vs `ArgumentNullException` |
| `ToString()` vs `Convert.ToString()` on null | NRE vs `""` (object) / `null` (string) |
| `as` vs cast | `null` vs exception; `as` ignores user-defined operators |
| `null` vs `DBNull.Value` | No reference vs a database-null singleton object |

### ⚡ Quick revision cheat sheet

```text
Implicit widening: int→long/double ✅; int/long→float, long→double LOSE PRECISION silently
(int)3.9 = 3 ; (int)-3.9 = -3 ; (byte)300 = 44 ; checked(...) → OverflowException
Math.Round(2.5) = 2 (to even) → pass MidpointRounding.AwayFromZero for money
object o = 5; (long)o 💥 ; (long)(int)o ✅
cast: throws | as: null, reference/nullable only, ignores user operators | is T t: preferred
Parse: Format/Overflow/ArgumentNull exceptions | TryParse: false + default
Convert.ToInt32(null) = 0 ; ("") 💥 ; (2.5) = 2 ; (3.5) = 4 ; ("ff", 16) = 255
Convert.ToString(object null) = "" ; Convert.ToString(string null) = null ; int? null .ToString() = ""
Machine data → CultureInfo.InvariantCulture ; dates → ISO 8601 + ParseExact / "O"
DBNull.Value ≠ null → reader.IsDBNull(i)
Exceptions for control flow = slow → TryParse on spans for bulk input
```

---
tags: [csharp, basics, interview, strings, stringbuilder, performance]
---

# Strings, String Interpolation and StringBuilder

> `string` is an **immutable, sealed reference type with value-like equality**. Nearly every string performance bug comes from immutability (hidden allocations), and nearly every string correctness bug comes from **culture** and **encoding**.

## Table of Contents

- [[#1. What a String Really Is]]
- [[#2. Immutability and Interning]]
- [[#3. Comparison and Culture]]
- [[#4. Concatenation and StringBuilder]]
- [[#5. String Interpolation Internals]]
- [[#6. High-Performance String Handling]]
- [[#7. Security and Encoding]]
- [[#8. Interview Questions]]
- [[#9. Key Takeaways and Cheat Sheet]]

---

## 1. What a String Really Is

```text
string s = "Hi";   (on the heap)
┌──────────┬──────────┬────────┬──────┬──────┬────────┐
│ ObjHeader│ MethodTbl│ Length │ 'H'  │ 'i'  │ '\0'   │   UTF-16 code units (2 bytes each)
└──────────┴──────────┴────────┴──────┴──────┴────────┘
```

| Fact | Consequence |
|---|---|
| **Reference type** | Can be `null`; it's on the heap |
| **Immutable** | Every "modification" (`Replace`, `ToUpper`, `+`, `Substring`) **creates a new string** |
| **Sealed** | You can't inherit from it, so the runtime can optimize it |
| **`==` is overloaded** | Compares **contents** (ordinal), not references |
| **UTF-16** | `Length` counts **code units**, not visible characters: `"👍".Length == 2` |
| Strings ≥ 85,000 bytes (~42,500 chars) | Go to the **Large Object Heap**, which is expensive to collect |

### null vs empty vs whitespace

```csharp
string? a = null;      // no object
string b = "";         // an object with Length 0 (same instance as string.Empty)
string c = "   ";      // whitespace

string.IsNullOrEmpty(a);        // true
string.IsNullOrWhiteSpace(c);   // true ⭐ use this for user input
```

### Null-tolerant behaviours (interview traps)

```csharp
string? s = null;
s += "abc";                    // "abc": concatenation treats null as ""
string t = string.Concat((string?)null, "x");  // "x"
// int len = s2.Length;        // NullReferenceException if s2 is null
bool eq = string.Equals(null, "a");   // false: the static Equals is null-safe ✅
// ((string)null).Equals("a")  // 💥 NullReferenceException (an instance call)
```

---

## 2. Immutability and Interning

### Why immutable?

1. **Thread safety:** strings can be shared across threads without locks.
2. **Safe as dictionary keys:** the hash code can't change after insertion.
3. **Security:** a validated path or SQL fragment can't be changed afterwards by another reference.
4. **Interning:** identical literals can share one instance.

### The intern pool

```csharp
string a = "hello";
string b = "hello";
string c = new string("hello".ToCharArray());
string d = "hel" + "lo";                         // constant folding at compile time → interned literal

Console.WriteLine(a == c);                        // True  (value comparison)
Console.WriteLine(ReferenceEquals(a, b));         // True  (the same interned literal)
Console.WriteLine(ReferenceEquals(a, c));         // False (runtime-created)
Console.WriteLine(ReferenceEquals(a, d));         // True  (the compiler folded it into "hello")
Console.WriteLine(ReferenceEquals(a, string.Intern(c)));  // True
```

> ⚠️ Interned strings live **for the whole process**. Calling `string.Intern` on unbounded user data is a **memory leak**.

> 💡 **Insight:** `string.GetHashCode()` is **randomized per process** in .NET Core and .NET 5+, as protection against hash-flooding DoS attacks. **Never persist string hash codes** or use them across processes. Use a stable hash (`XxHash64`, SHA-256) instead.

---

## 3. Comparison and Culture

### Which methods are ordinal and which are culture-sensitive by default?

| Ordinal (byte-wise, fast) by default | **Culture-sensitive** by default ⚠️ |
|---|---|
| `==`, `Equals(string)`, `string.Equals(a, b)` | `string.Compare(a, b)`, `CompareTo` |
| `Contains(string)`, `Replace` | `StartsWith(string)`, `EndsWith(string)` |
| `IndexOf(char)`, `StartsWith(char)` | `IndexOf(string)`, `LastIndexOf(string)` |
| Dictionary with the default comparer | `OrderBy(s => s)`, `List<string>.Sort()` |
| | `ToUpper()` / `ToLower()` (current culture) |

### ⭐ Rule: always state your intent

```csharp
// Identifiers, keys, file paths, protocol tokens, config keys → Ordinal / OrdinalIgnoreCase
if (string.Equals(header, "Authorization", StringComparison.OrdinalIgnoreCase)) { }
var map = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);

// Text shown to and sorted for humans → CurrentCulture
names.Sort(StringComparer.CurrentCulture);
```

### The Turkish-I problem

```csharp
CultureInfo.CurrentCulture = new CultureInfo("tr-TR");
Console.WriteLine("FILE".ToLower() == "file");            // False ⚠️ ("fıle", dotless ı)
Console.WriteLine("FILE".ToLowerInvariant() == "file");   // True
Console.WriteLine(string.Equals("FILE", "file", StringComparison.OrdinalIgnoreCase)); // True ✅
```

> ⚠️ **Common Mistake:** `a.ToLower() == b.ToLower()` **allocates two strings** and is **culture-dependent**. Use `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)`, which allocates nothing and is correct.

> 🔥 **Expert trap (the .NET 5 ICU change):** since .NET 5, .NET uses **ICU** for globalization on all platforms, including Windows 10+. Culture-sensitive `IndexOf` now treats some characters differently. For example, `"\r\n".IndexOf("\n")` returns **-1**, because `\r\n` is one grapheme. **Fix:** `IndexOf("\n", StringComparison.Ordinal)`. Enable the CA1307/CA1309/CA1310 analyzers to catch these.

---

## 4. Concatenation and StringBuilder

### What `+` compiles to

```csharp
string full = first + " " + last;          // → string.Concat(first, " ", last): ONE allocation ✅
```

### The loop problem: O(n²)

```csharp
string result = "";
for (int i = 0; i < 10_000; i++)
    result += i;                           // ⚠️ each step copies the entire previous string
```

```text
Iteration 1: copy 1 char      → new string
Iteration 2: copy 2 chars     → new string
...
Iteration n: copy n chars     → new string
Total copied ≈ n²/2 characters, plus n garbage strings → GC pressure
```

### StringBuilder

```csharp
var sb = new StringBuilder(capacity: 256);        // pre-size it when you can estimate the length
foreach (var line in lines)
    sb.Append(line.Id).Append(',').AppendLine(line.Name);   // chain calls; don't Append(a + b)
string csv = sb.ToString();                       // one final string
```

**How it works internally:**

```text
StringBuilder = a linked list of char[] CHUNKS (newest first)
┌────────────┐    ┌────────────┐    ┌────────────┐
│ chunk 3    │──► │ chunk 2    │──► │ chunk 1    │
│ [....    ] │    │ [full    ] │    │ [full    ] │
└────────────┘    └────────────┘    └────────────┘
Append: write into the current chunk; when it's full, add a new chunk (no copy of the old data)
ToString(): allocate the final string and copy every chunk into it once
```

- Default capacity **16** characters. Chunks grow, but each chunk is capped at about 8,000 chars to avoid LOH allocations.
- ⚠️ **Not thread-safe.**
- `sb.Append($"Id={id}")` doesn't create a temporary string in .NET 6+: the interpolation handler writes **directly** into the builder.

### When to use what

| Scenario | Best tool |
|---|---|
| A few fixed pieces | `+` or interpolation (a single `Concat`) |
| Joining a collection with a separator | `string.Join(", ", items)` |
| Appending an unknown or large number of times in loops | `StringBuilder` |
| Building many small strings in a hot path | `ObjectPool<StringBuilder>` (Microsoft.Extensions.ObjectPool) |
| You know the exact final length | `string.Create(length, state, (span, s) => …)`: zero intermediate allocations |

> 🧠 **Memory Tip:** "**Fixed count → `+`. Loop → `StringBuilder`. Collection → `Join`.**"

> ⚠️ **Myth:** "always use StringBuilder". For 2–4 parts, `StringBuilder` is **slower** than `+`, because creating the builder and calling `ToString()` costs more than the one `Concat`.

---

## 5. String Interpolation Internals

### Syntax

```csharp
string msg = $"Order {order.Id} total {order.Total:C2} on {order.Date:yyyy-MM-dd}";
string aligned = $"|{name,-10}|{qty,5}|";         // alignment: -10 left, 5 right
string braces = $"{{literal braces}} {value}";    // {{ }} escapes braces
string path = $@"C:\logs\{date:yyyyMMdd}.log";    // verbatim + interpolated
string json = $$"""{ "id": {{id}} }""";           // C# 11 raw interpolated string
```

### How the compiler lowers it (C# 10+)

```csharp
string s = $"Hi {name}, age {age}";
```

```csharp
// Generated (simplified)
var h = new DefaultInterpolatedStringHandler(literalLength: 9, formattedCount: 2);
h.AppendLiteral("Hi ");
h.AppendFormatted(name);
h.AppendLiteral(", age ");
h.AppendFormatted(age);       // generic AppendFormatted<int>: NO boxing, formats directly into a span
string s = h.ToStringAndClear();   // the buffer comes from ArrayPool and is returned afterwards
```

| Before C# 10 | C# 10+ |
|---|---|
| `string.Format("Hi {0}, age {1}", name, age)` | `DefaultInterpolatedStringHandler` |
| Parses the format string at runtime | Parsed at **compile time** |
| **Boxes** value types (`object[]`) | **No boxing** (`ISpanFormattable`) |
| Allocates a params array | Pooled buffer |

### Culture

```csharp
decimal price = 1234.5m;
string local  = $"{price:N2}";                                           // current culture: "1.234,50" in de-DE
string stable = string.Create(CultureInfo.InvariantCulture, $"{price:N2}"); // "1,234.50" ✅ for logs, files, APIs
```

### ⚠️ Interpolation in logging

```csharp
_logger.LogInformation($"User {userId} logged in");          // ❌ builds the string even when Info is disabled, and loses structure
_logger.LogInformation("User {UserId} logged in", userId);    // ✅ structured: UserId becomes a queryable property
```

> 💡 Libraries can define **custom interpolated string handlers**. For example, `Debug.Assert(cond, $"...")` builds the message **only if the assert fails**.

---

## 6. High-Performance String Handling

| Technique | Example | Benefit |
|---|---|---|
| `ReadOnlySpan<char>` slicing | `line.AsSpan(0, 5)` | No `Substring` allocation |
| Span parsing | `int.Parse(line.AsSpan(6, 4))` | Parse without temporary strings |
| Span-based splitting | `MemoryExtensions.Split(span, ranges, ',')` (.NET 8+) | No `string[]` allocation |
| `SearchValues<char>` (.NET 8) | `span.IndexOfAny(Vowels)` | Precomputed, vectorized search |
| `string.Create` | Build a string straight into its final memory | One allocation |
| UTF-8 literals (C# 11) | `"HTTP/1.1"u8` → `ReadOnlySpan<byte>` | Skips UTF-16 → UTF-8 conversion in network code |
| `StringComparer.OrdinalIgnoreCase` dictionaries | `new Dictionary<string,T>(StringComparer.OrdinalIgnoreCase)` | No `ToLower` keys |
| `FrozenDictionary<string,T>` (.NET 8) | Static lookup tables | Faster reads |

```csharp
// Parse "2024-06-15,ORDER-991,1499.50" without allocating substrings
static (DateOnly Date, decimal Amount) ParseLine(ReadOnlySpan<char> line)
{
    int first = line.IndexOf(',');
    int last = line.LastIndexOf(',');
    var date = DateOnly.ParseExact(line[..first], "yyyy-MM-dd", CultureInfo.InvariantCulture);
    var amount = decimal.Parse(line[(last + 1)..], NumberStyles.Number, CultureInfo.InvariantCulture);
    return (date, amount);
}
```

---

## 7. Security and Encoding

| Risk | Example | Defence |
|---|---|---|
| **SQL injection** | `$"SELECT * FROM Users WHERE Name = '{name}'"` | Parameterized queries, EF Core `FromSql($"…")` (parameterizes automatically) — **never** `FromSqlRaw` with interpolation |
| **Log injection** | User input with `\n` forges log lines | Structured logging, encode or strip control characters |
| **XSS** | Writing raw user strings into HTML | Razor encodes by default; `HtmlEncoder.Default.Encode` |
| **Secrets in memory** | Immutable strings can't be wiped, they show up in memory dumps, and the GC may copy them | Keep secrets short-lived; use `byte[]`/`char[]` and clear them (`CryptographicOperations.ZeroMemory`). `SecureString` is **not recommended** for new code |
| **Timing attacks** | `if (token == expected)` stops at the first difference | `CryptographicOperations.FixedTimeEquals(bytesA, bytesB)` |
| **Unicode spoofing / normalization** | `"é"` as 1 char vs `"e" + combining accent` | `string.Normalize(NormalizationForm.FormC)` before comparing user identifiers |

### Text elements vs chars

```csharp
string s = "👍🏽";
Console.WriteLine(s.Length);                                  // 4 (UTF-16 code units)
Console.WriteLine(s.EnumerateRunes().Count());                // 2 (Unicode scalar values)
Console.WriteLine(new StringInfo(s).LengthInTextElements);    // 1 (what the user sees)
```

> ⚠️ Truncating by `Substring(0, n)` can **split a surrogate pair** and produce invalid text. Truncate by text elements for anything users see (names, SMS, UI).

---

## 8. Interview Questions

### 🟢 Beginner

**Q1. Is `string` a value type or a reference type?**
A reference type. It **behaves** like a value because it's immutable and `==` compares contents.

**Q2. What does "strings are immutable" mean?**
A string object can never change after it's created. `Replace`, `ToUpper` and `+` return **new** strings, and the original stays the same.

**Q3. What's the difference between `string.Empty`, `""` and `null`?**
`string.Empty` and `""` are the same zero-length (interned) instance. `null` means there's no object, so calling members on it throws `NullReferenceException`.

### 🟡 Intermediate

**Q4. When should you use `StringBuilder` instead of `+`?**
When you append in a loop or an unknown number of times. `+` with a fixed number of operands compiles to one `string.Concat`, which is faster than a builder.

**Q5. How does `StringBuilder` grow?**
It's a linked list of chunks. When the current chunk is full, it adds a new one without copying the existing data. `ToString()` copies everything into the final string once.

**Q6. What is string interning?**
The runtime keeps a pool of unique strings. Literals (and compile-time constant expressions) are interned automatically, so equal literals share one instance. `string.Intern` adds strings at runtime, and those stay alive for the life of the process.

**Q7. How should you compare strings case-insensitively?**
`string.Equals(a, b, StringComparison.OrdinalIgnoreCase)` for identifiers. Use culture-aware comparison only for human-facing text. Never `ToLower() ==`.

### 🔴 Advanced

**Q8. What changed in string interpolation in C# 10?**
Interpolation now lowers to `DefaultInterpolatedStringHandler`: the format is parsed at compile time, value types are formatted without boxing, and the buffer is pooled. It's often faster than `string.Format`. Custom handlers allow conditional formatting, such as building a message only when it's needed.

**Q9. Why can `"\r\n".IndexOf("\n")` return -1?**
`IndexOf(string)` is culture-sensitive. With ICU (.NET 5+), `\r\n` is a single grapheme cluster, so `\n` alone isn't found. Use `StringComparison.Ordinal`.

**Q10. Why can't you rely on `string.GetHashCode()` across runs?**
It's randomized per process to defend against hash-flooding DoS attacks. Use a deterministic hash for persistence, caching keys across nodes or partitioning.

### 🟣 Expert / Scenario

**Q11. Scenario: an API that builds large CSV exports has high GC time and Gen2 collections. Walk through your fix.**
- Profile with `dotnet-counters` and `dotnet-trace` to find the allocations (string concatenation, `ToString()` of huge builders that land on the LOH).
- **Stream** instead of buffering: write rows straight to the response (`StreamWriter` / `PipeWriter`) so there's no giant string.
- Use spans and `TryFormat` for numbers, `ArrayPool` buffers, `CultureInfo.InvariantCulture`.
- The result is flat memory use regardless of export size.

**Q12. Your multi-tenant app fails only for Turkish customers when matching config keys. Why?**
Culture-sensitive casing (`ToUpper()` / `ToLower()` / `StartsWith(string)`) under `tr-TR` maps `i` ↔ `İ`/`ı` differently. Switch every identifier comparison to `Ordinal` / `OrdinalIgnoreCase`, and turn on the CA1304/CA1307/CA1309/CA1311 analyzers as errors.

**Q13. How do you avoid SQL injection when using string interpolation with EF Core?**
`FromSql($"... {value}")` / `FromSqlInterpolated` turn interpolation holes into **DbParameters**. `FromSqlRaw($"...")` concatenates the values into the SQL text, which is vulnerable. Code review should flag any `Raw` + interpolation.

---

## 9. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- A string is an **immutable reference type** with **ordinal `==`**. Every change allocates a new string.
- `+` with fixed operands is a single `Concat`. **Loops need `StringBuilder`** (or `Join`, or `string.Create`).
- **Always pass a `StringComparison`.** Use ordinal for identifiers and culture for human text.
- C# 10 interpolation avoids boxing and uses pooled buffers, but **not in logging**: use message templates there.
- Hot paths: spans, `string.Create`, `SearchValues`, UTF-8 literals, pooled builders.
- Security: parameterize SQL, use constant-time comparison for secrets, normalize Unicode.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| `==` vs `ReferenceEquals` on strings | Content comparison vs same instance |
| `Equals` vs `Compare` defaults | Ordinal vs **culture-sensitive** |
| `ToLower()` vs `ToLowerInvariant()` | Current culture vs invariant |
| `Length` vs text elements | UTF-16 code units vs visible characters |
| `FromSql($"")` vs `FromSqlRaw($"")` | Parameterized vs injectable |
| `Substring` vs `AsSpan` | Allocates a copy vs a zero-copy view |

### ⚡ Quick revision cheat sheet

```text
string: reference type, immutable, sealed, UTF-16, == ordinal, ≥85KB → LOH
s += in a loop → O(n²); a + b + c → single Concat
StringBuilder: chunk list, default capacity 16, not thread-safe, pre-size it, chain Append
Few parts → + ; loop → StringBuilder ; collection → string.Join ; known length → string.Create
Literals interned; ReferenceEquals("a", runtime "a") false; Intern = lives forever
GetHashCode randomized per process → never persist it
Culture-sensitive by default: Compare, CompareTo, StartsWith(string), IndexOf(string), Sort
Identifiers → StringComparison.Ordinal(IgnoreCase); never ToLower() ==
Turkish I; ICU "\r\n".IndexOf("\n") == -1
$"" (C# 10) → DefaultInterpolatedStringHandler, no boxing; invariant: string.Create(CultureInfo.InvariantCulture, $"")
Logging: templates, not $""
Spans: AsSpan, int.Parse(span), SearchValues, "abc"u8
SQL: FromSql($"") ✅  FromSqlRaw($"") ❌ ; secrets: FixedTimeEquals, ZeroMemory
```

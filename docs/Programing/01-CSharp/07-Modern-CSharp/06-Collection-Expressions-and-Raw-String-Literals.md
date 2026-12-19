# Collection Expressions and Raw String Literals

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Collection Expressions](#1-collection-expressions)
- [2. The Spread Element](#2-the-spread-element)
- [3. Raw String Literals](#3-raw-string-literals)
- [4. Interpolated Raw String Literals](#4-interpolated-raw-string-literals)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Two everyday tasks used to be surprisingly clumsy in C#: **creating collections** and **writing text that contains quotes or spans several lines**. Every collection type had its own syntax (`new int[] { }`, `new List<int> { }`, `ImmutableArray.Create(...)`, `Array.Empty<T>()`), and embedding JSON, SQL, XML or regex in a string meant escaping every `"` and `\`, or fighting verbatim strings (`@"..."`) where quotes become `""`. **Collection expressions** (C# 12) give one syntax - `[1, 2, 3]` - for almost every collection type, plus a spread operator `..` to merge collections. **Raw string literals** (C# 11) - text between `"""` - let you paste text exactly as it is, with no escaping and clean indentation. This note covers both, including how they work with interpolation and which types they support.

> **Remember:** `[ ... ]` builds **any** collection; the target type decides what gets created. `""" ... """` holds text **exactly as written**; the closing quotes decide the indentation.

**Before you read this:** arrays and lists ([Array, List, Dictionary, Hashtable](../04-Collections-and-Generics/01-Array-List-Dictionary-Hashtable.md)) and strings/interpolation ([Strings and StringBuilder](../01-Basics/06-Strings-and-StringBuilder.md)).

---

## 1. Collection Expressions

### 🧭 In a Nutshell

A **collection expression** ⭐ is a list of elements in square brackets: `[1, 2, 3]`. The compiler looks at the **target type** (the type of the variable, parameter or return value it's assigned to) and builds that type - an array, `List<T>`, `Span<T>`, `ImmutableArray<T>` and more.

### 🎯 Why Do We Need It?

Collection expressions give you one short, consistent syntax for creating any collection, and the compiler picks an efficient way to build it. Before C# 12 you had to remember a different creation style for each type, and switching a field from `int[]` to `List<int>` or `ImmutableArray<int>` meant rewriting every initializer.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A universal shopping list. You write the items once; whether they end up in a basket, a bag or a box depends on what you hand to the cashier (the target type).
- **Real project:** Default values for config and options, test data, small lookup sets, returning empty results (`return [];`). The compiler can also optimize: for a known number of elements it pre-sizes the `List<T>`, and constant data assigned to a `ReadOnlySpan<T>` can avoid heap allocation altogether. Hand-written `new List<int>()` followed by many `Add` calls resizes the list several times.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
int[] numbers = [1, 2, 3];
List<string> names = ["Ada", "Lin"];
int[] empty = [];

Console.WriteLine(numbers.Length);           // Output: 3
Console.WriteLine(string.Join(", ", names)); // Output: Ada, Lin
Console.WriteLine(empty.Length);             // Output: 0
```

**Full** - the same syntax across many target types:

```csharp
using System.Collections.Immutable;

int[]                  a = [1, 2, 3];      // array
List<int>              l = [1, 2, 3];      // List<T> (pre-sized)
HashSet<string>        h = ["a", "b", "a"];// any type with a collection initializer
Span<int>              s = [1, 2, 3];      // span
ReadOnlySpan<byte>     r = [0x1, 0x2];     // may use static data, no allocation
IEnumerable<int>       e = [1, 2, 3];      // compiler chooses a concrete type
IReadOnlyList<int>     ro = [1, 2, 3];     // compiler chooses a read-only type
ImmutableArray<int>    im = [1, 2, 3];     // via [CollectionBuilder]

Console.WriteLine(h.Count);                // Output: 2  (duplicate "a" removed)

// As method arguments and return values
static int Sum(IEnumerable<int> xs) => xs.Sum();
Console.WriteLine(Sum([4, 5, 6]));         // Output: 15

static List<string> NoResults() => [];     // nicer than new List<string>()

// ❌ No target type → error CS9176
// var x = [1, 2, 3];
```

Before vs after:

| Before C# 12 | C# 12 |
|---|---|
| `new int[] { 1, 2, 3 }` | `[1, 2, 3]` |
| `new List<int> { 1, 2, 3 }` | `[1, 2, 3]` |
| `Array.Empty<int>()` / `new List<int>()` | `[]` |
| `ImmutableArray.Create(1, 2, 3)` | `[1, 2, 3]` |
| `stackalloc int[] { 1, 2, 3 }` (as `Span<int>`) | `[1, 2, 3]` |

Supported target types:

| Target type | What the compiler does |
|---|---|
| Array `T[]` | Allocates an array of exact size |
| `Span<T>` / `ReadOnlySpan<T>` | Uses stack/inline or static data where possible |
| Type with collection initializer (`List<T>`, `HashSet<T>`, ...) | `new()` then `Add` for each element (pre-sized where possible) |
| `IEnumerable<T>`, `IReadOnlyCollection<T>`, `IReadOnlyList<T>` | Compiler-chosen read-only implementation |
| `ICollection<T>`, `IList<T>` | A `List<T>` |
| Type with `[CollectionBuilder]` (`ImmutableArray<T>`, `ImmutableList<T>`, ...) | Calls the builder's `Create(ReadOnlySpan<T>)` method |

### 🔑 Key Takeaway

`[...]` has **no type of its own**: it always needs a target type. Use it for every new collection literal.

---

## 2. The Spread Element

### 🧭 In a Nutshell

Inside a collection expression, `..x` ("spread") inserts **all elements** of another collection at that position.

### 🎯 Why Do We Need It?

Spread lets you combine collections and single items in one readable line, without `Concat(...).Append(...).ToList()` chains or manual `AddRange` calls.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
int[] first = [1, 2];
int[] second = [3, 4];

int[] all = [..first, ..second];
Console.WriteLine(string.Join(",", all));   // Output: 1,2,3,4
```

**Full** - mixing items, spreads and LINQ:

```csharp
string[] defaults = ["read"];
string[] extra = ["write", "delete"];
bool isAdmin = true;

List<string> permissions =
[
    ..defaults,                                  // spread an array
    "comment",                                   // single item
    ..(isAdmin ? extra : []),                    // conditional spread
    ..extra.Where(p => p.StartsWith("w"))        // spread any IEnumerable<T>
];

Console.WriteLine(string.Join(", ", permissions));
// Output: read, comment, write, delete, write
```

Trace of how `permissions` is built:

| Step | Element | List after step |
|---|---|---|
| 1 | `..defaults` | `[read]` |
| 2 | `"comment"` | `[read, comment]` |
| 3 | `..(isAdmin ? extra : [])` | `[read, comment, write, delete]` |
| 4 | `..extra.Where(...)` | `[read, comment, write, delete, write]` |

### 🔑 Key Takeaway

`..` = "pour this collection in here". It works with anything enumerable.

> **Memory hook:** "Brackets build, dots dump."

---

## 3. Raw String Literals

### 🧭 In a Nutshell

A **raw string literal** ⭐ starts and ends with at least three double quotes `"""`. Everything inside is taken **literally**: no escape sequences, quotes and backslashes are normal characters, and multi-line text keeps its shape.

### 🎯 Why Do We Need It?

Raw strings let you paste JSON, SQL, XML, regex or file paths into code exactly as they appear elsewhere, so you can read them, copy them back out and test them. With regular strings you escape every `"` and `\`; with verbatim strings (`@"..."`) you double every quote and the indentation of your code leaks into the text.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Putting a document in a clear plastic sleeve instead of retyping it. What you see is exactly what's inside.
- **Real project:** SQL queries in Dapper repositories, JSON test fixtures, expected output in snapshot tests, regex patterns, code templates in source generators. An escaping mistake in a regular string (one missing `\`) silently changes a regex or produces invalid JSON - a bug that's hard to see.

### 💻 Code: Simple First, Then Full

**Simple** - single line:

```csharp
string path = """C:\temp\new\file.txt""";
string quote = """She said "hello" to me""";

Console.WriteLine(path);   // Output: C:\temp\new\file.txt
Console.WriteLine(quote);  // Output: She said "hello" to me
```

**Full** - multi-line and the indentation rule:

```csharp
string json = """
    {
      "name": "Ada",
      "path": "C:\\data"
    }
    """;
Console.WriteLine(json);
// Output:
// {
//   "name": "Ada",
//   "path": "C:\\data"
// }

// Text that itself contains """ → use more quotes outside
string doc = """"
    Raw strings start with """ and end with """.
    """";
Console.WriteLine(doc);
// Output: Raw strings start with """ and end with """.
```

How the indentation rule works:

```
string sql = """
····SELECT *            ← 4 spaces removed
······FROM Orders       ← 4 removed, 2 kept
····""";                ← closing quotes are indented 4 spaces
    ▲
    └── the whitespace before the closing """ is removed from every line
```

Rules for multi-line raw strings:

1. The opening `"""` must be followed by a **new line** (nothing else on that line).
2. The closing `"""` must be on its **own line**.
3. The whitespace before the closing `"""` is removed from **every** content line.
4. The first new line (after opening) and last new line (before closing) are **not** part of the string.
5. Every content line must start with that same whitespace, or you get a compile error.

Comparison of string kinds:

| Kind | Syntax | Escapes `\n` | Quote inside | Multi-line | Indent handling |
|---|---|---|---|---|---|
| Regular | `"a\"b"` | ✅ processed | `\"` | via `\n` | n/a |
| Verbatim | `@"a""b"` | ❌ literal | `""` | ✅ | Code indent leaks in |
| Raw (C# 11) | `"""a"b"""` | ❌ literal | just `"` | ✅ | Trimmed by closing `"""` |

### 🔑 Key Takeaway

Raw strings: **no escaping at all**, and the closing `"""` sets the left margin. Need `"""` inside? Use four quotes outside.

---

## 4. Interpolated Raw String Literals

### 🧭 In a Nutshell

Add `$` before a raw string to interpolate values: `$"""Hello {name}"""`. Add **more** `$` signs (`$$"""`) when the text itself contains `{` `}` - then you need that many braces (`{{name}}`) to interpolate, and single braces are plain text.

### 🎯 Why Do We Need It?

JSON, CSS and C# code templates are full of braces. With normal interpolated strings you must double every literal brace (`{{` `}}`), which makes templates unreadable. The `$$` rule flips that: literal braces stay single, and interpolation uses double braces.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
string name = "Ada";
string greeting = $"""Hello "{name}"!""";
Console.WriteLine(greeting);    // Output: Hello "Ada"!
```

**Full** - JSON with `$$`:

```csharp
string user = "Ada";
int age = 36;

string json = $$"""
    {
      "user": "{{user}}",
      "age": {{age}},
      "tags": { "vip": true }
    }
    """;
Console.WriteLine(json);
// Output:
// {
//   "user": "Ada",
//   "age": 36,
//   "tags": { "vip": true }
// }
```

| Prefix | Interpolation hole | Literal brace |
|---|---|---|
| `$"""` | `{x}` | Not allowed directly (text with `{` needs `$$`) |
| `$$"""` | `{{x}}` | `{` |
| `$$$"""` | `{{{x}}}` | `{` and `{{` |

### 🔑 Key Takeaway

Count the `$`: **N dollar signs = N braces to interpolate**. Fewer braces are plain text.

---

## Where It's Used in Real Projects

**1. SQL in a Dapper repository**

```csharp
public Task<IEnumerable<Order>> GetRecentAsync(int customerId) =>
    _db.QueryAsync<Order>("""
        SELECT o.Id, o.Total, o.CreatedAt
        FROM   Orders o
        WHERE  o.CustomerId = @customerId
          AND  o.CreatedAt >= DATEADD(day, -30, GETUTCDATE())
        ORDER BY o.CreatedAt DESC
        """, new { customerId });
```

Values still go in as parameters (`@customerId`), never interpolated into SQL text - that would allow SQL injection.

**2. Integration test with JSON body and expected roles**

```csharp
[Fact]
public async Task Creates_user()
{
    string[] roles = ["reader", "editor"];
    var body = $$"""
        { "email": "a@b.com", "roles": [{{string.Join(",", roles.Select(r => $"\"{r}\""))}}] }
        """;

    var response = await _client.PostAsync("/users",
        new StringContent(body, Encoding.UTF8, "application/json"));

    Assert.Equal(HttpStatusCode.Created, response.StatusCode);
}
```

**3. Options with sensible defaults**

```csharp
public class CorsOptions
{
    public List<string> AllowedOrigins { get; set; } = ["https://app.example.com"];
    public string[] AllowedMethods { get; set; } = ["GET", "POST"];
}
```

---

## Which One Should I Use?

| Need | Use |
|---|---|
| Fixed list of values | `[a, b, c]` |
| Empty collection | `[]` |
| Combine collections | `[..x, ..y]` |
| Build dynamically with loops/conditions | `List<T>` + `Add`, or LINQ |
| Short text without quotes or backslashes | Regular `"..."` / `$"..."` |
| Text with quotes, backslashes or many lines | Raw `"""..."""` |
| Template full of `{ }` (JSON, CSS, code) | `$$"""..."""` |
| Text containing `"""` | `""""...""""` |

```mermaid
flowchart TD
    A[String literal] --> B{Has quotes, backslashes<br/>or multiple lines?}
    B -- No --> C["Regular or $ interpolated string"]
    B -- Yes --> D{Needs values inserted?}
    D -- No --> E["Raw string"]
    D -- Yes --> F{Text contains braces?}
    F -- No --> G["$ raw string, hole = {x}"]
    F -- Yes --> H["$$ raw string, hole = {{x}}"]
```

---

## Common Mistakes

**Collection expressions**
- Using `var`: `var list = [1, 2];` doesn't compile (CS9176). Give it a type.
- Expecting dictionary syntax. C# 12/13 have no `[key: value]` form; use a collection initializer:

```csharp
// ❌
Dictionary<string, int> d = ["a": 1];
// ✅
Dictionary<string, int> d = new() { ["a"] = 1 };
```

- Assuming `IEnumerable<int> e = [1, 2];` gives a `List<int>` you can cast and modify. The compiler picks the type; don't cast it.

**Raw string literals**
- Putting text on the same line as the opening `"""` in a multi-line string → compile error.
- A content line indented **less** than the closing `"""` → compile error ("line does not start with the same whitespace as the closing line").

```csharp
// ❌ closing quotes are indented more than the content
var s = """
  hello
    """;
// ✅
var s = """
    hello
    """;
```

- Interpolating user input into SQL raw strings. Raw strings make SQL readable; they don't make it safe. Use parameters.

---

## Try It Yourself

**Exercise 1 (easy):** Create `int[] evens = [2, 4, 6]` and `int[] odds = [1, 3, 5]`, combine them with `0` at the front into a `List<int>`, and print it.

**Exercise 2 (easy):** Store the Windows path `C:\Users\Ada\"My Files"` in a string without any escaping.

**Exercise 3 (medium):** Build this JSON with a raw interpolated string, where `id` and `name` come from variables:

```json
{
  "id": 7,
  "name": "Lin",
  "meta": {}
}
```

### Answers

```csharp
// 1
int[] evens = [2, 4, 6];
int[] odds = [1, 3, 5];
List<int> all = [0, ..evens, ..odds];
Console.WriteLine(string.Join(" ", all));   // Output: 0 2 4 6 1 3 5

// 2
string path = """C:\Users\Ada\"My Files" """.TrimEnd();
Console.WriteLine(path);                    // Output: C:\Users\Ada\"My Files"
// (a single-line raw string can't end with a quote right before """,
//  so add a space and trim it, or use a multi-line raw string)

// 3
int id = 7; string name = "Lin";
string json = $$"""
    {
      "id": {{id}},
      "name": "{{name}}",
      "meta": {}
    }
    """;
Console.WriteLine(json);
```

---

## Interview Questions

### Q1. ⭐ What is a collection expression?

> **Answer:** C# 12 syntax `[e1, e2, ..spread]` that creates a collection of the target type - arrays, spans, `List<T>`, interfaces like `IEnumerable<T>`, and types with `[CollectionBuilder]` such as `ImmutableArray<T>`. It has no natural type, so it needs a target type.

---

### Q2. Why doesn't `var x = [1, 2, 3];` compile?

> **Answer:** A collection expression has no natural type; the compiler needs the target type to know whether to create an array, list, span, etc. Error CS9176.

---

### Q3. ⭐ What does the spread element `..` do?

> **Answer:** Inside a collection expression, `..x` inserts every element of the enumerable `x` at that position, e.g. `[..a, 0, ..b]`.

---

### Q4. How can a custom collection type support collection expressions?

> **Answer:** Either support collection initializers (implement `IEnumerable<T>` with an `Add` method and a parameterless constructor) or add `[CollectionBuilder(typeof(Builder), "Create")]`, where `Create` takes a `ReadOnlySpan<T>` and returns the collection.

---

### Q5. ⭐ What are raw string literals and how is indentation handled?

> **Answer:** C# 11 strings delimited by three or more `"` where nothing is escaped. In multi-line form, the whitespace before the closing `"""` is removed from every line, and the newline after the opening and before the closing delimiters are not included.

---

### Q6. How do you include `{` and `}` in an interpolated raw string?

> **Answer:** Use more `$` signs than the number of consecutive braces in the text. With `$$"""`, a single `{` is literal and `{{expr}}` is an interpolation hole.

---

### Q7. How do you put `"""` inside a raw string?

> **Answer:** Delimit the string with more quotes than the longest quote run inside it, e.g. use `""""` (four) to contain `"""`.

---

### Q8. Raw vs verbatim strings - what's the difference?

> **Answer:** Verbatim strings (`@"..."`) need `""` for a quote and keep the code's indentation inside the text. Raw strings need no escaping for quotes at all and strip the common indentation based on the closing delimiter.

---

Prev: [Top-Level Statements, Usings and File-Scoped Namespaces](05-Top-Level-Statements-Usings-and-File-Scoped-Namespaces.md) · Up: [Modern CSharp](README.md) · Next: [Feature List by Version (C# 7 to 13)](07-Feature-List-by-Version-CSharp-7-to-13.md)

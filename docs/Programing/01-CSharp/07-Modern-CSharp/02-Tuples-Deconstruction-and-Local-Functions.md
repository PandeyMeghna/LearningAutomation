# Tuples, Deconstruction and Local Functions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Tuples](#1-tuples)
- [2. Deconstruction](#2-deconstruction)
- [3. Local Functions](#3-local-functions)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Sometimes a method naturally produces **more than one value** (a min and a max, a success flag and a result), and sometimes a method needs a **small helper** that nobody else should call. Before C# 7 you had awkward options: `out` parameters, a throw-away class, `System.Tuple` with meaningless `Item1`/`Item2` names, or a private method that cluttered the whole class. C# 7 added **value tuples** (lightweight groups of values with names), **deconstruction** (unpacking a tuple or object into separate variables in one line) and **local functions** (methods declared inside other methods). This note covers all three and how they fit together.

> **Remember:** Tuple = "a quick, unnamed mini-struct". Deconstruction = "unpack it into variables". Local function = "a private helper that lives inside one method".

**Before you read this:** methods and `out` parameters ([Methods and Parameters](../01-Basics/03-Methods-and-Parameters.md)), value vs reference types ([Value vs Reference Types](../03-Types-and-Memory/01-Value-vs-Reference-Types.md)) and lambdas ([Delegates, Lambdas and Events](../06-Advanced-Features/01-Delegates-Lambdas-and-Events.md)).

---

## 1. Tuples

### 🧭 In a Nutshell

A **tuple** ⭐ groups a few values into one, like `(string Name, int Age)`. Modern C# tuples are `System.ValueTuple` - a **struct** (value type), so they are cheap and live on the stack in most cases. You can give each element a name.

### 🎯 Why Do We Need It?

Tuples let a method return several values without inventing a new type. Before them, returning "min and max" meant `out` parameters (clumsy, can't be used in `async` methods) or a one-off class (extra file, extra allocation). The old `System.Tuple<int,int>` was a class (heap allocation) and only had `Item1`, `Item2` names, so code like `result.Item2` told the reader nothing.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A tuple is a **sticky note** with two or three items on it. Great for passing something quickly to a colleague; bad as a permanent filing system.
- **Real project:** Private helpers returning `(bool ok, string error)`, LINQ projections, dictionary keys from two values `(customerId, date)`. If you use tuples in a **public API**, the names are not part of the runtime type, and every caller is tied to the element order - a record is safer there.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
(int Min, int Max) MinMax(int[] numbers) => (numbers.Min(), numbers.Max());

var result = MinMax([4, 9, 1]);
Console.WriteLine($"{result.Min} - {result.Max}"); // Output: 1 - 9
Console.WriteLine(result);                          // Output: (1, 9)
```

**Full** - names, inference, equality and keys:

```csharp
// 1. Creating tuples
var t1 = (1, "Ada");                       // unnamed: Item1, Item2
(int Id, string Name) t2 = (2, "Lin");     // named in the type
var t3 = (Id: 3, Name: "Bo");              // named in the literal

// 2. Name inference (C# 7.1): names come from the variables
int count = 5; string label = "items";
var t4 = (count, label);
Console.WriteLine(t4.label);               // Output: items

// 3. Item1/Item2 always still work
Console.WriteLine(t2.Item2);               // Output: Lin

// 4. Tuples are mutable value types
t2.Name = "Lee";
Console.WriteLine(t2);                     // Output: (2, Lee)

// 5. Equality (C# 7.3): compares element by element; names are ignored
Console.WriteLine((1, "a") == (Id: 1, Name: "a"));   // Output: True

// 6. As a composite dictionary key (value equality + good hashing)
var sales = new Dictionary<(string Region, int Year), decimal>
{
    [("EU", 2024)] = 100m,
    [("US", 2024)] = 250m
};
Console.WriteLine(sales[("US", 2024)]);    // Output: 250
```

| Member / operation | What it does in plain words |
|---|---|
| `ItemN` | The Nth element (always available, even with names) |
| `Equals(other)` / `==` | True if every element is equal, in order |
| `GetHashCode()` | Combines element hashes - works as a dictionary key |
| `ToString()` | Prints `(1, Ada)` |
| `CompareTo(other)` | Compares element by element (used for sorting) |
| `Deconstruct(...)` | Built-in; lets you unpack the tuple |

`System.Tuple` vs `ValueTuple`:

| | `System.Tuple<T1,T2>` (old) | `(T1, T2)` = `ValueTuple` (C# 7) |
|---|---|---|
| Kind | Class (heap) | Struct (usually no allocation) |
| Element names | Only `Item1`, `Item2` | Custom names |
| Mutable | No | Yes (fields) |
| Syntax | `Tuple.Create(1, "a")` | `(1, "a")` |

### 🔑 Key Takeaway

Tuple names are **compile-time sugar**: at runtime it is just `ValueTuple<int, string>`. Use tuples for short-lived, local groupings; use a record when the data travels or has meaning.

> **Memory hook:** "Tuples for **inside** a method or class, records for **across** boundaries."

---

## 2. Deconstruction

### 🧭 In a Nutshell

**Deconstruction** ⭐ splits one value into several variables: `var (min, max) = MinMax(nums);`. It works on tuples, records, `KeyValuePair` and any type with a `Deconstruct` method.

### 🎯 Why Do We Need It?

Deconstruction lets you name the pieces right where you use them, instead of writing `result.Item1`, `result.Item2` or three separate assignment lines. It also gives you a one-line swap and clean `foreach` loops over dictionaries.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
var (name, age) = ("Ada", 36);
Console.WriteLine($"{name} is {age}");  // Output: Ada is 36

int a = 1, b = 2;
(a, b) = (b, a);                         // swap without a temp variable
Console.WriteLine($"{a} {b}");           // Output: 2 1
```

**Full** - custom types, discards and mixing:

```csharp
public class Point
{
    public int X { get; }
    public int Y { get; }
    public Point(int x, int y) { X = x; Y = y; }

    // The compiler looks for a method with this exact name and out params
    public void Deconstruct(out int x, out int y) { x = X; y = Y; }
}

var (x, y) = new Point(3, 4);
Console.WriteLine(x + y);                       // Output: 7

// Discard '_' : ignore values you don't need
var (_, onlyY) = new Point(3, 4);
Console.WriteLine(onlyY);                       // Output: 4

// Explicit types
(int px, int py) = new Point(5, 6);

// Into existing variables
int ex, ey;
(ex, ey) = new Point(7, 8);

// C# 10: mix new and existing in one deconstruction
int existing;
(existing, var fresh) = (1, 2);

// Dictionary entries (KeyValuePair has Deconstruct in .NET Core 2.0+)
var stock = new Dictionary<string, int> { ["Pen"] = 10, ["Book"] = 2 };
foreach (var (item, qty) in stock)
    Console.WriteLine($"{item}: {qty}");
// Output:
// Pen: 10
// Book: 2

// Records get Deconstruct for free
public record Person(string Name, int Age);
var (n, _) = new Person("Lin", 30);
Console.WriteLine(n);                           // Output: Lin
```

Step-by-step trace of `(a, b) = (b, a);` with `a = 1, b = 2`:

| Step | What happens | a | b |
|---|---|---|---|
| 1 | Right side evaluated into a temp tuple `(2, 1)` | 1 | 2 |
| 2 | `a` = temp.Item1 | 2 | 2 |
| 3 | `b` = temp.Item2 | 2 | 1 |

### 🔑 Key Takeaway

Any type can be deconstructed if it has `void Deconstruct(out T1 a, out T2 b, ...)` (instance or extension method). Use `_` to discard parts you don't need.

---

## 3. Local Functions

### 🧭 In a Nutshell

A **local function** is a method declared **inside** another method. Only the outer method can call it, and it can read the outer method's local variables.

### 🎯 Why Do We Need It?

Local functions keep a helper next to the only code that uses it, so the class doesn't fill up with tiny private methods. Compared to a lambda stored in a variable, a local function can be **recursive** easily, can be **generic**, can be called **before** its declaration, can use `yield`, and usually doesn't allocate a delegate (a lambda that captures variables allocates a closure object on the heap).

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A chef's personal note clipped to one recipe card - it only makes sense for that dish, so it shouldn't go in the restaurant's main manual.
- **Real project:** Argument validation for iterator and `async` methods. Without a local function, a `yield` method's argument checks run only when someone **starts enumerating**, so a bad argument throws far away from the call site, which makes the bug hard to trace.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
int SumOfSquares(int[] values)
{
    int total = 0;
    foreach (var v in values) total += Square(v);
    return total;

    static int Square(int n) => n * n;   // local function (static = captures nothing)
}

Console.WriteLine(SumOfSquares([1, 2, 3])); // Output: 14
```

**Full** - eager validation for an iterator, recursion and capturing:

```csharp
public static IEnumerable<int> Range(int start, int count)
{
    // Runs immediately when Range(...) is called
    if (count < 0) throw new ArgumentOutOfRangeException(nameof(count));
    return Iterate();

    // The lazy part lives in a local iterator function
    IEnumerable<int> Iterate()
    {
        for (int i = 0; i < count; i++)   // captures start/count from outer scope
            yield return start + i;
    }
}

var seq = Range(5, 3);
Console.WriteLine(string.Join(",", seq));  // Output: 5,6,7
// Range(0, -1);  // throws right here, not later during foreach

// Recursive + generic local function
long Factorial(int n)
{
    return Calc(n);
    static long Calc(int k) => k <= 1 ? 1 : k * Calc(k - 1);
}
Console.WriteLine(Factorial(5));           // Output: 120

T FirstOr<T>(IEnumerable<T> items, T fallback)
{
    return Pick();
    T Pick() { foreach (var i in items) return i; return fallback; }
}
Console.WriteLine(FirstOr(Array.Empty<string>(), "none")); // Output: none
```

Local function vs lambda vs private method:

| | Local function | Lambda in a variable | Private method |
|---|---|---|---|
| Scope | One method | One method | Whole class |
| Call before declaring | ✅ | ❌ | ✅ |
| Recursion | ✅ natural | Awkward | ✅ |
| Generic | ✅ | ❌ | ✅ |
| `yield` / iterator | ✅ | ❌ | ✅ |
| Heap allocation when capturing | Usually none (struct closure) | Closure + delegate | n/a |
| `static` to forbid capturing | ✅ (C# 8) | ✅ (C# 9) | n/a |

### 🔑 Key Takeaway

Use a local function when a helper is used by **one method only**. Mark it `static` when it doesn't need outer variables - the compiler then guarantees no accidental capture.

---

## Where It's Used in Real Projects

**1. Returning a result plus status from a private parser**

```csharp
private static (bool Ok, decimal Value, string? Error) ParsePrice(string input) =>
    decimal.TryParse(input, out var v) && v >= 0
        ? (true, v, null)
        : (false, 0m, $"Invalid price '{input}'");

var (ok, price, error) = ParsePrice("12.50");
Console.WriteLine(ok ? price.ToString() : error);   // Output: 12.50
```

**2. Grouping in LINQ with a tuple key**

```csharp
var totals = orders
    .GroupBy(o => (o.Region, o.Date.Year))
    .Select(g => (g.Key.Region, g.Key.Year, Total: g.Sum(o => o.Amount)));

foreach (var (region, year, total) in totals)
    Console.WriteLine($"{region} {year}: {total}");
```

**3. Async method with eager validation**

```csharp
public Task<string> DownloadAsync(string url)
{
    ArgumentException.ThrowIfNullOrEmpty(url);   // thrown synchronously
    return Core();

    async Task<string> Core()
    {
        using var http = new HttpClient();
        return await http.GetStringAsync(url);
    }
}
```

---

## Which One Should I Use?

| Need to return several values from... | Use |
|---|---|
| A private/internal helper | Tuple `(bool Ok, T Value)` |
| A public API or something stored/serialized | `record` |
| A `TryXxx` pattern (`TryParse` style) | `bool` + `out` parameter |
| An `async` method | Tuple or record (`out` isn't allowed) |

```mermaid
flowchart TD
    A[Need a helper function] --> B{Used by more than one method?}
    B -- Yes --> C[Private method]
    B -- No --> D{Passed around as a value?<br/>e.g. to LINQ / event}
    D -- Yes --> E[Lambda]
    D -- No --> F[Local function<br/>static if no captures]
```

---

## Common Mistakes

**Tuples**
- Returning tuples from public APIs; callers depend on element order and names aren't part of the runtime type (lost with `dynamic`/reflection, and `System.Text.Json` serializes them as `Item1`, `Item2`).
- Big tuples like `(int, string, bool, DateTime, decimal, int)` - unreadable. More than 3 elements usually means you want a record.

```csharp
// ❌
(string, string, int, bool) GetUser() => ...;
// ✅
record UserSummary(string Name, string Email, int Age, bool Active);
```

**Deconstruction**
- Wrong number of variables: `var (a, b) = (1, 2, 3);` doesn't compile. Use `_` for the extras.
- Writing `Deconstruct` with a return value or non-`out` parameters - the compiler won't find it.

**Local functions**
- Capturing and modifying outer variables by accident. Mark helpers `static` to prevent it.
- Putting validation inside the iterator body itself, so it runs late (see the `Range` example).

---

## Try It Yourself

**Exercise 1 (easy):** Write `(int Words, int Chars) Stats(string text)` and deconstruct its result for `"hello modern world"`.

**Exercise 2 (medium):** Add a `Deconstruct` method to a `Rectangle` class (`Width`, `Height`) and print the area using deconstruction.

**Exercise 3 (medium):** Write `IEnumerable<string> ReadNonEmpty(string[] lines)` that throws `ArgumentNullException` **immediately** if `lines` is null, and lazily yields non-empty lines.

### Answers

```csharp
// 1
(int Words, int Chars) Stats(string text) =>
    (text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length, text.Length);

var (words, chars) = Stats("hello modern world");
Console.WriteLine($"{words} words, {chars} chars"); // Output: 3 words, 18 chars

// 2
public class Rectangle(int width, int height)
{
    public int Width { get; } = width;
    public int Height { get; } = height;
    public void Deconstruct(out int w, out int h) => (w, h) = (Width, Height);
}
var (w, h) = new Rectangle(3, 4);
Console.WriteLine(w * h);                            // Output: 12

// 3
IEnumerable<string> ReadNonEmpty(string[] lines)
{
    ArgumentNullException.ThrowIfNull(lines);
    return Iterate();

    IEnumerable<string> Iterate()
    {
        foreach (var l in lines)
            if (!string.IsNullOrWhiteSpace(l)) yield return l;
    }
}
```

---

## Interview Questions

### Q1. ⭐ What is the difference between `System.Tuple` and `ValueTuple`?

> **Answer:** `System.Tuple` is an immutable class (heap allocation) with only `Item1..Item7` names. `ValueTuple` (C# 7 tuple syntax) is a mutable struct with custom element names and language support for literals, deconstruction and `==`.

---

### Q2. ⭐ Are tuple element names available at runtime?

> **Answer:** No. Names are compile-time only. At runtime the type is `ValueTuple<T1, T2>`; the compiler records names in a `[TupleElementNames]` attribute on method signatures, but reflection, `dynamic` and serializers generally see `Item1`, `Item2`.

---

### Q3. ⭐ How do you make your own class deconstructable?

> **Answer:** Add a `public void Deconstruct(out T1 a, out T2 b, ...)` method (instance or extension). The compiler calls it for `var (a, b) = obj;`. You can overload it with different parameter counts.

---

### Q4. How does tuple equality work?

> **Answer:** Since C# 7.3, `==` and `!=` compare tuples element by element, in order, using each element's own `==`. Element names are ignored. Both tuples must have the same number of elements.

---

### Q5. ⭐ Local function vs lambda - when to use which?

> **Answer:** Use a local function for a named helper inside one method: it supports recursion, generics, `yield`, can be called before its declaration and usually avoids delegate/closure allocations. Use a lambda when you need a delegate value, such as passing it to LINQ or an event.

---

### Q6. What does `static` mean on a local function?

> **Answer:** (C# 8) The local function cannot capture any local variables or `this` from the enclosing method. It prevents accidental captures and guarantees no closure.

---

### Q7. Why use a local function for argument validation in an iterator?

> **Answer:** Code in a `yield` method runs only when enumeration starts. Splitting it into an outer method that validates and a local iterator function that yields makes the exceptions happen immediately at the call site.

---

### Q8. How do you swap two variables in modern C#?

> **Answer:** With tuple deconstruction: `(a, b) = (b, a);`. The right side is evaluated into a temporary tuple first, so no explicit temp variable is needed.

---

Prev: [Records, init, with, required and Primary Constructors](01-Records-Init-Required-and-Primary-Constructors.md) · Up: [Modern CSharp](README.md) · Next: [Pattern Matching and Switch Expressions](03-Pattern-Matching-and-Switch-Expressions.md)

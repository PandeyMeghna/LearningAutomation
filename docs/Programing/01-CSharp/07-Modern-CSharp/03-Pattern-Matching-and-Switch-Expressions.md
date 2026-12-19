# Pattern Matching and Switch Expressions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Pattern Matching](#1-pattern-matching)
- [2. The Pattern Catalog](#2-the-pattern-catalog)
- [3. Switch Expressions](#3-switch-expressions)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

A lot of code asks questions about data: "Is this object a `Circle`?", "Is the amount between 0 and 100?", "Is this a premium customer from the EU with more than 5 orders?". The old way was a chain of `if`/`else`, casts and `null` checks that hid the real business rule. **Pattern matching** (C# 7 to 11) lets you describe the **shape** of the data you're looking for - its type, its property values, its range, its list elements - and test it in one readable expression. **Switch expressions** (C# 8) turn a multi-branch decision into a compact expression that returns a value, and the compiler warns you if you forgot a case. This note covers every pattern type with examples, and when to use `is`, `switch` statements or `switch` expressions.

> **Remember:** A **pattern** describes what the data should look like. `is` tests one pattern; a `switch` expression picks the first matching pattern and returns its value.

**Before you read this:** control flow and the classic `switch` ([Control Flow and Loops](../01-Basics/02-Control-Flow-and-Loops.md)), inheritance and casting ([02-OOP](../02-OOP/README.md)), records and deconstruction ([01](01-Records-Init-Required-and-Primary-Constructors.md), [02](02-Tuples-Deconstruction-and-Local-Functions.md)).

---

## 1. Pattern Matching

### 🧭 In a Nutshell

**Pattern matching** ⭐ checks whether a value has a certain shape and, if it does, can pull pieces out into new variables - in a single step. You use it with `is`, in `switch` statements and in `switch` expressions.

### 🎯 Why Do We Need It?

Pattern matching gives you "check and extract" in one expression, so business rules read like the rules themselves. Before it, you wrote a type check, then a cast, then null checks, then property checks - four lines of plumbing, and a chance to cast to the wrong type or forget the null check (`NullReferenceException`).

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** An airport security scanner with templates: "bag shaped like a laptop", "liquid over 100 ml". The bag either matches a template or it doesn't, and if it matches, the officer knows exactly what's inside.
- **Real project:** Mapping exceptions to HTTP status codes, pricing and discount rules, parsing commands or messages, state machines. Without patterns, these become deeply nested `if` blocks where adding one rule risks breaking another.

### 💻 Code: Simple First, Then Full

**Simple** - type pattern with `is`:

```csharp
object value = "hello";

// Old way
if (value is string)
{
    var s1 = (string)value;
    Console.WriteLine(s1.Length);
}

// Pattern matching: test + cast + new variable in one step
if (value is string s)
    Console.WriteLine(s.Length);          // Output: 5

// Null checks read naturally
if (value is not null) Console.WriteLine("has value"); // Output: has value
```

**Full** - combining patterns in one rule:

```csharp
public record Address(string Country, string City);
public record Customer(string Name, int Orders, bool IsPremium, Address Address);

static decimal Discount(Customer c) =>
    c is { IsPremium: true, Address.Country: "DE" or "FR", Orders: > 5 }
        ? 0.20m
        : 0.05m;

var anna = new Customer("Anna", 8, true, new Address("DE", "Berlin"));
Console.WriteLine(Discount(anna));         // Output: 0.20
```

Step by step, `c is { IsPremium: true, Address.Country: "DE" or "FR", Orders: > 5 }` means:

1. `c` is not null (a property pattern `{ }` always checks this first).
2. `c.IsPremium` equals `true`.
3. `c.Address` is not null **and** `c.Address.Country` is `"DE"` or `"FR"` (extended property pattern, C# 10).
4. `c.Orders` is greater than 5 (relational pattern, C# 9).

### 🔑 Key Takeaway

A pattern is a **test**, not an assignment. Patterns never throw on `null`; they simply don't match.

---

## 2. The Pattern Catalog

### 🧭 In a Nutshell

C# has about a dozen kinds of patterns, and you can nest and combine them freely. Learn them as building blocks.

### 🎯 Why Do We Need It?

Knowing the full catalog lets you express almost any data check declaratively. Each pattern was added to remove a specific kind of boilerplate (casts, range checks, tuple comparisons, array index checks).

### 💻 Code: Simple First, Then Full

| Pattern ⭐ | Syntax example | Matches when... | Version |
|---|---|---|---|
| Constant | `x is 0`, `x is null`, `s is "OK"` | Value equals the constant | 7 |
| Type / declaration | `o is string s` | Type matches; `s` gets the cast value | 7 |
| `var` | `o is var v` | Always (captures the value) | 7 |
| Discard | `_` | Always (in switch expressions) | 8 |
| Property | `p is { Age: 18 }` | Not null and properties match | 8 |
| Positional | `pt is (0, 0)` | `Deconstruct` values match | 8 |
| Tuple | `(a, b) is (1, _)` | Each element matches | 8 |
| Relational | `n is > 0`, `n is <= 100` | Comparison is true | 9 |
| Logical | `and`, `or`, `not` | Combined patterns match | 9 |
| Parenthesized | `n is (> 0 and < 10) or 100` | Groups patterns | 9 |
| Type (no variable) | `o is string` inside a switch arm | Type matches | 9 |
| Extended property | `{ Address.City: "Pune" }` | Nested property matches | 10 |
| List | `arr is [1, 2, 3]` | Length and elements match | 11 |
| Slice | `arr is [1, .., 9]`, `[_, .. var rest]` | Any number of middle elements | 11 |

**Simple** - a few common ones:

```csharp
int n = 42;
Console.WriteLine(n is > 0 and < 100);          // Output: True
Console.WriteLine(n is 1 or 2 or 3);             // Output: False

char ch = 'k';
Console.WriteLine(ch is (>= 'a' and <= 'z') or (>= 'A' and <= 'Z')); // Output: True
```

**Full** - one example per family:

```csharp
public record Point(int X, int Y);

// Positional pattern (uses the record's Deconstruct)
static string Quadrant(Point p) => p switch
{
    (0, 0)                 => "Origin",
    ( > 0, > 0)            => "Q1",
    ( < 0, > 0)            => "Q2",
    ( < 0, < 0)            => "Q3",
    ( > 0, < 0)            => "Q4",
    _                      => "On an axis"
};
Console.WriteLine(Quadrant(new Point(3, -2)));  // Output: Q4

// Tuple pattern: decide on two values together
static string Rps(string a, string b) => (a, b) switch
{
    ("rock", "scissors") or ("paper", "rock") or ("scissors", "paper") => "Player 1",
    var (x, y) when x == y => "Draw",
    _                      => "Player 2"
};
Console.WriteLine(Rps("rock", "scissors"));     // Output: Player 1

// List and slice patterns (C# 11)
static string Describe(int[] items) => items switch
{
    []                     => "empty",
    [var only]             => $"one item: {only}",
    [var first, .., var last] => $"from {first} to {last}",
};
Console.WriteLine(Describe([]));                // Output: empty
Console.WriteLine(Describe([7]));               // Output: one item: 7
Console.WriteLine(Describe([1, 5, 9, 4]));      // Output: from 1 to 4

// Capture the slice
if (new[] { "cmd", "a", "b" } is ["cmd", .. var args])
    Console.WriteLine(args.Length);              // Output: 2

// 'when' guard: extra condition that patterns can't express
object o = 15;
string size = o switch
{
    int i when i % 2 == 0 => "even int",
    int                   => "odd int",
    _                     => "not an int"
};
Console.WriteLine(size);                        // Output: odd int
```

How the compiler reads a list pattern `[var first, .., var last]`:

```
[ 1, 5, 9, 4 ]
  ▲  └──┬──┘  ▲
first   ..   last     → needs Length >= 2, then reads [0] and [^1]
```

### 🔑 Key Takeaway

Patterns are **composable**: put a relational pattern inside a property pattern inside a list pattern. Use `when` only for conditions patterns can't express (comparing two variables, calling a method).

> **Memory hook:** "**T**ype, **P**roperty, **P**osition, **R**ange, **L**ist" - *"The Pizza Place Rarely Lies"*.

---

## 3. Switch Expressions

### 🧭 In a Nutshell

A **switch expression** ⭐ (C# 8) is a `switch` that **returns a value**: `var x = input switch { pattern => result, ... };`. Each line is an "arm". The first arm whose pattern matches wins.

### 🎯 Why Do We Need It?

Switch expressions give you a compact, expression-based way to map inputs to outputs, with compiler help for missing cases. The classic `switch` statement needs `case`, `break`, a variable declared outside and assigned in every branch, and it's easy to forget a branch and leave the variable unassigned or fall through to the wrong logic.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A vending machine button panel: press a code, get exactly one item. There's no "fall through to the next slot".
- **Real project:** Mapping enums to strings/colors, status codes to messages, exceptions to HTTP responses, state machine transitions. If a new enum value is added and you used `if`/`else`, nothing warns you. With a switch expression without `_`, the compiler warns (CS8509) that the switch is not exhaustive.

### 💻 Code: Simple First, Then Full

**Simple** - statement vs expression:

```csharp
enum Level { Low, Medium, High }
Level level = Level.Medium;

// Classic switch statement
string color1;
switch (level)
{
    case Level.Low:    color1 = "green";  break;
    case Level.Medium: color1 = "yellow"; break;
    case Level.High:   color1 = "red";    break;
    default:           color1 = "gray";   break;
}

// Switch expression
string color2 = level switch
{
    Level.Low    => "green",
    Level.Medium => "yellow",
    Level.High   => "red",
    _            => "gray"
};
Console.WriteLine(color2);                 // Output: yellow
```

**Full** - type patterns, property patterns, guards and throw:

```csharp
public abstract record Shape;
public record Circle(double Radius) : Shape;
public record Rectangle(double W, double H) : Shape;
public record Triangle(double Base, double Height) : Shape;

static double Area(Shape shape) => shape switch
{
    Circle { Radius: <= 0 }      => throw new ArgumentException("Bad radius"),
    Circle c                     => Math.PI * c.Radius * c.Radius,
    Rectangle { W: var w, H: var h } when w == h => w * w,      // square
    Rectangle (var w, var h)     => w * h,
    Triangle t                   => 0.5 * t.Base * t.Height,
    null                         => throw new ArgumentNullException(nameof(shape)),
    _                            => throw new NotSupportedException(shape.GetType().Name)
};

Console.WriteLine(Area(new Rectangle(3, 3)));        // Output: 9
Console.WriteLine(Area(new Triangle(4, 5)));         // Output: 10
Console.WriteLine(Area(new Circle(1)).ToString("F2")); // Output: 3.14
```

How the switch expression is evaluated:

```mermaid
flowchart TD
    A[shape] --> B{Arm 1 matches?}
    B -- yes --> R1[return result 1]
    B -- no --> C{Arm 2 matches?}
    C -- yes --> R2[return result 2]
    C -- no --> D{...}
    D -- none match --> E[SwitchExpressionException<br/>at runtime]
```

| Feature | `switch` statement | `switch` expression |
|---|---|---|
| Returns a value | ❌ (assign in each case) | ✅ |
| `break` needed | ✅ | ❌ |
| Patterns and `when` | ✅ (C# 7+) | ✅ |
| Multiple statements per branch | ✅ | ❌ (one expression; call a method) |
| Exhaustiveness warning | ❌ | ✅ CS8509 |
| No match at runtime | Nothing happens | Throws `SwitchExpressionException` |

### 🔑 Key Takeaway

Order matters: put **specific** arms first and `_` last. The compiler errors (CS8510) if an arm can never be reached because an earlier one already covers it.

---

## Where It's Used in Real Projects

**1. Exception to HTTP status mapping (ASP.NET Core middleware)**

```csharp
static int ToStatusCode(Exception ex) => ex switch
{
    ArgumentException or FormatException  => StatusCodes.Status400BadRequest,
    UnauthorizedAccessException           => StatusCodes.Status403Forbidden,
    KeyNotFoundException                  => StatusCodes.Status404NotFound,
    TimeoutException                      => StatusCodes.Status504GatewayTimeout,
    _                                     => StatusCodes.Status500InternalServerError
};
```

**2. State machine for an order**

```csharp
enum OrderState { New, Paid, Shipped, Cancelled }
enum OrderEvent { Pay, Ship, Cancel }

static OrderState Next(OrderState s, OrderEvent e) => (s, e) switch
{
    (OrderState.New,  OrderEvent.Pay)    => OrderState.Paid,
    (OrderState.Paid, OrderEvent.Ship)   => OrderState.Shipped,
    (OrderState.New or OrderState.Paid, OrderEvent.Cancel) => OrderState.Cancelled,
    _ => throw new InvalidOperationException($"Cannot {e} when {s}")
};

Console.WriteLine(Next(OrderState.New, OrderEvent.Pay));  // Output: Paid
```

**3. Tax bands with relational patterns**

```csharp
static decimal TaxRate(decimal income) => income switch
{
    < 0        => throw new ArgumentOutOfRangeException(nameof(income)),
    <= 10_000  => 0m,
    <= 50_000  => 0.20m,
    _          => 0.40m
};
```

---

## Which One Should I Use?

| Situation | Best choice |
|---|---|
| One yes/no check (type, null, range) | `is` pattern |
| Many branches, each producing a value | `switch` expression |
| Many branches, each running several statements | `switch` statement with patterns |
| Behaviour that belongs to the type and grows with new types | Polymorphism (virtual method) |

```mermaid
flowchart TD
    A[Decision on data] --> B{Only one condition?}
    B -- Yes --> C[if x is pattern]
    B -- No --> D{Each branch returns a value?}
    D -- Yes --> E[switch expression]
    D -- No --> F[switch statement]
    A --> G{New types added often?<br/>Same op on each}
    G -- Yes --> H[virtual method / polymorphism]
```

> Rule of thumb: pattern matching is great when the **set of types is stable** and operations change often (e.g. a fixed set of messages). Polymorphism is better when **new types are added often**.

---

## Common Mistakes

**Pattern matching**
- Confusing `is not A or B` with `is not (A or B)`. `not` binds tighter than `or`:

```csharp
// ❌ means (not "A") or "B"  → true for almost everything
if (code is not "A" or "B") { }
// ✅
if (code is not ("A" or "B")) { }
```

- Using `== null` on types that overload `==`; `is null` always does a real null check.
- Expecting a pattern variable to be usable outside the matching branch (`if (o is string s) ... else { s... }` - `s` is not definitely assigned there).

**Switch expressions**
- Putting `_` or a general type before specific arms → error CS8510 (unreachable arm).

```csharp
// ❌
shape switch { Shape s => 1, Circle c => 2 };
// ✅
shape switch { Circle c => 2, Shape s => 1 };
```

- Leaving out `_` and ignoring warning CS8509 → `SwitchExpressionException` at runtime when an unexpected value arrives (enums can hold any integer, e.g. `(Level)99`).
- Trying to run multiple statements in an arm. Use a method call or a `switch` statement.

---

## Try It Yourself

**Exercise 1 (easy):** Write `string Grade(int score)` with a switch expression: 90+ "A", 80-89 "B", 70-79 "C", below 70 "F", and throw for values outside 0-100.

**Exercise 2 (medium):** Given `record Order(decimal Total, string Country, bool IsFirst)`, return the shipping fee: free if `Total >= 100`, 0 if it's the first order from "IN", 5 for "IN", 15 otherwise.

**Exercise 3 (medium):** Using a list pattern, write `string Cmd(string[] args)` that returns `"help"` for `[]` or `["-h"]`, `"add {x}"` for `["add", var x]`, `"bad"` for anything else.

### Answers

```csharp
// 1
static string Grade(int score) => score switch
{
    < 0 or > 100 => throw new ArgumentOutOfRangeException(nameof(score)),
    >= 90        => "A",
    >= 80        => "B",
    >= 70        => "C",
    _            => "F"
};
Console.WriteLine(Grade(85));   // Output: B

// 2
public record Order(decimal Total, string Country, bool IsFirst);
static decimal Shipping(Order o) => o switch
{
    { Total: >= 100 }                   => 0m,
    { Country: "IN", IsFirst: true }    => 0m,
    { Country: "IN" }                   => 5m,
    _                                   => 15m
};
Console.WriteLine(Shipping(new Order(40, "IN", false)));  // Output: 5

// 3
static string Cmd(string[] args) => args switch
{
    [] or ["-h"]     => "help",
    ["add", var x]   => $"add {x}",
    _                => "bad"
};
Console.WriteLine(Cmd(["add", "milk"]));  // Output: add milk
```

---

## Interview Questions

### Q1. ⭐ What is pattern matching in C#?

> **Answer:** A way to test a value against a shape (type, constant, property values, range, position, list elements) and optionally extract parts into variables in the same expression. It is used with `is`, `switch` statements and `switch` expressions.

---

### Q2. ⭐ What is the difference between a switch statement and a switch expression?

> **Answer:** A switch expression returns a value, uses `pattern => result` arms, has no `break` or fall-through, and the compiler checks exhaustiveness. A switch statement runs blocks of statements and doesn't produce a value.

---

### Q3. ⭐ What happens if no arm of a switch expression matches?

> **Answer:** A `System.Runtime.CompilerServices.SwitchExpressionException` (an `InvalidOperationException`) is thrown at runtime. The compiler warns with CS8509 if it can see that not all inputs are covered; add a `_` arm to handle the rest.

---

### Q4. Why is `x is null` preferred over `x == null`?

> **Answer:** `==` can be overloaded by a type and may not do a pure null check. `is null` always checks the reference directly. `is not null` is the readable negation.

---

### Q5. What are relational and logical patterns?

> **Answer:** Added in C# 9. Relational patterns compare with `<`, `<=`, `>`, `>=` against constants (`n is > 0`). Logical patterns combine patterns with `and`, `or`, `not` (`n is > 0 and < 10`). Precedence is `not` > `and` > `or`; use parentheses to be clear.

---

### Q6. What is a property pattern, and does it check for null?

> **Answer:** `obj is { Prop: pattern }` matches when `obj` is not null and each listed property matches its pattern. Yes, it checks for null first; `obj is { }` is a common "not null" check.

---

### Q7. What are list patterns?

> **Answer:** C# 11 patterns that match arrays, lists and other countable, indexable types by their elements: `[1, 2]`, `[_, _]`, and slice patterns with `..` like `[first, .., last]` or `[.., var lastTwo, _]`.

---

### Q8. When would you choose polymorphism over pattern matching?

> **Answer:** When new types are added frequently and each must implement the same operation - a virtual method keeps the logic with the type, and you don't need to update every switch. Pattern matching fits when the set of types is fixed but new operations are added often, or when the data comes from outside (DTOs, messages).

---

### Q9. What is the `when` clause?

> **Answer:** A guard on a `case` or switch arm: the arm matches only if the pattern matches **and** the `when` condition is true. Use it for conditions patterns can't express, like comparing two captured variables.

---

Prev: [Tuples, Deconstruction and Local Functions](02-Tuples-Deconstruction-and-Local-Functions.md) · Up: [Modern CSharp](README.md) · Next: [Nullable Reference Types](04-Nullable-Reference-Types.md)

# Records, init, with, required and Primary Constructors

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Records](#1-records)
- [2. Init-Only Setters](#2-init-only-setters)
- [3. with Expressions](#3-with-expressions)
- [4. required Members](#4-required-members)
- [5. Primary Constructors](#5-primary-constructors)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Most business code moves **data** around: a DTO (Data Transfer Object, a plain class that carries data between layers) from an API, an event from a queue, a config section, a money value. Before C# 9, writing a safe data class meant typing a constructor, read-only properties, `Equals`, `GetHashCode`, `ToString` and a "copy with one change" method by hand, for every type. Modern C# gives you five features that remove almost all of that boilerplate: **records** (data types with value equality), **`init`** setters (set once, then read-only), **`with`** expressions (copy with changes), **`required`** members (the compiler forces callers to set them) and **primary constructors** (constructor parameters declared on the type line).

> **Remember:** `record` = data with value equality. `init` = settable only while creating. `with` = copy and change. `required` = "you must set this". Primary constructor = parameters on the class line.

**Before you read this:** classes, properties and constructors ([02-OOP](../02-OOP/README.md)), and value vs reference types ([Struct vs Class vs Record](../03-Types-and-Memory/05-Struct-vs-Class-vs-Record.md)).

```mermaid
flowchart LR
    A[C# 9: record, init, with] --> B[C# 10: record struct, with on structs]
    B --> C[C# 11: required]
    C --> D[C# 12: primary constructors for class/struct]
```

---

## 1. Records

### 🧭 In a Nutshell

A **record** ⭐ is a class (or struct) that the compiler fills in for you. You declare the data, and the compiler generates a constructor, properties, **value equality** (two records are equal when their data is equal), a readable `ToString`, a `Deconstruct` method and support for `with`.

### 🎯 Why Do We Need It?

Records give you a complete, correct data type in one line. A normal class compares by **reference** (two objects are equal only if they are the same object in memory). For data like "an address" or "a money amount", you want two objects with the same values to be equal. Doing that by hand means writing `Equals`, `GetHashCode`, `==`, `!=` and `ToString` - about 40 lines that are easy to get wrong and easy to forget to update when you add a property.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Two printed receipts with the same shop, date and amount are "the same receipt" for an accountant, even though they are two pieces of paper. That is value equality. Two *people* with the same name are still different people - that is reference equality (use a class).
- **Real project:** API request/response DTOs, domain events (`OrderPlaced`), value objects (`Money`, `Address`), cache keys. If you used a plain class as a dictionary key or in a `HashSet`, lookups with a "new but identical" object would silently fail because class equality checks references.

### 💻 Code: Simple First, Then Full

**Simple** - a positional record (parameters on the type line):

```csharp
public record Person(string Name, int Age);

var a = new Person("Ada", 36);
var b = new Person("Ada", 36);

Console.WriteLine(a == b);           // Output: True   (value equality)
Console.WriteLine(ReferenceEquals(a, b)); // Output: False (two objects)
Console.WriteLine(a);                // Output: Person { Name = Ada, Age = 36 }
```

**Full** - what the compiler generates, and the record kinds:

```csharp
// 1. record (= record class): reference type, init-only properties
public record Person(string Name, int Age);

// 2. record struct (C# 10): value type, properties are MUTABLE (get; set;)
public record struct Point(int X, int Y);

// 3. readonly record struct (C# 10): value type, init-only properties
public readonly record struct Money(decimal Amount, string Currency);

// 4. Nominal record: no positional parameters, you write the properties
public record Customer
{
    public int Id { get; init; }
    public string Email { get; init; } = "";
}

// Records can add members and inherit from other records
public record Employee(string Name, int Age, string Dept) : Person(Name, Age)
{
    public string Badge => $"{Name} ({Dept})";
}

var e = new Employee("Lin", 30, "IT");
var (name, age, dept) = e;                  // generated Deconstruct
Console.WriteLine($"{name} {age} {dept}");  // Output: Lin 30 IT
Console.WriteLine(e.Badge);                 // Output: Lin (IT)

var p = new Point(1, 2);
p.X = 10;                                   // allowed: record struct is mutable
Console.WriteLine(p);                       // Output: Point { X = 10, Y = 2 }
```

Step by step, for `record Person(string Name, int Age)` the compiler writes:

| Generated member | What it does in plain words |
|---|---|
| Primary constructor `Person(string Name, int Age)` | Sets the two properties |
| `public string Name { get; init; }` | One property per parameter, set-once |
| `Equals(Person? other)` / `Equals(object?)` | True when the type and every property value match |
| `GetHashCode()` | Hash built from all property values (safe as a dictionary key) |
| `operator ==` / `operator !=` | Call `Equals`, so `==` compares values |
| `ToString()` | Prints `Person { Name = Ada, Age = 36 }` |
| `PrintMembers(StringBuilder)` | Helper used by `ToString`; override it to hide fields |
| `Deconstruct(out string Name, out int Age)` | Lets you write `var (n, a) = person;` |
| Protected copy constructor + hidden `<Clone>$` | Used by `with` to make a copy |
| `EqualityContract` | Makes a `Person` never equal an `Employee`, even with same values |

### 🔑 Key Takeaway

A record is "a class/struct whose identity is its data". Use it for things you compare by value, not for things with an identity (like an `Order` entity in a database).

> **Memory hook:** "Records are **receipts**, classes are **people**."

---

## 2. Init-Only Setters

### 🧭 In a Nutshell

An `init` accessor is a setter that only works **during object creation**: in the constructor, in an object initializer `{ ... }`, or in a `with` expression. After that, the property is read-only.

### 🎯 Why Do We Need It?

`init` lets you use friendly object-initializer syntax **and** keep the object immutable (unchangeable after creation). Before C# 9 you had to choose: `{ get; set; }` gives nice syntax but anyone can change the value later; `{ get; }` is safe but forces a long constructor with every value in the right order.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
public class Settings
{
    public string Url { get; init; } = "";
    public int TimeoutSeconds { get; init; } = 30;
}

var s = new Settings { Url = "https://api.example.com" }; // OK: during creation
// s.Url = "x";   // ❌ compile error CS8852: init-only property
Console.WriteLine($"{s.Url} {s.TimeoutSeconds}");
// Output: https://api.example.com 30
```

**Full** - where `init` can and cannot be set:

```csharp
public class Product
{
    public string Sku { get; init; }
    public decimal Price { get; init; }

    public Product(string sku) => Sku = sku;        // ✅ constructor

    public void Rename(string sku)
    {
        // Sku = sku;  // ❌ normal method: not allowed
    }
}

var p1 = new Product("A1") { Price = 9.99m };       // ✅ object initializer
// var p2 = p1 with { Price = 5m };  // ❌ not allowed: with needs a record/struct/anonymous type

public record ProductRecord(string Sku, decimal Price);
var r1 = new ProductRecord("A1", 9.99m);
var r2 = r1 with { Price = 5m };                    // ✅ with expression sets init
Console.WriteLine(r2);  // Output: ProductRecord { Sku = A1, Price = 5 }
```

| Where you try to set it | `set` | `init` | `get` only |
|---|---|---|---|
| Constructor | ✅ | ✅ | ✅ |
| Object initializer `{ X = 1 }` | ✅ | ✅ | ❌ |
| `with` expression | ✅ | ✅ | ❌ |
| Any time later | ✅ | ❌ | ❌ |

### 🔑 Key Takeaway

`init` = "set once while building, read-only afterwards". It is a compile-time rule; reflection or serializers can still write it.

---

## 3. with Expressions

### 🧭 In a Nutshell

`with` makes a **copy** of a record (or struct, or anonymous type) and changes only the properties you list: `var b = a with { Age = 37 };`. The original stays unchanged.

### 🎯 Why Do We Need It?

Immutable objects never change, so to "update" one you create a new one. `with` gives you that copy in one line instead of calling a constructor and passing every unchanged value again (and breaking that call every time a property is added).

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Photocopy a form, then use correction fluid on one box. The original form is untouched.
- **Real project:** State management (Redux-style reducers, Blazor state), event sourcing, test data builders: `var expired = validToken with { ExpiresAt = past };`. If you mutated a shared object instead, other threads or components holding a reference would see the change unexpectedly - a classic source of hard-to-find bugs.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
public record Person(string Name, int Age);

var ada = new Person("Ada", 36);
var older = ada with { Age = 37 };

Console.WriteLine(ada);   // Output: Person { Name = Ada, Age = 36 }
Console.WriteLine(older); // Output: Person { Name = Ada, Age = 37 }
```

**Full** - shallow copy trace:

```csharp
public record Order(int Id, List<string> Items);

var o1 = new Order(1, new List<string> { "Pen" });
var o2 = o1 with { Id = 2 };

o2.Items.Add("Book");                  // ⚠ same List object in both!
Console.WriteLine(o1.Items.Count);     // Output: 2
Console.WriteLine(o1 == o2);           // Output: False (Id differs)

var o3 = o1 with { };                  // exact shallow copy
Console.WriteLine(o1 == o3);           // Output: True (same Id, same List reference)

// C# 10: with also works on structs and anonymous types
var pt = new { X = 1, Y = 2 };
var moved = pt with { X = 5 };
Console.WriteLine(moved);              // Output: { X = 5, Y = 2 }
```

What happens in memory for `o1 with { Id = 2 }`:

```
o1 ──► Order { Id = 1, Items ─┐ }
                              ├──► List ["Pen", "Book"]
o2 ──► Order { Id = 2, Items ─┘ }     (one shared list)
```

1. The compiler calls the hidden `<Clone>$` method, which uses the copy constructor to copy every field.
2. Reference fields (like `Items`) are copied as **references**, so the list is shared.
3. The `init` setters in `{ ... }` run on the new copy.

### 🔑 Key Takeaway

`with` = copy + change, and the copy is **shallow**. Use immutable collections (`ImmutableList<T>`, `IReadOnlyList<T>`) inside records if you need real immutability.

---

## 4. required Members

### 🧭 In a Nutshell

`required` (C# 11) marks a property or field that **every caller must set** in the object initializer. If they forget, the code does not compile.

### 🎯 Why Do We Need It?

`required` gives you object-initializer syntax with the safety of a constructor. With only `init`, a caller can write `new User { }` and get an object with a `null` email - the bug only shows up at runtime. Constructors fix that but get long and fragile as properties grow. `required` moves the check to compile time.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
public class User
{
    public required string Email { get; init; }
    public string? Nickname { get; init; }
}

var u = new User { Email = "ada@site.com" };   // ✅
// var bad = new User();   // ❌ CS9035: Required member 'User.Email' must be set
Console.WriteLine(u.Email); // Output: ada@site.com
```

**Full** - with a constructor that sets the required members:

```csharp
using System.Diagnostics.CodeAnalysis;

public class ApiOptions
{
    public required string BaseUrl { get; init; }
    public required string ApiKey { get; init; }
    public int Retries { get; init; } = 3;

    public ApiOptions() { }

    [SetsRequiredMembers]                  // "trust me, I set them all"
    public ApiOptions(string baseUrl, string apiKey)
    {
        BaseUrl = baseUrl;
        ApiKey = apiKey;
    }
}

var a = new ApiOptions { BaseUrl = "https://x", ApiKey = "k" }; // ✅ initializer
var b = new ApiOptions("https://y", "k2");                      // ✅ attributed ctor
Console.WriteLine($"{a.BaseUrl} {b.BaseUrl} {b.Retries}");
// Output: https://x https://y 3
```

| Keyword | Can callers skip it? | When is it checked? |
|---|---|---|
| `init` | Yes | Never (may stay default/null) |
| `required` | No | Compile time |
| Constructor parameter | No | Compile time |

### 🔑 Key Takeaway

`required` = "constructor-level safety with initializer-level readability". It works with `set` or `init`, and pairs well with nullable reference types (no more CS8618 warnings).

---

## 5. Primary Constructors

### 🧭 In a Nutshell

A **primary constructor** (C# 12 for classes and structs) puts constructor parameters right after the type name: `class Service(ILogger logger)`. The parameters are in scope everywhere in the class body.

### 🎯 Why Do We Need It?

Primary constructors remove the "declare field, write constructor, assign field" ritual. This matters most in **dependency injection** (DI: the framework creates your object and passes in the services it needs), where a class with four dependencies used to need 12+ lines of plumbing.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Instead of filling in a separate delivery form, you write the address directly on the parcel.
- **Real project:** ASP.NET Core services, controllers and handlers that receive `ILogger<T>`, `DbContext`, `HttpClient`. Important: unlike records, a class primary constructor does **not** create public properties, and the parameters are **mutable**. If you assume they behave like `readonly` fields, someone can reassign `logger = null` inside a method.

### 💻 Code: Simple First, Then Full

**Simple** - before and after:

```csharp
// Before C# 12
public class OrderService
{
    private readonly IOrderRepository _repo;
    public OrderService(IOrderRepository repo) => _repo = repo;
    public Order? Get(int id) => _repo.Find(id);
}

// C# 12
public class OrderService(IOrderRepository repo)
{
    public Order? Get(int id) => repo.Find(id);   // parameter used directly
}
```

**Full** - initializing properties, validation and chaining:

```csharp
public class BankAccount(string owner, decimal opening)
{
    // 1. Use a parameter to initialize a property (no hidden capture)
    public string Owner { get; } = string.IsNullOrWhiteSpace(owner)
        ? throw new ArgumentException("Owner required", nameof(owner))
        : owner;

    // 2. Copy into a readonly field if you want it to be read-only
    private readonly decimal _opening = opening;

    public decimal Balance { get; private set; } = opening;

    // 3. Every other constructor must call the primary one with this(...)
    public BankAccount(string owner) : this(owner, 0m) { }

    public void Deposit(decimal amount) => Balance += amount;
    public override string ToString() => $"{Owner}: {Balance} (opened with {_opening})";
}

var acc = new BankAccount("Ada", 100m);
acc.Deposit(50m);
Console.WriteLine(acc);                    // Output: Ada: 150 (opened with 100)
Console.WriteLine(new BankAccount("Lin")); // Output: Lin: 0 (opened with 0)
```

Record vs class primary constructor:

| | `record Person(string Name)` | `class Person(string name)` |
|---|---|---|
| Public property generated? | ✅ `Name { get; init; }` | ❌ none |
| Parameter mutable? | n/a (property is init) | ✅ yes, can be reassigned |
| Value equality / ToString? | ✅ | ❌ |
| Naming convention | PascalCase (it becomes a property) | camelCase (it is a parameter) |

### 🔑 Key Takeaway

Primary constructor parameters are **parameters, not fields or properties**. If you need read-only state or a public property, assign the parameter to one explicitly.

---

## Where It's Used in Real Projects

**1. API DTOs and validation-friendly requests**

```csharp
public record CreateOrderRequest
{
    public required string CustomerId { get; init; }
    public required IReadOnlyList<OrderLine> Lines { get; init; }
    public string? Coupon { get; init; }
}
public record OrderLine(string Sku, int Qty);
```

**2. Domain events and immutable state updates**

```csharp
public record CartState(IReadOnlyList<string> Items, decimal Total);

static CartState AddItem(CartState s, string sku, decimal price) =>
    s with { Items = [.. s.Items, sku], Total = s.Total + price };
```

**3. DI services with primary constructors**

```csharp
public class InvoiceHandler(IInvoiceRepository repo, ILogger<InvoiceHandler> logger)
{
    public async Task HandleAsync(int id)
    {
        logger.LogInformation("Handling invoice {Id}", id);
        await repo.MarkPaidAsync(id);
    }
}
```

---

## Which One Should I Use?

| Need | Use |
|---|---|
| Data compared by value (DTO, event, value object) | `record` (or `readonly record struct` if small, < ~16 bytes) |
| Entity with identity and changing state (EF Core entity) | `class` |
| Read-only after creation, nice initializer syntax | `{ get; init; }` |
| Caller must always set a value | `required` |
| Copy an immutable object with a change | `with` |
| Class that just stores injected dependencies | Primary constructor |

```mermaid
flowchart TD
    A[New type] --> B{Compared by its data?}
    B -- No --> C[class<br/>+ primary ctor for DI]
    B -- Yes --> D{Small and short-lived?}
    D -- Yes --> E[readonly record struct]
    D -- No --> F[record]
    F --> G{Must every caller set some props?}
    G -- Yes --> H[add required]
```

---

## Common Mistakes

**Records**
- Using a record as an EF Core entity. Entities have identity and change over time; value equality and `with` copies confuse change tracking.
- Expecting collections inside a record to be compared by content. `List<T>` compares by reference:

```csharp
// ❌ looks equal, isn't
record Team(List<string> Members);
new Team(["A"]) == new Team(["A"]);   // False

// ✅ compare content yourself, or override Equals
a.Members.SequenceEqual(b.Members);    // True
```

- Forgetting that `record struct` properties are **mutable**. Use `readonly record struct` for immutability.

**init / with**
- Thinking `with` deep-copies. It is shallow; nested objects are shared.
- Trying `with` on a normal class (only records, structs and anonymous types).

**required**
- Assuming `required` checks for `null`. `new User { Email = null! }` compiles. It only checks that you *assigned* something.
- Adding a constructor that sets the members but forgetting `[SetsRequiredMembers]`, so callers still get CS9035.

**Primary constructors**
- Using the parameter in a method **and** to initialize a property: the value is stored twice and can get out of sync (compiler warning CS9124).

```csharp
// ❌ two copies of 'name'
class Tag(string name) { public string Name { get; set; } = name; public string Show() => name; }
// ✅ use one source of truth
class Tag(string name) { public string Name { get; set; } = name; public string Show() => Name; }
```

- Expecting the parameter to be `readonly`. It is not; copy it to a `readonly` field if that matters.

---

## Try It Yourself

**Exercise 1 (easy):** Create a `record Book(string Title, string Author, int Year)`. Make a second book that is the same as the first but with `Year = 2024`. Print both and check equality.

**Exercise 2 (medium):** Create a class `EmailMessage` whose `To` and `Subject` must always be set, `Body` is optional, and none can be changed after creation.

**Exercise 3 (medium):** Rewrite this with a primary constructor, keeping `_clock` read-only:

```csharp
public class TokenService
{
    private readonly TimeProvider _clock;
    public TokenService(TimeProvider clock) => _clock = clock;
    public DateTimeOffset Expiry() => _clock.GetUtcNow().AddHours(1);
}
```

### Answers

```csharp
// 1
public record Book(string Title, string Author, int Year);
var b1 = new Book("C#", "Ada", 2020);
var b2 = b1 with { Year = 2024 };
Console.WriteLine(b1);        // Output: Book { Title = C#, Author = Ada, Year = 2020 }
Console.WriteLine(b2);        // Output: Book { Title = C#, Author = Ada, Year = 2024 }
Console.WriteLine(b1 == b2);  // Output: False
Console.WriteLine(b1 == (b2 with { Year = 2020 })); // Output: True

// 2
public class EmailMessage
{
    public required string To { get; init; }
    public required string Subject { get; init; }
    public string Body { get; init; } = "";
}

// 3
public class TokenService(TimeProvider clock)
{
    private readonly TimeProvider _clock = clock;
    public DateTimeOffset Expiry() => _clock.GetUtcNow().AddHours(1);
}
```

---

## Interview Questions

### Q1. ⭐ What is a record, and how is it different from a class?

> **Answer:** A record is a class (or struct) for which the compiler generates value-based equality, `GetHashCode`, `==`/`!=`, a readable `ToString`, `Deconstruct` (positional records) and `with` support. A class compares by reference by default. Both are reference types (`record` = `record class`).

| | class | record |
|---|---|---|
| Equality | Reference | Value (all members) |
| `ToString` | Type name | `Type { Prop = value, ... }` |
| `with` | ❌ | ✅ |
| Best for | Entities, services | DTOs, events, value objects |

---

### Q2. ⭐ What is the difference between `record`, `record struct` and `readonly record struct`?

> **Answer:** `record` is a reference type with init-only positional properties. `record struct` is a value type whose positional properties are mutable (`get; set;`). `readonly record struct` is a value type with init-only properties - the immutable struct option.

---

### Q3. ⭐ What does `init` do?

> **Answer:** It is a setter that can only be called during object construction - in a constructor, object initializer or `with` expression. Afterwards the property is read-only. It enables immutable objects with object-initializer syntax.

---

### Q4. ⭐ Is a `with` expression a deep copy?

> **Answer:** No. It is a shallow copy: value fields are copied, reference fields are copied as references, so nested objects (like a `List<T>`) are shared between the original and the copy.

---

### Q5. What is the difference between `required` and a constructor parameter?

> **Answer:** Both force the caller to provide a value at compile time. `required` lets you use object-initializer syntax and named properties, so adding a new member doesn't break every constructor call's parameter order. A constructor can also validate values; `required` only checks that a value was assigned.

---

### Q6. What is `[SetsRequiredMembers]` for?

> **Answer:** It tells the compiler that a constructor sets all required members, so callers using that constructor don't need to set them in an initializer. The compiler trusts it and does not verify it.

---

### Q7. ⭐ How does a primary constructor on a class differ from one on a record?

> **Answer:** On a record, each parameter becomes a public init-only property. On a class or struct, parameters are just in scope for the whole body; no property is generated, and the parameter is mutable. If a member uses the parameter, the compiler captures it into a hidden private field.

---

### Q8. Why should you avoid records for EF Core entities?

> **Answer:** Entities have identity (primary key) and change over time. Record value equality treats two different rows with the same data as equal, and `with` creates new instances that EF Core's change tracker doesn't know about. Use classes for entities and records for DTOs.

---

### Q9. Can records inherit?

> **Answer:** Yes, a record can inherit from another record (not from a class, and a class can't inherit from a record). Equality includes an `EqualityContract`, so a base record and a derived record with the same values are not equal. Record structs cannot inherit.

---

Up: [Modern CSharp](README.md) · Next: [Tuples, Deconstruction and Local Functions](02-Tuples-Deconstruction-and-Local-Functions.md)

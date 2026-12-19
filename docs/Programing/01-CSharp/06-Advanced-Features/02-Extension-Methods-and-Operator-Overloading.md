# Extension Methods and Operator Overloading

## Table of Contents

1. [Extension Methods](#1-extension-methods)
2. [Operator Overloading](#2-operator-overloading)
3. [Which One Should I Use?](#3-which-one-should-i-use)
4. [Interview Questions](#4-interview-questions)

## What Is This About?

C# offers two ways to make user-defined types feel like built-in types. **Extension methods** add method-call syntax to an existing type without changing or inheriting from it. **Operator overloading** defines what operators such as `+`, `==` or `<` mean for your own type.

Both features improve readability when used carefully. They do not truly modify a type, and they should preserve the meaning developers naturally expect.

| Feature | What it provides | Typical example |
|---|---|---|
| Extension method | Method syntax for an existing type | `text.IsValidEmail()` |
| Operator overload | Natural operator syntax for a custom type | `money1 + money2` |

> **Remember:** Extension methods are static methods called with instance syntax. Operator overloads are static methods that give existing C# operators a sensible meaning for your type.

---

## 1. Extension Methods

An **extension method** is a static method that the compiler allows you to call as if it were an instance method on another type. The first parameter starts with `this` and says which type is extended.

Extension methods are useful when you do not own the target type, cannot change its source code, or want optional helper APIs kept outside the core class.

### The problem

A normal helper works but reads from right to left and becomes noisy when several operations are chained:

```csharp
string normalized = TextHelpers.NormalizeEmail(email);
bool valid = TextHelpers.IsValidEmail(normalized);
```

Extension syntax reads in the order operations happen:

```csharp
string normalized = email.NormalizeEmail();
bool valid = normalized.IsValidEmail();
```

### Real-life analogy

An extension method is like an **adapter attachment** for an existing tool. The original tool is unchanged, but the attachment gives it a convenient new operation.

### In C# / production terms

LINQ is the most important example. Methods such as `Where`, `Select` and `OrderBy` are static extension methods on `IEnumerable<T>`:

```csharp
IEnumerable<Order> expensive = orders.Where(order => order.Total > 1000m);

// The compiler treats the call approximately like this:
IEnumerable<Order> same = Enumerable.Where(orders, order => order.Total > 1000m);
```

### Declaring an extension method

The containing class must be `static`, the method must be `static`, and its first parameter must use `this`.

```csharp
public static class StringExtensions
{
    public static string NormalizeEmail(this string email)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(email); // validate the receiver
        return email.Trim().ToLowerInvariant();            // return a normalized copy
    }

    public static bool IsValidEmail(this string email)
    {
        return email.Contains('@') && email.Contains('.'); // simplified example
    }
}

string email = "  USER@EXAMPLE.COM  ";
string result = email.NormalizeEmail();                    // "user@example.com"
```

The namespace containing `StringExtensions` must be imported with `using` (unless it is already in scope).

### How the compiler resolves a call

For `value.Format()` the compiler broadly follows this order:

1. Look for an accessible **instance method** named `Format`.
2. If none matches, look for imported extension methods whose first parameter accepts the value.
3. Apply normal overload-resolution rules to select the best method.
4. Rewrite the call as a normal static call.

```text
order.ToDisplayText()
        |
        +-- instance method exists? -> use it
        |
        +-- otherwise find extension -> OrderExtensions.ToDisplayText(order)
```

An instance method always wins over an extension method with the same signature:

```csharp
public class Report
{
    public string Export() => "Instance version";
}

public static class ReportExtensions
{
    public static string Export(this Report report) => "Extension version";
}

new Report().Export(); // "Instance version"
```

### Generic extension methods

Extensions can be generic and constrained just like normal methods:

```csharp
public static class EnumerableExtensions
{
    public static bool IsNullOrEmpty<T>(this IEnumerable<T>? source)
    {
        return source is null || !source.Any(); // works for every sequence type
    }

    public static T Require<T>(this T? value, string name) where T : class
    {
        return value ?? throw new InvalidOperationException($"{name} is required");
    }
}
```

### Extending interfaces

Extending an interface makes the method available to every implementation. This is how LINQ adds one API to arrays, lists, sets and custom sequences.

```csharp
public static class RepositoryExtensions
{
    public static async Task<T> GetRequiredAsync<T>(
        this IRepository<T> repository,
        int id,
        CancellationToken ct = default)
        where T : class
    {
        T? item = await repository.FindAsync(id, ct);
        return item ?? throw new KeyNotFoundException($"{typeof(T).Name} {id} was not found");
    }
}
```

### Null receivers

Extension calls are static calls, so an extension method can receive `null`. This differs from a real instance method:

```csharp
public static bool IsMissing(this string? value)
{
    return string.IsNullOrWhiteSpace(value);
}

string? name = null;
bool missing = name.IsMissing(); // valid; the method receives null
```

Use this behavior only when it is clear. Most extension methods should validate a `null` receiver rather than hide errors.

### Main rules explained

| Rule | Meaning |
|---|---|
| Static containing class | Extension methods cannot be placed in a normal class |
| Static method | No instance of the helper class is created |
| First parameter uses `this` | Selects the type being extended |
| Namespace must be imported | Controls which extensions are visible |
| Instance method wins | Extensions cannot override existing methods |
| No private access | An extension sees only accessible members of the target |
| Static dispatch | The compile-time type determines which extensions are candidates |

### Where extension methods are used in real projects

- LINQ-style transformations and validation helpers.
- ASP.NET Core registration and middleware APIs such as `AddAuthentication` and `UseRouting`.

```csharp
public static class OrderServiceRegistration
{
    public static IServiceCollection AddOrderProcessing(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.Configure<OrderOptions>(configuration.GetSection("Orders"));
        services.AddScoped<IOrderService, OrderService>();
        return services;                              // returning services enables chaining
    }
}

builder.Services
    .AddOrderProcessing(builder.Configuration)
    .AddMemoryCache();
```

### Good and bad extension methods

| Good | Avoid |
|---|---|
| Small, focused and unsurprising | Hidden database/network calls on innocent-looking values |
| Clear namespace and type | Extending `object` with many unrelated methods |
| Preserves the receiver's meaning | Mutating state unexpectedly |
| Common operation used in several places | One-off business logic |
| Returns the receiver/builder for fluent APIs | Name that conflicts with likely future instance methods |

---

## 2. Operator Overloading

**Operator overloading** defines how an existing C# operator behaves for a user-defined class, struct or record. For example, a `Money` value can support `+`, and a `Distance` value can support comparisons.

You cannot create a new operator symbol or change operator precedence. You can only overload operators C# permits.

### The problem

Without operator overloading, value-object code can become harder to read:

```csharp
Money total = first.Add(second).Subtract(discount);
bool same = first.Equals(second);
```

For a mathematical value, operators express the intent more directly:

```csharp
Money total = first + second - discount;
bool same = first == second;
```

### Real-life analogy

The `+` symbol already has different sensible meanings: addition for numbers and concatenation for strings. An overload teaches it one more meaning for a type where that meaning is natural.

### In C# / production terms

.NET itself overloads operators on value types such as `DateTime`, `TimeSpan`, `decimal`, `Guid` and `Vector<T>`:

```csharp
DateTime tomorrow = DateTime.Today + TimeSpan.FromDays(1);
TimeSpan duration = tomorrow - DateTime.Today;
decimal total = 10.5m + 2.5m;
```

### A complete `Money` example

```csharp
public readonly record struct Money(decimal Amount, string Currency)
{
    public static Money operator +(Money left, Money right)
    {
        EnsureSameCurrency(left, right);              // adding USD to EUR is invalid
        return new Money(left.Amount + right.Amount, left.Currency);
    }

    public static Money operator -(Money left, Money right)
    {
        EnsureSameCurrency(left, right);
        return new Money(left.Amount - right.Amount, left.Currency);
    }

    public static Money operator -(Money value)       // unary minus
    {
        return new Money(-value.Amount, value.Currency);
    }

    public static Money operator *(Money money, decimal factor)
    {
        return new Money(money.Amount * factor, money.Currency);
    }

    private static void EnsureSameCurrency(Money left, Money right)
    {
        if (left.Currency != right.Currency)
            throw new InvalidOperationException("Currencies must match");
    }
}

var price = new Money(100m, "USD");
var tax = new Money(8m, "USD");
Money total = price + tax;                         // Money(108, "USD")
Money half = total * 0.5m;                         // Money(54, "USD")
```

Operators must be `public static`. At least one operand must be the containing type.

### Equality operators

If you overload `==` and `!=` on a class, also implement consistent `Equals` and `GetHashCode`. Records and record structs usually generate value equality for you.

```csharp
public sealed class ProductCode : IEquatable<ProductCode>
{
    public string Value { get; }

    public ProductCode(string value) => Value = value.ToUpperInvariant();

    public bool Equals(ProductCode? other) =>
        other is not null && Value == other.Value;

    public override bool Equals(object? obj) =>
        obj is ProductCode other && Equals(other);

    public override int GetHashCode() => Value.GetHashCode();

    public static bool operator ==(ProductCode? left, ProductCode? right) =>
        EqualityComparer<ProductCode>.Default.Equals(left, right);

    public static bool operator !=(ProductCode? left, ProductCode? right) =>
        !(left == right);
}
```

### Comparison operators

Comparison operators must be declared in pairs:

- `==` and `!=`
- `<` and `>`
- `<=` and `>=`

For sortable types, also implement `IComparable<T>` so sorting APIs and operators agree.

```csharp
public readonly record struct Temperature(decimal Celsius) : IComparable<Temperature>
{
    public int CompareTo(Temperature other) => Celsius.CompareTo(other.Celsius);

    public static bool operator <(Temperature left, Temperature right) =>
        left.CompareTo(right) < 0;

    public static bool operator >(Temperature left, Temperature right) =>
        left.CompareTo(right) > 0;

    public static bool operator <=(Temperature left, Temperature right) =>
        left.CompareTo(right) <= 0;

    public static bool operator >=(Temperature left, Temperature right) =>
        left.CompareTo(right) >= 0;
}
```

### Conversion operators

Conversion operators define casts between types.

- `implicit`: safe and unsurprising; the caller does not write a cast.
- `explicit`: may lose data or fail; the caller must write a cast.

```csharp
public readonly record struct Meters(double Value)
{
    public static implicit operator Meters(double value) => new(value); // safe wrapper
    public static explicit operator int(Meters value) => (int)value.Value; // loses decimals
}

Meters distance = 12.5;                    // implicit conversion from double
int wholeMeters = (int)distance;           // explicit conversion; result 12
```

### Overloadable operators

| Category | Examples | Notes |
|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%` | Unary and/or binary depending on operator |
| Comparison | `==`, `!=`, `<`, `>`, `<=`, `>=` | Some must be declared in pairs |
| Logical / bitwise | `!`, `~`, `&`, `|`, `^` | Keep behavior predictable |
| Increment | `++`, `--` | Returns the updated value |
| Conversion | `implicit`, `explicit` | Converts to/from another type |
| Index / call | Not overloadable | Use indexers or methods instead |
| Assignment | `=`, `+=` not directly overloadable | `a += b` uses overloaded `+` when available |

Modern C# also supports checked operator variants, such as `operator checked +`, for overflow-sensitive numeric types.

### Where operator overloading is used in real projects

- Domain value objects: money, distance, percentage, date ranges and coordinates.
- Mathematics, graphics and scientific computing: vectors, matrices and complex numbers.

```csharp
public readonly record struct Percentage(decimal Value)
{
    public static decimal operator *(decimal amount, Percentage rate)
        => amount * rate.Value / 100m;
}

decimal tax = 200m * new Percentage(18m); // 36
```

### Design rules

| Do | Avoid |
|---|---|
| Use operators when the meaning is obvious | Making `+` save to a database or mutate an operand |
| Keep value objects immutable | Surprising side effects |
| Keep paired operators consistent | `==` and `Equals` disagreeing |
| Throw for invalid domain combinations | Silently adding incompatible units/currencies |
| Use `implicit` only when no data is lost | Hidden expensive or failing conversions |

---

## 3. Which One Should I Use?

| Need | Best choice |
|---|---|
| Add helper behavior to a type you do not own | Extension method |
| Build a fluent configuration API | Extension method returning the builder/receiver |
| Core behavior that requires private state | Real instance method |
| Natural mathematical/value operation | Operator overload |
| Operation has side effects or an unclear meaning | Named method, not an operator |
| Convert safely without data loss | `implicit` conversion |
| Conversion may lose data or fail | `explicit` conversion |

```mermaid
flowchart TD
    A[Want convenient syntax for a type] --> B{Is it an existing operator with an obvious meaning?}
    B -- Yes --> C[Operator overload]
    B -- No --> D{Can you modify the type?}
    D -- Yes, core behavior --> E[Instance method]
    D -- No or optional helper --> F[Extension method]
```

---

## 4. Interview Questions

### Q1. What is an extension method?

> **Answer:** A static method in a static class whose first parameter uses `this`. The compiler allows instance-call syntax but rewrites it as a normal static method call.

---

### Q2. Can an extension method access private members of the extended type?

> **Answer:** No. It is not really part of that type and can access only members available to ordinary external code.

---

### Q3. What happens if an instance method and extension method have the same signature?

> **Answer:** The instance method wins. Extension methods are considered only when no applicable instance method is found.

---

### Q4. Can extension methods be overridden polymorphically?

> **Answer:** No. They use static compile-time resolution based on the variable's declared type. They are not virtual members.

---

### Q5. Can an extension method be called on `null`?

> **Answer:** Yes, because it is really a static call and `null` is passed as the first argument. The method must decide whether to handle or reject it.

---

### Q6. What requirements apply to an operator overload?

> **Answer:** It must be `public static`, at least one operand must be the containing type, and it must use an operator C# allows to be overloaded.

---

### Q7. Which operators must be overloaded in pairs?

> **Answer:** `==` with `!=`, `<` with `>`, and `<=` with `>=`. Equality should also remain consistent with `Equals` and `GetHashCode`.

---

### Q8. What is the difference between implicit and explicit conversion operators?

> **Answer:** An implicit conversion needs no cast and should always be safe and unsurprising. An explicit conversion requires a cast because it may lose information or fail.

---

### Q9. Can you overload `&&` and `||` directly?

> **Answer:** Not directly. Their behavior is based on overloads of `&` / `|` together with `true` and `false`. This is advanced and should be used rarely.

---

### Q10. When should you avoid operator overloading?

> **Answer:** When the meaning is not immediately obvious, the operation has hidden side effects, or it is expensive. A named method communicates such behavior more clearly.

---

Prev: [Delegates, Lambdas and Events](01-Delegates-Lambdas-and-Events.md) · Up: [Advanced Features](README.md) · Next: [Reflection, Late Binding and Attributes](03-Reflection-Late-Binding-and-Attributes.md)

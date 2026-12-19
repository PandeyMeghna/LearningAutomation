# Expression Trees

## Table of Contents

1. [Delegate vs Expression Tree](#1-delegate-vs-expression-tree)
2. [Tree Structure](#2-tree-structure)
3. [Building an Expression Tree Manually](#3-building-an-expression-tree-manually)
4. [`IEnumerable<T>` vs `IQueryable<T>`](#4-ienumerablet-vs-iqueryablet)
5. [Combining Predicates](#5-combining-predicates)
6. [`ExpressionVisitor`](#6-expressionvisitor)
7. [Which One Should I Use?](#7-which-one-should-i-use)
8. [Interview Questions](#8-interview-questions)

## What Is This About?

A normal delegate stores **executable code**. An **expression tree** stores code as a tree of objects that a program can inspect, transform and translate. This is why the same LINQ-looking predicate can filter an in-memory list or become SQL in Entity Framework Core.

This note explains how expression trees differ from delegates, how lambda syntax creates them, the main node types and APIs, how providers translate them, how to build and inspect trees manually, and their limitations.

| Concept | One-line summary |
|---|---|
| Delegate | Executable behavior |
| Expression tree | Data structure describing behavior |
| Expression node | One operation: parameter, constant, call, comparison, etc. |
| `Compile()` | Converts a tree into an executable delegate |
| Expression visitor | Walks and optionally rewrites a tree |

> **Remember:** A delegate can be **run**; an expression tree can be **read, changed, translated, and then run**.

---

## 1. Delegate vs Expression Tree

`Expression<TDelegate>` represents the structure of a lambda as data. The compiler can convert compatible lambda syntax to either a delegate or an expression tree, depending on the target type.

### The problem

Suppose a data-access library receives this delegate:

```csharp
Func<Customer, bool> filter = customer => customer.IsActive;
```

It can run the delegate only after customers are loaded into .NET memory. It cannot inspect the compiled instructions and reliably turn them into:

```sql
WHERE IsActive = 1
```

An expression tree preserves the structure:

```csharp
Expression<Func<Customer, bool>> filter =
    customer => customer.IsActive;
```

Now the library can see a parameter, a property access and a boolean result, then translate them.

### Real-life analogy

A delegate is a **baked cake**: it is ready to use, but the recipe is no longer visible. An expression tree is the **recipe**: another system can read the steps, replace ingredients or translate the instructions.

### In C# / production terms

Entity Framework Core receives `Expression<Func<T, bool>>` through `IQueryable<T>`. It visits the nodes and turns supported operations into parameterized SQL:

```csharp
decimal minimum = 1000m;

IQueryable<Order> query = db.Orders
    .Where(order => order.Total >= minimum && order.Status == OrderStatus.Paid);

// Conceptual translation:
// SELECT ... FROM Orders
// WHERE Total >= @minimum AND Status = @paid
```

### Same lambda, different target

```csharp
Func<int, bool> executable = number => number > 10;
Expression<Func<int, bool>> description = number => number > 10;

bool result = executable(15);                 // run directly
bool result2 = description.Compile()(15);     // compile the tree, then run it
```

| | `Func<T, bool>` | `Expression<Func<T, bool>>` |
|---|---|---|
| Contains | Executable method | Objects describing code |
| Can invoke directly | Yes | No |
| Can inspect/translate | No | Yes |
| Can compile | Already executable | Yes, with `Compile()` |
| Typical LINQ source | `IEnumerable<T>` | `IQueryable<T>` |

---

## 2. Tree Structure

Every expression is represented by an `Expression` object. Complex expressions contain child expressions.

```csharp
Expression<Func<int, bool>> expression = number => number * 2 > 10;
```

Conceptual tree:

```text
Lambda: number => number * 2 > 10
|
+-- Parameters: [number]
|
+-- Body: GreaterThan (>)
    |
    +-- Left: Multiply (*)
    |   +-- Parameter: number
    |   +-- Constant: 2
    |
    +-- Right: Constant: 10
```

### Inspecting nodes

```csharp
Expression<Func<int, bool>> expression = number => number * 2 > 10;

Console.WriteLine(expression.NodeType);       // Lambda
Console.WriteLine(expression.Parameters[0]); // number
Console.WriteLine(expression.Body.NodeType);  // GreaterThan

var greaterThan = (BinaryExpression)expression.Body;
Console.WriteLine(greaterThan.Left);          // number * 2
Console.WriteLine(greaterThan.Right);         // 10
```

### Common expression node types

| Runtime node class | Example | `NodeType` |
|---|---|---|
| `LambdaExpression` | `x => x + 1` | `Lambda` |
| `ParameterExpression` | `x` | `Parameter` |
| `ConstantExpression` | `10`, `"paid"` | `Constant` |
| `BinaryExpression` | `x > 10`, `a + b`, `a && b` | `GreaterThan`, `Add`, `AndAlso` |
| `UnaryExpression` | `!active`, `(object)x` | `Not`, `Convert` |
| `MemberExpression` | `order.Total` | `MemberAccess` |
| `MethodCallExpression` | `name.StartsWith("A")` | `Call` |
| `NewExpression` | `new Result(x)` | `New` |
| `ConditionalExpression` | `test ? a : b` | `Conditional` |
| `InvocationExpression` | Invoking another expression | `Invoke` |

### Captured variables

Captured local variables appear as fields on a compiler-generated closure object, not always as simple constants:

```csharp
decimal minimum = 100m;
Expression<Func<Order, bool>> filter = order => order.Total >= minimum;

Console.WriteLine(filter);
// Often resembles: order => (order.Total >= value(DisplayClass).minimum)
```

LINQ providers understand common closure patterns and convert the current field value into a query parameter.

---

## 3. Building an Expression Tree Manually

Lambda syntax is the easiest way to create a tree, but factory methods in the `Expression` class can build one dynamically. This is useful when filter fields and operators come from a UI or configuration.

### Easy way: lambda syntax

```csharp
Expression<Func<Product, bool>> filter =
    product => product.Price >= 50m;
```

### Full way: factory methods

Build the same expression, `product => product.Price >= 50m`:

```csharp
ParameterExpression product =
    Expression.Parameter(typeof(Product), "product");       // parameter: product

MemberExpression price =
    Expression.Property(product, nameof(Product.Price));    // product.Price

ConstantExpression fifty =
    Expression.Constant(50m);                               // 50m

BinaryExpression comparison =
    Expression.GreaterThanOrEqual(price, fifty);             // product.Price >= 50m

Expression<Func<Product, bool>> filter =
    Expression.Lambda<Func<Product, bool>>(comparison, product);

Func<Product, bool> compiled = filter.Compile();              // turn tree into executable code
bool matches = compiled(new Product { Price = 75m });         // true
```

### Build a dynamic property filter

```csharp
static Expression<Func<T, bool>> EqualTo<T>(
    string propertyName,
    object value)
{
    ParameterExpression item = Expression.Parameter(typeof(T), "item");
    MemberExpression property = Expression.Property(item, propertyName);

    object? converted = Convert.ChangeType(value, property.Type);
    ConstantExpression constant = Expression.Constant(converted, property.Type);

    BinaryExpression equal = Expression.Equal(property, constant);
    return Expression.Lambda<Func<T, bool>>(equal, item);
}

Expression<Func<Product, bool>> filter = EqualTo<Product>("Category", "Books");
var books = db.Products.Where(filter);                       // provider translates the tree
```

Validate property names when they come from users; invalid names throw at runtime, and unrestricted dynamic member access can expose data that should not be searchable.

### Factory methods explained

| Factory / member | What it creates or does |
|---|---|
| `Expression.Parameter(type, name)` | A named input parameter |
| `Expression.Constant(value)` | A constant value node |
| `Expression.Property(expr, name)` | Property access such as `x.Price` |
| `Expression.Field(expr, name)` | Field access |
| `Expression.Call(...)` | A method call |
| `Expression.Equal`, `GreaterThan`, `Add`, etc. | Binary operations |
| `Expression.AndAlso` / `OrElse` | Short-circuit `&&` / `||` |
| `Expression.Convert(expr, type)` | A conversion node |
| `Expression.New(constructor, ...)` | Object construction |
| `Expression.Lambda<T>(body, parameters)` | Wraps a body and parameters as a typed lambda |
| `expression.Compile()` | Produces a runnable delegate |
| `expression.Body` | Root node inside a lambda |
| `expression.Parameters` | Lambda parameter nodes |

---

## 4. `IEnumerable<T>` vs `IQueryable<T>`

The difference explains where expression trees matter.

### `IEnumerable<T>`: execute .NET delegates

```csharp
IEnumerable<Order> orders = LoadOrdersIntoMemory();

IEnumerable<Order> result = orders
    .Where(order => order.Total > 100m); // Func<Order, bool>; runs in .NET
```

`Enumerable.Where` accepts `Func<T, bool>`. It loops through objects already available in the process.

### `IQueryable<T>`: build a query description

```csharp
IQueryable<Order> orders = db.Orders;

IQueryable<Order> query = orders
    .Where(order => order.Total > 100m); // Expression<Func<Order, bool>>

List<Order> result = await query.ToListAsync(); // provider translates and executes now
```

`Queryable.Where` accepts an expression tree. It creates a bigger tree describing the full query. The provider (EF Core) translates it when the query is enumerated.

### Provider flow

```mermaid
flowchart LR
    A[Lambda syntax] --> B[Expression tree]
    B --> C[Queryable method adds more nodes]
    C --> D[LINQ provider visits tree]
    D --> E[SQL or another query language]
    E --> F[Remote execution]
    F --> G[Materialized C# objects]
```

### Deferred execution trace

```csharp
IQueryable<Order> query = db.Orders;       // no SQL yet
query = query.Where(o => o.Total > 100m);  // add a Where node; no SQL
query = query.OrderBy(o => o.CreatedAt);   // add an OrderBy node; no SQL

List<Order> orders = await query.ToListAsync(); // translate and run one SQL query here
```

| Question | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Predicate type | `Func<T, bool>` | `Expression<Func<T, bool>>` |
| Work runs | In the current .NET process | Usually in a remote provider/database |
| Understands C# code | Any executable delegate | Only nodes the provider can translate |
| Common source | Arrays, lists, in-memory streams | EF Core `DbSet<T>` |

### Translation limitations

An expression tree may be valid C# but unsupported by a provider:

```csharp
static bool IsPreferred(Order order) => ComplexCustomRule(order);

// EF Core generally cannot translate arbitrary application methods to SQL.
var query = db.Orders.Where(order => IsPreferred(order));
```

Fixes:

- Express the rule using supported properties/operators.
- Map a database function.
- Deliberately switch to in-memory processing with `AsEnumerable()` **after** reducing the data.

```csharp
var preferred = db.Orders
    .Where(order => order.Status == OrderStatus.Paid) // translated to SQL first
    .AsEnumerable()                                   // switch to .NET from here
    .Where(IsPreferred);                              // application method runs in memory
```

Do not call `AsEnumerable()` too early; it may load a huge table.

---

## 5. Combining Predicates

Real search screens add filters conditionally. Expression trees let you build one predicate and give it to the provider.

```csharp
static Expression<Func<Order, bool>> BuildFilter(OrderSearch search)
{
    return order =>
        (!search.MinimumTotal.HasValue || order.Total >= search.MinimumTotal.Value) &&
        (search.Status == null || order.Status == search.Status) &&
        (search.CustomerId == null || order.CustomerId == search.CustomerId);
}

Expression<Func<Order, bool>> filter = BuildFilter(search);
List<Order> orders = await db.Orders.Where(filter).ToListAsync();
```

For fully dynamic composition, both expressions must use the **same parameter object**. An `ExpressionVisitor` can replace one expression's parameter with another.

---

## 6. ExpressionVisitor

`ExpressionVisitor` walks a tree and creates a changed copy only where needed. Expression trees are immutable, so visitors do not modify existing nodes.

This example replaces every integer constant `1` with `10`:

```csharp
public sealed class ReplaceOneVisitor : ExpressionVisitor
{
    protected override Expression VisitConstant(ConstantExpression node)
    {
        if (node.Type == typeof(int) && Equals(node.Value, 1))
            return Expression.Constant(10);                 // replacement node

        return base.VisitConstant(node);                    // keep visiting normally
    }
}

Expression<Func<int, int>> original = x => x + 1;
var visitor = new ReplaceOneVisitor();
var changed = (Expression<Func<int, int>>)visitor.Visit(original)!;

Console.WriteLine(original);                                // x => (x + 1)
Console.WriteLine(changed);                                 // x => (x + 10)
```

### Visitor methods explained

| Method | Handles |
|---|---|
| `Visit(node)` | Entry point; dispatches based on node type |
| `VisitBinary` | Addition, comparison, logical binary nodes |
| `VisitConstant` | Constant nodes |
| `VisitLambda<T>` | Lambda and its parameters/body |
| `VisitMember` | Property/field access |
| `VisitMethodCall` | Method-call nodes |
| `VisitParameter` | Parameter nodes |

### Where expression trees are used in real projects

- EF Core and other LINQ providers translate queries.
- Dynamic search/filter/sort APIs build predicates at runtime.
- Mapping, validation, mocking and rule-engine libraries inspect member access safely.

```csharp
// Strongly typed property selection: no fragile "Email" string.
static string GetSelectedPropertyName<T, TValue>(
    Expression<Func<T, TValue>> selector)
{
    if (selector.Body is not MemberExpression member)
        throw new ArgumentException("Select a property", nameof(selector));

    return member.Member.Name;
}

string name = GetSelectedPropertyName<Customer, string>(c => c.Email); // "Email"
```

---

## 7. Which One Should I Use?

| Need | Use |
|---|---|
| Run caller-supplied code | Delegate (`Func` / `Action`) |
| Inspect or translate caller-supplied code | Expression tree |
| Filter an in-memory collection | `IEnumerable<T>` + delegate |
| Let a database provider translate a query | `IQueryable<T>` + expression tree |
| Create dynamic filters/sorts | Expression factories / visitor |
| Only need a property name safely | `Expression<Func<T, TValue>>` selector |
| Generate code at build time | Source generator, not an expression tree |

```mermaid
flowchart TD
    A[Receive a lambda] --> B{Only need to execute it?}
    B -- Yes --> C[Func / Action]
    B -- No --> D{Need to inspect or translate its structure?}
    D -- Yes --> E[Expression tree]
    E --> F{Need execution too?}
    F -- Yes --> G[Compile and cache the delegate]
```

---

## 8. Interview Questions

### Q1. What is an expression tree?

> **Answer:** An object graph representing code as nodes such as parameters, constants, method calls and operators. It can be inspected, rewritten, translated or compiled.

---

### Q2. What is the difference between `Func<T, bool>` and `Expression<Func<T, bool>>`?

> **Answer:** `Func<T, bool>` is executable code. `Expression<Func<T, bool>>` is data describing that code. Call `Compile()` to turn the expression into a delegate.

---

### Q3. Why does Entity Framework use expression trees?

> **Answer:** It must inspect a LINQ predicate and translate supported nodes into SQL. A compiled delegate would hide the predicate's structure.

---

### Q4. What is the difference between `IEnumerable<T>` and `IQueryable<T>`?

> **Answer:** `IEnumerable<T>` runs delegates in .NET. `IQueryable<T>` builds expression trees for a provider to translate and usually execute elsewhere, such as a database.

---

### Q5. When does an `IQueryable` query execute?

> **Answer:** Usually when it is enumerated or materialized by methods such as `ToList`, `First`, `Count` or their async versions. Calls like `Where` and `OrderBy` generally build the expression tree.

---

### Q6. Are expression trees mutable?

> **Answer:** No. To change one, create replacement nodes. `ExpressionVisitor` makes this easier and reuses unchanged nodes.

---

### Q7. What does `Compile()` do?

> **Answer:** It converts a lambda expression tree into an executable delegate. Compilation has a cost, so cache the delegate if it will be called repeatedly.

---

### Q8. Can every C# lambda become an expression tree?

> **Answer:** No. Expression trees support many expression forms but not every C# construct. Statement-bodied lambdas, `await`, `yield`, assignment and various newer constructs are restricted or unavailable.

---

### Q9. Why can a valid expression tree fail in EF Core?

> **Answer:** The tree is valid .NET code, but the provider may not know how to translate a node or method to SQL. Each provider supports a particular set of operations.

---

### Q10. What is an `ExpressionVisitor`?

> **Answer:** A base class that walks expression nodes and lets you inspect or replace them. LINQ providers and dynamic-query libraries use visitors for translation and composition.

---

### Q11. What is the risk of calling `AsEnumerable()` in the middle of an EF query?

> **Answer:** Operators after `AsEnumerable()` run in memory. If it is called too early, the application may load a large table and then filter it locally.

---

Prev: [Reflection, Late Binding and Attributes](03-Reflection-Late-Binding-and-Attributes.md) · Up: [Advanced Features](README.md) · Next: [Source Generators](05-Source-Generators.md)

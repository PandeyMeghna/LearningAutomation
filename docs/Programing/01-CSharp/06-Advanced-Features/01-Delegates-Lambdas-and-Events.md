# Delegates, Lambdas and Events

## Table of Contents

1. [Delegates](#1-delegates)
2. [`Func`, `Action` and `Predicate`](#2-func-action-and-predicate)
3. [Multicast Delegates](#3-multicast-delegates)
4. [Anonymous Methods and Lambda Expressions](#4-anonymous-methods-and-lambda-expressions)
5. [Events and Event Handlers](#5-events-and-event-handlers)
6. [Which One Should I Use?](#6-which-one-should-i-use)
7. [Interview Questions](#7-interview-questions)

## What Is This About?

Sometimes a method should receive **behavior** instead of fixed data: sorting needs a comparison rule, a retry helper needs an operation to retry, and a button needs code to run when it is clicked. A **delegate** is a type-safe reference to one or more methods. Anonymous methods and lambda expressions provide short ways to create those methods, while an **event** safely exposes a delegate-based notification.

This note builds the concepts in that order: delegates, built-in delegate types (`Func`, `Action`, `Predicate`), multicast delegates, anonymous methods, lambdas, events and event handlers.

| Concept | Remember it as |
|---|---|
| Delegate | A type-safe variable that can refer to a method |
| `Action` | A method that returns `void` |
| `Func` | A method that returns a value |
| `Predicate<T>` | A method that tests a `T` and returns `bool` |
| Multicast delegate | One delegate containing several methods |
| Lambda | Short syntax for an anonymous function |
| Event | A protected notification built on a delegate |

> **Remember:** A delegate passes behavior as data; a lambda writes that behavior inline; an event lets other objects subscribe to a notification without controlling it.

---

## 1. Delegates

A **delegate** is a reference type whose instances refer to methods with a particular **signature**. A signature is the method's parameter list and return type. If a delegate expects `int Calculate(int, int)`, it can refer only to compatible methods.

Delegates are type-safe: the compiler checks the parameters and return type. They are the foundation of LINQ, events, callbacks, middleware and many configuration APIs.

### The problem

Suppose a calculator must support different operations. Passing a string creates a growing `if` or `switch`, and a spelling mistake is discovered only at runtime:

```csharp
static int Calculate(int a, int b, string operation)
{
    return operation switch
    {
        "add" => a + b,
        "multiply" => a * b,
        _ => throw new ArgumentException("Unknown operation")
    };
}
```

A delegate lets the caller pass the operation itself:

```csharp
public delegate int Operation(int left, int right); // describes a compatible method

static int Add(int a, int b) => a + b;
static int Multiply(int a, int b) => a * b;

static int Calculate(int a, int b, Operation operation)
{
    return operation(a, b);                          // call the method stored in the delegate
}

int sum = Calculate(3, 4, Add);                     // 7
int product = Calculate(3, 4, Multiply);            // 12
```

### Real-life analogy

A delegate is like giving a technician a **work instruction**. The technician does not need to know which team wrote it; the instruction only has to match the expected format.

### In C# / production terms

ASP.NET Core middleware uses the same idea. Each middleware receives a `RequestDelegate next`, which is a reference to the next method in the HTTP pipeline:

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("Before the next middleware");
    await next(context);                             // invoke the stored delegate
    Console.WriteLine("After the next middleware");
});
```

### How a delegate works internally

A delegate object stores:

1. A reference to the target method.
2. A reference to the target object for an instance method, or `null` for a static method.
3. An **invocation list** when several methods are combined.

```text
Delegate variable
  |
  +-- Method: orderService.Validate
  +-- Target: orderService object
  +-- Invocation list: [Validate, Audit, Notify]
```

```csharp
var service = new OrderService();
Action<Order> handler = service.Process; // stores the Process method and the service object
handler(new Order());                    // approximately calls service.Process(order)
```

### Declaring and invoking delegates

```csharp
public delegate decimal DiscountRule(decimal total); // define a delegate type

static decimal TenPercent(decimal total) => total * 0.90m;

DiscountRule rule = TenPercent;           // method-group conversion
decimal finalPrice = rule(200m);          // normal invocation: 180
decimal sameResult = rule.Invoke(200m);   // explicit invocation: also 180
```

Delegates are immutable. Combining delegates creates a new delegate; it does not change the old object.

### Methods and members explained

| Member / syntax | What it does |
|---|---|
| `delegate ReturnType Name(...)` | Declares a custom delegate type |
| `d(args)` | Invokes the delegate |
| `d.Invoke(args)` | Invokes it explicitly; equivalent to `d(args)` |
| `d?.Invoke(args)` | Invokes it only when it is not `null` |
| `Delegate.Combine(a, b)` / `a + b` | Returns a delegate containing both invocation lists |
| `Delegate.Remove(a, b)` / `a - b` | Removes the last matching occurrence of `b` |
| `GetInvocationList()` | Returns each subscribed delegate separately |
| `Method` | Reflection information for the target method |
| `Target` | The target object, or `null` for a static method |

### Where delegates are used in real projects

- Passing validation, retry or transformation rules into reusable code.
- Registering ASP.NET Core middleware, dependency-injection factories and logging callbacks.

---

## 2. `Func`, `Action` and `Predicate`

Most code does not need a custom delegate declaration. .NET provides generic delegate types for common signatures.

### `Action`: returns `void`

`Action` represents a method that performs work but returns no value. Generic versions support up to 16 parameters.

```csharp
Action sayHello = () => Console.WriteLine("Hello"); // no parameters, returns void
Action<string> log = message => Console.WriteLine(message);
Action<int, int> showSum = (a, b) => Console.WriteLine(a + b);

sayHello();
log("Order created");
showSum(2, 3);                                      // prints 5
```

### `Func`: returns a value

The **last** generic type is always the return type. Types before it are parameters.

```csharp
Func<int> getRandom = () => Random.Shared.Next();   // no parameters, returns int
Func<int, int> square = number => number * number;  // int parameter, int result
Func<int, int, bool> isGreater = (a, b) => a > b;   // two int parameters, bool result

int result = square(5);                             // 25
```

### `Predicate<T>`: tests one value

`Predicate<T>` is exactly a method that receives `T` and returns `bool`.

```csharp
Predicate<string> isLong = text => text.Length > 10;
bool answer = isLong("short");                       // false

var names = new List<string> { "Ana", "Alexander", "Mia" };
names.RemoveAll(name => name.Length < 4);            // List<T>.RemoveAll expects Predicate<T>
```

### Comparison

| Type | Signature shape | Example |
|---|---|---|
| `Action` | `void Method()` | Write a log |
| `Action<T>` | `void Method(T value)` | Process an order |
| `Func<TResult>` | `TResult Method()` | Create an object |
| `Func<T, TResult>` | `TResult Method(T value)` | Transform a value |
| `Predicate<T>` | `bool Method(T value)` | Test whether an item matches |
| Custom delegate | Any named signature | Domain-specific callback or event |

> `Predicate<T>` and `Func<T, bool>` can describe the same method, but they are different delegate types. LINQ uses `Func<T, bool>`; `List<T>.Find` and `RemoveAll` use `Predicate<T>`.

---

## 3. Multicast Delegates

A **multicast delegate** contains more than one method in its invocation list. `+=` adds a method and `-=` removes one. Invoking the delegate calls the methods in subscription order.

```csharp
Action<string> pipeline = SaveToFile;        // invocation list: [SaveToFile]
pipeline += SendToMonitoring;                // [SaveToFile, SendToMonitoring]
pipeline += ShowOnConsole;                   // [SaveToFile, SendToMonitoring, ShowOnConsole]

pipeline("Payment received");                // calls all three, in order

pipeline -= SendToMonitoring;                // [SaveToFile, ShowOnConsole]
pipeline("Payment refunded");                // calls the remaining two
```

Important behavior:

- If one handler throws, later handlers are **not** called unless you invoke each one yourself.
- When a multicast delegate returns a value, only the **last method's result** is returned. For this reason, multicast delegates normally return `void`.
- Removing a handler removes the last matching occurrence.

---

## 4. Anonymous Methods and Lambda Expressions

An **anonymous function** has no declared method name. C# supports anonymous methods (`delegate (parameters) { statements }`) and lambda expressions (`(parameters) => expression`).

Lambdas are the modern, shorter form. They can be converted to delegates or expression trees.

### From named method to lambda

```csharp
// 1. Named method
static bool IsEven(int number) { return number % 2 == 0; }
Predicate<int> p1 = IsEven;

// 2. Anonymous method (C# 2)
Predicate<int> p2 = delegate (int number) { return number % 2 == 0; };

// 3. Statement lambda
Predicate<int> p3 = (int number) => { return number % 2 == 0; };

// 4. Expression lambda: preferred when the body is one expression
Predicate<int> p4 = number => number % 2 == 0;
```

### Lambda forms

| Form | Example | Use |
|---|---|---|
| No parameter | `() => GetTime()` | Factory / delayed operation |
| One parameter | `x => x * 2` | Type and parentheses can be inferred |
| Several parameters | `(x, y) => x + y` | Parentheses required |
| Expression body | `x => x * 2` | One expression; result returned automatically |
| Statement body | `x => { Log(x); return x * 2; }` | Several statements |
| `static` lambda | `static x => x * 2` | Cannot capture local variables |

### Captures and closures

A lambda can **capture** a local variable from the surrounding method. The compiler moves that variable into a hidden object called a **closure**, so it remains alive after the method returns.

```csharp
static Func<int> CreateCounter()
{
    int count = 0;                         // moved into a compiler-generated closure object
    return () => ++count;                  // every call updates the same captured variable
}

Func<int> next = CreateCounter();
Console.WriteLine(next());                 // 1
Console.WriteLine(next());                 // 2
```

Captures can allocate memory and keep objects alive. Use a `static` lambda when no capture is needed:

```csharp
int multiplier = 3;
Func<int, int> captured = x => x * multiplier;  // captures multiplier; closure may be allocated
Func<int, int> notCaptured = static x => x * 3; // cannot capture; often cheaper
```

### Common loop-capture mistake

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
{
    int copy = i;                             // create a separate variable for this iteration
    actions.Add(() => Console.WriteLine(copy));
}

foreach (var action in actions) action();     // prints 0, 1, 2
```

### Where lambdas are used in real projects

- LINQ filtering and mapping.
- ASP.NET Core endpoints, middleware and dependency registration.
- UI event handlers, background jobs and test assertions.

```csharp
var activeEmails = customers
    .Where(c => c.IsActive)                    // filter rule
    .Select(c => c.Email)                      // mapping rule
    .OrderBy(email => email)                   // sorting key
    .ToList();

builder.Services.AddScoped<IClock>(_ => new SystemClock()); // DI factory lambda
```

---

## 5. Events and Event Handlers

An **event** is a delegate with restricted access. Other objects may subscribe (`+=`) and unsubscribe (`-=`), but only the declaring class can normally raise the event. This implements the **publisher-subscriber** pattern.

- **Publisher:** owns and raises the event.
- **Subscriber:** provides an event handler and subscribes.
- **Event handler:** method called when the event is raised.

### The problem

If a class exposes a public delegate field, outside code can replace it, clear every subscriber or invoke it:

```csharp
public Action? Completed;                    // unsafe public delegate field

worker.Completed = null;                     // outside code removes everyone
worker.Completed();                          // outside code pretends work completed
```

`event` protects the delegate:

```csharp
public event Action? Completed;

worker.Completed += OnCompleted;             // allowed: subscribe
worker.Completed -= OnCompleted;             // allowed: unsubscribe
// worker.Completed = null;                   // compile error
// worker.Completed();                        // compile error
```

### Real-life analogy

An event is like a newsletter. The publisher decides **when to publish**; readers may subscribe or unsubscribe, but they cannot send an official newsletter themselves.

### In C# / production terms

UI controls use events heavily. A button publishes `Click`; application code subscribes a handler:

```csharp
saveButton.Click += SaveButton_Click;        // subscribe

void SaveButton_Click(object? sender, EventArgs e)
{
    SaveDocument();                          // called by the button when clicked
}
```

### Standard .NET event pattern

.NET events normally use `EventHandler` or `EventHandler<TEventArgs>`.

```csharp
public sealed class OrderPaidEventArgs : EventArgs
{
    public required int OrderId { get; init; }
    public required decimal Amount { get; init; }
}

public sealed class PaymentService
{
    public event EventHandler<OrderPaidEventArgs>? OrderPaid; // event declaration

    public void Pay(int orderId, decimal amount)
    {
        // Perform payment work first...
        OnOrderPaid(new OrderPaidEventArgs { OrderId = orderId, Amount = amount });
    }

    protected virtual void OnOrderPaid(OrderPaidEventArgs e)
    {
        OrderPaid?.Invoke(this, e);           // sender = this publisher; e = event data
    }
}

var service = new PaymentService();
service.OrderPaid += (_, e) => Console.WriteLine($"Paid order {e.OrderId}: {e.Amount:C}");
service.Pay(42, 99m);
```

`OnOrderPaid` is `protected virtual` so a derived class can customize when/how the notification is raised without exposing the event.

### Event APIs explained

| API / syntax | What it does |
|---|---|
| `event EventHandler Name` | Declares an event without custom event data |
| `event EventHandler<T> Name` | Declares an event carrying `T : EventArgs` |
| `publisher.Name += handler` | Subscribes a handler |
| `publisher.Name -= handler` | Unsubscribes the same handler |
| `Name?.Invoke(this, args)` | Safely raises the event if subscribers exist |
| `EventArgs.Empty` | Reusable event data when no values are needed |

### Important event rules

- Unsubscribe long-lived publishers from short-lived subscribers. Otherwise the publisher's delegate keeps the subscriber alive, causing a **memory leak**.
- Avoid anonymous lambdas when you must unsubscribe unless you store the lambda in a variable.
- Event handlers normally return `void`; the publisher should not depend on subscriber results.
- `async void` is acceptable for UI event handlers, but catch exceptions inside the handler.
- Events are synchronous by default: the publisher waits for all handlers.

### Where events are used in real projects

- WPF, WinForms and MAUI controls: click, selection and property-change notifications.
- In-process domain notifications where publisher and subscribers have similar lifetimes.

> For notifications across services or notifications that must survive an app restart, use a message broker rather than a C# event.

---

## 6. Which One Should I Use?

| Need | Use |
|---|---|
| Pass behavior into one method | `Func`, `Action` or a custom delegate |
| Test a single value for a `List<T>` API | `Predicate<T>` |
| Give a meaningful domain name to a callback signature | Custom delegate |
| Write a short inline function | Lambda expression |
| Ensure an inline function captures nothing | `static` lambda |
| Notify zero or more in-process subscribers | Event |
| Send durable notifications across processes/services | Message broker, not an event |

```mermaid
flowchart TD
    A[Need to pass or publish behavior?] --> B{One caller supplies behavior?}
    B -- Yes --> C{Returns a value?}
    C -- Yes --> D[Func or custom delegate]
    C -- No --> E[Action or custom delegate]
    B -- No, publisher notifies subscribers --> F[Event]
    D --> G{Short inline implementation?}
    E --> G
    G -- Yes --> H[Lambda]
    G -- No --> I[Named method]
```

---

## 7. Interview Questions

### Q1. What is a delegate?

> **Answer:** A delegate is a type-safe reference to one or more methods with a compatible parameter list and return type. It stores the target method, the target object for instance methods, and possibly an invocation list.

---

### Q2. What is the difference between `Func`, `Action` and `Predicate`?

> **Answer:** `Action` returns `void`; `Func` returns the type in its final generic parameter; `Predicate<T>` accepts one `T` and returns `bool`.

| Type | Example signature |
|---|---|
| `Action<int>` | `void Method(int x)` |
| `Func<int, string>` | `string Method(int x)` |
| `Predicate<int>` | `bool Method(int x)` |

---

### Q3. What is a multicast delegate?

> **Answer:** A delegate whose invocation list contains several methods. `+=` adds and `-=` removes handlers. Methods run in subscription order. If one throws, later methods are not called automatically.

---

### Q4. What is the difference between an anonymous method and a lambda?

> **Answer:** Both create an unnamed function. Anonymous methods use `delegate (...) { ... }`; lambdas use `(...) => ...`, are shorter, support expression bodies and can also become expression trees.

---

### Q5. What is a closure?

> **Answer:** A compiler-generated object that stores local variables captured by a lambda. It allows those variables to remain alive after the declaring method returns, but may allocate memory and extend object lifetimes.

---

### Q6. What is the difference between a delegate and an event?

> **Answer:** A delegate can be assigned, cleared and invoked by any code that can access it. An event restricts outside code to subscribing and unsubscribing; only the declaring class normally raises it.

---

### Q7. Why should events usually use `EventHandler<TEventArgs>`?

> **Answer:** It follows the standard .NET pattern: `sender` identifies the publisher and `TEventArgs` carries event data. Developers and tools immediately understand the shape.

---

### Q8. How can an event cause a memory leak?

> **Answer:** The publisher stores delegates that reference subscriber objects. If the publisher lives longer, those subscribers cannot be garbage-collected until they unsubscribe or the publisher dies.

---

Up: [Advanced Features](README.md) · Next: [Extension Methods and Operator Overloading](02-Extension-Methods-and-Operator-Overloading.md)

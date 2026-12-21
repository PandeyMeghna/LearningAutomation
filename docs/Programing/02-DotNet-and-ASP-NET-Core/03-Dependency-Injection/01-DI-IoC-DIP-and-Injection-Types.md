# DI vs IoC vs DIP and Injection Types

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. DI vs IoC vs Dependency Inversion Principle](#1-di-vs-ioc-vs-dependency-inversion-principle)
- [2. Constructor, Property and Method Injection](#2-constructor-property-and-method-injection)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every real class needs other classes to do its job: an `OrderService` needs a repository to save orders, an email sender to notify customers, and a logger to record what happened. These helpers are called **dependencies**. The big design question is: **who creates them?** If every class creates its own helpers with `new`, the code becomes glued together, hard to test and hard to change. ASP.NET Core solves this with **Dependency Injection (DI)**, and it is built into the framework from the very first line of `Program.cs`. Interviewers love to ask "what is the difference between DI, IoC and DIP?" because the three terms sound alike and many developers mix them up.

This note covers:
- **DI vs IoC vs DIP**: a principle (DIP), a broad idea (IoC) and a concrete technique (DI), and how they fit together.
- **Constructor, property and method injection**: the three ways a dependency can be handed to a class, and which ones ASP.NET Core supports.

**Summary to remember:** **DIP** says "depend on abstractions (interfaces), not concrete classes". **IoC** says "let something else control the flow and object creation, not your class". **DI** is the practical way to do both: a class **receives** its dependencies (usually through the constructor) instead of creating them, and a **DI container** builds and passes them in.

**Before you read this:** C# classes and interfaces ([01-CSharp/02-OOP](../../01-CSharp/02-OOP/README.md)), the SOLID principles ([07-Architecture/01-Principles-and-Architecture-Styles](../../07-Architecture/01-Principles-and-Architecture-Styles/README.md)), and where services are registered in [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md).

---

## 1. DI vs IoC vs Dependency Inversion Principle

### 🧭 In a Nutshell

| Term | What kind of thing it is | One-line meaning |
|---|---|---|
| ⭐ **DIP** (Dependency Inversion Principle) | A **design principle** (the "D" in SOLID) | High-level code and low-level code should both depend on an **abstraction** (an interface), not on each other directly. |
| ⭐ **IoC** (Inversion of Control) | A **broad idea** | Your code gives up control of **creating objects** and **running the flow** to something outside it (a framework or container). "Don't call us, we'll call you." |
| ⭐ **DI** (Dependency Injection) | A **technique / pattern** | A class **receives** its dependencies from outside (constructor, property or method) instead of creating them with `new`. DI is one way to achieve IoC. |
| **DI container** (also IoC container) | A **tool** | A library that knows "for `IEmailSender`, create `SmtpEmailSender`" and builds whole object graphs for you. In ASP.NET Core it is `IServiceCollection` + `IServiceProvider`. |

Two new words you will meet everywhere:
- **Abstraction**: an interface (or abstract class) that says **what** something does, not **how**. Example: `IEmailSender.SendAsync(...)`.
- **Concrete class** (implementation): the real class that does the work. Example: `SmtpEmailSender`.

```mermaid
flowchart TD
    IOC["IoC: the big idea (hand over control)"] --> DI["DI: hand over object creation, receive dependencies"]
    IOC --> OTHER["Other IoC forms: events, callbacks, framework calling your controller"]
    DIP["DIP: depend on interfaces"] --> DI
    DI --> CONT["DI container builds the objects (IServiceProvider)"]
```

How they relate: **DIP** tells you **what shape** the code should have (depend on interfaces). **DI** is **how** the right implementation reaches the class. **IoC** is the **general idea** behind DI, where the container (not your class) is in control of creation.

### 🎯 Why Do We Need It?

Together these three give you:

1. **Loose coupling** ⭐: `OrderService` only knows `IOrderRepository`. You can switch from SQL Server to Cosmos DB by changing **one registration line**, not every class.
2. **Easy unit testing** ⭐: in a test you pass a fake repository instead of a real database. No database, no network, fast tests.
3. **One place for wiring**: all "which class implements which interface" decisions live in `Program.cs`, so the rest of the code stays clean.
4. **Lifetime management for free**: the container decides whether an object is shared or fresh, and disposes it at the right time (see [Service Lifetimes](02-Service-Lifetimes-and-Captive-Dependency.md)).

Without them, a class that does `new SqlOrderRepository()` inside itself is **welded** to SQL Server. To test it you need a real database, and to change the storage you edit and retest every class that creates the repository.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant kitchen.**
- **No DI (tight coupling):** the chef grows his own tomatoes, raises his own chickens and builds his own oven before cooking. He can never switch suppliers, and you can't test his recipe without the whole farm.
- **DIP:** the recipe says "**500 g tomatoes**" (an abstraction), not "tomatoes from Farmer Joe's field 3" (a concrete class). Any supplier who meets the standard works.
- **DI:** a supplier **delivers** the ingredients to the kitchen door. The chef just receives them and cooks. For a taste test, you can deliver plastic tomatoes (a fake) and check his technique.
- **IoC:** the **restaurant manager** runs the show. The chef doesn't decide when customers arrive; the manager hires him, hands him orders and calls him when a dish is needed. "Don't call us, we'll call you."
- **DI container:** the restaurant's **purchasing department**. It keeps a list "tomatoes → Supplier A, chicken → Supplier B" and makes sure every kitchen gets what it needs.

**Real project view:** in an ASP.NET Core API, controllers ask for `IOrderService`, which asks for `IOrderRepository` and `ILogger<OrderService>`. `Program.cs` registers the real classes. Integration tests use `WebApplicationFactory` and replace `IOrderRepository` with an in-memory fake, and unit tests construct `OrderService` directly with a mock.

What goes wrong if done the other way:
- **Untestable code:** `new SqlConnection(...)` inside business logic means every unit test hits a real database, so tests are slow and flaky.
- **Ripple changes:** switching the email provider from SMTP to SendGrid means editing 20 classes that each wrote `new SmtpEmailSender()`.
- **Hidden dependencies:** if a class grabs its helpers from static classes or a global locator, you can't tell from its constructor what it needs, so bugs show up only at runtime.

### 💻 Code Examples

**Simplest example: tight coupling (no DIP, no DI).**

```csharp
public class SqlOrderRepository
{
    public void Save(string order) => Console.WriteLine($"SQL: saved {order}");
}

public class OrderService
{
    private readonly SqlOrderRepository _repo = new();   // creates its own dependency

    public void PlaceOrder(string order) => _repo.Save(order);
}

new OrderService().PlaceOrder("Pizza");
// Output: SQL: saved Pizza
```

It works, but `OrderService` can only ever use SQL. You can't test it without SQL.

**Step 1, apply DIP: depend on an interface.**

```csharp
public interface IOrderRepository            // the abstraction, owned by the business layer
{
    void Save(string order);
}

public class SqlOrderRepository : IOrderRepository
{
    public void Save(string order) => Console.WriteLine($"SQL: saved {order}");
}

public class InMemoryOrderRepository : IOrderRepository
{
    public List<string> Saved { get; } = new();
    public void Save(string order) => Saved.Add(order);
}
```

**Step 2, apply DI: receive the dependency through the constructor.**

```csharp
public class OrderService
{
    private readonly IOrderRepository _repo;

    public OrderService(IOrderRepository repo) => _repo = repo;   // injected, not created

    public void PlaceOrder(string order) => _repo.Save(order);
}

// "Pure DI": you wire it by hand (fine for tiny apps and unit tests)
var service = new OrderService(new SqlOrderRepository());
service.PlaceOrder("Pizza");
// Output: SQL: saved Pizza

var fake = new InMemoryOrderRepository();
new OrderService(fake).PlaceOrder("Burger");
Console.WriteLine(fake.Saved.Count);
// Output: 1
```

**Step 3, apply IoC with the built-in container (ASP.NET Core).**

```csharp
var builder = WebApplication.CreateBuilder(args);

// Registration: "when someone asks for IOrderRepository, give them SqlOrderRepository"
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<OrderService>();

var app = builder.Build();

// The framework (not you) creates OrderService and its repository for each request
app.MapPost("/orders/{name}", (string name, OrderService service) =>
{
    service.PlaceOrder(name);
    return Results.Ok();
});

app.Run();
// POST /orders/Pizza
// Output (console): SQL: saved Pizza
```

Step by step, what happens on `POST /orders/Pizza`:
1. ASP.NET Core (the framework, in control) matches the route and sees the handler needs an `OrderService`.
2. It asks the container (`IServiceProvider`) for `OrderService`.
3. The container looks at `OrderService`'s constructor, sees it needs `IOrderRepository`, and finds the registration `SqlOrderRepository`.
4. It creates `SqlOrderRepository` first, then `new OrderService(repo)`. This is called **resolving the object graph**.
5. It calls your handler with the ready object. At the end of the request it disposes the scoped objects.

**DIP in detail: who owns the interface?** DIP's real point is the **direction** of the arrows.

```text
Without DIP:                          With DIP:
 OrderService (high-level)            OrderService ----> IOrderRepository  (both in the Core/business project)
      |                                                       ^
      v                                                       |
 SqlOrderRepository (low-level)       SqlOrderRepository -----+            (in the Infrastructure project)
```

The interface lives with the **business code**, and the database project **implements** it. The dependency arrow from infrastructure now points **up** to the business layer. That is the "inversion". This is the basis of Clean and Onion architecture.

**IoC without DI: the framework calls you.** IoC is wider than DI. Any time a framework calls your code, control is inverted.

```csharp
var button = new Button();
button.Click += (s, e) => Console.WriteLine("Clicked!");   // you don't call this; the framework does
button.PerformClick();
// Output: Clicked!

class Button
{
    public event EventHandler? Click;
    public void PerformClick() => Click?.Invoke(this, EventArgs.Empty);
}
```

Controllers, middleware, `BackgroundService.ExecuteAsync` and event handlers are all IoC: you write them, the framework decides when to call them.

### 📋 Methods Explained

The built-in container is split into a **recipe book** (`IServiceCollection`) and a **factory** (`IServiceProvider`):

| Method / Property | What it does (plain words) |
|---|---|
| `builder.Services` | The `IServiceCollection`: the list of registrations you add to before the app is built. |
| `AddScoped<IService, Impl>()` | "For `IService`, create `Impl`, one per request." |
| `AddSingleton<IService, Impl>()` | "For `IService`, create one `Impl` for the whole app." |
| `AddTransient<IService, Impl>()` | "For `IService`, create a new `Impl` every time it is asked for." |
| `AddSingleton<IService>(instance)` | Register an object you already created. |
| `AddScoped<IService>(sp => new Impl(...))` | Register with a **factory** lambda when you need custom creation logic. |
| `builder.Build()` | Turns the recipe book into the real `IServiceProvider`. No more registrations after this. |
| `app.Services` | The root `IServiceProvider` (covered in [IServiceProvider and Scopes](03-IServiceProvider-Scopes-and-Keyed-Services.md)). |

Lifetimes are explained in depth in [Service Lifetimes and Captive Dependency](02-Service-Lifetimes-and-Captive-Dependency.md).

**Real-life comparison:** `IServiceCollection` is the **menu with recipes** written before opening; `IServiceProvider` is the **kitchen** that cooks from those recipes once the restaurant opens. After opening you don't rewrite the menu.

### 🏢 Where It's Used in Real Projects

**1. Swapping an implementation per environment.** Development uses a fake email sender that writes to the console; production uses SendGrid. Only `Program.cs` changes.

```csharp
public interface IEmailSender { Task SendAsync(string to, string subject); }

public class ConsoleEmailSender : IEmailSender
{
    public Task SendAsync(string to, string subject)
    {
        Console.WriteLine($"[DEV EMAIL] To: {to} | {subject}");
        return Task.CompletedTask;
    }
}

public class SendGridEmailSender : IEmailSender
{
    public Task SendAsync(string to, string subject) => /* call SendGrid API */ Task.CompletedTask;
}

if (builder.Environment.IsDevelopment())
    builder.Services.AddSingleton<IEmailSender, ConsoleEmailSender>();
else
    builder.Services.AddSingleton<IEmailSender, SendGridEmailSender>();
// Output in Development when an order is placed: [DEV EMAIL] To: a@b.com | Order confirmed
```

**2. Unit testing a service with a mock (Moq).**

```csharp
[Fact]
public void PlaceOrder_saves_the_order()
{
    var repo = new Mock<IOrderRepository>();
    var service = new OrderService(repo.Object);    // inject the fake by hand

    service.PlaceOrder("Pizza");

    repo.Verify(r => r.Save("Pizza"), Times.Once);  // passes: no database needed
}
```

See [10-Testing/01-Unit-Testing](../../10-Testing/01-Unit-Testing/README.md) for mocking in depth.

### 🤔 Which One Should I Use?

They are not alternatives; you use them **together**. This table shows what each one answers:

| | DIP | IoC | DI |
|---|---|---|---|
| Kind | Principle | Idea / pattern family | Technique |
| Question it answers | "What should my class depend on?" | "Who controls creation and flow?" | "How does the dependency get into my class?" |
| Answer | An interface | The framework / container | Through the constructor (usually) |
| Can exist without the others? | Yes (you could `new` an interface implementation in a factory) | Yes (events, callbacks) | Yes (inject a concrete class, but you lose DIP benefits) |
| In ASP.NET Core | `IOrderRepository` in Core project | The host calls controllers, middleware | `builder.Services.Add...` + constructors |

Pure DI (manual wiring) vs container:

| Option | Use it when |
|---|---|
| Pure DI (wire with `new` by hand) | Console tools, libraries, unit tests, very small apps |
| ⭐ Built-in container (`Microsoft.Extensions.DependencyInjection`) | Any ASP.NET Core, worker or MAUI app (the default) |
| Third-party container (Autofac) | You need extra features: modules, assembly scanning, decorators. See [Third-Party Containers](04-Third-Party-Containers-Autofac.md) |

### 🔑 Key Takeaway

**DIP** = depend on interfaces. **IoC** = let the framework be in control. **DI** = receive your dependencies instead of creating them; the container does the creating.

**Memory hook:** "**DIP** is the **rule**, **IoC** is the **idea**, **DI** is the **tool**." Or in restaurant terms: the recipe says "tomatoes" (DIP), the supplier delivers them (DI), the manager runs the kitchen (IoC).

---

## 2. Constructor, Property and Method Injection

### 🧭 In a Nutshell

There are three doors a dependency can come through:

| Type | How the dependency arrives | Built-in ASP.NET Core container? |
|---|---|---|
| ⭐ **Constructor injection** | As a constructor parameter, stored in a `readonly` field | ✅ Yes, the default and recommended way |
| **Property injection** (setter injection) | Set on a public property after the object is created | ❌ Not supported (Autofac and Blazor's `[Inject]` support it) |
| **Method injection** | As a parameter of the one method that needs it | ✅ Yes: action parameters with `[FromServices]`, minimal API handler parameters, middleware `InvokeAsync` parameters |

### 🎯 Why Do We Need It?

Different dependencies have different needs:
- **Constructor injection** gives you **required** dependencies that are always there, so the object is never half-built. Anyone reading the constructor sees exactly what the class needs.
- **Property injection** suits **optional** dependencies with a sensible default (for example a logger that falls back to "do nothing").
- **Method injection** suits a dependency that only **one method** needs, or one that changes on **every call** (like the current request's data), so the whole class doesn't have to carry it.

Choosing the right door keeps classes honest about what they need and avoids objects that crash with `NullReferenceException` because someone forgot to set a property.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a new employee.**
- **Constructor injection:** on day one HR hands over a **laptop and badge**. Without them the employee can't work at all, so they are given before work starts.
- **Property injection:** a **parking pass** can be handed over later, if at all. The employee works fine without it (takes the bus).
- **Method injection:** for one task, the manager hands over a **specific client folder** with the task. The employee doesn't keep every client folder on their desk all the time.

**Real project view:** services and repositories use constructor injection. Controllers that have one rarely-used action needing an expensive service take it with `[FromServices]` on that action only. Custom middleware takes **scoped** services through `InvokeAsync` parameters because middleware itself is created once (singleton-like), see [Custom Middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md).

What goes wrong if done the other way:
- **Property injection for required things:** someone creates the object without setting the property, and it crashes later with `NullReferenceException`, far from the real cause.
- **Constructor injection of a scoped service into middleware:** the middleware holds one `DbContext` forever, shared by every request. That is a [captive dependency](02-Service-Lifetimes-and-Captive-Dependency.md) and causes data bugs and threading errors.

### 💻 Code Examples

**Simplest example: constructor injection.**

```csharp
public interface IClock { DateTime Now { get; } }
public class SystemClock : IClock { public DateTime Now => DateTime.Now; }

public class Greeter
{
    private readonly IClock _clock;
    public Greeter(IClock clock) => _clock = clock;          // required, set once

    public string Greet() => _clock.Now.Hour < 12 ? "Good morning" : "Good afternoon";
}

var greeter = new Greeter(new SystemClock());
Console.WriteLine(greeter.Greet());
// Output (at 9 AM): Good morning
```

**Same thing with a C# 12 primary constructor** (shorter, very common in .NET 8+ code):

```csharp
public class Greeter(IClock clock)
{
    public string Greet() => clock.Now.Hour < 12 ? "Good morning" : "Good afternoon";
}
```

Note: a primary constructor parameter is **not** `readonly`. Code inside the class could reassign `clock`. Teams that care assign it to a `private readonly` field.

**Property injection (manual, or with a container that supports it):**

```csharp
public interface IAuditLog { void Write(string msg); }
public class NullAuditLog : IAuditLog { public void Write(string msg) { } }   // "do nothing" default
public class ConsoleAuditLog : IAuditLog { public void Write(string msg) => Console.WriteLine($"AUDIT: {msg}"); }

public class PaymentService
{
    public IAuditLog AuditLog { get; set; } = new NullAuditLog();   // optional, safe default

    public void Pay(decimal amount) => AuditLog.Write($"Paid {amount}");
}

var svc = new PaymentService();
svc.Pay(10);                              // nothing printed, default used
svc.AuditLog = new ConsoleAuditLog();     // injected through the property
svc.Pay(20);
// Output: AUDIT: Paid 20
```

The built-in container **ignores** such properties. If you register `PaymentService`, `AuditLog` stays `NullAuditLog`. Autofac can fill it with `.PropertiesAutowired()` (see [Autofac](04-Third-Party-Containers-Autofac.md)). In Blazor components, `[Inject]` on a property is the normal way.

**Method injection: three ASP.NET Core forms.**

```csharp
// 1. Controller action: [FromServices] on one parameter
public class ReportsController : ControllerBase
{
    [HttpGet("report")]
    public IActionResult Get([FromServices] IReportBuilder builder) => Ok(builder.Build());
    // Since .NET 7, [FromServices] is optional for types registered in DI, but writing it is clearer.
}

// 2. Minimal API: services are just handler parameters
app.MapGet("/time", (IClock clock) => clock.Now.ToString("HH:mm"));
// GET /time  -> Output: "09:15"

// 3. Middleware: scoped services go into InvokeAsync, not the constructor
public class RequestAuditMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context, IAuditLog audit)   // resolved per request
    {
        audit.Write($"Request {context.Request.Path}");
        await next(context);
    }
}
// GET /time  -> Output: AUDIT: Request /time
```

**A fuller example: one class using all three, explained step by step.**

```csharp
public class InvoiceService(IInvoiceRepository repo)          // (1) required: constructor
{
    public ILogger Logger { get; set; } = NullLogger.Instance;   // (2) optional: property

    public void Send(int invoiceId, IEmailSender sender)       // (3) per call: method
    {
        var invoice = repo.Get(invoiceId);
        sender.Send(invoice.CustomerEmail, $"Invoice {invoice.Id}");
        Logger.LogInformation("Invoice {Id} sent", invoice.Id);
    }
}
```

1. `repo` is needed by **every** method, and the class is useless without it, so it comes through the constructor.
2. `Logger` is nice to have; with no logger the class still works, so it has a safe default.
3. `sender` is only needed by `Send`, and the caller may want email for one invoice and SMS for another, so it is a method parameter.

**How the container picks a constructor.** If a class has several public constructors, the built-in container picks the one with the **most parameters it can resolve**. If two are equally good, it throws. Keep **one** public constructor for DI-created classes.

```csharp
public class Notifier
{
    public Notifier() { }                                   // container skips this one...
    public Notifier(IEmailSender sender) { Console.WriteLine("DI constructor used"); }
}
// builder.Services.AddSingleton<IEmailSender, ConsoleEmailSender>();
// builder.Services.AddTransient<Notifier>();
// resolving Notifier -> Output: DI constructor used
```

### 📋 Methods Explained

| Method / Attribute | What it does (plain words) |
|---|---|
| Constructor parameter | The container sees it and passes a resolved service. |
| `[FromServices]` | On an action or handler parameter: "get this from DI, not from the request body/query". |
| `[FromKeyedServices("key")]` | Same, but picks a **keyed** service ([Keyed Services](03-IServiceProvider-Scopes-and-Keyed-Services.md)). |
| `InvokeAsync(HttpContext, ...extra params)` | Middleware method; extra parameters are resolved from the **request scope**. |
| `[Inject]` (Blazor) | Property injection in Razor components. |
| `[ActivatorUtilitiesConstructor]` | Tells `ActivatorUtilities` which constructor to prefer when there are several. |
| `ActivatorUtilities.CreateInstance<T>(sp, extraArgs)` | Creates a class that is **not registered**, filling constructor params from DI plus values you pass. |

**State trace: when does each dependency arrive?**

```text
Constructor injection:  new InvoiceService(repo)        -> repo set, object complete, ready to use
Property injection:     obj.Logger = realLogger          -> may happen later, or never (default used)
Method injection:       obj.Send(42, smsSender)          -> sender exists only during this call
```

### 🏢 Where It's Used in Real Projects

**1. An expensive service needed by one controller action only.**

```csharp
[ApiController, Route("api/exports")]
public class ExportsController(IExportQueue queue) : ControllerBase
{
    [HttpPost]
    public IActionResult Queue() { queue.Enqueue(); return Accepted(); }

    [HttpGet("pdf")]
    public IActionResult Pdf([FromServices] IPdfRenderer renderer)   // only this action needs it
        => File(renderer.Render(), "application/pdf");
}
```

The `IPdfRenderer` (big and slow to build) is created only when someone asks for a PDF, not for every request to this controller.

**2. Tenant-aware middleware using a scoped service.**

```csharp
public class TenantMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext ctx, ITenantContext tenant)   // scoped, per request
    {
        tenant.TenantId = ctx.Request.Headers["X-Tenant"].ToString();
        await next(ctx);
    }
}

builder.Services.AddScoped<ITenantContext, TenantContext>();
app.UseMiddleware<TenantMiddleware>();
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does the class need this dependency to work at all?"] -->|"Yes"| B["Constructor injection"]
    A -->|"No, it is optional"| C["Property injection with a safe default (or constructor with a default)"]
    A -->|"Only one method needs it, or it changes per call"| D["Method injection"]
    B --> E{"Is the class a singleton (middleware) and the dependency scoped?"}
    E -->|"Yes"| D
    E -->|"No"| F["Keep constructor injection"]
```

| | Constructor | Property | Method |
|---|---|---|---|
| Dependency is | Required | Optional | Needed by one call |
| Object always valid? | ✅ Yes | ⚠️ Only if a default exists | ✅ Yes |
| Visible to readers? | ✅ In the constructor | ⚠️ Easy to miss | ✅ In the method signature |
| Built-in container | ✅ | ❌ | ✅ (actions, handlers, middleware) |
| Typical use | ⭐ Almost everything | Blazor `[Inject]`, legacy frameworks | `[FromServices]`, middleware `InvokeAsync` |

### 🔑 Key Takeaway

Use **constructor injection** by default: required, visible, immutable. Use **method injection** for one-off or per-request needs. Use **property injection** rarely, only for optional things, and know that the built-in container doesn't do it.

**Rule of thumb:** "**Must have** → constructor. **Nice to have** → property. **Need it now** → method."

---

## Common Mistakes and Gotchas

### DI vs IoC vs Dependency Inversion Principle

- Saying "DI and IoC are the same thing". DI is **one way** to do IoC; IoC also includes events, callbacks and frameworks calling your code.
- Thinking "I use an interface, so I follow DIP". DIP also means the interface is **owned by the high-level (business) code**, not by the database project.
- Using the container as a **service locator** inside business classes. It hides dependencies and makes tests harder.

```csharp
// ❌ Service locator: dependencies hidden inside the method
public class OrderService(IServiceProvider sp)
{
    public void Place() => sp.GetRequiredService<IOrderRepository>().Save("x");
}

// ✅ Dependencies visible in the constructor
public class OrderService(IOrderRepository repo)
{
    public void Place() => repo.Save("x");
}
```

- Creating an interface for **every** class "just in case". Add one when you have a real reason: a second implementation, a test seam, or a layer boundary.

### Constructor, Property and Method Injection

- Using property injection for a **required** dependency. If nobody sets it, the object crashes later with a `NullReferenceException`.
- **Constructor over-injection**: a constructor with 8+ parameters is a smell that the class does too much. Split it (Single Responsibility).
- Several public constructors on a DI-registered class. The container may pick an unexpected one or throw "ambiguous constructors". Keep one.
- Expecting the built-in container to fill `[Inject]` or public properties on normal classes. It only does that in Blazor components.

```csharp
// ❌ Scoped DbContext captured by long-lived middleware
public class BadMiddleware(RequestDelegate next, AppDbContext db) { /* ... */ }

// ✅ Resolved per request
public class GoodMiddleware(RequestDelegate next)
{
    public Task InvokeAsync(HttpContext ctx, AppDbContext db) => next(ctx);
}
```

---

## Try It Yourself

1. **(Easy)** You have `public class ReportService { private readonly PdfWriter _w = new PdfWriter(); }`. Refactor it so it follows DIP and uses constructor injection, then register it in `Program.cs`.
2. **(Easy)** Write a minimal API endpoint `/hello` that gets an `IGreetingService` through **method injection** and returns its greeting.
3. **(Medium)** Write a unit test (no mocking library) proving that `OrderService.PlaceOrder("Tea")` calls `Save("Tea")` on the repository.

### Answers

1.
```csharp
public interface IDocumentWriter { void Write(string content); }
public class PdfWriter : IDocumentWriter { public void Write(string c) => Console.WriteLine($"PDF: {c}"); }

public class ReportService(IDocumentWriter writer)
{
    public void Create() => writer.Write("Monthly report");
}

builder.Services.AddScoped<IDocumentWriter, PdfWriter>();
builder.Services.AddScoped<ReportService>();
// Calling Create() -> Output: PDF: Monthly report
```

2.
```csharp
public interface IGreetingService { string Greet(); }
public class GreetingService : IGreetingService { public string Greet() => "Hello from DI"; }

builder.Services.AddSingleton<IGreetingService, GreetingService>();
app.MapGet("/hello", (IGreetingService g) => g.Greet());
// GET /hello -> Output: Hello from DI
```

3.
```csharp
class FakeRepo : IOrderRepository
{
    public List<string> Saved { get; } = new();
    public void Save(string order) => Saved.Add(order);
}

[Fact]
public void PlaceOrder_saves()
{
    var repo = new FakeRepo();
    new OrderService(repo).PlaceOrder("Tea");
    Assert.Equal(new[] { "Tea" }, repo.Saved);   // passes
}
```

---

## Interview Questions

### Q1. What is the difference between DI, IoC and DIP? ⭐

> **Answer:** **DIP** is a SOLID **principle**: high-level and low-level modules should both depend on abstractions. **IoC** is a broad **idea**: control over object creation and program flow moves from your code to a framework or container. **DI** is a concrete **technique** for IoC: a class receives its dependencies from outside instead of creating them. DIP decides the shape (interfaces), DI delivers the implementation, IoC is the idea behind the container doing it.

| | DIP | IoC | DI |
|---|---|---|---|
| Kind | Principle | Idea | Technique |
| Example | `OrderService` depends on `IOrderRepository` | ASP.NET Core calls your controller | `OrderService(IOrderRepository repo)` |

---

### Q2. What is Dependency Injection and what are its benefits? ⭐

> **Answer:** DI is a pattern where an object gets its dependencies passed in (usually through the constructor) rather than creating them. Benefits: loose coupling, easy unit testing with fakes, one central place for wiring, swapping implementations without code changes, and automatic lifetime and disposal management by the container.

---

### Q3. What does "inversion" mean in the Dependency Inversion Principle?

> **Answer:** Normally high-level business code depends directly on low-level code (database, email). With DIP, the business layer defines an interface and the low-level code **implements** it, so the low-level project now depends on the high-level one. The direction of the source-code dependency is **inverted**, while the runtime call still goes from business code to the database.

---

### Q4. Is IoC possible without DI? Give an example.

> **Answer:** Yes. Event handlers, callbacks, the Template Method pattern and frameworks calling your code (controllers, middleware, `BackgroundService.ExecuteAsync`) are all IoC without DI. The principle is "don't call us, we'll call you". DI is just the IoC form that deals with **creating and supplying dependencies**.

---

### Q5. What are the types of dependency injection? ⭐

> **Answer:** **Constructor injection** (required dependencies, passed to the constructor), **property/setter injection** (optional dependencies set on properties), and **method injection** (dependencies passed to the one method that needs them). Constructor injection is the default and the only one the built-in container uses for normal classes.

---

### Q6. Why is constructor injection preferred? ⭐

> **Answer:** The object is **always complete** after construction (no null dependencies), the dependencies are **visible** in one place, the fields can be `readonly` (immutable, thread-safe to read), and tests just call the constructor. It also makes "too many dependencies" obvious, which pushes you to split large classes.

---

### Q7. Does the built-in ASP.NET Core container support property injection?

> **Answer:** **No.** It only does constructor injection for registered classes, plus method injection in specific places (`[FromServices]` action parameters, minimal API handler parameters, middleware `InvokeAsync`). Blazor components support `[Inject]` properties. For property injection elsewhere, use a third-party container like Autofac (`PropertiesAutowired()`).

---

### Q8. How do you inject a service into a single controller action?

> **Answer:** Add a parameter with `[FromServices]`. Since .NET 7 the attribute is inferred for types registered in DI, but writing it is clearer. In minimal APIs you just add the service type as a handler parameter.

```csharp
public IActionResult Get([FromServices] IReportBuilder builder) => Ok(builder.Build());
```

---

### Q9. What is the service locator pattern and why is it considered an anti-pattern?

> **Answer:** Service locator means a class asks a global container (`IServiceProvider`) for its dependencies inside its methods. It **hides** dependencies (the constructor doesn't show them), fails only at runtime when a registration is missing, and makes tests harder because you must build a container. Use it only in infrastructure code where DI can't reach, such as creating scopes in a singleton.

---

### Q10. What is "pure DI"?

> **Answer:** Wiring dependencies by hand with `new` at the application's start (the **composition root**) without a container. It is fully compile-time checked and fine for small apps, libraries and tests. Containers become useful when the object graph is large or needs lifetime management.

---

### Q11. What is the composition root?

> **Answer:** The single place where the whole object graph is wired together, as close to the app's entry point as possible. In ASP.NET Core it is `Program.cs` (the `builder.Services.Add...` calls). Business classes should never reference the container; only the composition root does.

---

### Q12. What happens if a class has two public constructors and is resolved by the built-in container?

> **Answer:** The container chooses the constructor with the **most parameters it can resolve**. If no single constructor is clearly the best (for example two with the same number of resolvable parameters), it throws an `InvalidOperationException` about ambiguous constructors. Keep one public constructor on DI-created classes.

---

### Q13. What is constructor over-injection and how do you fix it?

> **Answer:** A constructor with many dependencies (often 6+), which signals the class has too many responsibilities. Fix it by splitting the class, grouping related dependencies behind a facade service, or moving cross-cutting work (logging, caching) into decorators or middleware.

---

Next: [Service Lifetimes and Captive Dependency](02-Service-Lifetimes-and-Captive-Dependency.md)

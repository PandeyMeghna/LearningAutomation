# Third-Party Containers (Autofac)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Why Use a Third-Party Container](#1-why-use-a-third-party-container)
- [2. Setting Up Autofac in ASP.NET Core](#2-setting-up-autofac-in-aspnet-core)
- [3. Autofac Modules, Assembly Scanning and Decorators](#3-autofac-modules-assembly-scanning-and-decorators)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

ASP.NET Core ships with a DI container (`Microsoft.Extensions.DependencyInjection`) that is fast, simple and good enough for most apps. It is deliberately **minimal**: no assembly scanning, no decorators, no property injection, no modules. Large or older enterprise codebases often need those features, and many were built on **Autofac** long before ASP.NET Core existed. ASP.NET Core was designed so you can **plug in a different container** while keeping the same `IServiceProvider` interface everywhere. Interviewers ask "have you used Autofac, and why?" to see if you know the limits of the built-in container and when extra power is worth an extra dependency.

This note covers:
- **Why use a third-party container**: what the built-in container can't do, and the alternatives (Autofac, Scrutor, others).
- **Setting up Autofac**: plugging it into `WebApplicationBuilder`, registrations and lifetimes.
- **Autofac features**: modules, assembly scanning, decorators, property injection, named/keyed services and relationship types (`Lazy<T>`, `Func<T>`, `Owned<T>`).

**Summary to remember:** the built-in container covers 90% of needs. Plug in **Autofac** with `builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory())` when you need **modules, convention-based scanning, decorators, property injection or advanced lifetimes**. Your classes don't change: they still use constructor injection. If you only need scanning and decorators, the lighter **Scrutor** library may be enough.

**Before you read this:** [DI vs IoC vs DIP and Injection Types](01-DI-IoC-DIP-and-Injection-Types.md), [Service Lifetimes](02-Service-Lifetimes-and-Captive-Dependency.md) and [IServiceProvider, Scopes and Keyed Services](03-IServiceProvider-Scopes-and-Keyed-Services.md). The Decorator pattern is explained in [07-Architecture/02-Design-Patterns](../../07-Architecture/02-Design-Patterns/README.md).

---

## 1. Why Use a Third-Party Container

### 🧭 In a Nutshell

A **third-party container** is a DI library not made by Microsoft that replaces (or extends) the built-in one. ASP.NET Core talks to any container through `IServiceProvider` and `IServiceProviderFactory<TBuilder>`, so the rest of the framework doesn't care which one you use.

| Feature | Built-in (MS.DI) | Autofac |
|---|---|---|
| Constructor injection | ✅ | ✅ |
| Singleton / Scoped / Transient | ✅ | ✅ (`SingleInstance`, `InstancePerLifetimeScope`, `InstancePerDependency`) |
| Keyed services | ✅ (.NET 8+) | ✅ (`Keyed`, `Named`, `IIndex<K,T>`) |
| Open generics (`IRepo<>` → `Repo<>`) | ✅ | ✅ |
| ⭐ Assembly scanning (register by convention) | ❌ | ✅ |
| ⭐ Decorators | ❌ | ✅ `RegisterDecorator` |
| ⭐ Modules (group registrations) | ❌ (use extension methods) | ✅ `Module` |
| Property injection | ❌ | ✅ `PropertiesAutowired()` |
| `Lazy<T>`, `Func<T>`, `Owned<T>` automatically | ❌ | ✅ |
| Tagged / matching lifetime scopes | ❌ | ✅ |
| Interception (AOP) | ❌ | ✅ (with Autofac.Extras.DynamicProxy) |
| Speed and Native AOT friendliness | ⭐ Fastest, trimming-friendly | Slower, reflection-heavy |

Other containers you might hear about: **Lamar**, **DryIoc**, **Simple Injector**, and older ones like **Castle Windsor**, **Ninject** and **Unity** (common in legacy .NET Framework apps).

### 🎯 Why Do We Need It?

A third-party container gives you **less wiring code and more design options** in large systems:
- **Scanning:** register 200 repositories with one rule ("every class ending in `Repository`") instead of 200 lines.
- **Decorators:** add caching, logging or retries around a service without touching it (Open/Closed principle).
- **Modules:** each feature or layer owns its registrations in one class, which keeps `Program.cs` small.
- **Migration:** a .NET Framework app already built on Autofac can move to ASP.NET Core and keep its registrations.

The pain it removes: a `Program.cs` with hundreds of `AddScoped` lines that people forget to update, and hand-written decorator wiring with factory lambdas that is easy to get wrong.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a home toolbox vs a professional workshop.** The built-in container is a **good home toolbox**: hammer, screwdriver, pliers. It fixes almost everything and is light to carry. Autofac is a **professional workshop** with jigs, power tools and templates: you can do large jobs faster, but it is heavier, you must learn it, and you don't need it to hang a picture.

**Real project view:** an insurance company's policy system has 15 bounded contexts, each with dozens of handlers and repositories. Each context has an Autofac `Module`; repositories are registered by scanning; a `CachingPolicyRepository` decorator wraps the SQL repository. New developers add a class and it's picked up automatically.

What goes wrong if done the other way:
- **Too much for a small app:** adding Autofac to a 10-service API means extra package, extra concepts and slower startup, for nothing.
- **Too little for a huge app:** sticking with hand registrations in a huge codebase means forgotten registrations that crash at runtime (`Unable to resolve service`), and copy-pasted decorator factories.
- **Native AOT:** reflection-based containers and scanning don't fit well with [Native AOT](../01-Runtime-Fundamentals/05-Native-AOT.md) and trimming. Use the built-in container there.

### 💻 Code Examples

**Simplest example: what the built-in container makes you write by hand.**

```csharp
// 50 repositories → 50 lines like these
builder.Services.AddScoped<ICustomerRepository, CustomerRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IInvoiceRepository, InvoiceRepository>();
// ...

// A decorator by hand: register the inner class, then wrap it in a factory
builder.Services.AddScoped<SqlProductRepository>();
builder.Services.AddScoped<IProductRepository>(sp =>
    new CachingProductRepository(
        sp.GetRequiredService<SqlProductRepository>(),
        sp.GetRequiredService<IMemoryCache>()));
```

**The same with Autofac** (full setup in the next section):

```csharp
builder.Host.ConfigureContainer<ContainerBuilder>(cb =>
{
    cb.RegisterAssemblyTypes(typeof(Program).Assembly)
      .Where(t => t.Name.EndsWith("Repository"))
      .AsImplementedInterfaces()
      .InstancePerLifetimeScope();                                  // all repositories in one rule

    cb.RegisterDecorator<CachingProductRepository, IProductRepository>();   // decorator in one line
});
```

**The same with Scrutor** (keeps the built-in container, adds scanning and decorators):

```csharp
// dotnet add package Scrutor
builder.Services.Scan(scan => scan
    .FromAssemblyOf<Program>()
    .AddClasses(c => c.Where(t => t.Name.EndsWith("Repository")))
    .AsImplementedInterfaces()
    .WithScopedLifetime());

builder.Services.Decorate<IProductRepository, CachingProductRepository>();
```

### 📋 Methods Explained

| Piece | What it does (plain words) |
|---|---|
| `IServiceProviderFactory<TBuilder>` | The plug: tells the host how to build the container from `IServiceCollection`. |
| `AutofacServiceProviderFactory` | Autofac's plug; copies all `builder.Services` registrations into Autofac. |
| `ContainerBuilder` | Autofac's version of `IServiceCollection`: where you register. |
| `ILifetimeScope` | Autofac's version of a scope / `IServiceProvider`. |
| Scrutor `Scan(...)` | Adds assembly scanning to the built-in container. |
| Scrutor `Decorate<I, TDecorator>()` | Adds decorators to the built-in container. |

### 🏢 Where It's Used in Real Projects

**1. Migrating a .NET Framework Web API that used Autofac.** The team keeps every existing `Module` class and just plugs Autofac into the new host.

```csharp
builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());
builder.Host.ConfigureContainer<ContainerBuilder>(cb =>
    cb.RegisterAssemblyModules(typeof(BillingModule).Assembly));   // reuse old modules as-is
```

**2. A modular monolith** where each module owns its registrations, either as Autofac modules or, with the built-in container, as `AddBillingModule()` extension methods.

```csharp
public static class BillingRegistration
{
    public static IServiceCollection AddBillingModule(this IServiceCollection services)
        => services.AddScoped<IInvoiceService, InvoiceService>();
}
builder.Services.AddBillingModule();   // the built-in way to group registrations
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Starting a new app"] --> B{"Need decorators or scanning?"}
    B -->|"No"| C["Built-in container (default)"]
    B -->|"Only those two"| D["Built-in + Scrutor"]
    B -->|"Also modules, property injection, Owned, tagged scopes, interception"| E["Autofac"]
    F["Existing app already on Autofac"] --> E
    G["Native AOT or very tight startup budget"] --> C
```

| | Built-in | Built-in + Scrutor | Autofac |
|---|---|---|---|
| Extra package | None | 1 small | 2 (Autofac + Extensions.DependencyInjection) |
| Learning curve | ⭐ Lowest | Low | Medium |
| Scanning, decorators | ❌ | ✅ | ✅ |
| Modules, property injection, `Owned<T>`, interception | ❌ | ❌ | ✅ |
| Performance / AOT | ⭐ Best | Good (scan at startup) | Lower, not AOT-friendly |

### 🔑 Key Takeaway

Start with the built-in container. Add **Scrutor** if you only need scanning and decorators. Choose **Autofac** for large codebases that need modules, property injection, advanced lifetimes or interception, or that already use it.

**Rule of thumb:** "**Built-in first, Scrutor second, Autofac when the app is big enough to need a workshop.**"

---

## 2. Setting Up Autofac in ASP.NET Core

### 🧭 In a Nutshell

Two NuGet packages: **`Autofac`** and **`Autofac.Extensions.DependencyInjection`**. Then two lines in `Program.cs`:

1. `builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory())`: "use Autofac to build the container".
2. `builder.Host.ConfigureContainer<ContainerBuilder>(cb => { ... })`: "here are my Autofac registrations".

Everything you register in `builder.Services` (framework services, `AddDbContext`, `AddControllers`) is **copied into Autofac** automatically, so you can mix both styles.

Autofac lifetimes and their built-in equivalents:

| Autofac | Built-in equivalent | Meaning |
|---|---|---|
| `InstancePerDependency()` (Autofac default) | Transient | New every time |
| ⭐ `InstancePerLifetimeScope()` | Scoped | One per scope (per HTTP request) |
| `SingleInstance()` | Singleton | One for the whole app |
| `InstancePerMatchingLifetimeScope("tag")` | (none) | One per scope with that tag, shared with its child scopes |
| `InstancePerRequest()` | Scoped | Legacy ASP.NET (Framework) only; in ASP.NET Core use `InstancePerLifetimeScope` |

Note: the **Autofac default is transient** (`InstancePerDependency`). If you forget to set a lifetime, you get a new object every time.

### 🎯 Why Do We Need It?

This setup gives you Autofac's features **without changing any of your classes or the framework**: controllers, middleware and minimal APIs still get their dependencies through `IServiceProvider`, which is now backed by Autofac. You can adopt it gradually: keep most registrations in `builder.Services` and move only the ones that benefit from Autofac features.

### 💻 Code Examples

**Simplest example: Autofac in a console app (to see the API).**

```csharp
// dotnet add package Autofac
using Autofac;

var cb = new ContainerBuilder();
cb.RegisterType<ConsoleLogger>().As<ILogger>().SingleInstance();
cb.RegisterType<OrderService>().AsSelf().InstancePerLifetimeScope();

using var container = cb.Build();
using var scope = container.BeginLifetimeScope();       // like CreateScope()

var service = scope.Resolve<OrderService>();
service.Place("Pizza");
// Output: LOG: order Pizza placed

public interface ILogger { void Log(string msg); }
public class ConsoleLogger : ILogger { public void Log(string m) => Console.WriteLine($"LOG: {m}"); }
public class OrderService(ILogger log) { public void Place(string o) => log.Log($"order {o} placed"); }
```

**Fuller example: Autofac in an ASP.NET Core app, step by step.**

```csharp
// dotnet add package Autofac.Extensions.DependencyInjection
using Autofac;
using Autofac.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());   // (1)

builder.Services.AddControllers();                                             // (2)
builder.Services.AddDbContext<ShopDbContext>(o => o.UseSqlServer(cs));

builder.Host.ConfigureContainer<ContainerBuilder>(cb =>                        // (3)
{
    cb.RegisterType<OrderRepository>().As<IOrderRepository>().InstancePerLifetimeScope();
    cb.RegisterType<SmtpEmailSender>().As<IEmailSender>().SingleInstance();
    cb.RegisterType<OrderService>().As<IOrderService>().InstancePerLifetimeScope();
});

var app = builder.Build();                                                     // (4)
app.MapControllers();
app.Run();

// OrdersController(IOrderService orders) works unchanged.
// POST /api/orders -> Output (log): Order 42 saved, email sent
```

1. Replace the container factory **before** `Build()`. The host now builds Autofac instead of the built-in provider.
2. Normal `builder.Services` registrations still work; Autofac copies them in (`Populate`).
3. Autofac-specific registrations go in `ConfigureContainer<ContainerBuilder>`.
4. `Build()` creates the Autofac container. `app.Services` is now an `AutofacServiceProvider`, and each HTTP request gets its own Autofac lifetime scope.

**Registering an existing instance, a lambda and open generics:**

```csharp
cb.RegisterInstance(new AppClock()).As<IClock>();                      // existing object
cb.Register(c => new PdfRenderer(c.Resolve<IFontStore>(), dpi: 300))  // lambda factory
  .As<IPdfRenderer>().InstancePerLifetimeScope();
cb.RegisterGeneric(typeof(EfRepository<>)).As(typeof(IRepository<>))   // open generic
  .InstancePerLifetimeScope();
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseServiceProviderFactory(new AutofacServiceProviderFactory())` | Swap the container to Autofac. |
| `ConfigureContainer<ContainerBuilder>(cb => ...)` | Add Autofac registrations. |
| `RegisterType<T>()` | Register a class Autofac will construct. |
| `.As<I>()` | Expose it as interface `I` (without this, it is only resolvable as `T`). |
| `.AsSelf()` | Expose it as its own class type too. |
| `.AsImplementedInterfaces()` | Expose it as **every** interface it implements. |
| `RegisterInstance(obj)` | Use an object you already created. |
| `Register(c => ...)` | Lambda factory; `c.Resolve<T>()` gets other services. |
| `RegisterGeneric(typeof(X<>))` | Open generic registration. |
| `container.BeginLifetimeScope()` | Create a child scope (console apps, background work). |
| `scope.Resolve<T>()` | Autofac's `GetRequiredService<T>()`. |

### 🏢 Where It's Used in Real Projects

**Background job scope with a tag**, so everything inside one job shares a unit of work:

```csharp
cb.RegisterType<JobUnitOfWork>().As<IUnitOfWork>().InstancePerMatchingLifetimeScope("job");

public class JobRunner(ILifetimeScope root)
{
    public async Task RunAsync()
    {
        await using var jobScope = root.BeginLifetimeScope("job");    // tagged scope
        var uow = jobScope.Resolve<IUnitOfWork>();
        await uow.CommitAsync();
    }
}
// Output (log): Job unit of work committed
```

### 🔑 Key Takeaway

Install `Autofac.Extensions.DependencyInjection`, call `UseServiceProviderFactory(new AutofacServiceProviderFactory())`, put Autofac registrations in `ConfigureContainer<ContainerBuilder>`. Your classes and `builder.Services` registrations keep working.

**Memory hook:** "**Factory to plug in, ConfigureContainer to fill in.**" And remember: Autofac's default lifetime is **transient**.

---

## 3. Autofac Modules, Assembly Scanning and Decorators

### 🧭 In a Nutshell

| Feature | What it is |
|---|---|
| ⭐ **Module** | A class (inherits `Autofac.Module`) that groups related registrations, like "everything for Billing". |
| ⭐ **Assembly scanning** | Register many types by a **rule** (name, base type, namespace) instead of one by one. |
| ⭐ **Decorator** | A class that wraps another implementation of the same interface to add behaviour (caching, logging, retries). |
| **Property injection** | Fill public settable properties (`PropertiesAutowired()`). |
| **Named / keyed services** | Several implementations of one interface by name or key, resolved via `IIndex<K, T>`. |
| **Relationship types** | Autofac understands `Lazy<T>`, `Func<T>`, `Func<X, T>`, `Owned<T>`, `IEnumerable<T>` with **no extra registration**. |

### 🎯 Why Do We Need It?

These features keep **large** codebases tidy and open for extension:
- Modules give each feature a **single place** for its wiring.
- Scanning means **new classes are registered automatically** by convention, so nobody forgets.
- Decorators add **cross-cutting behaviour** (caching, logging) without editing business classes.
- `Owned<T>` and `Func<T>` let a singleton create and dispose short-lived objects safely, a neat answer to the [captive dependency problem](02-Service-Lifetimes-and-Captive-Dependency.md).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a coffee order.** The base service is **plain coffee**. A **decorator** is a **sleeve** or **lid** you add around the same cup: it is still "a coffee" to the customer (same interface), with something extra. You can stack several (milk, then sugar, then a lid), and the barista never changes how coffee is brewed.

**Real project view:** a product catalog uses `SqlProductRepository`, wrapped by `CachingProductRepository`, wrapped by `LoggingProductRepository`. Controllers ask for `IProductRepository` and get the whole chain. When the team needs metrics, they add one more decorator; no business code changes.

### 💻 Code Examples

**Simplest example: a module.**

```csharp
public class BillingModule : Autofac.Module
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.RegisterType<InvoiceService>().As<IInvoiceService>().InstancePerLifetimeScope();
        builder.RegisterType<TaxCalculator>().As<ITaxCalculator>().SingleInstance();
    }
}

builder.Host.ConfigureContainer<ContainerBuilder>(cb =>
{
    cb.RegisterModule<BillingModule>();                                 // one module
    // or: cb.RegisterAssemblyModules(typeof(BillingModule).Assembly);  // every module in an assembly
});
```

**Assembly scanning by convention:**

```csharp
cb.RegisterAssemblyTypes(typeof(Program).Assembly)
  .Where(t => t.Name.EndsWith("Repository"))      // rule: class name ends with Repository
  .AsImplementedInterfaces()                      // CustomerRepository -> ICustomerRepository
  .InstancePerLifetimeScope();

cb.RegisterAssemblyTypes(typeof(Program).Assembly)
  .AssignableTo<IValidator>()                     // rule: implements IValidator
  .As<IValidator>();                              // inject as IEnumerable<IValidator>
```

**Decorators, step by step.**

```csharp
public interface IProductRepository { Product? Get(int id); }

public class SqlProductRepository : IProductRepository
{
    public Product? Get(int id) { Console.WriteLine($"SQL query for {id}"); return new Product(id, "Book"); }
}

public class CachingProductRepository(IProductRepository inner, IMemoryCache cache) : IProductRepository
{
    public Product? Get(int id) =>
        cache.GetOrCreate($"product:{id}", _ => inner.Get(id));        // calls SQL only on a cache miss
}

public class LoggingProductRepository(IProductRepository inner, ILogger<LoggingProductRepository> log) : IProductRepository
{
    public Product? Get(int id) { log.LogInformation("Get product {Id}", id); return inner.Get(id); }
}

public record Product(int Id, string Name);

builder.Services.AddMemoryCache();
builder.Host.ConfigureContainer<ContainerBuilder>(cb =>
{
    cb.RegisterType<SqlProductRepository>().As<IProductRepository>().InstancePerLifetimeScope();
    cb.RegisterDecorator<CachingProductRepository, IProductRepository>();   // wraps SQL
    cb.RegisterDecorator<LoggingProductRepository, IProductRepository>();   // wraps Caching
});

// Resolving IProductRepository returns: Logging -> Caching -> Sql
// repo.Get(1); repo.Get(1);
// Output:
// info: Get product 1
// SQL query for 1
// info: Get product 1          (second call: served from cache, no SQL line)
```

1. The **base** registration is `SqlProductRepository` as `IProductRepository`.
2. Each `RegisterDecorator` wraps the previous result. **Order matters**: the last registered decorator is the **outermost**.
3. Each decorator receives the "inner" `IProductRepository` through its constructor, so it doesn't know or care what is inside.
4. Consumers just inject `IProductRepository`.

**Property injection:**

```csharp
public class ReportService
{
    public IAuditLog? Audit { get; set; }   // filled by Autofac if registered

    public void Run() => Audit?.Write("Report created");
}

cb.RegisterType<ConsoleAuditLog>().As<IAuditLog>().SingleInstance();
cb.RegisterType<ReportService>().AsSelf().PropertiesAutowired();   // fill settable properties
// scope.Resolve<ReportService>().Run() -> Output: AUDIT: Report created
```

For controllers, properties are only filled if controllers are created by the container: call `builder.Services.AddControllers().AddControllersAsServices()` and register them with `PropertiesAutowired()`.

**Keyed services and `IIndex<K, T>`:**

```csharp
cb.RegisterType<EmailNotifier>().Keyed<INotifier>("email");
cb.RegisterType<SmsNotifier>().Keyed<INotifier>("sms");

public class AlertService(IIndex<string, INotifier> notifiers)   // a dictionary of keyed services
{
    public void Alert(string channel, string msg) => notifiers[channel].Send(msg);
}
// Alert("sms", "Server down") -> Output: SMS: Server down
```

**Relationship types: `Lazy<T>`, `Func<T>`, `Owned<T>`.**

```csharp
public class ImportJob(Func<Owned<IImportSession>> sessionFactory)   // singleton-safe
{
    public void Run()
    {
        using var owned = sessionFactory();      // creates the session AND its own small scope
        owned.Value.Import("data.csv");
    }                                            // disposes the session and everything it created
}

public class Reporter(Lazy<IPdfRenderer> pdf)    // renderer built only if .Value is used
{
    public byte[] Export(bool asPdf) => asPdf ? pdf.Value.Render() : Array.Empty<byte>();
}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `class X : Autofac.Module` + `Load(builder)` | A group of registrations. |
| `RegisterModule<T>()` / `RegisterAssemblyModules(asm)` | Load one module / all modules in an assembly. |
| `RegisterAssemblyTypes(asm)` | Start a scan over all types in an assembly. |
| `.Where(t => ...)` / `.AssignableTo<T>()` / `.InNamespace("...")` | Filter which types the scan registers. |
| `RegisterDecorator<TDecorator, I>()` | Wrap every `I` with `TDecorator` (last registered = outermost). |
| `.PropertiesAutowired()` | Inject into public settable properties. |
| `.Keyed<I>(key)` / `.Named<I>("name")` | Register under a key or name. |
| `IIndex<K, T>` | Inject a lookup of keyed services: `index[key]`. |
| `ResolveKeyed<T>(key)` | Resolve a keyed service directly. |
| `Lazy<T>` | Create the service only on first `.Value`. |
| `Func<T>` / `Func<X, T>` | A factory you call to get a new instance (optionally passing a parameter). |
| `Owned<T>` | An instance **you** own; disposing it disposes its dependencies too. |
| `.EnableInterfaceInterceptors().InterceptedBy(typeof(X))` | AOP interception (Autofac.Extras.DynamicProxy package). |

### 🏢 Where It's Used in Real Projects

**1. CQRS handlers registered by scanning.** Every `ICommandHandler<T>` in the application assembly is registered automatically, and a logging decorator wraps all of them.

```csharp
cb.RegisterAssemblyTypes(typeof(PlaceOrderHandler).Assembly)
  .AsClosedTypesOf(typeof(ICommandHandler<>))          // PlaceOrderHandler -> ICommandHandler<PlaceOrder>
  .InstancePerLifetimeScope();

cb.RegisterGenericDecorator(typeof(LoggingCommandHandler<>), typeof(ICommandHandler<>));
// Output (log): Handling PlaceOrder ... Handled PlaceOrder in 12 ms
```

**2. Multi-tenant settings with a lambda and a scope tag**: each tenant request scope gets its own tenant-specific connection settings, resolved once per scope.

```csharp
cb.Register(c => new TenantSettings(c.Resolve<ITenantResolver>().CurrentTenantId))
  .AsSelf()
  .InstancePerLifetimeScope();
```

### 🤔 Which One Should I Use?

| Need | Built-in way | Autofac way |
|---|---|---|
| Group registrations | `AddXyzModule()` extension methods | `Module` classes |
| Register by convention | Scrutor `Scan` | `RegisterAssemblyTypes` |
| Decorators | Scrutor `Decorate` or factory lambda | `RegisterDecorator` / `RegisterGenericDecorator` |
| Several implementations by key | Keyed services (.NET 8+) | `Keyed` + `IIndex<K, T>` |
| Create short-lived objects from a singleton | `IServiceScopeFactory` | `Func<Owned<T>>` |
| Lazy creation | Register `Lazy<T>` yourself | `Lazy<T>` built in |
| Property injection | ❌ | `PropertiesAutowired()` |

### 🔑 Key Takeaway

Autofac's big wins are **modules** (organize), **scanning** (register by convention), **decorators** (add behaviour without edits) and **relationship types** (`Lazy`, `Func`, `Owned`). Use them to keep big codebases clean; don't use them to hide a design problem.

**Memory hook:** "**M-S-D**: **M**odules organize, **S**canning automates, **D**ecorators extend."

---

## Common Mistakes and Gotchas

### Why Use a Third-Party Container

- Adding Autofac to a small app "because big companies use it". It adds a dependency, a learning curve and slower startup with no benefit.
- Forgetting Scrutor exists. If you only need scanning and decorators, it is a much smaller step.
- Using a reflection-heavy container in a [Native AOT](../01-Runtime-Fundamentals/05-Native-AOT.md) app. Stick to the built-in container there.

### Setting Up Autofac in ASP.NET Core

- Forgetting the lifetime. Autofac's default is **`InstancePerDependency` (transient)**, so a `DbContext`-based repository registered without `InstancePerLifetimeScope()` gets a new context per consumer.

```csharp
// ❌ Transient by default: each consumer gets a different repository
cb.RegisterType<OrderRepository>().As<IOrderRepository>();

// ✅ One per request
cb.RegisterType<OrderRepository>().As<IOrderRepository>().InstancePerLifetimeScope();
```

- Forgetting `.As<I>()`. Without it the type is registered only as itself, so `IOrderRepository` can't be resolved.
- Using `InstancePerRequest()` in ASP.NET Core. That's for legacy ASP.NET; use `InstancePerLifetimeScope()`.
- Calling `ConfigureContainer` without `UseServiceProviderFactory`. The registrations are silently never used.

### Autofac Modules, Assembly Scanning and Decorators

- Scanning too broadly (`RegisterAssemblyTypes(asm).AsImplementedInterfaces()` with no filter) registers **everything**, including classes you didn't mean to, with the default transient lifetime.
- Getting decorator order wrong. The **last** `RegisterDecorator` call is the **outermost** wrapper. For "log, then cache, then SQL", register caching first, logging second.
- Expecting `PropertiesAutowired` on controllers without `AddControllersAsServices()`. By default MVC creates controllers itself, not through the container.
- Relying on property injection for **required** dependencies. Prefer constructor injection; use properties only for optional ones.

---

## Try It Yourself

1. **(Easy)** Plug Autofac into a new minimal API and register `IGreeter` → `Greeter` as a singleton through `ConfigureContainer`. Map `/hi` to return `greeter.Hello()`.
2. **(Medium)** Write an Autofac `Module` called `DataModule` that registers every class in the assembly whose name ends with `Repository` as its interfaces, one per request.
3. **(Medium)** Add a `TimingWeatherService` decorator around `IWeatherService` that prints how long `GetForecast()` took, first with Autofac and then with Scrutor.

### Answers

1.
```csharp
using Autofac;
using Autofac.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());
builder.Host.ConfigureContainer<ContainerBuilder>(cb =>
    cb.RegisterType<Greeter>().As<IGreeter>().SingleInstance());

var app = builder.Build();
app.MapGet("/hi", (IGreeter g) => g.Hello());
app.Run();
// GET /hi -> Output: Hello from Autofac

public interface IGreeter { string Hello(); }
public class Greeter : IGreeter { public string Hello() => "Hello from Autofac"; }
```

2.
```csharp
public class DataModule : Autofac.Module
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.RegisterAssemblyTypes(ThisAssembly)
               .Where(t => t.Name.EndsWith("Repository"))
               .AsImplementedInterfaces()
               .InstancePerLifetimeScope();
    }
}
// cb.RegisterModule<DataModule>();
```

3.
```csharp
public class TimingWeatherService(IWeatherService inner) : IWeatherService
{
    public string GetForecast()
    {
        var sw = Stopwatch.StartNew();
        var result = inner.GetForecast();
        Console.WriteLine($"GetForecast took {sw.ElapsedMilliseconds} ms");
        return result;
    }
}

// Autofac
cb.RegisterType<WeatherService>().As<IWeatherService>().InstancePerLifetimeScope();
cb.RegisterDecorator<TimingWeatherService, IWeatherService>();

// Scrutor (built-in container)
builder.Services.AddScoped<IWeatherService, WeatherService>();
builder.Services.Decorate<IWeatherService, TimingWeatherService>();
// Output: GetForecast took 42 ms
```

---

## Interview Questions

### Q1. Why would you use a third-party container instead of the built-in one? ⭐

> **Answer:** The built-in container is deliberately minimal. A third-party container like Autofac adds **assembly scanning**, **decorators**, **modules**, **property injection**, **named/keyed services with `IIndex`**, relationship types (`Lazy<T>`, `Func<T>`, `Owned<T>`), tagged lifetime scopes and **interception**. You choose it for large codebases or when migrating an app that already uses it. For small apps the built-in container is faster and simpler.

---

### Q2. How do you plug Autofac into ASP.NET Core? ⭐

> **Answer:** Add `Autofac.Extensions.DependencyInjection`, call `builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory())`, and register with `builder.Host.ConfigureContainer<ContainerBuilder>(cb => ...)`. Registrations in `builder.Services` are copied into Autofac automatically.

```csharp
builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());
builder.Host.ConfigureContainer<ContainerBuilder>(cb => cb.RegisterModule<AppModule>());
```

---

### Q3. Map Autofac lifetimes to the built-in lifetimes. ⭐

> **Answer:**

| Autofac | Built-in |
|---|---|
| `InstancePerDependency()` (default) | Transient |
| `InstancePerLifetimeScope()` | Scoped |
| `SingleInstance()` | Singleton |
| `InstancePerMatchingLifetimeScope("tag")` | No equivalent |

---

### Q4. What is an Autofac module?

> **Answer:** A class that inherits `Autofac.Module` and overrides `Load(ContainerBuilder)` to group related registrations, for example one module per feature or layer. You load it with `RegisterModule<T>()` or load all modules in an assembly with `RegisterAssemblyModules`. The built-in equivalent is an `IServiceCollection` extension method like `AddBillingModule()`.

---

### Q5. What is assembly scanning?

> **Answer:** Registering many types by a **rule** instead of one by one, such as "every class ending in `Repository`, as its interfaces, scoped". Autofac does it with `RegisterAssemblyTypes(...).Where(...).AsImplementedInterfaces()`; with the built-in container you use Scrutor's `Scan`.

---

### Q6. How do you implement the Decorator pattern with DI? ⭐

> **Answer:** The decorator implements the same interface and takes the inner implementation in its constructor. In Autofac: register the base type, then `RegisterDecorator<TDecorator, IService>()`. With Scrutor: `services.Decorate<IService, TDecorator>()`. With the plain built-in container: register the concrete inner type and a factory lambda that wraps it.

---

### Q7. Does the built-in container support decorators or scanning? What can you use instead?

> **Answer:** No. Use **Scrutor**, a small library that adds `Scan(...)` and `Decorate<,>()` to `IServiceCollection` while keeping the built-in container, or switch to Autofac if you need more.

---

### Q8. What are `Owned<T>` and `Func<T>` in Autofac?

> **Answer:** **Relationship types** Autofac understands without extra registration. `Func<T>` is a factory that gives you a new (or scope-appropriate) instance each call. `Owned<T>` gives you an instance plus its own small lifetime scope; disposing the `Owned<T>` disposes the instance and its dependencies. `Func<Owned<T>>` is a clean way for a singleton to create short-lived objects without a captive dependency.

---

### Q9. What is the default lifetime in Autofac, and why does it matter?

> **Answer:** `InstancePerDependency`, i.e. **transient**. Developers coming from other containers may expect a different default. Forgetting `InstancePerLifetimeScope()` on a `DbContext`-based repository means each consumer gets its own repository (and maybe its own context), breaking unit-of-work behaviour.

---

### Q10. Does Autofac support property injection? Should you use it?

> **Answer:** Yes, with `.PropertiesAutowired()`. Use it only for **optional** dependencies or legacy code that requires it. Constructor injection is still preferred because it makes dependencies required and visible.

---

### Q11. What are the downsides of using Autofac?

> **Answer:** An extra dependency to maintain and learn, slower resolution and startup than the built-in container, heavy reflection that doesn't fit Native AOT and trimming, and "magic" (scanning, property injection) that can hide what is registered. New team members also have to learn Autofac-specific APIs.

---

### Q12. Name some other .NET DI containers.

> **Answer:** **Lamar** (successor of StructureMap), **DryIoc** (very fast), **Simple Injector** (strict, with strong verification), and legacy ones like **Castle Windsor**, **Ninject** and **Unity**. All of them can be used in ASP.NET Core through an `IServiceProviderFactory` adapter.

---

Prev: [IServiceProvider, Scopes and Keyed Services](03-IServiceProvider-Scopes-and-Keyed-Services.md)

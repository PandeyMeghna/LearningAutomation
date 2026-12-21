# .NET and ASP.NET Core Interview Q&A

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Runtime Fundamentals](#1-runtime-fundamentals)
- [2. ASP.NET Core Basics](#2-aspnet-core-basics)
- [3. Dependency Injection](#3-dependency-injection)
- [4. Middleware and Filters](#4-middleware-and-filters)
- [5. MVC, Routing and Binding](#5-mvc-routing-and-binding)
- [6. Background Services](#6-background-services)
- [7. Performance and Caching](#7-performance-and-caching)
- [8. Legacy ASP.NET](#8-legacy-aspnet)
- [9. Scenario and Design Questions](#9-scenario-and-design-questions)
- [Common Interview Traps](#common-interview-traps)
- [Try It Yourself](#try-it-yourself)

## What Is This About?

This file collects the .NET and ASP.NET Core questions interviewers ask most, from junior "what is the CLR?" to senior "how would you design this?". Use it as a practice tool, not as reading material. Cover the answer, say your own answer **out loud** in 30 to 60 seconds, then compare. If you can't answer, follow the link at the top of the section to the full note, learn the topic, and come back. Questions marked ⭐ are must-know: expect at least half of them in any .NET interview. The **Follow-up:** lines show where interviewers usually dig deeper, so prepare those too.

This file covers:
- **Sections 1 to 8**: one section per topic folder (runtime, ASP.NET Core basics, DI, middleware and filters, MVC and binding, background services, performance and caching, legacy ASP.NET).
- **Section 9**: real-world scenario questions that mix several areas ("the API is slow, what do you do?").
- **Common Interview Traps**: wrong answers candidates often give, so you can avoid them.
- **Try It Yourself**: three mock-interview drills with model answers.

**Summary to remember:** interviewers want **short, correct, structured** answers: a one-line definition, how it works, when you would use it, and one real-project example. Every answer below follows that shape.

**Before you read this:** these questions assume you have worked through the notes in [Runtime Fundamentals](../01-Runtime-Fundamentals/README.md), [ASP.NET Core Basics](../02-ASP-NET-Core-Basics/README.md), [Dependency Injection](../03-Dependency-Injection/README.md), [Middleware and Filters](../04-Middleware-and-Filters/README.md), [MVC Routing and Binding](../05-MVC-Routing-and-Binding/README.md), [Background Services](../06-Background-Services/README.md), [Performance and Caching](../07-Performance-and-Caching/README.md) and [Legacy ASP.NET](../08-Legacy-ASP-NET/README.md).

---

## 1. Runtime Fundamentals

Notes: [CLR, IL, JIT and Managed Code](../01-Runtime-Fundamentals/01-CLR-IL-JIT-and-Managed-Code.md) · [Assemblies, DLL, EXE and GAC](../01-Runtime-Fundamentals/02-Assemblies-DLL-EXE-and-GAC.md) · [.NET Versions, Framework, Core, LTS and STS](../01-Runtime-Fundamentals/03-DotNet-Versions-Framework-Core-LTS-STS.md) · [csproj, SDK, Target Frameworks and NuGet](../01-Runtime-Fundamentals/04-csproj-SDK-Target-Frameworks-and-NuGet.md) · [Native AOT](../01-Runtime-Fundamentals/05-Native-AOT.md)

### Q1. What is the CLR and what does it do? ⭐

> **Answer:** The **Common Language Runtime** is the engine that runs .NET code. It loads assemblies, JIT-compiles IL into machine code, manages memory with the garbage collector, enforces type safety, handles exceptions and manages threads.

Follow-up: "Which of these services does Native AOT remove?" Only the JIT. The GC, type safety and exceptions are still there, compiled into the native executable.

---

### Q2. Walk me through what happens from writing C# to running it on the CPU. ⭐

> **Answer:**
> 1. Roslyn compiles C# into **IL + metadata**.
> 2. They are stored in an **assembly** (.dll).
> 3. The **host** (`dotnet`) reads `runtimeconfig.json` and starts the **CLR**.
> 4. The CLR loads the assembly and its dependencies.
> 5. The **JIT** compiles each method to machine code on its **first call**.
> 6. The CPU runs it while the CLR provides GC and exception handling.

---

### Q3. What is the difference between CTS and CLS?

> **Answer:** **CTS** (Common Type System) defines **all** the types the runtime supports. **CLS** (Common Language Specification) is the **subset** every .NET language must support. If your public API sticks to the CLS (for example no `uint` parameters), any .NET language can call it.

---

### Q4. What is managed vs unmanaged code? ⭐

> **Answer:** **Managed code** runs under the CLR, which frees memory and checks types. **Unmanaged code** (C/C++ DLLs, Win32 APIs, COM) runs directly on the OS, and its memory and handles must be released manually. You call it with **P/Invoke** (`[LibraryImport]` / `[DllImport]`) or COM Interop, and wrap handles in `IDisposable` / `SafeHandle`.

Follow-up: "Does the GC free a file handle?" No. Only `Dispose()` (via `using`) or a finalizer releases it.

---

### Q5. What is an assembly, and what is the difference between a DLL and an EXE?

> **Answer:** An **assembly** is the unit of deployment and versioning in .NET: IL + metadata + a **manifest** (name, version, references). A **DLL** is a library with no entry point. An **EXE** has an entry point (`Main`). In modern .NET, `dotnet build` of a console app produces both `MyApp.dll` (your code) and a small `MyApp.exe` launcher.

---

### Q6. What is the GAC? Does .NET Core use it?

> **Answer:** The **Global Assembly Cache** is a machine-wide folder in **.NET Framework** where strong-named assemblies are shared by all apps. **.NET Core / .NET 5+ has no GAC**: each app carries its own dependencies (via NuGet and `deps.json`), so apps can't break each other with a shared DLL update.

---

### Q7. .NET Framework vs .NET Core vs .NET 5+? ⭐

> **Answer:**

| | .NET Framework | .NET Core / .NET 5+ |
|---|---|---|
| OS | Windows only | Windows, Linux, macOS |
| Status | Maintenance only (4.8.1 is the last) | Active, new version every November |
| Deployment | Installed machine-wide | Side-by-side, self-contained or container |
| Web stack | ASP.NET (System.Web), WCF | ASP.NET Core, gRPC, minimal APIs |
| Performance | Good | Much faster (Kestrel, Span, tiered JIT) |

> ".NET 5" dropped the word "Core" to show it is the single future platform.

---

### Q8. What is the difference between LTS and STS releases?

> **Answer:** **LTS** (Long Term Support) releases are supported for **3 years** and come out in even years (.NET 8, .NET 10). **STS** (Standard Term Support) releases come out in odd years (.NET 9) and are supported for a shorter time (24 months since .NET 9, 18 months before). Production systems usually standardise on LTS.

Follow-up: "What's new in the version you use?" Prepare 3 features of your current version, for example .NET 8: keyed services, `IExceptionHandler`, Native AOT for minimal APIs.

---

### Q9. What is Native AOT and when would you use it?

> **Answer:** **Native AOT** compiles the app to a single native executable at publish time, with **no JIT**. You get very fast startup and low memory. The cost: limited reflection and dynamic code, trimming warnings, and some libraries (MVC, parts of EF Core) are not supported. Use it for serverless functions, CLI tools and small microservices built with minimal APIs.

```xml
<PublishAot>true</PublishAot>
```

---

## 2. ASP.NET Core Basics

Notes: [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) · [Hosting Models, Kestrel, IIS and Reverse Proxy](../02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) · [launchSettings, Environments and Configuration](../02-ASP-NET-Core-Basics/03-launchSettings-Environments-and-Configuration.md) · [Options Pattern](../02-ASP-NET-Core-Basics/04-Options-Pattern.md) · [Logging, ILogger and Serilog](../02-ASP-NET-Core-Basics/05-Logging-ILogger-and-Serilog.md) · [Static Files](../02-ASP-NET-Core-Basics/06-Static-Files.md)

### Q10. What happens in Program.cs of an ASP.NET Core app? ⭐

> **Answer:** Two phases. **Build phase**: `WebApplication.CreateBuilder(args)` sets up configuration, logging and the DI container, and you register services on `builder.Services`. **Run phase**: `builder.Build()` creates the app, you add middleware and map endpoints, and `app.Run()` starts Kestrel.

```csharp
var builder = WebApplication.CreateBuilder(args);   // config, logging, DI
builder.Services.AddControllers();                  // register services
var app = builder.Build();
app.UseHttpsRedirection();                          // middleware
app.MapControllers();                               // endpoints
app.Run();                                          // start the server
```

---

### Q11. What happened to Startup.cs?

> **Answer:** Before .NET 6, `Startup.cs` had `ConfigureServices` (register services) and `Configure` (build the pipeline). Since .NET 6 the **minimal hosting model** puts both in `Program.cs` with top-level statements. `Startup` still works if you call it yourself, but new templates don't use it.

---

### Q12. What is Kestrel? ⭐

> **Answer:** **Kestrel** is the cross-platform, high-performance web server built into ASP.NET Core. It listens on a port and turns HTTP requests into `HttpContext` objects for your pipeline. It can face the internet directly, but is often put behind a **reverse proxy** (IIS, Nginx, YARP, a cloud load balancer) for TLS offloading, load balancing and extra protection.

---

### Q13. In-process vs out-of-process hosting in IIS?

> **Answer:**

| | In-process (default) | Out-of-process |
|---|---|---|
| Where the app runs | Inside the IIS worker process (`w3wp.exe`) | Separate `dotnet` process |
| Server used | IIS HTTP Server (`IISHttpServer`) | Kestrel, IIS forwards requests to it |
| Speed | Faster, no extra network hop | Slower, one extra hop |
| Set by | `<AspNetCoreHostingModel>InProcess</...>` | `OutOfProcess` |

> Both use the **ASP.NET Core Module (ANCM)** in IIS.

---

### Q14. What is a reverse proxy and why use one?

> **Answer:** A server that sits in front of your app, receives client requests and forwards them to the app. It gives TLS termination, load balancing, caching, request filtering and one public port for many apps. Behind a proxy, add **Forwarded Headers middleware** so the app sees the real client IP and scheme.

Follow-up: "Why does `Request.Scheme` show http behind Nginx?" Because TLS ends at the proxy. `UseForwardedHeaders()` reads `X-Forwarded-Proto`.

---

### Q15. How does configuration work, and what is the default precedence? ⭐

> **Answer:** `IConfiguration` merges many **sources** into one key/value view. Later sources **override** earlier ones:

| Order (low to high) | Source |
|---|---|
| 1 | `appsettings.json` |
| 2 | `appsettings.{Environment}.json` |
| 3 | User secrets (Development only) |
| 4 | Environment variables |
| 5 | Command-line arguments |

```csharp
var cs = builder.Configuration.GetConnectionString("Default");
var size = builder.Configuration["Paging:PageSize"];   // ":" for nested keys
```

> In environment variables, use `__` for nesting: `Paging__PageSize=50`.

---

### Q16. What is launchSettings.json and how are environments set?

> **Answer:** `launchSettings.json` holds **local development** launch profiles (URLs, environment variables) for Visual Studio and `dotnet run`. It is **not** deployed. The environment comes from `ASPNETCORE_ENVIRONMENT` (or `DOTNET_ENVIRONMENT`) and defaults to **Production**. You check it with `app.Environment.IsDevelopment()`.

---

### Q17. IOptions vs IOptionsSnapshot vs IOptionsMonitor? ⭐

> **Answer:**

| | Lifetime | Picks up config changes? | Use when |
|---|---|---|---|
| `IOptions<T>` | Singleton | No, read once | Settings that never change |
| `IOptionsSnapshot<T>` | Scoped | Yes, once per request | Per-request fresh values in scoped/transient services |
| `IOptionsMonitor<T>` | Singleton | Yes, live, with `OnChange` | Singletons and background services |

```csharp
builder.Services.Configure<SmtpSettings>(builder.Configuration.GetSection("Smtp"));
```

Follow-up: "Can you inject `IOptionsSnapshot` into a singleton?" No, it's scoped: that is a captive dependency. Use `IOptionsMonitor`.

---

### Q18. How does logging work in ASP.NET Core? What are the log levels?

> **Answer:** You inject `ILogger<T>` and write logs; **providers** (console, debug, Serilog, Application Insights) decide where they go. Levels from lowest to highest: **Trace, Debug, Information, Warning, Error, Critical** (plus None). Configure the minimum level per category in `appsettings.json`. Always use **structured logging** with message templates.

```csharp
_logger.LogInformation("Order {OrderId} placed by {UserId}", order.Id, userId);   // ✅ structured
_logger.LogInformation($"Order {order.Id} placed");                               // ❌ string interpolation
```

Follow-up: "Why Serilog?" Rich sinks (Seq, Elastic, files), enrichers, and structured JSON output out of the box.

---

### Q19. How do you serve static files?

> **Answer:** Put files in `wwwroot` and call `app.UseStaticFiles()` (or `app.MapStaticAssets()` in .NET 9+, which adds build-time compression and fingerprinting). Place it **early** in the pipeline so files are served without running authentication or MVC. Static files are public unless you add authorization specifically.

---

## 3. Dependency Injection

Notes: [DI, IoC, DIP and Injection Types](../03-Dependency-Injection/01-DI-IoC-DIP-and-Injection-Types.md) · [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) · [IServiceProvider, Scopes and Keyed Services](../03-Dependency-Injection/03-IServiceProvider-Scopes-and-Keyed-Services.md) · [Third-Party Containers, Autofac](../03-Dependency-Injection/04-Third-Party-Containers-Autofac.md)

### Q20. What is the difference between IoC, DI and DIP? ⭐

> **Answer:**
> - **IoC** (Inversion of Control) is the **idea**: something else controls the flow or creates your objects, not your code.
> - **DIP** (Dependency Inversion Principle, the "D" in SOLID) is the **design rule**: depend on abstractions (interfaces), not concrete classes.
> - **DI** (Dependency Injection) is the **technique**: dependencies are passed in (usually through the constructor) instead of created with `new`.

---

### Q21. What are the types of injection? Which does ASP.NET Core support?

> **Answer:** **Constructor injection** (the default and recommended one: dependencies are required and visible), **method injection** (`[FromServices]` on an action parameter, or parameters of minimal API handlers and middleware `InvokeAsync`), and **property injection** (not supported by the built-in container; Autofac supports it).

---

### Q22. Explain Singleton, Scoped and Transient. ⭐

> **Answer:**

| Lifetime | One instance per... | Typical use |
|---|---|---|
| Singleton | Whole application | Caches, config wrappers, `HttpClient` factories |
| Scoped | HTTP request (scope) | `DbContext`, unit of work, current-user service |
| Transient | Every injection | Lightweight stateless helpers |

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddTransient<IEmailBuilder, EmailBuilder>();
```

Follow-up: "Is a singleton thread-safe?" Not automatically. It is shared by all requests at once, so its state must be thread-safe.

---

### Q23. What is a captive dependency? ⭐

> **Answer:** A longer-lived service holding a shorter-lived one, for example a **singleton** that takes a **scoped** `DbContext` in its constructor. The scoped object is "captured" and lives forever: stale data, thread-safety bugs, and errors on a disposed object. In Development, ASP.NET Core's **scope validation** throws at startup. Fix: inject `IServiceScopeFactory` and create a scope when needed, or change the lifetimes.

```csharp
// ❌ Singleton captures scoped DbContext
public class PriceCache(AppDbContext db) { }

// ✅ Create a scope per operation
public class PriceCache(IServiceScopeFactory f)
{
    public async Task RefreshAsync()
    {
        using var scope = f.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    }
}
```

---

### Q24. What is the rule for which lifetime can depend on which?

> **Answer:** A service may only depend on services that live **as long or longer**. Singleton → singleton only. Scoped → scoped or singleton. Transient → anything. Memory hook: "**Long can't hold short.**"

---

### Q25. What is IServiceProvider, and why is the service locator pattern discouraged?

> **Answer:** `IServiceProvider` is the built container that resolves services (`GetRequiredService<T>()`). Calling it all over your code is the **service locator** anti-pattern: dependencies become hidden, tests are harder, and errors show up at runtime instead of startup. Use it only in infrastructure code such as factories, middleware or background services that need to create scopes.

---

### Q26. What are keyed services?

> **Answer:** Since **.NET 8**, you can register several implementations of the same interface under different **keys** and pick one by key.

```csharp
builder.Services.AddKeyedSingleton<IPaymentGateway, StripeGateway>("stripe");
builder.Services.AddKeyedSingleton<IPaymentGateway, PayPalGateway>("paypal");

public class CheckoutService([FromKeyedServices("stripe")] IPaymentGateway gateway) { }
```

Follow-up: "How did you do it before .NET 8?" Inject `IEnumerable<IPaymentGateway>` and choose by a property, or write a factory.

---

### Q27. What happens if you register the same interface twice?

> **Answer:** Injecting `IService` gives the **last** registration. Injecting `IEnumerable<IService>` gives **all** of them in registration order. `TryAdd*` registers only if nothing is registered yet, which libraries use so they don't override your choice.

---

### Q28. When would you use a third-party container like Autofac?

> **Answer:** When you need features the built-in container lacks: **property injection**, assembly scanning by convention, decorators, modules, child lifetime scopes with tags. You plug it in with `builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory())`. For most apps the built-in container is enough (and .NET 8 keyed services closed one common gap).

---

## 4. Middleware and Filters

Notes: [Request Pipeline, Use, Run, Map and Ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) · [Custom Middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) · [Filters and Middleware vs Filters](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md) · [Exception Handling and 404 Pages](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md)

### Q29. What is middleware and what is the request pipeline? ⭐

> **Answer:** **Middleware** is a component that handles an HTTP request and can either pass it to the **next** middleware or stop it (short-circuit). The chain of middleware is the **request pipeline**. The request flows in through each one in order, and the response flows back out in **reverse** order.

```text
Request  -> ExceptionHandler -> HttpsRedirection -> StaticFiles -> Routing -> AuthN -> AuthZ -> Endpoint
Response <- ExceptionHandler <- HttpsRedirection <- StaticFiles <- Routing <- AuthN <- AuthZ <-
```

---

### Q30. What is the difference between Use, Run and Map? ⭐

> **Answer:**

| Method | What it does |
|---|---|
| `Use` | Adds middleware that can call `next()` to continue the pipeline |
| `Run` | Adds **terminal** middleware: never calls next, ends the pipeline |
| `Map` | **Branches** the pipeline based on the request path |
| `UseWhen` / `MapWhen` | Branch on any condition (`UseWhen` rejoins the main pipeline, `MapWhen` doesn't) |

```csharp
app.Use(async (ctx, next) => { Console.WriteLine("before"); await next(ctx); Console.WriteLine("after"); });
app.Map("/health", b => b.Run(ctx => ctx.Response.WriteAsync("OK")));
app.Run(ctx => ctx.Response.WriteAsync("Hello"));
```

---

### Q31. Why does middleware order matter? Give the recommended order. ⭐

> **Answer:** Each middleware only sees what earlier ones let through, and only catches errors from later ones. Wrong order means bugs, for example `UseAuthorization` before `UseAuthentication` means the user is never known, so everything returns 401.
>
> Recommended: **ExceptionHandler → HSTS → HttpsRedirection → StaticFiles → Routing → CORS → Authentication → Authorization → custom middleware → endpoints.**

Follow-up: "Why is the exception handler first?" So it wraps everything after it and can catch their exceptions.

---

### Q32. How do you write custom middleware?

> **Answer:** A class with a constructor taking `RequestDelegate next` and a public `InvokeAsync(HttpContext)` method, registered with `app.UseMiddleware<T>()`. Scoped services go into `InvokeAsync` parameters, **not** the constructor, because convention-based middleware is created once (singleton-like).

```csharp
public class TimingMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext ctx, ILogger<TimingMiddleware> log)
    {
        var sw = Stopwatch.StartNew();
        await next(ctx);
        log.LogInformation("{Path} took {Ms} ms", ctx.Request.Path, sw.ElapsedMilliseconds);
    }
}
app.UseMiddleware<TimingMiddleware>();
```

Follow-up: "What is `IMiddleware`?" A factory-based alternative resolved from DI per request, so it can have any lifetime and constructor-inject scoped services.

---

### Q33. What are the filter types and their order? ⭐

> **Answer:** Filters run inside MVC, around action execution:

| Order | Filter | Typical use |
|---|---|---|
| 1 | Authorization | Is the user allowed? |
| 2 | Resource | Caching, short-circuit before model binding |
| 3 | Action | Before/after the action: logging, validation |
| 4 | Exception | Turn unhandled action exceptions into responses |
| 5 | Result | Before/after the result (view or JSON) executes |

> Model binding happens between resource and action filters. Minimal APIs use **endpoint filters** (`IEndpointFilter`) instead.

---

### Q34. Middleware vs filters: when do you use which? ⭐

> **Answer:** **Middleware** runs for **every** request (static files, health checks, APIs) and only knows `HttpContext`. **Filters** run only for **MVC actions** and know MVC details: the action, its arguments, `ModelState`, the result. Use middleware for cross-cutting HTTP concerns (logging, correlation IDs, headers, global errors). Use filters when you need action context (validating arguments, auditing a specific action).

---

### Q35. How do you implement global exception handling in .NET 8+? ⭐

> **Answer:** Use `UseExceptionHandler` with an `IExceptionHandler` implementation and `ProblemDetails` so every error returns a consistent JSON body (RFC 7807/9457).

```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();

public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> log) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        log.LogError(ex, "Unhandled error");
        ctx.Response.StatusCode = StatusCodes.Status500InternalServerError;
        await ctx.Response.WriteAsJsonAsync(new ProblemDetails { Title = "Server error", Status = 500 }, ct);
        return true;   // handled
    }
}
```

Follow-up: "What about the developer exception page?" It shows stack traces and is on by default only in Development. Never show it in Production.

---

### Q36. UseStatusCodePagesWithReExecute vs UseStatusCodePagesWithRedirects?

> **Answer:**

| | ReExecute | Redirects |
|---|---|---|
| How | Re-runs the pipeline internally for the error path | Sends a **302** to the error page |
| Status code client sees | Original (404) ✅ | 302 then 200 ❌ |
| URL in browser | Unchanged | Changes to the error page |
| SEO / APIs | Correct | Misleading |

> Prefer **ReExecute** for 404 pages.

---

### Q37. Exception filter vs exception handler middleware?

> **Answer:** An **exception filter** only catches exceptions from MVC (model binding, action filters, actions), not from other middleware or result execution. The **exception handler middleware** catches exceptions from the whole pipeline. Use the middleware for global handling, and an exception filter only when you need MVC-specific handling for some controllers.

---

## 5. MVC, Routing and Binding

Notes: [MVC Pattern, Controllers and Actions](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md) · [Routing: Conventional, Attribute, Constraints](../05-MVC-Routing-and-Binding/02-Routing-Conventional-Attribute-Constraints.md) · [Model Binding: FromBody, FromQuery, FromRoute](../05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md) · [Validation: DataAnnotations and FluentValidation](../05-MVC-Routing-and-Binding/04-Validation-DataAnnotations-FluentValidation.md) · [Razor Views, Tag Helpers and View Components](../05-MVC-Routing-and-Binding/05-Razor-Views-Tag-Helpers-View-Components.md)

### Q38. Explain the MVC pattern. ⭐

> **Answer:** **Model** = data and business rules. **View** = the UI that displays the model. **Controller** = receives the request, calls the model/services, and picks a view or result. It separates concerns so UI, logic and request handling can change and be tested independently.

---

### Q39. AddMvc vs AddControllersWithViews vs AddControllers?

> **Answer:**

| Method | Registers | Use for |
|---|---|---|
| `AddControllers` | Controllers only (no views) | Web APIs |
| `AddControllersWithViews` | Controllers + Razor views | MVC web apps |
| `AddRazorPages` | Razor Pages | Page-based apps |
| `AddMvc` | All of the above | Old/mixed apps (registers more than you need) |

---

### Q40. Conventional vs attribute routing? ⭐

> **Answer:** **Conventional routing** defines URL patterns centrally, e.g. `{controller=Home}/{action=Index}/{id?}`. Good for MVC sites with uniform URLs. **Attribute routing** puts routes on controllers/actions with `[Route]`, `[HttpGet("{id}")]`. It is required for `[ApiController]` and gives full control over REST URLs.

```csharp
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");   // conventional

[ApiController, Route("api/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")] public IActionResult Get(int id) => Ok(id);         // attribute + constraint
}
```

---

### Q41. What are route constraints? Should you use them for validation?

> **Answer:** Constraints like `{id:int}`, `{slug:alpha}`, `{age:range(1,120)}` limit which URLs **match** a route. They are for **disambiguating** routes, not for input validation: a failed constraint gives a **404**, not a helpful 400. Validate input with model validation instead.

---

### Q42. Explain model binding and the [From*] attributes. ⭐

> **Answer:** **Model binding** turns request data into action parameters.

| Attribute | Reads from |
|---|---|
| `[FromRoute]` | Route values `/orders/{id}` |
| `[FromQuery]` | Query string `?page=2` |
| `[FromBody]` | Request body (JSON), **only one** per action |
| `[FromForm]` | Form fields / file uploads |
| `[FromHeader]` | Request headers |
| `[FromServices]` | DI container |

> With `[ApiController]`, sources are inferred: complex types → body, simple types → route/query, `IFormFile` → form.

Follow-up: "Why can there be only one `[FromBody]`?" The body is a forward-only stream read once by an input formatter.

---

### Q43. What does [ApiController] do?

> **Answer:** It turns on API conventions: **attribute routing required**, **automatic 400** with `ValidationProblemDetails` when `ModelState` is invalid, **binding source inference**, and ProblemDetails for error status codes.

---

### Q44. Data annotations vs FluentValidation?

> **Answer:** **Data annotations** (`[Required]`, `[StringLength]`, `[Range]`) are attributes on the model: quick and built in, but they mix rules into the model and are awkward for complex or conditional rules. **FluentValidation** puts rules in a separate validator class with a fluent API: easier to test, supports conditional and async rules. Use annotations for simple DTOs, FluentValidation for real business rules.

```csharp
public class CreateUserValidator : AbstractValidator<CreateUser>
{
    public CreateUserValidator()
    {
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Age).InclusiveBetween(18, 120).When(x => x.IsAdultAccount);
    }
}
```

Follow-up: "What is remote validation?" `[Remote]` makes the browser call a server action while the user types (e.g. "is this username taken?"). It is UX only; you must still validate on the server.

---

### Q45. Partial view vs view component vs tag helper?

> **Answer:**

| | What it is | Has its own logic? | Example |
|---|---|---|---|
| Partial view | A reusable piece of Razor markup | No, uses passed-in model | Address block |
| View component | Mini controller + view, called from a view | Yes, can call services | Shopping cart summary, menu |
| Tag helper | C# class that changes an HTML element on the server | Yes, about one element | `<a asp-action="Details">`, `<form asp-for>` |

---

## 6. Background Services

Notes: [IHostedService, BackgroundService and Worker Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) · [Scheduling with Hangfire and Quartz](../06-Background-Services/02-Scheduling-Hangfire-and-Quartz.md)

### Q46. IHostedService vs BackgroundService? ⭐

> **Answer:** `IHostedService` is the interface with `StartAsync` and `StopAsync`, called by the host at startup and shutdown. `BackgroundService` is an abstract class that implements it for you; you only override `ExecuteAsync(CancellationToken)` for a long-running loop. Use `IHostedService` for short startup/shutdown tasks, `BackgroundService` for continuous work.

```csharp
public class QueueWorker(ILogger<QueueWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            log.LogInformation("Polling queue...");
            await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);
        }
    }
}
builder.Services.AddHostedService<QueueWorker>();
```

---

### Q47. How do you use a scoped service (like DbContext) inside a BackgroundService? ⭐

> **Answer:** Hosted services are **singletons**, so you can't inject a scoped service into the constructor (captive dependency). Inject `IServiceScopeFactory` and create a **new scope per unit of work** (per message or per loop iteration).

```csharp
using var scope = scopeFactory.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

---

### Q48. What is a Worker Service?

> **Answer:** A project template (`dotnet new worker`) for a long-running app **without HTTP**: it uses the Generic Host (`Host.CreateApplicationBuilder`) with DI, config and logging, and runs one or more `BackgroundService`s. It can run as a console app, a Windows Service (`AddWindowsService`), a Linux systemd service, or a container.

---

### Q49. What happens if ExecuteAsync throws an exception?

> **Answer:** Since .NET 6 an unhandled exception **stops the whole host** by default (`BackgroundServiceExceptionBehavior.StopHost`) and logs it. So wrap each loop iteration in `try/catch`, log, and continue. Also, before .NET 10, code before the first `await` in `ExecuteAsync` runs synchronously and **blocks app startup**, so don't do long blocking work there.

---

### Q50. When would you use Hangfire or Quartz.NET instead of BackgroundService?

> **Answer:** When you need **scheduling, persistence and retries**: cron schedules, jobs that survive restarts, retry with back-off, a dashboard, and only-once execution across multiple servers. **Hangfire**: persistent fire-and-forget, delayed and recurring jobs with a web dashboard. **Quartz.NET**: a powerful scheduler with triggers, calendars and clustering. Plain `BackgroundService` is fine for simple in-process loops.

---

### Q51. How do you make a background service shut down gracefully?

> **Answer:** Pass `stoppingToken` to every async call (`Task.Delay`, DB, HTTP), check it in the loop, and finish the current item before exiting. The host waits for `HostOptions.ShutdownTimeout` (30 s by default) before forcing the stop. In Kubernetes, align this with the pod's termination grace period.

---

## 7. Performance and Caching

Notes: [In-Memory Caching with IMemoryCache](../07-Performance-and-Caching/01-In-Memory-Caching-IMemoryCache.md) · [Distributed Caching and HybridCache](../07-Performance-and-Caching/02-Distributed-Caching-and-HybridCache.md) · [Response Caching, Output Caching and Compression](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md) · [Object Pooling](../07-Performance-and-Caching/04-Object-Pooling.md) · [Diagnostics: dotnet-trace, counters, dump](../07-Performance-and-Caching/05-Diagnostics-dotnet-trace-counters-dump.md)

### Q52. IMemoryCache vs IDistributedCache? ⭐

> **Answer:**

| | IMemoryCache | IDistributedCache (Redis, SQL) |
|---|---|---|
| Where data lives | In the app's own memory | External shared store |
| Shared across servers? | No | Yes |
| Survives restart? | No | Yes |
| Stores | Any object | `byte[]` (you serialize) |
| Speed | Fastest | Network hop |

> With several instances behind a load balancer, in-memory caches go out of sync; use a distributed cache.

---

### Q53. What are absolute and sliding expiration?

> **Answer:** **Absolute** expiration removes the entry at a fixed time ("10 minutes after it was added"). **Sliding** expiration removes it if it isn't **used** for a period ("2 minutes without a read"). Combine them so a frequently read item still refreshes eventually.

```csharp
var product = await cache.GetOrCreateAsync($"product:{id}", e =>
{
    e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
    e.SlidingExpiration = TimeSpan.FromMinutes(2);
    return repo.GetAsync(id);
});
```

---

### Q54. What is HybridCache and what problem does it solve?

> **Answer:** `HybridCache` (.NET 9+, `Microsoft.Extensions.Caching.Hybrid`) combines a fast **in-memory L1** with an optional **distributed L2** behind one API. It also gives **stampede protection**: if 100 requests miss the same key at once, only one calls the database and the others wait for that result. Plus tag-based invalidation and built-in serialization.

```csharp
var p = await hybridCache.GetOrCreateAsync($"product:{id}", async ct => await repo.GetAsync(id, ct));
```

---

### Q55. Response caching vs output caching? ⭐

> **Answer:**

| | Response caching | Output caching (.NET 7+) |
|---|---|---|
| How | Sets HTTP `Cache-Control` headers; browsers/proxies cache | Server stores the response and replays it |
| Obeys client `no-cache`? | Yes, so clients can bypass it | No, the server decides |
| Invalidation | None (wait for expiry) | Tags, e.g. evict `"products"` |
| Stampede protection | No | Yes (resource locking) |

> For server-side caching of API responses, prefer **output caching**.

---

### Q56. How does response compression work and when should you not use it?

> **Answer:** `AddResponseCompression` + `UseResponseCompression` compresses responses with Brotli or Gzip when the client sends `Accept-Encoding`. Skip it when the reverse proxy or CDN already compresses (cheaper there), for already-compressed content (images, zip), and be careful with HTTPS + secrets in responses (BREACH attacks; HTTPS compression is off by default).

---

### Q57. What is object pooling and when is it useful?

> **Answer:** Reusing expensive objects instead of creating and garbage-collecting them on every request. `ArrayPool<T>.Shared` rents and returns buffers; `ObjectPool<T>` (Microsoft.Extensions.ObjectPool) pools objects like `StringBuilder`. Useful in hot paths with large or costly allocations. Always return what you rent, and reset object state before reuse.

```csharp
var buffer = ArrayPool<byte>.Shared.Rent(4096);
try { /* use buffer */ } finally { ArrayPool<byte>.Shared.Return(buffer); }
```

Follow-up: "Other pools you already use?" DB connection pooling and `IHttpClientFactory` handler pooling.

---

### Q58. Which tools do you use to diagnose a slow or crashing .NET app in production? ⭐

> **Answer:**

| Tool | Answers the question |
|---|---|
| `dotnet-counters` | "What is happening right now?" Live CPU, GC, thread pool, request rate |
| `dotnet-trace` | "Where is the time spent?" CPU sampling trace (open in PerfView / VS / speedscope) |
| `dotnet-dump` | "What is in memory?" Snapshot for leaks, deadlocks, crashes (`dumpheap -stat`) |
| `dotnet-gcdump` | Lighter heap snapshot for memory leaks |

> Start with counters, then trace or dump depending on what you see.

---

### Q59. Name some common ASP.NET Core performance best practices.

> **Answer:** Use **async all the way** (no `.Result` / `.Wait()`); use `IHttpClientFactory` instead of `new HttpClient()` per call; cache hot reads; use `AsNoTracking()` and projection for read-only EF Core queries; page large results; avoid large object allocations in hot paths; enable compression at the proxy; measure with BenchmarkDotNet and the diagnostics tools before optimizing.

---

## 8. Legacy ASP.NET

Notes: [Web API 2 and OWIN Katana](../08-Legacy-ASP-NET/01-Web-API-2-and-OWIN-Katana.md) · [HttpHandler, HttpModule and HttpContext](../08-Legacy-ASP-NET/02-HttpHandler-HttpModule-HttpContext.md) · [WCF and ASMX Web Services](../08-Legacy-ASP-NET/03-WCF-and-ASMX-Web-Services.md)

### Q60. What are HttpModules and HttpHandlers? What replaced them? ⭐

> **Answer:** In classic ASP.NET (System.Web on IIS), an **HttpModule** hooks into **every** request through pipeline events (`BeginRequest`, `AuthenticateRequest`, `EndRequest`...) for things like logging or auth. An **HttpHandler** is the **endpoint** that produces the response for a URL or extension (e.g. `.ashx`, image generation). In ASP.NET Core **both are replaced by middleware**: modules become `Use` middleware, handlers become terminal middleware or endpoints.

---

### Q61. HttpContext in ASP.NET vs ASP.NET Core?

> **Answer:** Classic ASP.NET had a static `HttpContext.Current`, available anywhere on the request thread. ASP.NET Core has **no static context**: it is passed in (middleware, `ControllerBase.HttpContext`) or injected with `IHttpContextAccessor`. This avoids hidden global state and works with async code.

---

### Q62. What is OWIN and what is Katana?

> **Answer:** **OWIN** (Open Web Interface for .NET) is a **specification** that decouples web apps from the web server (IIS) using a simple `Func<IDictionary<string, object>, Task>` interface. **Katana** is Microsoft's **implementation** of OWIN for .NET Framework (`Startup.Configuration(IAppBuilder app)`), used for self-hosting Web API 2 and SignalR. Its ideas (a middleware pipeline, `Startup`) directly shaped ASP.NET Core.

---

### Q63. How does ASP.NET Web API 2 differ from ASP.NET Core Web API?

> **Answer:** Web API 2 (.NET Framework) had **separate** controllers from MVC 5 (`ApiController` vs `Controller`), its own pipeline (message handlers, `HttpConfiguration`), and ran on IIS or OWIN self-host. ASP.NET Core **unified** MVC and Web API into one framework with one `ControllerBase`, built-in DI, middleware, Kestrel and cross-platform support.

---

### Q64. What is WCF? What do you use instead in .NET Core?

> **Answer:** **WCF** (Windows Communication Foundation) is the .NET Framework framework for SOAP services and more, configured by **ABC**: **A**ddress (where), **B**inding (how: HTTP, TCP, named pipes, security), **C**ontract (what: `[ServiceContract]`, `[OperationContract]`). WCF server is not in .NET Core. Options: **CoreWCF** (community port, easiest migration), **gRPC** (fast binary service-to-service calls), or **REST APIs**. WCF **clients** still work via `System.ServiceModel` packages.

---

### Q65. What were ASMX web services?

> **Answer:** The oldest ASP.NET way to build SOAP services: a `.asmx` file with `[WebMethod]` methods, HTTP only, little configuration. WCF replaced it. You meet ASMX only in very old systems; migrate it to REST, gRPC or CoreWCF.

---

## 9. Scenario and Design Questions

Notes: these questions mix every folder above, especially [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md), [Exception Handling and 404 Pages](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) and [Diagnostics: dotnet-trace, counters, dump](../07-Performance-and-Caching/05-Diagnostics-dotnet-trace-counters-dump.md).

### Q66. An API endpoint got slow in production. How do you investigate? ⭐

> **Answer:** Measure first, guess later:
> 1. **Confirm and scope** with logs/APM (Application Insights, OpenTelemetry): which endpoint, since when, all instances or one, did a deploy happen?
> 2. **Check dependencies**: slow SQL queries (missing index, N+1 queries), slow downstream HTTP calls.
> 3. **Check the runtime** with `dotnet-counters`: thread pool queue growing (sync-over-async), high GC, CPU.
> 4. **Profile** with `dotnet-trace` for CPU hot spots.
> 5. **Fix** (query/index, async, caching, paging) and verify with metrics.

Follow-up: "Thread pool starvation, what causes it?" Blocking calls like `.Result` or `.Wait()` on async code; each request holds a thread while waiting.

---

### Q67. Memory of the app keeps growing until the pod restarts. What could it be?

> **Answer:** Common causes: an **unbounded cache** (`IMemoryCache` without size limits or expiration, or a static `Dictionary`), **event handlers** never unsubscribed, **captive dependencies** keeping objects alive, undisposed `IDisposable` objects, or `new HttpClient()` per call (socket exhaustion). Diagnose with `dotnet-gcdump` / `dotnet-dump` twice a few minutes apart and compare which types grow.

---

### Q68. After an order is placed you must send an email without slowing the response. Design it.

> **Answer:** Don't send it inside the request. Save the order, then put an "OrderPlaced" message on a **queue** and return. A **background worker** reads the queue and sends the email with retries.
> - Small single-instance app: in-memory `Channel<T>` + `BackgroundService` (messages are lost on restart).
> - Production: a durable queue (Azure Service Bus, RabbitMQ) or Hangfire, ideally with the **outbox pattern** so the order and the message are saved in the same transaction.

```csharp
await channel.Writer.WriteAsync(new OrderPlaced(order.Id));   // in the API
await foreach (var msg in channel.Reader.ReadAllAsync(ct))    // in the BackgroundService
    await SendEmailAsync(msg);
```

---

### Q69. Your app runs on 4 instances and users see stale data after an update. What do you do?

> **Answer:** Each instance has its own `IMemoryCache`, so an update only clears the cache on one instance. Options: move to a **distributed cache** (Redis), use **HybridCache** with a shared L2 and short L1 expiry, publish **invalidation messages** (Redis pub/sub) to every instance, or shorten expiration for data that changes often.

---

### Q70. You must support Stripe and PayPal and choose per customer at runtime. How do you design it?

> **Answer:** Define `IPaymentGateway`, implement one class per provider, and register them as **keyed services** (or inject `IEnumerable<IPaymentGateway>`). A small factory picks the right one from the customer's setting. This follows the **Strategy pattern** and **Open/Closed principle**: adding a new provider means a new class plus one registration, no `if/else` changes.

```csharp
public class PaymentGatewayFactory(IServiceProvider sp)
{
    public IPaymentGateway For(string provider) => sp.GetRequiredKeyedService<IPaymentGateway>(provider);
}
```

---

### Q71. How do you return consistent errors from every API in the company?

> **Answer:** Use **ProblemDetails** everywhere: `AddProblemDetails()` + `UseExceptionHandler()` + an `IExceptionHandler` that maps known exception types (NotFound → 404, Validation → 400, Conflict → 409) and logs the rest as 500 without leaking stack traces. Add a `traceId` so support can find the log entry. Put it in a shared NuGet package so all services behave the same.

---

### Q72. How do you manage configuration and secrets across Dev, Test and Prod?

> **Answer:** Non-secret settings in `appsettings.json` + `appsettings.{Environment}.json`. Secrets **never** in source control: **user secrets** locally, **Azure Key Vault / AWS Secrets Manager** or Kubernetes secrets in deployed environments, loaded as a configuration provider or environment variables. Bind to strongly typed classes with the options pattern and `ValidateOnStart()` so a missing setting fails at startup, not at 3 a.m.

```csharp
builder.Services.AddOptions<SmtpSettings>()
    .Bind(builder.Configuration.GetSection("Smtp"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

---

### Q73. How would you migrate a .NET Framework 4.8 MVC/WCF app to .NET 8/10? ⭐

> **Answer:**
> 1. **Assess**: use the .NET Upgrade Assistant / API compatibility analyzers; list blockers (System.Web, WCF server, Web Forms, Windows-only APIs).
> 2. **Move libraries first**: retarget class libraries to `netstandard2.0` or multi-target so both old and new apps can use them.
> 3. **Migrate incrementally** with the **strangler fig** pattern: put **YARP** in front, move one route or area at a time to the new ASP.NET Core app.
> 4. **Replace legacy pieces**: HttpModules/handlers → middleware, `HttpContext.Current` → `IHttpContextAccessor`, `web.config` → `appsettings.json`, WCF → CoreWCF or gRPC, `Global.asax` → `Program.cs`.
> 5. **Test and switch** traffic gradually, then retire the old app.

Follow-up: "Big bang or incremental?" Incremental, unless the app is small: it keeps delivering features and lowers risk.

---

## Common Interview Traps

- ❌ "C# compiles to machine code." ✅ It compiles to **IL**; the JIT (or AOT at publish) makes machine code.
- ❌ "The JIT compiles the whole app at startup." ✅ It compiles **each method on its first call**.
- ❌ "The GC frees file handles and DB connections." ✅ Only `Dispose()` does, reliably.
- ❌ ".NET Core apps use the GAC." ✅ The GAC is **.NET Framework only**.
- ❌ "Scoped means one instance per thread." ✅ One per **scope**, which in ASP.NET Core is one per **HTTP request**.
- ❌ "Inject `DbContext` into a singleton or a `BackgroundService`." ✅ Captive dependency: create a scope with `IServiceScopeFactory`.
- ❌ "Transient is safest, so use it everywhere." ✅ Pick the lifetime by state and cost; transient `DbContext` per injection breaks units of work.
- ❌ "Middleware order doesn't matter." ✅ It matters a lot: authentication before authorization, exception handler first.
- ❌ "Filters and middleware are the same thing." ✅ Filters run only for MVC actions and see action context.
- ❌ "`IOptions<T>` picks up config changes." ✅ Only `IOptionsSnapshot` (per request) and `IOptionsMonitor` (live) do.
- ❌ "Response caching caches on the server." ✅ It mostly sets HTTP headers; **output caching** stores responses on the server.
- ❌ "`IMemoryCache` works fine across 5 instances." ✅ Each instance has its own copy; use a distributed or hybrid cache.
- ❌ "Use `.Result` to call async code from sync code, it's fine." ✅ It blocks threads and can cause thread pool starvation or deadlocks.
- ❌ "Route constraints are input validation." ✅ They only affect matching and return 404; validate with model validation.
- ❌ "WCF works in .NET 8." ✅ WCF **clients** do; for servers use CoreWCF or gRPC.
- ❌ Answering a scenario question with a single tool name. ✅ Give the steps: measure, find the cause, fix, verify.

---

## Try It Yourself

1. **(Easy) 60-second explanation.** Set a timer and explain out loud: "What happens when an HTTP request reaches an ASP.NET Core app?" Cover Kestrel, the middleware pipeline, routing, the endpoint and the response.
2. **(Medium) Whiteboard the pipeline.** On paper, draw a standard ASP.NET Core API pipeline in the correct order, then show where MVC filters run inside it and in what order. Mark where a global exception is caught and where a 401 comes from.
3. **(Medium) Lifetimes under pressure.** In 90 seconds, explain Singleton, Scoped and Transient, then answer the follow-up "what goes wrong if a singleton takes a `DbContext` in its constructor, and how do you fix it?" with a short code fix.

### Answers

1. **Model answer (about 60 seconds):**
   "The request arrives at **Kestrel**, the built-in web server, maybe through a reverse proxy like IIS or Nginx. Kestrel creates an **HttpContext** that holds the request and response. It then flows through the **middleware pipeline** in the order it was registered in Program.cs: the exception handler first, then HTTPS redirection, static files, **routing** which picks the endpoint, then authentication and authorization. Finally the **endpoint** runs: a minimal API handler or an MVC controller action, where model binding, validation and filters happen. The response then travels back through the middleware in reverse order, so they can add headers or log timing, and Kestrel sends it to the client."

2. **Model whiteboard:**

```text
Request
  │
  ▼
UseExceptionHandler      ← catches exceptions from everything below
UseHsts / UseHttpsRedirection
UseStaticFiles           ← may short-circuit: file served, pipeline ends
UseRouting               ← chooses the endpoint
UseCors
UseAuthentication        ← who are you? (sets HttpContext.User)
UseAuthorization         ← are you allowed? 401 / 403 come from here
Custom middleware
  │
  ▼
Endpoint (MVC)
  ├─ Authorization filters
  ├─ Resource filters
  ├─ (model binding + validation)
  ├─ Action filters  → Action method → Action filters (after)
  ├─ Exception filters (for errors in the above)
  └─ Result filters  → Result executes (JSON / view)
  │
  ▼
Response flows back up through the middleware in reverse order
```

3. **Model answer:**
   "**Singleton**: one instance for the app's lifetime, shared by all requests, so it must be thread-safe. **Scoped**: one per HTTP request, ideal for `DbContext`. **Transient**: a new instance every time it is injected, for light stateless helpers. If a singleton takes a `DbContext` in its constructor, that's a **captive dependency**: one context is shared by all requests forever. `DbContext` isn't thread-safe, its change tracker grows, and data goes stale. In Development, scope validation throws at startup. The fix is to inject `IServiceScopeFactory` and create a scope per operation."

```csharp
public class ReportService(IServiceScopeFactory scopeFactory)   // singleton
{
    public async Task<int> CountOrdersAsync()
    {
        using var scope = scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        return await db.Orders.CountAsync();
    }
}
```

---

Up: [Interview Questions](README.md)

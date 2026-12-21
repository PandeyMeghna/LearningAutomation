# Custom Middleware

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Inline Lambda Middleware](#1-inline-lambda-middleware)
- [2. Convention-Based Middleware Classes](#2-convention-based-middleware-classes)
- [3. Factory-Based Middleware with IMiddleware](#3-factory-based-middleware-with-imiddleware)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The built-in middleware (HTTPS redirection, static files, authentication...) covers common needs, but every real project has its own cross-cutting jobs: add a correlation ID, log request timing, check an API key, block a tenant that hasn't paid, add security headers. **Custom middleware** is how you plug your own step into the request pipeline. ASP.NET Core gives you three ways to write it, from a quick lambda to a reusable, testable class. Interviewers often ask you to write one on the spot and then ask how dependency injection works inside it, especially with scoped services like a `DbContext`.

This note covers:
- **Inline lambda middleware** with `app.Use`: quickest, good for small things.
- **Convention-based middleware classes**: the standard reusable form, with `InvokeAsync` and `UseMiddleware<T>()`.
- **Factory-based middleware with `IMiddleware`**: a class created by the DI container for every request, with a clear interface.
- How to package middleware as a neat `app.UseXyz()` extension method and how to test it.

**Summary to remember:** a convention-based middleware class is created **once** for the whole app, so only inject **singletons** into its constructor and take **scoped** services (like `DbContext`) as parameters of `InvokeAsync`. `IMiddleware` classes are resolved from DI **per request**, so they can take scoped services in the constructor, but they must be registered in DI.

**Before you read this:** [Request Pipeline, Use, Run, Map and Ordering](01-Request-Pipeline-Use-Run-Map-and-Ordering.md), and [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).

---

## 1. Inline Lambda Middleware

### 🧭 In a Nutshell

**Inline middleware** is a lambda (an anonymous function) passed to `app.Use(...)` in `Program.cs`. It gets the `HttpContext` and the `next` delegate, does its work and calls `next(context)` to continue.

```csharp
app.Use(async (context, next) =>
{
    // before
    await next(context);
    // after
});
```

### 🎯 Why Do We Need It?

It gives you the **fastest way** to add a small cross-cutting behaviour with no extra files or classes: a header, a quick log line, a feature switch. It's perfect for prototypes, demos and tiny rules that will never be reused elsewhere.

The downside: as soon as the logic grows, `Program.cs` becomes long and hard to read, the code can't be reused in another project, and it is hard to unit test. That's when you move to a class.

### 💻 Code Examples

**Simplest example: add security headers to every response.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();

app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["X-Frame-Options"] = "DENY";
    await next(context);
});

app.MapGet("/", () => "Hello");
app.Run();
// Output (response headers):
// X-Content-Type-Options: nosniff
// X-Frame-Options: DENY
```

Headers are set **before** `next`, so they are safe: the response hasn't started yet.

**Using services from DI inside a lambda:** use `context.RequestServices`, which is the DI scope for the current request.

```csharp
app.Use(async (context, next) =>
{
    var clock = context.RequestServices.GetRequiredService<TimeProvider>();
    context.Items["RequestStartedAt"] = clock.GetUtcNow();
    await next(context);
});
```

### 🔑 Key Takeaway

Inline middleware is great for **small, one-off** logic. When it grows past a few lines or needs dependencies, move it into a class.

**Rule of thumb:** "If it needs a name, it needs a class."

---

## 2. Convention-Based Middleware Classes

### 🧭 In a Nutshell

⭐ A **convention-based middleware** is a plain class (no interface to implement) that follows two rules the framework looks for:
1. A **public constructor** that takes a `RequestDelegate next` (plus any **singleton** dependencies).
2. A **public method** named `InvokeAsync` (or `Invoke`) that returns `Task` and whose **first parameter is `HttpContext`**. Extra parameters are resolved from DI **per request**.

You add it with `app.UseMiddleware<MyMiddleware>()`, usually hidden behind an extension method like `app.UseRequestTiming()`.

⭐ **Important:** the framework creates **one instance** of the class when the pipeline is built and reuses it for **every** request. It behaves like a singleton.

```mermaid
flowchart LR
    S["App startup"] -->|"creates ONE instance"| MW["RequestTimingMiddleware(next, logger)"]
    R1["Request 1"] -->|"InvokeAsync(ctx1, dbContext1)"| MW
    R2["Request 2"] -->|"InvokeAsync(ctx2, dbContext2)"| MW
    R3["Request 3"] -->|"InvokeAsync(ctx3, dbContext3)"| MW
```

### 🎯 Why Do We Need It?

A middleware class gives you:
1. **Reuse:** the same class can be shared across services in a NuGet package.
2. **Clean `Program.cs`:** one readable line `app.UseRequestTiming()` instead of 30 lines of lambda.
3. **Dependency injection:** constructor injection for singletons, method injection for scoped services.
4. **Testability:** you can create the class in a unit test with a fake `next` and a `DefaultHttpContext`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a toll booth on a motorway.** The booth (middleware instance) is built **once** and stays there for years. Every car (request) drives through it. The booth's fixed equipment (singleton dependencies) is installed when it's built. But the **ticket** you hand each driver (scoped service such as a `DbContext`) must be **new for every car**. If the booth gave every driver the **same** ticket, you'd have chaos. That's exactly what happens if you inject a scoped service into the middleware constructor.

**Real project view:** teams usually keep middleware in a `Middleware/` folder with an `Extensions` class:

```text
src/MyApi/
  Middleware/
    CorrelationIdMiddleware.cs
    RequestTimingMiddleware.cs
    MiddlewareExtensions.cs     // app.UseCorrelationId(), app.UseRequestTiming()
  Program.cs
```

What goes wrong if done the other way:
- **Captive dependency:** a `DbContext` injected into the constructor is captured by the one-and-only middleware instance. All requests share one `DbContext`, which isn't thread-safe: random `InvalidOperationException: A second operation was started on this context` errors and stale data. In Development, scope validation throws at startup instead. See [Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).
- **Shared mutable fields:** storing per-request data in a field (`private string _userId;`) leaks one user's data into another user's request under load.

### 💻 Code Examples

**Simplest example: a request timing middleware class.**

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;   // ILogger<T> is a singleton: safe here

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var start = Stopwatch.GetTimestamp();
        await _next(context);
        var ms = Stopwatch.GetElapsedTime(start).TotalMilliseconds;
        _logger.LogInformation("{Path} took {Ms:F1} ms", context.Request.Path, ms);
    }
}

// Program.cs
app.UseMiddleware<RequestTimingMiddleware>();
// Output (log): /api/orders took 12.4 ms
```

**With C# 12 primary constructors** the same class is shorter:

```csharp
public class RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var start = Stopwatch.GetTimestamp();
        await next(context);
        logger.LogInformation("{Path} took {Ms:F1} ms",
            context.Request.Path, Stopwatch.GetElapsedTime(start).TotalMilliseconds);
    }
}
```

**Fuller example: tenant check with a scoped service, options and an extension method.**

```csharp
public class TenantOptions
{
    public string HeaderName { get; set; } = "X-Tenant-Id";
}

public class TenantMiddleware
{
    private readonly RequestDelegate _next;
    private readonly TenantOptions _options;

    // Constructor: only singletons and plain values (created once)
    public TenantMiddleware(RequestDelegate next, IOptions<TenantOptions> options)
    {
        _next = next;
        _options = options.Value;
    }

    // InvokeAsync: scoped services go here (resolved for every request)
    public async Task InvokeAsync(HttpContext context, AppDbContext db)
    {
        var tenantId = context.Request.Headers[_options.HeaderName].FirstOrDefault();

        if (string.IsNullOrEmpty(tenantId))
        {
            context.Response.StatusCode = StatusCodes.Status400BadRequest;
            await context.Response.WriteAsync("Tenant header missing");
            return;                                           // short-circuit
        }

        var tenant = await db.Tenants.FindAsync(tenantId);
        if (tenant is null || !tenant.IsActive)
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            await context.Response.WriteAsync("Tenant inactive");
            return;
        }

        context.Items["Tenant"] = tenant;                     // share with later code
        await _next(context);
    }
}

public static class TenantMiddlewareExtensions
{
    public static IApplicationBuilder UseTenantCheck(this IApplicationBuilder app)
        => app.UseMiddleware<TenantMiddleware>();
}

// Program.cs
builder.Services.Configure<TenantOptions>(builder.Configuration.GetSection("Tenant"));
// ...
app.UseAuthentication();
app.UseTenantCheck();
app.UseAuthorization();
// GET /api/orders without header -> Output: 400 Tenant header missing
// GET /api/orders with X-Tenant-Id: acme (active) -> continues to the controller
```

Step by step:
1. At startup, `UseMiddleware<TenantMiddleware>()` uses reflection to find the constructor and `InvokeAsync`, creates **one** instance, and passes `next` and `IOptions<TenantOptions>` from DI.
2. For each request, the framework calls `InvokeAsync`, resolving `AppDbContext` from `context.RequestServices`, the request's own DI scope.
3. The middleware reads the header, checks the database and either short-circuits (400 / 403) or stores the tenant and calls `_next`.
4. When the request ends, its scope is disposed, and so is that request's `AppDbContext`.

**Passing extra arguments to the constructor:** `UseMiddleware<T>(args)` passes values that are not in DI.

```csharp
public class ApiKeyMiddleware(RequestDelegate next, string expectedKey)
{
    public async Task InvokeAsync(HttpContext ctx)
    {
        if (ctx.Request.Headers["X-Api-Key"] != expectedKey) { ctx.Response.StatusCode = 401; return; }
        await next(ctx);
    }
}

app.UseMiddleware<ApiKeyMiddleware>(builder.Configuration["ApiKey"]!);
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| Constructor `(RequestDelegate next, ...)` | Called **once**. Receives the next step plus singleton services or extra args. |
| `InvokeAsync(HttpContext ctx, ...)` | ⭐ Called **for every request**. Extra parameters are resolved from the request's DI scope. |
| `Invoke(HttpContext ctx)` | Older name; works the same way. Use `InvokeAsync` in new code. |
| `app.UseMiddleware<T>()` | Adds the class to the pipeline. Finds the constructor and `InvokeAsync` by convention. |
| `app.UseMiddleware<T>(params object[] args)` | Same, but passes extra constructor values that are not in DI. |
| `context.RequestServices` | The DI scope of the current request. What `InvokeAsync` parameters are resolved from. |
| `IApplicationBuilder` extension (`UseXyz`) | A one-line, discoverable way to add your middleware. The pattern every built-in middleware uses. |

**Lifetime trace for two parallel requests:**

| Moment | Middleware instance | `AppDbContext` |
|---|---|---|
| Startup | Instance **#1** created | none |
| Request A arrives | #1 `InvokeAsync(ctxA, dbA)` | `dbA` created in scope A |
| Request B arrives at the same time | #1 `InvokeAsync(ctxB, dbB)` | `dbB` created in scope B |
| Request A ends | #1 still alive | `dbA` disposed |
| Request B ends | #1 still alive | `dbB` disposed |

### 🏢 Where It's Used in Real Projects

**1. Correlation ID that also flows into logs:**

```csharp
public class CorrelationIdMiddleware(RequestDelegate next, ILogger<CorrelationIdMiddleware> logger)
{
    private const string Header = "X-Correlation-Id";

    public async Task InvokeAsync(HttpContext ctx)
    {
        var id = ctx.Request.Headers[Header].FirstOrDefault() ?? Guid.NewGuid().ToString("N");
        ctx.TraceIdentifier = id;
        ctx.Response.OnStarting(() => { ctx.Response.Headers[Header] = id; return Task.CompletedTask; });

        using (logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        {
            await next(ctx);   // every log line written during this request carries CorrelationId
        }
    }
}
// Output (log, structured): {"Message":"Order created","CorrelationId":"9b1d..."}
```

See [Logging](../02-ASP-NET-Core-Basics/05-Logging-ILogger-and-Serilog.md) for log scopes, and [Observability](../../09-DevOps-and-Cloud/06-Observability/README.md) for centralized tracing.

**2. Unit testing a middleware** with `DefaultHttpContext` and a fake `next`:

```csharp
[Fact]
public async Task Returns_401_when_api_key_missing()
{
    var nextCalled = false;
    var mw = new ApiKeyMiddleware(_ => { nextCalled = true; return Task.CompletedTask; }, "secret");
    var ctx = new DefaultHttpContext();

    await mw.InvokeAsync(ctx);

    Assert.Equal(401, ctx.Response.StatusCode);
    Assert.False(nextCalled);
}
// Output: Test passed
```

For full-pipeline tests use `WebApplicationFactory` or `TestServer` ([Integration Testing](../../10-Testing/02-Integration-and-E2E/README.md)).

### 🔑 Key Takeaway

A convention-based middleware is created **once**: constructor = `next` + singletons, `InvokeAsync` parameters = scoped services. Wrap it in a `UseXyz()` extension method.

**Memory hook:** "**Constructor is forever, InvokeAsync is per request.**"

---

## 3. Factory-Based Middleware with IMiddleware

### 🧭 In a Nutshell

**Factory-based middleware** implements the `IMiddleware` interface:

```csharp
public interface IMiddleware
{
    Task InvokeAsync(HttpContext context, RequestDelegate next);
}
```

Differences from convention-based middleware:
- `next` is passed to `InvokeAsync`, **not** to the constructor.
- The class must be **registered in DI** (`builder.Services.AddTransient<MyMiddleware>()` or `AddScoped`).
- ⭐ An `IMiddlewareFactory` **resolves it from the request's DI scope for every request** (and releases it afterwards). So it follows the lifetime you registered, and its constructor can take **scoped** services safely.
- It is **strongly typed**: the compiler checks the method signature, unlike the "magic name" convention.

### 🎯 Why Do We Need It?

`IMiddleware` gives you a middleware that **plays by normal DI rules**: constructor injection of any lifetime, a clear interface, and no reflection-based method lookup. That makes code reviews easier (no surprise captive dependency) and fits teams that like everything to go through DI.

The cost is small: one DI registration, and the object is resolved for every request (cheap, but not free on very hot paths).

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** convention-based middleware is a **permanent toll booth** (built once). `IMiddleware` is a **temporary traffic officer sent by the agency (DI container)** for each car: a fresh officer can carry that car's own paperwork (scoped services) from the start.

**Real project view:** teams use `IMiddleware` when the middleware needs several scoped services (`DbContext`, current-user service, unit of work), for example a middleware that wraps each request in a database transaction. They use convention-based middleware for the hot, simple, singleton-only cases (timing, headers).

### 💻 Code Examples

**Simplest example:**

```csharp
public class ServerHeaderMiddleware : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        context.Response.Headers["X-Served-By"] = Environment.MachineName;
        await next(context);
    }
}

// Program.cs
builder.Services.AddTransient<ServerHeaderMiddleware>();   // required!
// ...
app.UseMiddleware<ServerHeaderMiddleware>();
// Output (response header): X-Served-By: WEB-01
```

**Fuller example: request audit with scoped services in the constructor.**

```csharp
public class AuditMiddleware(AppDbContext db, ICurrentUser currentUser) : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        await next(context);

        if (HttpMethods.IsPost(context.Request.Method) || HttpMethods.IsDelete(context.Request.Method))
        {
            db.AuditEntries.Add(new AuditEntry
            {
                User = currentUser.Name,
                Path = context.Request.Path,
                Status = context.Response.StatusCode,
                At = DateTime.UtcNow
            });
            await db.SaveChangesAsync(context.RequestAborted);
        }
    }
}

// Program.cs
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(cs));
builder.Services.AddScoped<ICurrentUser, HttpCurrentUser>();
builder.Services.AddScoped<AuditMiddleware>();          // same scope as the request

app.UseAuthentication();
app.UseAuthorization();
app.UseMiddleware<AuditMiddleware>();
// POST /api/orders -> a row is written: alice | /api/orders | 201
```

Step by step:
1. `UseMiddleware<AuditMiddleware>()` sees the type implements `IMiddleware`, so it doesn't create it at startup.
2. For each request, `IMiddlewareFactory` asks `context.RequestServices` for an `AuditMiddleware`. DI builds it with **this request's** `AppDbContext` and `ICurrentUser`.
3. `InvokeAsync` calls `next`, then writes the audit row.
4. After the call, the factory releases the instance; the request scope disposes the `DbContext`.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IMiddleware.InvokeAsync(HttpContext, RequestDelegate)` | ⭐ The one method you implement. `next` comes in as a parameter. |
| `services.AddTransient<T>()` / `AddScoped<T>()` | Registers the middleware so the factory can create it. Forgetting this throws at the first request. |
| `IMiddlewareFactory` | The built-in service that creates (`Create`) and releases (`Release`) `IMiddleware` instances per request. You can replace it, for example with a third-party container. |
| `app.UseMiddleware<T>()` | Same call as for convention-based middleware; it detects `IMiddleware` automatically. |

### 🏢 Where It's Used in Real Projects

**1. One database transaction per write request:**

```csharp
public class TransactionMiddleware(AppDbContext db) : IMiddleware
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        if (HttpMethods.IsGet(ctx.Request.Method)) { await next(ctx); return; }

        await using var tx = await db.Database.BeginTransactionAsync();
        await next(ctx);
        if (ctx.Response.StatusCode < 400) await tx.CommitAsync();
        else await tx.RollbackAsync();
    }
}
```

**2. Mixed project:** cheap header and timing middleware stay convention-based; middleware that needs repositories uses `IMiddleware`, registered next to them:

```csharp
builder.Services.AddScoped<TenantResolutionMiddleware>();
app.UseMiddleware<RequestTimingMiddleware>();       // convention-based, singleton-like
app.UseMiddleware<TenantResolutionMiddleware>();    // IMiddleware, per request
```

### 🤔 Which One Should I Use?

| Question | Inline `app.Use` | ⭐ Convention-based class | `IMiddleware` |
|---|---|---|---|
| Lines of logic | A few | Any | Any |
| Reusable / packageable | No | Yes | Yes |
| Instance lifetime | One lambda | **One instance for the app** | **Per request** (as registered in DI) |
| Scoped services | Via `context.RequestServices` | As `InvokeAsync` parameters | In the constructor |
| Needs DI registration | No | No | **Yes** |
| Compile-time checked signature | Yes | No (method found by name) | Yes (interface) |
| Extra non-DI constructor args | Captured variables | `UseMiddleware<T>(args)` | Not supported |
| Best for | Demos, tiny rules | Most middleware, hot paths | Middleware heavy on scoped services |

```mermaid
flowchart TD
    A{"Is it a few lines, used once?"} -->|"yes"| L["Inline app.Use"]
    A -->|"no"| B{"Needs scoped services in the constructor, or you prefer strict DI?"}
    B -->|"yes"| I["IMiddleware + register in DI"]
    B -->|"no"| C["Convention-based class + UseXyz() extension"]
```

### 🔑 Key Takeaway

`IMiddleware` = interface + DI registration + created per request, so scoped services in the constructor are fine. Convention-based = created once, scoped services go in `InvokeAsync`.

**One-line comparison:** "Convention is a **singleton with method injection**; `IMiddleware` is a **DI service with constructor injection**."

---

## Common Mistakes and Gotchas

### Inline Lambda Middleware

- Growing a lambda to 50 lines in `Program.cs`. Move it to a class with an extension method.
- Resolving services from `app.Services` (the root provider) inside the lambda. Scoped services resolved there live forever. Use `context.RequestServices`.

```csharp
// ❌ Root provider: the DbContext is never disposed and is shared
var db = app.Services.GetRequiredService<AppDbContext>();

// ✅ Request scope
var db = context.RequestServices.GetRequiredService<AppDbContext>();
```

### Convention-Based Middleware Classes

- Injecting a scoped service (`DbContext`) into the constructor: captive dependency.

```csharp
// ❌ One DbContext for every request
public TenantMiddleware(RequestDelegate next, AppDbContext db) { ... }

// ✅ Resolved per request
public async Task InvokeAsync(HttpContext context, AppDbContext db) { ... }
```

- Storing per-request state in fields. The instance is shared by all concurrent requests. Use local variables or `context.Items`.
- Misspelling `InvokeAsync` or making the first parameter something other than `HttpContext`. There's no compile error; you get an `InvalidOperationException` when the pipeline is built.
- Forgetting to call `_next(context)` on the success path, so every request ends at your middleware with an empty 200.

### Factory-Based Middleware with IMiddleware

- Forgetting `builder.Services.AddTransient<MyMiddleware>()`. The app starts, then the first request fails with "No service for type ... has been registered".
- Registering it as **singleton** and injecting scoped services: same captive problem as before.
- Trying to pass extra constructor arguments with `UseMiddleware<T>(args)`. Not supported for `IMiddleware`; use the options pattern instead.

---

## Try It Yourself

1. **(Easy)** Write a convention-based middleware `ResponseTimeHeaderMiddleware` that adds an `X-Response-Time-ms` header to every response, plus an extension method `UseResponseTimeHeader()`.
2. **(Medium)** Write an `IMiddleware` called `BlockedIpMiddleware` that takes a scoped `IBlockListRepository` and returns 403 for blocked IP addresses. Show the DI registration.
3. **(Medium)** A colleague wrote the middleware below. Explain the bug and fix it.

```csharp
public class UserMiddleware(RequestDelegate next, IUserService users)   // IUserService is scoped
{
    private string? _userName;
    public async Task InvokeAsync(HttpContext ctx)
    {
        _userName = await users.GetNameAsync(ctx.User);
        ctx.Items["UserName"] = _userName;
        await next(ctx);
    }
}
```

### Answers

1.
```csharp
public class ResponseTimeHeaderMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext ctx)
    {
        var start = Stopwatch.GetTimestamp();
        ctx.Response.OnStarting(() =>
        {
            ctx.Response.Headers["X-Response-Time-ms"] =
                Stopwatch.GetElapsedTime(start).TotalMilliseconds.ToString("F0");
            return Task.CompletedTask;
        });
        await next(ctx);
    }
}

public static class ResponseTimeHeaderExtensions
{
    public static IApplicationBuilder UseResponseTimeHeader(this IApplicationBuilder app)
        => app.UseMiddleware<ResponseTimeHeaderMiddleware>();
}
// Output (response header): X-Response-Time-ms: 7
```

2.
```csharp
public class BlockedIpMiddleware(IBlockListRepository blockList) : IMiddleware
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        var ip = ctx.Connection.RemoteIpAddress?.ToString();
        if (ip is not null && await blockList.IsBlockedAsync(ip))
        {
            ctx.Response.StatusCode = StatusCodes.Status403Forbidden;
            return;
        }
        await next(ctx);
    }
}

builder.Services.AddScoped<IBlockListRepository, SqlBlockListRepository>();
builder.Services.AddScoped<BlockedIpMiddleware>();
app.UseMiddleware<BlockedIpMiddleware>();
```

3. Two bugs: (a) the scoped `IUserService` is injected into the constructor of a middleware created **once**, so it becomes a captive dependency (or fails scope validation in Development); (b) `_userName` is a field shared by all concurrent requests, so one user's name can show up in another user's request. Fix:

```csharp
public class UserMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext ctx, IUserService users)   // per request
    {
        var userName = await users.GetNameAsync(ctx.User);              // local variable
        ctx.Items["UserName"] = userName;
        await next(ctx);
    }
}
```

---

## Interview Questions

### Q1. How do you write custom middleware in ASP.NET Core? ⭐

> **Answer:** Three ways: (1) an inline lambda with `app.Use((context, next) => ...)`; (2) a **convention-based class** with a constructor taking `RequestDelegate next` and a public `InvokeAsync(HttpContext)` method, added with `app.UseMiddleware<T>()`; (3) a class implementing **`IMiddleware`**, registered in DI and added with `UseMiddleware<T>()`. Usually you also write a `UseXyz()` extension method.

---

### Q2. What is the lifetime of a convention-based middleware class? ⭐

> **Answer:** It is created **once**, when the pipeline is built, and the same instance handles every request. It is effectively a singleton. So it must be thread-safe and must not keep per-request state in fields.

---

### Q3. How do you use a scoped service like `DbContext` in middleware? ⭐

> **Answer:** In a convention-based middleware, add it as a **parameter of `InvokeAsync`**; it is resolved from the request scope for every call. Don't inject it into the constructor, which would capture one instance for the whole app. With `IMiddleware` you can inject it into the constructor, because the middleware itself is resolved per request.

---

### Q4. What is the difference between convention-based middleware and `IMiddleware`? ⭐

> **Answer:**

| | Convention-based | `IMiddleware` |
|---|---|---|
| Created | Once at startup | Per request by `IMiddlewareFactory` |
| `next` | Constructor | `InvokeAsync` parameter |
| DI registration | Not needed | Required |
| Scoped deps | `InvokeAsync` parameters | Constructor |
| Signature check | By name at runtime | Compile-time interface |

---

### Q5. Why should you write a `UseXyz()` extension method for your middleware?

> **Answer:** It hides the implementation type, makes `Program.cs` readable and discoverable through IntelliSense, and matches the style of built-in middleware (`UseCors`, `UseAuthentication`). It's also the place to validate that required services were registered.

---

### Q6. What happens if you forget to call `next` in your middleware?

> **Answer:** The pipeline is short-circuited: later middleware and the endpoint never run. If you didn't write a response either, the client gets an empty response (status 200 by default). Short-circuiting is fine on purpose (401, 403, cached response) but a bug on the normal path.

---

### Q7. How can you pass configuration values to middleware?

> **Answer:** Prefer the **options pattern**: inject `IOptions<T>` into the constructor (see [Options Pattern](../02-ASP-NET-Core-Basics/04-Options-Pattern.md)). For convention-based middleware you can also pass extra values with `app.UseMiddleware<T>(arg1, arg2)`, which fills constructor parameters not found in DI.

---

### Q8. How do you unit test middleware?

> **Answer:** Create the middleware directly, pass a fake `RequestDelegate` for `next` (one that records it was called), build a `DefaultHttpContext`, call `InvokeAsync`, then assert on `context.Response.StatusCode`, headers or `context.Items`. For end-to-end behaviour, use `WebApplicationFactory` / `TestServer`.

---

### Q9. Is middleware thread-safe? What should you watch out for?

> **Answer:** A convention-based middleware instance is shared by all concurrent requests, so any mutable field is a race condition. Keep request data in local variables, `HttpContext.Items` or scoped services. Only store immutable or thread-safe objects (loggers, options, `ConcurrentDictionary`) in fields.

---

### Q10. Can middleware read the request body and still let the controller read it?

> **Answer:** Yes, but the body is a forward-only stream by default. Call `context.Request.EnableBuffering()`, read it, then set `context.Request.Body.Position = 0` before calling `next`. Be careful with large bodies: buffering uses memory and disk.

```csharp
ctx.Request.EnableBuffering();
var body = await new StreamReader(ctx.Request.Body, leaveOpen: true).ReadToEndAsync();
ctx.Request.Body.Position = 0;
await next(ctx);
```

---

### Q11. What are some real uses of custom middleware?

> **Answer:** Correlation IDs, request/response logging, timing headers, API-key checks, tenant resolution, maintenance mode, security headers, IP block lists, and per-request transactions. Anything that must apply to many endpoints and works at the HTTP level is a middleware candidate.

---

Prev: [Request Pipeline, Use, Run, Map and Middleware Ordering](01-Request-Pipeline-Use-Run-Map-and-Ordering.md) · Next: [Filters and Middleware vs Filters](03-Filters-and-Middleware-vs-Filters.md)

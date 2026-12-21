# Exception Handling, ProblemDetails and 404 Pages

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Global Exception Handling with UseExceptionHandler](#1-global-exception-handling-with-useexceptionhandler)
- [2. IExceptionHandler](#2-iexceptionhandler)
- [3. ProblemDetails](#3-problemdetails)
- [4. Developer Exception Page](#4-developer-exception-page)
- [5. Status Code Pages, ReExecute vs Redirect](#5-status-code-pages-reexecute-vs-redirect)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Things go wrong in every real app: a database times out, a bug throws `NullReferenceException`, a user asks for a page that doesn't exist. When that happens, you want three things: the user gets a **clear, safe response** (no stack trace leaking your code), developers get **full details** in logs or on their own machine, and every error looks the **same** so clients can handle it in one way. ASP.NET Core does this with a few pieces of middleware and one standard error format. Writing `try/catch` in every action is the wrong way, and interviewers want to hear that you know the right one.

This note covers:
- **`UseExceptionHandler`**: the middleware that catches unhandled exceptions for the whole app.
- **`IExceptionHandler`** (.NET 8+): a clean, DI-friendly class to decide how each exception becomes a response.
- **ProblemDetails**: the standard JSON error format (RFC 9457) and `AddProblemDetails`.
- **The developer exception page**: the detailed error page for local development only.
- **Status code pages and 404 handling**: `UseStatusCodePages`, and `UseStatusCodePagesWithReExecute` vs `UseStatusCodePagesWithRedirects`.

**Summary to remember:** register `AddProblemDetails()` and one or more `IExceptionHandler` classes, then put `app.UseExceptionHandler()` **first** in the pipeline. The developer exception page is shown automatically in Development only. For empty 4xx/5xx responses like 404, use `UseStatusCodePagesWithReExecute` (keeps the URL and the real status code) rather than `WithRedirects` (sends a 302 and the error page returns 200).

**Before you read this:** [Request Pipeline and Ordering](01-Request-Pipeline-Use-Run-Map-and-Ordering.md), [Filters (exception filters)](03-Filters-and-Middleware-vs-Filters.md), [Environments](../02-ASP-NET-Core-Basics/03-launchSettings-Environments-and-Configuration.md), and C# exceptions ([01-CSharp/08-Exception-Handling](../../01-CSharp/08-Exception-Handling/README.md)).

---

## 1. Global Exception Handling with UseExceptionHandler

### 🧭 In a Nutshell

⭐ `app.UseExceptionHandler(...)` adds the **exception handler middleware**. It wraps the rest of the pipeline in a `try/catch`. When a later component throws an unhandled exception, it:
1. **Logs** the exception.
2. **Clears** the response (if it hasn't started yet) and sets status **500**.
3. **Re-executes** the request through an error path (for example `/error`), or runs an error lambda, or calls your `IExceptionHandler`s / ProblemDetails service.
4. Puts the exception in `IExceptionHandlerFeature` (and `IExceptionHandlerPathFeature`) so the error code can read it.

Three ways to use it:

| Form | What happens |
|---|---|
| `app.UseExceptionHandler("/error")` | Re-runs the pipeline with path `/error` (an endpoint or page you write). Classic for MVC / Razor apps. |
| `app.UseExceptionHandler(errorApp => errorApp.Run(...))` | Runs your lambda to write the response. Quick for small APIs. |
| ⭐ `app.UseExceptionHandler()` (no args) | Uses registered `IExceptionHandler`s and then the ProblemDetails service. Needs `AddProblemDetails()` or an `ExceptionHandlingPath`, otherwise startup fails. |

```mermaid
flowchart TD
    R["Request"] --> EH["UseExceptionHandler (try)"]
    EH --> P["Rest of pipeline: routing, auth, endpoint"]
    P -->|"no error"| OK["Normal response"]
    P -->|"throws"| C["catch: log, clear response, status 500"]
    C --> H{"How is it configured?"}
    H -->|"path '/error'"| RE["Re-execute pipeline at /error"]
    H -->|"lambda"| L["Run error lambda"]
    H -->|"no args"| IE["IExceptionHandler chain, then ProblemDetails"]
    RE --> OUT["Safe error response"]
    L --> OUT
    IE --> OUT
```

### 🎯 Why Do We Need It?

Global exception handling gives you:
1. **One place** for all unhandled errors: no `try/catch` copied into every action.
2. **Safe responses:** clients see a generic message, not your stack trace, connection strings or SQL.
3. **Consistent format:** every error has the same shape, so front-end and API clients handle errors once.
4. **Logging for free:** every unhandled exception is logged with the request's trace ID.

Without it, an unhandled exception gives the client an empty 500 (in production) with no details, the same error is handled differently in each controller, and some errors are never logged.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a safety net under a trapeze act.** Performers (your endpoints) try hard not to fall, and handle small slips themselves (`try/catch` for **expected** cases). If they do fall, the net (exception handler) catches them, so the audience sees a controlled landing instead of a disaster. The net must be **under the whole stage** (first in the pipeline), not under one corner.

**Real project view:** in a typical API, `Program.cs` has `AddProblemDetails()`, one `IExceptionHandler` that maps domain exceptions to status codes, and `app.UseExceptionHandler()` as the **first** middleware. In MVC apps, `UseExceptionHandler("/Home/Error")` shows a friendly error view. Logs go to a central store ([Observability](../../09-DevOps-and-Cloud/06-Observability/README.md)), and the response includes a `traceId` that support staff can search for.

What goes wrong if done the other way:
- **Stack traces in production:** using the developer exception page outside Development leaks code paths and secrets.
- **Swallowed errors:** a `catch (Exception) { return Ok(); }` in actions hides real failures and breaks monitoring.
- **Handler too late in the pipeline:** errors from middleware above it are not caught.

### 💻 Code Examples

**Simplest example: an error lambda.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new { error = "Something went wrong." });
    });
});

app.MapGet("/boom", () => { throw new InvalidOperationException("DB is down"); });

app.Run();
// GET /boom (Production)
// Output: 500 { "error": "Something went wrong." }
// Output (log): fail: Microsoft.AspNetCore.Diagnostics.ExceptionHandlerMiddleware
//               An unhandled exception has occurred... InvalidOperationException: DB is down
```

**MVC-style: re-execute to an error endpoint and read the exception.**

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/error");
}

app.Map("/error", (HttpContext http) =>
{
    var feature = http.Features.Get<IExceptionHandlerPathFeature>();
    // feature.Error = the exception, feature.Path = the original path
    return Results.Problem(
        title: "An unexpected error occurred.",
        statusCode: StatusCodes.Status500InternalServerError,
        extensions: new Dictionary<string, object?> { ["path"] = feature?.Path });
}).ExcludeFromDescription();     // keep it out of OpenAPI docs
// GET /orders/5 that throws
// Output: 500 { "title": "An unexpected error occurred.", "status": 500, "path": "/orders/5" }
```

Step by step:
1. The exception bubbles up to the exception handler middleware.
2. It logs the error, clears the response and changes `Request.Path` to `/error`.
3. It runs the pipeline **again** from that point, so routing finds the `/error` endpoint.
4. The endpoint reads `IExceptionHandlerPathFeature` and returns a ProblemDetails response.
5. Status stays 500 (the middleware set it before re-executing).

> Use `app.Map("/error", ...)` (all HTTP methods) for the error endpoint, not `MapGet`. If the failing request was a POST, the re-executed request is also a POST and a GET-only endpoint would not match.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseExceptionHandler(string path)` | Re-executes the request at `path` when an exception happens. |
| `UseExceptionHandler(Action<IApplicationBuilder>)` | Runs your own mini-pipeline (lambda) for errors. |
| `UseExceptionHandler()` | ⭐ Uses `IExceptionHandler`s and `IProblemDetailsService`. |
| `UseExceptionHandler(new ExceptionHandlerOptions { ... })` | Full options: `ExceptionHandlingPath`, `StatusCodeSelector` (.NET 9+: map exception type → status), `CreateScopeForErrors`. |
| `IExceptionHandlerFeature.Error` | The exception that was thrown. |
| `IExceptionHandlerPathFeature.Path` | The original request path. |
| `HttpContext.TraceIdentifier` / `Activity.Current?.Id` | IDs to correlate the response with logs. |

**Note:** if the response **has already started** (some of the body was sent), the middleware can't replace it. It logs the error and rethrows, and the connection is aborted.

### 🏢 Where It's Used in Real Projects

**Mapping exception types to status codes with `StatusCodeSelector` (.NET 9+):**

```csharp
builder.Services.AddProblemDetails();
// ...
app.UseExceptionHandler(new ExceptionHandlerOptions
{
    StatusCodeSelector = ex => ex switch
    {
        KeyNotFoundException      => StatusCodes.Status404NotFound,
        UnauthorizedAccessException => StatusCodes.Status403Forbidden,
        _                         => StatusCodes.Status500InternalServerError
    }
});
// GET /orders/99 throws KeyNotFoundException
// Output: 404 { "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5", "title": "Not Found", "status": 404 }
```

### 🔑 Key Takeaway

`UseExceptionHandler` is the app-wide `try/catch`. Put it **first**, keep error details out of the response, and let it log.

**Memory hook:** "**First in, last line of defence.**"

---

## 2. IExceptionHandler

### 🧭 In a Nutshell

⭐ `IExceptionHandler` (added in .NET 8) is an interface for a class that **tries to handle** an exception caught by the exception handler middleware:

```csharp
public interface IExceptionHandler
{
    ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken cancellationToken);
}
```

- Return **`true`**: "I handled it, I wrote the response." The chain stops.
- Return **`false`**: "Not mine." The next handler is tried, and if none handles it, the default behaviour runs (ProblemDetails or error path).
- Register with `builder.Services.AddExceptionHandler<MyHandler>()`. Handlers are **singletons** and run **in registration order**.
- You still need `app.UseExceptionHandler()` in the pipeline: `IExceptionHandler` plugs into that middleware.

```mermaid
flowchart LR
    EX["Exception caught by UseExceptionHandler"] --> H1["ValidationExceptionHandler"]
    H1 -->|"true: handled"| DONE["Response sent"]
    H1 -->|"false"| H2["NotFoundExceptionHandler"]
    H2 -->|"true"| DONE
    H2 -->|"false"| H3["GlobalExceptionHandler (catch-all)"]
    H3 -->|"true"| DONE
    H3 -->|"false"| DEF["Default: ProblemDetails service or error path"]
```

### 🎯 Why Do We Need It?

`IExceptionHandler` gives you **clean, testable, DI-friendly** error handling:
1. Each exception type can have its own small handler class (single responsibility).
2. Handlers can use injected services (logger, `IProblemDetailsService`, configuration).
3. Easy to unit test: call `TryHandleAsync` with a `DefaultHttpContext`.

Before .NET 8, teams wrote a **custom exception middleware** with one big `try/catch` and a `switch` on exception types. That works, but `IExceptionHandler` is the built-in, standard way, works with ProblemDetails, and keeps the logging and response-clearing logic of the official middleware.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hospital triage desk.** The exception handler middleware is the **emergency entrance** that receives every patient. The `IExceptionHandler`s are **specialists** asked in order: "Is this a broken bone? (validation) No. Is this an allergy? (not found) No. General doctor (catch-all) takes it."

**Real project view:** a clean-architecture API typically has:
- `ValidationExceptionHandler` (FluentValidation's `ValidationException` → 400 with field errors),
- `DomainExceptionHandler` (`NotFoundException` → 404, `ConflictException` → 409),
- `GlobalExceptionHandler` (anything else → 500, generic message).

What goes wrong otherwise:
- **Returning `true` without writing a response:** the client gets an empty 500 or 200.
- **Forgetting `UseExceptionHandler()`:** handlers are registered but never called.
- **Leaking `exception.Message`** in the catch-all handler: messages often contain internal details.

### 💻 Code Examples

**Simplest example: one catch-all handler.**

```csharp
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception,
                                                CancellationToken cancellationToken)
    {
        logger.LogError(exception, "Unhandled exception for {Path}", httpContext.Request.Path);

        httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;
        await httpContext.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = 500,
            Title = "Server error",
            Detail = "An unexpected error occurred. Please try again later."
        }, cancellationToken);

        return true;     // handled: stop here
    }
}

// Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
// Output: 500 { "title": "Server error", "status": 500, "detail": "An unexpected error occurred..." }
```

**Fuller example: a chain of handlers using `IProblemDetailsService`.**

```csharp
public sealed class NotFoundExceptionHandler(IProblemDetailsService problemDetails) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        if (ex is not NotFoundException nf) return false;          // not mine: next handler

        ctx.Response.StatusCode = StatusCodes.Status404NotFound;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = ctx,
            Exception = ex,
            ProblemDetails = { Title = "Resource not found", Detail = nf.Message }
        });
    }
}

public sealed class ValidationExceptionHandler(IProblemDetailsService problemDetails) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        if (ex is not FluentValidation.ValidationException ve) return false;

        ctx.Response.StatusCode = StatusCodes.Status400BadRequest;
        var errors = ve.Errors.GroupBy(e => e.PropertyName)
                              .ToDictionary(g => g.Key, g => g.Select(e => e.ErrorMessage).ToArray());

        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = ctx,
            Exception = ex,
            ProblemDetails = new HttpValidationProblemDetails(errors) { Title = "Validation failed" }
        });
    }
}

// Program.cs: ORDER MATTERS, specific first, catch-all last
builder.Services.AddExceptionHandler<ValidationExceptionHandler>();
builder.Services.AddExceptionHandler<NotFoundExceptionHandler>();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
// ...
app.UseExceptionHandler();

// GET /api/orders/42 -> service throws NotFoundException("Order 42 was not found")
// Output: 404 application/problem+json
// { "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
//   "title": "Resource not found", "status": 404, "detail": "Order 42 was not found",
//   "traceId": "00-4bf9...-01" }
```

Step by step for the 404 case:
1. The action throws `NotFoundException`. The exception handler middleware catches it, clears the response and sets 500.
2. It calls handlers in registration order. `ValidationExceptionHandler` returns `false`.
3. `NotFoundExceptionHandler` matches, sets 404 and writes ProblemDetails through `IProblemDetailsService` (which adds `type` and `traceId`). Returns `true`.
4. `GlobalExceptionHandler` is never called.

> **Logging note:** the middleware logs unhandled exceptions. Since .NET 10, when an `IExceptionHandler` returns `true`, that built-in error log is **suppressed by default** (you can change this with `ExceptionHandlerOptions.SuppressDiagnosticsCallback`), so log inside your handler for exceptions you want recorded.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `TryHandleAsync(ctx, ex, ct)` | ⭐ Your handler logic. Return `true` if you wrote the response. |
| `services.AddExceptionHandler<T>()` | Registers a handler (singleton). Call order = execution order. |
| `app.UseExceptionHandler()` | The middleware that calls the handlers. Required. |
| `IProblemDetailsService.TryWriteAsync(ctx)` | Writes a ProblemDetails response using the app's ProblemDetails settings. |
| `ProblemDetailsContext` | Holds `HttpContext`, `ProblemDetails`, optional `Exception` for the writer. |

**Real-life comparison:** returning `false` is a specialist saying "not my area, next please"; returning `true` is "I've treated this patient, they can go home".

### 🏢 Where It's Used in Real Projects

**Unit testing a handler:**

```csharp
[Fact]
public async Task NotFound_returns_404()
{
    var pds = new FakeProblemDetailsService();               // records what was written
    var handler = new NotFoundExceptionHandler(pds);
    var ctx = new DefaultHttpContext();

    var handled = await handler.TryHandleAsync(ctx, new NotFoundException("x"), default);

    Assert.True(handled);
    Assert.Equal(404, ctx.Response.StatusCode);
}
// Output: Test passed
```

### 🤔 Which One Should I Use?

| Approach | Use it when |
|---|---|
| ⭐ `IExceptionHandler` + `UseExceptionHandler()` | .NET 8+ apps: the recommended default |
| `UseExceptionHandler("/error")` | MVC / Razor apps that show an error **page** |
| Custom `try/catch` middleware | Older apps (before .NET 8) or very special needs |
| Exception filter | Errors from a specific controller only (see [Filters](03-Filters-and-Middleware-vs-Filters.md)) |
| `try/catch` in code | **Expected** errors you can recover from (retry, fallback), not as a global net |

### 🔑 Key Takeaway

`IExceptionHandler` = a chain of small, injectable handlers inside `UseExceptionHandler`. `true` = handled, `false` = pass to the next. Register specific handlers first, catch-all last.

**Memory hook:** "**Try** to handle: **true** = done, **false** = next."

---

## 3. ProblemDetails

### 🧭 In a Nutshell

⭐ **ProblemDetails** is a **standard JSON format for HTTP API errors**, defined by **RFC 9457** (which replaced RFC 7807). Content type: `application/problem+json`.

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "Order 42 was not found.",
  "instance": "/api/orders/42",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

| Field | Meaning |
|---|---|
| `type` | A URI that identifies the kind of error (documentation link). |
| `title` | Short, human-readable summary; same for every error of that type. |
| `status` | The HTTP status code. |
| `detail` | Explanation for **this** occurrence. |
| `instance` | URI of this specific occurrence (often the request path). |
| extensions | Any extra fields, e.g. `traceId`, `errors` (validation). |

In ASP.NET Core:
- `builder.Services.AddProblemDetails()` registers `IProblemDetailsService`. After that, the **exception handler**, **status code pages** and **developer exception page** (for non-HTML clients) produce ProblemDetails responses automatically.
- `[ApiController]` returns **`ValidationProblemDetails`** (with an `errors` dictionary) automatically for invalid models.
- `Results.Problem()` / `TypedResults.Problem()` (minimal APIs) and `Problem()` / `ValidationProblem()` (controllers) create them yourself.

### 🎯 Why Do We Need It?

ProblemDetails gives you **one error contract for every API**: front-end apps, mobile clients and other services parse errors the same way, whatever team or service produced them. Tools and libraries (API gateways, client generators, OpenAPI) understand it.

Without a standard, each team invents its own: `{ "error": "..." }`, `{ "message": "...", "code": 12 }`, plain text. Clients need special parsing for every service, and errors from the framework (400 validation, 404 routing) look different from your own.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a standard incident report form.** Every department fills in the same fields: type of incident, short title, severity, description, location. Anyone reading it knows where to look, whichever department wrote it.

**Real project view:** in a microservices system, all services use ProblemDetails with a `traceId` extension. The front end shows `title` to users and sends `traceId` with support tickets; the operations team searches that ID in the log system. A `type` URL may point to the API's error documentation.

### 💻 Code Examples

**Simplest example: returning a problem from a minimal API.**

```csharp
app.MapGet("/api/orders/{id:int}", (int id) =>
    id == 42
        ? Results.Ok(new { id, total = 99.5 })
        : Results.Problem(statusCode: 404, title: "Order not found", detail: $"Order {id} does not exist."));
// GET /api/orders/7
// Output: 404 application/problem+json
// { "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5", "title": "Order not found",
//   "status": 404, "detail": "Order 7 does not exist." }
```

**From a controller:**

```csharp
[ApiController, Route("api/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get(int id)
        => id == 42 ? Ok(new { id }) : Problem(statusCode: 404, title: "Order not found");

    [HttpPost]
    public IActionResult Create(CreateOrderDto dto)   // invalid dto -> automatic 400 ValidationProblemDetails
        => Created($"/api/orders/1", dto);
}
// POST /api/orders { "quantity": 0 }
// Output: 400 { "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
//               "title": "One or more validation errors occurred.", "status": 400,
//               "errors": { "Quantity": ["The field Quantity must be between 1 and 100."] },
//               "traceId": "00-..." }
```

**Customising every ProblemDetails in one place:**

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Instance = $"{ctx.HttpContext.Request.Method} {ctx.HttpContext.Request.Path}";
        ctx.ProblemDetails.Extensions["traceId"] =
            System.Diagnostics.Activity.Current?.Id ?? ctx.HttpContext.TraceIdentifier;
        ctx.ProblemDetails.Extensions["service"] = "orders-api";
    };
});
// Every error now contains: "instance": "GET /api/orders/7", "traceId": "...", "service": "orders-api"
```

Step by step:
1. `AddProblemDetails` registers `IProblemDetailsService` and a JSON writer.
2. Whenever the framework or your code writes ProblemDetails through that service (exception handler, status code pages, `Results.Problem` in minimal APIs, `Problem()` in controllers), `CustomizeProblemDetails` runs first.
3. You add fields once, and they appear in every error.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `services.AddProblemDetails(...)` | ⭐ Turns on ProblemDetails for built-in error middleware; lets you customise every error. |
| `ProblemDetails` class | `Type`, `Title`, `Status`, `Detail`, `Instance`, `Extensions` dictionary. |
| `ValidationProblemDetails` / `HttpValidationProblemDetails` | ProblemDetails plus an `Errors` dictionary (field → messages). |
| `Results.Problem(...)` / `TypedResults.Problem(...)` | Minimal API helper to return a ProblemDetails response. |
| `Results.ValidationProblem(errors)` | Minimal API 400 with field errors. |
| `ControllerBase.Problem(...)` / `ValidationProblem(...)` | Controller helpers for the same. |
| `IProblemDetailsService.TryWriteAsync(ctx)` | Writes ProblemDetails yourself (in middleware, handlers). |
| `CustomizeProblemDetails` | Callback that runs for every ProblemDetails written by the service. |

### 🏢 Where It's Used in Real Projects

**Business rule violation with a custom `type` and extension:**

```csharp
return TypedResults.Problem(
    type: "https://api.example.com/errors/insufficient-stock",
    title: "Insufficient stock",
    statusCode: StatusCodes.Status409Conflict,
    detail: "Only 3 units of product 17 are available.",
    extensions: new Dictionary<string, object?> { ["available"] = 3, ["productId"] = 17 });
// Output: 409 { "type": "https://api.example.com/errors/insufficient-stock", "title": "Insufficient stock",
//               "status": 409, "detail": "Only 3 units...", "available": 3, "productId": 17 }
```

See [Building APIs](../../03-Web-API/02-Building-APIs/README.md) for API error design in general.

### 🔑 Key Takeaway

ProblemDetails (RFC 9457) = the standard error body: `type`, `title`, `status`, `detail`, `instance` + extensions. Call `AddProblemDetails()` and the framework uses it everywhere.

**Memory hook:** "**T**ype, **T**itle, **S**tatus, **D**etail, **I**nstance" → "**T**wo **T**igers **S**ometimes **D**rink **I**ced tea."

---

## 4. Developer Exception Page

### 🧭 In a Nutshell

The **developer exception page** is a detailed HTML page shown when an unhandled exception happens **during development**. It shows the exception type and message, the **stack trace** with source lines, the query string, cookies, headers and routing information.

- ⭐ Since .NET 6, `WebApplication` **adds it automatically** at the start of the pipeline when the environment is **Development** (`ASPNETCORE_ENVIRONMENT=Development`). You don't need to call `app.UseDeveloperExceptionPage()`.
- If the client doesn't accept HTML (an API client sending `Accept: application/json`), it returns plain text, or ProblemDetails JSON with the exception details when `AddProblemDetails()` is registered.
- ⭐ **Never** enable it in production: it leaks internal details attackers can use.

### 🎯 Why Do We Need It?

It gives developers **instant, complete information** about a crash without opening log files: which line threw, the full call stack and the request that caused it. That makes local debugging much faster. The production exception handler does the opposite (hides details), so the two are used together, switched by environment.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** a car's **mechanic diagnostic screen** vs the **dashboard warning light**. The mechanic in the garage (developer) sees every sensor value and error code. The driver on the road (end user) just sees "check engine". You'd never show the mechanic screen to passengers.

**Real project view:** the standard pattern:

```csharp
if (app.Environment.IsDevelopment())
{
    // developer exception page is already on (automatic)
    app.MapOpenApi();
}
else
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}
```

What goes wrong if done the other way:
- Calling `UseDeveloperExceptionPage()` unconditionally, or setting `ASPNETCORE_ENVIRONMENT=Development` on a production server: anyone who triggers an error sees stack traces, file paths, maybe connection strings in exception messages. A real security finding in audits.

### 💻 Code Examples

**Simplest example: see it in Development.**

```csharp
var builder = WebApplication.CreateBuilder(args);   // environment read from ASPNETCORE_ENVIRONMENT
var app = builder.Build();

app.MapGet("/crash", () => { int[] a = []; return a[1]; });
app.Run();
// ASPNETCORE_ENVIRONMENT=Development, browser GET /crash
// Output: HTML page "An unhandled exception occurred while processing the request.
//         IndexOutOfRangeException: Index was outside the bounds of the array."
//         + Stack, Query, Cookies, Headers, Routing tabs
// ASPNETCORE_ENVIRONMENT=Production: empty 500 response (no handler configured)
```

**Explicitly enabling it** (only needed in special setups, for example a custom host or a `Staging-Local` environment):

```csharp
if (app.Environment.IsDevelopment() || app.Environment.IsEnvironment("Local"))
{
    app.UseDeveloperExceptionPage();
}
```

**API client in Development with ProblemDetails registered:**

```csharp
builder.Services.AddProblemDetails();
// curl -H "Accept: application/json" https://localhost:5001/crash
// Output: 500 application/problem+json
// { "type": "...", "title": "System.IndexOutOfRangeException", "status": 500,
//   "detail": "Index was outside the bounds of the array.", "exception": { "details": "...stack trace..." } }
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `app.UseDeveloperExceptionPage()` | Adds the detailed error page. Automatic in Development with `WebApplication`. |
| `app.Environment.IsDevelopment()` | `true` when `ASPNETCORE_ENVIRONMENT` (or `DOTNET_ENVIRONMENT`) is `Development`. |
| `DeveloperExceptionPageOptions.SourceCodeLineCount` | How many source lines to show around the error. |
| `builder.Services.AddDatabaseDeveloperPageExceptionFilter()` | EF Core add-on: shows "apply migrations" help on database errors in development. |

### 🔑 Key Takeaway

The developer exception page = full details, **Development only**, on automatically. Production uses `UseExceptionHandler`.

**Rule of thumb:** "Details for **developers**, apologies for **users**."

---

## 5. Status Code Pages, ReExecute vs Redirect

### 🧭 In a Nutshell

Not every error is an exception. Often the pipeline finishes normally with a **4xx or 5xx status and an empty body**: routing found no endpoint (404), authorization denied (401/403), an action returned `NotFound()`. **Status code pages middleware** adds a body for those responses.

| Method | What the client experiences |
|---|---|
| `UseStatusCodePages()` | Same URL, same status, a **plain-text** body like `Status Code: 404; Not Found` (or ProblemDetails if `AddProblemDetails()` is registered). |
| `UseStatusCodePages("text/html", "<h1>Error {0}</h1>")` / lambda | Same URL, same status, your own format string or lambda. |
| ⭐ `UseStatusCodePagesWithReExecute("/error/{0}")` | **Same URL, same status code**. The server re-runs the pipeline at `/error/404` **internally** and returns that body. |
| ⭐ `UseStatusCodePagesWithRedirects("/error/{0}")` | Server returns **302 Found** to `/error/404`; the browser makes a **second request**; the URL in the address bar changes, and the error page is returned with **200 OK**. |

`{0}` is replaced with the status code.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    Note over B,S: UseStatusCodePagesWithReExecute
    B->>S: GET /products/999
    S->>S: endpoint returns 404 (empty body)
    S->>S: re-execute pipeline at /error/404
    S-->>B: 404 + friendly error page (URL still /products/999)
    Note over B,S: UseStatusCodePagesWithRedirects
    B->>S: GET /products/999
    S-->>B: 302 Location: /error/404
    B->>S: GET /error/404
    S-->>B: 200 OK + friendly error page (URL is now /error/404)
```

The middleware only acts when the status is **400–599**, the response **has not started** and has **no body**.

### 🎯 Why Do We Need It?

Status code pages give users a **friendly, branded page** (or a consistent ProblemDetails body for APIs) instead of a blank browser error, for every 404 and other status-only error, without writing code in every action.

Choosing **ReExecute** keeps the **correct status code** and the original URL, which matters for:
- **SEO:** search engines must see 404 for missing pages. A redirect that ends in 200 makes missing pages look like real ones ("soft 404"), which hurts rankings.
- **API clients and monitoring:** a 302 → 200 chain hides the error from health checks and dashboards.
- **User experience:** the user can fix a typo in the URL they typed.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: asking for a book the library doesn't have.**
- **ReExecute:** the librarian **brings the "Sorry, we don't have it" leaflet to your desk**. You stay where you are, and the leaflet says clearly "not found".
- **Redirect:** the librarian says "**go to the help desk on floor 3**". You walk there (second request), and the help desk greets you with "Welcome!" (200 OK). You've lost where you were, and the record says your visit was fine.

**Real project view:** MVC and Razor Pages sites use `UseStatusCodePagesWithReExecute("/Error/{0}")` with an `ErrorController` that shows a different view for 404 and 500. Pure JSON APIs use `AddProblemDetails()` + `UseStatusCodePages()`, so a 404 from routing returns ProblemDetails instead of an empty body. `WithRedirects` is used only when you really want the client to move to another URL (for example a static error page hosted elsewhere).

### 💻 Code Examples

**Simplest example: plain status code pages.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.UseStatusCodePages();
app.MapGet("/", () => "Home");
app.Run();
// GET /missing
// Output: 404 text/plain: Status Code: 404; Not Found
```

**MVC site with ReExecute and an error controller:**

```csharp
// Program.cs
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error/500");
}
app.UseStatusCodePagesWithReExecute("/Error/{0}");
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");

// ErrorController.cs
[Route("Error")]
public class ErrorController : Controller
{
    [Route("{statusCode:int}")]
    public IActionResult Index(int statusCode)
    {
        var feature = HttpContext.Features.Get<IStatusCodeReExecuteFeature>();
        ViewBag.OriginalPath = feature?.OriginalPath;              // e.g. "/products/999"

        return statusCode switch
        {
            404 => View("NotFound"),
            403 => View("Forbidden"),
            _   => View("Error")
        };
    }
}
// GET /products/999 (no such product -> action returns NotFound())
// Output: 404, URL stays /products/999, body = NotFound.cshtml "Sorry, /products/999 doesn't exist."
```

Step by step:
1. The request runs normally; the action returns `NotFound()`, so the status is 404 with no body.
2. On the way back out, the status code pages middleware sees 404 + empty body + not started.
3. It saves the original path and query in `IStatusCodeReExecuteFeature`, changes the path to `/Error/404` and **re-runs** the pipeline.
4. `ErrorController.Index(404)` renders the `NotFound` view. The middleware keeps status **404**.
5. The browser receives one response: status 404 with the friendly page, URL unchanged.

**The redirect version, for comparison:**

```csharp
app.UseStatusCodePagesWithRedirects("/Error/{0}");
// GET /products/999
// Output: 302 Location: /Error/404
// then GET /Error/404 -> 200 OK (URL in browser: /Error/404)
```

**Turning status code pages off for one request** (for example an API action that wants an empty 404):

```csharp
[HttpGet("{id}"), SkipStatusCodePages]
public IActionResult Get(int id) => NotFound();

// or in code:
var feature = HttpContext.Features.Get<IStatusCodePagesFeature>();
if (feature is not null) feature.Enabled = false;
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseStatusCodePages()` | Adds a simple body (text or ProblemDetails) to empty 4xx/5xx responses. |
| `UseStatusCodePages(contentType, format)` | Same, with your own format string; `{0}` = status code. |
| `UseStatusCodePages(Func<StatusCodeContext, Task>)` | Same, with your own lambda. |
| ⭐ `UseStatusCodePagesWithReExecute(path, queryFormat?)` | Re-runs the pipeline at `path` internally. Keeps URL and status code. |
| ⭐ `UseStatusCodePagesWithRedirects(location)` | Sends a 302 redirect to `location`. URL changes; error page returns 200 unless it sets a status itself. |
| `IStatusCodeReExecuteFeature` | In the error endpoint: `OriginalPath`, `OriginalQueryString`, `OriginalStatusCode`. |
| `IStatusCodePagesFeature.Enabled` | Set `false` to skip status code pages for this request. |
| `[SkipStatusCodePages]` | Attribute that does the same for an endpoint. |

### 🏢 Where It's Used in Real Projects

**JSON API: every empty error becomes ProblemDetails.**

```csharp
builder.Services.AddProblemDetails();
var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();       // uses IProblemDetailsService when registered
app.MapControllers();
// GET /api/unknown-route
// Output: 404 application/problem+json
// { "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5", "title": "Not Found", "status": 404 }
```

### 🤔 Which One Should I Use?

| | `UseStatusCodePages` | ⭐ `WithReExecute` | `WithRedirects` |
|---|---|---|---|
| Requests | 1 | 1 (re-executed on the server) | 2 (302 then GET) |
| Status code the client sees | Original (404) | Original (404) | 302, then 200 |
| URL in browser | Unchanged | Unchanged | Changes to the error URL |
| SEO friendly | Yes | ✅ Yes | ❌ No (soft 404) |
| Body | Simple text / ProblemDetails | Your full error page / endpoint | Your full error page |
| Best for | JSON APIs | MVC / Razor sites | Error page on another site / static host |

```mermaid
flowchart TD
    A{"What kind of app?"} -->|"JSON API"| P["AddProblemDetails + UseStatusCodePages"]
    A -->|"Website with views"| B{"Must the client end up on a different URL?"}
    B -->|"no (normal case)"| RE["UseStatusCodePagesWithReExecute"]
    B -->|"yes, external error page"| RD["UseStatusCodePagesWithRedirects"]
```

### 🔑 Key Takeaway

Status code pages fill in **empty error responses**. **ReExecute** = one request, real status code, same URL (use this). **Redirects** = 302 + second request that returns 200 (avoid for 404s).

**Memory hook:** "**Re-Execute Respects** the status; **Redirect Rewrites** it to 200."

---

## Common Mistakes and Gotchas

### Global Exception Handling with UseExceptionHandler

- Putting `UseExceptionHandler` after other middleware: their errors are not caught. Put it **first**.
- Using `MapGet("/error", ...)` as the error endpoint: failed POST/PUT requests are re-executed with the same method and don't match. Use `Map` or `[Route]` without an HTTP-method attribute.
- Error endpoint protected by `[Authorize]` or a fallback policy: an anonymous user's error becomes a 401 instead. Make the error endpoint `[AllowAnonymous]`.
- Wrapping every action in `try/catch (Exception)` "just in case". Catch only exceptions you can handle; let the global handler do the rest.

### IExceptionHandler

- Registering handlers but forgetting `app.UseExceptionHandler()`.
- Wrong registration order: a catch-all registered first handles everything, so specific handlers never run.

```csharp
// ❌ Global catch-all first: NotFoundExceptionHandler is never reached
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddExceptionHandler<NotFoundExceptionHandler>();

// ✅ Specific first, catch-all last
builder.Services.AddExceptionHandler<NotFoundExceptionHandler>();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
```

- Injecting scoped services (like `DbContext`) into a handler's constructor. Handlers are **singletons**; use `httpContext.RequestServices` if you really need a scoped service.
- Returning `true` without writing a response.

### ProblemDetails

- Calling `UseExceptionHandler()` with no arguments and no `AddProblemDetails()`: startup fails with an `InvalidOperationException` asking for an `ExceptionHandlingPath` or ProblemDetails registration.
- Putting `exception.ToString()` or `exception.Message` in `detail` in production. Keep internal details in logs.
- Inventing a different error format next to ProblemDetails, so clients see two shapes.

### Developer Exception Page

- Enabling it in production (or deploying with `ASPNETCORE_ENVIRONMENT=Development`). Security risk.
- Thinking "no error page shows up in production, so errors aren't happening". Check logs; configure `UseExceptionHandler`.

### Status Code Pages, ReExecute vs Redirect

- Using `WithRedirects` for 404s on a public site: soft 404s hurt SEO, and monitoring sees 200.
- Expecting status code pages to change a response that already has a body (for example `NotFound("message")`). They only act on **empty** bodies.
- Error page path that itself returns 404 (typo in the route), so the user gets a blank 404 again. Test `/Error/404` directly.
- Forgetting that the error endpoint is re-executed through the **whole** pipeline, including auth middleware.

---

## Try It Yourself

1. **(Easy)** Create a minimal API with `AddProblemDetails()`, `UseExceptionHandler()` and an endpoint that throws. Call it with `curl` and check the content type and body.
2. **(Medium)** Write an `IExceptionHandler` that turns `TimeoutException` into a 503 with ProblemDetails title "Service temporarily unavailable", and leaves other exceptions for the next handler.
3. **(Medium)** In an MVC app, set up 404 pages with `UseStatusCodePagesWithReExecute` and show the original path on the page. Then switch to `WithRedirects` and note in the browser dev tools how the status codes and URL change.

### Answers

1.
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();
var app = builder.Build();
app.UseExceptionHandler();
app.MapGet("/fail", () => { throw new Exception("boom"); });
app.Run();
// Run with ASPNETCORE_ENVIRONMENT=Production
// curl -i https://localhost:5001/fail
// Output: HTTP/1.1 500, Content-Type: application/problem+json
// { "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
//   "title": "An error occurred while processing your request.", "status": 500, "traceId": "00-..." }
```

2.
```csharp
public sealed class TimeoutExceptionHandler(IProblemDetailsService pds) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        if (ex is not TimeoutException) return false;

        ctx.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        return await pds.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = ctx,
            Exception = ex,
            ProblemDetails = { Title = "Service temporarily unavailable" }
        });
    }
}

builder.Services.AddExceptionHandler<TimeoutExceptionHandler>();
builder.Services.AddProblemDetails();
// Output: 503 { "title": "Service temporarily unavailable", "status": 503, ... }
```

3.
```csharp
app.UseStatusCodePagesWithReExecute("/Error/{0}");

[Route("Error/{code:int}")]
public IActionResult Error(int code)
{
    var f = HttpContext.Features.Get<IStatusCodeReExecuteFeature>();
    return Content($"Error {code}. Nothing found at {f?.OriginalPath}");
}
// ReExecute: GET /abc -> 404, URL /abc, "Error 404. Nothing found at /abc"
// Redirects: GET /abc -> 302 -> GET /Error/404 -> 200, URL /Error/404 (and OriginalPath is null)
```

---

## Interview Questions

### Q1. How do you implement global exception handling in ASP.NET Core? ⭐

> **Answer:** Put `app.UseExceptionHandler()` first in the pipeline. In .NET 8+, register `AddProblemDetails()` and one or more `IExceptionHandler` classes with `AddExceptionHandler<T>()`; they decide how each exception becomes a response. For MVC sites, `UseExceptionHandler("/Error")` re-executes to an error page. Don't wrap every action in `try/catch`.

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
var app = builder.Build();
app.UseExceptionHandler();
```

---

### Q2. What is `IExceptionHandler` and how does it work? ⭐

> **Answer:** A .NET 8+ interface with `ValueTask<bool> TryHandleAsync(HttpContext, Exception, CancellationToken)`. The exception handler middleware calls registered handlers in order; the first one that returns `true` has handled the exception and written the response. If all return `false`, the default (ProblemDetails or error path) runs. Handlers are singletons.

---

### Q3. What is ProblemDetails? ⭐

> **Answer:** A standard JSON format for HTTP API errors defined by RFC 9457 (formerly RFC 7807), with `type`, `title`, `status`, `detail`, `instance` and custom extensions, served as `application/problem+json`. ASP.NET Core supports it with `AddProblemDetails()`, `Results.Problem()`, `ControllerBase.Problem()` and automatic `ValidationProblemDetails` for `[ApiController]`.

---

### Q4. What is the difference between `UseStatusCodePagesWithReExecute` and `UseStatusCodePagesWithRedirects`? ⭐

> **Answer:**

| | ReExecute | Redirects |
|---|---|---|
| Mechanism | Re-runs the pipeline internally | Sends 302 to the client |
| Requests | 1 | 2 |
| Final status code | Original (e.g. 404) | 200 from the error page |
| URL | Unchanged | Changes to the error URL |
| SEO | Correct | Soft 404 (bad) |

---

### Q5. What is the developer exception page and when should you use it? ⭐

> **Answer:** A detailed error page with the exception, stack trace, query, cookies, headers and routing data. It is for **Development only**, and `WebApplication` enables it automatically in that environment. In production use `UseExceptionHandler`, because the details would leak internal information.

---

### Q6. What is the difference between `UseExceptionHandler` and status code pages?

> **Answer:** `UseExceptionHandler` reacts to **thrown exceptions**. Status code pages react to responses that finished **without an exception** but with a 400–599 status and an **empty body** (for example a 404 from routing or `NotFound()`). Most apps use both.

---

### Q7. Exception filter or `IExceptionHandler`: which one and why?

> **Answer:** `IExceptionHandler` (with `UseExceptionHandler`) for global handling, because it catches exceptions from the whole pipeline: middleware, MVC, minimal APIs, and result serialization. Exception filters only see exceptions from the MVC action pipeline, so use them only for controller-specific mapping.

---

### Q8. How do you handle exceptions before .NET 8 (without `IExceptionHandler`)?

> **Answer:** Either `UseExceptionHandler("/error")` or a lambda reading `IExceptionHandlerFeature`, or a custom middleware with `try { await next(ctx); } catch (Exception ex) { ... }` that maps exception types to status codes and writes a JSON body. It must be registered first in the pipeline.

```csharp
public class ErrorMiddleware(RequestDelegate next, ILogger<ErrorMiddleware> log)
{
    public async Task InvokeAsync(HttpContext ctx)
    {
        try { await next(ctx); }
        catch (Exception ex)
        {
            log.LogError(ex, "Unhandled");
            ctx.Response.StatusCode = 500;
            await ctx.Response.WriteAsJsonAsync(new { title = "Server error" });
        }
    }
}
```

---

### Q9. How do you add a `traceId` to every error response?

> **Answer:** Use `AddProblemDetails(o => o.CustomizeProblemDetails = ctx => ctx.ProblemDetails.Extensions["traceId"] = Activity.Current?.Id ?? ctx.HttpContext.TraceIdentifier)`. The default ProblemDetails writer already adds a `traceId` in recent versions, but customising makes the format explicit. Support teams use it to find the matching log entries.

---

### Q10. Why does `UseExceptionHandler()` with no arguments throw at startup?

> **Answer:** With no path and no lambda, the middleware needs some way to write the response. It requires `AddProblemDetails()` (an `IProblemDetailsService`) or an `ExceptionHandlingPath` in options. Otherwise it throws an `InvalidOperationException` when the pipeline is built.

---

### Q11. What happens if an exception occurs after the response has started?

> **Answer:** The exception handler can't change the status code or body because headers and part of the body are already sent. It logs the error and rethrows; the server aborts the connection, so the client sees a broken or incomplete response. To reduce the risk, buffer or validate data before you start writing large responses.

---

### Q12. How do you show different pages for 404 and 500 in an MVC app?

> **Answer:** Use `UseExceptionHandler("/Error/500")` for exceptions and `UseStatusCodePagesWithReExecute("/Error/{0}")` for status codes, then an `ErrorController` action that takes the code and returns a view per code. Read `IStatusCodeReExecuteFeature.OriginalPath` to show the URL the user asked for.

---

### Q13. Should you return the exception message to the client?

> **Answer:** Not in production for unexpected exceptions. Messages can expose table names, file paths, or connection details. Return a generic `title`/`detail` and a `traceId`; log the full exception. For **expected** domain exceptions (written by you, with safe messages), returning the message in `detail` is fine.

---

Prev: [Filters and Middleware vs Filters](03-Filters-and-Middleware-vs-Filters.md)

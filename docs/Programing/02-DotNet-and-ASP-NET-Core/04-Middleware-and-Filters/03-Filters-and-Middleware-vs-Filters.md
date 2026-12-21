# Filters and Middleware vs Filters

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Filters and the Filter Pipeline](#1-filters-and-the-filter-pipeline)
- [2. Authorization and Resource Filters](#2-authorization-and-resource-filters)
- [3. Action Filters](#3-action-filters)
- [4. Exception and Result Filters](#4-exception-and-result-filters)
- [5. Registering Filters, Scope, Order and DI](#5-registering-filters-scope-order-and-di)
- [6. Middleware vs Filters](#6-middleware-vs-filters)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Middleware sees every HTTP request, but it knows very little about MVC: it doesn't know which controller action will run, what the bound model looks like, or what `IActionResult` the action returned. Some cross-cutting jobs need exactly that information: "validate the model before every action", "log the action arguments", "turn a `NotFoundException` from this controller into a 404", "add a header to every result of this controller". **Filters** are the MVC way to run code **around a controller action**, with full access to the action context. Interviewers ask about the five filter types, the order they run in, and when to choose a filter over middleware.

This note covers:
- **The filter pipeline**: where filters run (inside MVC, after routing) and in which order.
- **The five filter types**: authorization, resource, action, exception and result filters, each with an example.
- **Registering filters**: global, controller and action scope, the `Order` property, and filters that need DI (`ServiceFilter`, `TypeFilter`).
- **Middleware vs filters**: what each can see, and how to choose. Also **endpoint filters**, the minimal API equivalent.

**Summary to remember:** filters run **only for MVC/Razor Pages actions**, after the endpoint is chosen. Order: **Authorization → Resource → (model binding) → Action → (action runs) → Exception (if it throws) → Result**. Use **middleware** for anything about raw HTTP for all requests; use **filters** when you need action-level details like arguments, `ModelState` or the result.

**Before you read this:** [Request Pipeline and Ordering](01-Request-Pipeline-Use-Run-Map-and-Ordering.md), [Custom Middleware](02-Custom-Middleware.md), and [MVC Pattern, Controllers and Actions](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md).

---

## 1. Filters and the Filter Pipeline

### 🧭 In a Nutshell

- ⭐ A **filter** is a class that runs code **before and/or after** a specific stage of an MVC action's processing.
- Filters live in the **filter pipeline** (also called the action invocation pipeline), which runs **inside** the endpoint middleware, after routing has picked a controller action.
- There are **five** filter types, each attached to a stage:

| Filter type | Interface (sync / async) | Runs | Typical job |
|---|---|---|---|
| ⭐ **Authorization** | `IAuthorizationFilter` / `IAsyncAuthorizationFilter` | First of all | Decide if the user may call the action |
| **Resource** | `IResourceFilter` / `IAsyncResourceFilter` | After authorization, **before model binding**, and at the very end | Caching, short-circuit before binding |
| ⭐ **Action** | `IActionFilter` / `IAsyncActionFilter` | Just before and after the **action method** | Validate or change arguments, log |
| ⭐ **Exception** | `IExceptionFilter` / `IAsyncExceptionFilter` | When the action (or earlier filters) **throws** | Turn exceptions into responses |
| **Result** | `IResultFilter` / `IAsyncResultFilter` | Just before and after the **result executes** | Change headers, wrap responses |

```mermaid
flowchart TD
    MW["Middleware pipeline (routing, auth middleware...)"] --> EP["Endpoint middleware runs MVC"]
    EP --> AF["1. Authorization filters"]
    AF -->|"allowed"| RF1["2. Resource filters (before)"]
    RF1 --> MB["Model binding + validation"]
    MB --> AC1["3. Action filters (before)"]
    AC1 --> ACT["Action method runs"]
    ACT --> AC2["3. Action filters (after)"]
    ACT -.->|"throws"| EX["4. Exception filters"]
    AC2 --> RS1["5. Result filters (before)"]
    RS1 --> RES["Result executes (JSON / view written)"]
    RES --> RS2["5. Result filters (after)"]
    RS2 --> RF2["2. Resource filters (after)"]
    AF -.->|"denied: short-circuit"| OUT["401 / 403 response"]
```

### 🎯 Why Do We Need It?

Filters give you **cross-cutting logic with MVC context**:
1. **Access to action details:** controller, action name, bound arguments, `ModelState`, the `IActionResult`. Middleware can't see these.
2. **Targeted scope:** apply a filter to one action, one controller, or the whole app, with a simple attribute.
3. **Less duplication:** checks like "if (!ModelState.IsValid) return BadRequest" or "log arguments" move out of every action into one class.

Without filters, every action repeats the same 5–10 lines for validation, logging and error mapping. Changing that behaviour means editing every controller.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant kitchen.** Middleware is the **front door and the host**: they see every guest but don't know what's being cooked. Filters are the **kitchen staff around one dish**:
- **Authorization filter:** "Is this guest allowed to order from the VIP menu?"
- **Resource filter:** "We already have this dish ready under the heat lamp" (cache), so skip cooking.
- **Action filter:** the sous-chef checks the ingredients before cooking and tastes after.
- **Exception filter:** if the dish burns, a chef decides what to tell the guest.
- **Result filter:** the waiter adds the garnish just before the plate goes out.

**Real project view:** most API projects use one or two **global** filters (a validation filter, maybe an exception filter) plus a few attribute filters (`[ResponseCache]`, `[Authorize]`, a custom `[AuditLog]`). Note that `[ApiController]` already adds automatic 400 responses for invalid models, so you often don't need your own validation filter (see [Validation](../05-MVC-Routing-and-Binding/04-Validation-DataAnnotations-FluentValidation.md)).

### 💻 Code Examples

**Simplest example: an action filter that logs before and after.**

```csharp
public class LogActionFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
        => Console.WriteLine($"Before {context.ActionDescriptor.DisplayName}");

    public void OnActionExecuted(ActionExecutedContext context)
        => Console.WriteLine($"After  {context.ActionDescriptor.DisplayName}");
}

// Program.cs: apply to every action
builder.Services.AddControllers(o => o.Filters.Add<LogActionFilter>());
// GET /api/products
// Output:
// Before ProductsController.Get (MyApi)
// After  ProductsController.Get (MyApi)
```

**Seeing the full order with one filter of each type** (all registered globally):

```text
// Output for GET /api/products/1:
// Authorization: OnAuthorization
// Resource:      OnResourceExecuting
// (model binding happens here)
// Action:        OnActionExecuting
// >>> action method runs
// Action:        OnActionExecuted
// Result:        OnResultExecuting
// >>> result (JSON) is written
// Result:        OnResultExecuted
// Resource:      OnResourceExecuted
```

### 📋 Methods Explained

| Context class | What it gives you (plain words) |
|---|---|
| `FilterContext` (base) | `HttpContext`, `ActionDescriptor` (which action), `RouteData`, `ModelState`, `Filters`. |
| `AuthorizationFilterContext` | Set `Result` to short-circuit (for example `new ForbidResult()`). |
| `ResourceExecutingContext` / `ResourceExecutedContext` | Set `Result` before binding to skip everything; `ValueProviderFactories` to change binding sources. |
| `ActionExecutingContext` | `ActionArguments` (bound parameters), `Controller`, set `Result` to skip the action. |
| `ActionExecutedContext` | `Result` returned by the action, `Exception`, `ExceptionHandled`, `Canceled`. |
| `ExceptionContext` | `Exception`, set `Result` and/or `ExceptionHandled = true`. |
| `ResultExecutingContext` / `ResultExecutedContext` | `Result` about to run; `Cancel = true` to stop; after: `Canceled`, `Exception`. |

### 🔑 Key Takeaway

Filters run **inside MVC**, around one action, in the order **Authorization → Resource → Action → Exception → Result** (with Resource also closing at the end).

**Memory hook:** "**A R**eally **A**wesome **E**xample **R**uns" → **A**uthorization, **R**esource, **A**ction, **E**xception, **R**esult.

---

## 2. Authorization and Resource Filters

### 🧭 In a Nutshell

- **Authorization filters** run **first** in the filter pipeline. They decide whether the current user may run the action. If not, they set `context.Result` (401/403) and nothing else runs. The built-in `AuthorizeFilter` is what `[Authorize]` maps to in MVC.
- **Resource filters** run right after authorization and **wrap almost everything**: their "before" code runs before model binding, and their "after" code runs after the result has been written. They can **short-circuit before model binding**, which makes them good for caching and for turning off binding (for example for large file uploads).

### 🎯 Why Do We Need It?

**Authorization filters** give you a hook to reject a request **before any work** on the action is done, using MVC information like the action's attributes. **Resource filters** let you skip the **expensive part** (model binding, action, result) entirely, for example by returning a cached response, and they see the final outcome at the end.

> ⭐ In modern ASP.NET Core, prefer **authorization policies** (`[Authorize(Policy = "...")]` with `IAuthorizationHandler`) over writing custom authorization filters. With endpoint routing, the **authorization middleware** checks `[Authorize]` metadata, and policies work for MVC, minimal APIs and SignalR alike. See [Authentication and Authorization](../../08-Security/01-Authentication-and-Authorization/README.md).

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the **authorization filter** is the bouncer at the VIP room door. The **resource filter** is the manager who stands at the door both ways: on the way in, "we have this ready already, here you go" (cache hit); on the way out, "let me note what you got" (store in cache).

**Real project view:**
- Custom authorization filters appear for unusual rules like "the API key in the header must match the one for this route", often in older code. New code uses policies.
- Resource filters are rare but useful: a simple per-action cache, a "feature flag off → 404" check, or disabling form value binding for streaming uploads.

### 💻 Code Examples

**Simplest example: an API-key authorization filter as an attribute.**

```csharp
public class ApiKeyAuthorizeAttribute : Attribute, IAuthorizationFilter
{
    public void OnAuthorization(AuthorizationFilterContext context)
    {
        var config = context.HttpContext.RequestServices.GetRequiredService<IConfiguration>();
        var key = context.HttpContext.Request.Headers["X-Api-Key"].FirstOrDefault();

        if (key != config["ApiKey"])
            context.Result = new UnauthorizedResult();     // short-circuit: action never runs
    }
}

[ApiController, Route("api/reports")]
[ApiKeyAuthorize]
public class ReportsController : ControllerBase
{
    [HttpGet] public string Get() => "secret report";
}
// GET /api/reports without key -> Output: 401
// GET /api/reports with key    -> Output: secret report
```

**Resource filter: a tiny in-memory cache that skips binding and the action.**

```csharp
public class SimpleCacheResourceFilter(IMemoryCache cache) : IAsyncResourceFilter
{
    public async Task OnResourceExecutionAsync(ResourceExecutingContext context,
                                               ResourceExecutionDelegate next)
    {
        var key = context.HttpContext.Request.Path + context.HttpContext.Request.QueryString;

        if (cache.TryGetValue(key, out IActionResult? cached))
        {
            context.Result = cached;                       // short-circuit: no binding, no action
            return;
        }

        var executed = await next();                       // binding, action filters, action, result

        if (executed.Result is ObjectResult { StatusCode: null or 200 } ok)
            cache.Set(key, ok, TimeSpan.FromSeconds(30));
    }
}
// 1st GET /api/products?page=1 -> action runs, result cached
// 2nd GET within 30 s          -> served from cache, action skipped
```

Step by step:
1. "Before" part: build a cache key and look it up. On a hit, set `Result` and return: model binding, action filters and the action are all skipped.
2. On a miss, `await next()` runs everything else and returns a `ResourceExecutedContext`.
3. "After" part: if the result is a successful object result, store it.

> For real apps use built-in output caching instead of writing this yourself ([Response and Output Caching](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md)).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IAuthorizationFilter.OnAuthorization(ctx)` | Runs first. Set `ctx.Result` to deny. |
| `IAsyncAuthorizationFilter.OnAuthorizationAsync(ctx)` | Async version (for database or HTTP checks). |
| `AuthorizeFilter` | Built-in filter behind `[Authorize]` in MVC. |
| `[AllowAnonymous]` | Skips authorization for that action/controller. |
| `IResourceFilter.OnResourceExecuting / OnResourceExecuted` | Before model binding / after the result has executed. |
| `IAsyncResourceFilter.OnResourceExecutionAsync(ctx, next)` | One method; code before `await next()` is "before", after is "after". |

### 🔑 Key Takeaway

Authorization filters = "may you enter?" (prefer policies today). Resource filters = the outermost wrapper after authorization, able to skip **model binding** and everything after.

**Rule of thumb:** "Need to skip binding? Resource filter. Need to check access? Policy first, authorization filter only if you must."

---

## 3. Action Filters

### 🧭 In a Nutshell

⭐ **Action filters** run **immediately before and after the action method**, after model binding. They are the most used custom filter because they can:
- read and change the **bound arguments** (`context.ActionArguments`),
- check `ModelState`,
- **short-circuit** by setting `context.Result` before the action runs,
- inspect or replace the **result** after the action runs.

You can implement `IActionFilter` (two methods), `IAsyncActionFilter` (one method with `next`), or inherit `ActionFilterAttribute` to use it as an attribute.

### 🎯 Why Do We Need It?

Action filters give you a clean place for logic that depends on **what the action received or returned**: validation, argument logging, auditing which user changed which entity, measuring action time without counting serialization. It removes repeated boilerplate from every action.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the sous-chef who checks the ingredients on the counter (arguments) right before the chef cooks, and tastes the dish (result) right after, but before the waiter takes it.

**Real project view:** common action filters are a validation filter (when `[ApiController]` is not used, or to return a custom error format), an `[AuditLog]` attribute on write actions, and a "load entity or 404" filter. Teams that over-use action filters end up with hidden logic that is hard to trace, so keep them few and well named.

### 💻 Code Examples

**Simplest example: a validation filter.**

```csharp
public class ValidateModelFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.ModelState.IsValid)
            context.Result = new BadRequestObjectResult(context.ModelState);   // action skipped
    }

    public void OnActionExecuted(ActionExecutedContext context) { }
}

builder.Services.AddControllers(o => o.Filters.Add<ValidateModelFilter>());
// POST /api/users with { "email": "" } -> Output: 400 { "Email": ["The Email field is required."] }
```

**Fuller example: an async timing and argument-logging attribute.**

```csharp
public class LogExecutionAttribute : ActionFilterAttribute
{
    public override async Task OnActionExecutionAsync(ActionExecutingContext context,
                                                      ActionExecutionDelegate next)
    {
        var logger = context.HttpContext.RequestServices
                            .GetRequiredService<ILogger<LogExecutionAttribute>>();
        var name = context.ActionDescriptor.DisplayName;

        logger.LogInformation("Calling {Action} with {@Args}", name, context.ActionArguments);
        var start = Stopwatch.GetTimestamp();

        var executed = await next();                  // run the action (and inner action filters)

        var ms = Stopwatch.GetElapsedTime(start).TotalMilliseconds;
        if (executed.Exception is not null && !executed.ExceptionHandled)
            logger.LogWarning("{Action} threw after {Ms:F0} ms", name, ms);
        else
            logger.LogInformation("{Action} finished in {Ms:F0} ms", name, ms);
    }
}

[HttpPost, LogExecution]
public IActionResult Create(CreateOrderDto dto) => Created($"/api/orders/1", dto);
// Output (log):
// Calling OrdersController.Create with {"dto": {"ProductId": 7, "Qty": 2}}
// OrdersController.Create finished in 4 ms
```

Step by step:
1. MVC binds `dto` from the body, then calls `OnActionExecutionAsync`.
2. Code before `await next()` logs the arguments and starts the timer.
3. `await next()` runs the action and returns an `ActionExecutedContext`.
4. Code after it checks for an exception and logs the time.

> Don't call `next()` **and** set `context.Result` in the "before" part. Do one or the other. To short-circuit, set `Result` and return without calling `next()`.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `OnActionExecuting(ActionExecutingContext)` | Before the action; arguments are already bound. |
| `OnActionExecuted(ActionExecutedContext)` | After the action; see `Result` and `Exception`. |
| `OnActionExecutionAsync(ctx, next)` | ⭐ Async version; `await next()` runs the action. |
| `context.ActionArguments` | Dictionary of parameter name → bound value. You can change values. |
| `context.Controller` | The controller instance. |
| `ActionFilterAttribute` | Base class that is an attribute **and** an action + result filter. Override what you need. |

### 🏢 Where It's Used in Real Projects

**Load an entity or return 404**, so actions don't repeat the lookup:

```csharp
public class EnsureProductExistsFilter(AppDbContext db) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        if (ctx.ActionArguments.TryGetValue("id", out var id) &&
            await db.Products.FindAsync(id) is null)
        {
            ctx.Result = new NotFoundResult();
            return;
        }
        await next();
    }
}

[HttpPut("{id:int}"), ServiceFilter(typeof(EnsureProductExistsFilter))]
public IActionResult Update(int id, UpdateProductDto dto) => NoContent();
// PUT /api/products/999 -> Output: 404
```

### 🔑 Key Takeaway

Action filters wrap the **action method** with access to bound arguments and the returned result. Use them for argument-level logic; keep them few and obvious.

**Memory hook:** "Action filters see the **ingredients** and the **dish**, not the delivery."

---

## 4. Exception and Result Filters

### 🧭 In a Nutshell

- ⭐ **Exception filters** run when an **unhandled exception** is thrown during controller creation, model binding, action filters or the action method. They can log it and turn it into a response by setting `context.Result` and/or `context.ExceptionHandled = true`. They do **not** catch exceptions from resource filters, result filters or result execution, and they don't see exceptions from middleware.
- **Result filters** run **before and after the action result executes** (the moment the JSON or view is written). They run only when the action or an action filter produced a result. They can change headers or swap the result. `IAlwaysRunResultFilter` runs even when an earlier filter short-circuited.

### 🎯 Why Do We Need It?

**Exception filters** give you controller-specific error mapping: for example, in one area of the app, a `DomainValidationException` becomes a 422 with a special body. **Result filters** give you a last chance to shape the response with MVC knowledge: add a header to all results of a controller, wrap every successful result in an envelope, or format results per client.

> ⭐ For **global** error handling, prefer `UseExceptionHandler` + `IExceptionHandler` middleware over an exception filter, because middleware also catches errors outside MVC (other middleware, minimal APIs, result serialization). See [Exception Handling and 404 Pages](04-Exception-Handling-and-404-Pages.md).

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the **exception filter** is the head chef who steps in when a dish burns in **this kitchen**: they decide what the guest is told. A fire in the dining room (middleware) is not their job. The **result filter** is the waiter adding the garnish and checking the plate just before and after it's served.

**Real project view:** many teams have **no** custom exception filter and use the exception handler middleware for everything. Exception filters show up in MVC apps that need different error pages per area, or that map specific domain exceptions close to the controllers. Result filters are used for response headers, envelopes and `[Produces]`-style behaviour.

### 💻 Code Examples

**Simplest example: an exception filter that maps one exception type.**

```csharp
public class NotFoundExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is NotFoundException nf)
        {
            context.Result = new NotFoundObjectResult(new { error = nf.Message });
            context.ExceptionHandled = true;               // stop the exception here
        }
        // other exceptions keep bubbling up to the exception handler middleware
    }
}

builder.Services.AddControllers(o => o.Filters.Add<NotFoundExceptionFilter>());
// GET /api/orders/42 where the service throws NotFoundException("Order 42 not found")
// Output: 404 { "error": "Order 42 not found" }
```

**Result filter: add a header to every result of one controller.**

```csharp
public class AddApiVersionHeaderAttribute(string version) : ResultFilterAttribute
{
    public override void OnResultExecuting(ResultExecutingContext context)
    {
        context.HttpContext.Response.Headers["X-Api-Version"] = version;   // before body is written
    }
}

[ApiController, Route("api/v2/orders"), AddApiVersionHeader("2.0")]
public class OrdersV2Controller : ControllerBase
{
    [HttpGet] public IActionResult Get() => Ok(new[] { "order1" });
}
// Output (response header): X-Api-Version: 2.0
```

**Result filter wrapping successful results in an envelope:**

```csharp
public class EnvelopeResultFilter : IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        if (context.Result is ObjectResult { Value: not ProblemDetails } obj &&
            obj.StatusCode is null or < 400)
        {
            obj.Value = new { data = obj.Value, serverTime = DateTime.UtcNow };
        }
    }
    public void OnResultExecuted(ResultExecutedContext context) { }   // too late to change the body
}
// GET /api/products -> Output: { "data": [ ... ], "serverTime": "2026-12-21T10:00:00Z" }
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IExceptionFilter.OnException(ExceptionContext)` | Runs when the action pipeline throws. |
| `IAsyncExceptionFilter.OnExceptionAsync(ctx)` | Async version. |
| `ExceptionContext.ExceptionHandled` | Set `true` to say "handled, don't rethrow". |
| `ExceptionContext.Result` | The response to send instead of the exception. |
| `ExceptionFilterAttribute` | Base class to use an exception filter as an attribute. |
| `IResultFilter.OnResultExecuting / OnResultExecuted` | Before / after the result writes the response. Headers can only change in `Executing`. |
| `IAsyncResultFilter.OnResultExecutionAsync(ctx, next)` | Async version. |
| `ResultExecutingContext.Cancel` | Set `true` to stop the result from executing. |
| `IAlwaysRunResultFilter` | Result filter that runs even after short-circuits (for example after a 401 from an authorization filter). |
| `ResultFilterAttribute` | Base class to use a result filter as an attribute. |

### 🏢 Where It's Used in Real Projects

**Exception filter used in one MVC area**, showing a friendly view instead of the global error page:

```csharp
public class CheckoutErrorFilter : ExceptionFilterAttribute
{
    public override void OnException(ExceptionContext context)
    {
        if (context.Exception is PaymentDeclinedException)
        {
            context.Result = new ViewResult { ViewName = "PaymentDeclined" };
            context.ExceptionHandled = true;
        }
    }
}

[CheckoutErrorFilter]
public class CheckoutController : Controller { /* ... */ }
```

### 🔑 Key Takeaway

Exception filters catch errors **from the action part of MVC only**; result filters shape the response **around result execution**. Global error handling belongs in middleware.

**Rule of thumb:** "Exception **filter** for one controller's special errors; exception **handler middleware** for the whole app."

---

## 5. Registering Filters, Scope, Order and DI

### 🧭 In a Nutshell

You can attach a filter at three **scopes**:

| Scope | How | Applies to |
|---|---|---|
| ⭐ **Global** | `builder.Services.AddControllers(o => o.Filters.Add<MyFilter>())` | Every action in the app |
| **Controller** | `[MyFilter]` on the controller class | Every action of that controller |
| **Action** | `[MyFilter]` on one action method | That action only |

**Default order inside each filter type:** "before" code runs **global → controller → action**, and "after" code runs in reverse (**action → controller → global**). Like middleware, filters of the same type nest like Russian dolls.

You can override this with the **`Order`** property (`IOrderedFilter`): lower `Order` runs first ("before") and its "after" runs last. Default is `0`.

**Filters that need DI:**
- An attribute's constructor can't take services (attribute arguments must be constants). So:
- ⭐ `[ServiceFilter(typeof(MyFilter))]` gets the filter **from DI**. You must register it (`AddScoped<MyFilter>()`).
- `[TypeFilter(typeof(MyFilter), Arguments = new object[] { "x" })]` **creates** the filter using DI for constructor services; no registration needed, and you can pass extra constant arguments.
- Global filters added with `Filters.Add<MyFilter>()` are created with DI automatically.

### 🎯 Why Do We Need It?

Scopes let you apply logic **exactly where it belongs**: globally for app-wide rules, per controller for an area, per action for special cases. `Order` resolves conflicts when two filters of the same type depend on each other. `ServiceFilter`/`TypeFilter` let filters use services like `DbContext` or loggers, which real filters almost always need.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: company rules.** Global filters are **company-wide policies**, controller filters are **department rules**, action filters are **rules for one desk**. You first follow the company policy, then the department, then the desk, and when you leave, you check out in reverse order.

**Real project view:** a typical API has global filters for cross-cutting MVC rules, `[ServiceFilter]` for filters that touch the database, and a handful of attributes. Problems appear when nobody knows a global filter exists: document global filters in `Program.cs` with comments.

### 💻 Code Examples

**Simplest example: see the default order with three scopes.** The filter is a plain attribute that prints its name:

```csharp
public class TraceAttribute(string name) : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext c) => Console.WriteLine($"{name} before");
    public override void OnActionExecuted(ActionExecutedContext c)  => Console.WriteLine($"{name} after");
}

builder.Services.AddControllers(o => o.Filters.Add(new TraceAttribute("Global")));

[ApiController, Route("api/demo"), Trace("Controller")]
public class DemoController : ControllerBase
{
    [HttpGet, Trace("Action")]
    public string Get() { Console.WriteLine(">>> action"); return "ok"; }
}
// Output:
// Global before
// Controller before
// Action before
// >>> action
// Action after
// Controller after
// Global after
```

**Changing the order with `Order`:**

```csharp
[HttpGet, Trace("Action", Order = -10)]   // now runs before Global and Controller (both Order = 0)
public string Get() => "ok";
// Output: Action before, Global before, Controller before, >>> action, Controller after, Global after, Action after
```

**`ServiceFilter` vs `TypeFilter`:**

```csharp
public class AuditFilter(AppDbContext db, ILogger<AuditFilter> logger) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        var executed = await next();
        if (executed.Exception is null)
        {
            db.AuditEntries.Add(new AuditEntry { Action = ctx.ActionDescriptor.DisplayName! });
            await db.SaveChangesAsync();
            logger.LogInformation("Audited {Action}", ctx.ActionDescriptor.DisplayName);
        }
    }
}

// Option A: ServiceFilter -> must be registered
builder.Services.AddScoped<AuditFilter>();
[HttpDelete("{id}"), ServiceFilter(typeof(AuditFilter))]
public IActionResult Delete(int id) => NoContent();

// Option B: TypeFilter -> no registration, created via ActivatorUtilities
[HttpDelete("{id}"), TypeFilter(typeof(AuditFilter))]
public IActionResult Delete2(int id) => NoContent();
// Output (log): Audited ProductsController.Delete (MyApi)
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `MvcOptions.Filters.Add<T>()` | ⭐ Adds a global filter created with DI (by type). |
| `MvcOptions.Filters.Add(instance)` | Adds a global filter **instance** (same object for every request: must be thread-safe). |
| `[ServiceFilter(typeof(T))]` | ⭐ Resolves the filter from DI; `T` must be registered. Lifetime = the registration. |
| `[TypeFilter(typeof(T), Arguments = ...)]` | Creates `T` per request with `ActivatorUtilities`: DI for services, `Arguments` for the rest. |
| `IFilterFactory` | Interface behind both: an attribute that **creates** the real filter. `IsReusable` says whether the instance can be cached. |
| `Order` / `IOrderedFilter` | Number that overrides scope order: lower runs first on the way in. |
| `IFilterMetadata` | The empty marker interface every filter implements; MVC uses it to find filters. |

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| Applies to every action | Global: `Filters.Add<T>()` |
| Filter has no dependencies, used as an attribute | Inherit `ActionFilterAttribute` / `ResultFilterAttribute` / `ExceptionFilterAttribute` |
| Filter needs services (DbContext, logger) and is registered in DI | `[ServiceFilter(typeof(T))]` |
| Filter needs services plus constant arguments, no registration | `[TypeFilter(typeof(T), Arguments = ...)]` |
| Two filters of the same type must run in a specific order | Set `Order` |

### 🔑 Key Takeaway

Three scopes (global → controller → action on the way in, reverse on the way out), `Order` to override, and `ServiceFilter` / `TypeFilter` when a filter needs DI.

**Memory hook:** "**Service**Filter = **from the service** container (registered). **Type**Filter = **build from the type** (not registered)."

---

## 6. Middleware vs Filters

### 🧭 In a Nutshell

| | ⭐ Middleware | ⭐ Filters (MVC) |
|---|---|---|
| Runs for | **Every request** in the pipeline (static files, minimal APIs, MVC, gRPC, SignalR...) | Only **MVC controller actions and Razor Pages** |
| Position | The whole HTTP pipeline | Inside the endpoint middleware, after routing |
| Knows about | `HttpContext`: path, headers, body, user, selected endpoint | Everything middleware knows **plus** action name, bound arguments, `ModelState`, `IActionResult` |
| Granularity | App-wide or by path branch | Global, per controller, per action (attributes) |
| Typical uses | Exception handling, HTTPS, CORS, authentication, compression, logging, rate limiting | Validation, argument logging, action-specific auth, result shaping, MVC error mapping |
| Short-circuit | Don't call `next` | Set `context.Result` |
| DI | Constructor (singleton) / `InvokeAsync` params / `IMiddleware` | `ServiceFilter`, `TypeFilter`, global `Add<T>()` |

```mermaid
flowchart LR
    R["Request"] --> M1["Middleware: exception handler"]
    M1 --> M2["Middleware: routing"]
    M2 --> M3["Middleware: authentication / authorization"]
    M3 --> E{"Endpoint type?"}
    E -->|"MVC action"| F["MVC filter pipeline: Auth, Resource, Action, Exception, Result"]
    F --> A["Controller action"]
    E -->|"Minimal API"| EF["Endpoint filters (IEndpointFilter)"]
    EF --> H["Route handler"]
    E -->|"Static file / other"| O["Handled by middleware only"]
```

**Endpoint filters** (.NET 7+) are the minimal API version of action filters: `app.MapPost(...).AddEndpointFilter(...)`. They see the handler's arguments and can short-circuit or change the result.

### 🎯 Why Do We Need It?

Knowing the difference lets you **put logic at the right level**: broad HTTP concerns in middleware (so they apply to everything, including requests that never reach MVC), and MVC-aware concerns in filters (so they can use arguments and results). Choosing wrong causes gaps (an exception filter missing errors from middleware) or extra work (middleware trying to parse the body to "guess" the model).

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** middleware is **building security** that checks everyone entering the office building, whatever floor they visit. Filters are the **reception desk of one company** on the 5th floor, who know the visitor's appointment, which meeting room, and what they're bringing.

**Real project view:** a typical setup:
- **Middleware:** global exception handler with ProblemDetails, HTTPS, CORS, authentication, authorization, rate limiting, request logging.
- **Filters:** `[ApiController]` automatic validation (built-in), a few `[ServiceFilter]` audit filters, maybe a result filter for headers.
- **Endpoint filters:** validation on minimal API endpoints.

What goes wrong with the wrong choice:
- Global error handling only in an **exception filter**: errors from middleware, minimal APIs and JSON serialization become raw 500s.
- Request logging in a **filter**: 404s, static files and requests rejected by authentication are never logged.
- Validation in **middleware**: you must read and parse the body yourself, before model binding, duplicating MVC's work.

### 💻 Code Examples

**Same job, two places: timing.**

```csharp
// Middleware: times the WHOLE request, for every endpoint type
app.Use(async (ctx, next) =>
{
    var start = Stopwatch.GetTimestamp();
    await next(ctx);
    Console.WriteLine($"Request {ctx.Request.Path}: {Stopwatch.GetElapsedTime(start).TotalMilliseconds:F0} ms");
});

// Action filter: times ONLY the action method (no binding, no serialization)
public class ActionTimingFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        var start = Stopwatch.GetTimestamp();
        await next();
        Console.WriteLine($"Action {ctx.ActionDescriptor.DisplayName}: {Stopwatch.GetElapsedTime(start).TotalMilliseconds:F0} ms");
    }
}
// Output:
// Action ProductsController.Get (MyApi): 8 ms
// Request /api/products: 15 ms
```

**Endpoint filter for a minimal API:**

```csharp
app.MapPost("/api/todos", (TodoDto dto) => Results.Created($"/api/todos/1", dto))
   .AddEndpointFilter(async (context, next) =>
   {
       var dto = context.GetArgument<TodoDto>(0);
       if (string.IsNullOrWhiteSpace(dto.Title))
           return Results.ValidationProblem(new Dictionary<string, string[]>
               { ["Title"] = ["Title is required."] });       // short-circuit
       return await next(context);
   });
// POST /api/todos { "title": "" } -> Output: 400 { "errors": { "Title": ["Title is required."] } }
```

**Reusable endpoint filter class:**

```csharp
public class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext ctx, EndpointFilterDelegate next)
    {
        var arg = ctx.Arguments.OfType<T>().First();
        var result = await validator.ValidateAsync(arg);
        return result.IsValid ? await next(ctx) : Results.ValidationProblem(result.ToDictionary());
    }
}

app.MapPost("/api/orders", (OrderDto dto) => Results.Ok())
   .AddEndpointFilter<ValidationFilter<OrderDto>>();
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IEndpointFilter.InvokeAsync(ctx, next)` | Minimal API filter; return `await next(ctx)` to continue or a result to stop. |
| `AddEndpointFilter(...)` / `AddEndpointFilter<T>()` | Attaches an endpoint filter to one endpoint or a route group. |
| `EndpointFilterInvocationContext.Arguments` / `GetArgument<T>(i)` | The handler's arguments. |
| `MapGroup("/api").AddEndpointFilter<T>()` | Applies an endpoint filter to every endpoint in the group. |

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A{"Must it run for all requests, including static files, 404s, minimal APIs?"} -->|"yes"| MW["Middleware"]
    A -->|"no, only for some endpoints"| B{"Endpoint type?"}
    B -->|"MVC controllers / Razor Pages"| C{"Needs action arguments, ModelState or IActionResult?"}
    C -->|"yes"| F["MVC filter (pick the type by stage)"]
    C -->|"no"| MW2["Middleware, or endpoint metadata + middleware"]
    B -->|"Minimal APIs"| EF["Endpoint filter"]
```

### 🔑 Key Takeaway

Middleware = **every HTTP request**, raw HTTP view. Filters = **MVC actions only**, with action context. Endpoint filters = the same idea for minimal APIs.

**One-line comparison:** "Middleware guards the **building**; filters guard the **meeting room**."

---

## Common Mistakes and Gotchas

### Filters and the Filter Pipeline

- Expecting MVC filters to run for minimal APIs or static files. They don't; use middleware or endpoint filters.
- Mixing up the order. Remember **A R A E R**: authorization, resource, action, exception, result.
- Implementing both the sync and async interface on one class. MVC calls **only the async one**.

### Authorization and Resource Filters

- Writing custom authorization filters for role or claim checks. Use policies: `[Authorize(Policy = "CanEditOrders")]`.
- Expecting action arguments in a resource filter. Model binding hasn't run yet.

### Action Filters

- Calling `await next()` **and** setting `context.Result` before it. Choose one.

```csharp
// ❌ Action still runs and the Result set before next() is ignored
context.Result = new BadRequestResult();
await next();

// ✅ Short-circuit cleanly
if (!context.ModelState.IsValid) { context.Result = new BadRequestObjectResult(context.ModelState); return; }
await next();
```

- Duplicating `[ApiController]`'s automatic model validation with your own filter, giving two different error formats.

### Exception and Result Filters

- Relying on an exception filter as the **global** handler. It misses exceptions from middleware, result execution and minimal APIs.
- Forgetting `ExceptionHandled = true` (or setting `Result`), so the exception keeps bubbling.
- Changing headers in `OnResultExecuted`. The response has already started; use `OnResultExecuting`.

### Registering Filters, Scope, Order and DI

- Using `[ServiceFilter(typeof(T))]` without registering `T`: `InvalidOperationException: No service for type`.
- Adding a global filter **instance** (`Filters.Add(new MyFilter(db))`) with scoped dependencies: one instance shared across all requests. Use `Filters.Add<MyFilter>()`.
- Trying to inject services through an attribute constructor. Attribute arguments must be compile-time constants.

### Middleware vs Filters

- Putting request logging in a filter: requests that fail before MVC are never logged.
- Parsing the request body in middleware to validate models. Let model binding do it, and validate in a filter or with `[ApiController]`.

---

## Try It Yourself

1. **(Easy)** Write an action filter attribute `[RequireHeader("X-Client")]` that returns 400 if the header is missing. Apply it to one action.
2. **(Medium)** Register three filters (global, controller, action) that print messages, and predict the output. Then make the action filter run first using `Order`.
3. **(Medium)** Your global exception filter returns a nice JSON error for controller exceptions, but an exception thrown in a custom middleware still returns a raw 500. Explain why and fix it.

### Answers

1.
```csharp
public class RequireHeaderAttribute(string header) : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.HttpContext.Request.Headers.ContainsKey(header))
            context.Result = new BadRequestObjectResult($"Header {header} is required");
    }
}

[HttpGet, RequireHeader("X-Client")]
public string Get() => "ok";
// GET without X-Client -> Output: 400 Header X-Client is required
```

2. Default output: `Global before, Controller before, Action before, >>> action, Action after, Controller after, Global after`. With `[Trace("Action", Order = -1)]` the action filter has the lowest order: `Action before, Global before, Controller before, >>> action, Controller after, Global after, Action after`.

3. Exception filters only cover the MVC action pipeline; the custom middleware runs **outside** MVC, so its exception goes up the middleware pipeline. Fix: add global handling with middleware at the top of the pipeline.

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
// ...
app.UseExceptionHandler();     // first in the pipeline: catches middleware and MVC errors
```

---

## Interview Questions

### Q1. What are filters in ASP.NET Core MVC? ⭐

> **Answer:** Filters are components that run code before and/or after specific stages of an MVC action's processing (authorization, model binding, action execution, result execution). They implement cross-cutting concerns with access to MVC details like action arguments, `ModelState` and the action result, and can be applied globally, per controller or per action.

---

### Q2. What are the filter types and in what order do they run? ⭐

> **Answer:**

| Order | Filter | Stage |
|---|---|---|
| 1 | Authorization | First; can block the request |
| 2 | Resource | Before model binding and after everything else |
| 3 | Action | Before and after the action method |
| 4 | Exception | When the action pipeline throws |
| 5 | Result | Before and after the result executes |

---

### Q3. What is the difference between middleware and filters? ⭐

> **Answer:** Middleware runs for **every HTTP request** and works with `HttpContext` only. Filters run **only for MVC/Razor Pages actions**, after routing, and can see action-specific data (arguments, `ModelState`, `IActionResult`). Use middleware for app-wide HTTP concerns (errors, CORS, auth, logging) and filters for action-level concerns (validation, auditing, result shaping).

---

### Q4. What is the difference between an action filter and a result filter?

> **Answer:** An **action filter** wraps the **action method**: it sees the bound arguments before, and the returned `IActionResult` after. A **result filter** wraps the **execution of the result**, the moment the response body is written (JSON serialization, view rendering). Result filters run only if a result was produced, and can still change headers in `OnResultExecuting`.

---

### Q5. What is a resource filter used for?

> **Answer:** It runs right after authorization and before model binding, and its "after" part runs after the result is written. It can short-circuit the rest of the pipeline before binding, which is useful for caching, feature switches, or disabling form value binding for large streaming uploads.

---

### Q6. Exception filter vs `UseExceptionHandler`: which should you use for global errors? ⭐

> **Answer:** `UseExceptionHandler` (with `IExceptionHandler` and ProblemDetails). Exception filters only catch exceptions from the MVC action pipeline (model binding, action filters, action). They miss exceptions from middleware, result execution and minimal APIs. Use exception filters only for controller-specific mapping.

---

### Q7. How do you inject dependencies into a filter? ⭐

> **Answer:** Attribute constructors can't receive services, so use `[ServiceFilter(typeof(MyFilter))]` (filter resolved from DI, must be registered), `[TypeFilter(typeof(MyFilter))]` (created with DI for its constructor, not registered, can take constant `Arguments`), or a global `Filters.Add<MyFilter>()`. You can also implement `IFilterFactory` yourself.

---

### Q8. What is the difference between `ServiceFilter` and `TypeFilter`?

> **Answer:**

| | `ServiceFilter` | `TypeFilter` |
|---|---|---|
| DI registration of the filter | Required | Not required |
| Lifetime | As registered (scoped, singleton...) | New instance per request (by default) |
| Extra constant arguments | No | Yes, via `Arguments` |

---

### Q9. In what order do global, controller and action filters run?

> **Answer:** For filters of the same type, the "before" methods run global → controller → action, and the "after" methods run action → controller → global. You can change it with the `Order` property: lower values run first on the way in and last on the way out.

---

### Q10. How does a filter short-circuit the pipeline?

> **Answer:** By setting `context.Result` in a "before" method (for example `OnAuthorization`, `OnResourceExecuting`, `OnActionExecuting`) and, in async filters, not calling `next()`. Later filters and the action don't run; the result is executed (subject to result-filter rules).

---

### Q11. What are endpoint filters?

> **Answer:** Endpoint filters (.NET 7+) are the minimal API equivalent of action filters. You add them with `AddEndpointFilter` on an endpoint or route group. They implement `IEndpointFilter.InvokeAsync(context, next)`, can read the handler's arguments, short-circuit by returning a result, or change the result after `next`.

---

### Q12. Is `[Authorize]` a filter or middleware?

> **Answer:** Both, historically. In MVC, `[Authorize]` maps to `AuthorizeFilter`. With endpoint routing (ASP.NET Core 3.0+), `[Authorize]` is endpoint **metadata** and the **authorization middleware** (`UseAuthorization`) enforces it before the endpoint runs, for MVC and minimal APIs alike. That's why `UseAuthorization` must come after `UseRouting` and `UseAuthentication`.

---

### Q13. Why might a result filter not run?

> **Answer:** Result filters only run when the action or an action filter produced a result. If an authorization or resource filter short-circuits, or an exception filter handles an exception, normal result filters are skipped. Implement `IAlwaysRunResultFilter` if it must always run.

---

Prev: [Custom Middleware](02-Custom-Middleware.md) · Next: [Exception Handling, ProblemDetails and 404 Pages](04-Exception-Handling-and-404-Pages.md)

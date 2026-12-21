# Request Pipeline, Use, Run, Map and Middleware Ordering

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Request Pipeline](#1-the-request-pipeline)
- [2. Use, Run and Map](#2-use-run-and-map)
- [3. Middleware Ordering](#3-middleware-ordering)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every HTTP request that reaches an ASP.NET Core app has to go through the same set of jobs before your code answers it: log it, redirect HTTP to HTTPS, serve a file if it is a static file, find out which endpoint it is for, check who the user is, check what they may do, and finally run your controller or minimal API handler. ASP.NET Core does these jobs with a **request pipeline**: a chain of small components called **middleware**, each doing one job and then passing the request to the next. Understanding this chain explains why authentication "doesn't work" when it is in the wrong place, why a static file request never reaches your controller, and how one line of code can stop a request early. It is one of the most asked topics in ASP.NET Core interviews.

This note covers:
- **The request pipeline**: what middleware is, how a request flows in and the response flows back out.
- **Use, Run and Map**: the three basic ways to add middleware, plus `UseWhen` and `MapWhen` for conditional branches.
- **Middleware ordering**: why order matters and the recommended order for a real app.

**Summary to remember:** the pipeline is a chain of middleware. Each middleware can do work **before** calling `next`, call **next**, then do work **after** it returns. `Use` adds a link that passes the request on, `Run` adds the last link (it never calls next), and `Map` splits the chain into a branch by URL path. Middleware runs **in the order you add it**, and the response travels back in the **reverse** order.

**Before you read this:** [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md), and basic `async`/`await` ([01-CSharp/05-Async-and-Multithreading](../../01-CSharp/05-Async-and-Multithreading/README.md)).

---

## 1. The Request Pipeline

### 🧭 In a Nutshell

- ⭐ **Middleware** is a piece of code that sits in the path of every request. It receives the `HttpContext` (an object holding the request, the response, the user and more), can do some work, and then either **calls the next middleware** or **ends the request** by writing a response itself.
- ⭐ The **request pipeline** is the ordered chain of all middleware in your app. It is built once at startup in `Program.cs` and then used for every request.
- A middleware that ends the request without calling the next one is said to **short-circuit** the pipeline.
- Technically, each middleware is a `RequestDelegate`: a function with the shape `Task Invoke(HttpContext context)`.

```mermaid
flowchart LR
    Client["Client (browser / app)"] -->|"request"| K["Kestrel web server"]
    K --> M1["Middleware 1: exception handler"]
    M1 --> M2["Middleware 2: HTTPS redirection"]
    M2 --> M3["Middleware 3: static files"]
    M3 --> M4["Middleware 4: routing + auth"]
    M4 --> E["Endpoint: controller or minimal API"]
    E -.->|"response flows back"| M4
    M4 -.-> M3
    M3 -.-> M2
    M2 -.-> M1
    M1 -.-> K
    K -.->|"response"| Client
```

The famous "Russian doll" view: each middleware **wraps** the next one.

```text
Request ──►┌── Middleware A (before) ─────────────────────────┐
           │   ┌── Middleware B (before) ───────────────────┐ │
           │   │   ┌── Endpoint (your code) ─────────────┐  │ │
           │   │   └─────────────────────────────────────┘  │ │
           │   └── Middleware B (after) ────────────────────┘ │
Response ◄─└── Middleware A (after) ──────────────────────────┘
```

### 🎯 Why Do We Need It?

The pipeline gives you:

1. **One place for cross-cutting work.** Jobs that apply to every request (logging, error handling, HTTPS, authentication, compression, CORS) are written once as middleware instead of being copied into every controller.
2. **Pay only for what you use.** An empty ASP.NET Core app does almost nothing. You add only the middleware you need, so the app stays fast and small.
3. **Full control over the flow.** Any middleware can stop a request early (for example "not authenticated → 401") so your business code never runs for bad requests.
4. **Easy to extend.** Writing your own middleware is a few lines of code (see [Custom Middleware](02-Custom-Middleware.md)).

Without a pipeline, every endpoint would have to remember to log, check security and handle errors itself. One forgotten check becomes a security hole, and changing the behaviour means editing hundreds of files. Old ASP.NET solved this with HTTP modules tied to IIS events ([HttpHandler and HttpModule](../08-Legacy-ASP-NET/02-HttpHandler-HttpModule-HttpContext.md)); ASP.NET Core replaced them with this simpler, host-independent chain.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: airport security.**
- You (the **request**) walk through a line of checkpoints: ticket check, passport control, security scan, gate.
- Each checkpoint is a **middleware**. It checks one thing and waves you on (**calls next**).
- If your passport is invalid, passport control **stops you right there** (short-circuit). You never reach the gate (the endpoint).
- When you come back from your trip (the **response**), you pass the checkpoints in reverse order.
- The **order of checkpoints matters**: scanning bags after boarding the plane is useless.

**Real project view:** a typical production API has a pipeline like this: exception handler → HSTS → HTTPS redirection → static files → routing → CORS → authentication → authorization → rate limiting → endpoints. Each line in `Program.cs` adds one checkpoint.

What goes wrong if you ignore how it works:
- **Security hole:** if a custom middleware that returns sensitive data runs **before** `UseAuthorization`, it answers anonymous users.
- **Wasted work:** if static files are served **after** authentication, every image and CSS file pays for a token check, which slows the site down.
- **Errors not caught:** an exception thrown in a middleware that runs **before** the exception handler is never handled nicely, so the user sees a raw 500.

### 💻 Code Examples

**Simplest example: a pipeline with two middleware.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine("A: before");
    await next(context);              // pass the request to the next middleware
    Console.WriteLine("A: after");
});

app.Run(async context =>
{
    Console.WriteLine("B: handling the request");
    await context.Response.WriteAsync("Hello from the pipeline!");
});

app.Run();
// Browser shows: Hello from the pipeline!
// Console Output:
// A: before
// B: handling the request
// A: after
```

**Fuller example: timing every request.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    var start = System.Diagnostics.Stopwatch.GetTimestamp();

    await next(context);                                     // everything after us runs here

    var ms = System.Diagnostics.Stopwatch.GetElapsedTime(start).TotalMilliseconds;
    app.Logger.LogInformation("{Method} {Path} -> {Status} in {Ms:F1} ms",
        context.Request.Method, context.Request.Path, context.Response.StatusCode, ms);
});

app.MapGet("/hello", () => "Hi!");

app.Run();
// GET /hello
// Output (log): GET /hello -> 200 in 2.3 ms
```

Step by step:
1. At startup, `app.Use(...)` and `app.MapGet(...)` **register** components. Nothing runs yet.
2. `app.Run()` builds the chain and starts Kestrel (the built-in web server).
3. A request for `/hello` arrives. Kestrel creates an `HttpContext` and calls the **first** middleware.
4. Our middleware records the start time and calls `next(context)`.
5. Routing finds the `/hello` endpoint and runs it; it writes `Hi!` with status 200.
6. Control **returns** to our middleware after `await next(context)`. It logs the time.

**Short-circuiting: stop the request early.**

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Missing API key");
        return;                         // no next(): the rest of the pipeline never runs
    }
    await next(context);
});
// GET /hello without the header
// Output: 401 Missing API key
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `HttpContext` | Everything about the current request: `Request`, `Response`, `User`, `Items`, `RequestServices`, `RequestAborted`. One per request. |
| `context.Request.Path` / `Method` / `Headers` | What the client asked for. |
| `context.Response.StatusCode` | The HTTP status you will send (200, 404, 500...). |
| `context.Response.WriteAsync(text)` | Writes text into the response body. Once you write, the response **has started**. |
| `context.Response.HasStarted` | `true` once headers have been sent. After that you can't change status code or headers. |
| `context.Response.OnStarting(callback)` | Runs your code **just before** headers are sent. Safe place to add a header from an "after" step. |
| `context.Items` | A small per-request dictionary to share data between middleware. |
| `RequestDelegate` | The type of a middleware step: `Task (HttpContext context)`. `next` is one of these. |

**Real-life comparison for `HasStarted`:** once the waiter has carried the plate out of the kitchen, you can't change what's on it. Headers go out first, so after the first byte of the body is written, status code and headers are frozen.

### 🏢 Where It's Used in Real Projects

**1. Adding a correlation ID to every request and response** so logs from different services can be joined:

```csharp
app.Use(async (context, next) =>
{
    var id = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
             ?? Guid.NewGuid().ToString();
    context.Items["CorrelationId"] = id;
    context.Response.OnStarting(() =>
    {
        context.Response.Headers["X-Correlation-Id"] = id;   // safe: before headers go out
        return Task.CompletedTask;
    });
    await next(context);
});
// Output (response header): X-Correlation-Id: 3f2c...e91
```

**2. Maintenance mode switch** that answers every request with 503 while a database migration runs:

```csharp
app.Use(async (context, next) =>
{
    if (app.Configuration.GetValue<bool>("MaintenanceMode"))
    {
        context.Response.StatusCode = 503;
        await context.Response.WriteAsync("Back soon. We are upgrading.");
        return;
    }
    await next(context);
});
```

### 🔑 Key Takeaway

The pipeline is an ordered chain of middleware around your endpoint. Each one does work **before**, calls **next**, and does work **after**; or it **short-circuits** by not calling next.

**Memory hook:** "**In** through the front door in order, **out** the same door in reverse." Or: middleware is a stack of **Russian dolls** around your code.

---

## 2. Use, Run and Map

### 🧭 In a Nutshell

These are the three building methods on `IApplicationBuilder` (and `WebApplication`):

| Method | What it adds | Calls next? |
|---|---|---|
| ⭐ `app.Use(...)` | A normal middleware that can work before and after the rest of the pipeline. | Yes, usually (it may short-circuit). |
| ⭐ `app.Run(...)` | A **terminal** middleware: the end of the chain. | Never. It has no `next`. |
| ⭐ `app.Map("/path", branch => ...)` | A **branch**: requests whose path starts with `/path` go down a separate mini-pipeline. | The branch does not rejoin the main pipeline. |
| `app.MapWhen(predicate, branch => ...)` | Like `Map`, but the branch is chosen by any condition (header, query string...). | Does not rejoin. |
| `app.UseWhen(predicate, branch => ...)` | Runs extra middleware for matching requests, then **rejoins** the main pipeline. | Yes, rejoins. |

```mermaid
flowchart TD
    R["Request"] --> U1["app.Use: logging"]
    U1 --> Q{"Path starts with /health?"}
    Q -->|"yes: app.Map('/health')"| H["Branch: app.Run writes 'Healthy'"]
    Q -->|"no"| W{"Header X-Debug present?"}
    W -->|"yes: app.UseWhen"| D["Extra debug middleware"]
    D --> U2["app.Use: auth"]
    W -->|"no"| U2
    U2 --> T["app.Run / endpoints: terminal"]
```

> Don't confuse `app.Map("/path", branch => ...)` (a **middleware branch**) with `app.MapGet("/path", handler)` / `app.MapControllers()` (an **endpoint** used by routing). Same word "Map", different jobs.

### 🎯 Why Do We Need It?

These three methods give you all the building blocks for any pipeline shape:

1. **`Use`** lets you wrap the rest of the app (timing, logging, error catching, headers).
2. **`Run`** gives a clear end point for simple apps or branches.
3. **`Map` / `MapWhen`** let one app serve very different kinds of requests with different middleware. For example, a `/health` probe doesn't need authentication, sessions or MVC.
4. **`UseWhen`** lets you add middleware only for some requests (for example extra logging for `/api` calls) without copying the rest of the pipeline.

Without branching you would write `if (path.StartsWith(...))` checks inside every middleware, which is messy and easy to get wrong.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a train line.**
- `Use` is a **station** on the line: the train stops, people get on or off, then it continues.
- `Run` is the **last station**: the line ends here.
- `Map` is a **junction to a separate branch line** with its own stations. Trains on that branch never come back to the main line.
- `UseWhen` is a **short loop**: some trains take a detour through extra stations, then rejoin the main line.

**Real project view:** Kubernetes calls `/health` every few seconds. Teams often use the built-in health checks endpoint (`app.MapHealthChecks("/health")`), but in older code or lightweight services you see `app.Map("/health", ...)` so probes skip authentication and logging. `UseWhen` is common for "only for `/api/*`, add the API-key check".

What goes wrong if used the wrong way:
- **Dead code after `Run`:** anything added after a top-level `app.Run(handler)` never executes, because `Run` never calls next.
- **Unexpected branch behaviour:** using `MapWhen` when you meant `UseWhen` means the matched requests never reach your controllers, so you get 404s.

### 💻 Code Examples

**Simplest example: Use, Map and Run together.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine($"Request: {context.Request.Path}");
    await next(context);
});

app.Map("/health", health =>
{
    health.Run(async context => await context.Response.WriteAsync("Healthy"));
});

app.Run(async context => await context.Response.WriteAsync("Main app"));

app.Run();
// GET /health   -> Output: Healthy
// GET /products -> Output: Main app
// Console: Request: /health, Request: /products
```

Note: the first `app.Run(handler)` adds a **terminal middleware**; the final `app.Run()` with no arguments **starts the web server**. Same name, different overloads.

**How `Map` changes the path.** Inside a branch, the matched part moves from `Path` to `PathBase`:

```csharp
app.Map("/admin", admin =>
{
    admin.Run(async ctx =>
        await ctx.Response.WriteAsync($"PathBase={ctx.Request.PathBase}, Path={ctx.Request.Path}"));
});
// GET /admin/users
// Output: PathBase=/admin, Path=/users
```

**Nested maps and `MapWhen`:**

```csharp
app.Map("/api", api =>
{
    api.Map("/v1", v1 => v1.Run(ctx => ctx.Response.WriteAsync("API v1")));
    api.Map("/v2", v2 => v2.Run(ctx => ctx.Response.WriteAsync("API v2")));
});

app.MapWhen(ctx => ctx.Request.Query.ContainsKey("beta"), beta =>
{
    beta.Run(ctx => ctx.Response.WriteAsync("Beta site"));
});
// GET /api/v2         -> Output: API v2
// GET /home?beta=true -> Output: Beta site
```

**`UseWhen` rejoins the main pipeline:**

```csharp
app.UseWhen(ctx => ctx.Request.Path.StartsWithSegments("/api"), api =>
{
    api.Use(async (ctx, next) =>
    {
        Console.WriteLine("Extra API logging");
        await next(ctx);                 // continues back into the main pipeline
    });
});

app.MapGet("/api/orders", () => "orders");
app.MapGet("/about", () => "about");
// GET /api/orders -> Console: Extra API logging ; Output: orders
// GET /about      -> Output: about (no extra logging)
```

Step by step for `GET /api/orders`:
1. `UseWhen` checks the predicate: the path starts with `/api`, so the branch runs.
2. The branch middleware logs and calls `next`.
3. Because it's `UseWhen`, `next` leads back to the **main** pipeline, so routing finds `/api/orders`.
4. For `/about`, the predicate is false and the branch is skipped entirely.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Use(Func<HttpContext, RequestDelegate, Task>)` | ⭐ Adds a middleware. Call `next(context)` to continue. This overload (.NET 6+) is faster than the old one. |
| `Use(Func<HttpContext, Func<Task>, Task>)` | Older overload: you call `next()` with no argument. Still works, allocates a little more per request. |
| `Run(RequestDelegate)` | Adds a terminal middleware. Nothing after it on the same branch runs. |
| `Map(PathString, Action<IApplicationBuilder>)` | Branches on a path **prefix** (segment-based: `/health` matches `/health/db` but not `/healthy`). |
| `MapWhen(Func<HttpContext,bool>, ...)` | Branches on any condition. Branch does **not** rejoin. |
| `UseWhen(Func<HttpContext,bool>, ...)` | Conditionally runs extra middleware, then **rejoins**. |
| `UseMiddleware<T>()` | Adds a middleware class (see [Custom Middleware](02-Custom-Middleware.md)). |
| `Request.PathBase` | The part of the URL "eaten" by `Map`. |
| `app.Run()` (no args) | Not middleware: builds the pipeline and starts the server. |

### 🏢 Where It's Used in Real Projects

**1. A lightweight liveness probe that skips the whole app:**

```csharp
app.Map("/live", live => live.Run(ctx =>
{
    ctx.Response.ContentType = "text/plain";
    return ctx.Response.WriteAsync("OK");
}));
// Output: OK  (no auth, no MVC, very cheap)
```

**2. API-key check only for the public partner API:**

```csharp
app.UseWhen(ctx => ctx.Request.Path.StartsWithSegments("/partner"), partner =>
{
    partner.Use(async (ctx, next) =>
    {
        if (ctx.Request.Headers["X-Api-Key"] != app.Configuration["PartnerKey"])
        {
            ctx.Response.StatusCode = 401;
            return;
        }
        await next(ctx);
    });
});
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A{"Should this code run for every request?"} -->|"yes"| B{"Does it pass the request on?"}
    B -->|"yes"| U["app.Use"]
    B -->|"no, it is the final answer"| R["app.Run"]
    A -->|"only some requests"| C{"Should they come back to the main pipeline?"}
    C -->|"yes"| UW["app.UseWhen"]
    C -->|"no, separate mini-app"| D{"Decide by URL prefix?"}
    D -->|"yes"| M["app.Map"]
    D -->|"no, by header / query / other"| MW["app.MapWhen"]
    A -->|"it is a normal API or page"| EP["Endpoints: MapGet / MapControllers"]
```

### 🔑 Key Takeaway

`Use` = continue, `Run` = stop, `Map` = branch by path and never come back. `UseWhen` = detour that comes back, `MapWhen` = branch by condition.

**Memory hook:** "**Use** passes it on, **Run** is the end of the run, **Map** takes a different road."

---

## 3. Middleware Ordering

### 🧭 In a Nutshell

⭐ Middleware runs **in the exact order you add it** in `Program.cs` for the request, and in **reverse order** for the response. The order decides:
- **Security:** who gets checked before what.
- **Correctness:** some middleware needs data that an earlier one sets up (authorization needs the user that authentication found, and the endpoint that routing selected).
- **Performance:** cheap middleware that can short-circuit (static files) should run before expensive work.

**Recommended order** for a typical web app (from the official docs, simplified):

```mermaid
flowchart TD
    A["1. UseExceptionHandler / DeveloperExceptionPage"] --> B["2. UseHsts"]
    B --> C["3. UseHttpsRedirection"]
    C --> D["4. UseStaticFiles / MapStaticAssets"]
    D --> E["5. UseRouting"]
    E --> F["6. UseCors"]
    F --> G["7. UseAuthentication"]
    G --> H["8. UseAuthorization"]
    H --> I["9. UseRateLimiter, UseSession, UseResponseCaching..."]
    I --> J["10. Your custom middleware"]
    J --> K["11. Endpoints: MapControllers / MapGet / MapRazorPages"]
```

| Position | Middleware | Why it goes here |
|---|---|---|
| First | ⭐ Exception handler | It must wrap **everything** to catch errors from all later middleware. |
| Early | HSTS, HTTPS redirection | Send insecure requests to HTTPS before any work is done. |
| Early | Static files | Serve CSS/JS/images and short-circuit, without paying for auth or MVC. Public files only. |
| Middle | ⭐ Routing | Picks the endpoint so later middleware can read its metadata (`[Authorize]`, CORS policy). |
| After routing | CORS | Needs the endpoint's CORS policy; must run before auth so preflight requests work. |
| After CORS | ⭐ Authentication **then** Authorization | You must know **who** the user is before deciding **what** they may do. |
| Late | Your middleware, then endpoints | Your code can rely on the user and endpoint already being known. |

### 🎯 Why Do We Need It?

Getting the order right gives you a pipeline that is **secure, correct and fast**:

1. **Security:** authorization only works if authentication has already run.
2. **Complete error handling:** an exception handler at the top catches errors from every later step.
3. **Speed:** static files and HTTPS redirects stop early, so expensive middleware runs only when needed.

Getting it wrong doesn't usually give a compile error. The app runs, but `[Authorize]` silently fails, CORS headers go missing, or errors are not caught. That's why interviewers love this topic.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hospital visit.** Reception (exception handler, there to deal with any emergency) → check you're in the right building (HTTPS) → pick up a free leaflet at the door without seeing a doctor (static files) → find which department you need (routing) → show your ID (authentication) → check you have an appointment with that department (authorization) → see the doctor (endpoint). Checking your appointment before reading your ID makes no sense; the order is the logic.

**Real project view:** with .NET 6+ `WebApplication`, some of the order is handled for you:
- In the **Development** environment the developer exception page is added automatically at the start.
- If you don't call `UseRouting()`, it is added automatically at the **start** of the pipeline; endpoints are run automatically at the **end**.
- If you do call `UseRouting()` yourself, it runs where you put it. That matters when middleware such as static files or a rewrite must run **before** routing.

What goes wrong with a bad order:
- `UseAuthorization()` before `UseAuthentication()`: every user looks anonymous, so `[Authorize]` returns 401 even with a valid token.
- `UseCors()` after `UseAuthorization()`: preflight `OPTIONS` requests are rejected, and the browser shows a CORS error.
- `UseExceptionHandler()` at the bottom: errors in earlier middleware become raw 500 responses.
- `UseStaticFiles()` after authorization with a fallback policy that requires login: the login page can't even load its CSS.

### 💻 Code Examples

**Simplest example: watch the order with three middleware.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();

app.Use(async (ctx, next) => { Console.WriteLine("1 in");  await next(ctx); Console.WriteLine("1 out"); });
app.Use(async (ctx, next) => { Console.WriteLine("2 in");  await next(ctx); Console.WriteLine("2 out"); });
app.Use(async (ctx, next) => { Console.WriteLine("3 in");  await next(ctx); Console.WriteLine("3 out"); });
app.MapGet("/", () => { Console.WriteLine("endpoint"); return "done"; });

app.Run();
// Output:
// 1 in
// 2 in
// 3 in
// endpoint
// 3 out
// 2 out
// 1 out
```

**A production-style `Program.cs` in the recommended order:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddProblemDetails();
builder.Services.AddCors(o => o.AddPolicy("spa", p => p.WithOrigins("https://app.example.com")));
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler();        // 1. catch everything below (dev page is automatic in Development)
    app.UseHsts();                    // 2. tell browsers "HTTPS only"
}

app.UseHttpsRedirection();            // 3. http:// -> https://
app.UseStaticFiles();                 // 4. serve wwwroot files and stop early
app.UseRouting();                     // 5. choose the endpoint
app.UseCors("spa");                   // 6. CORS uses the endpoint metadata
app.UseAuthentication();              // 7. who are you?
app.UseAuthorization();               // 8. are you allowed?

app.Use(async (ctx, next) =>          // 9. custom: user and endpoint are known here
{
    var endpoint = ctx.GetEndpoint()?.DisplayName ?? "none";
    app.Logger.LogInformation("{User} -> {Endpoint}", ctx.User.Identity?.Name ?? "anonymous", endpoint);
    await next(ctx);
});

app.MapControllers();                 // 10. endpoints

app.Run();
```

Step by step for `GET /api/orders` with a valid token:
1. The exception handler wraps the call (only does work if something throws).
2. HTTPS redirection does nothing (already HTTPS). Static files finds no matching file and calls next.
3. Routing matches `OrdersController.Get` and stores the endpoint on `HttpContext`.
4. CORS adds headers based on the endpoint's policy.
5. Authentication reads the JWT and sets `ctx.User`.
6. Authorization reads `[Authorize]` from the endpoint metadata and checks `ctx.User`. Allowed.
7. Our custom middleware logs `alice -> OrdersController.Get`.
8. The endpoint middleware runs the controller action.

**The classic wrong order and its symptom:**

```csharp
// ❌ Authorization runs before the user is known
app.UseAuthorization();
app.UseAuthentication();
// Output: 401 Unauthorized for every [Authorize] endpoint, even with a valid token

// ✅ Who first, then what
app.UseAuthentication();
app.UseAuthorization();
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseExceptionHandler()` | Catches unhandled exceptions and returns a safe error response (see [Exception Handling](04-Exception-Handling-and-404-Pages.md)). |
| `UseHsts()` | Adds the `Strict-Transport-Security` header so browsers use HTTPS next time. Production only. |
| `UseHttpsRedirection()` | Redirects `http://` requests to `https://`. |
| `UseStaticFiles()` / `MapStaticAssets()` (.NET 9+) | Serves files from `wwwroot` (see [Static Files](../02-ASP-NET-Core-Basics/06-Static-Files.md)). |
| `UseRouting()` | ⭐ Matches the URL to an endpoint and stores it on `HttpContext`. |
| `UseCors()` | Adds CORS headers so browsers allow cross-origin calls. |
| `UseAuthentication()` | ⭐ Reads cookies/tokens and sets `HttpContext.User`. |
| `UseAuthorization()` | ⭐ Checks the user against the endpoint's policies. Returns 401/403 when not allowed. |
| `UseResponseCaching()` / `UseOutputCache()` | Caches responses (see [Response and Output Caching](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md)). |
| `HttpContext.GetEndpoint()` | Returns the endpoint chosen by routing, or `null` before routing has run. |
| `MapControllers()` / `MapGet()` | Registers endpoints; they run at the end of the pipeline. |

### 🏢 Where It's Used in Real Projects

**1. Serving a public SPA plus a protected API from one app.** Static files come before auth so `index.html` and bundles load for everyone; the API is protected:

```csharp
app.UseStaticFiles();                       // public: JS, CSS, images
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers().RequireAuthorization(); // protected: /api/*
app.MapFallbackToFile("index.html");        // SPA client-side routes
```

**2. Middleware that needs the selected endpoint must come after routing:**

```csharp
app.UseRouting();
app.Use(async (ctx, next) =>
{
    // Reads custom metadata, e.g. [AuditLog] placed on an action
    var audit = ctx.GetEndpoint()?.Metadata.GetMetadata<AuditLogAttribute>();
    if (audit is not null) app.Logger.LogInformation("Audit: {Path}", ctx.Request.Path);
    await next(ctx);
});
app.UseAuthorization();
// Output (log) for an action marked [AuditLog]: Audit: /api/payments
```

### 🔑 Key Takeaway

Order in `Program.cs` = order of execution. Errors first, then security transport (HTTPS), then cheap short-circuits (static files), then routing, CORS, **authentication before authorization**, then your code and endpoints.

**Memory hook:** "**E**very **H**ungry **S**tudent **R**eads **C**omics **A**t **A**ll **E**vents" → **E**xception, **H**TTPS, **S**tatic, **R**outing, **C**ORS, **A**uthentication, **A**uthorization, **E**ndpoints.

---

## Common Mistakes and Gotchas

### The Request Pipeline

- Changing headers or status code **after** calling `next` when the endpoint already wrote the body. You get `InvalidOperationException: Headers are read-only, response has already started`.

```csharp
// ❌ Too late: the body has already been written
await next(context);
context.Response.Headers["X-Time"] = "5ms";

// ✅ Register the change to run just before headers are sent
context.Response.OnStarting(() => { context.Response.Headers["X-Time"] = "5ms"; return Task.CompletedTask; });
await next(context);
```

- Calling `next` **and** writing a full response yourself. Two components write to the same body, so the client gets garbage or an exception. Either short-circuit or pass on, not both.
- Forgetting `await` on `next(context)`. The "after" code runs before the rest of the pipeline finishes.
- Thinking middleware runs once at startup. The **registration** runs once; the **delegate** runs for **every** request, so keep it fast.

### Use, Run and Map

- Putting code after a top-level `app.Run(handler)` and wondering why it never runs. `Run` is terminal.
- Using `MapWhen` when you meant `UseWhen`, so matched requests never reach your endpoints (404).
- Confusing `app.Map("/x", branch)` (middleware branch) with `app.MapGet("/x", handler)` (routing endpoint).
- Expecting `Map("/api")` to keep `/api` in `Request.Path`. It moves to `PathBase`.

### Middleware Ordering

- Authorization before authentication: everyone looks anonymous.
- Exception handler not first: errors in earlier middleware are not handled.
- CORS after authorization or before routing in apps that use endpoint CORS policies: missing CORS headers, preflight failures.
- Static files after a "require login for everything" fallback policy: CSS and JS for the login page return 401. Serve public static files before auth, and keep private files out of `wwwroot`.

---

## Try It Yourself

1. **(Easy)** Build a pipeline with two `Use` middleware and one `MapGet("/")`. Print "in" and "out" messages and predict the console output before you run it.
2. **(Easy)** Add `app.Map("/ping", ...)` that returns `pong`, and check that your logging middleware placed **after** the `Map` call does not log `/ping` requests.
3. **(Medium)** Write middleware that rejects requests with a body larger than 1 MB (using the `Content-Length` header) with status 413, and add it so it runs only for paths under `/upload`.

### Answers

1.
```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.Use(async (c, n) => { Console.WriteLine("A in"); await n(c); Console.WriteLine("A out"); });
app.Use(async (c, n) => { Console.WriteLine("B in"); await n(c); Console.WriteLine("B out"); });
app.MapGet("/", () => "hi");
app.Run();
// Output: A in, B in, B out, A out
```

2.
```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.Map("/ping", p => p.Run(c => c.Response.WriteAsync("pong")));
app.Use(async (c, n) => { Console.WriteLine($"Log: {c.Request.Path}"); await n(c); });
app.MapGet("/", () => "home");
app.Run();
// GET /ping -> Output: pong (nothing logged: the branch never reaches the logger)
// GET /     -> Output: home ; Console: Log: /
```

3.
```csharp
app.UseWhen(c => c.Request.Path.StartsWithSegments("/upload"), upload =>
{
    upload.Use(async (c, n) =>
    {
        if (c.Request.ContentLength > 1_048_576)
        {
            c.Response.StatusCode = StatusCodes.Status413PayloadTooLarge;
            await c.Response.WriteAsync("File too large");
            return;
        }
        await n(c);
    });
});
// POST /upload with a 5 MB body -> Output: 413 File too large
```

---

## Interview Questions

### Q1. What is middleware in ASP.NET Core? ⭐

> **Answer:** Middleware is a component in the request pipeline that receives the `HttpContext`, can run code before and after the next component, and decides whether to pass the request on (`next`) or short-circuit it. Examples: exception handling, HTTPS redirection, static files, routing, authentication, authorization.

---

### Q2. What is the request pipeline and how does a request flow through it? ⭐

> **Answer:** The pipeline is the ordered chain of middleware built in `Program.cs`. A request enters the first middleware, each one calls the next, the endpoint produces a response, and the response then flows back through the middleware in **reverse order**. Any middleware can stop the flow by not calling `next`.

---

### Q3. What is the difference between `Use`, `Run` and `Map`? ⭐

> **Answer:**

| | `Use` | `Run` | `Map` |
|---|---|---|---|
| Role | Normal middleware | Terminal middleware | Branch by path prefix |
| Has `next` | Yes | No | Branch has its own pipeline |
| Typical use | Logging, headers, checks | Final handler | `/health`, separate mini-app |

---

### Q4. What is the difference between `MapWhen` and `UseWhen`?

> **Answer:** Both branch on a condition. `MapWhen` creates a separate branch that **does not rejoin** the main pipeline (it must end with its own terminal middleware). `UseWhen` runs extra middleware for matching requests and then **rejoins** the main pipeline, so the request still reaches your endpoints.

---

### Q5. Why does middleware order matter? Give an example. ⭐

> **Answer:** Middleware runs in the order it's registered, and later middleware depends on earlier ones. `UseAuthentication` must come before `UseAuthorization`, because authorization needs `HttpContext.User`, which authentication sets. If reversed, every user is anonymous and `[Authorize]` endpoints return 401.

---

### Q6. What is the recommended middleware order?

> **Answer:** Exception handler → HSTS → HTTPS redirection → static files → routing → CORS → authentication → authorization → other middleware (rate limiter, session, caching, custom) → endpoints.

---

### Q7. What does short-circuiting mean?

> **Answer:** A middleware short-circuits when it writes a response and **does not call `next`**, so the rest of the pipeline never runs. Static files middleware does this when it finds the file; authorization does it with 401/403. It saves work and protects endpoints.

---

### Q8. Why do you get "Headers are read-only, response has already started"?

> **Answer:** HTTP headers are sent before the body. Once any part of the body is written (`HasStarted` is true), you can't change status code or headers. Change them before calling `next`, or use `Response.OnStarting(...)` to run your change just before headers are sent.

---

### Q9. Why must `UseExceptionHandler` be near the top of the pipeline?

> **Answer:** Middleware can only catch exceptions thrown by the components it wraps, which are the ones added **after** it. Placing it first means it wraps everything, so errors from any later middleware or endpoint are handled.

---

### Q10. What is the difference between `app.Map("/x", ...)` and `app.MapGet("/x", ...)`?

> **Answer:** `app.Map` creates a **middleware branch** for a path prefix; the branch is a mini-pipeline. `app.MapGet` registers an **endpoint** for routing, matched exactly by the route template and HTTP method, with support for route parameters, metadata and authorization. Modern apps use endpoints for features and `Map` only for special branches.

---

### Q11. Do you have to call `UseRouting` in .NET 6+?

> **Answer:** No. `WebApplication` adds routing automatically at the start of the pipeline and runs endpoints at the end. Call `UseRouting()` yourself only when some middleware must run **before** routing (for example URL rewriting or static files placed earlier), or when you need control of where endpoint metadata becomes available.

---

### Q12. How does `HttpContext.Items` differ from `HttpContext.Session`?

> **Answer:** `Items` is a dictionary that lives for **one request** only, used to pass data between middleware and endpoints. `Session` stores data across **many requests** of the same user (backed by a cookie and a cache) and requires `AddSession` + `UseSession`.

---

### Q13. What replaced HTTP modules and handlers from classic ASP.NET?

> **Answer:** Middleware. HTTP modules hooked into IIS events (`BeginRequest`, `AuthenticateRequest`...), and handlers produced responses. In ASP.NET Core, middleware replaces modules and endpoints replace handlers, with a simple ordered chain that does not depend on IIS. See [HttpHandler and HttpModule](../08-Legacy-ASP-NET/02-HttpHandler-HttpModule-HttpContext.md).

---

Next: [Custom Middleware](02-Custom-Middleware.md)

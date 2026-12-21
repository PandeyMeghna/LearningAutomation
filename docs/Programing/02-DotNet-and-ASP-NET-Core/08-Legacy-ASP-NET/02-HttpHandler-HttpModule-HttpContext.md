# HttpHandler, HttpModule and HttpContext

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Classic ASP.NET Request Pipeline](#1-the-classic-aspnet-request-pipeline)
- [2. HttpContext in Classic ASP.NET](#2-httpcontext-in-classic-aspnet)
- [3. HttpHandler](#3-httphandler)
- [4. HttpModule](#4-httpmodule)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every classic ASP.NET app (Web Forms, MVC 5, Web API 2 in IIS) runs on top of **`System.Web`**, a pipeline built into IIS. Two extension points let you plug your own code into that pipeline: **HttpModules** (code that runs for **every** request, like logging or authentication) and **HttpHandlers** (code that **produces the response** for a certain kind of request, like an image or a file download). Both work with **`HttpContext`**, the object that holds everything about the current request. "What is the difference between an HttpHandler and an HttpModule?" is one of the most common legacy ASP.NET interview questions, and the answer leads straight to ASP.NET Core **middleware** and **endpoints**.

This note covers:
- **The classic request pipeline**: IIS, `HttpApplication`, `Global.asax` and the lifecycle events (`BeginRequest`, `AuthenticateRequest`, `EndRequest`...).
- **HttpContext**: `HttpContext.Current`, `Request`, `Response`, `Session`, `Items`, `User`, and why the static access is a problem.
- **HttpHandler**: `IHttpHandler`, `.ashx` generic handlers, async handlers, registering in `web.config`.
- **HttpModule**: `IHttpModule`, subscribing to pipeline events, registering in `web.config`.
- For each one: **what replaces it in ASP.NET Core** and a short migration mapping table.

**Summary to remember:** **Module = filter that runs on every request** (it hooks events). **Handler = the endpoint that writes the response** (one per request). **HttpContext = the request's bag of information**. In ASP.NET Core, modules and handlers both became **middleware** (handlers mostly became **endpoints**), and `HttpContext.Current` became **`IHttpContextAccessor`** or, better, passing `HttpContext` explicitly.

**Before you read this:** [Web API 2 and OWIN](01-Web-API-2-and-OWIN-Katana.md) for the legacy context, and the ASP.NET Core [request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) for the modern comparison.

---

## 1. The Classic ASP.NET Request Pipeline

### 🧭 In a Nutshell

In classic ASP.NET, **IIS** (Internet Information Services, Windows' web server) receives the request and passes it into the ASP.NET runtime (`System.Web.dll`). ASP.NET creates (or reuses) an **`HttpApplication`** object, which raises a **fixed list of events** in a fixed order. **Modules** subscribe to those events. Somewhere in the middle, one **handler** is chosen and runs to produce the response.

```mermaid
flowchart TD
    A["Request arrives at IIS"] --> B["HttpApplication raises events"]
    B --> E1["BeginRequest (modules)"]
    E1 --> E2["AuthenticateRequest (modules)"]
    E2 --> E3["AuthorizeRequest (modules)"]
    E3 --> E4["ResolveRequestCache (modules)"]
    E4 --> E5["MapRequestHandler: pick ONE handler"]
    E5 --> E6["AcquireRequestState: load Session"]
    E6 --> H["Handler runs: ProcessRequest (page, MVC, Web API, .ashx)"]
    H --> E7["ReleaseRequestState, UpdateRequestCache"]
    E7 --> E8["LogRequest, EndRequest (modules)"]
    E8 --> Z["Response sent"]
```

**`Global.asax`** is a special file whose class inherits `HttpApplication`. Its methods named `Application_<Event>` are wired up automatically: `Application_Start` (once per app), `Application_BeginRequest` (each request), `Application_Error` (unhandled exceptions), `Session_Start`, and so on.

IIS 7+ has two modes:
- **Integrated pipeline** ⭐ (default): ASP.NET modules run for **every** request, even static files and PHP.
- **Classic mode**: the old IIS 6 style, where ASP.NET only sees requests mapped to `aspnet_isapi.dll` (like `.aspx`).

### 🎯 Why Do We Need It?

Knowing the event order gives you:

1. **The right place for each piece of code.** Authentication must run in `AuthenticateRequest`, caching in `ResolveRequestCache`, response headers in `BeginRequest` or `PreSendRequestHeaders`.
2. **The ability to debug legacy apps.** Why is `Session` null? Because your module touched it in `BeginRequest`, before `AcquireRequestState` loaded it.
3. **A clear bridge to ASP.NET Core.** The fixed event list became an **ordered list of middleware you control** in `Program.cs`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a factory assembly line with fixed stations.** Every product (request) passes the same stations in the same order: security check, quality check, packaging. Workers (modules) can stand at any station. In the middle, **one** specialist machine (the handler) builds the product. In ASP.NET Core you **design the line yourself**: you decide which stations exist and in what order.

**Real project view:** a 2012 Web Forms intranet uses `Global.asax` for `Application_Start` (load config, register routes, bundle CSS), `Application_Error` (log and redirect to an error page), and two custom modules in `web.config` for Windows authentication checks and request logging.

What goes wrong if you ignore the order:
- **Null Session:** reading `HttpContext.Current.Session` in `BeginRequest` gives `null`.
- **Slow static files:** in integrated mode a heavy module runs for every image and CSS file too, unless it checks the extension or uses `preCondition="managedHandler"`.

### 💻 Code Examples

**Simplest example: `Global.asax` events.**

```csharp
public class Global : System.Web.HttpApplication
{
    protected void Application_Start()        // once, when the app pool starts the app
    {
        RouteConfig.RegisterRoutes(RouteTable.Routes);
    }

    protected void Application_BeginRequest() // every request, first event
    {
        Response.AddHeader("X-App", "Legacy");
    }

    protected void Application_Error()        // any unhandled exception
    {
        Exception ex = Server.GetLastError();
        Logger.Error(ex);
        Server.ClearError();
        Response.Redirect("~/Error.aspx");
    }
}
// Every response now has: X-App: Legacy
```

### 📋 Methods Explained

| Event (in order) | What it does (plain words) |
|---|---|
| `BeginRequest` | First event for every request. Good for headers, URL rewriting, timing. |
| `AuthenticateRequest` | Find out **who** the user is (sets `HttpContext.User`). |
| `AuthorizeRequest` | Decide if that user is **allowed**. |
| `ResolveRequestCache` | Serve a cached response and skip the handler (output cache). |
| `MapRequestHandler` | Choose the handler for this URL. |
| `AcquireRequestState` | Load `Session` for the handler. |
| `PreRequestHandlerExecute` / `PostRequestHandlerExecute` | Just before / after the handler runs. |
| `ReleaseRequestState` | Save `Session`. |
| `UpdateRequestCache` | Store the response in the output cache. |
| `EndRequest` | Last event, always runs (even after `Response.End()`). |
| `Error` | Raised when an exception is not handled. |

### 🔄 What Replaces It in ASP.NET Core

| Classic pipeline | ASP.NET Core replacement | Covered in |
|---|---|---|
| IIS + `System.Web` pipeline | Kestrel + middleware pipeline (IIS optional) | [Hosting models](../02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) |
| Fixed `HttpApplication` events | Ordered `app.Use...` calls you control | [Request pipeline and ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |
| `Global.asax` `Application_Start` | Code in `Program.cs` before `app.Run()`, or `IHostedService` | [Program.cs](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) |
| `Application_Error` | `UseExceptionHandler` / `IExceptionHandler` | [Exception handling](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) |
| `AuthenticateRequest` / `AuthorizeRequest` | `UseAuthentication()` / `UseAuthorization()` | [08-Security](../../08-Security/README.md) |
| Output cache (`ResolveRequestCache`) | `UseOutputCache()` | [Response and output caching](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md) |
| `web.config` settings | `appsettings.json` + environments | [Configuration](../02-ASP-NET-Core-Basics/03-launchSettings-Environments-and-Configuration.md) |

### 🔑 Key Takeaway

Classic ASP.NET = **IIS-owned, fixed event list**; modules hook events, one handler makes the response. ASP.NET Core = **you write the list** in `Program.cs`.

**Memory hook:** "Classic: **B**egin, **A**uthenticate, **A**uthorize, ..., **E**nd" → "**B**ad **A**pples **A**re **E**jected."

---

## 2. HttpContext in Classic ASP.NET

### 🧭 In a Nutshell

**`HttpContext`** (`System.Web.HttpContext`) ⭐ is one object per request that holds **everything about it**: the request (`Request`), the response (`Response`), the user (`User`), session data (`Session`), per-request storage (`Items`), server helpers (`Server`) and cache (`Cache`).

In classic ASP.NET you can reach it **from anywhere** through a static property: **`HttpContext.Current`**. That is convenient but dangerous, because it ties every class to `System.Web` and to the current thread's context.

### 🎯 Why Do We Need It?

`HttpContext` gives every part of the pipeline (modules, handlers, pages, controllers) **one shared place** to read the request and build the response, plus a way to pass data between them (`Items`). Without it each component would need the raw IIS request and its own way of sharing data.

The pain of `HttpContext.Current`: business classes that call it can't be unit tested (there is no HTTP request in a test), can't run in a background thread (it is `null` there), and can't move to ASP.NET Core without changes.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hospital patient folder.** Each patient (request) gets one folder (`HttpContext`) that travels with them: ID card (`User`), symptoms (`Request`), treatment notes (`Response`), sticky notes for the next nurse (`Items`). `HttpContext.Current` is like **shouting "give me the current patient's folder!"** from any room in the hospital. It works while you are next to the patient, but in the lab downstairs (a background thread) nobody knows which patient you mean.

**Real project view:** a legacy MVC 5 shop has a `CurrentUser` helper used in 300 places:

```csharp
public static class CurrentUser
{
    public static string Name => HttpContext.Current.User.Identity.Name;
}
```

During migration this becomes the hardest part, because each of those 300 calls needs an injected service instead.

### 💻 Code Examples

**Simplest example: reading and writing through `HttpContext`.**

```csharp
// Inside a Web Forms page, MVC 5 controller or handler
var ctx = HttpContext.Current;
string name = ctx.Request.QueryString["name"] ?? "guest";   // read query string
ctx.Response.ContentType = "text/plain";
ctx.Response.Write($"Hello {name}");
// GET /hello?name=Ana → Hello Ana
```

**Fuller example: `Items`, `Session` and the background thread trap.**

```csharp
public class OrdersController : Controller            // MVC 5
{
    public ActionResult Index()
    {
        HttpContext.Items["RequestId"] = Guid.NewGuid();   // lives for this request only
        Session["Cart"] = new List<int> { 1, 2 };          // lives across requests for this user

        var count = ((List<int>)Session["Cart"]).Count;

        Task.Run(() =>
        {
            var c = System.Web.HttpContext.Current;       // ❌ null: no request on this thread
        });

        return Content($"Items in cart: {count}");
    }
}
// Output: Items in cart: 2
```

Step by step:
1. `Items` is a dictionary that is thrown away when the request ends. Modules use it to pass data to handlers.
2. `Session` is stored on the server (in-process, State Server or SQL Server) and keyed by a cookie.
3. `Task.Run` moves to another thread with no ASP.NET context, so `HttpContext.Current` is `null`.

**Making it testable even in legacy code:** MVC 5 controllers expose `HttpContextBase` (an abstract wrapper) instead of the sealed `HttpContext`, so tests can mock it.

```csharp
HttpContextBase wrapped = new HttpContextWrapper(HttpContext.Current);
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `HttpContext.Current` ⭐ | Static access to the current request's context (thread-bound). |
| `Request` (`HttpRequest`) | URL, query string, form, headers, cookies, files. |
| `Response` (`HttpResponse`) | Status code, headers, body (`Write`), `Redirect`, `End`. |
| `User` (`IPrincipal`) | Who is logged in. |
| `Session` | Per-user data across requests (needs `AcquireRequestState`). |
| `Items` | Per-request dictionary for sharing data between modules and handlers. |
| `Server` | Helpers: `MapPath`, `Transfer`, `GetLastError`, `HtmlEncode`. |
| `Cache` | App-wide in-memory cache. |
| `Application` | App-wide dictionary (old global state). |
| `HttpContextBase` / `HttpContextWrapper` | Mockable wrapper used by MVC 5. |

### 🏢 Where It's Used in Real Projects

**1. Passing a correlation ID from a module to the rest of the request:**

```csharp
// In a module's BeginRequest handler
HttpContext.Current.Items["CorrelationId"] = Guid.NewGuid().ToString();

// Later, in a controller or log helper
var id = (string)HttpContext.Current.Items["CorrelationId"];
```

**2. Getting a physical file path** (very common in Web Forms):

```csharp
string path = HttpContext.Current.Server.MapPath("~/App_Data/report.xlsx");
```

### 🔄 What Replaces It in ASP.NET Core

ASP.NET Core has a new, lighter **`Microsoft.AspNetCore.Http.HttpContext`**. There is **no static `HttpContext.Current`**. You get the context from the framework: as `HttpContext` in controllers, as a parameter in middleware and minimal APIs, or through **`IHttpContextAccessor`** when you really need it in a service.

| Classic `System.Web.HttpContext` | ASP.NET Core replacement | Covered in |
|---|---|---|
| `HttpContext.Current` | `IHttpContextAccessor` (or pass values explicitly) | [Service lifetimes](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) |
| `Request.QueryString["x"]` | `Request.Query["x"]` or `[FromQuery]` | [Model binding](../05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md) |
| `Request.Form`, `Request.Files` | `Request.Form`, `IFormFile` | [Model binding](../05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md) |
| `Response.Write("...")` | `await Response.WriteAsync("...")` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `Items` | `Items` (same idea) | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `Session["x"]` (objects) | `AddSession()` + `ISession` (bytes/strings, backed by `IDistributedCache`) | [Distributed caching](../07-Performance-and-Caching/02-Distributed-Caching-and-HybridCache.md) |
| `Cache` | `IMemoryCache` | [In-memory caching](../07-Performance-and-Caching/01-In-Memory-Caching-IMemoryCache.md) |
| `Server.MapPath("~/x")` | `IWebHostEnvironment.ContentRootPath` / `WebRootPath` | [Static files](../02-ASP-NET-Core-Basics/06-Static-Files.md) |
| `Application["x"]` | A singleton service | [Service lifetimes](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) |
| `HttpContextBase` for tests | `DefaultHttpContext` (just `new` it in tests) | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |

The `CurrentUser` helper rewritten for ASP.NET Core:

```csharp
public interface ICurrentUser { string? Name { get; } }

public class CurrentUser(IHttpContextAccessor accessor) : ICurrentUser
{
    public string? Name => accessor.HttpContext?.User.Identity?.Name;
}

// Program.cs
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<ICurrentUser, CurrentUser>();
```

For large migrations Microsoft ships **System.Web adapters** (`Microsoft.AspNetCore.SystemWebAdapters`), which give you a `System.Web.HttpContext`-shaped API on ASP.NET Core so shared libraries keep compiling during an incremental move.

### 🔑 Key Takeaway

`HttpContext` = everything about one request. Classic ASP.NET lets you grab it statically with `HttpContext.Current`; ASP.NET Core **hands it to you** (parameter, controller property, or `IHttpContextAccessor`).

**Rule of thumb:** "Don't **reach** for the context, let it be **handed** to you."

---

## 3. HttpHandler

### 🧭 In a Nutshell

An **HttpHandler** ⭐ is a class that implements **`IHttpHandler`** and **produces the response** for a request. Exactly **one** handler runs per request. ASP.NET itself is built from handlers: Web Forms `.aspx` pages are handlers (`Page` implements `IHttpHandler`), MVC uses `MvcHandler`, and static files use `StaticFileHandler`.

You write your own handler when you want to serve something without the overhead of a page or controller: images, thumbnails, CSV exports, RSS feeds, file downloads. The quick way is a **generic handler**, an **`.ashx`** file.

```csharp
public interface IHttpHandler
{
    void ProcessRequest(HttpContext context);   // write the response here
    bool IsReusable { get; }                    // can one instance serve many requests?
}
```

### 🎯 Why Do We Need It?

A handler gives you **direct, lightweight control of one kind of response**: no page lifecycle, no view engine, no controller selection. It is the fastest way in classic ASP.NET to stream a file or generate an image on the fly. It also lets you claim a **file extension or path** (for example all `*.report` URLs) in `web.config`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a specialist counter at a post office.** Most customers go to the general counter (pages / controllers), but parcels go to the **parcel counter** (an image handler) that does just one job and does it quickly.

**Real project view:** a Web Forms CMS serves product photos through `Thumbnail.ashx?id=42&w=200`, which loads the image from the database, resizes it and streams it with cache headers.

What goes wrong if done carelessly:
- **`IsReusable = true` with instance fields:** two requests share one handler object and overwrite each other's data (race conditions, wrong images sent to users).
- **Synchronous I/O in `ProcessRequest`:** a slow database call blocks an IIS thread; under load the app runs out of threads. Use `HttpTaskAsyncHandler`.

### 💻 Code Examples

**Simplest example: a generic handler (`Hello.ashx`).**

```csharp
<%@ WebHandler Language="C#" Class="HelloHandler" %>

public class HelloHandler : System.Web.IHttpHandler
{
    public void ProcessRequest(System.Web.HttpContext context)
    {
        context.Response.ContentType = "text/plain";
        context.Response.Write("Hello from a handler");
    }

    public bool IsReusable => true;   // no instance state, so safe to reuse
}
// GET /Hello.ashx → Hello from a handler
```

**Fuller example: an async CSV export handler registered for a path in `web.config`.**

```csharp
public class OrdersCsvHandler : HttpTaskAsyncHandler     // async base class (.NET 4.5+)
{
    public override async Task ProcessRequestAsync(HttpContext context)
    {
        var orders = await new OrderRepository().GetAllAsync();   // non-blocking I/O

        context.Response.ContentType = "text/csv";
        context.Response.AddHeader("Content-Disposition", "attachment; filename=orders.csv");
        context.Response.Write("Id,Product,Total\n");
        foreach (var o in orders)
            context.Response.Write($"{o.Id},{o.Product},{o.Total}\n");
    }
}
```

```xml
<!-- web.config (IIS integrated mode) -->
<system.webServer>
  <handlers>
    <add name="OrdersCsv" verb="GET" path="export/orders.csv"
         type="MyApp.OrdersCsvHandler, MyApp" />
  </handlers>
</system.webServer>
<!-- GET /export/orders.csv → downloads orders.csv
     Id,Product,Total
     1,Mouse,25.00 -->
```

Step by step:
1. IIS reaches `MapRequestHandler`, matches `path` and `verb` from `web.config`, and picks `OrdersCsvHandler`.
2. Modules for `AcquireRequestState` etc. run, then `ProcessRequestAsync` runs.
3. `await` frees the IIS thread while the database works.
4. The handler writes the whole response; no other handler runs.

**Handler factory:** `IHttpHandlerFactory` picks **which** handler to create per request (Web Forms uses one to compile and create `.aspx` page classes).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IHttpHandler.ProcessRequest(context)` | Writes the response. The handler's whole job. |
| `IHttpHandler.IsReusable` | `true` = ASP.NET may reuse one instance for many requests (only if it has no state). |
| `HttpTaskAsyncHandler.ProcessRequestAsync` | Async version; frees the thread during I/O. |
| `IHttpAsyncHandler` | Older Begin/End async pattern. |
| `IHttpHandlerFactory.GetHandler(...)` | Chooses and creates the handler for a request. |
| `IRequiresSessionState` | Marker interface: "load Session for this handler". Without it, `context.Session` is `null`. |
| `IReadOnlySessionState` | Marker: read-only Session (no session lock). |
| `<handlers><add path verb type/>` | Registers a handler for a path or extension in IIS. |

### 🏢 Where It's Used in Real Projects

**1. Image thumbnail handler with caching headers:**

```csharp
public class ThumbnailHandler : IHttpHandler
{
    public void ProcessRequest(HttpContext context)
    {
        int id = int.Parse(context.Request.QueryString["id"]);
        byte[] png = ImageService.GetThumbnail(id, width: 200);

        context.Response.ContentType = "image/png";
        context.Response.Cache.SetCacheability(HttpCacheability.Public);
        context.Response.Cache.SetMaxAge(TimeSpan.FromDays(7));
        context.Response.BinaryWrite(png);
    }
    public bool IsReusable => true;
}
```

**2. A handler that needs the user's Session** must opt in with a marker interface:

```csharp
public class CartCountHandler : IHttpHandler, IReadOnlySessionState
{
    public void ProcessRequest(HttpContext context)
    {
        var cart = context.Session["Cart"] as List<int>;
        context.Response.Write(cart?.Count ?? 0);
    }
    public bool IsReusable => true;
}
// GET /CartCount.ashx → 2
```

### 🔄 What Replaces It in ASP.NET Core

A handler is "the thing at the end of the pipeline that writes the response". In ASP.NET Core that is an **endpoint**: a minimal API (`app.MapGet`), a controller action, or a **terminal middleware** (`app.Run`, or a branch with `app.Map`).

| HttpHandler world | ASP.NET Core replacement | Covered in |
|---|---|---|
| `IHttpHandler.ProcessRequest` | Endpoint: `app.MapGet(...)` or controller action | [Request pipeline: Use, Run, Map](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md), [Controllers](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md) |
| `.ashx` generic handler | Minimal API endpoint | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `<handlers path="*.report">` in `web.config` | Route pattern `app.MapGet("/{name}.report", ...)` | [Routing](../05-MVC-Routing-and-Binding/02-Routing-Conventional-Attribute-Constraints.md) |
| Handler for a whole path (`app.Map` style) | `app.Map("/path", branch => branch.Run(...))` terminal middleware | [Request pipeline: Use, Run, Map](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |
| `HttpTaskAsyncHandler` | Everything is async by default | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `StaticFileHandler` | `UseStaticFiles()` | [Static files](../02-ASP-NET-Core-Basics/06-Static-Files.md) |
| `Response.Cache.SetMaxAge` | `[ResponseCache]` / output caching | [Response and output caching](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md) |
| `IRequiresSessionState` | `UseSession()` (session is opt-in for the whole app) | [Distributed caching](../07-Performance-and-Caching/02-Distributed-Caching-and-HybridCache.md) |

The CSV handler as a minimal API endpoint:

```csharp
app.MapGet("/export/orders.csv", async (IOrderRepository repo) =>
{
    var orders = await repo.GetAllAsync();
    var csv = "Id,Product,Total\n" + string.Concat(orders.Select(o => $"{o.Id},{o.Product},{o.Total}\n"));
    return Results.File(Encoding.UTF8.GetBytes(csv), "text/csv", "orders.csv");
});
// GET /export/orders.csv → downloads orders.csv
```

### 🔑 Key Takeaway

An HttpHandler **is the endpoint**: one per request, implements `ProcessRequest`, registered by path/extension. In ASP.NET Core use an **endpoint** (minimal API or controller) or a **terminal middleware**.

**Memory hook:** "**H**andler = **H**ere's your response."

---

## 4. HttpModule

### 🧭 In a Nutshell

An **HttpModule** ⭐ is a class that implements **`IHttpModule`** and **runs for every request** by subscribing to `HttpApplication` events (`BeginRequest`, `AuthenticateRequest`, `EndRequest`...). Many modules can run per request. Modules don't usually write the response; they **inspect or change** the request and response around the handler: logging, authentication, URL rewriting, adding headers, compression, error handling.

ASP.NET's own features are modules: `FormsAuthenticationModule`, `SessionStateModule`, `OutputCacheModule`, `UrlRoutingModule`.

```csharp
public interface IHttpModule
{
    void Init(HttpApplication app);   // subscribe to events here
    void Dispose();
}
```

### 🎯 Why Do We Need It?

A module gives you **one place for cross-cutting code** (code every request needs, like logging or security) instead of copying it into every page or controller. It also works for **non-.NET content** (images, static HTML) in IIS integrated mode, and it can be added to an app **through `web.config` only**, without recompiling the app.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: airport security checkpoints.** Every passenger (request) goes through passport control, baggage scan and boarding-pass check (modules) no matter which plane (handler) they board. Each checkpoint can stop a passenger (short-circuit) or add a stamp (header).

**Real project view:** a bank's Web Forms app has three custom modules: one adds security headers (`X-Frame-Options`, HSTS), one blocks IP addresses outside the corporate network, one logs request duration. They are reused in five other internal sites by copying a DLL and a `web.config` entry.

What goes wrong if done carelessly:
- **Storing request data in module fields:** IIS keeps a **pool of `HttpApplication` instances**, and one module instance per application instance serves many requests one after another. Fields leak data between requests; use `HttpContext.Items`.
- **Subscribing in the wrong event:** reading `Session` in `BeginRequest` gives `null`; reading `User` before `AuthenticateRequest` gives an anonymous user.

### 💻 Code Examples

**Simplest example: a module that adds a header to every response.**

```csharp
public class PoweredByModule : IHttpModule
{
    public void Init(HttpApplication app)
    {
        app.BeginRequest += (sender, e) =>
        {
            var ctx = ((HttpApplication)sender).Context;
            ctx.Response.AddHeader("X-Powered-By", "LegacyApp");
        };
    }
    public void Dispose() { }
}
```

```xml
<!-- web.config (IIS 7+ integrated mode) -->
<system.webServer>
  <modules>
    <add name="PoweredBy" type="MyApp.PoweredByModule, MyApp" />
  </modules>
</system.webServer>
<!-- Every response: X-Powered-By: LegacyApp -->
```

**Fuller example: request timing + IP blocking (short-circuit).**

```csharp
public class TimingAndIpModule : IHttpModule
{
    private static readonly HashSet<string> Blocked = new HashSet<string> { "10.0.0.66" };

    public void Init(HttpApplication app)
    {
        app.BeginRequest += OnBegin;
        app.EndRequest   += OnEnd;
    }

    private void OnBegin(object sender, EventArgs e)
    {
        var app = (HttpApplication)sender;
        var ctx = app.Context;

        if (Blocked.Contains(ctx.Request.UserHostAddress))
        {
            ctx.Response.StatusCode = 403;
            app.CompleteRequest();          // 1. skip the handler, jump to EndRequest
            return;
        }
        ctx.Items["sw"] = Stopwatch.StartNew();   // 2. per-request state in Items, not a field
    }

    private void OnEnd(object sender, EventArgs e)
    {
        var ctx = ((HttpApplication)sender).Context;
        if (ctx.Items["sw"] is Stopwatch sw)
            Trace.WriteLine($"{ctx.Request.RawUrl} -> {ctx.Response.StatusCode} in {sw.ElapsedMilliseconds} ms");
    }

    public void Dispose() { }
}
// Output (trace): /orders -> 200 in 34 ms
// Request from 10.0.0.66 → 403, handler never runs
```

Step by step:
1. `Init` runs once per `HttpApplication` instance; it only subscribes to events.
2. `BeginRequest` fires first. A blocked IP gets 403 and `CompleteRequest()` skips straight to `EndRequest`.
3. The stopwatch goes into `ctx.Items`, which belongs to this request only.
4. `EndRequest` always fires, so the timing is logged even for errors and blocked requests.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IHttpModule.Init(app)` | Called when the module is created; subscribe to events here. |
| `IHttpModule.Dispose()` | Clean up when the app shuts down. |
| `app.BeginRequest += ...` | Run code at the start of every request. |
| `app.AuthenticateRequest += ...` | Run code when the user is being identified (custom auth). |
| `app.EndRequest += ...` | Run code at the end of every request (always runs). |
| `app.PreSendRequestHeaders += ...` | Last chance to change headers. |
| `app.Error += ...` | React to unhandled exceptions. |
| `app.CompleteRequest()` | Stop the pipeline early and jump to `EndRequest` (short-circuit). |
| `<modules><add name type/>` | Registers the module (`system.webServer` for integrated mode; `system.web/httpModules` for classic mode). |
| `preCondition="managedHandler"` | Only run the module for ASP.NET requests, not static files. |

**HttpModule vs HttpHandler ⭐**

| | HttpModule | HttpHandler |
|---|---|---|
| Interface | `IHttpModule` | `IHttpHandler` |
| How many per request | Many | Exactly one |
| When it runs | At pipeline events (before and after the handler) | In the middle, to make the response |
| Job | Cross-cutting: log, auth, headers, rewrite | Produce the content |
| Selected by | Registered once, runs for every request | URL path / extension / verb |
| ASP.NET Core equivalent | Middleware | Endpoint / terminal middleware |

### 🏢 Where It's Used in Real Projects

**1. Security headers for every page and file:**

```csharp
app.PreSendRequestHeaders += (s, e) =>
{
    var r = ((HttpApplication)s).Context.Response;
    r.Headers["X-Frame-Options"] = "DENY";
    r.Headers.Remove("Server");
};
```

**2. Custom API-key authentication** in `AuthenticateRequest`:

```csharp
app.AuthenticateRequest += (s, e) =>
{
    var ctx = ((HttpApplication)s).Context;
    if (ctx.Request.Headers["X-Api-Key"] == ConfigurationManager.AppSettings["ApiKey"])
        ctx.User = new GenericPrincipal(new GenericIdentity("api-client"), new[] { "Api" });
};
```

### 🔄 What Replaces It in ASP.NET Core

HttpModules **and** their events are replaced by **middleware**: a class or lambda that runs code before and after `next()`. Instead of choosing an event, you choose a **position** in `Program.cs`.

| HttpModule world | ASP.NET Core replacement | Covered in |
|---|---|---|
| `IHttpModule` class | Middleware class with `InvokeAsync(HttpContext)` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `BeginRequest` / `EndRequest` | Code before / after `await next(context)` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| Event order chosen by IIS | Order of `app.Use...` calls | [Middleware ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |
| `app.CompleteRequest()` | Don't call `next` (short-circuit) | [Request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |
| `<modules>` in `web.config` | `app.UseMiddleware<T>()` in `Program.cs` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `AuthenticateRequest` module | Authentication handler + `UseAuthentication()` | [08-Security](../../08-Security/README.md) |
| `Error` event | `UseExceptionHandler` / `IExceptionHandler` | [Exception handling](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) |
| `PreSendRequestHeaders` | `context.Response.OnStarting(...)` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| Module for MVC-only concerns | MVC filter | [Filters and middleware vs filters](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md) |
| URL Rewrite module | `UseRewriter()` | [Request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |

The timing and IP module as ASP.NET Core middleware:

```csharp
public class TimingAndIpMiddleware(RequestDelegate next, ILogger<TimingAndIpMiddleware> logger)
{
    private static readonly HashSet<string> Blocked = ["10.0.0.66"];

    public async Task InvokeAsync(HttpContext context)
    {
        if (Blocked.Contains(context.Connection.RemoteIpAddress?.ToString() ?? ""))
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            return;                                   // like CompleteRequest()
        }

        var sw = Stopwatch.StartNew();                // "BeginRequest"
        await next(context);                          // handler / endpoint runs here
        logger.LogInformation("{Path} -> {Status} in {Ms} ms",   // "EndRequest"
            context.Request.Path, context.Response.StatusCode, sw.ElapsedMilliseconds);
    }
}

// Program.cs
app.UseMiddleware<TimingAndIpMiddleware>();
// Output (log): /orders -> 200 in 34 ms
```

### 🤔 Which One Should I Use?

When moving legacy code, ask what the old component **did**:

```mermaid
flowchart TD
    A["Legacy component"] --> B{"Did it write the whole response?"}
    B -->|"Yes (IHttpHandler / .ashx)"| C["Endpoint: MapGet or controller action"]
    B -->|"No, it ran on every request"| D{"Needs MVC details (action, model)?"}
    D -->|"Yes"| E["MVC filter"]
    D -->|"No (IHttpModule)"| F["Middleware"]
    A --> G{"Used HttpContext.Current?"}
    G -->|"Yes"| H["Inject IHttpContextAccessor or pass HttpContext"]
```

### 🔑 Key Takeaway

An HttpModule runs **on every request** by hooking pipeline events; many can run per request. In ASP.NET Core it becomes **middleware**, and the event you picked becomes the **position** in `Program.cs`.

**Memory hook:** "**M**odules **M**onitor every request; **H**andlers **H**and back the response." Both became **middleware** in Core.

---

## Common Mistakes and Gotchas

### The Classic ASP.NET Request Pipeline

- Reading `Session` too early. It is only available after `AcquireRequestState`.
- Heavy modules running for every static file in integrated mode. Use `preCondition="managedHandler"` or check the path.
- Expecting `Application_Start` to run once per server forever. It runs every time the **app pool recycles** (by default every 29 hours, or on `web.config` changes).

### HttpContext in Classic ASP.NET

- Using `HttpContext.Current` inside `Task.Run` or a background thread. It is `null` there.

```csharp
// ❌ null on the background thread
Task.Run(() => Log(HttpContext.Current.Request.Url));

// ✅ Capture what you need first
var url = HttpContext.Current.Request.Url;
Task.Run(() => Log(url));
```

- Putting `HttpContext.Current` in business classes. They become untestable and block migration. Pass values in or inject an abstraction.
- In ASP.NET Core, storing `HttpContext` in a field of a singleton. The context belongs to one request; use `IHttpContextAccessor` and read it per call.

### HttpHandler

- `IsReusable = true` with instance fields. Requests overwrite each other's data.

```csharp
// ❌ Shared instance, shared field
public class BadHandler : IHttpHandler
{
    private int _id;
    public void ProcessRequest(HttpContext c) { _id = int.Parse(c.Request["id"]); /* ... */ }
    public bool IsReusable => true;
}

// ✅ Use locals (or return false)
public class GoodHandler : IHttpHandler
{
    public void ProcessRequest(HttpContext c) { int id = int.Parse(c.Request["id"]); /* ... */ }
    public bool IsReusable => true;
}
```

- Forgetting `IRequiresSessionState`, then wondering why `context.Session` is `null`.
- Registering in `system.web/httpHandlers` only. IIS 7+ integrated mode reads `system.webServer/handlers`.

### HttpModule

- Keeping per-request data in module fields. Use `HttpContext.Items`.
- Calling `Response.End()` to stop a request. It throws `ThreadAbortException`; use `app.CompleteRequest()`.
- Migrating every module to an MVC filter. If it ran for every request (including static files), it should be **middleware**, not a filter.

---

## Try It Yourself

1. **(Easy)** Write a classic `IHttpModule` that adds `X-Request-Id` (a new GUID) to every response, and show the `web.config` entry. Then write the ASP.NET Core middleware version.
2. **(Easy)** Convert this `.ashx` handler to an ASP.NET Core minimal API endpoint: it returns `text/plain` "pong" for `GET /ping.ashx`.
3. **(Medium)** A legacy service class calls `HttpContext.Current.User.Identity.Name` to stamp `CreatedBy` on records. Refactor it for ASP.NET Core so it is testable.

### Answers

1.
```csharp
// Classic
public class RequestIdModule : IHttpModule
{
    public void Init(HttpApplication app) =>
        app.BeginRequest += (s, e) =>
            ((HttpApplication)s).Context.Response.AddHeader("X-Request-Id", Guid.NewGuid().ToString());
    public void Dispose() { }
}
```

```xml
<system.webServer>
  <modules>
    <add name="RequestId" type="MyApp.RequestIdModule, MyApp" />
  </modules>
</system.webServer>
```

```csharp
// ASP.NET Core (Program.cs)
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Request-Id"] = Guid.NewGuid().ToString();
    await next(context);
});
// Response header: X-Request-Id: 3f2a...
```

2.
```csharp
app.MapGet("/ping.ashx", () => Results.Text("pong", "text/plain"));
// Better: also offer a clean URL
app.MapGet("/ping", () => "pong");
// GET /ping.ashx → pong
```

3.
```csharp
public interface ICurrentUser { string Name { get; } }

public class HttpCurrentUser(IHttpContextAccessor accessor) : ICurrentUser
{
    public string Name => accessor.HttpContext?.User.Identity?.Name ?? "system";
}

public class OrderService(ICurrentUser user)
{
    public Order Create(string product) => new() { Product = product, CreatedBy = user.Name };
}

// Program.cs
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<ICurrentUser, HttpCurrentUser>();
builder.Services.AddScoped<OrderService>();

// Unit test: new OrderService(new FakeUser("ana")).Create("Mouse").CreatedBy == "ana"
```

---

## Interview Questions

### Q1. What is the difference between an HttpHandler and an HttpModule? ⭐

> **Answer:** A **handler** (`IHttpHandler`) **produces the response** for a request; exactly one handler runs, chosen by URL path or extension. A **module** (`IHttpModule`) runs for **every** request by subscribing to pipeline events and does cross-cutting work (auth, logging, headers); many modules run per request. In ASP.NET Core, modules become **middleware** and handlers become **endpoints** or terminal middleware.

---

### Q2. What is `HttpContext`? ⭐

> **Answer:** An object created per request that holds everything about it: `Request`, `Response`, `User`, `Session`, `Items`, `Server`, `Cache`. All pipeline components share it. In classic ASP.NET it is `System.Web.HttpContext`; in ASP.NET Core it is the lighter `Microsoft.AspNetCore.Http.HttpContext`.

---

### Q3. What is `HttpContext.Current` and why doesn't ASP.NET Core have it? ⭐

> **Answer:** A static, thread-bound property that returns the current request's context from anywhere. It hides dependencies, breaks unit tests, is `null` on background threads and couples code to `System.Web`. ASP.NET Core removed it in favor of passing `HttpContext` explicitly (middleware parameter, controller property) or injecting **`IHttpContextAccessor`** when a service really needs it.

---

### Q4. List the main events of the classic ASP.NET pipeline in order.

> **Answer:** `BeginRequest` → `AuthenticateRequest` → `AuthorizeRequest` → `ResolveRequestCache` → `MapRequestHandler` → `AcquireRequestState` → `PreRequestHandlerExecute` → **handler runs** → `PostRequestHandlerExecute` → `ReleaseRequestState` → `UpdateRequestCache` → `LogRequest` → `EndRequest`. `Error` fires on unhandled exceptions.

---

### Q5. What is `Global.asax`?

> **Answer:** A file whose class inherits `HttpApplication`. Methods named `Application_Start`, `Application_BeginRequest`, `Application_Error`, `Session_Start` etc. are wired to pipeline and app events automatically. It is like an app-wide module. In ASP.NET Core, startup code goes in `Program.cs`, and per-request or error logic goes into middleware.

---

### Q6. What is an `.ashx` file?

> **Answer:** A **generic handler**: a lightweight `IHttpHandler` with its own URL, used for images, downloads, AJAX responses or feeds without the page lifecycle. It needs no `web.config` entry. In ASP.NET Core use a minimal API endpoint instead.

---

### Q7. What does `IsReusable` mean on an HttpHandler?

> **Answer:** If `true`, ASP.NET can keep one handler instance and reuse it for many requests. That is only safe when the handler has **no per-request instance state**. If it stores request data in fields, return `false` (or, better, use local variables).

---

### Q8. Why is `Session` null in my handler or module?

> **Answer:** In a **handler**, you must implement `IRequiresSessionState` (or `IReadOnlySessionState`) so ASP.NET loads Session. In a **module**, you must use an event **after** `AcquireRequestState` (for example `PreRequestHandlerExecute`), because Session isn't loaded in `BeginRequest`.

---

### Q9. How do you register a module or handler in IIS?

> **Answer:** In `web.config`. For IIS 7+ **integrated mode**: `<system.webServer><modules>` and `<system.webServer><handlers>`. For **classic mode** (IIS 6 style): `<system.web><httpModules>` and `<system.web><httpHandlers>`. In ASP.NET Core everything is registered in code in `Program.cs`.

---

### Q10. How do you migrate an HttpModule to ASP.NET Core? ⭐

> **Answer:** Rewrite it as **middleware**: a class with a `RequestDelegate next` constructor parameter and `InvokeAsync(HttpContext)`. Code in `BeginRequest` goes **before** `await next(context)`; code in `EndRequest` goes **after** it. Replace `CompleteRequest()` with simply not calling `next`. Register it with `app.UseMiddleware<T>()` at the right position. See [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md).

---

### Q11. How do you migrate an HttpHandler to ASP.NET Core?

> **Answer:** Turn it into an **endpoint**: `app.MapGet("/path", ...)` for simple cases, a controller action for bigger ones, or a terminal middleware with `app.Map("/path", b => b.Run(...))` if it must own a whole path. Replace `Response.Write` with `Results.*` or `await Response.WriteAsync`, and `Server.MapPath` with `IWebHostEnvironment`.

---

### Q12. What is the difference between IIS integrated and classic pipeline mode?

> **Answer:** In **integrated** mode (IIS 7+ default), the IIS and ASP.NET pipelines are one: ASP.NET modules run for every request, including static files. In **classic** mode, IIS and ASP.NET have separate pipelines and ASP.NET only sees requests mapped to its ISAPI extension (like `.aspx`), so modules can't protect static content.

---

### Q13. What is the difference between `HttpContext.Items` and `Session`?

> **Answer:**

| | `Items` | `Session` |
|---|---|---|
| Lifetime | One request | Many requests for one user |
| Stored | Memory, per request | Server (InProc, State Server, SQL) keyed by cookie |
| Typical use | Pass data from a module to the handler | Shopping cart, wizard steps |
| ASP.NET Core | `HttpContext.Items` (same) | `ISession` with `AddSession()` |

---

Prev: [ASP.NET Web API 2 and OWIN / Katana](01-Web-API-2-and-OWIN-Katana.md) · Next: [WCF and ASMX Web Services](03-WCF-and-ASMX-Web-Services.md)

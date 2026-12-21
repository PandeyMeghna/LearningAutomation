# ASP.NET Web API 2 and OWIN / Katana

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. ASP.NET Web API 2](#1-aspnet-web-api-2)
- [2. OWIN and Katana](#2-owin-and-katana)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Before ASP.NET Core existed (2016), .NET teams built HTTP APIs with **ASP.NET Web API 2** on the Windows-only **.NET Framework**. Many banks, insurers, factories and government systems still run these APIs today, and companies hire developers to maintain them or move them to modern .NET. Web API 2 also gave us **OWIN** and **Katana**, an early attempt to break ASP.NET free from IIS. That idea grew into the ASP.NET Core **middleware pipeline** you use today. Knowing the old stack helps you read legacy code, plan a migration, and answer "what changed between ASP.NET and ASP.NET Core?" in interviews.

This note covers:
- **ASP.NET Web API 2**: controllers, routing, `WebApiConfig`, `HttpResponseMessage`, `IHttpActionResult`, filters, and how dependency injection was wired.
- **OWIN and Katana**: the OWIN specification, Microsoft's Katana implementation, the `Startup` class with `IAppBuilder`, and self-hosting outside IIS.
- For each one: **what replaces it in ASP.NET Core** and a short migration mapping table.

**Summary to remember:** Web API 2 = REST APIs on .NET Framework, separate from MVC 5, usually hosted in IIS. OWIN = a **standard contract** between a web server and a web app; Katana = Microsoft's **implementation** of it. In ASP.NET Core, MVC and Web API are **one framework**, and OWIN's pipeline idea became **built-in middleware** on **Kestrel**.

**Before you read this:** the .NET Framework vs .NET Core story ([.NET versions](../01-Runtime-Fundamentals/03-DotNet-Versions-Framework-Core-LTS-STS.md)) and basic REST ideas ([03-Web-API/01-REST-and-HTTP](../../03-Web-API/01-REST-and-HTTP/README.md)). Knowing the ASP.NET Core [request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) makes the comparisons easier.

---

## 1. ASP.NET Web API 2

### 🧭 In a Nutshell

**ASP.NET Web API 2** (released 2013 with Visual Studio 2013, namespace `System.Web.Http`) is a framework for building **HTTP services** (REST APIs) on the **.NET Framework 4.5+**. You write classes that inherit from **`ApiController`**; each public method is an **action** that handles an HTTP verb (GET, POST, PUT, DELETE). Web API turns the return value into JSON or XML using **formatters** (classes that serialize objects to a response body).

Key pieces:

| Piece | What it is |
|---|---|
| ⭐ `ApiController` | Base class for API controllers (MVC 5 used a **different** `Controller` class). |
| `WebApiConfig.Register` | A static method in `App_Start` where you set up routes, formatters and filters. |
| `Global.asax` | The app's startup file in IIS; it calls `GlobalConfiguration.Configure(WebApiConfig.Register)`. |
| ⭐ `IHttpActionResult` | Return type for actions (`Ok()`, `NotFound()`, `BadRequest()`), new in version 2. |
| `HttpResponseMessage` | The raw HTTP response object, used before `IHttpActionResult` and still common. |
| Attribute routing | `[Route]` and `[RoutePrefix]` on controllers, the big new feature of version 2. |

```mermaid
flowchart LR
    C["Client"] --> IIS["IIS + System.Web"]
    IIS --> R["Web API routing"]
    R --> F["Filters (auth, action, exception)"]
    F --> A["ApiController action"]
    A --> FM["Formatter: JSON.NET or XML"]
    FM --> C
```

### 🎯 Why Do We Need It?

Web API 2 gave .NET Framework teams:

1. **A clean way to build REST APIs.** Before it, people abused MVC controllers returning `JsonResult`, or used heavyweight WCF services. Web API was designed for HTTP from day one: verbs, status codes, headers and content negotiation (picking JSON or XML from the `Accept` header).
2. **Attribute routing.** Routes such as `api/orders/{id}/items` live right next to the code instead of in one giant route table.
3. **Testable actions.** `IHttpActionResult` and `HttpRequestMessage` made actions easy to unit test without IIS.

Today you need to know it because **legacy systems still run it**. Without this knowledge you can't fix bugs in them, and you can't plan a safe move to ASP.NET Core.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an old but reliable delivery van.** Web API 2 still delivers parcels (requests) every day, but it only runs on one kind of road (Windows + IIS + .NET Framework), and spare parts (new features) stopped coming years ago. ASP.NET Core is the new van: same job, runs on any road, faster and still getting updates.

**Real project view:** an insurance company has a claims API on Web API 2, hosted in IIS on Windows Server 2016, with Unity or Autofac for DI and `log4net` for logging. New features are written in an ASP.NET Core service, and the old API is migrated **one controller at a time** behind a reverse proxy (YARP), so clients never see a break.

What goes wrong if you treat it like ASP.NET Core:
- **Mixing up namespaces:** using `System.Web.Mvc.HttpGetAttribute` on an `ApiController` silently does nothing; Web API needs `System.Web.Http.HttpGetAttribute`. The action then answers the wrong verb.
- **Deadlocks:** calling `.Result` on an async method inside Web API 2 can deadlock, because classic ASP.NET has a **SynchronizationContext** (a "return to the original request thread" rule). ASP.NET Core removed it.

### 💻 Code Examples

**Simplest example: a Web API 2 controller.**

```csharp
using System.Web.Http;

public class ProductsController : ApiController
{
    // GET api/products/5
    public IHttpActionResult Get(int id)
    {
        if (id <= 0) return BadRequest("id must be positive");
        return Ok(new { Id = id, Name = "Keyboard" });
    }
}
// GET api/products/5   → 200 {"Id":5,"Name":"Keyboard"}
// GET api/products/0   → 400 {"Message":"id must be positive"}
```

Notice there is no `[HttpGet]`: by **convention**, Web API matched methods whose names **start with** `Get`, `Post`, `Put` or `Delete` to that verb.

**Startup wiring: `Global.asax` and `WebApiConfig`.**

```csharp
// Global.asax.cs
public class WebApiApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        GlobalConfiguration.Configure(WebApiConfig.Register);
    }
}

// App_Start/WebApiConfig.cs
public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        config.MapHttpAttributeRoutes();                      // 1. enable [Route] attributes

        config.Routes.MapHttpRoute(                           // 2. conventional route
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional });

        config.Formatters.Remove(config.Formatters.XmlFormatter);   // 3. JSON only
        config.Filters.Add(new AuthorizeAttribute());               // 4. global filter
    }
}
```

**Fuller example: attribute routing, async, and `HttpResponseMessage`.**

```csharp
[RoutePrefix("api/orders")]
public class OrdersController : ApiController
{
    private readonly IOrderService _orders;
    public OrdersController(IOrderService orders) => _orders = orders;   // needs a DI resolver (see below)

    [HttpGet, Route("{id:int}")]
    public async Task<IHttpActionResult> GetById(int id)
    {
        var order = await _orders.FindAsync(id);
        return order == null ? (IHttpActionResult)NotFound() : Ok(order);
    }

    [HttpPost, Route("")]
    public async Task<HttpResponseMessage> Create([FromBody] OrderDto dto)
    {
        if (!ModelState.IsValid)
            return Request.CreateErrorResponse(HttpStatusCode.BadRequest, ModelState);

        var created = await _orders.CreateAsync(dto);
        var response = Request.CreateResponse(HttpStatusCode.Created, created);
        response.Headers.Location = new Uri(Request.RequestUri, created.Id.ToString());
        return response;
    }
}
// POST api/orders {"product":"Mouse"} → 201 Created, Location: /api/orders/42
```

Step by step:
1. `[RoutePrefix]` + `[Route("{id:int}")]` builds the URL `api/orders/5`; `:int` is a **route constraint** (only matches numbers).
2. The controller asks for `IOrderService` in its constructor. Web API 2 has **no built-in DI container**; a package such as `Unity.WebAPI` or `Autofac.WebApi2` must set `config.DependencyResolver`.
3. `ModelState.IsValid` checks data annotations on `OrderDto`. Unlike ASP.NET Core's `[ApiController]`, Web API 2 does **not** return 400 automatically; you check by hand.
4. `Request.CreateResponse` builds a raw `HttpResponseMessage` so you can set the `Location` header.

**Wiring DI with Autofac (the usual legacy pattern):**

```csharp
var builder = new ContainerBuilder();
builder.RegisterApiControllers(Assembly.GetExecutingAssembly());
builder.RegisterType<OrderService>().As<IOrderService>().InstancePerRequest();
config.DependencyResolver = new AutofacWebApiDependencyResolver(builder.Build());
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `GlobalConfiguration.Configure(...)` | Runs your setup method once when the IIS app starts. |
| `config.MapHttpAttributeRoutes()` | Turns on `[Route]` attributes. Forget it and every attribute route returns 404. |
| `config.Routes.MapHttpRoute(...)` | Adds a conventional (template-based) route. |
| `config.Formatters` | The list of serializers (JSON.NET, XML) used for content negotiation. |
| `config.Filters.Add(...)` | Registers a filter for every action (global filter). |
| `config.DependencyResolver` | The hook where a DI container plugs in. |
| `config.MessageHandlers.Add(...)` | Adds a **`DelegatingHandler`**, Web API's own mini-pipeline for every request. |
| `Ok()`, `NotFound()`, `BadRequest()`, `Created()` | Helper methods returning `IHttpActionResult`. |
| `Request.CreateResponse(status, value)` | Builds an `HttpResponseMessage` by hand. |
| `ModelState.IsValid` | True when model binding and validation passed. |

**Message handlers ⭐** were Web API 2's version of middleware (they still exist on the client side as `HttpClient` handlers):

```csharp
public class ApiKeyHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        if (!request.Headers.Contains("X-Api-Key"))
            return request.CreateResponse(HttpStatusCode.Unauthorized);
        return await base.SendAsync(request, ct);   // pass on to the next handler / controller
    }
}
// config.MessageHandlers.Add(new ApiKeyHandler());
```

### 🏢 Where It's Used in Real Projects

**1. Global exception logging in a legacy API.** Web API 2 has `ExceptionLogger` and `ExceptionHandler` services to catch everything in one place.

```csharp
public class Log4NetExceptionLogger : ExceptionLogger
{
    private static readonly ILog Log = LogManager.GetLogger("Api");
    public override void Log(ExceptionLoggerContext context)
        => Log.Error($"Unhandled error on {context.Request.RequestUri}", context.Exception);
}
// config.Services.Add(typeof(IExceptionLogger), new Log4NetExceptionLogger());
```

**2. Strangler migration to ASP.NET Core.** A YARP reverse proxy (written in ASP.NET Core) sends migrated routes to the new app and everything else to the old IIS site.

```csharp
// New ASP.NET Core front door (Program.cs)
builder.Services.AddReverseProxy().LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
app.MapControllers();          // routes already moved to ASP.NET Core
app.MapReverseProxy();         // everything else forwarded to the old Web API 2 site
```

### 🔄 What Replaces It in ASP.NET Core

In ASP.NET Core, **MVC and Web API merged**: one `ControllerBase` class, one routing system, one filter pipeline, built-in DI, and it runs cross-platform on Kestrel.

| Web API 2 (.NET Framework) | ASP.NET Core replacement | Covered in |
|---|---|---|
| `ApiController` | `ControllerBase` + `[ApiController]` | [MVC pattern, controllers and actions](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md), [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `Global.asax` + `WebApiConfig.Register` | `Program.cs` with `WebApplicationBuilder` | [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) |
| `MapHttpRoute`, `MapHttpAttributeRoutes` | `MapControllers()`, `[Route]`, `MapControllerRoute` | [Routing](../05-MVC-Routing-and-Binding/02-Routing-Conventional-Attribute-Constraints.md) |
| `IHttpActionResult`, `HttpResponseMessage` | `IActionResult`, `ActionResult<T>`, `Results.*` | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `[FromBody]`, `[FromUri]` | `[FromBody]`, `[FromQuery]`, `[FromRoute]` | [Model binding](../05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md) |
| Manual `ModelState.IsValid` check | Automatic 400 with `[ApiController]` | [Validation](../05-MVC-Routing-and-Binding/04-Validation-DataAnnotations-FluentValidation.md) |
| `System.Web.Http.Filters` | MVC filters (`IAsyncActionFilter` etc.) | [Filters](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md) |
| `DelegatingHandler` (server side) | Middleware | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `ExceptionLogger` / `ExceptionHandler` | `UseExceptionHandler`, `IExceptionHandler` | [Exception handling](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) |
| `DependencyResolver` + Unity/Autofac | Built-in `IServiceCollection` | [DI basics](../03-Dependency-Injection/01-DI-IoC-DIP-and-Injection-Types.md) |
| `web.config` `appSettings` | `appsettings.json` + `IConfiguration` | [Configuration](../02-ASP-NET-Core-Basics/03-launchSettings-Environments-and-Configuration.md) |
| JSON.NET (Newtonsoft) default | `System.Text.Json` default | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |

The same `OrdersController.GetById` in ASP.NET Core:

```csharp
[ApiController]
[Route("api/orders")]
public class OrdersController(IOrderService orders) : ControllerBase
{
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> GetById(int id)
        => await orders.FindAsync(id) is { } order ? Ok(order) : NotFound();
}
// Program.cs: builder.Services.AddControllers(); ... app.MapControllers();
```

### 🔑 Key Takeaway

Web API 2 is the **.NET Framework** way to build REST APIs: `ApiController`, `WebApiConfig`, `IHttpActionResult`, no built-in DI, hosted in IIS. ASP.NET Core merges it with MVC into `ControllerBase` with built-in DI and middleware.

**Memory hook:** "Web API 2 = **two** frameworks (MVC + Web API) on **one** OS. ASP.NET Core = **one** framework on **every** OS."

---

## 2. OWIN and Katana

### 🧭 In a Nutshell

- **OWIN** ⭐ (Open Web Interface for .NET) is a **specification**, not a library. It defines a tiny contract between a **web server** and a **web application** so either side can be swapped. The whole contract is one delegate (a function type):

```csharp
// The OWIN "AppFunc": take the environment dictionary, return a Task
using AppFunc = Func<IDictionary<string, object>, Task>;
```

  The dictionary (the **environment**) holds everything about the request and response with standard keys such as `"owin.RequestPath"`, `"owin.RequestMethod"` and `"owin.ResponseBody"`.

- **Katana** ⭐ is **Microsoft's implementation** of OWIN (NuGet packages `Microsoft.Owin.*`). It adds friendly wrappers (`IOwinContext`, `IAppBuilder`), middleware for authentication (cookies, OAuth, OpenID Connect), and hosts:
  - **`Microsoft.Owin.Host.SystemWeb`**: run the OWIN pipeline **inside IIS**.
  - **`Microsoft.Owin.SelfHost` / `HttpListener`**: run it in a **console app or Windows service**, no IIS at all.

```mermaid
flowchart LR
    S["Host / server (IIS, HttpListener)"] -->|"environment dictionary"| M1["Middleware 1 (logging)"]
    M1 --> M2["Middleware 2 (auth)"]
    M2 --> APP["App framework (Web API, SignalR 2)"]
```

### 🎯 Why Do We Need It?

OWIN and Katana gave .NET Framework developers:

1. **Freedom from IIS and `System.Web`.** Classic ASP.NET was glued to IIS through the huge `System.Web.dll`. OWIN let you **self-host** a Web API in a console app or Windows service.
2. **A composable pipeline.** Small middleware components (logging, auth, CORS) could be chained in a `Startup` class, in the order you choose.
3. **Shared components.** Any OWIN middleware worked with any OWIN framework (Web API 2, SignalR 2, Nancy).

Without OWIN, every cross-cutting feature had to be an IIS `HttpModule` (see [HttpModule](02-HttpHandler-HttpModule-HttpContext.md)), and you couldn't run your API without IIS. Today you meet Katana mainly in **legacy auth code** (`app.UseCookieAuthentication`, `app.UseOAuthBearerTokens`) and self-hosted services.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a standard power socket.**
- **OWIN** is the **socket standard** (the shape of the plug).
- **Katana** is **one brand of socket and extension cord** that follows the standard.
- **Middleware** are **adapters** you plug in a chain: surge protector, then timer, then the lamp (your app).
- Because everyone follows the standard, you can move the lamp to a different house (host) and it still works.

**Real project view:** a logistics company runs a Web API 2 service **self-hosted in a Windows service** with Katana, so warehouse PCs don't need IIS installed. Authentication uses Katana's `UseOAuthBearerTokens` to issue tokens to handheld scanners.

What goes wrong if done carelessly:
- **Wrong middleware order:** putting `UseWebApi` before `UseCookieAuthentication` means Web API runs before the user is identified, so every request looks anonymous (401s everywhere).
- **Mixing `HttpContext.Current` into OWIN code:** in a self-hosted app there is **no** `System.Web`, so `HttpContext.Current` is `null` and the code crashes with `NullReferenceException`.

### 💻 Code Examples

**Simplest example: a Katana `Startup` class.**

```csharp
using Owin;
using Microsoft.Owin;

[assembly: OwinStartup(typeof(MyApp.Startup))]   // tells Katana which class to use

namespace MyApp
{
    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.Run(context =>
            {
                context.Response.ContentType = "text/plain";
                return context.Response.WriteAsync("Hello from OWIN");
            });
        }
    }
}
// GET / → Hello from OWIN
```

**Fuller example: middleware chain + Web API 2, self-hosted in a console app.**

```csharp
using Microsoft.Owin.Hosting;
using Owin;
using System.Web.Http;

public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        // 1. Inline middleware: time every request
        app.Use(async (context, next) =>
        {
            var sw = Stopwatch.StartNew();
            await next();                                   // call the rest of the pipeline
            Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds} ms");
        });

        // 2. Branch: only /health goes here
        app.Map("/health", health => health.Run(ctx => ctx.Response.WriteAsync("OK")));

        // 3. Web API 2 on top of OWIN
        var config = new HttpConfiguration();
        config.MapHttpAttributeRoutes();
        app.UseWebApi(config);                              // package: Microsoft.AspNet.WebApi.Owin
    }
}

class Program
{
    static void Main()
    {
        using (WebApp.Start<Startup>("http://localhost:9000"))   // package: Microsoft.Owin.SelfHost
        {
            Console.WriteLine("Listening on http://localhost:9000");
            Console.ReadLine();
        }
    }
}
// GET /health        → OK          console: /health took 1 ms
// GET /api/products  → JSON        console: /api/products took 12 ms
```

Step by step:
1. `WebApp.Start<Startup>` starts an `HttpListener`-based server and calls `Startup.Configuration`.
2. Each `app.Use` adds a middleware; `next()` passes control to the next one, exactly like ASP.NET Core.
3. `app.Map("/health", ...)` creates a **branch** pipeline for one path.
4. `app.UseWebApi(config)` makes Web API 2 the last stage of the pipeline.

**Raw OWIN (no Katana helpers) to see the real contract:**

```csharp
app.Use(new Func<AppFunc, AppFunc>(next => async env =>
{
    var path = (string)env["owin.RequestPath"];
    if (path == "/ping")
    {
        var body = (Stream)env["owin.ResponseBody"];
        var bytes = Encoding.UTF8.GetBytes("pong");
        await body.WriteAsync(bytes, 0, bytes.Length);
        return;                                   // short-circuit: don't call next
    }
    await next(env);
}));
// GET /ping → pong
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[assembly: OwinStartup(typeof(Startup))]` | Points Katana at your startup class (otherwise it looks for a class named `Startup`). |
| `IAppBuilder.Use(...)` | Adds a middleware that can run code before and after `next()`. |
| `IAppBuilder.Run(...)` | Adds a **terminal** middleware (the end of the line). |
| `IAppBuilder.Map(path, ...)` | Creates a branch pipeline for requests starting with a path. |
| `IAppBuilder.UseWebApi(config)` | Plugs Web API 2 into the OWIN pipeline. |
| `IOwinContext` | Friendly wrapper around the environment dictionary (`Request`, `Response`, `Authentication`). |
| `OwinMiddleware` | Base class for writing a middleware as a class with `Invoke(IOwinContext)`. |
| `WebApp.Start<T>(url)` | Self-hosts the pipeline at a URL. |
| `app.UseCookieAuthentication(...)` | Katana cookie login middleware. |
| `app.UseOAuthBearerTokens(...)` | Katana middleware that issues and checks bearer tokens. |

**Class-based Katana middleware** (compare it with ASP.NET Core's [custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md)):

```csharp
public class CorrelationIdMiddleware : OwinMiddleware
{
    public CorrelationIdMiddleware(OwinMiddleware next) : base(next) { }

    public override async Task Invoke(IOwinContext context)
    {
        var id = context.Request.Headers["X-Correlation-Id"] ?? Guid.NewGuid().ToString();
        context.Response.Headers["X-Correlation-Id"] = id;
        await Next.Invoke(context);
    }
}
// app.Use<CorrelationIdMiddleware>();
```

### 🏢 Where It's Used in Real Projects

**1. Legacy token authentication.** Many 2014–2018 APIs issue tokens with Katana's OAuth server.

```csharp
app.UseOAuthAuthorizationServer(new OAuthAuthorizationServerOptions
{
    TokenEndpointPath = new PathString("/token"),
    AccessTokenExpireTimeSpan = TimeSpan.FromHours(1),
    Provider = new MyOAuthProvider(),       // checks username/password
    AllowInsecureHttp = false
});
app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
```

In ASP.NET Core this becomes JWT bearer authentication plus an identity provider (Entra ID, Duende IdentityServer, Keycloak); see [08-Security](../../08-Security/README.md).

**2. Self-hosted API in a Windows service** (Topshelf + Katana). In modern .NET the same thing is a **Worker Service** with Kestrel and `UseWindowsService()`:

```csharp
// Modern replacement (Program.cs)
var builder = WebApplication.CreateBuilder(args);
builder.Host.UseWindowsService();       // package: Microsoft.Extensions.Hosting.WindowsServices
var app = builder.Build();
app.MapGet("/health", () => "OK");
app.Run();
```

### 🔄 What Replaces It in ASP.NET Core

ASP.NET Core took OWIN's **ideas** (pipeline of middleware, host independence, a `Startup` class) and built them in natively, with a strongly typed `HttpContext` instead of a dictionary. OWIN is still supported through a bridge (`app.UseOwin()` from `Microsoft.AspNetCore.Owin`), but almost nobody needs it.

| OWIN / Katana | ASP.NET Core replacement | Covered in |
|---|---|---|
| `Startup.Configuration(IAppBuilder app)` | `Program.cs` (or old `Startup.Configure(IApplicationBuilder)`) | [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) |
| `app.Use`, `app.Run`, `app.Map` | `app.Use`, `app.Run`, `app.Map` (same names) | [Request pipeline: Use, Run, Map](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |
| `OwinMiddleware` class | Convention middleware class or `IMiddleware` | [Custom middleware](../04-Middleware-and-Filters/02-Custom-Middleware.md) |
| `IOwinContext` / environment dictionary | `HttpContext` | [HttpContext](02-HttpHandler-HttpModule-HttpContext.md) |
| `Microsoft.Owin.SelfHost` / `HttpListener` | **Kestrel** (built-in, cross-platform) | [Hosting models, Kestrel, IIS](../02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) |
| `Microsoft.Owin.Host.SystemWeb` (in IIS) | ASP.NET Core Module (in-process or out-of-process) | [Hosting models, Kestrel, IIS](../02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) |
| Topshelf / self-host Windows service | Worker Service + `UseWindowsService()` | [Worker services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) |
| `UseCookieAuthentication`, `UseOAuthBearerTokens` | `AddAuthentication().AddCookie()` / `.AddJwtBearer()` | [08-Security](../../08-Security/README.md) |
| `UseStaticFiles` (Katana) | `app.UseStaticFiles()` | [Static files](../02-ASP-NET-Core-Basics/06-Static-Files.md) |

The timing middleware from above, in ASP.NET Core (almost identical):

```csharp
app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(context);
    app.Logger.LogInformation("{Path} took {Ms} ms", context.Request.Path, sw.ElapsedMilliseconds);
});
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Working on an OWIN / Katana app?"] --> B{"New feature or long-term plan?"}
    B -->|"Small bug fix"| C["Fix it in Katana, keep it stable"]
    B -->|"New feature or app must live 3+ years"| D["Migrate to ASP.NET Core middleware + Kestrel"]
    D --> E{"Big app?"}
    E -->|"Yes"| F["Strangler pattern with YARP, move route by route"]
    E -->|"No"| G["Rewrite Startup as Program.cs in one go"]
```

### 🔑 Key Takeaway

**OWIN** is a spec (one delegate + an environment dictionary); **Katana** is Microsoft's implementation with `IAppBuilder`, auth middleware and self-hosting. ASP.NET Core is OWIN's idea **built in**: `Use/Run/Map`, middleware and Kestrel.

**Memory hook:** "**OWIN** is the **O**utlet standard, **K**atana is the **K**it that plugs into it, ASP.NET Core **built the outlet into the wall**."

---

## Common Mistakes and Gotchas

### ASP.NET Web API 2

- Using MVC attributes on an `ApiController`. `System.Web.Mvc.HttpPost` is ignored by Web API; use `System.Web.Http.HttpPost`.
- Forgetting `config.MapHttpAttributeRoutes()`. All `[Route]` attributes return 404.
- Blocking on async code (`.Result`, `.Wait()`), which deadlocks under the classic ASP.NET `SynchronizationContext`.

```csharp
// ❌ Can deadlock in Web API 2 / MVC 5
public IHttpActionResult Get() => Ok(_service.GetAsync().Result);

// ✅ Async all the way
public async Task<IHttpActionResult> Get() => Ok(await _service.GetAsync());
```

- Expecting automatic 400 responses. Web API 2 has no `[ApiController]`; check `ModelState.IsValid` yourself (or in a global action filter).
- During migration, assuming JSON looks the same. Web API 2 used **Newtonsoft.Json** (PascalCase by default); ASP.NET Core uses **System.Text.Json** (camelCase). Clients can break. Use `AddNewtonsoftJson()` or set naming options during the transition.

### OWIN and Katana

- Wrong middleware order: authentication must be registered **before** `UseWebApi`.

```csharp
// ❌ Web API runs before the user is authenticated
app.UseWebApi(config);
app.UseCookieAuthentication(options);

// ✅ Identify the user first, then run the framework
app.UseCookieAuthentication(options);
app.UseWebApi(config);
```

- Using `HttpContext.Current` in a self-hosted OWIN app. It is `null` there; use `IOwinContext` (`Request.GetOwinContext()`).
- Missing `Microsoft.Owin.Host.SystemWeb` when running in IIS. The `Startup` class silently never runs.
- Calling OWIN "a Microsoft framework". OWIN is a **community specification**; Katana is Microsoft's implementation.

---

## Try It Yourself

1. **(Easy)** Convert this Web API 2 action to an ASP.NET Core controller action: `public IHttpActionResult Get(int id) { var p = _repo.Find(id); if (p == null) return NotFound(); return Ok(p); }`.
2. **(Easy)** Write a Katana inline middleware that adds the response header `X-Server: Katana` to every response, then write the same middleware for ASP.NET Core.
3. **(Medium)** A Web API 2 app registers `config.MessageHandlers.Add(new ApiKeyHandler())` that returns 401 when the header `X-Api-Key` is missing. Rewrite it as ASP.NET Core custom middleware and register it in `Program.cs`.

### Answers

1.
```csharp
[ApiController]
[Route("api/products")]
public class ProductsController(IProductRepository repo) : ControllerBase
{
    [HttpGet("{id:int}")]
    public ActionResult<Product> Get(int id)
        => repo.Find(id) is { } p ? Ok(p) : NotFound();
}
// GET api/products/1 → 200 {...}    GET api/products/999 → 404
```

2.
```csharp
// Katana
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Server"] = "Katana";
    await next();
});

// ASP.NET Core
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Server"] = "Kestrel";
    await next(context);
});
// Response headers: X-Server: Katana / X-Server: Kestrel
```

3.
```csharp
public class ApiKeyMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        if (!context.Request.Headers.ContainsKey("X-Api-Key"))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            return;                       // short-circuit
        }
        await next(context);
    }
}

// Program.cs
app.UseMiddleware<ApiKeyMiddleware>();
app.MapControllers();
// No header → 401; with header → controller runs
```

---

## Interview Questions

### Q1. What is ASP.NET Web API 2? ⭐

> **Answer:** A framework on the **.NET Framework** (namespace `System.Web.Http`) for building HTTP/REST services. Controllers inherit from `ApiController`, actions return `IHttpActionResult` or `HttpResponseMessage`, routes are set up in `WebApiConfig`, and it is usually hosted in IIS (or self-hosted through OWIN). Version 2 added attribute routing, `IHttpActionResult`, CORS support and OWIN hosting.

---

### Q2. What is the difference between ASP.NET MVC 5 and Web API 2?

> **Answer:** They were **two separate frameworks** with similar-looking but different types: MVC 5 (`System.Web.Mvc.Controller`) returned HTML views; Web API 2 (`System.Web.Http.ApiController`) returned data with content negotiation. They had separate routing, filters and DI hooks. In ASP.NET Core they are **unified**: `Controller` derives from `ControllerBase`, with one routing and filter system.

| | MVC 5 | Web API 2 | ASP.NET Core |
|---|---|---|---|
| Base class | `Controller` | `ApiController` | `ControllerBase` / `Controller` |
| Namespace | `System.Web.Mvc` | `System.Web.Http` | `Microsoft.AspNetCore.Mvc` |
| Returns | Views | Data | Both |

---

### Q3. What is `IHttpActionResult` and why was it added?

> **Answer:** An interface (Web API 2) with one method, `ExecuteAsync`, that builds an `HttpResponseMessage`. Helpers like `Ok()`, `NotFound()` and `BadRequest()` return it. It makes actions shorter and easier to unit test than building `HttpResponseMessage` by hand. Its ASP.NET Core equivalent is `IActionResult` / `ActionResult<T>`.

---

### Q4. How was dependency injection done in Web API 2?

> **Answer:** Web API 2 had **no built-in container**. You set `config.DependencyResolver` to an adapter from a third-party container (Unity, Autofac, Ninject, Simple Injector). ASP.NET Core has DI built in through `IServiceCollection`; see [DI basics](../03-Dependency-Injection/01-DI-IoC-DIP-and-Injection-Types.md).

---

### Q5. What is OWIN? ⭐

> **Answer:** **Open Web Interface for .NET**, a **specification** that decouples web servers from web applications. An OWIN app is a delegate `Func<IDictionary<string, object>, Task>` that receives an **environment dictionary** with standard keys for the request and response. Any OWIN-compliant server can host any OWIN-compliant app or middleware.

---

### Q6. What is the difference between OWIN and Katana? ⭐

> **Answer:** OWIN is the **standard** (the contract). Katana is **Microsoft's implementation** of it: the `Microsoft.Owin.*` packages with `IAppBuilder`, `IOwinContext`, hosts (SystemWeb, HttpListener, SelfHost) and middleware for authentication, CORS and static files.

---

### Q7. Why was OWIN created?

> **Answer:** Classic ASP.NET was tied to IIS and the large `System.Web.dll`, which made it slow to evolve, hard to self-host and hard to test. OWIN allowed **lightweight, modular, host-independent** apps: you could run Web API in a console app or Windows service and compose small middleware components.

---

### Q8. How does ASP.NET Core relate to OWIN? ⭐

> **Answer:** ASP.NET Core is the **successor** of OWIN/Katana's ideas: a middleware pipeline (`Use`, `Run`, `Map`), host independence (Kestrel, IIS, Docker) and a startup class. It does not use the OWIN dictionary internally; it uses a strongly typed `HttpContext`. You can still plug in old OWIN middleware with `app.UseOwin()`, but it is rarely needed.

---

### Q9. What is a `DelegatingHandler` in Web API 2?

> **Answer:** A **message handler** that sits before routing and can inspect or change every `HttpRequestMessage` and `HttpResponseMessage`, or short-circuit the request. It was Web API's own mini-pipeline. On the server side ASP.NET Core replaces it with **middleware**; on the client side `DelegatingHandler` is still used with `HttpClient` / `IHttpClientFactory`.

---

### Q10. What does self-hosting mean, and how do you do it today?

> **Answer:** Self-hosting means running a web app **in your own process** (console app or Windows service) instead of inside IIS. In Web API 2 you used Katana's `WebApp.Start<Startup>(url)`. In ASP.NET Core every app is self-hosted on **Kestrel** by default; IIS is optional, and `UseWindowsService()` runs it as a Windows service.

---

### Q11. How would you migrate a large Web API 2 app to ASP.NET Core? ⭐

> **Answer:**
> 1. Move shared business logic into **.NET Standard 2.0** or multi-targeted libraries so both apps can use it.
> 2. Put a **YARP reverse proxy** (or the official "incremental migration" with System.Web adapters) in front.
> 3. Move controllers **one at a time** to ASP.NET Core (`ApiController` → `ControllerBase` + `[ApiController]`), replace `WebApiConfig` with `Program.cs`, filters with ASP.NET Core filters, message handlers with middleware, `DependencyResolver` with built-in DI.
> 4. Watch for JSON differences (Newtonsoft PascalCase vs System.Text.Json camelCase) and auth differences (Katana tokens vs JWT).
> 5. Retire the old site when no routes remain. This is the **strangler fig** pattern.

---

### Q12. Why can `.Result` deadlock in Web API 2 but usually not in ASP.NET Core?

> **Answer:** Classic ASP.NET has an `AspNetSynchronizationContext` that lets only one thread run a request at a time. `.Result` blocks that thread while the awaited task waits to continue **on the same context**, so neither can proceed. ASP.NET Core has **no** SynchronizationContext, so the continuation runs on any thread-pool thread. Blocking is still bad there (thread-pool starvation), so use `await` everywhere.

---

Next: [HttpHandler, HttpModule and HttpContext](02-HttpHandler-HttpModule-HttpContext.md)

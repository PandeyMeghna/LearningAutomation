# Routing: Conventional, Attribute and Route Constraints

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Endpoint Routing Basics](#1-endpoint-routing-basics)
- [2. Conventional Routing](#2-conventional-routing)
- [3. Attribute Routing](#3-attribute-routing)
- [4. Route Constraints](#4-route-constraints)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

When a request like `GET /products/42` arrives, the app must decide **which piece of code** should handle it, and it must pull the `42` out of the URL so your code can use it. That job is called **routing**. Routing also works in reverse: it builds URLs for links and redirects from route names and values, so you never hard-code paths. ASP.NET Core gives you two styles for MVC: **conventional routing** (one URL pattern for many controllers) and **attribute routing** (each action declares its own URL). **Route constraints** make sure a route only matches the right kind of value, like "only whole numbers". Routing questions are very common in interviews because every controller, API and page depends on it.

This note covers:
- **Endpoint routing basics**: what an endpoint is, what `UseRouting` and `Map...` do, and how URL templates work.
- **Conventional routing**: `{controller}/{action}/{id?}`, defaults, multiple routes, areas.
- **Attribute routing**: `[Route]`, `[HttpGet("...")]`, tokens like `[controller]`, route names and order.
- **Route constraints**: `{id:int}`, built-in constraints, custom constraints, and why they are not validation.

**Summary to remember:** routing maps a URL to an **endpoint** (a controller action, page or minimal API handler). **Conventional** = central patterns, good for HTML sites. **Attribute** = route on each action, the standard for APIs. **Constraints** narrow which URLs a route matches; a value that fails a constraint gives **404**, not 400.

**Before you read this:** [MVC pattern, controllers and actions](01-MVC-Pattern-Controllers-and-Actions.md) and the [request pipeline and middleware ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md).

---

## 1. Endpoint Routing Basics

### 🧭 In a Nutshell

- An **endpoint** ⭐ is "something that can handle a request": a controller action, a Razor Page, a minimal API lambda, a health check. Each endpoint has a **route template** and **metadata** (like `[Authorize]`).
- **Endpoint routing** (since ASP.NET Core 3.0) works in two steps inside the middleware pipeline:
  1. **`UseRouting()`** looks at the URL and **selects** the matching endpoint. It stores it on `HttpContext`.
  2. **The endpoint runs** at the end of the pipeline (in old code, `UseEndpoints()`; with `WebApplication`, the `Map...` calls do this for you).
- Middleware between those two steps (like `UseAuthorization`, `UseCors`) can see **which** endpoint was selected and read its metadata.

```mermaid
flowchart LR
    R["Request GET /products/42"] --> UR["UseRouting: match URL, pick endpoint"]
    UR --> AU["UseAuthentication / UseAuthorization: read endpoint metadata"]
    AU --> EP["Endpoint runs: ProductsController.Details(id: 42)"]
```

**Route template** = the URL pattern text:

| Template part | Meaning | Example |
|---|---|---|
| `products` | Literal text, must match exactly (case-insensitive) | `/products` |
| `{id}` | **Route parameter**: captures a URL segment | `/products/42` → `id = "42"` |
| `{id?}` | Optional parameter | `/products` or `/products/42` |
| `{action=Index}` | Parameter with a **default value** | `/home` → `action = "Index"` |
| `{id:int}` | Parameter with a **constraint** | only digits match |
| `{**slug}` / `{*slug}` | **Catch-all**: grabs the rest of the path | `/docs/a/b/c` → `slug = "a/b/c"` |

### 🎯 Why Do We Need It?

Endpoint routing gives you **one routing system for everything** (MVC, Razor Pages, Minimal APIs, gRPC, SignalR), and it lets **authorization and CORS know the target before it runs**. That means `[Authorize]` on an action can be enforced by middleware, and URL generation works the same everywhere.

Before 3.0, MVC had its own router hidden inside the MVC middleware. Other middleware couldn't tell what would run, so each framework had its own auth and URL rules.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a post office.** `UseRouting` is the **sorting desk** that reads the address and decides which delivery van gets the letter. Security (authorization) checks the label **after sorting but before delivery**. The **endpoint** is the van that delivers it.

**Real project view:** a production app usually has a mix: MVC controllers for pages, a few minimal APIs for health checks, and maybe SignalR hubs. All use the same routing table.

What goes wrong if done the other way:
- **Wrong middleware order:** `UseAuthorization()` placed **before** `UseRouting()` has no endpoint to inspect, so `[Authorize]` is not enforced as expected. (With `WebApplication`, routing is added automatically at the start, but if you call `UseRouting()` yourself, order matters.)
- **Hard-coded URLs in views** (`href="/Products/Details/5"`) break the day a route changes. Let routing generate them.

### 💻 Code Examples

**Simplest example: routes for three endpoint types.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
var app = builder.Build();

app.MapGet("/ping", () => "pong");                                   // minimal API endpoint
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}"); // conventional MVC
app.MapControllers();                                                // attribute-routed controllers

app.Run();
// GET /ping  → Output: pong
// GET /      → HomeController.Index
```

**Explicit order with UseRouting (when you need middleware between match and run):**

```csharp
app.UseStaticFiles();     // static files short-circuit before routing
app.UseRouting();         // 1. pick the endpoint
app.UseCors();            // 2. can read endpoint CORS metadata
app.UseAuthentication();
app.UseAuthorization();   // 3. can read [Authorize] on the chosen action
app.MapControllers();     // 4. endpoint executes at the end
```

**Reading the chosen endpoint in middleware:**

```csharp
app.Use(async (ctx, next) =>
{
    var endpoint = ctx.GetEndpoint();            // null before UseRouting
    Console.WriteLine(endpoint?.DisplayName);
    await next();
});
// Output for /products/42: MyApp.Controllers.ProductsController.Details (MyApp)
```

**URL generation (routing in reverse):**

```csharp
public IActionResult Go()                       // inside any controller
{
    string? url = Url.Action("Details", "Products", new { id = 42 });
    return Content(url!);
}
// Output: /Products/Details/42
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseRouting()` ⭐ | Matches the URL to an endpoint and saves it on `HttpContext`. |
| `UseEndpoints(...)` | Old style (pre-.NET 6): runs the selected endpoint. Not needed with `WebApplication`. |
| `MapControllers()` ⭐ | Adds all **attribute-routed** controller actions. |
| `MapControllerRoute(name, pattern)` ⭐ | Adds a **conventional** route. |
| `MapDefaultControllerRoute()` | Shortcut for `{controller=Home}/{action=Index}/{id?}`. |
| `HttpContext.GetEndpoint()` | Returns the selected endpoint (or null). |
| `HttpContext.Request.RouteValues` | The captured values, e.g. `id = "42"`. |
| `Url.Action(action, controller, values)` | Builds a URL for an action from the route table. |
| `LinkGenerator` | DI service that builds URLs outside controllers (e.g. in services or middleware). |

### 🔑 Key Takeaway

Endpoint routing = **match first, run last**, with middleware in between that can see what will run. Templates use `{param}`, `{param?}`, `{param=default}`, `{param:constraint}` and `{**catchall}`.

**Memory hook:** "**Route, then guard, then run.**"

---

## 2. Conventional Routing

### 🧭 In a Nutshell

**Conventional routing** ⭐ defines URL patterns **in one central place** (`Program.cs`) and applies them to **all** controllers that follow the naming convention. The classic default route:

```text
{controller=Home}/{action=Index}/{id?}

/                     → HomeController.Index()
/Products             → ProductsController.Index()
/Products/Details/5   → ProductsController.Details(id: 5)
```

- `controller` and `action` are **special route values**: they pick the class (without the "Controller" suffix) and the method.
- Defaults fill in missing parts.
- Routes are tried in the **order they are added**, so put specific routes before general ones.

### 🎯 Why Do We Need It?

It gives you **consistent URLs with zero per-action work**: add a new controller and its actions are reachable immediately. That is ideal for HTML sites with many simple pages. You can also add friendly "vanity" URLs (`/blog/{slug}`) in one place.

Without it, every action would need its own route declaration, which is repetitive for a 100-screen admin site.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: street addresses in a planned city.** Every house follows the same pattern: `Street / Building / Flat`. You don't need a special sign on each house; the city rule tells you where everything is.

**Real project view:** an e-commerce site has the default route plus a few SEO routes such as `/p/{slug}` for product pages and an **area** route for the admin section (`/Admin/Orders/Index`).

What goes wrong if done the other way:
- **Order bugs:** a general route added first "eats" URLs meant for a specific route later, and the wrong action runs.
- **Using it for APIs:** REST APIs need verbs and resource-style URLs (`GET /api/orders/5`, `DELETE /api/orders/5`), which conventional routes express poorly. `[ApiController]` even **requires** attribute routing.

### 💻 Code Examples

**Simplest example: the default route.**

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

public class ProductsController : Controller
{
    public IActionResult Details(int id) => Content($"Product {id}");
}
// GET /Products/Details/7  → Output: Product 7
// GET /products/details/7  → Output: Product 7   (matching is case-insensitive)
```

**Fuller version: specific route first, areas, and a catch-all.**

```csharp
// 1. Areas: /Admin/Orders/Index → Areas/Admin/Controllers/OrdersController
app.MapControllerRoute(
    name: "areas",
    pattern: "{area:exists}/{controller=Dashboard}/{action=Index}/{id?}");

// 2. Vanity URL: /blog/hello-world → BlogController.Post(slug: "hello-world")
app.MapControllerRoute(
    name: "blog",
    pattern: "blog/{slug}",
    defaults: new { controller = "Blog", action = "Post" });

// 3. General default route LAST
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

```csharp
[Area("Admin")]                                  // ties this controller to the Admin area
public class OrdersController : Controller
{
    public IActionResult Index() => Content("Admin orders");
}

public class BlogController : Controller
{
    public IActionResult Post(string slug) => Content($"Post: {slug}");
}
// GET /Admin/Orders        → Output: Admin orders
// GET /blog/hello-world    → Output: Post: hello-world
```

Step by step for `GET /blog/hello-world`:
1. Route `areas` is tried: `{area:exists}` checks whether an area named "blog" exists. It doesn't, so no match.
2. Route `blog` is tried: literal `blog` matches, `slug = "hello-world"`, defaults set controller=Blog, action=Post. Match.
3. `BlogController.Post("hello-world")` runs. Route `default` is never tried.

An **area** ⭐ is a way to split a big MVC app into sections (Admin, Shop, Account), each with its own `Controllers`, `Views` and `Models` folders.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `MapControllerRoute(name, pattern, defaults, constraints)` | Adds a named conventional route. |
| `MapDefaultControllerRoute()` | Adds the standard default route. |
| `MapAreaControllerRoute(name, areaName, pattern)` | Adds a route for one specific area. |
| `[Area("Admin")]` | Marks a controller as part of an area. |
| `{area:exists}` | Constraint: matches only if an area with that name exists. |
| `defaults: new { controller = "Blog" }` | Fixed values used when the URL doesn't contain them. |

### 🏢 Where It's Used in Real Projects

**1. Short product URLs for SEO.**

```csharp
app.MapControllerRoute("product", "p/{slug}",
    defaults: new { controller = "Products", action = "BySlug" });
// /p/red-shoes → ProductsController.BySlug("red-shoes")
```

**2. Links that survive route changes** (Razor view, using tag helpers):

```cshtml
<a asp-controller="Products" asp-action="Details" asp-route-id="7">View</a>
@* Output: <a href="/Products/Details/7">View</a> *@
```

### 🔑 Key Takeaway

Conventional routing = **central URL patterns** for all controllers. Add specific routes first, the default route last. Good for HTML sites, not for REST APIs.

**Memory hook:** "**City plan**: one rule for every street."

---

## 3. Attribute Routing

### 🧭 In a Nutshell

**Attribute routing** ⭐ puts the route **directly on the controller and action** with attributes. The route lives next to the code it calls.

```csharp
[Route("api/products")]                 // prefix for every action in the class
public class ProductsController : ControllerBase
{
    [HttpGet]                // GET  api/products
    [HttpGet("{id}")]        // GET  api/products/5
    [HttpPost]               // POST api/products
    [HttpDelete("{id}")]     // DELETE api/products/5
}
```

Key pieces:
- `[Route("...")]` on the class = **prefix**. On an action, it adds a route for any verb.
- `[HttpGet("...")]`, `[HttpPost("...")]` etc. = route **and** HTTP verb together.
- **Tokens** `[controller]`, `[action]`, `[area]` are replaced with the names, e.g. `[Route("api/[controller]")]` → `api/products`.
- A template starting with `/` or `~/` **ignores** the controller prefix.
- Once a controller uses attribute routes, **conventional routes no longer reach its actions**.

### 🎯 Why Do We Need It?

It gives you **full control of every URL** and the HTTP verb, which is exactly what REST APIs need (`GET /orders/5/items`, `DELETE /orders/5`). You can read a controller and see its URLs immediately, without hunting through `Program.cs`.

Without it, nested resource URLs and verb-based routing would need many custom conventional routes that are hard to follow and easy to break.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: name tags on doors.** Instead of a city rule, each office door has its **own label**. More work per door, but every address is exactly what you want and you see it right on the door.

**Real project view:** all Web API controllers use attribute routing, usually `[Route("api/[controller]")]` plus `[HttpGet("{id:int}")]` style actions. Many teams prefer an explicit literal like `[Route("api/orders")]` so renaming a class doesn't silently change a public URL. API-specific features (`[ApiController]`, versioning) are covered in [03-Web-API/02-Building-APIs](../../03-Web-API/02-Building-APIs/README.md).

What goes wrong if done the other way:
- **Using `[controller]` token, then renaming the class:** every client URL changes. Clients break.
- **Two actions with the same route and verb:** the app throws `AmbiguousMatchException` at request time.

### 💻 Code Examples

**Simplest example:**

```csharp
[Route("api/[controller]")]                     // → api/products
public class ProductsController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok($"Product {id}");
}

// in Program.cs
builder.Services.AddControllers();
app.MapControllers();
// GET /api/products/3 → Output: "Product 3"
```

**Fuller version: nested resources, names, overrides and multiple routes.**

```csharp
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet]                                         // GET api/orders
    public IActionResult List() => Ok(new[] { 1, 2 });

    [HttpGet("{id:int}", Name = "GetOrder")]          // GET api/orders/5   (named route)
    public IActionResult Get(int id) => Ok(new { id });

    [HttpGet("{orderId:int}/items/{itemId:int}")]     // GET api/orders/5/items/2
    public IActionResult Item(int orderId, int itemId) => Ok(new { orderId, itemId });

    [HttpPost]                                        // POST api/orders
    public IActionResult Create(OrderDto dto)
        => CreatedAtRoute("GetOrder", new { id = 99 }, dto);   // 201 + Location: /api/orders/99

    [HttpGet("/health/orders")]                       // leading "/" ignores the prefix
    public IActionResult Health() => Ok("orders ok");          // GET /health/orders

    [HttpGet("latest")]                               // two routes to one action
    [HttpGet("newest")]
    public IActionResult Latest() => Ok("latest");
}
```

Step by step for `POST api/orders`:
1. `[Route("api/orders")]` + `[HttpPost]` (no extra template) = `POST api/orders`.
2. `Create` runs and returns `CreatedAtRoute("GetOrder", ...)`.
3. Routing finds the route **named** `GetOrder`, fills `id = 99`, and builds `/api/orders/99`.
4. The response is `201 Created` with a `Location: /api/orders/99` header.

**Attribute routing in an MVC (views) controller works the same way:**

```csharp
[Route("shop")]
public class ShopController : Controller
{
    [Route("")]              // /shop
    [Route("home")]          // /shop/home
    public IActionResult Index() => View();

    [HttpGet("item/{slug}")] // /shop/item/red-shoes
    public IActionResult Item(string slug) => View(model: slug);
}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[Route("template")]` ⭐ | On a class: prefix for all actions. On an action: route for any verb. |
| `[HttpGet("t")]`, `[HttpPost("t")]`, `[HttpPut]`, `[HttpPatch]`, `[HttpDelete]` ⭐ | Route **plus** allowed HTTP verb. |
| `[controller]`, `[action]`, `[area]` | Tokens replaced by the controller, action or area name. |
| `Name = "GetOrder"` | Gives the route a name for URL generation. |
| `Order = 1` | Sets priority when two routes could match (lower runs first). Rarely needed. |
| `"/..."` or `"~/..."` | Template that ignores the controller-level prefix. |
| `CreatedAtRoute(name, values, body)` / `CreatedAtAction(...)` | 201 response with a `Location` header built from routes. |
| `[AcceptVerbs("GET", "HEAD")]` | One route for several verbs. |

**How routing picks between candidates:** it does not use the order in your file. It gives each template a **precedence**: literal segments (`/latest`) beat parameters with constraints (`{id:int}`), which beat plain parameters (`{id}`), which beat catch-alls (`{**path}`). So `GET api/orders/latest` hits `Latest`, not `Get`.

### 🏢 Where It's Used in Real Projects

**1. A REST resource with a child collection.**

```csharp
[Route("api/customers/{customerId:int}/addresses")]
public class AddressesController : ControllerBase
{
    [HttpGet] public IActionResult List(int customerId) => Ok();          // GET  .../addresses
    [HttpDelete("{id:int}")] public IActionResult Delete(int customerId, int id) => NoContent();
}
```

**2. Keeping old URLs alive after a rename** (two routes on one action):

```csharp
[HttpGet("api/v2/invoices/{id:int}")]
[HttpGet("api/bills/{id:int}")]       // old URL still used by a partner
public IActionResult GetInvoice(int id) => Ok();
```

### 🤔 Which One Should I Use?

| | Conventional routing | Attribute routing |
|---|---|---|
| Where routes live | Central, `Program.cs` | On each controller/action |
| Effort per action | None | One attribute |
| HTTP verb in route | No (use `[HttpPost]` separately) | Yes (`[HttpPost("...")]`) |
| Nested REST URLs | Awkward | ⭐ Natural |
| Required by `[ApiController]` | ❌ | ✅ |
| Best for | HTML MVC sites with many simple pages | ⭐ Web APIs, custom URLs |
| Mix both? | Yes: conventional for site pages, attribute for API controllers |

### 🔑 Key Takeaway

Attribute routing puts the URL and verb on the action itself. It is the standard for APIs. Routing picks the **most specific** template (literal > constrained > plain > catch-all), not the first in the file.

**Memory hook:** "**Conventional = city plan. Attribute = name tag on each door.**"

---

## 4. Route Constraints

### 🧭 In a Nutshell

A **route constraint** ⭐ is a rule added to a route parameter with `:` that the URL value must pass for the route to **match**. If it fails, routing treats the route as "not this one" and keeps looking. If nothing else matches, the result is **404 Not Found**.

```text
{id:int}               only whole numbers           /orders/5 ✅   /orders/abc ❌
{id:int:min(1)}        whole number ≥ 1 (chained)    /orders/0 ❌
{code:length(3)}       exactly 3 characters
{date:datetime}        a valid date
{slug:regex(^[a-z-]+$)} matches a regular expression
```

| Constraint | Matches | Example |
|---|---|---|
| ⭐ `int`, `long` | Whole numbers | `{id:int}` |
| `decimal`, `double`, `float` | Numbers with decimals | `{price:decimal}` |
| ⭐ `guid` | A GUID | `{id:guid}` |
| `bool` | `true` / `false` | `{active:bool}` |
| `datetime` | A date/time (invariant culture) | `{from:datetime}` |
| `alpha` | Letters a–z only | `{name:alpha}` |
| `minlength(n)`, `maxlength(n)`, `length(n)`, `length(min,max)` | Text length | `{code:length(3)}` |
| `min(n)`, `max(n)`, `range(a,b)` | Number range | `{page:range(1,100)}` |
| `regex(expr)` | A regular expression | `{zip:regex(^\\d{{5}}$)}` |
| `required` | A non-empty value | `{name:required}` |
| `file`, `nonfile` | Has / has no file extension | `{path:file}` |

### 🎯 Why Do We Need It?

Constraints let you **send different URL shapes to different actions** and keep wrong shapes away from your code. `/products/42` can go to `GetById(int id)` while `/products/red-shoes` goes to `GetBySlug(string slug)`, both with the same prefix. They also stop obviously wrong URLs from reaching an action at all.

Without constraints, `/products/red-shoes` would match `{id}`, model binding would fail to turn "red-shoes" into an `int`, and two routes with the same shape would be ambiguous.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: sorting slots at a recycling centre.** The glass slot only accepts bottles, the paper slot only paper. A wrong item doesn't get "rejected with a reason"; it just doesn't fit that slot and goes to another one (or nowhere: 404).

**Real project view:** APIs commonly use `{id:int}` or `{id:guid}` on every ID parameter, and literal routes like `search` next to them. Business rules (like "quantity must be ≤ 100") are done with **validation**, not constraints, so the client gets a helpful 400 error.

What goes wrong if done the other way:
- **Using constraints as validation:** `{age:range(18,120)}` gives a **404** for `age=17`. The client thinks the URL doesn't exist, not that the value is wrong. Use [validation](04-Validation-DataAnnotations-FluentValidation.md) for that and return 400.
- **Heavy regex constraints on hot routes:** every request runs the regex; complex patterns slow matching and can even be abused with crafted input (ReDoS). Keep them simple.
- **`datetime`/`decimal` and culture:** constraints use the invariant culture, so `/report/21.12.2026` won't match `datetime`. Use ISO dates like `2026-12-21`.

### 💻 Code Examples

**Simplest example: one URL prefix, two actions picked by constraint.**

```csharp
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult ById(int id) => Ok($"by id {id}");

    [HttpGet("{slug}")]
    public IActionResult BySlug(string slug) => Ok($"by slug {slug}");
}
// GET /api/products/42         → Output: "by id 42"
// GET /api/products/red-shoes  → Output: "by slug red-shoes"
```

**Chained constraints and a constraint in a conventional route:**

```csharp
[HttpGet("page/{n:int:min(1)}")]
public IActionResult Page(int n) => Ok(n);
// /page/3 → 3     /page/0 → 404

app.MapControllerRoute(
    name: "archive",
    pattern: "archive/{year:int:length(4)}/{month:int:range(1,12)}",
    defaults: new { controller = "Blog", action = "Archive" });
// /archive/2026/12 → BlogController.Archive(2026, 12)
// /archive/2026/13 → 404
```

**Custom constraint: only lowercase slugs.**

```csharp
using System.Text.RegularExpressions;

public partial class SlugConstraint : IRouteConstraint
{
    [GeneratedRegex("^[a-z0-9]+(-[a-z0-9]+)*$")]
    private static partial Regex SlugRegex();

    public bool Match(HttpContext? httpContext, IRouter? route, string routeKey,
                      RouteValueDictionary values, RouteDirection routeDirection)
    {
        return values.TryGetValue(routeKey, out var value)
            && value is string s
            && SlugRegex().IsMatch(s);
    }
}

// Program.cs: give it a short name
builder.Services.AddRouting(o => o.ConstraintMap.Add("slug", typeof(SlugConstraint)));

// Use it
[HttpGet("{name:slug}")]
public IActionResult Get(string name) => Ok(name);
// /api/tags/dot-net   → "dot-net"
// /api/tags/Dot_Net   → 404
```

Step by step:
1. Routing finds a template `{name:slug}` and looks up `slug` in the `ConstraintMap`.
2. It creates `SlugConstraint` and calls `Match` with the captured value.
3. `Match` returns `true` (route matches) or `false` (route skipped).
4. `routeDirection` tells you whether this is incoming matching or URL generation; constraints run in both directions.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `{param:name}` | Applies a constraint to a parameter. |
| `{param:a:b(1)}` | Chains constraints; all must pass. |
| `IRouteConstraint.Match(...)` | Your custom yes/no check for a route value. |
| `RouteOptions.ConstraintMap` | Dictionary of constraint names to types; add custom ones here. |
| `AddRouting(o => ...)` | Configures `RouteOptions`. |
| `RouteDirection.IncomingRequest` / `UrlGeneration` | Tells the constraint whether it is matching a request or building a link. |

**Constraint vs validation:**

| | Route constraint | Validation |
|---|---|---|
| Question it answers | "Is this the right route?" | "Is this value acceptable?" |
| Failure result | 404 Not Found | 400 Bad Request with error details |
| Runs | During routing, before the action is chosen | After model binding |
| Use for | Telling URL shapes apart (`int` vs `slug`) | Business rules (range, length, format) |

### 🏢 Where It's Used in Real Projects

**1. GUID IDs in a multi-tenant API.**

```csharp
[HttpGet("api/tenants/{tenantId:guid}/users/{userId:guid}")]
public IActionResult GetUser(Guid tenantId, Guid userId) => Ok();
```

**2. A catch-all for a CMS that serves pages by path, without stealing static files.**

```csharp
app.MapControllerRoute("cms", "{**path:nonfile}",
    defaults: new { controller = "Cms", action = "Render" });
// /about/team     → CmsController.Render("about/team")
// /logo.png       → not matched (has a file extension)
```

### 🔑 Key Takeaway

Constraints decide **whether a route matches**, not whether data is valid. Use them to separate URL shapes (`int`, `guid`, literal); use validation for business rules.

**Memory hook:** "**Constraint fails → 404 (wrong door). Validation fails → 400 (right door, wrong key).**"

---

## Common Mistakes and Gotchas

### Endpoint Routing Basics

- Putting `UseAuthorization()` before `UseRouting()` when calling them yourself. Authorization can't see the endpoint metadata.
- Hard-coding URLs in views and redirects. Use `asp-action`, `Url.Action`, `RedirectToAction` or `LinkGenerator`.
- Forgetting `MapControllers()`: attribute-routed controllers give 404.

### Conventional Routing

- Adding the default route **before** specific ones. The general route matches first.

```csharp
// ❌ "default" catches /blog/hello as BlogController.Hello
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
app.MapControllerRoute("blog", "blog/{slug}", new { controller = "Blog", action = "Post" });

// ✅ Specific first
app.MapControllerRoute("blog", "blog/{slug}", new { controller = "Blog", action = "Post" });
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
```

- Forgetting `[Area("Admin")]` on area controllers. The area route won't find them.
- Expecting conventional routes to reach a controller that already has `[Route]` attributes. They don't.

### Attribute Routing

- Same template and verb on two actions → `AmbiguousMatchException`. Add a constraint or a literal segment.
- Relying on `[controller]` for public API URLs. Renaming the class changes the URL.
- Missing `[HttpGet]`/`[HttpPost]` on an action with only `[Route]`: it answers **every** verb.

### Route Constraints

- Using constraints for validation; clients get 404 instead of a helpful 400.
- Expecting `{id:int}` to make the parameter an `int`. It only checks the text; the action parameter type does the conversion.
- Forgetting to escape `{` `}` in regex constraints inside templates (write `{{5}}`, not `{5}`).

```csharp
// ❌ Template parse error
[HttpGet("{zip:regex(^\\d{5}$)}")]

// ✅ Braces doubled
[HttpGet("{zip:regex(^\\d{{5}}$)}")]
```

---

## Try It Yourself

1. **(Easy)** Write an attribute-routed API controller `BooksController` with `GET api/books` (list) and `GET api/books/{id}` where `id` must be a positive integer.
2. **(Easy)** Add a conventional route so that `/help/{topic}` goes to `HelpController.Show(string topic)`. Where must it go relative to the default route?
3. **(Medium)** Write a custom route constraint `even` that matches only even integers, register it, and use it in `GET api/numbers/{n:even}`.

### Answers

1.
```csharp
[Route("api/books")]
public class BooksController : ControllerBase
{
    [HttpGet] public IActionResult List() => Ok(new[] { "C# in Depth" });

    [HttpGet("{id:int:min(1)}")]
    public IActionResult Get(int id) => Ok($"Book {id}");
}
// GET /api/books/3 → "Book 3"     GET /api/books/0 → 404
```

2. Add it **before** the default route:
```csharp
app.MapControllerRoute("help", "help/{topic}",
    defaults: new { controller = "Help", action = "Show" });
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
// /help/routing → HelpController.Show("routing")
```

3.
```csharp
public class EvenConstraint : IRouteConstraint
{
    public bool Match(HttpContext? ctx, IRouter? route, string key,
                      RouteValueDictionary values, RouteDirection dir)
        => values.TryGetValue(key, out var v)
           && int.TryParse(v?.ToString(), out int n)
           && n % 2 == 0;
}

builder.Services.AddRouting(o => o.ConstraintMap.Add("even", typeof(EvenConstraint)));

[HttpGet("api/numbers/{n:even}")]
public IActionResult Even(int n) => Ok(n);
// /api/numbers/4 → 4     /api/numbers/5 → 404
```

---

## Interview Questions

### Q1. What is routing in ASP.NET Core? ⭐

> **Answer:** Routing matches an incoming request URL (and verb) to an **endpoint** (controller action, Razor Page, minimal API handler) and extracts **route values** like `id`. It also works in reverse to **generate URLs** from route names and values.

---

### Q2. What is endpoint routing and what do UseRouting and UseEndpoints do? ⭐

> **Answer:** Endpoint routing (ASP.NET Core 3.0+) splits routing into two steps. `UseRouting` **selects** the endpoint and stores it on `HttpContext`; the endpoint **executes** later (`UseEndpoints` in old code, `Map...` calls with `WebApplication`). Middleware in between, like authorization and CORS, can read the endpoint's metadata such as `[Authorize]`.

---

### Q3. What is the difference between conventional and attribute routing? ⭐

> **Answer:** **Conventional routing** defines URL patterns centrally (`{controller}/{action}/{id?}`) and applies them to all controllers; good for HTML sites. **Attribute routing** puts the route on each controller/action with `[Route]` and `[HttpGet("...")]`; it gives full control over URLs and verbs and is the standard for APIs (`[ApiController]` requires it). You can mix both in one app.

---

### Q4. What are route constraints? Give examples. ⭐

> **Answer:** Rules on route parameters that decide whether a route matches, written with a colon: `{id:int}`, `{id:guid}`, `{name:alpha}`, `{page:range(1,100)}`, `{code:length(3)}`, `{slug:regex(...)}`. They can be chained: `{id:int:min(1)}`. If a constraint fails, the route doesn't match, and if nothing else does, the response is 404.

---

### Q5. Should you use route constraints for input validation? ⭐

> **Answer:** No. A failed constraint gives **404**, which tells the client the URL doesn't exist instead of explaining what is wrong. Use constraints only to tell URL shapes apart (e.g. `int` vs slug). Use validation (data annotations, FluentValidation) for business rules so the client gets **400** with error details.

---

### Q6. How do you create a custom route constraint?

> **Answer:** Implement `IRouteConstraint.Match(...)` returning `true`/`false`, register it with `builder.Services.AddRouting(o => o.ConstraintMap.Add("name", typeof(MyConstraint)))`, then use `{param:name}` in templates.

---

### Q7. What do the [controller] and [action] tokens do?

> **Answer:** In attribute routes they are replaced by the controller name (without the `Controller` suffix) and the action name. `[Route("api/[controller]")]` on `ProductsController` becomes `api/products`. Convenient, but renaming the class changes the public URL.

---

### Q8. How does routing choose when several attribute routes could match?

> **Answer:** It uses **route precedence**, not file order: literal segments beat constrained parameters, which beat plain parameters, which beat catch-all parameters. If two candidates are still equally good, an `AmbiguousMatchException` is thrown. The `Order` property can override precedence but is rarely needed.

---

### Q9. Why does the order of conventional routes matter?

> **Answer:** Conventional routes are tried in the order they are added, and the first match wins. A general route like the default route will swallow URLs meant for a more specific route added after it, so specific routes must be registered first.

---

### Q10. What are areas in MVC?

> **Answer:** Areas split a large MVC app into feature sections (Admin, Shop), each with its own Controllers, Views and Models folders. Controllers are marked `[Area("Admin")]` and a route includes `{area:exists}/...` or uses `MapAreaControllerRoute`.

---

### Q11. How do you generate URLs instead of hard-coding them?

> **Answer:** In controllers use `Url.Action`, `RedirectToAction`, `CreatedAtAction`/`CreatedAtRoute`; in views use tag helpers (`asp-controller`, `asp-action`, `asp-route-id`); in services or middleware inject `LinkGenerator`. They all read the route table, so links keep working when routes change.

---

### Q12. What is a catch-all route parameter?

> **Answer:** A parameter written `{*path}` or `{**path}` that captures the rest of the URL, including slashes, e.g. `/docs/a/b` → `path = "a/b"`. `{**path}` keeps slashes unencoded when generating URLs. It has the lowest precedence, so it is used as a fallback.

---

### Q13. What happens if UseAuthorization is placed before UseRouting?

> **Answer:** Authorization middleware runs before an endpoint has been selected, so it can't see the endpoint's `[Authorize]` or `[AllowAnonymous]` metadata and endpoint-specific policies are not applied correctly. The correct order is `UseRouting` → `UseAuthentication` → `UseAuthorization` → map endpoints.

---

Prev: [MVC Pattern, Controllers and Actions](01-MVC-Pattern-Controllers-and-Actions.md) · Next: [Model Binding: FromBody, FromQuery, FromRoute](03-Model-Binding-FromBody-FromQuery-FromRoute.md)

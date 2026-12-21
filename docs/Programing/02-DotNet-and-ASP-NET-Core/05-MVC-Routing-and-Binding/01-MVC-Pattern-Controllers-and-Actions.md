# MVC Pattern, Controllers and Actions

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The MVC Pattern](#1-the-mvc-pattern)
- [2. Controllers and Actions](#2-controllers-and-actions)
- [3. AddMvc vs AddControllersWithViews vs AddControllers](#3-addmvc-vs-addcontrollerswithviews-vs-addcontrollers)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

A web app has to do three different jobs for every request: understand what the user asked for, do the real work (read the database, apply business rules), and send back something to look at (an HTML page or JSON). If all three jobs are mixed in one file, the code soon becomes impossible to test or change. **MVC** (Model-View-Controller) is the pattern ASP.NET Core uses to split these jobs into three clear parts. Controllers and actions are the C# classes and methods where a request first lands in your code. Almost every ASP.NET Core interview starts here, because MVC controllers are also the base of Web API controllers.

This note covers:
- **The MVC pattern**: what the Model, View and Controller are, and how a request flows through them.
- **Controllers and actions**: how to write them, what they return (action results), and how ASP.NET Core finds them.
- **AddMvc vs AddControllersWithViews vs AddControllers**: the three ways to register MVC services and which one to pick.

**Summary to remember:** the **Controller** receives the request, asks the **Model** for data, and picks a **View** (or JSON) to send back. A controller is a class; each public method on it is an **action** that handles one kind of request. Register only what you need: `AddControllers` for APIs, `AddControllersWithViews` for MVC sites, `AddMvc` when you also want Razor Pages.

**Before you read this:** how [Program.cs and WebApplicationBuilder](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) work, the [request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md), and basic [dependency injection](../03-Dependency-Injection/01-DI-IoC-DIP-and-Injection-Types.md).

---

## 1. The MVC Pattern

### 🧭 In a Nutshell

**MVC** ⭐ is a design pattern (a proven way to organise code) that splits a UI application into three parts:

| Part | What it is | What it does | In ASP.NET Core |
|---|---|---|---|
| ⭐ **Model** | Data and business rules | Holds the data and the logic that works on it | C# classes (`Product`), services, EF Core entities |
| ⭐ **View** | The screen | Shows the data to the user; contains no business logic | `.cshtml` Razor files |
| ⭐ **Controller** | The coordinator | Receives the request, talks to the model, picks the view | Classes ending in `Controller` |

```mermaid
flowchart LR
    U["Browser"] -->|"1. GET /products/5"| C["Controller (ProductsController.Details)"]
    C -->|"2. ask for data"| M["Model (ProductService, Product)"]
    M -->|"3. Product object"| C
    C -->|"4. pass the model"| V["View (Details.cshtml)"]
    V -->|"5. HTML"| U
```

The key rule is **separation of concerns**: each part has one job and knows as little as possible about the others. The view never queries the database, and the model never builds HTML.

### 🎯 Why Do We Need It?

MVC gives you:

1. **Code that is easy to find.** Data rules live in models, screens in views, request handling in controllers. A new developer knows where to look.
2. **Testability.** A controller is a plain C# class. You can unit test it without starting a web server or rendering HTML.
3. **Parallel work.** A designer can change a view while a developer changes business logic, with few merge conflicts.
4. **Reuse.** The same model and services can be used by an HTML view, a JSON API, and a background job.

Without this split, you get "page files" that open a database connection, run SQL, apply discounts and print HTML in one place. Changing a tax rule means editing every page that shows a price, and nothing can be tested without a browser.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant.**
- The **Controller** is the **waiter**: takes your order, passes it to the kitchen, brings back the plate. The waiter doesn't cook.
- The **Model** is the **kitchen**: the ingredients (data) and the recipes (business rules).
- The **View** is the **plate presentation**: the same food can be served on a plate (HTML) or in a takeaway box (JSON).

**Real project view:** in a typical e-shop, `ProductsController` stays thin. It calls an injected `IProductService`, which uses EF Core to load data and applies rules like "hide out-of-stock items". The controller then passes a **view model** (a class shaped for one screen, e.g. `ProductDetailsViewModel`) to `Details.cshtml`.

What goes wrong if done the other way:
- **Fat controllers:** business rules written inside actions get copied between controllers. Bugs get fixed in one place but not the other.
- **Logic in views:** a view that calculates discounts or calls the database can't be unit tested, and the logic gets duplicated across pages.
- **Passing EF entities straight to views:** lazy-loaded properties fire extra SQL queries while the page renders (slow), and sensitive fields may leak into the page.

### 💻 Code Examples

**Simplest example: one model, one controller, one view.**

```csharp
// Models/Product.cs  (Model)
public record Product(int Id, string Name, decimal Price);
```

```csharp
// Controllers/ProductsController.cs  (Controller)
using Microsoft.AspNetCore.Mvc;

public class ProductsController : Controller
{
    public IActionResult Details(int id)
    {
        var product = new Product(id, "Keyboard", 49.99m);   // normally from a service
        return View(product);                                 // finds Views/Products/Details.cshtml
    }
}
```

```cshtml
@* Views/Products/Details.cshtml  (View) *@
@model Product
<h1>@Model.Name</h1>
<p>Price: @Model.Price.ToString("C")</p>
@* Output for /Products/Details/5: <h1>Keyboard</h1><p>Price: $49.99</p> *@
```

**Fuller version: thin controller, service as the model layer, view model for the screen.**

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();
app.UseStaticFiles();
app.MapDefaultControllerRoute();     // {controller=Home}/{action=Index}/{id?}
app.Run();
```

```csharp
public interface IProductService
{
    Product? Find(int id);
}

public class ProductService : IProductService
{
    private readonly List<Product> _items = [new(1, "Keyboard", 49.99m), new(2, "Mouse", 19.99m)];
    public Product? Find(int id) => _items.FirstOrDefault(p => p.Id == id);
}

public record ProductDetailsViewModel(string Name, string PriceText, bool IsCheap);

public class ProductsController(IProductService service) : Controller   // primary constructor (C# 12)
{
    public IActionResult Details(int id)
    {
        var product = service.Find(id);
        if (product is null) return NotFound();                         // 404

        var vm = new ProductDetailsViewModel(
            product.Name, product.Price.ToString("C"), product.Price < 20);
        return View(vm);
    }
}
```

Step by step:
1. The browser asks for `/Products/Details/2`.
2. Routing picks `ProductsController.Details` and binds `id = 2`.
3. DI creates the controller and injects `IProductService`.
4. The action asks the service (model layer) for the product.
5. It builds a view model that holds only what the screen needs, and calls `View(vm)`.
6. Razor renders `Views/Products/Details.cshtml` into HTML.

### 📋 Methods Explained

| Piece | What it does (plain words) |
|---|---|
| **Domain model** (`Product`) | Represents real business data and rules. |
| **View model** (`ProductDetailsViewModel`) ⭐ | A class shaped for one screen. Keeps entities and secrets out of views. |
| **Service** (`IProductService`) | Holds business logic, so controllers stay thin. |
| `View(model)` | Tells MVC "render the matching view with this data". |
| `@model T` | Declares in the view what type `Model` is (strongly typed view). |

### 🔑 Key Takeaway

Model = data and rules, View = what the user sees, Controller = the traffic cop in between. Keep controllers thin and views dumb.

**Memory hook:** "The **C**ontroller **C**oordinates, the **M**odel **M**eans business, the **V**iew is **V**isual."

---

## 2. Controllers and Actions

### 🧭 In a Nutshell

- A **controller** ⭐ is a class that groups related request handlers, e.g. `ProductsController` for everything about products.
- An **action** ⭐ is a **public method** on a controller. Each action handles one kind of request, e.g. `Details(int id)` or `Create(ProductForm form)`.
- An action returns an **action result**: an object that describes the response (render a view, return JSON, redirect, send 404...). MVC then "executes" that result to write the HTTP response.

How ASP.NET Core recognises a controller (any one is enough):
- The class name ends with `Controller`, **or**
- It inherits from `Controller` / `ControllerBase`, **or**
- It has the `[Controller]` attribute.

And it must be **public**, **not abstract**, and not marked `[NonController]`.

| Base class | Gives you | Use for |
|---|---|---|
| `ControllerBase` | `Ok()`, `NotFound()`, `BadRequest()`, `ModelState`, `User`, `HttpContext` | Web APIs (no views) |
| `Controller` (inherits `ControllerBase`) | All of the above **plus** `View()`, `PartialView()`, `ViewData`, `ViewBag`, `TempData`, `Json()` | MVC sites with Razor views |

### 🎯 Why Do We Need It?

Controllers give you **one clear entry point per feature**, with routing, model binding, validation, filters and DI already wired in. You write a normal method with parameters, and the framework turns the HTTP request into those parameters and your return value back into an HTTP response.

Without controllers, you would read raw `HttpContext.Request` fields, parse strings into numbers yourself, set status codes and headers by hand, and repeat that in every handler.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a company reception desk.** The **controller** is a department (Sales, Support). Each **action** is a desk inside that department that handles one type of request. The **action result** is the reply slip: "here is your document" (View), "go to room 5" (Redirect), "we don't have that" (NotFound).

**Real project view:** a team keeps one controller per resource or screen group (`OrdersController`, `AccountController`). Each action is 5–15 lines: validate, call a service, return a result. Cross-cutting work (logging, auth, error handling) goes into [filters or middleware](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md), not into every action.

What goes wrong if done the other way:
- **Public helper methods become actions.** A `public` helper on a controller can be called from the browser by URL. Mark it `private` or `[NonAction]`.
- **One "God controller" with 60 actions** becomes a merge-conflict magnet and pulls in a dozen services for every request, even if only one is used.

### 💻 Code Examples

**Simplest example: actions returning different results.**

```csharp
public class HomeController : Controller
{
    public IActionResult Index() => View();                          // renders Views/Home/Index.cshtml

    public IActionResult Hello(string name) => Content($"Hi {name}"); // GET /Home/Hello?name=Ana
    // Output: Hi Ana

    public IActionResult Old() => RedirectToAction(nameof(Index));    // 302 to /Home/Index

    public IActionResult Time() => Json(new { now = DateTime.UtcNow }); // JSON body
    // Output: {"now":"2026-12-21T10:00:00Z"}
}
```

**Fuller version: a classic GET/POST form pair (the Post-Redirect-Get pattern).**

```csharp
public record ProductForm(string Name, decimal Price);

public class ProductsController(IProductService service) : Controller
{
    [HttpGet]
    public IActionResult Create() => View(new ProductForm("", 0));     // show empty form

    [HttpPost]
    [ValidateAntiForgeryToken]                                         // blocks CSRF attacks
    public async Task<IActionResult> Create(ProductForm form)
    {
        if (!ModelState.IsValid)                                       // validation failed
            return View(form);                                         // show form again with errors

        int id = await service.CreateAsync(form);
        TempData["Message"] = "Product saved";                         // survives one redirect
        return RedirectToAction(nameof(Details), new { id });          // 302 to /Products/Details/7
    }

    public IActionResult Details(int id) => View(service.Find(id));

    [NonAction]                                                        // public, but NOT an action
    public string FormatPrice(decimal p) => p.ToString("C");
}
```

Step by step:
1. `GET /Products/Create` runs the first `Create` and shows an empty form.
2. The user submits; `POST /Products/Create` runs the second `Create`. `[HttpGet]`/`[HttpPost]` decide which overload runs.
3. If validation fails, the same view is returned with the user's input and error messages.
4. If it succeeds, the action **redirects** instead of rendering. Now if the user presses F5 the browser repeats the harmless GET, not the POST. This is **Post-Redirect-Get (PRG)** ⭐.
5. `TempData` carries the "saved" message across that one redirect.

**Async actions:** return `Task<IActionResult>` whenever you do I/O (database, HTTP). The thread goes back to the pool while waiting, so the server handles more requests.

### 📋 Methods Explained

Common action result helpers on `Controller` / `ControllerBase`:

| Method / Property | What it does (plain words) |
|---|---|
| `View()` / `View(model)` ⭐ | Renders the Razor view with the same name as the action. |
| `View("Name", model)` | Renders a view with a different name. |
| `PartialView(model)` | Renders a view without the layout (for AJAX fragments). |
| `RedirectToAction("Action", new { id })` ⭐ | 302 redirect to another action, URL built from routes. |
| `Redirect(url)` / `LocalRedirect(url)` | Redirect to a URL; `LocalRedirect` refuses outside sites (safer). |
| `Json(obj)` | Serialises `obj` to JSON. |
| `Content("text")` | Returns plain text. |
| `File(bytes, "application/pdf", "a.pdf")` | Sends a file download. |
| `Ok(obj)`, `NotFound()`, `BadRequest()`, `NoContent()` | Return the matching HTTP status code (200, 404, 400, 204). |
| `StatusCode(503)` | Any status code you want. |
| `ModelState` | Holds binding and validation errors for this request. |
| `ViewData` / `ViewBag` / `TempData` | Extra data for the view; `TempData` survives one redirect. |
| `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]` | Restrict which HTTP verb an action answers. |
| `[NonAction]` | Stops a public method from being an action. |
| `[ActionName("x")]` | Gives the action a different name than the method. |

**IActionResult vs ActionResult\<T>:** both are covered in depth for APIs in [03-Web-API/02-Building-APIs](../../03-Web-API/02-Building-APIs/README.md). In short: `IActionResult` can return any result; `ActionResult<T>` also lets you `return product;` directly and helps Swagger know the response type.

### 🏢 Where It's Used in Real Projects

**1. An admin dashboard page with a status message after save.**

```csharp
public class SettingsController(ISettingsService settings) : Controller
{
    public IActionResult Index() => View(settings.Load());

    [HttpPost, ValidateAntiForgeryToken]
    public IActionResult Index(SiteSettings model)
    {
        if (!ModelState.IsValid) return View(model);
        settings.Save(model);
        TempData["Saved"] = true;
        return RedirectToAction(nameof(Index));   // PRG
    }
}
```

**2. A file download action for invoices.**

```csharp
public async Task<IActionResult> Invoice(int id)
{
    byte[] pdf = await _invoices.RenderPdfAsync(id);
    return File(pdf, "application/pdf", $"invoice-{id}.pdf");
}
```

### 🤔 Which One Should I Use?

| You are building | Inherit from | Mark with |
|---|---|---|
| Pages with Razor views (HTML) | `Controller` | nothing extra |
| A JSON-only API | ⭐ `ControllerBase` | `[ApiController]` (see [Building APIs](../../03-Web-API/02-Building-APIs/README.md)) |
| A plain class you want to be a controller | anything / nothing | `[Controller]` |

### 🔑 Key Takeaway

A controller is a class, an action is a public method, and an action returns a result object that MVC turns into the response. Use `Controller` for views, `ControllerBase` for APIs.

**Rule of thumb:** "**Every public method is a door to the internet.**" Keep helpers private or `[NonAction]`.

---

## 3. AddMvc vs AddControllersWithViews vs AddControllers

### 🧭 In a Nutshell

Before MVC can work, its services (routing helpers, model binders, formatters, view engine...) must be registered in DI. ASP.NET Core gives you several registration methods, each a **bigger box that contains the smaller one**:

```text
AddMvc()
 ├── AddRazorPages()            Razor Pages (.cshtml pages with @page)
 └── AddControllersWithViews()
      ├── Views: Razor view engine, tag helpers, view components,
      │          TempData, antiforgery for forms
      └── AddControllers()
           └── Controllers, model binding, validation, JSON formatters,
               authorization, CORS, API explorer (for Swagger)
                └── AddMvcCore()  bare minimum, you add pieces yourself
```

| Method | Controllers | Views | Razor Pages | Typical app |
|---|---|---|---|---|
| `AddMvcCore()` | ✅ (minimal) | ❌ | ❌ | Rare: hand-picked features |
| ⭐ `AddControllers()` | ✅ | ❌ | ❌ | Web API |
| ⭐ `AddControllersWithViews()` | ✅ | ✅ | ❌ | MVC website |
| `AddRazorPages()` | ❌ (only pages) | ✅ (page views) | ✅ | Razor Pages site |
| `AddMvc()` | ✅ | ✅ | ✅ | Site mixing MVC and Razor Pages |

### 🎯 Why Do We Need It?

These options let you **load only what your app uses**. An API that never renders HTML does not need the Razor view engine, tag helpers or view compilation. Registering less means a faster startup, less memory, and fewer moving parts (and less attack surface).

Before ASP.NET Core 3.0 there was only `AddMvc()`, so every API carried the full view stack. The split was added to fix exactly that.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: buying a phone plan.** `AddControllers` is **data only**, `AddControllersWithViews` is **data + calls**, `AddMvc` is **data + calls + TV streaming**. Pay for (load) only what you use.

**Real project view:**
- A microservice exposing JSON uses `AddControllers()` (or Minimal APIs).
- A company intranet with Razor views uses `AddControllersWithViews()`.
- An older app being moved to Razor Pages one screen at a time uses `AddMvc()` for a while, because both styles live side by side.

What goes wrong if done the other way:
- **API with `AddMvc()`:** works, but drags in Razor and Razor Pages services for nothing. Slower startup, more memory per container.
- **MVC site with `AddControllers()`:** `return View()` fails at runtime with an error that no view engine is registered (`IViewEngine`/"Unable to resolve service" style error). The fix is `AddControllersWithViews()`.
- **Registering services but not mapping endpoints:** controllers are registered, but every URL gives 404 because you forgot `MapControllers()` or `MapControllerRoute()` (see [Routing](02-Routing-Conventional-Attribute-Constraints.md)).

### 💻 Code Examples

**Simplest example: a Web API.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();       // controllers only, no views

var app = builder.Build();
app.MapControllers();                    // maps attribute-routed controllers
app.Run();
```

**MVC site with views:**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
app.Run();
```

**Mixed MVC + Razor Pages, with options configured:**

```csharp
builder.Services.AddMvc(options =>
{
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());  // CSRF check on all unsafe verbs
})
.AddJsonOptions(o => o.JsonSerializerOptions.PropertyNamingPolicy = null); // keep PascalCase

// ...
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
```

Step by step:
1. `AddMvc` registers controllers, views and Razor Pages.
2. The lambda changes `MvcOptions`, here adding a global filter.
3. `.AddJsonOptions` (returned `IMvcBuilder`) configures the JSON formatter.
4. Two kinds of endpoints are mapped: controller routes and Razor Pages.

The same `options =>` lambda and `IMvcBuilder` chaining work on `AddControllers()` and `AddControllersWithViews()` too.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `AddControllers()` | Registers controller support without views. |
| `AddControllersWithViews()` | Controllers plus Razor views, tag helpers, view components. |
| `AddRazorPages()` | Registers Razor Pages. |
| `AddMvc()` | All of the above together. |
| `AddMvcCore()` | Bare core; you add `AddApiExplorer()`, `AddAuthorization()`, etc. yourself. |
| `MvcOptions.Filters` | Global filters applied to every action. |
| `MvcOptions.ModelBinderProviders` | Where custom model binders are added. |
| `IMvcBuilder.AddJsonOptions(...)` | Configure System.Text.Json for controllers. |
| `IMvcBuilder.AddApplicationPart(asm)` | Load controllers from another assembly (plugins, shared libraries). |
| `MapControllers()` | Maps controllers that use attribute routes. |
| `MapControllerRoute(...)` / `MapDefaultControllerRoute()` | Maps conventional routes. |
| `MapRazorPages()` | Maps Razor Pages endpoints. |

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does the app render HTML from the server?"] -->|"No, JSON only"| B["AddControllers() (or Minimal APIs)"]
    A -->|"Yes"| C["Do you use Razor Pages too?"]
    C -->|"No, only controllers + views"| D["AddControllersWithViews()"]
    C -->|"Only Razor Pages"| E["AddRazorPages()"]
    C -->|"Both"| F["AddMvc() (or AddControllersWithViews + AddRazorPages)"]
```

### 🔑 Key Takeaway

They are nested boxes: `AddControllers` ⊂ `AddControllersWithViews` ⊂ `AddMvc`. Pick the smallest box that has what you need.

**Memory hook:** "**API → Controllers. Views → WithViews. Everything → Mvc.**"

---

## Common Mistakes and Gotchas

### The MVC Pattern

- Putting business rules in controllers. Move them into services so they can be reused and unit tested.
- Passing EF Core entities to views. Use a view model to avoid extra lazy-loading queries and leaking fields.
- Putting logic in views (`@if (Model.Price * 1.2m > ...)`). Calculate it in the model or view model.

### Controllers and Actions

- Leaving helper methods `public`. They become reachable URLs.

```csharp
// ❌ Reachable as /Orders/RecalculateAll
public void RecalculateAll() { ... }

// ✅ Not an action
private void RecalculateAll() { ... }
```

- Rendering a view after a successful POST. A refresh re-submits the form (duplicate orders). Use Post-Redirect-Get.
- Forgetting `[HttpPost]` on the POST overload of a GET/POST pair. MVC can't choose and throws `AmbiguousMatchException`.
- Using `.Result` or `.Wait()` on async calls inside actions. Make the action `async Task<IActionResult>` and `await`.

### AddMvc vs AddControllersWithViews vs AddControllers

- Using `AddMvc()` for a pure API. Use `AddControllers()`.
- Calling `return View()` in an app registered with `AddControllers()`. Views are not registered.
- Registering controllers but forgetting `app.MapControllers()` (or a conventional route): every request returns 404.

```csharp
// ❌ Services registered, no endpoints mapped
builder.Services.AddControllers();
var app = builder.Build();
app.Run();

// ✅
app.MapControllers();
app.Run();
```

---

## Try It Yourself

1. **(Easy)** Create a `GreetingController` with an action `Say(string name)` that returns the text `Hello, {name}!`. What URL calls it with the default route?
2. **(Easy)** In a project that uses `AddControllers()`, an action calls `return View();` and fails. What do you change in `Program.cs`?
3. **(Medium)** Write a GET/POST pair for a `Contact` form with fields `Email` and `Message`. On success, redirect to a `Thanks` action and show "Message sent" using `TempData`.

### Answers

1.
```csharp
public class GreetingController : Controller
{
    public IActionResult Say(string name) => Content($"Hello, {name}!");
}
// URL: /Greeting/Say?name=Ana
// Output: Hello, Ana!
```

2. Replace `builder.Services.AddControllers();` with `builder.Services.AddControllersWithViews();` and map a route, e.g. `app.MapDefaultControllerRoute();`. Also make sure the view file exists at `Views/{Controller}/{Action}.cshtml`.

3.
```csharp
public record ContactForm(string Email, string Message);

public class ContactController : Controller
{
    [HttpGet]
    public IActionResult Index() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public IActionResult Index(ContactForm form)
    {
        if (!ModelState.IsValid) return View(form);
        // send the message here...
        TempData["Message"] = "Message sent";
        return RedirectToAction(nameof(Thanks));
    }

    public IActionResult Thanks() => Content(TempData["Message"]?.ToString() ?? "");
    // Output after submit: Message sent
}
```

---

## Interview Questions

### Q1. What is the MVC pattern? ⭐

> **Answer:** MVC (Model-View-Controller) splits an application into three parts. The **Model** holds data and business rules, the **View** shows data to the user, and the **Controller** handles the incoming request, works with the model, and chooses the view or other result. The goal is **separation of concerns**: easier testing, maintenance and parallel work.

---

### Q2. What is a controller and what is an action? ⭐

> **Answer:** A **controller** is a public class (usually named `XxxController` and inheriting `Controller` or `ControllerBase`) that groups request handlers. An **action** is a public, non-static method on that controller that handles a request and returns a result such as `View()`, `Json()` or `RedirectToAction()`.

---

### Q3. What is the difference between Controller and ControllerBase? ⭐

> **Answer:** `ControllerBase` has everything for handling requests (`Ok`, `NotFound`, `ModelState`, `User`). `Controller` inherits from it and adds **view support**: `View()`, `PartialView()`, `ViewData`, `ViewBag`, `TempData`. Use `ControllerBase` for APIs, `Controller` for MVC sites.

| | ControllerBase | Controller |
|---|---|---|
| Status-code helpers | ✅ | ✅ |
| `View()`, `ViewBag`, `TempData` | ❌ | ✅ |
| Typical use | Web API | MVC with views |

---

### Q4. How does ASP.NET Core decide that a class is a controller?

> **Answer:** A class is a controller if it is **public, non-abstract**, not marked `[NonController]`, and at least one of these is true: its name ends with `Controller`, it inherits from a class whose name ends with `Controller` (e.g. `ControllerBase`), or it has the `[Controller]` attribute.

---

### Q5. What is the difference between AddMvc, AddControllersWithViews and AddControllers? ⭐

> **Answer:** They register increasing sets of MVC services. `AddControllers` = controllers, model binding, validation, formatters, no views (for APIs). `AddControllersWithViews` = that plus Razor views, tag helpers and view components (for MVC sites). `AddMvc` = that plus **Razor Pages**. Choose the smallest one your app needs.

---

### Q6. What is an action result? Name some common ones.

> **Answer:** An object implementing `IActionResult` that describes the response. MVC calls its `ExecuteResultAsync` to write the HTTP response. Common ones: `ViewResult` (`View()`), `JsonResult` (`Json()`), `ContentResult`, `RedirectToActionResult`, `FileResult`, `NotFoundResult`, `OkObjectResult`, `StatusCodeResult`.

---

### Q7. What is the Post-Redirect-Get pattern and why use it? ⭐

> **Answer:** After a successful form POST, the action returns a **redirect** (302) to a GET action instead of rendering a view. If the user refreshes, the browser repeats the GET, not the POST, so the form isn't submitted twice (no duplicate orders). `TempData` is often used to show a "saved" message after the redirect.

---

### Q8. How do you stop a public method on a controller from being an action?

> **Answer:** Mark it with `[NonAction]`, or better, make it `private` or move it to a service. Every public method on a controller is otherwise reachable by URL.

---

### Q9. What is the difference between ViewData, ViewBag and TempData?

> **Answer:**

| | ViewData | ViewBag | TempData |
|---|---|---|---|
| Type | Dictionary (`ViewData["Title"]`) | `dynamic` wrapper over ViewData | Dictionary stored in a cookie or session |
| Lifetime | Current request only | Current request only | Until it is read (survives one redirect) |
| Typical use | Page title | Same as ViewData | Status message after PRG |

Prefer a strongly typed **view model** for real data.

---

### Q10. Why should controllers be thin?

> **Answer:** Business logic inside controllers is hard to reuse (an API, a background job and a view can't share it) and hard to unit test. Thin controllers only translate HTTP to a service call and back; the logic lives in services that are injected with DI.

---

### Q11. What is a view model and why not pass entities directly to views?

> **Answer:** A view model is a class shaped for one screen, with only the fields the view needs (often pre-formatted). Passing EF entities can trigger lazy-loading queries during rendering, expose sensitive fields, and allow **over-posting** when the same type is used for form input.

---

### Q12. Should MVC actions be async?

> **Answer:** Yes, whenever they do I/O. An `async Task<IActionResult>` action releases the thread while it waits for the database or network, so the server can handle more requests with the same thread pool. CPU-only actions gain nothing from `async`.

---

Next: [Routing: Conventional, Attribute and Route Constraints](02-Routing-Conventional-Attribute-Constraints.md)

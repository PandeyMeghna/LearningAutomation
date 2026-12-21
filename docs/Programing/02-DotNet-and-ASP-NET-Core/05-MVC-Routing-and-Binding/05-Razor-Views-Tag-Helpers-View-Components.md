# Razor Views, Tag Helpers and View Components

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Razor Views and Razor Syntax](#1-razor-views-and-razor-syntax)
- [2. Layouts, ViewStart, ViewImports and Partial Views](#2-layouts-viewstart-viewimports-and-partial-views)
- [3. Tag Helpers](#3-tag-helpers)
- [4. View Components](#4-view-components)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The "V" in MVC is the **view**: the part that turns your C# data into HTML the browser can show. ASP.NET Core writes views in **Razor**, a syntax that mixes normal HTML with small bits of C# marked by `@`. On top of plain Razor you get tools that keep pages tidy and reusable: **layouts** (a shared page frame with header and footer), **partial views** (reusable HTML fragments), **tag helpers** (HTML-looking attributes like `asp-for` that run server code), and **view components** (small, self-contained widgets with their own logic, like a shopping-cart badge). Even in API-heavy companies, interviews ask about these because many internal tools, admin portals and email templates are still built with Razor.

This note covers:
- **Razor views and syntax**: `@model`, `@if`, `@foreach`, HTML encoding, where views are found.
- **Layouts, `_ViewStart`, `_ViewImports` and partial views**: sharing page structure and fragments.
- **Tag helpers**: built-in ones (`asp-for`, `asp-action`, `environment`...) and writing your own.
- **View components**: widgets with logic, and when to use them instead of partials.

**Summary to remember:** a **Razor view** (`.cshtml`) = HTML + C# with `@`, compiled into a C# class. **Layout** = shared frame (`@RenderBody()`). **Partial** = reusable HTML fragment, no own logic. **Tag helper** = server-side code that looks like an HTML attribute or element. **View component** = a mini controller + view for a self-contained widget.

**Before you read this:** [MVC pattern, controllers and actions](01-MVC-Pattern-Controllers-and-Actions.md) and [Validation](04-Validation-DataAnnotations-FluentValidation.md) (for form tag helpers). Static files (CSS/JS) are covered in [Static Files](../02-ASP-NET-Core-Basics/06-Static-Files.md).

---

## 1. Razor Views and Razor Syntax

### 🧭 In a Nutshell

- A **Razor view** ⭐ is a `.cshtml` file containing HTML plus C# code. Razor switches from HTML to C# with the **`@`** character.
- At build time, each view is **compiled into a C# class** (it's not interpreted text). So typos in C# inside a view are compile errors.
- **`@model T`** declares the type of data the view expects; inside the view you use it as **`Model`** (a **strongly typed view** ⭐).
- Razor **HTML-encodes** every `@value` by default, so `<script>` typed by a user is shown as text, not run. This protects against **XSS** (cross-site scripting).

**View discovery:** when an action calls `View()` on `ProductsController.Details`, MVC looks for:

```text
1. Views/Products/Details.cshtml      (folder = controller name, file = action name)
2. Views/Shared/Details.cshtml        (shared views)
   (in an area: Areas/{Area}/Views/... first)
```

| Razor syntax | Meaning |
|---|---|
| `@Model.Name` | Write a C# value (HTML-encoded) |
| `@(Model.Price * 2)` | Explicit expression (use parentheses for anything with spaces/operators) |
| `@{ var x = 1; }` | Code block, no output |
| `@if (...) { }`, `@foreach (...) { }`, `@switch` | Control flow |
| `@: text` or `<text>...</text>` | Output plain text inside a code block |
| `@* comment *@` | Razor comment (not sent to the browser) |
| `@Html.Raw(html)` | Output **without** encoding (dangerous with user input) |
| `@@` | A literal `@` |

### 🎯 Why Do We Need It?

Razor gives you **HTML that reads like HTML**, with just enough C# to loop, branch and show data, plus **compile-time checking** and **IntelliSense** for your model. Automatic encoding gives you XSS protection for free.

Without a template engine you would build HTML with string concatenation in C#, which is unreadable, easy to break, and very easy to make insecure (forgetting to encode one value is an XSS hole).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a mail-merge letter.** The letter template is normal text with placeholders like «Name» and «Amount». The view is the template, the model fills the placeholders, and the `@if` blocks are "include this paragraph only for VIP customers".

**Real project view:** an internal admin portal has a view per screen, each strongly typed to a view model (`@model OrderListViewModel`). Views contain only display logic: loops, `if` for empty states, formatting. Everything else is done in the controller or services.

What goes wrong if done the other way:
- **Business logic or database calls in views:** slow pages (N+1 queries while rendering), logic you can't unit test, and duplication across views.
- **`@Html.Raw` with user input:** stored XSS. An attacker's comment `<script>stealCookies()</script>` runs for every visitor.
- **Weakly typed views (`ViewBag` everywhere):** typos in property names fail only at runtime, and there's no IntelliSense.

### 💻 Code Examples

**Simplest example: a strongly typed view.**

```csharp
public record ProductVm(string Name, decimal Price, string[] Tags);

public class ProductsController : Controller
{
    public IActionResult Details() =>
        View(new ProductVm("Mouse", 19.99m, ["wireless", "new"]));
}
```

```cshtml
@* Views/Products/Details.cshtml *@
@model ProductVm

<h1>@Model.Name</h1>
<p>Price: @Model.Price.ToString("C")</p>
<p>With VAT: @(Model.Price * 1.2m)</p>

@if (Model.Tags.Length == 0)
{
    <p>No tags</p>
}
else
{
    <ul>
        @foreach (var tag in Model.Tags)
        {
            <li>@tag</li>
        }
    </ul>
}
@* Output:
<h1>Mouse</h1>
<p>Price: $19.99</p>
<p>With VAT: 23.988</p>
<ul><li>wireless</li><li>new</li></ul>
*@
```

**Encoding in action:**

```cshtml
@{ var comment = "<script>alert('hi')</script>"; }
<p>@comment</p>
@* Output: <p>&lt;script&gt;alert(&#x27;hi&#x27;)&lt;/script&gt;</p>   (shown as text, safe) *@

<p>@Html.Raw(comment)</p>
@* Output: <p><script>alert('hi')</script></p>   (runs! never do this with user input) *@
```

**Injecting a service into a view** (for display-only helpers like localisation or feature flags):

```cshtml
@inject Microsoft.Extensions.Options.IOptions<SiteOptions> Site
<footer>&copy; @DateTime.Now.Year @Site.Value.CompanyName</footer>
```

### 📋 Methods Explained

| Directive / API | What it does (plain words) |
|---|---|
| `@model T` ⭐ | Declares the view's model type. |
| `Model` | The model object passed with `View(model)`. |
| `@using Namespace` | Imports a namespace into the view. |
| `@inject IService Name` | Gets a service from DI inside the view. |
| `@section Name { }` | Defines a block the layout can place (e.g. page scripts). |
| `ViewData["Title"]` / `ViewBag.Title` | Loosely typed extra values (often the page title). |
| `@Html.Raw(...)` | Writes HTML without encoding. Only for trusted content. |
| `@Html.DisplayFor(m => m.X)` / `@Html.EditorFor(...)` | HTML helpers that render using display/editor templates. |
| `View()`, `View("Other")`, `View("~/Views/X/Y.cshtml")` | Choose which view file to render. |

**Hot reload / runtime compilation:** views are compiled at build. During development, `dotnet watch` (Hot Reload) refreshes views as you edit. The older `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` package is rarely needed now.

### 🔑 Key Takeaway

Razor = HTML + `@` C#, compiled to a class, strongly typed with `@model`, and **auto-encoded** for XSS safety. Keep views for display logic only.

**Memory hook:** "**@ switches to C#. Encoding is on unless you Raw it.**"

---

## 2. Layouts, ViewStart, ViewImports and Partial Views

### 🧭 In a Nutshell

| File / feature | What it is | Typical location |
|---|---|---|
| ⭐ **Layout** | The shared page frame (`<html>`, header, menu, footer). Calls `@RenderBody()` where each page's content goes. | `Views/Shared/_Layout.cshtml` |
| **`_ViewStart.cshtml`** | Code that runs **before every view** in its folder and subfolders. Usually just sets the layout. | `Views/_ViewStart.cshtml` |
| **`_ViewImports.cshtml`** | Shared `@using`, `@addTagHelper`, `@inject` for all views in its folder and subfolders. | `Views/_ViewImports.cshtml` |
| **Sections** | Named blocks a page fills and the layout places (`@RenderSection("Scripts", required: false)`). | In layout + page |
| ⭐ **Partial view** | A reusable fragment of HTML (a product card, a form block). No own logic; gets its model from the caller. | `Views/Shared/_ProductCard.cshtml` |

```text
Request → Controller → View("Details")
   _ViewStart.cshtml       sets Layout = "_Layout"
   _ViewImports.cshtml     adds usings and tag helpers
   Details.cshtml          renders its HTML  (+ <partial> fragments)
   _Layout.cshtml          wraps it: header + @RenderBody() + footer + @RenderSection("Scripts")
```

The leading underscore (`_Layout`, `_ProductCard`) is a convention meaning "not a page on its own".

### 🎯 Why Do We Need It?

These give you **one place for shared structure**: change the menu once in the layout and every page updates. Partials let you reuse fragments (the same product card on the home page, search results and wishlist). `_ViewImports` stops you repeating the same `@using` lines in 50 files.

Without them you would copy the header and footer into every view, and a menu change would mean editing every file (and missing a few).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a magazine.** The **layout** is the fixed page design (masthead, page numbers, footer). Each **article** (view) fills the middle. A **partial** is a standard box like "author bio" reused in many articles. **Sections** are spaces the design reserves, like an optional sidebar an article can fill.

**Real project view:** an app has `_Layout.cshtml` for the public site and `_AdminLayout.cshtml` for the admin area (set by the area's own `_ViewStart.cshtml`). Pages add their own scripts via `@section Scripts`. Partials are used for repeated UI like cards, table rows and form fields.

What goes wrong if done the other way:
- **`@RenderSection("Scripts")` with `required: true` (the default):** every page that doesn't define the section throws an error. Use `required: false`.
- **Partials that need data the caller doesn't have** (e.g. a cart partial in the layout): developers start loading data in `ViewBag` in every action, or call services from the partial. Use a **view component** instead (section 4).
- **Scripts in partials loaded via AJAX:** they may run twice or not at all. Keep scripts in the page's `Scripts` section.

### 💻 Code Examples

**Simplest example: layout + view start + a page.**

```cshtml
@* Views/Shared/_Layout.cshtml *@
<!DOCTYPE html>
<html>
<head>
    <title>@ViewData["Title"] - MyShop</title>
    <link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
</head>
<body>
    <header><a asp-controller="Home" asp-action="Index">MyShop</a></header>
    <main>@RenderBody()</main>
    <footer>&copy; 2026 MyShop</footer>
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```

```cshtml
@* Views/_ViewStart.cshtml *@
@{ Layout = "_Layout"; }
```

```cshtml
@* Views/_ViewImports.cshtml *@
@using MyShop
@using MyShop.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

```cshtml
@* Views/Home/Index.cshtml *@
@{ ViewData["Title"] = "Home"; }
<h1>Welcome</h1>

@section Scripts {
    <script src="~/js/home.js"></script>
}
@* Output: full page with <title>Home - MyShop</title>, header, <h1>Welcome</h1>, footer, home.js *@
```

**Partial views:**

```cshtml
@* Views/Shared/_ProductCard.cshtml *@
@model ProductVm
<div class="card">
    <h3>@Model.Name</h3>
    <span>@Model.Price.ToString("C")</span>
</div>
```

```cshtml
@* Views/Products/Index.cshtml *@
@model IEnumerable<ProductVm>

@foreach (var p in Model)
{
    <partial name="_ProductCard" model="p" />          @* partial tag helper (preferred) *@
}

@* Older equivalent: @await Html.PartialAsync("_ProductCard", p) *@
```

**Returning a partial from an action (for AJAX updates):**

```csharp
public IActionResult CardsFragment() => PartialView("_ProductCard", _service.Featured());
// Returns only the card HTML, no layout
```

Step by step for a page request:
1. The action returns `View()`.
2. Razor runs `_ViewStart.cshtml` (sets `Layout`) and applies `_ViewImports.cshtml`.
3. The page renders; each `<partial>` renders its fragment in place.
4. The layout renders around it: `@RenderBody()` inserts the page, `RenderSectionAsync("Scripts")` inserts the page's scripts.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Layout = "_Layout"` | Chooses the layout for a view (`null` = no layout). |
| `@RenderBody()` ⭐ | In the layout: where the page content goes. Exactly once. |
| `@RenderSection("Name", required: false)` / `RenderSectionAsync` | In the layout: where a named page section goes. |
| `IsSectionDefined("Name")` | Check whether the page defined a section (to show default content). |
| `<partial name="_X" model="m" />` ⭐ | Render a partial view (tag helper). |
| `@await Html.PartialAsync("_X", m)` | Same, HTML helper style. Avoid the sync `Html.Partial` (deadlock risk). |
| `PartialView("_X", m)` | Action result that renders a partial without layout. |
| `ViewData` passed to partials | Partials get a copy of the parent's `ViewData` unless you pass `view-data`. |

### 🏢 Where It's Used in Real Projects

**1. A separate layout for the admin area.**

```cshtml
@* Areas/Admin/Views/_ViewStart.cshtml *@
@{ Layout = "_AdminLayout"; }
```

**2. One form-field partial reused across many forms.**

```cshtml
@* Views/Shared/_ConfirmDelete.cshtml *@
@model int
<form asp-action="Delete" asp-route-id="@Model" method="post">
    <button type="submit" class="danger">Delete</button>
</form>

@* used in any list: *@
<partial name="_ConfirmDelete" model="item.Id" />
```

### 🔑 Key Takeaway

Layout = frame, `_ViewStart` = picks the frame, `_ViewImports` = shared usings and tag helpers, partial = reusable fragment that gets its model from the caller.

**Memory hook:** "**Start picks the frame, Imports brings the tools, Partial repeats the pieces.**"

---

## 3. Tag Helpers

### 🧭 In a Nutshell

A **tag helper** ⭐ is a C# class that runs on the server and changes an HTML element while the view renders. It looks like normal HTML, so designers and editors understand it:

```cshtml
<a asp-controller="Products" asp-action="Details" asp-route-id="7">View</a>
@* Output: <a href="/Products/Details/7">View</a> *@

<input asp-for="Email" />
@* Output: <input type="email" id="Email" name="Email" value="ana@x.com" data-val="true" ... /> *@
```

- Tag helpers are enabled with `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers` in `_ViewImports.cshtml`.
- They replace most old **HTML helpers** (`@Html.TextBoxFor(m => m.Email)`). Both still work; tag helpers are the modern choice.

| Tag helper | What it does |
|---|---|
| ⭐ `<form asp-controller asp-action>` | Builds the form URL **and adds an antiforgery token** automatically for POST forms. |
| ⭐ `<input asp-for="X">` | Sets `id`, `name`, `type`, `value` and validation attributes from the model. |
| `<label asp-for>`, `<textarea asp-for>`, `<select asp-for asp-items>` | Label text from `[Display]`, text areas, dropdowns. |
| `<span asp-validation-for>`, `<div asp-validation-summary>` | Show validation errors. |
| ⭐ `<a asp-controller asp-action asp-route-*>` | Builds links from routes. |
| `<img asp-append-version="true">`, `<script asp-append-version>`, `<link asp-append-version>` | Adds `?v=hash` so browsers reload changed files (cache busting). |
| `<environment include="Development">` | Renders content only in some environments. |
| `<partial name>` | Renders a partial view. |
| `<cache expires-after="...">` | Caches a fragment of the page in memory. |
| `<vc:component-name>` | Invokes a view component (section 4). |

### 🎯 Why Do We Need It?

Tag helpers give you **HTML that is correct by construction**: right `name` attributes for model binding, right URLs from routing, validation attributes from data annotations, and antiforgery tokens in forms, without writing any of it by hand. They also keep views readable for front-end developers.

Without them you hand-write `name="Lines[0].Quantity"`, hard-code URLs, forget the antiforgery token (CSRF hole), and repeat `data-val-*` attributes that drift from the server rules.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: smart labels in a warehouse.** You stick a label "Order 7" on a box (`asp-route-id="7"`), and the system automatically prints the full shipping address (the URL) on it. You write the short intent; the system fills in the details correctly every time.

**Real project view:** every MVC form uses `asp-for` and `asp-action`. CSS and JS includes use `asp-append-version`. Teams write a few **custom tag helpers** for repeated markup, like a `<status-badge status="@order.Status">` or an `<email>` link.

What goes wrong if done the other way:
- **Forgetting `@addTagHelper`** in `_ViewImports.cshtml` (or deleting it): `asp-*` attributes are output as-is and do nothing. Links have no `href`, forms post to the wrong place.
- **Hand-written `<form action="/Orders/Create">` without a token** while the action has `[ValidateAntiForgeryToken]`: every submit fails with 400.
- **Heavy logic in a custom tag helper** (database calls): runs for every element on every page render.

### 💻 Code Examples

**Simplest example: a form built only with tag helpers.**

```csharp
public class OrderForm
{
    [Required, Display(Name = "Customer email")] public string Email { get; set; } = "";
    [Range(1, 10)] public int Quantity { get; set; } = 1;
    public string Size { get; set; } = "M";
}
```

```cshtml
@model OrderForm
@{
    var sizes = new SelectList(new[] { "S", "M", "L" });
}

<form asp-controller="Orders" asp-action="Create" method="post">
    <label asp-for="Email"></label>
    <input asp-for="Email" />
    <span asp-validation-for="Email"></span>

    <input asp-for="Quantity" />
    <select asp-for="Size" asp-items="sizes"></select>

    <button type="submit">Order</button>
</form>
@* Output (simplified):
<form action="/Orders/Create" method="post">
  <label for="Email">Customer email</label>
  <input type="text" id="Email" name="Email" value="" data-val="true" data-val-required="..." />
  <span class="field-validation-valid" data-valmsg-for="Email"></span>
  <input type="number" id="Quantity" name="Quantity" value="1" data-val-range="..." />
  <select id="Size" name="Size"><option>S</option><option selected>M</option><option>L</option></select>
  <button type="submit">Order</button>
  <input name="__RequestVerificationToken" type="hidden" value="CfDJ8..." />
</form>
*@
```

**Fuller version: a custom tag helper.**

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

// Usage: <email address="support@myshop.com"></email>
[HtmlTargetElement("email")]
public class EmailTagHelper : TagHelper
{
    public string Address { get; set; } = "";             // from the address="..." attribute

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "a";                              // <email> becomes <a>
        output.Attributes.SetAttribute("href", $"mailto:{Address}");
        output.Content.SetContent(Address);                // inner text (HTML-encoded)
    }
}
```

```cshtml
@* _ViewImports.cshtml: register tag helpers from your own assembly *@
@addTagHelper *, MyShop

<email address="support@myshop.com"></email>
@* Output: <a href="mailto:support@myshop.com">support@myshop.com</a> *@
```

Step by step:
1. `@addTagHelper *, MyShop` tells Razor to look for tag helpers in the `MyShop` assembly.
2. `[HtmlTargetElement("email")]` says "run me for `<email>` elements". (Without it, the class name `EmailTagHelper` targets `<email>` by convention.)
3. Attribute `address` maps to the `Address` property (kebab-case → PascalCase).
4. `Process` changes the tag name, attributes and content of the output.

**A tag helper that adds to existing elements** (targets an attribute, not a new tag):

```csharp
// <button confirm="Delete this order?">Delete</button>
[HtmlTargetElement("button", Attributes = "confirm")]
public class ConfirmTagHelper : TagHelper
{
    public string Confirm { get; set; } = "";
    public override void Process(TagHelperContext ctx, TagHelperOutput output)
    {
        output.Attributes.SetAttribute("onclick", $"return confirm('{System.Web.HttpUtility.JavaScriptStringEncode(Confirm)}');");
        output.Attributes.RemoveAll("confirm");
    }
}
// Output: <button onclick="return confirm('Delete this order?');">Delete</button>
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `@addTagHelper *, AssemblyName` ⭐ | Enables all tag helpers from an assembly in these views. |
| `@removeTagHelper` / `<!input>` | Disable a tag helper for a view / one element. |
| `TagHelper.Process(ctx, output)` / `ProcessAsync` | Your code that changes the element. |
| `[HtmlTargetElement("tag", Attributes = "x")]` | Which elements/attributes this tag helper runs on. |
| `output.TagName` | Change (or remove with `null`) the element name. |
| `output.Attributes.SetAttribute(name, value)` | Add or replace an attribute. |
| `output.Content.SetContent(text)` / `SetHtmlContent(html)` | Set the inner content (encoded / raw). |
| `await output.GetChildContentAsync()` | Read what was written between the opening and closing tags. |
| `[ViewContext]` property | Access `ViewContext` (route data, `HttpContext`) inside a tag helper. |
| `asp-items` | Takes a `SelectList` / `IEnumerable<SelectListItem>` for `<select>`. |

**Tag helpers vs HTML helpers:**

| | Tag helper | HTML helper |
|---|---|---|
| Looks like | `<input asp-for="Email" />` | `@Html.TextBoxFor(m => m.Email)` |
| Readability for designers | ⭐ Normal HTML | C# method calls |
| Add extra attributes | Just write them: `class="x"` | Anonymous object: `new { @class = "x" }` |
| Status | Modern, preferred | Still supported |

### 🏢 Where It's Used in Real Projects

**1. Cache busting for CSS/JS after each deploy.**

```cshtml
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
@* Output: <link rel="stylesheet" href="/css/site.css?v=Kl_dqr9NVtnMdsM2MUg4qthUnWZm5T1fCEimBPWDNgM" /> *@
```

**2. Different script bundles per environment.**

```cshtml
<environment include="Development">
    <script src="~/js/app.js"></script>
</environment>
<environment exclude="Development">
    <script src="~/js/app.min.js" asp-append-version="true"></script>
</environment>
```

### 🔑 Key Takeaway

Tag helpers are server-side C# that look like HTML attributes/elements. Use `asp-for`, `asp-action`, `asp-route-*` for correct names, URLs, validation and antiforgery tokens. Register them with `@addTagHelper`.

**Memory hook:** "**`asp-` means the server fills it in.**"

---

## 4. View Components

### 🧭 In a Nutshell

A **view component** ⭐ is a small, reusable piece of UI that has **its own logic and its own view**. Think of it as a **mini controller + partial view** that you can drop into any page or layout.

- A class that inherits `ViewComponent` (or ends with `ViewComponent`, or has `[ViewComponent]`).
- One method: `InvokeAsync(...)` (or `Invoke`) that gets data (with DI services) and returns `View(model)`.
- Its view lives at `Views/Shared/Components/{Name}/Default.cshtml` (or `Views/{Controller}/Components/{Name}/...`).
- It is **not reachable by URL** on its own; it is only rendered from a view.
- Invoke it with `@await Component.InvokeAsync("Name", new { arg = 1 })` or the tag helper `<vc:name arg="1"></vc:name>`.

```text
Layout or view
   └── <vc:shopping-cart max-items="5" />
          → ShoppingCartViewComponent.InvokeAsync(maxItems: 5)
                → ICartService (from DI) loads cart
                → View(model)
          → Views/Shared/Components/ShoppingCart/Default.cshtml
```

### 🎯 Why Do We Need It?

View components give you **self-contained widgets that fetch their own data**. A shopping-cart badge, a "recent posts" sidebar or a user menu can appear in the layout on **every** page without every controller action having to load that data.

Without them, you either (a) load cart data in every action and pass it through `ViewBag` (repetitive and easy to forget), or (b) put service calls inside partial views (messy and untestable).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a vending machine in an office.** A **partial view** is a poster on the wall: it shows whatever you hand it. A **view component** is a vending machine: it has its own stock (data from services) and logic (pick, pay, dispense), and you can place it in any room (page) without the room needing to supply anything.

**Real project view:** an e-shop layout contains `<vc:cart-summary />` (item count and total), `<vc:main-menu />` (menu items from the CMS, cached), and on product pages `<vc:related-products product-id="@Model.Id" />`. Each is unit-testable like a controller.

What goes wrong if done the other way:
- **Slow view components:** a view component in the layout runs on **every page**. A slow database call there slows the whole site. Cache it (`IMemoryCache` or the `<cache>` tag helper) and keep it async.
- **Using a view component for static HTML:** unnecessary overhead. A partial is enough when there is no logic.
- **Expecting filters or model binding:** view components don't take part in the filter pipeline or model binding; they take arguments you pass in code.

### 💻 Code Examples

**Simplest example: a "current time" component.**

```csharp
public class ClockViewComponent : ViewComponent
{
    public IViewComponentResult Invoke() => View(DateTime.Now);
}
```

```cshtml
@* Views/Shared/Components/Clock/Default.cshtml *@
@model DateTime
<span class="clock">@Model.ToString("HH:mm")</span>
```

```cshtml
@* Any view or layout *@
@await Component.InvokeAsync("Clock")
@* Output: <span class="clock">14:05</span> *@
```

**Fuller version: an async cart summary with DI, arguments and the tag helper syntax.**

```csharp
public record CartSummaryVm(int ItemCount, decimal Total, IReadOnlyList<string> TopItems);

public class CartSummaryViewComponent(ICartService carts) : ViewComponent
{
    public async Task<IViewComponentResult> InvokeAsync(int maxItems = 3)
    {
        var userId = UserClaimsPrincipal.FindFirst("sub")?.Value;     // ViewComponent exposes User, HttpContext
        if (userId is null)
            return Content("");                                        // nothing for anonymous users

        var cart = await carts.GetAsync(userId);
        var vm = new CartSummaryVm(cart.Count, cart.Total,
                                   cart.Items.Take(maxItems).Select(i => i.Name).ToList());

        return vm.ItemCount == 0 ? View("Empty") : View(vm);           // Default.cshtml or Empty.cshtml
    }
}
```

```cshtml
@* Views/Shared/Components/CartSummary/Default.cshtml *@
@model CartSummaryVm
<div class="cart">
    🛒 @Model.ItemCount items, @Model.Total.ToString("C")
    <ul>@foreach (var n in Model.TopItems) { <li>@n</li> }</ul>
</div>

@* Views/Shared/Components/CartSummary/Empty.cshtml *@
<div class="cart">Your cart is empty</div>
```

```cshtml
@* _ViewImports.cshtml must include: @addTagHelper *, MyShop *@

@* In _Layout.cshtml, two equivalent ways: *@
<vc:cart-summary max-items="5"></vc:cart-summary>
@await Component.InvokeAsync("CartSummary", new { maxItems = 5 })
@* Output: <div class="cart">🛒 2 items, $68.98 <ul><li>Mouse</li><li>Keyboard</li></ul></div> *@
```

Step by step:
1. The layout renders `<vc:cart-summary max-items="5">`. The name is the class name without `ViewComponent`, in kebab-case.
2. MVC creates `CartSummaryViewComponent` through DI (injecting `ICartService`).
3. `InvokeAsync(maxItems: 5)` runs and loads the cart.
4. `View(vm)` renders `Components/CartSummary/Default.cshtml`; `View("Empty")` renders `Empty.cshtml`.
5. The HTML is inserted into the layout where the tag was.

**Refreshing a view component with AJAX:** a controller action can return it directly.

```csharp
public IActionResult CartWidget() => ViewComponent("CartSummary", new { maxItems = 5 });
// fetch('/Home/CartWidget') → replaces the cart HTML after "Add to cart"
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ViewComponent` base class ⭐ | Gives `View()`, `Content()`, `HttpContext`, `User`, `ViewData`, `RouteData`. |
| `InvokeAsync(...)` / `Invoke(...)` ⭐ | The single entry method; its parameters are the arguments you pass. |
| `View()` / `View(model)` / `View("Name", model)` | Renders `Default.cshtml` or a named view in the component's folder. |
| `Content("text")` | Returns plain (encoded) text. |
| `@await Component.InvokeAsync("Name", new { ... })` | Renders the component from a view. |
| `<vc:name arg="...">` | Tag helper syntax (needs `@addTagHelper *, YourAssembly`). |
| `ViewComponent("Name", args)` (in a controller) | Returns the component's HTML as an action result. |
| `[ViewComponent(Name = "X")]` | Give the component a different name. |

### 🏢 Where It's Used in Real Projects

**1. A cached navigation menu from a CMS.**

```csharp
public class MainMenuViewComponent(IMenuService menus, IMemoryCache cache) : ViewComponent
{
    public async Task<IViewComponentResult> InvokeAsync()
    {
        var items = await cache.GetOrCreateAsync("main-menu", e =>
        {
            e.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
            return menus.LoadAsync();
        });
        return View(items);
    }
}
```

**2. Related products on a product page.**

```cshtml
<vc:related-products product-id="@Model.Id" count="4"></vc:related-products>
```

### 🤔 Which One Should I Use?

| Need | Partial view | View component | Tag helper |
|---|---|---|---|
| Reuse a fragment of HTML with data the page already has | ⭐ ✅ | Overkill | ❌ |
| Widget that loads its **own** data (DI, async) | ❌ | ⭐ ✅ | ❌ |
| Change or generate a single HTML element/attribute | ❌ | ❌ | ⭐ ✅ |
| Has its own `.cshtml` view | ✅ | ✅ | ❌ (builds output in C#) |
| Unit-testable logic | Little logic | ✅ | ✅ |
| Reachable by URL | Only via an action | Only via an action | ❌ |

```mermaid
flowchart TD
    A["Need reusable UI"] --> B{"Changes ONE element or attribute?"}
    B -->|"Yes"| T["Tag helper"]
    B -->|"No"| C{"Needs its own data or logic?"}
    C -->|"Yes"| V["View component"]
    C -->|"No, data comes from the page"| P["Partial view"]
```

### 🔑 Key Takeaway

A view component = mini controller + view for a widget that loads its own data. Partial = just HTML with the caller's data. Tag helper = changes one element.

**Memory hook:** "**Partial is a poster, view component is a vending machine, tag helper is a smart label.**"

---

## Common Mistakes and Gotchas

### Razor Views and Razor Syntax

- Using `@Html.Raw` with user input → XSS. Let Razor encode, or sanitise HTML with a library first.
- Writing `@Model.Price * 2` and getting `19.99 * 2` as text. Use `@(Model.Price * 2)`.
- Putting service calls or LINQ queries against `DbContext` in views. Load data in the controller.

```cshtml
@* ❌ Query while rendering *@
@foreach (var o in Model.Customer.Orders) { ... }   @* lazy-load query per customer *@

@* ✅ Controller builds a view model with the orders already loaded *@
@foreach (var o in Model.Orders) { ... }
```

### Layouts, ViewStart, ViewImports and Partial Views

- `@RenderSection("Scripts")` without `required: false` → error on pages without that section.
- Using sync `@Html.Partial(...)`. Use `<partial>` or `await Html.PartialAsync`.
- Expecting a partial to load its own data. Use a view component.
- Putting `@addTagHelper` in one view only and wondering why other views don't work; put it in `_ViewImports.cshtml`.

### Tag Helpers

- Missing `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers` → `asp-*` attributes are ignored.
- Forgetting `@addTagHelper *, YourAssembly` for custom tag helpers and `<vc:...>` view component tags.
- Writing `asp-route="7"` instead of `asp-route-id="7"`; the parameter name goes after `asp-route-`.

```cshtml
@* ❌ No id in the URL *@
<a asp-action="Details" asp-route="7">View</a>

@* ✅ *@
<a asp-action="Details" asp-route-id="7">View</a>
```

### View Components

- Slow, uncached view components in the layout slow down every page.
- Wrong folder: the view must be at `Views/Shared/Components/{NameWithoutSuffix}/Default.cshtml`.
- Passing arguments with wrong names: `new { maxItem = 5 }` doesn't match `maxItems` and the default is silently used.

---

## Try It Yourself

1. **(Easy)** Write a strongly typed view for `record Person(string Name, int Age)` that shows "Adult" or "Minor" next to the name.
2. **(Medium)** Create a custom tag helper `<badge color="green">New</badge>` that renders `<span class="badge badge-green">New</span>`.
3. **(Medium)** Create a `NotificationCountViewComponent` that gets the unread count from an injected `INotificationService` and renders `🔔 3`. Show how to call it from the layout with the tag helper syntax.

### Answers

1.
```cshtml
@model Person
<p>@Model.Name (@(Model.Age >= 18 ? "Adult" : "Minor"))</p>
@* new Person("Ana", 30) → Output: <p>Ana (Adult)</p> *@
```

2.
```csharp
[HtmlTargetElement("badge")]
public class BadgeTagHelper : TagHelper
{
    public string Color { get; set; } = "gray";

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "span";
        output.Attributes.SetAttribute("class", $"badge badge-{Color}");
        // inner content "New" is kept as is
    }
}
// _ViewImports.cshtml: @addTagHelper *, MyShop
// <badge color="green">New</badge> → Output: <span class="badge badge-green">New</span>
```

3.
```csharp
public class NotificationCountViewComponent(INotificationService notifications) : ViewComponent
{
    public async Task<IViewComponentResult> InvokeAsync()
    {
        int count = await notifications.UnreadCountAsync(UserClaimsPrincipal);
        return View(count);
    }
}
```
```cshtml
@* Views/Shared/Components/NotificationCount/Default.cshtml *@
@model int
<span>🔔 @Model</span>

@* _Layout.cshtml (with @addTagHelper *, MyShop in _ViewImports) *@
<vc:notification-count></vc:notification-count>
@* Output: <span>🔔 3</span> *@
```

---

## Interview Questions

### Q1. What is Razor? ⭐

> **Answer:** Razor is the ASP.NET Core template syntax for mixing HTML with C#, using `@` to switch into C#. `.cshtml` files are compiled into C# classes at build time, support strongly typed models with `@model`, and HTML-encode output by default to prevent XSS.

---

### Q2. How does MVC find the view for an action? ⭐

> **Answer:** For `View()` in `ProductsController.Details`, it looks for `Views/Products/Details.cshtml`, then `Views/Shared/Details.cshtml` (area folders first if the controller is in an area). You can pass a name or a full path (`~/Views/...`) to `View()` to override this.

---

### Q3. What are _ViewStart.cshtml and _ViewImports.cshtml? ⭐

> **Answer:** `_ViewStart.cshtml` runs before every view in its folder tree, usually to set `Layout`. `_ViewImports.cshtml` holds shared directives (`@using`, `@addTagHelper`, `@inject`, `@model` base types) for all views in its folder tree. Both are hierarchical: a file in a subfolder adds to or overrides the parent one.

---

### Q4. What is a layout and what do RenderBody and RenderSection do?

> **Answer:** A layout is the shared page frame. `@RenderBody()` marks where the current view's content goes (exactly once). `@RenderSection("Name", required: false)` marks where a named `@section Name { }` from the view goes, commonly used for page-specific scripts.

---

### Q5. What is a partial view? ⭐

> **Answer:** A reusable `.cshtml` fragment rendered inside another view with `<partial name="_X" model="..." />` or `await Html.PartialAsync`. It has no own logic or data access; it uses the model the caller passes. Use it to avoid duplicating markup like cards or form blocks.

---

### Q6. What are tag helpers and how are they different from HTML helpers? ⭐

> **Answer:** Tag helpers are server-side classes that process HTML elements and attributes during rendering, e.g. `<input asp-for="Email">`, `<a asp-action="Details" asp-route-id="7">`, `<form asp-action="Create">` (adds an antiforgery token). HTML helpers do similar work through C# method calls (`@Html.TextBoxFor(...)`). Tag helpers look like normal HTML, are easier for front-end developers, and are the modern choice.

---

### Q7. How do you create a custom tag helper?

> **Answer:** Inherit `TagHelper`, optionally add `[HtmlTargetElement("tag", Attributes = "...")]`, expose public properties for attributes (kebab-case maps to PascalCase), and override `Process`/`ProcessAsync` to change `output.TagName`, `output.Attributes` and `output.Content`. Register it with `@addTagHelper *, YourAssembly` in `_ViewImports.cshtml`.

---

### Q8. What is a view component? ⭐

> **Answer:** A reusable UI widget with its own logic and view: a class inheriting `ViewComponent` with an `InvokeAsync` method that can use DI services and returns `View(model)`. Its view lives in `Views/Shared/Components/{Name}/Default.cshtml`. It is invoked from views with `@await Component.InvokeAsync("Name", args)` or `<vc:name>`. It is not reachable directly by URL.

---

### Q9. What is the difference between a partial view and a view component? ⭐

> **Answer:**

| | Partial view | View component |
|---|---|---|
| Logic / data loading | None, uses caller's model | Own `InvokeAsync` with DI and async |
| Typical use | Repeated markup | Cart badge, menu, sidebar widgets |
| Testable | Little to test | Yes, like a controller |
| Invocation | `<partial name>` | `<vc:name>` / `Component.InvokeAsync` |

---

### Q10. How does Razor protect against XSS?

> **Answer:** Every `@expression` is HTML-encoded by default, so characters like `<` and `>` become `&lt;` and `&gt;` and user input is displayed as text instead of executed. `@Html.Raw` bypasses encoding and must only be used for trusted or sanitised HTML.

---

### Q11. How does the form tag helper help with CSRF?

> **Answer:** `<form asp-action="..." method="post">` automatically adds a hidden `__RequestVerificationToken` field. Actions marked `[ValidateAntiForgeryToken]` (or a global `AutoValidateAntiforgeryTokenAttribute`) reject POSTs without a valid token, which blocks cross-site request forgery. More on security in [08-Security](../../08-Security/README.md).

---

### Q12. What does asp-append-version do?

> **Answer:** It appends a hash of the file's content as a query string (`site.css?v=abc123`). When the file changes, the hash changes, so browsers download the new version instead of using a stale cached copy (cache busting).

---

### Q13. Can a view component be returned from a controller action?

> **Answer:** Yes. `return ViewComponent("CartSummary", new { maxItems = 5 });` renders the component's HTML as the response, which is handy for refreshing a widget with AJAX without reloading the page.

---

Prev: [Validation: Data Annotations, FluentValidation and Remote Validation](04-Validation-DataAnnotations-FluentValidation.md)

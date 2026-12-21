# Model Binding: FromBody, FromQuery, FromRoute

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. How Model Binding Works](#1-how-model-binding-works)
- [2. Binding Source Attributes](#2-binding-source-attributes)
- [3. Complex Types, Collections and Over-Posting](#3-complex-types-collections-and-over-posting)
- [4. Custom Binding with TryParse and IModelBinder](#4-custom-binding-with-tryparse-and-imodelbinder)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

An HTTP request is just text: a URL, some headers, maybe a form or a JSON body. Your action, however, wants real C# values like `int id`, `DateOnly from` or a `CreateOrderDto`. **Model binding** is the part of ASP.NET Core that reads the request, finds the right pieces of text, converts them to your parameter types, and records any problems. **Parameter binding** is the same idea for Minimal APIs. Understanding where each value comes from (route, query string, body, form, header, DI) is essential for debugging "my parameter is always null" bugs, and the `[FromBody]` / `[FromQuery]` / `[FromRoute]` attributes are a favourite interview topic.

This note covers:
- **How model binding works**: the sources it searches, the order, type conversion, and `ModelState`.
- **Binding source attributes**: `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromForm]`, `[FromHeader]`, `[FromServices]`, `[FromKeyedServices]`, and how Minimal APIs use the same ideas.
- **Complex types, collections and over-posting**: binding objects, lists and dictionaries, and how to stop users setting fields they shouldn't.
- **Custom binding**: `TryParse` / `IParsable<T>` for simple types, and `IModelBinder` for full control.

**Summary to remember:** model binding turns **request data into action parameters**. Simple types come from **route, then query (and form in MVC)**; a complex type comes from the **form** in MVC or the **JSON body** with `[ApiController]`. Use `[FromXxx]` attributes to say exactly where a value comes from. Only **one** parameter can be `[FromBody]`. Binding errors don't throw; they go into **`ModelState`**.

**Before you read this:** [Routing](02-Routing-Conventional-Attribute-Constraints.md) (where route values come from) and [Controllers and actions](01-MVC-Pattern-Controllers-and-Actions.md). [Keyed services](../03-Dependency-Injection/03-IServiceProvider-Scopes-and-Keyed-Services.md) for `[FromKeyedServices]`.

---

## 1. How Model Binding Works

### 🧭 In a Nutshell

For **each action parameter** (and each public property of a complex parameter), model binding:

1. **Picks a name** to look for (the parameter name, e.g. `id`, or a name you set with `Name = "..."`).
2. **Searches value providers** (sources of request data) for that name.
3. **Converts** the text to the target type (`"42"` → `42`) using type converters or `TryParse`.
4. **Records errors** in `ModelState` if conversion fails or a required value is missing. It does **not** throw.
5. Then **validation** runs (see [Validation](04-Validation-DataAnnotations-FluentValidation.md)).

Default search order for MVC controllers **without** `[ApiController]`:

| Order | Source | Example |
|---|---|---|
| 1 | Form fields (POST with `application/x-www-form-urlencoded` or `multipart/form-data`) | `<input name="id" value="42">` |
| 2 | Route values | `/products/42` with template `{id}` |
| 3 | Query string | `/products?id=42` |
| (files) | Uploaded files | `IFormFile` parameters |

The **request body** (JSON) is **never** read unless the parameter is `[FromBody]` (or inferred as body by `[ApiController]`, see section 2).

```mermaid
flowchart TD
    R["HTTP request"] --> VP["Value providers: form, route, query, headers, body formatter"]
    VP --> MB["Model binder for each parameter type"]
    MB --> C["Convert text to C# type"]
    C -->|"ok"| P["Action parameter filled"]
    C -->|"fails"| MS["Error added to ModelState (parameter gets default value)"]
    P --> V["Validation runs"]
    MS --> V
    V --> A["Action executes (check ModelState.IsValid)"]
```

### 🎯 Why Do We Need It?

Model binding gives you **typed, ready-to-use parameters** so your action reads like a normal C# method. It handles parsing, culture, nested objects, collections and files, and it collects all problems in one place (`ModelState`) instead of crashing.

Without it, every action would start with lines like `int.Parse(Request.Query["page"])`, which throw on bad input, ignore missing values, and repeat the same code everywhere.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a mail room clerk filling a form for you.** You hand over an envelope (the request). The clerk looks in the address (route), the sticky notes on the front (query string), and the letter inside (form/body), copies each value into the right box on your form (parameters), and writes "could not read this" in the margin (ModelState) instead of throwing the envelope away.

**Real project view:** an MVC form post binds `<input name="Email">` straight into `model.Email`. An API endpoint binds `{id}` from the route and the JSON body into a DTO. When a field arrives empty, the first thing a senior developer checks is: **which source was it in, and what source did the binder look at?**

What goes wrong if done the other way:
- **Silent default values:** if `page=abc` can't convert to `int`, `page` becomes `0` and an error goes into `ModelState`. If you never check `ModelState.IsValid` (and don't use `[ApiController]`), the action runs with wrong data.
- **Same name in two places:** `/orders/5?id=9` with a parameter `id` takes the route value `5` first (MVC order) and you may not notice the conflict. Be explicit with attributes.

### 💻 Code Examples

**Simplest example: route + query binding.**

```csharp
public class ProductsController : Controller
{
    // Route: {controller}/{action}/{id?}
    public IActionResult Search(int id, string? sort, int page = 1)
        => Content($"id={id}, sort={sort}, page={page}");
}
// GET /Products/Search/5?sort=price&page=2
// Output: id=5, sort=price, page=2

// GET /Products/Search/5
// Output: id=5, sort=, page=1      (missing values: null / default parameter value)
```

**What happens with bad input:**

```csharp
public IActionResult Page(int page)
{
    if (!ModelState.IsValid)
    {
        var error = ModelState["page"]!.Errors[0].ErrorMessage;
        return BadRequest(error);
    }
    return Content($"page {page}");
}
// GET /Products/Page?page=abc
// Output (400): The value 'abc' is not valid for page.
```

Step by step:
1. The binder finds `page=abc` in the query string.
2. Converting `"abc"` to `int` fails.
3. `page` gets `0` (the default for `int`), and an error is added to `ModelState["page"]`.
4. Your code checks `ModelState.IsValid` and returns 400.

**Culture note:** route and query values are converted with the **invariant culture** (so `1.5` always means one and a half), while **form** values use the **current culture** of the request.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ModelState.IsValid` ⭐ | `false` if binding or validation produced any error. |
| `ModelState["name"].Errors` | The error messages for one field. |
| `ModelState.AddModelError(key, msg)` | Add your own error. |
| `TryUpdateModelAsync(model)` | Bind request data into an **existing** object on demand. |
| `IValueProvider` | A source of raw values (form, route, query...). |
| `IModelBinder` | The thing that turns raw values into a typed object. |

### 🔑 Key Takeaway

Model binding = find by **name** → **convert** → record **errors in ModelState**. Simple types search form → route → query (in MVC); JSON bodies are read only for `[FromBody]`.

**Memory hook:** "**Bind never throws; it writes in ModelState.**"

---

## 2. Binding Source Attributes

### 🧭 In a Nutshell

**Binding source attributes** ⭐ tell model binding **exactly** where to get a value, instead of searching:

| Attribute | Reads from | Typical use |
|---|---|---|
| ⭐ `[FromRoute]` | Route values (`/orders/{id}`) | Resource IDs |
| ⭐ `[FromQuery]` | Query string (`?page=2`) | Paging, filters, sorting |
| ⭐ `[FromBody]` | Request **body**, via an **input formatter** (usually System.Text.Json) | JSON DTOs for POST/PUT |
| `[FromForm]` | Form fields (`x-www-form-urlencoded`, `multipart/form-data`) | HTML forms, file uploads |
| `[FromHeader]` | HTTP headers | `X-Correlation-Id`, `If-Match` |
| `[FromServices]` | **DI container** (not the request) | Using a service in just one action |
| `[FromKeyedServices("key")]` | Keyed DI service (.NET 8+) | Choosing one of several implementations |

You can rename what the binder looks for: `[FromQuery(Name = "q")] string search` reads `?q=...`.

**`[ApiController]` inference** (details in [03-Web-API/02-Building-APIs](../../03-Web-API/02-Building-APIs/README.md)): with this attribute you can skip most source attributes because it **infers** them:

| Parameter | Inferred source |
|---|---|
| Complex type (a class/record) | `[FromBody]` |
| `IFormFile`, `IFormFileCollection` | `[FromForm]` |
| Name matches a route parameter | `[FromRoute]` |
| A type registered in DI (.NET 7+) | `[FromServices]` |
| Any other simple type | `[FromQuery]` |

### 🎯 Why Do We Need It?

These attributes give you **predictable, self-documenting binding**. Reading `[FromHeader] string tenant` tells everyone (and Swagger) where the value comes from, and the binder never accidentally picks the same name from a different place.

Without them, values come from "the first source that has that name", which can surprise you, and a JSON body is never read at all in a plain MVC controller, so your DTO arrives with every property empty.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a delivery driver with exact instructions.** Instead of "find Mr. Smith somewhere in the building" (search order), you say "Flat 5, second floor" (`[FromRoute]`), "the note on the door" (`[FromHeader]`), or "the parcel itself" (`[FromBody]`).

**Real project view:** a typical update endpoint takes the ID from the route, the changes from the JSON body, a concurrency version from a header, and a service from DI:

```csharp
[HttpPut("{id:int}")]
public async Task<IActionResult> Update(
    [FromRoute] int id,
    [FromBody] UpdateOrderDto dto,
    [FromHeader(Name = "If-Match")] string? etag,
    [FromServices] IOrderService orders) { /* ... */ return NoContent(); }
```

What goes wrong if done the other way:
- **Two `[FromBody]` parameters:** the body is a stream that can be read only once by the formatter. ASP.NET Core throws an error at startup/first request. Wrap both in one DTO.
- **JSON posted to an MVC action without `[FromBody]`:** properties stay null/default, with no error, because MVC looked in the form and query only.
- **Wrong `Content-Type`:** sending JSON without `Content-Type: application/json` to a `[FromBody]` parameter gives **415 Unsupported Media Type**.

### 💻 Code Examples

**Simplest example: each source once.**

```csharp
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get(
        [FromRoute] int id,
        [FromQuery] bool includeItems,
        [FromHeader(Name = "X-Tenant")] string tenant)
        => Ok(new { id, includeItems, tenant });
}
// GET /api/orders/7?includeItems=true   with header X-Tenant: acme
// Output: {"id":7,"includeItems":true,"tenant":"acme"}
```

**JSON body and form:**

```csharp
public record CreateOrderDto(string Customer, List<int> ProductIds);

[HttpPost]
public IActionResult Create([FromBody] CreateOrderDto dto)
    => Ok($"{dto.Customer} ordered {dto.ProductIds.Count} items");
// POST /api/orders
// Content-Type: application/json
// {"customer":"Ana","productIds":[1,2,3]}
// Output: "Ana ordered 3 items"

[HttpPost("upload")]
public IActionResult Upload([FromForm] string title, IFormFile file)
    => Ok($"{title}: {file.FileName} ({file.Length} bytes)");
// multipart/form-data with fields title=Invoice, file=inv.pdf
// Output: "Invoice: inv.pdf (20480 bytes)"
```

**Services and keyed services in one action:**

```csharp
// Program.cs
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

[HttpPost("{id:int}/notify")]
public IActionResult Notify(int id, [FromKeyedServices("sms")] INotifier notifier)
{
    notifier.Send($"Order {id} shipped");
    return Accepted();
}
```

**Minimal APIs use the same attributes** (this is called **parameter binding**). The rules are similar: route names → route, simple types → query, complex types → JSON body, DI types → services. `[AsParameters]` groups many parameters into one object. More on Minimal APIs in [Building APIs](../../03-Web-API/02-Building-APIs/README.md).

```csharp
app.MapGet("/api/items/{id:int}", (int id, [FromQuery] string? sort, ILogger<Program> log) =>
{
    log.LogInformation("Get {Id}", id);
    return Results.Ok(new { id, sort });
});

public record Paging(int Page = 1, int Size = 20);
app.MapGet("/api/items", ([AsParameters] Paging p) => Results.Ok(p));
// GET /api/items?page=3 → {"page":3,"size":20}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[FromRoute(Name = "x")]` | Read route value `x`. |
| `[FromQuery(Name = "x")]` | Read query string key `x`. |
| `[FromBody]` | Deserialize the whole body with an input formatter. Only one per action. |
| `[FromForm(Name = "x")]` | Read a form field (or file). |
| `[FromHeader(Name = "x")]` | Read a header (names are case-insensitive). |
| `[FromServices]` | Resolve from DI for this action only. |
| `[FromKeyedServices("k")]` | Resolve a keyed DI registration. |
| `[AsParameters]` (Minimal APIs) | Bind many parameters from one class's properties. |
| `[FromBody(EmptyBodyBehavior = EmptyBodyBehavior.Allow)]` | Accept an empty body (parameter becomes null). |
| `IFormFile` | An uploaded file: `FileName`, `Length`, `OpenReadStream()`, `CopyToAsync()`. |

### 🏢 Where It's Used in Real Projects

**1. Correlation ID header for tracing across services.**

```csharp
[HttpGet("{id:int}")]
public IActionResult Get(int id, [FromHeader(Name = "X-Correlation-Id")] string? correlationId)
{
    _logger.LogInformation("Order {Id} requested, corr {Corr}", id, correlationId);
    return Ok();
}
```

**2. Search endpoint with a short public query name.**

```csharp
[HttpGet("search")]
public IActionResult Search([FromQuery(Name = "q")] string term, [FromQuery] int page = 1)
    => Ok(new { term, page });
// GET /api/products/search?q=mouse&page=2 → {"term":"mouse","page":2}
```

### 🤔 Which One Should I Use?

| Data | Attribute |
|---|---|
| Which resource (ID, slug) | `[FromRoute]` |
| Optional filters, paging, sort | `[FromQuery]` |
| A JSON object being created/updated | ⭐ `[FromBody]` |
| An HTML form post or file upload | `[FromForm]` |
| Metadata (tenant, correlation, ETag) | `[FromHeader]` |
| A dependency used by one action only | `[FromServices]` / `[FromKeyedServices]` |

### 🔑 Key Takeaway

Say where each value comes from with `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromForm]`, `[FromHeader]`, `[FromServices]`. `[ApiController]` infers most of them. **One body per request.**

**Memory hook:** "**Route = which one, Query = how, Body = what, Header = about it.**"

---

## 3. Complex Types, Collections and Over-Posting

### 🧭 In a Nutshell

- A **complex type** is a class or record with properties. Model binding creates it and fills **each public settable property** by name (for MVC form/query/route sources), or deserializes it from JSON (for `[FromBody]`).
- Nested properties use dotted names: `Address.City`. Collections use indexes: `Items[0].Name`, or repeated keys: `?ids=1&ids=2`.
- **Over-posting** ⭐ (also called **mass assignment**) is a security bug: an attacker adds extra fields to the request (`IsAdmin=true`) and the binder sets them because they exist on the model.

| Request data | Binds to |
|---|---|
| `?ids=1&ids=2&ids=3` | `int[] ids` or `List<int> ids` |
| `Items[0].Name=A&Items[1].Name=B` | `List<Item> Items` |
| `Address.City=Pune` | `customer.Address.City` |
| `Prices[apple]=1.5&Prices[pear]=2` | `Dictionary<string, decimal> Prices` |

### 🎯 Why Do We Need It?

Complex binding lets one action take a **whole form or object** as a single parameter, which keeps signatures short and makes validation easy. Knowing over-posting rules **protects your data**: users should only change fields you meant them to change.

Without this knowledge, teams bind EF entities straight from forms, and one crafted request can set a price, owner ID or role.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel check-in form.** The receptionist copies each box from your form onto the booking record. Over-posting is a guest writing "Room upgrade: Presidential Suite, Price: 0" in the margin. A careful receptionist only copies the boxes printed on the official form (a **DTO / input model**).

**Real project view:** teams use a separate **input model** (DTO) for every form or endpoint, containing only editable fields, then map it to the entity in a service. `[Bind]` is the older MVC way to whitelist fields.

What goes wrong if done the other way:
- **Binding the entity:** `public IActionResult Edit(User user)` where `User` has `IsAdmin`. Anyone can promote themselves by adding a hidden field.
- **Huge collections:** binding thousands of indexed form fields is slow; MVC caps it with `MaxModelBindingCollectionSize` (default 1024) and form limits.

### 💻 Code Examples

**Simplest example: a complex type from query string.**

```csharp
public class ProductFilter
{
    public string? Category { get; set; }
    public decimal? MaxPrice { get; set; }
    public List<string> Tags { get; set; } = [];
}

public IActionResult List([FromQuery] ProductFilter filter)
    => Content($"{filter.Category} <= {filter.MaxPrice}, tags: {string.Join(",", filter.Tags)}");
// GET /Products/List?category=books&maxPrice=20&tags=new&tags=sale
// Output: books <= 20, tags: new,sale
```

**Over-posting: the bug and three fixes.**

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public bool IsAdmin { get; set; }          // must NOT be set from a form
}

// ❌ Vulnerable: a POST with Name=Bob&IsAdmin=true makes Bob an admin
[HttpPost]
public IActionResult EditBad(User user) { _db.Update(user); _db.SaveChanges(); return Ok(); }

// ✅ Fix 1 (best): an input model with only editable fields
public record EditUserInput(string Name);

[HttpPost]
public async Task<IActionResult> Edit(int id, EditUserInput input)
{
    var user = await _db.Users.FindAsync(id);
    if (user is null) return NotFound();
    user.Name = input.Name;                  // copy only allowed fields
    await _db.SaveChangesAsync();
    return RedirectToAction(nameof(Index));
}

// ✅ Fix 2 (older MVC style): whitelist properties
[HttpPost]
public IActionResult EditWithBind([Bind("Id,Name")] User user) { /* ... */ return Ok(); }

// ✅ Fix 3: block one property permanently
public class Account
{
    public string Name { get; set; } = "";
    [BindNever] public bool IsAdmin { get; set; }
}
```

**Records and constructors:** model binding can create records through their constructor (`public record EditUserInput(string Name)`), so immutable input models work for both forms and JSON.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[Bind("A,B")]` | Only bind these properties for this parameter (MVC). |
| `[BindNever]` | Never bind this property from the request. |
| `[BindRequired]` | Add a ModelState error if this value is **missing** from the request (not just empty). Applies to non-body sources. |
| `[ModelBinder(Name = "x")]` | Change the name or binder used for a property/parameter. |
| `TryUpdateModelAsync(entity, "", x => x.Name)` | Update only listed properties of an existing object. |
| `MvcOptions.MaxModelBindingCollectionSize` | Max items bound into a collection (protects the server). |
| `[JsonIgnore]` | For `[FromBody]` JSON: ignore a property during (de)serialization. |

Note: `[Bind]`, `[BindNever]` and `[BindRequired]` affect **form/route/query** binding. For `[FromBody]` JSON, the JSON serializer decides, so use a DTO or `[JsonIgnore]`.

### 🏢 Where It's Used in Real Projects

**1. Editing order lines in one HTML form.**

```cshtml
@for (int i = 0; i < Model.Lines.Count; i++)
{
    <input asp-for="Lines[i].ProductId" type="hidden" />
    <input asp-for="Lines[i].Quantity" />
}
@* Posts Lines[0].ProductId=1&Lines[0].Quantity=2&Lines[1]... → List<OrderLine> Lines *@
```

**2. Partial updates with an allow-list.**

```csharp
[HttpPost]
public async Task<IActionResult> Profile(int id)
{
    var user = await _db.Users.FindAsync(id);
    if (await TryUpdateModelAsync(user!, "", u => u.Name, u => u.Phone))   // only these two
    {
        await _db.SaveChangesAsync();
        return RedirectToAction(nameof(Profile), new { id });
    }
    return View(user);
}
```

### 🔑 Key Takeaway

Complex types bind property by property (`Address.City`, `Items[0].Name`) or from JSON. **Never bind entities directly**; use an input DTO to prevent over-posting.

**Rule of thumb:** "**Bind to what the user may change, nothing more.**"

---

## 4. Custom Binding with TryParse and IModelBinder

### 🧭 In a Nutshell

When the built-in binders don't know how to create your type, you have two options:

| Option | Effort | When |
|---|---|---|
| ⭐ **`TryParse` / `IParsable<T>`** (.NET 7+) | One static method on your type | A **simple** value type from one string: `?range=10-20`, `/geo/12.5,77.1` |
| **`IModelBinder`** | A binder class (+ optional provider) | Full control: read several sources, call services, build complex objects |

If your type has `public static bool TryParse(string? value, IFormatProvider? provider, out T result)` (or implements `IParsable<T>`), MVC and Minimal APIs treat it as a **simple type** that binds from route/query/header automatically.

### 🎯 Why Do We Need It?

Custom binding lets your actions take **meaningful domain types** (`OrderNumber`, `DateRange`, `GeoPoint`) instead of raw strings that every action must parse and validate again. Parsing rules live in one place, and actions stay clean.

Without it, each action repeats `var parts = range.Split('-'); int.Parse(parts[0])...`, with subtle differences and different error handling.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a currency exchange desk.** The built-in binders understand common "currencies" (int, string, Guid, DateTime). `TryParse` is teaching the desk one new currency. `IModelBinder` is hiring a specialist who can check several documents before handing you the money.

**Real project view:** APIs often add `TryParse` to strongly typed IDs (`CustomerId`) and date ranges. `IModelBinder` is used less often: for example, building a "current tenant" object from a header plus a database lookup, or decoding a compressed/encoded query parameter.

What goes wrong if done the other way:
- **Throwing from a binder:** an exception becomes a 500 error. Instead, add a ModelState error and return a failed binding result so the client gets 400.
- **Heavy work in binders:** database calls in a binder run for every request that uses the type; keep them cheap or move the lookup into the action/service.

### 💻 Code Examples

**Simplest example: `TryParse` on a record.**

```csharp
public readonly record struct PriceRange(decimal Min, decimal Max) : IParsable<PriceRange>
{
    public static PriceRange Parse(string s, IFormatProvider? provider)
        => TryParse(s, provider, out var r) ? r : throw new FormatException();

    public static bool TryParse(string? s, IFormatProvider? provider, out PriceRange result)
    {
        result = default;
        var parts = s?.Split('-');
        if (parts is not { Length: 2 }) return false;
        if (!decimal.TryParse(parts[0], provider, out var min)) return false;
        if (!decimal.TryParse(parts[1], provider, out var max)) return false;
        result = new PriceRange(min, max);
        return true;
    }
}

[HttpGet("api/products")]
public IActionResult List([FromQuery] PriceRange price) => Ok(price);
// GET /api/products?price=10-50  → {"min":10,"max":50}
// GET /api/products?price=oops   → 400 (ModelState: The value 'oops' is not valid for price.)
```

**Fuller version: an `IModelBinder` that reads a comma-separated list.**

```csharp
using Microsoft.AspNetCore.Mvc.ModelBinding;

public class CsvIntBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext ctx)
    {
        var raw = ctx.ValueProvider.GetValue(ctx.ModelName).FirstValue;   // e.g. "1,2,3"
        if (string.IsNullOrWhiteSpace(raw))
            return Task.CompletedTask;                                     // nothing to bind

        var list = new List<int>();
        foreach (var part in raw.Split(','))
        {
            if (!int.TryParse(part, out var n))
            {
                ctx.ModelState.TryAddModelError(ctx.ModelName, $"'{part}' is not a number.");
                ctx.Result = ModelBindingResult.Failed();
                return Task.CompletedTask;
            }
            list.Add(n);
        }
        ctx.Result = ModelBindingResult.Success(list);
        return Task.CompletedTask;
    }
}

[HttpGet("api/orders/batch")]
public IActionResult Batch([ModelBinder(typeof(CsvIntBinder))] List<int> ids) => Ok(ids);
// GET /api/orders/batch?ids=4,8,15  → [4,8,15]
// GET /api/orders/batch?ids=4,x     → 400 with "'x' is not a number."
```

Step by step:
1. `[ModelBinder(typeof(CsvIntBinder))]` tells MVC to use your binder for this parameter.
2. `ctx.ValueProvider.GetValue(ctx.ModelName)` reads `ids` from route/query/form.
3. Your code converts the text; on failure it adds a ModelState error and sets `Failed()`.
4. On success, `ModelBindingResult.Success(list)` hands the value to the action.

**Applying a binder globally with a provider:**

```csharp
public class CsvListBinderProvider : IModelBinderProvider
{
    public IModelBinder? GetBinder(ModelBinderProviderContext context)
        => context.Metadata.ModelType == typeof(CsvList) ? new CsvListBinder() : null;
}

builder.Services.AddControllers(o => o.ModelBinderProviders.Insert(0, new CsvListBinderProvider()));
```

(`CsvList` is your own small wrapper type and `CsvListBinder` a binder like `CsvIntBinder` above. A wrapper type is used so the provider doesn't hijack **every** `List<int>` in the app. Insert at index 0 so yours wins over the built-ins.)

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `static bool TryParse(string?, IFormatProvider?, out T)` | Lets MVC and Minimal APIs bind `T` from a single string. |
| `IParsable<T>` | The interface version of `Parse`/`TryParse` (.NET 7+). |
| `IModelBinder.BindModelAsync(ctx)` | Your custom binding logic. |
| `ctx.ModelName` | The name to look up (parameter or prefixed property name). |
| `ctx.ValueProvider.GetValue(name)` | Reads raw values from form/route/query. |
| `ctx.Result = ModelBindingResult.Success(x)` / `.Failed()` | Reports the outcome. |
| `ctx.ModelState.TryAddModelError(key, msg)` | Records a friendly error instead of throwing. |
| `[ModelBinder(typeof(T))]` | Use a specific binder for one parameter, property or type. |
| `IModelBinderProvider` + `ModelBinderProviders.Insert(0, ...)` | Use a binder automatically for every parameter of a type. |
| `static ValueTask<T?> BindAsync(HttpContext, ParameterInfo)` (Minimal APIs) | Custom binding for Minimal API parameters. |

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Need a custom parameter type?"] --> B["Comes from ONE string (route, query, header)?"]
    B -->|"Yes"| C["Add TryParse / IParsable to the type"]
    B -->|"No, JSON body"| D["Use a DTO, or a custom JsonConverter"]
    B -->|"No, several sources or services"| E["Write an IModelBinder (Minimal APIs: BindAsync)"]
```

### 🔑 Key Takeaway

For a simple custom type, add `TryParse`. For complex rules, write an `IModelBinder`. Never throw from binding; add a ModelState error.

**Memory hook:** "**One string → TryParse. Many sources → ModelBinder.**"

---

## Common Mistakes and Gotchas

### How Model Binding Works

- Not checking `ModelState.IsValid` in MVC controllers without `[ApiController]`. Bad input silently becomes default values.
- Expecting an exception when conversion fails. Binding never throws; it writes errors to `ModelState`.
- Forgetting that a missing `int` becomes `0`. Use `int?` if "not sent" must be different from zero.

```csharp
// ❌ Can't tell "page not sent" from "page=0"
public IActionResult List(int page) { ... }

// ✅
public IActionResult List(int? page) { var p = page ?? 1; ... }
```

### Binding Source Attributes

- Posting JSON to an MVC action without `[FromBody]`: the DTO stays empty.
- Two `[FromBody]` parameters. Only one is allowed; wrap them in one DTO.

```csharp
// ❌
public IActionResult Save([FromBody] Order order, [FromBody] Customer customer)

// ✅
public record SaveRequest(Order Order, Customer Customer);
public IActionResult Save([FromBody] SaveRequest request)
```

- Sending JSON without `Content-Type: application/json` → 415 Unsupported Media Type.
- Reading `Request.Body` manually after `[FromBody]` already consumed it (the stream is at the end).

### Complex Types, Collections and Over-Posting

- Binding EF entities directly from forms (over-posting). Use input DTOs.
- Gaps in collection indexes (`Items[0]`, `Items[2]`): binding stops at the gap, so `Items[2]` is lost. Keep indexes continuous.
- Expecting `[BindNever]` to protect a `[FromBody]` property. It doesn't; JSON binding ignores it. Use a DTO or `[JsonIgnore]`.

### Custom Binding with TryParse and IModelBinder

- Throwing inside `TryParse` or a binder → 500. Return `false` / add a ModelState error.
- Forgetting to insert a custom provider at index **0**; a built-in binder may handle the type first.

---

## Try It Yourself

1. **(Easy)** Write an action `GET api/users/{id}` that takes `id` from the route, `fields` from the query string, and the `Accept-Language` header, and returns them as JSON.
2. **(Easy)** A colleague's MVC action `Save(OrderDto dto)` gets `dto.Customer == null` when the frontend posts JSON. Why, and what are two fixes?
3. **(Medium)** Create a `record struct Coordinates(double Lat, double Lng)` that binds from a route like `/api/places/12.97,77.59` using `TryParse`.

### Answers

1.
```csharp
[HttpGet("api/users/{id:int}")]
public IActionResult Get(
    [FromRoute] int id,
    [FromQuery] string? fields,
    [FromHeader(Name = "Accept-Language")] string? lang)
    => Ok(new { id, fields, lang });
// GET /api/users/4?fields=name,email  (Accept-Language: en-GB)
// Output: {"id":4,"fields":"name,email","lang":"en-GB"}
```

2. In an MVC controller without `[ApiController]`, a complex parameter is bound from **form, route and query**, never from the JSON body. Fix 1: add `[FromBody]` to the parameter. Fix 2: put `[ApiController]` (with attribute routing) on the controller so complex types are inferred as `[FromBody]`. Also check the request has `Content-Type: application/json`.

3.
```csharp
using System.Globalization;

public readonly record struct Coordinates(double Lat, double Lng)
{
    public static bool TryParse(string? s, IFormatProvider? provider, out Coordinates result)
    {
        result = default;
        var p = s?.Split(',');
        if (p is not { Length: 2 }) return false;
        if (!double.TryParse(p[0], CultureInfo.InvariantCulture, out var lat)) return false;
        if (!double.TryParse(p[1], CultureInfo.InvariantCulture, out var lng)) return false;
        result = new Coordinates(lat, lng);
        return true;
    }
}

[HttpGet("api/places/{where}")]
public IActionResult Near(Coordinates where) => Ok(where);
// GET /api/places/12.97,77.59 → {"lat":12.97,"lng":77.59}
```

---

## Interview Questions

### Q1. What is model binding in ASP.NET Core? ⭐

> **Answer:** Model binding takes data from the HTTP request (route values, query string, form fields, headers, body) and converts it into the action's parameters and model properties. It handles type conversion, collections and nested objects, and records any failures in `ModelState` instead of throwing.

---

### Q2. What is the difference between [FromBody], [FromQuery] and [FromRoute]? ⭐

> **Answer:**

| | `[FromRoute]` | `[FromQuery]` | `[FromBody]` |
|---|---|---|---|
| Reads | URL path segments (`/orders/5`) | Query string (`?page=2`) | Request body via input formatter (JSON) |
| Typical data | IDs | Filters, paging | Objects to create/update |
| How many per action | Many | Many | **One** |

---

### Q3. In what order does model binding look for values? ⭐

> **Answer:** For MVC controllers (no `[ApiController]`): **form fields, then route values, then query string**; uploaded files bind to `IFormFile`. The body is read only for `[FromBody]` parameters. With `[ApiController]`, sources are **inferred** per parameter: complex types from body, `IFormFile` from form, route-named parameters from route, DI types from services, and other simple types from query.

---

### Q4. Why can an action have only one [FromBody] parameter? ⭐

> **Answer:** The body is a stream that the input formatter reads once and deserializes into a single object. To accept several objects, wrap them in one DTO.

---

### Q5. What happens when model binding fails, e.g. ?age=abc for an int? ⭐

> **Answer:** No exception. The parameter gets its default value (`0`), and an error ("The value 'abc' is not valid for age.") is added to `ModelState`. In MVC you must check `ModelState.IsValid`; with `[ApiController]` an automatic 400 ProblemDetails response is returned.

---

### Q6. What is over-posting (mass assignment) and how do you prevent it? ⭐

> **Answer:** An attacker adds extra fields to a request (e.g. `IsAdmin=true`) and the binder sets them because the bound model has those properties. Prevent it by binding to an **input DTO** with only editable fields (best), using `[Bind("A,B")]` or `[BindNever]` (form binding), or `TryUpdateModelAsync` with an explicit property list.

---

### Q7. What does [ApiController] change about binding?

> **Answer:** It infers binding sources (complex → body, `IFormFile` → form, route names → route, DI types → services, rest → query), requires attribute routing, and returns an automatic 400 when `ModelState` is invalid. See [Building APIs](../../03-Web-API/02-Building-APIs/README.md) for the full list.

---

### Q8. What is [FromServices] and when would you use it?

> **Answer:** It resolves a parameter from the DI container instead of the request. Use it when only one action needs a service, so the controller constructor isn't cluttered. Since .NET 7 it is inferred for types registered in DI with `[ApiController]`. `[FromKeyedServices("key")]` (.NET 8) resolves a keyed registration.

---

### Q9. How do you bind a custom type from a query string value?

> **Answer:** Give the type a `public static bool TryParse(string?, IFormatProvider?, out T)` method or implement `IParsable<T>` (.NET 7+). MVC and Minimal APIs then treat it as a simple type. For more complex cases write an `IModelBinder` and apply it with `[ModelBinder]` or an `IModelBinderProvider`.

---

### Q10. What is the difference between [BindRequired] and [Required]?

> **Answer:** `[BindRequired]` is a **binding** rule: it adds an error if the value is **not present** in the request at all (form/route/query only). `[Required]` is a **validation** rule: it fails if the final value is null or empty. For a non-nullable `int`, `[Required]` can't detect "not sent" (it would just be `0`), but `[BindRequired]` can.

---

### Q11. How does parameter binding in Minimal APIs differ from MVC model binding?

> **Answer:** The idea and attributes are the same (`[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`, `[FromServices]`), but Minimal APIs use a simpler, faster, source-generated-friendly binder: route names → route, simple types → query, complex types → JSON body, DI types → services, special types (`HttpContext`, `CancellationToken`) automatically. They support `TryParse`, `BindAsync` and `[AsParameters]`, but not MVC's `IModelBinder` or `ModelState`.

---

### Q12. Why is my [FromBody] parameter null, or why do I get 415?

> **Answer:** Common causes: the request has no `Content-Type: application/json` (→ 415), the JSON shape doesn't match the type (e.g. an array sent for an object), the body is empty, or the body was already read by middleware. Check the Content-Type, the JSON, and `ModelState` errors.

---

Prev: [Routing: Conventional, Attribute and Route Constraints](02-Routing-Conventional-Attribute-Constraints.md) · Next: [Validation: Data Annotations, FluentValidation and Remote Validation](04-Validation-DataAnnotations-FluentValidation.md)

# Resource Naming and Endpoint Design

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Resource Naming Rules](#1-resource-naming-rules)
- [2. Collections, Items and Nested Resources](#2-collections-items-and-nested-resources)
- [3. Filtering, Sorting and Paging with Query Parameters](#3-filtering-sorting-and-paging-with-query-parameters)
- [4. Actions That Do Not Fit CRUD](#4-actions-that-do-not-fit-crud)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The URL is the first thing every developer sees of your API, and it is the hardest thing to change once clients depend on it. Good names make an API **guessable**: if `GET /api/customers/7` returns a customer, a developer will correctly guess that `GET /api/customers/7/orders` lists that customer's orders. Bad names (`/api/getCustomerOrdersById?id=7`, `/api/Customer_Order_List`) force everyone to read the docs for every call and lead to inconsistent, messy APIs. This note gives you a small set of rules for naming resources and a repeatable way to design endpoints, including the tricky cases: deep nesting, search and filters, and business actions like "cancel" or "approve" that don't map neatly to create/read/update/delete.

This note covers:
- **Resource naming rules**: nouns, plurals, lowercase, hyphens, no verbs, no file extensions.
- **Collections, items and nesting**: `/orders`, `/orders/42`, `/customers/7/orders`, and how deep to go.
- **Query parameters**: filtering, sorting, paging and field selection.
- **Non-CRUD actions**: how to model "cancel order" or "send email" the REST way.

**Summary to remember:** URLs name **things** (plural nouns), HTTP methods say **what to do**. **Path = which resource, query string = how to filter or shape the list.** Nest at most one level (`/customers/7/orders`). Model actions as **sub-resources** (`POST /orders/42/cancellation`) or, as a last resort, a clearly named action endpoint.

**Before you read this:** [REST Constraints and the Richardson Maturity Model](01-REST-Constraints-and-Richardson-Maturity-Model.md). HTTP verbs are covered in depth in [HTTP Verbs, Safe and Idempotent Methods, PUT vs PATCH, GET vs POST](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md).

---

## 1. Resource Naming Rules

### 🧭 In a Nutshell

A **resource** is any "thing" your API exposes: a customer, an order, an invoice, a user's profile. Its **URI** (the path part of the URL) is its name. The rules:

| # | Rule | ✅ Good | ❌ Bad |
|---|---|---|---|
| 1 | ⭐ Use **nouns**, not verbs | `/orders` | `/getOrders`, `/createOrder` |
| 2 | ⭐ Use **plural** nouns for collections | `/orders`, `/orders/42` | `/order`, `/order/42` |
| 3 | Use **lowercase** | `/orders` | `/Orders`, `/ORDERS` |
| 4 | Use **hyphens** (kebab-case) for multi-word names | `/order-items` | `/orderItems`, `/order_items` |
| 5 | Use **IDs** in the path for one item | `/orders/42` | `/orders?id=42` |
| 6 | No **file extensions** (use the `Accept` header) | `/orders/42` | `/orders/42.json` |
| 7 | No **trailing slash** | `/orders` | `/orders/` |
| 8 | Keep a **stable prefix** and version | `/api/v1/orders` | `/services/OrderSvc/v1/Orders` |
| 9 | Don't leak **implementation** details | `/orders` | `/tblOrders`, `/OrderController.aspx` |

```text
https://shop.example.com/api/v1/customers/7/orders?status=paid&sort=-createdAt&page=2
\_____/ \______________/\_____/\________________/ \______________________________/
scheme      host        prefix   path: WHICH resource     query: HOW to filter/shape
                        +version (nouns + ids)
```

### 🎯 Why Do We Need It?

Consistent names give you an API that **explains itself**:

- Developers can **guess** endpoints, so integration is faster and needs fewer docs.
- Tools work better: logs, metrics and API gateway rules can be grouped by resource (`/orders/*`).
- The verb lives in the HTTP method, so caching, retries and security rules (for example "only admins can `DELETE`") can be applied by the method, not by parsing URL names.

Without rules, each developer invents their own style. You end up with `/GetUser`, `/users/list`, `/user_delete?id=5` and `/Users/Update` in the same API, and every client needs special-case code.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a library.** The library has **sections** (collections) named with plural nouns: "Novels", "Magazines". Each book has a **shelf number** (ID): "Novels / 42". You never see a section called "Borrow-A-Novel"; borrowing is something you **do** (the verb) at the desk, not a place. The sign system is the same in every branch, so visitors can find things without asking.

**Real project view:** a company has 40 microservices. An API guideline (like Microsoft's or Zalando's REST guidelines) says "plural kebab-case nouns, `/api/v{n}` prefix, IDs in the path". The API gateway then routes by prefix (`/api/v1/orders/*` → Orders service) and the observability dashboard groups by route template (`GET /api/v1/orders/{id}`).

What goes wrong without it:
- **Mixed casing:** on Linux-hosted proxies and some caches, `/Orders` and `/orders` are different keys, causing cache misses and confusing 404s.
- **Verbs in URLs:** a crawler or link pre-fetcher follows `GET /deleteOrder?id=5` and actually deletes data.

### 💻 Code Examples

**Simplest example: noun-based routes with Minimal APIs.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<RouteOptions>(o => o.LowercaseUrls = true);  // generated links in lowercase
var app = builder.Build();

app.MapGet("/api/v1/orders", () => new[] { new { Id = 42 } });            // collection
app.MapGet("/api/v1/orders/{id:int}", (int id) => new { Id = id });        // item

app.Run();
// GET /api/v1/orders      Output: 200 OK [{"id":42}]
// GET /api/v1/orders/42   Output: 200 OK {"id":42}
```

**Full version: a route group with a shared prefix and kebab-case names.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<RouteOptions>(o =>
{
    o.LowercaseUrls = true;            // links built by LinkGenerator are lowercase
    o.AppendTrailingSlash = false;     // no trailing slash
});
var app = builder.Build();

var v1 = app.MapGroup("/api/v1");                       // one stable prefix + version

var items = v1.MapGroup("/order-items")                 // kebab-case, plural noun
              .WithTags("Order items");                 // grouping in Swagger

items.MapGet("/", () => Results.Ok(new[] { new { Id = 1, Sku = "KB-1" } }));
items.MapGet("/{id:int}", (int id) => Results.Ok(new { Id = id, Sku = "KB-1" }))
     .WithName("GetOrderItem");
items.MapPost("/", (OrderItem item) =>
    Results.CreatedAtRoute("GetOrderItem", new { id = 2 }, item));

app.Run();

record OrderItem(string Sku, int Quantity);
// POST /api/v1/order-items {"sku":"MS-2","quantity":1}
// Output: 201 Created, Location: /api/v1/order-items/2
```

Step by step:
1. `MapGroup("/api/v1")` puts every endpoint under one prefix, so you never repeat or mistype it.
2. `/order-items` follows plural + kebab-case.
3. The same URL (`/order-items`) is used for list (GET) and create (POST); the **method** decides the action.
4. `LowercaseUrls = true` makes links that ASP.NET Core builds (like `Location`) lowercase, even if your route names have capitals.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `app.MapGroup("/prefix")` | Creates a group of endpoints that share a URL prefix (and filters, auth, tags). |
| `RouteOptions.LowercaseUrls` | Makes generated URLs lowercase. |
| `RouteOptions.AppendTrailingSlash` | Adds or avoids a trailing `/` on generated URLs. |
| `{id:int}`, `{id:guid}` | **Route constraints**: the segment must be an int or GUID, otherwise the route doesn't match (404). |
| `[Route("api/v1/[controller]")]` | Controller version of a prefix. `[controller]` becomes the class name without "Controller". |
| `.WithTags("...")` | Groups endpoints in OpenAPI/Swagger docs. |

> With controllers, `[controller]` gives `Orders` from `OrdersController`. Combine with `LowercaseUrls` to get `/api/v1/orders`. Routing in depth: [Routing: Conventional, Attribute and Constraints](../../02-DotNet-and-ASP-NET-Core/05-MVC-Routing-and-Binding/02-Routing-Conventional-Attribute-Constraints.md).

### 🏢 Where It's Used in Real Projects

**1. A controller following the naming rules.**

```csharp
[ApiController]
[Route("api/v1/customers")]
public class CustomersController : ControllerBase
{
    [HttpGet]             public IActionResult List() => Ok(Array.Empty<object>());   // GET /api/v1/customers
    [HttpGet("{id:int}")] public IActionResult Get(int id) => Ok(new { id });          // GET /api/v1/customers/7
    [HttpDelete("{id:int}")] public IActionResult Delete(int id) => NoContent();       // DELETE /api/v1/customers/7
}
```

**2. Singleton resources.** Some resources exist only once per parent or per user. Use a **singular** noun for these, because there is no collection.

```csharp
app.MapGet("/api/v1/users/me/profile", () => new { Name = "Ana" });      // the current user's profile
app.MapPut("/api/v1/settings", (Settings s) => Results.NoContent());     // app-wide settings, one per app
record Settings(string Theme);
// GET /api/v1/users/me/profile   Output: 200 OK {"name":"Ana"}
```

### 🤔 Which One Should I Use?

| Question | Choose |
|---|---|
| Multi-word names: kebab, camel or snake? | ⭐ **kebab-case** in paths (`/order-items`); camelCase in JSON bodies and query params is common (`?pageSize=20`) |
| Plural or singular? | **Plural** for collections; singular only for singleton resources (`/profile`, `/settings`) |
| ID in path or query? | **Path** for identifying one resource; **query** for filtering a list |
| Version where? | URL segment (`/api/v1`) is the most visible; headers/media types also work. See [Building APIs](../02-Building-APIs/README.md) |

### 🔑 Key Takeaway

URLs are **plural, lowercase, kebab-case nouns**, with IDs in the path. The HTTP method is the verb.

**Rule of thumb:** "If you can say 'GET the …' out loud and it sounds like a thing, it's a good resource name. 'GET the getOrders' sounds wrong."

---

## 2. Collections, Items and Nested Resources

### 🧭 In a Nutshell

Most REST APIs are built from two URL shapes and the standard verbs:

| URL | Is a | GET | POST | PUT / PATCH | DELETE |
|---|---|---|---|---|---|
| ⭐ `/orders` | **Collection** | List orders | Create a new order | (rare: replace all) | (rare: delete all) |
| ⭐ `/orders/42` | **Item** | Read order 42 | ❌ not used | Replace / partly update order 42 | Delete order 42 |
| `/customers/7/orders` | **Nested collection** | List orders of customer 7 | Create an order for customer 7 | — | — |
| `/customers/7/orders/42` | Nested item | Avoid: use `/orders/42` | — | — | — |

**Nesting** expresses "belongs to" (an order belongs to a customer). The rule: ⭐ **nest at most one level**, and give every resource that has its own global ID a **top-level** URL too.

```text
✅ /customers/7/orders          "orders of customer 7"
✅ /orders/42                   "order 42" (it has its own ID)
⚠️ /customers/7/orders/42       redundant: 42 already identifies the order
❌ /customers/7/orders/42/items/3/discounts/1   too deep, fragile, hard to use
```

### 🎯 Why Do We Need It?

This structure gives you a **small, predictable set of endpoints** for every resource: 2 URLs × 5 verbs cover almost every need. Clients learn the pattern once and reuse it everywhere. Nesting shows relationships clearly and scopes security naturally ("you may only list orders of your own customer").

The pain it removes: without a pattern, APIs grow one endpoint per screen (`/GetOrdersForCustomerScreen`, `/GetOrderDetailsWithItems`), the URL list explodes, and deep nesting forces clients to know the full parent chain just to read one item.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: folders on a disk.** `C:\Customers\7\Orders` is a folder (collection) and `Order42.txt` is a file (item). But if every file has a unique number, you don't need to type the full folder path to open it; a **shortcut** (`/orders/42`) works too. Very deep folder paths (`C:\a\b\c\d\e\f`) are annoying to type and break when you move folders.

**Real project view:** a B2B ordering API has `GET /api/v1/customers/{customerId}/orders` for the customer portal (scoped by customer) and `GET /api/v1/orders/{id}` for the warehouse app, which only knows the order ID from a barcode.

What goes wrong with deep nesting:
- **Fragile clients:** the warehouse app would need the customer ID just to read an order it already has the ID of.
- **Duplicate endpoints and bugs:** `/customers/7/orders/42` and `/orders/42` drift apart; one checks permissions, the other forgets to. Worse, `/customers/7/orders/42` might return order 42 even though it belongs to customer 9, if the code doesn't check the parent.

### 💻 Code Examples

**Simplest example: one resource, two URLs, five verbs.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();
var orders = new Dictionary<int, Order> { [42] = new(42, 7, "Pending") };
var nextId = 43;

var g = app.MapGroup("/api/v1/orders");
g.MapGet("/", () => orders.Values);                                         // list
g.MapGet("/{id:int}", (int id) =>
    orders.TryGetValue(id, out var o) ? Results.Ok(o) : Results.NotFound()); // read one
g.MapPost("/", (Order o) =>
{
    var created = o with { Id = nextId++ };
    orders[created.Id] = created;
    return Results.Created($"/api/v1/orders/{created.Id}", created);        // create
});
g.MapPut("/{id:int}", (int id, Order o) =>
{
    if (!orders.ContainsKey(id)) return Results.NotFound();
    orders[id] = o with { Id = id };
    return Results.NoContent();                                             // replace
});
g.MapDelete("/{id:int}", (int id) =>
    orders.Remove(id) ? Results.NoContent() : Results.NotFound());          // delete

app.Run();

record Order(int Id, int CustomerId, string Status);
// POST /api/v1/orders {"customerId":7,"status":"Pending"}
// Output: 201 Created, Location: /api/v1/orders/43
```

**Full version: a nested collection that checks the parent.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();
var customers = new HashSet<int> { 7, 9 };
var orders = new List<Order> { new(42, 7, "Pending"), new(43, 9, "Paid") };

// Nested collection: orders of ONE customer
app.MapGet("/api/v1/customers/{customerId:int}/orders", (int customerId) =>
{
    if (!customers.Contains(customerId)) return Results.NotFound();   // parent must exist
    return Results.Ok(orders.Where(o => o.CustomerId == customerId));
});

// Create an order for that customer: the parent ID comes from the URL, not the body
app.MapPost("/api/v1/customers/{customerId:int}/orders", (int customerId, NewOrder body) =>
{
    if (!customers.Contains(customerId)) return Results.NotFound();
    var order = new Order(orders.Max(o => o.Id) + 1, customerId, body.Status);
    orders.Add(order);
    return Results.Created($"/api/v1/orders/{order.Id}", order);       // Location = top-level URL
});

// Top-level item URL: works with just the order ID
app.MapGet("/api/v1/orders/{id:int}", (int id) =>
    orders.FirstOrDefault(o => o.Id == id) is { } o ? Results.Ok(o) : Results.NotFound());

app.Run();

record Order(int Id, int CustomerId, string Status);
record NewOrder(string Status);
// GET  /api/v1/customers/7/orders   Output: 200 OK [{"id":42,"customerId":7,"status":"Pending"}]
// GET  /api/v1/customers/5/orders   Output: 404 Not Found (no such customer)
// POST /api/v1/customers/7/orders {"status":"Pending"}
//      Output: 201 Created, Location: /api/v1/orders/44
```

Step by step:
1. The nested GET first checks that customer 7 **exists**, so an unknown customer gives `404`, not an empty list that hides a typo.
2. The parent ID comes from the **URL**, so the client can't send a body with a different `customerId` by mistake.
3. The new order's `Location` points to the **top-level** URL `/api/v1/orders/44`, its one canonical (official) address.
4. Reading one order needs only its ID.

### 📋 Methods Explained

| Verb + URL | Typical status | What it does (plain words) |
|---|---|---|
| `GET /orders` | 200 | Returns a list (maybe empty `[]`). |
| `POST /orders` | 201 + `Location` | Creates a new item; the server picks the ID. |
| `GET /orders/42` | 200 / 404 | Returns one item, or "doesn't exist". |
| `PUT /orders/42` | 200 / 204 / 404 | Replaces the whole item. |
| `PATCH /orders/42` | 200 / 204 / 404 | Changes some fields of the item. |
| `DELETE /orders/42` | 204 / 404 | Removes the item. |
| `GET /customers/7/orders` | 200 / 404 | Lists the child items of one parent. |

Binding the `{id}` from the route and the body from JSON is explained in [Model Binding: FromBody, FromQuery, FromRoute](../../02-DotNet-and-ASP-NET-Core/05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md).

### 🏢 Where It's Used in Real Projects

**1. Multi-tenant SaaS (software used by many companies on the same system).** The tenant (customer company) is the top parent and every route is scoped by it, so authorization can check "does this user belong to tenant X?" once for the whole group.

```csharp
var tenant = app.MapGroup("/api/v1/tenants/{tenantId:guid}")
                .RequireAuthorization("TenantMember");   // one policy for every child route
tenant.MapGet("/projects", (Guid tenantId) => Results.Ok(Array.Empty<object>()));
tenant.MapGet("/invoices", (Guid tenantId) => Results.Ok(Array.Empty<object>()));
// GET /api/v1/tenants/3f2a.../projects -> 200 or 403 depending on membership
```

**2. "Me" alias for the current user.** Instead of exposing `/users/{id}/orders` and checking the ID matches the token, many APIs offer `/users/me/orders`.

```csharp
app.MapGet("/api/v1/users/me/orders", (ClaimsPrincipal user) =>
    Results.Ok($"orders of {user.Identity?.Name}")).RequireAuthorization();
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Child resource, e.g. order of a customer"] --> B{"Does the child have a globally unique ID?"}
    B -->|"Yes"| C["Top-level item URL /orders/42 + nested collection /customers/7/orders for listing"]
    B -->|"No, ID is only unique inside the parent"| D["Nest the item: /orders/42/lines/1"]
    C --> E{"Nesting deeper than one level?"}
    D --> E
    E -->|"Yes"| F["Flatten: use a top-level URL or a query filter, e.g. /order-lines?orderId=42"]
    E -->|"No"| G["Good"]
```

### 🔑 Key Takeaway

Every resource = **collection URL + item URL**, with the HTTP verbs doing the work. Nest **one level** to show ownership; anything with its own ID also gets a top-level URL.

**Rule of thumb:** "`/parents/{id}/children` to **list**, `/children/{id}` to **use**."

---

## 3. Filtering, Sorting and Paging with Query Parameters

### 🧭 In a Nutshell

The **query string** (everything after `?`) shapes a collection response. It never names a different resource.

| Purpose | Common convention | Example |
|---|---|---|
| ⭐ **Filter** | field name = value | `/orders?status=paid&customerId=7` |
| Range filter | `min`/`max` or `from`/`to` suffixes | `/orders?createdFrom=2026-01-01&totalMin=100` |
| **Search** | `q` or `search` | `/products?q=keyboard` |
| ⭐ **Sort** | `sort`, `-` for descending | `/orders?sort=-createdAt,total` |
| ⭐ **Paging (offset)** | `page` + `pageSize` (or `offset` + `limit`) | `/orders?page=2&pageSize=20` |
| Paging (cursor) | `cursor` / `after` from the previous response | `/orders?after=eyJpZCI6NDJ9&limit=20` |
| **Field selection** | `fields` | `/orders?fields=id,status,total` |
| Expand related data | `expand` / `include` | `/orders/42?expand=items,customer` |

### 🎯 Why Do We Need It?

Query parameters let **one collection endpoint** serve many screens: the admin grid, the mobile list, the export job. You get flexibility without creating new URLs like `/getPaidOrdersSortedByDate`. Paging protects the server and the client: a list of 2 million orders can't be returned in one response without timeouts and out-of-memory errors.

Without it, teams add a new endpoint for every filter combination, or return everything and filter in the client, which is slow, wastes bandwidth and leaks data the user shouldn't see.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an online shop's filter panel.** The product category page is the same page (`/laptops`); ticking "brand = Dell", "price under 1000" and "sort by price" only changes the **query string**. Results are shown 24 per page with "Next" at the bottom. You don't get a different shop for each filter.

**Real project view:** an order-management grid calls `GET /api/v1/orders?status=paid&sort=-createdAt&page=1&pageSize=50`. The API translates it to an EF Core query with `Where`, `OrderBy`, `Skip` and `Take`, so the **database** does the filtering.

What goes wrong if done the other way:
- **No max page size:** someone calls `?pageSize=1000000`, the API loads a million rows into memory, and the pod is killed for using too much memory.
- **Filtering in memory:** `context.Orders.ToList().Where(...)` reads the whole table on every request; the endpoint is fast in dev with 50 rows and times out in production with 5 million.
- **Sorting on any field the client sends:** without a whitelist (an allowed list), a client can sort on an unindexed column and cause full table scans, or you build dynamic SQL that is open to injection.

### 💻 Code Examples

**Simplest example: filter and page.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();
var orders = Enumerable.Range(1, 95)
    .Select(i => new Order(i, i % 3 == 0 ? "paid" : "pending", i * 10m)).ToList();

app.MapGet("/api/v1/orders", (string? status, int page = 1, int pageSize = 20) =>
{
    var query = orders.AsEnumerable();
    if (status is not null) query = query.Where(o => o.Status == status);
    return query.Skip((page - 1) * pageSize).Take(pageSize);
});

app.Run();
record Order(int Id, string Status, decimal Total);
// GET /api/v1/orders?status=paid&page=1&pageSize=2
// Output: 200 OK [{"id":3,"status":"paid","total":30},{"id":6,"status":"paid","total":60}]
```

**Full version: a query object, safe sorting, page size limit and paging metadata.**

```csharp
using Microsoft.AspNetCore.Mvc;

var app = WebApplication.CreateBuilder(args).Build();
var orders = Enumerable.Range(1, 95)
    .Select(i => new Order(i, i % 3 == 0 ? "paid" : "pending", i * 10m,
                           new DateOnly(2026, 1, 1).AddDays(i))).ToList();

app.MapGet("/api/v1/orders", ([AsParameters] OrderQuery q) =>
{
    var pageSize = Math.Clamp(q.PageSize, 1, 100);          // 1. never more than 100 per page
    var page = Math.Max(q.Page, 1);

    IEnumerable<Order> query = orders;
    if (q.Status is not null) query = query.Where(o => o.Status == q.Status);   // 2. filters
    if (q.TotalMin is not null) query = query.Where(o => o.Total >= q.TotalMin);

    query = q.Sort switch                                     // 3. whitelist of sort fields
    {
        "total"      => query.OrderBy(o => o.Total),
        "-total"     => query.OrderByDescending(o => o.Total),
        "createdAt"  => query.OrderBy(o => o.CreatedAt),
        "-createdAt" or null => query.OrderByDescending(o => o.CreatedAt),
        _ => null!
    };
    if (query is null) return Results.Problem(statusCode: 400, detail: $"Cannot sort by '{q.Sort}'.");

    var total = query.Count();
    var items = query.Skip((page - 1) * pageSize).Take(pageSize).ToList();

    return Results.Ok(new                                    // 4. data + paging metadata
    {
        items,
        page,
        pageSize,
        totalCount = total,
        next = page * pageSize < total
            ? $"/api/v1/orders?status={q.Status}&sort={q.Sort}&page={page + 1}&pageSize={pageSize}"
            : null
    });
});

app.Run();

record Order(int Id, string Status, decimal Total, DateOnly CreatedAt);

record OrderQuery(
    string? Status,
    decimal? TotalMin,
    string? Sort,
    int Page = 1,
    int PageSize = 20);
// GET /api/v1/orders?status=paid&sort=-total&page=1&pageSize=2
// Output: 200 OK {"items":[{"id":93,...,"total":930},{"id":90,...,"total":900}],
//                 "page":1,"pageSize":2,"totalCount":31,"next":"/api/v1/orders?status=paid&sort=-total&page=2&pageSize=2"}
// GET /api/v1/orders?sort=password
// Output: 400 Bad Request (problem+json) "Cannot sort by 'password'."
```

Step by step:
1. **Clamp** the page size so no client can ask for a million rows.
2. Apply only the filters that were sent (`null` = not filtered).
3. Map allowed sort values to code with a `switch`. Anything else is a `400 Bad Request`. No dynamic column names reach the database.
4. Return items **and** metadata (`totalCount`, `next` link) so the client can build a pager.
5. `[AsParameters]` binds all query values into one record, keeping the handler signature short.

> With EF Core, keep `query` as `IQueryable<Order>` so `Where/OrderBy/Skip/Take` become SQL. Pagination strategies (offset vs cursor/keyset) are covered in depth in [Building APIs](../02-Building-APIs/README.md).

### 📋 Methods Explained

| API / method | What it does (plain words) |
|---|---|
| `[AsParameters]` | Binds route/query/header values into the properties of one class or record (Minimal APIs). |
| `[FromQuery]` | Forces a parameter to come from the query string (controllers or Minimal APIs). |
| `[FromQuery(Name = "page_size")]` | Maps a differently named query key to a parameter. |
| `Where(...)` | Keeps only items that match the filter. |
| `OrderBy` / `OrderByDescending` | Sorts ascending / descending. |
| `Skip(n)` | Skips the first n items (the earlier pages). |
| `Take(n)` | Takes at most n items (one page). |
| `Math.Clamp(v, min, max)` | Forces a number into a safe range. |

**Trace: `page=3&pageSize=20` on 95 items.**

| Step | Items left |
|---|---|
| Start | 95 (ids 1–95) |
| `Skip((3-1)*20)` = `Skip(40)` | 55 (ids 41–95) |
| `Take(20)` | 20 (ids 41–60) |
| `next` link | `page=4` (because 3 × 20 = 60 < 95) |

### 🏢 Where It's Used in Real Projects

**1. Admin grid with EF Core.** Filters translate to SQL; only one page of rows is read.

```csharp
app.MapGet("/api/v1/customers", async (AppDb db, string? q, int page = 1, int pageSize = 25) =>
{
    var query = db.Customers.AsNoTracking();
    if (!string.IsNullOrWhiteSpace(q)) query = query.Where(c => c.Name.Contains(q));
    return await query.OrderBy(c => c.Name)
                      .Skip((page - 1) * Math.Min(pageSize, 100))
                      .Take(Math.Min(pageSize, 100))
                      .ToListAsync();
});
// SQL: SELECT ... WHERE Name LIKE '%ana%' ORDER BY Name OFFSET 0 ROWS FETCH NEXT 25 ROWS ONLY
```

**2. Mobile feed with cursor paging.** An infinite-scroll feed uses `?after=<last id>` so new posts don't shift pages and cause duplicates.

```csharp
app.MapGet("/api/v1/posts", (int? after, int limit = 20) =>
{
    var items = posts.Where(p => after is null || p.Id < after)
                     .OrderByDescending(p => p.Id).Take(Math.Min(limit, 50)).ToList();
    return new { items, nextCursor = items.Count > 0 ? items[^1].Id : (int?)null };
});
// GET /api/v1/posts?after=120&limit=2  Output: {"items":[{"id":119},{"id":118}],"nextCursor":118}
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| Choose **which** resource | Path: `/orders/42` |
| Narrow or shape a **list** | Query: `?status=paid&sort=-createdAt` |
| Classic grid with page numbers | ⭐ Offset paging: `page` + `pageSize` |
| Infinite scroll, huge or fast-changing tables | Cursor (keyset) paging: `after` + `limit` |
| Very complex search (many nested conditions) | `POST /orders/searches` with a JSON body (see section 4), or a search engine |
| Caller wants fewer fields | `fields=` selection, or consider GraphQL ([REST vs SOAP vs gRPC vs GraphQL](07-REST-vs-SOAP-vs-gRPC-vs-GraphQL.md)) |

### 🔑 Key Takeaway

**Path = which resource. Query = filter, sort, page, shape.** Always cap the page size and whitelist sort fields.

**Memory hook:** "**F**ilter, **S**ort, **P**age, **F**ields" → "**F**ind **S**ome **P**retty **F**lowers", all in the query string.

---

## 4. Actions That Do Not Fit CRUD

### 🧭 In a Nutshell

**CRUD** means Create, Read, Update, Delete. Real business operations are often more than that: cancel an order, approve an invoice, resend a confirmation email, merge two accounts. There are four ways to model them, from most to least RESTful:

| # | Approach | Example | Notes |
|---|---|---|---|
| 1 | ⭐ **Turn the action into a resource (a noun)** | `POST /orders/42/cancellation` | The cancellation is a "thing" you create. Best default. |
| 2 | **Update a state field** | `PATCH /orders/42` `{"status":"cancelled"}` | Fine for simple state changes with no extra data or side effects. |
| 3 | **Create a job / process resource** | `POST /reports/exports` → `202 Accepted` + `Location: /exports/9` | For long-running work. |
| 4 | **Action sub-path (controller resource)** | `POST /orders/42/actions/resend-confirmation` or `POST /orders/42:cancel` | Last resort when nothing above fits. Always POST. |

### 🎯 Why Do We Need It?

These patterns let you keep a clean, resource-based API **and** model real business behaviour. Turning actions into resources gives you extra benefits: the "cancellation" can have its own data (reason, who, when), its own status code (`409 Conflict` if already shipped), and can be listed later (`GET /orders/42/cancellation`) for auditing.

Without a pattern, developers fall back to RPC-style URLs (`/api/CancelOrder?id=42`, `GET /api/orders/42/approve`) that break the uniform interface, can be triggered by crawlers or prefetching (if they use GET), and are impossible to cache or retry safely.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a bank.** You don't walk in and shout "WITHDRAW!". You fill in a **withdrawal slip** (a new resource), hand it in, and get a receipt number. Later you can ask about "withdrawal 881". A big task like "close my account" gets a **request form** and a ticket number; you come back later to check its status (a job resource).

**Real project view:** an invoicing system models approval as `POST /invoices/{id}/approvals`. Each approval stores who approved and when. A two-step approval rule becomes "two approval resources must exist". The audit team can call `GET /invoices/{id}/approvals`.

What goes wrong otherwise:
- **Action via GET:** `GET /invoices/5/approve` sent in an email link is "clicked" by the mail server's link scanner, and invoices get approved by a robot.
- **Long task in one request:** `POST /reports/generate` runs for 3 minutes, the load balancer cuts the connection at 100 seconds, the client retries, and now two reports are generating. A job resource with `202 Accepted` avoids that.

### 💻 Code Examples

**Simplest example: the action as a resource.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();
var orders = new Dictionary<int, string> { [42] = "Pending", [43] = "Shipped" };

app.MapPost("/api/v1/orders/{id:int}/cancellation", (int id) =>
{
    if (!orders.TryGetValue(id, out var status)) return Results.NotFound();
    if (status == "Shipped") return Results.Conflict(new { error = "Order already shipped." });
    orders[id] = "Cancelled";
    return Results.Created($"/api/v1/orders/{id}/cancellation", new { orderId = id });
});

app.Run();
// POST /api/v1/orders/42/cancellation   Output: 201 Created, Location: /api/v1/orders/42/cancellation
// POST /api/v1/orders/43/cancellation   Output: 409 Conflict {"error":"Order already shipped."}
```

**Full version: action resource with data, plus a long-running job.**

```csharp
using System.Collections.Concurrent;

var app = WebApplication.CreateBuilder(args).Build();
var orders = new ConcurrentDictionary<int, string> { [42] = "Pending" };
var cancellations = new ConcurrentDictionary<int, Cancellation>();
var jobs = new ConcurrentDictionary<Guid, ExportJob>();

// 1. Action as a resource: the cancellation has its own data and can be read later.
app.MapPost("/api/v1/orders/{id:int}/cancellation", (int id, CancelRequest req) =>
{
    if (!orders.TryGetValue(id, out var status)) return Results.NotFound();
    if (status != "Pending")
        return Results.Problem(statusCode: 409, detail: $"Order {id} is {status} and cannot be cancelled.");

    orders[id] = "Cancelled";
    var c = new Cancellation(id, req.Reason, DateTimeOffset.UtcNow);
    cancellations[id] = c;
    return Results.Created($"/api/v1/orders/{id}/cancellation", c);
});

app.MapGet("/api/v1/orders/{id:int}/cancellation", (int id) =>
    cancellations.TryGetValue(id, out var c) ? Results.Ok(c) : Results.NotFound());

// 2. Long-running action as a job resource: answer at once with 202 Accepted.
app.MapPost("/api/v1/report-exports", (ExportRequest req) =>
{
    var job = new ExportJob(Guid.NewGuid(), "Running", null);
    jobs[job.Id] = job;
    _ = Task.Run(async () =>                                   // simulate background work
    {
        await Task.Delay(3000);
        jobs[job.Id] = job with { Status = "Completed", FileUrl = $"/files/{job.Id}.csv" };
    });
    return Results.Accepted($"/api/v1/report-exports/{job.Id}", job);
});

app.MapGet("/api/v1/report-exports/{id:guid}", (Guid id) =>
    jobs.TryGetValue(id, out var j) ? Results.Ok(j) : Results.NotFound());

app.Run();

record CancelRequest(string Reason);
record Cancellation(int OrderId, string Reason, DateTimeOffset CancelledAt);
record ExportRequest(DateOnly From, DateOnly To);
record ExportJob(Guid Id, string Status, string? FileUrl);
// POST /api/v1/orders/42/cancellation {"reason":"Changed my mind"}
//      Output: 201 Created, Location: /api/v1/orders/42/cancellation
// POST /api/v1/orders/42/cancellation (again)
//      Output: 409 Conflict "Order 42 is Cancelled and cannot be cancelled."
// POST /api/v1/report-exports {"from":"2026-01-01","to":"2026-03-31"}
//      Output: 202 Accepted, Location: /api/v1/report-exports/5b1e...  {"status":"Running"}
// GET  /api/v1/report-exports/5b1e...  (after 3 s)
//      Output: 200 OK {"status":"Completed","fileUrl":"/files/5b1e....csv"}
```

Step by step:
1. "Cancel" becomes the noun **cancellation**, created with `POST`. Its body carries extra data (the reason).
2. Business rule violations return **`409 Conflict`** (the request is valid but clashes with the resource's current state).
3. The cancellation can be read back with `GET`: useful for audit and for idempotent clients ("did my cancel go through?").
4. The export is slow, so the API returns **`202 Accepted`** with a `Location` to a **job** resource. The client polls (asks repeatedly) that URL. In production the work would run in a [background service](../../02-DotNet-and-ASP-NET-Core/06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) or a queue, not `Task.Run`.

### 📋 Methods Explained

| API | Status | What it does (plain words) |
|---|---|---|
| `Results.Created(uri, body)` | 201 | The action resource was created; here is where it lives. |
| `Results.Accepted(uri, body)` | 202 | "Got it, working on it; check this URL for progress." |
| `Results.Conflict(body)` | 409 | The action clashes with the current state (already shipped, already approved). |
| `Results.Problem(statusCode: 409, detail: ...)` | 409 | Same, with a standard ProblemDetails body. |
| `Results.UnprocessableEntity(errors)` | 422 | Body is well-formed but fails business validation (alternative to 400). |

**State trace: order 42.**

| Request | Order status after | Response |
|---|---|---|
| (start) | Pending | — |
| `POST /orders/42/cancellation` | Cancelled | 201 Created |
| `GET /orders/42/cancellation` | Cancelled | 200 OK (reason, time) |
| `POST /orders/42/cancellation` again | Cancelled | 409 Conflict |

### 🏢 Where It's Used in Real Projects

**1. Password reset and email verification.** Each is a resource the client creates.

```csharp
app.MapPost("/api/v1/password-resets", (ResetRequest r) => Results.Accepted());          // sends email
app.MapPost("/api/v1/users/me/email-verifications", () => Results.Accepted());           // resend link
record ResetRequest(string Email);
// POST /api/v1/password-resets {"email":"a@b.com"}  Output: 202 Accepted
```

**2. Complex search with a body.** When filters are too complex or too long for a query string, create a "search" resource with POST. You lose HTTP caching, so use it only when GET really doesn't fit.

```csharp
app.MapPost("/api/v1/orders/searches", (OrderSearch s) =>
    Results.Ok(new { matched = 12, criteria = s }));
record OrderSearch(string[] Statuses, decimal? TotalMin, string[] Tags);
// POST /api/v1/orders/searches {"statuses":["paid","shipped"],"totalMin":100,"tags":["vip"]}
// Output: 200 OK {"matched":12,...}
```

> Google's API design guide uses a custom-method syntax with a colon: `POST /orders/42:cancel`. It is a well-known alternative to approach 4. Pick one style and use it everywhere.

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Business action, e.g. cancel, approve, resend"] --> B{"Is it just a simple status change with no extra data or side effects?"}
    B -->|"Yes"| C["PATCH /orders/42 with status field"]
    B -->|"No"| D{"Does it take a long time (more than a few seconds)?"}
    D -->|"Yes"| E["POST /report-exports, return 202 Accepted + job URL"]
    D -->|"No"| F{"Can you name it as a noun (cancellation, approval, payment)?"}
    F -->|"Yes"| G["POST /orders/42/cancellation (best default)"]
    F -->|"No"| H["POST /orders/42/actions/resend-confirmation (last resort, never GET)"]
```

### 🔑 Key Takeaway

Turn verbs into **nouns you can create**: cancel → `POST /cancellation`, approve → `POST /approvals`, export → `POST /exports` (+ `202`). Actions **never** use GET.

**Rule of thumb:** "Can't find a verb in HTTP? Find a **noun** in the business."

---

## Common Mistakes and Gotchas

### Resource Naming Rules

- Verbs in URLs. The HTTP method is the verb.

```text
❌ GET  /api/getAllUsers          ❌ POST /api/deleteUser?id=5
✅ GET  /api/users                ✅ DELETE /api/users/5
```

- Mixing styles in one API (`/orderItems`, `/order_items`, `/OrderItems`). Pick kebab-case for paths and stick to it.
- Singular collection names (`/user/5`). Use plurals, except for true singletons like `/users/me/profile`.
- Putting the format in the URL (`/users/5.json`). Use the `Accept` header (content negotiation).

### Collections, Items and Nested Resources

- Nesting too deep (`/a/1/b/2/c/3/d`). Nest one level; flatten the rest.
- Not checking that the child belongs to the parent in nested routes.

```csharp
// ❌ Ignores customerId: /customers/7/orders/43 returns customer 9's order
app.MapGet("/customers/{customerId}/orders/{id}", (int customerId, int id) => orders.Find(o => o.Id == id));

// ✅ Check the parent
app.MapGet("/customers/{customerId}/orders/{id}", (int customerId, int id) =>
    orders.Find(o => o.Id == id && o.CustomerId == customerId) is { } o ? Results.Ok(o) : Results.NotFound());
```

- Taking the parent ID from the body when it's already in the URL. The URL wins; don't let them disagree.
- Using `POST /orders/42` to update. POST goes to the **collection**; updates use PUT or PATCH on the item.

### Filtering, Sorting and Paging with Query Parameters

- No maximum page size. Always clamp it (e.g. 100).
- Filtering after `ToList()` with EF Core, which loads the whole table into memory.

```csharp
// ❌ Loads every row, then filters in C#
var paid = db.Orders.ToList().Where(o => o.Status == "paid");

// ✅ Filter, page in SQL
var paid = await db.Orders.Where(o => o.Status == "paid").Skip(0).Take(20).ToListAsync();
```

- Paging without a stable `OrderBy`. Without a fixed sort, the database can return rows in any order, so items repeat or go missing between pages.
- Building `ORDER BY` from raw user input. Whitelist sort fields.

### Actions That Do Not Fit CRUD

- Using GET for actions (`GET /orders/42/cancel`). Crawlers, link scanners and prefetchers will trigger it. Actions are always POST (or PATCH/PUT/DELETE).
- Running long jobs inside the request. Return `202 Accepted` with a job URL instead.
- Returning `400` for a business-state clash. Use `409 Conflict` when the request is valid but the resource's state doesn't allow it.

---

## Try It Yourself

1. **(Easy)** Rewrite these as REST endpoints (method + URL): (a) `/api/GetProductById?id=5` (b) `/api/createNewProduct` (c) `/api/products/5/delete` (d) `/api/getReviewsForProduct?productId=5`.
2. **(Easy)** Design endpoints for "approve an expense claim" and "export all expense claims of 2026 to Excel". Give the method, URL and success status code.
3. **(Medium)** Write a Minimal API `GET /api/v1/products` that supports `?category=`, `?sort=price|-price`, `?page=` and `?pageSize=` (max 50), and returns `400` for any other sort value.

### Answers

1. (a) `GET /api/products/5` (b) `POST /api/products` (c) `DELETE /api/products/5` (d) `GET /api/products/5/reviews`

2. Approve: `POST /api/expense-claims/{id}/approvals` → `201 Created` (or `409 Conflict` if already approved). Export: `POST /api/expense-claim-exports` with body `{"year":2026}` → `202 Accepted` + `Location: /api/expense-claim-exports/{jobId}`; when done, the job resource links to the file.

3.
```csharp
var app = WebApplication.CreateBuilder(args).Build();
var products = new List<Product>
{
    new(1, "Keyboard", "pc", 49), new(2, "Mouse", "pc", 19), new(3, "Desk", "office", 199)
};

app.MapGet("/api/v1/products", (string? category, string? sort, int page = 1, int pageSize = 20) =>
{
    pageSize = Math.Clamp(pageSize, 1, 50);
    IEnumerable<Product> q = products;
    if (category is not null) q = q.Where(p => p.Category == category);

    q = sort switch
    {
        null     => q.OrderBy(p => p.Id),
        "price"  => q.OrderBy(p => p.Price),
        "-price" => q.OrderByDescending(p => p.Price),
        _        => null!
    };
    if (q is null) return Results.BadRequest(new { error = $"Invalid sort '{sort}'." });

    return Results.Ok(q.Skip((Math.Max(page, 1) - 1) * pageSize).Take(pageSize));
});

app.Run();
record Product(int Id, string Name, string Category, decimal Price);
// GET /api/v1/products?category=pc&sort=-price  Output: [{"id":1,...,"price":49},{"id":2,...,"price":19}]
// GET /api/v1/products?sort=name               Output: 400 {"error":"Invalid sort 'name'."}
```

---

## Interview Questions

### Q1. What are the main rules for naming REST resources? ⭐

> **Answer:** Use **plural nouns** (`/orders`), **lowercase**, **kebab-case** for multiple words (`/order-items`), **IDs in the path** for single items (`/orders/42`), no verbs, no file extensions, no trailing slash, and a stable prefix/version (`/api/v1`). The HTTP method expresses the action.

---

### Q2. Why should URLs contain nouns and not verbs? ⭐

> **Answer:** A URL identifies a **resource**; the HTTP method already says what to do with it. Verbs in URLs duplicate the method, make the API inconsistent (`/getUser`, `/fetchUsers`, `/userList`), and break HTTP semantics: caches, retries and security rules work by method, and a "delete" behind a GET can be triggered by crawlers.

| ❌ RPC style | ✅ REST style |
|---|---|
| `POST /createOrder` | `POST /orders` |
| `GET /getOrder?id=42` | `GET /orders/42` |
| `POST /deleteOrder` | `DELETE /orders/42` |

---

### Q3. What is the difference between a collection and an item resource? ⭐

> **Answer:** A **collection** (`/orders`) is a list of resources: GET lists them, POST creates a new one. An **item** (`/orders/42`) is one resource: GET reads it, PUT/PATCH updates it, DELETE removes it. Two URLs plus the standard verbs cover full CRUD.

---

### Q4. How deep should you nest resources?

> **Answer:** Usually **one level**: `/customers/7/orders` to show ownership and list children. If the child has its own unique ID, also give it a top-level URL (`/orders/42`) and don't require the parent in the path. Deep nesting makes URLs long, forces clients to know the whole parent chain, and duplicates endpoints.

---

### Q5. When do you use path parameters vs query parameters? ⭐

> **Answer:** **Path** parameters identify **which** resource (`/orders/42`). **Query** parameters **filter, sort, page or shape** a collection (`/orders?status=paid&sort=-createdAt&page=2`). A missing path resource is a `404`; a filter that matches nothing returns `200` with an empty list.

---

### Q6. How would you design an endpoint to cancel an order? ⭐

> **Answer:** Model the action as a resource: `POST /orders/42/cancellation` (with an optional body like a reason). Return `201 Created` (or `200`/`204`) on success, `404` if the order doesn't exist, and `409 Conflict` if its state doesn't allow cancelling (already shipped). For a simple state flip, `PATCH /orders/42 {"status":"cancelled"}` is also acceptable. Never use `GET /orders/42/cancel`.

---

### Q7. How do you design an API for a long-running operation?

> **Answer:** Accept the request and return **`202 Accepted`** with a `Location` header pointing to a **job (status) resource**. The client polls `GET /jobs/{id}` (or gets a webhook/SignalR notification). When complete, the job resource returns the result or a link to it. This avoids request timeouts and duplicate work from client retries.

```http
POST /api/v1/report-exports          ->  202 Accepted, Location: /api/v1/report-exports/9
GET  /api/v1/report-exports/9        ->  200 {"status":"Running"}
GET  /api/v1/report-exports/9        ->  200 {"status":"Completed","fileUrl":"/files/9.csv"}
```

---

### Q8. How should filtering, sorting and paging be exposed?

> **Answer:** Through query parameters on the collection: filters by field name (`?status=paid`), sorting with a `sort` parameter and `-` for descending (`?sort=-createdAt`), and paging with `page`/`pageSize` or `limit` + cursor. Always cap the page size, whitelist sort fields, apply everything in the database query, and return paging metadata (total count and/or `next` link).

---

### Q9. Offset paging vs cursor paging?

> **Answer:**

| | Offset (`page`, `pageSize`) | Cursor / keyset (`after`, `limit`) |
|---|---|---|
| Jump to page N | ✅ Yes | ❌ No (only next/prev) |
| Speed on huge tables | Slows down on deep pages (DB must skip rows) | Fast at any depth (uses an index) |
| New rows inserted while paging | Items can shift, repeat or be skipped | Stable |
| Best for | Admin grids with page numbers | Infinite scroll, feeds, large exports |

---

### Q10. Is it OK to use POST for a search?

> **Answer:** Yes, when the criteria are too complex or too long for a query string (nested conditions, large ID lists), or contain sensitive data you don't want in URLs and logs. Model it as a resource, e.g. `POST /orders/searches`. The trade-off: POST responses aren't cached by HTTP caches and aren't idempotent by definition. For normal filters, prefer GET with query parameters.

---

### Q11. Plural or singular resource names?

> **Answer:** **Plural** for collections and their items (`/users`, `/users/5`), because the URL reads as "item 5 of the users collection". Use **singular** only for **singleton** resources that exist once in their context, such as `/users/me/profile` or `/settings`.

---

### Q12. Should the API version be in the URL?

> **Answer:** It's the most common and visible option (`/api/v1/orders`) and works well with gateways and caches. Alternatives are a header (`api-version: 2`) or a media type (`Accept: application/vnd.shop.v2+json`). Whatever you choose, be consistent. Versioning strategies and the `Asp.Versioning` library are covered in [Building APIs](../02-Building-APIs/README.md).

---

Prev: [REST Constraints and the Richardson Maturity Model](01-REST-Constraints-and-Richardson-Maturity-Model.md) · Next: [HTTP Verbs, Safe and Idempotent Methods, PUT vs PATCH, GET vs POST](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md)

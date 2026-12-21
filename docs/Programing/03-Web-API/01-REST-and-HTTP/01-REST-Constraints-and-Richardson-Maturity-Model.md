# REST Constraints and the Richardson Maturity Model

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What REST Is and the Six Constraints](#1-what-rest-is-and-the-six-constraints)
- [2. Uniform Interface and HATEOAS](#2-uniform-interface-and-hateoas)
- [3. The Richardson Maturity Model](#3-the-richardson-maturity-model)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Almost every backend you build in .NET today exposes a "REST API". But many APIs that call themselves REST are really just "JSON over HTTP": one URL, every call a POST, errors returned with status 200. **REST** (Representational State Transfer) is a set of design rules, called **constraints**, described by Roy Fielding in his 2000 PhD thesis. Following them gives you APIs that scale, cache well, are easy for clients to understand and can change without breaking everyone. The **Richardson Maturity Model** is a simple ladder (levels 0 to 3) that tells you how "RESTful" an API really is. Interviewers love both topics because they show whether you understand *why* APIs are designed the way they are, not just how to write a controller.

This note covers:
- **The six REST constraints**: client-server, stateless, cacheable, uniform interface, layered system and code on demand, what each one means and what it buys you.
- **Uniform interface and HATEOAS**: the most important (and most misunderstood) constraint, including links in responses.
- **The Richardson Maturity Model**: levels 0 to 3 with a before/after example at every level.

**Summary to remember:** REST is an **architectural style**, not a protocol or a library. Its constraints make every request **self-contained** (stateless), **cacheable** where possible, and shaped the **same way** everywhere (resources + standard HTTP verbs + status codes + links). Richardson's ladder: **0 = one endpoint, 1 = resources, 2 = HTTP verbs and status codes, 3 = hypermedia links (HATEOAS)**. Most good real-world APIs sit at level 2.

**Before you read this:** what a web server and an HTTP request are, and basic ASP.NET Core ([Program.cs and WebApplicationBuilder](../../02-DotNet-and-ASP-NET-Core/02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md)). Networking basics are in [CS Fundamentals: Networking](../../11-CS-Fundamentals/04-Networking/README.md).

---

## 1. What REST Is and the Six Constraints

### 🧭 In a Nutshell

**REST** is a style for designing networked applications. Everything the server exposes is a **resource** (a "thing" with a name, like an order or a customer), identified by a **URI** (Uniform Resource Identifier, e.g. `/api/orders/42`). Clients do not get the resource itself; they get a **representation** of it (usually JSON) and **transfer** that representation back and forth to change the resource's **state**. That is where the name comes from: **RE**presentational **S**tate **T**ransfer.

An API is RESTful when it follows these six constraints:

| # | Constraint | One-line meaning | What it buys you |
|---|---|---|---|
| 1 | ⭐ **Client-server** | UI (client) and data storage (server) are separate and talk only through the API. | Each side can change and scale on its own. |
| 2 | ⭐ **Stateless** | Every request carries **everything** the server needs. The server keeps no session memory between requests. | Any server can handle any request, so you can add servers freely. |
| 3 | ⭐ **Cacheable** | Responses say whether they can be cached and for how long. | Fewer requests, faster clients, less server load. |
| 4 | ⭐ **Uniform interface** | All resources are used the same way: URIs, standard verbs, representations, self-descriptive messages, links (HATEOAS). | Clients and tools understand any API without special knowledge. |
| 5 | **Layered system** | The client can't tell if it talks to the real server or to a proxy, load balancer, cache or gateway in between. | You can add security, caching and load balancing without changing clients. |
| 6 | **Code on demand** *(optional)* | The server may send code for the client to run (e.g. JavaScript). | Extends clients at runtime. The only optional constraint, rarely used in APIs. |

```mermaid
flowchart LR
    C["Client (browser, mobile app, service)"] -->|"stateless request + auth token"| LB["Load balancer / API gateway (layered system)"]
    LB --> CACHE["Cache / CDN (cacheable)"]
    CACHE --> S1["API server 1"]
    CACHE --> S2["API server 2"]
    S1 --> DB[("Database")]
    S2 --> DB
```

### 🎯 Why Do We Need It?

The constraints give you an API that can **grow without pain**:

1. **Scale out easily.** Because requests are stateless, a load balancer can send request 1 to server A and request 2 to server B. Need more capacity? Add servers.
2. **Speed for free.** Cacheable responses can be served by the browser, a CDN (Content Delivery Network, servers spread worldwide that keep copies of content) or a reverse proxy, without ever reaching your code.
3. **Predictability.** With a uniform interface, any developer who knows HTTP can guess how your API works: `GET /api/orders/42` reads order 42, `DELETE` removes it, `404` means it doesn't exist.
4. **Independent evolution.** The client-server split lets a mobile team and an API team release on different schedules.

Without these rules, APIs tend to keep user state in server memory (so a server restart logs everyone out and you can't add a second server), invent their own error formats, and need a custom SDK for every client.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a big post office.**
- **Client-server:** you (the client) and the sorting centre (the server) only talk through letters. You don't care how they sort; they don't care what you do at home.
- **Stateless:** every letter has the **full address and return address** on it. Any clerk at any counter can process it without remembering your last letter. If letters needed "the clerk who served me yesterday", one sick clerk would block everything.
- **Cacheable:** the post office puts up a sign "Opening hours, valid until December". You read it once and don't ask again every day.
- **Uniform interface:** every letter uses the same envelope format, stamps and address layout, whatever is inside. Any post office in the world can handle it.
- **Layered system:** your letter may pass through local offices, trucks and hubs. You only see "sent" and "delivered".
- **Code on demand:** sometimes the post office sends you a form to fill in yourself. Optional and rare.

**Real project view:** an e-commerce API runs on 6 containers behind Azure Front Door (a global load balancer and CDN). The client sends a **JWT** (JSON Web Token, a signed token that carries the user's identity) in the `Authorization` header of every request, so any container can serve it. Product catalogue responses send `Cache-Control: public, max-age=300`, so the CDN answers most product reads.

What goes wrong if you break the constraints:
- **Breaking statelessness** (storing the shopping cart in server memory with in-process session): users randomly "lose" their cart when the load balancer sends them to a different container, and every deploy empties all carts. You end up forcing "sticky sessions", which kills even load spreading.
- **Ignoring cacheability:** every product page hits the database. On Black Friday the database becomes the bottleneck and the site slows to a crawl, although 95% of the reads were for the same 100 products.

### 💻 Code Examples

**Simplest example: a stateless, cacheable resource with Minimal APIs.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// A resource (product 1) identified by a URI, read with GET, returned as JSON.
app.MapGet("/api/products/{id:int}", (int id, HttpResponse response) =>
{
    response.Headers.CacheControl = "public, max-age=60";   // cacheable for 60 seconds
    return Results.Ok(new { Id = id, Name = "Keyboard", Price = 49.99m });
});

app.Run();
// GET /api/products/1
// Output: 200 OK, Cache-Control: public, max-age=60
//         {"id":1,"name":"Keyboard","price":49.99}
```

Nothing about the caller is remembered between calls. The same request always gets the same answer from any server.

**Full version: stateful vs stateless, side by side.**

```csharp
using System.Security.Claims;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication().AddJwtBearer();   // token in every request
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

// ❌ Stateful: the cart lives in THIS server's memory, keyed by a session id.
var carts = new Dictionary<string, List<string>>();
app.MapPost("/cart-stateful/items", (HttpContext ctx, string item) =>
{
    var sessionId = ctx.Request.Cookies["sid"] ?? "anon";
    if (!carts.ContainsKey(sessionId)) carts[sessionId] = new();
    carts[sessionId].Add(item);                       // lost if the next request hits another server
    return Results.Ok(carts[sessionId]);
});

// ✅ Stateless: the token says WHO the user is; the cart is a resource in shared storage.
app.MapPost("/api/carts/me/items", async (ClaimsPrincipal user, CartItem item, ICartStore store) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier)!;   // identity comes with the request
    await store.AddAsync(userId, item);                            // state lives in DB/Redis, not in RAM
    return Results.Created($"/api/carts/me/items/{item.Sku}", item);
}).RequireAuthorization();

app.Run();

record CartItem(string Sku, int Quantity);
interface ICartStore { Task AddAsync(string userId, CartItem item); }
// POST /api/carts/me/items  (Authorization: Bearer eyJ...)  {"sku":"KB-1","quantity":1}
// Output: 201 Created, Location: /api/carts/me/items/KB-1
```

Step by step:
1. The client logs in once and gets a JWT. It sends it in the `Authorization` header of **every** request (the request is self-contained).
2. Any API server validates the token's signature on its own. No shared session memory is needed.
3. The cart is treated as a **resource** stored in a shared database or Redis, so every server sees the same cart.
4. The stateful version works on one server in development and breaks as soon as you add a second one.

> "Stateless" means the server keeps no **client session state** between requests. It does **not** mean the server has no data. Resource state (orders, carts in a DB) is fine.

### 📋 Methods Explained

The constraints map to concrete ASP.NET Core features:

| Constraint | ASP.NET Core feature / API | What it does (plain words) |
|---|---|---|
| Client-server | `app.MapGet(...)`, `[ApiController]` | Exposes data only through HTTP endpoints, no shared UI code. |
| Stateless | `AddAuthentication().AddJwtBearer()` | Reads the user's identity from a token on each request instead of from server memory. |
| Cacheable | `response.Headers.CacheControl`, `[ResponseCache]`, `AddOutputCache()` | Tells clients and proxies if and how long a response may be reused. |
| Uniform interface | `Results.Ok/Created/NotFound`, `TypedResults` | Returns standard HTTP status codes and representations. |
| Layered system | `UseForwardedHeaders()` | Lets the app work correctly behind proxies and load balancers (reads the real client IP and scheme). |
| Code on demand | Static files (`UseStaticFiles`) serving JavaScript | Sends code the client runs. Not typical for APIs. |

Caching details are in [Response Caching, Output Caching and Compression](../../02-DotNet-and-ASP-NET-Core/07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md).

### 🏢 Where It's Used in Real Projects

**1. Running behind a load balancer (stateless + layered system).** A Kubernetes ingress sits in front of the API. The app must trust the `X-Forwarded-*` headers the proxy adds, so redirects and links use the real public URL.

```csharp
using Microsoft.AspNetCore.HttpOverrides;

var app = WebApplication.CreateBuilder(args).Build();
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
app.MapGet("/whoami", (HttpContext ctx) => $"{ctx.Request.Scheme} from {ctx.Connection.RemoteIpAddress}");
app.Run();
// Output (behind proxy): https from 203.0.113.7
```

**2. Caching a public catalogue (cacheable).** A product list changes a few times per hour. The team adds output caching so repeated reads never hit the database.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOutputCache();
var app = builder.Build();
app.UseOutputCache();

app.MapGet("/api/products", () => new[] { "Keyboard", "Mouse" })
   .CacheOutput(p => p.Expire(TimeSpan.FromMinutes(5)));
app.Run();
// 1st GET /api/products -> handler runs. Next GETs for 5 minutes -> served from cache.
```

### 🤔 Which One Should I Use?

Are all constraints required?

| Constraint | Must follow? | Practical advice |
|---|---|---|
| Client-server | ✅ Yes | Natural for any API. |
| Stateless | ✅ Yes ⭐ | Use tokens; keep state in a DB/cache, not in server memory. |
| Cacheable | ✅ Yes | At least mark responses correctly (`no-store` for private data, `max-age` for public data). |
| Uniform interface | ✅ Yes ⭐ | Resources + verbs + status codes always; HATEOAS links when clients benefit. |
| Layered system | ✅ Yes | Don't assume the client connects to you directly (use forwarded headers). |
| Code on demand | ❌ Optional | Ignore for APIs. |

### 🔑 Key Takeaway

REST = **resources** identified by URIs, manipulated through **representations**, under six constraints. The four you must remember first: **client-server, stateless, cacheable, uniform interface**.

**Memory hook:** "**C**ats **S**leep **C**omfortably **U**nder **L**ayered **C**overs" → **C**lient-server, **S**tateless, **C**acheable, **U**niform interface, **L**ayered system, **C**ode on demand.

---

## 2. Uniform Interface and HATEOAS

### 🧭 In a Nutshell

The **uniform interface** ⭐ is the constraint that makes REST different from other styles. It has four parts:

| Part | Meaning | Example |
|---|---|---|
| **Identification of resources** | Every resource has its own URI. | `/api/orders/42` |
| **Manipulation through representations** | The client changes a resource by sending a representation of it (JSON, XML). | `PUT /api/orders/42` with the new order JSON |
| **Self-descriptive messages** | Each message says how to read it: method, status code, `Content-Type`, cache headers. | `Content-Type: application/json`, `201 Created` |
| ⭐ **HATEOAS** | **H**ypermedia **A**s **T**he **E**ngine **O**f **A**pplication **S**tate: responses contain **links** to the next possible actions. | `"links": [{ "rel": "cancel", "href": "/api/orders/42/cancellation" }]` |

**Hypermedia** simply means "data that contains links", like a web page with hyperlinks.

### 🎯 Why Do We Need It?

A uniform interface gives every API the **same shape**, so generic tools (browsers, caches, Postman, API gateways, `HttpClient`) work with all of them. HATEOAS goes one step further: the client **discovers** what it can do from the response instead of hard-coding URLs and business rules. That means:

- The server can change URLs without breaking clients (clients follow links, they don't build URLs).
- The server decides which actions are allowed **right now**. If an order is already shipped, the response simply has no `cancel` link, so the client doesn't need to copy the "can I cancel?" rule.

Without it, every client duplicates business rules ("show the Cancel button only if status is Pending and paid less than 24 hours ago") and breaks whenever the server's rules or URLs change.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: browsing a website vs a printed map.**
- With a website you never type URLs: you open the home page and **click the links shown to you**. If "Checkout" is missing, you know you can't check out yet. That is HATEOAS.
- An API without HATEOAS is like a **printed city map handed out once**: if the city renames a street, your map is wrong and you get lost.
- A **uniform interface** is like every shop using the same **traffic lights and door signs** (Push/Pull, Open/Closed). You don't need training for each shop.

**Real project view:** a payment provider's API returns an order with `links` such as `capture`, `refund` and `void`, depending on the order's state. Their SDKs and UI just show buttons for the links that are present. When the provider added a new "partial refund" rule, old clients kept working because they only followed links.

What goes wrong without it:
- **Duplicated rules and bugs:** the web app and the mobile app each implement "can cancel?" slightly differently. One of them lets users cancel shipped orders, and the API has to reject them with confusing errors.
- **Breaking changes:** clients that build URLs by string concatenation (`"/api/v1/orders/" + id + "/cancel"`) all break when the URL changes.

### 💻 Code Examples

**Simplest example: a response with links.**

```csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/api/orders/{id:int}", (int id) => Results.Ok(new
{
    Id = id,
    Status = "Pending",
    Links = new[]
    {
        new { Rel = "self",   Href = $"/api/orders/{id}",              Method = "GET" },
        new { Rel = "cancel", Href = $"/api/orders/{id}/cancellation", Method = "POST" }
    }
}));

app.Run();
// GET /api/orders/42
// Output: 200 OK
// {"id":42,"status":"Pending","links":[
//   {"rel":"self","href":"/api/orders/42","method":"GET"},
//   {"rel":"cancel","href":"/api/orders/42/cancellation","method":"POST"}]}
```

**Full version: links depend on the resource state, and URLs come from route names.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var orders = new Dictionary<int, Order>
{
    [42] = new(42, "Pending"),
    [43] = new(43, "Shipped")
};

app.MapGet("/api/orders/{id:int}", (int id, LinkGenerator links, HttpContext ctx) =>
{
    if (!orders.TryGetValue(id, out var order)) return Results.NotFound();

    var result = new List<Link>
    {
        new("self", links.GetPathByName(ctx, "GetOrder", new { id })!, "GET")
    };

    if (order.Status == "Pending")                       // business rule lives on the server only
        result.Add(new("cancel", links.GetPathByName(ctx, "CancelOrder", new { id })!, "POST"));

    if (order.Status == "Shipped")
        result.Add(new("track", $"/api/orders/{id}/tracking", "GET"));

    return Results.Ok(new OrderDto(order.Id, order.Status, result));
}).WithName("GetOrder");

app.MapPost("/api/orders/{id:int}/cancellation", (int id) =>
{
    orders[id] = orders[id] with { Status = "Cancelled" };
    return Results.NoContent();
}).WithName("CancelOrder");

app.Run();

record Order(int Id, string Status);
record Link(string Rel, string Href, string Method);
record OrderDto(int Id, string Status, List<Link> Links);
// GET /api/orders/42 -> links: self, cancel
// GET /api/orders/43 -> links: self, track     (no cancel: already shipped)
```

Step by step:
1. `WithName("GetOrder")` gives each endpoint a **route name**.
2. `LinkGenerator.GetPathByName` builds the URL from the route name, so if you change the route template, links update automatically.
3. The server checks the order's state and adds only the links that are valid now.
4. The client shows a "Cancel" button **only if** a `cancel` link exists. It never needs to know the rule.

**A client that follows links instead of building URLs:**

```csharp
using System.Net.Http.Json;

var http = new HttpClient { BaseAddress = new Uri("https://localhost:5001") };
var order = await http.GetFromJsonAsync<OrderDto>("/api/orders/42");

var cancel = order!.Links.FirstOrDefault(l => l.Rel == "cancel");
if (cancel is not null)
{
    var response = await http.PostAsync(cancel.Href, null);
    Console.WriteLine((int)response.StatusCode);
}
else Console.WriteLine("Cancel not allowed");
// Output: 204
```

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `.WithName("GetOrder")` | Gives a Minimal API endpoint a name you can build links to. |
| `LinkGenerator.GetPathByName(ctx, name, values)` | Builds a relative URL (`/api/orders/42`) from a route name and route values. |
| `LinkGenerator.GetUriByName(ctx, name, values)` | Same, but an absolute URL (`https://host/api/orders/42`). |
| `Url.Link("RouteName", values)` (controllers) | Controller version of building an absolute link. |
| `Results.CreatedAtRoute(name, values, body)` | Returns `201 Created` with a `Location` header built from a route name: a built-in hypermedia link. |
| Media types `application/hal+json`, `application/problem+json` | Standard JSON formats: HAL for links (`_links`), Problem Details for errors. |

**Common link "rel" (relation) names:**

| rel | Meaning |
|---|---|
| `self` | The URL of this resource. |
| `next` / `prev` | Next or previous page of a list. |
| `edit` / `delete` | Where to update or delete this resource. |
| Custom (`cancel`, `pay`, `track`) | Business actions allowed right now. |

### 🏢 Where It's Used in Real Projects

**1. Paging links in list responses.** This is the most common practical use of HATEOAS. The client just follows `next` until it's gone.

```csharp
app.MapGet("/api/products", (int page = 1, int size = 20) =>
{
    var total = 95;
    var lastPage = (int)Math.Ceiling(total / (double)size);
    return Results.Ok(new
    {
        Items = Enumerable.Range((page - 1) * size + 1, Math.Min(size, total - (page - 1) * size)),
        Links = new
        {
            Self = $"/api/products?page={page}&size={size}",
            Next = page < lastPage ? $"/api/products?page={page + 1}&size={size}" : null,
            Prev = page > 1 ? $"/api/products?page={page - 1}&size={size}" : null
        }
    });
});
// GET /api/products?page=5&size=20 -> links.next = null (last page)
```

GitHub's REST API does the same with a `Link` response header (`<...?page=2>; rel="next"`). Pagination in depth is in [Building APIs](../02-Building-APIs/README.md).

**2. Location header on create.** Every `201 Created` with a `Location` header is a small piece of hypermedia: it tells the client where the new resource lives.

```csharp
app.MapPost("/api/orders", (OrderDto dto) =>
    Results.CreatedAtRoute("GetOrder", new { id = 101 }, dto));
// Output: 201 Created, Location: /api/orders/101
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Who uses your API?"] --> B{"Public API with many unknown clients, or a workflow with state-dependent actions?"}
    B -->|"Yes"| C["Add HATEOAS links (self, next, actions). Consider HAL."]
    B -->|"No, internal API with one known frontend"| D{"Paged lists?"}
    D -->|"Yes"| E["Add at least next/prev links and Location headers"]
    D -->|"No"| F["Level 2 is enough: resources + verbs + status codes"]
```

### 🔑 Key Takeaway

Uniform interface = same shape for every resource: **URIs, representations, self-descriptive messages, links**. HATEOAS = the server sends **links to the allowed next steps**, so clients follow links instead of hard-coding URLs and rules.

**Rule of thumb:** "A REST client should need only the **entry URL**, the rest it **discovers** by following links, like a person browsing a website."

---

## 3. The Richardson Maturity Model

### 🧭 In a Nutshell

The **Richardson Maturity Model** ⭐ (by Leonard Richardson, made popular by Martin Fowler) grades an HTTP API on a 4-step ladder. Each level adds one REST idea on top of the previous one.

| Level | Name | What it adds | Typical example |
|---|---|---|---|
| **0** | The swamp of POX (Plain Old XML) | HTTP used only as a **tunnel**: one URL, usually POST for everything. | SOAP, XML-RPC, `POST /api` with `{"action":"getOrder"}` |
| **1** | Resources | **Separate URIs** for each resource, but still one verb. | `POST /orders/42` with `{"action":"get"}` |
| ⭐ **2** | HTTP verbs | **Proper verbs** (GET, POST, PUT, PATCH, DELETE) and **status codes** (200, 201, 404...). | `GET /orders/42` → `200 OK`; `DELETE /orders/42` → `204` |
| **3** | Hypermedia controls | **HATEOAS**: responses include links to related resources and next actions. | `GET /orders/42` → JSON with `links: [cancel, pay]` |

```mermaid
flowchart BT
    L0["Level 0: one endpoint, POST for everything"] --> L1["Level 1: many resources (URIs)"]
    L1 --> L2["Level 2: HTTP verbs + status codes"]
    L2 --> L3["Level 3: hypermedia links (HATEOAS) = true REST"]
```

Fielding himself says only level 3 is truly REST. In practice, **most production APIs are level 2**, and that is usually considered good.

### 🎯 Why Do We Need It?

The model gives you a **shared vocabulary** to judge and improve an API: "our API is level 1, let's move to level 2" is much clearer than "our API isn't RESTful enough". Each level removes a specific pain:

- **Level 0 → 1** splits one giant endpoint into resources, so the API is easier to understand, secure and log per resource.
- **Level 1 → 2** lets HTTP itself do work: caches know GET is safe to cache, retries know PUT and DELETE are idempotent (safe to repeat), and clients know `404` without parsing the body.
- **Level 2 → 3** removes hard-coded URLs and duplicated business rules from clients.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: ordering food at a restaurant.**
- **Level 0:** there is **one waiter's window** for everything. You hand in a note: "I want to see the menu", "I want to order soup", "I want the bill". The staff must read every note to know what you want.
- **Level 1:** there are **separate counters** (resources): a menu counter, a soup counter, a bill counter. But you still hand in a note saying what you want to do at each one.
- **Level 2:** each counter understands **standard gestures** (verbs): point = "show me" (GET), raise a hand = "I want this" (POST), wave = "cancel it" (DELETE). Staff answer with standard signals too: thumbs up (200), "sold out" sign (404).
- **Level 3:** after you order, the waiter hands you a **card listing what you can do next**: "Add dessert", "Pay", "Cancel (until cooking starts)". You don't need to know the restaurant's rules; you just pick from the card.

**Real project view:** a legacy WCF/SOAP service (level 0) exposes `OrderService.svc` with methods `GetOrder`, `CancelOrder`, `ListOrders`, all as POST. A team rebuilding it in ASP.NET Core moves to level 2. Immediately the CDN can cache `GET /api/products`, Polly retry policies can safely retry `PUT` and `DELETE`, and dashboards show error rates per status code.

What goes wrong at lower levels:
- **Level 0/1 with POST for reads:** nothing can be cached (caches never cache POST by default), so every read hits the server. Browsers also warn "resubmit form?" on refresh.
- **Returning `200 OK` with `{"success": false}`:** monitoring shows 100% success while users see errors; retry policies never retry because they look only at status codes.

### 💻 Code Examples

**Simplest example: the same "get order" call at each level, as raw HTTP.**

```http
### Level 0: one endpoint, action in the body
POST /api HTTP/1.1
Content-Type: application/json

{ "action": "getOrder", "orderId": 42 }

HTTP/1.1 200 OK
{ "success": false, "error": "Order not found" }
```

```http
### Level 1: resource URI, but still POST and still 200 for errors
POST /api/orders/42 HTTP/1.1
Content-Type: application/json

{ "action": "get" }

HTTP/1.1 200 OK
{ "success": false, "error": "Order not found" }
```

```http
### Level 2: resource + verb + status code
GET /api/orders/42 HTTP/1.1
Accept: application/json

HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{ "title": "Not Found", "status": 404, "detail": "Order 42 does not exist." }
```

```http
### Level 3: level 2 + links
GET /api/orders/42 HTTP/1.1

HTTP/1.1 200 OK
Content-Type: application/json

{ "id": 42, "status": "Pending",
  "links": [ { "rel": "self",   "href": "/api/orders/42" },
             { "rel": "cancel", "href": "/api/orders/42/cancellation", "method": "POST" } ] }
```

**Full version: level 0 and level 2 in ASP.NET Core.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();
var app = builder.Build();

var orders = new Dictionary<int, string> { [42] = "Pending" };

// ❌ Level 0: one endpoint, a switch on "action", always 200.
app.MapPost("/api", (RpcCall call) => call.Action switch
{
    "getOrder" when orders.ContainsKey(call.OrderId)
        => Results.Ok(new { success = true, status = orders[call.OrderId] }),
    "getOrder"    => Results.Ok(new { success = false, error = "Order not found" }),
    "deleteOrder" => Results.Ok(new { success = orders.Remove(call.OrderId) }),
    _             => Results.Ok(new { success = false, error = "Unknown action" })
});

// ✅ Level 2: resources + verbs + status codes.
app.MapGet("/api/orders/{id:int}", (int id) =>
    orders.TryGetValue(id, out var status)
        ? Results.Ok(new { id, status })                           // 200
        : Results.Problem(statusCode: 404, detail: $"Order {id} does not exist."));

app.MapDelete("/api/orders/{id:int}", (int id) =>
    orders.Remove(id) ? Results.NoContent() : Results.NotFound()); // 204 or 404

app.Run();

record RpcCall(string Action, int OrderId);
// POST /api {"action":"getOrder","orderId":7}  Output: 200 OK {"success":false,"error":"Order not found"}
// GET  /api/orders/7                           Output: 404 Not Found (application/problem+json)
// DELETE /api/orders/42                        Output: 204 No Content
// DELETE /api/orders/42 (again)                Output: 404 Not Found
```

Step by step:
1. Level 0 hides the real operation inside the body, so HTTP, caches, logs and tools see only "POST /api 200" for everything.
2. Level 2 puts the **resource in the URL** (`/api/orders/42`) and the **operation in the verb** (GET, DELETE).
3. Results map to standard **status codes**, and errors use **ProblemDetails** (a standard JSON error format, RFC 9457). Details: [Exception Handling and 404 Pages](../../02-DotNet-and-ASP-NET-Core/04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md).
4. To reach level 3, add `links` as shown in [section 2](#2-uniform-interface-and-hateoas).

### 📋 Methods Explained

The `Results` helpers you use to reach level 2:

| Method | Status | What it does (plain words) |
|---|---|---|
| `Results.Ok(body)` | 200 | "Here is what you asked for." |
| `Results.Created(uri, body)` | 201 | "I made it; it lives at this URL" (sets `Location`). |
| `Results.CreatedAtRoute(name, values, body)` | 201 | Same, but builds the URL from a route name (level 3 friendly). |
| `Results.NoContent()` | 204 | "Done, nothing to send back." |
| `Results.BadRequest(errors)` | 400 | "Your request is wrong." |
| `Results.NotFound()` | 404 | "That resource does not exist." |
| `Results.Problem(...)` | any 4xx/5xx | Returns a ProblemDetails error body. |

Status codes in depth: [HTTP Status Codes](04-HTTP-Status-Codes.md).

**Trace: moving one API up the ladder.**

| Step | Change | Endpoint after the change |
|---|---|---|
| Start (L0) | — | `POST /api {"action":"cancelOrder","id":42}` |
| To L1 | Give the order its own URI | `POST /api/orders/42 {"action":"cancel"}` |
| To L2 | Use a resource + verb + status code | `POST /api/orders/42/cancellation` → `201` or `409 Conflict` |
| To L3 | Advertise the action as a link in `GET /api/orders/42` | `"links":[{"rel":"cancel","href":"/api/orders/42/cancellation"}]` |

### 🏢 Where It's Used in Real Projects

**1. Migrating a legacy RPC/SOAP service.** Teams often keep the old level 0 endpoint for existing clients and add level 2 endpoints next to it, then retire the old one.

```csharp
// Old clients keep working:
app.MapPost("/OrderService.svc/GetOrder", (RpcCall c) => Results.Ok(new { status = "Pending" }));
// New clients use REST:
app.MapGet("/api/orders/{id:int}", (int id) => Results.Ok(new { id, status = "Pending" }));
```

SOAP/WCF in depth: [WCF and ASMX Web Services](../../02-DotNet-and-ASP-NET-Core/08-Legacy-ASP-NET/03-WCF-and-ASMX-Web-Services.md).

**2. API design reviews.** Many teams use the model as a checklist in pull requests: "Does every read use GET? Does every error return a 4xx/5xx with ProblemDetails? Do list responses include `next` links?"

```csharp
// ✅ Review-friendly level 2 controller action
[HttpGet("{id:int}")]
[ProducesResponseType<OrderDto>(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<IActionResult> Get(int id) =>
    await _repo.FindAsync(id) is { } o ? Ok(o) : NotFound();
```

### 🤔 Which One Should I Use?

| Level | Use it when | Avoid when |
|---|---|---|
| 0 | Never for new REST APIs. (Fine if you deliberately choose RPC, e.g. gRPC or JSON-RPC.) | Building anything called "REST" |
| 1 | Only as a step during migration. | As a final design |
| ⭐ 2 | **Default for almost all APIs**: internal services, SPAs, mobile backends. | — |
| 3 | Public APIs, long-lived APIs with many clients, workflows where allowed actions change with state. | Small internal APIs with one frontend where links add effort but no benefit |

Comparison with SOAP, gRPC and GraphQL: [REST vs SOAP vs gRPC vs GraphQL](07-REST-vs-SOAP-vs-gRPC-vs-GraphQL.md).

### 🔑 Key Takeaway

**0 = tunnel, 1 = resources, 2 = verbs + status codes, 3 = links.** Aim for **level 2** by default, add level 3 links where clients benefit.

**Memory hook:** "**O**ne door, **R**ooms, **V**erbs, **L**inks" → level **0** one door, level **1** rooms (resources), level **2** verbs, level **3** links.

---

## Common Mistakes and Gotchas

### What REST Is and the Six Constraints

- Thinking REST means "returns JSON". REST is about constraints; JSON is just a common representation. XML can be RESTful and JSON can be very un-RESTful.
- Breaking statelessness with in-memory session or static dictionaries that hold per-user data. It works on one server and fails behind a load balancer.

```csharp
// ❌ Per-user state in server memory
static Dictionary<string, Cart> _carts = new();

// ✅ Identity in the token, state in shared storage
var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
var cart = await cartStore.GetAsync(userId);
```

- Forgetting to mark responses for caching. Private data should send `Cache-Control: no-store`; public, rarely changing data should send `max-age`.
- Thinking "stateless" means "no database". It means no **client session** state between requests.

### Uniform Interface and HATEOAS

- Building URLs in the client by string concatenation instead of following links from the server.
- Hard-coding link URLs on the server (`"/api/orders/" + id`). Use `LinkGenerator` or `CreatedAtRoute` so links follow route changes.
- Always including every action link. Links should reflect what is **allowed now** (no `cancel` link on a shipped order).
- Thinking HATEOAS is all-or-nothing. Even just `Location` headers and paging links are valuable.

### The Richardson Maturity Model

- Returning `200 OK` with an error flag in the body. Use real status codes.

```csharp
// ❌ Level 0 habit
return Results.Ok(new { success = false, error = "Not found" });

// ✅ Level 2
return Results.Problem(statusCode: 404, detail: "Order 42 does not exist.");
```

- Putting verbs in URLs (`/api/getOrders`, `/api/deleteOrder?id=5`). That is level 1 thinking; the verb belongs in the HTTP method. See [Resource Naming and Endpoint Design](02-Resource-Naming-and-Endpoint-Design.md).
- Using POST for reads "because it's easier to send a body". You lose caching, safety and idempotency.
- Believing level 3 is always required. Level 2 is the practical industry standard.

---

## Try It Yourself

1. **(Easy)** For each request, say which Richardson level it shows: (a) `POST /api {"cmd":"listUsers"}` (b) `GET /api/users/7` returning `404` (c) `POST /api/users/7 {"op":"delete"}` (d) `GET /api/users/7` returning JSON with a `links` array.
2. **(Easy)** Which REST constraint does each one break? (a) The server stores the user's selected language in a static variable. (b) A product endpoint sends no cache headers and is called 10,000 times a minute with the same result. (c) Every endpoint returns errors in a different made-up format.
3. **(Medium)** Write a Minimal API endpoint `GET /api/invoices/{id}` that returns an invoice with a `self` link always and a `pay` link only when the invoice status is `"Unpaid"`. Use `LinkGenerator` and route names.

### Answers

1. (a) **Level 0** (one endpoint, action in body). (b) **Level 2** (resource + verb + status code). (c) **Level 1** (resource URI, but the action is in the body). (d) **Level 3** (links).

2. (a) **Stateless** (per-user state in server memory; send it in each request or store it as a resource). (b) **Cacheable** (add `Cache-Control: public, max-age=...` or output caching). (c) **Uniform interface** (use standard status codes and ProblemDetails everywhere).

3.
```csharp
var app = WebApplication.CreateBuilder(args).Build();
var invoices = new Dictionary<int, string> { [1] = "Unpaid", [2] = "Paid" };

app.MapGet("/api/invoices/{id:int}", (int id, LinkGenerator lg, HttpContext ctx) =>
{
    if (!invoices.TryGetValue(id, out var status)) return Results.NotFound();

    var links = new List<object> { new { rel = "self", href = lg.GetPathByName(ctx, "GetInvoice", new { id }) } };
    if (status == "Unpaid")
        links.Add(new { rel = "pay", href = lg.GetPathByName(ctx, "PayInvoice", new { id }), method = "POST" });

    return Results.Ok(new { id, status, links });
}).WithName("GetInvoice");

app.MapPost("/api/invoices/{id:int}/payments", (int id) => Results.Created($"/api/invoices/{id}/payments/1", null))
   .WithName("PayInvoice");

app.Run();
// GET /api/invoices/1 -> links: self, pay
// GET /api/invoices/2 -> links: self
```

---

## Interview Questions

### Q1. What is REST? ⭐

> **Answer:** REST (Representational State Transfer) is an **architectural style** for distributed systems, defined by Roy Fielding. The server exposes **resources** identified by URIs; clients work with **representations** of those resources (usually JSON) using a **uniform interface** (standard HTTP methods and status codes). It is defined by six constraints: client-server, stateless, cacheable, uniform interface, layered system and (optional) code on demand. REST is not a protocol or a standard; HTTP is just the usual transport.

---

### Q2. What are the REST constraints? ⭐

> **Answer:**

| Constraint | Meaning |
|---|---|
| Client-server | Client and server are separate and evolve independently. |
| Stateless | Each request has all needed information; no session on the server. |
| Cacheable | Responses state whether and how long they can be cached. |
| Uniform interface | Resource URIs, representations, self-descriptive messages, HATEOAS. |
| Layered system | Proxies, gateways and caches can sit in between without the client knowing. |
| Code on demand (optional) | Server may send executable code to the client. |

---

### Q3. What does "stateless" mean in REST, and why does it matter? ⭐

> **Answer:** The server does not keep any **client session state** between requests. Every request carries everything needed to process it, such as the auth token, IDs and parameters. This lets any server instance handle any request, which makes horizontal scaling, load balancing and failover simple. Resource state (data in a database) is still allowed; only session state is not kept in the server.

---

### Q4. What is HATEOAS? ⭐

> **Answer:** **Hypermedia As The Engine Of Application State.** Responses contain **links** to related resources and to the actions allowed in the current state. Clients start from an entry URL and follow links, instead of hard-coding URLs and business rules. Example: an order in `Pending` state includes a `cancel` link; a shipped order does not.

```json
{ "id": 42, "status": "Pending",
  "links": [ { "rel": "self", "href": "/api/orders/42" },
             { "rel": "cancel", "href": "/api/orders/42/cancellation", "method": "POST" } ] }
```

---

### Q5. Explain the Richardson Maturity Model. ⭐

> **Answer:** A 4-level model that grades how RESTful an HTTP API is.

| Level | Adds | Example |
|---|---|---|
| 0 | HTTP as a tunnel, one endpoint | `POST /api {"action":"getOrder"}` |
| 1 | Resources with their own URIs | `POST /api/orders/42` |
| 2 | HTTP verbs and status codes | `GET /api/orders/42` → `404` |
| 3 | Hypermedia controls (HATEOAS) | Response includes `links` |

Most production APIs are level 2; only level 3 is "true REST" by Fielding's definition.

---

### Q6. Is REST a protocol? Is it tied to HTTP or JSON?

> **Answer:** No. REST is an **architectural style**. HTTP is the protocol almost everyone uses with it, and JSON is the most common representation, but REST could in theory use other protocols and formats (XML, HTML, protobuf). SOAP, by contrast, **is** a protocol with a strict XML message format.

---

### Q7. What is the difference between a resource and a representation?

> **Answer:** A **resource** is the concept (order 42). A **representation** is a snapshot of its state in a specific format (JSON, XML, CSV) sent over the wire. The same resource can have several representations, chosen through **content negotiation** (`Accept` header).

```http
GET /api/orders/42
Accept: application/json     -> {"id":42,"status":"Pending"}
Accept: application/xml      -> <order><id>42</id><status>Pending</status></order>
```

---

### Q8. Why is returning 200 OK with `{"success": false}` a bad idea?

> **Answer:** It hides failures from everything that reads HTTP: monitoring shows 100% success, caches may store the error, retry policies (Polly, gateways) never retry, and clients must parse every body to know if it worked. It's a level 0/1 habit. Use the right 4xx/5xx status code with a ProblemDetails body.

---

### Q9. How do you make an ASP.NET Core API stateless?

> **Answer:** Authenticate each request with a token (JWT bearer or a reference token), not in-memory session. Store any per-user data (carts, preferences) in a database or distributed cache like Redis. Don't keep per-user data in static fields or singletons. Use `UseForwardedHeaders` when running behind a proxy, so each instance behaves the same.

---

### Q10. What does the layered system constraint allow in a real deployment?

> **Answer:** It lets you insert **intermediaries** (load balancers, API gateways like Azure API Management or YARP, CDNs, reverse proxies such as Nginx) between client and server without changing the client. They can add TLS termination, caching, rate limiting and authentication. The client only knows the public URL.

---

### Q11. Which Richardson level should a new API aim for?

> **Answer:** **Level 2 by default**: resource-based URIs, correct HTTP verbs and status codes. Add level 3 elements where they pay off: `Location` headers on create, `next`/`prev` links for paging, and action links for state-dependent workflows or public APIs with many unknown clients.

---

### Q12. What is code on demand and is it used in APIs?

> **Answer:** The server sends **executable code** to the client to extend its features, for example JavaScript sent to a browser. It is the only **optional** constraint and is rarely used in data APIs. Web pages that ship JavaScript are the everyday example.

---

Next: [Resource Naming and Endpoint Design](02-Resource-Naming-and-Endpoint-Design.md)

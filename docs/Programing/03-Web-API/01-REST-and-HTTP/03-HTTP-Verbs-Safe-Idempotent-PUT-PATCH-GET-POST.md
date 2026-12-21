# HTTP Verbs, Safe and Idempotent Methods, PUT vs PATCH, GET vs POST

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. HTTP Verbs](#1-http-verbs)
- [2. Safe and Idempotent Methods](#2-safe-and-idempotent-methods)
- [3. PUT vs PATCH](#3-put-vs-patch)
- [4. GET vs POST](#4-get-vs-post)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

A URL like `/api/orders/42` names a **thing** (a resource). The **HTTP verb** (also called the HTTP **method**) says what you want to **do** with that thing: read it, create something, replace it, change part of it, or delete it. Choosing the right verb is what makes an API predictable: clients, browsers, proxies, caches and retry libraries all make decisions based on the verb alone. If you pick the wrong one, caches serve stale data, retries create duplicate orders, and other developers can't guess how your API works.

This note covers:
- **HTTP verbs**: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, and what each one means.
- **Safe and idempotent methods**: the two properties that decide whether a request can change data and whether it can be retried safely.
- **PUT vs PATCH**: full replacement vs partial update, including JSON Patch and JSON Merge Patch.
- **GET vs POST**: the most common interview comparison, and when "search" should use POST.

**Summary to remember:** **GET** reads, **POST** creates (or runs an action), **PUT** replaces, **PATCH** changes part, **DELETE** removes. **Safe** = does not change server data (GET, HEAD, OPTIONS). **Idempotent** = doing it twice leaves the server in the same state as doing it once (safe methods + PUT + DELETE). **POST and PATCH are not guaranteed idempotent**, so be careful when retrying them.

**Before you read this:** [REST Constraints and the Richardson Maturity Model](01-REST-Constraints-and-Richardson-Maturity-Model.md) and [Resource Naming and REST Endpoint Design](02-Resource-Naming-and-Endpoint-Design.md). Basic ASP.NET Core Minimal APIs help; model binding (`[FromBody]`, `[FromQuery]`) is covered in [Model Binding](../../02-DotNet-and-ASP-NET-Core/05-MVC-Routing-and-Binding/03-Model-Binding-FromBody-FromQuery-FromRoute.md).

---

## 1. HTTP Verbs

### 🧭 In a Nutshell

An HTTP request always starts with a **request line**: a verb, a path and the HTTP version.

```http
GET /api/orders/42 HTTP/1.1
Host: shop.example.com
Accept: application/json
```

The verb tells the server the **intent** of the request. The same URL can do different things with different verbs:

| Verb | Meaning in plain words | Typical URL | Has a request body? | Typical success code |
|---|---|---|---|---|
| ⭐ **GET** | Read a resource or a list | `/api/orders`, `/api/orders/42` | No | 200 OK |
| ⭐ **POST** | Create a new resource in a collection, or run an action | `/api/orders` | Yes | 201 Created |
| ⭐ **PUT** | Replace the whole resource with what I send (create it if I choose the ID) | `/api/orders/42` | Yes (full object) | 200 OK or 204 No Content |
| ⭐ **PATCH** | Change only some fields | `/api/orders/42` | Yes (just the changes) | 200 OK or 204 No Content |
| ⭐ **DELETE** | Remove the resource | `/api/orders/42` | Usually no | 204 No Content |
| **HEAD** | Same as GET but return **headers only**, no body | `/api/files/7` | No | 200 OK |
| **OPTIONS** | Ask "what can I do here?" (allowed verbs, CORS preflight) | `/api/orders` | No | 204 No Content |
| TRACE / CONNECT | Debug echo / open a tunnel through a proxy. You almost never use these in APIs. | - | - | - |

**CRUD** (Create, Read, Update, Delete) maps to verbs like this: Create = POST, Read = GET, Update = PUT or PATCH, Delete = DELETE.

### 🎯 Why Do We Need It?

Verbs give everyone a **shared vocabulary**. Once a developer knows the URL of a resource, they can already guess how to read, change and delete it without reading your docs. The rest of the web also relies on the verb:
- **Browsers and caches** cache GET responses but never POST responses by default.
- **Retry libraries** (like Polly or the .NET resilience handlers) retry GET, PUT and DELETE freely but treat POST carefully.
- **CORS** (Cross-Origin Resource Sharing, the browser rule for calling another domain) sends an OPTIONS "preflight" request before non-simple verbs like PUT and DELETE.

Without standard verbs every API invents its own style (`/getOrder`, `/deleteOrderById`, `/updateOrderStatusNow`), and no tool can tell which calls are safe to cache or retry.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a library counter.** The book is the resource; the verb is what you ask the librarian:
- GET: "Can I **look at** book 42?"
- POST: "Please **add this new book** to the collection and give it a number."
- PUT: "**Replace** book 42 with this new edition."
- PATCH: "Just **fix the typo on page 10** of book 42."
- DELETE: "**Remove** book 42 from the shelf."
- HEAD: "Do you **have** book 42, and how big is it?" (without carrying it over)
- OPTIONS: "What am I **allowed** to do with books here?"

**Real project view:** an e-commerce team exposes `/api/orders`. The mobile app uses GET for the order list (cached by the CDN for 30 seconds), POST to place orders, PATCH to change the delivery address, and DELETE to cancel a draft. An early version used `GET /api/orders/42/cancel` to cancel orders. A link-preview bot and a browser "prefetch" feature followed that link and **cancelled real orders**, because everyone assumes GET is harmless. Moving the action to `POST /api/orders/42/cancel` fixed it.

### 💻 Code Examples

**Simplest example: one resource, five verbs, in a Minimal API.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var orders = new Dictionary<int, Order> { [1] = new(1, "Book", 2) };
var nextId = 2;

app.MapGet("/api/orders", () => orders.Values);                          // read list
app.MapGet("/api/orders/{id:int}", (int id) =>                           // read one
    orders.TryGetValue(id, out var o) ? Results.Ok(o) : Results.NotFound());

app.MapPost("/api/orders", (OrderInput input) =>                         // create
{
    var order = new Order(nextId++, input.Product, input.Quantity);
    orders[order.Id] = order;
    return Results.Created($"/api/orders/{order.Id}", order);
});

app.MapPut("/api/orders/{id:int}", (int id, OrderInput input) =>         // replace
{
    if (!orders.ContainsKey(id)) return Results.NotFound();
    orders[id] = new Order(id, input.Product, input.Quantity);
    return Results.NoContent();
});

app.MapDelete("/api/orders/{id:int}", (int id) =>                        // delete
    orders.Remove(id) ? Results.NoContent() : Results.NotFound());

app.Run();

record Order(int Id, string Product, int Quantity);
record OrderInput(string Product, int Quantity);
```

**Calling it with `HttpClient`:**

```csharp
using System.Net.Http.Json;

var http = new HttpClient { BaseAddress = new Uri("http://localhost:5000") };

var created = await http.PostAsJsonAsync("/api/orders", new { Product = "Pen", Quantity = 5 });
Console.WriteLine($"{(int)created.StatusCode} {created.StatusCode}, Location: {created.Headers.Location}");
// Output: 201 Created, Location: /api/orders/2

var order = await http.GetFromJsonAsync<Order>("/api/orders/2");
Console.WriteLine(order);
// Output: Order { Id = 2, Product = Pen, Quantity = 5 }

var put = await http.PutAsJsonAsync("/api/orders/2", new { Product = "Pen", Quantity = 10 });
Console.WriteLine((int)put.StatusCode);
// Output: 204

var del = await http.DeleteAsync("/api/orders/2");
Console.WriteLine((int)del.StatusCode);
// Output: 204

var again = await http.GetAsync("/api/orders/2");
Console.WriteLine((int)again.StatusCode);
// Output: 404

record Order(int Id, string Product, int Quantity);
```

**Fuller example: HEAD and OPTIONS.**

```csharp
// Server: MapGet matches GET only, so list HEAD explicitly. Kestrel sends the headers
// for a HEAD response and drops the body for you.
app.MapMethods("/api/orders/{id:int}", ["GET", "HEAD"], (int id) =>
    orders.TryGetValue(id, out var o) ? Results.Ok(o) : Results.NotFound());

// OPTIONS is usually handled by the CORS middleware; here we map it by hand to show the idea.
app.MapMethods("/api/orders", ["OPTIONS"], (HttpContext ctx) =>
{
    ctx.Response.Headers.Allow = "GET, POST, OPTIONS";
    return Results.NoContent();
});
```

```csharp
// Client
var head = await http.SendAsync(new HttpRequestMessage(HttpMethod.Head, "/api/orders/1"));
Console.WriteLine($"{(int)head.StatusCode}, length: {head.Content.Headers.ContentLength}");
// Output: 200, length: 45          (headers only, no body was downloaded)

var options = await http.SendAsync(new HttpRequestMessage(HttpMethod.Options, "/api/orders"));
Console.WriteLine(string.Join(", ", options.Content.Headers.Allow));
// Output: GET, POST, OPTIONS
```

Step by step:
1. `HttpMethod.Head` sends a HEAD request. The server runs the same handler as GET but sends no body, so you can check "does it exist?" and "how big is it?" cheaply.
2. `HttpMethod.Options` asks which verbs the URL supports. The `Allow` header lists them.
3. Browsers send OPTIONS automatically as a **CORS preflight** before a cross-origin PUT/PATCH/DELETE. CORS details live in [Web Application Security](../../08-Security/02-Web-Application-Security/README.md).

### 📋 Methods Explained

**Server side (Minimal APIs):**

| Method | What it does (plain words) |
|---|---|
| `app.MapGet(pattern, handler)` | Runs the handler for GET requests to that URL. |
| `app.MapPost(pattern, handler)` | Runs the handler for POST requests. |
| `app.MapPut(pattern, handler)` | Runs the handler for PUT requests. |
| `app.MapPatch(pattern, handler)` | Runs the handler for PATCH requests. |
| `app.MapDelete(pattern, handler)` | Runs the handler for DELETE requests. |
| `app.MapMethods(pattern, verbs, handler)` | Same idea for any list of verbs (e.g. OPTIONS, or GET and POST together). |
| `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpPatch]`, `[HttpDelete]` | The same for controller actions. |

**Client side (`HttpClient`):**

| Method | What it does (plain words) |
|---|---|
| `GetAsync(url)` / `GetFromJsonAsync<T>(url)` | Sends GET; the second one also reads the JSON body into `T`. |
| `PostAsJsonAsync(url, obj)` | Sends POST with `obj` serialized as JSON in the body. |
| `PutAsJsonAsync(url, obj)` | Sends PUT with the full object as JSON. |
| `PatchAsync(url, content)` / `PatchAsJsonAsync(url, obj)` | Sends PATCH with the changes. |
| `DeleteAsync(url)` | Sends DELETE. |
| `SendAsync(new HttpRequestMessage(HttpMethod.X, url))` | Sends any verb, including HEAD and OPTIONS, with full control over headers. |

> Creating and reusing `HttpClient` correctly (`IHttpClientFactory`) is covered in [Communication and Clients](../03-Communication-and-Clients/README.md).

### 🏢 Where It's Used in Real Projects

**1. A controller for a product catalogue.** Each action declares its verb, so routing and Swagger docs are generated from it.

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController(IProductStore store) : ControllerBase
{
    [HttpGet("{id:int}")]
    public ActionResult<Product> Get(int id) =>
        store.Find(id) is { } p ? p : NotFound();

    [HttpPost]
    public ActionResult<Product> Create(ProductInput input)
    {
        var p = store.Add(input);
        return CreatedAtAction(nameof(Get), new { id = p.Id }, p);   // 201 + Location header
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id) => store.Remove(id) ? NoContent() : NotFound();
}
```

**2. Checking whether a large file changed before downloading it.** A sync client sends HEAD and compares `Content-Length` or `ETag` (a version tag of the content) before pulling a 500 MB file.

```csharp
var head = await http.SendAsync(new HttpRequestMessage(HttpMethod.Head, "/api/files/backup.zip"));
if (head.Headers.ETag?.Tag != localETag)
    await DownloadAsync("/api/files/backup.zip");     // only download when it changed
```

### 🔑 Key Takeaway

The URL is the **noun**, the verb is the **action**. GET reads, POST creates, PUT replaces, PATCH changes part, DELETE removes. HEAD = GET without body; OPTIONS = "what's allowed?".

**Memory hook:** "**G**et **P**ost **P**ut **P**atch **D**elete" → "**G**ood **P**eople **P**ut **P**eas **D**own" (read, create, replace, change, remove).

---

## 2. Safe and Idempotent Methods

### 🧭 In a Nutshell

These are two **promises** a verb makes to the rest of the web. They are defined in the HTTP standard (RFC 9110).

- ⭐ **Safe**: the request is **read-only**. It must not change anything on the server that the client cares about. (Writing a log line or a hit counter is fine.)
- ⭐ **Idempotent** (pronounced "eye-dem-POH-tent"): sending the same request **once or ten times** leaves the server in the **same final state**. The response may differ, the state does not.

Every safe method is also idempotent (if you change nothing, changing nothing twice is still nothing). Not every idempotent method is safe.

```text
          +---------------------------------------------+
          | Idempotent: PUT, DELETE                     |
          |   +-------------------------------------+   |
          |   | Safe: GET, HEAD, OPTIONS, TRACE     |   |
          |   +-------------------------------------+   |
          +---------------------------------------------+
            Outside both: POST, PATCH (not guaranteed)
```

⭐ **The verb table to memorize:**

| Verb | Safe? | Idempotent? | Cacheable by default? | Why |
|---|---|---|---|---|
| **GET** | ✅ Yes | ✅ Yes | ✅ Yes | Only reads |
| **HEAD** | ✅ Yes | ✅ Yes | ✅ Yes | Only reads headers |
| **OPTIONS** | ✅ Yes | ✅ Yes | ❌ No | Only asks what's allowed |
| **PUT** | ❌ No | ✅ Yes | ❌ No | "Set order 42 to X": the 2nd time it's already X |
| **DELETE** | ❌ No | ✅ Yes | ❌ No | "Remove order 42": after the 1st time it's already gone |
| **POST** | ❌ No | ❌ No | ❌ Rarely | "Add a new order": each call adds another one |
| **PATCH** | ❌ No | ⚠️ Not guaranteed | ❌ No | Depends on the patch: "set qty = 5" is idempotent, "add 1 to qty" is not |

### 🎯 Why Do We Need It?

These two properties let software make **automatic decisions without knowing your business logic**:
- **Safe** lets browsers prefetch links, crawlers follow them, and caches/CDNs store responses, all without risk of changing data.
- **Idempotent** lets clients **retry** after a timeout. Networks fail all the time: the request may have reached the server and only the response got lost. With an idempotent request, the client can just send it again. With POST, a blind retry may create a **second order or a second payment**.

Without these rules, every retry and every cache would be a gamble.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a lift (elevator) and a coffee machine.**

| Action | Property | Why |
|---|---|---|
| Looking at the lift's floor display | **Safe** (and idempotent) | Looking changes nothing. Look 100 times, nothing happens. → **GET** |
| Pressing the "Floor 5" button | **Idempotent**, not safe | It changes something (the lift will go to floor 5), but pressing it 10 times still means "go to floor 5" once. → **PUT / DELETE** |
| Pressing "Make coffee" on a coffee machine | **Neither** | Every press makes **another** cup. Press 3 times, get 3 coffees. → **POST** |
| Telling a friend "turn the volume **to 20**" vs "turn it **up by 5**" | First is idempotent, second is not | Setting a value vs changing it relative to the old value. → this is why **PATCH** may or may not be idempotent |

**Real project view:** a payment API sits behind a load balancer with a 30-second timeout. A client sends `POST /api/payments`, the server charges the card, but the response is lost when the connection drops. The client's retry policy sends the POST again, and the customer is **charged twice**. Two common fixes:
1. Only auto-retry safe or idempotent verbs. The .NET standard resilience handler retries every verb by default; call `DisableForUnsafeHttpMethods()` on its retry options to stop it retrying POST, PATCH and friends.
2. Make POST idempotent with an **idempotency key**: the client sends a unique `Idempotency-Key` header; the server stores the key with the result and returns the stored result for a repeat. Stripe, PayPal and Adyen all work this way.

### 💻 Code Examples

**Simplest example: PUT is idempotent, POST is not.**

```csharp
var stock = new Dictionary<string, int>();
var log = new List<string>();

void Put(string sku, int qty) => stock[sku] = qty;          // "set to"
void Post(string item) => log.Add(item);                    // "add another"

Put("PEN", 10); Put("PEN", 10); Put("PEN", 10);
Post("order"); Post("order"); Post("order");

Console.WriteLine($"PEN = {stock["PEN"]}");                 // Output: PEN = 10   (same as calling once)
Console.WriteLine($"Orders = {log.Count}");                 // Output: Orders = 3 (one per call)
```

**Idempotent does not mean "same response".** DELETE twice:

```csharp
var del1 = await http.DeleteAsync("/api/orders/1");
var del2 = await http.DeleteAsync("/api/orders/1");
Console.WriteLine($"{(int)del1.StatusCode} then {(int)del2.StatusCode}");
// Output: 204 then 404
```

The responses differ, but the **server state** is the same after one call or two: order 1 does not exist. That is all idempotency promises.

**Fuller example: making POST safe to retry with an idempotency key.**

```csharp
using System.Collections.Concurrent;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var processed = new ConcurrentDictionary<string, Payment>();   // in production: Redis or a DB table
var nextId = 1;

app.MapPost("/api/payments", (PaymentInput input,
    [Microsoft.AspNetCore.Mvc.FromHeader(Name = "Idempotency-Key")] string? key) =>
{
    if (string.IsNullOrWhiteSpace(key))
        return Results.BadRequest("Idempotency-Key header is required");

    // GetOrAdd: run the charge only the first time this key is seen
    var payment = processed.GetOrAdd(key, _ =>
    {
        Console.WriteLine($"Charging {input.Amount}...");
        return new Payment(Interlocked.Increment(ref nextId), input.Amount);
    });

    return Results.Created($"/api/payments/{payment.Id}", payment);
});

app.Run();

record PaymentInput(decimal Amount);
record Payment(int Id, decimal Amount);
```

```csharp
// Client: the same key on the original call and on the retry
var key = Guid.NewGuid().ToString();
for (int attempt = 1; attempt <= 2; attempt++)
{
    var req = new HttpRequestMessage(HttpMethod.Post, "/api/payments")
    {
        Content = JsonContent.Create(new { Amount = 49.99m })
    };
    req.Headers.Add("Idempotency-Key", key);
    var res = await http.SendAsync(req);
    Console.WriteLine($"Attempt {attempt}: {(int)res.StatusCode} {res.Headers.Location}");
}
// Server console: Charging 49.99...          (printed once only)
// Output: Attempt 1: 201 /api/payments/2
// Output: Attempt 2: 201 /api/payments/2     (same payment, no double charge)
```

Step by step:
1. The client creates **one** key per logical operation ("pay for basket 17"), not per HTTP attempt.
2. The first request runs the charge and stores the result under the key.
3. The retry finds the key and returns the **stored** result without charging again.
4. In production, store keys in a shared store (Redis/DB) with an expiry (e.g. 24 hours), because the retry may hit a different server. (Note: `GetOrAdd` can run the factory twice under heavy concurrency; a real system uses a DB unique constraint or a lock.)

### 📋 Methods Explained

| Concept / API | What it does (plain words) |
|---|---|
| `HttpMethod.Get.Method` etc. | The verb name as a string ("GET"). Useful for checking a request's verb. |
| `HttpMethods.IsGet(ctx.Request.Method)` | ASP.NET Core helper that checks the verb of the current request (`IsPost`, `IsPut`, `IsDelete`...). |
| `Idempotency-Key` header | A unique ID per operation so the server can spot and ignore duplicates. (An IETF draft standard, widely used.) |
| `AddStandardResilienceHandler()` | Adds retries, timeouts and circuit breaker to an `HttpClient` (package `Microsoft.Extensions.Http.Resilience`). |
| `.DisableForUnsafeHttpMethods()` | Turns retries off for POST, PATCH, PUT, DELETE, CONNECT on that handler, so only safe verbs are auto-retried. |

**State trace: "PATCH quantity" two ways, sent twice each (start: quantity = 2).**

| Request | After 1st call | After 2nd call | Idempotent? |
|---|---|---|---|
| `PATCH {"quantity": 5}` (set to 5) | 5 | 5 | ✅ Yes |
| `PATCH {"op":"increment","by":1}` (add 1) | 3 | 4 | ❌ No |

### 🏢 Where It's Used in Real Projects

**1. Retrying only what is safe to retry.** A service calling a partner API adds resilience but switches off automatic retries for POST.

```csharp
builder.Services.AddHttpClient("partner", c => c.BaseAddress = new Uri("https://partner.example.com"))
    .AddStandardResilienceHandler(o => o.Retry.DisableForUnsafeHttpMethods());
// GET calls are retried on transient errors; POST calls are sent once.
```

**2. Message consumers and webhooks.** Queues and webhooks usually deliver "at least once", so the same event can arrive twice. Handlers are written to be idempotent: "set order 42 status to Paid" (idempotent) instead of "add 1 to paid count" (not).

```csharp
// ✅ idempotent: running it twice gives the same result
await db.Orders.Where(o => o.Id == evt.OrderId)
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Paid));
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does the request change server data?"] -->|"No"| G["GET (or HEAD) - safe, cacheable"]
    A -->|"Yes"| B["Will sending it twice have the same effect as once?"]
    B -->|"Yes, I set the full state"| P["PUT"]
    B -->|"Yes, I remove it"| D["DELETE"]
    B -->|"No, it adds something new or runs an action"| C["POST (add an Idempotency-Key if retries matter)"]
    B -->|"Partial change"| H["PATCH (make it 'set to' style when possible)"]
```

### 🔑 Key Takeaway

**Safe** = read-only (GET, HEAD, OPTIONS). **Idempotent** = repeat it and the server ends up the same (safe ones + PUT + DELETE). POST is neither, PATCH isn't guaranteed. Idempotency is about **server state**, not the response code.

**Memory hook:** "**Looking** is safe, **setting** is idempotent, **adding** is neither." (lift display, lift button, coffee button)

---

## 3. PUT vs PATCH

### 🧭 In a Nutshell

Both update an existing resource, but in different ways:

- ⭐ **PUT** = **replace the whole resource** with the body you send. Any field you leave out is cleared (or set to its default). PUT is idempotent.
- ⭐ **PATCH** = **apply a set of changes** to the resource. Fields you don't mention stay as they are. PATCH is not guaranteed to be idempotent.

There are two standard formats for a PATCH body:

| Format | Content-Type | Body looks like | Notes |
|---|---|---|---|
| ⭐ **JSON Merge Patch** (RFC 7396) | `application/merge-patch+json` | `{ "email": "new@x.com", "phone": null }` | A partial object. Fields present are set; `null` means remove/clear. Simple, most common. Can't set a field to an actual `null` value or change one item in an array. |
| **JSON Patch** (RFC 6902) | `application/json-patch+json` | `[{ "op": "replace", "path": "/email", "value": "new@x.com" }]` | A list of operations: `add`, `remove`, `replace`, `move`, `copy`, `test`. Precise, can edit arrays, `test` gives a safety check. More complex. |

```text
Stored:   { "name": "Asha", "email": "a@x.com", "phone": "555-1234" }

PUT    { "name": "Asha", "email": "new@x.com" }
Result: { "name": "Asha", "email": "new@x.com", "phone": null }        <- phone lost!

PATCH  { "email": "new@x.com" }        (merge patch)
Result: { "name": "Asha", "email": "new@x.com", "phone": "555-1234" }  <- phone kept
```

### 🎯 Why Do We Need It?

PUT gives you a **simple, predictable** update: "this is the whole thing now". That makes it idempotent and easy to reason about, and perfect for forms that edit every field.

PATCH gives you **small, targeted** updates: a mobile app changing only a profile picture sends one field instead of the full 40-field user object. It also reduces **lost updates**: two users editing different fields of the same record don't overwrite each other's changes, which happens easily with PUT.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a printed form.**
- **PUT** = throw away the old form and hand in a **new, fully filled-in form**. Any box you leave blank is now blank.
- **PATCH** = hand in a **sticky note**: "change my phone number to 555-9999". Everything else on the form stays.

**Real project view:** a CRM has a `Customer` with 30 fields. The web admin screen edits all of them and uses PUT. The mobile app only lets users change their address and uses PATCH. Early on, the mobile app used PUT and sent only the address fields: every mobile update **wiped the customer's credit limit and tax ID** because those fields arrived as `null`. Switching to PATCH (merge patch) fixed the data loss.

### 💻 Code Examples

**Simplest example: PUT replaces everything.**

```csharp
var customers = new Dictionary<int, Customer> { [1] = new("Asha", "a@x.com", "555-1234") };

app.MapPut("/api/customers/{id:int}", (int id, Customer input) =>
{
    if (!customers.ContainsKey(id)) return Results.NotFound();
    customers[id] = input;                        // whole object replaced
    return Results.Ok(customers[id]);
});

record Customer(string Name, string Email, string? Phone);
```

```http
PUT /api/customers/1 HTTP/1.1
Content-Type: application/json

{ "name": "Asha", "email": "new@x.com" }
```

```text
// Output: 200 {"name":"Asha","email":"new@x.com","phone":null}
```

**PATCH with JSON Merge Patch (no extra package): only fields present in the body change.**

```csharp
using System.Text.Json.Nodes;

app.MapPatch("/api/customers/{id:int}", async (int id, HttpRequest req) =>
{
    if (!customers.TryGetValue(id, out var c)) return Results.NotFound();

    var patch = await JsonNode.ParseAsync(req.Body) as JsonObject;
    if (patch is null) return Results.BadRequest();

    if (patch.TryGetPropertyValue("name", out var n))  c = c with { Name = n!.GetValue<string>() };
    if (patch.TryGetPropertyValue("email", out var e)) c = c with { Email = e!.GetValue<string>() };
    if (patch.TryGetPropertyValue("phone", out var p)) c = c with { Phone = p?.GetValue<string>() }; // null clears it

    customers[id] = c;
    return Results.Ok(c);
}).Accepts<JsonObject>("application/merge-patch+json");
```

```http
PATCH /api/customers/1 HTTP/1.1
Content-Type: application/merge-patch+json

{ "email": "new@x.com" }
```

```text
// Output: 200 {"name":"Asha","email":"new@x.com","phone":"555-1234"}
```

Step by step:
1. We read the body as a `JsonObject` instead of binding it to `Customer`. That's the key: we need to know which fields were **sent**, not just their values. A bound `Customer` can't tell "phone not sent" from "phone sent as null".
2. `TryGetPropertyValue` is true only for fields in the body, so untouched fields keep their stored values.
3. `"phone": null` is present with a null value, so it clears the phone. That matches the merge-patch rules.

**Fuller example: JSON Patch with `JsonPatchDocument<T>` in a controller.**

```csharp
// Package: Microsoft.AspNetCore.JsonPatch.SystemTextJson (.NET 10+)
// Older apps: Microsoft.AspNetCore.JsonPatch + builder.Services.AddControllers().AddNewtonsoftJson()
using Microsoft.AspNetCore.JsonPatch.SystemTextJson;

[ApiController]
[Route("api/customers")]
public class CustomersController(ICustomerStore store) : ControllerBase
{
    [HttpPatch("{id:int}")]
    [Consumes("application/json-patch+json")]
    public IActionResult Patch(int id, JsonPatchDocument<CustomerDto> patch)
    {
        var dto = store.Get(id);
        if (dto is null) return NotFound();

        patch.ApplyTo(dto, ModelState);                 // run each operation in order
        if (!ModelState.IsValid) return ValidationProblem(ModelState);   // e.g. bad path, failed "test"

        store.Save(id, dto);
        return Ok(dto);
    }
}

public class CustomerDto
{
    public string Name { get; set; } = "";
    public string Email { get; set; } = "";
    public List<string> Tags { get; set; } = [];
}
```

```http
PATCH /api/customers/1 HTTP/1.1
Content-Type: application/json-patch+json

[
  { "op": "test",    "path": "/email",  "value": "a@x.com" },
  { "op": "replace", "path": "/email",  "value": "new@x.com" },
  { "op": "add",     "path": "/tags/-", "value": "vip" }
]
```

```text
// Output: 200 {"name":"Asha","email":"new@x.com","tags":["vip"]}
// If the stored email was not "a@x.com", the "test" op fails and nothing is applied:
// Output: 400 (validation problem: the test operation failed)
```

Step by step:
1. `test` checks the current value first. It works like a mini safety lock: "only change the email if it is still the one I saw".
2. `replace` sets the email.
3. `add` with path `/tags/-` appends to the end of the array (`-` means "after the last item"). Merge patch can't do this; it would replace the whole array.
4. If any operation fails, `ApplyTo` records the error in `ModelState` and you return 400.

### 📋 Methods Explained

| Class / method | What it does (plain words) |
|---|---|
| `app.MapPut` / `[HttpPut]` | Endpoint for full replacement. |
| `app.MapPatch` / `[HttpPatch]` | Endpoint for partial updates. |
| `JsonNode.ParseAsync(stream)` | Reads JSON without a fixed shape, so you can see which fields are present. |
| `JsonObject.TryGetPropertyValue(name, out v)` | True if the field was sent (even if its value is `null`). |
| `JsonPatchDocument<T>` | A typed list of JSON Patch operations bound from the request body. |
| `patch.ApplyTo(obj, ModelState)` | Runs the operations on your object; errors go into `ModelState`. |
| `patch.Replace(x => x.Email, "v")` | Builds a patch in C# (client side or tests). Also `Add`, `Remove`, `Move`, `Copy`, `Test`. |
| `[Consumes("application/json-patch+json")]` | Says which Content-Type the action accepts; other types get 415. |

**JSON Patch operations:**

| `op` | What it does | Example |
|---|---|---|
| `add` | Add a field or insert into an array | `{"op":"add","path":"/tags/0","value":"new"}` |
| `remove` | Remove a field or array item | `{"op":"remove","path":"/phone"}` |
| `replace` | Change an existing value | `{"op":"replace","path":"/email","value":"b@x.com"}` |
| `move` | Move a value from one path to another | `{"op":"move","from":"/a","path":"/b"}` |
| `copy` | Copy a value to another path | `{"op":"copy","from":"/a","path":"/b"}` |
| `test` | Fail the whole patch if the value is not as expected | `{"op":"test","path":"/version","value":3}` |

### 🏢 Where It's Used in Real Projects

**1. Settings toggles in a SPA.** The user flips one switch; the app sends a one-field merge patch.

```csharp
var content = new StringContent("""{ "darkMode": true }""",
    System.Text.Encoding.UTF8, "application/merge-patch+json");
var res = await http.PatchAsync("/api/users/me/settings", content);
Console.WriteLine((int)res.StatusCode);
// Output: 200
```

**2. Idempotent "upsert" with PUT when the client owns the ID.** A device sync job uses PUT with a client-generated ID, so a retried upload doesn't create duplicates.

```csharp
app.MapPut("/api/devices/{deviceId}/readings/{readingId:guid}", (string deviceId, Guid readingId, Reading r) =>
{
    var isNew = store.Upsert(deviceId, readingId, r);
    return isNew ? Results.Created($"/api/devices/{deviceId}/readings/{readingId}", r)  // 201 first time
                 : Results.NoContent();                                                   // 204 on repeat
});
```

### 🤔 Which One Should I Use?

| Situation | Use |
|---|---|
| The client has and sends the **full** resource (edit-all form) | ⭐ **PUT** |
| Client chooses the ID and wants "create or replace" (upsert) | **PUT** |
| Change one or a few fields | ⭐ **PATCH** with **merge patch** |
| Edit items inside arrays, move/copy values, or need a `test` precondition | **PATCH** with **JSON Patch** |
| Change of state that is really an action with side effects ("approve", "ship") | **POST** to an action endpoint, e.g. `POST /orders/42/ship` |
| Avoid two users overwriting each other | Either verb + `If-Match` with an **ETag** (see [HTTP Headers](05-HTTP-Headers-and-Request-Response-Lifecycle.md)) |

### 🔑 Key Takeaway

**PUT = the whole new thing** (missing fields are cleared; idempotent). **PATCH = just the changes** (missing fields are kept; not guaranteed idempotent). Merge patch for simple field updates, JSON Patch for arrays and precise operations.

**Memory hook:** "**PUT** = new **form**, **PATCH** = sticky **note**."

---

## 4. GET vs POST

### 🧭 In a Nutshell

| | ⭐ GET | ⭐ POST |
|---|---|---|
| Purpose | **Read** data | **Send** data to be processed (create, run an action) |
| Where the data goes | In the **URL** (path + query string `?page=2&size=20`) | In the **request body** |
| Safe / idempotent | ✅ Safe, ✅ idempotent | ❌ Neither |
| Cacheable | ✅ Yes, by browsers, proxies, CDNs | ❌ Not by default |
| Bookmarkable / shareable link | ✅ Yes | ❌ No |
| Stays in browser history and server logs | ✅ Yes (so **never put secrets in it**) | Body usually not logged |
| Size limit | URL length is limited in practice (many servers and proxies ~8 KB; Kestrel's default request line limit is 8 KB) | Large bodies allowed (Kestrel default max body 30 MB) |
| Data types | Text only (URL-encoded) | Any: JSON, form data, files, binary |
| Browser "back" / refresh | Re-sent silently | Browser warns "resubmit form?" |

### 🎯 Why Do We Need It?

GET gives you **free speed and shareability**: because it is safe and cacheable, CDNs and browsers can serve it without touching your server, and users can bookmark or share the link. POST gives you a way to **send any amount of any data** and to make changes, with the web treating it carefully (no caching, no silent re-send).

Mixing them up causes real bugs: GET that changes data gets triggered by crawlers and prefetching, and POST used for reads loses caching and makes the API harder to understand.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a restaurant.**
- **GET** is **reading the menu**. Anyone can read it as many times as they want, take a photo of it (cache) and share it (link).
- **POST** is **handing your order slip to the waiter**. The slip can be long and detailed (body), it changes something (food gets cooked), and handing it in twice means two meals.

**Real project view:** a reporting API has a search with 40 filter fields and lists of IDs. As `GET /api/reports?ids=1,2,3,...` the URL grew past 8 KB and the reverse proxy returned **414 URI Too Long**. The team added `POST /api/reports/search` with the filters in a JSON body. They kept the simple `GET /api/reports?from=...&to=...` for common, cacheable queries. (There is also a new **QUERY** HTTP method in IETF draft status: "safe like GET, with a body like POST", but support is not common yet.)

### 💻 Code Examples

**Simplest example: the same data sent two ways.**

```http
GET /api/products?category=books&maxPrice=20 HTTP/1.1
Host: shop.example.com
```

```http
POST /api/products HTTP/1.1
Host: shop.example.com
Content-Type: application/json

{ "name": "C# in Depth", "price": 19.99, "category": "books" }
```

```csharp
// GET: data comes from the query string
app.MapGet("/api/products", (string? category, decimal? maxPrice) =>
    $"Searching {category ?? "all"} under {maxPrice ?? decimal.MaxValue}");
// GET /api/products?category=books&maxPrice=20
// Output: Searching books under 20

// POST: data comes from the JSON body
app.MapPost("/api/products", (ProductInput p) =>
    Results.Created($"/api/products/99", p));
// POST /api/products  { "name": "C# in Depth", "price": 19.99, "category": "books" }
// Output: 201 Created, Location: /api/products/99

record ProductInput(string Name, decimal Price, string Category);
```

**Fuller example: a cacheable GET list plus a POST search for complex filters.**

```csharp
builder.Services.AddOutputCache();
var app = builder.Build();
app.UseOutputCache();

// 1. Simple, common query: GET, cached for 60 seconds per unique query string
app.MapGet("/api/reports", (DateOnly from, DateOnly to, IReportStore store) =>
        store.Find(from, to))
   .CacheOutput(p => p.Expire(TimeSpan.FromSeconds(60)).SetVaryByQuery("from", "to"));

// 2. Complex query: POST with a JSON body. Not cached, but no URL length limit.
app.MapPost("/api/reports/search", (ReportSearch search, IReportStore store) =>
        store.Search(search));

record ReportSearch(int[] CustomerIds, string[] Regions, DateOnly From, DateOnly To);
```

```csharp
// Client
var list = await http.GetFromJsonAsync<Report[]>("/api/reports?from=2026-01-01&to=2026-01-31");
Console.WriteLine(list!.Length);
// Output: 12

var search = new { CustomerIds = Enumerable.Range(1, 2000), Regions = new[] { "EU", "US" },
                   From = "2026-01-01", To = "2026-12-31" };
var res = await http.PostAsJsonAsync("/api/reports/search", search);
Console.WriteLine((int)res.StatusCode);
// Output: 200   (2000 IDs would never fit in a URL)
```

Step by step:
1. The GET endpoint takes parameters from the query string and is cached by **output caching**. Two users asking for the same month get the cached response. (Output caching details: [Response Caching, Output Caching and Compression](../../02-DotNet-and-ASP-NET-Core/07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md).)
2. The POST endpoint binds the JSON body to `ReportSearch`. It's a **read** done with POST only because the input is too big and complex for a URL. Return 200 (not 201), because nothing is created.
3. Naming the URL `/search` makes the intent clear.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `[FromQuery]` / simple handler parameters | Read values from the query string (the default for simple types in GET). |
| `[FromBody]` / complex handler parameters | Read and deserialize the JSON body (the default for complex types in POST/PUT/PATCH). |
| `[FromForm]` | Read HTML form fields or file uploads (`multipart/form-data`). |
| `.CacheOutput(...)` | Cache the response of a GET endpoint on the server. |
| `KestrelServerLimits.MaxRequestBodySize` | Max body size for POST/PUT (default about 30 MB). |
| `KestrelServerLimits.MaxRequestLineSize` | Max size of the request line (verb + URL + version), default 8 KB. Longer URLs get **414 URI Too Long**. |

### 🏢 Where It's Used in Real Projects

**1. Login forms always use POST.** A password in a GET URL ends up in browser history, proxy logs and analytics.

```csharp
app.MapPost("/api/auth/login", (LoginRequest req, IAuthService auth) =>
    auth.TryLogin(req.UserName, req.Password, out var token)
        ? Results.Ok(new { token })
        : Results.Unauthorized());
```

**2. Public product pages use GET so the CDN can cache them.** A shop's `/api/products/123` is cached at the edge for 5 minutes, cutting the load on the origin server by 90% on sale days.

```csharp
app.MapGet("/api/products/{id:int}", (int id, HttpContext ctx, IProductStore store) =>
{
    ctx.Response.Headers.CacheControl = "public, max-age=300";   // CDN and browsers may cache 5 min
    return store.Find(id) is { } p ? Results.Ok(p) : Results.NotFound();
});
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does the request change data?"] -->|"Yes"| P["POST (or PUT/PATCH/DELETE if it fits)"]
    A -->|"No, it only reads"| B["Is the input small and non-secret?"]
    B -->|"Yes"| G["GET with query parameters (cacheable, shareable)"]
    B -->|"No: huge filters, or sensitive data"| S["POST /resource/search (return 200)"]
```

### 🔑 Key Takeaway

**GET = read, data in URL, safe, cacheable, bookmarkable.** **POST = send/create, data in body, not safe, not idempotent, not cached.** Never change data with GET; never put secrets in a URL.

**Memory hook:** "GET is the **menu**, POST is the **order slip**."

---

## Common Mistakes and Gotchas

### HTTP Verbs

- Putting the action in the URL instead of using the verb: `POST /api/deleteOrder?id=42` instead of `DELETE /api/orders/42`.
- Changing data in a GET handler. Crawlers, prefetchers and link previews **will** call it.

```csharp
// ❌ GET that changes data
app.MapGet("/api/orders/{id}/cancel", (int id) => Cancel(id));

// ✅ Action with side effects uses POST
app.MapPost("/api/orders/{id}/cancel", (int id) => Cancel(id));
```

- Returning 200 for every verb. POST that creates should return **201 Created** with a `Location` header; DELETE usually returns **204 No Content**. See [HTTP Status Codes](04-HTTP-Status-Codes.md).
- Sending a body with GET. Its meaning is undefined in the HTTP standard, and many proxies, caches and `HttpClient` handlers drop or reject it.

### Safe and Idempotent Methods

- Thinking "idempotent" means "returns the same response". It means "leaves the **server state** the same". A second DELETE returning 404 is still idempotent.
- Auto-retrying POST after a timeout. This creates duplicates. Retry only idempotent verbs, or add an idempotency key.
- Making PUT non-idempotent by doing relative changes or side effects inside it (e.g. "PUT increments a counter" or "PUT sends an email each time").

```csharp
// ❌ Not idempotent: every PUT adds 1
app.MapPut("/api/carts/{id}/items/{sku}", (int id, string sku) => carts[id][sku]++);

// ✅ Idempotent: PUT sets the quantity the client sends
app.MapPut("/api/carts/{id}/items/{sku}", (int id, string sku, int qty) => carts[id][sku] = qty);
```

### PUT vs PATCH

- Using PUT with only some fields. The missing fields get wiped.
- Binding a merge-patch body to a normal DTO. You can't tell "field not sent" from "field sent as null" (or as `0`/`false`), so you overwrite data by accident. Read it as `JsonObject` or use nullable "was-set" tracking.
- Sending JSON Patch with `Content-Type: application/json`. Use `application/json-patch+json` (or `application/merge-patch+json` for merge patch); a strict server returns **415 Unsupported Media Type**.
- Using `JsonPatchDocument` with System.Text.Json on .NET 9 and earlier. The classic package needs **Newtonsoft.Json** (`AddNewtonsoftJson()`); on .NET 10 use `Microsoft.AspNetCore.JsonPatch.SystemTextJson`.

### GET vs POST

- Putting passwords, tokens or personal data in GET query strings. They end up in logs and history.

```http
❌ GET /api/login?user=asha&password=Secret123
✅ POST /api/auth/login   (credentials in the JSON body, over HTTPS)
```

- Using POST for every read "because it's easier". You lose caching, bookmarking and safe retries.
- Thinking POST is "more secure" than GET. Both are plain text without HTTPS; with HTTPS both are encrypted. The only difference is that URLs are logged and stored in more places.

---

## Try It Yourself

1. **(Easy)** Fill in the table for GET, POST, PUT, PATCH, DELETE, HEAD: Safe? Idempotent? Has a body?
2. **(Easy)** A customer is `{ "name": "Ravi", "email": "r@x.com", "city": "Pune" }`. Write the result after (a) `PUT { "name": "Ravi", "city": "Mumbai" }` and (b) merge-patch `PATCH { "city": "Mumbai" }`.
3. **(Medium)** Write a Minimal API `PUT /api/settings/{key}` that stores a string value. Return **201** the first time a key is created and **204** when it's replaced. Then explain why it is idempotent even though the status code changes.

### Answers

1.

| Verb | Safe? | Idempotent? | Has a body? |
|---|---|---|---|
| GET | ✅ | ✅ | No |
| POST | ❌ | ❌ | Yes |
| PUT | ❌ | ✅ | Yes |
| PATCH | ❌ | ⚠️ Not guaranteed | Yes |
| DELETE | ❌ | ✅ | Usually no |
| HEAD | ✅ | ✅ | No |

2.
   - (a) PUT: `{ "name": "Ravi", "email": null, "city": "Mumbai" }` (email is lost because the whole resource was replaced).
   - (b) PATCH: `{ "name": "Ravi", "email": "r@x.com", "city": "Mumbai" }` (only city changed).

3.
```csharp
var settings = new Dictionary<string, string>();

app.MapPut("/api/settings/{key}", (string key, [FromBody] string value) =>
{
    var existed = settings.ContainsKey(key);
    settings[key] = value;
    return existed ? Results.NoContent()
                   : Results.Created($"/api/settings/{key}", value);
});
// PUT /api/settings/theme  "dark"   -> Output: 201 Created
// PUT /api/settings/theme  "dark"   -> Output: 204 No Content
```

It is idempotent because after one call or many calls, the server holds exactly the same state: `theme = "dark"`. Idempotency is about the state, not the response code.

---

## Interview Questions

### Q1. What are the main HTTP verbs and what is each used for? ⭐

> **Answer:** **GET** reads a resource, **POST** creates a resource in a collection or runs an action, **PUT** replaces a resource completely (or creates it at a known URL), **PATCH** partially updates it, **DELETE** removes it. **HEAD** is GET without the body and **OPTIONS** asks which verbs are allowed (also used for CORS preflight).

| CRUD | Verb | Example |
|---|---|---|
| Create | POST | `POST /api/orders` |
| Read | GET | `GET /api/orders/42` |
| Update (full) | PUT | `PUT /api/orders/42` |
| Update (partial) | PATCH | `PATCH /api/orders/42` |
| Delete | DELETE | `DELETE /api/orders/42` |

---

### Q2. What is a safe method? What is an idempotent method? ⭐

> **Answer:** A **safe** method does not change server state; it is read-only (GET, HEAD, OPTIONS, TRACE). An **idempotent** method can be sent many times with the same effect on the server as sending it once (all safe methods plus PUT and DELETE). All safe methods are idempotent, but PUT and DELETE are idempotent without being safe.

---

### Q3. Is POST idempotent? Is PATCH? ⭐

> **Answer:** **POST is not** idempotent: each call usually creates a new resource. **PATCH is not guaranteed** to be idempotent: a patch like "set quantity to 5" is, but "add 1 to quantity" or a JSON Patch `add` to an array is not. You can make POST safe to retry with an **Idempotency-Key** header.

---

### Q4. DELETE returns 204 the first time and 404 the second time. Is it still idempotent? ⭐

> **Answer:** **Yes.** Idempotency is about the **server state**, not the response. After one or two calls the resource is gone either way. Returning 404 (or 204 again) for the repeat is both acceptable.

---

### Q5. What is the difference between PUT and PATCH? ⭐

> **Answer:** **PUT** replaces the entire resource with the request body; fields that are missing are cleared. It is idempotent. **PATCH** applies only the changes in the body; other fields stay as they are. It is not guaranteed idempotent.

| | PUT | PATCH |
|---|---|---|
| Body | Full resource | Only changes |
| Missing fields | Cleared / defaulted | Kept |
| Idempotent | ✅ Yes | ⚠️ Not guaranteed |
| Content-Type | `application/json` | `application/merge-patch+json` or `application/json-patch+json` |

---

### Q6. What is the difference between JSON Patch and JSON Merge Patch?

> **Answer:** **JSON Merge Patch** (RFC 7396) is a partial JSON object: present fields are set, `null` removes a field. It's simple but can't edit array items or set a value to `null`. **JSON Patch** (RFC 6902) is an array of operations (`add`, `remove`, `replace`, `move`, `copy`, `test`) with JSON Pointer paths. It's more verbose but precise, can edit arrays, and `test` acts as a precondition.

```json
// Merge Patch
{ "email": "new@x.com", "phone": null }

// JSON Patch
[ { "op": "replace", "path": "/email", "value": "new@x.com" },
  { "op": "remove",  "path": "/phone" } ]
```

---

### Q7. What are the differences between GET and POST? ⭐

> **Answer:** GET reads data, sends parameters in the URL, is safe, idempotent, cacheable and bookmarkable, and has practical URL length limits. POST sends data in the body to create or process something, is neither safe nor idempotent, is not cached by default, and can carry large or binary payloads.

---

### Q8. Can a GET request have a body?

> **Answer:** Technically the bytes can be sent, but the HTTP standard says a GET body has **no defined meaning**, and proxies, caches and many clients may drop or reject it. Don't rely on it. For complex reads use `POST /resource/search`, or the proposed **QUERY** method when your stack supports it.

---

### Q9. Is POST more secure than GET?

> **Answer:** Not really. Without HTTPS both are sent as plain text; with HTTPS both are encrypted on the wire. The real difference is that **URLs** (and so GET query strings) are stored in browser history, server logs, proxy logs and referrer headers. So sensitive data belongs in a POST body (or headers), always over HTTPS.

---

### Q10. When would you use PUT to create a resource instead of POST?

> **Answer:** When the **client chooses the ID** (for example a GUID, a username, or a natural key like an ISBN). `PUT /api/books/978-0134494166` creates the book if it doesn't exist (201) and replaces it if it does (200/204). Because it's idempotent, a retried upload won't create duplicates. Use POST when the **server** assigns the ID.

---

### Q11. How do you make a POST request safe to retry?

> **Answer:** Use an **idempotency key**. The client generates a unique key per logical operation and sends it in an `Idempotency-Key` header. The server stores the key with the result in a shared store (Redis or a DB with a unique constraint) and, on a repeat, returns the stored result instead of running the operation again. Keys expire after a time window.

---

### Q12. Why should retry policies treat POST differently from GET?

> **Answer:** A timeout doesn't tell you whether the server processed the request. Retrying an idempotent request (GET, PUT, DELETE) is harmless; retrying a POST may create a duplicate order or double payment. In .NET, `AddStandardResilienceHandler(o => o.Retry.DisableForUnsafeHttpMethods())` disables automatic retries for unsafe methods.

---

### Q13. What is HEAD used for? And OPTIONS?

> **Answer:** **HEAD** returns the same headers as GET but no body, so you can check existence, size (`Content-Length`) or version (`ETag`, `Last-Modified`) without downloading the content. **OPTIONS** returns the allowed methods (`Allow` header) and is sent by browsers as a **CORS preflight** before cross-origin requests that aren't "simple" (e.g. PUT, DELETE, or custom headers).

---

Prev: [Resource Naming and Endpoint Design](02-Resource-Naming-and-Endpoint-Design.md) · Next: [HTTP Status Codes](04-HTTP-Status-Codes.md)

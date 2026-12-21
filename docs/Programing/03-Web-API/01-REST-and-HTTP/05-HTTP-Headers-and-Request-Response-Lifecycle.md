# HTTP Headers and the Request-Response Lifecycle

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. HTTP Message Structure and Header Types](#1-http-message-structure-and-header-types)
- [2. Must-Know Headers](#2-must-know-headers)
- [3. Caching and Conditional Request Headers](#3-caching-and-conditional-request-headers)
- [4. CORS Headers](#4-cors-headers)
- [5. The Request-Response Lifecycle](#5-the-request-response-lifecycle)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The URL and the verb say **what** a client wants (`GET /api/orders/42`). The **headers** say everything else: what format the client can read, who the caller is, whether a cached copy is still good, which websites may call the API, and where a newly created resource lives. Most real API bugs that are not code bugs are header bugs: a missing `Content-Type`, a CORS error in the browser, a cache that serves stale data, or a lost update because nobody checked an `ETag`. You also need to know what happens between "the client sends a request" and "the response arrives", so you can tell whether a slow or failed call is a DNS, network, TLS, proxy or application problem.

This note covers:
- **HTTP message structure**: start line, headers, body, and the three groups of headers (request, response, representation).
- **Must-know headers**: `Content-Type`, `Accept`, `Authorization`, `Location`, `Retry-After` and friends, and how to read and write them in ASP.NET Core and `HttpClient`.
- **Caching and conditional requests**: `Cache-Control`, `ETag`, `If-None-Match` (save bandwidth) and `If-Match` (stop lost updates).
- **CORS headers**: how a browser asks "may this website call your API?".
- **The request-response lifecycle**: DNS → TCP → TLS → request → server pipeline → response.

**Summary to remember:** an HTTP message is **start line + headers + optional body**. Headers are **key-value metadata** that control format (`Content-Type`/`Accept`), identity (`Authorization`), caching (`Cache-Control`/`ETag`), cross-origin access (CORS) and navigation (`Location`). Every call travels **DNS → TCP → TLS → HTTP → proxy → Kestrel → middleware → endpoint** and back.

**Before you read this:** [HTTP verbs, safe and idempotent methods](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md) and [HTTP status codes](04-HTTP-Status-Codes.md). Networking basics (TCP, DNS) are in [11-CS-Fundamentals/04-Networking](../../11-CS-Fundamentals/04-Networking/README.md).

---

## 1. HTTP Message Structure and Header Types

### 🧭 In a Nutshell

Every HTTP message (request or response) has three parts:

```text
┌───────────────────────────────────────────┐
│ Start line   GET /api/orders/42 HTTP/1.1  │  ← request line (or status line in a response)
├───────────────────────────────────────────┤
│ Headers      Host: shop.example.com       │  ← "Name: value" lines, one per line
│              Accept: application/json     │
├───────────────────────────────────────────┤
│ (empty line)                              │  ← marks the end of headers
├───────────────────────────────────────────┤
│ Body         { "qty": 2 }   (optional)    │  ← the payload
└───────────────────────────────────────────┘
```

A **header** is a `Name: value` pair of metadata. Header names are **case-insensitive** (`content-type` = `Content-Type`). Headers fall into three groups:

| Group | Describes | Examples |
|---|---|---|
| ⭐ **Request headers** | The client and what it wants | `Host`, `Accept`, `Authorization`, `User-Agent`, `If-None-Match`, `Origin`, `Cookie` |
| ⭐ **Response headers** | The server and the result | `Location`, `Retry-After`, `ETag`, `Set-Cookie`, `WWW-Authenticate`, `Allow`, `Server` |
| ⭐ **Representation (content) headers** | The body itself | `Content-Type`, `Content-Length`, `Content-Encoding`, `Content-Language` |

A **representation** is the actual bytes sent for a resource (for example the JSON form of order 42). The same resource can have several representations (JSON, XML, gzip-compressed JSON), so representation headers describe **this particular body**.

### 🎯 Why Do We Need It?

Headers let one URL serve many needs without changing the URL or the body format:
- The same `/api/orders/42` can return JSON or XML (`Accept`), compressed or not (`Accept-Encoding`), in English or German (`Accept-Language`).
- Cross-cutting concerns (auth, caching, tracing, rate limits) travel **beside** the data, so your JSON stays clean and every layer (browser, CDN, proxy, server) can read them without parsing the body.

Without headers you would have to put tokens, formats and cache rules into URLs or JSON bodies, and every proxy and cache would need to understand your custom format.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a parcel.**
- The **body** is what's inside the box.
- The **headers** are the **label and stickers** on the outside: address (`Host`), "fragile" (`Cache-Control: no-store`), "contains liquid" (`Content-Type`), "signature required" (`Authorization`). Couriers (proxies, CDNs) read the label; they never open the box.

**Real project view:** an e-commerce API sits behind Azure Front Door (a CDN) and an API gateway. The CDN caches product pages based on `Cache-Control`, the gateway checks `Authorization` and adds an `X-Correlation-ID` header, and Kestrel picks the JSON formatter based on `Accept`. Nobody in that chain touches the body.

What goes wrong if headers are ignored:
- **Wrong format:** the client sends JSON but no `Content-Type: application/json` → ASP.NET Core returns **415 Unsupported Media Type**.
- **Private data cached:** a user's account page is sent without `Cache-Control: private` or `no-store`, and a shared proxy serves it to another user.

### 💻 Code Examples

**Simplest example: a raw request and response.**

```http
GET /api/orders/42 HTTP/1.1
Host: shop.example.com
Accept: application/json
Authorization: Bearer eyJhbGciOi...

HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 41
Cache-Control: private, max-age=60
ETag: "v3"

{"id":42,"status":"Shipped","total":99.5}
```

**Reading and writing headers in ASP.NET Core (Minimal API):**

```csharp
var app = WebApplication.Create(args);

app.MapGet("/echo", (HttpContext ctx) =>
{
    // Read: IHeaderDictionary has typed properties for common headers
    string accept    = ctx.Request.Headers.Accept.ToString();
    string userAgent = ctx.Request.Headers.UserAgent.ToString();
    string custom    = ctx.Request.Headers["X-Correlation-ID"].ToString();   // any header by name

    // Write a response header
    ctx.Response.Headers["X-Server-Region"] = "west-europe";

    return Results.Ok(new { accept, userAgent, custom });
});

app.Run();
// Request:  GET /echo  with  Accept: application/json, X-Correlation-ID: abc-123
// Output:   200 OK, X-Server-Region: west-europe
//           {"accept":"application/json","userAgent":"curl/8.5.0","custom":"abc-123"}
```

**Binding a header straight to a parameter:**

```csharp
app.MapGet("/orders", ([FromHeader(Name = "X-Correlation-ID")] string? correlationId) =>
    Results.Ok($"Correlation: {correlationId ?? "none"}"));
// Request with X-Correlation-ID: abc-123
// Output: 200 OK  "Correlation: abc-123"
```

**Sending headers with `HttpClient`:**

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;

var client = new HttpClient { BaseAddress = new Uri("https://localhost:5001") };
client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json")); // every request

var request = new HttpRequestMessage(HttpMethod.Post, "/api/orders")
{
    Content = JsonContent.Create(new { productId = 7, qty = 2 })   // sets Content-Type: application/json
};
request.Headers.Add("X-Correlation-ID", Guid.NewGuid().ToString()); // this request only

var response = await client.SendAsync(request);
Console.WriteLine(response.Content.Headers.ContentType?.MediaType);
// Output: application/json
```

Step by step:
1. `DefaultRequestHeaders` holds headers sent on **every** request from this client.
2. `request.Headers` holds **request headers** for one request.
3. `request.Content.Headers` holds **representation headers** (`Content-Type`, `Content-Length`). `JsonContent.Create` fills them for you.
4. On the response, `response.Headers` has response headers and `response.Content.Headers` has the body's headers.

### 📋 Methods Explained

**ASP.NET Core (server side):**

| Member | What it does (plain words) |
|---|---|
| `HttpRequest.Headers` (`IHeaderDictionary`) | All incoming headers; read by name or via typed properties. |
| `Headers.Accept`, `.Authorization`, `.UserAgent`, `.IfNoneMatch` ... | Typed shortcuts for common headers (.NET 6+). Return `StringValues`. |
| `Headers["Name"]` | Read or write any header by name; returns empty if missing. |
| `Headers.TryGetValue(name, out var v)` | Check if a header exists without exceptions. |
| `HttpResponse.Headers` | Headers you send back. Set them **before** the body starts. |
| `Response.OnStarting(callback)` | Run code just before headers are sent (last chance to add one). |
| `[FromHeader(Name = "...")]` | Bind a header value to an action/endpoint parameter. |
| `HeaderNames.ContentType` etc. | Constants for header names (no typos). Namespace `Microsoft.Net.Http.Headers`. |

**`HttpClient` (client side):**

| Member | What it does (plain words) |
|---|---|
| `client.DefaultRequestHeaders` | Headers added to every request from this client. |
| `request.Headers` | Request headers for one request. |
| `request.Content.Headers` | Content headers (`Content-Type`, `Content-Length`) for the body. |
| `response.Headers` | Response headers (`Location`, `ETag`, `Retry-After`). |
| `response.Content.Headers` | Headers describing the response body. |
| `Headers.TryAddWithoutValidation(n, v)` | Add a header without .NET's format check (for odd legacy values). |

### 🏢 Where It's Used in Real Projects

**1. Correlation IDs for tracing across microservices.** A middleware reads or creates `X-Correlation-ID` and echoes it in the response, so support can follow one request through many logs.

```csharp
app.Use(async (ctx, next) =>
{
    var id = ctx.Request.Headers["X-Correlation-ID"].FirstOrDefault() ?? Guid.NewGuid().ToString();
    ctx.Response.Headers["X-Correlation-ID"] = id;   // set before the body starts
    using (app.Logger.BeginScope("CorrelationId:{Id}", id))
        await next(ctx);
});
// Output (response header): X-Correlation-ID: 3f2a9c1e-...
```

> Modern systems often use the W3C `traceparent` header instead, which .NET's `Activity` and OpenTelemetry handle automatically.

**2. Security headers on every response** (often set in a gateway or middleware):

```csharp
app.Use(async (ctx, next) =>
{
    ctx.Response.Headers["X-Content-Type-Options"] = "nosniff";   // don't guess content types
    ctx.Response.Headers["Strict-Transport-Security"] = "max-age=31536000"; // HTTPS only (HSTS)
    await next(ctx);
});
```

See [08-Security/02-Web-Application-Security](../../08-Security/02-Web-Application-Security/README.md) for the full list.

### 🔑 Key Takeaway

Message = **start line + headers + blank line + body**. Request headers describe the **caller**, response headers describe the **result**, representation headers describe the **body**.

**Memory hook:** "The headers are the **label on the parcel**; proxies read the label, never the box."

---

## 2. Must-Know Headers

### 🧭 In a Nutshell

| Header | Direction | Meaning | Example |
|---|---|---|---|
| ⭐ `Content-Type` | Both | Format of **this** body | `application/json; charset=utf-8` |
| ⭐ `Accept` | Request | Formats the client **can read**, with preference weights (`q`) | `application/json, text/xml;q=0.5` |
| ⭐ `Authorization` | Request | Credentials, usually a bearer token | `Bearer eyJhbGciOi...` |
| `WWW-Authenticate` | Response (with 401) | Which auth scheme the server expects | `Bearer error="invalid_token"` |
| ⭐ `Location` | Response | URL of the new resource (201) or redirect target (3xx) | `/api/orders/42` |
| `Retry-After` | Response (429, 503) | How long to wait before retrying | `30` (seconds) or an HTTP date |
| `Host` | Request | Which site on this server (required in HTTP/1.1) | `shop.example.com` |
| `Accept-Encoding` / `Content-Encoding` | Req / Resp | Compression the client supports / was used | `gzip, br` / `br` |
| `Accept-Language` | Request | Preferred human language | `de-DE, en;q=0.8` |
| `User-Agent` | Request | Which client software is calling | `MyApp/1.2 (+.NET 9)` |
| `Cookie` / `Set-Cookie` | Req / Resp | Send / store a cookie | `session=abc; HttpOnly; Secure` |
| `Allow` | Response (with 405) | Which verbs the resource supports | `GET, PUT, DELETE` |
| `Vary` | Response | Which request headers change the response (for caches) | `Accept, Accept-Encoding` |
| `X-Forwarded-For` / `X-Forwarded-Proto` | Request (added by proxies) | Original client IP and scheme behind a proxy | `203.0.113.7` / `https` |

**Content negotiation** ⭐ is the process where the client says what it accepts (`Accept`) and the server picks the best format it can produce and states it in `Content-Type`. Details: [02-Building-APIs](../02-Building-APIs/README.md).

### 🎯 Why Do We Need It?

These headers give clients and servers a **shared, standard vocabulary**: any HTTP client knows that `Location` points to the new resource and `Retry-After` says when to come back. That means generic tools (browsers, Polly, API gateways, CDNs) can behave correctly without knowing your API. Without them every API would invent its own fields like `"newUrl"` or `"waitSeconds"` in the JSON, and every client would need custom code.

### 💻 Code Examples

**Simplest example: 201 Created with a `Location` header.**

```csharp
app.MapPost("/api/orders", (OrderDto dto) =>
{
    var id = 42;   // pretend we saved it
    return Results.Created($"/api/orders/{id}", new { id, dto.ProductId, dto.Qty });
});

record OrderDto(int ProductId, int Qty);
// Output: 201 Created, Location: /api/orders/42
//         {"id":42,"productId":7,"qty":2}
```

**Full example: `Accept`, `Authorization` and `Retry-After` together.**

```csharp
using System.Net;
using System.Net.Http.Headers;
using System.Net.Http.Json;

var client = new HttpClient { BaseAddress = new Uri("https://api.example.com") };
client.DefaultRequestHeaders.Accept.ParseAdd("application/json");                 // 1
client.DefaultRequestHeaders.Authorization =
    new AuthenticationHeaderValue("Bearer", "my-test-token");                      // 2

var response = await client.PostAsJsonAsync("/api/orders", new { productId = 7, qty = 2 }); // 3

if (response.StatusCode == HttpStatusCode.Created)
{
    Console.WriteLine($"Created at {response.Headers.Location}");                  // 4
    // Output: Created at /api/orders/42
}
else if (response.StatusCode == HttpStatusCode.TooManyRequests)
{
    TimeSpan wait = response.Headers.RetryAfter?.Delta ?? TimeSpan.FromSeconds(5); // 5
    Console.WriteLine($"Throttled, retry in {wait.TotalSeconds}s");
    // Output: Throttled, retry in 30s
}
```

Step by step:
1. `Accept` tells the server "send me JSON".
2. `Authorization: Bearer ...` carries the access token. The scheme name (`Bearer`) comes first, then the token.
3. `PostAsJsonAsync` serializes the body and sets `Content-Type: application/json; charset=utf-8`.
4. On success the server's `Location` header tells us where the new order lives, so we don't have to build the URL ourselves.
5. On 429, `Retry-After` can be a number of seconds (`Delta`) or a date (`Date`). Respect it instead of retrying instantly.

**Server side: sending `Retry-After` with 429 or 503.**

```csharp
app.MapGet("/api/reports", (HttpResponse res) =>
{
    res.Headers.RetryAfter = "30";
    return Results.StatusCode(StatusCodes.Status503ServiceUnavailable);
});
// Output: 503 Service Unavailable, Retry-After: 30
```

> The built-in rate limiter (`AddRateLimiter`) returns 503 by default. Set `options.RejectionStatusCode = 429` and add `Retry-After` in `OnRejected`.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `Results.Created(uri, value)` / `TypedResults.Created` | Returns 201 with a `Location` header and the body. |
| `Results.CreatedAtRoute(name, values, body)` | 201 where `Location` is built from a named route. |
| `MediaTypeWithQualityHeaderValue` | Typed `Accept` entry, e.g. `application/json;q=0.9`. |
| `AuthenticationHeaderValue(scheme, param)` | Builds `Authorization: <scheme> <param>`. |
| `response.Headers.Location` | The `Location` URL as a `Uri`. |
| `response.Headers.RetryAfter.Delta` / `.Date` | Wait time as seconds or as an absolute date. |
| `Headers.Accept.ParseAdd("...")` | Parse and add a header value from a string. |

**Real-life comparison:** `Accept` is telling a waiter "I can eat vegetarian or fish, vegetarian preferred"; `Content-Type` is the waiter saying "here is the fish".

### 🏢 Where It's Used in Real Projects

**1. Respecting `Retry-After` in a resilient client** (Polly / `Microsoft.Extensions.Http.Resilience` reads it automatically for 429 and 503):

```csharp
builder.Services.AddHttpClient("payments", c => c.BaseAddress = new Uri("https://pay.example.com"))
       .AddStandardResilienceHandler();   // retries honour Retry-After
```

**2. Behind a reverse proxy** (Nginx, Azure App Gateway), Kestrel sees the proxy's IP and `http`. `UseForwardedHeaders` restores the real client IP and scheme from `X-Forwarded-*`, so redirects and `Location` URLs use `https`.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto);
app.UseForwardedHeaders();   // first in the pipeline
// Output: ctx.Connection.RemoteIpAddress = 203.0.113.7 (the real client)
```

### 🔑 Key Takeaway

`Accept` asks, `Content-Type` answers. `Authorization` identifies, `WWW-Authenticate` challenges. `Location` points to what was created; `Retry-After` says when to come back.

**Rule of thumb:** "Every **201** needs a **Location**, every **429/503** should have a **Retry-After**."

---

## 3. Caching and Conditional Request Headers

### 🧭 In a Nutshell

- ⭐ **`Cache-Control`** (response): rules for who may cache a response and for how long.
- ⭐ **`ETag`** (entity tag, response): a version label for a representation, e.g. `"v3"` or a hash of the content.
- ⭐ **`If-None-Match`** (request): "Send the body only if your ETag is **not** this one." Match → **304 Not Modified**, no body.
- ⭐ **`If-Match`** (request): "Apply my update only if your ETag **is still** this one." Mismatch → **412 Precondition Failed**. This is **optimistic concurrency** (detect conflicting edits instead of locking).
- `Last-Modified` / `If-Modified-Since`: the same idea using dates instead of tags (less precise).

| `Cache-Control` directive | Meaning |
|---|---|
| `max-age=60` | Fresh for 60 seconds; reuse without asking the server. |
| `public` | Any cache (CDN, proxy) may store it. |
| `private` | Only the user's own browser may store it. |
| `no-cache` | May store, but **must revalidate** (ask the server with the ETag) before every use. |
| ⭐ `no-store` | Never store it anywhere (tokens, bank pages). |
| `s-maxage=300` | Like `max-age`, but for shared caches only. |

### 🎯 Why Do We Need It?

These headers give you two things for free:
1. **Speed and lower cost:** a client that already has version `"v3"` gets a tiny 304 instead of the whole body again. CDNs can answer without touching your servers at all.
2. **Safe concurrent edits:** two admins open the same product; both save. With `If-Match`, the second save is rejected with 412 instead of silently overwriting the first one (the **lost update** problem).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a library book with an edition number.**
- `If-None-Match: "3rd edition"` → "Only give me the book if there's a newer edition than my 3rd." Librarian: "Still the 3rd, keep yours" (**304**).
- `If-Match: "3rd edition"` → "I'm submitting corrections to the 3rd edition." Librarian: "Too late, the 4th is out, re-read it first" (**412**).

**Real project view:** a mobile app polls `/api/catalog` every minute. With ETags, 95% of polls return 304 with ~200 bytes instead of 500 KB, which saves mobile data and server CPU. An admin portal sends `If-Match` on every `PUT` so two editors can't overwrite each other.

What goes wrong without them: wasted bandwidth and slow apps; silent data loss when two users edit at once.

### 💻 Code Examples

**Simplest example: `Cache-Control` on a response.**

```csharp
app.MapGet("/api/countries", (HttpResponse res) =>
{
    res.Headers.CacheControl = "public, max-age=3600";   // cache for 1 hour anywhere
    return new[] { "DE", "FR", "IN" };
});
// Output: 200 OK, Cache-Control: public, max-age=3600
```

**Full example: ETag with `If-None-Match` (GET) and `If-Match` (PUT).**

```csharp
var products = new Dictionary<int, Product> { [1] = new(1, "Mug", 9.99m, Version: 1) };

app.MapGet("/api/products/{id:int}", (int id, HttpRequest req, HttpResponse res) =>
{
    if (!products.TryGetValue(id, out var p)) return Results.NotFound();

    var etag = $"\"v{p.Version}\"";                               // 1. build the ETag
    if (req.Headers.IfNoneMatch.ToString() == etag)               // 2. client already has it?
        return Results.StatusCode(StatusCodes.Status304NotModified);

    res.Headers.ETag = etag;                                      // 3. send it with the body
    return Results.Ok(p);
});

app.MapPut("/api/products/{id:int}", (int id, Product input, HttpRequest req, HttpResponse res) =>
{
    if (!products.TryGetValue(id, out var current)) return Results.NotFound();

    var ifMatch = req.Headers.IfMatch.ToString();
    if (string.IsNullOrEmpty(ifMatch))
        return Results.StatusCode(StatusCodes.Status428PreconditionRequired); // 4. force clients to send it
    if (ifMatch != $"\"v{current.Version}\"")
        return Results.StatusCode(StatusCodes.Status412PreconditionFailed);   // 5. someone changed it

    var updated = input with { Id = id, Version = current.Version + 1 };      // 6. save + bump version
    products[id] = updated;
    res.Headers.ETag = $"\"v{updated.Version}\"";
    return Results.Ok(updated);
});

record Product(int Id, string Name, decimal Price, int Version);
```

State trace:

| Step | Request | Server version | Response |
|---|---|---|---|
| 1 | `GET /api/products/1` | v1 | 200, `ETag: "v1"`, body |
| 2 | `GET` + `If-None-Match: "v1"` | v1 | **304**, no body |
| 3 | Alice `PUT` + `If-Match: "v1"` | v1 → v2 | 200, `ETag: "v2"` |
| 4 | Bob `PUT` + `If-Match: "v1"` | v2 | **412** Precondition Failed |
| 5 | Bob `GET` again, gets v2, re-applies, `PUT` + `If-Match: "v2"` | v2 → v3 | 200, `ETag: "v3"` |

In a real app the version comes from the database, for example a SQL Server `rowversion` column that EF Core maps as a concurrency token.

**Client side with `HttpClient`:**

```csharp
var first = await client.GetAsync("/api/products/1");
var etag = first.Headers.ETag;                            // "v1"

var again = new HttpRequestMessage(HttpMethod.Get, "/api/products/1");
again.Headers.IfNoneMatch.Add(etag!);
var second = await client.SendAsync(again);
Console.WriteLine((int)second.StatusCode);
// Output: 304
```

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `Response.Headers.CacheControl` | Sets the `Cache-Control` header. |
| `Response.Headers.ETag` | Sets the version tag for this response. |
| `Request.Headers.IfNoneMatch` / `.IfMatch` | Reads the client's conditional ETag. |
| `[ResponseCache(Duration = 60)]` | Attribute that writes `Cache-Control` for an MVC action. |
| `AddOutputCache()` / `.CacheOutput()` | Server-side cache that stores whole responses in memory. |
| `EntityTagHeaderValue` | Typed ETag on the `HttpClient` side (`response.Headers.ETag`). |
| `HttpRequestHeaders.IfNoneMatch.Add(tag)` | Sends a conditional GET. |

Response caching vs output caching is covered in [Response Caching, Output Caching and Compression](../../02-DotNet-and-ASP-NET-Core/07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md).

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["What kind of data is it?"] --> B{"Secret or per-user sensitive?"}
    B -->|"Yes (tokens, bank data)"| C["Cache-Control: no-store"]
    B -->|"No"| D{"Same for all users?"}
    D -->|"No (my profile)"| E["Cache-Control: private, max-age=60 + ETag"]
    D -->|"Yes"| F{"Changes often?"}
    F -->|"Yes (stock levels)"| G["Cache-Control: no-cache + ETag (always revalidate)"]
    F -->|"No (country list)"| H["Cache-Control: public, max-age=3600"]
```

| Goal | Headers |
|---|---|
| Save bandwidth on reads | `ETag` + `If-None-Match` → 304 |
| Prevent lost updates | `ETag` + `If-Match` → 412 |
| Let a CDN serve it | `Cache-Control: public, max-age=...` (+ `Vary` if it depends on headers) |

### 🔑 Key Takeaway

`Cache-Control` says **how long and where** to cache; `ETag` says **which version** you have. `If-None-Match` → 304 (read optimisation), `If-Match` → 412 (write safety).

**Memory hook:** "**None-Match** saves **network**; **Match** protects **modifications**."

---

## 4. CORS Headers

### 🧭 In a Nutshell

**Origin** = scheme + host + port (`https://shop.example.com:443`). Browsers apply the **same-origin policy**: JavaScript on one origin may not read responses from another origin unless that server allows it. **CORS** (Cross-Origin Resource Sharing) is the set of headers a server uses to say "yes, that origin may call me".

| Header | Direction | Meaning |
|---|---|---|
| `Origin` | Request | Where the calling page came from |
| ⭐ `Access-Control-Allow-Origin` | Response | Which origin may read the response (`https://app.example.com` or `*`) |
| `Access-Control-Allow-Methods` | Preflight response | Allowed verbs |
| `Access-Control-Allow-Headers` | Preflight response | Allowed custom request headers |
| `Access-Control-Allow-Credentials` | Response | `true` = cookies/auth may be sent (then origin can't be `*`) |
| `Access-Control-Max-Age` | Preflight response | How long the browser may cache the preflight answer |
| `Access-Control-Expose-Headers` | Response | Which response headers JavaScript may read (e.g. `Location`, `ETag`) |
| `Access-Control-Request-Method` / `-Headers` | Preflight request | What the real request will use |

A ⭐ **preflight** is an automatic `OPTIONS` request the browser sends **before** a "non-simple" request (for example `PUT`, `DELETE`, `Content-Type: application/json`, or an `Authorization` header) to ask permission.

```mermaid
sequenceDiagram
    participant B as Browser (app.example.com)
    participant A as API (api.example.com)
    B->>A: OPTIONS /api/orders (Origin, Access-Control-Request-Method: PUT)
    A-->>B: 204 (Access-Control-Allow-Origin: https://app.example.com, Allow-Methods: PUT)
    B->>A: PUT /api/orders/42 (Origin: https://app.example.com)
    A-->>B: 200 (Access-Control-Allow-Origin: https://app.example.com)
    Note over B: JavaScript may now read the response
```

### 🎯 Why Do We Need It?

CORS lets your React or Angular front end on `app.example.com` safely call your API on `api.example.com`, while a random malicious site still can't read your users' data through their browser. It's an **opt-in relaxation** of a browser security rule.

Important: CORS is enforced **only by browsers**. Postman, curl and server-to-server `HttpClient` calls ignore it. It is **not** authentication. Security details: [08-Security/02-Web-Application-Security](../../08-Security/02-Web-Application-Security/README.md).

### 💻 Code Examples

**Simplest example: allow one front-end origin.**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors(o => o.AddPolicy("spa", p => p
    .WithOrigins("https://app.example.com")
    .AllowAnyHeader()
    .AllowAnyMethod()
    .WithExposedHeaders("Location", "ETag")));     // let JS read these

var app = builder.Build();
app.UseCors("spa");                                // before endpoints, after routing
app.MapGet("/api/orders", () => new[] { 1, 2, 3 });
app.Run();
// Request: GET /api/orders, Origin: https://app.example.com
// Output:  200 OK, Access-Control-Allow-Origin: https://app.example.com
```

**Per-endpoint policy:**

```csharp
app.MapGet("/api/public/prices", () => new[] { 9.99 }).RequireCors("spa");
```

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `AddCors(o => o.AddPolicy(name, ...))` | Registers a named CORS policy. |
| `WithOrigins(...)` | Exact origins allowed (no trailing slash). |
| `AllowAnyOrigin()` | `*`: any site. Fine for truly public data only. |
| `AllowCredentials()` | Allow cookies/auth; can't be combined with `AllowAnyOrigin`. |
| `WithExposedHeaders(...)` | Response headers JavaScript may read. |
| `SetPreflightMaxAge(TimeSpan)` | Cache the preflight result to cut extra `OPTIONS` calls. |
| `UseCors(name)` / `.RequireCors(name)` | Apply a policy globally / per endpoint. |

### 🔑 Key Takeaway

CORS = the **server telling the browser** which other origins may read its responses. It protects users in browsers; it does not protect your API from curl.

**Memory hook:** "CORS is a **browser bouncer**, not a **lock** on your door."

---

## 5. The Request-Response Lifecycle

### 🧭 In a Nutshell

When a client calls `https://shop.example.com/api/orders/42`, this happens:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (browser or HttpClient)
    participant D as DNS resolver
    participant P as Load balancer or reverse proxy
    participant K as Kestrel
    participant M as Middleware pipeline
    participant E as Endpoint (your code)
    C->>D: Where is shop.example.com?
    D-->>C: 203.0.113.10
    C->>P: TCP handshake (SYN, SYN-ACK, ACK)
    C->>P: TLS handshake (certificate, keys)
    C->>P: GET /api/orders/42 + headers
    P->>K: Forward request (adds X-Forwarded-For)
    K->>M: Parse into HttpContext
    M->>M: Exception handler, HTTPS, CORS, auth, routing
    M->>E: Call the matched endpoint
    E-->>M: Result (200 + JSON)
    M-->>K: Response headers + body
    K-->>P: HTTP response
    P-->>C: HTTP response (connection kept open for reuse)
```

| # | Step | What happens | Typical failure |
|---|---|---|---|
| 1 | ⭐ **DNS lookup** | Domain name → IP address (often cached) | `No such host is known` |
| 2 | ⭐ **TCP handshake** | 3 messages to open a reliable connection | Timeout, `Connection refused` |
| 3 | ⭐ **TLS handshake** | Verify certificate, agree on encryption keys (HTTPS) | Certificate errors (`AuthenticationException`) |
| 4 | **Send request** | Request line + headers + body | `413 Payload Too Large` |
| 5 | **Proxy / load balancer** | Terminates TLS or forwards, picks a server | `502 Bad Gateway`, `504 Gateway Timeout` |
| 6 | **Kestrel** | Reads bytes, builds `HttpContext` | `400 Bad Request` (malformed request) |
| 7 | ⭐ **Middleware pipeline** | Exception handling, HTTPS redirect, CORS, auth, routing | `401`, `403`, `404` |
| 8 | **Model binding + endpoint** | JSON → objects, your code runs | `400` (validation), `500` (bug) |
| 9 | **Response** | Status line + headers + body travel back | Client timeout |
| 10 | **Keep-alive** | Connection stays open for the next request | (Socket exhaustion if clients misbehave) |

Deep dives: DNS/TCP in [11-CS-Fundamentals/04-Networking](../../11-CS-Fundamentals/04-Networking/README.md), TLS in [08-Security/02-Web-Application-Security](../../08-Security/02-Web-Application-Security/README.md), Kestrel and proxies in [Hosting Models, Kestrel, IIS and Reverse Proxy](../../02-DotNet-and-ASP-NET-Core/02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md), middleware in [Request Pipeline, Use, Run, Map and Ordering](../../02-DotNet-and-ASP-NET-Core/04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md).

### 🎯 Why Do We Need It?

Knowing the lifecycle gives you a **map for debugging and performance**. When a call is slow or fails, you can ask "which step?" instead of guessing: DNS (wrong host), TCP (firewall), TLS (expired certificate), proxy (502/504), auth middleware (401), or your code (500). It also explains why **reusing connections** matters: steps 1–3 can cost several round trips, and skipping them on later requests is a big speed win.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: ordering at a restaurant by phone.**
1. Look up the number in the phone book (**DNS**).
2. Dial and hear "Hello?" (**TCP handshake**).
3. Confirm it's really the restaurant and agree to talk privately (**TLS**).
4. Place the order (**request**).
5. The receptionist passes it to the right kitchen (**load balancer**).
6. Kitchen checks you're a member, then cooks (**middleware + endpoint**).
7. They read the order back to you (**response**). You stay on the line for the next order (**keep-alive**).

**Real project view:** a team creates `new HttpClient()` for every outgoing call. Each call repeats DNS + TCP + TLS, adding ~100 ms, and old sockets pile up in `TIME_WAIT` until the server runs out of ports (**socket exhaustion**). Switching to `IHttpClientFactory` (pooled, reused connections) removes both problems. See [03-Communication-and-Clients](../03-Communication-and-Clients/README.md).

### 💻 Code Examples

**Simplest example: see where the request went on the server.**

```csharp
app.MapGet("/whoami", (HttpContext ctx) => new
{
    ctx.Request.Protocol,                                   // HTTP/1.1, HTTP/2 or HTTP/3
    ctx.Request.Scheme,                                     // http or https
    Host = ctx.Request.Host.Value,
    RemoteIp = ctx.Connection.RemoteIpAddress?.ToString()
});
// Output: {"protocol":"HTTP/2","scheme":"https","host":"localhost:5001","remoteIp":"::1"}
```

**Full example: a middleware that times each request through the pipeline.**

```csharp
using System.Diagnostics;

var app = WebApplication.Create(args);

app.Use(async (ctx, next) =>                       // 1. runs first on the way in
{
    var sw = Stopwatch.StartNew();
    ctx.Response.OnStarting(() =>                   // 2. just before headers are sent
    {
        ctx.Response.Headers["Server-Timing"] = $"app;dur={sw.Elapsed.TotalMilliseconds:F1}";
        return Task.CompletedTask;
    });
    await next(ctx);                                // 3. rest of the pipeline + endpoint
    app.Logger.LogInformation("{Method} {Path} -> {Status} in {Ms} ms",
        ctx.Request.Method, ctx.Request.Path, ctx.Response.StatusCode, sw.ElapsedMilliseconds); // 4. on the way out
});

app.MapGet("/api/orders/{id:int}", async (int id) =>
{
    await Task.Delay(20);                           // pretend DB call
    return Results.Ok(new { id, status = "Shipped" });
});

app.Run();
// Output (response header): Server-Timing: app;dur=21.4
// Output (log): GET /api/orders/42 -> 200 in 21 ms
```

Step by step:
1. Middleware runs in order on the way **in** (request) and in reverse on the way **out** (response).
2. `OnStarting` is the last moment to add headers. After the first body byte is written, headers are already on the wire.
3. `next(ctx)` passes control to routing and then the endpoint.
4. Code after `next` runs on the way back, when the status code is known.

**Client side: measuring the whole round trip, including DNS/TCP/TLS on the first call.**

```csharp
using System.Diagnostics;

using var client = new HttpClient();               // reuse one instance (or IHttpClientFactory)
for (int i = 1; i <= 2; i++)
{
    var sw = Stopwatch.StartNew();
    var res = await client.GetAsync("https://example.com/");
    Console.WriteLine($"Call {i}: {(int)res.StatusCode} in {sw.ElapsedMilliseconds} ms");
}
// Output (numbers vary):
// Call 1: 200 in 180 ms   ← DNS + TCP + TLS + request
// Call 2: 200 in 35 ms    ← connection reused, only the request
```

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `HttpContext` | One object holding everything about the current request and response. |
| `Request.Protocol` / `.Scheme` / `.Host` | HTTP version, `http`/`https`, and the host name. |
| `Connection.RemoteIpAddress` | Caller's IP (the proxy's IP unless `UseForwardedHeaders` runs). |
| `Response.HasStarted` | `true` once headers are sent; after that you can't change them. |
| `Response.OnStarting(cb)` | Hook that runs just before headers go out. |
| `Response.OnCompleted(cb)` | Hook that runs after the response is fully sent (logging, cleanup). |
| `HttpContext.RequestAborted` | Cancellation token that fires if the client disconnects. |
| `SocketsHttpHandler.PooledConnectionLifetime` | How long `HttpClient` keeps a pooled connection (so DNS changes are picked up). |

### 🏢 Where It's Used in Real Projects

**1. Stopping work when the client gives up.** Pass `RequestAborted` (bound automatically as a `CancellationToken` parameter) to the database call so a closed browser tab doesn't keep a slow query running.

```csharp
app.MapGet("/api/report", async (AppDb db, CancellationToken ct) =>
    await db.Orders.Where(o => o.Year == 2026).ToListAsync(ct));   // cancelled if client disconnects
```

**2. Long-lived `HttpClient` that still respects DNS changes** (blue/green deploys switch IPs behind the same name):

```csharp
var handler = new SocketsHttpHandler { PooledConnectionLifetime = TimeSpan.FromMinutes(5) };
var client = new HttpClient(handler);   // one shared instance; connections recycled every 5 min
```

### 🔑 Key Takeaway

**DNS → TCP → TLS → request → proxy → Kestrel → middleware → endpoint → response → keep-alive.** The first three steps are expensive, so reuse connections.

**Memory hook:** "**D**on't **T**alk **T**oo **R**apidly, **P**lease **K**eep **M**anners **E**veryday" → **D**NS, **T**CP, **T**LS, **R**equest, **P**roxy, **K**estrel, **M**iddleware, **E**ndpoint.

---

## Common Mistakes and Gotchas

### HTTP Message Structure and Header Types

- Putting `Content-Type` on `request.Headers` in `HttpClient`. It is a **content** header and must go on `request.Content.Headers`, otherwise .NET throws `InvalidOperationException: Misused header name`.

```csharp
// ❌ Throws: Misused header name 'Content-Type'
request.Headers.Add("Content-Type", "application/json");

// ✅ Set it on the content (or let JsonContent / StringContent do it)
request.Content = new StringContent(json, Encoding.UTF8, "application/json");
```

- Treating header names as case-sensitive. `content-type` and `Content-Type` are the same header (HTTP/2 and HTTP/3 even send them lowercase).
- Adding a response header after the body has started. It throws `Headers are read-only, response has already started`. Use `OnStarting` or set headers first.
- Inventing new `X-` headers when a standard one exists (`Retry-After`, `ETag`). The `X-` prefix is deprecated by RFC 6648, though `X-Correlation-ID` and `X-Forwarded-For` are still common.

### Must-Know Headers

- Returning 201 without `Location`. Clients then have to guess the new URL. Use `Results.Created(...)`.
- Sending a JSON body without `Content-Type: application/json`. ASP.NET Core returns **415**.
- Writing `Authorization: <token>` without the scheme. It must be `Authorization: Bearer <token>`.
- Reading `RemoteIpAddress` behind a proxy without `UseForwardedHeaders`. You log the proxy's IP for every user.

### Caching and Conditional Request Headers

- Thinking `no-cache` means "don't cache". It means "cache but **revalidate** every time". Use `no-store` for "never store".
- Sending `Cache-Control: public` on per-user data. A shared CDN may serve one user's data to another.
- Using weak, unchanging ETags (for example the resource ID). The ETag must **change whenever the content changes**.
- Accepting `PUT` without `If-Match` on shared, often-edited data. Lost updates happen silently.

### CORS Headers

- Treating CORS as API security. Non-browser clients ignore it; you still need authentication.
- Combining `AllowAnyOrigin()` with `AllowCredentials()`. The browser rejects it (and ASP.NET Core throws). List exact origins instead.
- Origin typos: `https://app.example.com/` (trailing slash) or `http` vs `https` don't match.
- Calling `UseCors` in the wrong place. Put it after `UseRouting` (if used) and **before** `UseAuthentication`/`UseAuthorization`, or preflight requests get 401.

### The Request-Response Lifecycle

- Creating a `new HttpClient()` per request. Each call redoes DNS/TCP/TLS and can exhaust sockets. Reuse one, or use `IHttpClientFactory`.
- Blaming your code for 502/504. These come from the **proxy/gateway**: your app was down, too slow, or unreachable.
- Ignoring `CancellationToken` in endpoints. Work continues after the client has gone away.

---

## Try It Yourself

1. **(Easy)** Write a Minimal API endpoint `POST /api/notes` that returns **201 Created** with a `Location` header pointing to `/api/notes/{id}`. Then call it with `HttpClient` and print the `Location`.
2. **(Medium)** Add an `ETag` to `GET /api/notes/{id}` and return **304** when `If-None-Match` matches. Use the note's `Version` number in the ETag.
3. **(Medium)** Your React app on `http://localhost:3000` gets "blocked by CORS policy" when it calls `https://localhost:5001/api/notes` with a `PUT`. Write the CORS setup that fixes it and explain why a `GET` from Postman worked fine.

### Answers

1.
```csharp
var notes = new Dictionary<int, Note>();
var nextId = 1;

app.MapPost("/api/notes", (Note input) =>
{
    var note = input with { Id = nextId++, Version = 1 };
    notes[note.Id] = note;
    return Results.Created($"/api/notes/{note.Id}", note);
});

record Note(int Id, string Text, int Version);

// Client
var res = await client.PostAsJsonAsync("/api/notes", new { text = "Buy milk" });
Console.WriteLine($"{(int)res.StatusCode} {res.Headers.Location}");
// Output: 201 /api/notes/1
```

2.
```csharp
app.MapGet("/api/notes/{id:int}", (int id, HttpRequest req, HttpResponse res) =>
{
    if (!notes.TryGetValue(id, out var n)) return Results.NotFound();
    var etag = $"\"v{n.Version}\"";
    if (req.Headers.IfNoneMatch.ToString() == etag)
        return Results.StatusCode(StatusCodes.Status304NotModified);
    res.Headers.ETag = etag;
    return Results.Ok(n);
});
// First GET:                       200, ETag: "v1"
// GET with If-None-Match: "v1":    304, no body
```

3.
```csharp
builder.Services.AddCors(o => o.AddPolicy("dev", p => p
    .WithOrigins("http://localhost:3000")   // exact origin: scheme + host + port
    .AllowAnyHeader()
    .AllowAnyMethod()));
// ...
app.UseCors("dev");
```
The `PUT` with a JSON body triggers a **preflight** `OPTIONS` request, and without a CORS policy the API never answers it with `Access-Control-Allow-*` headers, so the browser blocks the call. Postman is not a browser, so it doesn't apply the same-origin policy at all.

---

## Interview Questions

### Q1. What are the parts of an HTTP message? ⭐

> **Answer:** A **start line** (request line `GET /path HTTP/1.1`, or status line `HTTP/1.1 200 OK`), **headers** (`Name: value` lines), an **empty line**, and an optional **body**.

---

### Q2. What is the difference between `Accept` and `Content-Type`? ⭐

> **Answer:** `Accept` is a **request** header that lists the formats the client **can read**. `Content-Type` describes the format of the body **actually being sent**, in either direction. A client posting JSON and wanting JSON back sends both.

| | `Accept` | `Content-Type` |
|---|---|---|
| Sent in | Requests | Requests and responses |
| Meaning | "I can read these" | "This body is in this format" |
| Wrong/missing → | 406 Not Acceptable | 415 Unsupported Media Type |

---

### Q3. What is an ETag and how is it used? ⭐

> **Answer:** An **ETag** is a version identifier for a representation. On reads, the client sends `If-None-Match: <etag>`; if unchanged, the server returns **304 Not Modified** with no body (saves bandwidth). On writes, the client sends `If-Match: <etag>`; if the resource changed meanwhile, the server returns **412 Precondition Failed** (prevents lost updates, i.e. optimistic concurrency).

---

### Q4. What is the difference between `no-cache` and `no-store`? ⭐

> **Answer:** `no-cache` lets caches **store** the response but they must **revalidate** with the server (usually via ETag) before each use. `no-store` forbids storing it **anywhere**. Use `no-store` for sensitive data.

---

### Q5. What is CORS and what is a preflight request? ⭐

> **Answer:** **CORS** is a mechanism where a server uses `Access-Control-Allow-*` headers to tell the **browser** which other origins may read its responses. A **preflight** is an automatic `OPTIONS` request the browser sends before non-simple requests (custom headers, JSON body, `PUT`/`DELETE`) to check permission. CORS is enforced only by browsers, so it is not an authentication mechanism.

---

### Q6. Which header should accompany a 201 Created response, and why?

> **Answer:** **`Location`**, with the URL of the newly created resource, so the client can fetch it without building the URL itself. In ASP.NET Core, `Results.Created(uri, body)` or `CreatedAtAction` / `CreatedAtRoute` set it.

---

### Q7. Walk through what happens when a client calls an ASP.NET Core API over HTTPS. ⭐

> **Answer:**
> 1. **DNS** resolves the host name to an IP.
> 2. **TCP** three-way handshake opens a connection.
> 3. **TLS** handshake verifies the certificate and sets up encryption.
> 4. The client sends the **request** (line, headers, body).
> 5. A **load balancer / reverse proxy** may forward it (adding `X-Forwarded-*`).
> 6. **Kestrel** parses it into an `HttpContext`.
> 7. The **middleware pipeline** runs (exception handling, HTTPS, CORS, auth, routing).
> 8. **Model binding** and your **endpoint** run.
> 9. The **response** flows back through the middleware to the client.
> 10. The connection is **kept alive** for reuse.

---

### Q8. Why does `request.Headers.Add("Content-Type", ...)` throw in `HttpClient`?

> **Answer:** .NET separates **request headers** (`HttpRequestMessage.Headers`) from **content headers** (`HttpContent.Headers`). `Content-Type` describes the body, so it belongs on `request.Content.Headers`. Adding it to request headers throws "Misused header name".

---

### Q9. What does `Retry-After` do and when should a server send it?

> **Answer:** It tells the client how long to wait (seconds or an HTTP date) before retrying. Send it with **429 Too Many Requests** and **503 Service Unavailable** (and sometimes 3xx). Resilience libraries such as Polly and `AddStandardResilienceHandler` honour it.

---

### Q10. Your API logs show every request coming from the same IP. Why?

> **Answer:** The app runs behind a **reverse proxy or load balancer**, so the TCP connection comes from the proxy. The real client IP is in `X-Forwarded-For`. Configure `ForwardedHeadersOptions` and call `app.UseForwardedHeaders()` early in the pipeline (and trust only known proxies).

---

### Q11. What is the `Vary` header for?

> **Answer:** It tells caches which **request headers** change the response, e.g. `Vary: Accept-Encoding, Accept`. Without it, a cache might serve a gzip response to a client that can't decompress it, or XML to a client that asked for JSON.

---

### Q12. When can you no longer modify response headers in ASP.NET Core?

> **Answer:** After the response **has started** (`Response.HasStarted == true`), i.e. once the first byte of the body is written, because headers have already been sent on the wire. Use `Response.OnStarting(...)` to add headers at the last safe moment.

---

### Q13. What is the difference between a 502 and a 504, and where in the lifecycle do they come from?

> **Answer:** Both come from a **proxy or gateway** in front of your app. **502 Bad Gateway**: the proxy got an invalid response or no connection from the app (app crashed, wrong port). **504 Gateway Timeout**: the app didn't answer in time. Your code never returned these itself.

---

Prev: [HTTP Status Codes](04-HTTP-Status-Codes.md) · Next: [HTTP/1.1 vs HTTP/2 vs HTTP/3](06-HTTP-Versions-1-1-2-and-3.md)

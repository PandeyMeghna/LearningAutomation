# HTTP Status Codes

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Status Code Classes 1xx to 5xx](#1-status-code-classes-1xx-to-5xx)
- [2. The Must-Know Status Codes](#2-the-must-know-status-codes)
- [3. Which Status Code to Return for Which Case](#3-which-status-code-to-return-for-which-case)
- [4. ProblemDetails for Error Responses](#4-problemdetails-for-error-responses)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every HTTP response starts with a three-digit **status code** that tells the client, in one number, what happened: it worked, it moved, you made a mistake, or the server broke. Clients, browsers, load balancers, retry libraries and monitoring dashboards all read this number **before** (or instead of) reading the body. If your API returns `200 OK` with `{ "error": "not found" }` inside, every one of those tools is misled: errors don't show on dashboards, retries don't happen when they should, and client developers must parse text to find out what went wrong. Picking the right code is a small effort that makes your API honest and easy to use.

This note covers:
- **The five classes** (1xx to 5xx) and what the first digit means.
- **The must-know codes** you will use every week and get asked about in interviews.
- **Which code to return for which case**, with ASP.NET Core `TypedResults` and controller helpers.
- **ProblemDetails**, the standard JSON shape for error bodies (briefly; the full error-handling pipeline is in another note).

**Summary to remember:** **2xx** = success, **3xx** = go somewhere else, **4xx** = **client's** fault (fix the request), **5xx** = **server's** fault (retry later or fix the server). Learn by heart: 200, 201, 204, 301/302/304, 400, 401, 403, 404, 409, 422, 429, 500, 502, 503, 504.

**Before you read this:** [HTTP Verbs, Safe and Idempotent Methods, PUT vs PATCH, GET vs POST](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md). Exception handling middleware is covered in [Exception Handling and 404 Pages](../../02-DotNet-and-ASP-NET-Core/04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md).

---

## 1. Status Code Classes 1xx to 5xx

### 🧭 In a Nutshell

The status code is in the first line of every response, together with a short text called the **reason phrase**:

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

The **first digit** tells you the class. You can understand a code you've never seen just from that digit.

| Class | Meaning | Whose "fault" / who acts | Examples |
|---|---|---|---|
| **1xx Informational** | "Got it, keep going" (temporary, before the final answer) | Nobody, protocol detail | 100 Continue, 101 Switching Protocols, 103 Early Hints |
| ⭐ **2xx Success** | "It worked" | - | 200 OK, 201 Created, 204 No Content |
| ⭐ **3xx Redirection** | "Look somewhere else" or "use your cached copy" | Client follows the `Location` header | 301, 302, 304, 307, 308 |
| ⭐ **4xx Client Error** | "**You** sent something wrong" | Client must change the request | 400, 401, 403, 404, 409, 422, 429 |
| ⭐ **5xx Server Error** | "**I** (the server) failed" | Server team fixes it; client may retry later | 500, 502, 503, 504 |

```mermaid
flowchart LR
    R["Response code"] --> A{"First digit"}
    A -->|"1"| I["Info: wait for the real answer"]
    A -->|"2"| S["Success: read the body"]
    A -->|"3"| D["Redirect: follow Location or use cache"]
    A -->|"4"| C["Client error: fix the request, don't just retry"]
    A -->|"5"| E["Server error: safe to retry later (idempotent requests)"]
```

### 🎯 Why Do We Need It?

Status codes give every tool a **machine-readable outcome** without understanding your JSON:
- `HttpClient.EnsureSuccessStatusCode()` throws for anything outside 2xx.
- Retry policies retry **5xx and 408/429**, but not 400 or 404 (a bad request stays bad).
- Load balancers take a server out of rotation when health checks return 5xx.
- Monitoring dashboards graph error rates by class: a spike in 5xx pages the on-call engineer; a spike in 4xx points at a broken client release.

Without proper codes, all of this needs custom parsing, and failures stay hidden behind a green "200".

### 🌍 Real-Life Analogy and Real Project View

**Analogy: posting a parcel at the post office.**
- **1xx**: "Hold on, I'm checking your form." (still working)
- **2xx**: "Parcel accepted." (done)
- **3xx**: "That address moved; here's the new one." (go elsewhere)
- **4xx**: "**You** wrote the address wrong / didn't pay postage / aren't allowed to send this." (your mistake)
- **5xx**: "**Our** sorting machine is broken, try again later." (their mistake)

**Real project view:** a team's API returned `200` with `{ "success": false }` for every error. Their Application Insights dashboard showed a 0% failure rate while customers couldn't check out for two hours, because no alert fired. After switching to real codes (`400`, `404`, `500`), failures showed up in the dashboard within a minute and the resilience policy started retrying transient `503`s automatically.

### 💻 Code Examples

**Simplest example: reading the code on the client.**

```csharp
using var http = new HttpClient();
var res = await http.GetAsync("https://httpbin.org/status/404");

Console.WriteLine((int)res.StatusCode);         // Output: 404
Console.WriteLine(res.StatusCode);              // Output: NotFound
Console.WriteLine(res.ReasonPhrase);            // Output: NOT FOUND   (text comes from the server)
Console.WriteLine(res.IsSuccessStatusCode);     // Output: False
```

**Fuller example: branching on the class.**

```csharp
static string Describe(HttpResponseMessage res) => (int)res.StatusCode switch
{
    >= 100 and < 200 => "Informational",
    >= 200 and < 300 => "Success",
    >= 300 and < 400 => $"Redirect to {res.Headers.Location}",
    429 or 408       => "Client should slow down / retry later",
    >= 400 and < 500 => "Client error: fix the request",
    >= 500           => "Server error: retry later if the call is idempotent",
    _                => "Unknown"
};

foreach (var code in new[] { 200, 404, 429, 503 })
{
    var res = await http.GetAsync($"https://httpbin.org/status/{code}");
    Console.WriteLine($"{code}: {Describe(res)}");
}
// Output:
// 200: Success
// 404: Client error: fix the request
// 429: Client should slow down / retry later
// 503: Server error: retry later if the call is idempotent
```

Step by step:
1. `HttpClient` does **not** throw for 4xx/5xx by itself; it returns the response. You decide what to do.
2. `res.StatusCode` is the `HttpStatusCode` enum; cast to `int` to compare ranges.
3. `429` and `408` are 4xx codes that **are** worth retrying (after waiting), so they're checked before the general 4xx case.
4. Note: `HttpClient` follows 3xx redirects automatically by default, so you normally only see a 3xx if you turn that off (`AllowAutoRedirect = false`).

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `HttpResponseMessage.StatusCode` | The status code as an `HttpStatusCode` enum (`HttpStatusCode.NotFound`). |
| `HttpResponseMessage.IsSuccessStatusCode` | `true` for 200 to 299. |
| `HttpResponseMessage.EnsureSuccessStatusCode()` | Throws `HttpRequestException` (with `.StatusCode`) if not 2xx. |
| `HttpResponseMessage.ReasonPhrase` | The short text after the number ("Not Found"). Not used in HTTP/2 and HTTP/3. |
| `StatusCodes.Status404NotFound` | ASP.NET Core constants for every code, so you don't write magic numbers. |
| `HttpContext.Response.StatusCode` | Read or set the code on the server side. |

### 🔑 Key Takeaway

The **first digit** tells the story: 2 = OK, 3 = go elsewhere, 4 = your fault, 5 = my fault. Never hide an error behind a 200.

**Memory hook:** "**2** = **t**hank you, **3** = **t**here (go there), **4** = **f**or you to fix, **5** = **f**ix mine."

---

## 2. The Must-Know Status Codes

### 🧭 In a Nutshell

You don't need all ~60 codes. These cover 99% of real APIs. ⭐ marks the ones interviewers ask about most.

**2xx Success**

| Code | Name | Use it when | Body? |
|---|---|---|---|
| ⭐ **200** | OK | GET returned data; PUT/PATCH returned the updated resource; a POST action returned a result | Yes |
| ⭐ **201** | Created | POST (or PUT) **created** a resource. Add a `Location` header with its URL. | Usually the new resource |
| ⭐ **202** | Accepted | Request accepted for **background** processing, not done yet. Add a `Location` to a status URL. | Optional status info |
| ⭐ **204** | No Content | Success with **nothing to return** (DELETE, PUT/PATCH when you don't echo the resource) | **Must be empty** |
| 206 | Partial Content | Returning part of a file for a `Range` request (video seeking, resumable downloads) | Part of the content |

**3xx Redirection**

| Code | Name | Permanent? | Keeps the method (POST stays POST)? | Use it when |
|---|---|---|---|---|
| ⭐ **301** | Moved Permanently | ✅ | ❌ (browsers may change POST to GET) | Old URL moved forever (SEO-friendly) |
| ⭐ **302** | Found | ❌ | ❌ (may change to GET) | Temporary redirect (classic login redirect) |
| 303 | See Other | ❌ | Always changes to GET | After a form POST, "go GET the result page" |
| ⭐ **304** | Not Modified | - | - | Client's cached copy is still valid (`If-None-Match` / ETag matched). No body. |
| 307 | Temporary Redirect | ❌ | ✅ | Temporary, and the method must not change |
| 308 | Permanent Redirect | ✅ | ✅ | Permanent, and the method must not change (e.g. HTTP to HTTPS for APIs) |

**4xx Client Error**

| Code | Name | Use it when |
|---|---|---|
| ⭐ **400** | Bad Request | Request is malformed or fails validation (bad JSON, missing required field) |
| ⭐ **401** | Unauthorized | **Not authenticated**: no token, expired token, bad token. ("Who are you?") Send a `WWW-Authenticate` header. |
| ⭐ **403** | Forbidden | **Authenticated but not allowed**. ("I know who you are, and you can't do this.") |
| ⭐ **404** | Not Found | Resource doesn't exist (or you hide that it exists) |
| 405 | Method Not Allowed | URL exists but not for this verb (e.g. DELETE on a read-only resource). Send an `Allow` header. |
| 406 | Not Acceptable | Server can't produce the format in the `Accept` header (client wants XML, you only do JSON) |
| 408 | Request Timeout | Client took too long to send the request |
| ⭐ **409** | Conflict | Request conflicts with current state (duplicate email, editing an already-shipped order) |
| 410 | Gone | Resource existed but was deliberately and permanently removed |
| 412 | Precondition Failed | `If-Match` ETag didn't match: someone else changed it first (optimistic concurrency) |
| 413 | Content Too Large | Body is bigger than the server allows |
| 415 | Unsupported Media Type | Server doesn't accept the request's `Content-Type` (sent XML to a JSON-only API) |
| ⭐ **422** | Unprocessable Content | JSON is well-formed but breaks **business rules** (end date before start date) |
| ⭐ **429** | Too Many Requests | Rate limit hit. Send a `Retry-After` header. |

**5xx Server Error**

| Code | Name | Use it when |
|---|---|---|
| ⭐ **500** | Internal Server Error | Unhandled exception, a bug. The generic "something broke on our side". |
| 501 | Not Implemented | Server doesn't support the feature/method at all |
| ⭐ **502** | Bad Gateway | A gateway/proxy got an **invalid response** from the server behind it (app crashed, returned garbage) |
| ⭐ **503** | Service Unavailable | Server is **temporarily** overloaded or in maintenance. Send `Retry-After`. |
| ⭐ **504** | Gateway Timeout | A gateway/proxy **waited too long** for the server behind it |

### 🎯 Why Do We Need It?

These codes give your API a **precise vocabulary for outcomes**. A client that gets `409` knows to show "this email is already registered"; one that gets `401` knows to refresh the token; one that gets `429` knows to back off; one that gets `503` knows to retry later. Each code removes a guessing game and a pile of custom error parsing.

### 🌍 Real-Life Analogy and Real Project View

**Analogy for the confusing pairs:**
- **401 vs 403**: at an office building, **401** is the guard saying "show me your ID badge" (you haven't proven who you are). **403** is "I see your badge, but you're not allowed on the 10th floor".
- **400 vs 422**: **400** is a form filled in with gibberish or in the wrong language. **422** is a neat, readable form that asks for something impossible ("deliver on 30 February").
- **502 vs 504**: you call a shop's receptionist (the gateway) to ask the warehouse (the server). **502**: the warehouse picked up and spoke nonsense. **504**: the warehouse never picked up.
- **301 vs 302**: a shop that **moved** for good (update your address book) vs a sign "**temporarily** at the shop next door".

**Real project view:** a mobile app treated every non-200 as "no internet". When tokens expired the API returned 401, but the app showed "check your connection" instead of sending the user to log in. Handling `401` → refresh token, `403` → "no permission" screen, and `5xx` → "try again later" fixed most of the support tickets.

### 💻 Code Examples

**Simplest example: returning common codes from Minimal APIs with `TypedResults`.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var users = new Dictionary<int, User> { [1] = new(1, "asha@x.com") };

app.MapGet("/api/users/{id:int}", Results<Ok<User>, NotFound> (int id) =>
    users.TryGetValue(id, out var u) ? TypedResults.Ok(u) : TypedResults.NotFound());
// GET /api/users/1  -> Output: 200 {"id":1,"email":"asha@x.com"}
// GET /api/users/9  -> Output: 404

app.MapPost("/api/users", Results<Created<User>, Conflict<string>> (UserInput input) =>
{
    if (users.Values.Any(u => u.Email == input.Email))
        return TypedResults.Conflict("Email already registered");
    var user = new User(users.Count + 1, input.Email);
    users[user.Id] = user;
    return TypedResults.Created($"/api/users/{user.Id}", user);
});
// POST /api/users {"email":"new@x.com"}   -> Output: 201, Location: /api/users/2
// POST /api/users {"email":"asha@x.com"}  -> Output: 409 "Email already registered"

app.MapDelete("/api/users/{id:int}", Results<NoContent, NotFound> (int id) =>
    users.Remove(id) ? TypedResults.NoContent() : TypedResults.NotFound());
// DELETE /api/users/2 -> Output: 204

app.Run();

record User(int Id, string Email);
record UserInput(string Email);
```

`Results<Ok<User>, NotFound>` is a **union return type**: it lists every result the endpoint can produce, so the compiler checks you return one of them and OpenAPI/Swagger documents both codes automatically.

**Fuller example: 202 Accepted for long-running work, and 304 with ETags.**

```csharp
var jobs = new ConcurrentDictionary<Guid, string>();

// 1. Start a long report: don't make the client wait 2 minutes.
app.MapPost("/api/reports", () =>
{
    var id = Guid.NewGuid();
    jobs[id] = "Running";
    _ = Task.Run(async () => { await Task.Delay(5000); jobs[id] = "Done"; });  // demo only
    return TypedResults.Accepted($"/api/reports/{id}/status", new { id, status = "Running" });
});
// Output: 202 Accepted, Location: /api/reports/7f3c.../status

app.MapGet("/api/reports/{id:guid}/status", (Guid id) =>
    jobs.TryGetValue(id, out var s) ? Results.Ok(new { id, status = s }) : Results.NotFound());
// Output (after 5 s): 200 {"id":"7f3c...","status":"Done"}

// 2. Conditional GET: 304 when the client's cached version is still current.
app.MapGet("/api/catalog", (HttpContext ctx) =>
{
    const string etag = "\"v42\"";                         // version of the current catalog
    if (ctx.Request.Headers.IfNoneMatch == etag)
        return Results.StatusCode(StatusCodes.Status304NotModified);   // no body sent
    ctx.Response.Headers.ETag = etag;
    return Results.Ok(new[] { "Book", "Pen" });
});
// 1st GET                         -> Output: 200 ["Book","Pen"], ETag: "v42"
// GET with If-None-Match: "v42"   -> Output: 304 (empty body, client uses its cache)
```

Step by step:
1. **202**: the POST only *starts* the work and returns at once with a status URL. The client polls that URL (or gets a webhook). This avoids gateway timeouts (504) on slow jobs.
2. **304**: the server tags each version of the data with an **ETag**. The client sends it back in `If-None-Match`; if it still matches, the server sends a tiny 304 instead of the full body. ETags are covered more in [HTTP Headers](05-HTTP-Headers-and-Request-Response-Lifecycle.md).

### 📋 Methods Explained

**Minimal APIs (`TypedResults` / `Results`):**

| Method | Status code it returns |
|---|---|
| `TypedResults.Ok(value)` | 200 with a body |
| `TypedResults.Created(uri, value)` | 201 + `Location` header |
| `TypedResults.CreatedAtRoute(value, routeName, routeValues)` | 201 + `Location` built from a named route |
| `TypedResults.Accepted(uri, value)` | 202 + `Location` |
| `TypedResults.NoContent()` | 204, empty body |
| `TypedResults.Redirect(url, permanent, preserveMethod)` | 302 / 301 / 307 / 308 depending on the flags |
| `TypedResults.BadRequest(error)` | 400 |
| `TypedResults.Unauthorized()` | 401 |
| `TypedResults.Forbid()` | 403 (asks the auth handler to "forbid"; needs authentication set up) |
| `TypedResults.NotFound()` | 404 |
| `TypedResults.Conflict(error)` | 409 |
| `TypedResults.UnprocessableEntity(error)` | 422 |
| `TypedResults.ValidationProblem(errors)` | 400 with a `ValidationProblemDetails` body |
| `TypedResults.Problem(detail, statusCode: ...)` | Any code with a `ProblemDetails` body (default 500) |
| `TypedResults.StatusCode(code)` | Any code, no body |

> **`TypedResults` vs `Results`**: both produce the same responses. `TypedResults` returns concrete types (`Ok<T>`, `NotFound`), so they work with `Results<...>` union types and give better OpenAPI docs and easier unit tests. Prefer `TypedResults`.

**Controllers (`ControllerBase`):**

| Method | Status code |
|---|---|
| `Ok(value)` | 200 |
| `CreatedAtAction(actionName, routeValues, value)` | 201 + `Location` pointing to another action |
| `Accepted(...)` | 202 |
| `NoContent()` | 204 |
| `BadRequest(...)` / `ValidationProblem(ModelState)` | 400 |
| `Unauthorized()` / `Forbid()` | 401 / 403 |
| `NotFound()` | 404 |
| `Conflict(...)` | 409 |
| `UnprocessableEntity(...)` | 422 |
| `StatusCode(code, value)` / `Problem(...)` | Any code |

### 🏢 Where It's Used in Real Projects

**1. Rate limiting returns 429 with `Retry-After`.** ASP.NET Core's built-in rate limiter (.NET 7+) rejects with 503 by default, so set it to 429.

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddFixedWindowLimiter("per-client", w => { w.PermitLimit = 100; w.Window = TimeSpan.FromMinutes(1); });
    o.OnRejected = (ctx, _) =>
    {
        ctx.HttpContext.Response.Headers.RetryAfter = "60";
        return ValueTask.CompletedTask;
    };
});
app.UseRateLimiter();
app.MapGet("/api/search", () => "results").RequireRateLimiting("per-client");
// 101st call within a minute -> Output: 429 Too Many Requests, Retry-After: 60
```

**2. Optimistic concurrency with 412.** Two admins edit the same product. The second save sends an old ETag in `If-Match` and gets 412, so it doesn't silently overwrite the first admin's change.

```csharp
app.MapPut("/api/products/{id:int}", (int id, Product input, HttpContext ctx, IProductStore store) =>
{
    var current = store.Find(id);
    if (current is null) return Results.NotFound();
    if (ctx.Request.Headers.IfMatch != $"\"{current.Version}\"")
        return Results.StatusCode(StatusCodes.Status412PreconditionFailed);  // someone changed it first
    store.Save(id, input);
    return Results.NoContent();
});
```

### 🔑 Key Takeaway

Know the core set: **200 / 201 / 202 / 204**, **301 / 302 / 304 / 307 / 308**, **400 / 401 / 403 / 404 / 409 / 422 / 429**, **500 / 502 / 503 / 504**. The tricky pairs are 401 vs 403, 400 vs 422, 502 vs 504 and 301 vs 308.

**Memory hook:** "**401** = **who** are you? **403** = I know you, **no**." · "**502** = **bad** answer, **504** = **no** answer."

---

## 3. Which Status Code to Return for Which Case

### 🧭 In a Nutshell

This section maps **real situations** to the right code. Use it as a decision guide when writing an endpoint.

| Situation | ⭐ Return | Notes |
|---|---|---|
| GET one item, found | **200** + item | |
| GET one item, doesn't exist | **404** | |
| GET a list, no items match | **200** + `[]` | An empty list is still a successful answer, **not** 404 |
| POST created a resource | **201** + `Location` + resource | |
| POST started a long job | **202** + status URL | |
| POST ran an action with a result (e.g. `/calculate`) | **200** | Nothing was created |
| PUT/PATCH updated, return the new state | **200** + resource | |
| PUT/PATCH updated, nothing to return | **204** | |
| PUT created a new resource at the client's URL | **201** | |
| DELETE succeeded | **204** | |
| DELETE an item that's already gone | **204** or **404** | Both are fine; be consistent |
| Malformed JSON, wrong types, missing required field | **400** | Use `ValidationProblem` |
| Valid JSON but breaks a business rule | **422** (or 400) | Pick one convention for the whole API |
| No token / bad or expired token | **401** | |
| Valid token, missing role or permission | **403** | |
| User asks for another tenant's data | **404** (or 403) | 404 hides that the resource exists |
| Duplicate (email exists), invalid state change | **409** | |
| ETag in `If-Match` is out of date | **412** | |
| Wrong `Content-Type` sent | **415** | |
| Rate limit exceeded | **429** + `Retry-After` | |
| Unhandled exception | **500** | Never show the stack trace in production |
| Downstream service failed, timed out, or you're in maintenance | **503** (or 502/504 from a gateway) | |

### 🎯 Why Do We Need It?

A consistent mapping gives client developers a **contract** they can code against once: one handler for 401, one for 409, one for 5xx. Inconsistent APIs ("this endpoint returns 404 for missing users, that one returns 200 with null") force clients to special-case every endpoint and cause bugs when they guess wrong.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel front desk.**
- "Here's your key" → **200**. "Your room is booked, here's the booking number" → **201**.
- "We'll call you when the room is ready" → **202**.
- "We have no rooms with sea view" (empty search) → **200** with an empty list, not "this hotel doesn't exist".
- "Show me your ID first" → **401**. "Your booking doesn't include the spa" → **403**.
- "That room is already booked by someone else" → **409**.

**Real project view:** a search endpoint returned **404** when no results matched. The front-end's global error handler showed a red "Page not found" banner every time a user's filter had no matches. Returning `200` with `[]` fixed it. On the other side, a "get order by ID" endpoint returned `200` with `null`, and a client crashed with a `NullReferenceException` instead of showing "order not found".

### 💻 Code Examples

**Simplest example: empty list vs missing item.**

```csharp
var products = new List<Product> { new(1, "Book", "books") };

app.MapGet("/api/products", (string? category) =>
    TypedResults.Ok(products.Where(p => category is null || p.Category == category)));
// GET /api/products?category=toys  -> Output: 200 []        (empty, but successful)

app.MapGet("/api/products/{id:int}", Results<Ok<Product>, NotFound> (int id) =>
    products.FirstOrDefault(p => p.Id == id) is { } p ? TypedResults.Ok(p) : TypedResults.NotFound());
// GET /api/products/99             -> Output: 404

record Product(int Id, string Name, string Category);
```

**Fuller example: one endpoint, several honest outcomes (controller version).**

```csharp
[ApiController]
[Route("api/orders")]
[Authorize]
public class OrdersController(IOrderService orders) : ControllerBase
{
    [HttpPost("{id:int}/ship")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status403Forbidden)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public async Task<IActionResult> Ship(int id)
    {
        if (!User.IsInRole("Warehouse"))
            return Forbid();                                             // 403: logged in, wrong role

        var order = await orders.FindAsync(id);
        if (order is null)
            return NotFound();                                           // 404

        if (order.Status != OrderStatus.Paid)
            return Conflict(new { error = $"Order is {order.Status}, only Paid orders can ship" }); // 409

        var shipment = await orders.ShipAsync(order);
        return Ok(shipment);                                             // 200: action with a result
    }
}
// No token                    -> Output: 401   ([Authorize] handles it before the action runs)
// Customer token              -> Output: 403
// Unknown id                  -> Output: 404
// Order still "Pending"       -> Output: 409 {"error":"Order is Pending, only Paid orders can ship"}
// Paid order, warehouse user  -> Output: 200 {"trackingNo":"TRK123"}
```

Step by step:
1. `[Authorize]` runs **before** the action: no token or bad token → **401** automatically.
2. The role check gives **403**: we know who you are, you just can't ship orders.
3. Missing order → **404**.
4. Wrong state → **409** Conflict, with a message the UI can show.
5. Success returns **200** because "ship" is an action that returns a shipment, not a new resource at a new URL. (If you modelled shipments as a resource, `POST /api/orders/42/shipments` returning **201** would also be correct.)
6. `[ProducesResponseType]` documents every possible code in Swagger. API docs are covered in [Building APIs](../02-Building-APIs/README.md).

### 📋 Methods Explained

| Attribute / API | What it does (plain words) |
|---|---|
| `[ProducesResponseType(code)]` | Documents a possible response code for Swagger/OpenAPI (controllers). |
| `.Produces(code)` / `.ProducesProblem(code)` | Same for Minimal APIs (only needed when not using `TypedResults` union types). |
| `[Authorize]` / `.RequireAuthorization()` | Returns 401 (not logged in) or 403 (policy failed) before your code runs. |
| `[ApiController]` | Returns 400 with `ValidationProblemDetails` automatically when model validation fails. |

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Did the request succeed?"] -->|"Yes"| B{"What happened?"}
    B -->|"Created something"| C201["201 Created + Location"]
    B -->|"Started background work"| C202["202 Accepted"]
    B -->|"Nothing to return"| C204["204 No Content"]
    B -->|"Returning data"| C200["200 OK"]
    A -->|"No, client's fault"| D{"Why?"}
    D -->|"Bad syntax / invalid fields"| C400["400 Bad Request"]
    D -->|"Not logged in"| C401["401 Unauthorized"]
    D -->|"Logged in, not allowed"| C403["403 Forbidden"]
    D -->|"Doesn't exist"| C404["404 Not Found"]
    D -->|"Clashes with current state"| C409["409 Conflict"]
    D -->|"Business rule broken"| C422["422 Unprocessable Content"]
    D -->|"Too many calls"| C429["429 Too Many Requests"]
    A -->|"No, server's fault"| E{"Why?"}
    E -->|"Bug / exception"| C500["500 Internal Server Error"]
    E -->|"Overloaded / dependency down"| C503["503 Service Unavailable"]
```

**400 vs 422 convention:** both are widely used for validation errors. ASP.NET Core's `[ApiController]` returns **400** for model validation. A common, clear convention is: **400** for "the request shape is wrong" (bad JSON, missing/invalid fields), **422** for "the shape is fine but the business rules say no". Whatever you choose, document it and use it everywhere.

### 🔑 Key Takeaway

Empty list = **200 []**, missing item = **404**. Created = **201** + `Location`. Nothing to return = **204**. Not logged in = **401**, not allowed = **403**. State clash = **409**. Be **consistent** across the whole API.

**Rule of thumb:** "Could the client fix it by changing the request? → 4xx. Could only we fix it? → 5xx."

---

## 4. ProblemDetails for Error Responses

### 🧭 In a Nutshell

**ProblemDetails** is a standard JSON format for error bodies, defined in **RFC 9457** (it replaced RFC 7807). Its media type is `application/problem+json`. Instead of every API inventing its own error shape, all errors look like this:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "Order 42 was not found.",
  "instance": "/api/orders/42",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

| Field | Meaning |
|---|---|
| `type` | A URI that identifies the **kind** of error (can link to docs) |
| `title` | Short, human-readable summary of the error kind |
| `status` | The HTTP status code (repeated in the body for convenience) |
| `detail` | Explanation of **this** occurrence |
| `instance` | The URL/request that caused it |
| extensions (e.g. `traceId`, `errors`) | Any extra fields you add |

For validation, ASP.NET Core uses **`ValidationProblemDetails`**, which adds an `errors` dictionary (field name → list of messages).

### 🎯 Why Do We Need It?

ProblemDetails gives clients **one error parser for every endpoint and every service**: they always know where the message, the code and the trace ID are. The `traceId` lets support teams find the exact request in the logs. It removes the mess of `{ "error": ... }` here, `{ "message": ... }` there, and HTML error pages from the proxy somewhere else.

### 💻 Code Examples

**Simplest example: turn on ProblemDetails for all errors.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();      // use ProblemDetails for error responses

var app = builder.Build();
app.UseExceptionHandler();                 // unhandled exceptions -> 500 ProblemDetails
app.UseStatusCodePages();                  // empty 4xx/5xx responses -> ProblemDetails body

app.MapGet("/api/orders/{id:int}", (int id) =>
    id == 42 ? TypedResults.Ok(new { id }) : Results.NotFound());

app.MapGet("/api/boom", () => { throw new InvalidOperationException("DB down"); });

app.Run();
// GET /api/orders/7 -> Output: 404 {"type":"https://tools.ietf.org/html/rfc9110#section-15.5.5","title":"Not Found","status":404,"traceId":"00-..."}
// GET /api/boom     -> Output: 500 {"type":"https://tools.ietf.org/html/rfc9110#section-15.6.1","title":"An error occurred while processing your request.","status":500,"traceId":"00-..."}
```

**Returning a specific problem from an endpoint:**

```csharp
app.MapPost("/api/transfers", (TransferInput t) =>
{
    if (t.Amount <= 0)
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["amount"] = ["Amount must be greater than zero."]
        });

    if (t.Amount > 10_000)
        return Results.Problem(
            title: "Transfer limit exceeded",
            detail: "Single transfers are limited to 10,000.",
            statusCode: StatusCodes.Status422UnprocessableEntity,
            type: "https://api.example.com/errors/transfer-limit");

    return Results.Ok();
});
// amount = 0      -> Output: 400 {"title":"One or more validation errors occurred.","status":400,"errors":{"amount":["Amount must be greater than zero."]}}
// amount = 50000  -> Output: 422 {"type":"https://api.example.com/errors/transfer-limit","title":"Transfer limit exceeded","status":422,"detail":"Single transfers are limited to 10,000."}

record TransferInput(decimal Amount);
```

Step by step:
1. `AddProblemDetails()` registers `IProblemDetailsService`, which writes the standard JSON shape.
2. `UseExceptionHandler()` catches unhandled exceptions and writes a 500 ProblemDetails **without the stack trace**.
3. `UseStatusCodePages()` fills in a ProblemDetails body when an endpoint returns a bare 4xx/5xx (like `Results.NotFound()`).
4. `Results.ValidationProblem` and `Results.Problem` let you return specific, documented errors.

> The full setup (custom `IExceptionHandler`, mapping exception types to codes, dev exception page) is in [Exception Handling and 404 Pages](../../02-DotNet-and-ASP-NET-Core/04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md). This note only shows the shape.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `builder.Services.AddProblemDetails()` | Makes the app write error bodies as ProblemDetails. Can customize with `CustomizeProblemDetails`. |
| `app.UseExceptionHandler()` | Turns unhandled exceptions into a 500 ProblemDetails response. |
| `app.UseStatusCodePages()` | Adds a ProblemDetails body to empty error responses. |
| `Results.Problem(...)` / `TypedResults.Problem(...)` | Returns a ProblemDetails with the code and text you choose. |
| `Results.ValidationProblem(errors)` | Returns 400 with an `errors` dictionary. |
| `ControllerBase.Problem(...)` / `ValidationProblem(ModelState)` | The controller versions. |
| `ProblemDetails` / `ValidationProblemDetails` | The C# classes for the JSON shape; you can also read them on the client. |

**Reading it on the client:**

```csharp
var res = await http.PostAsJsonAsync("/api/transfers", new { Amount = 50000 });
if (!res.IsSuccessStatusCode)
{
    var problem = await res.Content.ReadFromJsonAsync<Microsoft.AspNetCore.Mvc.ProblemDetails>();
    Console.WriteLine($"{problem!.Status}: {problem.Title} - {problem.Detail}");
}
// Output: 422: Transfer limit exceeded - Single transfers are limited to 10,000.
```

### 🏢 Where It's Used in Real Projects

**Adding a trace ID and service name to every error** so support can find the request in centralized logs.

```csharp
builder.Services.AddProblemDetails(o => o.CustomizeProblemDetails = ctx =>
{
    ctx.ProblemDetails.Instance = $"{ctx.HttpContext.Request.Method} {ctx.HttpContext.Request.Path}";
    ctx.ProblemDetails.Extensions["service"] = "orders-api";
    ctx.ProblemDetails.Extensions["traceId"] = System.Diagnostics.Activity.Current?.Id
                                               ?? ctx.HttpContext.TraceIdentifier;
});
// Output: 404 {"title":"Not Found","status":404,"instance":"GET /api/orders/7","service":"orders-api","traceId":"00-..."}
```

### 🔑 Key Takeaway

Use **ProblemDetails** (RFC 9457, `application/problem+json`) for every error: `type`, `title`, `status`, `detail`, `instance`, plus a `traceId`. In ASP.NET Core: `AddProblemDetails()` + `UseExceptionHandler()` + `UseStatusCodePages()`.

**Memory hook:** "Right **code** in the status line, right **shape** in the body."

---

## Common Mistakes and Gotchas

### Status Code Classes 1xx to 5xx

- Returning **200 for errors** with `{ "success": false }`. Monitoring, retries and `EnsureSuccessStatusCode()` all think it worked.

```csharp
// ❌ Hides the error from every tool
return Results.Ok(new { success = false, error = "Not found" });

// ✅ Honest code; body explains the details
return TypedResults.NotFound();
```

- Returning **500 for client mistakes** (bad input causing an exception). Validate input and return 400, or your error dashboards fill with noise and clients retry requests that will never succeed.
- Assuming `HttpClient` throws on 404 or 500. It doesn't; check `IsSuccessStatusCode` or call `EnsureSuccessStatusCode()`.

### The Must-Know Status Codes

- Mixing up **401 and 403**. 401 = not authenticated (who are you?), 403 = authenticated but not allowed.
- Returning **201 without a `Location` header**. Clients then can't find the new resource.
- Sending a **body with 204 or 304**. They must be empty; some clients break or hang.
- Using **301/302 for API redirects of POST/PUT**. Clients may switch the method to GET. Use **307/308** to keep the method.

### Which Status Code to Return for Which Case

- Returning **404 for an empty search result**. An empty list is success: `200 []`.
- Returning **200 with `null`** for a missing item. Return 404.

```csharp
// ❌ Client gets 200 and a null body
app.MapGet("/api/users/{id}", (int id) => users.GetValueOrDefault(id));

// ✅
app.MapGet("/api/users/{id}", Results<Ok<User>, NotFound> (int id) =>
    users.TryGetValue(id, out var u) ? TypedResults.Ok(u) : TypedResults.NotFound());
```

- Being **inconsistent**: 400 for validation on one endpoint and 422 on another. Pick a convention and document it.
- Leaving ASP.NET Core's rate limiter on its default **503**. Rate limiting is **429**.

### ProblemDetails for Error Responses

- Showing **stack traces or SQL errors** in `detail` in production. They leak internals to attackers. Log them; return a generic message plus a `traceId`.
- Calling `AddProblemDetails()` but forgetting `UseExceptionHandler()` / `UseStatusCodePages()`, then wondering why errors still have empty or HTML bodies.
- Returning ProblemDetails with `Content-Type: application/json` instead of `application/problem+json` when writing it by hand. Use `Results.Problem(...)`, which sets it correctly.

---

## Try It Yourself

1. **(Easy)** Give the right status code for each case: (a) GET a user that doesn't exist, (b) POST creates an invoice, (c) DELETE succeeds, (d) valid token but user is not an admin, (e) expired token, (f) the payment service you call is down.
2. **(Easy)** Write a Minimal API `GET /api/books/{isbn}` that returns 200 with the book or 404, using `TypedResults` and a `Results<...>` union type.
3. **(Medium)** Write `POST /api/accounts` that returns **400** (ValidationProblem) if `email` is empty, **409** (Problem) if the email already exists, and **201** with a `Location` header otherwise. Turn on `AddProblemDetails()` so all errors use the standard shape.

### Answers

1. (a) **404**, (b) **201** + `Location`, (c) **204**, (d) **403**, (e) **401**, (f) **503** (or **502**/**504** if you are a gateway reporting a bad/slow upstream).

2.
```csharp
var books = new Dictionary<string, Book> { ["978-0134494166"] = new("978-0134494166", "Clean Architecture") };

app.MapGet("/api/books/{isbn}", Results<Ok<Book>, NotFound> (string isbn) =>
    books.TryGetValue(isbn, out var b) ? TypedResults.Ok(b) : TypedResults.NotFound());
// GET /api/books/978-0134494166  -> Output: 200 {"isbn":"978-0134494166","title":"Clean Architecture"}
// GET /api/books/123             -> Output: 404

record Book(string Isbn, string Title);
```

3.
```csharp
builder.Services.AddProblemDetails();
var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();

var accounts = new Dictionary<string, Account>(StringComparer.OrdinalIgnoreCase);

app.MapPost("/api/accounts", (AccountInput input) =>
{
    if (string.IsNullOrWhiteSpace(input.Email))
        return Results.ValidationProblem(new Dictionary<string, string[]>
            { ["email"] = ["Email is required."] });

    if (accounts.ContainsKey(input.Email))
        return Results.Problem(title: "Email already registered",
                               statusCode: StatusCodes.Status409Conflict);

    var acc = new Account(Guid.NewGuid(), input.Email);
    accounts[acc.Email] = acc;
    return Results.Created($"/api/accounts/{acc.Id}", acc);
});
// {"email":""}          -> Output: 400 {"title":"One or more validation errors occurred.","errors":{"email":["Email is required."]}}
// {"email":"a@x.com"}   -> Output: 201, Location: /api/accounts/3fa8...
// {"email":"a@x.com"}   -> Output: 409 {"title":"Email already registered","status":409}

record AccountInput(string Email);
record Account(Guid Id, string Email);
```

---

## Interview Questions

### Q1. What do the five classes of HTTP status codes mean? ⭐

> **Answer:** **1xx** informational (interim, keep going), **2xx** success, **3xx** redirection (go elsewhere or use cache), **4xx** client error (the request is wrong), **5xx** server error (the server failed to handle a valid request).

---

### Q2. What is the difference between 401 and 403? ⭐

> **Answer:** **401 Unauthorized** means the client is **not authenticated**: no credentials, or invalid/expired ones. The server should send `WWW-Authenticate` and the client should log in or refresh its token. **403 Forbidden** means the client **is authenticated but not allowed** to do this; logging in again won't help.

| | 401 | 403 |
|---|---|---|
| Question it answers | "Who are you?" | "I know you; you can't." |
| Fix | Authenticate / refresh token | Get the right role/permission |
| ASP.NET Core | `Unauthorized()` / auth challenge | `Forbid()` / failed policy |

---

### Q3. What is the difference between 200, 201 and 204? ⭐

> **Answer:** **200 OK** is success with a body. **201 Created** means a new resource was created; include a `Location` header with its URL (and usually the resource). **204 No Content** is success with an intentionally **empty** body, typical for DELETE or an update that returns nothing.

---

### Q4. When do you return 400 vs 422? ⭐

> **Answer:** **400 Bad Request** when the request is malformed or fails basic validation: invalid JSON, wrong types, missing required fields. **422 Unprocessable Content** when the request is well-formed but breaks business rules (e.g. end date before start date). Many APIs use 400 for both (ASP.NET Core's `[ApiController]` does); the key is to choose one convention and be consistent.

---

### Q5. What is the difference between 500, 502, 503 and 504? ⭐

> **Answer:** **500**: the server itself hit an unexpected error (bug, unhandled exception). **502 Bad Gateway**: a proxy/gateway got an invalid response from the upstream server. **503 Service Unavailable**: the server is temporarily overloaded or in maintenance (send `Retry-After`). **504 Gateway Timeout**: a proxy/gateway didn't get a response from upstream in time.

| Code | Who reports it | What happened |
|---|---|---|
| 500 | The app | It crashed handling the request |
| 502 | A gateway (Nginx, YARP, Azure App Gateway) | Upstream gave a broken response or closed the connection |
| 503 | The app or a gateway | Temporarily unable to serve |
| 504 | A gateway | Upstream was too slow |

---

### Q6. What is the difference between 301, 302, 307 and 308?

> **Answer:** **301** and **308** are **permanent** redirects; **302** and **307** are **temporary**. **307 and 308 guarantee the method and body are kept** (a POST stays a POST), while with 301 and 302 clients may change POST to GET. For APIs, prefer 307/308. **303 See Other** always switches to GET (used after a form POST).

---

### Q7. What does 304 Not Modified mean and how is it triggered? ⭐

> **Answer:** It tells the client "your cached copy is still current; use it". The client sends a **conditional request** with `If-None-Match: "<etag>"` (or `If-Modified-Since`). If the resource's ETag still matches, the server returns 304 with **no body**, saving bandwidth and time.

```http
GET /api/catalog HTTP/1.1
If-None-Match: "v42"

HTTP/1.1 304 Not Modified
ETag: "v42"
```

---

### Q8. Should a search that finds nothing return 404? ⭐

> **Answer:** **No.** The collection exists and the query ran successfully; it just has no matches. Return **200 with an empty array** `[]`. Use 404 only when a specific resource (like `/orders/42`) or the URL itself does not exist.

---

### Q9. When would you return 202 Accepted?

> **Answer:** When the request is accepted but processed **asynchronously** (report generation, video encoding, bulk import). Return 202 immediately with a `Location` header pointing to a status endpoint; the client polls it (or receives a webhook) until the job finishes. This avoids long-held connections and gateway timeouts.

---

### Q10. What is 409 Conflict used for? How is it different from 412?

> **Answer:** **409** means the request conflicts with the **current state** of the resource: a duplicate unique value, or an invalid state transition (cancelling an already-shipped order). **412 Precondition Failed** is specifically when a **conditional header** like `If-Match` doesn't match, which is the standard way to implement optimistic concurrency over HTTP.

---

### Q11. What is 429 and what should the client do? ⭐

> **Answer:** **429 Too Many Requests** means the client hit a rate limit. The server should send a `Retry-After` header (seconds or a date). The client should wait that long, or use exponential backoff, before retrying. In ASP.NET Core set `RateLimiterOptions.RejectionStatusCode = 429` (the default is 503).

---

### Q12. What is ProblemDetails? ⭐

> **Answer:** A standard JSON format for HTTP API errors (**RFC 9457**, formerly RFC 7807), with media type `application/problem+json` and fields `type`, `title`, `status`, `detail`, `instance`, plus custom extensions such as `traceId` or `errors`. In ASP.NET Core enable it with `AddProblemDetails()`, `UseExceptionHandler()` and `UseStatusCodePages()`, and return it with `Results.Problem(...)` or `ValidationProblem(...)`.

---

### Q13. Which status codes is it safe to retry automatically?

> **Answer:** Generally **408**, **429** (after `Retry-After`), **500**, **502**, **503** and **504**, and only for **idempotent** requests (GET, PUT, DELETE) unless you use an idempotency key. Don't retry other **4xx** codes like 400, 401, 403, 404 or 409: the same request will fail the same way.

---

### Q14. Should you return 403 or 404 when a user requests another tenant's resource?

> **Answer:** Often **404**. Returning 403 confirms the resource **exists**, which leaks information (an attacker can enumerate valid IDs). Returning 404 treats "not yours" the same as "doesn't exist". Use 403 when the user can know the resource exists but lacks permission (e.g. a read-only user trying to edit a shared document).

---

Prev: [HTTP Verbs, Safe and Idempotent Methods, PUT vs PATCH, GET vs POST](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md) · Next: [HTTP Headers and the Request-Response Lifecycle](05-HTTP-Headers-and-Request-Response-Lifecycle.md)

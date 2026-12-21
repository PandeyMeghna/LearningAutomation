# Response Caching, Output Caching and Compression

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Response Caching](#1-response-caching)
- [2. Output Caching](#2-output-caching)
- [3. Response Caching vs Output Caching](#3-response-caching-vs-output-caching)
- [4. Response Compression](#4-response-compression)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The previous notes cached **data** inside your code. Sometimes it is even better to cache the **whole HTTP response**: if the home page or `/api/products?page=1` looks the same for everyone for the next 30 seconds, why run the controller, the database query and the JSON serializer again? ASP.NET Core has two features for this: the older **response caching** (built on HTTP `Cache-Control` headers, so browsers and proxies can cache too) and the newer **output caching** (.NET 7+, a server-side cache that **you** control fully). Once a response is ready, you can also make it **smaller** before it goes over the network with **response compression** (gzip or Brotli). Together these are some of the cheapest performance wins in a web app.

This note covers:
- **Response caching**: `[ResponseCache]`, `Cache-Control` headers, and the response caching middleware.
- **Output caching**: `AddOutputCache`, policies, vary-by rules, tags and eviction, Redis store.
- **Response caching vs output caching**: the differences interviewers ask about and which to pick.
- **Response compression**: gzip and Brotli, HTTPS concerns, and when to let the web server do it instead.

**Summary to remember:** **Response caching** follows HTTP rules and the client can bypass it; it mainly **sets headers** so browsers/CDNs cache. **Output caching** is a **server-side** cache you configure in code; clients can't bypass it, and you can evict entries by tag. **Compression** shrinks text responses (JSON, HTML) by 70–90%, at some CPU cost.

**Before you read this:** the request pipeline and middleware ordering ([04-Middleware-and-Filters/01](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md)), controllers and minimal APIs ([05-MVC-Routing-and-Binding/01](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md)), and [In-Memory Caching with IMemoryCache](01-In-Memory-Caching-IMemoryCache.md).

---

## 1. Response Caching

### 🧭 In a Nutshell

- **HTTP caching** is a standard: the server sends a **`Cache-Control`** response header (e.g. `Cache-Control: public,max-age=60`) telling **browsers, proxies and CDNs** how long they may reuse the response.
- ⭐ In ASP.NET Core, the **`[ResponseCache]`** attribute **sets those headers** for an MVC action or Razor page.
- The optional **response caching middleware** (`AddResponseCaching` + `UseResponseCaching`) adds a **server-side** cache that also follows these HTTP rules.
- Because it follows HTTP rules, a client sending `Cache-Control: no-cache` makes the middleware **skip** the cache. That is the main weakness.

```mermaid
flowchart LR
    B["Browser"] -->|"GET /products"| CDN["CDN or proxy cache"]
    CDN -->|"miss"| MW["Response caching middleware"]
    MW -->|"miss"| C["Controller runs"]
    C -->|"Cache-Control: public,max-age=60"| MW
    MW --> CDN --> B
```

### 🎯 Why Do We Need It?

It gives you **caching outside your server for free**: when the browser or a CDN reuses a response, the request never even reaches you. That saves bandwidth, server CPU and user waiting time. Setting correct headers is also how you **stop** caching of sensitive pages (`no-store`).

Without proper cache headers, browsers download the same unchanged content over and over, CDNs can't help you, and private pages might be cached by mistake.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a "best before" label on a printed leaflet.** The server prints the leaflet (response) with a label "valid for 60 seconds" (`max-age=60`). Anyone holding a copy (browser, CDN) can show it again without asking the printer. But a customer can say "I want a freshly printed one" (`no-cache`), and the shop has to obey.

**Real project view:** a public news site marks article pages `public,max-age=300` so Azure Front Door or Cloudflare serves them from the edge. Account pages are marked `[ResponseCache(NoStore = true, Location = ResponseCacheLocation.None)]` so nobody caches them.

What goes wrong if done the other way:
- **Marking a personalized page `public`:** a CDN may serve user A's account page to user B. That is a data leak.
- **Relying on the middleware for server-side caching:** any client (or browser "hard refresh") sending `no-cache` skips it, so you can't count on it protecting the database.

### 💻 Code Examples

**Simplest example: just set headers.**

```csharp
public class ProductsController : Controller
{
    [ResponseCache(Duration = 60, Location = ResponseCacheLocation.Any)]
    public IActionResult Index() => View(_repo.GetAll());
}
// Response header: Cache-Control: public,max-age=60
```

**Fuller version: middleware, vary-by query and cache profiles.**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddResponseCaching();                                    // 1. server-side store
builder.Services.AddControllers(o =>
{
    o.CacheProfiles.Add("Default60", new CacheProfile { Duration = 60 }); // 2. reusable settings
    o.CacheProfiles.Add("Never", new CacheProfile { Location = ResponseCacheLocation.None, NoStore = true });
});

var app = builder.Build();
app.UseCors();                       // CORS must run before response caching
app.UseResponseCaching();            // 3. middleware placed before endpoints
app.MapControllers();
app.Run();

[ApiController, Route("api/products")]
public class ProductsApiController : ControllerBase
{
    [HttpGet]
    [ResponseCache(CacheProfileName = "Default60", VaryByQueryKeys = ["page"])]  // 4. one entry per page
    public IActionResult List(int page = 1) =>
        Ok(new { page, generatedAt = DateTime.Now.ToString("HH:mm:ss") });

    [HttpGet("me")]
    [ResponseCache(CacheProfileName = "Never")]                                  // 5. never cache
    public IActionResult Me() => Ok(new { user = User.Identity?.Name });
}
// GET /api/products?page=1 at 10:00:00 -> {"page":1,"generatedAt":"10:00:00"}
// GET /api/products?page=1 at 10:00:20 -> {"page":1,"generatedAt":"10:00:00"}  (cached)
// GET /api/products?page=2 at 10:00:20 -> {"page":2,"generatedAt":"10:00:20"}  (different key)
```

Step by step:
1. `AddResponseCaching` registers the in-memory store used by the middleware.
2. Cache profiles keep durations in one place instead of repeating numbers on every action.
3. `UseResponseCaching` stores responses that have cacheable headers and serves them on later requests.
4. `VaryByQueryKeys` makes `page=1` and `page=2` separate entries. It **requires** the middleware.
5. `NoStore` + `Location.None` emits `Cache-Control: no-store,no-cache` so nobody caches it.

**When the middleware will NOT cache** (it follows HTTP rules):
- The request is not `GET` or `HEAD`, or the status is not `200`.
- The request has an `Authorization` header, or the response sets a cookie (`Set-Cookie`).
- The response is not marked `public`, or the request says `Cache-Control: no-cache` / `no-store`.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `[ResponseCache(Duration = n)]` | Sets `Cache-Control: max-age=n`. |
| `Location = Any / Client / None` | `public` (anyone may cache), `private` (only the browser), or `no-cache`. |
| `NoStore = true` | Sets `no-store`: nobody may store the response. Used for sensitive data. |
| `VaryByHeader = "Accept-Language"` | Adds a `Vary` header: separate cached copies per header value. |
| `VaryByQueryKeys = ["page"]` | Separate server-side copies per query value (middleware only). |
| `CacheProfileName = "x"` | Use settings from a named profile in `MvcOptions.CacheProfiles`. |
| `AddResponseCaching(o => ...)` | Registers the middleware's store. Options: `SizeLimit` (100 MB), `MaximumBodySize` (64 MB). |
| `UseResponseCaching()` | Adds the middleware to the pipeline. |

### 🏢 Where It's Used in Real Projects

**1. Letting the CDN cache public pages** while keeping private pages private:

```csharp
[ResponseCache(Duration = 300, Location = ResponseCacheLocation.Any)]     // public,max-age=300
public IActionResult Article(string slug) => View(_articles.Get(slug));

[Authorize, ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
public IActionResult Account() => View();
```

**2. Setting headers in minimal APIs** (there is no `[ResponseCache]` filter for them):

```csharp
app.MapGet("/countries", (HttpContext ctx) =>
{
    ctx.Response.GetTypedHeaders().CacheControl = new() { Public = true, MaxAge = TimeSpan.FromHours(1) };
    return Results.Ok(new[] { "IN", "US", "DE" });
});
```

### 🔑 Key Takeaway

Response caching = HTTP `Cache-Control` headers (+ an optional middleware that obeys them). Great for browsers and CDNs, weak as a server-side cache because clients can bypass it.

**Memory hook:** "**Response** caching **respects** the client's wishes."

---

## 2. Output Caching

### 🧭 In a Nutshell

- ⭐ **Output caching** (.NET 7+) is a **server-side** cache of whole HTTP responses, configured in your code, not driven by HTTP headers.
- Register it with `AddOutputCache()`, add `UseOutputCache()` to the pipeline, and mark endpoints with `.CacheOutput()` (minimal APIs) or `[OutputCache]` (controllers).
- You decide everything with **policies**: how long (`Expire`), which variations (`SetVaryByQuery`, `SetVaryByHeader`, `SetVaryByRouteValue`), and **tags** for eviction.
- ⭐ You can **evict on demand**: `IOutputCacheStore.EvictByTagAsync("products")` clears every cached response tagged `"products"`.
- It has **built-in stampede protection** (resource locking): one request builds the response, others wait for it.
- The default store is in memory; .NET 8 adds a **Redis store** (`AddStackExchangeRedisOutputCache`) to share it across servers.

### 🎯 Why Do We Need It?

It gives you a **reliable** server-side page/API cache: clients cannot bypass it with headers, you can invalidate entries the moment data changes, and you get stampede protection without extra code. It is the right tool when the goal is to **protect your server and database**, not just help browsers.

Without it you either use response caching (which clients can bypass and you can't evict) or write your own response-caching middleware.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a bakery's display shelf.** The baker (your endpoint) bakes a tray of croissants (the response) and puts it on the shelf (output cache). Customers get croissants from the shelf; the baker only bakes again when the tray is old (`Expire`) or when the manager says "throw out all the croissants, new recipe" (`EvictByTagAsync`). A customer shouting "I want one straight from the oven!" doesn't change anything: the **shop** decides.

**Real project view:** a product catalog API caches `GET /products` and `GET /products/{id}` for 5 minutes with tag `"products"`. The admin `PUT /products/{id}` endpoint calls `EvictByTagAsync("products")` after saving. With 4 instances, the team switches to the Redis output cache store so all instances share the cache and the eviction.

What goes wrong if done the other way:
- **No vary-by rules on a query-driven endpoint:** by default output caching varies by the full query string, but if you turn that off (or vary by the wrong key), `?page=2` may return the cached `?page=1` result.
- **Caching per-user responses:** the default policy refuses authenticated requests for this reason. If you override it, you must vary by user, or one user sees another's data.
- **Wrong middleware order:** `UseOutputCache` placed after the endpoints never sees the request.

### 💻 Code Examples

**Simplest example: cache one minimal API endpoint.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOutputCache();
var app = builder.Build();

app.UseOutputCache();

app.MapGet("/time", () => DateTime.Now.ToString("HH:mm:ss"))
   .CacheOutput();                     // default policy: 60 seconds
// GET /time at 10:00:00 -> 10:00:00
// GET /time at 10:00:30 -> 10:00:00   (from output cache)
// GET /time at 10:01:05 -> 10:01:05   (expired, regenerated)

app.Run();
```

**Fuller version: named policies, vary-by, tags and eviction.**

```csharp
using Microsoft.AspNetCore.OutputCaching;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(b => b.Expire(TimeSpan.FromSeconds(30)));        // 1. applies to cached endpoints by default

    options.AddPolicy("Products", b => b                                    // 2. named policy
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category")                                 // 3. one entry per page+category
        .Tag("products"));                                                  // 4. tag for eviction
});

var app = builder.Build();
app.UseOutputCache();                                                       // 5. before endpoints

app.MapGet("/products", (int page = 1, string? category = null) =>
        new { page, category, generatedAt = DateTime.Now.ToString("HH:mm:ss") })
   .CacheOutput("Products");

app.MapPut("/products/{id:int}", async (int id, IOutputCacheStore store, CancellationToken ct) =>
{
    // ... save to database ...
    await store.EvictByTagAsync("products", ct);                            // 6. clear all product pages
    return Results.NoContent();
});

app.Run();
// GET /products?page=1           at 10:00:00 -> generatedAt 10:00:00
// GET /products?page=1           at 10:02:00 -> generatedAt 10:00:00 (cached)
// PUT /products/5                at 10:02:10 -> 204, evicts tag "products"
// GET /products?page=1           at 10:02:20 -> generatedAt 10:02:20 (fresh)
```

Step by step:
1. The base policy sets defaults for every endpoint that opts into output caching.
2. A named policy groups settings for one kind of endpoint.
3. `SetVaryByQuery` lists the query keys that make a response different.
4. `Tag` labels every cached response from this policy.
5. `UseOutputCache` must be in the pipeline **before** the endpoints run (and after `UseCors` / `UseRouting` if you call those).
6. `EvictByTagAsync` removes every cached response with that tag, so the next request is fresh.

**Controllers use the attribute:**

```csharp
[HttpGet("{id:int}")]
[OutputCache(PolicyName = "Products", VaryByRouteValueNames = ["id"])]
public async Task<ActionResult<ProductDto>> Get(int id) => Ok(await _svc.GetAsync(id));
```

**Sharing the output cache across servers with Redis (.NET 8+):**

```csharp
// dotnet add package Microsoft.AspNetCore.OutputCaching.StackExchangeRedis
builder.Services.AddStackExchangeRedisOutputCache(o =>
    o.Configuration = builder.Configuration.GetConnectionString("Redis"));
builder.Services.AddOutputCache(o => o.AddPolicy("Products", b => b.Expire(TimeSpan.FromMinutes(5)).Tag("products")));
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AddOutputCache(o => ...)` | Registers output caching and its policies. |
| ⭐ `UseOutputCache()` | Middleware that serves cached responses and stores new ones. |
| ⭐ `.CacheOutput()` / `.CacheOutput("Policy")` / `.CacheOutput(b => ...)` | Turns caching on for a minimal API endpoint or group. |
| `[OutputCache(Duration = 60, PolicyName = "x", NoStore = false)]` | Same for controllers and Razor pages. |
| `AddBasePolicy(b => ...)` | Default rules for cached endpoints. |
| `AddPolicy("Name", b => ...)` | Named rules you reuse by name. |
| `Expire(TimeSpan)` | How long a response stays cached (default 60 s). |
| `SetVaryByQuery(...)` / `SetVaryByHeader(...)` / `SetVaryByRouteValue(...)` | Which inputs create separate cache entries. |
| `VaryByValue(ctx => ...)` | Vary by any custom value (e.g. tenant id from a claim). |
| ⭐ `Tag("x")` + `IOutputCacheStore.EvictByTagAsync("x")` | Label entries, then remove all with that label. |
| `NoCache()` | Explicitly do not cache this endpoint. |
| `SetLocking(false)` | Turn off stampede protection (rarely needed). |
| `AddStackExchangeRedisOutputCache(...)` | Use Redis as the shared output cache store (.NET 8+). |

**Default policy rules** (what is cached unless you change it): only `GET`/`HEAD`, only `200 OK`, **not** for authenticated requests, **not** when the response sets cookies, and it varies by the full query string.

### 🏢 Where It's Used in Real Projects

**1. Caching a whole group of read endpoints:**

```csharp
var catalog = app.MapGroup("/catalog").CacheOutput("Products");
catalog.MapGet("/", GetAll);
catalog.MapGet("/{id:int}", GetById);
```

**2. Per-tenant caching with a custom vary-by value:**

```csharp
options.AddPolicy("PerTenant", b => b
    .Expire(TimeSpan.FromMinutes(2))
    .VaryByValue(ctx => new KeyValuePair<string, string>(
        "tenant", ctx.Request.Headers["X-Tenant-Id"].ToString())));
```

### 🔑 Key Takeaway

Output caching = a server-side response cache you control in code: policies, vary-by, tags, eviction, stampede protection, and an optional Redis store.

**Memory hook:** "**Output** caching: the **server** owns the **outcome**."

---

## 3. Response Caching vs Output Caching

### 🧭 In a Nutshell

They sound alike but solve different problems:

| | Response caching | ⭐ Output caching |
|---|---|---|
| Introduced | ASP.NET Core 1.x | .NET 7 |
| Driven by | HTTP `Cache-Control` headers | Code-based policies |
| Who caches | Browsers, proxies, CDNs (+ optional server middleware) | Your server (memory or Redis) |
| Client can bypass with `no-cache` | ✅ Yes | ❌ No |
| Evict on demand | ❌ No | ✅ Yes, by tag |
| Stampede protection | ❌ No | ✅ Yes |
| Works with minimal APIs | Headers only (manually) | ✅ `.CacheOutput()` |
| Shared store across servers | ❌ | ✅ Redis store (.NET 8+) |

### 🎯 Why Do We Need It?

Knowing the difference lets you **combine** them correctly: use **output caching** to protect your server, and **cache headers** to let browsers and CDNs avoid even reaching you. Picking the wrong one leads to caches that don't actually protect the database, or private data cached in public places.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** response caching is **telling customers** "this leaflet is valid for a minute, keep your copy". Output caching is **keeping your own shelf** of ready-made leaflets in the shop. You can do both: customers keep copies, and the shop also has a ready stack.

**Real project view:** a public product API uses output caching for 5 minutes (with tag eviction on updates) **and** sends `Cache-Control: public,max-age=30` so the CDN absorbs repeat traffic. Short CDN time keeps staleness low after an update, since you can't evict a CDN copy as easily.

### 💻 Code Examples

**Using both on one endpoint:**

```csharp
app.MapGet("/products", (HttpContext ctx) =>
{
    ctx.Response.Headers.CacheControl = "public,max-age=30";   // browsers/CDN: 30 s
    return Results.Ok(LoadProducts());
})
.CacheOutput(b => b.Expire(TimeSpan.FromMinutes(5)).Tag("products"));  // server: 5 min, evictable
// Response header: Cache-Control: public,max-age=30
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["What do you want to cache?"] --> B{"The whole HTTP response?"}
    B -->|"No, just data"| D["IMemoryCache or HybridCache"]
    B -->|"Yes"| C{"Goal: protect your server and DB?"}
    C -->|"Yes"| O["Output caching (.NET 7+)"]
    C -->|"No, help browsers and CDNs"| R["Cache-Control headers via [ResponseCache]"]
    O --> E{"Also want CDN or browser caching?"}
    E -->|"Yes"| BOTH["Add short Cache-Control headers too"]
```

### 🔑 Key Takeaway

Response caching = **headers for others** to cache. Output caching = **your own server cache**. For new server-side caching, use output caching.

**One-line comparison:** "Response caching **asks**, output caching **decides**."

---

## 4. Response Compression

### 🧭 In a Nutshell

- ⭐ **Response compression** shrinks the response body before sending it, using **gzip** or **Brotli** (a newer algorithm that usually compresses text better than gzip).
- The browser says which algorithms it understands in the **`Accept-Encoding`** request header (e.g. `gzip, deflate, br`). The server picks one, compresses, and sets **`Content-Encoding: br`** on the response.
- In ASP.NET Core you add it with `AddResponseCompression()` + `UseResponseCompression()`.
- It helps a lot for **text** (JSON, HTML, CSS, JS, SVG) and almost not at all for already-compressed files (JPEG, PNG, MP4, ZIP).

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as ASP.NET Core
    B->>S: GET /api/products  (Accept-Encoding: gzip, br)
    S->>S: Build 200 KB JSON
    S->>S: Brotli compress to about 25 KB
    S-->>B: 200 OK (Content-Encoding: br, Vary: Accept-Encoding)
    B->>B: Decompress and use the JSON
```

### 🎯 Why Do We Need It?

It gives you **smaller responses**: a 200 KB JSON payload often becomes 20–40 KB. That means faster page loads (especially on mobile networks), lower bandwidth bills, and less time with the connection busy. It costs some **CPU** on the server, so it is a trade-off: worth it for text over slower networks, less useful on a fast internal network.

Without compression, users on slow connections wait for large uncompressed JSON and HTML, and cloud egress costs grow.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: vacuum-packing clothes for a trip.** Packing takes a little effort (CPU), but the suitcase becomes much smaller (fewer bytes), and the person at the other end just opens it (decompresses). Vacuum-packing a box of bricks (JPEGs) saves nothing.

**Real project view:** where possible, compression is done by the **web server or proxy in front** of Kestrel (IIS dynamic compression, nginx `gzip on`, Azure Front Door, a CDN), because they do it efficiently and can cache compressed copies. The ASP.NET Core middleware is used when the app is exposed directly on Kestrel or the proxy can't compress. Static files are best **pre-compressed at build time**: in .NET 9+ `MapStaticAssets` serves pre-compressed files automatically (see [Static Files](../02-ASP-NET-Core-Basics/06-Static-Files.md)).

What goes wrong if done the other way:
- **Compressing twice** (middleware **and** proxy): wasted CPU or broken responses.
- **Using the highest compression level for dynamic responses:** CPU climbs and response time gets **worse**, not better. Use `Fastest` for dynamic content.
- **Turning on compression for HTTPS without thinking:** compressed secrets over HTTPS can be exposed to **BREACH/CRIME** attacks (an attacker guesses secrets by watching compressed sizes). That is why it is **off by default** for HTTPS in ASP.NET Core.

### 💻 Code Examples

**Simplest example: turn it on.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddResponseCompression();      // Brotli + gzip, HTTP only by default
var app = builder.Build();

app.UseResponseCompression();                    // early, before middleware that writes responses

app.MapGet("/big", () => string.Join(",", Enumerable.Repeat("hello", 10_000)));
app.Run();
// curl -H "Accept-Encoding: br" -I http://localhost:5000/big
// Output: Content-Encoding: br   (about 60 KB of text becomes well under 1 KB)
```

**Fuller version: HTTPS, providers, levels and MIME types.**

```csharp
using Microsoft.AspNetCore.ResponseCompression;
using System.IO.Compression;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddResponseCompression(o =>
{
    o.EnableForHttps = true;                                        // 1. opt in for HTTPS (see BREACH note)
    o.Providers.Add<BrotliCompressionProvider>();                   // 2. preferred when client supports br
    o.Providers.Add<GzipCompressionProvider>();                     //    fallback
    o.MimeTypes = ResponseCompressionDefaults.MimeTypes
        .Concat(["image/svg+xml", "application/problem+json"]);     // 3. extra text types
});

builder.Services.Configure<BrotliCompressionProviderOptions>(o => o.Level = CompressionLevel.Fastest); // 4.
builder.Services.Configure<GzipCompressionProviderOptions>(o => o.Level = CompressionLevel.Fastest);

var app = builder.Build();
app.UseResponseCompression();                                       // 5. near the top of the pipeline
app.MapControllers();
app.Run();
```

Step by step:
1. HTTPS compression is off by default because of BREACH. Turn it on only if responses don't mix secrets (like CSRF tokens) with attacker-controlled text, or if you accept the risk with other mitigations.
2. When you add providers yourself, only those are used. The order matters when the client accepts several algorithms equally.
3. `ResponseCompressionDefaults.MimeTypes` covers common text types (HTML, CSS, JS, JSON, XML, plain text). Add others you serve.
4. `Fastest` is usually the right level for dynamic responses; `Optimal`/`SmallestSize` suit content compressed once and cached.
5. Put it early so it wraps everything that writes the response body.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| ⭐ `AddResponseCompression(o => ...)` | Registers compression and its options. |
| ⭐ `UseResponseCompression()` | Middleware that compresses responses when the client allows it. |
| `EnableForHttps` | Compress HTTPS responses too (default `false`). |
| `Providers.Add<BrotliCompressionProvider>()` | Use Brotli (`br`). |
| `Providers.Add<GzipCompressionProvider>()` | Use gzip. |
| `MimeTypes` / `ExcludedMimeTypes` | Which content types to compress or skip. |
| `BrotliCompressionProviderOptions.Level` | `Fastest`, `Optimal`, `SmallestSize`, `NoCompression`. |
| `Accept-Encoding` (request header) | Algorithms the client can decode. |
| `Content-Encoding` (response header) | Algorithm the server used. |
| `Vary: Accept-Encoding` | Added automatically so caches keep compressed and uncompressed copies apart. |

### 🏢 Where It's Used in Real Projects

**1. A public JSON API on Kestrel in a container** with no proxy compression:

```csharp
builder.Services.AddResponseCompression(o =>
{
    o.EnableForHttps = true;
    o.Providers.Add<BrotliCompressionProvider>();
    o.Providers.Add<GzipCompressionProvider>();
});
```

**2. Behind IIS or nginx:** leave the middleware out and enable compression in the proxy instead:

```nginx
gzip on;
gzip_types application/json text/css application/javascript;
```

### 🤔 Which One Should I Use?

| Situation | Choice |
|---|---|
| Behind IIS, nginx, a CDN or Front Door that can compress | ⭐ Compress at the proxy/CDN, not in the app |
| Kestrel exposed directly, text-heavy responses | `UseResponseCompression` with `Fastest` |
| Static JS/CSS files | Pre-compress at build (`MapStaticAssets` in .NET 9+) |
| Images, video, zip files | Don't compress (already compressed) |
| Brotli vs gzip | Brotli for modern browsers, gzip as fallback |

### 🔑 Key Takeaway

Compression trades a little CPU for much smaller text responses. Prefer the proxy/CDN; in the app use Brotli + gzip at `Fastest`, and think about BREACH before enabling it for HTTPS.

**Memory hook:** "**Squeeze** text, **skip** pictures, **check** HTTPS."

---

## Common Mistakes and Gotchas

### Response Caching

- Expecting `[ResponseCache]` alone to cache on the server. It only sets headers; you also need `UseResponseCaching` (and even then clients can bypass it).
- Using `VaryByQueryKeys` without the middleware: it throws an exception at runtime.
- Marking pages that show user-specific data as `Location = Any` (`public`). A shared proxy may serve them to other users.

### Output Caching

- Forgetting `UseOutputCache()` or placing it after the endpoints. Nothing gets cached.
- Expecting authenticated endpoints to be cached. The default policy skips them on purpose.
- Updating data without evicting the tag, then wondering why the API returns old data for minutes.

```csharp
// ❌ Save, but the cached GET /products still returns old data until it expires
await db.SaveChangesAsync();

// ✅ Save, then evict
await db.SaveChangesAsync();
await outputCacheStore.EvictByTagAsync("products", ct);
```

- Using the in-memory store with several servers: each server has its own output cache and eviction only clears one. Use the Redis store.

### Response Caching vs Output Caching

- Treating them as the same thing in an interview. Key difference: **headers + client control** vs **server-side + code control**.
- Setting a long `max-age` for CDN caching on data that changes: you can evict your output cache, but browser and CDN copies stay until they expire.

### Response Compression

- Adding `UseResponseCompression` after middleware that already wrote the response (e.g. after `MapControllers`). Put it early.
- Compressing images and zip files: CPU spent for no gain.
- Enabling compression both in IIS/nginx and in the app.
- Using `CompressionLevel.SmallestSize` for every dynamic response: slower, not faster.

---

## Try It Yourself

1. **(Easy)** Add output caching to a `/time` minimal API endpoint with a 10-second expiration and verify (by calling it repeatedly) that the value changes only every 10 seconds.
2. **(Medium)** Add a `"Weather"` output cache policy that varies by the `city` query key and is tagged `"weather"`. Add a `POST /weather/refresh` endpoint that evicts the tag.
3. **(Easy)** Enable response compression and check, with `curl -I -H "Accept-Encoding: gzip"`, which `Content-Encoding` header you get for a large JSON endpoint.

### Answers

1.
```csharp
builder.Services.AddOutputCache();
var app = builder.Build();
app.UseOutputCache();
app.MapGet("/time", () => DateTime.Now.ToString("HH:mm:ss"))
   .CacheOutput(b => b.Expire(TimeSpan.FromSeconds(10)));
// Output: same time for 10 seconds, then a new one
```

2.
```csharp
builder.Services.AddOutputCache(o =>
    o.AddPolicy("Weather", b => b.Expire(TimeSpan.FromMinutes(5)).SetVaryByQuery("city").Tag("weather")));

var app = builder.Build();
app.UseOutputCache();

app.MapGet("/weather", (string city) => new { city, temp = Random.Shared.Next(10, 35) })
   .CacheOutput("Weather");

app.MapPost("/weather/refresh", async (IOutputCacheStore store, CancellationToken ct) =>
{
    await store.EvictByTagAsync("weather", ct);
    return Results.Ok("evicted");
});
// GET /weather?city=Pune twice -> same temp; POST /weather/refresh; GET again -> new temp
```

3.
```csharp
builder.Services.AddResponseCompression();
var app = builder.Build();
app.UseResponseCompression();
app.MapGet("/data", () => Enumerable.Range(1, 5000).Select(i => new { id = i, name = $"Item {i}" }));
```
```powershell
curl.exe -s -I -H "Accept-Encoding: gzip" http://localhost:5000/data
# Output includes: Content-Encoding: gzip
#                  Vary: Accept-Encoding
```

---

## Interview Questions

### Q1. What is the difference between response caching and output caching? ⭐

> **Answer:** **Response caching** is based on HTTP `Cache-Control` headers; it lets browsers, proxies and CDNs cache, and its optional server middleware obeys client headers (a `no-cache` request bypasses it). **Output caching** (.NET 7+) is a server-side cache configured in code: clients can't bypass it, you can evict by tag, it has stampede protection, and it can use Redis.

| | Response caching | Output caching |
|---|---|---|
| Control | HTTP headers | Code policies |
| Client can bypass | Yes | No |
| Evict on demand | No | Yes (tags) |
| Stampede protection | No | Yes |

---

### Q2. What does the [ResponseCache] attribute actually do? ⭐

> **Answer:** It sets HTTP caching headers (`Cache-Control`, `Vary`) on the response. On its own it does **not** cache anything on the server; it tells clients and proxies they may. Add `UseResponseCaching()` for a server-side copy.

---

### Q3. How do you set up output caching in ASP.NET Core? ⭐

> **Answer:** `builder.Services.AddOutputCache(...)` with optional policies, `app.UseOutputCache()` in the pipeline, and `.CacheOutput()` on minimal API endpoints or `[OutputCache]` on controllers.

```csharp
builder.Services.AddOutputCache(o => o.AddPolicy("Short", b => b.Expire(TimeSpan.FromSeconds(30))));
app.UseOutputCache();
app.MapGet("/items", GetItems).CacheOutput("Short");
```

---

### Q4. How do you invalidate output-cached responses when data changes? ⭐

> **Answer:** Tag the cached responses with `.Tag("products")` in the policy, then call `IOutputCacheStore.EvictByTagAsync("products", ct)` after the update. All responses with that tag are removed.

---

### Q5. What does output caching NOT cache by default?

> **Answer:** Non-GET/HEAD requests, non-200 responses, requests from authenticated users, and responses that set cookies. These defaults avoid leaking personal data. You can override them with a custom policy, but then you must vary by user.

---

### Q6. What is VaryByQueryKeys / SetVaryByQuery used for?

> **Answer:** It makes separate cache entries for different query values, e.g. `?page=1` and `?page=2`. Without it (or with the wrong keys), one cached response could be returned for different inputs. With response caching, `VaryByQueryKeys` requires the response caching middleware.

---

### Q7. How do you share the output cache across several servers?

> **Answer:** Use the Redis output cache store (.NET 8+): add `Microsoft.AspNetCore.OutputCaching.StackExchangeRedis` and call `AddStackExchangeRedisOutputCache(...)`. All instances then read the same cached responses, and tag eviction affects all of them.

---

### Q8. What is response compression and how does the server choose the algorithm? ⭐

> **Answer:** It compresses response bodies (Brotli or gzip) to reduce size. The client lists supported algorithms in `Accept-Encoding`; the middleware picks a configured provider that the client supports, compresses, and sets `Content-Encoding` and `Vary: Accept-Encoding`.

---

### Q9. Why is response compression disabled for HTTPS by default?

> **Answer:** Because of **BREACH/CRIME**-style attacks: if a response contains both a secret (like an anti-forgery token) and attacker-influenced text, the attacker can guess the secret by watching how compressed sizes change. You opt in with `EnableForHttps = true` after weighing the risk.

---

### Q10. Should you compress in ASP.NET Core or in IIS/nginx?

> **Answer:** Prefer the **web server, reverse proxy or CDN** when available: it is efficient and can cache compressed output. Use the ASP.NET Core middleware when Kestrel is exposed directly or the proxy can't compress. Never do both.

---

### Q11. Brotli or gzip?

> **Answer:** Brotli usually gives smaller output for text and is supported by all modern browsers (over HTTPS). Configure Brotli first with gzip as a fallback for older clients. For dynamic content use the `Fastest` level so the CPU cost doesn't outweigh the gain.

---

### Q12. Which content should not be compressed?

> **Answer:** Already-compressed formats: JPEG, PNG, WebP, MP4, ZIP, PDF in many cases. Compressing them wastes CPU and can even make them slightly larger. Stick to text types (JSON, HTML, CSS, JS, SVG, XML).

---

Prev: [Distributed Caching and HybridCache](02-Distributed-Caching-and-HybridCache.md) · Next: [Object Pooling](04-Object-Pooling.md)

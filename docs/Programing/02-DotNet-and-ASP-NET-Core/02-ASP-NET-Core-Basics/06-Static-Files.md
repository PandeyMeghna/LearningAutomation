# Static Files

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Static Files and wwwroot](#1-static-files-and-wwwroot)
- [2. Default Files, Directory Browsing and Custom Folders](#2-default-files-directory-browsing-and-custom-folders)
- [3. Caching and MapStaticAssets](#3-caching-and-mapstaticassets)
- [4. Securing Static Files](#4-securing-static-files)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Most web apps send more than JSON: CSS, JavaScript, images, fonts, a favicon, maybe a whole React or Angular front end. These are **static files**: files sent to the browser exactly as they are on disk, with no C# code running to build them. ASP.NET Core does **not** serve them by default; you turn it on with middleware and decide which folder is public. Doing this well matters for speed (browser caching, compression), for security (never exposing `appsettings.json` or private uploads) and for deployments (users must get the new `app.js`, not a cached old one). Interviewers ask about `wwwroot`, `UseStaticFiles`, middleware order, and how to protect or cache static files.

This note covers:
- **Static files and wwwroot**: `UseStaticFiles`, the web root, URLs to files, content types.
- **Default files, directory browsing, custom folders**: `index.html`, `UseFileServer`, serving from other folders.
- **Caching and MapStaticAssets**: cache headers, cache busting, and the .NET 9 `MapStaticAssets` with build-time compression and fingerprinting.
- **Securing static files**: why they are public by default, and how to serve private files.

**Summary to remember:** files in **`wwwroot`** are served by **`app.UseStaticFiles()`** (or **`app.MapStaticAssets()`** in .NET 9+), and **everything served is public**: no authorization is checked. Put `UseDefaultFiles()` **before** `UseStaticFiles()`. For private files, keep them **outside wwwroot** and return them from an `[Authorize]` endpoint.

**Before you read this:** [Program.cs and WebApplicationBuilder](01-Program-cs-and-WebApplicationBuilder.md) and middleware ordering in [Request Pipeline, Use, Run, Map and Ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md). Response compression and caching are in [Response Caching, Output Caching and Compression](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md).

---

## 1. Static Files and wwwroot

### 🧭 In a Nutshell

- The **web root** ⭐ is the folder of public files, by default **`wwwroot`** in the project. Its full path is `IWebHostEnvironment.WebRootPath`.
- The **content root** is the app's base folder (where `appsettings.json` and views live): `ContentRootPath`. It is **not** public.
- **`app.UseStaticFiles()`** ⭐ is the **Static File Middleware**. For each request it checks: "is there a file in wwwroot at this path?" If yes, it sends the file and **stops the pipeline** (short-circuits). If not, the request continues to the next middleware.

```text
MyApp/                         <- content root (NOT public)
├── appsettings.json
├── Program.cs
└── wwwroot/                   <- web root (public)
    ├── css/site.css           -> https://host/css/site.css
    ├── js/app.js              -> https://host/js/app.js
    └── images/logo.png        -> https://host/images/logo.png
```

### 🎯 Why Do We Need It?

It gives you **fast, simple delivery of assets** with the right `Content-Type` header, support for `ETag` / `Last-Modified` (so browsers can ask "has it changed?" and get a tiny `304 Not Modified`), range requests (for video seeking), and HEAD requests, without writing any code.

It also gives you a **clear public/private boundary**: only `wwwroot` is reachable, so your config files and DLLs are safe. In classic ASP.NET on IIS, files anywhere in the site folder could be served unless IIS was told to block them; ASP.NET Core flips this to "nothing is public unless you opt in".

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a shop window.** Whatever you put in the window (`wwwroot`) anyone walking by can see. The storeroom behind (content root) stays private. The shop assistant at the window (`UseStaticFiles`) hands out items instantly, without asking the manager (your controllers).

**Real project view:** an MVC or Razor Pages app serves its CSS, JS and images from `wwwroot`. A Web API that hosts a React/Angular build copies the front-end's `dist` output into `wwwroot` and serves it with a fallback to `index.html` for client-side routing.

What goes wrong if ordering is wrong:
- **Slower static files:** placing `UseStaticFiles` after authentication, session or heavy custom middleware makes every image request pay for that work.
- **404s for files that exist:** forgetting `UseStaticFiles` altogether (common in API templates that never had it) or putting files in the content root instead of wwwroot.

### 💻 Code Examples

**Simplest example:**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseStaticFiles();        // serve files from wwwroot

app.MapGet("/", () => "API is running");
app.Run();
// File: wwwroot/hello.txt containing "Hi from a static file"
// Output (GET /hello.txt): Hi from a static file
// Output (GET /appsettings.json): 404 Not Found   (content root is not public)
```

**A typical pipeline order, explained:**

```csharp
var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();   // 1
app.UseStaticFiles();        // 2
app.UseRouting();            // 3
app.UseAuthentication();     // 4
app.UseAuthorization();
app.MapRazorPages();         // 5
app.Run();
```

1. HTTPS redirection first, so static files are also forced to HTTPS.
2. Static files **early**: a request for `/css/site.css` is answered here, skipping routing, authentication and your pages.
3. Routing only runs for requests that weren't files.
4. Authentication and authorization apply only to dynamic endpoints (which is why static files are public).
5. Endpoints.

**Unknown file types and custom MIME types:**

```csharp
using Microsoft.AspNetCore.StaticFiles;

var provider = new FileExtensionContentTypeProvider();
provider.Mappings[".webmanifest"] = "application/manifest+json";   // add a type
provider.Mappings.Remove(".exe");                                  // stop serving a type

app.UseStaticFiles(new StaticFileOptions { ContentTypeProvider = provider });
// Output (GET /site.webmanifest): 200, Content-Type: application/manifest+json
```

By default, files with an **unknown extension get 404**, a safety feature. `ServeUnknownFileTypes = true` turns that off; avoid it unless you understand the risk.

**Links in Razor with `~/`:**

```html
<link rel="stylesheet" href="~/css/site.css" />   <!-- ~ = the app's base path, works even under /myapp -->
<img src="~/images/logo.png" alt="Logo" />
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `app.UseStaticFiles()` ⭐ | Serves files from the web root; stops the pipeline when a file is found. |
| `UseStaticFiles(StaticFileOptions)` | Same, with options (folder, URL prefix, headers, MIME types). |
| `IWebHostEnvironment.WebRootPath` ⭐ | Full path of `wwwroot`. |
| `IWebHostEnvironment.ContentRootPath` | Full path of the app folder (private). |
| `WebRootFileProvider` | Reads files from the web root in code. |
| `FileExtensionContentTypeProvider` | Maps file extensions to `Content-Type` values. |
| `StaticFileOptions.ServeUnknownFileTypes` | Serve files with unknown extensions (off by default, for safety). |
| `WebApplicationOptions.WebRootPath` | Change the web root folder name at startup. |

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions
{
    Args = args,
    WebRootPath = "public"      // use ./public instead of ./wwwroot
});
```

### 🏢 Where It's Used in Real Projects

**1. Hosting a single-page app (React/Angular) from the API:**

```csharp
app.UseDefaultFiles();                 // "/" -> "/index.html"
app.UseStaticFiles();                  // serve JS/CSS bundles
app.MapControllers();                  // /api/... endpoints
app.MapFallbackToFile("index.html");   // any other path (e.g. /orders/42) -> index.html for client routing
```

**2. Downloadable public documents** (brochures, terms PDF) under `wwwroot/docs/`, linked from the site with no code needed.

### 🔑 Key Takeaway

`wwwroot` is the public folder; `UseStaticFiles()` serves it early in the pipeline and short-circuits. Content root stays private.

**Memory hook:** "**wwwroot = window display**: anything in it is visible to the world."

---

## 2. Default Files, Directory Browsing and Custom Folders

### 🧭 In a Nutshell

| Middleware | What it does |
|---|---|
| ⭐ `UseDefaultFiles()` | When the URL is a **folder** (`/` or `/docs/`), rewrites it to a default file: `default.htm`, `default.html`, `index.htm` or `index.html`. It **doesn't send** the file itself; it only changes the path. |
| `UseDirectoryBrowser()` | Shows an HTML list of files in a folder. **Off by default, a security risk.** |
| `UseFileServer()` | Combines `UseStaticFiles` + `UseDefaultFiles` (+ directory browsing if enabled). |
| `StaticFileOptions.FileProvider` + `RequestPath` | Serves files from **another folder** under a URL prefix. |

### 🎯 Why Do We Need It?

These give you **flexible, real-world file layouts**: a site that opens `index.html` at `/`, an extra folder like `/media` that lives on a different disk or network share, or an internal file share UI, each with a line of configuration.

Without them you'd write endpoints by hand to map `/` to `index.html` or to read files from other folders.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** `UseDefaultFiles` is a **receptionist** who, when you say "the marketing department", sends you to "marketing's front desk" (`index.html`). The receptionist doesn't help you further; the next person (`UseStaticFiles`) does. Directory browsing is like **leaving the filing cabinet open** in the lobby.

**Real project view:** product images live on a mounted volume `/mnt/media`, not in the app folder, so deployments don't overwrite them. The app serves them at `/media/...` with a `PhysicalFileProvider`.

What goes wrong:
- **Wrong order:** `UseDefaultFiles` after `UseStaticFiles` does nothing for `/`, because static files already ran and found no file named `/`.
- **Directory browsing in production:** lists every file, including backups or files someone left there.

### 💻 Code Examples

**Simplest example: serve index.html at "/".**

```csharp
app.UseDefaultFiles();    // must come first: "/" becomes "/index.html"
app.UseStaticFiles();     // then serves wwwroot/index.html
app.Run();
// Output (GET /): contents of wwwroot/index.html
```

**Custom default file name:**

```csharp
var options = new DefaultFilesOptions();
options.DefaultFileNames.Clear();
options.DefaultFileNames.Add("home.html");
app.UseDefaultFiles(options);
app.UseStaticFiles();
```

**Serving an extra folder under a URL prefix**, step by step:

```csharp
using Microsoft.Extensions.FileProviders;

var mediaPath = Path.Combine(builder.Environment.ContentRootPath, "Media");   // 1

app.UseStaticFiles();                                          // wwwroot as usual
app.UseStaticFiles(new StaticFileOptions                       // 2. a second instance
{
    FileProvider = new PhysicalFileProvider(mediaPath),        // 3
    RequestPath  = "/media"                                    // 4
});
// File: Media/cat.jpg
// Output (GET /media/cat.jpg): the image
// Output (GET /cat.jpg): 404 (not in wwwroot)
```

1. Build an absolute path from the content root; never rely on the current directory (it differs under IIS).
2. You can call `UseStaticFiles` several times with different options.
3. `PhysicalFileProvider` reads files from that folder.
4. `RequestPath` is the URL prefix the files appear under.

**UseFileServer with directory browsing (for an internal tool only):**

```csharp
builder.Services.AddDirectoryBrowser();          // required for directory browsing

app.UseFileServer(new FileServerOptions
{
    FileProvider = new PhysicalFileProvider(Path.Combine(builder.Environment.ContentRootPath, "Reports")),
    RequestPath = "/reports",
    EnableDirectoryBrowsing = true
});
// Output (GET /reports/): an HTML page listing the files in Reports/
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `UseDefaultFiles()` ⭐ | Rewrites folder URLs to `index.html` (and similar). Put it **before** `UseStaticFiles`. |
| `DefaultFilesOptions.DefaultFileNames` | The list of default file names to try. |
| `UseDirectoryBrowser()` + `AddDirectoryBrowser()` | Shows folder listings. Use with care. |
| `UseFileServer(...)` | Static files + default files (+ optional directory browsing) in one call. |
| `PhysicalFileProvider(path)` ⭐ | Reads files from a folder on disk. |
| `StaticFileOptions.RequestPath` ⭐ | URL prefix for the served folder (`/media`). |
| `CompositeFileProvider(...)` | Combines several providers so files are looked up in each. |
| `MapFallbackToFile("index.html")` | For SPA routing: unknown paths return `index.html`. |

### 🏢 Where It's Used in Real Projects

**1. User-uploaded public images on a separate volume** (survives redeploys):

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider("/mnt/uploads/public"),
    RequestPath = "/uploads"
});
```

**2. Static marketing site plus API in one app:**

```csharp
app.UseFileServer();       // "/" -> wwwroot/index.html, plus all assets
app.MapControllers();      // "/api/..."
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| Serve wwwroot assets | `UseStaticFiles()` (or `MapStaticAssets()` in .NET 9+, section 3) |
| `/` should show `index.html` | `UseDefaultFiles()` then `UseStaticFiles()`, or `UseFileServer()` |
| SPA with client-side routes | Above + `MapFallbackToFile("index.html")` |
| Files from another folder | `UseStaticFiles(new StaticFileOptions { FileProvider, RequestPath })` |
| Browse a folder in a browser | `UseFileServer` with `EnableDirectoryBrowsing`, internal tools only |

### 🔑 Key Takeaway

`UseDefaultFiles` is a URL **rewriter**, so it goes **before** `UseStaticFiles`. Serve other folders with `PhysicalFileProvider` + `RequestPath`. Keep directory browsing off.

**Memory hook:** "**D**efault before **S**tatic: **D** comes before **S**."

---

## 3. Caching and MapStaticAssets

### 🧭 In a Nutshell

Static files rarely change, so browsers and CDNs should **cache** them. Two parts:

- **Cache headers:** `Cache-Control: public, max-age=...` tells the browser how long to reuse a file without asking again. `ETag` / `Last-Modified` let it re-check cheaply (`304 Not Modified`).
- **Cache busting** ⭐: when you deploy a new `site.css`, users must get the new one. The trick is to change the **URL** whenever the content changes, for example `site.css?v=Hash` or `site.abc123.css` (a **fingerprint**: a hash of the file's content in its name). Then you can cache "forever" safely.

**`app.MapStaticAssets()`** ⭐ (.NET 9+) does all this for you at **build/publish time**:
- **Compresses** files with gzip and Brotli at build time (no CPU cost per request).
- **Fingerprints** them and creates **strong ETags** from the content hash.
- Sends `Cache-Control: max-age=31536000, immutable` for fingerprinted URLs (one year), and revalidation for others.

### 🎯 Why Do We Need It?

Caching gives you **faster pages and less server load**: repeat visitors load CSS/JS from their own disk, and your server handles fewer requests. Compression shrinks text files (CSS, JS, JSON, SVG) by 70–90%, which matters most on mobile networks.

Cache busting removes the classic pain: "We deployed the fix, but users still see the old bug" because their browser cached the old `app.js`. With fingerprinted URLs, new content means a new URL, so there is never a stale file.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** caching is like **keeping a printed timetable at home** instead of calling the station each time. Cache busting is printing the **edition date on the timetable**: when a new edition (new hash) comes out, you know to grab the new one.

**Real project view:** a .NET 9 MVC or Razor Pages template already uses `MapStaticAssets()` and `@Assets["css/site.css"]` in the layout. In front, a CDN (Azure Front Door, Cloudflare) caches the fingerprinted files at the edge, close to users.

What goes wrong:
- **Long cache without busting:** `max-age=31536000` on `site.css` (no hash) means users keep the old file for a year after a deploy.
- **No caching at all:** every page view re-downloads every image and script, slow pages and wasted bandwidth.
- **Compressing per request on a busy server:** CPU cost on every response. Build-time compression avoids it.

### 💻 Code Examples

**Simplest example: MapStaticAssets in .NET 9+.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRazorPages();
var app = builder.Build();

app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthorization();

app.MapStaticAssets();                      // replaces UseStaticFiles for build-time-known assets
app.MapRazorPages().WithStaticAssets();     // lets pages resolve fingerprinted URLs

app.Run();
```

```html
<!-- _Layout.cshtml -->
<link rel="stylesheet" href="@Assets["css/site.css"]" />
<!-- Output (HTML): <link rel="stylesheet" href="/css/site.k3j2h9x1.css" /> -->
```

Response for that file (Brotli-capable browser):

```text
Content-Encoding: br
Cache-Control: max-age=31536000, immutable
ETag: "x8Fz...="
```

**Older/manual way: UseStaticFiles with cache headers**, step by step:

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = ctx =>                                              // 1
    {
        var path = ctx.File.Name;
        if (path.EndsWith(".html"))
            ctx.Context.Response.Headers.CacheControl = "no-cache";         // 2
        else
            ctx.Context.Response.Headers.CacheControl = "public,max-age=604800";   // 3. 7 days
    }
});
```

```html
<script src="~/js/app.js" asp-append-version="true"></script>
<!-- Output (HTML): <script src="/js/app.js?v=Kl0g8x5wD..."></script> -->   <!-- 4 -->
```

1. `OnPrepareResponse` runs just before each file is sent; you can add headers.
2. HTML pages should always be re-checked so they point at the latest asset URLs.
3. Assets get a long cache.
4. The `asp-append-version` tag helper adds a hash of the file content as `?v=...`, so the URL changes when the file changes (cache busting for `UseStaticFiles`).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `app.MapStaticAssets()` ⭐ | .NET 9+: serves build-known assets with build-time compression, fingerprinting, ETags and cache headers. |
| `.WithStaticAssets()` | Connects Razor Pages / MVC / Blazor endpoints to the asset manifest for fingerprinted URLs. |
| `@Assets["path"]` | In Razor, returns the fingerprinted URL for a file. |
| `asp-append-version="true"` ⭐ | Tag helper that adds `?v=<hash>` for cache busting (works with `UseStaticFiles`). |
| `StaticFileOptions.OnPrepareResponse` | Hook to set headers (`Cache-Control`, security headers) per file. |
| `Cache-Control: max-age=N` | Browser may reuse the file for N seconds without asking. |
| `immutable` | Tells the browser the file at this URL will never change. |
| `ETag` / `304 Not Modified` | Cheap check: "has this file changed?" "No" (no body sent). |

### 🏢 Where It's Used in Real Projects

**1. Upgrading an older app to .NET 9** often means swapping `app.UseStaticFiles()` for `app.MapStaticAssets()` and adding `.WithStaticAssets()` to endpoint mappings. Keep `UseStaticFiles()` as well if you also serve files that are **not known at build time** (runtime uploads, a mounted folder):

```csharp
app.MapStaticAssets();            // wwwroot files known at build time
app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider("/mnt/uploads/public"),
    RequestPath = "/uploads"      // files added at runtime
});
```

**2. CDN in front of the app:** fingerprinted URLs with `immutable` let the CDN cache files for a year; deploys never need a CDN purge for assets. For dynamic response compression and caching, see [Response Caching, Output Caching and Compression](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md).

### 🤔 Which One Should I Use?

| | `UseStaticFiles()` | ⭐ `MapStaticAssets()` (.NET 9+) |
|---|---|---|
| Kind | Middleware | Endpoints (routing) |
| Compression | None (add response compression separately) | gzip + Brotli at build time |
| Cache busting | `asp-append-version` query string | Fingerprinted file names |
| ETag | Based on last-modified time and size | Strong, based on content hash |
| Files added at runtime | ✅ Yes | ❌ No (only files known at build/publish) |
| Use it when | Older apps, runtime folders, extra file providers | New .NET 9+ apps with wwwroot assets |

### 🔑 Key Takeaway

Cache static files long, and **change the URL when content changes** (fingerprint or `asp-append-version`). In .NET 9+, `MapStaticAssets()` does compression, fingerprinting and headers at build time.

**Memory hook:** "**New content, new URL**: then cache forever."

---

## 4. Securing Static Files

### 🧭 In a Nutshell

The Static File Middleware **does not check authorization** ⭐. Anything it can find in a served folder, anyone can download, even if the rest of the app requires login. To serve **private** files (invoices, user documents, reports):

1. Store them **outside** `wwwroot` (and outside any other served folder).
2. Serve them through an **endpoint or controller action with `[Authorize]`**, which checks the user and returns the file with `Results.File` / `PhysicalFile`.

Alternative (less common): put `UseStaticFiles` for that folder **after** `UseAuthorization` and set a **fallback authorization policy** that requires authenticated users.

### 🎯 Why Do We Need It?

It gives you **per-user, per-file control**: "users can download only their own invoices", logged downloads, and expiring links. Static file middleware can't do any of that.

It prevents real data leaks: files like `wwwroot/uploads/invoice-1042.pdf` can be guessed or shared, and a URL is not a password.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** the shop window (`wwwroot`) is for things **anyone** may see. Private documents belong in the **safe in the back office**, and a staff member (your `[Authorize]` endpoint) checks ID before handing one over.

**Real project view:** invoices are stored in Azure Blob Storage or a private folder. The API exposes `GET /api/invoices/{id}/pdf`, checks the invoice belongs to the current user, and streams the file. For large files, it returns a short-lived **SAS URL** (a signed link that expires) so the download goes straight from storage.

What goes wrong:
- **Data leak:** user uploads saved in `wwwroot/uploads` are public to anyone who knows or guesses the URL.
- **Path traversal:** an endpoint that takes a file name and does `Path.Combine(folder, name)` without checks lets attackers request `..\..\appsettings.json`.
- **Stored XSS:** serving user-uploaded `.html` or `.svg` files from your domain lets an attacker run script as your site. Serve uploads with `Content-Disposition: attachment` or from a separate domain.

### 💻 Code Examples

**Simplest example: a protected download endpoint.**

```csharp
builder.Services.AddAuthentication().AddCookie();
builder.Services.AddAuthorization();
var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

var privateFolder = Path.Combine(app.Environment.ContentRootPath, "PrivateFiles");

app.MapGet("/files/{name}", (string name) =>
{
    var safeName = Path.GetFileName(name);                         // strips any folder parts like ../
    var fullPath = Path.Combine(privateFolder, safeName);
    return File.Exists(fullPath)
        ? Results.File(fullPath, "application/pdf", fileDownloadName: safeName)
        : Results.NotFound();
}).RequireAuthorization();

app.Run();
// Output (not logged in): 401 or redirect to login
// Output (logged in, GET /files/terms.pdf): the PDF download
```

**Per-user ownership check in a controller**, step by step:

```csharp
[ApiController, Route("api/invoices"), Authorize]                              // 1
public class InvoicesController(IInvoiceRepository repo, IWebHostEnvironment env) : ControllerBase
{
    [HttpGet("{id:int}/pdf")]
    public async Task<IActionResult> Download(int id)
    {
        var invoice = await repo.FindAsync(id);
        if (invoice is null) return NotFound();

        var userId = User.FindFirst("sub")?.Value;
        if (invoice.OwnerId != userId) return Forbid();                         // 2

        var path = Path.Combine(env.ContentRootPath, "Invoices", invoice.FileName);   // 3
        return PhysicalFile(path, "application/pdf", $"invoice-{id}.pdf");     // 4
    }
}
```

1. `[Authorize]` requires a logged-in user for every action.
2. Check the user owns the file; don't trust the ID alone.
3. The file name comes from your database, not from the URL.
4. `PhysicalFile` streams the file with the right headers.

**Alternative: authorization for a static folder via a fallback policy:**

```csharp
builder.Services.AddAuthorization(o =>
    o.FallbackPolicy = new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());

app.UseStaticFiles();                 // wwwroot: still public (runs before authorization)
app.UseAuthentication();
app.UseAuthorization();
app.UseStaticFiles(new StaticFileOptions          // this folder: only authenticated users
{
    FileProvider = new PhysicalFileProvider(Path.Combine(app.Environment.ContentRootPath, "MembersOnly")),
    RequestPath = "/members"
});
```

This works because the fallback policy makes authorization reject anonymous requests that reach the second `UseStaticFiles`. It's coarse (all logged-in users see all files), so per-user checks still need an endpoint.

**Adding security headers to static responses:**

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = ctx => ctx.Context.Response.Headers["X-Content-Type-Options"] = "nosniff"
});
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Results.File(path, contentType, downloadName)` ⭐ | Minimal API: send a file from an endpoint. |
| `PhysicalFile(path, contentType, downloadName)` ⭐ | Controller: send a file from disk. |
| `File(stream, contentType)` | Controller: send a file from a stream (blob storage, database). |
| `.RequireAuthorization()` / `[Authorize]` | Require a logged-in (or specific) user. |
| `FallbackPolicy` | Authorization rule for requests that reach authorization with no endpoint-specific policy. |
| `Path.GetFileName(name)` | Removes folder parts, blocking `../` path traversal. |
| `X-Content-Type-Options: nosniff` | Stops browsers guessing a different file type (helps prevent XSS). |

### 🏢 Where It's Used in Real Projects

**1. Large private files from Azure Blob Storage** with a short-lived signed URL:

```csharp
app.MapGet("/api/reports/{id}", async (string id, BlobContainerClient container) =>
{
    var blob = container.GetBlobClient($"reports/{id}.pdf");
    var sasUri = blob.GenerateSasUri(Azure.Storage.Sas.BlobSasPermissions.Read, DateTimeOffset.UtcNow.AddMinutes(5));
    return Results.Redirect(sasUri.ToString());   // link expires in 5 minutes
}).RequireAuthorization();
```

**2. Safe user uploads:** store uploads outside wwwroot with a random file name, and always serve them as downloads:

```csharp
return Results.File(path, "application/octet-stream", fileDownloadName: originalName);   // Content-Disposition: attachment
```

More web security topics are in [08-Security/02-Web-Application-Security](../../08-Security/02-Web-Application-Security/README.md).

### 🔑 Key Takeaway

Static file middleware has **no authorization**: everything in a served folder is public. Private files go **outside wwwroot**, served by an `[Authorize]` endpoint that checks ownership.

**Rule of thumb:** "If it needs a login, it doesn't belong in wwwroot."

---

## Common Mistakes and Gotchas

### Static Files and wwwroot

- Forgetting `app.UseStaticFiles()` (or `MapStaticAssets()`), then getting 404 for files that exist.
- Putting files in the project root instead of `wwwroot`.
- Placing static files after heavy middleware, so every image request pays for authentication and session work.
- Setting `ServeUnknownFileTypes = true` and accidentally serving files that should never be downloadable.

### Default Files, Directory Browsing and Custom Folders

- Wrong order of default files and static files:

```csharp
// ❌ "/" is not rewritten in time: 404
app.UseStaticFiles();
app.UseDefaultFiles();

// ✅ Rewrite first, then serve
app.UseDefaultFiles();
app.UseStaticFiles();
```

- Relative paths in `PhysicalFileProvider` (breaks under IIS); build paths from `ContentRootPath`.
- Enabling directory browsing on public sites.

### Caching and MapStaticAssets

- Long `max-age` without cache busting: users keep stale files after deploys.
- Expecting `MapStaticAssets` to serve files added at runtime; it only knows files from the build. Keep `UseStaticFiles` for those.
- Forgetting `.WithStaticAssets()` on endpoint mappings, so `@Assets[...]` can't resolve fingerprinted URLs.

### Securing Static Files

- Saving user uploads in `wwwroot`; they become public.
- Taking file names from the URL without `Path.GetFileName` (path traversal).

```csharp
// ❌ GET /download?name=..\appsettings.json leaks your config
var path = Path.Combine(folder, name);
// ✅ Strip folder parts (and better: look the file up by ID in your database)
var path2 = Path.Combine(folder, Path.GetFileName(name));
```

- Believing an unguessable URL is security; links get shared, logged and indexed.

---

## Try It Yourself

1. **(Easy)** Create `wwwroot/index.html` with "Welcome" and make `GET /` return it.
2. **(Medium)** Serve files from a folder `Downloads` (in the content root) at the URL prefix `/dl`, and make browsers cache them for 1 day.
3. **(Medium)** Create an endpoint `/private/{name}` that returns files from a `Private` folder only to authenticated users, and is safe against `../` in the name.

### Answers

1.
```csharp
var app = WebApplication.CreateBuilder(args).Build();
app.UseDefaultFiles();
app.UseStaticFiles();
app.Run();
// Output (GET /): Welcome
```

2.
```csharp
using Microsoft.Extensions.FileProviders;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider(Path.Combine(builder.Environment.ContentRootPath, "Downloads")),
    RequestPath = "/dl",
    OnPrepareResponse = ctx => ctx.Context.Response.Headers.CacheControl = "public,max-age=86400"
});
app.Run();
// Output (GET /dl/guide.pdf): the file, with Cache-Control: public,max-age=86400
```

3.
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication().AddCookie();
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

var folder = Path.Combine(app.Environment.ContentRootPath, "Private");
app.MapGet("/private/{name}", (string name) =>
{
    var path = Path.Combine(folder, Path.GetFileName(name));
    return File.Exists(path) ? Results.File(path, "application/octet-stream", Path.GetFileName(path))
                             : Results.NotFound();
}).RequireAuthorization();

app.Run();
// Output (anonymous): 401 / login redirect
// Output (logged in, GET /private/report.txt): file download
```

---

## Interview Questions

### Q1. How do you serve static files in ASP.NET Core? ⭐

> **Answer:** Put them in the web root (`wwwroot` by default) and add `app.UseStaticFiles()` to the pipeline (or `app.MapStaticAssets()` in .NET 9+). A request for `/css/site.css` then returns `wwwroot/css/site.css`. Files outside the web root are not served.

---

### Q2. What is the difference between ContentRootPath and WebRootPath? ⭐

> **Answer:** **ContentRootPath** is the app's base folder (config files, views, DLLs); it is **private**. **WebRootPath** is the public folder for static files, `ContentRoot/wwwroot` by default. Only the web root is exposed by the static file middleware.

---

### Q3. Where should UseStaticFiles go in the pipeline, and why? ⭐

> **Answer:** Early: after exception handling and HTTPS redirection, but **before** routing, authentication and authorization. It short-circuits for file requests, so assets are served quickly without running the rest of the pipeline. The side effect is that those files are not authorized.

---

### Q4. Are static files protected by [Authorize] or authentication? ⭐

> **Answer:** **No.** The static file middleware doesn't run authorization checks, so everything it serves is public. For private files, store them outside `wwwroot` and return them from an endpoint or action protected with `[Authorize]` / `RequireAuthorization()` (with an ownership check), or place a separate `UseStaticFiles` after `UseAuthorization` with a fallback policy.

---

### Q5. Why must UseDefaultFiles be called before UseStaticFiles?

> **Answer:** `UseDefaultFiles` is a **URL rewriter**: it changes `/` to `/index.html` but does not send the file. `UseStaticFiles` then serves the rewritten path. If the order is reversed, static files run first, find no file for `/`, and the rewrite happens too late.

---

### Q6. What does UseFileServer do?

> **Answer:** It combines `UseStaticFiles` and `UseDefaultFiles`, and optionally `UseDirectoryBrowser` (with `EnableDirectoryBrowsing = true` and `AddDirectoryBrowser()` registered). It's a one-line setup for serving a folder as a simple website.

---

### Q7. How do you serve files from a folder other than wwwroot?

> **Answer:** Add another `UseStaticFiles` with a `PhysicalFileProvider` and a `RequestPath`:

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider(Path.Combine(env.ContentRootPath, "Media")),
    RequestPath = "/media"
});
```

---

### Q8. What is MapStaticAssets and how is it different from UseStaticFiles? ⭐

> **Answer:** `MapStaticAssets` (.NET 9) serves static assets as **endpoints** using a manifest built at compile/publish time. It pre-compresses files with gzip and Brotli, fingerprints them, sets strong content-hash ETags and long `immutable` cache headers for fingerprinted URLs. `UseStaticFiles` is middleware that serves files found on disk at runtime, with no built-in compression or fingerprinting. Use `UseStaticFiles` for files that appear at runtime.

---

### Q9. What is cache busting and how do you do it in ASP.NET Core?

> **Answer:** Changing a file's URL whenever its content changes, so browsers and CDNs can cache it for a long time but still get new versions after a deploy. In ASP.NET Core: `asp-append-version="true"` on `<script>`, `<link>` and `<img>` tags (adds `?v=<hash>`), or `MapStaticAssets` with `@Assets["file"]` (fingerprinted file names).

---

### Q10. Why does a file with an unusual extension return 404?

> **Answer:** The static file middleware only serves extensions it knows a MIME type for (via `FileExtensionContentTypeProvider`). Unknown types return 404 for safety. Add a mapping (`provider.Mappings[".webmanifest"] = "application/manifest+json"`) rather than enabling `ServeUnknownFileTypes`.

---

### Q11. How do you host a React or Angular SPA from ASP.NET Core?

> **Answer:** Put the built front-end files in `wwwroot`, then:

```csharp
app.UseDefaultFiles();
app.UseStaticFiles();
app.MapControllers();
app.MapFallbackToFile("index.html");   // client-side routes return index.html
```

> The fallback makes deep links like `/orders/42` load the SPA, which then handles the route in the browser.

---

### Q12. What are the security risks of serving user-uploaded files?

> **Answer:** Public exposure if they're stored in `wwwroot`; **path traversal** if file names from requests are used directly; and **stored XSS** if uploaded HTML/SVG/JS is served inline from your domain. Store uploads outside the web root with generated names, validate types and sizes, serve through authorized endpoints with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`, or from a separate storage domain.

---

Prev: [Logging: ILogger, Serilog and Log Levels](05-Logging-ILogger-and-Serilog.md)

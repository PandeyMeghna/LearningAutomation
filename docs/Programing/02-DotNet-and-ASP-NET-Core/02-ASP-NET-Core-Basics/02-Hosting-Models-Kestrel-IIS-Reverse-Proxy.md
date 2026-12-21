# Hosting Models, Kestrel, IIS and Reverse Proxy

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Kestrel, the Built-In Web Server](#1-kestrel-the-built-in-web-server)
- [2. Reverse Proxy](#2-reverse-proxy)
- [3. IIS and the ASP.NET Core Module](#3-iis-and-the-aspnet-core-module)
- [4. Hosting Models, In-Process vs Out-of-Process](#4-hosting-models-in-process-vs-out-of-process)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Your ASP.NET Core code only handles requests. Something else has to **open a network port, accept HTTP connections, and hand each request to your code**. That "something" is a **web server**, and in production there is often another server in front of it (IIS, Nginx, a cloud load balancer) that faces the internet. How these pieces are arranged is called **hosting**. Getting it right affects speed, security, HTTPS, the client IP you see in logs, and whether redirects point to the right URL. Interviewers love "in-process vs out-of-process" and "why put a reverse proxy in front of Kestrel?".

This note covers:
- **Kestrel**: the cross-platform web server built into every ASP.NET Core app.
- **Reverse proxy**: a server in front of Kestrel (Nginx, IIS, YARP, a load balancer) and the forwarded-headers problem it creates.
- **IIS and the ASP.NET Core Module (ANCM)**: how ASP.NET Core runs on Windows IIS.
- **Hosting models**: **in-process** (inside the IIS worker process) vs **out-of-process** (IIS forwards to Kestrel).

**Summary to remember:** **Kestrel** is the server inside your app. A **reverse proxy** sits in front of it and forwards requests. On IIS, **in-process** (the default) runs your app **inside** `w3wp.exe` with no Kestrel and no extra hop, so it is faster; **out-of-process** runs your app as a separate `dotnet` process with Kestrel, and IIS acts as a reverse proxy.

**Before you read this:** [Program.cs and WebApplicationBuilder](01-Program-cs-and-WebApplicationBuilder.md). HTTP basics are in [03-Web-API/01-REST-and-HTTP](../../03-Web-API/01-REST-and-HTTP/README.md). Containers are in [09-DevOps-and-Cloud/02-Docker](../../09-DevOps-and-Cloud/02-Docker/README.md).

---

## 1. Kestrel, the Built-In Web Server

### 🧭 In a Nutshell

**Kestrel** ⭐ is the default, cross-platform (Windows, Linux, macOS) web server that ships inside ASP.NET Core. When you call `app.Run()`, Kestrel starts listening on one or more **endpoints** (an IP address + port, such as `http://localhost:5000`), reads raw HTTP from the network, turns it into an `HttpContext` object, and passes it into your middleware pipeline.

- Supports HTTP/1.1, HTTP/2 and HTTP/3, HTTPS, WebSockets.
- Is very fast (it regularly ranks near the top of public web-server benchmarks).
- Is safe to expose directly to the internet in modern .NET, but is often placed behind a reverse proxy anyway (section 2).

```text
Browser ──HTTP──► Kestrel (port 5000) ──HttpContext──► Middleware ──► Your endpoint
```

### 🎯 Why Do We Need It?

Kestrel gives you **one web server that works the same everywhere**: on your laptop, in a Linux Docker container, on Azure App Service, in Kubernetes. Your app is a normal console process that brings its own server, so there is nothing to install on the machine except the .NET runtime.

Before ASP.NET Core, classic ASP.NET was **tied to IIS on Windows** (`System.Web`). You couldn't run it on Linux, couldn't easily run it in a container, and every server needed IIS configured correctly. Kestrel removed that dependency.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** Kestrel is the **shop counter** inside your store. Customers (requests) come to the counter, and the staff (your code) serve them. A store can run with just a counter. A big store also has **security guards and a reception desk at the mall entrance** (a reverse proxy).

**Real project view:** in Docker and Kubernetes, the container runs `dotnet MyApi.dll` and Kestrel listens on port **8080** (the default port for .NET 8+ container images). An ingress controller or cloud load balancer in front handles HTTPS and forwards plain HTTP to port 8080.

What goes wrong if configured badly:
- **App unreachable in a container:** Kestrel listens on `localhost` only, which inside a container means "nobody outside this container". Listen on `0.0.0.0` / `+` / `*` instead.
- **Requests rejected:** a 50 MB file upload fails with 413 because Kestrel's default `MaxRequestBodySize` is about 30 MB.

### 💻 Code Examples

**Simplest example: choose the URL from the command line or an environment variable.**

```powershell
dotnet run --urls "http://localhost:5050"
# Output: Now listening on: http://localhost:5050

$env:ASPNETCORE_URLS = "http://+:8080"; dotnet MyApi.dll
# Output: Now listening on: http://[::]:8080
```

**Configuring Kestrel in code, step by step:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(8080);                                   // 1. HTTP on all network cards
    options.ListenAnyIP(8443, listen => listen.UseHttps());      // 2. HTTPS with the dev cert / configured cert
    options.Limits.MaxRequestBodySize = 100 * 1024 * 1024;       // 3. allow 100 MB uploads
    options.Limits.KeepAliveTimeout = TimeSpan.FromMinutes(2);   // 4. how long idle connections stay open
    options.AddServerHeader = false;                             // 5. don't advertise "Server: Kestrel"
});

var app = builder.Build();
app.MapGet("/", () => "Hello from Kestrel");
app.Run();
// Output (console): Now listening on: http://[::]:8080
//                   Now listening on: https://[::]:8443
```

1. `ListenAnyIP` binds to every network interface, needed in containers.
2. `UseHttps()` turns on TLS (encryption) for that endpoint.
3. Limits protect the server from huge or slow requests.
4. Keep-alive lets a browser reuse one connection for many requests.
5. Hiding the server header gives attackers one less hint.

**Configuring Kestrel from appsettings.json (no code change per environment):**

```json
{
  "Kestrel": {
    "Endpoints": {
      "Http":  { "Url": "http://0.0.0.0:8080" },
      "Https": { "Url": "https://0.0.0.0:8443" }
    },
    "Limits": { "MaxRequestBodySize": 104857600 }
  }
}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `builder.WebHost.ConfigureKestrel(o => ...)` ⭐ | Opens Kestrel's settings in code. |
| `o.ListenLocalhost(port)` | Listen only on this machine (not reachable from outside). |
| `o.ListenAnyIP(port)` | Listen on all IP addresses of the machine. |
| `listen.UseHttps(...)` | Use HTTPS on that endpoint, optionally with a specific certificate. |
| `listen.Protocols = HttpProtocols.Http1AndHttp2AndHttp3` | Choose which HTTP versions the endpoint speaks. |
| `o.Limits.MaxRequestBodySize` | Biggest request body allowed (default ~30 MB). |
| `o.Limits.MaxConcurrentConnections` | Cap on open connections (default: no limit). |
| `ASPNETCORE_URLS` / `--urls` | Set listening URLs without code. |
| `ASPNETCORE_HTTP_PORTS` / `ASPNETCORE_HTTPS_PORTS` | .NET 8+: just set port numbers; used by container images. |

**Which URL setting wins?** (later overrides earlier)

| Source | Example |
|---|---|
| Default | `http://localhost:5000` |
| `ASPNETCORE_URLS` / `ASPNETCORE_HTTP_PORTS` | `http://+:8080` |
| `launchSettings.json` `applicationUrl` (local `dotnet run` only; it sets `ASPNETCORE_URLS` for you, replacing your shell's value) | `https://localhost:7001` |
| `--urls` command line | `--urls http://*:9000` |
| `Kestrel:Endpoints` in config or `ConfigureKestrel` in code | Overrides all of the above |

### 🏢 Where It's Used in Real Projects

**1. Dockerized API** (Kestrel alone inside the container):

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY out/ .
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

**2. File-upload service** raising the body limit for one endpoint only, instead of for the whole server:

```csharp
app.MapPost("/upload", async (IFormFile file) => Results.Ok(file.Length))
   .WithMetadata(new RequestSizeLimitAttribute(200 * 1024 * 1024))   // 200 MB here only
   .DisableAntiforgery();
```

### 🤔 Which One Should I Use?

| Server | Platform | Use it when |
|---|---|---|
| ⭐ **Kestrel** | All | Default for everything, including containers and Linux |
| **IIS in-process** (IIS HTTP Server) | Windows + IIS | Hosting on Windows Server with IIS |
| **HTTP.sys** | Windows only | Windows-only app that needs kernel-mode Windows Authentication, port sharing, or must be exposed without IIS |

### 🔑 Key Takeaway

Kestrel is the fast, cross-platform web server inside every ASP.NET Core app. Set its URLs with `--urls`, `ASPNETCORE_URLS`/`ASPNETCORE_HTTP_PORTS`, config or `ConfigureKestrel`.

**Memory hook:** "Kestrel is the **counter** in your shop: every request is served there, whatever stands at the mall entrance."

---

## 2. Reverse Proxy

### 🧭 In a Nutshell

A **reverse proxy** ⭐ is a server that sits **in front of** your app, receives requests from the internet, and **forwards** them to your app (Kestrel), then sends the response back. The client only ever talks to the proxy.

Common reverse proxies: **IIS**, **Nginx**, **Apache**, **YARP** (Microsoft's .NET reverse proxy library), **Azure Application Gateway / Front Door**, **AWS ALB**, **Kubernetes ingress**.

```mermaid
flowchart LR
    C["Client (browser, mobile)"] -->|"HTTPS :443"| P["Reverse proxy: Nginx / IIS / YARP / load balancer"]
    P -->|"HTTP :8080"| K1["Kestrel app instance 1"]
    P -->|"HTTP :8080"| K2["Kestrel app instance 2"]
```

"Reverse" because a normal (forward) proxy acts for the **client** (for example a company proxy for employees' browsing), while a reverse proxy acts for the **server**.

### 🎯 Why Do We Need It?

A reverse proxy gives you **one strong front door** that handles jobs your app shouldn't have to:

1. **TLS termination:** the proxy handles HTTPS certificates; apps behind it speak plain HTTP on a private network.
2. **Load balancing:** spread traffic across many app instances.
3. **One public port for many apps:** `/api` to one service, `/shop` to another, all on port 443.
4. **Security and protection:** request filtering, rate limits, hiding internal servers, absorbing slow or malformed connections.
5. **Extras:** response caching, compression, serving static files.

Without one, every app instance must manage its own certificates, be exposed directly to the internet, and you can't easily add more instances behind one address.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel reception desk.** Guests (clients) never walk into the kitchen or the laundry. They talk to reception (the proxy), which passes requests to the right department (app instance) and brings back the answer. Reception also checks IDs (TLS, security).

**Real project view:** a Linux VM runs Nginx on port 443 with a Let's Encrypt certificate, forwarding to Kestrel on `localhost:5000`. In Kubernetes, the ingress controller does the same job for many services.

What goes wrong if you forget the **forwarded headers** step:
- **Wrong client IP:** your logs show every user as the proxy's IP (for example `10.0.0.5`), so rate limiting and audit logs are useless.
- **Redirect loops / wrong links:** your app thinks the request was `http` (that's what reached Kestrel), so `UseHttpsRedirection` keeps redirecting, and generated links and OAuth callback URLs use `http://` instead of `https://`.

The proxy reports the original values in **headers**: `X-Forwarded-For` (client IP), `X-Forwarded-Proto` (http or https), `X-Forwarded-Host` (original host name). Your app must be told to trust and apply them.

### 💻 Code Examples

**Simplest example: apply forwarded headers.**

```csharp
using Microsoft.AspNetCore.HttpOverrides;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});   // must run BEFORE other middleware that reads scheme or IP

app.MapGet("/whoami", (HttpContext ctx) =>
    $"{ctx.Connection.RemoteIpAddress} via {ctx.Request.Scheme}");
app.Run();
// Output behind proxy (before fix): 10.0.0.5 via http
// Output behind proxy (after fix):  203.0.113.7 via https
```

**Safer version: only trust your own proxy**, step by step:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;  // 1
    o.KnownProxies.Add(System.Net.IPAddress.Parse("10.0.0.5"));                              // 2
    o.ForwardLimit = 1;                                                                      // 3
});

var app = builder.Build();
app.UseForwardedHeaders();      // 4. uses the options above
app.UseHttpsRedirection();
```

1. Choose which headers to apply.
2. Only accept these headers from the proxy's IP. By default only loopback (`127.0.0.1`) is trusted, which is right when Nginx runs on the same machine.
3. How many proxy hops to unwrap.
4. Place it first, so everything after sees the real IP and scheme.

> Tip: in containers behind a trusted proxy you can set `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` to turn this on without code.

**Nginx config forwarding to Kestrel:**

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    location / {
        proxy_pass         http://localhost:5000;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   Host              $host;
    }
}
```

**YARP: a reverse proxy written in .NET** (package `Yarp.ReverseProxy`):

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddReverseProxy()
       .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
var app = builder.Build();
app.MapReverseProxy();
app.Run();
```

```json
{
  "ReverseProxy": {
    "Routes":   { "orders": { "ClusterId": "orders", "Match": { "Path": "/orders/{**rest}" } } },
    "Clusters": { "orders": { "Destinations": { "d1": { "Address": "http://orders-svc:8080/" } } } }
  }
}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `app.UseForwardedHeaders()` ⭐ | Reads `X-Forwarded-*` headers and updates the request's IP, scheme and host. |
| `ForwardedHeadersOptions.ForwardedHeaders` | Which headers to apply (`XForwardedFor`, `XForwardedProto`, `XForwardedHost`). |
| `KnownProxies` | IP addresses of proxies you trust. Headers from others are ignored. |
| `ForwardLimit` | Max number of proxy hops to process (default 1). |
| `HttpContext.Connection.RemoteIpAddress` | The client IP (the real one, after forwarded headers are applied). |
| `HttpContext.Request.Scheme` | `http` or `https` as the client used it (after the fix). |
| `AddReverseProxy()` / `MapReverseProxy()` | Register and run YARP. |

### 🏢 Where It's Used in Real Projects

**1. API gateway with YARP.** A team puts one YARP app in front of five microservices, adding authentication and rate limiting in one place. (Gateways are covered in [07-Architecture/04-Microservices](../../07-Architecture/04-Microservices/README.md).)

**2. Correct client IPs for rate limiting** on Azure App Service or behind a load balancer:

```csharp
app.UseForwardedHeaders();
app.UseRateLimiter();   // now partitions by the real client IP, not the load balancer's IP
```

### 🤔 Which One Should I Use?

| Reverse proxy | Good for |
|---|---|
| **IIS** | Windows servers already running IIS |
| **Nginx / Apache** | Linux VMs |
| ⭐ **Kubernetes ingress / cloud load balancer** | Containers in the cloud |
| **YARP** | A gateway you want to code and extend in C# |
| **None (Kestrel directly)** | Internal tools, simple containers where the platform already terminates TLS |

### 🔑 Key Takeaway

A reverse proxy is the front door: TLS, load balancing, routing, protection. Behind one, **always** call `UseForwardedHeaders()` (first) so your app sees the real client IP and `https`.

**Memory hook:** "Behind a proxy? **Forward the headers first**, or every user looks like the proxy."

---

## 3. IIS and the ASP.NET Core Module

### 🧭 In a Nutshell

**IIS** (Internet Information Services) is Microsoft's web server built into Windows Server. IIS doesn't understand .NET Core apps by itself. A small native IIS plugin called the **ASP.NET Core Module (ANCM)** ⭐ connects IIS to your app. ANCM comes with the **.NET Hosting Bundle**, which you install on the server.

ANCM is configured by a `web.config` file that `dotnet publish` generates:

```xml
<configuration>
  <system.webServer>
    <handlers>
      <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModuleV2" resourceType="Unspecified" />
    </handlers>
    <aspNetCore processPath="dotnet" arguments=".\MyApp.dll"
                stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout"
                hostingModel="inprocess" />
  </system.webServer>
</configuration>
```

Key parts:
- `processPath` + `arguments`: how to start your app (`dotnet MyApp.dll`, or `MyApp.exe` for self-contained apps).
- `hostingModel`: `inprocess` (default) or `outofprocess` (section 4).
- `stdoutLogEnabled`: turn on to capture startup crashes to a file.

### 🎯 Why Do We Need It?

Many companies run **Windows Server + IIS** for years and want ASP.NET Core apps to fit in with their existing tools: IIS Manager, app pools, Windows Authentication, SSL bindings, URL Rewrite, centralized monitoring. ANCM gives you that **without rewriting the app**: the same code runs on Kestrel in Docker and inside IIS on Windows.

ANCM also handles **process management**: it starts the app on the first request, restarts it if it crashes, and passes environment variables from `web.config`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** IIS is a **large office building** with security and reception. ANCM is the **adapter plug** that lets your foreign-made appliance (an ASP.NET Core app) plug into the building's sockets.

**Real project view:** an internal HR portal runs on Windows Server 2022 under IIS, uses **Windows Authentication** so employees are logged in automatically, and is deployed by copying the publish folder to `C:\inetpub\hr-portal`. The app pool is set to **No Managed Code**, because the .NET Core runtime is loaded by ANCM, not by the old .NET Framework CLR.

What goes wrong:
- **HTTP 500.19 / 500.21:** the Hosting Bundle isn't installed (IIS doesn't know `AspNetCoreModuleV2`). Install it and restart IIS.
- **HTTP 500.30 "In-process start failure":** the app crashed during startup (bad config, missing connection string). Turn on `stdoutLogEnabled` or check the Windows Event Log.
- **Locked DLLs on deploy:** IIS holds the files. Drop an `app_offline.htm` file in the folder to stop the app, copy files, then delete it.

### 💻 Code Examples

**Simplest example: publish for IIS.**

```powershell
dotnet publish -c Release -o C:\inetpub\myapp
# Output: the folder contains MyApp.dll, web.config, appsettings.json, ...
```

**Setting the environment and variables in web.config:**

```xml
<aspNetCore processPath="dotnet" arguments=".\MyApp.dll" hostingModel="inprocess">
  <environmentVariables>
    <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Staging" />
  </environmentVariables>
</aspNetCore>
```

**IIS-specific options in code:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure<IISServerOptions>(o =>
{
    o.MaxRequestBodySize = 50 * 1024 * 1024;   // in-process: IIS server limit (Kestrel limits don't apply)
    o.AutomaticAuthentication = true;          // pass Windows identity to the app
});

var app = builder.Build();
app.MapGet("/me", (HttpContext ctx) => ctx.User.Identity?.Name ?? "anonymous");
app.Run();
// Output (Windows Authentication on): CONTOSO\asha
```

### 📋 Methods Explained

| Item | What it does (plain words) |
|---|---|
| **.NET Hosting Bundle** ⭐ | Installer that adds the .NET runtime + ASP.NET Core runtime + ANCM to a Windows server. |
| `AspNetCoreModuleV2` | The native IIS module (ANCM) that starts and talks to your app. |
| `web.config` `<aspNetCore>` | Tells ANCM how to start the app and which hosting model to use. |
| App pool "No Managed Code" | The pool doesn't load the old .NET Framework CLR. |
| `app_offline.htm` | Drop it in the site folder to stop the app gracefully during deployment. |
| `IISServerOptions` | Settings for the in-process IIS server (body size, Windows auth). |
| `IISOptions` | Settings for IIS integration when out-of-process. |
| `stdoutLogEnabled` | Writes console output to a log file, for diagnosing startup crashes. |

### 🏢 Where It's Used in Real Projects

**1. Zero-surprise deployment script** for an IIS site:

```powershell
New-Item C:\inetpub\myapp\app_offline.htm -ItemType File   # app stops, files unlocked
dotnet publish -c Release -o C:\inetpub\myapp
Remove-Item C:\inetpub\myapp\app_offline.htm                # app starts on next request
```

**2. Intranet app with Windows Authentication:**

```csharp
builder.Services.AddAuthentication(Microsoft.AspNetCore.Server.IISIntegration.IISDefaults.AuthenticationScheme);
builder.Services.AddAuthorization();
```

Details are in [08-Security/01-Authentication-and-Authorization](../../08-Security/01-Authentication-and-Authorization/README.md).

### 🔑 Key Takeaway

IIS + **ANCM** (from the Hosting Bundle) + a generated **web.config** lets ASP.NET Core run on Windows IIS. Use app pool "No Managed Code".

**Memory hook:** "IIS needs an **adapter**: no Hosting Bundle, no ANCM, no app (500.19)."

---

## 4. Hosting Models, In-Process vs Out-of-Process

### 🧭 In a Nutshell

When an app runs under IIS, ANCM can host it in one of two ways:

| | ⭐ **In-process** (default since ASP.NET Core 3.0) | **Out-of-process** |
|---|---|---|
| Where your app runs | **Inside** the IIS worker process `w3wp.exe` | In a **separate** process (`dotnet MyApp.dll`) |
| Web server used | **IIS HTTP Server** (`IISHttpServer`), not Kestrel | **Kestrel** |
| How a request travels | IIS → your code (direct function calls) | IIS → HTTP over localhost → Kestrel → your code |
| Speed | Faster (no extra network hop) | Slower (extra hop) |
| IIS role | Host | **Reverse proxy** |

```mermaid
flowchart LR
    subgraph InProc["In-process"]
        R1["Request"] --> W1["w3wp.exe: IIS + ANCM + your app (IISHttpServer)"]
    end
    subgraph OutProc["Out-of-process"]
        R2["Request"] --> W2["w3wp.exe: IIS + ANCM"]
        W2 -->|"HTTP localhost:random port"| D2["dotnet.exe: Kestrel + your app"]
    end
```

### 🎯 Why Do We Need It?

The choice lets you trade **performance** against **isolation**:

- **In-process** gives you the **best throughput and lowest latency** on IIS, because there is no loopback HTTP call and no second process. Microsoft measured several times higher request throughput compared with out-of-process in its original benchmarks.
- **Out-of-process** gives you **process isolation** and identical behaviour to Linux/Docker (always Kestrel). A crash in the app doesn't take down the IIS worker, and the same Kestrel configuration works everywhere.

Before ASP.NET Core 2.2, **only** out-of-process existed, so every IIS-hosted app paid the extra hop. In-process was added to remove that cost.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a translator.**
- **In-process** is like the receptionist **speaking your language directly**: fast, but you share the same desk.
- **Out-of-process** is like the receptionist **phoning a colleague in another room**: an extra call each time, but each has their own room.

**Real project view:** most IIS deployments use in-process. Teams choose out-of-process when they need to run **several apps in one app pool** (in-process allows only one app per app pool), want exactly the same Kestrel behaviour as in Linux containers, or are tracking down issues specific to the IIS server implementation.

What goes wrong when people mix up the models:
- **Kestrel settings ignored:** in in-process mode, `ConfigureKestrel` limits do nothing, because Kestrel isn't used. Configure `IISServerOptions` instead.
- **Wrong process in monitoring:** in-process, your app's CPU and memory show up under `w3wp.exe`, not under `dotnet.exe`.
- **Wrong current directory:** in-process, the process's current directory is the IIS folder (`C:\Windows\System32\inetsrv`), so use `builder.Environment.ContentRootPath` (or `AppContext.BaseDirectory`), not relative paths.

### 💻 Code Examples

**Simplest example: choose the model in the .csproj** (it is written into `web.config` on publish):

```xml
<PropertyGroup>
  <TargetFramework>net9.0</TargetFramework>
  <AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>   <!-- or OutOfProcess -->
</PropertyGroup>
```

**Checking which model is running:**

```csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/host", () => new
{
    Process = System.Diagnostics.Process.GetCurrentProcess().ProcessName,
    Server  = app.Services.GetRequiredService<Microsoft.AspNetCore.Hosting.Server.IServer>().GetType().Name
});
app.Run();
// Output (in-process):     { "process": "w3wp",  "server": "IISHttpServer" }
// Output (out-of-process): { "process": "dotnet", "server": "KestrelServerImpl" }
// Output (dotnet run):     { "process": "MyApp", "server": "KestrelServerImpl" }
```

**What happens for one request, step by step (out-of-process):**
1. A browser sends `GET /orders` to IIS on port 443.
2. ANCM inside `w3wp.exe` makes sure `dotnet MyApp.dll` is running (starts it if needed) on a random local port it chose.
3. ANCM forwards the request over HTTP to `localhost:<port>`, adding `X-Forwarded-For` / `X-Forwarded-Proto` and a pairing token header.
4. Kestrel receives it; IIS integration middleware (added automatically) applies the forwarded headers and checks the token.
5. Your code answers; the response flows back through IIS to the browser.

In-process skips steps 2–4: IIS calls your code directly in the same process.

### 📋 Methods Explained

| Setting / API | What it does (plain words) |
|---|---|
| `<AspNetCoreHostingModel>` (csproj) ⭐ | Picks `InProcess` or `OutOfProcess`; written into `web.config` at publish. |
| `hostingModel="inprocess"` (web.config) | The same setting, directly in IIS config. |
| `IServer` | The server object running your app; its type shows which server is used. |
| `IISServerOptions` | In-process server settings. |
| `UseIISIntegration()` | Out-of-process plumbing (port, forwarded headers, token); added automatically by `CreateBuilder`. |
| `UseIIS()` | In-process server; also added automatically. |

### 🏢 Where It's Used in Real Projects

**1. Standard intranet app on IIS** keeps the default in-process for speed:

```xml
<AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>
```

**2. Several small apps sharing one app pool on a crowded server** use out-of-process:

```xml
<aspNetCore processPath="dotnet" arguments=".\ReportsApp.dll" hostingModel="outofprocess" />
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Hosting on IIS?"] -->|"No (Linux, Docker, Kubernetes)"| K["Kestrel, usually behind a reverse proxy or ingress"]
    A -->|"Yes"| B["Need several apps in one app pool, or identical Kestrel behaviour everywhere?"]
    B -->|"No"| I["In-process (default, fastest)"]
    B -->|"Yes"| O["Out-of-process (IIS as reverse proxy to Kestrel)"]
```

### 🔑 Key Takeaway

**In-process** = app inside `w3wp.exe`, IIS HTTP Server, fastest, default. **Out-of-process** = separate `dotnet` process with Kestrel, IIS is a reverse proxy, extra hop but more isolation.

**Memory hook:** "**In** = **in**side w3wp, no Kestrel. **Out** = **out**side, Kestrel behind IIS."

---

## Common Mistakes and Gotchas

### Kestrel, the Built-In Web Server

- Listening on `localhost` inside a container. The port is not reachable from outside the container.

```powershell
# ❌ Only reachable inside the container
ASPNETCORE_URLS=http://localhost:8080
# ✅ Reachable through the container's mapped port
ASPNETCORE_URLS=http://+:8080
```

- Expecting `launchSettings.json` URLs in production. That file is used only by `dotnet run` and Visual Studio.
- Forgetting the default ~30 MB body limit for uploads.

### Reverse Proxy

- Not calling `UseForwardedHeaders()`, or calling it **after** `UseHttpsRedirection` / authentication. Result: redirect loops, `http://` links, proxy IP in logs.
- Trusting forwarded headers from **anyone** (clearing `KnownProxies`/`KnownNetworks` carelessly). Attackers can then fake their IP.
- Forgetting to pass `X-Forwarded-Proto` from Nginx.

```csharp
// ❌ Redirection runs before the scheme is fixed: endless redirect behind TLS-terminating proxy
app.UseHttpsRedirection();
app.UseForwardedHeaders();

// ✅ Fix the request first
app.UseForwardedHeaders();
app.UseHttpsRedirection();
```

### IIS and the ASP.NET Core Module

- Not installing the **Hosting Bundle** (or installing IIS after it; then reinstall the bundle). Gives 500.19.
- Setting the app pool to a .NET CLR version instead of **No Managed Code**.
- Leaving `stdoutLogEnabled="true"` on forever. The log files grow without limit; turn it on only for diagnosis.

### Hosting Models, In-Process vs Out-of-Process

- Configuring Kestrel limits for an in-process app; use `IISServerOptions`.
- Using relative file paths in-process; the current directory is the IIS system folder. Use `ContentRootPath`.
- Trying to run two in-process apps in one app pool. Error 500.35; give each app its own pool.

---

## Try It Yourself

1. **(Easy)** Make an app listen on port 5050 three different ways: `--urls`, the `ASPNETCORE_URLS` environment variable, and `ConfigureKestrel`.
2. **(Easy)** Add an endpoint `/info` that returns the client IP and the request scheme. Then add forwarded headers so it would show the real values behind a proxy.
3. **(Medium)** Write the `web.config` `<aspNetCore>` element for a **self-contained** app `Shop.exe` that should run **out-of-process** in the `Staging` environment.

### Answers

1.
```powershell
dotnet run --urls "http://localhost:5050"
$env:ASPNETCORE_URLS = "http://localhost:5050"; dotnet run --no-launch-profile   # else the profile's URL wins
```
```csharp
builder.WebHost.ConfigureKestrel(o => o.ListenLocalhost(5050));
// Output (each way): Now listening on: http://localhost:5050
```

2.
```csharp
using Microsoft.AspNetCore.HttpOverrides;

var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<ForwardedHeadersOptions>(o =>
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto);

var app = builder.Build();
app.UseForwardedHeaders();
app.MapGet("/info", (HttpContext c) => $"{c.Connection.RemoteIpAddress} {c.Request.Scheme}");
app.Run();
// Output (direct): ::1 http
```

3.
```xml
<aspNetCore processPath=".\Shop.exe" arguments="" hostingModel="outofprocess"
            stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout">
  <environmentVariables>
    <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Staging" />
  </environmentVariables>
</aspNetCore>
```

---

## Interview Questions

### Q1. What is Kestrel? ⭐

> **Answer:** Kestrel is the default, cross-platform, high-performance web server built into ASP.NET Core. It listens on network ports, parses HTTP/1.1, HTTP/2 and HTTP/3 requests, and passes them into the app's middleware pipeline as `HttpContext` objects. It runs on Windows, Linux and macOS and is used in containers by default.

---

### Q2. What is a reverse proxy and why put one in front of Kestrel? ⭐

> **Answer:** A reverse proxy (IIS, Nginx, YARP, a cloud load balancer) receives client requests and forwards them to the app. It provides TLS termination, load balancing across instances, path- or host-based routing for many apps on one port, request filtering and protection from bad traffic, and sometimes caching and compression. Kestrel can face the internet directly, but a proxy is the common production setup.

---

### Q3. What is the difference between in-process and out-of-process hosting? ⭐

> **Answer:**

| | In-process | Out-of-process |
|---|---|---|
| Process | Inside `w3wp.exe` | Separate `dotnet` / `MyApp.exe` |
| Server | IIS HTTP Server | Kestrel |
| IIS role | Host | Reverse proxy |
| Performance | Faster (no loopback hop) | Slower |
| Default | Yes, since 3.0 | Only option before 2.2 |

---

### Q4. What is the ASP.NET Core Module (ANCM)? ⭐

> **Answer:** A native IIS module, installed by the .NET Hosting Bundle, that lets IIS run ASP.NET Core apps. It reads the `<aspNetCore>` section of `web.config`, starts and restarts the app process, and either hosts the app in-process or forwards requests to Kestrel out-of-process.

---

### Q5. Why do you need UseForwardedHeaders behind a proxy? ⭐

> **Answer:** Because the request that reaches Kestrel comes **from the proxy**, over plain HTTP. Without it, `RemoteIpAddress` is the proxy's IP and `Request.Scheme` is `http`, which breaks logging, rate limiting, HTTPS redirection and generated URLs. `UseForwardedHeaders` applies `X-Forwarded-For`/`-Proto`/`-Host` from **trusted** proxies. Place it first in the pipeline.

---

### Q6. How do you set the port and URL Kestrel listens on?

> **Answer:** With `--urls` on the command line, `ASPNETCORE_URLS` or (from .NET 8) `ASPNETCORE_HTTP_PORTS`/`ASPNETCORE_HTTPS_PORTS` environment variables, the `Kestrel:Endpoints` config section, `app.Urls.Add(...)`, or `builder.WebHost.ConfigureKestrel(o => o.ListenAnyIP(8080))`. Locally, `launchSettings.json` `applicationUrl` is used by `dotnet run`.

---

### Q7. Why should the IIS app pool use "No Managed Code"?

> **Answer:** That setting tells IIS not to load the .NET Framework CLR into the worker process. ASP.NET Core runs on the modern .NET runtime, which ANCM loads itself (in-process) or which runs in a separate process (out-of-process).

---

### Q8. Do Kestrel options apply when hosting in-process on IIS?

> **Answer:** **No.** In-process uses the IIS HTTP Server (`IISHttpServer`), not Kestrel, so `ConfigureKestrel` limits are ignored. Configure `IISServerOptions` (and IIS's own request filtering) instead.

---

### Q9. What is HTTP.sys and when would you use it?

> **Answer:** A Windows-only web server built on the kernel-mode `http.sys` driver. Use it for Windows-only apps that need kernel-mode Windows Authentication, port sharing between apps, or direct exposure without IIS. It can't be used with IIS and doesn't run on Linux.

---

### Q10. What does app_offline.htm do?

> **Answer:** When ANCM sees a file named `app_offline.htm` in the app folder, it shuts the app down gracefully and serves that file for every request. This unlocks the DLLs so you can copy a new version. Deleting the file starts the app again on the next request.

---

### Q11. What do HTTP 500.19, 500.30 and 500.35 usually mean on IIS?

> **Answer:** **500.19**: IIS can't read the config, typically the Hosting Bundle/ANCM is missing. **500.30**: in-process startup failure, the app threw during startup; check stdout logs or the Event Log. **500.35**: more than one in-process app in the same app pool.

---

### Q12. What is YARP?

> **Answer:** "Yet Another Reverse Proxy", a Microsoft open-source library for building reverse proxies and API gateways in ASP.NET Core. You configure routes and clusters (destinations) in config or code, and can add .NET middleware such as authentication, rate limiting or header transforms.

---

### Q13. Why is the default container port 8080 in .NET 8+?

> **Answer:** .NET 8 container images run as a **non-root** user for security, and non-root processes can't bind to ports below 1024 on Linux. So images set `ASPNETCORE_HTTP_PORTS=8080` instead of the old port 80.

---

Prev: [Program.cs, WebApplicationBuilder and Startup.cs](01-Program-cs-and-WebApplicationBuilder.md) · Next: [launchSettings.json, Environments and Configuration](03-launchSettings-Environments-and-Configuration.md)

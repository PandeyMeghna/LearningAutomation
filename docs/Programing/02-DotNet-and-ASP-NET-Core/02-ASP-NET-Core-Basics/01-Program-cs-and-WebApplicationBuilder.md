# Program.cs, WebApplicationBuilder and Startup.cs

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Program.cs and Top-Level Statements](#1-programcs-and-top-level-statements)
- [2. WebApplicationBuilder and WebApplication](#2-webapplicationbuilder-and-webapplication)
- [3. The Old Startup.cs Pattern](#3-the-old-startupcs-pattern)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every ASP.NET Core app has to answer the same questions when it starts: Which web server should listen for requests? Where do settings come from? Which services (database, email, caching) can classes ask for? In what order should each request be processed? In modern .NET, all of these answers live in **one file, `Program.cs`**, written with a helper called **`WebApplicationBuilder`**. Older apps (ASP.NET Core 2.x–5) split the same work across `Program.cs` and a **`Startup.cs`** class. You will see both styles in real jobs, and "walk me through Program.cs" is a very common interview opener.

This note covers:
- **Program.cs and top-level statements**: why the file has no `class Program` or `Main` method, and how it still runs.
- **WebApplicationBuilder and WebApplication**: the two phases of startup ("build the app", then "configure the pipeline and run it").
- **The old Startup.cs pattern**: `ConfigureServices` and `Configure`, the Generic Host, and how to migrate.

**Summary to remember:** `Program.cs` has two halves. **Before `builder.Build()`** you register services and settings on the **builder**. **After `Build()`** you set up the **request pipeline** (middleware and endpoints) on the **app**, then call `app.Run()`. `Startup.cs` did the same thing in two methods: `ConfigureServices` (= before Build) and `Configure` (= after Build).

**Before you read this:** basic C# ([01-CSharp/01-Basics](../../01-CSharp/01-Basics/README.md)) and how a .NET app runs ([CLR, IL, JIT and Managed Code](../01-Runtime-Fundamentals/01-CLR-IL-JIT-and-Managed-Code.md)). Dependency injection is explained in [DI, IoC, DIP and Injection Types](../03-Dependency-Injection/01-DI-IoC-DIP-and-Injection-Types.md), and middleware in [Request Pipeline, Use, Run, Map and Ordering](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md).

---

## 1. Program.cs and Top-Level Statements

### 🧭 In a Nutshell

`Program.cs` is the **entry point** of an ASP.NET Core app: the first code that runs when you start it. Since .NET 6 it uses **top-level statements** ⭐, a C# 9 feature that lets you write code directly in a file without wrapping it in `class Program { static void Main() { ... } }`. The compiler writes that wrapper for you behind the scenes.

```csharp
// Program.cs: the whole file for a working web app
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
// Output (browser at http://localhost:5000/): Hello World!
```

This style is called the **minimal hosting model** (introduced in .NET 6). "Hosting" means the code that starts the web server, loads settings and keeps the app alive.

### 🎯 Why Do We Need It?

It gives you **one place to read the whole startup story** from top to bottom: settings, services, middleware, endpoints, run. A new developer can open one short file and understand how the app is wired.

It removes pain from the older style: two files (`Program.cs` + `Startup.cs`), a `Main` method full of nested lambdas, and methods that ASP.NET Core found **by naming convention** (no interface), which confused beginners. Small APIs that used to need ~60 lines of ceremony now need 4.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: opening a restaurant for the day.**
- **Before opening** (before `Build()`): you hire staff and stock the kitchen. That is registering services.
- **Lock the staff list** (`Build()`): nobody new is hired once the doors open.
- **Set the service flow** (after `Build()`): guests are greeted, then seated, then served, in that order. That is the middleware pipeline.
- **Open the doors** (`app.Run()`): start accepting guests and keep going until closing time.

**Real project view:** in a real API, `Program.cs` is often 50–150 lines. Teams keep it readable by moving groups of registrations into **extension methods** such as `builder.Services.AddPersistence(builder.Configuration)`.

What goes wrong if done badly:
- **Unreadable startup:** a 600-line `Program.cs` where nobody can find where a service is registered. Fix with extension methods per feature.
- **Hidden ordering bugs:** middleware added in the wrong order (for example `UseAuthorization` before `UseAuthentication`) silently breaks security. The file reads top-to-bottom, and so does the pipeline.

### 💻 Code Examples

**Simplest example:** shown above, four lines.

**What the compiler actually generates** from top-level statements (simplified):

```csharp
// You never write this; the compiler does.
internal partial class Program
{
    private static void Main(string[] args)   // 'args' is why CreateBuilder(args) compiles
    {
        var builder = WebApplication.CreateBuilder(args);
        var app = builder.Build();
        app.MapGet("/", () => "Hello World!");
        app.Run();
    }
}
```

**A realistic Program.cs, explained step by step:**

```csharp
var builder = WebApplication.CreateBuilder(args);          // 1

// 2. Register services (the DI container)
builder.Services.AddControllers();
builder.Services.AddOpenApi();                              // .NET 9+
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();                                  // 3

// 4. Configure the request pipeline (middleware order matters)
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();

// 5. Map endpoints
app.MapControllers();
app.MapGet("/health", () => Results.Ok("Healthy"));

app.Run();                                                  // 6
// Output (GET /health): "Healthy"
```

1. `CreateBuilder(args)` sets up defaults: Kestrel web server, configuration from `appsettings.json` + environment variables + command line, console logging, and an empty DI container.
2. You add services to `builder.Services`. Nothing is created yet; you are only writing the "menu".
3. `Build()` locks the service list and creates the **service provider** (the object that hands out services).
4. `Use...` calls add **middleware**, small components that every request passes through in order.
5. `Map...` calls add **endpoints**, the code that finally answers a specific URL.
6. `Run()` starts the server and **blocks** (waits) until the app is shut down.

**Async entry point:** top-level statements can use `await` directly; the compiler then generates `async Task Main`.

```csharp
var app = WebApplication.CreateBuilder(args).Build();
await SeedDatabaseAsync(app.Services);   // allowed: top-level await
await app.RunAsync();
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `WebApplication.CreateBuilder(args)` ⭐ | Creates the builder with sensible defaults (Kestrel, config, logging, DI). |
| `builder.Build()` ⭐ | Freezes the service list and creates the `WebApplication`. |
| `app.Run()` | Starts the server and waits until shutdown. |
| `app.RunAsync()` | Same, but returns a `Task` you can `await`. |
| `app.Run("http://localhost:6000")` | Starts and listens on the given URL. |
| `args` | The command-line arguments; passing them lets `--urls` or `--environment` override settings. |

### 🏢 Where It's Used in Real Projects

**1. Keeping Program.cs short with extension methods.** Each feature owns its registrations.

```csharp
// Program.cs
builder.Services.AddPersistence(builder.Configuration)
                .AddMessaging(builder.Configuration);

// Persistence/PersistenceExtensions.cs
public static class PersistenceExtensions
{
    public static IServiceCollection AddPersistence(this IServiceCollection services, IConfiguration config)
    {
        services.AddDbContext<AppDbContext>(o => o.UseSqlServer(config.GetConnectionString("Default")));
        services.AddScoped<IOrderRepository, OrderRepository>();
        return services;   // return it so calls can be chained
    }
}
```

**2. Integration tests need to "see" Program.** `WebApplicationFactory<Program>` starts your real app in memory for tests. Because the generated `Program` class is `internal`, in .NET 9 and earlier you add one line at the bottom of `Program.cs` (newer SDKs can generate it for you):

```csharp
app.Run();

public partial class Program { }   // makes Program visible to the test project
```

### 🔑 Key Takeaway

`Program.cs` is the entry point; top-level statements hide the `Main` method. Read it in order: **builder → services → Build → middleware → endpoints → Run**.

**Memory hook:** "**B**uild the team, **B**uild() the app, **U**se the pipeline, **M**ap the routes, **R**un" → "**B**ig **B**ears **U**sually **M**unch **R**aspberries."

---

## 2. WebApplicationBuilder and WebApplication

### 🧭 In a Nutshell

Startup has **two objects for two phases**:

| Phase | Object | You use it to... |
|---|---|---|
| ⭐ Setup (before `Build()`) | `WebApplicationBuilder` | Register **services**, add **configuration** sources, set up **logging**, tune the **host and web server**. |
| ⭐ Running (after `Build()`) | `WebApplication` | Add **middleware**, map **endpoints**, read services, and **run** the app. |

```mermaid
flowchart LR
    A["WebApplication.CreateBuilder(args)"] --> B["WebApplicationBuilder: Services, Configuration, Logging, Environment, Host, WebHost"]
    B -->|"Build()"| C["WebApplication: Use..., Map..., Services, Run()"]
    C --> D["Kestrel listening for requests"]
```

`WebApplication` is several things at once: it is the **host** (it starts and stops the app), the **application builder** (`IApplicationBuilder`, for middleware) and the **endpoint route builder** (`IEndpointRouteBuilder`, for `MapGet` and friends).

### 🎯 Why Do We Need It?

The split gives you a **safe, predictable order**: all services must be known before the first request can ask for one. After `Build()` the container is fixed, so a request can never see a "half-registered" app.

It also gives you **one object per job with good defaults**. Before .NET 6 you had to combine `Host.CreateDefaultBuilder`, `ConfigureWebHostDefaults`, `ConfigureAppConfiguration`, `ConfigureLogging` and a `Startup` class. Now `builder.Configuration`, `builder.Logging` and `builder.Services` are plain properties you can use directly, and configuration values are available immediately while you register services.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: building a car vs driving it.**
- The **builder** is the **factory line**: you choose the engine (Kestrel), fit parts (services) and load the manual (configuration).
- `Build()` is the car **leaving the factory**: you can't add a new engine now.
- `WebApplication` is the **car on the road**: you decide the route (middleware and endpoints) and turn the key (`Run()`).

**Real project view:** a typical microservice reads its database connection string from `builder.Configuration` while registering `DbContext`, adds Serilog via `builder.Host`, sets Kestrel limits through `builder.WebHost`, and after `Build()` runs database migrations using `app.Services` before calling `Run()`.

What goes wrong if you mix the phases:
- Calling `builder.Services.Add...` **after** `Build()` throws `InvalidOperationException` ("The service collection cannot be modified because it is read-only").
- Resolving a **scoped** service (like `DbContext`) directly from `app.Services` fails, because there is no request scope at startup. You must create a scope first (see [IServiceProvider, Scopes and Keyed Services](../03-Dependency-Injection/03-IServiceProvider-Scopes-and-Keyed-Services.md)).

### 💻 Code Examples

**Simplest example: using each builder property.**

```csharp
var builder = WebApplication.CreateBuilder(args);

Console.WriteLine(builder.Environment.EnvironmentName);        // Output: Development
Console.WriteLine(builder.Configuration["AllowedHosts"]);      // Output: *

builder.Logging.AddDebug();                                     // add a logging provider
builder.Services.AddSingleton(TimeProvider.System);             // add a service

var app = builder.Build();
app.MapGet("/time", (TimeProvider clock) => clock.GetUtcNow());
app.Run();
```

**Fuller example: tuning the host, using services at startup, and lifetime events.**

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Web server (Kestrel) settings
builder.WebHost.ConfigureKestrel(o => o.Limits.MaxRequestBodySize = 10 * 1024 * 1024);  // 10 MB

// 2. Generic host settings (used by many libraries, e.g. Serilog's UseSerilog)
builder.Host.UseDefaultServiceProvider(o => o.ValidateScopes = true);

// 3. Services, using configuration right away
string cs = builder.Configuration.GetConnectionString("Default")!;
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(cs));

var app = builder.Build();

// 4. Use services at startup: create a scope for scoped services
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
}

// 5. React to start/stop events
app.Lifetime.ApplicationStarted.Register(() => app.Logger.LogInformation("App started"));
app.Lifetime.ApplicationStopping.Register(() => app.Logger.LogInformation("App stopping"));

app.MapGet("/", () => "Ready");
await app.RunAsync();
// Output (log): App started
```

Step by step:
1. `builder.WebHost` is for **web-server-level** settings: Kestrel options, URLs.
2. `builder.Host` is for **generic-host-level** settings that also apply to non-web apps: DI options, host extensions from libraries.
3. `builder.Configuration` is readable immediately, so you can pass values into registrations.
4. `app.Services` is the root service provider. Scoped services need `CreateScope()`.
5. `app.Lifetime` (`IHostApplicationLifetime`) lets you hook into startup and graceful shutdown.

**Other builder flavours:**

```csharp
var slim  = WebApplication.CreateSlimBuilder(args);   // .NET 8+: fewer defaults, smaller, Native AOT friendly
var empty = WebApplication.CreateEmptyBuilder(new()); // .NET 8+: nothing preconfigured, you add everything
```

### 📋 Methods Explained

**`WebApplicationBuilder`**

| Method / Property | What it does (plain words) |
|---|---|
| `Services` ⭐ | The list of services for dependency injection (`IServiceCollection`). |
| `Configuration` ⭐ | All settings, merged from every source (`ConfigurationManager`, readable and writable). |
| `Environment` | Environment name and paths (`IWebHostEnvironment`: `EnvironmentName`, `ContentRootPath`, `WebRootPath`). |
| `Logging` | Add or remove logging providers and filters (`ILoggingBuilder`). |
| `Host` | Generic-host settings and library hooks (`ConfigureHostBuilder`). |
| `WebHost` | Web-server settings: Kestrel, URLs (`ConfigureWebHostBuilder`). |
| `Build()` | Creates the `WebApplication`; after this, `Services` is read-only. |

**`WebApplication`**

| Method / Property | What it does (plain words) |
|---|---|
| `Use...()` (e.g. `UseHttpsRedirection`) | Adds middleware to the pipeline, in the order you call them. |
| `Map...()` (e.g. `MapGet`, `MapControllers`) | Adds endpoints that answer specific URLs. |
| `Services` | The root service provider, to resolve services at startup. |
| `Configuration`, `Environment`, `Logger` | Same settings, environment and a ready-to-use logger. |
| `Lifetime` | Start/stopping/stopped events (`IHostApplicationLifetime`). |
| `Urls` | The URLs the server will listen on; you can add to it before `Run()`. |
| `Run()` / `RunAsync()` / `StartAsync()` / `StopAsync()` | Run and wait, or start and stop manually (useful in tests). |

**What `CreateBuilder` sets up for you by default:**

| Area | Default |
|---|---|
| Web server | Kestrel (or IIS in-process when hosted in IIS) |
| Configuration | `appsettings.json` → `appsettings.{Environment}.json` → user secrets (Development only) → environment variables → command line |
| Logging | Console, Debug, EventSource (and EventLog on Windows), filtered by the `Logging` section |
| DI | Microsoft's built-in container, with scope validation in Development |
| Content root | The current directory; web root = `wwwroot` |

### 🏢 Where It's Used in Real Projects

**1. Seeding data and running migrations at startup** (common in dev and small apps):

```csharp
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var seeder = scope.ServiceProvider.GetRequiredService<DataSeeder>();
    await seeder.SeedAsync();
}
app.Run();
```

**2. Choosing the port inside a container** without changing code:

```csharp
var app = builder.Build();
app.Urls.Add("http://0.0.0.0:8080");   // or set ASPNETCORE_HTTP_PORTS=8080 in the Dockerfile
app.Run();
```

### 🤔 Which One Should I Use?

| Builder | Defaults | Use it when |
|---|---|---|
| ⭐ `WebApplication.CreateBuilder` | Everything (config, logging, IIS, HTTPS, static web assets) | Almost all web apps and APIs |
| `WebApplication.CreateSlimBuilder` | Minimal set, no IIS integration or HTTPS by default | [Native AOT](../01-Runtime-Fundamentals/05-Native-AOT.md), tiny microservices, fast cold start |
| `WebApplication.CreateEmptyBuilder` | Nothing | You want total control over every piece |
| `Host.CreateApplicationBuilder` | Host without a web server | Worker services and console apps (see [Background Services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md)) |

### 🔑 Key Takeaway

`WebApplicationBuilder` = **setup phase** (services, config, logging, host). `WebApplication` = **running phase** (middleware, endpoints, run). `Build()` is the one-way door between them.

**Rule of thumb:** "**Add** on the builder, **Use** and **Map** on the app."

---

## 3. The Old Startup.cs Pattern

### 🧭 In a Nutshell

From ASP.NET Core 1.0 to 5.0, startup was split in two files:

- **`Program.cs`** created and ran the **host** (the object that owns the server, config, logging and DI).
- **`Startup.cs`** had two methods that ASP.NET Core called **by convention** (by name, without an interface):
  - ⭐ `ConfigureServices(IServiceCollection services)`: register services. Same as `builder.Services...` today.
  - ⭐ `Configure(IApplicationBuilder app, IWebHostEnvironment env)`: build the middleware pipeline. Same as the code after `Build()` today.

```mermaid
flowchart LR
    subgraph Old[".NET Core 3.1 / 5"]
        P1["Program.Main"] --> H1["Host.CreateDefaultBuilder + UseStartup&lt;Startup&gt;"]
        H1 --> S1["Startup.ConfigureServices"]
        S1 --> S2["Startup.Configure"]
    end
    subgraph New[".NET 6+"]
        P2["Program.cs top-level"] --> B2["builder.Services..."]
        B2 --> A2["app.Use... / app.Map..."]
    end
```

### 🎯 Why Do We Need It?

You need to know it because **a lot of production code still uses it**: apps that started on .NET Core 3.1 or 5 and were upgraded without rewriting `Program.cs`. It still compiles and runs on .NET 8/9/10, and many tutorials and Stack Overflow answers use it. Interviewers like asking "what replaced Startup.cs and why?".

Its idea was sound (separate "what services exist" from "how requests flow"), but it caused pain: two files for one job, magic method names, a separate `IConfiguration` constructor injection just to read settings, and confusing nested lambdas in `Main`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a two-page form vs a one-page form.** The old way was a form where page 1 (Startup.ConfigureServices) lists your staff and page 2 (Startup.Configure) lists your daily routine, stapled to a cover letter (Program.Main). The new way prints both lists on one page in the same order. Same information, less flipping.

**Real project view:** when you join a team with a .NET Core 3.1 app now on .NET 8, you will often find the old `Startup.cs` still in use. You don't **have** to migrate; it is supported. Teams usually migrate when they touch startup anyway, to unify with newer services and docs.

What goes wrong in mixed setups:
- Calling `builder.WebHost.UseStartup<Startup>()` on a `WebApplicationBuilder` throws `NotSupportedException`. The minimal host doesn't support `UseStartup`.
- Registering a service in **both** `Startup.ConfigureServices` and `Program.cs` during a half-done migration gives duplicate registrations and "last one wins" surprises.

### 💻 Code Examples

**Simplest example: the classic .NET Core 3.1 / 5 template.**

```csharp
// Program.cs (old)
public class Program
{
    public static void Main(string[] args) =>
        CreateHostBuilder(args).Build().Run();

    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(web => web.UseStartup<Startup>());
}

// Startup.cs (old)
public class Startup
{
    public Startup(IConfiguration configuration) => Configuration = configuration;
    public IConfiguration Configuration { get; }

    public void ConfigureServices(IServiceCollection services)       // "before Build()"
    {
        services.AddControllers();
        services.AddScoped<IOrderService, OrderService>();
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)   // "after Build()"
    {
        if (env.IsDevelopment()) app.UseDeveloperExceptionPage();
        app.UseRouting();
        app.UseAuthorization();
        app.UseEndpoints(endpoints => endpoints.MapControllers());
    }
}
// Output (GET /api/orders): same behaviour as the modern version
```

**The same app in .NET 6+ style:**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();
if (app.Environment.IsDevelopment()) app.UseDeveloperExceptionPage();  // on by default in Development since .NET 6
app.UseAuthorization();
app.MapControllers();     // no UseRouting/UseEndpoints needed: WebApplication adds them for you
app.Run();
```

**Keeping your Startup class while moving to the new host** (a gentle migration step):

```csharp
var builder = WebApplication.CreateBuilder(args);

var startup = new Startup(builder.Configuration);
startup.ConfigureServices(builder.Services);          // call it yourself

var app = builder.Build();
startup.Configure(app, app.Environment);              // WebApplication is an IApplicationBuilder
app.Run();
```

Step by step:
1. You create `Startup` manually instead of letting `UseStartup` do it.
2. `ConfigureServices` receives the builder's service collection, so every registration lands in the same place.
3. `Configure` receives the `WebApplication`, which implements `IApplicationBuilder`, so the old pipeline code works unchanged.
4. Later, you can inline both methods into `Program.cs` and delete `Startup.cs`.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Host.CreateDefaultBuilder(args)` | Creates the **Generic Host** builder with default config and logging (old style). |
| `ConfigureWebHostDefaults(...)` | Adds Kestrel/IIS and web defaults to that host. |
| `UseStartup<Startup>()` | Tells the host which class has `ConfigureServices` and `Configure`. |
| `Startup.ConfigureServices(IServiceCollection)` | Registers services. Found by name. |
| `Startup.Configure(IApplicationBuilder, ...)` | Builds the middleware pipeline. Extra parameters (like `ILogger<Startup>`) are injected. |
| `Configure{Env}Services` / `Configure{Env}` | Optional versions per environment, e.g. `ConfigureDevelopmentServices`. |
| `UseRouting()` + `UseEndpoints(...)` | Old explicit routing pair; `WebApplication` adds them automatically now. |

**History in one table:**

| Version | Startup style |
|---|---|
| ASP.NET Core 1.x–2.x | `WebHost.CreateDefaultBuilder(args).UseStartup<Startup>()` (Web Host) |
| ASP.NET Core 3.0–5.0 | `Host.CreateDefaultBuilder(args).ConfigureWebHostDefaults(...)` (Generic Host) + `Startup` |
| ⭐ .NET 6+ | `WebApplication.CreateBuilder(args)` (minimal hosting), no `Startup` |

### 🏢 Where It's Used in Real Projects

**1. Upgraded enterprise apps.** A bank's internal API moved from .NET Core 3.1 to .NET 8 by changing the target framework only; the `Startup` class stayed. This is fine and supported.

```xml
<!-- Only this changed in the .csproj -->
<TargetFramework>net8.0</TargetFramework>
```

**2. Environment-specific startup methods** (old style, still seen in legacy code):

```csharp
public class Startup
{
    public void ConfigureDevelopmentServices(IServiceCollection services)   // used only in Development
        => services.AddSingleton<IEmailSender, FakeEmailSender>();

    public void ConfigureServices(IServiceCollection services)              // used in other environments
        => services.AddSingleton<IEmailSender, SmtpEmailSender>();

    public void Configure(IApplicationBuilder app) { /* ... */ }
}
```

The modern equivalent is a simple `if (builder.Environment.IsDevelopment())`.

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Starting a new app?"] -->|"Yes"| B["Use WebApplication.CreateBuilder in Program.cs"]
    A -->|"No, existing app with Startup.cs"| C["Is startup code changing a lot?"]
    C -->|"No"| D["Keep Startup.cs, it is supported"]
    C -->|"Yes"| E["Migrate: call Startup methods from the new builder, then inline them"]
```

### 🔑 Key Takeaway

`Startup.ConfigureServices` = `builder.Services`; `Startup.Configure` = everything after `builder.Build()`. Minimal hosting merged them into one file, but the two-phase idea is the same.

**Memory hook:** "Old: **two files, two methods**. New: **one file, one Build() line** between them."

---

## Common Mistakes and Gotchas

### Program.cs and Top-Level Statements

- Putting code **after** `app.Run()` and expecting it to run before requests. `Run()` blocks until shutdown, so that code runs only when the app stops.
- Only one file in a project may have top-level statements. A second one gives error CS8802.
- Letting `Program.cs` grow huge. Group registrations into `AddXyz()` extension methods.

```csharp
// ❌ Never runs while the app is serving requests
app.Run();
app.MapGet("/late", () => "too late");

// ✅ Map everything before Run()
app.MapGet("/late", () => "on time");
app.Run();
```

### WebApplicationBuilder and WebApplication

- Registering services after `Build()`. The service collection is read-only by then.
- Resolving a scoped service (like `DbContext`) from `app.Services` without a scope.

```csharp
// ❌ InvalidOperationException: Cannot resolve scoped service from root provider
var db = app.Services.GetRequiredService<AppDbContext>();

// ✅ Create a scope first
using var scope = app.Services.CreateScope();
var db2 = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

- Confusing `builder.Host` (generic host, DI, libraries like Serilog) and `builder.WebHost` (Kestrel, URLs).

### The Old Startup.cs Pattern

- Calling `builder.WebHost.UseStartup<Startup>()` on the new builder. It throws `NotSupportedException`; call the methods yourself instead.
- Copying old `UseRouting()` / `UseEndpoints()` code into a minimal app without need. `WebApplication` adds routing automatically; extra calls only matter for special ordering.
- Assuming you **must** migrate when upgrading .NET. You don't; the old pattern still works.

---

## Try It Yourself

1. **(Easy)** Create a minimal app with two endpoints: `/` returns `"Home"` and `/env` returns the current environment name.
2. **(Easy)** Register a singleton `GreetingService` with a method `Greet(string name)` and use it from an endpoint `/hello/{name}`.
3. **(Medium)** Take this old `Startup` class and rewrite it as a single .NET 8 `Program.cs`:

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services) => services.AddControllers();
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment()) app.UseDeveloperExceptionPage();
        app.UseHttpsRedirection();
        app.UseRouting();
        app.UseEndpoints(e => e.MapControllers());
    }
}
```

### Answers

1.
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Home");
app.MapGet("/env", (IWebHostEnvironment env) => env.EnvironmentName);

app.Run();
// Output (GET /env): Development
```

2.
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<GreetingService>();
var app = builder.Build();

app.MapGet("/hello/{name}", (string name, GreetingService g) => g.Greet(name));
app.Run();
// Output (GET /hello/Asha): Hello, Asha!

public class GreetingService
{
    public string Greet(string name) => $"Hello, {name}!";
}
```

3.
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
if (app.Environment.IsDevelopment()) app.UseDeveloperExceptionPage();  // optional: already on in Development
app.UseHttpsRedirection();
app.MapControllers();          // replaces UseRouting + UseEndpoints
app.Run();
```

---

## Interview Questions

### Q1. What does Program.cs do in an ASP.NET Core app? ⭐

> **Answer:** It is the **entry point**. It creates the host with `WebApplication.CreateBuilder`, registers services in the DI container, builds the app, configures the middleware pipeline and endpoints, and calls `app.Run()` to start the web server and wait for requests.

---

### Q2. What are top-level statements, and where is the Main method? ⭐

> **Answer:** Top-level statements (C# 9) let you write code directly in a file without a class or `Main`. The compiler generates a hidden `Program` class with a `Main(string[] args)` method around your code. That is why `args` is available, and why `await` works (it generates `async Task Main`).

---

### Q3. What is the difference between WebApplicationBuilder and WebApplication? ⭐

> **Answer:** `WebApplicationBuilder` is the **setup phase**: `Services`, `Configuration`, `Logging`, `Environment`, `Host`, `WebHost`. `WebApplication` is the **running phase**, created by `Build()`: it adds middleware (`Use...`), maps endpoints (`Map...`), exposes the built `Services`, and runs the app.

| | WebApplicationBuilder | WebApplication |
|---|---|---|
| When | Before `Build()` | After `Build()` |
| Main job | Register services, config, logging | Pipeline, endpoints, run |
| Can add services? | Yes | No (read-only) |

---

### Q4. What does WebApplication.CreateBuilder(args) configure by default?

> **Answer:** Kestrel as the web server (plus IIS integration), configuration from `appsettings.json`, `appsettings.{Environment}.json`, user secrets in Development, environment variables and command-line args; console/debug/event-source logging; the built-in DI container; and `wwwroot` as the web root.

---

### Q5. What was Startup.cs, and what replaced it? ⭐

> **Answer:** In ASP.NET Core 1–5, `Startup.cs` had `ConfigureServices` (register services) and `Configure` (build the middleware pipeline), called by the host through `UseStartup<Startup>()`. In .NET 6 the **minimal hosting model** replaced it: `builder.Services` replaces `ConfigureServices`, and the code after `builder.Build()` replaces `Configure`. The old pattern still works with the Generic Host.

---

### Q6. Why are ConfigureServices and Configure separate methods?

> **Answer:** Because they run in two different phases. All services must be registered **before** the service provider is built; the pipeline is configured **after**, and its middleware may use those services. The new model keeps the same split, with `Build()` as the boundary.

---

### Q7. Can you add a service after builder.Build()?

> **Answer:** **No.** After `Build()` the `IServiceCollection` is read-only, and adding to it throws `InvalidOperationException`. Register everything on `builder.Services` before building.

---

### Q8. How do you resolve a scoped service such as DbContext at startup?

> **Answer:** Create a scope from the root provider, then resolve from the scope, and dispose it when done:

```csharp
using var scope = app.Services.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
await db.Database.MigrateAsync();
```

> Resolving it straight from `app.Services` fails (with scope validation on) or creates a captive dependency. See [Service Lifetimes and Captive Dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).

---

### Q9. What is the difference between builder.Host and builder.WebHost?

> **Answer:** `builder.Host` configures the **Generic Host**, which every .NET hosted app has (DI options, host-level extensions like `UseSerilog`, Windows service support). `builder.WebHost` configures **web-specific** parts: the server (Kestrel options), URLs and web host settings.

---

### Q10. What are CreateSlimBuilder and CreateEmptyBuilder for?

> **Answer:** Both arrived in .NET 8. `CreateSlimBuilder` sets up only the essentials (no IIS integration, no HTTPS or HTTP/3 by default, fewer config sources), which makes the app smaller and is recommended for **Native AOT**. `CreateEmptyBuilder` sets up nothing, for full manual control.

---

### Q11. Why do integration tests often need "public partial class Program { }"?

> **Answer:** `WebApplicationFactory<Program>` needs to reference the `Program` class, but the compiler generates it as `internal` for top-level statements. Declaring `public partial class Program { }` makes it public so the test project can see it. Newer SDKs can generate this declaration automatically.

---

### Q12. Does app.Run() return immediately?

> **Answer:** No. `Run()` starts the server and **blocks** until the app shuts down (Ctrl+C, SIGTERM from Docker/Kubernetes, IIS recycle). Code after it runs only during shutdown. Use `StartAsync()` if you need to start without blocking, for example in tests.

---

Next: [Hosting Models, Kestrel, IIS and Reverse Proxy](02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md)

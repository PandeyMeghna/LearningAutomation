# .NET Versions: Framework vs Core vs .NET 5+, LTS and STS

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. .NET Framework vs .NET Core vs .NET 5 and Later](#1-net-framework-vs-net-core-vs-net-5-and-later)
- [2. LTS vs STS Releases](#2-lts-vs-sts-releases)
- [3. What Is New per Version](#3-what-is-new-per-version)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

".NET" is not one product with one version number. Over 20+ years Microsoft has shipped **.NET Framework** (Windows only), then rebuilt the platform as **.NET Core** (cross-platform, open source), and then merged everything into one line simply called **.NET 5, 6, 7, 8, 9, 10...**. Every real job involves this history: you may maintain a .NET Framework 4.8 app, migrate it to .NET 10, and have to explain to your manager why the team should pick an LTS release. Interviewers love this topic because it shows whether you understand the platform you work on, not just the syntax.

This note covers:
- **.NET Framework vs .NET Core vs .NET 5+**: what each one is, why the rewrite happened, and where .NET Standard fits.
- **LTS vs STS**: how long each release is supported and how to choose.
- **What's new per version**: the headline features from .NET Core 3.1 to .NET 10 that interviewers ask about.

**Summary to remember:** **.NET Framework** = old, Windows-only, finished at 4.8.1 (still supported, no new features). **.NET Core** = the cross-platform rewrite (1.0 to 3.1). **.NET 5+** = the unified future (Core renamed, "Core" dropped). A new major version ships every **November**; **even numbers are LTS** (3 years of support), **odd numbers are STS** (24 months since .NET 9; 18 months before).

**Before you read this:** [CLR, CTS, CLS, IL, JIT and Managed Code](01-CLR-IL-JIT-and-Managed-Code.md) and [Assemblies: DLL vs EXE and the GAC](02-Assemblies-DLL-EXE-and-GAC.md).

---

## 1. .NET Framework vs .NET Core vs .NET 5 and Later

### 🧭 In a Nutshell

| | ⭐ .NET Framework | ⭐ .NET Core | ⭐ .NET 5+ ("modern .NET") |
|---|---|---|---|
| Years | 2002 to 2019 (4.8), 4.8.1 in 2022 | 2016 to 2019 (1.0 to 3.1) | 2020 onwards (5, 6, 7, 8, 9, 10...) |
| Platforms | Windows only | Windows, Linux, macOS | Windows, Linux, macOS, plus mobile, WebAssembly |
| Open source | Reference source only | Yes (GitHub) | Yes |
| Installed how | Part of Windows, one per machine | Side by side, per app possible | Side by side, per app possible |
| Web stack | ASP.NET (Web Forms, MVC 5, Web API 2) on IIS | ASP.NET Core on Kestrel | ASP.NET Core on Kestrel |
| New features | None (only security fixes) | Ended at 3.1 | Yes, every year |
| Performance | Good | Much faster | Fastest, improves every release |

**Why "5" and not "Core 4"?** Microsoft skipped 4 so nobody would confuse it with .NET Framework 4.x, and dropped "Core" because there was now only one .NET going forward. (ASP.NET Core and EF Core **kept** the "Core" name.)

**.NET Standard** is a **specification** (a list of APIs), not a runtime. A library that targets .NET Standard 2.0 runs on .NET Framework 4.6.1+, .NET Core 2.0+ and .NET 5+. It was the bridge between the two worlds; for new code you target `net8.0`/`net10.0` directly instead.

```mermaid
flowchart LR
    F[".NET Framework 1.0 - 4.8.1 (Windows only)"] -.->|"maintenance only"| X["Supported with Windows, no new features"]
    C[".NET Core 1.0 - 3.1 (cross-platform)"] --> N5[".NET 5 (2020)"]
    N5 --> N6[".NET 6 LTS"] --> N7[".NET 7"] --> N8[".NET 8 LTS"] --> N9[".NET 9"] --> N10[".NET 10 LTS"]
    S[".NET Standard 2.0"] -.->|"libraries shared by both"| F
    S -.-> C
```

### 🎯 Why Do We Need It?

The move to .NET Core and .NET 5+ gives you:

1. **Cross-platform hosting.** Run on cheap Linux servers and in Docker/Kubernetes, not only on Windows/IIS.
2. **Performance.** ASP.NET Core is many times faster than classic ASP.NET; each release adds more (Span, tiered JIT, Dynamic PGO, Native AOT).
3. **Side-by-side versions.** App A can run on .NET 8 and app B on .NET 10 on the same server. With .NET Framework, upgrading the machine's 4.x upgraded every app on it.
4. **Open, modern, modular.** Open-source development, NuGet-delivered pieces, a built-in DI container, a single CLI (`dotnet`).

.NET Framework couldn't get there: it was tied to Windows, shipped inside the OS, and so much depended on it that big changes would break millions of apps. A clean rewrite was the only path.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an old house vs a new modular building.**
- **.NET Framework** is a solid **old house**: still lived in, still maintained (the roof gets fixed), but no new rooms will be added and it can only stand on one plot of land (Windows).
- **.NET Core** was the **prototype of a modular building** that can be put up anywhere.
- **.NET 5+** is that modular building **in full production**, with a new improved floor added every year.

**Real project view:** a bank has a .NET Framework 4.8 MVC 5 app on IIS and a few WCF services. New services are written in .NET 10 and deployed in Linux containers. The old app is migrated piece by piece (strangler-fig pattern: put a new front in place and move routes over one at a time), using the **.NET Upgrade Assistant** and shared libraries that target **.NET Standard 2.0** during the transition.

What goes wrong if done carelessly:
- **"Big bang" rewrite:** months of work with nothing shipped, and the old app keeps changing underneath you.
- **Assuming everything ports:** Web Forms, WCF server and `System.Web` (`HttpContext.Current`) do not exist in modern .NET. Plan replacements (Razor Pages/Blazor, CoreWCF or gRPC, ASP.NET Core middleware). See [08-Legacy-ASP-NET](../08-Legacy-ASP-NET/README.md).

### 💻 Code Examples

**Simplest example: which .NET am I running on?**

```csharp
using System.Runtime.InteropServices;

Console.WriteLine(RuntimeInformation.FrameworkDescription);
// Output on .NET 10:            .NET 10.0.0
// Output on .NET Framework 4.8: .NET Framework 4.8.9221.0
Console.WriteLine(Environment.Version);
// Output on .NET 10: 10.0.0
```

**Target frameworks look different for each family** (the `TargetFramework` moniker, or TFM):

```xml
<TargetFramework>net48</TargetFramework>          <!-- .NET Framework 4.8 -->
<TargetFramework>netcoreapp3.1</TargetFramework>  <!-- .NET Core 3.1 -->
<TargetFramework>netstandard2.0</TargetFramework> <!-- .NET Standard 2.0 library -->
<TargetFramework>net10.0</TargetFramework>        <!-- .NET 10 -->
```

**A library shared during a migration**, compiled for both worlds, with code that differs per target:

```xml
<PropertyGroup>
  <TargetFrameworks>net48;net10.0</TargetFrameworks>  <!-- note the plural -->
</PropertyGroup>
```

```csharp
public static class Platform
{
    public static string Describe()
    {
#if NETFRAMEWORK
        return "Running the .NET Framework build";
#elif NET8_0_OR_GREATER
        return "Running the modern .NET build";
#else
        return "Running something else";
#endif
    }
}
// Output (net10.0 build): Running the modern .NET build
```

Step by step:
1. `TargetFrameworks` makes the SDK build the library **twice**, once per target, into `bin/net48/` and `bin/net10.0/`.
2. For each build, the SDK defines symbols like `NETFRAMEWORK`, `NET48`, `NET10_0`, `NET8_0_OR_GREATER`.
3. `#if` picks the right code at compile time, so each output contains only its own version.

### 📋 Methods Explained

| Symbol / TFM | What it means (plain words) |
|---|---|
| `net48`, `net481` | .NET Framework 4.8 / 4.8.1 |
| `netcoreapp3.1` | .NET Core 3.1 (last "Core" version) |
| `netstandard2.0` | Library that runs on Framework 4.6.1+ and Core/.NET 2.0+ |
| `netstandard2.1` | Library for Core 3.0+ / .NET 5+ (**not** .NET Framework) |
| `net8.0`, `net10.0` | Modern .NET 8 / 10 |
| `NETFRAMEWORK` | `#if` symbol defined for any .NET Framework target |
| `NET` | `#if` symbol defined for .NET 5+ targets |
| `NET8_0_OR_GREATER` | Defined for .NET 8 and every later version |

**Big differences you'll meet when migrating:**

| .NET Framework | Modern .NET replacement |
|---|---|
| `web.config` / `app.config` | `appsettings.json` + configuration providers |
| `Global.asax`, `HttpModule`, `HttpHandler` | `Program.cs` + middleware |
| `System.Web.HttpContext.Current` | `IHttpContextAccessor` / `HttpContext` parameter |
| IIS-only hosting | Kestrel (behind IIS, Nginx or a load balancer) |
| GAC | App-local dependencies via NuGet |
| AppDomains for isolation | Separate processes or `AssemblyLoadContext` |
| WCF server | CoreWCF, gRPC or REST |
| Web Forms | Razor Pages or Blazor |

### 🏢 Where It's Used in Real Projects

**1. Checking a library's compatibility before a migration.** The team multi-targets shared libraries so both the old and new apps can use them:

```xml
<!-- Company.Common.csproj -->
<PropertyGroup>
  <TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
</PropertyGroup>
```

**2. Running the upgrade tooling:**

```powershell
dotnet tool install -g upgrade-assistant
upgrade-assistant upgrade .\LegacyApp\LegacyApp.csproj
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["New project?"] -->|"Yes"| B["Latest LTS .NET (e.g. net10.0)"]
    A -->|"No, existing app"| C{"Which platform is it on?"}
    C -->|".NET Framework"| D{"Does it need new features, Linux or containers?"}
    D -->|"No"| E["Keep on 4.8.1, security patches only"]
    D -->|"Yes"| F["Migrate step by step to modern .NET"]
    C -->|".NET Core 3.1 / .NET 5-7 (out of support)"| G["Upgrade to the current LTS now"]
    H["Writing a library used by both old and new apps?"] --> I["netstandard2.0 (+ net10.0 multi-target)"]
```

### 🔑 Key Takeaway

.NET Framework = Windows-only legacy (maintained, not developed). .NET Core = cross-platform rewrite. .NET 5+ = the one .NET going forward. .NET Standard = a bridge spec for shared libraries.

**Memory hook:** "**F**ramework is **F**inished, **C**ore was the **C**hange, **5+** is the **F**uture."

---

## 2. LTS vs STS Releases

### 🧭 In a Nutshell

Modern .NET ships a **new major version every November**. Each one is either:

| | ⭐ LTS (Long-Term Support) | ⭐ STS (Standard-Term Support) |
|---|---|---|
| Version numbers | **Even**: 6, 8, 10 | **Odd**: 5, 7, 9 |
| Support length | **3 years** | **24 months** (from .NET 9 on; .NET 5 and 7 got 18 months) |
| Good for | Production apps that update every 2-3 years | Teams that upgrade every year and want new features early |
| Quality | Same | Same (STS is **not** "beta") |

"Support" means Microsoft ships **monthly patches** (security and bug fixes, usually on Patch Tuesday). After end of support there are **no more security fixes**, which is a real risk for anything on the internet.

**Release timeline** (end-of-support dates):

| Version | Type | Released | End of support |
|---|---|---|---|
| .NET Core 3.1 | LTS | Dec 2019 | Dec 2022 |
| .NET 5 | STS | Nov 2020 | May 2022 |
| .NET 6 | LTS | Nov 2021 | Nov 2024 |
| .NET 7 | STS | Nov 2022 | May 2024 |
| ⭐ .NET 8 | LTS | Nov 2023 | Nov 10, 2026 |
| .NET 9 | STS | Nov 2024 | Nov 10, 2026 (extended to 24 months) |
| ⭐ .NET 10 | LTS | Nov 2025 | Nov 2028 |
| .NET 11 | STS | Nov 2026 | Nov 2028 (24 months) |

> Dates follow Microsoft's official policy; always confirm on the [.NET support policy page](https://dotnet.microsoft.com/platform/support/policy/dotnet-core) before planning an upgrade.

.NET Framework 4.8.1 has a different rule: it is supported **as long as the Windows version it is installed on**.

### 🎯 Why Do We Need It?

Two support tracks let **each team pick its own pace**: enterprise apps get stability and fewer upgrades (LTS), and fast-moving teams get the newest performance and APIs every year (STS) while still being supported. A fixed, predictable November release means you can put upgrades into your roadmap a year ahead.

Without a clear policy, teams would either stay on old versions forever (security risk) or chase every release (wasted effort).

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a phone contract.**
- **LTS** is a **3-year contract**: one phone, guaranteed updates for 3 years, little hassle.
- **STS** is a **2-year contract** on the newest model: you get the latest camera sooner, but you must switch again sooner.

**Real project view:** most companies standardize on **LTS** (for example "all services on .NET 8 by 2024, all on .NET 10 by mid-2026"). A typical plan: upgrade within 6 months of a new LTS, so you're never close to the end-of-support date.

What goes wrong if ignored:
- **Running out of support:** apps left on .NET 6 after November 2024 get no security patches; auditors and pen-testers flag them, and some cloud services stop supporting the runtime.
- **Mixing many versions:** 30 services on 5 different runtimes means 5 sets of Docker base images, behaviours and CVE (security vulnerability) lists to track.

### 💻 Code Examples

**Simplest example: see what's installed.**

```powershell
dotnet --list-sdks
# Output:
# 8.0.416 [C:\Program Files\dotnet\sdk]
# 10.0.101 [C:\Program Files\dotnet\sdk]

dotnet --list-runtimes
# Output:
# Microsoft.AspNetCore.App 8.0.22 [...]
# Microsoft.NETCore.App 10.0.1 [...]
```

**Pinning the SDK for a repository with `global.json`**, so every developer and the CI build use the same one:

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

`rollForward: latestFeature` means "use 10.0.100 or any newer 10.0.x feature band installed", so patches are picked up but you never jump to SDK 11 by accident.

**Runtime roll-forward:** by default an app built for `net10.0` runs on the **latest patch** of the 10.0 runtime installed (10.0.1, 10.0.2...). That's how monthly security fixes reach you without rebuilding.

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <!-- Optional: allow running on a newer major runtime if 10 is missing -->
  <RollForward>Major</RollForward>
</PropertyGroup>
```

### 📋 Methods Explained

| Command / setting | What it does (plain words) |
|---|---|
| `dotnet --version` | Shows the SDK version that will be used in this folder. |
| `dotnet --list-sdks` / `--list-runtimes` | Lists every installed SDK / runtime. |
| `dotnet --info` | Everything: SDKs, runtimes, OS, `global.json` in use. |
| `global.json` → `sdk.version` | Pins the SDK version for the repo. |
| `global.json` → `rollForward` | How far the SDK may move up (patch, feature, minor, major...). |
| `<RollForward>` (csproj) | How far the **runtime** may move up when the app starts. |
| `dotnet list package --outdated` | Lists NuGet packages that have newer versions (handy during upgrades). |

**SDK version vs runtime version** ⭐: SDK `10.0.101` builds apps; it contains runtime `10.0.1`. The SDK's last three digits are the **feature band** (1xx, 2xx, 3xx) plus patch.

### 🏢 Where It's Used in Real Projects

**1. A Dockerfile that always gets security patches** by using the floating `10.0` tag and rebuilding regularly:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY --from=build /out /app
ENTRYPOINT ["dotnet", "/app/MyApi.dll"]
```

**2. A CI step that fails the build if someone used the wrong SDK**: with `global.json` pinned, `actions/setup-dotnet` (GitHub Actions) or `UseDotNet@2` (Azure DevOps) reads the same file:

```yaml
- uses: actions/setup-dotnet@v4
  with:
    global-json-file: global.json
```

### 🤔 Which One Should I Use?

| Situation | Pick |
|---|---|
| Enterprise app, upgrades are expensive | ⭐ Latest **LTS** |
| Library you publish on NuGet | Target the **oldest supported** version your users need (e.g. `net8.0`) plus `netstandard2.0` if Framework users exist |
| Startup or team that upgrades every year anyway | Latest release (STS is fine) |
| App currently on an out-of-support version | Upgrade to the current LTS now |

### 🔑 Key Takeaway

New .NET every November. **Even = LTS = 3 years.** **Odd = STS = 24 months** (18 months before .NET 9). Both are production quality; the only difference is how long you get patches.

**Memory hook:** "**Even** versions **even**tually last longer."

---

## 3. What Is New per Version

### 🧭 In a Nutshell

Interviewers rarely want every feature; they want to know you follow the platform. These are the **headline** changes per version, with the C# version that ships with each:

| Version | C# | Headline features |
|---|---|---|
| .NET Core 3.1 (LTS) | 8 | WPF/WinForms on Core (Windows), `System.Text.Json`, nullable reference types, async streams, endpoint routing |
| .NET 5 | 9 | Unified ".NET", records, init-only setters, top-level statements, single-file publish |
| ⭐ .NET 6 (LTS) | 10 | **Minimal APIs**, minimal hosting (`WebApplication`, no `Startup.cs`), hot reload, global usings, file-scoped namespaces, `DateOnly`/`TimeOnly`, `PriorityQueue`, MAUI (2022) |
| .NET 7 | 11 | Native AOT for console apps, **rate limiting** middleware, **output caching**, `LibraryImport`, raw string literals, `required` members, generic math |
| ⭐ .NET 8 (LTS) | 12 | **Native AOT for ASP.NET Core**, **keyed DI services**, `IExceptionHandler`, Blazor unified render modes, `TimeProvider`, `FrozenDictionary`, Dynamic PGO on by default, primary constructors, collection expressions |
| .NET 9 | 13 | **HybridCache**, built-in OpenAPI document generation (templates drop Swashbuckle), `MapStaticAssets`, LINQ `CountBy`/`AggregateBy`/`Index`, `params` collections, new `System.Threading.Lock` |
| ⭐ .NET 10 (LTS) | 14 | Extension members (extension properties), `field` keyword, null-conditional assignment (`a?.B = x`), built-in Minimal API validation, OpenAPI 3.1, file-based apps (`dotnet run app.cs`), Server-Sent Events results, EF Core 10 (vector search, named query filters) |

### 🎯 Why Do We Need It?

Knowing what changed gives you **reasons to upgrade** that a manager understands ("built-in rate limiting means we can delete a third-party package", ".NET 8 AOT halves our cold start"), and helps you **read code** written for different versions (a `Startup.cs` tells you the app started on .NET 5 or earlier). Interviewers use "what's new in .NET 8?" to check you're not stuck years behind.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: yearly car models.** Each year's model keeps the same basic car but adds things: better fuel economy (performance), new safety features (security, rate limiting), new gadgets (language features). Long-term models (LTS) are the ones fleets buy.

**Real project view:** a team upgrading from .NET 6 to .NET 10 typically:
1. Changes `<TargetFramework>` to `net10.0` and updates `Microsoft.*` packages to 10.x.
2. Fixes **breaking changes** listed in Microsoft's "Breaking changes in .NET 7/8/9/10" docs.
3. Replaces third-party pieces with built-ins: a rate-limit package with `AddRateLimiter`, custom exception middleware with `IExceptionHandler`, Swashbuckle with `AddOpenApi`.
4. Gets free speed: the same code usually runs noticeably faster with no changes.

What goes wrong if you skip versions for too long: the jump becomes huge (four sets of breaking changes at once), and libraries you depend on may have dropped support for your old runtime.

### 💻 Code Examples

**.NET 6: minimal hosting and minimal APIs (the shape every modern app has).**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.MapGet("/hello", () => "Hello!");
app.Run();
// Output (GET /hello): Hello!
```

**.NET 7: built-in rate limiting.**

```csharp
using System.Threading.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRateLimiter(o => o.AddFixedWindowLimiter("fixed", opt =>
{
    opt.PermitLimit = 5;                       // 5 requests...
    opt.Window = TimeSpan.FromSeconds(10);     // ...per 10 seconds
}));

var app = builder.Build();
app.UseRateLimiter();
app.MapGet("/api", () => "ok").RequireRateLimiting("fixed");
app.Run();
// Output: first 5 calls "ok", the 6th within 10 s gets HTTP 503
```

**.NET 8: keyed services and primary constructors (C# 12).**

```csharp
builder.Services.AddKeyedSingleton<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedSingleton<INotifier, SmsNotifier>("sms");

public class OrderService([FromKeyedServices("sms")] INotifier notifier)   // primary constructor
{
    public void Place() => notifier.Send("Order placed");
}
// Output: SMS: Order placed
```

**.NET 8: `TimeProvider` makes time testable.**

```csharp
public class Greeter(TimeProvider clock)
{
    public string Greet() => clock.GetLocalNow().Hour < 12 ? "Good morning" : "Good afternoon";
}

Console.WriteLine(new Greeter(TimeProvider.System).Greet());
// Output: Good morning   (depends on the time; tests use FakeTimeProvider)
```

**.NET 9: LINQ `CountBy` and `Index`.**

```csharp
string[] words = ["apple", "avocado", "banana", "blueberry", "cherry"];

foreach (var (letter, count) in words.CountBy(w => w[0]))
    Console.WriteLine($"{letter}: {count}");
// Output:
// a: 2
// b: 2
// c: 1

foreach (var (i, w) in words.Index().Take(2))
    Console.WriteLine($"{i} = {w}");
// Output:
// 0 = apple
// 1 = avocado
```

**.NET 10 / C# 14: the `field` keyword and null-conditional assignment.**

```csharp
public class Customer
{
    public string Name
    {
        get;
        set => field = value?.Trim() ?? throw new ArgumentNullException(nameof(value));  // no manual backing field
    }
    public Address? Address { get; set; }
}
public class Address { public string City { get; set; } = ""; }

var c = new Customer { Name = "  Asha  " };
c.Address?.City = "Pune";            // C# 14: assigns only if Address is not null (here it is null, so nothing happens)
Console.WriteLine($"[{c.Name}]");    // Output: [Asha]
```

**.NET 10: file-based apps, no project file needed.**

```csharp
// hello.cs
Console.WriteLine($"Hello from {System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription}");
```

```powershell
dotnet run hello.cs
# Output: Hello from .NET 10.0.0
```

### 📋 Methods Explained

New APIs from the examples above, in plain words:

| API | Version | What it does (plain words) |
|---|---|---|
| `WebApplication.CreateBuilder` | 6 | One-call setup for config, logging, DI and the web server. |
| `app.MapGet(...)` | 6 | Maps a URL to a lambda (minimal API). |
| `AddRateLimiter` / `UseRateLimiter` | 7 | Limits how many requests a client can make in a time window. |
| `AddOutputCache` / `CacheOutput()` | 7 | Caches whole responses on the server. |
| `AddKeyedSingleton<T, TImpl>(key)` | 8 | Registers several implementations of one interface, picked by a key. |
| `[FromKeyedServices(key)]` | 8 | Asks DI for the implementation with that key. |
| `TimeProvider` | 8 | An abstraction over "now" so tests can fake time. |
| `IExceptionHandler` | 8 | A class that handles unhandled exceptions globally. |
| `HybridCache` | 9 | One cache API with an in-memory layer + a distributed layer and stampede protection. |
| `AddOpenApi` / `MapOpenApi` | 9 | Generates the OpenAPI (Swagger) document without Swashbuckle. |
| `CountBy`, `AggregateBy`, `Index` | 9 | Group-and-count, group-and-aggregate, and "item with its position" in LINQ. |
| `field` keyword | 10 (C# 14) | Refers to the auto-generated backing field inside a property accessor. |

Deep dives: DI and keyed services in [03-Dependency-Injection](../03-Dependency-Injection/README.md), exception handling in [04-Middleware-and-Filters](../04-Middleware-and-Filters/README.md), HybridCache and output caching in [07-Performance-and-Caching](../07-Performance-and-Caching/README.md), Native AOT in [Native AOT](05-Native-AOT.md).

### 🏢 Where It's Used in Real Projects

**1. Deleting custom code after an upgrade.** A team on .NET 6 had a 200-line custom exception middleware. After moving to .NET 8 they replaced it:

```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

**2. Replacing Swashbuckle on .NET 9+:**

```csharp
builder.Services.AddOpenApi();
var app = builder.Build();
if (app.Environment.IsDevelopment()) app.MapOpenApi();   // serves /openapi/v1.json
```

### 🔑 Key Takeaway

The landmark releases: **.NET 6** (minimal APIs, minimal hosting), **.NET 8** (Native AOT for web, keyed DI, `IExceptionHandler`, `TimeProvider`), **.NET 10** (C# 14, validation and OpenAPI 3.1 built in, file-based apps). Odd versions in between bring features that the next LTS polishes.

**Memory hook:** "**6** made it **minimal**, **8** made it **AOT**, **10** made it **complete**."

---

## Common Mistakes and Gotchas

### .NET Framework vs .NET Core vs .NET 5 and Later

- Saying ".NET Core 5". There is no such thing; it is just **.NET 5**. (But **ASP.NET Core** and **EF Core** still use "Core".)
- Thinking .NET Framework is "dead". It is **supported** (security fixes) as long as Windows is; it just gets no new features.
- Targeting `netstandard2.1` and expecting .NET Framework to use it. Framework stops at **.NET Standard 2.0**.
- Assuming `System.Web` code ports as-is. `HttpContext.Current`, Web Forms and `Global.asax` don't exist in ASP.NET Core.

### LTS vs STS Releases

- Believing STS is "preview" or less stable. It is the same quality; only the support window is shorter.
- Forgetting that end of support means **no security patches**. Track the dates and plan upgrades early.
- Not pinning the SDK. Different developers get different builds and warnings; add a `global.json`.

```json
// ❌ No global.json: whatever SDK is newest on each machine is used
// ✅ Pin it
{ "sdk": { "version": "10.0.100", "rollForward": "latestFeature" } }
```

### What Is New per Version

- Upgrading `TargetFramework` but not the `Microsoft.*` NuGet packages (e.g. EF Core 6 on .NET 10). Keep them on the same major version.
- Skipping the breaking-changes docs. Read "Breaking changes in .NET X" for every version you jump over.
- Using a new API in a library that still targets an older framework. Guard it with `#if NET9_0_OR_GREATER` or raise the target.

```csharp
// ❌ Compile error on a net8.0 target: CountBy doesn't exist there
var counts = words.CountBy(w => w[0]);

// ✅ Works on every target
var counts2 = words.GroupBy(w => w[0]).Select(g => (g.Key, g.Count()));
```

---

## Try It Yourself

1. **(Easy)** Run `dotnet --info` and write down: the SDK version in use, every installed runtime, and whether each runtime is LTS or STS.
2. **(Easy)** Create a `global.json` that pins your repo to SDK 10.0.100 but accepts newer feature bands. Check it with `dotnet --version`.
3. **(Medium)** Create a class library that multi-targets `netstandard2.0` and `net10.0`. Add a method that returns `"modern"` on .NET 10 and `"standard"` on .NET Standard, using `#if`. Reference it from a .NET 10 console app and print the result.

### Answers

1. Example: SDK `10.0.101`; runtimes `Microsoft.NETCore.App 8.0.22` (LTS), `9.0.11` (STS), `10.0.1` (LTS). Rule: even major number = LTS, odd = STS.

2.
```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```
```powershell
dotnet --version
# Output: 10.0.101   (or whichever 10.0.1xx+ is installed, never 11.x)
```

3.
```xml
<PropertyGroup>
  <TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
</PropertyGroup>
```
```csharp
public static class Which
{
#if NET10_0_OR_GREATER
    public static string Get() => "modern";
#else
    public static string Get() => "standard";
#endif
}
```
```csharp
Console.WriteLine(Which.Get());
// Output: modern   (NuGet/MSBuild pick the net10.0 build for a net10.0 app)
```

---

## Interview Questions

### Q1. What is the difference between .NET Framework, .NET Core and .NET 5+? ⭐

> **Answer:** **.NET Framework** (2002–) is the original Windows-only platform, now in maintenance at 4.8.1. **.NET Core** (2016–2019) was an open-source, cross-platform rewrite with side-by-side installs and much better performance. **.NET 5+** (2020–) is the continuation of .NET Core under one name, unifying the platform; all new development happens there.

| | .NET Framework | .NET Core / .NET 5+ |
|---|---|---|
| OS | Windows | Windows, Linux, macOS |
| Open source | No | Yes |
| Side-by-side | No (one 4.x per machine) | Yes |
| New features | No | Yearly |

---

### Q2. Why was .NET 4 skipped and "Core" dropped from the name?

> **Answer:** "4" was skipped to avoid confusion with .NET Framework 4.x, and "Core" was dropped because .NET 5 became **the** single .NET going forward, replacing both lines. ASP.NET Core and EF Core kept "Core" to avoid confusion with the old ASP.NET MVC 5 and EF 6.

---

### Q3. What is .NET Standard, and is it still needed? ⭐

> **Answer:** .NET Standard is a **specification of APIs** that multiple .NET implementations promise to support, so one library can run on all of them. **2.0** covers .NET Framework 4.6.1+, .NET Core 2.0+ and .NET 5+; **2.1** excludes .NET Framework. For new code that only targets modern .NET, target `net8.0`/`net10.0` directly; use `netstandard2.0` only when .NET Framework apps must consume the library.

---

### Q4. What is the difference between LTS and STS? ⭐

> **Answer:** **LTS** (Long-Term Support) releases are the even-numbered ones (6, 8, 10) and get **3 years** of patches. **STS** (Standard-Term Support) releases are odd-numbered (7, 9, 11) and get **24 months** (changed from 18 months starting with .NET 9). Both are fully production quality; most enterprises standardize on LTS to upgrade less often.

---

### Q5. Which .NET version would you pick for a new project today, and why?

> **Answer:** The **latest LTS**, currently **.NET 10** (supported until November 2028): long support, the newest performance work and all current ASP.NET Core features. I'd pick an STS only if the team already upgrades every year and needs a feature it brings.

---

### Q6. What are the key features of .NET 8? ⭐

> **Answer:** Native AOT for ASP.NET Core (minimal APIs, gRPC, worker services), **keyed DI services**, `IExceptionHandler`, Blazor unified render modes (static SSR + interactive), `TimeProvider`, `FrozenDictionary`/`FrozenSet`, Dynamic PGO on by default, and C# 12 (primary constructors, collection expressions). It was an LTS release.

---

### Q7. What changed in .NET 6 that every modern app uses?

> **Answer:** **Minimal hosting** (`WebApplication.CreateBuilder` in a single `Program.cs`, no `Startup.cs`) and **minimal APIs** (`app.MapGet(...)`). Also hot reload, global usings, file-scoped namespaces, implicit usings and `DateOnly`/`TimeOnly`. It was the first LTS of the unified .NET.

---

### Q8. What's new in .NET 9 and .NET 10?

> **Answer:** **.NET 9** (STS): HybridCache, built-in OpenAPI document generation, `MapStaticAssets`, LINQ `CountBy`/`AggregateBy`/`Index`, C# 13 `params` collections and the new `Lock` type. **.NET 10** (LTS): C# 14 (extension members, `field` keyword, null-conditional assignment), built-in Minimal API validation, OpenAPI 3.1, file-based apps with `dotnet run app.cs`, Server-Sent Events support, and EF Core 10 improvements such as vector search.

---

### Q9. What is `global.json` used for?

> **Answer:** It pins the **.NET SDK version** used to build a repository, with a `rollForward` rule saying how far the SDK may move up. It keeps local builds and CI identical. It does **not** choose the runtime the app runs on; that comes from `TargetFramework` and `runtimeconfig.json`.

---

### Q10. What is the difference between the .NET SDK and the .NET runtime?

> **Answer:** The **runtime** (CLR + base libraries, optionally ASP.NET Core) is what you need to **run** an app. The **SDK** adds the compiler, MSBuild, the `dotnet` CLI commands (`build`, `publish`, `new`) and templates; you need it to **build** apps. Servers usually install only the runtime (or use the `aspnet` Docker image), while developer machines and CI use the SDK.

---

### Q11. How would you migrate a .NET Framework 4.8 web app to .NET 10?

> **Answer:**
> 1. Inventory dependencies: check each NuGet package and anything using `System.Web`, WCF server, Web Forms or AppDomains.
> 2. Move shared libraries to `netstandard2.0` (or multi-target) so both old and new apps can use them.
> 3. Use the .NET Upgrade Assistant and migrate incrementally (strangler-fig: a new ASP.NET Core app that proxies unmigrated routes to the old one, e.g. with YARP).
> 4. Replace `web.config` settings with `appsettings.json`, modules/handlers with middleware, and `HttpContext.Current` with injected `HttpContext`.
> 5. Test, then switch traffic route by route.

---

### Q12. What happens when a .NET version reaches end of support?

> **Answer:** Microsoft stops releasing patches, including **security fixes**, and stops technical support. Apps still run, but new vulnerabilities stay open; security scanners and compliance audits flag them, and cloud platforms and libraries gradually drop support. Upgrade to a supported version (ideally the current LTS) before that date.

---

Prev: [Assemblies: DLL vs EXE and the GAC](02-Assemblies-DLL-EXE-and-GAC.md) · Next: [csproj, SDK, Target Frameworks and NuGet](04-csproj-SDK-Target-Frameworks-and-NuGet.md)

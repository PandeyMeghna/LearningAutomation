# Native AOT

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What Native AOT Is and How It Works](#1-what-native-aot-is-and-how-it-works)
- [2. Trimming, Limitations and AOT-Safe Code](#2-trimming-limitations-and-aot-safe-code)
- [3. Native AOT in ASP.NET Core](#3-native-aot-in-aspnet-core)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Normally a .NET app ships as IL and the JIT turns it into machine code while the app runs. That is flexible and gives great peak speed, but it costs startup time and memory, and the machine needs a .NET runtime installed. **Native AOT** (Ahead-Of-Time compilation) does all of that compilation **at publish time** and produces **one native executable** with no JIT and no separate runtime needed. Apps start in milliseconds, use much less memory and fit into tiny container images. The price is that some dynamic features of .NET (loading assemblies at runtime, unrestricted reflection, generating code on the fly) no longer work. It matters for serverless functions, microservices that scale up and down often, command-line tools and containers with tight memory limits, and it's a favourite "what's new in modern .NET" interview topic.

This note covers:
- **What Native AOT is and how it works**: the publish pipeline, what's inside the output, and how it compares with JIT and ReadyToRun.
- **Trimming and limitations**: what the trimmer removes, which features break, the AOT warnings, and how to write AOT-safe code (source generators).
- **Native AOT in ASP.NET Core**: `CreateSlimBuilder`, source-generated JSON, which ASP.NET Core features are supported, and deploying in Docker.

**Summary to remember:** `<PublishAot>true</PublishAot>` + `dotnet publish -r <rid>` = IL compiled to **native machine code at publish**, unused code **trimmed** away, one self-contained executable. **Fast startup, small memory, small size; no JIT, no dynamic code, limited reflection.** Fix every AOT/trim warning, and use source generators instead of reflection.

**Before you read this:** [CLR, CTS, CLS, IL, JIT and Managed Code](01-CLR-IL-JIT-and-Managed-Code.md) (JIT, ReadyToRun) and [csproj, SDK, Target Frameworks and NuGet](04-csproj-SDK-Target-Frameworks-and-NuGet.md) (RIDs, self-contained publishing).

---

## 1. What Native AOT Is and How It Works

### 🧭 In a Nutshell

**Native AOT** ⭐ compiles your app and every library it uses **from IL straight to native machine code during `dotnet publish`**. The output is a single native executable for one OS + CPU (one **RID**, e.g. `linux-x64`).

```mermaid
flowchart LR
    subgraph JITPATH["Normal (JIT)"]
        A1["C#"] --> B1["IL .dll"] --> C1["Runtime on server: JIT at run time"] --> D1["Machine code"]
    end
    subgraph AOTPATH["Native AOT"]
        A2["C#"] --> B2["IL .dll"] --> T["Trimmer: remove unused code"] --> I["ILCompiler: IL to native at publish"] --> D2["One native executable"]
    end
```

What happens at publish, step by step:
1. Roslyn compiles C# to IL as usual.
2. The **trimmer** (ILLink) analyses the whole app and removes code that is never reached (section 2).
3. **ILCompiler** (the AOT compiler, built on the same code generator as the JIT, RyuJIT) compiles the remaining IL to machine code.
4. The platform **linker** (MSVC `link.exe` on Windows, `clang`/`ld` on Linux) links it with a small runtime (GC, exception handling, threading) into **one executable**.

Introduced for console apps in **.NET 7**, extended to **ASP.NET Core** (minimal APIs, gRPC, worker services) in **.NET 8**, and improved in every release since.

### 🎯 Why Do We Need It?

Native AOT gives you:

1. **Very fast startup** ⭐: no JIT work at all, so a web API can start in tens of milliseconds instead of hundreds. Serverless cold starts and Kubernetes scale-out get much faster.
2. **Lower memory**: no JIT, no IL kept in memory, and less runtime metadata. Good for high-density containers.
3. **Small, simple deployment**: one file, no .NET runtime needed on the machine, and tiny container images (`runtime-deps` or even distroless).
4. **Harder to decompile**: there is no IL to open in ILSpy (not real security, but a side benefit).

The pain it removes: JIT-based apps pay a startup and memory "tax" on every instance. If you run 200 small containers or functions that start often, that tax is real money and real latency.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a translated book vs a live interpreter.**
- **JIT** is a **live interpreter** standing next to you: flexible, can handle any new sentence on the spot, but each new sentence takes a moment and the interpreter must be paid to be there (memory).
- **Native AOT** is a **book translated before printing**: it opens instantly and needs nobody else, but you can't add a new chapter after it's printed (no dynamic code).
- **ReadyToRun** is a **pre-translated book with an interpreter on standby**: fast to start, and the interpreter can still help with new material.

**Real project view:** a team runs a URL-shortener API on AWS Lambda / Azure Container Apps that scales to zero. With JIT, the first request after idle took ~800 ms. After moving to Native AOT with a minimal API and source-generated JSON, cold start fell to ~100 ms and memory per instance dropped by more than half, so they could use smaller instances.

What goes wrong if used carelessly:
- **Runtime crash on reflection:** a library uses reflection on types the trimmer removed, so it works in `dotnet run` (JIT) but throws `MissingMethodException` or returns empty JSON in the AOT build.
- **Wrong tool for the job:** a big MVC app with EF Core and lots of reflection-based libraries can't go AOT without a rewrite, and gains little because it rarely restarts.

### 💻 Code Examples

**Simplest example: an AOT console app.**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <PublishAot>true</PublishAot>
  </PropertyGroup>
</Project>
```

```csharp
Console.WriteLine($"Hello from Native AOT! Dynamic code supported: {System.Runtime.CompilerServices.RuntimeFeature.IsDynamicCodeSupported}");
```

```powershell
dotnet run                                   # still runs with the JIT during development
# Output: Hello from Native AOT! Dynamic code supported: True

dotnet publish -c Release -r win-x64         # AOT happens here
.\bin\Release\net10.0\win-x64\publish\HelloAot.exe
# Output: Hello from Native AOT! Dynamic code supported: False
```

Note the difference: `dotnet run` and `dotnet build` still use the JIT. **Only `dotnet publish` produces the native build**, so test the published output.

**Comparing the publish folders:**

```text
Framework-dependent (JIT)           Native AOT
publish/                            publish/
  HelloAot.dll        (IL)            HelloAot.exe   (~1.5 MB native, everything inside)
  HelloAot.exe        (apphost)       HelloAot.pdb   (debug symbols, don't ship)
  HelloAot.deps.json
  HelloAot.runtimeconfig.json
  + needs .NET installed
```

**Tuning the output:**

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <OptimizationPreference>Size</OptimizationPreference>   <!-- or Speed -->
  <InvariantGlobalization>true</InvariantGlobalization>   <!-- drop ICU culture data: smaller -->
  <StackTraceSupport>false</StackTraceSupport>            <!-- smaller, but stack traces lose method names -->
</PropertyGroup>
```

**Prerequisites** (the AOT compiler needs a native linker):
- **Windows:** Visual Studio 2022+ with the "Desktop development with C++" workload.
- **Linux:** `clang` and `zlib` dev packages (e.g. `sudo apt install clang zlib1g-dev`).
- **macOS:** Xcode command-line tools.
- You can't cross-compile between OSes (build Linux AOT on Linux or in a Linux container).

### 📋 Methods Explained

| Setting / API | What it does (plain words) |
|---|---|
| `<PublishAot>true</PublishAot>` | Turns on Native AOT for `dotnet publish`, and turns on the AOT and trim analyzers during build. |
| `-r <rid>` | Required: which OS + CPU to compile for (`linux-x64`, `win-x64`, `linux-arm64`...). |
| `<OptimizationPreference>` | `Size` = smaller file, `Speed` = faster code. Default is a balance. |
| `<InvariantGlobalization>` | Removes culture data; dates and numbers format the invariant way. |
| `<StackTraceSupport>` | `false` removes method names from stack traces to save space. |
| `<IlcGenerateMapFile>` / sizoscope tool | Help you see what takes up space in the executable. |
| `RuntimeFeature.IsDynamicCodeSupported` | `false` under Native AOT: code can check and choose a non-dynamic path. |

**JIT vs ReadyToRun vs Native AOT** ⭐:

| | JIT | ReadyToRun | Native AOT |
|---|---|---|---|
| Machine code made | At run time | At publish, JIT still present | At publish, no JIT |
| Startup | Slowest | Faster | Fastest |
| Memory | Highest | High | Lowest |
| Peak throughput | Best (tiered PGO) | Best (re-JITs hot code) | Good, sometimes a bit lower |
| Reflection, dynamic loading | Full | Full | Limited / none |
| Needs runtime installed | Yes (unless self-contained) | Yes (unless self-contained) | No |
| Output | IL `.dll` | Bigger `.dll` | One native executable |

### 🏢 Where It's Used in Real Projects

**1. A CLI tool shipped as one file** to developers and build agents with no .NET installed:

```powershell
dotnet publish -c Release -r linux-x64 -o ./dist
./dist/mytool --help
# Output: Usage: mytool [command] [options]
```

**2. A serverless function or scale-to-zero container** where cold start matters (Azure Functions isolated worker, AWS Lambda custom runtime, Azure Container Apps, Knative).

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Does startup time or memory per instance really matter?"] -->|"No (long-running server)"| J["JIT (default)"]
    A -->|"Yes"| B{"Do you rely on dynamic features: plugins, Reflection.Emit, MVC, EF Core lazy proxies?"}
    B -->|"Yes"| R["ReadyToRun: faster startup, everything still works"]
    B -->|"No, or can replace them"| C{"Do all dependencies publish with no AOT warnings?"}
    C -->|"Yes"| N["Native AOT"]
    C -->|"No"| R
```

### 🔑 Key Takeaway

Native AOT = **compile to native code at publish**, no JIT, one executable per RID. **Fastest startup, lowest memory, no runtime install**; in exchange you lose dynamic code and most unrestricted reflection.

**Memory hook:** "**A**OT = **A**ll **O**ver **T**ranslated before you ship."

---

## 2. Trimming, Limitations and AOT-Safe Code

### 🧭 In a Nutshell

- **Trimming** ⭐ (done by **ILLink**, the trimmer) removes every type and method the compiler can prove is **never used**. Native AOT always trims. It works by **static analysis**: following calls from `Main` through your code and libraries.
- Static analysis can't see code that is only reached through **reflection** with names built at runtime (`Type.GetType("My" + name)`), so that code may be removed. That's the root of most AOT problems.
- Because there is no JIT, anything that **creates new code at run time** can't work.

**What does not work (or is limited) under Native AOT:**

| Feature | Status | Use instead |
|---|---|---|
| `Assembly.LoadFrom`, plugins | ❌ Not supported | Compile plugins in, or don't use AOT |
| `Reflection.Emit`, `DynamicMethod` | ❌ Not supported | Source generators |
| Compiled `Expression` trees | Interpreted (slow) | Avoid in hot paths |
| Reflection over arbitrary types | ⚠️ Only for types the trimmer keeps | `[DynamicallyAccessedMembers]`, source generators |
| Reflection-based `System.Text.Json` | ⚠️ Disabled by default | ⭐ JSON source generator (`JsonSerializerContext`) |
| `dynamic` keyword | ❌ Not supported | Strong types |
| Built-in COM interop, C++/CLI | ❌ Not supported | `ComWrappers` source generator, `LibraryImport` |
| Many libraries (older AutoMapper, Newtonsoft.Json, reflection-based DI scanning) | ⚠️ Often produce warnings | AOT-compatible alternatives |

**The warnings** ⭐ (you see them at publish, and during build when `PublishAot` is on):

| Warning | Means |
|---|---|
| `IL2026` | You call a method marked `[RequiresUnreferencedCode]`: it may break after trimming. |
| `IL3050` | You call a method marked `[RequiresDynamicCode]`: it needs runtime code generation. |
| `IL2070`–`IL2075` and similar | Reflection on a `Type` the trimmer can't follow. |

**Rule:** a Native AOT app with **zero** trim/AOT warnings behaves the same as the JIT version. Any warning means it **might** break at run time.

### 🎯 Why Do We Need It?

Trimming is what makes Native AOT apps **small** (megabytes, not the ~70 MB of a full runtime), and the warnings give you **compile-time proof** that the trimmed app still works. Source generators give you the convenience you used to get from reflection (JSON, DI, logging, regex, P/Invoke) **without** runtime code generation, and they're faster even under JIT.

Without the warning system you'd only discover a missing method in production.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: packing for a trip with a strict weight limit.**
- The **trimmer** packs only what your **itinerary** (the code paths it can see) says you'll need.
- **Reflection with names built at runtime** is like saying "I'll decide what to wear when I get there". The packer can't know, so it may leave it behind.
- **`[DynamicallyAccessedMembers]`** and **source generators** are writing those items **on the itinerary**, so they get packed.

**Real project view:** a team switches an API to AOT and gets 40 warnings. Most come from three sources: JSON serialization without a context (fixed with a `JsonSerializerContext`), a reflection-based "register all handlers in the assembly" helper (replaced by explicit registration or a source generator), and an old mapping library (replaced by hand-written mapping or Mapperly, a source-generated mapper). After that: zero warnings, and the AOT build matches the JIT build.

What goes wrong if warnings are ignored: JSON responses come back as `{}`, DI fails with "unable to resolve service", or the app throws `PlatformNotSupportedException: Dynamic code generation is not supported` on the first request.

### 💻 Code Examples

**Simplest example: the reflection problem.**

```csharp
// ⚠️ IL2057: the trimmer can't see which type this string names
Type? t = Type.GetType("MyApp.Plugins." + args[0]);
object? plugin = t is null ? null : Activator.CreateInstance(t);
Console.WriteLine(plugin is null ? "not found" : "loaded");
// Output (JIT):        loaded
// Output (Native AOT): not found   ← the type was trimmed away
```

**Fix with a known list instead of a string lookup:**

```csharp
IPlugin plugin = args[0] switch
{
    "csv"  => new CsvPlugin(),
    "json" => new JsonPlugin(),
    _      => throw new ArgumentException("Unknown plugin")
};
Console.WriteLine(plugin.Name);
// Output (JIT and AOT): CSV exporter
```

**Telling the trimmer what to keep with `[DynamicallyAccessedMembers]`:**

```csharp
using System.Diagnostics.CodeAnalysis;

static void PrintProperties(
    [DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties)] Type type)
{
    foreach (var p in type.GetProperties())
        Console.WriteLine(p.Name);
}

PrintProperties(typeof(Order));   // the trimmer now keeps Order's public properties
// Output:
// Id
// Total

public record Order(int Id, decimal Total);
```

**JSON with the source generator (the most common AOT fix), step by step:**

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var order = new Order(1, 99.5m);

// ❌ IL2026/IL3050: reflection-based serialization
// string json = JsonSerializer.Serialize(order);

// ✅ AOT-safe: uses code generated at compile time
string json = JsonSerializer.Serialize(order, AppJsonContext.Default.Order);
Console.WriteLine(json);
// Output: {"Id":1,"Total":99.5}

Order back = JsonSerializer.Deserialize(json, AppJsonContext.Default.Order)!;
Console.WriteLine(back.Total);
// Output: 99.5

public record Order(int Id, decimal Total);

[JsonSerializable(typeof(Order))]
[JsonSerializable(typeof(List<Order>))]
internal partial class AppJsonContext : JsonSerializerContext { }
```

1. `[JsonSerializable(typeof(Order))]` tells the System.Text.Json **source generator** which types you'll serialize.
2. At compile time it writes the serialization code for `Order` into the `partial` class `AppJsonContext`.
3. `AppJsonContext.Default.Order` is the generated metadata (`JsonTypeInfo<Order>`); passing it means **no reflection** at run time.
4. The trimmer sees direct calls, so nothing needed is removed.

**Marking your own reflection-based API so callers get the warning:**

```csharp
using System.Diagnostics.CodeAnalysis;

public static class Registry
{
    [RequiresUnreferencedCode("Scans assemblies with reflection; not trim-safe.")]
    [RequiresDynamicCode("Creates instances via reflection.")]
    public static void RegisterAll() { /* reflection scanning */ }
}
```

**Making a library declare itself AOT-ready:**

```xml
<PropertyGroup>
  <IsAotCompatible>true</IsAotCompatible>   <!-- turns on trim + AOT analyzers for this library -->
</PropertyGroup>
```

### 📋 Methods Explained

| API / attribute | What it does (plain words) |
|---|---|
| `[JsonSerializable(typeof(T))]` on a `JsonSerializerContext` | Generates JSON code for `T` at compile time. |
| `JsonSerializer.Serialize(value, Ctx.Default.T)` | Serializes using the generated code, no reflection. |
| `[DynamicallyAccessedMembers(...)]` | Tells the trimmer "keep these members of this `Type`". |
| `[RequiresUnreferencedCode("why")]` | Marks a method as not trim-safe; callers get `IL2026`. |
| `[RequiresDynamicCode("why")]` | Marks a method as needing runtime codegen; callers get `IL3050`. |
| `[UnconditionalSuppressMessage(...)]` | Hides a warning **when you've proved it's safe**. Use rarely. |
| `<IsAotCompatible>` | For libraries: turns on the analyzers and marks the package as AOT-friendly. |
| `<TrimmerRootAssembly>` / `rd.xml`-style descriptors | Force-keep a whole assembly or type (last resort, increases size). |
| `RuntimeFeature.IsDynamicCodeSupported` | Lets code pick a non-dynamic path at run time. |

**Source generators that replace reflection** ⭐:

| Area | Reflection way | AOT-safe way |
|---|---|---|
| JSON | `JsonSerializer.Serialize(obj)` | `JsonSerializerContext` |
| Logging | `logger.LogInformation("...", args)` | `[LoggerMessage]` partial methods |
| Regex | `new Regex(pattern)` (compiled at run time) | `[GeneratedRegex(pattern)]` |
| P/Invoke | `[DllImport]` marshalling at run time | `[LibraryImport]` |
| Config binding | `config.Get<T>()` (reflection) | Configuration binding source generator (on by default with `PublishAot`) |
| Minimal API parameters | Runtime code generation | Request Delegate Generator (automatic with `PublishAot`) |
| Object mapping | AutoMapper | Mapperly, or hand-written mapping |

### 🏢 Where It's Used in Real Projects

**1. Source-generated logging and regex** in an AOT microservice:

```csharp
using System.Text.RegularExpressions;

public static partial class Log
{
    [LoggerMessage(Level = LogLevel.Information, Message = "Order {OrderId} placed")]
    public static partial void OrderPlaced(ILogger logger, int orderId);
}

public static partial class Validators
{
    [GeneratedRegex(@"^[A-Z]{3}-\d{4}$")]
    public static partial Regex OrderCode();
}

Console.WriteLine(Validators.OrderCode().IsMatch("ABC-1234"));
// Output: True
```

**2. A CI check that stops new AOT warnings** from sneaking in:

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>   <!-- IL2026 / IL3050 now fail the build -->
</PropertyGroup>
```

### 🔑 Key Takeaway

Native AOT **trims** what it can't see being used and **can't generate code at run time**. Replace reflection with **source generators**, annotate the reflection you keep, and treat **every IL2xxx/IL3xxx warning as a bug**.

**Rule of thumb:** "**Zero warnings = same behaviour.** One warning = a possible production crash."

---

## 3. Native AOT in ASP.NET Core

### 🧭 In a Nutshell

Since **.NET 8**, ASP.NET Core supports Native AOT for **minimal APIs**, **gRPC** and **worker services**. You start from the `webapiaot` template (or set `PublishAot`) and use:

- **`WebApplication.CreateSlimBuilder`** ⭐: a lighter builder that registers only what AOT apps usually need (no IIS integration, no HTTPS/HTTP3 by default, minimal logging), which keeps the executable small.
- **Source-generated JSON** for request and response bodies, plugged into the HTTP JSON options.
- **Request Delegate Generator (RDG)**: a source generator that turns your `MapGet`/`MapPost` lambdas into code at compile time instead of building them at run time. It's on automatically when `PublishAot` is true.

**ASP.NET Core feature support** (as of .NET 10; check the docs for your version):

| Feature | Native AOT |
|---|---|
| ⭐ Minimal APIs | ✅ Supported (with source-generated JSON) |
| gRPC | ✅ Supported |
| Worker services / `BackgroundService` | ✅ Supported |
| JWT bearer authentication, CORS, health checks, output caching, rate limiting | ✅ Supported |
| SignalR | ⚠️ Partial (JSON protocol with source generation, from .NET 9) |
| MVC controllers, Razor Pages, Blazor Server | ❌ Not supported |
| EF Core | ⚠️ Limited / experimental (precompiled queries); Dapper with its AOT source generator is a common choice |
| Session, Spa, cookie-based Identity UI | ❌ / ⚠️ Not fully supported |

### 🎯 Why Do We Need It?

For a small HTTP service, AOT gives you an API that **starts in milliseconds, uses a fraction of the memory**, and ships as a ~10–20 MB executable in a minimal container image. That suits microservices that scale out on traffic spikes, scale-to-zero platforms and edge deployments, where every instance's startup and memory cost is paid again and again.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a food truck vs a full restaurant.**
- A **full ASP.NET Core MVC app** is a **restaurant**: huge menu, many staff, takes time to open each morning.
- A **Native AOT minimal API** is a **food truck**: a short menu (only supported features), opens in seconds, fits anywhere, and you can run many of them cheaply.

**Real project view:** a team splits a busy "price lookup" endpoint out of a large MVC monolith into its own AOT minimal API with Dapper and Redis. It runs in Kubernetes with an HPA (Horizontal Pod Autoscaler) that adds pods on traffic spikes; new pods are ready almost instantly, so spikes no longer cause timeouts. The monolith stays on the JIT because it uses MVC and EF Core.

What goes wrong otherwise:
- **Using `CreateBuilder` and wondering why the binary is big:** you're pulling in features you don't need.
- **Returning a type that isn't in the JSON context:** the endpoint fails at run time (or the build warns). Every request/response type must be listed.

### 💻 Code Examples

**Simplest example: the `webapiaot` template.**

```powershell
dotnet new webapiaot -n TodoAot
```

**A complete AOT minimal API:**

```csharp
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);              // 1

builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));  // 2

var app = builder.Build();

var todos = new List<Todo> { new(1, "Learn AOT", false), new(2, "Ship it", false) };

var api = app.MapGroup("/todos");
api.MapGet("/", () => todos);                                       // 3
api.MapGet("/{id:int}", (int id) =>
    todos.FirstOrDefault(t => t.Id == id) is { } t
        ? Results.Ok(t)
        : Results.NotFound());
api.MapPost("/", (Todo todo) => { todos.Add(todo); return Results.Created($"/todos/{todo.Id}", todo); });

app.Run();

public record Todo(int Id, string Title, bool Done);

[JsonSerializable(typeof(Todo))]                                     // 4
[JsonSerializable(typeof(List<Todo>))]
internal partial class AppJsonContext : JsonSerializerContext { }

// Output (GET /todos):   [{"id":1,"title":"Learn AOT","done":false},{"id":2,"title":"Ship it","done":false}]
// Output (GET /todos/9): HTTP 404
```

1. `CreateSlimBuilder` sets up a minimal host for small, fast AOT apps.
2. Puts the generated JSON metadata first in the resolver chain, so ASP.NET Core serializes `Todo` without reflection (and uses camelCase web defaults).
3. Each `Map*` lambda is turned into code at compile time by the **Request Delegate Generator**.
4. Every type that goes in or out over HTTP is listed in the JSON context.

**The project file:**

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <PublishAot>true</PublishAot>
    <InvariantGlobalization>true</InvariantGlobalization>
  </PropertyGroup>
</Project>
```

**A small Docker image** (multi-stage, AOT tools installed in the build stage):

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
RUN apt-get update && apt-get install -y clang zlib1g-dev
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -r linux-x64 -o /out

# Only native OS dependencies, no .NET runtime
FROM mcr.microsoft.com/dotnet/runtime-deps:10.0
COPY --from=build /out/TodoAot /app/TodoAot
ENTRYPOINT ["/app/TodoAot"]
```

`runtime-deps` contains only the OS libraries the app needs (OpenSSL, ICU if used...). Microsoft also publishes `-chiseled` (distroless) variants that are even smaller.

### 📋 Methods Explained

| API / setting | What it does (plain words) |
|---|---|
| `WebApplication.CreateSlimBuilder(args)` | Minimal builder for AOT: fewer default services, smaller output. |
| `WebApplication.CreateEmptyBuilder(...)` | Starts with nothing at all; you add every piece yourself (smallest). |
| `ConfigureHttpJsonOptions(...)` | Configures JSON for minimal APIs; used to plug in the source-generated context. |
| `TypeInfoResolverChain.Insert(0, ctx)` | Makes the generated context the first place JSON looks for type info. |
| `builder.WebHost.UseKestrelHttpsConfiguration()` | Adds HTTPS config back (off by default in the slim builder). |
| `dotnet new webapiaot` | Template with all of the above already set up. |
| `runtime-deps` Docker image | Base image with native OS libs only, for AOT or self-contained apps. |

**`CreateBuilder` vs `CreateSlimBuilder`:**

| | `CreateBuilder` | `CreateSlimBuilder` |
|---|---|---|
| IIS integration | Yes | No |
| HTTPS / HTTP/3 config | Yes | No (add back if needed) |
| Logging providers | Console, Debug, EventSource, EventLog | Console only (simple) |
| Regex route constraints | Yes | No (to avoid pulling in Regex) |
| Best for | Normal JIT apps | Native AOT and size-sensitive apps |

### 🏢 Where It's Used in Real Projects

**1. An AOT-friendly health-checked microservice** for Kubernetes:

```csharp
var builder = WebApplication.CreateSlimBuilder(args);
builder.Services.AddHealthChecks();
var app = builder.Build();
app.MapHealthChecks("/healthz");      // Kubernetes liveness/readiness probe
app.MapGet("/price/{sku}", (string sku) => Results.Ok(new Price(sku, 9.99m)));
app.Run();

public record Price(string Sku, decimal Amount);
[JsonSerializable(typeof(Price))] internal partial class Ctx : JsonSerializerContext { }
// (register Ctx with ConfigureHttpJsonOptions as shown above)
```

**2. A gRPC service** (contracts are already source-generated from `.proto` files, so gRPC suits AOT well):

```csharp
var builder = WebApplication.CreateSlimBuilder(args);
builder.Services.AddGrpc();
var app = builder.Build();
app.MapGrpcService<GreeterService>();
app.Run();
```

### 🤔 Which One Should I Use?

| Your ASP.NET Core app | Recommendation |
|---|---|
| Small minimal API or gRPC service, scales often, tight memory | ⭐ Native AOT with `CreateSlimBuilder` |
| Worker service / queue consumer started per job | Native AOT |
| MVC, Razor Pages, Blazor Server | JIT (optionally ReadyToRun for startup) |
| Heavy EF Core, AutoMapper, reflection-based plugins | JIT or ReadyToRun |
| Long-running API on fixed servers, startup rarely matters | JIT (best peak throughput, least effort) |

### 🔑 Key Takeaway

AOT web apps = **minimal APIs or gRPC + `CreateSlimBuilder` + source-generated JSON**, published per RID into a tiny `runtime-deps` image. MVC, Razor Pages and Blazor Server stay on the JIT.

**Memory hook:** "**Slim** builder, **source-gen** JSON, **single** file: the three **S**s of AOT web apps."

---

## Common Mistakes and Gotchas

### What Native AOT Is and How It Works

- Testing only with `dotnet run`. That uses the **JIT**; AOT problems appear only in the **published** build. Test the published executable (and run integration tests against it).
- Forgetting the RID: `PublishAot` needs `-r linux-x64` (or a `<RuntimeIdentifier>`).
- Trying to build a Linux AOT binary on Windows. Cross-OS AOT isn't supported; build in a Linux container.
- Expecting AOT to always be faster. Startup is faster; **peak** throughput of a long-running service can be slightly lower than a fully warmed JIT with Dynamic PGO.

### Trimming, Limitations and AOT-Safe Code

- Ignoring IL2026/IL3050 warnings because "it worked on my machine". It worked under the JIT.
- Hiding warnings with `[UnconditionalSuppressMessage]` without proving the code is safe.
- Using reflection-based JSON (`JsonSerializer.Serialize(obj)`) instead of a context.

```csharp
// ❌ Works under JIT, warns (and may produce {} or throw) under AOT
var json = JsonSerializer.Serialize(order);

// ✅ AOT-safe
var json2 = JsonSerializer.Serialize(order, AppJsonContext.Default.Order);
```

- Choosing a library without checking AOT support. Look for `IsAotCompatible` / "trimming-compatible" notes and test with `PublishAot`.

### Native AOT in ASP.NET Core

- Trying to make an MVC or Razor Pages app AOT. Not supported; use minimal APIs.
- Forgetting a type in the JSON context (for example `List<Todo>` when you only listed `Todo`).

```csharp
// ❌ Only Todo is listed, but the endpoint returns List<Todo>
[JsonSerializable(typeof(Todo))]
internal partial class AppJsonContext : JsonSerializerContext { }

// ✅ List every type that crosses the wire
[JsonSerializable(typeof(Todo))]
[JsonSerializable(typeof(List<Todo>))]
internal partial class AppJsonContext2 : JsonSerializerContext { }
```

- Expecting HTTPS to work out of the box with `CreateSlimBuilder`. Add `UseKestrelHttpsConfiguration()` or terminate TLS at the ingress / reverse proxy.

---

## Try It Yourself

1. **(Easy)** Create a console app with `<PublishAot>true</PublishAot>`. Print `RuntimeFeature.IsDynamicCodeSupported`, run it with `dotnet run` and then as the published executable, and compare the output and the publish folder size.
2. **(Medium)** Serialize a `record Product(string Name, decimal Price)` to JSON in an AOT app. First do it the reflection way and read the warning at publish; then fix it with a `JsonSerializerContext`.
3. **(Medium)** Create a `webapiaot` project, add a `GET /products` endpoint returning a `List<Product>`, publish it for your OS, and measure the time until the first request succeeds compared with the same app published without `PublishAot`.

### Answers

1.
```csharp
using System.Runtime.CompilerServices;
Console.WriteLine(RuntimeFeature.IsDynamicCodeSupported);
// Output (dotnet run):          True
// Output (published AOT exe):   False
```
The AOT publish folder holds one ~1–2 MB executable (plus a `.pdb`), compared with several files and a required runtime for the normal build.

2.
```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var p = new Product("Pen", 1.5m);

// string bad = JsonSerializer.Serialize(p);   // publish: warning IL2026 / IL3050
string good = JsonSerializer.Serialize(p, ProductContext.Default.Product);
Console.WriteLine(good);
// Output: {"Name":"Pen","Price":1.5}

public record Product(string Name, decimal Price);

[JsonSerializable(typeof(Product))]
internal partial class ProductContext : JsonSerializerContext { }
```

3.
```csharp
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
var app = builder.Build();

app.MapGet("/products", () => new List<Product> { new("Pen", 1.5m), new("Book", 12m) });
app.Run();

public record Product(string Name, decimal Price);

[JsonSerializable(typeof(List<Product>))]
internal partial class AppJsonContext : JsonSerializerContext { }
// Output (GET /products): [{"name":"Pen","price":1.5},{"name":"Book","price":12}]
```
```powershell
dotnet publish -c Release -r win-x64
.\bin\Release\net10.0\win-x64\publish\Products.exe
# The console logs "Now listening on: http://localhost:5000" and "Application started".
# Compare the time from launch to "Application started" for the AOT and the non-AOT builds.
```
Typical result: the AOT build is ready in well under 100 ms; the JIT build takes a few hundred ms. Exact numbers depend on the machine.

---

## Interview Questions

### Q1. What is Native AOT? ⭐

> **Answer:** Native AOT (Ahead-Of-Time) compiles a .NET app and its dependencies from IL **directly to native machine code at publish time**, producing a single self-contained executable for one OS and CPU. There is no JIT and no separate runtime to install. It gives very fast startup, low memory and small deployments, at the cost of dynamic features such as runtime code generation and unrestricted reflection.

---

### Q2. How is Native AOT different from JIT and ReadyToRun? ⭐

> **Answer:**

| | JIT | ReadyToRun | Native AOT |
|---|---|---|---|
| When machine code is made | Run time | Publish (+ JIT at run time) | Publish only |
| Startup | Slowest | Faster | Fastest |
| Dynamic code / full reflection | Yes | Yes | No / limited |
| Runtime needed | Yes (unless self-contained) | Yes (unless self-contained) | No |

ReadyToRun keeps the JIT as a fallback and re-optimizes hot code; Native AOT has no JIT at all.

---

### Q3. How do you enable Native AOT?

> **Answer:** Set `<PublishAot>true</PublishAot>` in the csproj and publish for a specific runtime: `dotnet publish -c Release -r linux-x64`. The build machine needs the platform's native toolchain (VS C++ tools on Windows, clang on Linux). `dotnet build`/`run` still use the JIT; only `publish` produces the native binary.

---

### Q4. What is trimming and why does Native AOT need it? ⭐

> **Answer:** Trimming removes code the app never uses, found by static analysis from the entry point. Native AOT always trims so the executable is small. The risk is code reached only via reflection (for example `Type.GetType("Name")`): the analyzer can't see it and may remove it, which is why trim warnings (`IL2026` etc.) must be fixed.

---

### Q5. What are the main limitations of Native AOT? ⭐

> **Answer:** No dynamic assembly loading (`Assembly.LoadFrom`, plugins), no `Reflection.Emit` or other runtime code generation, limited reflection (only for members the trimmer keeps), no `dynamic`, no built-in COM or C++/CLI, one build per OS/CPU, no cross-OS compilation, and many reflection-heavy libraries (MVC, older AutoMapper, Newtonsoft.Json) aren't compatible.

---

### Q6. What do warnings IL2026 and IL3050 mean?

> **Answer:** **IL2026**: you're calling code marked `[RequiresUnreferencedCode]`, which may break after trimming. **IL3050**: you're calling code marked `[RequiresDynamicCode]`, which needs runtime code generation and won't work under Native AOT. Both mean "this might fail at run time"; fix them (usually with a source generator) rather than suppress them.

---

### Q7. How do you use System.Text.Json with Native AOT? ⭐

> **Answer:** Use the **JSON source generator**: create a `partial class` deriving from `JsonSerializerContext`, list every type with `[JsonSerializable(typeof(T))]`, and pass `MyContext.Default.T` to `Serialize`/`Deserialize`. In ASP.NET Core, insert the context into `ConfigureHttpJsonOptions(o => o.SerializerOptions.TypeInfoResolverChain.Insert(0, MyContext.Default))`.

---

### Q8. Which ASP.NET Core app types support Native AOT?

> **Answer:** Minimal APIs, gRPC services and worker services (since .NET 8), along with common middleware such as authentication with JWT, CORS, health checks, rate limiting and output caching. MVC controllers, Razor Pages and Blazor Server are **not** supported; SignalR and EF Core have partial or experimental support.

---

### Q9. What is `WebApplication.CreateSlimBuilder`?

> **Answer:** A lighter alternative to `CreateBuilder` meant for Native AOT. It registers fewer defaults (no IIS integration, no HTTPS/HTTP3 configuration, minimal logging, no regex route constraints) so the trimmer can remove more code and the executable stays small. You add back only what you need.

---

### Q10. What is the Request Delegate Generator?

> **Answer:** A source generator, enabled automatically when `PublishAot` is on, that turns minimal API `Map*` handlers into compiled code at build time. Normally ASP.NET Core builds those delegates at run time using reflection and expression trees, which AOT can't do.

---

### Q11. When should you **not** use Native AOT?

> **Answer:** When the app relies on dynamic features (plugins, MVC, Razor Pages, heavy EF Core, reflection-based libraries), when startup time and memory don't matter (long-running servers that restart rarely), or when you need the best possible **peak** throughput from Dynamic PGO. ReadyToRun is often the better middle ground for faster startup without the restrictions.

---

### Q12. How do source generators help with Native AOT?

> **Answer:** They move work that used to happen at run time with reflection to **compile time**, generating plain C# that the trimmer and AOT compiler can see. Examples: `JsonSerializerContext` for JSON, `[LoggerMessage]` for logging, `[GeneratedRegex]` for regex, `[LibraryImport]` for P/Invoke, the configuration binding generator and the Request Delegate Generator. They also make JIT apps faster.

---

Prev: [csproj, SDK, Target Frameworks and NuGet](04-csproj-SDK-Target-Frameworks-and-NuGet.md)

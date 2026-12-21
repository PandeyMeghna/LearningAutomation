# Assemblies: DLL vs EXE and the GAC

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. What Is an Assembly](#1-what-is-an-assembly)
- [2. DLL vs EXE](#2-dll-vs-exe)
- [3. The GAC, Strong Names and Assembly Loading](#3-the-gac-strong-names-and-assembly-loading)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

When you build a .NET project, the compiler does not hand you loose IL. It packs the IL, a description of every type, and a list of what your code depends on into one file called an **assembly**. The assembly is the unit .NET deploys, versions, loads and secures. Every "Could not load file or assembly" error, every version conflict between two NuGet packages, and every "why is there a `.dll` *and* an `.exe` in my bin folder?" question comes back to assemblies. In the old .NET Framework world there was also a machine-wide shared store for assemblies, the **GAC**, which still shows up in interviews and in legacy projects.

This note covers:
- **What an assembly is**: the manifest, metadata, IL and resources inside it, and the assembly's identity.
- **DLL vs EXE**: what really differs between a class library and an application, and why modern .NET gives you both files.
- **The GAC, strong names and assembly loading**: how .NET Framework shared assemblies machine-wide, why .NET Core dropped that, and what `AssemblyLoadContext` does today.

**Summary to remember:** an **assembly** is a self-describing, versioned package of IL + metadata + manifest. A **DLL** is a library you reference; an **EXE** has an entry point (`Main`) you run. The **GAC** was .NET Framework's shared, strong-named assembly store; modern .NET has no GAC and loads dependencies from the app folder using `deps.json`.

**Before you read this:** [CLR, CTS, CLS, IL, JIT and Managed Code](01-CLR-IL-JIT-and-Managed-Code.md) (IL and metadata), basic C# ([01-CSharp/01-Basics](../../01-CSharp/01-Basics/README.md)).

---

## 1. What Is an Assembly

### 🧭 In a Nutshell

An **assembly** ⭐ is the compiled output of a .NET project: a `.dll` (or `.exe`) file that contains everything the CLR needs to load and run your code.

| Part | What it is | Plain meaning |
|---|---|---|
| ⭐ **Manifest** | The assembly's "ID card and packing list" | Name, version, culture, public key token, list of files and referenced assemblies. |
| ⭐ **Metadata** | Tables describing every type and member | "Class `Order` has method `Total()` returning `decimal`." |
| **IL code** | The compiled method bodies | What the JIT turns into machine code. |
| **Resources** | Embedded files | Images, `.resx` strings, JSON files compiled into the assembly. |

```text
 MyApp.Core.dll
 ┌─────────────────────────────────────┐
 │ PE header (Windows file format)     │
 │ ┌─────────────────────────────────┐ │
 │ │ Manifest                        │ │  name = MyApp.Core, version = 1.2.0.0
 │ │  - references: System.Runtime   │ │
 │ ├─────────────────────────────────┤ │
 │ │ Metadata (types, methods, ...)  │ │
 │ ├─────────────────────────────────┤ │
 │ │ IL code                         │ │
 │ ├─────────────────────────────────┤ │
 │ │ Resources (optional)            │ │
 │ └─────────────────────────────────┘ │
 └─────────────────────────────────────┘
```

**PE** (Portable Executable) is the standard Windows file format for `.dll` and `.exe` files. .NET reuses it on every OS, so the same `.dll` opens on Linux too.

**Assembly identity** ⭐: an assembly is identified by four things, together called its **full name**:

```text
MyApp.Core, Version=1.2.0.0, Culture=neutral, PublicKeyToken=null
   name       version         culture         strong-name key (null = not signed)
```

### 🎯 Why Do We Need It?

Assemblies give you:

1. **A unit of deployment.** You ship files, not loose classes. One project = one assembly = one file to copy.
2. **A unit of versioning.** The version lives in the manifest, so the runtime and NuGet can tell `1.2.0` from `2.0.0`.
3. **Self-description.** Metadata means no header files and no registry entries: reflection, IntelliSense and the CLR all read the assembly itself.
4. **A boundary for `internal`.** The `internal` access modifier means "visible only inside this assembly".

Without assemblies, the old world of native DLLs had **"DLL Hell"**: one program installed a newer `common.dll` over an older one, and other programs that needed the old version broke, because nothing recorded which version each program needed.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a shipping container with a customs label.**
- The **container** is the assembly file.
- The **label on the outside** (manifest) says who sent it, which version, and what other containers it needs.
- The **packing list inside** (metadata) describes every box (type).
- The **boxes** are the IL code; the **brochures** are the resources.

**Real project view:** a typical solution is split into several projects, and each one becomes its own assembly:

```text
MyShop.sln
 ├─ MyShop.Api            → MyShop.Api.dll   (web app, has Main)
 ├─ MyShop.Application    → MyShop.Application.dll
 ├─ MyShop.Domain         → MyShop.Domain.dll
 └─ MyShop.Infrastructure → MyShop.Infrastructure.dll
```

Splitting by assembly enforces architecture: `Domain` can't accidentally call `Infrastructure` if it has no reference to it. What goes wrong otherwise:
- **One giant assembly:** everything can call everything, `internal` means nothing, and every small change rebuilds the whole thing.
- **Too many tiny assemblies (50+ projects):** slow builds and slower startup, because each assembly must be found, loaded and verified.

### 💻 Code Examples

**Simplest example: read your own assembly's identity.**

```csharp
using System.Reflection;

var asm = Assembly.GetExecutingAssembly();
Console.WriteLine(asm.GetName().Name);       // Output: MyApp
Console.WriteLine(asm.GetName().Version);    // Output: 1.0.0.0
Console.WriteLine(asm.FullName);
// Output: MyApp, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
```

**Setting the version in the csproj** (the SDK writes it into the manifest for you):

```xml
<PropertyGroup>
  <Version>1.2.3</Version>                     <!-- NuGet package version -->
  <AssemblyVersion>1.2.0.0</AssemblyVersion>   <!-- what the CLR checks when binding -->
  <FileVersion>1.2.3.456</FileVersion>         <!-- shown in Windows file properties -->
</PropertyGroup>
```

**Listing referenced assemblies and embedded resources:**

```csharp
using System.Reflection;

var asm = typeof(Program).Assembly;

foreach (var r in asm.GetReferencedAssemblies())
    Console.WriteLine($"Needs: {r.Name} {r.Version}");
// Output:
// Needs: System.Runtime 10.0.0.0
// Needs: System.Console 10.0.0.0

foreach (var name in asm.GetManifestResourceNames())
    Console.WriteLine($"Resource: {name}");
// Output: Resource: MyApp.defaults.json   (if you embed one, see below)
```

**Embedding and reading a resource, step by step:**

```xml
<ItemGroup>
  <EmbeddedResource Include="defaults.json" />
</ItemGroup>
```

```csharp
using System.Reflection;

var asm = Assembly.GetExecutingAssembly();
using Stream? s = asm.GetManifestResourceStream("MyApp.defaults.json");
using var reader = new StreamReader(s!);
Console.WriteLine(reader.ReadToEnd());
// Output: { "pageSize": 20 }
```

1. `<EmbeddedResource>` copies `defaults.json` **inside** the assembly at build time.
2. Its resource name is `<RootNamespace>.<file name>`, here `MyApp.defaults.json`.
3. `GetManifestResourceStream` opens it as a stream, with no separate file to deploy.

**`internal` and `InternalsVisibleTo`:** `internal` hides a type from other assemblies, but you can open it to your test project:

```csharp
// In MyShop.Domain (any .cs file)
using System.Runtime.CompilerServices;
[assembly: InternalsVisibleTo("MyShop.Domain.Tests")]

internal class PriceCalculator { public decimal Tax(decimal x) => x * 0.2m; }
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `Assembly.GetExecutingAssembly()` | The assembly that contains the code running right now. |
| `Assembly.GetEntryAssembly()` | The app's main assembly (the one with `Main`). |
| `typeof(T).Assembly` | The assembly where type `T` is defined. |
| `asm.GetName()` | Returns an `AssemblyName` with name, version, culture, public key token. |
| `asm.FullName` | The full identity string. |
| `asm.GetReferencedAssemblies()` | What this assembly depends on (from the manifest). |
| `asm.GetTypes()` | Every type in the assembly (from metadata). |
| `asm.GetManifestResourceStream(name)` | Opens an embedded resource. |
| `asm.Location` | The file path it was loaded from (empty for single-file and AOT apps). |

**Three versions, three jobs** ⭐ (a common interview trap):

| Property | Used by | Example |
|---|---|---|
| `AssemblyVersion` | The CLR, when binding references | `1.2.0.0` |
| `FileVersion` | Windows Explorer, installers | `1.2.3.456` |
| `Version` / `InformationalVersion` | NuGet, humans, "About" screens | `1.2.3-beta+sha.abc123` |

### 🏢 Where It's Used in Real Projects

**1. Showing the build version on a health endpoint**, so ops can check which build is deployed:

```csharp
using System.Reflection;

var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/version", () =>
    typeof(Program).Assembly
        .GetCustomAttribute<AssemblyInformationalVersionAttribute>()?.InformationalVersion);
// Output (GET /version): 1.4.0+9f2c1ab

app.Run();
```

**2. Scanning an assembly to register handlers.** Libraries like MediatR and FluentValidation read an assembly's metadata to find every class that implements an interface:

```csharp
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssembly(typeof(CreateOrderHandler).Assembly));
```

### 🔑 Key Takeaway

An assembly = **manifest + metadata + IL + resources** in one PE file. It is the unit of deployment, versioning and `internal` visibility.

**Memory hook:** "**M**y **M**ail **I**s **R**eady": **M**anifest, **M**etadata, **I**L, **R**esources.

---

## 2. DLL vs EXE

### 🧭 In a Nutshell

Both are assemblies with the same internal structure. The difference is **purpose**:

| | ⭐ DLL (Dynamic Link Library) | ⭐ EXE (Executable) |
|---|---|---|
| What it is | A **library** of reusable code | An **application** you start |
| Entry point (`Main`) | No | Yes |
| Can be run directly | No | Yes |
| Can be referenced by other projects | Yes (normal) | Technically yes, rarely done |
| csproj setting | `<OutputType>Library</OutputType>` (default) | `<OutputType>Exe</OutputType>` |
| Own process / AppDomain | Loads into the caller's process | Starts a new process |

**The modern .NET twist** ⭐: in .NET Core / .NET 5+, even a console or web app compiles **your code into a `.dll`**. The `.exe` next to it is a small native **apphost** (a launcher) that finds the runtime and runs the `.dll`.

```text
bin/Release/net10.0/
  MyApp.dll                 ← your IL code (the real assembly, has Main)
  MyApp.exe                 ← native apphost launcher (Windows); "MyApp" on Linux/macOS
  MyApp.runtimeconfig.json  ← which runtime to use
  MyApp.deps.json           ← which dependencies to load
```

So `dotnet MyApp.dll` and `MyApp.exe` do the same thing. In .NET Framework, by contrast, `MyApp.exe` **was** the managed assembly itself.

### 🎯 Why Do We Need It?

Splitting code into **libraries (DLLs)** and **applications (EXEs)** gives you reuse: one `MyShop.Domain.dll` can be used by the web API, a background worker and the unit tests. The EXE is just the thin "start here" shell. Without libraries, every app would copy-paste the same code, and a bug fix would have to be applied in many places.

The modern apphost design gives you **one portable `.dll`** that runs anywhere with `dotnet`, plus a **convenient native launcher** per OS so users can double-click or run `./MyApp` without typing `dotnet`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a car vs its parts.**
- A **DLL** is an **engine or a gearbox**: very useful, but you can't drive it on its own. Many car models can share the same engine.
- An **EXE** is the **finished car with an ignition key** (`Main`): you can start it, and it uses the parts.
- In modern .NET, the `.exe` apphost is the **ignition key**, and the car itself is the `.dll`.

**Real project view:** in a clean-architecture solution, only `MyShop.Api` (web) and `MyShop.Worker` (background service) are executables. `Domain`, `Application` and `Infrastructure` are DLLs referenced by both.

What goes wrong otherwise:
- **Putting business logic in the EXE project:** you can't reuse it in the worker or test it without starting the whole web app.
- **Referencing an EXE from another EXE:** it builds, but you pull in that app's `Main`, config and startup code; it is a sign the shared code should move to a library.

### 💻 Code Examples

**Simplest example: create one of each.**

```powershell
dotnet new classlib -n Greeter.Lib     # OutputType = Library  → Greeter.Lib.dll
dotnet new console  -n Greeter.App     # OutputType = Exe      → Greeter.App.dll + apphost
dotnet add Greeter.App reference Greeter.Lib
```

```csharp
// Greeter.Lib/Greeter.cs  (library: no Main)
namespace Greeter.Lib;
public static class Greeter
{
    public static string Hello(string name) => $"Hello, {name}!";
}
```

```csharp
// Greeter.App/Program.cs  (executable: top-level statements = Main)
using Greeter.Lib;
Console.WriteLine(Greeter.Hello("Asha"));
// Output: Hello, Asha!
```

**Both ways to run the app:**

```powershell
dotnet build Greeter.App
dotnet Greeter.App/bin/Debug/net10.0/Greeter.App.dll   # through the dotnet host
./Greeter.App/bin/Debug/net10.0/Greeter.App.exe        # through the apphost (Windows)
# Output (both): Hello, Asha!
```

**Checking from code whether an assembly has an entry point:**

```csharp
using System.Reflection;

var app = Assembly.GetEntryAssembly()!;
var lib = typeof(Greeter.Lib.Greeter).Assembly;

Console.WriteLine(app.EntryPoint?.Name ?? "none");   // Output: <Main>$
Console.WriteLine(lib.EntryPoint?.Name ?? "none");   // Output: none
```

`<Main>$` is the name the compiler gives the hidden `Main` method created from top-level statements.

**Turning the apphost off** (for example, in a Docker image where you always run `dotnet app.dll`):

```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <UseAppHost>false</UseAppHost>   <!-- only MyApp.dll is produced -->
</PropertyGroup>
```

### 📋 Methods Explained

| Setting / API | What it does (plain words) |
|---|---|
| `<OutputType>Library</OutputType>` | Build a DLL (default for class libraries). |
| `<OutputType>Exe</OutputType>` | Build an application with an entry point. |
| `<OutputType>WinExe</OutputType>` | Windows GUI app (WPF/WinForms): no console window opens. |
| `<UseAppHost>` | Produce (true) or skip (false) the native launcher. |
| `<AssemblyName>` | Change the output file name (default = project name). |
| `Assembly.EntryPoint` | The `Main` method, or `null` for a library. |

**How the apphost starts your app (step by step):**

1. You run `MyApp.exe`.
2. The apphost reads `MyApp.runtimeconfig.json` to see which runtime version is needed.
3. It finds an installed runtime (or the bundled one in a self-contained app).
4. It loads the CLR and tells it to run `MyApp.dll`'s `Main`.

### 🏢 Where It's Used in Real Projects

**1. One library, two executables.** A web API and a nightly import job share the same domain DLL:

```xml
<!-- MyShop.Api.csproj and MyShop.ImportJob.csproj both contain: -->
<ItemGroup>
  <ProjectReference Include="..\MyShop.Domain\MyShop.Domain.csproj" />
</ItemGroup>
```

**2. A single-file CLI tool.** Teams shipping an internal command-line tool bundle the DLLs into one executable so users get one file to copy:

```powershell
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
# Output: bin/Release/net10.0/win-x64/publish/mytool.exe   (one file)
```

### 🤔 Which One Should I Use?

| You are building... | OutputType |
|---|---|
| Shared business logic, data access, helpers | `Library` (DLL) |
| Console app, web API, worker service | `Exe` |
| WPF / WinForms desktop app | `WinExe` |
| Unit test project | `Library` style, run by the test host (the SDK sets this up) |

### 🔑 Key Takeaway

DLL = library, no `Main`, gets loaded by others. EXE = application, has `Main`, gets started. In modern .NET your app's code is **always in a `.dll`**; the `.exe` is just a native launcher.

**Rule of thumb:** "A DLL is **called**, an EXE is **started**."

---

## 3. The GAC, Strong Names and Assembly Loading

### 🧭 In a Nutshell

- **GAC** ⭐ (Global Assembly Cache) is a **machine-wide folder** in **.NET Framework** (`C:\Windows\Microsoft.NET\assembly`) where shared assemblies are installed once and used by every app on the machine. Many versions of the same assembly can live side by side.
- **Strong name** ⭐ is a digital signature on an assembly made with a public/private key pair. It gives the assembly a unique identity (name + version + culture + **public key token**). Only strong-named assemblies can go into the GAC.
- **Modern .NET (Core, 5+) has no GAC.** ⭐ Each app carries its own dependencies in its folder, listed in `deps.json`. Shared framework assemblies come from the installed runtime folder (`dotnet/shared/Microsoft.NETCore.App/10.0.x`).
- **`AssemblyLoadContext`** is the modern API for loading assemblies at runtime (for plugins) and for isolating them from each other.

```mermaid
flowchart LR
    subgraph FW[".NET Framework"]
        A1["App A"] --> GAC["GAC (machine-wide)"]
        A2["App B"] --> GAC
    end
    subgraph NET[".NET 5+"]
        B1["App A folder: its own DLLs"]
        B2["App B folder: its own DLLs"]
        B1 --> RT["Shared runtime folder (framework only)"]
        B2 --> RT
    end
```

### 🎯 Why Do We Need It?

The GAC was designed to give you **sharing and side-by-side versions**: install a library once, let many apps use it, and keep version 1.0 and 2.0 both available so old apps don't break. It was Microsoft's cure for DLL Hell on Windows.

Modern .NET dropped it because app-local dependencies give you **isolation and simple deployment**: you copy one folder (or one container image) and it works, with no admin install step, no machine-wide state, and no surprise "someone updated the GAC and my app changed". Disk is cheap; predictability is worth more.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a shared office library vs your own bookshelf.**
- The **GAC** is a **company library**: one copy of each book for everyone, with every edition kept. You need a librarian (admin rights, `gacutil`) to add a book, and each book must carry an official stamp (strong name).
- **Modern .NET** gives each team **its own bookshelf** (the app folder). Slightly more copies, but nobody can swap your book behind your back.

**Real project view:** you will still meet the GAC when you maintain **.NET Framework** apps: SharePoint farms, old BizTalk solutions, COM-visible components, or Office add-ins installed into the GAC by an MSI installer. When you **migrate** such an app to .NET 8/10, the GAC references become NuGet packages or project references copied into the output folder.

What goes wrong with the GAC:
- **Hidden dependency:** the app works on the dev box because the DLL is in its GAC, then fails on a fresh server. The deployment wasn't really self-contained.
- **Binding redirects mess:** two libraries want different versions of `Newtonsoft.Json`; in .NET Framework you fix it with `<bindingRedirect>` in `app.config`/`web.config`. Get it wrong and you see `FileLoadException: The located assembly's manifest definition does not match`.

### 💻 Code Examples

**Simplest example: strong-naming an assembly** (still useful today for libraries consumed by .NET Framework apps):

```powershell
sn -k MyKey.snk          # .NET Framework SDK tool: create a key pair
```

```xml
<PropertyGroup>
  <SignAssembly>true</SignAssembly>
  <AssemblyOriginatorKeyFile>MyKey.snk</AssemblyOriginatorKeyFile>
</PropertyGroup>
```

```csharp
Console.WriteLine(typeof(Program).Assembly.FullName);
// Output: MyLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=3a1f8c0e2b9d4c71
```

The `PublicKeyToken` is a short hash of the public key. Before signing it was `null`.

**Installing into the GAC (.NET Framework only, admin prompt):**

```powershell
gacutil /i MyLib.dll     # install
gacutil /l MyLib         # list: MyLib, Version=1.0.0.0, ..., PublicKeyToken=3a1f8c0e2b9d4c71
gacutil /u MyLib         # uninstall
```

**A .NET Framework binding redirect** (old world, `web.config`):

```xml
<runtime>
  <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
    <dependentAssembly>
      <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" culture="neutral" />
      <bindingRedirect oldVersion="0.0.0.0-13.0.0.0" newVersion="13.0.0.0" />
    </dependentAssembly>
  </assemblyBinding>
</runtime>
```

In modern .NET you don't write these: NuGet picks one version for the whole app and the runtime accepts a **higher** version than the one a library was compiled against.

**Modern loading: a simple plugin with `AssemblyLoadContext`, step by step.**

```csharp
using System.Reflection;
using System.Runtime.Loader;

// Shared contract (in a library referenced by both host and plugin)
public interface IPlugin { string Run(); }

class PluginContext : AssemblyLoadContext
{
    private readonly AssemblyDependencyResolver _resolver;
    public PluginContext(string pluginPath) : base(isCollectible: true)
        => _resolver = new AssemblyDependencyResolver(pluginPath);

    protected override Assembly? Load(AssemblyName name)
    {
        string? path = _resolver.ResolveAssemblyToPath(name);
        return path is null ? null : LoadFromAssemblyPath(path);   // null = use the default context
    }
}

var ctx = new PluginContext(@"C:\plugins\Hello\Hello.dll");
Assembly asm = ctx.LoadFromAssemblyPath(@"C:\plugins\Hello\Hello.dll");
var plugin = (IPlugin)Activator.CreateInstance(asm.GetTypes().First(t => typeof(IPlugin).IsAssignableFrom(t)))!;
Console.WriteLine(plugin.Run());   // Output: Hello from plugin
ctx.Unload();                      // collectible context: the plugin can be unloaded
```

1. `PluginContext` is a separate **load context**, so the plugin's own dependencies (even other versions) don't clash with the host's.
2. `AssemblyDependencyResolver` reads the plugin's `deps.json` to find its dependencies.
3. Returning `null` from `Load` means "let the default context load it", which keeps the shared `IPlugin` type the same in host and plugin.
4. `isCollectible: true` + `Unload()` lets you remove the plugin from memory, the modern replacement for unloading an AppDomain.

### 📋 Methods Explained

| Tool / API | What it does (plain words) |
|---|---|
| `sn -k key.snk` | Creates a strong-name key pair. |
| `<SignAssembly>` + `<AssemblyOriginatorKeyFile>` | Signs the assembly with that key at build time. |
| `gacutil /i /l /u` | Installs, lists, uninstalls GAC assemblies (.NET Framework). |
| `<bindingRedirect>` | Tells .NET Framework "whenever someone asks for old version X, give them version Y". |
| `AssemblyLoadContext.Default` | The context your app's normal assemblies load into. |
| `new AssemblyLoadContext(name, isCollectible)` | A separate, optionally unloadable, context for plugins. |
| `LoadFromAssemblyPath(path)` | Loads an assembly from a file into that context. |
| `AssemblyDependencyResolver` | Finds a plugin's dependencies using its `deps.json`. |
| `AppDomain.CurrentDomain.GetAssemblies()` | Lists every assembly loaded right now. |

**How the runtime finds an assembly (probing), old vs new:**

| Step | .NET Framework | .NET 5+ |
|---|---|---|
| 1 | Check the GAC (strong-named only) | Check the shared framework (from `runtimeconfig.json`) |
| 2 | Look in the app folder (`bin`) | Look at paths listed in `deps.json` |
| 3 | Check `<probing>` subfolders from config | Raise `AssemblyLoadContext.Resolving` event |
| Fail | `FileNotFoundException` | `FileNotFoundException` |

### 🏢 Where It's Used in Real Projects

**1. Diagnosing which version actually got loaded.** A team suspects an old DLL is being picked up:

```csharp
foreach (var a in AppDomain.CurrentDomain.GetAssemblies().OrderBy(a => a.GetName().Name))
    Console.WriteLine($"{a.GetName().Name,-30} {a.GetName().Version}  {a.Location}");
// Output (part):
// Newtonsoft.Json                13.0.0.0  C:\app\Newtonsoft.Json.dll
// System.Private.CoreLib         10.0.0.0  C:\Program Files\dotnet\shared\Microsoft.NETCore.App\10.0.0\...
```

**2. A plugin-based product.** A reporting tool lets customers drop extra exporter DLLs into a `plugins` folder; each one loads into its own `AssemblyLoadContext` so a plugin built against an older JSON library doesn't break the host.

### 🤔 Which One Should I Use?

| Need | .NET Framework answer | Modern .NET answer |
|---|---|---|
| Share a library between apps | GAC | NuGet package, each app gets its own copy |
| Run two versions side by side | GAC + strong names | Separate apps, or separate `AssemblyLoadContext` |
| Fix version conflicts | `<bindingRedirect>` | Automatic (highest version wins via NuGet) |
| Load / unload plugins | Separate `AppDomain` | Collectible `AssemblyLoadContext` |
| Tamper-proof identity | Strong name | Authenticode / NuGet package signing (strong naming is optional) |

### 🔑 Key Takeaway

The GAC was .NET Framework's machine-wide store for strong-named, shared assemblies. Modern .NET has **no GAC**: dependencies live with the app, `deps.json` lists them, and `AssemblyLoadContext` handles dynamic loading.

**Memory hook:** "**G**AC = **G**one After Core."

---

## Common Mistakes and Gotchas

### What Is an Assembly

- Mixing up `AssemblyVersion`, `FileVersion` and package `Version`. Only `AssemblyVersion` affects binding; changing it on every build can break consumers on .NET Framework.
- Thinking a namespace equals an assembly. One assembly can contain many namespaces, and one namespace can be spread across assemblies (`System.Collections` is).
- Using `InternalsVisibleTo` for production code to "share a bit". It is meant for tests; otherwise make the API public or move it.

```csharp
// ❌ Namespace = assembly assumption
// "I added using MyShop.Domain; why can't the compiler find the type?"
// ✅ You need a ProjectReference / PackageReference to the assembly, not just a using.
```

### DLL vs EXE

- Trying to run a class library: `dotnet MyLib.dll` fails because there is no entry point.
- Copying only `MyApp.exe` to a server. In modern .NET it is just a launcher; it needs `MyApp.dll`, `runtimeconfig.json`, `deps.json` and the dependencies. Use `dotnet publish`.
- Expecting `Assembly.Location` to always be a path. In single-file and Native AOT apps it is an empty string; use `AppContext.BaseDirectory` instead.

```csharp
// ❌ Empty string in single-file / AOT apps
var dir = Path.GetDirectoryName(Assembly.GetEntryAssembly()!.Location);
// ✅ Works everywhere
var dir2 = AppContext.BaseDirectory;
```

### The GAC, Strong Names and Assembly Loading

- Looking for the GAC in .NET 8/10. It does not exist there; `gacutil` and `Assembly.LoadWithPartialName` are .NET Framework concepts.
- Treating a strong name as security. It proves identity, not trust. Microsoft says not to rely on it for security; use Authenticode or package signing.
- Loading the same assembly twice (into two contexts) and then casting between them. The types are **different** to the CLR, so you get `InvalidCastException` even though the names match. Keep shared contracts in the default context.

---

## Try It Yourself

1. **(Easy)** Create a console app and print its assembly name, version, and the list of assemblies it references.
2. **(Easy)** Create a class library and a console app that references it. Build, then list the files in the console app's `bin` folder and explain what each one is.
3. **(Medium)** Set `<Version>2.1.0-beta</Version>` in a project and print the `AssemblyVersion`, `FileVersion` and `InformationalVersion` from code. Explain why they differ.

### Answers

1.
```csharp
using System.Reflection;

var asm = Assembly.GetExecutingAssembly();
Console.WriteLine($"{asm.GetName().Name} {asm.GetName().Version}");
foreach (var r in asm.GetReferencedAssemblies())
    Console.WriteLine($"  needs {r.Name}");
// Output:
// MyApp 1.0.0.0
//   needs System.Runtime
//   needs System.Console
```

2. You'll see:
- `App.dll`: your app's IL (the assembly with `Main`).
- `App.exe` (or `App` on Linux/macOS): the native apphost launcher.
- `Lib.dll`: the referenced class library, copied next to the app.
- `App.runtimeconfig.json`: which .NET runtime to use.
- `App.deps.json`: the dependency list the runtime uses to find `Lib.dll`.
- `.pdb` files: debug symbols (line numbers for stack traces).

3.
```csharp
using System.Diagnostics;
using System.Reflection;

var asm = Assembly.GetExecutingAssembly();
Console.WriteLine(asm.GetName().Version);                                          // Output: 2.1.0.0
Console.WriteLine(FileVersionInfo.GetVersionInfo(asm.Location).FileVersion);       // Output: 2.1.0.0
Console.WriteLine(asm.GetCustomAttribute<AssemblyInformationalVersionAttribute>()!
                     .InformationalVersion);                                       // Output: 2.1.0-beta+<commit sha>
```
`AssemblyVersion` and `FileVersion` must be four numbers, so the SDK drops the `-beta` suffix. Only the informational version keeps the full text (and the SDK appends the Git commit hash when source info is available).

---

## Interview Questions

### Q1. What is an assembly in .NET? ⭐

> **Answer:** An assembly is the compiled unit of deployment, versioning and security in .NET. It is a `.dll` or `.exe` file that contains a **manifest** (identity and references), **metadata** (type descriptions), **IL code** and optional **resources**. It is self-describing, so the CLR needs no registry entries or header files to use it.

---

### Q2. What is the difference between a DLL and an EXE? ⭐

> **Answer:** Both are assemblies. An **EXE** has an entry point (`Main`) and starts its own process. A **DLL** has no entry point; it is a library loaded into the process of the app that uses it. In modern .NET, an app's code is compiled into a `.dll`, and the `.exe` is a small native apphost that starts the runtime and runs that `.dll`.

| | DLL | EXE |
|---|---|---|
| Entry point | No | Yes |
| Runs on its own | No | Yes |
| Typical use | Shared libraries | Console, web, desktop apps |

---

### Q3. What is the assembly manifest?

> **Answer:** The part of the assembly that describes the assembly itself: its name, version, culture, public key token, the files it contains, and the other assemblies it references (with their versions). The CLR reads it to resolve and load dependencies.

---

### Q4. What is the GAC? ⭐

> **Answer:** The **Global Assembly Cache** is a machine-wide store in **.NET Framework** for assemblies shared by many applications. Only strong-named assemblies can be installed there, and multiple versions can live side by side. **.NET Core and .NET 5+ have no GAC**: each app ships its dependencies in its own folder (listed in `deps.json`), and framework assemblies come from the installed shared runtime.

---

### Q5. What is a strong name and why was it needed?

> **Answer:** A strong name is a signature made with a public/private key pair that gives an assembly a unique identity: **name + version + culture + public key token**. It was required for the GAC and for strict version binding in .NET Framework. In modern .NET, strong naming is optional and is **not** a security feature; it mainly helps libraries that .NET Framework apps consume.

---

### Q6. What is DLL Hell and how does .NET avoid it?

> **Answer:** DLL Hell is when installing one app overwrites a shared DLL with a different version and breaks other apps. .NET avoids it with **versioned assembly identities** (in the manifest), **side-by-side versions** in the GAC (.NET Framework), and in modern .NET by **app-local dependencies**, so apps don't share library files at all.

---

### Q7. Why don't .NET Core / .NET 5+ apps use the GAC? ⭐

> **Answer:** To make apps **isolated and xcopy-deployable** across Windows, Linux and macOS. Machine-wide shared state caused hidden dependencies and surprise breakages. Now each app carries its dependencies, NuGet resolves one version per app, and the only shared pieces are the versioned framework runtimes, which can be installed side by side.

---

### Q8. What are binding redirects, and do you need them in .NET 8?

> **Answer:** In .NET Framework, a `<bindingRedirect>` in `app.config`/`web.config` tells the runtime to load a newer version of an assembly when an older one is requested, fixing conflicts between libraries. In .NET Core / .NET 5+ they are **not needed**: the runtime accepts a higher version than requested, and NuGet picks a single version for the whole app.

---

### Q9. What is `AssemblyLoadContext`?

> **Answer:** The modern .NET API for loading assemblies at runtime and isolating them. Each context can hold its own versions of dependencies, and a **collectible** context can be **unloaded**. It replaces separate AppDomains (which modern .NET doesn't support for isolation) and is used for plugin systems.

---

### Q10. What is the difference between `AssemblyVersion`, `FileVersion` and `InformationalVersion`?

> **Answer:** `AssemblyVersion` is part of the assembly identity and is what the CLR uses when binding references. `FileVersion` is the Win32 file version shown in Windows Explorer. `InformationalVersion` is a free-text product version (for example `2.1.0-beta+abc123`) for humans and "About" screens. NuGet's `<Version>` sets defaults for all three.

---

### Q11. What does `InternalsVisibleTo` do?

> **Answer:** `internal` members are visible only inside their own assembly. `[assembly: InternalsVisibleTo("Other.Assembly")]` lets one named assembly, usually a test project, see them too, so you can unit-test internal classes without making them public.

---

### Q12. You see "Could not load file or assembly 'X, Version=...'" in production. How do you approach it?

> **Answer:** It is a **deployment or versioning** problem, not a code bug. Check that `X.dll` is in the publish folder and listed in `deps.json`; check the requested vs available version (`FileLoadException` means it was found but the version or identity didn't match). On .NET Framework, also check the GAC and binding redirects. Use `dotnet publish` instead of copying files by hand, and log loaded assemblies with `AppDomain.CurrentDomain.GetAssemblies()` if needed.

---

Prev: [CLR, CTS, CLS, IL, JIT and Managed Code](01-CLR-IL-JIT-and-Managed-Code.md) · Next: [.NET Versions: Framework vs Core vs .NET 5+, LTS and STS](03-DotNet-Versions-Framework-Core-LTS-STS.md)

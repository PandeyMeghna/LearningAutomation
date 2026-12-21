# csproj, SDK, Target Frameworks and NuGet

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The csproj File and the .NET SDK](#1-the-csproj-file-and-the-net-sdk)
- [2. Target Frameworks and Multi-Targeting](#2-target-frameworks-and-multi-targeting)
- [3. NuGet Packages](#3-nuget-packages)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Every .NET project is described by one small XML file, the **`.csproj`**. It tells the build what kind of output to make (library or app), which .NET version to target, which other projects and **NuGet packages** it depends on, and how to compile and publish. The **.NET SDK** reads that file and does the actual work. When a build fails on CI but works locally, when two packages fight over a version, or when someone asks "how do I share settings across 40 projects?", the answer is in the csproj, the SDK and NuGet. Senior interviews often include "walk me through a csproj" or "how do you manage package versions in a large solution?".

This note covers:
- **csproj and the SDK**: what an SDK-style project file contains, what `Sdk="Microsoft.NET.Sdk.Web"` gives you, MSBuild properties and items, and `Directory.Build.props`.
- **Target frameworks**: what a TFM (target framework moniker) is, OS-specific targets, multi-targeting, and runtime identifiers.
- **NuGet packages**: adding packages, versions and ranges, transitive dependencies, Central Package Management, private feeds, and creating your own package.

**Summary to remember:** the **csproj** is an **MSBuild** file that declares *what* to build; the **SDK** supplies *how* (default targets, file globbing, compilers). `TargetFramework` (e.g. `net10.0`) picks the API set and runtime. **NuGet** is .NET's package manager: `PackageReference` in the csproj, packages restored from nuget.org or a private feed.

**Before you read this:** [Assemblies: DLL vs EXE and the GAC](02-Assemblies-DLL-EXE-and-GAC.md) and [.NET Versions: Framework vs Core vs .NET 5+, LTS and STS](03-DotNet-Versions-Framework-Core-LTS-STS.md).

---

## 1. The csproj File and the .NET SDK

### 🧭 In a Nutshell

- **`.csproj`** ⭐ is an XML **MSBuild** project file. **MSBuild** is the build engine behind `dotnet build` and Visual Studio. The file is made of:
  - **Properties** (`<PropertyGroup>`): single values like `TargetFramework`, `Nullable`, `OutputType`.
  - **Items** (`<ItemGroup>`): lists of things like `PackageReference`, `ProjectReference`, `Compile`, `None`, `Content`.
  - **Targets**: build steps (compile, copy, pack). The SDK supplies these; you rarely write your own.
- **SDK-style project** ⭐: the short, modern format that starts with `<Project Sdk="...">`. The SDK provides sensible defaults, so a working project is only a few lines.
- **.NET SDK** is the installed toolset (compilers, MSBuild, `dotnet` CLI, templates). The `Sdk` attribute chooses which **MSBuild SDK** (set of defaults) to import:

| `Sdk` attribute | Use for | Adds |
|---|---|---|
| `Microsoft.NET.Sdk` | Console apps, class libraries | Basic C# build |
| ⭐ `Microsoft.NET.Sdk.Web` | ASP.NET Core apps | Reference to the ASP.NET Core shared framework, `wwwroot` handling, web-specific implicit usings |
| `Microsoft.NET.Sdk.Worker` | Background worker services | Hosting packages and defaults |
| `Microsoft.NET.Sdk.Razor` | Razor class libraries | Razor compilation |
| `Microsoft.NET.Sdk.BlazorWebAssembly` | Blazor WebAssembly apps | WASM build and publish |

### 🎯 Why Do We Need It?

The csproj + SDK gives you **one readable source of truth** for how a project builds, that works the same in Visual Studio, VS Code, Rider and a Linux CI agent. The SDK's defaults mean you only write what is **different** about your project.

Before SDK-style projects (the .NET Framework era), a csproj was hundreds of lines: every `.cs` file listed by hand, GUIDs, `HintPath`s to DLLs and a separate `packages.config`. Merge conflicts were constant and hand-edits were risky.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a recipe card and a professional kitchen.**
- The **csproj** is the **recipe card**: "a cake (output type), for 10 people (target framework), using these ingredients (packages)".
- The **SDK** is the **professional kitchen**: ovens, standard techniques and default steps already in place. The card doesn't have to say "preheat the oven"; the kitchen knows.
- **`Directory.Build.props`** is the **restaurant's house rules** that apply to every recipe ("always use unsalted butter").

**Real project view:** in a solution with 30 projects, common settings (nullable, warnings as errors, language version, company name) live in one `Directory.Build.props` at the repository root, and package versions live in one `Directory.Packages.props`. Each csproj stays 10–20 lines.

What goes wrong otherwise:
- **Settings copy-pasted into every csproj** drift apart: one project has `Nullable` off and lets null bugs through.
- **Hand-listing files** (old style) means a new file isn't compiled until someone edits the csproj, or a deleted file breaks the build.

### 💻 Code Examples

**Simplest example: a complete console app project.**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

That's all. Every `.cs` file in the folder (and subfolders) is compiled automatically: this is called **default globbing**.

**A fuller ASP.NET Core project, explained line by line:**

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">                          <!-- 1 -->

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>                <!-- 2 -->
    <Nullable>enable</Nullable>                               <!-- 3 -->
    <ImplicitUsings>enable</ImplicitUsings>                   <!-- 4 -->
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>       <!-- 5 -->
    <RootNamespace>MyShop.Api</RootNamespace>
    <UserSecretsId>b7d1c2a4-1111-2222-3333-444455556666</UserSecretsId>  <!-- 6 -->
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore" Version="9.0.0" />    <!-- 7 -->
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\MyShop.Application\MyShop.Application.csproj" />  <!-- 8 -->
  </ItemGroup>

  <ItemGroup>
    <Content Update="appsettings.Local.json" CopyToPublishDirectory="Never" />  <!-- 9 -->
    <None Include="seed-data.csv" CopyToOutputDirectory="PreserveNewest" />     <!-- 10 -->
  </ItemGroup>

</Project>
```

1. The **Web SDK**: references ASP.NET Core and treats `appsettings*.json` and `wwwroot/**` as content.
2. Build for .NET 10.
3. Turn on **nullable reference types**: the compiler warns when something might be null.
4. **Implicit usings**: common `using` lines (`System`, `System.Linq`, `Microsoft.AspNetCore.Builder`...) are added for you.
5. Any compiler warning fails the build: keeps code clean.
6. Links the project to a **user secrets** store on the dev machine (secrets kept out of Git).
7. A **NuGet package** dependency (section 3).
8. A **project reference**: build and use another project in the solution.
9. `Update` changes an item the SDK already added (here: don't publish a local-only config).
10. `Include` adds a new item; this file is copied to `bin` when it changes.

**Shared settings for every project with `Directory.Build.props`** (put it in the repo root; MSBuild finds it automatically by walking up the folders):

```xml
<Project>
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <Company>MyShop Ltd</Company>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
  </PropertyGroup>
</Project>
```

**Useful CLI commands:**

```powershell
dotnet new webapi -n MyShop.Api                      # create a project from a template
dotnet sln add MyShop.Api                            # add it to the solution
dotnet add MyShop.Api reference MyShop.Application   # adds a ProjectReference
dotnet build -c Release                              # restore + compile
dotnet build -v:diag > build.log                     # very detailed log to see property values
```

### 📋 Methods Explained

**Common properties:**

| Property | What it does (plain words) |
|---|---|
| `OutputType` | `Exe`, `WinExe` or `Library` (default). |
| `TargetFramework` / `TargetFrameworks` | Which .NET to build for (one, or several separated by `;`). |
| `Nullable` | `enable` turns on nullable reference type warnings. |
| `ImplicitUsings` | `enable` adds common `using` directives automatically. |
| `LangVersion` | C# language version (default follows the TFM: C# 14 for `net10.0`). |
| `TreatWarningsAsErrors` | Fails the build on any warning. |
| `RootNamespace` / `AssemblyName` | Default namespace for new files / output file name. |
| `Version` | Package and assembly version. |
| `InvariantGlobalization` | Drops culture data for smaller, faster apps (all cultures behave like invariant). |
| `RuntimeIdentifier` | Which OS/CPU to publish for (e.g. `linux-x64`). |

**Common items:**

| Item | What it does (plain words) |
|---|---|
| `PackageReference` | Depend on a NuGet package. |
| `ProjectReference` | Depend on another project in the solution. |
| `Compile` | C# files to compile (auto-included by globbing). |
| `Content` | Files that are part of the app output (web SDK: `wwwroot`, `appsettings`). |
| `None` | Other files; only copied if you say so. |
| `EmbeddedResource` | Files compiled **into** the assembly. |
| `InternalsVisibleTo` | Item form of the `[InternalsVisibleTo]` attribute (.NET 5+ SDK). |

**How MSBuild evaluates a project (order matters):**

1. `Directory.Build.props` (walking up from the project folder).
2. The SDK's `Sdk.props` (defaults).
3. **Your csproj** contents.
4. The SDK's `Sdk.targets` (build steps that use the final property values).
5. `Directory.Build.targets` (walking up).

Later values win, so your csproj overrides `Directory.Build.props`.

### 🏢 Where It's Used in Real Projects

**1. Enforcing code quality across a whole repository** with one root file:

```xml
<!-- Directory.Build.props at repo root -->
<Project>
  <PropertyGroup>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>   <!-- .editorconfig rules break the build -->
  </PropertyGroup>
</Project>
```

**2. A test project that reaches into internals** without an attribute in code:

```xml
<!-- MyShop.Domain.csproj -->
<ItemGroup>
  <InternalsVisibleTo Include="MyShop.Domain.Tests" />
</ItemGroup>
```

### 🤔 Which One Should I Use?

| Setting belongs to... | Put it in |
|---|---|
| One project only | That project's `.csproj` |
| All (or most) projects in the repo | `Directory.Build.props` |
| Custom build steps for all projects | `Directory.Build.targets` |
| Package versions for all projects | `Directory.Packages.props` (section 3) |
| SDK version for the repo | `global.json` |
| Developer-only secrets | User secrets (`dotnet user-secrets`), never the csproj |

### 🔑 Key Takeaway

The csproj is a short **MSBuild** file: **properties** (settings) + **items** (lists of files and references). The **SDK** fills in everything else. Share common settings with `Directory.Build.props`.

**Memory hook:** "**P**roperties are **P**references, **I**tems are **I**ngredients, the **S**DK is the **S**tove."

---

## 2. Target Frameworks and Multi-Targeting

### 🧭 In a Nutshell

- **Target framework** ⭐ = the .NET version (and optionally OS) your project is built for. It decides **which APIs you can call** and **which runtime the app needs**.
- It is written as a short code called a **TFM** (Target Framework Moniker):

| TFM | Meaning |
|---|---|
| `net10.0` | .NET 10, any OS |
| `net10.0-windows` | .NET 10 + Windows-only APIs (WPF, WinForms, registry) |
| `net10.0-android`, `net10.0-ios` | .NET 10 for mobile (MAUI) |
| `netstandard2.0` | .NET Standard 2.0 library (runs on Framework and modern .NET) |
| `net48` | .NET Framework 4.8 |

- **Multi-targeting**: `<TargetFrameworks>` (plural) builds the project once per TFM, so one library can support several runtimes.
- **Runtime Identifier (RID)** ⭐: names the OS + CPU for publishing native, self-contained output: `win-x64`, `linux-x64`, `linux-arm64`, `osx-arm64`, `linux-musl-x64` (Alpine). TFM = *which .NET*; RID = *which machine*.

### 🎯 Why Do We Need It?

TFMs give you **compile-time safety about where your code can run**: if you target `net8.0`, the compiler stops you using a .NET 10-only API, so you don't find out in production. Multi-targeting lets **one NuGet package serve many consumers** (old .NET Framework apps and new .NET 10 apps) and use newer, faster APIs where they exist. RIDs let you ship **self-contained apps** that carry the runtime with them.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a plug adapter.**
- The **TFM** is the **voltage standard** your device is built for (230 V in Europe, 120 V in the US).
- **Multi-targeting** is a **multi-voltage charger**: one product, works in both countries, uses the best mode in each.
- The **RID** is the **plug shape** for a specific country (Type C, Type A).

**Real project view:** a company's internal `Company.Logging` NuGet package targets `netstandard2.0;net8.0;net10.0`. Old .NET Framework services get the `netstandard2.0` build; new services get the `net10.0` build that uses faster APIs. Meanwhile, the web API is published with `-r linux-x64` for its Docker image.

What goes wrong otherwise:
- **Targeting too new** in a library: consumers on .NET 8 can't install it (`NU1202: Package is not compatible with net8.0`).
- **Targeting only `netstandard2.0`** forever: you miss newer APIs (Span-based overloads, `FrozenDictionary`) and modern apps run slower code.
- **Wrong RID for Alpine:** publishing `linux-x64` for an Alpine (musl) image fails at startup; you need `linux-musl-x64`.

### 💻 Code Examples

**Simplest example: change the target and see the API set change.**

```xml
<TargetFramework>net8.0</TargetFramework>
```

```csharp
string[] fruits = ["apple", "avocado", "banana"];
var counts = fruits.CountBy(f => f[0]);   // ❌ error CS1061 on net8.0: CountBy is .NET 9+
```

Change to `net10.0` and it compiles:

```csharp
foreach (var (letter, n) in fruits.CountBy(f => f[0]))
    Console.WriteLine($"{letter}: {n}");
// Output:
// a: 2
// b: 1
```

**Multi-targeting a library, step by step:**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFrameworks>netstandard2.0;net8.0;net10.0</TargetFrameworks>
  </PropertyGroup>

  <!-- A package only the old target needs -->
  <ItemGroup Condition="'$(TargetFramework)' == 'netstandard2.0'">
    <PackageReference Include="System.Text.Json" Version="9.0.0" />
  </ItemGroup>
</Project>
```

```csharp
public static class TextUtil
{
    public static int CountSpaces(string s)
    {
#if NET8_0_OR_GREATER
        return s.AsSpan().Count(' ');            // fast Span-based API (.NET 8+)
#else
        int n = 0; foreach (char c in s) if (c == ' ') n++;   // fallback for netstandard2.0
        return n;
#endif
    }
}
// Output (any target): TextUtil.CountSpaces("a b c") == 2
```

1. The SDK builds three times: `bin/Debug/netstandard2.0/`, `bin/Debug/net8.0/`, `bin/Debug/net10.0/`.
2. `Condition` adds the `System.Text.Json` package **only** to the `netstandard2.0` build (modern .NET has it built in).
3. `#if NET8_0_OR_GREATER` uses the fast API where it exists.
4. When packed, the NuGet package contains a `lib/` folder per TFM; NuGet gives each consumer the **closest compatible** build.

**Windows-only target for a desktop app:**

```xml
<PropertyGroup>
  <OutputType>WinExe</OutputType>
  <TargetFramework>net10.0-windows</TargetFramework>
  <UseWPF>true</UseWPF>
</PropertyGroup>
```

**Publishing for a specific machine with a RID:**

```powershell
dotnet publish -c Release -r linux-x64 --self-contained     # includes the runtime: no install needed on the server
dotnet publish -c Release -r linux-x64 --self-contained false   # framework-dependent: server must have .NET 10
```

### 📋 Methods Explained

| Setting / symbol | What it does (plain words) |
|---|---|
| `<TargetFramework>` | One target. |
| `<TargetFrameworks>` | Several targets, separated by `;`. |
| `Condition="'$(TargetFramework)' == 'x'"` | Applies a property or item to one target only. |
| `#if NET10_0`, `NET8_0_OR_GREATER`, `NETSTANDARD2_0`, `NETFRAMEWORK` | Compile-time symbols the SDK defines per target. |
| `OperatingSystem.IsWindows()` | Runtime check for OS-specific code in an any-OS target. |
| `<RuntimeIdentifier>` / `-r` | Which OS + CPU to build or publish for. |
| `--self-contained` | Bundle the .NET runtime into the publish output. |
| `<SupportedOSPlatformVersion>` | Minimum OS version for OS-specific TFMs. |

**Framework-dependent vs self-contained** ⭐:

| | Framework-dependent | Self-contained |
|---|---|---|
| Needs .NET installed on target | Yes | No |
| Output size | Small (your DLLs only) | Large (~70 MB+ with runtime) |
| Security patches | Get them when the server's runtime is patched | Only when **you** republish |
| Typical use | Servers, `aspnet` Docker images | Desktop apps, tools, machines you don't control |

### 🏢 Where It's Used in Real Projects

**1. An internal NuGet library supporting old and new services:**

```xml
<TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
```

**2. Cross-platform code with an OS-specific branch** in a single `net10.0` target:

```csharp
string configDir = OperatingSystem.IsWindows()
    ? Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData)
    : Path.Combine(Environment.GetEnvironmentVariable("HOME")!, ".config");
Console.WriteLine(configDir);
// Output (Windows): C:\Users\asha\AppData\Roaming
// Output (Linux):   /home/asha/.config
```

### 🤔 Which One Should I Use?

| You're building... | Target |
|---|---|
| A web API, worker or console app | Latest LTS, e.g. `net10.0` |
| A WPF / WinForms app | `net10.0-windows` |
| A library used only by modern apps | Oldest supported .NET you need, e.g. `net8.0` (add `net10.0` if you use new APIs) |
| A library also used by .NET Framework apps | `netstandard2.0` + a modern TFM |
| A tool for machines without .NET installed | Any TFM + `-r <rid> --self-contained` (or [Native AOT](05-Native-AOT.md)) |

### 🔑 Key Takeaway

**TFM** = which .NET (and OS) the code targets, so which APIs you can use. **Multi-targeting** = one project, several builds. **RID** = which OS + CPU you publish for.

**Memory hook:** "**TFM** = **T**he **F**ramework **M**enu (what APIs you can order); **RID** = **R**eal **I**nstallation **D**estination."

---

## 3. NuGet Packages

### 🧭 In a Nutshell

- **NuGet** ⭐ is the package manager for .NET. A **package** (`.nupkg`) is a zip file containing assemblies (one per TFM in `lib/<tfm>/`), a `.nuspec` manifest (id, version, dependencies) and optional extras (build files, analyzers, content).
- **nuget.org** is the public feed. Companies also use **private feeds** (Azure Artifacts, GitHub Packages, JFrog Artifactory).
- **`PackageReference`** in the csproj declares the dependency. **Restore** (`dotnet restore`, run automatically by `build`) downloads packages to the **global packages folder** (`%USERPROFILE%\.nuget\packages`) and writes `obj/project.assets.json`.
- **Transitive dependencies** ⭐: if you reference package A and A depends on B, you get B automatically.
- **Semantic Versioning (SemVer)**: `MAJOR.MINOR.PATCH` (`9.0.2`). Major = breaking changes, minor = new features, patch = fixes. Pre-release versions have a suffix: `10.0.0-preview.3`.

```mermaid
flowchart LR
    CS["MyApi.csproj: PackageReference Serilog.AspNetCore 9.0.0"] -->|"dotnet restore"| FEED["nuget.org or private feed"]
    FEED --> CACHE["Global packages folder (~/.nuget/packages)"]
    CACHE --> ASSETS["obj/project.assets.json (full resolved graph)"]
    ASSETS -->|"dotnet build"| BIN["bin/: package DLLs copied next to your DLL"]
```

### 🎯 Why Do We Need It?

NuGet gives you **reuse with versioning**: you get a tested library (logging, JSON, EF Core, Polly) with one line, a clear version, and its own dependencies resolved for you. It also lets companies **share internal code** across many teams as versioned packages instead of copying DLLs around.

Before NuGet, teams kept DLLs in a `lib` folder in source control, with no versions, no dependency info, and "which copy is the right one?" arguments.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an app store for code.**
- **nuget.org** is the **public app store**; a **private feed** is your **company's internal store**.
- A **package** is an **app** with a version number and a list of what else it needs.
- **Restore** is **installing** the apps your project lists.
- **Central Package Management** is the **IT department's approved app list**: one place says which version everyone uses.

**Real project view:** a solution with 25 projects uses **Central Package Management**: all versions in `Directory.Packages.props`, csproj files list only package names. Dependabot or Renovate opens PRs to bump versions. CI restores from a private Azure Artifacts feed that **proxies** nuget.org (so builds still work if nuget.org is down, and packages can be scanned).

What goes wrong otherwise:
- **Version drift:** project A uses `Newtonsoft.Json 12`, project B uses `13`; you get warnings (`NU1605` downgrade) and runtime surprises.
- **Vulnerable packages:** an old transitive package has a known CVE. `dotnet list package --vulnerable` (and NuGet audit warnings `NU1901`–`NU1904`) catch it.
- **Typosquatting:** installing `Newtonsoft.Jsonn` (a fake package). Check the publisher and download count; use package source mapping for private feeds.

### 💻 Code Examples

**Simplest example: add a package and use it.**

```powershell
dotnet add package Humanizer --version 2.14.1
```

This adds to the csproj:

```xml
<ItemGroup>
  <PackageReference Include="Humanizer" Version="2.14.1" />
</ItemGroup>
```

```csharp
using Humanizer;

Console.WriteLine(TimeSpan.FromMinutes(90).Humanize());   // Output: 1 hour
Console.WriteLine("PascalCaseText".Humanize());           // Output: Pascal case text
```

**Version syntax:**

| Version in csproj | Meaning |
|---|---|
| `Version="9.0.0"` | **Minimum** 9.0.0 (NuGet picks the lowest that satisfies everything, usually exactly 9.0.0) |
| `Version="[9.0.0]"` | Exactly 9.0.0 |
| `Version="[9.0.0,10.0.0)"` | 9.0.0 or higher, but below 10 |
| `Version="9.*"` | Latest 9.x (floating; avoid in production builds) |

**Central Package Management (CPM)** ⭐, step by step:

```xml
<!-- Directory.Packages.props (repo root) -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.0" />
    <PackageVersion Include="xunit" Version="2.9.3" />
  </ItemGroup>
</Project>
```

```xml
<!-- MyShop.Api.csproj: no Version attribute -->
<ItemGroup>
  <PackageReference Include="Serilog.AspNetCore" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" />
</ItemGroup>
```

1. `ManagePackageVersionsCentrally` turns CPM on for every project under that folder.
2. `PackageVersion` sets the **one** version for the whole repo.
3. Projects use `PackageReference` **without** a version. Adding a `Version` there is an error (`NU1008`).
4. Upgrading a package is now a one-line change.

**Controlling how a dependency flows to consumers:**

```xml
<ItemGroup>
  <!-- Analyzer/build-only package: don't make our consumers depend on it -->
  <PackageReference Include="Microsoft.SourceLink.GitHub" Version="8.0.0" PrivateAssets="all" />
</ItemGroup>
```

**A private feed with `nuget.config`** (put it in the repo root):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="company" value="https://pkgs.dev.azure.com/myorg/_packaging/internal/nuget/v3/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="nuget.org"><package pattern="*" /></packageSource>
    <packageSource key="company"><package pattern="MyShop.*" /></packageSource>
  </packageSourceMapping>
</configuration>
```

`packageSourceMapping` says "`MyShop.*` packages only come from our feed", which blocks a look-alike package on nuget.org from being picked up (a **dependency confusion** attack).

**Creating your own package:**

```xml
<PropertyGroup>
  <PackageId>MyShop.Common</PackageId>
  <Version>1.3.0</Version>
  <Authors>MyShop Platform Team</Authors>
  <Description>Shared helpers for MyShop services.</Description>
  <GeneratePackageOnBuild>false</GeneratePackageOnBuild>
</PropertyGroup>
```

```powershell
dotnet pack -c Release -o ./nupkgs
# Output: Successfully created package './nupkgs/MyShop.Common.1.3.0.nupkg'.
dotnet nuget push ./nupkgs/MyShop.Common.1.3.0.nupkg --source company --api-key az
```

### 📋 Methods Explained

| Command / setting | What it does (plain words) |
|---|---|
| `dotnet add package X` | Adds a `PackageReference` (latest stable unless `--version`). |
| `dotnet remove package X` | Removes it. |
| `dotnet restore` | Downloads all packages and resolves the full dependency graph. |
| `dotnet list package` | Shows direct packages; `--include-transitive` shows all. |
| `dotnet list package --outdated` | Shows packages with newer versions. |
| `dotnet list package --vulnerable` | Shows packages with known security issues. |
| `dotnet pack` | Builds a `.nupkg` from a project. |
| `dotnet nuget push` | Uploads a package to a feed. |
| `dotnet nuget locals all --clear` | Clears local package caches (fixes "corrupt package" issues). |
| `PrivateAssets="all"` | Use the package yourself, but don't pass it on to consumers. |
| `<RestorePackagesWithLockFile>` | Writes `packages.lock.json` so restores are repeatable. |
| `<NuGetAudit>` | Warns during restore about vulnerable packages (on by default in .NET 8+ SDKs). |

**How NuGet picks a version when two packages disagree** ⭐ (state trace):

```text
MyApi
 ├─ PackageA 1.0  → needs Newtonsoft.Json >= 12.0.1
 └─ PackageB 2.0  → needs Newtonsoft.Json >= 13.0.1

Rule 1 "lowest applicable version": pick the lowest version that satisfies every range → 13.0.1
Rule 2 "direct dependency wins": if MyApi itself references Newtonsoft.Json 13.0.3, that wins.
Result: one Newtonsoft.Json (13.0.1, or 13.0.3) for the whole app. No binding redirects needed.
```

### 🏢 Where It's Used in Real Projects

**1. Repeatable CI builds with a lock file:**

```xml
<PropertyGroup>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
</PropertyGroup>
```

```powershell
dotnet restore --locked-mode   # CI: fail if packages.lock.json doesn't match, instead of silently changing versions
```

**2. A security gate in the pipeline:**

```powershell
dotnet list package --vulnerable --include-transitive
# Output:
# Project `MyShop.Api` has the following vulnerable packages
#    > System.Text.RegularExpressions   4.3.0   High   https://github.com/advisories/GHSA-...
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| Code in the same solution | `ProjectReference` |
| Code shared across many repos/teams | Internal NuGet package on a private feed |
| Third-party library | `PackageReference` from nuget.org |
| Many projects, same package versions | ⭐ Central Package Management |
| Build-time only tool (analyzer, SourceLink) | `PackageReference` with `PrivateAssets="all"` |
| A raw `.dll` with no package | `<Reference Include="x" HintPath="libs\x.dll" />` (last resort) |

### 🔑 Key Takeaway

NuGet packages are versioned zips of assemblies. Declare them with `PackageReference`; restore resolves the whole graph to **one version per package**. In bigger solutions use **Central Package Management**, a lock file, and vulnerability checks.

**Memory hook:** "**Re**ference, **Re**store, **Re**solve: the three **R**s of NuGet."

---

## Common Mistakes and Gotchas

### The csproj File and the .NET SDK

- Using `Sdk="Microsoft.NET.Sdk"` for a web app and then manually adding ASP.NET Core packages. Use `Microsoft.NET.Sdk.Web`.
- Adding `<Compile Include="**/*.cs" />` in an SDK-style project. The SDK already does that, so you get "Duplicate Compile items" (`NETSDK1022`).
- Committing `bin/` and `obj/` to Git. They are build outputs; add them to `.gitignore`.
- Putting secrets or connection strings in the csproj or committed `appsettings.json`. Use user secrets locally and a vault in production.

```xml
<!-- ❌ Duplicate: the SDK already includes all .cs files -->
<ItemGroup><Compile Include="Services\*.cs" /></ItemGroup>

<!-- ✅ Only remove or update what you need -->
<ItemGroup><Compile Remove="Experimental\**" /></ItemGroup>
```

### Target Frameworks and Multi-Targeting

- Writing `<TargetFramework>net8.0;net10.0</TargetFramework>` (singular). Multi-targeting needs **`TargetFrameworks`** (plural).
- Shipping a library that targets only the newest .NET, so consumers on the current LTS can't install it.
- Forgetting that self-contained apps **don't get runtime security patches** automatically. Rebuild and redeploy on every .NET patch.
- Using `linux-x64` for Alpine images; use `linux-musl-x64`.

### NuGet Packages

- Using floating versions (`*`) in production: builds change without any code change.
- Mixing major versions of related packages, e.g. `Microsoft.EntityFrameworkCore 10.0.0` with `Microsoft.EntityFrameworkCore.SqlServer 8.0.0`. Keep a family on the same version.
- Ignoring `NU1605` (package downgrade) and `NU190x` (vulnerability) warnings. Treat them as errors.

```xml
<!-- ✅ Make the important NuGet warnings fail the build -->
<PropertyGroup>
  <WarningsAsErrors>$(WarningsAsErrors);NU1605;NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

---

## Try It Yourself

1. **(Easy)** Create a console app, add the `Humanizer` package from the CLI, and print `DateTime.UtcNow.AddHours(-3).Humanize()`.
2. **(Medium)** Create a repo with two projects. Add a `Directory.Build.props` that turns on `Nullable` and `TreatWarningsAsErrors` for both, and a `Directory.Packages.props` that manages the `Humanizer` version centrally. Make sure both projects build.
3. **(Medium)** Make a class library multi-target `netstandard2.0` and `net10.0`. Add a method that returns `"fast path"` on .NET 10 and `"slow path"` otherwise. Run `dotnet pack` and open the `.nupkg` (it's a zip) to see the `lib/` folders.

### Answers

1.
```powershell
dotnet new console -n HumanDemo
cd HumanDemo
dotnet add package Humanizer
```
```csharp
using Humanizer;
Console.WriteLine(DateTime.UtcNow.AddHours(-3).Humanize());
// Output: 3 hours ago
```

2.
```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```
```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Humanizer" Version="2.14.1" />
  </ItemGroup>
</Project>
```
```xml
<!-- In each csproj -->
<ItemGroup>
  <PackageReference Include="Humanizer" />
</ItemGroup>
```

3.
```xml
<PropertyGroup>
  <TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
  <PackageId>Demo.Paths</PackageId>
  <Version>1.0.0</Version>
</PropertyGroup>
```
```csharp
public static class Paths
{
#if NET10_0_OR_GREATER
    public static string Which() => "fast path";
#else
    public static string Which() => "slow path";
#endif
}
```
```text
Demo.Paths.1.0.0.nupkg (unzipped)
 ├─ Demo.Paths.nuspec
 └─ lib/
     ├─ netstandard2.0/Demo.Paths.dll
     └─ net10.0/Demo.Paths.dll
```

---

## Interview Questions

### Q1. What is a .csproj file and what does it contain? ⭐

> **Answer:** It is an **MSBuild** XML file describing how to build a project. It contains **properties** (`TargetFramework`, `OutputType`, `Nullable`, `Version`...), **items** (`PackageReference`, `ProjectReference`, content and resource files) and, rarely, custom **targets**. In SDK-style projects the `Sdk` attribute imports default properties and build targets, so the file stays short.

---

### Q2. What is the difference between SDK-style and old-style project files?

> **Answer:** SDK-style projects (`<Project Sdk="Microsoft.NET.Sdk">`) include all `.cs` files automatically, use `PackageReference` inside the csproj, support multi-targeting, and are only a few lines long. Old-style (.NET Framework) projects list every file explicitly, use `packages.config` and `HintPath` references, contain GUIDs and are hundreds of lines, which causes merge conflicts.

---

### Q3. What does `Microsoft.NET.Sdk.Web` give you over `Microsoft.NET.Sdk`?

> **Answer:** A reference to the ASP.NET Core shared framework (`Microsoft.AspNetCore.App`), web-specific implicit usings, `wwwroot` and `appsettings*.json` treated as publishable content, and web publishing support. It is what `dotnet new web` / `webapi` uses.

---

### Q4. What is `Directory.Build.props`? ⭐

> **Answer:** An MSBuild file that is **automatically imported** by every project in its folder and subfolders (MSBuild walks up the directory tree to find it). Teams use it to set common properties such as `Nullable`, `LangVersion`, `TreatWarningsAsErrors`, company info and analyzers once for the whole repo. `Directory.Build.targets` is the same idea for targets, imported after the project.

---

### Q5. What is a Target Framework Moniker (TFM)? ⭐

> **Answer:** A short code that names the framework a project targets, like `net10.0`, `net10.0-windows`, `netstandard2.0` or `net48`. It controls which APIs the compiler allows, which runtime the app needs, and which build of a NuGet package is used.

---

### Q6. What is multi-targeting and when would you use it?

> **Answer:** Building one project for several frameworks with `<TargetFrameworks>net8.0;net10.0</TargetFrameworks>`. The SDK produces one output per TFM and defines symbols like `NET10_0_OR_GREATER` for `#if`. Use it for **libraries** (especially NuGet packages) that must support older and newer runtimes, or .NET Framework and modern .NET.

---

### Q7. What is the difference between a TFM and a RID?

> **Answer:** The **TFM** says *which .NET* (and API set) you target, e.g. `net10.0`. The **RID** (Runtime Identifier) says *which OS and CPU* you build native/self-contained output for, e.g. `linux-x64`, `win-arm64`, `linux-musl-x64`. A portable framework-dependent app needs only a TFM; self-contained, single-file and Native AOT publishing also need a RID.

---

### Q8. What is the difference between framework-dependent and self-contained deployment? ⭐

> **Answer:** **Framework-dependent** output contains only your app and its packages; the target machine must have the right .NET runtime installed, and it picks up runtime security patches when that runtime is updated. **Self-contained** output bundles the runtime (`--self-contained -r <rid>`), so nothing needs installing, but it is larger and you must republish to get runtime patches.

---

### Q9. What is NuGet and how does package restore work? ⭐

> **Answer:** NuGet is .NET's package manager. Projects declare `PackageReference`s; `dotnet restore` (run automatically by `build`) reads them, resolves the full dependency graph including **transitive** dependencies, downloads packages from the configured feeds into the global packages folder, and writes `obj/project.assets.json`, which the build uses to find the right DLLs per TFM.

---

### Q10. How does NuGet resolve version conflicts between transitive dependencies?

> **Answer:** It applies **lowest applicable version**: it chooses the lowest version that satisfies every requested range. A **direct** reference in your project wins over transitive ones ("nearest wins"). The result is a **single version** of each package for the app. If a direct reference is *lower* than what a dependency needs, you get warning `NU1605` (downgrade).

---

### Q11. What is Central Package Management?

> **Answer:** A NuGet feature where all package versions for a repo are declared once in `Directory.Packages.props` (`<PackageVersion Include="X" Version="1.2.3" />`, with `ManagePackageVersionsCentrally=true`). Project files then use `<PackageReference Include="X" />` without a version. It prevents version drift and makes upgrades a one-line change.

---

### Q12. What does `PrivateAssets="all"` do?

> **Answer:** It makes a package a **private, development-time** dependency: your project uses it, but it is **not** passed on as a dependency to projects or packages that consume yours. Typical for analyzers, SourceLink and source generators.

---

### Q13. How do you keep NuGet dependencies secure?

> **Answer:** Keep packages updated (Dependabot/Renovate), run `dotnet list package --vulnerable --include-transitive` and treat NuGet audit warnings (`NU1901`–`NU1904`) as errors, use a **lock file** with `--locked-mode` in CI, use **package source mapping** in `nuget.config` to stop dependency-confusion attacks, and prefer a private feed that proxies nuget.org.

---

Prev: [.NET Versions: Framework vs Core vs .NET 5+, LTS and STS](03-DotNet-Versions-Framework-Core-LTS-STS.md) · Next: [Native AOT](05-Native-AOT.md)

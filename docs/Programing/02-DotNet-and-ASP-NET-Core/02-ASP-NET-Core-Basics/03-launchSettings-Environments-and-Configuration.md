# launchSettings.json, Environments and Configuration

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. launchSettings.json](#1-launchsettingsjson)
- [2. Environments](#2-environments)
- [3. Configuration Sources and Their Order](#3-configuration-sources-and-their-order)
- [4. appsettings.json and Environment Files](#4-appsettingsjson-and-environment-files)
- [5. Reading Configuration in Code](#5-reading-configuration-in-code)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The same build of your app must run on your laptop, on a test server and in production, but with **different settings**: a different database, different log detail, real payment keys only in production, detailed error pages only for developers. Hard-coding these values means rebuilding for every server and leaking secrets into source control. ASP.NET Core solves this with **environments** (a name like `Development` or `Production` that tells the app where it is running) and a **configuration system** that merges settings from many places (JSON files, environment variables, command line, secret stores) into one simple key/value view. Interviewers often ask "how do you manage settings per environment?" and "which config source wins?".

This note covers:
- **launchSettings.json**: local-only run profiles for `dotnet run` and Visual Studio.
- **Environments**: `ASPNETCORE_ENVIRONMENT`, `IsDevelopment()` and custom environments.
- **Configuration sources**: the providers ASP.NET Core loads and the **order in which later ones override earlier ones**.
- **appsettings.json**: the main file, environment-specific files, and keeping secrets out of them.
- **Reading config**: `IConfiguration`, indexers, `GetValue`, `GetSection`, `GetConnectionString`, binding to classes.

**Summary to remember:** **launchSettings.json is for your machine only.** The environment name comes from `ASPNETCORE_ENVIRONMENT` (default **Production**). Configuration is layered: **appsettings.json → appsettings.{Env}.json → user secrets (Dev) → environment variables → command line**, and the **last one wins**. Keys are hierarchical with `:` (or `__` in environment variables).

**Before you read this:** [Program.cs and WebApplicationBuilder](01-Program-cs-and-WebApplicationBuilder.md). Strongly typed settings classes are covered next in [Options Pattern](04-Options-Pattern.md). Production secret stores (Azure Key Vault) are in [08-Security/03-Service-and-Secrets-Security](../../08-Security/03-Service-and-Secrets-Security/README.md).

---

## 1. launchSettings.json

### 🧭 In a Nutshell

`Properties/launchSettings.json` holds **launch profiles**: named sets of "how to start this app on my machine". Each profile says which **URLs** to use, which **environment variables** to set (most importantly `ASPNETCORE_ENVIRONMENT`), whether to open a browser, and whether to run on Kestrel or IIS Express.

It is used **only by local tools**: `dotnet run`, Visual Studio, VS Code, Rider. It is **not** published and has **no effect in production** ⭐.

```json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:5080",
      "launchBrowser": true,
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    },
    "https": {
      "commandName": "Project",
      "applicationUrl": "https://localhost:7080;http://localhost:5080",
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    }
  }
}
```

### 🎯 Why Do We Need It?

It gives every developer on the team the **same one-click local start**: same ports, same environment, same browser page, without typing environment variables by hand. You can also have extra profiles, such as "run against Staging data" or "run with a feature flag on".

Without it, each developer would set `ASPNETCORE_ENVIRONMENT=Development` manually (and someone would forget, and wonder why the error page is blank), and ports would differ between machines, breaking front-end configs that point at `https://localhost:7080`.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** launchSettings.json is like the **presets on your car seat and radio** at home. They make **your** drive comfortable, but when the car is sold (deployed), the new owner (the server) sets everything their own way.

**Real project view:** the file is committed to Git so the team shares profiles. Production settings come from the server (environment variables, App Service settings, Kubernetes manifests), never from this file.

What goes wrong if you misunderstand it:
- "Works locally, broken in production": a developer put a needed environment variable **only** in launchSettings.json. In production it doesn't exist.
- Secrets in launchSettings.json get committed to Git. Use **user secrets** instead (section 3).

### 💻 Code Examples

**Simplest example: run with a specific profile.**

```powershell
dotnet run                          # uses the first profile with commandName "Project"
dotnet run --launch-profile https   # pick a profile by name
dotnet run --no-launch-profile      # ignore launchSettings.json completely
# Output (https profile): Now listening on: https://localhost:7080
```

**A fuller file, explained:**

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "https": {
      "commandName": "Project",                           // 1
      "dotnetRunMessages": true,
      "launchBrowser": true,                              // 2
      "launchUrl": "swagger",
      "applicationUrl": "https://localhost:7080;http://localhost:5080",   // 3
      "environmentVariables": {                           // 4
        "ASPNETCORE_ENVIRONMENT": "Development",
        "FeatureFlags__NewCheckout": "true"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",                        // 5
      "launchBrowser": true,
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    }
  }
}
```

1. `"Project"` means run the app directly on **Kestrel**.
2. Open a browser at `launchUrl` after start.
3. Kestrel listens on these URLs (separated by `;`).
4. Any environment variable you want during local runs. `__` means a nested config key (`FeatureFlags:NewCheckout`).
5. `"IISExpress"` runs the app under IIS Express (Visual Studio on Windows only). Other values: `"Docker"`, `"Executable"`.

### 📋 Methods Explained

| Property | What it does (plain words) |
|---|---|
| `profiles` | The list of named launch profiles. |
| `commandName` ⭐ | How to start: `Project` (Kestrel), `IISExpress`, `Docker`, `Executable`. |
| `applicationUrl` | URLs to listen on locally. |
| `environmentVariables` ⭐ | Variables set for the process, usually including `ASPNETCORE_ENVIRONMENT`. |
| `launchBrowser` / `launchUrl` | Open a browser, and at which path. |
| `commandLineArgs` | Extra arguments passed to the app. |
| `iisSettings` | IIS Express settings (Windows auth, SSL port). |

### 🏢 Where It's Used in Real Projects

**1. A "Staging-like" local profile** to reproduce a bug with staging settings:

```json
"staging-local": {
  "commandName": "Project",
  "applicationUrl": "http://localhost:5090",
  "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Staging" }
}
```

**2. Fixed ports for a front-end dev server** (Angular/React proxy points to `https://localhost:7080`), so every developer's setup matches.

### 🔑 Key Takeaway

launchSettings.json = **local run profiles only** (URLs, environment variables, browser). Not deployed, not read in production.

**Memory hook:** "**Launch**Settings is for **launching** on your laptop, not for **living** on the server."

---

## 2. Environments

### 🧭 In a Nutshell

An **environment** is just a **name** that tells the app where it is running. ASP.NET Core reads it at startup from:

1. `DOTNET_ENVIRONMENT`, then
2. `ASPNETCORE_ENVIRONMENT` ⭐ (overrides `DOTNET_ENVIRONMENT` in web apps), or the `--environment` command-line argument.

If nothing is set, the environment is **`Production`** ⭐ (the safe default).

Three names are built in: **Development**, **Staging**, **Production**. You can invent others (`QA`, `UAT`, `Local`). The name drives two things:
- **Which config file loads:** `appsettings.{Environment}.json`.
- **Code branches:** `if (app.Environment.IsDevelopment()) { ... }`.

### 🎯 Why Do We Need It?

It lets you **ship one build** and change behaviour safely per place: detailed error pages and Swagger only for developers, fake email senders in dev, real ones in production, different log levels and databases. One artifact goes through dev → test → production, which is the basis of reliable CI/CD.

Without environments you would keep separate builds or `#if DEBUG` blocks (which depend on how you compiled, not where you run), and risk exposing stack traces or test endpoints in production.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** an actor in **rehearsal vs the real show**. Same actor, same script (build). In rehearsal (Development) the director can stop and explain everything (detailed errors). In the real show (Production) mistakes must be handled quietly.

**Real project view:** CI builds once. The Azure App Service "Staging" slot has `ASPNETCORE_ENVIRONMENT=Staging`; the production slot has `Production` (or nothing). Kubernetes manifests set it per namespace.

What goes wrong:
- **Developer exception page in production**: someone set `ASPNETCORE_ENVIRONMENT=Development` on the server to debug and forgot. Stack traces and config details leak to users.
- **Case or spelling mismatch**: environment `staging` with a file `appsettings.Staging.json` works on Windows but **fails on Linux** (case-sensitive file system). Use the exact same casing.

### 💻 Code Examples

**Simplest example: branch on the environment.**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                         // API docs only for developers
}
else
{
    app.UseExceptionHandler("/error");        // friendly errors elsewhere
    app.UseHsts();
}

app.MapGet("/env", () => app.Environment.EnvironmentName);
app.Run();
// Output (no variable set): Production
```

**Setting the environment in different places:**

```powershell
# PowerShell (current session)
$env:ASPNETCORE_ENVIRONMENT = "Staging"; dotnet MyApp.dll

# Command line
dotnet MyApp.dll --environment Staging
```

```dockerfile
# Dockerfile
ENV ASPNETCORE_ENVIRONMENT=Production
```

```yaml
# Kubernetes deployment
env:
  - name: ASPNETCORE_ENVIRONMENT
    value: "Staging"
```

**Different services per environment, and a custom environment:**

```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddSingleton<IEmailSender, ConsoleEmailSender>();   // prints emails to console
else
    builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();

if (builder.Environment.IsEnvironment("QA"))                             // custom name
    builder.Services.AddSingleton<IPaymentGateway, SandboxPaymentGateway>();
```

**In Razor views, the environment tag helper:**

```html
<environment include="Development">
    <script src="~/js/app.js"></script>
</environment>
<environment exclude="Development">
    <script src="~/js/app.min.js" asp-append-version="true"></script>
</environment>
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `IWebHostEnvironment.EnvironmentName` ⭐ | The current environment's name. |
| `IsDevelopment()` / `IsStaging()` / `IsProduction()` ⭐ | True if the name matches (case-insensitive). |
| `IsEnvironment("QA")` | Checks a custom name. |
| `ContentRootPath` | Folder with your app's files (appsettings, views). |
| `WebRootPath` | Folder with public static files (`wwwroot`). |
| `ASPNETCORE_ENVIRONMENT` | Environment variable that sets the name for web apps. |
| `DOTNET_ENVIRONMENT` | Same for any .NET host (worker services); web apps let `ASPNETCORE_` win. |
| `Environments.Development` etc. | Constants for the built-in names. |

### 🏢 Where It's Used in Real Projects

**1. Detailed errors and API docs only in Development** (shown above) is in almost every template and production app.

**2. Seeding a local database only in Development:**

```csharp
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    await scope.ServiceProvider.GetRequiredService<DevDataSeeder>().SeedAsync();
}
```

### 🤔 Which One Should I Use?

| Name | Typical use |
|---|---|
| **Development** | Developer machines: detailed errors, user secrets, debug logs |
| **Staging** | Production-like test environment before release |
| ⭐ **Production** | Live system; the default when nothing is set |
| Custom (`QA`, `UAT`) | Extra test stages; check with `IsEnvironment("QA")` |

### 🔑 Key Takeaway

Environment = a name from `ASPNETCORE_ENVIRONMENT` (default **Production**). It picks `appsettings.{Env}.json` and lets code branch with `IsDevelopment()`.

**Memory hook:** "**Not set? Production.** Safe by default."

---

## 3. Configuration Sources and Their Order

### 🧭 In a Nutshell

ASP.NET Core configuration is a **merged dictionary of string keys and string values**, built from several **configuration providers** (sources). Each provider adds its keys; if two providers have the same key, the **one added later wins** ⭐.

Default order from `WebApplication.CreateBuilder` (lowest to highest priority):

```mermaid
flowchart LR
    A["1. appsettings.json"] --> B["2. appsettings.{Env}.json"]
    B --> C["3. User secrets (Development only)"]
    C --> D["4. Environment variables"]
    D --> E["5. Command-line args"]
    E --> F["Final IConfiguration (last one wins)"]
```

Keys are **hierarchical**, joined with a colon: `Logging:LogLevel:Default`. Because some systems don't allow `:` in environment variable names, use a **double underscore** `__` there: `Logging__LogLevel__Default`. Keys are **case-insensitive**.

### 🎯 Why Do We Need It?

Layering gives you **sensible defaults in files, with overrides where you deploy**:
- Files in Git hold non-secret defaults.
- Each server overrides only what differs (connection strings, URLs) with environment variables, without editing files.
- Developers keep secrets on their machine with **user secrets**, outside the project folder.
- Ops can override anything at launch with a command-line argument.

Without it, you'd edit JSON files on every server (and lose changes on the next deploy), or commit passwords to Git.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: layers of transparent sheets.** The bottom sheet (`appsettings.json`) has everything written in pencil. Each sheet on top (environment file, secrets, environment variables, command line) writes over a few values in pen. Looking down from the top, you see the final value for each key.

**Real project view:** `appsettings.json` contains `"ConnectionStrings": { "Default": "Server=localhost;..." }` for local dev. In Azure App Service, the connection string is set in the portal (it becomes an environment variable) and overrides the file. Secrets come from **Azure Key Vault**, added as another provider.

What goes wrong:
- **"My appsettings change does nothing"**: an environment variable with the same key exists on the server and wins.
- **Secrets in Git**: putting real passwords in `appsettings.json`. Anyone with repo access, or any leaked clone, has them.

### 💻 Code Examples

**Simplest example: the same key from three sources.**

```json
// appsettings.json
{ "Greeting": "Hello from appsettings.json" }
```

```powershell
$env:Greeting = "Hello from env var"
dotnet run -- --Greeting "Hello from command line"   # everything after "--" goes to your app
```

```csharp
var builder = WebApplication.CreateBuilder(args);
Console.WriteLine(builder.Configuration["Greeting"]);
// Output: Hello from command line      (command line is added last, so it wins)
```

**User secrets for local development**, step by step:

```powershell
dotnet user-secrets init                                    # 1. adds <UserSecretsId> to the .csproj
dotnet user-secrets set "Smtp:Password" "local-dev-value"   # 2. stored in your user profile, not the repo
dotnet user-secrets list                                    # 3. see what's stored
# Output: Smtp:Password = local-dev-value
```

1. `init` gives the project a unique ID.
2. The value is saved in `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` (Windows) or `~/.microsoft/usersecrets/<id>/secrets.json` (Linux/macOS), outside the project.
3. `CreateBuilder` loads it automatically when the environment is **Development**. User secrets are not encrypted; they just keep secrets out of source control.

**Adding your own sources:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Configuration
    .AddJsonFile("features.json", optional: true, reloadOnChange: true)   // extra file
    .AddEnvironmentVariables(prefix: "MYAPP_")                           // MYAPP_Smtp__Host -> Smtp:Host
    .AddInMemoryCollection(new Dictionary<string, string?>               // handy in tests
    {
        ["FeatureFlags:Beta"] = "true"
    });

// Production secrets from Azure Key Vault (package Azure.Extensions.AspNetCore.Configuration.Secrets)
// builder.Configuration.AddAzureKeyVault(new Uri("https://my-vault.vault.azure.net/"), new DefaultAzureCredential());
```

Sources added here go **after** the defaults, so they override them (including command-line args).

**See where each value came from** (great for debugging):

```csharp
var app = builder.Build();
if (app.Environment.IsDevelopment())
    Console.WriteLine(((IConfigurationRoot)app.Configuration).GetDebugView());
// Output (part):
// Greeting=Hello from command line (CommandLineConfigurationProvider)
```

### 📋 Methods Explained

| Method / Source | What it does (plain words) |
|---|---|
| `AddJsonFile(path, optional, reloadOnChange)` ⭐ | Reads a JSON file; `reloadOnChange` watches the file for edits. |
| `AddEnvironmentVariables(prefix)` ⭐ | Reads environment variables; `__` becomes `:`; prefix is removed. |
| `AddCommandLine(args)` | Reads `--Key value` or `--Key=value` arguments. |
| `AddUserSecrets<Program>()` | Reads the local user-secrets file (added by default in Development). |
| `AddInMemoryCollection(dict)` | Reads from a dictionary, useful in tests. |
| `AddAzureKeyVault(...)` | Reads secrets from Azure Key Vault. `--` in secret names becomes `:`. |
| `GetDebugView()` | Prints every key, its value and which provider supplied it. |

**Environment variable naming:**

| Config key | Environment variable |
|---|---|
| `ConnectionStrings:Default` | `ConnectionStrings__Default` |
| `Logging:LogLevel:Default` | `Logging__LogLevel__Default` |
| `Servers:0` (first array item) | `Servers__0` |

### 🏢 Where It's Used in Real Projects

**1. Container settings through environment variables** (Docker Compose):

```yaml
services:
  api:
    image: myorg/orders-api:1.4
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__Default=Server=sql;Database=Orders;User Id=app;Password=${DB_PASSWORD}
```

**2. Kubernetes ConfigMap and Secret** mapped to environment variables, overriding `appsettings.json` with no image rebuild.

```yaml
envFrom:
  - configMapRef: { name: orders-config }
  - secretRef:    { name: orders-secrets }
```

### 🤔 Which One Should I Use?

| Kind of setting | Where to put it |
|---|---|
| Non-secret defaults (timeouts, feature names, log levels) | ⭐ `appsettings.json` |
| Values that differ per environment, non-secret | `appsettings.{Env}.json` or environment variables |
| Secrets on a developer machine | ⭐ User secrets |
| Secrets in production | ⭐ Azure Key Vault / AWS Secrets Manager / Kubernetes secrets → environment variables |
| One-off override at start | Command-line argument |

### 🔑 Key Takeaway

Configuration is a merged key/value store; **later providers override earlier ones**: JSON → env JSON → user secrets → env vars → command line. Use `:` in code, `__` in environment variables.

**Memory hook:** "**J**SON, **E**nv-JSON, **S**ecrets, **V**ariables, **C**ommand line" → "**J**ust **E**very **S**etting **V**ia **C**onfig." Last one wins.

---

## 4. appsettings.json and Environment Files

### 🧭 In a Nutshell

`appsettings.json` ⭐ is the main configuration file, in the project root, copied to the output and published with the app. Next to it you can have **environment files** such as `appsettings.Development.json` and `appsettings.Production.json`. Only the one matching the current environment is loaded, **on top of** `appsettings.json`, so it only needs the values that differ.

```json
// appsettings.json (base, for everyone)
{
  "Logging": {
    "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": { "Default": "Server=localhost;Database=Shop;Trusted_Connection=True;TrustServerCertificate=True" },
  "Smtp": { "Host": "smtp.example.com", "Port": 587 }
}
```

```json
// appsettings.Development.json (only the differences)
{
  "Logging": { "LogLevel": { "Default": "Debug" } }
}
```

In Development the merged result has `Logging:LogLevel:Default = Debug`, and everything else from the base file.

### 🎯 Why Do We Need It?

It gives you **readable, version-controlled, structured settings** in one obvious place, with comments-free JSON that tools and IDEs understand, and a clean way to vary them per environment **without copying the whole file**.

Classic ASP.NET used `web.config` XML with transform files (`web.Release.config`) applied at build time. That was hard to read, tied to IIS, and baked values into the build. JSON files merged at **runtime** are simpler and work on every platform.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** `appsettings.json` is the **standard recipe**. `appsettings.Development.json` is a **sticky note** on it saying "use less salt when cooking at home". You don't rewrite the recipe; you only note the change.

**Real project view:** teams keep `appsettings.json` free of secrets, put only small overrides in environment files, and set real production values (connection strings, keys) through the hosting platform. Some teams don't even ship `appsettings.Production.json`; they rely on environment variables entirely.

What goes wrong:
- **File not copied:** a custom JSON file added to the project isn't in the publish output. Set it to "Copy if newer" (`<None Update="features.json" CopyToPublishDirectory="PreserveNewest" />`).
- **Arrays don't merge the way you expect:** an array in the environment file overrides items **by index**, not by replacing the whole list. A shorter list in the override leaves extra items from the base.

### 💻 Code Examples

**Simplest example: read a value from appsettings.json.**

```csharp
var builder = WebApplication.CreateBuilder(args);
string host = builder.Configuration["Smtp:Host"]!;
Console.WriteLine(host);
// Output: smtp.example.com
```

**Array merging by index, a classic surprise:**

```json
// appsettings.json
{ "Cors": { "Origins": [ "https://a.com", "https://b.com", "https://c.com" ] } }

// appsettings.Production.json
{ "Cors": { "Origins": [ "https://prod.com" ] } }
```

```csharp
var origins = builder.Configuration.GetSection("Cors:Origins").Get<string[]>();
Console.WriteLine(string.Join(", ", origins!));
// Output (Production): https://prod.com, https://b.com, https://c.com
```

Step by step: config is flat keys. The base file creates `Cors:Origins:0`, `:1`, `:2`. The production file only replaces `Cors:Origins:0`. Items 1 and 2 stay. Fix: give the base file an empty array, or put the list only in environment files.

**Reload on change:** by default `appsettings.json` is loaded with `reloadOnChange: true`. If you edit the file while the app runs, `IConfiguration` sees the new values (and `IOptionsMonitor` / `IOptionsSnapshot` pick them up; see [Options Pattern](04-Options-Pattern.md)).

### 📋 Methods Explained

| Item | What it does (plain words) |
|---|---|
| `appsettings.json` ⭐ | Base settings, loaded first. |
| `appsettings.{Environment}.json` ⭐ | Overrides for the current environment, loaded second. |
| `ConnectionStrings` section | Conventional place for database connection strings; read with `GetConnectionString("Name")`. |
| `Logging` section | Log levels per category (see [Logging](05-Logging-ILogger-and-Serilog.md)). |
| `AllowedHosts` | Host names the app answers to (host filtering); `*` means any. |
| `Kestrel` section | Kestrel endpoints and limits (see [Hosting](02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md)). |

### 🏢 Where It's Used in Real Projects

**1. Feature flags in config** that ops can flip with an environment variable:

```json
{ "FeatureFlags": { "NewCheckout": false } }
```
```csharp
if (builder.Configuration.GetValue<bool>("FeatureFlags:NewCheckout"))
    builder.Services.AddScoped<ICheckout, NewCheckout>();
else
    builder.Services.AddScoped<ICheckout, ClassicCheckout>();
// Server sets FeatureFlags__NewCheckout=true to switch without redeploy of code
```

**2. Placeholder connection string in Git, real one from the platform:**

```json
{ "ConnectionStrings": { "Default": "set-via-environment" } }
```

### 🔑 Key Takeaway

`appsettings.json` = base settings in Git; `appsettings.{Env}.json` = only the differences. No secrets in either.

**Memory hook:** "Base recipe + **sticky note** per environment."

---

## 5. Reading Configuration in Code

### 🧭 In a Nutshell

All merged settings are exposed through **`IConfiguration`** ⭐, available as `builder.Configuration`, `app.Configuration`, or by injecting `IConfiguration` into any class. Ways to read:

| Way | Example | Returns |
|---|---|---|
| Indexer | `config["Smtp:Host"]` | `string?` (null if missing) |
| `GetValue<T>` | `config.GetValue<int>("Smtp:Port", 25)` | Converted value, with a default |
| `GetSection` | `config.GetSection("Smtp")` | A sub-tree (`IConfigurationSection`) |
| `GetConnectionString` | `config.GetConnectionString("Default")` | `ConnectionStrings:Default` |
| ⭐ `Get<T>` / `Bind` | `config.GetSection("Smtp").Get<SmtpSettings>()` | A typed object |

### 🎯 Why Do We Need It?

It gives your code **one simple API to read any setting from any source**, so the code doesn't care whether a value came from JSON, an environment variable or Key Vault. Binding to classes gives you **type safety**: `int Port` instead of parsing strings everywhere.

Without it, you'd call `Environment.GetEnvironmentVariable` in one place and parse a file in another, with scattered string-to-int conversions and typos in key names.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** `IConfiguration` is a **single help desk** for questions about settings. You don't need to know which department (file, environment, vault) has the answer; the help desk looks it up.

**Real project view:** in startup code you read a few values directly (connection string, feature flags). For the rest, teams bind whole sections to classes and inject them with the **Options pattern** instead of passing `IConfiguration` everywhere.

What goes wrong if you overuse raw `IConfiguration`:
- **Magic strings everywhere:** `config["Smpt:Host"]` (typo) returns `null` silently, and you find out in production.
- **Hard-to-test classes:** a service that takes `IConfiguration` needs a full config in every unit test. A small settings object is easier.

### 💻 Code Examples

**Simplest example: indexer, GetValue, GetConnectionString.**

```csharp
var config = builder.Configuration;

string? host = config["Smtp:Host"];                          // "smtp.example.com"
int port     = config.GetValue<int>("Smtp:Port");            // 587
int retries  = config.GetValue("Smtp:Retries", 3);           // 3 (key missing -> default)
string? cs   = config.GetConnectionString("Default");        // reads ConnectionStrings:Default

Console.WriteLine($"{host}:{port}, retries={retries}");
// Output: smtp.example.com:587, retries=3
```

**Binding a section to a class, step by step:**

```csharp
public class SmtpSettings
{
    public string Host { get; set; } = "";
    public int Port { get; set; } = 25;
    public bool UseSsl { get; set; }
}

IConfigurationSection section = builder.Configuration.GetSection("Smtp");   // 1
SmtpSettings smtp = section.Get<SmtpSettings>()!;                           // 2

var other = new SmtpSettings();
section.Bind(other);                                                         // 3

Console.WriteLine($"{smtp.Host}:{smtp.Port} ssl={smtp.UseSsl}");
// Output: smtp.example.com:587 ssl=False
```

1. `GetSection` returns the sub-tree under `Smtp` (never null; it's empty if missing).
2. `Get<T>` creates a new object and fills matching properties by name (case-insensitive).
3. `Bind` fills an object you already have.

**Injecting IConfiguration into an endpoint or class:**

```csharp
app.MapGet("/smtp-host", (IConfiguration config) => config["Smtp:Host"]);

public class ReportService(IConfiguration config)          // primary constructor (C# 12)
{
    private readonly string _folder = config["Reports:Folder"] ?? "reports";
}
```

**Looping through a section:**

```csharp
foreach (var child in builder.Configuration.GetSection("Smtp").GetChildren())
    Console.WriteLine($"{child.Key} = {child.Value}");
// Output:
// Host = smtp.example.com
// Port = 587
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `config["A:B"]` ⭐ | Reads one value as a string, or `null` if missing. |
| `GetValue<T>(key, default)` ⭐ | Reads and converts a value; returns the default if missing. |
| `GetSection(key)` | Gets the sub-tree under a key. |
| `section.Exists()` | True if the section has any value or children. |
| `GetChildren()` | Lists the direct children of a section. |
| `GetConnectionString(name)` | Shortcut for `ConnectionStrings:{name}`. |
| `Get<T>()` ⭐ | Creates and fills a typed object from a section. |
| `Bind(obj)` | Fills an existing object from a section. |
| `GetRequiredSection(key)` | Like `GetSection`, but throws if the section doesn't exist. |

### 🏢 Where It's Used in Real Projects

**1. Fail fast on missing required config at startup:**

```csharp
var cs = builder.Configuration.GetConnectionString("Default")
         ?? throw new InvalidOperationException("Connection string 'Default' is missing.");
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(cs));
```

**2. Hand settings to the rest of the app as typed options** (the recommended way):

```csharp
builder.Services.Configure<SmtpSettings>(builder.Configuration.GetSection("Smtp"));
// then inject IOptions<SmtpSettings> in classes; see the Options Pattern note
```

### 🤔 Which One Should I Use?

| Need | Use |
|---|---|
| One value in Program.cs | `config["Key"]` or `GetValue<T>` |
| Database connection string | `GetConnectionString("Name")` |
| A group of related settings used by services | ⭐ [Options pattern](04-Options-Pattern.md) (`Configure<T>` + `IOptions<T>`) |
| A one-off typed object at startup | `GetSection("X").Get<T>()` |

### 🔑 Key Takeaway

Read config with the indexer or `GetValue<T>` for single values, `GetConnectionString` for databases, and `Get<T>`/`Bind` (or better, the Options pattern) for groups of settings.

**Rule of thumb:** "One value: `GetValue`. A group: bind a class."

---

## Common Mistakes and Gotchas

### launchSettings.json

- Relying on it in production. It isn't deployed; set variables on the server.
- Storing secrets in it. It's committed to Git; use user secrets.

### Environments

- Assuming the default is Development. It's **Production**.
- Different casing between the environment name and file name; Linux file names are case-sensitive.
- Leaving `ASPNETCORE_ENVIRONMENT=Development` on a server; this exposes the developer exception page.

```powershell
# ❌ On a production server
ASPNETCORE_ENVIRONMENT=Development
# ✅ Leave unset (Production) or set it explicitly
ASPNETCORE_ENVIRONMENT=Production
```

### Configuration Sources and Their Order

- Forgetting that environment variables override JSON, then wondering why a file edit is ignored. Use `GetDebugView()`.
- Using `:` in environment variable names on Linux. Use `__`.
- Expecting user secrets in Staging/Production; they load only in Development by default.

### appsettings.json and Environment Files

- Committing real passwords or API keys.
- Repeating the entire base file in each environment file; only put differences.
- Expecting arrays to be replaced; they merge by index.

### Reading Configuration in Code

- Typos in key strings return `null` silently. Bind to classes, and validate at startup.

```csharp
// ❌ Silent null, crash later
var port = int.Parse(config["Smtp:Prot"]!);
// ✅ Typed, with a default, or validated options
var port2 = config.GetValue("Smtp:Port", 25);
```

- Injecting `IConfiguration` into every service; prefer the Options pattern.
- Reading a value once into a static field, then expecting reload-on-change to update it.

---

## Try It Yourself

1. **(Easy)** Add `"App": { "Name": "Shop", "MaxItems": 50 }` to `appsettings.json` and print both values, with `MaxItems` read as an `int`.
2. **(Easy)** Override `App:Name` with an environment variable, then with a command-line argument. Predict the output each time.
3. **(Medium)** Create an `appsettings.QA.json` that sets `App:MaxItems` to `5`. Run the app in the `QA` environment and bind the `App` section to an `AppSettings` class. Print the result.

### Answers

1.
```csharp
var builder = WebApplication.CreateBuilder(args);
Console.WriteLine(builder.Configuration["App:Name"]);                 // Output: Shop
Console.WriteLine(builder.Configuration.GetValue<int>("App:MaxItems")); // Output: 50
```

2.
```powershell
$env:App__Name = "EnvShop"; dotnet run
# Output: EnvShop      (env vars override appsettings.json)
dotnet run -- --App:Name CliShop
# Output: CliShop      (command line overrides env vars)
```

3.
```json
// appsettings.QA.json
{ "App": { "MaxItems": 5 } }
```
```csharp
var builder = WebApplication.CreateBuilder(args);
var settings = builder.Configuration.GetSection("App").Get<AppSettings>()!;
Console.WriteLine($"{settings.Name} {settings.MaxItems}");
// Run: dotnet run -- --environment QA   (the command-line value beats launchSettings' Development)
// Output: Shop 5

public class AppSettings
{
    public string Name { get; set; } = "";
    public int MaxItems { get; set; }
}
```

---

## Interview Questions

### Q1. What is launchSettings.json used for? Is it used in production? ⭐

> **Answer:** It stores **local launch profiles** for `dotnet run`, Visual Studio and other IDEs: URLs, environment variables (like `ASPNETCORE_ENVIRONMENT`), whether to open a browser, and Kestrel vs IIS Express. It is **not** published and has **no effect in production**.

---

### Q2. How does ASP.NET Core know which environment it is running in? ⭐

> **Answer:** From the `ASPNETCORE_ENVIRONMENT` environment variable (or `DOTNET_ENVIRONMENT`, or `--environment` on the command line). If none is set, it defaults to **Production**. The value is available as `IWebHostEnvironment.EnvironmentName`, with helpers `IsDevelopment()`, `IsStaging()`, `IsProduction()` and `IsEnvironment(name)`.

---

### Q3. What is the default order of configuration sources, and which wins? ⭐

> **Answer:** Lowest to highest: `appsettings.json`, `appsettings.{Environment}.json`, user secrets (Development only), environment variables, command-line arguments. **The last provider that sets a key wins.** Any provider you add afterwards (for example Key Vault) overrides all of them.

---

### Q4. How do you represent nested config keys in environment variables? ⭐

> **Answer:** Use a **double underscore** `__` instead of `:`. For example, `ConnectionStrings:Default` becomes `ConnectionStrings__Default`. The environment variables provider converts `__` to `:` automatically.

---

### Q5. What are user secrets and when are they used?

> **Answer:** A Secret Manager tool (`dotnet user-secrets`) that stores development-time secrets in a JSON file in your **user profile**, outside the project folder, so they never get committed. `CreateBuilder` loads them only in the **Development** environment. They are **not encrypted** and are not for production; use a vault there.

---

### Q6. How do you store secrets in production?

> **Answer:** In a secret store such as **Azure Key Vault**, AWS Secrets Manager or Kubernetes secrets, exposed to the app through a configuration provider (`AddAzureKeyVault`) or as environment variables set by the platform. Use managed identities instead of storing vault credentials. Never in `appsettings.json` or Git.

---

### Q7. What is the difference between config["Key"], GetValue&lt;T&gt; and GetSection?

> **Answer:**

| | Returns | Missing key |
|---|---|---|
| `config["A:B"]` | `string?` | `null` |
| `GetValue<T>("A:B", def)` | Converted `T` | Default value |
| `GetSection("A")` | `IConfigurationSection` sub-tree | Empty section (never null) |

---

### Q8. How do appsettings.json and appsettings.Development.json work together?

> **Answer:** Both are loaded: first the base file, then the environment file on top. Keys in the environment file override matching keys; all other keys come from the base. So the environment file should contain **only the differences**.

---

### Q9. What is GetConnectionString?

> **Answer:** A shortcut that reads `ConnectionStrings:{name}` from configuration. `config.GetConnectionString("Default")` is the same as `config["ConnectionStrings:Default"]`. Hosting platforms like Azure App Service also map their connection-string settings into this section.

---

### Q10. Does configuration reload when appsettings.json changes?

> **Answer:** Yes, the default JSON providers use `reloadOnChange: true`, so `IConfiguration` sees new values. Code that already copied a value (for example into `IOptions<T>` or a static field) won't change; use `IOptionsSnapshot<T>` or `IOptionsMonitor<T>` to see reloaded values.

---

### Q11. How do you debug "where did this config value come from"?

> **Answer:** Call `((IConfigurationRoot)configuration).GetDebugView()` (in Development only, since it prints values, including secrets). It lists every key, its final value and the provider that supplied it.

---

### Q12. Why might a setting work on Windows but not on Linux?

> **Answer:** Usually **file name casing**: `appsettings.staging.json` vs environment `Staging`. Linux file systems are case-sensitive, so the file isn't found. Also, `:` in environment variable names doesn't work on Linux shells; use `__`.

---

Prev: [Hosting Models, Kestrel, IIS and Reverse Proxy](02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) · Next: [The Options Pattern: IOptions, IOptionsSnapshot, IOptionsMonitor](04-Options-Pattern.md)

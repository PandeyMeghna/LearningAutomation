# Top-Level Statements, Usings and File-Scoped Namespaces

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Top-Level Statements](#1-top-level-statements)
- [2. Global Usings](#2-global-usings)
- [3. Implicit Usings](#3-implicit-usings)
- [4. File-Scoped Namespaces](#4-file-scoped-namespaces)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Open a C# file from 2015 and the first 15 lines are ceremony: `using System;`, `using System.Linq;`... then `namespace X {`, then `class Program {`, then `static void Main(string[] args) {` - and only then the code that matters, indented four levels deep. Modern C# (9 and 10) removes that ceremony with four features: **top-level statements** (write program code directly in a file, no `Main`), **global usings** (declare a `using` once for the whole project), **implicit usings** (the SDK adds the common ones for you) and **file-scoped namespaces** (`namespace X;` with no braces and one less indent level). None of them change what your program does; they change how much noise you read. This note explains each one, what the compiler generates behind the scenes, and the rules that trip people up.

> **Remember:** These are **compiler shortcuts**. The compiler still generates `Main`, the `using` lines and the namespace block for you - you just don't type them.

**Before you read this:** namespaces and `using` directives ([Namespaces and Using Directives](../01-Basics/09-Namespaces-and-Using-Directives.md)) and methods/`Main` ([Methods and Parameters](../01-Basics/03-Methods-and-Parameters.md)).

```
Before (C# 8)                          After (C# 10)
-------------------------------        -------------------------------
using System;                          // usings come from ImplicitUsings
using System.Linq;                     // + GlobalUsings.cs
                                       
namespace Shop                         namespace Shop;      ← file-scoped
{                                      
    class Program                      // Program.cs: top-level statements
    {                                  var items = new[] { 3, 1, 2 };
        static void Main(string[] a)   Console.WriteLine(items.Max());
        {
            var items = new[] {3,1,2};
            Console.WriteLine(items.Max());
        }
    }
}
```

---

## 1. Top-Level Statements

### 🧭 In a Nutshell

**Top-level statements** ⭐ (C# 9) let you write executable code directly at the top of **one** file. The compiler wraps it in a hidden `Program` class with a generated `Main` method.

### 🎯 Why Do We Need It?

Top-level statements let the entry point show only what the app does. That's why ASP.NET Core's `Program.cs` reads like a setup script, and why small tools, demos and learning code need just one line for "Hello World". Without it, beginners must learn `class`, `static`, `void` and `string[]` before printing anything, and every app has boilerplate that hides the startup logic.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** A note on the fridge saying "Buy milk" instead of a formal letter with address, date, greeting and signature. The message is the same; the wrapper is gone.
- **Real project:** Every .NET 6+ web, worker and console template uses it. `Program.cs` becomes the composition root (the one place where services are registered and the app is wired together). Putting business logic directly in that file, though, turns it into a 500-line script that can't be unit tested - keep it for wiring only.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// Program.cs - the entire program
Console.WriteLine("Hello, modern C#!");
// Output: Hello, modern C#!
```

**Full** - `args`, `await`, return codes, local functions and types:

```csharp
// Program.cs
using System.Net.Http;                     // usings must come first

if (args.Length == 0)                      // 'args' is available automatically
{
    Console.WriteLine("Usage: app <url>");
    return 1;                              // exit code → Main returns int
}

var size = await GetSizeAsync(args[0]);    // await → Main becomes async Task<int>
Console.WriteLine(new Report(args[0], size));
return 0;

// Local function (visible only to the top-level code)
static async Task<int> GetSizeAsync(string url)
{
    using var http = new HttpClient();
    return (await http.GetStringAsync(url)).Length;
}

// Types must come AFTER the top-level statements
record Report(string Url, int Size);

// Run: dotnet run -- https://example.com
// Output: Report { Url = https://example.com, Size = 1256 }   (size varies)
```

What the compiler generates (simplified):

```csharp
internal partial class Program
{
    private static async Task<int> <Main>$(string[] args)
    {
        // ... your top-level statements here ...
    }
}
```

| You write... | Generated `Main` signature |
|---|---|
| No `await`, no `return value` | `static void Main(string[] args)` |
| `return 0;` | `static int Main(string[] args)` |
| `await ...` | `static async Task Main(string[] args)` |
| `await` + `return 0;` | `static async Task<int> Main(string[] args)` |

### 🔑 Key Takeaway

Only **one** file per project can have top-level statements, and statements must come before any type declarations in that file. The generated class is called `Program`.

---

## 2. Global Usings

### 🧭 In a Nutshell

`global using X;` (C# 10) imports a namespace into **every file** in the project. You write it once, usually in a `GlobalUsings.cs` file.

### 🎯 Why Do We Need It?

Global usings let you declare project-wide dependencies in one place. In a typical project, the same 5-10 `using` lines repeat at the top of hundreds of files; when you rename or add a namespace, you edit them all.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// GlobalUsings.cs
global using System.Text.Json;

// Any other file in the project - no using needed
var json = JsonSerializer.Serialize(new { Id = 1 });
Console.WriteLine(json);   // Output: {"Id":1}
```

**Full** - static and alias forms, plus the `.csproj` way:

```csharp
// GlobalUsings.cs
global using Shop.Domain;                           // normal
global using static System.Math;                    // static: call Sqrt(...) directly
global using Json = System.Text.Json.JsonSerializer; // alias

// Some file
double d = Sqrt(16);                                // from System.Math
Console.WriteLine(Json.Serialize(d));               // Output: 4
```

```xml
<!-- Same thing in the .csproj (SDK generates the global using lines) -->
<ItemGroup>
  <Using Include="Shop.Domain" />
  <Using Include="System.Math" Static="true" />
  <Using Include="System.Text.Json.JsonSerializer" Alias="Json" />
</ItemGroup>
```

| Form | Example | Effect |
|---|---|---|
| `global using N;` | `global using Shop.Domain;` | Types in `N` usable everywhere |
| `global using static T;` | `global using static System.Math;` | Static members of `T` usable without prefix |
| `global using A = X;` | `global using Json = System.Text.Json.JsonSerializer;` | Alias usable everywhere |

### 🔑 Key Takeaway

Put global usings in **one** known place (`GlobalUsings.cs` or the `.csproj`), and only for namespaces used in most files.

---

## 3. Implicit Usings

### 🧭 In a Nutshell

**Implicit usings** (.NET 6 SDK) is a project setting, `<ImplicitUsings>enable</ImplicitUsings>`, that makes the SDK generate a hidden file of `global using` lines for the most common namespaces of your project type.

### 🎯 Why Do We Need It?

Implicit usings mean you never type `using System;` or `using System.Linq;` again. They are the SDK's sensible defaults, built on top of global usings.

### 💻 Code: Simple First, Then Full

**Simple:**

```xml
<PropertyGroup>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

```csharp
// No using lines at all, yet List, LINQ and Task work
var list = new List<int> { 3, 1, 2 };
Console.WriteLine(list.Max());           // Output: 3
await Task.Delay(10);
```

**Full** - what gets generated and how to change it:

```csharp
// obj/Debug/net8.0/MyApp.GlobalUsings.g.cs (generated, don't edit)
global using global::System;
global using global::System.Collections.Generic;
global using global::System.IO;
global using global::System.Linq;
global using global::System.Net.Http;
global using global::System.Threading;
global using global::System.Threading.Tasks;
```

| SDK | Namespaces added (on top of the base list above) |
|---|---|
| `Microsoft.NET.Sdk` (console/library) | The 7 base namespaces above |
| `Microsoft.NET.Sdk.Web` | + `System.Net.Http.Json`, `Microsoft.AspNetCore.Builder`, `.Hosting`, `.Http`, `.Routing`, `Microsoft.Extensions.Configuration`, `.DependencyInjection`, `.Hosting`, `.Logging` |
| `Microsoft.NET.Sdk.Worker` | + `Microsoft.Extensions.Configuration`, `.DependencyInjection`, `.Hosting`, `.Logging` |

```xml
<!-- Remove one you don't want, add your own -->
<ItemGroup>
  <Using Remove="System.Net.Http" />
  <Using Include="Shop.Common" />
</ItemGroup>
```

### 🔑 Key Takeaway

Implicit usings = SDK-generated global usings. Look in `obj/.../*.GlobalUsings.g.cs` to see exactly what's included.

---

## 4. File-Scoped Namespaces

### 🧭 In a Nutshell

`namespace Shop.Orders;` (C# 10) - with a semicolon and no braces - puts **everything in the file** into that namespace.

### 🎯 Why Do We Need It?

File-scoped namespaces remove one level of indentation from every line of every file, which gives you more horizontal space and simpler diffs. In practice, 99% of files contain exactly one namespace anyway, so the braces were pure ceremony.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
// Block-scoped (old)
namespace Shop.Orders
{
    public class Order { }
}

// File-scoped (C# 10)
namespace Shop.Orders;

public class Order { }
```

**Full** - order of elements in a modern file:

```csharp
// 1. using directives (if any are not global)
using Shop.Domain;

// 2. file-scoped namespace
namespace Shop.Orders;

// 3. types - all belong to Shop.Orders
public record OrderPlaced(int OrderId, decimal Total);

public class OrderService(IOrderRepository repo)
{
    public Task PlaceAsync(Order order) => repo.AddAsync(order);
}
```

| | Block-scoped `namespace X { }` | File-scoped `namespace X;` |
|---|---|---|
| Indentation | +1 level | None |
| Namespaces per file | Many | Exactly one |
| Can be combined with the other style in the same file | ✅ (with other block ones) | ❌ |
| Can be used with top-level statements in the same file | ✅ | ❌ |

Enforce it team-wide in `.editorconfig`:

```ini
[*.cs]
csharp_style_namespace_declarations = file_scoped:warning
```

### 🔑 Key Takeaway

One file, one namespace, one line. Make it the default for new code.

---

## Where It's Used in Real Projects

**1. ASP.NET Core minimal API `Program.cs`** - top-level statements + implicit web usings:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();
app.MapGet("/orders/{id:int}", (int id, IOrderService svc) => svc.Get(id));
app.Run();

public partial class Program { }   // makes Program visible to integration tests
```

The last line lets test projects use `WebApplicationFactory<Program>`, because the generated `Program` class is otherwise `internal`.

**2. A shared `GlobalUsings.cs` in a clean-architecture project:**

```csharp
// Shop.Application/GlobalUsings.cs
global using Shop.Domain.Entities;
global using Shop.Application.Abstractions;
global using FluentValidation;
global using Microsoft.Extensions.Logging;
```

---

## Which One Should I Use?

| Need | Use |
|---|---|
| Console app, tool, web app entry point | Top-level statements |
| Library / class with several entry points or complex `Main` attributes (e.g. `[STAThread]`) | Classic `Main` |
| Namespace used in most files | `global using` (or `<Using Include>`) |
| Namespace used in a few files | Normal `using` in those files |
| Common BCL namespaces | `<ImplicitUsings>enable</ImplicitUsings>` |
| Any new `.cs` file | File-scoped namespace |

```mermaid
flowchart TD
    A[Need namespace N] --> B{Used in most files?}
    B -- No --> C[using N; in those files]
    B -- Yes --> D{Is it a common BCL namespace?}
    D -- Yes --> E[Already in ImplicitUsings?]
    D -- No --> F[global using N; in GlobalUsings.cs]
```

---

## Common Mistakes

**Top-level statements**
- Having top-level statements in two files → error CS8802 ("Only one compilation unit can have top-level statements").
- Declaring a class **above** the statements → error CS8803. Statements first, types after.
- Putting all business logic in `Program.cs`. It can't be unit tested; move logic into classes.

**Global / implicit usings**
- Scattering `global using` across many random files - nobody can find where a namespace comes from.
- Name clashes after enabling implicit usings, e.g. your own `Task` or `Timer` class colliding with `System.Threading.Tasks.Task` / `System.Threading.Timer`:

```csharp
// ❌ ambiguous: System.Threading.Timer (implicit) vs System.Timers.Timer
using System.Timers;
var t = new Timer(1000);   // CS0104
// ✅ alias or full name
using Timer = System.Timers.Timer;
```

- Upgrading an old project and forgetting `ImplicitUsings` is off by default unless set → missing `using` errors.

**File-scoped namespaces**
- Mixing `namespace A;` with a `namespace B { }` block in the same file → error CS8955.
- Putting `using` directives after the file-scoped namespace is allowed but changes how names resolve; keep usings above it for consistency.

---

## Try It Yourself

**Exercise 1 (easy):** Convert this to top-level statements:

```csharp
using System;
namespace Demo
{
    class Program
    {
        static int Main(string[] args)
        {
            Console.WriteLine($"Args: {args.Length}");
            return args.Length == 0 ? 1 : 0;
        }
    }
}
```

**Exercise 2 (easy):** Make `System.Text.Json` and a static import of `System.Math` available in every file, first with C# code, then with the `.csproj`.

**Exercise 3 (medium):** Convert this file to a file-scoped namespace. Can you? Why or why not?

```csharp
namespace Shop.Orders { public class Order { } }
namespace Shop.Billing { public class Invoice { } }
```

### Answers

```csharp
// 1 - Program.cs
Console.WriteLine($"Args: {args.Length}");
return args.Length == 0 ? 1 : 0;
// Output (no args): Args: 0   (exit code 1)

// 2 - GlobalUsings.cs
global using System.Text.Json;
global using static System.Math;
```

```xml
<!-- 2 - .csproj -->
<ItemGroup>
  <Using Include="System.Text.Json" />
  <Using Include="System.Math" Static="true" />
</ItemGroup>
```

**3:** Not as one file. A file-scoped namespace allows only one namespace per file. Split it into `Order.cs` (`namespace Shop.Orders;`) and `Invoice.cs` (`namespace Shop.Billing;`), which is also the conventional one-type-per-file layout.

---

## Interview Questions

### Q1. ⭐ What are top-level statements, and what does the compiler generate?

> **Answer:** A C# 9 feature that lets one file contain executable statements without a class or `Main`. The compiler generates an `internal partial class Program` with a `Main`-like method (`<Main>$`) whose signature depends on whether you use `await` and `return`.

---

### Q2. ⭐ How many files can contain top-level statements?

> **Answer:** One per project. Otherwise you get CS8802. Within that file, the statements must come before any namespace or type declarations.

---

### Q3. How do you access command-line arguments in top-level statements?

> **Answer:** Through the implicit `args` variable (`string[]`). It's always available in the top-level code.

---

### Q4. ⭐ What is the difference between global usings and implicit usings?

> **Answer:** `global using` is a C# 10 language feature: a directive that applies to every file in the project. Implicit usings is a .NET 6 SDK feature (`<ImplicitUsings>enable</ImplicitUsings>`) that auto-generates a set of `global using` directives based on the project SDK type.

---

### Q5. How do you remove a namespace that implicit usings added?

> **Answer:** In the `.csproj`: `<ItemGroup><Using Remove="System.Net.Http" /></ItemGroup>`. You can add with `<Using Include="..." />`, including `Static="true"` and `Alias="..."`.

---

### Q6. What is a file-scoped namespace, and what are its limits?

> **Answer:** `namespace X;` (C# 10) applies the namespace to the whole file without braces or extra indentation. A file can only have one, it can't be mixed with block-scoped namespaces, and it can't share a file with top-level statements.

---

### Q7. How do integration tests access `Program` in a minimal API app?

> **Answer:** The generated `Program` class is internal, so add `public partial class Program { }` at the end of `Program.cs` (or use `InternalsVisibleTo`). Then the test project can use `WebApplicationFactory<Program>`.

---

Prev: [Nullable Reference Types](04-Nullable-Reference-Types.md) · Up: [Modern CSharp](README.md) · Next: [Collection Expressions and Raw String Literals](06-Collection-Expressions-and-Raw-String-Literals.md)

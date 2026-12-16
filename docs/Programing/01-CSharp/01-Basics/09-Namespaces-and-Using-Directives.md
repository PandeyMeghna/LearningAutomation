---
tags: [csharp, basics, interview, namespaces, using]
---

# Namespaces and Using Directives

> A namespace is a **compile-time naming scope**, nothing more. It has no runtime cost, gives **no access control**, and isn't tied to assemblies or folders. Senior questions focus on name resolution, the three meanings of `using`, and namespace design in large codebases.

## Table of Contents

- [[#1. What a Namespace Is and Is Not]]
- [[#2. Declaring Namespaces]]
- [[#3. The Many Faces of using]]
- [[#4. Name Resolution and Conflicts]]
- [[#5. Global and Implicit Usings]]
- [[#6. Namespace Design in Real Projects]]
- [[#7. Interview Questions]]
- [[#8. Key Takeaways and Cheat Sheet]]

---

## 1. What a Namespace Is and Is Not

| Namespace **IS** | Namespace **IS NOT** |
|---|---|
| A prefix of a type's **full name**: `System.Collections.Generic.List<T>` | A security or visibility boundary (use `internal` + assemblies for that) |
| A way to **avoid name collisions** (`System.Threading.Timer` vs `System.Timers.Timer`) | Tied to an assembly: one DLL can hold many namespaces, and one namespace can span many DLLs |
| A **logical organization** tool | Required to match folders (only a convention, enforced by IDE0130) |
| Pure compile-time syntax | Present at runtime as anything other than part of the type name |

```text
Assembly (physical: deployment, versioning, `internal` boundary)
   └── contains types whose NAMES include namespaces (logical)

MyCompany.Orders.dll
   ├── MyCompany.Orders.Domain.Order
   ├── MyCompany.Orders.Domain.OrderLine
   └── MyCompany.Orders.Application.PlaceOrderHandler
```

> ⭐ **Important:** `internal` means "visible within the same **assembly**", not namespace. C# has no namespace-level access modifier. Moving a type to another namespace doesn't change who can access it.

---

## 2. Declaring Namespaces

### Block-scoped (classic)

```csharp
namespace MyCompany.Orders.Domain
{
    public class Order { }
}
```

### File-scoped (C# 10): ⭐ the modern default

```csharp
namespace MyCompany.Orders.Domain;     // applies to the whole file, one less level of indentation

public class Order { }
```

| | Block-scoped | File-scoped |
|---|---|---|
| Several namespaces per file | ✅ | ❌ Only one per file |
| Indentation | +1 level | None |
| Recommended | Legacy code | ✅ New code (`csharp_style_namespace_declarations = file_scoped`) |

### Nesting

```csharp
namespace MyCompany.Orders { namespace Domain { } }   // same as namespace MyCompany.Orders.Domain
```

Code inside `MyCompany.Orders.Domain` automatically sees types from `MyCompany.Orders` and `MyCompany` (parent namespaces), **without** `using`.

### Types without a namespace

Types declared outside any namespace go into the **global namespace**. That's fine for top-level-statement `Program`, but avoid it for anything else: collisions are likely.

---

## 3. The Many Faces of using

The keyword `using` means **three unrelated things**, a classic interview question.

| Form | Purpose | Time |
|---|---|---|
| `using System.Text;` | **Directive**: import a namespace's types for short names | Compile time |
| `using (var conn = new SqlConnection(cs)) { }` | **Statement**: call `Dispose()` at the end of the block | Runtime |
| `using var conn = new SqlConnection(cs);` | **Declaration** (C# 8): call `Dispose()` at the end of the enclosing scope | Runtime |

### Directive variants

```csharp
using System.Text.Json;                         // namespace import
using static System.Math;                       // import STATIC members: Sqrt(2) instead of Math.Sqrt(2)
using static MyCompany.Guards;                  // handy for guard or assertion helpers
using Json = System.Text.Json.JsonSerializer;   // type alias
using Env = System.Environment;
using Point = (int X, int Y);                   // C# 12: alias ANY type (tuples, arrays, pointers)
using OrderMap = System.Collections.Generic.Dictionary<int, MyCompany.Orders.Domain.Order>;
global using System.Linq;                       // C# 10: applies to EVERY file in the project
```

### `using static` with enums

```csharp
using static OrderStatus;

var s = Paid;   // instead of OrderStatus.Paid. ⚠️ Can hurt readability; use sparingly
```

### Disposal forms: execution flow

```csharp
using (var stream = File.OpenRead(path))   // statement
{
    Process(stream);
}                                          // ← Dispose() here (in a finally block)

void Work()
{
    using var stream = File.OpenRead(path); // declaration
    Process(stream);
    MoreWork();
}                                          // ← Dispose() here, when the method's scope ends
```

```text
Compiled shape of both:
var stream = File.OpenRead(path);
try   { ... }
finally { stream?.Dispose(); }
```

> ⚠️ **Trap:** with a `using var` declaration, the resource stays open until the **end of the scope**. In a long method that means connections or locks are held longer than needed. Use the block form, or a smaller scope, to release them early. `await using` does the same for `IAsyncDisposable`.

---

## 4. Name Resolution and Conflicts

### Ambiguity

```csharp
using System.Threading;
using System.Timers;

var t = new Timer(1000);    // ❌ CS0104: 'Timer' is ambiguous
```

**Fixes:**

```csharp
using Timer = System.Timers.Timer;              // ✅ alias wins over the imported namespaces
var t1 = new System.Timers.Timer(1000);         // ✅ fully qualified
```

### Resolution order (simplified)

```text
1. Types in the current namespace (and its enclosing/parent namespaces, innermost first)
2. using ALIASES and imported namespaces of the enclosing compilation unit or namespace block
3. global usings
→ Two matches at the same level → CS0104 ambiguous
```

### `global::`: escaping the trap

```csharp
namespace MyCompany.System      // ⚠️ a namespace named System inside your code
{
    class Demo
    {
        // System.Console.WriteLine("x");      ❌ resolves to MyCompany.System!
        global::System.Console.WriteLine("x"); // ✅ starts from the global root
    }
}
```

> ⚠️ **Common Mistake:** naming a namespace the same as a type in it (`namespace Orders; class Orders`), or after framework namespaces (`MyApp.System`, `MyApp.Task`). This produces confusing errors such as "Orders is a namespace but is used like a type". Source generators always emit `global::` for this reason.

### `extern alias`: the same type name from two assemblies

```csharp
// .csproj: <PackageReference Include="LegacyLib" Aliases="Legacy" />
extern alias Legacy;
using LegacyOrder = Legacy::Vendor.Order;
```

Rare, but it rescues you when two versions of a library have to coexist, for example during a migration.

### Extension method discovery

```csharp
using System.Linq;        // without it, list.Where(...) doesn't compile
```

Extension methods are visible **only when their namespace is imported**. Good libraries put them in the namespace of the type they extend (`Microsoft.Extensions.DependencyInjection` for `AddXxx()` methods), so they show up automatically.

---

## 5. Global and Implicit Usings

### Global usings (C# 10)

```csharp
// GlobalUsings.cs: one file for the project
global using System.Text.Json;
global using MyCompany.SharedKernel;
global using static MyCompany.Guards;
```

### Implicit usings (.NET 6 SDK)

```xml
<PropertyGroup>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
<ItemGroup>
  <Using Include="MyCompany.SharedKernel" />          <!-- add -->
  <Using Remove="System.Net.Http" />                  <!-- remove -->
  <Using Include="System.Console" Static="true" />
</ItemGroup>
```

The SDK generates `obj/.../<Project>.GlobalUsings.g.cs`, which contains (for `Microsoft.NET.Sdk`) `System`, `System.IO`, `System.Linq`, `System.Collections.Generic`, `System.Net.Http`, `System.Threading`, `System.Threading.Tasks`. The Web SDK adds ASP.NET Core namespaces.

| Benefit | Risk |
|---|---|
| Less boilerplate | **Hidden dependencies**: a file's imports aren't visible at the top |
| Consistent imports | **Ambiguities** introduced project-wide (e.g. your own `Task` or `Timer` type) |
| | Layering leaks: a `global using MyApp.Infrastructure;` in the Domain project makes the wrong dependency effortless |

> 💡 **Guideline:** use global usings for **framework** namespaces and a **shared kernel**. Keep cross-layer imports **explicit** so architecture violations stay visible in code review.

---

## 6. Namespace Design in Real Projects

### The standard pattern

```text
<Company>.<Product>.<Layer or Feature>[.<SubFeature>]

Victaulic.Pricing.Domain
Victaulic.Pricing.Application.Quotes
Victaulic.Pricing.Infrastructure.Persistence
```

- **Root namespace = assembly name** (the `<RootNamespace>` default).
- **Namespaces match folders** (IDE0130). Navigation becomes predictable.
- **No abbreviations** or cryptic names; PascalCase (`Io`, not `IO`, except for established two-letter acronyms like `IO` itself).
- **Avoid generic names** such as `Common`, `Utils`, `Helpers`, `Misc`: they turn into dumping grounds.

### By layer vs by feature

```text
By layer (horizontal)                     By feature (vertical slice)
MyApp.Controllers                         MyApp.Features.Orders
MyApp.Services                              ├── PlaceOrder.cs
MyApp.Repositories                          ├── CancelOrder.cs
MyApp.Models                                └── OrderEndpoints.cs
                                          MyApp.Features.Billing
```

| | By layer | By feature |
|---|---|---|
| Changing one feature touches | Many namespaces | ⭐ One |
| Discoverability | "Where is the X service?" | "Everything about Orders is here" |
| Fits | Small CRUD apps | Medium and large apps, vertical slices, modular monoliths |

### Enforcing architecture

Namespaces don't enforce anything themselves. Combine them with:
- **Separate assemblies** for hard boundaries (Domain can't reference Infrastructure).
- **Architecture tests** (NetArchTest, ArchUnitNET), for example "types in `*.Domain` must not depend on `*.Infrastructure`".
- `internal` + `InternalsVisibleTo` for test access.

```csharp
[Fact]
public void Domain_should_not_depend_on_infrastructure()
{
    var result = Types.InAssembly(typeof(Order).Assembly)
        .That().ResideInNamespace("MyCompany.Orders.Domain")
        .ShouldNot().HaveDependencyOn("MyCompany.Orders.Infrastructure")
        .GetResult();

    Assert.True(result.IsSuccessful);
}
```

---

## 7. Interview Questions

### 🟢 Beginner

**Q1. What is a namespace?**
A named scope that organizes types and prevents name collisions. It becomes part of the type's full name, such as `System.Text.StringBuilder`.

**Q2. What's the difference between the `using` directive and the `using` statement?**
The directive imports a namespace at compile time. The statement guarantees `Dispose()` is called on an `IDisposable` at runtime, through a compiler-generated `try/finally`.

**Q3. What is a file-scoped namespace?**
`namespace X;` (C# 10). It applies to the whole file and removes one level of indentation. Only one is allowed per file.

### 🟡 Intermediate

**Q4. Is a namespace the same as an assembly?**
No. An assembly is a physical unit (DLL) used for deployment, versioning and the `internal` boundary. A namespace is a logical naming prefix. They're many-to-many.

**Q5. How do you resolve "Timer is ambiguous"?**
Use an alias (`using Timer = System.Timers.Timer;`) or the fully qualified name. Aliases take precedence over imported namespaces.

**Q6. What does `using static` do?**
It imports the static members (and nested types) of a type, so you can call `Sqrt()` instead of `Math.Sqrt()`. It's useful for guard helpers. Overusing it hides where methods come from.

**Q7. Do unused `using` directives affect performance?**
No runtime impact at all, because directives disappear at compile time. They do add noise and slightly slow down compilation and IntelliSense, so remove them (IDE0005) for clarity.

### 🔴 Advanced

**Q8. What are global and implicit usings, and what are the risks?**
`global using` applies an import to every file in the project. `ImplicitUsings` makes the SDK generate common ones. Risks: hidden dependencies, project-wide ambiguities, and easy cross-layer coupling that code review never sees.

**Q9. When do you need `global::`?**
When a local namespace or type shadows a root namespace (e.g. `MyApp.System`). `global::System.X` forces resolution from the root. Code generators always emit it.

**Q10. Does `internal` work at the namespace level?**
No. `internal` is assembly-scoped. To hide types between modules, you need separate assemblies, or architecture tests if everything stays in one assembly.

### 🟣 Expert / Scenario

**Q11. Scenario: in a modular monolith, developers keep calling Billing's internal services from the Orders module even though they're in different namespaces. How do you stop it?**
Namespaces can't stop it. Options:
1. Split the modules into **separate assemblies** and expose only a public contracts project (`Billing.Contracts`), keeping everything else `internal`.
2. Add **architecture tests** in CI.
3. Communicate through **integration events** or a mediator, not direct calls.
4. Use code-ownership (CODEOWNERS) reviews on the contracts project.

**Q12. Two NuGet packages define `Vendor.Json.Serializer`. How do you use both?**
Give one package reference `Aliases="Old"`, then write `extern alias Old;` and `Old::Vendor.Json.Serializer`. Keep this to an adapter layer during a migration.

**Q13. How would you organize the namespaces of a new ASP.NET Core solution?**
`Company.Product.{Api, Application, Domain, Infrastructure}` assemblies (Clean Architecture), with feature folders inside each (`Application.Orders.PlaceOrder`), file-scoped namespaces that match folders, global usings for framework namespaces only, and architecture tests that enforce the dependency direction.

---

## 8. Key Takeaways and Cheat Sheet

### ⭐ Key takeaways

- A namespace is a **compile-time name prefix**: no runtime cost, **no access control**, not tied to assemblies.
- `using` has three meanings: **directive** (import), **statement** (dispose block), **declaration** (dispose at scope end).
- Use aliases, the full name or `global::` to resolve conflicts. Never name a namespace after a type or after `System`.
- Use **file-scoped namespaces that match folders**, global usings for framework namespaces only, and organize by **feature**.
- Enforce boundaries with **assemblies + `internal` + architecture tests**, not with namespaces.

### 🔁 Commonly confused

| Pair | Difference |
|---|---|
| Namespace vs assembly | Logical name vs physical DLL (and the `internal` boundary) |
| `using` directive vs `using` statement | Compile-time import vs runtime `Dispose` |
| `using (…) {}` vs `using var` | Dispose at the end of the block vs at the end of the enclosing scope |
| `using static` vs alias | Import static members vs rename one type or namespace |
| `global using` vs `ImplicitUsings` | Written by you vs generated by the SDK |
| `global::` vs `global using` | Root qualifier vs project-wide import |

### ⚡ Quick revision cheat sheet

```text
Namespace = compile-time prefix; no runtime cost; no access control; ≠ assembly; ≠ folder (convention)
internal = ASSEMBLY scope (InternalsVisibleTo for tests)
namespace X; (file-scoped, C# 10) → one per file, preferred
Parent namespaces visible automatically from child namespaces
using directive | using (...) {} statement | using var declaration (C# 8) | await using
using static System.Math; using Json = System.Text.Json.JsonSerializer; using Point = (int X, int Y); (C# 12)
global using X; (C# 10) ; <ImplicitUsings>enable</ImplicitUsings> → obj/*.GlobalUsings.g.cs
CS0104 ambiguous → alias / full name ; shadowed System → global::System
extern alias for the same type name in two assemblies
Extension methods visible only when their namespace is imported
Design: Company.Product.Feature ; match folders ; no Utils/Common ; feature > layer
Enforce: separate assemblies + internal + NetArchTest
```

# Source Generators

## Table of Contents

1. [Why Source Generators Exist](#1-why-source-generators-exist)
2. [Where a Generator Runs](#2-where-a-generator-runs)
3. [Classic vs Incremental Generators](#3-classic-vs-incremental-generators)
4. [Creating a Generator Project](#4-creating-a-generator-project)
5. [A Simple Incremental Generator](#5-a-simple-incremental-generator)
6. [Finding Attributed Types](#6-finding-attributed-types)
7. [Diagnostics](#7-diagnostics)
8. [Debugging and Inspecting Generated Code](#8-debugging-and-inspecting-generated-code)
9. [Where Source Generators Are Used in Real Projects](#9-where-source-generators-are-used-in-real-projects)
10. [Source Generator vs Alternatives](#10-source-generator-vs-alternatives)
11. [Interview Questions](#11-interview-questions)

## What Is This About?

Some C# code is repetitive but must still be fast and strongly typed: serializers map every property, dependency-injection registration lists every service, and logging methods repeat templates and parameters. A **source generator** is a compiler plugin that examines a project during compilation and adds new C# source files to that same compilation.

Generators move discovery and code creation from runtime to build time. The generated code is visible to the compiler, so it receives normal type checking, can be debugged, and works well with trimming and Native AOT. This note focuses on modern **incremental source generators**.

| Concept | One-line summary |
|---|---|
| Source generator | Compiler plugin that adds C# code during the build |
| Roslyn | The .NET compiler platform and code-analysis API |
| Syntax model | The source-code shape: declarations, tokens and text |
| Semantic model | What the code means: resolved types, symbols and overloads |
| Incremental generator | Cached pipeline that reruns only affected work |

> **Remember:** Reflection discovers code while the app runs; a source generator discovers code while the app builds and emits ordinary strongly typed C#.

---

## 1. Why Source Generators Exist

A source generator reads the user's compilation and additional files, then adds generated source. It does **not** directly edit the developer's `.cs` files or modify existing syntax.

### The problem

Reflection can automatically find marked types, but that work happens at runtime:

```csharp
IEnumerable<Type> handlers = assembly.GetTypes()
    .Where(type => type.GetCustomAttribute<MessageHandlerAttribute>() is not null);

foreach (Type handler in handlers)
    services.AddTransient(typeof(IMessageHandler), handler);
```

Costs and risks:

- Assembly scanning slows startup.
- Reflection moves mistakes to runtime.
- Trimming or Native AOT may remove members that appear unused.
- Repeated handwritten registration is safe but easy to forget.

A generator can create registration code during the build:

```csharp
// Generated during compilation:
public static class GeneratedHandlerRegistration
{
    public static IServiceCollection AddMessageHandlers(this IServiceCollection services)
    {
        services.AddTransient<IMessageHandler, OrderCreatedHandler>();
        services.AddTransient<IMessageHandler, PaymentFailedHandler>();
        return services;
    }
}
```

### Real-life analogy

A source generator is like a **template-based manufacturing step**. Instead of assembling the same parts manually at runtime, a machine creates the finished part before the product ships.

### In C# / production terms

.NET uses source generation for:

- `System.Text.Json` serialization metadata.
- High-performance logging with `[LoggerMessage]`.
- Regular expressions with `[GeneratedRegex]`.
- ASP.NET Core route/request-delegate generation.

```csharp
public static partial class Log
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information,
        Message = "Processing order {OrderId}")]
    public static partial void ProcessingOrder(ILogger logger, int orderId);
}

// The generator writes the efficient implementation of ProcessingOrder.
```

---

## 2. Where a Generator Runs

A generator runs **inside the compiler process** while another project is being compiled.

```mermaid
flowchart LR
    A[Developer .cs files] --> C[Roslyn compilation]
    B[Additional files/config] --> G[Source generator]
    C --> G
    G --> D[Generated .g.cs files]
    D --> C
    C --> E[Final assembly]
```

Step by step:

1. Roslyn parses the user's files into syntax trees.
2. The generator receives syntax, symbols, references and optional additional files.
3. The generator selects relevant code.
4. It creates C# source text.
5. `AddSource` adds that text to the compilation.
6. Roslyn compiles user code and generated code together.

### What generators can and cannot do

| Can | Cannot / should not |
|---|---|
| Add new source files | Directly rewrite existing source code |
| Add members to a `partial` type | Replace an existing method body |
| Read syntax and semantic symbols | Reliably control generator order |
| Read configured additional files | Make network calls or depend on machine state |
| Report compiler diagnostics | Silently change runtime state |

This is why generated members commonly target a `partial` class:

```csharp
// Developer file
public partial class Customer
{
    public string Name { get; set; } = "";
}

// Generated file: both parts become one class
public partial class Customer
{
    public string ToDisplayText() => $"Customer: {Name}";
}
```

---

## 3. Classic vs Incremental Generators

Roslyn supports two interfaces:

| Interface | Style | Recommendation |
|---|---|---|
| `ISourceGenerator` | Classic callback over the compilation | Existing/legacy generators |
| `IIncrementalGenerator` | Cached transformation pipeline | **Use for new generators** |

The classic API may repeat broad work on each edit. An incremental generator builds a cached pipeline and recomputes only inputs that changed. This improves IDE responsiveness when pipeline values have stable equality. Convert large Roslyn symbols into small immutable models before output.

---

## 4. Creating a Generator Project

A generator normally lives in a separate class-library project and references Roslyn packages.

### Generator `.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <IsRoslynComponent>true</IsRoslynComponent>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp"
                      Version="4.12.0"
                      PrivateAssets="all" />
  </ItemGroup>
</Project>
```

Use a Roslyn package version compatible with the compiler used by consuming projects.

### Consumer project reference

```xml
<ItemGroup>
  <ProjectReference Include="..\MyGenerator\MyGenerator.csproj"
                    OutputItemType="Analyzer"
                    ReferenceOutputAssembly="false" />
</ItemGroup>
```

---

## 5. A Simple Incremental Generator

This generator creates a `BuildInfo` class containing the consuming assembly's name.

```csharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.Text;
using System.Text;

namespace MyGenerator;

[Generator(LanguageNames.CSharp)]                  // tells Roslyn this is a C# generator
public sealed class BuildInfoGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        // Select one small value from the compilation.
        IncrementalValueProvider<string> assemblyName =
            context.CompilationProvider
                .Select(static (compilation, _) => compilation.AssemblyName ?? "Unknown");

        // Generate source whenever that value changes.
        context.RegisterSourceOutput(assemblyName, static (output, name) =>
        {
            string source = $$"""
                // <auto-generated />
                namespace Generated;

                internal static class BuildInfo
                {
                    internal const string AssemblyName = "{{Escape(name)}}";
                }
                """;

            output.AddSource(
                "BuildInfo.g.cs",                    // unique generated file name
                SourceText.From(source, Encoding.UTF8));
        });
    }

    private static string Escape(string value) =>
        value.Replace("\\", "\\\\").Replace("\"", "\\\"");
}
```

The consumer can use generated code normally:

```csharp
Console.WriteLine(Generated.BuildInfo.AssemblyName);
```

### Core APIs explained

| API | What it does |
|---|---|
| `[Generator]` | Marks the class as a source generator |
| `IIncrementalGenerator.Initialize` | Defines the generation pipeline once |
| `CompilationProvider` | Provides the current Roslyn `Compilation` |
| `SyntaxProvider` | Efficiently finds interesting syntax |
| `AdditionalTextsProvider` | Reads configured non-C# files |
| `AnalyzerConfigOptionsProvider` | Reads MSBuild/editorconfig properties |
| `.Select(...)` | Transforms one pipeline value |
| `.Where(...)` | Keeps matching values |
| `.Collect()` | Combines many values into an immutable array |
| `.Combine(...)` | Pairs values from two providers |
| `RegisterSourceOutput` | Produces source or diagnostics from pipeline data |
| `AddSource(hintName, text)` | Adds a generated C# file |
| `ReportDiagnostic(diagnostic)` | Reports a compiler warning/error/info |

---

## 6. Finding Attributed Types

A common production pattern is: mark a `partial` type with an attribute, then generate members for it. `ForAttributeWithMetadataName` is efficient because Roslyn filters candidates for you.

### Consumer code

```csharp
using MyGenerator;

[GenerateDisplay]
public partial class Product
{
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}

var product = new Product { Name = "Book", Price = 20m };
Console.WriteLine(product.ToDisplayText()); // generated method
```

### Generator pipeline

```csharp
[Generator]
public sealed class DisplayGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        // Add the marker attribute so the consumer need not define it.
        context.RegisterPostInitializationOutput(static output =>
        {
            output.AddSource("GenerateDisplayAttribute.g.cs", """
                // <auto-generated />
                namespace MyGenerator;

                [System.AttributeUsage(System.AttributeTargets.Class)]
                internal sealed class GenerateDisplayAttribute : System.Attribute;
                """);
        });

        // Find classes carrying the exact metadata-name attribute.
        IncrementalValuesProvider<INamedTypeSymbol> classes =
            context.SyntaxProvider.ForAttributeWithMetadataName(
                "MyGenerator.GenerateDisplayAttribute",
                static (node, _) => node is ClassDeclarationSyntax,
                static (syntaxContext, _) =>
                    (INamedTypeSymbol)syntaxContext.TargetSymbol);

        // Convert symbols to small data models in a real generator, then emit source.
        context.RegisterSourceOutput(classes, static (output, symbol) =>
        {
            string ns = symbol.ContainingNamespace.ToDisplayString();
            string typeName = symbol.Name;

            string source = $$"""
                // <auto-generated />
                namespace {{ns}};

                partial class {{typeName}}
                {
                    public string ToDisplayText() => "{{typeName}}";
                }
                """;

            output.AddSource($"{typeName}.Display.g.cs", source);
        });
    }
}
```

The sample is intentionally small. A production generator must handle nested types, generic type parameters, accessibility, duplicate type names and correct escaping.

### Syntax vs semantic model

| Model | Answers | Example |
|---|---|---|
| Syntax | What text/shape was written? | Is this node a class declaration? |
| Semantic | What does the code mean? | Which exact attribute/type/method does this name resolve to? |

Use syntax for a cheap first filter and symbols/semantic information for correctness. Never identify an attribute only by checking that its short text says `"GenerateDisplay"`.

---

## 7. Diagnostics

A generator should report a clear compiler diagnostic when input is invalid rather than emit broken code.

```csharp
private static readonly DiagnosticDescriptor TypeMustBePartial = new(
    id: "GEN001",
    title: "Generated type must be partial",
    messageFormat: "Type '{0}' must be declared partial",
    category: "SourceGeneration",
    defaultSeverity: DiagnosticSeverity.Error,
    isEnabledByDefault: true);

// During generation:
Diagnostic diagnostic = Diagnostic.Create(
    TypeMustBePartial,
    classDeclaration.Identifier.GetLocation(),       // underline the type name
    classDeclaration.Identifier.Text);

context.ReportDiagnostic(diagnostic);
```

Stable IDs and actionable messages make generator diagnostics feel like normal compiler errors.

---

## 8. Debugging and Inspecting Generated Code

Modern IDEs show generated files under **Dependencies → Analyzers**. You can also ask MSBuild to write them to disk:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>
    $(BaseIntermediateOutputPath)Generated
  </CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

Generated files are build outputs, so do not normally commit them. Use deterministic, readable output with `// <auto-generated />` and unique stable hint names. Test generators with Roslyn's `GeneratorDriver`, and never silently hide generator exceptions.

Generator tests use Roslyn's `GeneratorDriver` to run the generator against source text. Verify generated text, reported diagnostics and that the updated compilation has no unexpected errors.

---

## 9. Where Source Generators Are Used in Real Projects

### JSON serialization without runtime reflection

```csharp
[JsonSerializable(typeof(Order))]
[JsonSerializable(typeof(List<Order>))]
internal partial class AppJsonContext : JsonSerializerContext;

string json = JsonSerializer.Serialize(order, AppJsonContext.Default.Order);
```

`System.Text.Json` generates type metadata at build time, improving startup and Native AOT compatibility.

### Compile-time regular expressions

```csharp
public static partial class Validation
{
    [GeneratedRegex(@"^[A-Z]{3}-\d{4}$")]
    public static partial Regex ProductCode();
}

bool valid = Validation.ProductCode().IsMatch("ABC-1234");
```

The regex generator emits an optimized implementation and can report invalid patterns during compilation.

Other common cases include strongly typed API clients, mappers, dependency-injection registration and interop wrappers.

---

## 10. Source Generator vs Alternatives

| Approach | Runs | Strength | Trade-off |
|---|---|---|---|
| Handwritten code | Development time | Simplest, fully controlled | Repetitive and can drift |
| Reflection | Runtime | Very flexible | Startup cost, runtime errors, trimming concerns |
| Expression trees | Runtime | Inspect/compose behavior | Runtime compile/translation cost |
| T4 templates | Before/during build | General text generation | Separate templating workflow |
| Source generator | Compilation | Typed, fast runtime, IDE integration | Roslyn complexity |
| IL weaving | After compilation | Can modify existing behavior | Harder tooling/debugging |

### Which one should I use?

```mermaid
flowchart TD
    A[Need generated or discovered behavior] --> B{Must inspect arbitrary types at runtime?}
    B -- Yes --> C[Reflection, then cache]
    B -- No --> D{Need to inspect a lambda at runtime?}
    D -- Yes --> E[Expression tree]
    D -- No --> F{Is code repetitive and derivable at compile time?}
    F -- Yes --> G[Incremental source generator]
    F -- No --> H[Write normal C#]
```

Use a generator when the output is fully determined from compile-time inputs.

- Runtime performance, startup, trimming or AOT matters.
- Enough repeated code exists to justify generator maintenance.

Do not write a generator merely to avoid ten clear lines of ordinary code.

---

## 11. Interview Questions

### Q1. What is a C# source generator?

> **Answer:** A Roslyn compiler plugin that examines a compilation and adds new C# source files during compilation. User code and generated code are then compiled together.

---

### Q2. Can a source generator modify existing code?

> **Answer:** No. It can only add source. It commonly adds members through `partial` types, but it cannot replace an existing method body or rewrite a source file.

---

### Q3. What is the difference between `ISourceGenerator` and `IIncrementalGenerator`?

> **Answer:** `ISourceGenerator` is the classic callback API. `IIncrementalGenerator` defines a cached pipeline and recomputes only affected steps. Use the incremental API for new generators.

---

### Q4. What is the difference between syntax and semantic analysis?

> **Answer:** Syntax describes the written code's shape. Semantic analysis resolves what names and operations mean, such as the exact symbol or overload. Use syntax for cheap filtering and semantic symbols for correctness.

---

### Q5. Why should incremental pipelines use small immutable models?

> **Answer:** Roslyn compares pipeline values to decide whether later stages must rerun. Small values with stable equality allow effective caching; passing large compiler objects through every stage often causes unnecessary regeneration.

---

### Q6. How does a consuming project reference a generator?

> **Answer:** As an analyzer, commonly with a project reference using `OutputItemType="Analyzer"` and `ReferenceOutputAssembly="false"`, or through a NuGet package that places the generator under its analyzer assets.

---

### Q7. How should a generator report invalid user input?

> **Answer:** Create a `DiagnosticDescriptor` with a stable ID and report a diagnostic at the relevant source location. Prefer a clear compiler error over emitting broken code.

---

### Q8. Why are source generators useful for Native AOT?

> **Answer:** They replace runtime reflection with statically visible code. The trimmer can see referenced members, and the runtime does not need unsupported dynamic-code generation.

---

Prev: [Expression Trees](04-Expression-Trees.md) · Up: [Advanced Features](README.md)

# Reflection, Late Binding and Attributes

## Table of Contents

1. [Reflection](#1-reflection)
2. [Late Binding](#2-late-binding)
3. [Attributes and Custom Attributes](#3-attributes-and-custom-attributes)
4. [Which One Should I Use?](#4-which-one-should-i-use)
5. [Interview Questions](#5-interview-questions)

## What Is This About?

Normally C# knows every type and member at compile time. Some infrastructure must work with types it has never seen: a serializer discovers properties, a test runner finds `[Fact]` methods, and a plugin loader creates classes from external assemblies. **Reflection** inspects type metadata at runtime, **late binding** chooses and invokes members at runtime, and **attributes** attach declarative metadata to code.

These tools power frameworks, serializers, dependency-injection containers, ORMs and test runners. They are flexible but slower and less safe than normal strongly typed code, so they belong mainly in infrastructure and startup paths.

| Concept | Purpose |
|---|---|
| Reflection | Inspect types, members and metadata at runtime |
| Late binding | Choose/create/invoke a type or member at runtime |
| Attribute | Metadata attached to an assembly, type or member |
| Custom attribute | Your own metadata class derived from `Attribute` |

> **Remember:** Reflection reads metadata, late binding acts on what was discovered, and attributes add metadata for reflection to discover.

---

## 1. Reflection

**Reflection** is the runtime API for examining assemblies, types, constructors, properties, methods, fields and attributes. The main entry point is `System.Type`.

The compiled assembly contains **metadata** describing its code. Reflection reads that metadata; it does not read the original `.cs` files.

### The problem

A normal serializer can access known properties directly:

```csharp
string text = $"{customer.Name},{customer.Email}";
```

But a reusable serializer cannot contain hard-coded code for every class in every application. Reflection lets it discover public properties:

```csharp
static void PrintProperties(object value)
{
    Type type = value.GetType();                       // runtime type of the object

    foreach (PropertyInfo property in type.GetProperties())
    {
        object? propertyValue = property.GetValue(value); // read an unknown property
        Console.WriteLine($"{property.Name} = {propertyValue}");
    }
}
```

### Real-life analogy

Reflection is like inspecting a product's **label and specification sheet**. You can learn its name, features and available controls without knowing the product beforehand.

### In C# / production terms

`System.Text.Json`, Entity Framework Core, dependency-injection containers and test frameworks inspect models, constructors and attributes. Modern versions often cache the result or use source generation afterward because repeated reflection is expensive.

### Getting a `Type`

```csharp
Type compileTime = typeof(Customer);             // known type, no object needed

var customer = new Customer();
Type runtime = customer.GetType();               // actual runtime type of an object

Type? byName = Type.GetType(
    "MyApp.Models.Customer, MyApp");              // name + assembly; can return null

Type generic = typeof(Dictionary<string, int>);  // a constructed generic type
Type definition = generic.GetGenericTypeDefinition(); // Dictionary<,>
```

### Reading type information

```csharp
Type type = typeof(Customer);

Console.WriteLine(type.Name);                    // Customer
Console.WriteLine(type.FullName);                // MyApp.Models.Customer
Console.WriteLine(type.Namespace);               // MyApp.Models
Console.WriteLine(type.Assembly.GetName().Name); // assembly containing the type
Console.WriteLine(type.IsClass);                 // true
Console.WriteLine(type.BaseType);                // base class

foreach (Type item in type.GetInterfaces())      // interfaces implemented by Customer
    Console.WriteLine(item.Name);
```

### Inspecting and using members

```csharp
Type type = typeof(Customer);
var customer = new Customer();

PropertyInfo? nameProperty = type.GetProperty(nameof(Customer.Name));
nameProperty!.SetValue(customer, "Asha");        // customer.Name = "Asha"
object? name = nameProperty.GetValue(customer);  // read customer.Name

MethodInfo? method = type.GetMethod(nameof(Customer.GetDisplayName));
object? result = method!.Invoke(customer, null); // customer.GetDisplayName()
```

`Invoke` wraps an exception from the target method in `TargetInvocationException`. The real exception is its `InnerException`.

### Binding flags

`BindingFlags` controls which members reflection returns:

```csharp
BindingFlags flags =
    BindingFlags.Instance |                       // instance members
    BindingFlags.NonPublic;                       // private/protected/internal members

MethodInfo[] hiddenMethods = typeof(Customer).GetMethods(flags);
```

| Flag | Includes |
|---|---|
| `Public` / `NonPublic` | Public or non-public members |
| `Instance` / `Static` | Instance or static members |
| `DeclaredOnly` | Members declared on this type, not inherited |
| `IgnoreCase` | Case-insensitive member-name matching |
| `FlattenHierarchy` | Inherited public/protected static members |

Usually combine one visibility flag and one scope flag.

### Generic types and methods

```csharp
Type listDefinition = typeof(List<>);              // open generic type
Type stringListType = listDefinition.MakeGenericType(typeof(string));

object stringList = Activator.CreateInstance(stringListType)!; // new List<string>()
stringListType.GetMethod("Add")!.Invoke(stringList, new object[] { "hello" });
```

### Reflection API explained

| API | What it does |
|---|---|
| `typeof(T)` | Gets metadata for a compile-time type |
| `obj.GetType()` | Gets an object's actual runtime type |
| `Type.GetType(name)` | Looks up a type by its assembly-qualified name |
| `Assembly.GetTypes()` | Gets all types defined in an assembly |
| `GetProperties()` / `GetProperty(name)` | Finds properties |
| `GetMethods()` / `GetMethod(name)` | Finds methods |
| `GetConstructors()` | Finds constructors |
| `GetFields()` / `GetEvents()` | Finds fields or events |
| `PropertyInfo.GetValue/SetValue` | Reads/writes a property |
| `MethodInfo.Invoke` | Calls a method |
| `Activator.CreateInstance` | Creates an object when its type is known only at runtime |
| `IsAssignableFrom(other)` | Tests whether an object of `other` can be assigned to this type |
| `MakeGenericType(types)` | Creates `List<string>` from `List<>`, for example |

### Performance and trimming

Reflection performs lookup and type checking at runtime. In hot code:

1. Discover a member once.
2. Cache its `PropertyInfo`, `MethodInfo` or compiled delegate.
3. Reuse the cached result.

```csharp
private static readonly PropertyInfo NameProperty =
    typeof(Customer).GetProperty(nameof(Customer.Name))!; // lookup once
```

Reflection can also conflict with Native AOT and assembly trimming because the linker cannot always see reflected members. Use source generators, `[DynamicallyAccessedMembers]`, or explicit preservation where appropriate.

### Where reflection is used in real projects

- Serializers, ORMs, model binders and dependency-injection containers.
- Plugin discovery, mapping libraries, test runners and admin/debug tools.

```csharp
// Find every concrete class implementing IPlugin in an assembly.
IEnumerable<Type> pluginTypes = assembly.GetTypes()
    .Where(type => typeof(IPlugin).IsAssignableFrom(type))
    .Where(type => type is { IsClass: true, IsAbstract: false });

foreach (Type pluginType in pluginTypes)
{
    var plugin = (IPlugin)Activator.CreateInstance(pluginType)!;
    plugin.Start();
}
```

---

## 2. Late Binding

**Binding** means connecting an operation such as `service.Run()` to the member that should execute.

- **Early binding:** compiler knows and checks the type/member.
- **Late binding:** member is selected at runtime through reflection, `dynamic`, COM or another runtime mechanism.

### Early vs late binding

```csharp
// Early binding: checked by the compiler, IntelliSense works, fast
IPlugin plugin = new EmailPlugin();
plugin.Start();

// Reflection-based late binding: names are strings and checked at runtime
object unknownPlugin = Activator.CreateInstance(pluginType)!;
pluginType.GetMethod("Start")!.Invoke(unknownPlugin, null);

// dynamic late binding: cleaner syntax, still checked only at runtime
dynamic dynamicPlugin = unknownPlugin;
dynamicPlugin.Start();
```

### How `dynamic` works

For a `dynamic` expression, the compiler records the requested operation but delays member selection. At runtime, the **Dynamic Language Runtime (DLR)** selects the member and caches the rule at the call site so later calls of the same shape are faster.

```text
dynamic value -> runtime binder inspects actual type
              -> finds matching member
              -> caches binding rule
              -> invokes member
```

```csharp
dynamic value = GetComObject();

try
{
    value.Save("report.xlsx");                  // checked at runtime
}
catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
{
    Console.WriteLine(ex.Message);              // member missing or wrong arguments
}
```

### Late-binding options

| Option | Strength | Risk / cost |
|---|---|---|
| Interface / base class | Fast, compile-time safe | Types must implement the contract |
| Reflection | Full metadata access | Verbose, runtime errors, slower |
| `dynamic` | Simple member-call syntax | No compile-time safety |
| Source generation | Fast generated typed code | Build-time complexity |

### Where late binding is used in real projects

- Loading third-party plugins selected by configuration.
- COM Office automation, dynamic language interop and legacy APIs.

Prefer an interface after discovery:

```csharp
Type type = assembly.GetType(config.PluginType, throwOnError: true)!;

if (!typeof(IPlugin).IsAssignableFrom(type))
    throw new InvalidOperationException($"{type.Name} must implement IPlugin");

var plugin = (IPlugin)Activator.CreateInstance(type)!; // late-bound creation
plugin.Start();                                        // early-bound use from here onward
```

---

## 3. Attributes and Custom Attributes

An **attribute** attaches declarative metadata to code. It describes a type or member; it does not execute by itself. Some other component must read it through reflection, compiler support or a source generator.

Examples include `[Obsolete]`, `[Serializable]`, `[HttpGet]`, `[Required]` and `[Fact]`.

### The problem

Without attributes, frameworks often need separate configuration that can drift away from the code:

```csharp
routes.Map("/orders/{id}", "OrderController", "Get"); // string configuration elsewhere
```

An attribute keeps the metadata beside the target:

```csharp
[HttpGet("/orders/{id}")]
public Order Get(int id) => service.Get(id);
```

### Real-life analogy

An attribute is a **label** attached to a package: fragile, priority or destination. The label does not move the package; the shipping system reads it and decides what to do.

### In C# / production terms

ASP.NET Core reads routing and authorization attributes, EF Core reads mapping attributes, test runners discover test attributes, and the compiler understands attributes such as `[Obsolete]` and `[Conditional]`.

### Applying built-in attributes

```csharp
[Obsolete("Use CalculateV2 instead.", error: false)] // compiler warns callers
public decimal Calculate() => 0m;

[Required]                                           // validation metadata
[StringLength(100)]
public string Name { get; set; } = "";
```

The `Attribute` suffix may be omitted: `[Required]` means `[RequiredAttribute]`.

### Creating a custom attribute

```csharp
[AttributeUsage(
    AttributeTargets.Class | AttributeTargets.Method, // valid targets
    AllowMultiple = true,                              // several on one target
    Inherited = true)]                                 // derived types inherit it
public sealed class AuditAttribute : Attribute
{
    public AuditAttribute(string action)               // positional, required argument
    {
        Action = action;
    }

    public string Action { get; }
    public bool IncludeArguments { get; init; }         // named, optional argument
}

[Audit("Create order", IncludeArguments = true)]
public void CreateOrder(Order order) { }
```

Attribute constructor arguments and named property values must be compile-time attribute-compatible values: primitive constants, strings, `Type`, enums, or one-dimensional arrays of those types.

### Reading attributes

```csharp
MethodInfo method = typeof(OrderService).GetMethod(nameof(OrderService.CreateOrder))!;

AuditAttribute? audit = method.GetCustomAttribute<AuditAttribute>();

if (audit is not null)
{
    Console.WriteLine(audit.Action);            // "Create order"
    Console.WriteLine(audit.IncludeArguments);  // true
}
```

If you only need to inspect metadata without constructing attribute objects, use `CustomAttributeData`.

### Attribute API explained

| API | What it does |
|---|---|
| `[AttributeName(...)]` | Applies an attribute |
| `AttributeTargets` | Flags specifying where it can be applied |
| `AttributeUsageAttribute` | Configures targets, repetition and inheritance |
| `GetCustomAttribute<T>()` | Gets one attribute instance or `null` |
| `GetCustomAttributes<T>()` | Gets all matching attributes |
| `IsDefined(member, type)` | Checks whether an attribute exists |
| `CustomAttributeData.GetCustomAttributes` | Reads attribute metadata without instantiating it |

### How framework processing works

```text
1. Developer writes [Audit("Create order")]
2. Compiler stores attribute metadata in the assembly
3. Application/framework scans methods at startup
4. It finds AuditAttribute and builds/caches a processing rule
5. Runtime behavior uses that cached rule
```

The attribute alone does nothing. This code adds simple behavior:

```csharp
static void InvokeWithAudit(object target, MethodInfo method, object?[] arguments)
{
    AuditAttribute? audit = method.GetCustomAttribute<AuditAttribute>();

    if (audit is not null)
        Console.WriteLine($"AUDIT: {audit.Action}");    // behavior implemented by our code

    method.Invoke(target, arguments);                  // call the marked method
}
```

### Where attributes are used in real projects

- ASP.NET Core routing, authorization, filters and validation.
- ORM mappings, serialization settings, test discovery and code analysis.

```csharp
[ApiController]
[Route("api/orders")]
public sealed class OrdersController : ControllerBase
{
    [HttpGet("{id:int}")]
    [Authorize(Policy = "CanReadOrders")]
    public ActionResult<Order> Get(int id) => Ok(service.Get(id));
}
```

---

## 4. Which One Should I Use?

```mermaid
flowchart TD
    A[Need behavior for types unknown at compile time?] --> B{Can they implement a shared interface?}
    B -- Yes --> C[Discover once, then use the interface]
    B -- No --> D{Need simple runtime member syntax?}
    D -- Yes --> E[dynamic]
    D -- No --> F[Reflection]
    G[Need to describe code declaratively?] --> H[Attribute]
    H --> I{Performance-critical or AOT?}
    I -- Yes --> J[Source generator / generated registration]
    I -- No --> K[Read and cache with reflection]
```

| Need | Prefer |
|---|---|
| Normal application logic | Interfaces, generics and direct calls |
| Inspect unknown types | Reflection |
| Invoke a name chosen at runtime | Reflection |
| COM/dynamic-language interop | `dynamic` |
| Attach declarative metadata | Attribute |
| Fast startup / Native AOT / trimming safety | Source generation |

---

## 5. Interview Questions

### Q1. What is reflection?

> **Answer:** The runtime API for reading assembly metadata and inspecting or using types, constructors, methods, properties, fields, events and attributes.

---

### Q2. What are the common ways to get a `Type`?

> **Answer:** `typeof(T)` for a compile-time type, `obj.GetType()` for an object's runtime type, and `Type.GetType(name)` for a type name.

---

### Q3. What is the difference between early and late binding?

> **Answer:** Early binding selects and verifies members at compile time. Late binding selects them at runtime using reflection, `dynamic`, COM or another runtime mechanism.

---

### Q4. What is the difference between reflection and `dynamic`?

> **Answer:** Reflection explicitly works with `Type`, `MethodInfo` and strings. `dynamic` uses normal-looking member syntax, while the runtime binder performs and caches lookup. Both move errors from compile time to runtime.

---

### Q5. Why is reflection slower than a direct call?

> **Answer:** It performs metadata lookup, access checks, argument validation, boxing and indirect invocation at runtime. Cache discovered metadata or compile a delegate when it is used repeatedly.

---

### Q6. What is `BindingFlags` used for?

> **Answer:** It controls which members reflection searches, such as public/non-public, instance/static and declared/inherited members.

---

### Q7. What is an attribute?

> **Answer:** Metadata stored in an assembly and attached to a code element. It does nothing alone; a compiler, framework, reflection code or source generator must read and act on it.

---

### Q8. How do you create a custom attribute?

> **Answer:** Derive a class from `Attribute`, usually make it sealed, optionally apply `[AttributeUsage]`, add constructor parameters for required values and writable properties for optional named values.

---

### Q9. What does `AllowMultiple` mean in `AttributeUsage`?

> **Answer:** It controls whether the same attribute type may be applied more than once to a single target.

---

### Q10. How does reflection affect trimming and Native AOT?

> **Answer:** A linker may remove members that appear unused because reflection hides their use. Prefer source generation or describe reflected requirements with annotations such as `[DynamicallyAccessedMembers]`.

---

### Q11. How should a plugin system use reflection safely?

> **Answer:** Use reflection once to discover and create plugins, verify that each implements a known interface, then use the interface for all normal calls. Validate assembly sources and isolate untrusted code.

---

Prev: [Extension Methods and Operator Overloading](02-Extension-Methods-and-Operator-Overloading.md) · Up: [Advanced Features](README.md) · Next: [Expression Trees](04-Expression-Trees.md)

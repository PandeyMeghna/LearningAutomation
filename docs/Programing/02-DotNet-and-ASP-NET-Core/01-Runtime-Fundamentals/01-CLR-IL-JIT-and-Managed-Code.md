# CLR, CTS, CLS, IL, JIT and Managed Code

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. CLR, CTS, CLS, IL and JIT](#1-clr-cts-cls-il-and-jit)
- [2. Managed vs Unmanaged Code](#2-managed-vs-unmanaged-code)
- [3. The Managed Code Execution Process](#3-the-managed-code-execution-process)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

You write C#, press F5, and the program runs on Windows, Linux or macOS on Intel or ARM chips. Something has to turn your C# into instructions that this machine's CPU understands, and it has to manage memory, check types and handle errors while the program runs. In .NET that job belongs to the **runtime**. Knowing how it works helps you explain startup time, performance, why C# and F# libraries work together, and what "managed code" means. These questions come up in almost every .NET interview.

This note covers:
- **CLR, CTS, CLS, IL, JIT**: the five building blocks of the .NET runtime and what each one does.
- **Managed vs unmanaged code**: what the runtime looks after for you, and what you have to look after yourself when you call native code.
- **The execution process**: the full journey from `.cs` file to machine code running on the CPU.

**Summary to remember:** C# compiles to **IL** (a CPU-neutral language). The **CLR** loads that IL and its **JIT** compiler turns it into machine code at runtime. **CTS** defines the types all .NET languages share, and **CLS** is the subset of rules that lets those languages use each other's libraries.

**Before you read this:** basic C# syntax ([01-CSharp/01-Basics](../../01-CSharp/01-Basics/README.md)). Garbage collection is covered in [01-CSharp/03-Types-and-Memory](../../01-CSharp/03-Types-and-Memory/README.md).

---

## 1. CLR, CTS, CLS, IL and JIT

### 🧭 In a Nutshell

| Term | Full name | One-line meaning |
|---|---|---|
| ⭐ **CLR** | Common Language Runtime | The engine that runs .NET programs: it loads code, compiles it, manages memory and handles exceptions. |
| ⭐ **IL** (also MSIL, CIL) | Intermediate Language | The CPU-neutral "bytecode" your C# compiles into. It is stored inside the `.dll`. |
| ⭐ **JIT** | Just-In-Time compiler | The part of the CLR that turns IL into real machine code the **first time** each method is called. |
| **CTS** | Common Type System | The rulebook of types every .NET language shares (`System.Int32`, classes, structs, interfaces...). |
| **CLS** | Common Language Specification | A **subset** of the CTS that every .NET language must support, so libraries work across languages. |

```mermaid
flowchart TD
    CTS["CTS: all types .NET understands"] --> CLS["CLS: the safe subset every language supports"]
    CS["C# code"] -->|"Roslyn compiler (csc)"| IL["IL inside a .dll"]
    FS["F# / VB code"] -->|"their compilers"| IL
    IL --> CLR["CLR loads the IL"]
    CLR --> JIT["JIT compiles IL to machine code"]
    JIT --> CPU["CPU runs it"]
```

### 🎯 Why Do We Need It?

This design gives you three things:

1. **Write once, run on many platforms.** The same `.dll` runs on Windows x64, Linux ARM64 and macOS, because IL is translated to the right machine code on the machine itself.
2. **Many languages, one platform.** C#, F# and VB.NET all compile to IL and share the CTS, so a library written in F# can be called from C# with no glue code.
3. **Safety services for free.** Because the CLR runs your code, it can manage memory (garbage collection), check types and array bounds, and turn bad memory access into a clean exception instead of a crash.

Without a runtime, you would compile a separate binary for every OS and CPU, manage memory by hand, and need special wrappers to call code written in another language.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a touring play.**
- **IL** is the **script**, written in one neutral language.
- The **JIT** is a **local translator** in each city who translates each scene into the local language just before it is performed. Scenes that are never performed are never translated.
- The **CLR** is the **theatre manager**: it seats the audience (loads code), cleans up after the show (garbage collection) and stops the show safely if something goes wrong (exceptions).
- The **CTS** is the **dictionary of words** every translator agrees on, and the **CLS** is the **basic vocabulary** every actor must know.

**Real project view:** a team builds one ASP.NET Core API and ships the **same build output** to a Windows dev laptop, a Linux Docker container and an ARM-based cloud VM. The JIT on each machine produces code tuned for that CPU (it can use AVX2 instructions on newer Intel chips, for example).

What goes wrong if you ignore how it works:
- **Slow first request (cold start):** every method must be JIT-compiled the first time it runs, so the first request after a deploy is slower. Serverless functions feel this most. Fixes: ReadyToRun, tiered compilation, or [Native AOT](05-Native-AOT.md).
- **Library not usable from VB.NET:** a public C# API that uses only non-CLS types (for example `uint` parameters) can't be called from every language. Mark the assembly `[CLSCompliant(true)]` so the compiler warns you.

### 💻 Code Examples

**Simplest example: C# and the IL it compiles to.**

```csharp
public static int Add(int a, int b) => a + b;

Console.WriteLine(Add(2, 3));
// Output: 5
```

The compiler turns `Add` into IL like this (you can see it with ILSpy or sharplab.io):

```text
.method public static int32 Add(int32 a, int32 b)
{
    ldarg.0      // push a onto the stack
    ldarg.1      // push b onto the stack
    add          // pop both, push a + b
    ret          // return the top of the stack
}
```

IL is a **stack-based** language: values are pushed onto a stack and instructions pop them off. Notice that `int` became `int32`, which is the **CTS** name (`System.Int32`).

**CTS in action: C# keywords are just aliases for CTS types.**

```csharp
int a = 5;
System.Int32 b = 5;                     // exactly the same type
Console.WriteLine(a.GetType());         // Output: System.Int32
Console.WriteLine(typeof(string));      // Output: System.String
Console.WriteLine(a.GetType() == b.GetType());  // Output: True
```

**CLS compliance: let the compiler check that a public API works for all languages.**

```csharp
using System;

[assembly: CLSCompliant(true)]

public class Calculator
{
    public int Add(int a, int b) => a + b;     // OK: int is CLS-compliant

    public uint AddUnsigned(uint a, uint b)    // warning CS3001/CS3002:
        => a + b;                              // uint is not CLS-compliant

    [CLSCompliant(false)]                      // say "I know" to hide the warning
    public ulong Big(ulong x) => x;
}
```

**Seeing the JIT at work: first call vs later calls.**

```csharp
using System.Diagnostics;

static double Work() { double s = 0; for (int i = 0; i < 1000; i++) s += Math.Sqrt(i); return s; }

var sw = Stopwatch.StartNew();
Work();                                         // 1st call: JIT compiles Work, then runs it
Console.WriteLine($"First call:  {sw.Elapsed.TotalMilliseconds:F3} ms");

sw.Restart();
Work();                                         // 2nd call: machine code already exists
Console.WriteLine($"Second call: {sw.Elapsed.TotalMilliseconds:F3} ms");
// Output (numbers vary):
// First call:  0.450 ms
// Second call: 0.004 ms
```

Step by step:
1. The CLR finds `Work` has no machine code yet. Its entry points to a small **stub** (a placeholder that calls the JIT).
2. The JIT compiles `Work`'s IL to machine code and stores it in memory.
3. The stub is replaced, so the call goes straight to the machine code from now on.
4. The second call skips steps 1–3, which is why it is much faster.

### 📋 Methods Explained

You don't call the CLR directly, but these runtime APIs and settings let you look at or control it:

| API / setting | What it does (plain words) |
|---|---|
| `RuntimeInformation.FrameworkDescription` | Tells you which runtime is running, e.g. ".NET 9.0.0". |
| `RuntimeInformation.ProcessArchitecture` | Tells you the CPU type the process runs on (X64, Arm64...). |
| `Environment.Version` | The CLR version number. |
| `RuntimeHelpers.PrepareMethod(handle)` | Forces the JIT to compile a method **now** instead of on its first call. |
| `[MethodImpl(MethodImplOptions.AggressiveInlining)]` | Asks the JIT to copy a small method's body into its callers to save the call cost. |
| `<TieredCompilation>` (csproj) | Turns tiered JIT on or off (see the table below). |
| `<PublishReadyToRun>` (csproj) | Pre-compiles IL to machine code at publish time to cut startup JIT work. |

```csharp
using System.Runtime.InteropServices;

Console.WriteLine(RuntimeInformation.FrameworkDescription);   // Output: .NET 9.0.0
Console.WriteLine(RuntimeInformation.ProcessArchitecture);    // Output: X64
Console.WriteLine(RuntimeInformation.OSDescription);          // Output: Microsoft Windows 10.0.26100
```

**Tiered compilation ⭐** (on by default since .NET Core 3.0): the JIT compiles in two passes so startup is fast **and** hot code is fast.

| Tier | When | What the JIT does |
|---|---|---|
| Tier 0 | First call | Compiles **quickly** with few optimizations, so the app starts fast. |
| Tier 1 | After a method is called ~30 times | Recompiles it **fully optimized** in the background and swaps it in. |
| Dynamic PGO (.NET 8+ default) | During tier 0 | Records which branches and types are really used, so tier 1 optimizes for real traffic. |

### 🏢 Where It's Used in Real Projects

**1. Logging which runtime a service runs on.** At startup, many production services log the runtime and CPU so support teams can spot "this pod is still on .NET 6".

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Logger.LogInformation("Starting on {Runtime} ({Arch})",
    System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription,
    System.Runtime.InteropServices.RuntimeInformation.ProcessArchitecture);
// Output (log): Starting on .NET 9.0.0 (X64)

app.Run();
```

**2. Cutting cold-start time for an Azure Function or container.** The team publishes with ReadyToRun so less JIT work happens on the first request.

```xml
<PropertyGroup>
  <PublishReadyToRun>true</PublishReadyToRun>
  <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
</PropertyGroup>
```

### 🤔 Which One Should I Use?

How should IL become machine code?

| Option | When compiled | Startup | Peak speed | Use it when |
|---|---|---|---|---|
| ⭐ **JIT (default)** | At runtime, per method | Slower first calls | Best (can tune for the real CPU and real traffic) | Normal web apps and services |
| **ReadyToRun (R2R)** | At publish, JIT still available | Faster | Good, JIT can still re-optimize | Large apps or containers that want faster startup without limits |
| **Native AOT** | At publish, no JIT at all | Fastest, smallest memory | Good, but no runtime re-optimization | Serverless, CLI tools, microservices with tight startup or memory budgets |

### 🔑 Key Takeaway

C# → **IL** (in the .dll) → **CLR** loads it → **JIT** makes machine code on first call. **CTS** = every type .NET knows; **CLS** = the subset every language must support.

**Memory hook:** "**I**L is the **I**nstruction script, the **J**IT is **J**ust-in-time translation, the **CLR** is the **C**ontrol **R**oom."

---

## 2. Managed vs Unmanaged Code

### 🧭 In a Nutshell

- **Managed code** ⭐ is code whose execution is **managed by the CLR**: memory is freed by the garbage collector, types are checked, and errors become exceptions. All normal C# is managed code.
- **Unmanaged code** runs **directly on the operating system**, outside the CLR. Examples: C/C++ DLLs, Windows APIs (`kernel32.dll`), COM components. You (or that code) are responsible for its memory.

.NET can call unmanaged code through **interop** (interoperability):
- **P/Invoke** (Platform Invoke): call a function in a native DLL.
- **COM Interop**: use old COM components (for example Office automation).

### 🎯 Why Do We Need It?

Managed code gives you **safety and productivity**: no manual `free()`, no dangling pointers, no buffer overflows in normal code. Unmanaged interop gives you **reach**: you can still use the OS, hardware drivers, and decades of existing C/C++ libraries that were never rewritten in .NET.

Without the managed/unmanaged split you would have to choose between "safe but cut off from native libraries" and "full access but every memory bug is a crash or a security hole". .NET lets you stay safe by default and step outside only where you need to.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hotel vs your own apartment.**
- **Managed code** is living in a **hotel**: housekeeping (GC) cleans your room, security (type checks) stops strangers, and if a pipe breaks the staff deal with it (exceptions).
- **Unmanaged code** is your **own apartment**: total freedom, but you take out the trash yourself. Forget to, and it piles up (memory leak).
- **P/Invoke** is **visiting a neighbour's apartment** from the hotel: allowed, but the hotel staff can't clean up there.

**Real project view:** a manufacturing app reads data from a barcode scanner whose vendor only ships a C++ DLL. The team writes a small managed wrapper class that uses P/Invoke and implements `IDisposable` to release the native handle.

What goes wrong if done carelessly:
- **Memory leak:** native memory or handles are not tracked by the GC. If nobody calls the release function, the process slowly grows until it crashes.
- **Hard crash:** a wrong P/Invoke signature (for example a 32-bit `int` where native code expects a 64-bit pointer) corrupts memory and kills the process with no .NET exception to catch.

### 💻 Code Examples

**Simplest example: managed code, the GC cleans up.**

```csharp
for (int i = 0; i < 1_000_000; i++)
{
    var list = new List<int> { i };   // allocated on the managed heap
}                                     // no free() needed: the GC reclaims unused lists
Console.WriteLine("Done");
// Output: Done
```

**Calling unmanaged code with P/Invoke** (Windows example):

```csharp
using System.Runtime.InteropServices;

partial class Native
{
    // LibraryImport (.NET 7+) generates the marshalling code at compile time.
    [LibraryImport("kernel32.dll")]
    internal static partial uint GetCurrentProcessId();
}

Console.WriteLine($"PID: {Native.GetCurrentProcessId()}");
// Output: PID: 12345
```

Step by step:
1. `[LibraryImport("kernel32.dll")]` tells .NET the function lives in a native DLL.
2. At compile time a source generator writes the **marshalling** code (code that converts .NET values into the shape native code expects, and back).
3. At runtime the CLR loads `kernel32.dll`, finds `GetCurrentProcessId`, and calls it.
4. The native result (`uint`) is converted back to a .NET `uint`.

> Older code uses `[DllImport]` with `extern`. It still works; `LibraryImport` is the modern, AOT-friendly version.

**Wrapping an unmanaged resource safely with `SafeHandle` and `IDisposable`:**

```csharp
using Microsoft.Win32.SafeHandles;

// FileStream holds a native OS file handle inside a SafeFileHandle.
using (var fs = new FileStream("log.txt", FileMode.Create))
{
    fs.WriteByte(65);
}   // Dispose() closes the native handle right now, not "whenever the GC runs"

Console.WriteLine(File.ReadAllText("log.txt"));
// Output: A
```

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `[LibraryImport("x.dll")]` | Declares a native function you want to call (modern P/Invoke). |
| `[DllImport("x.dll")]` | The older way to declare a native function. |
| `Marshal.AllocHGlobal(size)` | Grabs a block of **unmanaged** memory. The GC will never free it. |
| `Marshal.FreeHGlobal(ptr)` | Gives that unmanaged memory back. You **must** call this. |
| `Marshal.GetLastPInvokeError()` | Reads the native error code after a failed native call. |
| `SafeHandle` | A managed wrapper around a native handle that releases it reliably, even if you forget `Dispose`. |
| `IDisposable.Dispose()` | Your "clean up now" method; call it with `using`. |

**State trace for manual unmanaged memory:**

```csharp
IntPtr p = Marshal.AllocHGlobal(4);   // 1. 4 bytes reserved outside the GC heap
Marshal.WriteInt32(p, 42);            // 2. write the value 42 there
int v = Marshal.ReadInt32(p);         // 3. read it back: v = 42
Marshal.FreeHGlobal(p);               // 4. release it; p now points to freed memory
Console.WriteLine(v);                 // Output: 42
```

### 🏢 Where It's Used in Real Projects

**1. Calling a vendor's native SDK** (scanners, printers, PLCs in factories):

```csharp
partial class ScannerSdk
{
    [LibraryImport("scanner.dll", StringMarshalling = StringMarshalling.Utf8)]
    internal static partial int Scan_Open(string port);

    [LibraryImport("scanner.dll")]
    internal static partial void Scan_Close(int handle);
}

public sealed class Scanner : IDisposable
{
    private readonly int _handle = ScannerSdk.Scan_Open("COM3");
    public void Dispose() => ScannerSdk.Scan_Close(_handle);   // always release native resources
}
```

**2. Everyday managed wrappers you already use:** `FileStream`, `SqlConnection`, `Socket` and `HttpClient` all wrap OS (unmanaged) handles. That is why they implement `IDisposable` and why you put them in `using` blocks.

### 🤔 Which One Should I Use?

| Situation | Use |
|---|---|
| Normal business logic, APIs, data access | ✅ Managed code only |
| Need an OS function .NET doesn't expose | P/Invoke (`LibraryImport`) |
| Old COM component (Office, legacy ActiveX) | COM Interop |
| Hot loop where bounds checks really hurt (measured!) | `Span<T>` first; `unsafe` pointers only as a last resort |

### 🔑 Key Takeaway

Managed = the CLR looks after memory, types and errors. Unmanaged = you look after them. When you cross the line, wrap the native resource in `IDisposable` / `SafeHandle`.

**Rule of thumb:** "If the GC can't see it, `Dispose` must free it."

---

## 3. The Managed Code Execution Process

### 🧭 In a Nutshell

The **managed code execution process** is the journey your code takes from source file to running machine code. It has two halves: **compile time** (on your machine) and **runtime** (on the machine that runs the app).

```mermaid
flowchart TD
    A["1. Write C# (.cs files)"] --> B["2. Roslyn compiles to IL + metadata"]
    B --> C["3. Packed into an assembly (.dll)"]
    C --> D["4. dotnet MyApp.dll starts the host"]
    D --> E["5. CLR loads the assembly"]
    E --> F["6. Verify IL and resolve types"]
    F --> G["7. JIT compiles each method on first call"]
    G --> H["8. CPU runs the machine code"]
    H --> I["9. CLR services while running: GC, exceptions, security, threads"]
```

### 🎯 Why Do We Need It?

Knowing the steps lets you **reason about real problems**: why the first request is slow (step 7), why a missing DLL error appears only at runtime (step 5), why the GC pauses your app (step 9), and where tools like ReadyToRun and Native AOT change the flow. In interviews, "explain the managed execution process" is a classic question, and a clear step list is exactly what the interviewer wants.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: flat-pack furniture.**
1. The designer draws the plan (you write C#).
2. The factory turns it into a **flat-pack kit with instructions** (IL + metadata in a .dll).
3. The kit is shipped anywhere (deploy).
4. At home, someone **assembles each piece only when needed** (JIT on first call).
5. The building manager (CLR) keeps the place tidy (GC) and deals with accidents (exceptions).

**Real project view:** in a Kubernetes deployment, steps 1–3 happen in the CI pipeline (`dotnet publish`), and steps 4–9 happen inside every pod at startup. A "could not load file or assembly" error means step 5 failed: a dependency was not copied into the publish folder.

### 💻 Code Examples

**Simplest example: the commands behind each step.**

```powershell
dotnet new console -n Hello    # step 1: source files
dotnet build                   # steps 2-3: IL + metadata in bin/Debug/net9.0/Hello.dll
dotnet bin/Debug/net9.0/Hello.dll   # steps 4-9: host starts CLR, JIT, run
# Output: Hello, World!
```

**Looking at metadata (step 2) from code with reflection:**

```csharp
using System.Reflection;

var asm = Assembly.GetExecutingAssembly();
Console.WriteLine(asm.GetName().Name);           // Output: Hello
foreach (var t in asm.GetTypes())
    Console.WriteLine($"Type found in metadata: {t.Name}");
// Output: Type found in metadata: Program
```

**Metadata** is a table inside the assembly describing every type, method and reference. The CLR uses it to load types, and reflection reads the same tables.

**Step by step, what happens when `dotnet Hello.dll` runs:**

| Step | What happens | If it fails |
|---|---|---|
| Host starts | `dotnet.exe` (the **host**) reads `Hello.runtimeconfig.json` to pick the runtime version | "You must install .NET to run this application" |
| CLR loads | The runtime (`coreclr`) starts and loads `Hello.dll` and its dependencies | `FileNotFoundException: Could not load file or assembly` |
| Type loading | The CLR reads metadata and builds in-memory type information | `TypeLoadException` |
| JIT | `Main` is compiled to machine code, then each method it calls on first use | (rare) `InvalidProgramException` |
| Run + services | Code runs; GC frees memory; exceptions unwind the stack | `OutOfMemoryException`, unhandled exception |

### 📋 Methods Explained

| Tool / file | What it does (plain words) |
|---|---|
| `dotnet build` | Compiles C# to IL and writes the assembly to `bin/`. |
| `dotnet publish` | Builds and copies everything needed to run into one folder for deployment. |
| `dotnet MyApp.dll` | Starts the host, which starts the CLR and runs your app. |
| `MyApp.runtimeconfig.json` | Tells the host which .NET runtime version to use. |
| `MyApp.deps.json` | Lists the dependencies the CLR should load and where to find them. |
| ILSpy / ildasm | Shows the IL and metadata inside a .dll. |

### 🏢 Where It's Used in Real Projects

**1. Debugging "works on my machine" deploy errors.** A service crashes in production with `Could not load file or assembly 'Newtonsoft.Json'`. Knowing step 5 tells you to check the publish folder and `deps.json`, not the code.

```powershell
dotnet publish -c Release -o ./out
Get-ChildItem ./out -Filter Newtonsoft*.dll   # is the dependency actually there?
```

**2. Choosing a Docker base image.** A framework-dependent app needs the runtime installed (`mcr.microsoft.com/dotnet/aspnet`), because the host must find a CLR in step 4. A self-contained or AOT app can use a smaller base image.

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0
COPY out/ /app
ENTRYPOINT ["dotnet", "/app/MyApi.dll"]
```

### 🔑 Key Takeaway

Compile time: **C# → IL + metadata → .dll**. Runtime: **host → CLR → load → JIT → run, with GC and exception handling around it**.

**Memory hook:** "**W**rite, **C**ompile, **L**oad, **J**IT, **R**un" → "**W**e **C**an **L**earn **J**IT **R**eally."

---

## Common Mistakes and Gotchas

### CLR, CTS, CLS, IL and JIT

- Thinking C# compiles straight to machine code. It compiles to **IL**; machine code is made later by the JIT (or by AOT at publish time).
- Thinking the JIT compiles the whole app at startup. It compiles **one method at a time, on its first call**.
- Confusing CTS and CLS: CTS is **all** types, CLS is the **subset** for cross-language use.
- Benchmarking the first call only. It includes JIT time. Use BenchmarkDotNet, which warms up first.

```csharp
// ❌ Measures JIT + run together
var sw = Stopwatch.StartNew(); Work(); Console.WriteLine(sw.Elapsed);

// ✅ Use BenchmarkDotNet: it warms up, runs many times, and reports stats
[Benchmark] public double Work() => Calc();
```

### Managed vs Unmanaged Code

- Assuming the GC frees native memory or handles. It doesn't: free them with `Dispose`, `SafeHandle` or `Marshal.FreeHGlobal`.
- Forgetting `using` on `FileStream`, `SqlConnection` and similar. The handle stays open until a finalizer runs, which may be much later.

```csharp
// ❌ Handle stays open until the GC finalizes the object
var conn = new SqlConnection(cs); conn.Open(); /* ... */

// ✅ Released as soon as the block ends
using var conn2 = new SqlConnection(cs); conn2.Open();
```

- Writing P/Invoke signatures by guesswork. Wrong sizes corrupt memory. Copy them from official headers or pinvoke.net and test.

### The Managed Code Execution Process

- Copying only your own `.dll` to the server. The app also needs its dependencies, `deps.json`, `runtimeconfig.json` and the right runtime. Use `dotnet publish`.
- Reading "Could not load file or assembly" as a code bug. It is a **deployment** problem (step 5).
- Expecting the same startup speed everywhere. Cold start includes host start, assembly loading and JIT.

---

## Try It Yourself

1. **(Easy)** Write a console app that prints the runtime description, the CPU architecture and whether the process is 64-bit.
2. **(Easy)** Write `public static int Square(int x) => x * x;`, then open your build output in ILSpy or paste the code into sharplab.io and find the IL instruction that does the multiplication.
3. **(Medium)** Add `[assembly: CLSCompliant(true)]` to a class library with one method that takes a `uint`. Build it, read the warning, then fix it two ways: change the type to `long`, or mark the method `[CLSCompliant(false)]`.

### Answers

1.
```csharp
using System.Runtime.InteropServices;

Console.WriteLine(RuntimeInformation.FrameworkDescription);   // Output: .NET 9.0.0
Console.WriteLine(RuntimeInformation.ProcessArchitecture);    // Output: X64
Console.WriteLine(Environment.Is64BitProcess);                // Output: True
```

2. The IL is `ldarg.0`, `ldarg.0`, `mul`, `ret`. The instruction **`mul`** pops two values and pushes their product.

3.
```csharp
[assembly: CLSCompliant(true)]

public class MathLib
{
    // public uint Twice(uint x) => x * 2;     // warning CS3001: Argument type 'uint' is not CLS-compliant

    public long Twice(long x) => x * 2;       // fix 1: use a CLS-compliant type

    [CLSCompliant(false)]                     // fix 2: tell the compiler it's intentional
    public uint TwiceU(uint x) => x * 2;
}
```

---

## Interview Questions

### Q1. What is the CLR and what does it do? ⭐

> **Answer:** The **Common Language Runtime** is the execution engine of .NET. It loads assemblies, JIT-compiles IL to machine code, manages memory with the garbage collector, enforces type safety, handles exceptions, and manages threads.

| CLR service | Plain meaning |
|---|---|
| JIT compilation | Turns IL into machine code |
| Garbage collection | Frees unused objects |
| Type safety | Stops invalid casts and memory access |
| Exception handling | Turns errors into catchable exceptions |
| Thread management | Runs code on threads and the thread pool |

---

### Q2. What is IL (MSIL / CIL) and why does .NET use it? ⭐

> **Answer:** IL is a CPU-independent, stack-based instruction set that all .NET compilers produce. Because the final machine code is made on the target machine, one build runs on any OS and CPU that has a .NET runtime, and all .NET languages meet at the same format.

---

### Q3. What is the JIT compiler and when does it run? ⭐

> **Answer:** The Just-In-Time compiler is part of the CLR. It compiles a method's IL to native machine code **the first time that method is called**, then caches it for the life of the process. Later calls run the cached machine code directly.

---

### Q4. What is tiered compilation?

> **Answer:** The JIT first compiles methods quickly with little optimization (**tier 0**) for fast startup. Methods called often are recompiled with full optimizations (**tier 1**) in the background. Since .NET 8, **Dynamic PGO** uses data recorded in tier 0 to make tier 1 even faster.

---

### Q5. What is the difference between CTS and CLS? ⭐

> **Answer:** **CTS** (Common Type System) defines **every** type and rule the runtime supports. **CLS** (Common Language Specification) is a **subset** of the CTS that every .NET language must support. Follow the CLS in public APIs and any .NET language can use your library.

| | CTS | CLS |
|---|---|---|
| Scope | All types .NET supports | Minimum shared subset |
| Example | `uint`, `ulong` exist | `uint` is **not** CLS-compliant |
| Purpose | Type rules for the runtime | Cross-language compatibility |

---

### Q6. What is managed code vs unmanaged code? ⭐

> **Answer:** **Managed code** runs under the CLR, which handles memory, type checks and exceptions. **Unmanaged code** (C/C++ DLLs, Win32 APIs, COM) runs directly on the OS, and its memory must be managed manually. .NET calls unmanaged code through **P/Invoke** and **COM Interop**.

---

### Q7. Explain the managed code execution process. ⭐

> **Answer:**
> 1. Source code is compiled by a language compiler (Roslyn for C#) into **IL + metadata**.
> 2. IL and metadata are stored in an **assembly** (.dll/.exe).
> 3. At startup the **host** picks the runtime and starts the **CLR**.
> 4. The CLR **loads** the assembly and its dependencies and reads the metadata.
> 5. The **JIT** compiles each method to machine code on its first call.
> 6. The CPU **runs** the code while the CLR provides GC, exception handling and security.

---

### Q8. How do you call a function in a native C/C++ DLL from C#?

> **Answer:** Use **P/Invoke**: declare the function with `[LibraryImport]` (.NET 7+) or `[DllImport]`, matching the native signature, then call it like a normal static method. Wrap any native handles in `SafeHandle` or `IDisposable`.

```csharp
[LibraryImport("user32.dll", StringMarshalling = StringMarshalling.Utf16)]
internal static partial int MessageBoxW(IntPtr hWnd, string text, string caption, uint type);
```

---

### Q9. Does the garbage collector free unmanaged resources?

> **Answer:** **No.** The GC only knows about managed heap memory. File handles, sockets, database connections and memory from `Marshal.AllocHGlobal` must be released explicitly, usually with `Dispose()` (via `using`) or a `SafeHandle`. A finalizer is only a safety net.

---

### Q10. What is metadata in an assembly?

> **Answer:** Tables stored next to the IL that describe every type, method, field, attribute and referenced assembly. The CLR uses them to load types and check calls, and **reflection** reads them at runtime. Metadata is why a .NET DLL is "self-describing" and doesn't need header files.

---

### Q11. What is the difference between JIT, ReadyToRun and Native AOT?

> **Answer:**

| | JIT | ReadyToRun | Native AOT |
|---|---|---|---|
| Compiled to machine code | At runtime | At publish (JIT still there) | At publish (no JIT) |
| Startup | Slowest | Faster | Fastest |
| Reflection / dynamic code | Full | Full | Limited |
| Output | IL .dll | Bigger .dll with native code | One native executable |

See [Native AOT](05-Native-AOT.md) for details.

---

### Q12. Why is the first request to an ASP.NET Core app slower than the rest?

> **Answer:** On the first request, many methods run for the first time and must be **JIT-compiled**. Caches are also empty and connection pools are cold. Later requests reuse the compiled code. Fixes: warm-up requests, ReadyToRun, tiered PGO, or Native AOT.

---

Next: [Assemblies: DLL vs EXE and the GAC](02-Assemblies-DLL-EXE-and-GAC.md)

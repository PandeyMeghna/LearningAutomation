# Benchmarking with BenchmarkDotNet

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Why Stopwatch Is Not Enough](#1-why-stopwatch-is-not-enough)
- [2. Setting Up BenchmarkDotNet](#2-setting-up-benchmarkdotnet)
- [3. Writing Benchmarks](#3-writing-benchmarks)
- [4. Reading the Results](#4-reading-the-results)
- [5. Running and Comparing Benchmarks](#5-running-and-comparing-benchmarks)
- [6. Benchmarking Pitfalls](#6-benchmarking-pitfalls)
- [Where It's Used in Real Projects](#where-its-used-in-real-projects)
- [Which One Should I Use?](#which-one-should-i-use)
- [Common Mistakes](#common-mistakes)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

"Is `StringBuilder` really faster here?", "Does this LINQ query allocate?", "Did my change make this method slower?" - performance questions need **numbers**, and getting trustworthy numbers for small pieces of code is surprisingly hard. The first call of a method includes JIT compilation (turning IL into machine code), the runtime re-optimizes hot code later, the garbage collector can kick in at random moments, and the compiler may delete code whose result you never use. **BenchmarkDotNet** is the standard .NET library that handles all of this for you: it warms up, runs many iterations, removes noise, measures memory allocations and prints a clear statistical table. The .NET team itself uses it. This note covers why `Stopwatch` isn't enough, how to set up a benchmark project, the key attributes, how to read the results table, how to compare runtimes, and the pitfalls that produce misleading numbers.

> **Remember:** Benchmark in **Release**, in a **separate console project**, with **`[MemoryDiagnoser]`** and a **`Baseline`**. Always **return** the result of the code you measure.

**Before you read this:** [Performance Tips: Allocations, StringBuilder and LINQ Cost](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md); basics of attributes ([Reflection, Late Binding and Attributes](../06-Advanced-Features/03-Reflection-Late-Binding-and-Attributes.md)).

---

## 1. Why Stopwatch Is Not Enough

### 🧭 In a Nutshell

A **micro-benchmark** measures a small piece of code (nanoseconds to microseconds). Timing it once with `Stopwatch` gives numbers distorted by JIT compilation, tiered compilation, CPU frequency changes, GC pauses and other processes.

### 🎯 Why Do We Need It?

A proper benchmarking tool gives you **repeatable, statistically valid** numbers, so decisions are based on facts. A naive `Stopwatch` test can show the "slow" version as faster simply because it ran second (after warm-up), leading you to "optimize" code into a slower form.

### 🌍 Real-Life Analogy and Real Project View

- **Analogy:** Timing a runner on one sprint, right after they woke up, on a windy day. A proper race uses warm-ups, several heats and the same conditions for everyone.
- **Real project:** A PR claims "30% faster" based on a `Stopwatch` loop in a Debug build. In Release, the JIT optimizes both versions differently and the "improvement" disappears - but the code is now harder to read. A BenchmarkDotNet result in the PR description settles it.

### 💻 Code: Simple First, Then Full

```csharp
using System.Diagnostics;

// ❌ Naive timing: first run includes JIT, single sample, no memory info
var sw = Stopwatch.StartNew();
string s = "";
for (int i = 0; i < 1000; i++) s += i;
sw.Stop();
Console.WriteLine(sw.Elapsed.TotalMicroseconds);   // a different number every run
```

| Problem with `Stopwatch` loops | What BenchmarkDotNet does |
|---|---|
| First call includes JIT compilation | Warm-up iterations before measuring |
| Tiered JIT re-optimizes hot code later | Runs enough iterations to reach steady state |
| One noisy sample | Many iterations + statistics (mean, error, std dev, outliers) |
| Unused results removed by the JIT | Consumes return values to prevent dead-code elimination |
| No memory information | `[MemoryDiagnoser]` reports allocations and GC counts |
| Debug builds measured by mistake | Refuses non-optimized builds |
| Only one runtime | Compares .NET 8 vs 9, x64 vs ARM, etc. |

### 🔑 Key Takeaway

`Stopwatch` is fine for "does this take 2 ms or 2 seconds?". For comparing code versions, use BenchmarkDotNet.

---

## 2. Setting Up BenchmarkDotNet

### 🧭 In a Nutshell

Create a **separate console project**, add the `BenchmarkDotNet` NuGet package, write a class with `[Benchmark]` methods and run it in Release mode.

### 🎯 Why Do We Need It?

A dedicated project keeps benchmark code out of your production app and lets you reference the library you want to measure.

### 💻 Code: Simple First, Then Full

**Simple** - commands:

```bash
dotnet new console -n MyApp.Benchmarks
cd MyApp.Benchmarks
dotnet add package BenchmarkDotNet
dotnet add reference ../MyApp.Core/MyApp.Core.csproj   # code you want to measure
dotnet run -c Release                                   # ALWAYS Release
```

**Full** - recommended structure:

```
src/
  MyApp.Core/                 ← production code
tests/
  MyApp.Tests/                ← unit tests
benchmarks/
  MyApp.Benchmarks/           ← console app, references MyApp.Core
    Program.cs                ← BenchmarkSwitcher entry point
    StringBenchmarks.cs
    JsonBenchmarks.cs
  BenchmarkDotNet.Artifacts/  ← generated reports (add to .gitignore)
```

```csharp
// Program.cs
using BenchmarkDotNet.Running;

BenchmarkSwitcher.FromAssembly(typeof(Program).Assembly).Run(args);
```

### 🔑 Key Takeaway

**Separate project + Release build.** BenchmarkDotNet builds and runs each benchmark in its own process for isolation.

---

## 3. Writing Benchmarks

### 🧭 In a Nutshell

A benchmark is a **public class** with **public methods** marked `[Benchmark]`. Attributes control setup, parameters, memory measurement and which method is the baseline for comparison.

### 🎯 Why Do We Need It?

The attributes make it easy to compare several implementations fairly: same input, same setup, multiple input sizes, side by side.

### 💻 Code: Simple First, Then Full

**Simple:**

```csharp
using System.Text;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<ConcatBenchmarks>();

[MemoryDiagnoser]                                // also measure allocations
public class ConcatBenchmarks
{
    [Benchmark(Baseline = true)]
    public string PlusEquals()
    {
        string s = "";
        for (int i = 0; i < 100; i++) s += i;
        return s;                                // return the result!
    }

    [Benchmark]
    public string Builder()
    {
        var sb = new StringBuilder();
        for (int i = 0; i < 100; i++) sb.Append(i);
        return sb.ToString();
    }
}
```

**Full** - parameters, setup and several implementations:

```csharp
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
[RankColumn]                                     // adds a 1, 2, 3... rank column
public class LookupBenchmarks
{
    private List<int> _list = null!;
    private HashSet<int> _set = null!;
    private int _target;

    [Params(10, 1_000, 100_000)]                 // run every benchmark for each size
    public int Size { get; set; }

    [GlobalSetup]                                // runs once per parameter value, NOT measured
    public void Setup()
    {
        _list = Enumerable.Range(0, Size).ToList();
        _set = [.. _list];
        _target = Size - 1;                      // worst case for the list
    }

    [Benchmark(Baseline = true)]
    public bool ListContains() => _list.Contains(_target);

    [Benchmark]
    public bool HashSetContains() => _set.Contains(_target);

    [Benchmark]
    public bool LinqAny() => _list.Any(x => x == _target);
}
```

Main attributes:

| Attribute ⭐ | Put it on | What it does |
|---|---|---|
| `[Benchmark]` | Method | Marks a method to measure |
| `[Benchmark(Baseline = true)]` | Method | Reference for the `Ratio` column (1.00) |
| `[MemoryDiagnoser]` | Class | Adds `Allocated` and `Gen0/1/2` columns |
| `[Params(a, b, c)]` | Field/property | Runs all benchmarks for each value |
| `[ParamsSource(nameof(X))]` | Field/property | Values from a method/property |
| `[Arguments(a, b)]` | Method | Passes arguments directly to a benchmark method |
| `[GlobalSetup]` / `[GlobalCleanup]` | Method | Run once before/after all iterations (not measured) |
| `[IterationSetup]` | Method | Runs before every iteration - avoid for fast benchmarks (adds noise) |
| `[SimpleJob(RuntimeMoniker.Net80)]` | Class | Choose runtime(s) / job settings |
| `[RankColumn]`, `[Orderer(...)]` | Class | Ranking and ordering of the results table |

| Runner API | What it does |
|---|---|
| `BenchmarkRunner.Run<T>()` | Runs all benchmarks in class `T` |
| `BenchmarkSwitcher.FromAssembly(asm).Run(args)` | Lets you choose benchmarks interactively or with `--filter` |

### 🔑 Key Takeaway

**Same input for every benchmark** (prepared in `[GlobalSetup]`), one **baseline**, and **return** the result.

---

## 4. Reading the Results

### 🧭 In a Nutshell

At the end of a run, BenchmarkDotNet prints a table (and writes Markdown/HTML/CSV reports to `BenchmarkDotNet.Artifacts/results`). The key columns are **Mean**, **Ratio** and **Allocated**.

### 🎯 Why Do We Need It?

Reading the table correctly tells you whether a difference is real, how big it is, and whether it comes with a memory cost.

### 💻 Code: Simple First, Then Full

Example output for `ConcatBenchmarks` (illustrative numbers - yours will differ by machine):

```
| Method     | Mean       | Error    | StdDev   | Ratio | Gen0   | Allocated | Alloc Ratio |
|----------- |-----------:|---------:|---------:|------:|-------:|----------:|------------:|
| PlusEquals | 2,950.0 ns | 40.10 ns | 35.50 ns |  1.00 | 3.1250 |   19.6 KB |        1.00 |
| Builder    |   640.0 ns |  8.20 ns |  7.30 ns |  0.22 | 0.1297 |    0.8 KB |        0.04 |
```

How to read it:

| Column | Meaning in plain words |
|---|---|
| **Mean** ⭐ | Average time of one call |
| Error | Half of the 99.9% confidence interval - how precise the mean is |
| StdDev | How much individual runs vary (high = noisy) |
| Median | Middle value (shown when distribution is skewed) |
| **Ratio** ⭐ | Time compared to the baseline (`0.22` = 4.5x faster) |
| Gen0 / Gen1 / Gen2 | GC collections per 1,000 operations |
| **Allocated** ⭐ | Managed memory allocated per call |
| Alloc Ratio | Allocation compared to the baseline |
| Rank | 1 = fastest group (with `[RankColumn]`) |

Units: `ns` nanosecond (10⁻⁹ s), `μs` microsecond (10⁻⁶ s), `ms` millisecond (10⁻³ s).

Decision rule:

```mermaid
flowchart TD
    A[Results table] --> B{Ratio difference bigger<br/>than Error/StdDev noise?}
    B -- No --> C[No real difference → keep the more readable code]
    B -- Yes --> D{Is this code on a hot path?}
    D -- No --> C
    D -- Yes --> E{Faster AND allocates ≤ baseline?}
    E -- Yes --> F[Adopt the change]
    E -- Trade-off --> G[Decide: CPU vs memory for your scenario]
```

### 🔑 Key Takeaway

Look at **Ratio** and **Allocated** first. A 3% difference within the error margin is **no difference**.

---

## 5. Running and Comparing Benchmarks

### 🧭 In a Nutshell

With `BenchmarkSwitcher` you can filter which benchmarks run from the command line, compare multiple .NET runtimes and export results.

### 🎯 Why Do We Need It?

Full benchmark runs can take minutes. Filtering runs only what you're working on; runtime comparison answers "should we upgrade to .NET 9?" with data.

### 💻 Code: Simple First, Then Full

**Simple:**

```bash
dotnet run -c Release -- --filter "*Lookup*"          # only matching classes/methods
dotnet run -c Release -- --list flat                  # list available benchmarks
```

**Full** - multiple runtimes and short runs:

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Jobs;

[MemoryDiagnoser]
[SimpleJob(RuntimeMoniker.Net80, baseline: true)]
[SimpleJob(RuntimeMoniker.Net90)]
public class JsonBenchmarks
{
    private readonly Order _order = new(1, "Ada", 99.5m);

    [Benchmark]
    public string Serialize() => System.Text.Json.JsonSerializer.Serialize(_order);
}
public record Order(int Id, string Customer, decimal Total);
```

```xml
<!-- The benchmark project must target every runtime you compare -->
<TargetFrameworks>net8.0;net9.0</TargetFrameworks>
```

```bash
dotnet run -c Release -f net8.0 -- --filter "*Json*"
dotnet run -c Release -- --filter "*" --job short     # quick, less precise run while iterating
dotnet run -c Release -- --filter "*" --exporters json markdown
```

| Command-line option | What it does |
|---|---|
| `--filter <pattern>` | Run benchmarks matching a glob (`*Concat*`) |
| `--list flat` / `tree` | List benchmarks without running them |
| `--job short` / `dry` | Fewer iterations (fast feedback) / single run to check it works |
| `--runtimes net8.0 net9.0` | Compare runtimes |
| `--memory` | Same as `[MemoryDiagnoser]` |
| `--exporters json markdown html` | Output formats |

### 🔑 Key Takeaway

Use `--filter` and `--job short` while developing; run the full job before drawing conclusions.

---

## 6. Benchmarking Pitfalls

### 🧭 In a Nutshell

Most wrong benchmark results come from measuring something different from what you intended: code the JIT removed, setup work, constant inputs, or unrealistic data.

### 🎯 Why Do We Need It?

Avoiding these pitfalls keeps your numbers honest. A wrong benchmark is worse than none - it gives false confidence.

### 💻 Code: Simple First, Then Full

```csharp
[MemoryDiagnoser]
public class PitfallBenchmarks
{
    private int[] _data = null!;

    [GlobalSetup]
    public void Setup() => _data = Enumerable.Range(0, 1000).ToArray();

    // ❌ 1. Result unused → JIT may remove the work (dead code elimination)
    [Benchmark] public void SumIgnored() { int s = 0; foreach (var x in _data) s += x; }

    // ✅ return it
    [Benchmark] public int SumReturned() { int s = 0; foreach (var x in _data) s += x; return s; }

    // ❌ 2. Setup inside the benchmark → you measure array creation too
    [Benchmark] public int WithSetup() => Enumerable.Range(0, 1000).ToArray().Sum();

    // ❌ 3. Constant input → JIT can fold it at compile time
    [Benchmark] public int Constant() => Math.Max(3, 7);

    // ✅ use fields/params so the JIT can't precompute
    [Params(3)] public int A;
    [Benchmark] public int FromField() => Math.Max(A, 7);
}
```

| Pitfall | Fix |
|---|---|
| Debug build / debugger attached | `dotnet run -c Release`, no debugger |
| Result not used | Return it from the method |
| Setup measured | Move to `[GlobalSetup]` |
| Constant inputs | Use fields / `[Params]` |
| Tiny unrealistic data | Use realistic sizes with `[Params]` |
| Laptop on battery / other apps busy | Plugged in, close heavy apps, run several times |
| Comparing results from different machines | Compare only within one run/machine |
| Micro-benchmark ≠ real app | Confirm with profiling / load tests on the real app |

### 🔑 Key Takeaway

**Release, return, realistic data, setup outside.** Then confirm improvements in the real app.

> **Memory hook:** "**R-R-R-S**": **R**elease, **R**eturn, **R**ealistic, **S**etup outside.

---

## Where It's Used in Real Projects

**1. Proving a performance PR** - include the before/after table in the pull request:

```csharp
[MemoryDiagnoser]
public class PriceFormatterBenchmarks
{
    private readonly decimal[] _prices = Enumerable.Range(1, 1000).Select(i => i * 1.1m).ToArray();

    [Benchmark(Baseline = true)] public string Old() => PriceFormatter.FormatOld(_prices);
    [Benchmark]                  public string New() => PriceFormatter.FormatNew(_prices);
}
```

**2. Choosing a serializer or library version**

```csharp
[MemoryDiagnoser]
public class SerializerBenchmarks
{
    private readonly Order _order = new(1, "Ada", 10m);

    [Benchmark(Baseline = true)]
    public string SystemTextJson() => System.Text.Json.JsonSerializer.Serialize(_order);

    [Benchmark]
    public string SourceGenerated() => System.Text.Json.JsonSerializer.Serialize(_order, AppJsonContext.Default.Order);
}

[System.Text.Json.Serialization.JsonSerializable(typeof(Order))]
internal partial class AppJsonContext : System.Text.Json.Serialization.JsonSerializerContext;
```

---

## Which One Should I Use?

| Question | Tool |
|---|---|
| Which implementation of a small method is faster / allocates less? | **BenchmarkDotNet** |
| Where is my app slow overall? | Profiler (VS, dotTrace, `dotnet-trace`) |
| How many requests/sec can my API handle? | Load testing (k6, JMeter, NBomber) - see [Performance and Load Testing](../../10-Testing/03-Performance-and-Load/README.md) |
| Is production slow right now? | APM: Application Insights / OpenTelemetry, `dotnet-counters` |
| Rough "seconds or milliseconds?" check | `Stopwatch` |

---

## Common Mistakes

**Setup**
- Running benchmarks in Debug or from inside the IDE with the debugger attached.
- Putting benchmarks inside the unit test project or production app.

**Writing**
- Forgetting `[MemoryDiagnoser]` - you miss the allocation story, which is often the real win.
- Not returning results, or computing input data inside the benchmark method.
- Using `[IterationSetup]` for nanosecond-level benchmarks - adds overhead and noise.

**Interpreting**
- Treating differences inside the error margin as real.
- Optimizing based on a micro-benchmark without checking that the code is actually on a hot path.

```text
❌ "Version B is 2% faster (Mean 101 ns vs 103 ns, Error ±4 ns)" → noise
✅ "Version B: Ratio 0.25, Allocated 0 B vs 4 KB, called 50k times/sec" → meaningful
```

---

## Try It Yourself

**Exercise 1 (easy):** Write a benchmark comparing `list.Count() > 0` (LINQ) with `list.Count > 0` and `list.Any()` for a `List<int>` of 1,000 items, with memory diagnostics and a baseline.

**Exercise 2 (medium):** Write a benchmark comparing `string.Join(",", items)`, `StringBuilder` and `+=` for `[Params(10, 1000)]` items.

**Exercise 3 (easy):** What's wrong with this benchmark? Name three problems.

```csharp
public class Bad
{
    [Benchmark]
    public void Test()
    {
        var list = Enumerable.Range(0, 10_000).ToList();
        list.Sort();
    }
}
// run with: dotnet run
```

### Answers

```csharp
// 1
[MemoryDiagnoser]
public class AnyBenchmarks
{
    private readonly List<int> _list = Enumerable.Range(0, 1000).ToList();

    [Benchmark(Baseline = true)] public bool CountProperty() => _list.Count > 0;
    [Benchmark]                  public bool LinqCount()     => _list.Count() > 0;
    [Benchmark]                  public bool LinqAny()       => _list.Any();
}
// Expected: all are tiny (LINQ Count()/Any() detect ICollection<T> and use .Count),
// the property is fastest; none allocate.

// 2
[MemoryDiagnoser]
public class JoinBenchmarks
{
    private string[] _items = null!;
    [Params(10, 1000)] public int N;

    [GlobalSetup] public void Setup() => _items = Enumerable.Range(0, N).Select(i => i.ToString()).ToArray();

    [Benchmark(Baseline = true)] public string Join() => string.Join(",", _items);

    [Benchmark] public string Builder()
    {
        var sb = new System.Text.StringBuilder();
        foreach (var s in _items) sb.Append(s).Append(',');
        return sb.ToString();
    }

    [Benchmark] public string PlusEquals()
    {
        string r = "";
        foreach (var s in _items) r += s + ",";
        return r;
    }
}
```

**3:** (1) Run without `-c Release`. (2) List creation is inside the benchmark, so it measures setup + sort - move data creation to `[GlobalSetup]` (and since `Sort` mutates the list, copy a prepared array per call or use `[IterationSetup]` with a large enough workload). (3) No `[MemoryDiagnoser]`, no baseline, and nothing is returned. Also the data is already sorted, which is unrealistic for a sort benchmark.

---

## Interview Questions

### Q1. ⭐ What is BenchmarkDotNet and why use it instead of `Stopwatch`?

> **Answer:** The standard .NET micro-benchmarking library. It handles warm-up, JIT tiering, many iterations, statistics, outlier removal, process isolation, dead-code-elimination protection and memory diagnostics. A `Stopwatch` loop gives noisy, often misleading results.

---

### Q2. ⭐ What are the key attributes in BenchmarkDotNet?

> **Answer:** `[Benchmark]` (method to measure), `Baseline = true` (reference for ratios), `[MemoryDiagnoser]` (allocations/GC), `[Params]` (input variations), `[GlobalSetup]` (unmeasured setup), and `[SimpleJob]` (runtime/job config).

---

### Q3. ⭐ How do you read Mean, Error, Ratio and Allocated?

> **Answer:** Mean is average time per operation; Error is the confidence half-interval (precision); Ratio compares time to the baseline; Allocated is managed memory allocated per operation. If the difference is within Error/StdDev, treat it as no difference.

---

### Q4. Why must a benchmark method return its result?

> **Answer:** If the result is unused, the JIT may eliminate the computation as dead code, and you'd measure an empty method. BenchmarkDotNet consumes returned values to prevent this.

---

### Q5. Why must benchmarks run in Release mode?

> **Answer:** Debug builds disable JIT optimizations, so the numbers don't reflect production. BenchmarkDotNet validates and refuses to run non-optimized assemblies by default.

---

### Q6. How do you compare performance across .NET versions?

> **Answer:** Target all versions in the benchmark project (`<TargetFrameworks>net8.0;net9.0</TargetFrameworks>`) and add `[SimpleJob(RuntimeMoniker.Net80, baseline: true)]` and `[SimpleJob(RuntimeMoniker.Net90)]`, or use `--runtimes net8.0 net9.0`.

---

### Q7. What is the difference between benchmarking, profiling and load testing?

> **Answer:** Benchmarking measures small code units precisely in isolation. Profiling finds where a running app spends CPU time and memory. Load testing measures how a whole system behaves under many concurrent users. Use profiling to find hot spots, benchmarks to optimize them, and load tests to confirm system-level gains.

---

Prev: [Async Performance: Avoid Blocking and Run Work in Parallel](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md) · Up: [Performance](README.md) · Next: [C# Code Best Practices](04-CSharp-Code-Best-Practices.md)

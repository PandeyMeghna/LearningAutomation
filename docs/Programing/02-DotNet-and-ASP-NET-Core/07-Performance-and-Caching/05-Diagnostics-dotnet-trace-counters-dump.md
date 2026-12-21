# Diagnostics with dotnet-trace, dotnet-counters and dotnet-dump

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The .NET Diagnostics Tools Overview](#1-the-net-diagnostics-tools-overview)
- [2. dotnet-counters](#2-dotnet-counters)
- [3. dotnet-trace](#3-dotnet-trace)
- [4. dotnet-dump and dotnet-gcdump](#4-dotnet-dump-and-dotnet-gcdump)
- [5. Diagnosing Apps in Containers and Production](#5-diagnosing-apps-in-containers-and-production)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Sooner or later a production app misbehaves: CPU sits at 100%, memory grows until the container is killed, requests hang, or the process crashes overnight. Logs tell you **what** the app said, but often not **why** it is slow or stuck. You can't attach Visual Studio to a Linux container in production, so .NET ships a set of small, cross-platform **command-line diagnostics tools** that connect to a running .NET process and let you look inside it: live **metrics** (`dotnet-counters`), **performance traces** of what the code is doing (`dotnet-trace`), and **memory snapshots** you can analyze later (`dotnet-dump`, `dotnet-gcdump`). Senior .NET interviews often include "a service is slow / leaking memory / hanging in production, how do you investigate?", and these tools are the expected answer.

This note covers:
- **The tools overview**: what each tool does, how to install them, and how they connect to your app.
- **dotnet-counters**: watching CPU, GC, thread pool, exceptions and request rates live.
- **dotnet-trace**: recording a trace to find where CPU time goes or why requests are slow.
- **dotnet-dump and dotnet-gcdump**: capturing memory to investigate leaks, hangs and crashes.
- **Containers and production**: using the tools in Docker/Kubernetes, crash dumps and `dotnet-monitor`.

**Summary to remember:** **counters = the dashboard** (is something wrong, and roughly what?), **trace = the video recording** (what was the code doing over time?), **dump = the photograph** (exactly what was in memory and on each thread at one moment). Start with counters, then choose trace (CPU/slowness) or dump (memory/hang/crash).

**Before you read this:** GC and memory basics ([01-CSharp/03-Types-and-Memory](../../01-CSharp/03-Types-and-Memory/README.md)), async and the thread pool ([01-CSharp/05-Async-and-Multithreading](../../01-CSharp/05-Async-and-Multithreading/README.md)), and logging ([02-ASP-NET-Core-Basics/05](../02-ASP-NET-Core-Basics/05-Logging-ILogger-and-Serilog.md)). Centralized metrics, tracing and dashboards (OpenTelemetry, Application Insights, Grafana) are in [09-DevOps-and-Cloud/06-Observability](../../09-DevOps-and-Cloud/06-Observability/README.md).

---

## 1. The .NET Diagnostics Tools Overview

### 🧭 In a Nutshell

| Tool | Answers the question | Output |
|---|---|---|
| ⭐ **dotnet-counters** | "What are CPU, memory, GC, thread pool and request numbers **right now**?" | Live console view or CSV/JSON file |
| ⭐ **dotnet-trace** | "**Where** is the time going? What was the runtime doing?" | `.nettrace` file (open in Visual Studio, PerfView, speedscope) |
| ⭐ **dotnet-dump** | "What exactly is in memory and on every thread at this moment?" | Full process dump (`.dmp` / core file), analyzed with `dotnet-dump analyze` |
| **dotnet-gcdump** | "Which object types fill the managed heap?" (lighter than a full dump) | `.gcdump` file |
| **dotnet-stack** | "What is every thread doing right now?" (quick stack print) | Text in the console |

- They are installed as **.NET global tools** and work on Windows, Linux and macOS.
- They talk to the app through the **diagnostic port**, a local channel every .NET Core 3.0+ process opens (a named pipe on Windows, a Unix domain socket in `/tmp` on Linux). No code changes and no restart needed.
- You must run them as the **same user** as the app (or root), on the **same machine or container**.

```mermaid
flowchart LR
    APP["Running .NET app"] <-->|"diagnostic port (pipe or socket)"| T1["dotnet-counters"]
    APP <--> T2["dotnet-trace"]
    APP <--> T3["dotnet-dump"]
    T2 --> F1["trace.nettrace"] --> V["Visual Studio, PerfView, speedscope"]
    T3 --> F2["dump file"] --> A["dotnet-dump analyze (SOS commands)"]
```

### 🎯 Why Do We Need It?

These tools give you **visibility into a running process with no debugger and no code change**, which is exactly what you have in production and in containers. They are free, small, scriptable, and work the same on every OS.

Without them, you guess: add more logs, redeploy, wait for the problem to happen again, and hope. Hard problems like deadlocks, thread pool starvation and memory leaks almost never show up in logs.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a hospital.**
- **dotnet-counters** is the **bedside monitor**: heart rate, blood pressure, oxygen, live. It tells you **something** is wrong.
- **dotnet-trace** is a **24-hour heart recording**: it shows what happened over time.
- **dotnet-dump** is an **MRI scan**: a complete, detailed picture of one moment you can study later.

**Real project view:** the on-call engineer gets a "high latency" alert. They `kubectl exec` into the pod, run `dotnet-counters` and see the thread pool queue growing. They take a `dotnet-dump`, run `clrstack -all`, and find hundreds of threads blocked on `.Result` in one method: sync-over-async causing **thread pool starvation**. The fix is a one-line `await`.

### 💻 Code Examples

**Simplest example: install the tools and list .NET processes.**

```powershell
dotnet tool install --global dotnet-counters
dotnet tool install --global dotnet-trace
dotnet tool install --global dotnet-dump
dotnet tool install --global dotnet-gcdump
dotnet tool install --global dotnet-stack

dotnet-counters ps
# Output:
#  21932  MyApi  C:\src\MyApi\bin\Debug\net9.0\MyApi.exe
```

**A small "problem app" used in the rest of this note.** It has endpoints that burn CPU, leak memory and block threads, so you can practise each tool.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var leak = new List<byte[]>();                                  // static-like list that only grows

app.MapGet("/cpu", () =>                                        // high CPU
{
    double x = 0;
    for (int i = 0; i < 200_000_000; i++) x += Math.Sqrt(i);
    return x;
});

app.MapGet("/leak", () =>                                       // memory leak
{
    leak.Add(new byte[1_000_000]);
    return $"Leaked {leak.Count} MB";
});

app.MapGet("/block", () =>                                      // sync-over-async: blocks a thread
{
    Task.Delay(5000).Wait();
    return "done";
});

app.MapGet("/", () => $"PID {Environment.ProcessId}");
app.Run();
// Output (GET /): PID 21932
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    S["Symptom"] --> C["Start: dotnet-counters monitor"]
    C --> Q{"What looks wrong?"}
    Q -->|"High CPU or slow requests"| T["dotnet-trace collect, look at hot methods"]
    Q -->|"Memory keeps growing"| G["dotnet-gcdump (types) then dotnet-dump (roots)"]
    Q -->|"Requests hang, thread pool queue grows"| D["dotnet-dump or dotnet-stack, inspect all thread stacks"]
    Q -->|"Process crashes"| CR["Enable crash dumps, analyze with dotnet-dump"]
    Q -->|"Many exceptions"| E["dotnet-trace or dump, then pe to print exceptions"]
```

### 🔑 Key Takeaway

Three main tools: counters (live numbers), trace (what happened over time), dump (everything at one moment). They attach to any running .NET process through the diagnostic port, no code changes.

**Memory hook:** "**C**ounters, **T**race, **D**ump = **C**heck, **T**rack, **D**issect."

---

## 2. dotnet-counters

### 🧭 In a Nutshell

- ⭐ **`dotnet-counters`** shows **performance counters** (numbers the runtime and libraries publish continuously) for a running process, updated every second.
- Counters are grouped into **providers** (also called meters): `System.Runtime` (CPU, GC, memory, thread pool, exceptions, locks), `Microsoft.AspNetCore.Hosting` (requests), `Microsoft.AspNetCore.Server.Kestrel` (connections), `System.Net.Http`, EF Core, and your own **custom metrics**.
- `monitor` shows them live in the console; `collect` writes them to a CSV or JSON file for later.
- It is **very low overhead**, so it is safe to run in production.

### 🎯 Why Do We Need It?

It gives you a **first, quick health check**: within seconds you know whether the problem is CPU, GC, memory, the thread pool, exceptions or request load. That tells you which deeper tool to use next. It is the .NET equivalent of Windows Performance Monitor, but cross-platform and container-friendly.

Without it, you jump straight to heavy tools (traces, dumps) without knowing what you are looking for.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a car dashboard.** Speed, RPM, fuel, engine temperature. It doesn't tell you **which** part is broken, but if the temperature light is red, you know to open the bonnet and look at the cooling system, not the tyres.

**Real project view:** during a load test, the team watches `dotnet-counters` and sees `% Time in GC` at 40% and `Allocation Rate` at 2 GB/s. That points to allocation-heavy code (a good place for pooling or `Span<T>`). Another day, CPU is low but `ThreadPool Queue Length` keeps rising: a classic sign of **blocked threads** (sync-over-async).

### 💻 Code Examples

**Simplest example: watch the default runtime counters.**

```powershell
dotnet-counters monitor -n MyApi
# Output (refreshes every second; names vary by .NET version):
# [System.Runtime]
#     CPU Usage (%)                                    3
#     GC Heap Size (MB)                               24
#     Gen 0 GC Count (Count / 1 sec)                   0
#     Allocation Rate (B / 1 sec)                 81,920
#     ThreadPool Thread Count                          6
#     ThreadPool Queue Length                          0
#     Exception Count (Count / 1 sec)                  0
#     Monitor Lock Contention Count (Count / 1 sec)    0
#     Working Set (MB)                                92
```

On .NET 9+, `System.Runtime` also publishes the newer OpenTelemetry-style metric names such as `dotnet.gc.collections`, `dotnet.process.cpu.time` and `dotnet.thread_pool.queue.length`. The meaning is the same.

**Fuller version: pick providers, watch requests, and save to a file.**

```powershell
# 1. Runtime + ASP.NET Core request counters together
dotnet-counters monitor -p 21932 --counters System.Runtime,Microsoft.AspNetCore.Hosting

# 2. Only specific counters from a provider
dotnet-counters monitor -p 21932 --counters "System.Runtime[cpu-usage,gc-heap-size,threadpool-queue-length]"

# 3. Record to CSV for 60 seconds of a load test
dotnet-counters collect -p 21932 --format csv -o counters.csv --duration 00:01:00
# Output: File saved to counters.csv
```

While running step 1, call `/block` many times in parallel and watch:

```text
ThreadPool Queue Length       0 -> 120 -> 340     (work waiting for a free thread)
ThreadPool Thread Count       6 -> 14 -> 22       (pool slowly adds threads)
http.server.active_requests   0 -> 300            (requests piling up)
CPU Usage (%)                 2                   (low CPU: threads are blocked, not busy)
```

High queue + low CPU = **thread pool starvation**: threads are stuck waiting, not working.

**Publishing your own counter (custom metric) with `Meter`:**

```csharp
using System.Diagnostics.Metrics;

public class OrderMetrics
{
    private readonly Counter<long> _ordersPlaced;
    public OrderMetrics(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create("MyApi.Orders");            // provider/meter name
        _ordersPlaced = meter.CreateCounter<long>("orders.placed");
    }
    public void OrderPlaced() => _ordersPlaced.Add(1);
}

// Program.cs
builder.Services.AddSingleton<OrderMetrics>();
app.MapPost("/orders", (OrderMetrics m) => { m.OrderPlaced(); return Results.Ok(); });
```

```powershell
dotnet-counters monitor -n MyApi --counters MyApi.Orders
# Output:
# [MyApi.Orders]
#     orders.placed (Count / 1 sec)    12
```

The same `Meter` data can be exported to Prometheus or Application Insights with OpenTelemetry (see [Observability](../../09-DevOps-and-Cloud/06-Observability/README.md)).

### 📋 Methods Explained

| Command / Option | What it does (plain words) |
|---|---|
| `dotnet-counters ps` | Lists .NET processes you can attach to. |
| ⭐ `dotnet-counters monitor -p <pid>` / `-n <name>` | Shows counters live in the console. |
| `--counters <providers>` | Which providers (and optionally which counters) to show. |
| `--refresh-interval <sec>` | How often to update (default 1 second). |
| ⭐ `dotnet-counters collect ... --format csv -o file` | Saves counter values to a file (`csv` or `json`). |
| `--duration dd:hh:mm:ss` | Stop collecting after this time. |
| `dotnet-counters list` | Shows well-known providers and counter names. |
| `-- dotnet MyApp.dll` | Starts the app and monitors it from the very beginning. |

**Key counters and what they tell you:**

| Counter | Healthy | Warning sign means |
|---|---|---|
| ⭐ CPU Usage | Matches load | High with low traffic: hot loop or busy-wait |
| ⭐ GC Heap Size | Goes up and down (sawtooth) | Only goes up: likely memory leak |
| % Time in GC | Under ~10% | High: too many allocations |
| Gen 2 GC Count | Rare | Frequent: large or long-lived allocations (LOH) |
| ⭐ ThreadPool Queue Length | Near 0 | Growing: blocked threads, starvation |
| Exception Count | Near 0 | High: exceptions used for control flow or a failing dependency |
| Monitor Lock Contention | Low | High: threads fighting over a `lock` |

### 🏢 Where It's Used in Real Projects

**1. Load test baseline:** record counters during every load test and compare runs to spot regressions.

```powershell
dotnet-counters collect -n MyApi --counters System.Runtime,Microsoft.AspNetCore.Hosting --format csv -o run-42.csv --duration 00:05:00
```

**2. Quick check on a production pod:**

```powershell
kubectl exec -it orders-api-7d9f -- /tools/dotnet-counters monitor -p 1
```

### 🔑 Key Takeaway

`dotnet-counters` = live, low-overhead dashboard. Read CPU, GC heap, time in GC, thread pool queue and exceptions to decide whether to trace or dump next.

**Rule of thumb:** "**High queue, low CPU** = blocked threads. **Heap only goes up** = leak. **High CPU** = trace it."

---

## 3. dotnet-trace

### 🧭 In a Nutshell

- ⭐ **`dotnet-trace`** records a **trace**: a timeline of events from the runtime and libraries (method samples, GC events, exceptions, thread pool activity, HTTP requests) over a period of time.
- The default recording includes **CPU sampling**: about every millisecond it records the call stack of each thread, so methods that appear in many samples are where CPU time goes (**hot paths**).
- The output is a **`.nettrace`** file. You open it in **Visual Studio** (Performance Profiler), **PerfView** (Windows), or convert it to **speedscope** format and view a **flame graph** in the browser.
- You choose what to record with **profiles** (ready-made sets) or explicit **providers**.

### 🎯 Why Do We Need It?

It gives you **evidence of where time goes**. When CPU is high or requests are slow, a trace shows the exact methods, call paths and runtime events involved. You stop guessing ("maybe it's the JSON serializer?") and see it ("62% of CPU is in `Regex` construction inside `ValidateEmail`").

Without traces, performance work is trial and error: change code, redeploy, measure again.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a dashcam.** The dashboard (counters) says you were braking hard a lot. The dashcam (trace) shows **where** and **why**: every junction, every stop, second by second.

**Real project view:** after a release, p95 latency doubles. An engineer records a 30-second trace on one pod during peak, converts it to speedscope and sees a wide bar for `new Regex(...)` being created per request. Making it a `static readonly` (or `[GeneratedRegex]`) field fixes it. A second trace confirms the bar is gone.

What goes wrong if done carelessly:
- **Tracing for too long with verbose providers:** files grow to gigabytes and the overhead slows the app.
- **Tracing an idle app:** you get a trace full of waiting threads. Trace while the problem is happening (or during a load test).

### 💻 Code Examples

**Simplest example: record 30 seconds of the default profile.**

```powershell
dotnet-trace collect -p 21932 --duration 00:00:00:30
# Output:
# Provider Name                           Keywords            Level
# Microsoft-DotNETCore-SampleProfiler     0x0000F00000000000  Informational(4)
# Microsoft-Windows-DotNETRuntime         0x00000014C14FCCBD  Informational(4)
# Process        : C:\src\MyApi\bin\Debug\net9.0\MyApi.exe
# Output File    : C:\src\MyApi_20261221_101500.nettrace
# Trace completed.
```

While it records, call `/cpu` a few times. Then open the `.nettrace` in Visual Studio (File > Open) or convert it:

```powershell
dotnet-trace convert MyApi_20261221_101500.nettrace --format speedscope
# Output: Writing: MyApi_20261221_101500.speedscope.json
```

Load the JSON at speedscope.app. In the "Left Heavy" view, a wide bar for the `/cpu` handler and `Math.Sqrt` shows the hot path.

**Fuller version: profiles, providers and starting the app under trace.**

```powershell
# 1. See which profiles your tool version offers
dotnet-trace list-profiles

# 2. GC and allocation investigation
dotnet-trace collect -p 21932 --profile gc-verbose --duration 00:00:00:20

# 3. Write directly in speedscope format
dotnet-trace collect -p 21932 --format speedscope --duration 00:00:00:30

# 4. Specific providers: runtime exceptions + ASP.NET Core hosting events
dotnet-trace collect -p 21932 --providers Microsoft-Windows-DotNETRuntime:0x8000:4,Microsoft.AspNetCore.Hosting

# 5. Trace from startup (catch slow startup problems)
dotnet-trace collect -- dotnet bin/Release/net9.0/MyApi.dll
```

Step by step:
1. Profile names can differ between tool versions, so list them first.
2. `gc-verbose` records allocations and GC events, useful when counters show high `% Time in GC`.
3. Speedscope output skips the conversion step (but loses some event detail).
4. A provider string is `Name:Keywords:Level`. `0x8000` is the runtime's exception keyword.
5. The `--` form launches the process and traces it from the first instruction.

**How to read a flame graph:**

```text
|---------------------------- Request handler (100%) ---------------------------|
|----------- ValidateEmail (62%) ------------|------ DB call (30%) ------|  JSON  |
|--- new Regex(...) (58%) ---|  IsMatch 4%   |
```

Width = share of CPU samples. The widest bars near the top of your own code are what to fix first.

### 📋 Methods Explained

| Command / Option | What it does (plain words) |
|---|---|
| `dotnet-trace ps` | Lists .NET processes. |
| ⭐ `dotnet-trace collect -p <pid>` | Starts recording; stops on Enter/Ctrl+C or after `--duration`. |
| `--duration dd:hh:mm:ss` | Record for a fixed time. |
| ⭐ `--profile <name>` | Use a ready-made set of providers (e.g. `gc-verbose`). |
| `--providers Name:Keywords:Level` | Choose exact event sources. |
| `--format nettrace / speedscope / chromium` | Output format. |
| `-o <file>` | Output file name. |
| `dotnet-trace convert <file> --format speedscope` | Convert an existing `.nettrace`. |
| `dotnet-trace list-profiles` | Shows available profiles. |
| `-- <command>` | Launch the app and trace it from startup. |

**Viewers:**

| Viewer | Best for |
|---|---|
| Visual Studio Performance Profiler | CPU usage, hot paths, allocations with a friendly UI |
| PerfView (Windows) | Deep GC and event analysis, free |
| speedscope.app | Quick flame graphs anywhere (browser) |

### 🏢 Where It's Used in Real Projects

**1. Investigating a CPU regression after a release:** take a 30-second trace on a busy pod, compare its flame graph with one from the previous version.

**2. Finding hidden exceptions:** a service throws thousands of caught exceptions per second (seen in counters). A trace with exception events shows which method throws them:

```powershell
dotnet-trace collect -n MyApi --providers Microsoft-Windows-DotNETRuntime:0x8000:4 --duration 00:00:00:15
```

### 🔑 Key Takeaway

`dotnet-trace` records what happened over time. Record during the problem, open the `.nettrace` in Visual Studio/PerfView or as a speedscope flame graph, and fix the widest bars in your code.

**Memory hook:** "**Trace** = **time**: use it for **slow** and **hot**."

---

## 4. dotnet-dump and dotnet-gcdump

### 🧭 In a Nutshell

- ⭐ **`dotnet-dump collect`** writes a **process dump**: a file containing the process memory, all threads and their stacks at one moment. The app keeps running after a short pause.
- ⭐ **`dotnet-dump analyze <file>`** opens an interactive shell with **SOS** commands (SOS = "Son of Strike", the .NET debugger extension) to inspect the heap, objects, threads and exceptions. It works on any OS, no Visual Studio needed (though Visual Studio and WinDbg can open the same dumps).
- **`dotnet-gcdump`** captures only the **managed heap's object graph** (types, counts, sizes, references). It is much smaller and easier to share, ideal for "what is filling memory?". It triggers a full (gen 2) GC while collecting.
- **Dump types:** `Full` (everything), `Heap` (managed heap and stacks, the usual default for analysis), `Mini` (small, little heap info), `Triage` (Mini with personal data removed).

### 🎯 Why Do We Need It?

It gives you an **exact picture to study offline**: which objects are on the heap and **what keeps them alive** (memory leaks), what every thread is waiting on (hangs and deadlocks), and the exception that killed the process (crashes). You can take the dump in production in seconds and analyze it later on your laptop.

Without dumps, memory leaks and deadlocks are nearly impossible to prove. You see "memory grows" or "requests hang", but not which object or which lock.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** if the trace is a dashcam video, the dump is a **crime-scene photograph**: everything frozen exactly as it was, every object in its place, so an investigator can study it calmly afterwards.

**Real project view:** a pod's memory grows by 200 MB per hour. The engineer takes two `dotnet-gcdump`s an hour apart and compares them: `byte[]` count grows by thousands. A full `dotnet-dump` and `gcroot` on one of those arrays shows the chain `static List<byte[]>` in a "temporary" diagnostics class. That's the leak.

What goes wrong if done carelessly:
- **Dumps contain everything in memory**, including passwords, tokens, connection strings and customer data. Treat them as sensitive: restrict access, encrypt, delete after use.
- **A full dump of a 16 GB process is 16 GB:** make sure the disk has space, and the process will pause while it is written.

### 💻 Code Examples

**Simplest example: find a memory leak.** Call `/leak` 200 times, then:

```powershell
dotnet-dump collect -p 21932
# Output:
# Writing full to C:\src\dump_20261221_102000.dmp
# Complete

dotnet-dump analyze dump_20261221_102000.dmp
```

```text
> dumpheap -stat
Statistics:
          MT    Count     TotalSize Class Name
...
7ffb1a2c3e40      215   200,010,320 System.Byte[]          <- 200 MB of byte arrays
Total 41,318 objects, 214,559,100 bytes

> dumpheap -mt 7ffb1a2c3e40 -min 1000000
         Address           MT     Size
000001d1a4c01020 7ffb1a2c3e40 1000024
...

> gcroot 000001d1a4c01020
HandleTable:
    000001d1a2e113e8 (strong handle)
    -> 000001d1a5a02b10 System.Object[]
    -> 000001d1a4b0c3d8 Program+<>c__DisplayClass0_0        <- closure holding 'leak'
    -> 000001d1a4b0c400 System.Collections.Generic.List<System.Byte[]>
    -> 000001d1a4c01020 System.Byte[]
```

Reading it: `dumpheap -stat` shows **what** fills memory, `gcroot` shows **who keeps it alive** (a `List<byte[]>` captured by a lambda that lives for the app's lifetime).

**Fuller version: investigate a hang (thread pool starvation).** Call `/block` 300 times in parallel, then:

```powershell
dotnet-dump collect -p 21932 --type Heap -o hang.dmp
dotnet-dump analyze hang.dmp
```

```text
> threadpool
Worker Thread: Total: 24 Running: 24 Idle: 0 MaxLimit: 32767 MinLimit: 8
Work Request in Queue: 276                                   <- work waiting

> clrstack -all          (or: pstacks  for a grouped view)
OS Thread Id: 0x4a10
    System.Threading.Monitor.Wait(...)
    System.Threading.Tasks.Task.SpinThenBlockingWait(...)
    System.Threading.Tasks.Task.Wait()
    Program+<>c.<<Main>$>b__0_2()                             <- the /block handler
...(the same stack on 24 threads)

> pe                    (print the current thread's exception, if any)
There is no current managed exception on this thread
```

Step by step:
1. `--type Heap` keeps the file smaller than `Full` but still has what we need.
2. `threadpool` shows every worker busy and many queued items: starvation.
3. `clrstack -all` (or `pstacks`) shows **all** threads stuck in `Task.Wait()` in the same handler: sync-over-async.
4. The fix is `await Task.Delay(5000)` instead of `.Wait()`.

**A lighter heap snapshot with dotnet-gcdump:**

```powershell
dotnet-gcdump collect -p 21932 -o before.gcdump
# ... wait or run load ...
dotnet-gcdump collect -p 21932 -o after.gcdump
dotnet-gcdump report after.gcdump
# Output (top types by size):
#  200,010,320  GC Heap bytes   215  System.Byte[]
#    1,204,880  GC Heap bytes 9,120  System.String
```

Open both files in Visual Studio or PerfView to **diff** them: the types that grew are your leak suspects.

**Capture a dump automatically when the app crashes** (environment variables read by the runtime):

```powershell
$env:DOTNET_DbgEnableMiniDump = "1"
$env:DOTNET_DbgMiniDumpType = "2"                      # 1=Mini, 2=Heap, 3=Triage, 4=Full
$env:DOTNET_DbgMiniDumpName = "C:\dumps\%e_%p_%t.dmp"  # exe name, pid, time
dotnet MyApi.dll
```

### 📋 Methods Explained

| Command | What it does (plain words) |
|---|---|
| ⭐ `dotnet-dump collect -p <pid> [--type Full/Heap/Mini/Triage] [-o file]` | Writes a dump of the running process. |
| ⭐ `dotnet-dump analyze <file>` | Opens the dump in an interactive SOS shell. |
| ⭐ `dumpheap -stat` | Object counts and total sizes per type. Start here for memory. |
| `dumpheap -mt <MT>` / `dumpheap -type <name>` | List instances of one type (with addresses). |
| `dumpobj <address>` (`do`) | Show the fields of one object. |
| ⭐ `gcroot <address>` | Show the reference chain keeping an object alive. |
| ⭐ `clrstack -all` / `pstacks` | Managed call stacks of all threads (grouped with `pstacks`). |
| `clrthreads` | List managed threads, their state, and any exception on them. |
| `pe` (`printexception`) | Print the exception on the current thread. |
| `threadpool` | Thread pool worker counts and queued work. |
| `syncblk` | Which threads own which `lock`s (deadlock hunting). |
| `eeheap -gc` | Size of each GC heap and generation. |
| `dotnet-gcdump collect -p <pid>` | Lightweight heap object graph (triggers a gen 2 GC). |
| `dotnet-gcdump report <file>` | Top types by size in the console. |

**Real-life comparison:** `dumpheap -stat` = "what's in the room", `gcroot` = "who is holding on to this", `clrstack -all` = "what is everyone doing right now".

### 🏢 Where It's Used in Real Projects

**1. Proving a memory leak:** two gcdumps an hour apart, diff in Visual Studio, then a full dump and `gcroot` on the growing type. Common culprits: static collections, event handlers never unsubscribed, caches with no expiration or size limit ([IMemoryCache](01-In-Memory-Caching-IMemoryCache.md#2-expiration-priority-and-size-limits)), and captive dependencies ([03-Dependency-Injection/02](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md)).

**2. Post-mortem of a nightly crash:** crash dumps enabled through environment variables in the container spec; in the morning the team runs `dotnet-dump analyze` and `pe` to see the `StackOverflowException` or unhandled exception and its stack.

### 🤔 Which One Should I Use?

| Need | Tool |
|---|---|
| Which types fill the heap (quick, small file, shareable) | ⭐ `dotnet-gcdump` |
| Who keeps objects alive, object field values | `dotnet-dump` (`gcroot`, `dumpobj`) |
| Hang or deadlock, what threads are doing | `dotnet-dump` (`clrstack -all`, `syncblk`, `threadpool`) or quick `dotnet-stack report -p <pid>` |
| Crash | Crash dump env vars + `dotnet-dump analyze` (`pe`, `clrstack`) |
| CPU / slowness over time | Not a dump: use `dotnet-trace` |

### 🔑 Key Takeaway

Dumps are snapshots: `dumpheap -stat` and `gcroot` for leaks, `clrstack -all` and `threadpool` for hangs, `pe` for crashes. `dotnet-gcdump` is the light option for "what's filling memory".

**Memory hook:** "**Stat**, **root**, **stack**": what is there, who holds it, what threads are doing.

---

## 5. Diagnosing Apps in Containers and Production

### 🧭 In a Nutshell

In Docker and Kubernetes the tools still work, but there are three practical issues:

1. **The tools are not in the runtime image.** Either install them in a debug image, copy single-file builds into the container, or run them from a **sidecar** container.
2. **The diagnostic port is a socket in `/tmp`.** A tool in another container can reach the app only if both share `/tmp` (a shared volume) and the same process namespace.
3. **Files must get out.** Dumps and traces must be written to a volume you can copy from (`kubectl cp`).

⭐ **`dotnet-monitor`** is a Microsoft tool designed for this: it runs as a sidecar, connects to the app's diagnostic port, and exposes an **HTTP API** to collect dumps, traces, gcdumps and metrics on demand, or automatically when a rule fires (e.g. "CPU above 80% for 1 minute → collect a trace").

### 🎯 Why Do We Need It?

It gives you **safe, repeatable production diagnostics** without shelling into containers or rebuilding images with tools in them. Rules can capture evidence at 3 a.m. when the problem happens, instead of hoping someone is awake.

Without a plan for containers, the first real incident is spent figuring out how to get a tool into the pod, while the problem goes away on restart and the evidence is lost.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** `dotnet-monitor` is a **flight data recorder** built into the plane: it is always there, records when something unusual happens, and investigators read it later. Running tools by hand is like sending an engineer onto the plane mid-flight.

**Real project view:** the team adds a `dotnet-monitor` sidecar to every pod with a shared `/tmp` volume. A rule collects a 30-second trace when CPU exceeds 80% for a minute and a gcdump when the GC heap passes 1 GB, uploading files to blob storage. Day-to-day metrics go to Prometheus/Grafana through OpenTelemetry (see [Observability](../../09-DevOps-and-Cloud/06-Observability/README.md)).

### 💻 Code Examples

**Simplest example: run a tool inside a running container.**

```powershell
# Copy a single-file tool build into the container (prepared earlier on your machine)
docker cp ./dotnet-counters myapi:/tmp/dotnet-counters
docker exec -it myapi /tmp/dotnet-counters monitor -p 1
# In containers the app is usually PID 1
```

**Fuller version: a Kubernetes pod with a dotnet-monitor sidecar** (simplified):

```yaml
spec:
  volumes:
    - name: diag
      emptyDir: {}
  containers:
    - name: api
      image: myregistry/orders-api:1.4.2
      env:
        - name: DOTNET_DiagnosticPorts                  # app connects to the monitor's socket
          value: /diag/dotnet-monitor.sock
      volumeMounts:
        - { name: diag, mountPath: /diag }
    - name: monitor
      image: mcr.microsoft.com/dotnet/monitor:9
      args: ["collect", "--no-auth"]                   # demo only: always enable auth in real clusters
      env:
        - name: DOTNETMONITOR_DiagnosticPort__ConnectionMode
          value: Listen
        - name: DOTNETMONITOR_DiagnosticPort__EndpointName
          value: /diag/dotnet-monitor.sock
      volumeMounts:
        - { name: diag, mountPath: /diag }
```

```powershell
kubectl port-forward pod/orders-api-7d9f 52323:52323
curl.exe http://localhost:52323/processes                     # list processes
curl.exe -o api.dmp "http://localhost:52323/dump?pid=1&type=Heap"   # collect a dump
curl.exe -o api.nettrace "http://localhost:52323/trace?pid=1&durationSeconds=30"
```

Step by step:
1. Both containers mount the same volume so they share the diagnostic socket.
2. The app is told to connect to the monitor's socket (`DOTNET_DiagnosticPorts`); the monitor **listens** on it.
3. You reach the monitor's HTTP API through `port-forward` and download artifacts with plain HTTP calls.
4. In real clusters, keep authentication on and don't expose the API publicly: it can dump process memory.

### 📋 Methods Explained

| Setting / Endpoint | What it does (plain words) |
|---|---|
| `DOTNET_DiagnosticPorts` | Tells the app to connect to a specific diagnostic socket (e.g. a sidecar's). |
| `DOTNET_EnableDiagnostics=0` | Turns the diagnostic port off entirely (hardened images). Tools then can't attach. |
| `DOTNET_DbgEnableMiniDump=1` (+ type, name) | Write a dump automatically on crash. |
| `dotnet-monitor` `/processes` | Lists processes it can see. |
| `/dump?pid=..&type=..` | Collects a dump. |
| `/trace?pid=..&durationSeconds=..` | Collects a trace. |
| `/gcdump?pid=..` | Collects a gcdump. |
| `/metrics` | Prometheus-format metrics. |
| Collection rules (config) | "When X happens, collect Y": automatic evidence capture. |

### 🏢 Where It's Used in Real Projects

**1. Debug image variant:** a `Dockerfile.debug` that adds the tools, used only when investigating:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS tools
RUN dotnet tool install --tool-path /tools dotnet-counters \
 && dotnet tool install --tool-path /tools dotnet-trace \
 && dotnet tool install --tool-path /tools dotnet-dump

FROM myregistry/orders-api:1.4.2
COPY --from=tools /tools /tools
```

**2. Automatic crash dumps in every environment** through container environment variables, written to a mounted volume, so no crash goes unexplained.

### 🔑 Key Takeaway

In containers, plan ahead: get the tools in (debug image, copy, or sidecar), share `/tmp` or the diagnostic socket, write files to a volume, and consider `dotnet-monitor` with rules for automatic capture. Protect dumps: they hold secrets.

**Rule of thumb:** "Decide **how** you'll diagnose **before** the first incident, not during it."

---

## Common Mistakes and Gotchas

### The .NET Diagnostics Tools Overview

- Running the tool as a different user than the app: "Unable to connect to the process". Use the same user (or root/admin).
- Expecting the tools to work on .NET Framework apps. They are for .NET Core 3.0+ / .NET 5+. For .NET Framework use PerfView, Visual Studio and WinDbg.
- Jumping straight to dumps without checking counters first.

### dotnet-counters

- Reading one number in isolation. Look at trends: a high GC heap is fine if it drops after each collection; a heap that only grows is the problem.
- Confusing **low CPU + slow requests** with "the server is fine". That pattern usually means **blocked threads**.
- Forgetting `--counters Microsoft.AspNetCore.Hosting` when you need request numbers; the default shows only runtime counters.

### dotnet-trace

- Recording when the problem isn't happening. Record **during** the slowness or a load test.
- Leaving a verbose trace running for minutes: huge files and noticeable overhead. Start with 15–30 seconds.
- Measuring a Debug build. Always diagnose performance on Release builds.

### dotnet-dump and dotnet-gcdump

- Sharing dumps casually (chat, email, public tickets). They contain secrets and customer data.

```text
❌ Attach dump_prod.dmp to a public GitHub issue
✅ Store it in restricted storage, share access with named engineers, delete after the investigation
```

- Taking a full dump of a huge process without checking disk space, or during peak traffic (it pauses the process).
- Forgetting that `dotnet-gcdump` triggers a full GC: brief pause, and it can make a memory problem look smaller right after.
- Taking only one gcdump for a leak. Take two (before/after) and compare.

### Diagnosing Apps in Containers and Production

- Running `dotnet-monitor` with `--no-auth` or exposing its port publicly. It can dump memory: keep auth on and access it through `port-forward`.
- Setting `DOTNET_EnableDiagnostics=0` for hardening, then being unable to diagnose anything. Decide deliberately.
- Writing dumps inside the container's filesystem: they vanish when the pod restarts. Use a mounted volume.

---

## Try It Yourself

1. **(Easy)** Run the "problem app" from section 1, start `dotnet-counters monitor` on it, and call `/leak` 50 times. Which counter shows the leak?
2. **(Medium)** Call `/cpu` in a loop and record a 20-second trace with `dotnet-trace`. Convert it to speedscope and find the method using the most CPU.
3. **(Medium)** Fire 200 parallel requests at `/block`, take a dump, and use `threadpool` and `clrstack -all` to explain why the app stopped responding.

### Answers

1. **GC Heap Size** (and Working Set) climbs by about 1 MB per call and never drops back, even after GCs. A healthy app shows a sawtooth pattern instead.
```powershell
dotnet-counters monitor -n MyApi --counters "System.Runtime[gc-heap-size,working-set,gen-2-gc-count]"
1..50 | ForEach-Object { curl.exe -s http://localhost:5000/leak > $null }
```

2.
```powershell
dotnet-trace collect -n MyApi --duration 00:00:00:20 -o cpu.nettrace
# (meanwhile, in another window)
1..10 | ForEach-Object { curl.exe -s http://localhost:5000/cpu > $null }
dotnet-trace convert cpu.nettrace --format speedscope
```
In speedscope's "Left Heavy" view, the widest bar under the request pipeline is the `/cpu` lambda, with `Math.Sqrt` as a large part of it.

3.
```powershell
1..200 | ForEach-Object -Parallel { curl.exe -s http://localhost:5000/block > $null } -ThrottleLimit 200   # PowerShell 7
dotnet-dump collect -n MyApi --type Heap -o hang.dmp
dotnet-dump analyze hang.dmp
```
`threadpool` shows all workers running and a long work queue; `clrstack -all` shows many threads in `Task.Wait()` inside the `/block` handler. Each request blocks a thread pool thread for 5 seconds, the pool adds threads slowly, and new requests queue up: **thread pool starvation** caused by sync-over-async. Fix: `await Task.Delay(5000)`.

---

## Interview Questions

### Q1. A .NET API is slow in production. How do you investigate? ⭐

> **Answer:** Start with metrics (`dotnet-counters` or your APM) to classify the problem: CPU, GC, thread pool, exceptions or a slow dependency. Then:
> 1. **High CPU** → `dotnet-trace` during the slowness, look at hot paths in a flame graph.
> 2. **Low CPU, growing thread pool queue** → dump or `dotnet-stack`, look for threads blocked on `.Result`/`.Wait()`/locks.
> 3. **High time in GC** → trace with `gc-verbose` or gcdump to find allocation sources.
> 4. **Slow dependency** → distributed tracing / logs with timings.
> Fix, then measure again.

---

### Q2. What is the difference between dotnet-counters, dotnet-trace and dotnet-dump? ⭐

> **Answer:**

| | dotnet-counters | dotnet-trace | dotnet-dump |
|---|---|---|---|
| What | Live metrics | Events over time | Memory snapshot |
| Best for | First health check | CPU, slowness, event analysis | Leaks, hangs, crashes |
| Overhead | Very low | Low to medium | Pause while writing |
| Output | Console / CSV / JSON | `.nettrace` | `.dmp` / core file |

---

### Q3. How do you find a memory leak in a .NET app? ⭐

> **Answer:** Confirm with counters that the GC heap keeps growing after collections. Take two `dotnet-gcdump`s some time apart and compare which types grow. Then take a `dotnet-dump`, use `dumpheap -stat` / `dumpheap -type` to find instances, and `gcroot` to see the reference chain keeping them alive (static collections, event handlers, unbounded caches, captive dependencies).

---

### Q4. What is thread pool starvation and how do you detect it? ⭐

> **Answer:** All thread pool threads are busy (usually **blocked**, e.g. on `.Result` or `.Wait()`), so new work waits in the queue and the pool adds threads only slowly. Signs: low CPU, rising `ThreadPool Queue Length` and thread count, rising latency. Confirm with a dump (`threadpool`, `clrstack -all`/`pstacks`) showing many threads in the same blocking call. Fix by making the code async end to end.

---

### Q5. What does gcroot show you?

> **Answer:** The chain of references from a GC root (static field, local variable on a thread stack, GC handle) to a given object. It answers "why hasn't the GC collected this?", which is the key question for memory leaks.

---

### Q6. What is the diagnostic port?

> **Answer:** A local IPC channel (named pipe on Windows, Unix domain socket in `/tmp` on Linux) that every .NET Core 3.0+ process opens. The diagnostics tools and `dotnet-monitor` use it to read counters, start traces and request dumps without a debugger. It can be redirected with `DOTNET_DiagnosticPorts` or disabled with `DOTNET_EnableDiagnostics=0`.

---

### Q7. What is the difference between dotnet-dump and dotnet-gcdump?

> **Answer:** `dotnet-dump` captures the whole process (heap, stacks, native memory, depending on type), is large, and is analyzed with SOS commands. `dotnet-gcdump` captures only the managed object graph (types, sizes, references); it is small and easy to compare but has no thread stacks or field values, and it triggers a full GC while collecting.

---

### Q8. How do you capture a dump when a .NET app crashes?

> **Answer:** Set environment variables before the app starts: `DOTNET_DbgEnableMiniDump=1`, `DOTNET_DbgMiniDumpType` (1 Mini, 2 Heap, 3 Triage, 4 Full), and optionally `DOTNET_DbgMiniDumpName` for the path. On crash the runtime writes the dump; analyze it with `dotnet-dump analyze` and `pe` / `clrstack`.

---

### Q9. How do you diagnose a .NET app running in a Kubernetes pod?

> **Answer:** Either `kubectl exec` into the pod and run the tools (installed in a debug image or copied in as single-file builds; the app is often PID 1), or use a `dotnet-monitor` sidecar sharing the diagnostic socket and call its HTTP API (`/dump`, `/trace`, `/gcdump`). Write artifacts to a volume and copy them out with `kubectl cp` or upload them to storage.

---

### Q10. How do you publish custom metrics that dotnet-counters can show?

> **Answer:** Use `System.Diagnostics.Metrics`: create a `Meter` (ideally via `IMeterFactory`), create instruments (`Counter<T>`, `Histogram<T>`, `UpDownCounter<T>`, observable gauges), and record values. View them with `dotnet-counters monitor --counters <MeterName>`, and export the same metrics with OpenTelemetry.

```csharp
var meter = meterFactory.Create("MyApi.Orders");
var placed = meter.CreateCounter<long>("orders.placed");
placed.Add(1);
```

---

### Q11. Why are dumps a security concern?

> **Answer:** A dump contains the process memory: connection strings, tokens, passwords, keys and customer data. Store them in restricted locations, share only with people who need them, delete after use, and prefer `Triage` dumps or gcdumps when full memory isn't needed.

---

### Q12. Which SOS commands do you use most?

> **Answer:**

| Command | Use |
|---|---|
| `dumpheap -stat` | What types fill the heap |
| `gcroot <addr>` | What keeps an object alive |
| `clrstack -all` / `pstacks` | What every thread is doing |
| `threadpool` | Thread pool busy/queued counts |
| `pe` | Print the current exception |
| `syncblk` | Who owns which locks (deadlocks) |

---

Prev: [Object Pooling](04-Object-Pooling.md)

# Processes, Threads and the ThreadPool

## What Is This About?

Every program you run is a **process**, and every process does its work on one or more **threads**. With a single thread, a program can only do one thing at a time: while it downloads a file, the UI freezes; while it handles one web request, the next one waits. To do several things at once, a program needs several threads. Creating threads is expensive, so .NET keeps a **ThreadPool**: a group of ready-made threads that are reused again and again.

This note covers what processes and threads are, how to create your own thread with the `Thread` class, and how the ThreadPool works. Tasks, async/await and `Parallel` (the next notes) are all built on top of these ideas.

| Concept | One-line summary |
|---|---|
| **Process** | A running program with its **own private memory** |
| **Thread** | A path of code execution inside a process. Threads in one process **share memory** |
| **`Thread` class** | Creates a **dedicated** OS thread. Expensive, full control |
| **ThreadPool** | A pool of **reusable** threads managed by .NET. Cheap; used by Tasks |

> **Remember:** A process owns the **memory**; a thread runs the **code**. Threads share the heap, so shared data needs protection. The ThreadPool works like a **database connection pool**: create once, reuse many times.

---

## 1. Process vs Thread

A **process** is an instance of a running program, for example `chrome.exe` or `dotnet MyApi.dll`. The operating system (OS) gives every process its own **virtual memory** (memory no other process can see), its own open files and sockets, and at least one thread.

A **thread** is the unit the OS actually runs on a CPU core. Each thread has its own **stack** (local variables and the chain of method calls), but it shares the **heap** (objects created with `new`) and static fields with all other threads in the same process.

```
+---------------------------- Process (MyApp.exe) ----------------------------+
|  Heap (shared objects)    Static fields    Loaded DLLs    Open files/sockets |
|                                                                             |
|  +-- Thread 1 (Main) --+  +-- Thread 2 --+  +-- Thread 3 (ThreadPool) --+   |
|  |  Stack | Registers  |  | Stack | Regs |  |  Stack | Registers        |   |
|  +---------------------+  +--------------+  +---------------------------+   |
+-----------------------------------------------------------------------------+
```

**Tech example:** Chrome runs each tab as a separate **process**, so one crashing page doesn't kill the browser. Inside one tab, the page's main thread and its worker threads are **threads** that share that tab's memory.

### How the OS runs threads

A CPU core runs **one thread at a time**. The OS **scheduler** gives each thread a small time slice (a few milliseconds), then saves its state and loads another thread. This switch is a **context switch** and it costs CPU time.

| Term | Meaning |
|---|---|
| **Concurrency** | Several tasks in progress at the same time; they may take turns on one core |
| **Parallelism** | Several tasks running at exactly the same instant on different cores |
| **Context switch** | The OS saves one thread's state and loads another |

### Comparison

| | Process | Thread |
|---|---|---|
| Memory | Own private memory | Shares the process memory |
| Creation cost | Heavy | Lighter (but ~1 MB stack reserved on Windows) |
| Communication | Hard: pipes, sockets, files (IPC = inter-process communication) | Easy: read the same object |
| Crash impact | Stays inside that process | Unhandled exception kills the **whole process** |

```csharp
using System.Diagnostics;

Process.Start("notepad.exe");                       // start another program (a new process)

var me = Process.GetCurrentProcess();               // the process running this code
Console.WriteLine($"PID: {me.Id}");                 // process ID given by the OS
Console.WriteLine($"Threads: {me.Threads.Count}");  // how many threads it has right now
Console.WriteLine($"My thread: {Environment.CurrentManagedThreadId}"); // ID of the current thread
```

### Where it's used in real projects

- **Automation / build scripts** start external tools (git, npm, browsers) as separate processes.
- **ASP.NET Core** runs as **one process** and handles each HTTP request on a **thread**, so all requests can share one in-memory cache.

```csharp
var psi = new ProcessStartInfo("git", "status")
{
    RedirectStandardOutput = true                     // capture what git prints
};
using var p = Process.Start(psi)!;                    // run git as a child process
string output = await p.StandardOutput.ReadToEndAsync(); // read its output
await p.WaitForExitAsync();                           // wait until git finishes
```

---

## 2. The `Thread` Class

`System.Threading.Thread` represents **one OS thread**. You give it a method, call `Start()`, and that method runs **at the same time** as the rest of your code. It's the lowest-level way to get concurrency in C#; everything else (ThreadPool, Task, Parallel) is built on it.

### Code: easy way

```csharp
var t = new Thread(() => Console.WriteLine("Hello from another thread")); // prepare, nothing runs yet
t.Start();   // the OS starts running the lambda on a new thread
t.Join();    // the current thread waits here until 't' finishes
Console.WriteLine("Done");
```

### Code: full way

```csharp
var worker = new Thread(DoWork)
{
    Name = "ReportWorker",        // shows up in the debugger and logs
    IsBackground = true           // don't keep the app alive just for this thread
};
worker.Start("monthly-report");   // pass a parameter to DoWork

Console.WriteLine("Main thread keeps running...");
worker.Join(TimeSpan.FromSeconds(5)); // wait at most 5 seconds

static void DoWork(object? arg)
{
    Console.WriteLine($"{Thread.CurrentThread.Name} is building {arg}");
    Thread.Sleep(1000);           // pause THIS thread for 1 second (it does nothing meanwhile)
}
```

### Foreground vs background threads

| Type | Keeps the process alive? | Default for |
|---|---|---|
| **Foreground** | Yes, the app waits for it to finish before exiting | `new Thread(...)` |
| **Background** | No, it is killed when the last foreground thread ends | ThreadPool threads, `IsBackground = true` |

### Thread lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unstarted: new Thread()
    Unstarted --> Running: Start()
    Running --> WaitSleepJoin: Sleep / Join / waiting for a lock
    WaitSleepJoin --> Running: woken up
    Running --> Stopped: method returns
    Stopped --> [*]
```

### Methods explained

| Member | What it does in simple words |
|---|---|
| `new Thread(method)` | Prepares a thread; nothing runs yet |
| `Start()` / `Start(arg)` | Starts running the method on the new thread |
| `Join()` / `Join(timeout)` | "Wait here until that thread is done" |
| `Thread.Sleep(ms)` | Pause the **current** thread (it's blocked and does nothing) |
| `IsBackground` | `true` = don't keep the app alive for this thread |
| `Name` | A label for debugging |
| `Thread.CurrentThread` | The thread running this line of code |
| `ManagedThreadId` | A number that identifies the thread |
| `IsAlive` | `true` while the thread has started and not finished |

> `Thread.Abort()` is **not supported** in .NET 5+. To stop work, use a `CancellationToken` (see [Cancellation](04-Cancellation-Timeouts-and-Async-Exceptions.md)).

### One value per thread: `ThreadLocal<T>`

Sometimes each thread needs its **own copy** of an object that isn't thread-safe:

```csharp
static ThreadLocal<StringBuilder> _buffer = new(() => new StringBuilder()); // factory runs once per thread

_buffer.Value!.Append("x");   // each thread gets and uses its own StringBuilder, no locking needed
```

### Why creating threads yourself is expensive

| Cost | Detail |
|---|---|
| Memory | Each thread reserves ~1 MB of stack on Windows |
| Creation / destruction | Calls into the OS kernel; slow compared to normal method calls |
| Context switches | Too many threads = the CPU spends time switching instead of working |

1,000 requests with 1,000 new threads = ~1 GB of reserved stack and lots of switching. That's why we reuse threads with the **ThreadPool**.

### Where it's used in real projects

A **dedicated thread that runs for the whole life of the app**, for example a loop that reads from a serial port or a hardware device:

```csharp
var listener = new Thread(() =>
{
    while (!_stopRequested)          // loop until the app asks to stop
        ReadFromSerialPort();        // blocking read; fine on a dedicated thread
})
{ IsBackground = true, Name = "SerialListener" };
listener.Start();
```

---

## 3. The ThreadPool

The **ThreadPool** is a set of worker threads that .NET creates once and **reuses**. Instead of creating a thread, you give the pool a small piece of work (a **work item**). A free thread picks it up, runs it, and returns to the pool for the next item. `Task.Run`, async/await continuations, ASP.NET Core requests and `Parallel.For` all run on the ThreadPool.

**Tech comparison:** It works like a **database connection pool**. Opening a DB connection is slow, so ADO.NET keeps opened connections and hands them out again. The ThreadPool does the same with threads.

### How it works internally

```
 Your code                          ThreadPool
 ---------                          ----------
 Task.Run(A) ------------+
 Task.Run(B) ------------+--> [ Global queue: A, B, C ]
 Task.Run(C) ------------+           |
                                     v
                       +-----------+-----------+-----------+
                       | Worker 1  | Worker 2  | Worker 3  |   each worker also has
                       | local q   | local q   | local q   |   its own local queue
                       +-----------+-----------+-----------+
               an idle worker "steals" items from a busy worker's local queue
```

| Part | What it does |
|---|---|
| **Global queue** | Holds work queued from outside the pool |
| **Local queues** | Work created *by* a pool thread (e.g. a child task) goes to that thread's own queue; less locking |
| **Work stealing** | An idle worker takes items from another worker's queue, so all cores stay busy |
| **Thread injection** | Starts with about **one thread per CPU core**. If items stay blocked, it adds threads slowly (roughly 1-2 per second) |
| **I/O completion threads** | A separate group that runs callbacks when disk/network I/O finishes |

> **ThreadPool starvation:** if all pool threads are **blocked** (by `.Result`, `.Wait()`, `Thread.Sleep`, sync I/O), new work waits in the queue, and the pool adds threads only slowly. Under load the app becomes very slow. The fix is async/await, which frees the thread while waiting.

### Code: easy way (modern)

```csharp
await Task.Run(() =>                                  // Task.Run queues work to the ThreadPool
{
    Console.WriteLine(Thread.CurrentThread.IsThreadPoolThread); // True
});
```

### Code: lower level

```csharp
ThreadPool.QueueUserWorkItem(state =>                 // "run this when a worker is free"
{
    Console.WriteLine($"Processing {state}");         // state = "order-42"
}, "order-42");

ThreadPool.GetMinThreads(out int minWorkers, out int minIo);   // threads created instantly on demand
ThreadPool.GetMaxThreads(out int maxWorkers, out int maxIo);   // upper limit
Console.WriteLine($"Min {minWorkers}, Max {maxWorkers}, Now {ThreadPool.ThreadCount}");
```

### Methods explained

| Member | What it does in simple words |
|---|---|
| `QueueUserWorkItem(callback, state)` | "Please run this when a worker is free" |
| `GetMinThreads / SetMinThreads` | How many threads the pool creates **immediately** before it starts adding them slowly |
| `GetMaxThreads / SetMaxThreads` | Upper limit of threads |
| `ThreadCount` | Pool threads that exist right now |
| `PendingWorkItemCount` | Items waiting in the queue (a high number = possible starvation) |
| `CompletedWorkItemCount` | Total items processed so far |

### Step-by-step trace

```
4-core machine: MinThreads = 4

t=0ms   Queue 6 short items          Global queue: [1,2,3,4,5,6]
t=0ms   Workers W1..W4 take 1..4     Global queue: [5,6]
t=5ms   W2 finishes 2, takes 5       Global queue: [6]
t=6ms   W4 finishes 4, takes 6       Global queue: []
t=10ms  All done. The 4 threads stay alive and are REUSED for the next items.
```

### Thread vs ThreadPool

| | `new Thread` | ThreadPool |
|---|---|---|
| Creation cost | Paid every time | Paid once, threads reused |
| Foreground/background | Foreground by default | Always background |
| Control (name, priority, apartment state) | Full | None |
| Best for | Long-running, dedicated work | Many **short** work items |

### Where it's used in real projects

**ASP.NET Core** runs every incoming HTTP request on a ThreadPool thread. Awaiting I/O gives the thread back to the pool so it can serve other requests:

```csharp
app.MapGet("/orders/{id}", async (int id, IOrderService svc) =>
{
    // Running on a ThreadPool thread here.
    var order = await svc.GetAsync(id);  // while the DB works, this thread serves other requests
    return Results.Ok(order);            // continues on any free pool thread
});
```

---

## 4. Which One Should I Use?

```mermaid
flowchart TD
    A[Need work to run off the current thread?] --> B{Is it I/O: HTTP, DB, file?}
    B -- Yes --> C["async/await (no thread used while waiting)"]
    B -- No, CPU work --> D{Runs for the whole app life or needs special thread settings?}
    D -- Yes --> E["new Thread / Task with LongRunning"]
    D -- No, short job --> F["Task.Run (ThreadPool)"]
    F --> G{Same operation on many items?}
    G -- Yes --> H["Parallel.ForEach / PLINQ"]
```

| Need | Use |
|---|---|
| Isolation, separate program, crash safety | **Process** |
| A dedicated thread for hours | **`new Thread`** |
| A short piece of CPU work | **`Task.Run`** (ThreadPool) |
| Waiting for I/O | **async/await** |

---

## 5. Interview Questions

### Q1. What is the difference between a process and a thread?

> **Answer:** A process is a running program with its own isolated memory. A thread is a path of execution inside a process. Threads share the process heap but each has its own stack. Processes are isolated and heavy; threads are lighter but must synchronize access to shared data.

---

### Q2. What is a context switch and why is it expensive?

> **Answer:** The OS pauses one thread, saves its state, and loads another thread onto the core. It costs CPU time and makes CPU caches less effective. Too many threads means more switching and less real work.

---

### Q3. What is the difference between a foreground and a background thread?

> **Answer:** A foreground thread keeps the process alive until it finishes. A background thread is killed when the last foreground thread ends. `new Thread` is foreground by default; ThreadPool threads are always background.

---

### Q4. Why use the ThreadPool instead of creating threads?

> **Answer:** Creating a thread is slow and reserves around 1 MB of stack. The pool reuses threads, keeps their number close to the CPU core count, and balances work with work-stealing queues. It's ideal for many short tasks.

---

### Q5. What is ThreadPool starvation and how do you fix it?

> **Answer:** All pool threads are blocked waiting (`.Result`, `.Wait()`, `Thread.Sleep`), so queued work can't run, and the pool adds new threads only slowly. Fix it by using async/await all the way so threads are released while waiting.

```csharp
var data = http.GetStringAsync(url).Result;    // bad: blocks a pool thread
var data2 = await http.GetStringAsync(url);    // good: frees the thread while waiting
```

---

### Q6. What is work stealing?

> **Answer:** Each pool worker has its own local queue. When a worker has nothing to do, it takes items from another worker's queue. This keeps all cores busy and reduces locking on the global queue.

---

### Q7. Does `Thread.Abort` work in .NET 5+?

> **Answer:** No, it throws `PlatformNotSupportedException`. Killing a thread at a random point can leave data half-updated. Use a `CancellationToken` so the code stops itself at a safe point.

---

### Q8. What is the difference between concurrency and parallelism?

> **Answer:** Concurrency means several tasks are in progress at the same time, possibly taking turns on one core. Parallelism means they run at literally the same instant on different cores. Async I/O gives concurrency without extra threads; `Parallel.For` gives parallelism.

---

### Q9. What happens if an unhandled exception occurs on a worker thread?

> **Answer:** In .NET Core / .NET 5+, an unhandled exception on any thread (`new Thread` or a ThreadPool work item) **terminates the process**. Exceptions inside a `Task` are different: they are stored in the Task and rethrown when you `await` it.

---

### Q10. What is `ThreadLocal<T>` used for?

> **Answer:** It gives each thread its own copy of a value, so no locking is needed. Example: one non-thread-safe buffer per thread. In async code, which can hop between threads, use `AsyncLocal<T>` instead.

---

Up: [Async & Multithreading](README.md) · Next: [Tasks, Task.Run, WhenAll, WhenAny and ValueTask](02-Tasks-WhenAll-WhenAny-and-ValueTask.md)

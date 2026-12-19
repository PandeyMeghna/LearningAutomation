# async/await Internals, ConfigureAwait and Deadlocks

## What Is This About?

`async` and `await` let you write non-blocking code that **reads like normal top-to-bottom code**. Behind the scenes, the compiler rewrites your method into a **state machine** that can pause at each `await` and resume later. A **SynchronizationContext** decides **which thread** the method resumes on. Most real async bugs come from not knowing these two pieces: UI freezes, code that works in a console app but hangs in WPF, and deadlocks caused by `.Result` / `.Wait()`.

This note explains what `async`/`await` do, what the compiler generates, how SynchronizationContext works, what `ConfigureAwait(false)` really changes, and exactly why blocking on async code can deadlock.

| Concept | One-line summary |
|---|---|
| **`async`** | Lets you use `await` in the method; the compiler turns it into a state machine |
| **`await`** | "If the task isn't finished, save my place, return to the caller, resume me later" |
| **State machine** | A compiler-generated struct that remembers where the method paused and its local variables |
| **SynchronizationContext** | Decides **where** the code after `await` runs (e.g. back on the UI thread) |
| **`ConfigureAwait(false)`** | "I don't need the original context; continue on any thread" |
| **Deadlock** | A thread blocks while waiting for code that needs that same thread |

> **Remember:** `await` is a **callback written for you**, not "wait here". The SynchronizationContext is **where that callback runs**. Calling `.Result` on the UI thread blocks the very thread the callback needs, which causes a deadlock.

---

## 1. async/await Basics

`await` pauses a method **without blocking the thread**. While the awaited task is not finished, the method returns to its caller and the thread is free to do other work (handle UI events, serve other requests). When the task finishes, the rest of the method runs.

### What `await` saves you from writing

Before `async`/`await`, you had to write the "rest of the method" as a callback:

```csharp
// Without await: the code after the call goes in a callback (hard to read, hard to handle errors)
Task<int> GetLengthOld(string url)
{
    return _http.GetStringAsync(url)
        .ContinueWith(t => t.Result.Length);   // "when the download finishes, run this"
}

// With await: the compiler builds the callback for you
async Task<int> GetLengthAsync(string url)
{
    string html = await _http.GetStringAsync(url); // method pauses here, thread is released
    return html.Length;                            // runs later, when the download is done
}
```

### Rules of thumb

| Rule | Meaning |
|---|---|
| `async` alone does nothing asynchronous | It only allows `await` and wraps the return value in a Task |
| Code runs **synchronously until the first `await`** of an unfinished task | The caller's thread runs that part |
| Awaiting an already finished task continues **immediately** | No pause, no thread switch |
| Return types | `Task`, `Task<T>`, `ValueTask<T>`, `IAsyncEnumerable<T>`, `void` (event handlers only) |
| Async all the way | If you call an async method, your method should be async too, up to the top |

```csharp
async Task ShowThreadsAsync()
{
    Console.WriteLine($"Before: thread {Environment.CurrentManagedThreadId}"); // caller's thread
    await Task.Delay(500);                                                      // pause, thread is freed
    Console.WriteLine($"After: thread {Environment.CurrentManagedThreadId}");  // may be a different thread
}
```

---

## 2. The State Machine (What the Compiler Generates)

When you mark a method `async`, the compiler doesn't keep it as one method. It creates:

1. A small **stub method** with your method's signature. It creates the state machine, starts it, and returns its Task.
2. A **struct** that holds:
   - `state`: a number saying **where** the method is (`-1` = running, `0` = paused at the 1st await, `1` = paused at the 2nd, `-2` = finished).
   - Your **local variables**, moved into fields so they survive while the method is paused.
   - A **builder** (`AsyncTaskMethodBuilder`) that creates and completes the returned Task.
   - `MoveNext()`: your method body, cut into pieces at each `await`, with a `switch` on `state`.

### Simplified version

Your code:

```csharp
async Task<int> SumAsync()
{
    int a = await GetAAsync();
    int b = await GetBAsync();
    return a + b;
}
```

Roughly what the compiler generates:

```csharp
struct SumAsyncStateMachine : IAsyncStateMachine
{
    public int state;                          // where we are
    public AsyncTaskMethodBuilder<int> builder; // owns the Task<int> returned to the caller
    int a, b;                                  // local variables became fields
    TaskAwaiter<int> awaiter;

    public void MoveNext()
    {
        try
        {
            if (state == -1)                                   // first run
            {
                awaiter = GetAAsync().GetAwaiter();
                if (!awaiter.IsCompleted)                      // not finished yet?
                {
                    state = 0;                                 // remember: paused at await #1
                    builder.AwaitUnsafeOnCompleted(ref awaiter, ref this); // call MoveNext again when done
                    return;                                    // leave: the thread is free
                }
            }
            if (state <= 0)                                    // resumed after await #1
            {
                a = awaiter.GetResult();                       // get the value (or throw its exception)
                awaiter = GetBAsync().GetAwaiter();
                if (!awaiter.IsCompleted)
                {
                    state = 1;                                 // paused at await #2
                    builder.AwaitUnsafeOnCompleted(ref awaiter, ref this);
                    return;
                }
            }
            b = awaiter.GetResult();                           // resumed after await #2
            state = -2;                                        // finished
            builder.SetResult(a + b);                          // complete the Task<int>
        }
        catch (Exception ex)
        {
            state = -2;
            builder.SetException(ex);                          // the Task becomes Faulted
        }
    }
    public void SetStateMachine(IAsyncStateMachine sm) { }
}
```

### Step-by-step trace

```
Caller calls SumAsync()
 state=-1  MoveNext(): call GetAAsync() -> not finished
 state=0   register "call MoveNext when done", RETURN unfinished Task<int> to caller (thread free)
 ...GetAAsync finishes...
 state=0   MoveNext(): a = 10; call GetBAsync() -> not finished
 state=1   register callback, return (thread free)
 ...GetBAsync finishes...
 state=1   MoveNext(): b = 20; SetResult(30)
 state=-2  Task<int> is RanToCompletion with 30; whoever awaited it resumes
```

### Key facts

| Fact | Why it matters |
|---|---|
| In Release builds the state machine is a **struct**, moved to the heap only if the method really pauses | Methods that finish without pausing are cheap |
| Exceptions are **caught** and stored in the Task | They appear when you `await` the Task, not when you call the method |
| Anything with a `GetAwaiter()` method can be awaited | `Task`, `ValueTask`, `Task.Yield()`, custom awaitables |
| `ExecutionContext` flows across awaits | `AsyncLocal<T>` values and culture follow your logical flow |

---

## 3. SynchronizationContext

A `SynchronizationContext` is an object that answers one question: **"where should this piece of code run?"** When you `await`, the current context is captured, and the code after the `await` is sent back to it.

### Why it exists

UI frameworks have a strict rule: **only the UI thread may change UI controls**. Without a context, the code after `await` could run on a random pool thread, and `label.Text = ...` would throw `InvalidOperationException` (cross-thread access).

**Tech comparison:** Before async/await, you had to switch back to the UI thread by hand with `Control.Invoke` (WinForms) or `Dispatcher.Invoke` (WPF). The SynchronizationContext makes `await` do this switch for you automatically:

```csharp
// Old way: switch back to the UI thread manually
Task.Run(() =>
{
    var data = LoadData();                           // runs on a pool thread
    this.Invoke(() => grid.DataSource = data);       // manually go back to the UI thread
});

// With await: the captured UI context does the switch
var data = await Task.Run(() => LoadData());         // runs on a pool thread
grid.DataSource = data;                              // automatically back on the UI thread
```

### How it works

1. On `await` of an unfinished task, the awaiter saves `SynchronizationContext.Current`.
2. When the task finishes, the continuation (the `MoveNext` call) is **posted** to that context.
3. If there was no context (`null`), the continuation runs on a **ThreadPool thread**.

```mermaid
sequenceDiagram
    participant UI as UI thread
    participant OS as Network / OS
    participant Pool as ThreadPool
    UI->>OS: start HTTP request
    UI->>UI: await: save UI context, return (UI stays responsive)
    OS-->>Pool: data arrived
    Pool->>UI: context.Post(continuation)
    UI->>UI: continuation runs: label.Text = data
```

### Context by app type

| App type | `SynchronizationContext.Current` | Code after `await` runs on |
|---|---|---|
| WinForms / WPF / MAUI | UI context | The **UI thread** |
| Old ASP.NET (.NET Framework) | `AspNetSynchronizationContext` | One request thread at a time |
| **ASP.NET Core** | **null** | Any ThreadPool thread |
| Console app, worker service | **null** | Any ThreadPool thread |

### Methods explained

| Member | What it does |
|---|---|
| `SynchronizationContext.Current` | The context of the current thread (`null` if none) |
| `Post(callback, state)` | Queue the callback to run on that context, **without waiting** (used by await) |
| `Send(callback, state)` | Run the callback on that context and **wait** until it finishes |
| `SetSynchronizationContext(ctx)` | Install a context on the current thread |

---

## 4. ConfigureAwait(false)

`ConfigureAwait(false)` tells one `await`: **don't capture the SynchronizationContext**. When the task finishes, the rest of the method continues on whatever thread is available (usually a ThreadPool thread), instead of going back to the UI thread.

```csharp
public async Task<Report> BuildReportAsync()
{
    var raw = await _http.GetStringAsync(url).ConfigureAwait(false); // resume on a pool thread
    var report = Parse(raw);                 // heavy parsing does NOT run on the UI thread
    await File.WriteAllTextAsync(path, report.ToString()).ConfigureAwait(false);
    return report;
}
```

### Why use it

| Benefit | Explanation |
|---|---|
| **Performance** | No need to go back to the UI thread after every await |
| **Avoids deadlocks** | If a caller blocks with `.Result` on the UI thread, your code doesn't need that blocked thread |
| **UI thread stays free** | Work after the await doesn't run on the UI thread |

### When to use it

| Where | Use `ConfigureAwait(false)`? |
|---|---|
| **Library code** (NuGet package, shared DLL) | **Yes**, on every await |
| **UI code** that touches controls after the await | **No**, you need the UI thread |
| **ASP.NET Core** / console app code | Not needed (there's no context); harmless |

### Common misunderstandings

```csharp
// 1. It affects only the await it's attached to
await A().ConfigureAwait(false);
await B();                      // this await captures the context again (if there is one)

// 2. After ConfigureAwait(false) you may be on a pool thread: don't touch UI controls
await LoadAsync().ConfigureAwait(false);
label.Text = "done";            // InvalidOperationException in WinForms/WPF

// 3. If the task is already finished, nothing changes: the code just continues on the same thread
```

| Call | Returns to the captured context? |
|---|---|
| `await task` | Yes (default) |
| `await task.ConfigureAwait(true)` | Yes |
| `await task.ConfigureAwait(false)` | **No** |

---

## 5. Deadlocks from `.Result` / `.Wait()`

This is the most famous async bug. It happens when code **blocks** a thread to wait for an async method (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`), while that async method needs **the same thread** to finish. Neither side can move.

### The problem

```csharp
// WinForms / WPF button click
private void Button_Click(object sender, EventArgs e)
{
    string data = GetDataAsync().Result;   // UI thread blocks here... forever
    label.Text = data;
}

private async Task<string> GetDataAsync()
{
    await Task.Delay(1000);                // captures the UI context
    return "done";                         // must run on the UI thread, which is blocked
}
```

### Step-by-step

```mermaid
sequenceDiagram
    participant UI as UI thread
    participant M as GetDataAsync
    UI->>M: call GetDataAsync()
    M->>M: await Task.Delay: save UI context, return unfinished Task
    UI->>UI: .Result: UI thread BLOCKS
    M-->>UI: delay done: post "return done" to the UI context
    Note over UI,M: UI thread is blocked, so "return done" never runs. Task never finishes. DEADLOCK
```

1. The UI thread calls `GetDataAsync()`, which runs until `await Task.Delay` and returns an unfinished Task.
2. The UI thread calls `.Result` and **blocks**, waiting for that Task.
3. The delay finishes. The rest of the method (`return "done"`) is **posted to the UI context**.
4. The UI context can only run it on the UI thread, which is **blocked** in step 2.
5. Each one waits for the other forever.

### Why it doesn't deadlock in ASP.NET Core or console apps

There's no SynchronizationContext, so the rest of the method runs on any free pool thread and the Task finishes. But blocking still **wastes a thread**, and under load it causes **ThreadPool starvation**. Still avoid it.

### Fixes (best first)

```csharp
// 1. BEST: async all the way
private async void Button_Click(object sender, EventArgs e) // async void is OK for event handlers
{
    label.Text = await GetDataAsync();                      // no blocking, no deadlock
}

// 2. In library code: ConfigureAwait(false) on every await
private async Task<string> GetDataAsync()
{
    await Task.Delay(1000).ConfigureAwait(false);           // doesn't need the UI thread to continue
    return "done";
}

// 3. LAST RESORT, when the caller truly can't be async:
//    run it on the pool (no context there), then block
string data = Task.Run(() => GetDataAsync()).GetAwaiter().GetResult();
```

### Blocking calls to avoid in async code

| Avoid | Use instead |
|---|---|
| `task.Result`, `task.Wait()` | `await task` |
| `Task.WaitAll(...)` | `await Task.WhenAll(...)` |
| `Task.WaitAny(...)` | `await Task.WhenAny(...)` |
| `Thread.Sleep(ms)` | `await Task.Delay(ms)` |
| `lock` around an `await` | `SemaphoreSlim.WaitAsync()` (see [Synchronization](05-Locks-Semaphores-Interlocked-and-volatile.md)) |

> Since C# 7.1 you can write `static async Task Main()`, so console apps never need `.Result` at the top.

### `.Result` vs `.GetAwaiter().GetResult()`

| | `.Result` / `.Wait()` | `.GetAwaiter().GetResult()` |
|---|---|---|
| Blocks the thread? | Yes | Yes |
| Can deadlock? | Yes | Yes |
| Exception thrown | `AggregateException` wrapping the real one | The **real** exception |

### Where it's used in real projects

When **migrating legacy code**, an old synchronous interface (`IRepository.Get()`) often has to call a new async client. The right fix is to make the interface async. Until then, use `Task.Run(...).GetAwaiter().GetResult()` as a temporary bridge, and turn on analyzers (e.g. VSTHRD002 from `Microsoft.VisualStudio.Threading.Analyzers`) to flag `.Result` / `.Wait()` in code review.

---

## 6. Which One Should I Use?

```mermaid
flowchart TD
    A[Writing an await] --> B{Is this reusable library code?}
    B -- Yes --> C["ConfigureAwait(false)"]
    B -- No --> D{UI app and you touch the UI after the await?}
    D -- Yes --> E[plain await]
    D -- No --> F["plain await (ASP.NET Core / console have no context)"]
    G[Need an async result in sync code?] --> H{Can the caller become async?}
    H -- Yes --> I[Make it async all the way]
    H -- No --> J["Task.Run(() => XAsync()).GetAwaiter().GetResult() as a last resort"]
```

---

## 7. Interview Questions

### Q1. What does the compiler generate for an `async` method?

> **Answer:** A stub method that creates and starts a state machine struct and returns its Task. The struct stores the current state (which await it's paused at), local variables as fields, the awaiter, and a builder. `MoveNext()` holds the method body split at each `await`.

---

### Q2. Does `await` create a new thread?

> **Answer:** No. `await` registers a callback and returns. For I/O there's no thread at all while waiting. The callback later runs on the captured SynchronizationContext or on a ThreadPool thread.

---

### Q3. What happens when you `await` a task that's already finished?

> **Answer:** The method continues immediately on the same thread. Nothing is paused and nothing is scheduled.

---

### Q4. What is a SynchronizationContext?

> **Answer:** An object that decides where code runs. UI frameworks install one that sends work to the UI thread. `await` captures it and runs the rest of the method there. ASP.NET Core and console apps have none, so code resumes on the ThreadPool.

---

### Q5. What does `ConfigureAwait(false)` do and when should you use it?

> **Answer:** It tells that `await` not to capture the SynchronizationContext, so the rest of the method runs on a pool thread. Use it in library code for performance and to avoid deadlocks. Don't use it in UI code that updates controls afterwards.

---

### Q6. Explain the `.Result` deadlock.

> **Answer:** On a thread with a single-threaded context (UI, old ASP.NET), `.Result` blocks that thread. The awaited method wants to resume on that same context, so it can't run. The task never finishes and `.Result` never returns.

| Step | UI thread | Async method |
|---|---|---|
| 1 | Calls the method | Runs to the first await, saves the context |
| 2 | Blocks on `.Result` | Waiting for I/O |
| 3 | Still blocked | I/O done, posts the rest to the UI context |
| 4 | Still blocked | Can't run: deadlock |

---

### Q7. Why doesn't the same code deadlock in ASP.NET Core?

> **Answer:** ASP.NET Core has no SynchronizationContext, so the rest of the method runs on any free pool thread. Blocking is still bad because it wastes threads and can cause ThreadPool starvation.

---

### Q8. Why does `await` throw the real exception, but `.Result` throws `AggregateException`?

> **Answer:** A Task stores errors in an `AggregateException` because it can hold several. `.Result` / `.Wait()` throw that wrapper. `await` unwraps it and rethrows the first inner exception with its original stack trace.

---

### Q9. Can you use `await` inside a `lock`?

> **Answer:** No, it's a compile error. A lock belongs to one thread, and after `await` the method may continue on another thread that can't release it. Use `SemaphoreSlim(1,1)` with `await WaitAsync()` and `Release()` in `finally`.

---

### Q10. When can you remove `async`/`await` and just return the Task?

> **Answer:** When the method only returns another task, with no `using`, `try/catch` or code after the call. It saves creating a state machine. With `using`, removing `await` disposes the object before the task finishes.

```csharp
public Task<string> GetAsync() => _http.GetStringAsync(_url);   // OK: nothing else to do
```

---

### Q11. What flows across an await: SynchronizationContext or ExecutionContext?

> **Answer:** The **ExecutionContext** (AsyncLocal values, culture) always flows with your code. The **SynchronizationContext** is captured only to decide where to resume, and `ConfigureAwait(false)` turns that off.

---

Prev: [Tasks, Task.Run, WhenAll, WhenAny and ValueTask](02-Tasks-WhenAll-WhenAny-and-ValueTask.md) · Up: [Async & Multithreading](README.md) · Next: [Cancellation, Timeouts and Async Exceptions](04-Cancellation-Timeouts-and-Async-Exceptions.md)

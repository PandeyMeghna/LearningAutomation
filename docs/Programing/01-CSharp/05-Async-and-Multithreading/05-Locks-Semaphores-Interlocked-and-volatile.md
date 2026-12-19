# lock, Monitor, Mutex, Semaphore, SemaphoreSlim, Interlocked and volatile

## What Is This About?

When several threads read and write the **same data** at the same time, results become wrong in random, hard-to-reproduce ways. This is called a **race condition**. **Synchronization primitives** are the tools that control how threads access shared data. Some let only **one** thread in at a time (`lock`, `Monitor`, `Mutex`), some let up to **N** threads in (`Semaphore`, `SemaphoreSlim`), and `Interlocked` makes a single operation **atomic** (all-or-nothing) without any lock. `volatile` solves a different problem: the compiler and CPU **caching or reordering** reads and writes.

This note explains race conditions and then each primitive: how it works, its main methods, when to use it, and common traps like deadlocks and `await` inside a lock.

| Tool | Lets in | Across processes? | Works with `await`? | Speed |
|---|---|---|---|---|
| `lock` / `Monitor` | 1 thread | No | No | Fast |
| `Mutex` | 1 thread | **Yes** (named) | No | Slow (OS kernel call) |
| `Semaphore` | N threads | **Yes** (named) | No | Slow (OS kernel call) |
| `SemaphoreSlim` | N threads | No | **Yes** (`WaitAsync`) | Fast |
| `Interlocked` | One atomic operation | No | Not needed (never waits) | Fastest |
| `volatile` | Visibility only, **not** atomicity | No | Not needed | Fastest |

> **Remember:** `lock` = a **row lock in a database**: one writer at a time. `Mutex` = a **lock file** that other programs can see. `SemaphoreSlim` = a **connection pool** with N slots. `Interlocked` = SQL `UPDATE ... SET count = count + 1`: done in one step. `volatile` = "don't use a stale **cached** value".

---

## 1. Race Conditions

A **race condition** happens when the result depends on the timing of threads. The classic example is a shared counter:

```csharp
int counter = 0;
Parallel.For(0, 1_000_000, _ => counter++);  // 1,000,000 increments on many threads
Console.WriteLine(counter);                  // expected 1,000,000; prints e.g. 612,483
```

`counter++` looks like one step but it's **three**: read, add 1, write. Two threads can interleave:

```
Thread A                     Thread B                 counter
read counter (5)                                       5
                             read counter (5)          5
write 5 + 1 = 6                                        6
                             write 5 + 1 = 6           6   <- one increment LOST
```

Code that must be run by only one thread at a time is called a **critical section**. The tools below protect it.

---

## 2. lock and Monitor

`lock (obj) { ... }` lets **only one thread at a time** run the block. Other threads **wait** until the first one leaves. `lock` is C# shorthand for the `Monitor` class (`Monitor.Enter` / `Monitor.Exit`).

**Tech comparison:** Like a **row lock in a database transaction**: while one transaction updates a row, others trying to update it wait until it commits.

### How it works internally

- Any .NET object can be used as the lock; .NET stores the lock info in the object's header.
- `Monitor.Enter` first **spins** briefly (retries in a tight loop, which is cheap if the lock is freed quickly), then puts the thread to sleep if the lock is still taken.
- The lock is **owned by the thread** that took it; only that thread can release it.
- It is **re-entrant**: the same thread can enter again without blocking itself.

### Code

```csharp
private readonly object _gate = new();   // private object used only for locking
private int _counter;

public void Increment()
{
    lock (_gate)                         // only one thread at a time past this line
    {
        _counter++;                      // safe now
    }                                    // lock released here, even if an exception occurs
}
```

What the compiler turns `lock` into:

```csharp
bool taken = false;
try
{
    Monitor.Enter(_gate, ref taken);     // wait for the lock
    _counter++;
}
finally
{
    if (taken) Monitor.Exit(_gate);      // always released
}
```

**.NET 9+** adds a dedicated `System.Threading.Lock` type, which is faster. The `lock` keyword uses it automatically:

```csharp
private readonly Lock _lock = new();
lock (_lock) { _counter++; }
```

### Methods explained: `Monitor`

| Method | What it does in simple words |
|---|---|
| `Enter(obj)` | Take the lock; wait if another thread has it |
| `TryEnter(obj, timeout)` | Try to take it; give up after the timeout (returns `true`/`false`) |
| `Exit(obj)` | Release the lock |
| `Wait(obj)` | Release the lock and sleep until another thread calls `Pulse`, then take it back |
| `Pulse(obj)` / `PulseAll(obj)` | Wake one / all threads sleeping in `Wait` |
| `IsEntered(obj)` | Does the current thread hold this lock? |

### Rules

| Do | Don't |
|---|---|
| Lock on a **private readonly object** | `lock (this)` or `lock ("text")`: other code can lock the same object |
| Keep the locked block **short** | Do HTTP calls, file I/O or slow work inside |
| Take several locks in the **same order** everywhere | Take A then B in one place and B then A in another |
| | `await` inside a `lock` (compile error; use `SemaphoreSlim`) |

### Deadlock with two locks

```csharp
// Thread 1                      // Thread 2
lock (a) {                       lock (b) {
    lock (b) { ... }                 lock (a) { ... }   // each holds one lock and waits for the other
}                                }
```

Fix: always take locks in the same order (`a` then `b`), or use `TryEnter` with a timeout.

### Where it's used in real projects

Protecting a shared **in-memory dictionary or counter** inside a singleton service:

```csharp
public sealed class HitCounter
{
    private readonly object _gate = new();
    private readonly Dictionary<string, int> _hits = new();

    public void Hit(string page)
    {
        lock (_gate) _hits[page] = _hits.GetValueOrDefault(page) + 1; // read + write as one step
    }
}
```

---

## 3. Mutex

A `Mutex` (short for **mut**ual **ex**clusion) is a lock provided by the **operating system**. Like `lock`, only one thread can own it. The difference: a **named** Mutex is visible to **all processes** on the machine, so it can coordinate separate programs.

**Tech comparison:** Like git's `.git/index.lock` file: while one git command runs, a second git process sees the lock and refuses to run.

### Code

```csharp
// Allow only one running copy of the app
using var mutex = new Mutex(initiallyOwned: true, name: @"Global\MyCompany.MyApp", out bool createdNew);

if (!createdNew)                      // another process already created this mutex
{
    Console.WriteLine("App is already running.");
    return;
}
Console.WriteLine("Running... press Enter to exit");
Console.ReadLine();
mutex.ReleaseMutex();                 // give it back when done
```

### Methods explained

| Member | What it does |
|---|---|
| `new Mutex(initiallyOwned, name, out createdNew)` | Create or open a named mutex |
| `WaitOne()` / `WaitOne(timeout)` | Take ownership; wait if another thread/process owns it |
| `ReleaseMutex()` | Give it back. Must be called by the thread that owns it |
| `Mutex.TryOpenExisting(name, out m)` | Open a mutex created by another process |
| `AbandonedMutexException` | Thrown to the next waiter if the owner died without releasing |

> Name prefix `Global\` = visible to all user sessions; `Local\` (default) = current session only.

### Where it's used in real projects

- **Single-instance desktop apps** (tray tools, updaters).
- **Two console tools** that write the same local file must not write at the same time.

---

## 4. Semaphore and SemaphoreSlim

A **semaphore** keeps a **count of free slots**. `Wait` takes a slot (count - 1) and waits if the count is 0. `Release` gives a slot back (count + 1). So it limits **how many** threads can be inside at once, not just one.

- **`SemaphoreSlim`**: lightweight, inside one process, and supports **`await WaitAsync()`**. Use this most of the time.
- **`Semaphore`**: an OS kernel object; can be **named** to work across processes. Slower.

**Tech comparison:** Like a **database connection pool** with `Max Pool Size = 3`. Three requests get a connection; the fourth waits until one is returned.

### Step-by-step trace

```
new SemaphoreSlim(3)          CurrentCount = 3   inside: []
A: Wait()                     CurrentCount = 2   inside: [A]
B: Wait()                     CurrentCount = 1   inside: [A, B]
C: Wait()                     CurrentCount = 0   inside: [A, B, C]
D: Wait()  -> waits           CurrentCount = 0   inside: [A, B, C]   waiting: [D]
A: Release()                  CurrentCount = 0   inside: [B, C, D]   (D gets A's slot)
B: Release()                  CurrentCount = 1   inside: [C, D]
```

### Code: async lock (1 slot)

`SemaphoreSlim(1, 1)` is the async-friendly replacement for `lock`, because `await` is allowed inside it:

```csharp
private readonly SemaphoreSlim _fileLock = new(1, 1);   // 1 free slot, max 1

public async Task SaveAsync(string json)
{
    await _fileLock.WaitAsync();          // take the slot (waits without blocking a thread)
    try
    {
        await File.WriteAllTextAsync("data.json", json); // await is allowed here
    }
    finally
    {
        _fileLock.Release();              // ALWAYS release in finally
    }
}
```

### Code: limit to N at a time

```csharp
private readonly SemaphoreSlim _throttle = new(5, 5);   // at most 5 calls at once

public async Task<string> CallApiAsync(string url)
{
    await _throttle.WaitAsync();          // the 6th caller waits here
    try   { return await _http.GetStringAsync(url); }
    finally { _throttle.Release(); }      // let the next caller in
}
```

### Methods explained

| Member | What it does in simple words |
|---|---|
| `new SemaphoreSlim(initial, max)` | Create with `initial` free slots, at most `max` |
| `Wait()` / `Wait(timeout)` | Take a slot; **block** the thread if none is free |
| `WaitAsync()` / `WaitAsync(timeout, ct)` | Take a slot; **await** without blocking if none is free |
| `Release()` / `Release(n)` | Give back 1 (or n) slots and wake waiters |
| `CurrentCount` | Free slots right now |
| `new Semaphore(initial, max, name)` + `WaitOne()` / `Release()` | Same idea for the cross-process `Semaphore` (e.g. max 2 exports on the whole machine) |

### `lock` vs `SemaphoreSlim(1,1)`

| | `lock` | `SemaphoreSlim(1,1)` |
|---|---|---|
| Owned by a thread | Yes | **No** (any thread can `Release`) |
| Same thread can enter twice | Yes | **No**, it would wait for itself forever |
| `await` inside | Not allowed | Allowed |
| Released automatically | Yes | **No**, use `try/finally` |

### Where it's used in real projects

- **Throttling** calls to a rate-limited external API.
- **Refreshing a shared auth token** so only one caller refreshes it while others wait:

```csharp
await _refreshLock.WaitAsync();
try
{
    if (_token is null || _token.IsExpired)       // check again: another caller may have refreshed it
        _token = await _auth.FetchTokenAsync();
    return _token;
}
finally { _refreshLock.Release(); }
```

---

## 5. Interlocked

`Interlocked` is a static class of **atomic** operations on a single variable (`int`, `long`, object references). Atomic means the read-modify-write happens as **one indivisible step**, so no other thread can see or cause a half-done state. It uses special CPU instructions, so there is **no lock and no waiting**.

**Tech comparison:** Like SQL `UPDATE Stats SET Count = Count + 1`, which the database does in one step, instead of `SELECT Count` and then `UPDATE ... SET Count = 6` from your code (two steps, so updates can get lost).

### Code

```csharp
private int _requestCount;

public void OnRequest()
{
    Interlocked.Increment(ref _requestCount);   // atomic ++ ; safe from any number of threads
}
```

`CompareExchange` means: **"set it to the new value only if it still has the value I expect"**.

```csharp
private int _state;   // 0 = idle, 1 = running

public bool TryStart()
{
    // If _state is 0, set it to 1. It always returns the value _state had BEFORE.
    int before = Interlocked.CompareExchange(ref _state, 1, 0);
    return before == 0;                         // true only for the one thread that changed it
}
```

### CompareExchange trace

```
_state = 0
Thread A: CompareExchange(ref _state, 1, 0) -> 0 equals expected 0, sets 1, returns 0  => A started
Thread B: CompareExchange(ref _state, 1, 0) -> 1 is not 0, no change,  returns 1       => B refused
```

### Methods explained

| Method | What it does in simple words | Returns |
|---|---|---|
| `Increment(ref x)` | `x++` atomically | New value |
| `Decrement(ref x)` | `x--` atomically | New value |
| `Add(ref x, n)` | `x += n` atomically | New value |
| `Exchange(ref x, v)` | Set `x = v` atomically | **Old** value |
| `CompareExchange(ref x, v, expected)` | If `x == expected`, set `x = v` | **Old** value |
| `Read(ref long x)` | Safe read of a 64-bit value on 32-bit systems | Value |

### Where it's used in real projects

- **Metrics counters** (requests served, errors) in busy services.
- **"Run only once" guards**, e.g. a `Dispose` that must not run twice:

```csharp
private int _disposed;   // 0 = not disposed, 1 = disposed

public void Dispose()
{
    if (Interlocked.Exchange(ref _disposed, 1) == 1) return; // old value was 1: already done
    _connection.Close();                                     // runs only once
}
```

---

## 6. volatile

`volatile` is a keyword on a field that tells the compiler and CPU: **always read and write this field in main memory, in program order**. It solves a **visibility** problem, not a locking problem.

### The problem

For speed, the JIT compiler may keep a field's value in a CPU register, and the CPU may reorder reads and writes. With one thread you never notice. With several threads, one thread may **never see** another thread's update:

```csharp
private bool _stop;                         // NOT volatile

public void Run()
{
    while (!_stop) { }                      // Release build: JIT may read _stop only ONCE -> infinite loop
    Console.WriteLine("Stopped");
}
public void Stop() => _stop = true;         // called from another thread
```

**Tech comparison:** Like a service that loaded a config value into a local cache at startup and never re-reads it, so it never sees changes. `volatile` forces a fresh read every time.

### Fix

```csharp
private volatile bool _stop;                // every read now gets the latest value
```

Or use the `Volatile` class only where needed:

```csharp
private bool _ready;
private int _data;

// Thread 1 (writer)
_data = 42;
Volatile.Write(ref _ready, true);           // _data is written BEFORE _ready, guaranteed

// Thread 2 (reader)
if (Volatile.Read(ref _ready))              // fresh read
    Console.WriteLine(_data);               // guaranteed to print 42
```

### What `volatile` guarantees

| Guarantee | Meaning |
|---|---|
| **Fresh reads** | Every read goes to memory, not a cached copy |
| **No reordering** around the access | Writes before a volatile write stay before it; reads after a volatile read stay after it |
| **NOT atomic** | `volatileField++` is still read + add + write, so **still a race**. Use `Interlocked` |

> Code protected by `lock` or `Interlocked` doesn't need `volatile`; they already include these guarantees. For stop signals, `CancellationToken` is the modern choice.

---

## 7. Other Primitives (Quick Reference)

| Type | What it does | Use for |
|---|---|---|
| `ReaderWriterLockSlim` | Many readers **or** one writer | Caches that are read much more than written |
| `ManualResetEventSlim` | A gate: `Set()` opens it for everyone, `Reset()` closes it | "Wait until initialization is done" |
| `CountdownEvent` | Opens when a count reaches zero | Wait for N workers to finish |
| `Lazy<T>` | Thread-safe one-time creation | Singletons, expensive objects |
| Concurrent collections | Thread-safe collections | See [Concurrent Collections](../04-Collections-and-Generics/06-Concurrent-Immutable-and-Time-Complexity.md) |

---

## 8. Which One Should I Use?

```mermaid
flowchart TD
    A[Shared data used by many threads] --> B{Just a counter, flag or single swap?}
    B -- Yes --> C[Interlocked]
    B -- No --> D{Need await inside the protected code?}
    D -- Yes --> E["SemaphoreSlim(1,1) + WaitAsync"]
    D -- No --> F{Across processes?}
    F -- Yes --> G["Named Mutex (1) / named Semaphore (N)"]
    F -- No --> H{Limit to N at a time?}
    H -- Yes --> I["SemaphoreSlim(N)"]
    H -- No --> J["lock (or Lock on .NET 9+)"]
```

| Situation | Best choice |
|---|---|
| Increment a shared counter | `Interlocked.Increment` |
| Protect a dictionary update in sync code | `lock` or `ConcurrentDictionary` |
| Protect code that contains `await` | `SemaphoreSlim(1,1)` |
| Max 10 concurrent API calls | `SemaphoreSlim(10)` |
| Single-instance app | Named `Mutex` |
| Lazy singleton | `Lazy<T>` |

---

## 9. Interview Questions

### Q1. What is a race condition?

> **Answer:** A bug where the result depends on the timing of threads using shared data. Example: two threads doing `count++` both read the same old value, so one increment is lost. Fix it with a lock, `Interlocked`, or by not sharing mutable data.

---

### Q2. What does `lock` compile to?

> **Answer:** `Monitor.Enter(obj, ref taken)` in a `try`, and `Monitor.Exit(obj)` in `finally`. So the lock is always released, even when an exception is thrown.

---

### Q3. Why shouldn't you `lock(this)` or lock on a string?

> **Answer:** Other code can lock the same object (`this` is visible outside the class, and identical string literals are the same object app-wide). That can cause unexpected waiting or deadlocks. Lock on a `private readonly object`.

---

### Q4. Why can't you use `await` inside a `lock`?

> **Answer:** A Monitor lock belongs to one thread and must be released by it. After `await`, the method may continue on another thread, which can't release it. The compiler blocks this. Use `SemaphoreSlim.WaitAsync()` with `Release()` in `finally`.

---

### Q5. What is the difference between `lock` and `Mutex`?

> **Answer:** `lock` is fast and works only inside one process. `Mutex` is an OS kernel object: slower, but a named Mutex works across processes, and it detects when the owner died (`AbandonedMutexException`).

---

### Q6. What is the difference between `Semaphore` and `SemaphoreSlim`?

> **Answer:** `Semaphore` is an OS kernel object that can be named and shared across processes. `SemaphoreSlim` is a lightweight in-process version that supports `WaitAsync`. Use `SemaphoreSlim` unless you need cross-process.

---

### Q7. How is a semaphore different from a lock?

> **Answer:** A lock lets exactly one thread in, is owned by it, and the same thread can re-enter. A semaphore lets up to N in, has no owner (any thread can release), and is not re-entrant.

---

### Q8. When is `Interlocked` better than `lock`?

> **Answer:** For simple updates of one variable (counters, flags, swapping a reference). It's faster because it uses a single CPU instruction and never waits. If several variables must change together, use a lock.

---

### Q9. Does `volatile` make `x++` thread-safe?

> **Answer:** No. `volatile` only makes sure every thread sees the latest value and that accesses are not reordered. `x++` is still three steps (read, add, write) and can lose updates. Use `Interlocked.Increment`.

---

### Q10. What is a deadlock and how do you prevent it?

> **Answer:** Two threads each hold something the other needs, so both wait forever. Prevent it by taking locks in the same order everywhere, keeping locked code short, using timeouts (`TryEnter`, `WaitOne(timeout)`), and never blocking on async code with `.Result`.

---

Prev: [Cancellation, Timeouts and Async Exceptions](04-Cancellation-Timeouts-and-Async-Exceptions.md) · Up: [Async & Multithreading](README.md) · Next: [Parallel.For / ForEach, PLINQ and the TPL](06-Parallel-PLINQ-and-TPL.md)

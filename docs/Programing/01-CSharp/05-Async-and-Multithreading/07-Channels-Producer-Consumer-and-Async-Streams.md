# Channels, Producer-Consumer and Async Streams (IAsyncEnumerable)

## What Is This About?

Many systems have one part that **creates** work (incoming orders, log lines, uploaded files) and another part that **processes** it, often at a different speed. The **producer-consumer pattern** puts a **queue** between them, so each side works at its own pace. In modern .NET, the best async-friendly in-memory queue is **`System.Threading.Channels`**.

A related need is returning a **sequence of items that arrive over time**, such as pages from an API or rows from a database. `Task<List<T>>` makes the caller wait for everything, and `IEnumerable<T>` can't `await`. **`IAsyncEnumerable<T>`** (async streams) lets you produce and consume items one by one with `await foreach`.

This note covers the producer-consumer pattern, `Channel<T>` (bounded vs unbounded, backpressure, several consumers), and `IAsyncEnumerable<T>` (writing, consuming and canceling async streams).

| Concept | One-line summary |
|---|---|
| **Producer-consumer** | Producers put items into a queue; consumers take them out independently |
| **`Channel<T>`** | A thread-safe, **async** queue with a writer side and a reader side |
| **Bounded channel** | Has a size limit; producers **wait** when it's full (**backpressure**) |
| **`IAsyncEnumerable<T>`** | A sequence you read with `await foreach`; items arrive asynchronously |
| **Async iterator** | A method using `async` + `yield return` that returns `IAsyncEnumerable<T>` |

> **Remember:** A Channel is an **in-process message queue**, like a mini RabbitMQ inside your app. `IAsyncEnumerable` works like a **`SqlDataReader` loop**: you read one row at a time as it arrives instead of loading everything into a list first.

---

## 1. The Producer-Consumer Pattern

In the producer-consumer pattern, **producers** add work items to a shared queue and **consumers** take them out and process them. The two sides don't call each other directly, so a burst of new work doesn't slow down the producer, and you can add more consumers when there's a lot to do.

**Tech comparison:** It's the same idea as **RabbitMQ, Azure Service Bus or Kafka**, but inside one process and in memory.

### The problem it solves

```csharp
app.MapPost("/orders", async (Order o) =>
{
    await SaveOrderAsync(o);               // fast, the user needs this
    await SendConfirmationEmailAsync(o);   // 2 seconds, the user doesn't need to wait for this
    await GenerateInvoicePdfAsync(o);      // 3 seconds, same
    return Results.Ok();                   // user waits 5+ seconds
});
```

With a queue, the request saves the order, **adds a job to the queue** and returns immediately. A background consumer sends the email and creates the PDF.

```mermaid
flowchart LR
    P1[Producer 1] --> Q[["Queue / Channel"]]
    P2[Producer 2] --> Q
    Q --> C1[Consumer 1]
    Q --> C2[Consumer 2]
```

### Ways to build it in .NET

| Option | Waits asynchronously? | Size limit? | Notes |
|---|---|---|---|
| `Queue<T>` + `lock` + `Monitor.Wait/Pulse` | No | Manual | A lot of code, easy to get wrong |
| `BlockingCollection<T>` | No (blocks threads) | Yes | Older; see [Concurrent Collections](../04-Collections-and-Generics/06-Concurrent-Immutable-and-Time-Complexity.md) |
| **`Channel<T>`** | **Yes** | **Yes** | Modern default, very fast |
| TPL Dataflow (`ActionBlock<T>`) | Yes | Yes | Full processing pipelines, NuGet package |
| Message broker (RabbitMQ, Kafka...) | Yes | Yes | Across processes/machines; survives restarts |

---

## 2. Channels (`System.Threading.Channels`)

A `Channel<T>` is a thread-safe queue made for async code. It has two ends:

- **`channel.Writer`** (`ChannelWriter<T>`): producers call `WriteAsync`, and `Complete()` when they're done.
- **`channel.Reader`** (`ChannelReader<T>`): consumers call `ReadAsync` or loop with `ReadAllAsync`.

Waiting (an empty channel for readers, a full one for writers) uses `await`, so **no thread is blocked**.

```
 Producers                    Channel<T>                         Consumers
 ---------       +-----------------------------------+           ---------
 WriteAsync -->  | Writer |  [ i1 | i2 | i3 | ... ]  | Reader |  --> ReadAsync / ReadAllAsync
 Complete() -->  |        |  (limit if bounded)       |        |  --> loop ends when empty + completed
                 +-----------------------------------+
```

### Code: easy way

```csharp
using System.Threading.Channels;

var channel = Channel.CreateUnbounded<int>();          // a queue with no size limit

var producer = Task.Run(async () =>
{
    for (int i = 1; i <= 3; i++)
        await channel.Writer.WriteAsync(i);            // put an item into the channel
    channel.Writer.Complete();                         // "no more items are coming"
});

var consumer = Task.Run(async () =>
{
    await foreach (int item in channel.Reader.ReadAllAsync()) // waits for each item
        Console.WriteLine($"Got {item}");              // loop ends after Complete() and empty
});

await Task.WhenAll(producer, consumer);
```

### Code: full way (bounded, several consumers)

```csharp
var channel = Channel.CreateBounded<Order>(new BoundedChannelOptions(100)  // max 100 items waiting
{
    FullMode = BoundedChannelFullMode.Wait             // when full, WriteAsync waits
});

// Producer
async Task ProduceAsync(CancellationToken ct)
{
    foreach (var order in LoadOrders())
        await channel.Writer.WriteAsync(order, ct);    // pauses if 100 items are already waiting
    channel.Writer.Complete();                         // tell consumers we're done
}

// Consumer
async Task ConsumeAsync(int id, CancellationToken ct)
{
    await foreach (var order in channel.Reader.ReadAllAsync(ct))
        await ProcessAsync(order, ct);                 // each order goes to only ONE consumer
}

var tasks = new List<Task> { ProduceAsync(ct) };
for (int i = 1; i <= 4; i++) tasks.Add(ConsumeAsync(i, ct)); // 4 consumers share the work
await Task.WhenAll(tasks);
```

### Step-by-step trace (bounded, capacity 2)

```
Action                      Channel contents     Notes
WriteAsync(A)               [A]
WriteAsync(B)               [A, B]               full
WriteAsync(C) -> waits      [A, B]               producer paused (backpressure)
ReadAsync()   -> A          [B, C]               space freed, C goes in, producer continues
ReadAsync()   -> B          [C]
Complete()                  [C]                  no more writes allowed
ReadAsync()   -> C          []
ReadAllAsync loop ends      []                   channel is completed and empty
```

### Bounded vs unbounded

| | Unbounded | Bounded |
|---|---|---|
| Size limit | None (until memory runs out) | Fixed capacity |
| When producers are faster | Queue keeps growing | Producers wait (**backpressure**) |
| Risk | Out of memory | Producers slow down (safe) |
| Use when | Volume is small or naturally limited | **Default for production** |

**Backpressure** means a slow consumer automatically slows down the producer, instead of letting items pile up in memory.

### What happens when a bounded channel is full (`FullMode`)

| Mode | Behavior |
|---|---|
| `Wait` | `WriteAsync` waits for space (backpressure). Default |
| `DropOldest` | Throw away the oldest item to make room (e.g. live prices: only the latest matters) |
| `DropNewest` | Throw away the newest item already in the channel |
| `DropWrite` | Ignore the item being written |

### Methods explained

| Member | Side | What it does in simple words |
|---|---|---|
| `Channel.CreateUnbounded<T>()` | - | Create a channel with no limit |
| `Channel.CreateBounded<T>(capacity)` | - | Create a channel with a size limit |
| `WriteAsync(item, ct)` | Writer | Add an item; waits if the channel is full |
| `TryWrite(item)` | Writer | Add now if possible; `false` if full or completed |
| `Complete(exception?)` | Writer | "No more items" (optionally with an error for readers) |
| `ReadAsync(ct)` | Reader | Take the next item; waits if empty |
| `TryRead(out item)` | Reader | Take an item now if there is one |
| `ReadAllAsync(ct)` | Reader | Loop over all items with `await foreach` until completed |
| `WaitToReadAsync(ct)` | Reader | Wait until an item is available; `false` when completed and empty |
| `Count` | Reader | Items currently waiting |
| `Completion` | Reader | A Task that finishes when the channel is completed and empty |

### Where it's used in real projects

A **background job queue in ASP.NET Core**: the request adds a job and returns immediately; a `BackgroundService` processes the jobs.

```csharp
public sealed class EmailQueue                                   // registered as a singleton
{
    private readonly Channel<EmailJob> _channel = Channel.CreateBounded<EmailJob>(1000);

    public ValueTask AddAsync(EmailJob job) => _channel.Writer.WriteAsync(job); // producer side
    public IAsyncEnumerable<EmailJob> ReadAllAsync(CancellationToken ct) =>
        _channel.Reader.ReadAllAsync(ct);                                       // consumer side
}

public sealed class EmailWorker(EmailQueue queue, IEmailSender sender) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var job in queue.ReadAllAsync(stoppingToken))  // runs until app shutdown
        {
            try { await sender.SendAsync(job, stoppingToken); }
            catch (Exception ex) { /* log it; one bad email must not stop the worker */ }
        }
    }
}

// Program.cs
builder.Services.AddSingleton<EmailQueue>();
builder.Services.AddHostedService<EmailWorker>();

app.MapPost("/orders", async (Order o, EmailQueue q) =>
{
    await q.AddAsync(new EmailJob(o.CustomerEmail, "Thanks for your order!"));
    return Results.Accepted();                                    // responds immediately
});
```

---

## 3. IAsyncEnumerable and Async Streams

`IAsyncEnumerable<T>` is the **async version of `IEnumerable<T>`**. Getting the next item can involve an `await` (a network call, a DB read), so you loop over it with `await foreach`. You create one with an **async iterator**: a method that is `async` and uses `yield return`.

**Tech comparison:** It's like reading a database with a `SqlDataReader` loop (`while (await reader.ReadAsync())`) instead of `ToListAsync()`. You handle the first row as soon as it arrives instead of waiting for all of them to load into memory.

| `Task<List<T>>` | `IAsyncEnumerable<T>` |
|---|---|
| Wait until **all** items are loaded | Get each item **as soon as it's ready** |
| All items in memory at once | One item (or page) in memory at a time |

### How it compares to `IEnumerable<T>`

| Sync | Async |
|---|---|
| `IEnumerable<T>` | `IAsyncEnumerable<T>` |
| `MoveNext()` returns `bool` | `MoveNextAsync()` returns `ValueTask<bool>` (can await) |
| `foreach` | `await foreach` |
| `yield return` in a normal method | `yield return` in an `async` method |

The compiler turns an async iterator into a state machine that combines [iterators](../04-Collections-and-Generics/03-Collection-Interfaces-and-Iterators.md) and [async/await](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md).

### Code: easy way

```csharp
async IAsyncEnumerable<int> GetNumbersAsync()
{
    for (int i = 1; i <= 3; i++)
    {
        await Task.Delay(500);     // pretend we're waiting for data
        yield return i;            // give one item to the caller right away
    }
}

await foreach (int n in GetNumbersAsync())   // gets 1, then 2, then 3, about 0.5s apart
    Console.WriteLine(n);
```

### Code: full way (paging an API, with cancellation)

```csharp
public async IAsyncEnumerable<Customer> GetCustomersAsync(
    [EnumeratorCancellation] CancellationToken ct = default) // lets callers pass a token
{
    int page = 1;
    while (true)
    {
        var items = await _http.GetFromJsonAsync<List<Customer>>($"/customers?page={page}", ct);
        if (items is null || items.Count == 0) yield break;  // no more pages: stop the stream
        foreach (var c in items)
            yield return c;                                  // caller handles c before the next page loads
        page++;
    }
}

// Caller
await foreach (var c in GetCustomersAsync().WithCancellation(token)) // pass the token
{
    if (c.IsVip) await NotifyAsync(c);
}
```

### Step-by-step trace

```
Caller                          Async iterator
await foreach starts       ->   loads page 1 (HTTP)...
                                page 1 arrives, yield c1
handles c1                 <-
asks for next              ->   yield c2 (already in memory, no waiting)
handles c2                 <-
asks for next              ->   page 1 used up; loads page 2 (HTTP)... caller waits
                                yield c3
handles c3                 <-
...                             empty page -> yield break -> MoveNextAsync returns false
loop ends
```

> Async streams are **lazy**: nothing runs until you `await foreach`, and the iterator only continues when the caller asks for the next item.

### Methods explained

| Member | What it does in simple words |
|---|---|
| `await foreach (var x in stream)` | Loop over items as they arrive |
| `yield return x` | (in the iterator) Give the next item to the caller |
| `yield break` | (in the iterator) End the stream |
| `MoveNextAsync()` / `Current` | What `await foreach` calls under the hood |
| `.WithCancellation(token)` | Pass a cancellation token into the stream |
| `[EnumeratorCancellation]` | Marks the iterator's token parameter so `WithCancellation` reaches it |
| `.ConfigureAwait(false)` | Don't return to the SynchronizationContext between items |

### Built-in sources of async streams

| API | Gives you |
|---|---|
| EF Core `query.AsAsyncEnumerable()` | Rows streamed from the database |
| `ChannelReader<T>.ReadAllAsync()` | Items from a channel |
| `JsonSerializer.DeserializeAsyncEnumerable<T>(stream)` | Items from a JSON array, read piece by piece |
| ASP.NET Core action returning `IAsyncEnumerable<T>` | A JSON array written to the response as items are produced |

### Where it's used in real projects

**Exporting a large table** from an API without loading all rows into memory:

```csharp
app.MapGet("/export", (AppDb db) =>
    db.Orders.AsNoTracking()
             .Where(o => o.Year == 2026)
             .AsAsyncEnumerable());        // ASP.NET Core writes each order as it's read from the DB
```

**Reading a big JSON file** item by item:

```csharp
await using var file = File.OpenRead("events.json");
await foreach (var e in JsonSerializer.DeserializeAsyncEnumerable<Event>(file)) // one event at a time
    await HandleAsync(e!);
```

---

## 4. Channels vs IAsyncEnumerable

They work together: `ChannelReader.ReadAllAsync()` returns an `IAsyncEnumerable<T>`.

| | `Channel<T>` | `IAsyncEnumerable<T>` |
|---|---|---|
| Model | Producer pushes into a buffer, consumer pulls out | Consumer **pulls** the next item |
| Producer and consumer | Run **independently**, at different speeds | Take turns: the producer runs only when asked |
| Several consumers | Yes, each item goes to one consumer | Each `await foreach` starts the stream again |
| Typical use | Background queues, pipelines | Streaming results, paging, large exports |

---

## 5. Which One Should I Use?

```mermaid
flowchart TD
    A[Data produced over time] --> B{Do producer and consumer run independently?}
    B -- Yes --> C{Across processes or must survive restarts?}
    C -- Yes --> D["Message broker (RabbitMQ, Service Bus, Kafka)"]
    C -- No --> E["Bounded Channel (unbounded only for small volume)"]
    B -- No, caller just loops over results --> F{Items arrive asynchronously?}
    F -- Yes --> G["IAsyncEnumerable + await foreach"]
    F -- No --> H["IEnumerable / List"]
```

| Situation | Use |
|---|---|
| Queue work from HTTP requests to a background worker | Bounded `Channel<T>` + `BackgroundService` |
| Multi-step in-process pipeline | Channels between the steps |
| Return paged API results or DB rows one by one | `IAsyncEnumerable<T>` |
| Only the latest value matters (live prices) | Bounded channel with `DropOldest` |
| Durable messaging between services | A message broker |

---

## 6. Interview Questions

### Q1. What is the producer-consumer pattern?

> **Answer:** Producers add work items to a shared queue, and consumers take them out and process them independently. It separates the two sides, absorbs bursts, allows different speeds, and lets you add more consumers.

---

### Q2. Why use `Channel<T>` instead of `BlockingCollection<T>`?

> **Answer:** Channels are built for async code: waiting uses `await`, so no threads are blocked. They are also faster, allocate less, and support bounded capacity with different full modes. `BlockingCollection` blocks threads while waiting.

---

### Q3. What is the difference between bounded and unbounded channels?

> **Answer:** An unbounded channel has no limit, so a slow consumer lets memory grow without limit. A bounded channel has a capacity; when it's full, writers wait (backpressure) or items are dropped, depending on `FullMode`. Bounded is safer in production.

---

### Q4. What is backpressure?

> **Answer:** When a slow consumer causes the producer to slow down instead of letting items pile up. In a bounded channel with `FullMode.Wait`, `WriteAsync` doesn't finish until there's room.

---

### Q5. How do you tell consumers that no more items are coming?

> **Answer:** Call `writer.Complete()`. `ReadAllAsync` loops end once the channel is empty, and `reader.Completion` finishes. `Complete(exception)` passes an error to the readers.

---

### Q6. With several consumers on one channel, does each get every item?

> **Answer:** No. Consumers compete, and each item goes to exactly one reader. That's how you spread the work. If every subscriber must get every item, give each subscriber its own channel.

---

### Q7. What is `IAsyncEnumerable<T>`?

> **Answer:** The async version of `IEnumerable<T>`. Its `MoveNextAsync()` returns `ValueTask<bool>`, so getting the next item can await I/O. You read it with `await foreach` and write it with an `async` method that uses `yield return`.

---

### Q8. What's the difference between `Task<List<T>>` and `IAsyncEnumerable<T>`?

> **Answer:** `Task<List<T>>` returns everything at once after all data is loaded, so you wait longer and use more memory. `IAsyncEnumerable<T>` gives items as they become available, so the first item arrives sooner and memory stays low.

---

### Q9. How do you pass a CancellationToken to an async iterator?

> **Answer:** Add a `CancellationToken` parameter marked with `[EnumeratorCancellation]`. Callers can pass it directly or with `.WithCancellation(token)` on the stream.

---

### Q10. How would you build a background job queue in ASP.NET Core?

> **Answer:** Register a singleton that wraps a bounded `Channel<T>`. Endpoints write jobs and return `202 Accepted`. A `BackgroundService` reads with `await foreach (... ReadAllAsync(stoppingToken))` and processes each job inside `try/catch`. If jobs must survive a restart, use a message broker instead.

---

Prev: [Parallel.For / ForEach, PLINQ and the TPL](06-Parallel-PLINQ-and-TPL.md) · Up: [Async & Multithreading](README.md)

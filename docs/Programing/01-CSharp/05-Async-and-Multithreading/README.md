# Async & Multithreading

Up: [C#](../README.md)

Threads, tasks, async/await and synchronization.

## Learning Order

1. [Processes, Threads and the ThreadPool](01-Processes-Threads-and-ThreadPool.md)
2. [Tasks, Task.Run, WhenAll, WhenAny and ValueTask](02-Tasks-WhenAll-WhenAny-and-ValueTask.md)
3. [async/await Internals, ConfigureAwait and Deadlocks](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)
4. [Cancellation, Timeouts and Async Exceptions](04-Cancellation-Timeouts-and-Async-Exceptions.md)
5. [lock, Monitor, Mutex, Semaphore, Interlocked and volatile](05-Locks-Semaphores-Interlocked-and-volatile.md)
6. [Parallel.For / ForEach, PLINQ and the TPL](06-Parallel-PLINQ-and-TPL.md)
7. [Channels, Producer-Consumer and Async Streams](07-Channels-Producer-Consumer-and-Async-Streams.md)

## Topics

- [ ] [Process vs thread](01-Processes-Threads-and-ThreadPool.md)
- [ ] [Thread, ThreadPool](01-Processes-Threads-and-ThreadPool.md)
- [ ] [Task, Thread vs Task](02-Tasks-WhenAll-WhenAny-and-ValueTask.md)
- [ ] [async/await internals: state machine, SynchronizationContext](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)
- [ ] [ConfigureAwait(false)](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)
- [ ] [Task.WhenAll, Task.WhenAny, Task.Run](02-Tasks-WhenAll-WhenAny-and-ValueTask.md)
- [ ] [ValueTask](02-Tasks-WhenAll-WhenAny-and-ValueTask.md)
- [ ] [CancellationToken and timeouts](04-Cancellation-Timeouts-and-Async-Exceptions.md)
- [ ] [Exceptions in async code, AggregateException](04-Cancellation-Timeouts-and-Async-Exceptions.md)
- [ ] [Deadlocks from .Result / .Wait()](03-Async-Await-Internals-ConfigureAwait-and-Deadlocks.md)
- [ ] [lock, Monitor, Mutex, Semaphore, SemaphoreSlim](05-Locks-Semaphores-Interlocked-and-volatile.md)
- [ ] [Interlocked, volatile](05-Locks-Semaphores-Interlocked-and-volatile.md)
- [ ] [Parallel.For / ForEach, PLINQ, TPL](06-Parallel-PLINQ-and-TPL.md)
- [ ] [Channels, producer-consumer](07-Channels-Producer-Consumer-and-Async-Streams.md)
- [ ] [IAsyncEnumerable, async streams](07-Channels-Producer-Consumer-and-Async-Streams.md)

## See also

- [01-CSharp/04-Collections-and-Generics](../../01-CSharp/04-Collections-and-Generics/README.md): Concurrent collections

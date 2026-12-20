# Performance

Up: [C#](../README.md)

Writing fast, low-allocation C#, measuring it, and C# code best practices.

## Learning Order

1. [Performance Tips: Allocations, StringBuilder and LINQ Cost](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md)
2. [Async Performance: Avoid Blocking and Run Work in Parallel](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md)
3. [Benchmarking with BenchmarkDotNet](03-Benchmarking-with-BenchmarkDotNet.md)
4. [C# Code Best Practices](04-CSharp-Code-Best-Practices.md)

## Topics

### Increase performance in C# code

- [ ] [Performance tips: allocations, StringBuilder, LINQ cost](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md)
  - [ ] [Avoid unnecessary allocations (e.g. objects inside loops)](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#2-avoid-unnecessary-allocations)
  - [ ] [Avoid boxing and unboxing](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#3-avoid-boxing-and-unboxing)
  - [ ] [StringBuilder for concatenation in loops](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#4-stringbuilder-for-concatenation-in-loops)
  - [ ] [LINQ cost](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#5-linq-cost)
  - [ ] [for vs foreach](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#6-for-vs-foreach)
  - [ ] [Select only required fields (projection)](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#7-select-only-the-fields-you-need)
  - [ ] [Cache expensive results](01-Performance-Tips-Allocations-StringBuilder-and-LINQ.md#8-cache-expensive-results)
- [ ] [Avoid blocking calls (thread pool exhaustion): async/await instead of .Result/.Wait()](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md#1-avoid-blocking-calls)
- [ ] [Parallelize independent work with Task.WhenAll](02-Async-Performance-Avoid-Blocking-and-Run-Work-in-Parallel.md#2-run-independent-work-in-parallel)
- [ ] [Benchmarking with BenchmarkDotNet](03-Benchmarking-with-BenchmarkDotNet.md)

### C# code best practices

- [ ] [Single responsibility](04-CSharp-Code-Best-Practices.md#1-single-responsibility)
- [ ] [Reuse code (utilities, extension methods, services)](04-CSharp-Code-Best-Practices.md#2-reuse-code-without-duplication)
- [ ] [Exception handling: catch what you can handle](04-CSharp-Code-Best-Practices.md#3-exception-handling-catch-what-you-can-handle)
- [ ] [Always release resources (finally)](04-CSharp-Code-Best-Practices.md#4-always-release-resources)
- [ ] [Prefer using over try-finally](04-CSharp-Code-Best-Practices.md#5-prefer-using-over-try-finally)
- [ ] [Enums for readability](04-CSharp-Code-Best-Practices.md#6-use-enums-instead-of-magic-values)
- [ ] [Naming, guard clauses, constants, DI, immutability, tooling](04-CSharp-Code-Best-Practices.md#7-meaningful-names-and-conventions)

## See also

- [02-DotNet-and-ASP-NET-Core/07-Performance-and-Caching](../../02-DotNet-and-ASP-NET-Core/07-Performance-and-Caching/README.md): App-level performance and diagnostics
- [07-Architecture/01-Principles-and-Architecture-Styles](../../07-Architecture/01-Principles-and-Architecture-Styles/README.md): Clean code
- [13-Interview-General/04-Leadership-and-Team](../../13-Interview-General/04-Leadership-and-Team/README.md): Code review checklist
- [01-CSharp/05-Async-and-Multithreading](../05-Async-and-Multithreading/README.md): Tasks, async/await and deadlocks in depth
- [01-CSharp/08-Exception-Handling](../08-Exception-Handling/README.md): Exception handling best practices

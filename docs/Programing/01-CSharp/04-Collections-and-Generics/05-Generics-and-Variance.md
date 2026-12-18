# Generics, Constraints, Generic Methods, Covariance and Contravariance

## What Is This About?

Imagine you write a `Box` class that holds an `int`. Tomorrow you need a box for a `string`, then for a `Customer`. Copying the class each time is painful, and using `object` loses type safety and causes boxing.

**Generics** solve this. You write the class or method **once** with a placeholder type `T`, and the caller picks the real type: `Box<int>`, `Box<string>`, `Box<Customer>`. Every collection you've seen (`List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`) is built this way.

This note covers:
- **Generic classes and methods**: how to write your own.
- **Constraints (`where`)**: how to say "T must be a class", "T must have a constructor", and so on.
- **Covariance and contravariance (`out` / `in`)**: when an `IEnumerable<Dog>` can be used where an `IEnumerable<Animal>` is expected, and why a `List<Dog>` can't.

---

## 1. Why Generics?

Without generics, you either copy the code for every type or use `object` (unsafe and slow).

```csharp
// Without generics: object box
class ObjectBox { public object Value; }
var b = new ObjectBox { Value = 5 };     // boxing
string s = (string)b.Value;              // compiles, crashes at runtime

// With generics: T is a placeholder for a type
class Box<T> { public T Value; }
var ib = new Box<int> { Value = 5 };     // no boxing
// string s2 = ib.Value;                 // compile error, caught early
```

| Benefit | Meaning |
|---|---|
| **Type safety** | Mistakes are caught at compile time |
| **Performance** | No boxing or casting for value types |
| **Reuse** | One `List<T>` works for every type |

---

## 2. Generic Classes, Interfaces and Methods

```csharp
// Generic class with two type parameters
public class Pair<TKey, TValue>
{
    public TKey Key { get; }
    public TValue Value { get; }
    public Pair(TKey key, TValue value) => (Key, Value) = (key, value);
}

// Generic interface
public interface IRepository<T>
{
    T? GetById(int id);
    void Add(T item);
}

// Generic method (can live in a normal, non-generic class)
public static class Util
{
    public static void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);

    public static T? FirstOrDefault<T>(List<T> items) =>
        items.Count > 0 ? items[0] : default;   // default(T): null, 0, false...
}

int x = 1, y = 2;
Util.Swap(ref x, ref y);      // T inferred as int, no need to write Swap<int>
```

> **`default(T)`** gives `null` for reference types and zero-like values for value types (`0`, `false`, `DateTime.MinValue`).

### Where generics are used in real projects

- **A common API response wrapper**, so every endpoint returns the same shape:

```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string? Error { get; set; }
}

ApiResponse<Customer> r1 = new() { Success = true, Data = customer };
ApiResponse<List<Order>> r2 = new() { Success = true, Data = orders };
```

- **A generic repository** in data-access code: one `Repository<T>` gives `GetById`, `Add` and `Delete` for every entity (`Repository<Customer>`, `Repository<Order>`), instead of a separate class for each.

---

## 3. Constraints (`where`)

Without constraints, you can only use `object` members on `T`. Constraints **promise** the compiler something about `T`, which lets you use more of its features.

```csharp
public T Max<T>(T a, T b) where T : IComparable<T>
    => a.CompareTo(b) >= 0 ? a : b;          // CompareTo is allowed now

public T Create<T>() where T : new() => new T();

public class Repo<T> where T : class, IEntity, new() { }   // several constraints
```

| Constraint | Means T must be... | Example use |
|---|---|---|
| `where T : class` | A reference type | Can be `null` |
| `where T : class?` | A reference type, nullable allowed | |
| `where T : struct` | A non-nullable value type | `int`, `DateTime`, custom structs |
| `where T : new()` | Have a public parameterless constructor | `new T()` |
| `where T : BaseClass` | `BaseClass` or derived from it | Use base members |
| `where T : IInterface` | Implement the interface | Call interface methods |
| `where T : U` | Derive from another type parameter `U` | |
| `where T : notnull` | A non-nullable type | Dictionary keys |
| `where T : unmanaged` | A struct with no references inside | Low-level / pointer code |
| `where T : Enum` / `Delegate` | An enum / a delegate type | |

**Order rule:** `class`/`struct` first, then base class, then interfaces, and `new()` **last**.

**Real-world example:** a generic repository that only accepts database entities, so every T is guaranteed to have an `Id`:

```csharp
public interface IEntity { int Id { get; } }

public class Repository<T> where T : class, IEntity
{
    private readonly List<T> _items = new();
    public T? GetById(int id) => _items.FirstOrDefault(x => x.Id == id);   // x.Id works because of the constraint
}
```

---

## 4. How Generics Work Internally

C# generics are **reified**: the real type is known at runtime (unlike Java, which erases it).

```mermaid
flowchart TD
    G["List&lt;T&gt; (compiled once into IL)"] --> V1["List&lt;int&gt;<br/>own native code"]
    G --> V2["List&lt;double&gt;<br/>own native code"]
    G --> R["List&lt;string&gt;, List&lt;Customer&gt;...<br/>SHARE one native code<br/>(all references are same size)"]
```

- For **value types**, the JIT creates special code for each type, so there is no boxing.
- For **reference types**, the JIT shares one copy of the code.
- `typeof(T)` works at runtime, and `List<int>` and `List<string>` are **different types**.
- **Static fields are separate for each closed type:** `Box<int>.Count` and `Box<string>.Count` are two different variables.

---

## 5. Covariance and Contravariance (`out` / `in`)

Assume `Dog : Animal`. Does a `Dog` collection count as an `Animal` collection?

```mermaid
flowchart LR
    subgraph "Covariance (out): same direction"
    A1["IEnumerable&lt;Dog&gt;"] -->|"can be used as"| A2["IEnumerable&lt;Animal&gt;"]
    end
    subgraph "Contravariance (in): reverse direction"
    B1["Action&lt;Animal&gt;"] -->|"can be used as"| B2["Action&lt;Dog&gt;"]
    end
```

### Invariant (the default): no conversion

```csharp
List<Dog> dogs = new();
// List<Animal> animals = dogs;   // compile error
// Why? Then you could write animals.Add(new Cat()), putting a Cat in a Dog list!
```

### Covariance: `out T` (T only comes **out**)

If an interface only **returns** `T`, a more specific type is safe to use.

```csharp
public interface IEnumerable<out T> { ... }    // built-in

IEnumerable<Dog> dogs = new List<Dog>();
IEnumerable<Animal> animals = dogs;  // OK: you can only read Animals out, never add
```

### Contravariance: `in T` (T only goes **in**)

If an interface only **accepts** `T`, a more general type is safe to use.

```csharp
public interface IComparer<in T> { int Compare(T x, T y); }   // built-in

Action<Animal> feedAny = a => Console.WriteLine($"Feeding {a}");
Action<Dog> feedDog = feedAny;   // OK: something that can feed any animal can feed a dog
```

### Memory trick

| Keyword | Name | T is used as... | Direction | Built-in examples |
|---|---|---|---|---|
| `out` | Covariance | **Output** (return) only | Dog → Animal | `IEnumerable<out T>`, `IReadOnlyList<out T>`, `Func<out TResult>` |
| `in` | Contravariance | **Input** (parameter) only | Animal → Dog | `IComparer<in T>`, `IEqualityComparer<in T>`, `Action<in T>` |
| (none) | Invariant | Both in and out | No conversion | `List<T>`, `IList<T>`, `Dictionary<K,V>` |

`Func<in T, out TResult>` has both: it takes T in and gives TResult out.

### Where variance helps in real projects

You mostly benefit from it **without noticing**:

```csharp
void PrintAll(IEnumerable<Animal> animals) { ... }

List<Dog> dogs = GetDogs();
PrintAll(dogs);   // works thanks to covariance (IEnumerable<out T>)

IComparer<Animal> byAge = Comparer<Animal>.Create((a, b) => a.Age.CompareTo(b.Age));
dogs.Sort(byAge); // works thanks to contravariance (IComparer<in T>)
```

### Rules

- Variance works **only on interfaces and delegates**, not on classes (`List<T>` is always invariant).
- It works **only for reference types**: `IEnumerable<int>` can't be used as `IEnumerable<object>`.
- Your own interface: `interface IProducer<out T> { T Produce(); }`. The compiler stops you from using `T` as a parameter there.

### Watch out: arrays are covariant (unsafely)

```csharp
Animal[] animals = new Dog[2];      // compiles (old design decision)
animals[0] = new Cat();             // ArrayTypeMismatchException at runtime
```

---

## 6. Interview Questions

### Q1. What are generics and why use them?

> **Answer:** Classes, interfaces and methods with a **type placeholder** (`T`). They give **compile-time type safety**, **avoid boxing and casting**, and let you **reuse** one piece of code for many types.

```csharp
List<int> nums = new();   // only ints allowed, stored without boxing
```

---

### Q2. What are generic constraints? Give examples.

> **Answer:** `where` clauses that restrict what `T` can be. Then you can safely use those abilities on `T`.

```csharp
T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0 ? a : b;
T Make<T>() where T : new() => new T();
void Save<T>(T e) where T : class, IEntity { }
```

---

### Q3. What does `default(T)` return?

| T is... | `default(T)` |
|---|---|
| Reference type (`string`, classes) | `null` |
| `int`, `double` | `0` |
| `bool` | `false` |
| struct | All fields set to their defaults |

---

### Q4. How are C# generics different from Java generics?

> **Answer:** C# generics are **reified**: type information exists at runtime, and value types get specialized code without boxing. Java uses **type erasure**, so `List<Integer>` becomes plain `List` at runtime.

---

### Q5. Do `List<int>` and `List<string>` share static fields?

> **Answer:** **No.** Each closed generic type has its **own** static fields.

```csharp
class Counter<T> { public static int Count; }
Counter<int>.Count = 5;
Console.WriteLine(Counter<string>.Count);   // 0
```

---

### Q6. What is covariance?

> **Answer:** Using a **more specific** type where a more general one is expected. It's marked with `out`, and T can only be **returned**.

```csharp
IEnumerable<string> strings = new List<string>();
IEnumerable<object> objects = strings;   // OK
```

---

### Q7. What is contravariance?

> **Answer:** Using a **more general** type where a more specific one is expected. It's marked with `in`, and T can only be **passed in**.

```csharp
Action<object> log = o => Console.WriteLine(o);
Action<string> logString = log;           // OK
```

---

### Q8. Why can't you assign `List<Dog>` to `List<Animal>`?

> **Answer:** `List<T>` is **invariant** because it both reads **and writes** T. If the assignment were allowed, you could add a `Cat` to a list of dogs.

```csharp
List<Dog> dogs = new();
// List<Animal> animals = dogs;   // compile error
IEnumerable<Animal> ok = dogs;    // fine: read-only, covariant
```

---

### Q9. Can a class be covariant?

> **Answer:** **No.** Only generic **interfaces** and **delegates** can declare `in` / `out`.

---

### Q10. Why is array covariance considered a design flaw?

> **Answer:** `Animal[] a = new Dog[1]` compiles, but storing a `Cat` in it throws `ArrayTypeMismatchException` at **runtime** instead of failing at compile time. The runtime also has to check the type on every write.

---

Prev: [IComparable, IComparer, IEqualityComparer](04-Comparers-and-Equality.md) · Next: [Concurrent, Immutable, Frozen and Time Complexity](06-Concurrent-Immutable-and-Time-Complexity.md)

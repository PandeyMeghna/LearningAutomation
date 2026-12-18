# Generics, Constraints, Generic Methods, Covariance and Contravariance

**In one line:** **generics** let you write code once and use it with any type, *type-safely* and without boxing. **Constraints** limit which types are allowed. **Variance** (`out` / `in`) decides when `IEnumerable<Dog>` can be treated as `IEnumerable<Animal>`.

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

**Q1. What are generics and why use them?**
Code with type placeholders (`T`). They give compile-time type safety, avoid boxing and casting, and let you reuse code across types.

**Q2. What are generic constraints? Give examples.**
`where` clauses that restrict `T`: `class`, `struct`, `new()`, a base class, an interface, `notnull`, `unmanaged`. They let you use those abilities on `T`.

**Q3. What does `default(T)` return?**
`null` for reference types, and the zero value for value types (`0`, `false`, and so on).

**Q4. How are C# generics different from Java generics?**
C# generics are reified: type information exists at runtime, and value types get specialized code without boxing. Java uses type erasure.

**Q5. Do `List<int>` and `List<string>` share static fields?**
No. Each closed generic type has its own static fields.

**Q6. What is covariance?**
Using a more derived type argument where a less derived one is expected, like `IEnumerable<Dog>` as `IEnumerable<Animal>`. It's marked with `out`, and T can only be returned.

**Q7. What is contravariance?**
Using a less derived type argument where a more derived one is expected, like `Action<Animal>` as `Action<Dog>`. It's marked with `in`, and T can only be passed in.

**Q8. Why can't you assign `List<Dog>` to `List<Animal>`?**
`List<T>` is invariant because it both reads and writes T. If the assignment were allowed, you could add a `Cat` to a list of dogs.

**Q9. Can a class be covariant?**
No. Only generic interfaces and delegates can declare `in` / `out`.

**Q10. Why is array covariance considered a design flaw?**
`Animal[] a = new Dog[1]` compiles, but storing a `Cat` throws `ArrayTypeMismatchException` at runtime. The runtime also has to check the type on every write.

---

Prev: [IComparable, IComparer, IEqualityComparer](04-Comparers-and-Equality.md) · Next: [Concurrent, Immutable, Frozen and Time Complexity](06-Concurrent-Immutable-and-Time-Complexity.md)

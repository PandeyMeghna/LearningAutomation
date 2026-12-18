# IComparable vs IComparer, IEqualityComparer

**In one line:** **IComparable** = "I know how to sort **myself**". **IComparer** = "a **separate judge** that sorts others". **IEqualityComparer** = "a separate judge that decides whether two things are **equal**", used by Dictionary and HashSet.

---

## 1. The Big Picture

| Interface | Question it answers | Method(s) | Lives where | Used by |
|---|---|---|---|---|
| `IComparable<T>` | Is this before or after **other**? | `CompareTo(T other)` | **Inside** the class | `List.Sort()`, `SortedSet`, `OrderBy` (default order) |
| `IComparer<T>` | Is x before or after y? | `Compare(T x, T y)` | **Separate** class | `Sort(comparer)`, `SortedDictionary(comparer)` |
| `IEqualityComparer<T>` | Are x and y equal? What is the hash? | `Equals(x, y)`, `GetHashCode(obj)` | **Separate** class | `Dictionary`, `HashSet`, `Distinct` |
| `IEquatable<T>` | Am I equal to **other**? | `Equals(T other)` | **Inside** the class | Default equality, avoids boxing |

### Return value of CompareTo / Compare

| Result | Meaning |
|---|---|
| `< 0` (negative) | x comes **before** y |
| `0` | Same position (equal for sorting) |
| `> 0` (positive) | x comes **after** y |

---

## 2. IComparable\<T>: The Natural Order

Use it when your type has **one obvious default order**.

```csharp
public class Employee : IComparable<Employee>
{
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }

    public int CompareTo(Employee? other)
    {
        if (other is null) return 1;              // null goes first
        return Salary.CompareTo(other.Salary);    // sort by salary, ascending
    }
}

var staff = new List<Employee>
{
    new() { Name = "Ana", Salary = 5000 },
    new() { Name = "Bob", Salary = 3000 }
};
staff.Sort();   // uses CompareTo → Bob, Ana
```

> Without `IComparable`, `staff.Sort()` throws `InvalidOperationException` ("Failed to compare two elements").

---

## 3. IComparer\<T>: Other Orders, Defined Outside

Use it when you need **several sort orders**, or you **can't change** the class.

```csharp
public class ByNameComparer : IComparer<Employee>
{
    public int Compare(Employee? x, Employee? y)
        => string.Compare(x?.Name, y?.Name, StringComparison.Ordinal);
}

staff.Sort(new ByNameComparer());            // sort by name

// Quick way without a class:
staff.Sort((a, b) => b.Salary.CompareTo(a.Salary));  // salary, descending
var cmp = Comparer<Employee>.Create((a, b) => a.Name.Length.CompareTo(b.Name.Length));

// Sorted collections take a comparer too:
var set = new SortedSet<Employee>(new ByNameComparer());
```

```mermaid
flowchart LR
    A["Need sorting?"] --> B{"One natural order<br/>and you own the class?"}
    B -->|Yes| C["IComparable&lt;T&gt;<br/>inside the class"]
    B -->|"No / many orders"| D["IComparer&lt;T&gt;<br/>separate class or lambda"]
```

---

## 4. IEqualityComparer\<T>: Custom "Equal" for Hash Collections

`Dictionary` and `HashSet` need to know two things:
1. **`GetHashCode`**: which bucket to look in (fast filter)
2. **`Equals`**: is this exactly the same key? (final check)

By default, **classes compare by reference**: two separate objects with the same data are *not* equal.

```csharp
var set = new HashSet<Employee>
{
    new() { Name = "Ana" },
    new() { Name = "Ana" }   // different object, so set.Count == 2
};
```

### Fix: a custom equality comparer

```csharp
public class EmployeeNameComparer : IEqualityComparer<Employee>
{
    public bool Equals(Employee? x, Employee? y)
        => string.Equals(x?.Name, y?.Name, StringComparison.OrdinalIgnoreCase);

    public int GetHashCode(Employee obj)
        => StringComparer.OrdinalIgnoreCase.GetHashCode(obj.Name);
}

var set2 = new HashSet<Employee>(new EmployeeNameComparer())
{
    new() { Name = "Ana" },
    new() { Name = "ANA" }   // treated as duplicate, so Count == 1
};

var unique = staff.Distinct(new EmployeeNameComparer());
```

### Built-in comparers you should know

```csharp
// Case-insensitive dictionary keys:
var dict = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
dict["Apple"] = 1;
Console.WriteLine(dict["APPLE"]);   // 1

EqualityComparer<int>.Default   // default equality for a type
Comparer<int>.Default           // default ordering for a type
```

---

## 5. The Golden Rule of Equals and GetHashCode

```text
If Equals(a, b) is true   →  GetHashCode(a) MUST == GetHashCode(b)
Same hash code             →  does NOT mean equal (collision is OK)
```

```mermaid
flowchart LR
    K["Lookup key"] --> H["GetHashCode<br/>→ pick bucket"]
    H --> E{"Equals on each<br/>item in bucket"}
    E -->|true| F["Found"]
    E -->|"false for all"| N["Not found"]
```

If you break this rule, a Dictionary or HashSet **silently fails to find** items that are really in it.

Other rules:
- Use the **same fields** in `Equals` and `GetHashCode`.
- Use **immutable fields** for the hash. If a key changes after you add it, it gets "lost" in the wrong bucket.
- Easy hash for several fields: `HashCode.Combine(Name, Age)`.
- **`record` types** automatically get value-based `Equals` and `GetHashCode`.

```csharp
public record Point(int X, int Y);
var s = new HashSet<Point> { new(1, 2), new(1, 2) };   // Count == 1
```

---

## 6. IComparable vs IComparer vs IEqualityComparer

| | IComparable\<T> | IComparer\<T> | IEqualityComparer\<T> |
|---|---|---|---|
| Purpose | Ordering | Ordering | Equality + hash |
| Where | Inside the type | Outside | Outside |
| How many | One per type | As many as you want | As many as you want |
| Signature | `CompareTo(T other)` | `Compare(T x, T y)` | `Equals(x, y)`, `GetHashCode(obj)` |
| Namespace | `System` | `System.Collections.Generic` | `System.Collections.Generic` |

---

## 7. Interview Questions

**Q1. IComparable vs IComparer?**
`IComparable` is implemented by the class itself and defines one natural order (`CompareTo`). `IComparer` is a separate class that defines any number of extra orders (`Compare`). You can use it on types you don't own.

**Q2. What does CompareTo return?**
Negative if this comes before the other, 0 if they're equal, and positive if it comes after.

**Q3. What happens when you call `list.Sort()` on objects without IComparable?**
It throws `InvalidOperationException`.

**Q4. Why do you need IEqualityComparer?**
To tell Dictionary, HashSet or `Distinct` how to decide that two objects are equal (and how to hash them) without changing the class itself, for example for case-insensitive keys.

**Q5. If you override Equals, why must you override GetHashCode?**
Hash collections find the bucket with `GetHashCode` first. If two equal objects have different hashes, they land in different buckets and the lookup fails.

**Q6. Can two different objects have the same hash code?**
Yes. That's a collision, and it's allowed. `Equals` makes the final decision.

**Q7. How do you make a Dictionary with case-insensitive string keys?**
`new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)`.

**Q8. IEquatable\<T> vs overriding Equals(object)?**
`IEquatable<T>.Equals(T)` is strongly typed and avoids boxing for structs. Implement both and keep them consistent.

**Q9. How do records handle equality?**
Records compare by value: all properties must be equal. The compiler generates `Equals`, `GetHashCode` and `==` for you.

---

Prev: [Collection Interfaces, IEnumerator and yield](03-Collection-Interfaces-and-Iterators.md) · Next: [Generics and Variance](05-Generics-and-Variance.md)

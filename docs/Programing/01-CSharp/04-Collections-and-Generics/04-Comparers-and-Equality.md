# IComparable vs IComparer, IEqualityComparer

## What Is This About?

Collections often have to answer two simple questions about your objects:

1. **"Which one comes first?"** This is needed for **sorting** (`List.Sort()`, `OrderBy`, `SortedSet`).
2. **"Are these two the same?"** This is needed for **finding duplicates and lookups** (`HashSet`, `Dictionary`, `Distinct`).

For built-in types like `int` and `string`, .NET already knows the answers: 5 comes before 10, and `"abc"` equals `"abc"`.
But for **your own classes**, like `Employee` or `Product`, .NET has **no idea**. Should employees be sorted by name? By salary? Is "Ana" with ID 1 the same as "ANA" with ID 1?

**You have to tell it.** These three interfaces are simply the three ways to tell it:

| Interface | You are telling .NET... |
|---|---|
| `IComparable<T>` | "Here is the **default** way to sort this class" (written **inside** the class) |
| `IComparer<T>` | "Here is **another** way to sort it" (written **outside** the class) |
| `IEqualityComparer<T>` | "Here is how to decide whether two objects are **the same**" (written **outside** the class) |

That's the whole topic. The rest of this note is examples.

---

## 1. The Problem: .NET Doesn't Know About Your Class

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }
}

var staff = new List<Employee>
{
    new() { Id = 1, Name = "Ravi", Salary = 5000 },
    new() { Id = 2, Name = "Anu",  Salary = 3000 }
};

staff.Sort();
// InvalidOperationException: Failed to compare two elements in the array.
// .NET: "Sort by WHAT? Name? Salary? Id? You didn't tell me."
```

And for equality:

```csharp
var set = new HashSet<Employee>
{
    new() { Id = 1, Name = "Ravi" },
    new() { Id = 1, Name = "Ravi" }   // same data!
};
Console.WriteLine(set.Count);   // 2, not 1!
// .NET: "These are two different objects in memory, so they're different."
```

By default, two class objects are equal **only if they are the exact same object in memory** (reference equality), even when all their data matches.

---

## 2. A Simple Analogy

Imagine students standing in a school hall.

```mermaid
flowchart LR
    A["IComparable<br/>👤 Each student knows their<br/>own roll number.<br/>'I go before you.'"]
    B["IComparer<br/>👩‍🏫 A teacher lines them up<br/>by height today,<br/>by name tomorrow."]
    C["IEqualityComparer<br/>💂 A guard at the door checks:<br/>'Is this person already<br/>inside?'"]
```

| | Analogy | Answers | Lives where |
|---|---|---|---|
| **IComparable** | The student compares **themself** to another student | "Who comes first?" (one default order) | Inside the class |
| **IComparer** | An **outside judge** (the teacher) compares two students | "Who comes first?" (any order you want) | Separate class or lambda |
| **IEqualityComparer** | An **outside guard** checks whether two people are the same | "Are they the same?" | Separate class |

---

## 3. IComparable\<T>: "I Know How to Sort Myself"

You add **one method** to your class, `CompareTo`. It compares **this** object with **another** object and returns a number:

| `CompareTo` returns | Meaning | Easy way to remember |
|---|---|---|
| **Negative** (like -1) | `this` comes **before** `other` | "I go first" |
| **0** | They're equal (same position) | "We're tied" |
| **Positive** (like 1) | `this` comes **after** `other` | "You go first" |

Built-in types already have it:

```csharp
Console.WriteLine(5.CompareTo(10));          // -1 → 5 comes before 10
Console.WriteLine(10.CompareTo(10));         //  0 → equal
Console.WriteLine("b".CompareTo("a"));       //  1 → "b" comes after "a"
```

**The easy trick:** you rarely write the logic yourself. Just call `CompareTo` on the field you want to sort by:

```csharp
public class Employee : IComparable<Employee>
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }

    public int CompareTo(Employee? other)
    {
        if (other is null) return 1;              // null goes to the start
        return Salary.CompareTo(other.Salary);    // let decimal do the work
    }
}

staff.Sort();   // works now: sorted by salary → Anu (3000), Ravi (5000)
```

```text
staff.Sort() internally keeps asking:
   ravi.CompareTo(anu)  →  5000 vs 3000  →  positive  →  Ravi goes after Anu
Result: [Anu, Ravi]
```

### Where IComparable is used in real projects

- **Types with one natural order.** `DateTime`, `int`, `string` and `Version` all implement it, so `List<DateTime>.Sort()` just works. Your own types like `Money`, `Priority` or `InvoiceNumber` can do the same.
- **Sorted collections.** `SortedSet<T>` and `SortedDictionary<TKey, TValue>` use it by default to keep items in order.

---

## 4. IComparer\<T>: "An Outside Judge for Sorting"

`IComparable` only gives you **one** order. But real apps often need **many**:
a product list sorted by price, then by name, then by newest first...

Also, sometimes you **can't edit the class** (it comes from a library).

`IComparer<T>` solves both problems. It's a **separate** object with one method, `Compare(x, y)`, which follows the same negative / 0 / positive rule.

### Option A: a lambda (the easiest way, used most often)

```csharp
staff.Sort((a, b) => a.Name.CompareTo(b.Name));        // by name, A → Z
staff.Sort((a, b) => b.Salary.CompareTo(a.Salary));    // by salary, high → low (swap a and b!)
```

### Option B: a comparer class (reusable, and needed for sorted collections)

```csharp
public class ByNameComparer : IComparer<Employee>
{
    public int Compare(Employee? x, Employee? y)
        => string.Compare(x?.Name, y?.Name, StringComparison.OrdinalIgnoreCase);
}

staff.Sort(new ByNameComparer());
var sortedByName = new SortedSet<Employee>(new ByNameComparer());
```

### Option C: LINQ (no interface needed at all)

```csharp
var result = staff.OrderBy(e => e.Name).ThenByDescending(e => e.Salary).ToList();
```

> In everyday code, **LINQ `OrderBy` is the most common way to sort**. You write an `IComparer` when you need to *pass* a sort rule to something, like `Sort()`, `SortedSet`, `SortedDictionary` or a reusable library method.

### Where IComparer is used in real projects

- **"Sort by column" in a UI table or API**: the user picks name, price or date, and you choose the matching comparer.
- **Sorted collections with a custom order**, like a `SortedDictionary<string, X>` that ignores case, or a leaderboard sorted by highest score first.

```csharp
// API: GET /products?sortBy=price
IComparer<Product> comparer = sortBy switch
{
    "price" => Comparer<Product>.Create((a, b) => a.Price.CompareTo(b.Price)),
    "name"  => Comparer<Product>.Create((a, b) => a.Name.CompareTo(b.Name)),
    _       => Comparer<Product>.Create((a, b) => a.Id.CompareTo(b.Id))
};
products.Sort(comparer);
```

---

## 5. IEqualityComparer\<T>: "An Outside Guard for Sameness"

Now the second question: **are two objects the same?**

`HashSet`, `Dictionary` and LINQ's `Distinct` must answer this. They use **two methods**:

| Method | Simple meaning | Analogy |
|---|---|---|
| `GetHashCode(obj)` | Turn the object into a **number** that picks which "drawer" to look in | Locker number: go straight to the right locker |
| `Equals(x, y)` | The **final, exact check**: are these two really the same? | Open the locker and check the name |

```text
Is "Ravi, Id 1" already in the HashSet?

Step 1: GetHashCode → 1      → go to drawer #1   (fast, skips all other drawers)
Step 2: Equals with each item in drawer #1  →  same Id?  →  Yes, duplicate!
```

### Fix the duplicate problem from section 1

Let's say two employees are the same if they have the **same Id**:

```csharp
public class EmployeeIdComparer : IEqualityComparer<Employee>
{
    public bool Equals(Employee? x, Employee? y) => x?.Id == y?.Id;

    public int GetHashCode(Employee obj) => obj.Id.GetHashCode();   // use the SAME field as Equals
}

var set = new HashSet<Employee>(new EmployeeIdComparer())
{
    new() { Id = 1, Name = "Ravi" },
    new() { Id = 1, Name = "Ravi" }
};
Console.WriteLine(set.Count);   // 1

var uniqueStaff = staff.Distinct(new EmployeeIdComparer()).ToList();
```

### The one rule you must remember

```text
If Equals(a, b) is true   →  GetHashCode(a) MUST equal GetHashCode(b)
```

Why? If two "equal" objects give different hash numbers, the HashSet looks in the **wrong drawer** and never finds the duplicate.
**Easy way to follow the rule:** use the **same fields** in both methods. For several fields, use `HashCode.Combine(Name, Age)`.

### Built-in comparers: you'll use these the most

You usually don't write your own. For strings, .NET already provides comparers:

```csharp
// Dictionary that treats "Apple", "APPLE" and "apple" as the same key
var stock = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
stock["Apple"] = 10;
Console.WriteLine(stock["APPLE"]);   // 10

var emails = new HashSet<string>(StringComparer.OrdinalIgnoreCase)
{
    "ravi@mail.com",
    "RAVI@mail.com"     // duplicate, ignored
};
```

### Simpler alternatives (modern C#)

```csharp
// .NET 6+: remove duplicates by one property, with no comparer class needed
var unique = staff.DistinctBy(e => e.Id).ToList();

// record types compare by value automatically
public record Point(int X, int Y);
var points = new HashSet<Point> { new(1, 2), new(1, 2) };   // Count == 1
```

### Where IEqualityComparer is used in real projects

- **Case-insensitive keys**, like usernames, email addresses, HTTP headers or config keys, with `StringComparer.OrdinalIgnoreCase`.
- **Removing duplicate records by a business key**, like duplicate customers with the same email in an imported file, or comparing two lists by ID (`Except`, `Intersect`, `Distinct`).

```csharp
// Which customers in the new file are not in the database yet? (compare by Email)
var newOnes = fileCustomers.Except(dbCustomers, new CustomerEmailComparer()).ToList();
```

---

## 6. Which One Do I Need?

```mermaid
flowchart TD
    A{"What do you need?"} -->|Sorting| B{"Is there ONE natural order,<br/>and can you edit the class?"}
    B -->|Yes| C["IComparable&lt;T&gt;<br/>(CompareTo inside the class)"]
    B -->|"No, or many orders"| D["IComparer&lt;T&gt;<br/>or a lambda / OrderBy"]
    A -->|"Duplicates / lookups"| E{"Is it a string?"}
    E -->|Yes| F["StringComparer.OrdinalIgnoreCase etc."]
    E -->|No| G{"Simple one-off?"}
    G -->|Yes| H["DistinctBy / record type"]
    G -->|"No, reused in HashSet/Dictionary"| I["IEqualityComparer&lt;T&gt;"]
```

### Summary table

| | IComparable\<T> | IComparer\<T> | IEqualityComparer\<T> |
|---|---|---|---|
| Question | Who comes first? | Who comes first? | Are they the same? |
| Method | `CompareTo(other)` | `Compare(x, y)` | `Equals(x, y)` + `GetHashCode(obj)` |
| Written where | Inside the class | Outside | Outside |
| How many per class | One | As many as you like | As many as you like |
| Used by | `Sort()`, `SortedSet`, `OrderBy` | `Sort(comparer)`, `SortedDictionary` | `HashSet`, `Dictionary`, `Distinct` |
| Real-world example | Sorting dates or versions | "Sort by price" button | Case-insensitive emails |

> **Related:** `IEquatable<T>` is the "inside the class" version of equality (`Equals(T other)`). It's what `IComparable` is to `IComparer`. Structs and records use it to compare without boxing.

---

## 7. Interview Questions

### Q1. What is the difference between IComparable and IComparer?

| | IComparable\<T> | IComparer\<T> |
|---|---|---|
| Where | Inside the class | Separate class or lambda |
| Method | `CompareTo(T other)` | `Compare(T x, T y)` |
| Number of orders | One default order | Unlimited |
| Can use on classes you don't own | No | Yes |

```csharp
staff.Sort();                                   // uses IComparable (default order)
staff.Sort(new ByNameComparer());               // uses IComparer (custom order)
```

---

### Q2. What does CompareTo return?

> **Answer:** A **negative** number if this object comes first, **0** if they're equal, and a **positive** number if it comes after.

```csharp
3.CompareTo(7);   // -1
7.CompareTo(7);   //  0
9.CompareTo(7);   //  1
```

---

### Q3. What happens when you call `list.Sort()` on a class without IComparable?

> **Answer:** It throws `InvalidOperationException` ("Failed to compare two elements"), because .NET doesn't know how to order the objects.

---

### Q4. How do you sort in descending order with a comparer?

> **Answer:** Swap `x` and `y`, or use LINQ `OrderByDescending`.

```csharp
staff.Sort((a, b) => b.Salary.CompareTo(a.Salary));   // high → low
var desc = staff.OrderByDescending(e => e.Salary);
```

---

### Q5. Why do you need IEqualityComparer?

> **Answer:** To tell `HashSet`, `Dictionary` or `Distinct` when two objects count as **the same**, without changing the class. For example: same Id means the same employee, or emails that are equal ignoring case.

---

### Q6. If you override Equals, why must you also override GetHashCode?

> **Answer:** Hash collections first use `GetHashCode` to pick a **bucket**, and only then call `Equals`. If two equal objects have different hash codes, they go in different buckets and the duplicate is never found.

```text
Equals(a, b) == true  →  GetHashCode(a) must == GetHashCode(b)
```

---

### Q7. Can two different objects have the same hash code?

> **Answer:** **Yes.** That's a **collision**, and it's allowed. `Equals` makes the final decision. (The reverse is not allowed: equal objects must have the same hash code.)

---

### Q8. How do you create a case-insensitive Dictionary?

```csharp
var dict = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
dict["Key"] = 1;
Console.WriteLine(dict["KEY"]);   // 1
```

---

### Q9. How do you remove duplicate objects by one property?

```csharp
var unique1 = staff.DistinctBy(e => e.Id).ToList();                // .NET 6+, simplest
var unique2 = staff.Distinct(new EmployeeIdComparer()).ToList();   // with a comparer
```

---

### Q10. How do records handle equality?

> **Answer:** Records compare by **value**: two records are equal if all their properties are equal. The compiler generates `Equals`, `GetHashCode` and `==` for you.

```csharp
record Point(int X, int Y);
Console.WriteLine(new Point(1, 2) == new Point(1, 2));   // True
```

---

### Q11. IEquatable\<T> vs IEqualityComparer\<T>?

| | IEquatable\<T> | IEqualityComparer\<T> |
|---|---|---|
| Where | Inside the class | Outside |
| Method | `Equals(T other)` | `Equals(x, y)` + `GetHashCode(obj)` |
| Purpose | The type's **default** equality | A **custom** equality for a specific collection |

---

Prev: [Collection Interfaces, IEnumerator and yield](03-Collection-Interfaces-and-Iterators.md) · Next: [Generics and Variance](05-Generics-and-Variance.md)

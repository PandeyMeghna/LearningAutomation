# Pass by Value vs Pass by Reference (ref) vs out

When you call a method, C# needs to know: **does the method get a copy of my variable, or my actual variable?**

| Way | Keyword | In simple words |
|---|---|---|
| Pass by value | *(nothing, the default)* | The method gets a **copy**. |
| Pass by reference | `ref` | The method gets **your actual variable**. It can read it and change it. |
| Pass by out | `out` | The method gets your actual variable **only to put a result into it**. |

```mermaid
flowchart LR
    A["Your variable x"] -->|"value (default)"| B["Method gets a COPY of x<br/>changes stay inside"]
    A -->|"ref"| C["Method uses x itself<br/>changes come back"]
    A -->|"out"| D["Method MUST fill x<br/>used to return a result"]
```

---

## 1. Pass by Value (the default)

The method gets a **photocopy**. Whatever it does to the copy, your original is safe.

```csharp
void AddTen(int number)
{
    number = number + 10;              // changes the copy only
    Console.WriteLine(number);         // 15
}

int x = 5;
AddTen(x);
Console.WriteLine(x);                  // 5  -> x did not change
```

```text
Caller:  x = 5
Method:  number = 5 (copy)  ->  number = 15
Back in caller:  x is still 5
```

**Why we need it:** it is safe. A method can't accidentally change your variables. That's why it's the default.

**Where we use it:** almost everywhere. 95% of methods you write use pass by value.

---

## 2. Pass by Reference (`ref`)

The method gets **your real variable**, not a copy. If it changes it, you see the change.

```csharp
void AddTen(ref int number)
{
    number = number + 10;              // changes the caller's variable
}

int x = 5;
AddTen(ref x);                         // you must write 'ref' here too
Console.WriteLine(x);                  // 15  -> x changed
```

```text
Caller:  x = 5
Method:  number IS x  ->  x = 15
Back in caller:  x is 15
```

### Rules for `ref`

- The variable **must have a value before** you pass it.
- You write `ref` in **both** places: the method and the call.
- The method **may** read it and **may** change it (both are optional).

### Classic example: swap two numbers

```csharp
void Swap(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

int first = 1, second = 2;
Swap(ref first, ref second);
Console.WriteLine($"{first}, {second}");   // 2, 1
```

Without `ref`, the swap would happen only on copies and nothing would change for the caller.

**Why we need it:** when a method must **update the caller's variable**.

**Where we use it:**
- Swapping values
- Updating a counter or total that the caller owns
- Passing a large `struct` without copying it (performance code)

---

## 3. Pass by `out`

`out` is like `ref`, but meant for **sending a result back**. Think of it as an *extra return value*.

```csharp
void GetFullName(out string fullName)
{
    fullName = "Asha Sharma";          // MUST assign before the method ends
}

string name;                           // no value needed
GetFullName(out name);
Console.WriteLine(name);               // Asha Sharma
```

### Rules for `out`

- The variable **doesn't need a value** before the call.
- The method **must** give it a value before it returns (otherwise compile error).
- The method **can't read** it before assigning it.

### The most common real use: `TryParse`

A method can only `return` one value. `TryParse` needs to tell you two things: "did it work?" and "what's the number?". So it returns a `bool` and gives the number through `out`.

```csharp
string input = "123";

if (int.TryParse(input, out int result))   // declare the variable right here
{
    Console.WriteLine(result + 1);          // 124
}
else
{
    Console.WriteLine("Not a number");
}
```

Other everyday examples:

```csharp
var prices = new Dictionary<string, decimal> { ["apple"] = 50 };

if (prices.TryGetValue("apple", out decimal price))
    Console.WriteLine(price);               // 50

DateTime.TryParse("2026-12-16", out DateTime date);
```

If you don't need the value, use `_` (discard):

```csharp
bool isNumber = int.TryParse("abc", out _);  // false
```

**Why we need it:** to return **more than one value** from a method, especially "success + result".

**Where we use it:** `TryParse`, `TryGetValue`, and your own `TryXxx` methods.

---

## 4. ref vs out side by side

| | `ref` | `out` |
|---|---|---|
| Must have a value before calling? | Yes | No |
| Method must assign it? | No | **Yes** |
| Method can read it before assigning? | Yes | No |
| Direction of data | Two-way (in and out) | One-way (out only) |
| Typical use | Swap, update caller's value | `TryParse`, return extra values |

```mermaid
flowchart TD
    Q{"What does the method need to do<br/>with your variable?"} -->|"Just use the value"| V["Pass by value (default)"]
    Q -->|"Read it AND change it"| R["ref"]
    Q -->|"Only give back a result"| O["out"]
```

---

## 5. The Confusing Part: Reference Types (objects)

People often think "objects are passed by reference". **Not exactly.** Even for objects, C# passes **a copy of the reference** (the address) by default.

So there are two different things:
- **Changing the object** (its properties) → caller sees it, because both point to the same object.
- **Replacing the object** (`= new ...`) → caller does **not** see it, unless you use `ref`.

```csharp
class Person { public string Name; }

void Rename(Person p)
{
    p.Name = "Ravi";                // changes the SAME object -> caller sees it
}

void Replace(Person p)
{
    p = new Person { Name = "New" };// p now points to a new object; caller's variable doesn't move
}

void ReplaceWithRef(ref Person p)
{
    p = new Person { Name = "New" };// caller's variable now points to the new object
}

var person = new Person { Name = "Asha" };

Rename(person);
Console.WriteLine(person.Name);     // Ravi

Replace(person);
Console.WriteLine(person.Name);     // Ravi  (not "New")

ReplaceWithRef(ref person);
Console.WriteLine(person.Name);     // New
```

```text
Rename:   person ──► [Person "Asha"] ◄── p        p.Name = "Ravi" -> same object changes

Replace:  person ──► [Person "Ravi"]
          p      ──► [Person "New"]                only p moved, person did not

ReplaceWithRef:  p IS person  ->  person ──► [Person "New"]
```

Summary table:

| What you pass | Without `ref` | With `ref` |
|---|---|---|
| Value type (`int`, `struct`) | Copy of the value. Changes are lost. | Original variable. Changes come back. |
| Reference type (class object) | Copy of the address. Property changes are seen, `= new` is not. | Original variable. Even `= new` is seen. |

---

## 6. Bonus: `in` (read-only reference)

`in` passes your variable by reference but the method **can't change it**. It's only used for performance, to avoid copying a **large struct**. You'll rarely need it in normal code.

```csharp
void Print(in BigStruct data)
{
    // data = new BigStruct();   // compile error: can't change it
    Console.WriteLine(data.Value);
}
```

---

## 7. Interview Questions

**Q1. What is the difference between pass by value and pass by reference?**
By value, the method gets a copy, so changes don't affect the caller. By reference (`ref`), the method works on the caller's actual variable, so changes are visible to the caller.

**Q2. What is the difference between `ref` and `out`?**
`ref`: the variable must be initialized before the call; the method may read and change it. `out`: the variable needn't be initialized; the method must assign it before returning. Use `ref` for two-way data and `out` for returning extra results.

**Q3. Are objects passed by reference in C#?**
No. By default, a **copy of the reference** is passed. The method can change the object's properties (same object), but if it assigns a new object to the parameter, the caller won't see it. Only `ref` lets the method replace the caller's object.

**Q4. Why does `int.TryParse` use `out`?**
It needs to return two things: whether parsing succeeded (`bool`) and the parsed number. The `bool` is the return value, and the number comes through `out`. This avoids throwing exceptions for bad input.

**Q5. What's the output?**
```csharp
void Change(int[] arr) { arr[0] = 99; arr = new int[] { 1, 2, 3 }; }

int[] nums = { 10, 20 };
Change(nums);
Console.WriteLine(nums[0]);
```
`99`. `arr[0] = 99` changes the shared array. `arr = new ...` only changes the local copy of the reference.

**Q6. Can you use `ref` or `out` in an `async` method?**
No. Async methods may continue after the caller has moved on, so a reference to the caller's variable could become invalid. Return a tuple instead, e.g. `Task<(bool ok, int value)>`.

**Q7. Can you overload methods that differ only by `ref` and `out`?**
No, the compiler treats them as the same signature. You can overload `M(int x)` and `M(ref int x)`.

**Q8. When would you prefer returning a tuple over using `out`?**
When you return several values that aren't the "Try" pattern, or in async methods. Example: `(int min, int max) GetRange(int[] data)` is cleaner than two `out` parameters.

---

Prev: [Boxing & Unboxing](03-Boxing-and-Unboxing.md)

See also: [Methods and Parameters](../01-Basics/03-Methods-and-Parameters.md) (deeper details on `ref`, `out`, `in`, `params`) · [Value vs Reference Types](01-Value-vs-Reference-Types.md)

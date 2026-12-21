# Validation: Data Annotations, FluentValidation and Remote Validation

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. Validation Basics and ModelState](#1-validation-basics-and-modelstate)
- [2. Data Annotations](#2-data-annotations)
- [3. FluentValidation](#3-fluentvalidation)
- [4. Client-Side and Remote Validation](#4-client-side-and-remote-validation)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Users make typos, leave fields empty and sometimes send deliberately bad data. Before your app saves an order or creates an account, it must check that the input makes sense: the email looks like an email, the quantity is between 1 and 100, the end date is after the start date. That checking is called **validation**. ASP.NET Core runs validation automatically right after [model binding](03-Model-Binding-FromBody-FromQuery-FromRoute.md) and stores the results in `ModelState`. You describe the rules either with **data annotations** (attributes on properties) or with **FluentValidation** (a popular library where rules are written in C# code). For HTML forms, the same rules can also run in the browser (**client-side validation**), and **remote validation** lets the browser ask the server questions like "is this username free?". Interviewers love asking how these fit together and which one to choose.

This note covers:
- **Validation basics and ModelState**: when validation runs, how errors are stored and how to return them.
- **Data annotations**: built-in attributes, custom attributes and `IValidatableObject`.
- **FluentValidation**: writing validators in code, registering them, and running them.
- **Client-side and remote validation**: jQuery unobtrusive validation and the `[Remote]` attribute.

**Summary to remember:** binding fills the model, **validation checks it**, and both write errors into **`ModelState`**. Always check `ModelState.IsValid` in MVC (or let `[ApiController]` return 400 for you). Use **data annotations** for simple field rules, **FluentValidation** for complex or conditional rules. Client-side and remote validation are for **user experience only**; the **server must always validate again**.

**Before you read this:** [Model binding](03-Model-Binding-FromBody-FromQuery-FromRoute.md) and [Controllers and actions](01-MVC-Pattern-Controllers-and-Actions.md). [Filters](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md) help for the "validation filter" example.

---

## 1. Validation Basics and ModelState

### 🧭 In a Nutshell

- **Validation** ⭐ checks that bound data follows your rules. In MVC it runs **automatically after model binding and before the action executes**.
- **`ModelState`** ⭐ is a dictionary on the controller holding, for each field, the raw value and any **errors** from binding **and** validation.
- `ModelState.IsValid` is `true` only when there are no errors.
- **Validation does not stop the action** in a normal MVC controller. You must check `IsValid` yourself. With `[ApiController]`, a filter returns **400 Bad Request with ProblemDetails** automatically (details in [Building APIs](../../03-Web-API/02-Building-APIs/README.md)).

```mermaid
flowchart LR
    A["Request"] --> B["Model binding"]
    B -->|"conversion errors"| MS["ModelState"]
    B --> C["Validation (attributes, IValidatableObject)"]
    C -->|"rule errors"| MS
    MS --> D{"[ApiController]?"}
    D -->|"Yes and invalid"| E["Automatic 400 ProblemDetails"]
    D -->|"No"| F["Action runs: you check ModelState.IsValid"]
```

### 🎯 Why Do We Need It?

Validation gives you **clean data and clear feedback**. Your services can trust that inputs are well formed, the database doesn't fill with junk, and users see exactly which field to fix. It is also a **security layer**: limits on length and range stop many abuse cases early.

Without it, bad input travels into business logic and the database, causing exceptions deep in the code (500 errors), corrupt data, or security holes. Users get a generic error page instead of "Email is required".

### 🌍 Real-Life Analogy and Real Project View

**Analogy: airport check-in.** The agent (validation) checks your passport, ticket and bag weight **before** you reach the gate (business logic). Problems are written on a list (ModelState) and you're told exactly what's wrong, instead of being turned away at the plane.

**Real project view:** an MVC form action checks `ModelState.IsValid` and re-displays the form with errors. An API controller relies on `[ApiController]`'s automatic 400. **Business rules that need the database** ("this email is already registered", "stock is too low") are checked in the service layer and added to `ModelState` or returned as errors.

What goes wrong if done the other way:
- **Not checking `IsValid`** in MVC: invalid data gets saved.
- **Only validating in the browser:** anyone can bypass JavaScript with Postman or curl.
- **Validating only in the database** (constraints): users get a 500 error and a cryptic SQL message instead of a friendly field error.

### 💻 Code Examples

**Simplest example: MVC form with validation.**

```csharp
using System.ComponentModel.DataAnnotations;

public class SignUpForm
{
    [Required] public string Name { get; set; } = "";
    [Required, EmailAddress] public string Email { get; set; } = "";
}

public class AccountController : Controller
{
    [HttpGet] public IActionResult SignUp() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public IActionResult SignUp(SignUpForm form)
    {
        if (!ModelState.IsValid)
            return View(form);                 // show the form again with error messages

        return RedirectToAction("Welcome");
    }
}
// POST Name=&Email=abc
// ModelState errors: Name → "The Name field is required."
//                    Email → "The Email field is not a valid e-mail address."
```

**Adding a business-rule error and reading all errors:**

```csharp
[HttpPost, ValidateAntiForgeryToken]
public async Task<IActionResult> SignUp(SignUpForm form, [FromServices] IUserService users)
{
    if (ModelState.IsValid && await users.EmailExistsAsync(form.Email))
        ModelState.AddModelError(nameof(form.Email), "This email is already registered.");

    if (!ModelState.IsValid)
    {
        foreach (var (field, entry) in ModelState)
            foreach (var err in entry.Errors)
                Console.WriteLine($"{field}: {err.ErrorMessage}");
        return View(form);
    }

    await users.CreateAsync(form);
    return RedirectToAction("Welcome");
}
// Output (console): Email: This email is already registered.
```

**API controller: returning errors as ProblemDetails yourself** (when not using `[ApiController]`):

```csharp
if (!ModelState.IsValid)
    return ValidationProblem(ModelState);
// Output (400, application/problem+json):
// {"title":"One or more validation errors occurred.","status":400,
//  "errors":{"Email":["The Email field is not a valid e-mail address."]}}
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ModelState.IsValid` ⭐ | `true` when there are no binding or validation errors. |
| `ModelState.AddModelError(key, msg)` ⭐ | Add your own error (use `""` as key for a form-level error). |
| `ModelState.Remove(key)` | Forget a field's state (e.g. a field you don't need for this action). |
| `ModelState.Clear()` | Remove all entries (e.g. before changing values you show in the view). |
| `TryValidateModel(model)` | Re-run validation on an object (e.g. after changing it in code). |
| `ValidationProblem(ModelState)` | Returns 400 with a standard ProblemDetails JSON body. |
| `[ApiController]` | Automatic 400 when ModelState is invalid (see [Building APIs](../../03-Web-API/02-Building-APIs/README.md)). |
| `ApiBehaviorOptions.InvalidModelStateResponseFactory` | Customise that automatic 400 response. |

### 🔑 Key Takeaway

Binding + validation → **ModelState**. In MVC you check `IsValid`; `[ApiController]` checks it for you. The server is always the final judge.

**Memory hook:** "**Bind, validate, check, then act.**"

---

## 2. Data Annotations

### 🧭 In a Nutshell

**Data annotations** ⭐ are attributes from `System.ComponentModel.DataAnnotations` that you put on model properties to declare rules. MVC reads them during validation (and also uses them for client-side validation and display labels).

| Attribute | Rule | Example |
|---|---|---|
| ⭐ `[Required]` | Not null / not empty string | `[Required] string Name` |
| ⭐ `[StringLength(max, MinimumLength = n)]` | Text length | `[StringLength(50, MinimumLength = 2)]` |
| `[MinLength(n)]`, `[MaxLength(n)]` | Length of a string or collection | `[MaxLength(10)] List<string> Tags` |
| ⭐ `[Range(min, max)]` | Number (or date) range | `[Range(1, 100)] int Quantity` |
| `[EmailAddress]`, `[Phone]`, `[Url]`, `[CreditCard]` | Format checks | `[EmailAddress] string Email` |
| `[RegularExpression("...")]` | Matches a regex | `[RegularExpression(@"^\d{6}$")] string Pin` |
| `[Compare("Other")]` | Equal to another property | `ConfirmPassword` |
| `[Display(Name = "...")]` | Friendly field name in messages and labels | `[Display(Name = "Date of birth")]` |
| `[Remote(...)]` | Server check called from the browser | see section 4 |

Each attribute accepts `ErrorMessage = "..."` to change the message, and `{0}` in it is replaced by the display name.

For rules **across several properties**, implement **`IValidatableObject`** on the model, or write a **custom `ValidationAttribute`**.

**Nullable reference types:** with `<Nullable>enable</Nullable>`, MVC treats a **non-nullable** reference property (`string Name`) as if it had `[Required]`. Use `string?` for optional fields.

### 🎯 Why Do We Need It?

Data annotations give you **rules that live on the model itself**, so they apply everywhere the model is used: controllers, client-side validation, Swagger docs, and EF Core column sizes. One attribute, many benefits, almost no code.

Without them, every action would repeat `if (string.IsNullOrEmpty(form.Name)) ...` checks, and the browser, the API docs and the database would each have their own, slightly different copy of the rules.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: labels on a form.** A printed form says "Required", "Max 50 letters", "Format: DD/MM/YYYY" next to each box. Anyone filling or checking the form reads the same labels.

**Real project view:** most MVC sites and small-to-medium APIs use data annotations for straightforward field rules. Teams add a few custom attributes (e.g. `[FutureDate]`) and use `IValidatableObject` for "end after start" rules. When rules grow complex or need DI services, they move to FluentValidation.

What goes wrong if done the other way:
- **Annotations on EF entities used as input models:** the same class serves the database and the form, so changing a rule for one screen affects all of them. Put annotations on **input models / DTOs**.
- **`[Required]` on a non-nullable `int`:** it can never fail, because an `int` always has a value (0). Use `int?` with `[Required]`, or `[Range(1, ...)]`.
- **Database calls inside attributes:** attributes are created and cached by the framework and have no constructor injection; DB checks there are awkward and hard to test. Do them in the service or with FluentValidation.

### 💻 Code Examples

**Simplest example: common attributes.**

```csharp
using System.ComponentModel.DataAnnotations;

public class RegisterInput
{
    [Required, StringLength(50, MinimumLength = 2)]
    public string Name { get; set; } = "";

    [Required, EmailAddress]
    public string Email { get; set; } = "";

    [Range(18, 120, ErrorMessage = "{0} must be between {1} and {2}.")]
    public int Age { get; set; }

    [Required, DataType(DataType.Password)]
    public string Password { get; set; } = "";

    [Compare(nameof(Password), ErrorMessage = "Passwords do not match.")]
    public string ConfirmPassword { get; set; } = "";
}
// Age = 10 → "Age must be between 18 and 120."
// ConfirmPassword differs → "Passwords do not match."
```

**Custom attribute: a date that must be in the future.**

```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult? IsValid(object? value, ValidationContext context)
    {
        if (value is DateOnly d && d <= DateOnly.FromDateTime(DateTime.Today))
            return new ValidationResult(ErrorMessage ?? $"{context.DisplayName} must be in the future.");

        return ValidationResult.Success;     // null values pass; combine with [Required] if needed
    }
}

public class BookingInput
{
    [Required, FutureDate]
    public DateOnly? CheckIn { get; set; }
}
// CheckIn = yesterday → "CheckIn must be in the future."
```

**Cross-property rules with `IValidatableObject`:**

```csharp
public class BookingRange : IValidatableObject
{
    [Required] public DateOnly? From { get; set; }
    [Required] public DateOnly? To { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (From is not null && To is not null && To <= From)
            yield return new ValidationResult("'To' must be after 'From'.", [nameof(To)]);
    }
}
```

Step by step (validation order):
1. Property attributes run first (`[Required]` on `From` and `To`).
2. **Only if all property attributes pass**, `Validate()` runs. So `From`/`To` are not null inside it.
3. Each `ValidationResult` lists the member names it belongs to, so the error shows next to the right field (`To`).

**Validating outside MVC** (e.g. in a console app or service):

```csharp
var input = new RegisterInput { Name = "A", Email = "x" };
var results = new List<ValidationResult>();
bool ok = Validator.TryValidateObject(input, new ValidationContext(input), results, validateAllProperties: true);

Console.WriteLine(ok);                                // Output: False
foreach (var r in results) Console.WriteLine(r.ErrorMessage);
// Output: The field Name must be a string with a minimum length of 2 and a maximum length of 50.
// Output: The Email field is not a valid e-mail address.
// Output: The Password field is required.
```

**Minimal APIs (.NET 10+):** call `builder.Services.AddValidation();` and Minimal API endpoints validate data annotations automatically and return 400 ProblemDetails. Earlier versions needed a filter or a library.

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `ValidationAttribute.IsValid(value, context)` | Override this in a custom attribute; return `ValidationResult.Success` or an error. |
| `ValidationContext.DisplayName` | The field's friendly name (from `[Display]` or the property name). |
| `ValidationContext.ObjectInstance` | The whole model, if you need other properties. |
| `ValidationContext.GetService(typeof(T))` | Get a DI service inside an attribute (works in MVC, but harder to test). |
| `IValidatableObject.Validate(context)` | Cross-property rules on the model itself. |
| `Validator.TryValidateObject(...)` | Run annotation validation manually anywhere. |
| `ErrorMessage` | Custom message; placeholders `{0}` = name, `{1}`, `{2}` = attribute arguments. |
| `[Display(Name = "...")]` | Friendly name used in messages and `<label asp-for>`. |

### 🏢 Where It's Used in Real Projects

**1. API DTO with annotations and `[ApiController]` auto-400.**

```csharp
public record CreateProductDto(
    [Required, StringLength(100)] string Name,
    [Range(0.01, 100000)] decimal Price);

[ApiController, Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateProductDto dto) => Ok(dto);   // never runs if invalid
}
// POST {"name":"","price":0} → 400 with errors for Name and Price
```

**2. Shared rules with EF Core:** `[StringLength(100)]` on an input model gives a friendly error, while `HasMaxLength(100)` in EF config sets the column size. Keep the two numbers in one constant to avoid drift.

```csharp
public static class Limits { public const int ProductName = 100; }
// [StringLength(Limits.ProductName)] on the DTO, .HasMaxLength(Limits.ProductName) in EF
```

### 🔑 Key Takeaway

Data annotations = rules as attributes on the model. Custom rules → `ValidationAttribute`; cross-field rules → `IValidatableObject` (runs only after property rules pass).

**Memory hook:** "**Attributes for fields, IValidatableObject for friends (fields together).**"

---

## 3. FluentValidation

### 🧭 In a Nutshell

**FluentValidation** ⭐ is a popular open-source library (NuGet: `FluentValidation`, plus `FluentValidation.DependencyInjectionExtensions` for DI registration) where you write validation rules **in a separate class**, using a **fluent** (chained method) syntax:

```csharp
public class RegisterValidator : AbstractValidator<RegisterInput>
{
    public RegisterValidator()
    {
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Age).InclusiveBetween(18, 120);
    }
}
```

- Rules live in a **validator class**, not on the model, so the model stays a clean POCO (plain old CLR object).
- Validators are normal classes: they can take **DI services** in the constructor and run **async** checks.
- You run it by injecting `IValidator<T>` and calling `ValidateAsync`, then copying errors into `ModelState` or returning them.

### 🎯 Why Do We Need It?

FluentValidation gives you **readable, testable rules for complex cases**: conditional rules (`When`), rules for each item in a collection, async database checks, reusable rule sets, and clear custom messages. Each validator can be unit tested on its own, without MVC.

With only data annotations, complex rules turn into many custom attributes and long `IValidatableObject` methods, and you can't easily inject a repository into an attribute.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a checklist kept by an inspector vs labels on a box.** Data annotations are labels stuck on each item. FluentValidation is a **separate inspector with a checklist** who can look at the whole shipment, phone the warehouse (DI service), and apply "if fragile, then..." rules.

**Real project view:** larger APIs (especially with Clean Architecture / CQRS and MediatR) put one validator per command or request DTO in the application layer, register all validators by assembly scan, and run them in a pipeline behaviour or an action filter.

What goes wrong if done the other way:
- **Using the old auto-validation package** (`FluentValidation.AspNetCore` with `AddFluentValidationAutoValidation`): the FluentValidation authors no longer recommend it, it can't run async rules in the MVC pipeline, and it is no longer maintained. Prefer **manual validation** or your own filter.
- **Registering validators as singletons that use scoped services** (like a `DbContext`): a [captive dependency](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) bug. Use the default (scoped) lifetime from `AddValidatorsFromAssemblyContaining`.
- **Mixing both systems for the same model** without a plan: users see errors from two sources with different wording. Pick one per model.

### 💻 Code Examples

**Simplest example: a validator run manually.**

```csharp
using FluentValidation;

public record CreateUserDto(string Name, string Email, int Age);

public class CreateUserValidator : AbstractValidator<CreateUserDto>
{
    public CreateUserValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(50);
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Age).InclusiveBetween(18, 120).WithMessage("Age must be 18 to 120.");
    }
}

var result = new CreateUserValidator().Validate(new CreateUserDto("", "bad", 10));
Console.WriteLine(result.IsValid);                     // Output: False
foreach (var e in result.Errors)
    Console.WriteLine($"{e.PropertyName}: {e.ErrorMessage}");
// Output: Name: 'Name' must not be empty.
// Output: Email: 'Email' is not a valid email address.
// Output: Age: Age must be 18 to 120.
```

**Fuller version: DI, async rule, conditional rule, collections, and use in a controller.**

```csharp
public record OrderLineDto(int ProductId, int Quantity);
public record CreateOrderDto(string CustomerEmail, bool IsGift, string? GiftMessage, List<OrderLineDto> Lines);

public class CreateOrderValidator : AbstractValidator<CreateOrderDto>
{
    public CreateOrderValidator(ICustomerRepository customers)       // DI works
    {
        RuleFor(x => x.CustomerEmail)
            .NotEmpty().EmailAddress()
            .MustAsync(async (email, ct) => await customers.ExistsAsync(email, ct))
            .WithMessage("Unknown customer.");

        RuleFor(x => x.GiftMessage)
            .NotEmpty().MaximumLength(200)
            .When(x => x.IsGift);                                    // only for gifts

        RuleFor(x => x.Lines).NotEmpty();
        RuleForEach(x => x.Lines).ChildRules(line =>
        {
            line.RuleFor(l => l.Quantity).InclusiveBetween(1, 100);
        });
    }
}
```

```csharp
// Program.cs
builder.Services.AddValidatorsFromAssemblyContaining<CreateOrderValidator>();   // registers all validators
```

```csharp
public static class ValidationExtensions
{
    public static void AddToModelState(this FluentValidation.Results.ValidationResult result,
                                       ModelStateDictionary modelState)
    {
        foreach (var error in result.Errors)
            modelState.AddModelError(error.PropertyName, error.ErrorMessage);
    }
}

[Route("api/orders")]
public class OrdersController(IValidator<CreateOrderDto> validator) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateOrderDto dto, CancellationToken ct)
    {
        var result = await validator.ValidateAsync(dto, ct);
        if (!result.IsValid)
        {
            result.AddToModelState(ModelState);
            return ValidationProblem(ModelState);                    // 400 ProblemDetails
        }
        return Ok("created");
    }
}
// POST {"customerEmail":"x@y.com","isGift":true,"giftMessage":"","lines":[{"productId":1,"quantity":0}]}
// Output (400): errors: GiftMessage: 'Gift Message' must not be empty.
//                       Lines[0].Quantity: 'Quantity' must be between 1 and 100. You entered 0.
```

Step by step:
1. `AddValidatorsFromAssemblyContaining` scans the assembly and registers every `AbstractValidator<T>` as `IValidator<T>` (scoped by default).
2. The controller receives `IValidator<CreateOrderDto>` by constructor injection.
3. `ValidateAsync` runs all rules, including the async database check.
4. Errors are copied into `ModelState` so the response format matches the rest of the app.

**Minimal API version with an endpoint filter:**

```csharp
app.MapPost("/api/users", async (CreateUserDto dto, IValidator<CreateUserDto> v) =>
{
    var r = await v.ValidateAsync(dto);
    return r.IsValid ? Results.Ok() : Results.ValidationProblem(r.ToDictionary());
});
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `AbstractValidator<T>` ⭐ | Base class for a validator of type `T`. |
| `RuleFor(x => x.Prop)` ⭐ | Start rules for one property. |
| `RuleForEach(x => x.List)` | Apply rules to every item in a collection. |
| `NotEmpty()`, `NotNull()`, `EmailAddress()`, `Length(a,b)`, `MaximumLength(n)` | Common built-in rules. |
| `InclusiveBetween(a,b)`, `GreaterThan(n)`, `LessThanOrEqualTo(n)` | Number/date comparisons. |
| `Must(pred)` / `MustAsync(pred)` | Custom rule (sync / async). |
| `When(cond)` / `Unless(cond)` | Only apply the rules if the condition is true/false. |
| `WithMessage("...")` | Custom error message. |
| `SetValidator(new ChildValidator())` | Reuse another validator for a nested object. |
| `RuleLevelCascadeMode = CascadeMode.Stop` | Stop at the first failing rule for a property. |
| `Validate(obj)` / `ValidateAsync(obj, ct)` | Run the rules; returns `ValidationResult` with `IsValid` and `Errors`. |
| `result.ToDictionary()` | Errors as `Dictionary<string, string[]>` (for `Results.ValidationProblem`). |
| `AddValidatorsFromAssemblyContaining<T>()` | Registers all validators found in an assembly. |

### 🏢 Where It's Used in Real Projects

**1. Unit testing a validator** (no web server needed):

```csharp
[Fact]
public void Age_under_18_fails()
{
    var v = new CreateUserValidator();
    var r = v.Validate(new CreateUserDto("Ana", "ana@x.com", 16));
    Assert.Contains(r.Errors, e => e.PropertyName == "Age");
}
```

**2. A reusable action filter so controllers don't repeat validation code** (see [Filters](../04-Middleware-and-Filters/03-Filters-and-Middleware-vs-Filters.md)):

```csharp
public class FluentValidationFilter(IServiceProvider sp) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext ctx, ActionExecutionDelegate next)
    {
        foreach (var arg in ctx.ActionArguments.Values.Where(a => a is not null))
        {
            var validatorType = typeof(IValidator<>).MakeGenericType(arg!.GetType());
            if (sp.GetService(validatorType) is IValidator validator)
            {
                var result = await validator.ValidateAsync(new ValidationContext<object>(arg));
                foreach (var e in result.Errors) ctx.ModelState.AddModelError(e.PropertyName, e.ErrorMessage);
            }
        }
        if (!ctx.ModelState.IsValid) { ctx.Result = new BadRequestObjectResult(new ValidationProblemDetails(ctx.ModelState)); return; }
        await next();
    }
}
// builder.Services.AddControllers(o => o.Filters.Add<FluentValidationFilter>());
```

### 🤔 Which One Should I Use?

| | Data annotations | FluentValidation |
|---|---|---|
| Where rules live | On the model (attributes) | Separate validator class |
| Setup | Built in | NuGet package |
| Simple field rules | ⭐ Very easy | Easy |
| Conditional / cross-field rules | `IValidatableObject`, custom attributes | ⭐ `When`, `Must`, natural |
| DI services and async DB checks | Awkward | ⭐ Constructor injection, `MustAsync` |
| Unit testing rules | Possible (`Validator.TryValidateObject`) | ⭐ Very easy |
| Client-side (jQuery) validation in MVC | ⭐ Automatic | Not automatic (only basic rules with extra packages) |
| Automatic in pipeline | ✅ (MVC, `[ApiController]`, .NET 10 Minimal APIs) | Manual call or your own filter |

Rule of thumb: **MVC forms with simple rules → data annotations. APIs with complex business rules → FluentValidation.**

### 🔑 Key Takeaway

FluentValidation keeps rules in testable classes with DI and async support. Register with `AddValidatorsFromAssemblyContaining`, inject `IValidator<T>`, call `ValidateAsync`, and turn errors into a 400.

**Memory hook:** "**Annotations = sticky labels. Fluent = inspector with a checklist.**"

---

## 4. Client-Side and Remote Validation

### 🧭 In a Nutshell

- **Client-side validation** checks the form **in the browser** before it is sent. In MVC, tag helpers turn your data annotations into `data-val-*` HTML attributes, and the **jQuery Unobtrusive Validation** script reads them and shows errors instantly.
- **Remote validation** ⭐ is a special case: the `[Remote]` attribute makes the browser call a **server action via AJAX** while the user types (e.g. "is this username taken?") and show the answer next to the field.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser (jQuery validation)
    participant S as Server
    U->>B: types email, leaves the field
    B->>B: Required and EmailAddress checked locally
    B->>S: GET /Account/CheckEmail?Email=ana@x.com
    S-->>B: false, or a message like Email already in use
    B-->>U: shows message under the field
    U->>B: submits form
    B->>S: POST /Account/Register
    S->>S: ALL rules checked again on the server
```

Client-side validation is **only for user experience**. It can be turned off or bypassed, so the server always validates again.

### 🎯 Why Do We Need It?

It gives users **instant feedback** without a round trip: no waiting for a full page reload to learn that the email field is empty. Remote validation adds checks that need server data ("username taken") while still feeling instant. Fewer bad submissions also means less server load.

Without it, every typo means submit → wait → page reload → fix → submit again, which frustrates users and loses sign-ups.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a self-checkout machine.** It warns you immediately "unexpected item in bagging area" (client-side). For age-restricted items it calls a staff member to check (remote validation). But the store still has security at the exit (server validation), because machines can be fooled.

**Real project view:** MVC registration and checkout forms use data annotations + tag helpers + `_ValidationScriptsPartial` for instant feedback, with `[Remote]` on username/email. SPAs (React, Angular) don't use jQuery validation; they repeat simple rules in the frontend and call an API endpoint for "is it available?" checks. In both cases the server re-checks everything on submit.

What goes wrong if done the other way:
- **Trusting `[Remote]` alone:** it's never run on the server during the POST. Two users can still register the same email at the same moment. Check again in the POST action and use a **unique index** in the database.
- **Forgetting the scripts:** without jQuery, jQuery Validation and the unobtrusive script, no client-side validation happens (the server still validates).
- **Heavy remote actions:** each key-up/blur event calls the server. Keep the action fast and consider rate limiting.

### 💻 Code Examples

**Simplest example: client-side validation in a Razor form.**

```cshtml
@model RegisterInput

<form asp-action="Register" method="post">
    <div asp-validation-summary="ModelOnly"></div>

    <label asp-for="Email"></label>
    <input asp-for="Email" />
    <span asp-validation-for="Email"></span>

    <button type="submit">Register</button>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />   @* jQuery Validation + Unobtrusive *@
}
```

The `<input asp-for="Email" />` tag helper renders something like:

```html
<input type="email" id="Email" name="Email" value=""
       data-val="true"
       data-val-required="The Email field is required."
       data-val-email="The Email field is not a valid e-mail address." />
```

The unobtrusive script reads those `data-val-*` attributes and validates in the browser.

**Remote validation: checking if an email is free.**

```csharp
public class RegisterInput
{
    [Required, EmailAddress]
    [Remote(action: "CheckEmail", controller: "Account", ErrorMessage = "Email already in use.")]
    public string Email { get; set; } = "";
}

public class AccountController(IUserService users) : Controller
{
    [AcceptVerbs("GET", "POST")]
    public async Task<IActionResult> CheckEmail(string email)
    {
        bool taken = await users.EmailExistsAsync(email);
        return Json(!taken);                       // true = valid; false = show ErrorMessage
        // or return Json($"{email} is already in use.") to send a custom message
    }

    [HttpPost, ValidateAntiForgeryToken]
    public async Task<IActionResult> Register(RegisterInput input)
    {
        // Remote is NOT run on the server: check again
        if (await users.EmailExistsAsync(input.Email))
            ModelState.AddModelError(nameof(input.Email), "Email already in use.");

        if (!ModelState.IsValid) return View(input);
        await users.CreateAsync(input);
        return RedirectToAction("Welcome");
    }
}
// Browser calls: GET /Account/CheckEmail?Email=ana%40x.com
// Server output: true   (or false / "ana@x.com is already in use.")
```

Step by step:
1. The tag helper adds `data-val-remote-url="/Account/CheckEmail"` to the input.
2. When the user leaves the field, jQuery Validation sends an AJAX GET with the field's value (named after the property: `Email`).
3. The action returns JSON `true` (valid), `false` (use `ErrorMessage`) or a string (use that as the message).
4. On submit, the POST action checks again, because `[Remote]` only runs in the browser.

**Sending extra fields with the remote check:**

```csharp
[Remote("CheckUsername", "Account", AdditionalFields = nameof(TenantId))]
public string Username { get; set; } = "";
public int TenantId { get; set; }

[AcceptVerbs("GET", "POST")]
public IActionResult CheckUsername(string username, int tenantId) => Json(true);
```

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `asp-for` on `<input>` | Renders the input and its `data-val-*` rules from annotations. |
| `<span asp-validation-for="X">` | Shows the error message for field X. |
| `<div asp-validation-summary="All \| ModelOnly">` | Shows a list of errors (all, or only form-level ones). |
| `_ValidationScriptsPartial` | Partial view in the template that includes jQuery Validation scripts. |
| `[Remote(action, controller)]` ⭐ | Makes the browser call that action to validate the field. |
| `AdditionalFields = "A,B"` | Sends other form fields along with the remote check. |
| `HttpMethod = "POST"` | Use POST for the remote call instead of GET. |
| `Json(true)` / `Json(false)` / `Json("msg")` | The remote action's answer: valid / default message / custom message. |
| `[PageRemote]` | The Razor Pages version of `[Remote]`. |
| `HtmlHelperOptions.ClientValidationEnabled` | Turn client-side validation attributes on/off globally. |

### 🏢 Where It's Used in Real Projects

**1. Username availability on a sign-up page** (shown above), with a unique database index as the final guard.

**2. Custom client-side rule for a custom attribute.** To make `[FutureDate]` work in the browser too, implement `IClientModelValidator` to add `data-val-futuredate` and write a small JS adapter:

```csharp
public class FutureDateAttribute : ValidationAttribute, IClientModelValidator
{
    public void AddValidation(ClientModelValidationContext ctx)
    {
        ctx.Attributes["data-val"] = "true";
        ctx.Attributes["data-val-futuredate"] = ErrorMessage ?? "Date must be in the future.";
    }
    // IsValid(...) as in section 2
}
```

```javascript
$.validator.addMethod("futuredate", v => !v || new Date(v) > new Date());
$.validator.unobtrusive.adapters.addBool("futuredate");
```

### 🤔 Which One Should I Use?

| Check | Where |
|---|---|
| Format, required, length, range | Data annotations → server + automatic client-side |
| Needs server data while typing ("is it free?") | `[Remote]` (MVC) or an API call from the SPA, **plus** a server re-check |
| Final decision | ⭐ **Always the server** (and DB constraints for uniqueness) |

### 🔑 Key Takeaway

Client-side and remote validation make forms friendly; server validation keeps data safe. `[Remote]` calls an action that returns `true`/`false`/message, and must be re-checked on POST.

**Memory hook:** "**Browser checks are for comfort, server checks are for truth.**"

---

## Common Mistakes and Gotchas

### Validation Basics and ModelState

- Not checking `ModelState.IsValid` in MVC actions.

```csharp
// ❌ Saves invalid data
[HttpPost] public IActionResult Save(Input m) { _svc.Save(m); return Ok(); }

// ✅
[HttpPost] public IActionResult Save(Input m)
{
    if (!ModelState.IsValid) return View(m);
    _svc.Save(m); return RedirectToAction("Index");
}
```

- Expecting the action to stop automatically on invalid input without `[ApiController]`.
- Changing a model property in the POST action and wondering why the view still shows the old value. Tag helpers read `ModelState` first; call `ModelState.Remove("Prop")` or `ModelState.Clear()`.

### Data Annotations

- `[Required]` on non-nullable value types (`int`, `DateTime`) never fails. Use nullable types or `[Range]`.
- Unexpected "field is required" errors for non-nullable `string` properties because of nullable reference types. Use `string?` for optional fields.
- Expecting `IValidatableObject.Validate` to run when property attributes already failed. It runs only after they pass.

### FluentValidation

- Using the deprecated auto-validation integration and expecting async rules to work. Validate manually or with your own filter.
- Calling `Validate()` (sync) on a validator with `MustAsync` rules. It throws; call `ValidateAsync()`.

```csharp
// ❌ Throws AsyncValidatorInvokedSynchronouslyException
var r = validator.Validate(dto);

// ✅
var r = await validator.ValidateAsync(dto, ct);
```

- Forgetting to register validators: `IValidator<T>` can't be resolved. Add `AddValidatorsFromAssemblyContaining<T>()`.

### Client-Side and Remote Validation

- Relying on client-side or `[Remote]` checks only. Always re-validate on the server.
- Forgetting `_ValidationScriptsPartial` (or jQuery) on the page: no instant feedback.
- Remote action parameter name not matching the property name, so it always receives `null`.

---

## Try It Yourself

1. **(Easy)** Write a `ContactInput` model with `Name` (required, 2–50 chars), `Email` (required, valid email) and `Message` (required, max 500 chars) using data annotations.
2. **(Medium)** Add a rule that `EndDate` must be after `StartDate` to an `EventInput` model, first with `IValidatableObject`, then with FluentValidation.
3. **(Medium)** Add remote validation to a `ProductInput.Sku` field that calls `ProductsController.CheckSku` and rejects SKUs that already exist. What must you still do in the POST action?

### Answers

1.
```csharp
public class ContactInput
{
    [Required, StringLength(50, MinimumLength = 2)] public string Name { get; set; } = "";
    [Required, EmailAddress]                        public string Email { get; set; } = "";
    [Required, MaxLength(500)]                      public string Message { get; set; } = "";
}
```

2.
```csharp
// IValidatableObject
public class EventInput : IValidatableObject
{
    [Required] public DateTime? StartDate { get; set; }
    [Required] public DateTime? EndDate { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext ctx)
    {
        if (EndDate <= StartDate)
            yield return new ValidationResult("End must be after start.", [nameof(EndDate)]);
    }
}

// FluentValidation
public class EventValidator : AbstractValidator<EventInput>
{
    public EventValidator()
    {
        RuleFor(x => x.StartDate).NotNull();
        RuleFor(x => x.EndDate).NotNull()
            .GreaterThan(x => x.StartDate).WithMessage("End must be after start.");
    }
}
```

3.
```csharp
public class ProductInput
{
    [Required, Remote("CheckSku", "Products", ErrorMessage = "SKU already exists.")]
    public string Sku { get; set; } = "";
}

[AcceptVerbs("GET", "POST")]
public async Task<IActionResult> CheckSku(string sku) => Json(!await _products.SkuExistsAsync(sku));
```
In the POST action you must **check the SKU again** (`[Remote]` does not run on the server), add a `ModelState` error if it exists, and ideally have a **unique index** on the SKU column to handle two users submitting at the same time.

---

## Interview Questions

### Q1. When does validation run in ASP.NET Core MVC? ⭐

> **Answer:** Automatically, right after model binding and before the action method executes. Binding and validation errors are both stored in `ModelState`. In a normal MVC controller the action still runs, so you check `ModelState.IsValid`; with `[ApiController]`, an automatic 400 response is returned before the action runs.

---

### Q2. What is ModelState? ⭐

> **Answer:** A `ModelStateDictionary` on the controller that holds, for each bound field, the attempted value and any errors from binding and validation. `ModelState.IsValid` is true when there are no errors. You can add your own errors with `AddModelError`.

---

### Q3. Name common data annotation attributes. ⭐

> **Answer:** `[Required]`, `[StringLength]`, `[MinLength]`/`[MaxLength]`, `[Range]`, `[EmailAddress]`, `[Phone]`, `[Url]`, `[RegularExpression]`, `[Compare]`, plus `[Display]` for labels and `[Remote]` for server checks from the browser.

---

### Q4. How do you write a custom validation attribute?

> **Answer:** Inherit `ValidationAttribute` and override `IsValid(object? value, ValidationContext context)`, returning `ValidationResult.Success` or `new ValidationResult("message")`. To support client-side validation too, implement `IClientModelValidator` and add a JavaScript adapter.

---

### Q5. What is IValidatableObject and when is it used?

> **Answer:** An interface with a `Validate(ValidationContext)` method on the model itself, used for rules involving several properties (e.g. end date after start date). It runs only after all property-level attributes have passed.

---

### Q6. What is FluentValidation and why use it over data annotations? ⭐

> **Answer:** A library where rules are written in separate validator classes (`AbstractValidator<T>`, `RuleFor(...)`). Benefits: clean models, easy conditional and cross-field rules (`When`, `Must`), constructor injection of services, async rules (`MustAsync`), and easy unit testing. Data annotations are simpler for basic rules and give automatic client-side validation in MVC.

---

### Q7. How do you plug FluentValidation into ASP.NET Core today?

> **Answer:** Register validators with `AddValidatorsFromAssemblyContaining<T>()`, inject `IValidator<T>`, call `ValidateAsync`, and convert errors into `ModelState` / `ValidationProblem` (or `Results.ValidationProblem(result.ToDictionary())` in Minimal APIs). The old automatic MVC integration is no longer recommended because it doesn't support async rules and is unmaintained; a custom action or endpoint filter is a common replacement.

---

### Q8. What is remote validation? ⭐

> **Answer:** The `[Remote(action, controller)]` attribute makes jQuery Validation call a server action via AJAX when the field changes. The action returns JSON `true` (valid), `false` (show the attribute's message), or a string (custom message). It is used for checks that need server data, like "username taken".

---

### Q9. Is client-side validation enough? ⭐

> **Answer:** No. It only improves user experience; anyone can disable JavaScript or call the endpoint directly with Postman. The server must always validate, and `[Remote]` in particular is never executed on the server during the POST, so the check must be repeated there (plus a DB unique constraint for race conditions).

---

### Q10. What does [ApiController] do for validation?

> **Answer:** It adds a filter that checks `ModelState` before the action runs and, if invalid, returns **400 Bad Request** with a `ValidationProblemDetails` body. You can customise it with `ApiBehaviorOptions.InvalidModelStateResponseFactory` or turn it off with `SuppressModelStateInvalidFilter`. Details in [Building APIs](../../03-Web-API/02-Building-APIs/README.md).

---

### Q11. Why does [Required] on an int property never fail?

> **Answer:** A non-nullable `int` always has a value (default `0`), so it is never "missing" from the validator's point of view. Use `int?` with `[Required]`, `[Range(1, ...)]`, or `[BindRequired]` to detect a missing value.

---

### Q12. How do nullable reference types affect MVC validation?

> **Answer:** With nullable reference types enabled, MVC treats non-nullable reference properties and parameters (e.g. `string Name`) as implicitly `[Required]`. Mark optional ones as `string?`. You can turn this off with `MvcOptions.SuppressImplicitRequiredAttributeForNonNullableReferenceTypes = true`.

---

### Q13. How is validation handled in Minimal APIs?

> **Answer:** Before .NET 10 there was no built-in validation: you validated manually or used an endpoint filter / FluentValidation. From .NET 10, `builder.Services.AddValidation()` enables automatic data annotation validation for Minimal API parameters, returning 400 ProblemDetails on failure.

---

Prev: [Model Binding: FromBody, FromQuery, FromRoute](03-Model-Binding-FromBody-FromQuery-FromRoute.md) · Next: [Razor Views, Tag Helpers and View Components](05-Razor-Views-Tag-Helpers-View-Components.md)

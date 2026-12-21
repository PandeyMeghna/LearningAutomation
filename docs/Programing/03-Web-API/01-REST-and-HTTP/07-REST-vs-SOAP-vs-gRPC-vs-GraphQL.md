# REST vs SOAP vs gRPC vs GraphQL

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. REST](#1-rest)
- [2. SOAP](#2-soap)
- [3. gRPC](#3-grpc)
- [4. GraphQL](#4-graphql)
- [5. Comparing the Four Styles and Choosing One](#5-comparing-the-four-styles-and-choosing-one)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Two programs that need to talk over a network have to agree on a few things: what a request looks like, how data is encoded, how errors are reported and how one side finds out what the other side offers. An **API style** is a ready-made set of answers to those questions. There are four you will meet in .NET work: **REST** (resources over plain HTTP, usually JSON), **SOAP** (XML envelopes with a strict contract, the old enterprise standard), **gRPC** (fast binary calls over HTTP/2 using Protocol Buffers) and **GraphQL** (one endpoint where the client writes a query asking for exactly the fields it wants). None of them is "the best". Each one fits a different kind of client and a different kind of traffic, and picking the wrong one leads to slow apps, chatty networks or APIs nobody can call. "When would you use gRPC instead of REST?" is a very common interview question.

This note covers:
- **REST**: a quick recap of the resource-oriented style the earlier notes in this folder explain in detail.
- **SOAP**: XML messages, WSDL contracts and WS-* standards, and where you still meet them.
- **gRPC**: `.proto` contracts, binary messages, HTTP/2 and streaming.
- **GraphQL**: a typed schema, client-shaped queries and a single endpoint.
- **Comparison**: one big table and a decision flowchart for choosing.

**Summary to remember:** **REST** = resources + HTTP verbs + JSON, the default for public APIs. **SOAP** = XML envelope + WSDL contract, mostly legacy enterprise systems. **gRPC** = contract-first binary RPC over HTTP/2, best for fast service-to-service calls. **GraphQL** = one endpoint where the client asks for exactly the data it needs, best for rich front ends that combine many data sources.

This note compares the styles. gRPC and GraphQL are covered in depth in [Communication and Clients](../03-Communication-and-Clients/README.md), and SOAP/WCF in depth in [WCF and ASMX Web Services](../../02-DotNet-and-ASP-NET-Core/08-Legacy-ASP-NET/03-WCF-and-ASMX-Web-Services.md).

**Before you read this:** [REST constraints](01-REST-Constraints-and-Richardson-Maturity-Model.md), [HTTP verbs](03-HTTP-Verbs-Safe-Idempotent-PUT-PATCH-GET-POST.md), [HTTP status codes](04-HTTP-Status-Codes.md) and [HTTP/1.1 vs HTTP/2 vs HTTP/3](06-HTTP-Versions-1-1-2-and-3.md) (gRPC depends on HTTP/2).

---

## 1. REST

### 🧭 In a Nutshell

**REST** (Representational State Transfer) is an architectural style, not a protocol. The server exposes **resources** (orders, customers) at **URLs**, and clients act on them with standard **HTTP verbs** (GET, POST, PUT, PATCH, DELETE). Data is usually sent as **JSON**. Results are reported with **HTTP status codes** (200, 201, 404...).

```http
GET /api/orders/42 HTTP/1.1
Host: shop.example.com
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60

{ "id": 42, "customer": "Ana", "total": 99.50 }
```

| Building block | REST uses |
|---|---|
| Address | A URL per resource (`/api/orders/42`) |
| Action | The HTTP verb (`GET`, `POST`...) |
| Data format | Usually JSON (any format through content negotiation) |
| Errors | HTTP status codes + ProblemDetails body |
| Contract | Optional: OpenAPI (Swagger) document |

### 🎯 Why Do We Need It?

REST gives you an API that **anything with an HTTP client can call**: browsers, mobile apps, `curl`, Postman, Python scripts, partner systems. It reuses what HTTP already has, so caching (`Cache-Control`, `ETag`), proxies, load balancers, logging and security tools all work out of the box. JSON is human-readable, so debugging is easy.

Before REST became common, many web APIs were SOAP: every call was a POST of an XML envelope to one URL, which meant heavy tooling, no HTTP caching and hard debugging. REST removes that ceremony.

### 💻 Code Examples

**Simplest example: one REST endpoint with a Minimal API.**

```csharp
var app = WebApplication.Create(args);

app.MapGet("/api/orders/{id:int}", (int id) =>
    id == 42 ? Results.Ok(new { Id = 42, Customer = "Ana", Total = 99.50m })
             : Results.NotFound());

app.Run();
// GET /api/orders/42 -> Output: 200 OK {"id":42,"customer":"Ana","total":99.50}
// GET /api/orders/7  -> Output: 404 Not Found
```

**Fuller example: create and read, plus a client call.**

```csharp
using System.Collections.Concurrent;
using System.Net.Http.Json;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var orders = new ConcurrentDictionary<int, Order>();
var nextId = 0;

app.MapPost("/api/orders", (CreateOrder dto) =>
{
    var order = new Order(Interlocked.Increment(ref nextId), dto.Customer, dto.Total);
    orders[order.Id] = order;
    return Results.Created($"/api/orders/{order.Id}", order);     // 201 + Location header
});

app.MapGet("/api/orders/{id:int}", (int id) =>
    orders.TryGetValue(id, out var o) ? Results.Ok(o) : Results.NotFound());

app.Start();

// A client calling it with HttpClient
var http = new HttpClient { BaseAddress = new Uri(app.Urls.First()) };
var resp = await http.PostAsJsonAsync("/api/orders", new CreateOrder("Ana", 99.50m));
Console.WriteLine($"{(int)resp.StatusCode} {resp.Headers.Location}");
// Output: 201 /api/orders/1

var order = await http.GetFromJsonAsync<Order>("/api/orders/1");
Console.WriteLine(order);
// Output: Order { Id = 1, Customer = Ana, Total = 99.50 }

await app.StopAsync();

record CreateOrder(string Customer, decimal Total);
record Order(int Id, string Customer, decimal Total);
```

Step by step:
1. `MapPost` maps `POST /api/orders`. The JSON body is bound to `CreateOrder` automatically.
2. `Results.Created` returns **201 Created** with a `Location` header pointing at the new resource.
3. `MapGet` maps `GET /api/orders/{id}`: **200** with JSON, or **404**.
4. The client uses `PostAsJsonAsync` / `GetFromJsonAsync`, which serialize and deserialize JSON for you.

### 📋 Methods Explained

| Method / API | What it does (plain words) |
|---|---|
| `app.MapGet / MapPost / MapPut / MapPatch / MapDelete` | Connects an HTTP verb + URL pattern to a handler. |
| `Results.Ok(obj)` | 200 with the object as JSON. |
| `Results.Created(url, obj)` | 201 with a `Location` header and the new object. |
| `Results.NotFound()` | 404, the resource does not exist. |
| `HttpClient.GetFromJsonAsync<T>` | Sends GET and turns the JSON response into `T`. |
| `HttpClient.PostAsJsonAsync` | Sends POST with the object serialized as JSON. |

### 🏢 Where It's Used in Real Projects

**1. A public API for partners or mobile apps.** An e-commerce company exposes `/api/products` and `/api/orders` with an OpenAPI document so partners can generate clients in any language.

```csharp
builder.Services.AddOpenApi();          // .NET 9+: generates the OpenAPI document
app.MapOpenApi();                       // served at /openapi/v1.json
app.MapGet("/api/products", () => new[] { new { Id = 1, Name = "Laptop" } });
// Output: GET /openapi/v1.json describes GET /api/products
```

**2. A cacheable catalog read.** Because REST uses plain GET, a CDN can cache product pages.

```csharp
app.MapGet("/api/products/{id:int}", (int id, HttpContext ctx) =>
{
    ctx.Response.Headers.CacheControl = "public, max-age=300";   // CDN may cache 5 minutes
    return Results.Ok(new { Id = id, Name = "Laptop" });
});
```

### 🔑 Key Takeaway

REST = **nouns in the URL, verbs from HTTP, JSON in the body, status codes for results**. It is the default choice when you don't know who your clients will be.

**Memory hook:** "REST is HTTP used the way HTTP was designed."

---

## 2. SOAP

### 🧭 In a Nutshell

**SOAP** (Simple Object Access Protocol) is a **protocol** for sending messages as **XML**. Every message is wrapped in an XML **envelope** with an optional **header** (security, transactions) and a **body** (the actual call). The service is described by a **WSDL** file (Web Services Description Language), an XML contract listing every operation and data type. Clients generate proxy classes from the WSDL.

```http
POST /CalculatorService.svc HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/ICalculatorService/Add"

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Header />
  <soap:Body>
    <Add xmlns="http://tempuri.org/">
      <a>2</a>
      <b>3</b>
    </Add>
  </soap:Body>
</soap:Envelope>
```

| Term | Plain meaning |
|---|---|
| **Envelope** | The XML wrapper around every SOAP message. |
| **Header** | Optional metadata: security tokens, transaction IDs. |
| **Body** | The operation name and its parameters (or the result). |
| **Fault** | SOAP's standard error message format, returned inside the body. |
| ⭐ **WSDL** | The machine-readable XML contract describing the service. |
| **WS-\*** | Extra standards on top: WS-Security, WS-ReliableMessaging, WS-AtomicTransaction. |

### 🎯 Why Do We Need It?

SOAP gives you a **strict, formal contract** and **built-in enterprise features**: message-level security (signing and encrypting parts of a message), reliable delivery and distributed transactions, all defined as standards. It is also **transport-independent**: the same message can travel over HTTP, TCP or message queues. Banks, insurers, governments and big ERP systems (SAP, older Oracle and Microsoft Dynamics) built on SOAP in the 2000s, and many still expose SOAP endpoints today.

You rarely choose SOAP for a new API now. You learn it because you will **integrate with** systems that use it, or **migrate** old WCF/ASMX services.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a registered, notarised letter.** Every letter must use the official form (envelope), list who it is for and what it contains in a fixed format (WSDL), and can carry seals and signatures (WS-Security). Slow and formal, but nobody can argue about what was sent.

**Real project view:** a payroll system must call a government tax service that only offers a SOAP endpoint with WS-Security signed messages. The team uses `dotnet-svcutil` to generate a client from the WSDL and calls it like a normal C# method.

What goes wrong if done the other way:
- **Hand-writing the XML** instead of generating a client: namespace typos give cryptic faults and hours of debugging.
- **Building a new public mobile API with SOAP**: large XML payloads, no HTTP caching (everything is POST to one URL) and poor support in JavaScript and mobile tooling.

### 💻 Code Examples

**Simplest example: a service contract (the same shape in WCF and CoreWCF).**

```csharp
using CoreWCF;   // classic WCF uses System.ServiceModel with the same attributes

[ServiceContract]
public interface ICalculatorService
{
    [OperationContract]
    int Add(int a, int b);
}

public class CalculatorService : ICalculatorService
{
    public int Add(int a, int b) => a + b;
}
```

`[ServiceContract]` marks the interface as a SOAP service, and `[OperationContract]` marks each method callable over SOAP. The WSDL is generated from these attributes.

**Fuller example: hosting it in ASP.NET Core with CoreWCF** (packages `CoreWCF.Primitives` and `CoreWCF.Http`). **CoreWCF** is the community port of the WCF server to modern .NET.

```csharp
using CoreWCF;
using CoreWCF.Configuration;
using CoreWCF.Description;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddServiceModelServices();     // 1. register the CoreWCF engine
builder.Services.AddServiceModelMetadata();     // 2. allow WSDL generation

var app = builder.Build();

app.UseServiceModel(sm =>
{
    sm.AddService<CalculatorService>();                         // 3. add the service
    sm.AddServiceEndpoint<CalculatorService, ICalculatorService>(
        new BasicHttpBinding(), "/CalculatorService.svc");      // 4. SOAP 1.1 over HTTP
});

var meta = app.Services.GetRequiredService<ServiceMetadataBehavior>();
meta.HttpGetEnabled = true;                                     // 5. WSDL at ?wsdl

app.Run();
// GET  /CalculatorService.svc?wsdl -> Output: the WSDL XML contract
// POST the envelope above          -> Output: <AddResponse><AddResult>5</AddResult></AddResponse>
```

Step by step:
1. `AddServiceModelServices` registers the SOAP processing engine in DI.
2. `AddServiceModelMetadata` lets the service describe itself as WSDL.
3. `AddService<T>` tells CoreWCF which class implements the service.
4. `AddServiceEndpoint` binds the contract to a URL with a **binding** (`BasicHttpBinding` = SOAP 1.1 over plain HTTP, the most compatible choice).
5. `HttpGetEnabled` publishes the WSDL so clients can generate proxies.

**Calling a SOAP service from .NET:** generate a client from the WSDL, then call it like a method.

```powershell
dotnet tool install --global dotnet-svcutil
dotnet-svcutil https://localhost:5001/CalculatorService.svc?wsdl
```

```csharp
var client = new CalculatorServiceClient();     // generated proxy class
int sum = await client.AddAsync(2, 3);          // XML envelope built and parsed for you
Console.WriteLine(sum);
// Output: 5
```

> The older ASMX style marked a class with `[WebService]` and methods with `[WebMethod]` in .NET Framework. It is not supported in ASP.NET Core. See [WCF and ASMX Web Services](../../02-DotNet-and-ASP-NET-Core/08-Legacy-ASP-NET/03-WCF-and-ASMX-Web-Services.md).

### 📋 Methods Explained

| API / tool | What it does (plain words) |
|---|---|
| `[ServiceContract]` | Marks an interface as a SOAP service. |
| `[OperationContract]` | Marks a method as a callable operation. |
| `[DataContract]` / `[DataMember]` | Marks a class and its properties for XML serialization. |
| `AddServiceModelServices()` | Registers CoreWCF in ASP.NET Core. |
| `UseServiceModel(...)` | Adds services and endpoints to the app. |
| `BasicHttpBinding` | SOAP 1.1 over HTTP, works with almost every SOAP client. |
| `WSHttpBinding` | SOAP 1.2 with WS-* features like WS-Security. |
| `dotnet-svcutil` | Reads a WSDL and generates a C# client proxy. |

### 🏢 Where It's Used in Real Projects

**1. Calling a bank or government SOAP service.** The client is generated once and wrapped behind your own interface, so the rest of the app never sees XML.

```csharp
public interface ITaxGateway { Task<decimal> GetRateAsync(string region); }

public class SoapTaxGateway(TaxServiceClient client) : ITaxGateway
{
    public async Task<decimal> GetRateAsync(string region)
        => (await client.GetTaxRateAsync(region)).Rate;   // generated SOAP call
}
```

**2. Migrating a WCF service to .NET 8+.** The team keeps the same `[ServiceContract]` interfaces and moves them to CoreWCF, so existing SOAP clients keep working while new clients get a REST or gRPC endpoint next to it.

### 🔑 Key Takeaway

SOAP = **XML envelope + WSDL contract + WS-* standards**, transport-independent. Today you mostly **consume** or **migrate** SOAP services, not build new ones.

**Memory hook:** "SOAP is a formal letter: fixed envelope, fixed form, heavy but official."

---

## 3. gRPC

### 🧭 In a Nutshell

**gRPC** (gRPC Remote Procedure Call, created by Google) lets one service **call a method on another service** as if it were local. You write the contract first in a **`.proto` file** using **Protocol Buffers** (Protobuf), a compact **binary** format. Tools generate C# client and server classes from it. gRPC always runs over **HTTP/2**, which gives it multiplexing (many calls on one connection) and **streaming**.

```mermaid
flowchart LR
    P["greet.proto (contract)"] -->|"code generation"| S["Server base class"]
    P -->|"code generation"| C["Client class"]
    C -->|"binary Protobuf over HTTP/2"| S
```

| Call type | Meaning | Example |
|---|---|---|
| ⭐ **Unary** | One request, one response | Get a price |
| **Server streaming** | One request, many responses | Live stock ticks |
| **Client streaming** | Many requests, one response | Upload sensor readings |
| **Bidirectional streaming** | Both sides stream at once | Chat, telemetry |

### 🎯 Why Do We Need It?

gRPC gives you **speed and a strong contract** for traffic between your own services. Protobuf messages are much smaller than JSON and faster to serialize, HTTP/2 reuses one connection for many calls, and the generated code means the compiler catches a renamed field instead of a runtime JSON error. Streaming is built in, which REST does not have.

In a microservices system with hundreds of internal calls per user request, JSON parsing and many HTTP/1.1 connections add real latency and CPU cost. gRPC removes most of that.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: an internal phone line with a shared script.** Both sides have the same printed script (`.proto`), so they speak in short codes ("item 3, quantity 2") instead of full sentences. Fast, but an outsider without the script can't follow the call.

**Real project view:** an order service calls inventory, pricing and shipping services over gRPC inside a Kubernetes cluster. The public API in front of them is still REST, because browsers and partners call it.

What goes wrong if done the other way:
- **Calling gRPC directly from a browser**: browsers can't control HTTP/2 frames and trailers the way gRPC needs. You need **gRPC-Web** or JSON transcoding.
- **Using gRPC for a public partner API**: partners need Protobuf tooling and can't just try it with `curl`, so adoption suffers.

### 💻 Code Examples

**Simplest example: the `.proto` contract.**

```protobuf
syntax = "proto3";

option csharp_namespace = "PriceGrpc";

service Pricing {
  rpc GetPrice (PriceRequest) returns (PriceReply);              // unary
  rpc WatchPrice (PriceRequest) returns (stream PriceReply);     // server streaming
}

message PriceRequest {
  string product_id = 1;     // field numbers, not names, go on the wire
}

message PriceReply {
  string product_id = 1;
  double price = 2;
}
```

The numbers (`= 1`, `= 2`) identify each field in the binary format. Never reuse or change them once clients exist.

**Fuller example: server and client in ASP.NET Core** (package `Grpc.AspNetCore` on the server, `Grpc.Net.Client` + `Google.Protobuf` + `Grpc.Tools` on the client).

```xml
<!-- Server .csproj: generate the server base class from the .proto -->
<ItemGroup>
  <Protobuf Include="Protos\pricing.proto" GrpcServices="Server" />
</ItemGroup>
```

```csharp
using Grpc.Core;
using PriceGrpc;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddGrpc();                          // 1. register gRPC

var app = builder.Build();
app.MapGrpcService<PricingService>();                // 2. expose the service
app.Run();

public class PricingService : Pricing.PricingBase    // 3. generated base class
{
    public override Task<PriceReply> GetPrice(PriceRequest req, ServerCallContext ctx)
        => Task.FromResult(new PriceReply { ProductId = req.ProductId, Price = 19.99 });

    public override async Task WatchPrice(PriceRequest req,
        IServerStreamWriter<PriceReply> stream, ServerCallContext ctx)
    {
        for (int i = 0; i < 3 && !ctx.CancellationToken.IsCancellationRequested; i++)
        {
            await stream.WriteAsync(new PriceReply { ProductId = req.ProductId, Price = 19.99 + i });
            await Task.Delay(1000);                  // 4. push a new price every second
        }
    }
}
```

```csharp
// Client (another app), .csproj has <Protobuf Include="Protos\pricing.proto" GrpcServices="Client" />
using Grpc.Core;
using Grpc.Net.Client;
using PriceGrpc;

using var channel = GrpcChannel.ForAddress("https://localhost:7001");   // 5. one HTTP/2 connection
var client = new Pricing.PricingClient(channel);

var reply = await client.GetPriceAsync(new PriceRequest { ProductId = "p1" });
Console.WriteLine(reply.Price);
// Output: 19.99

using var call = client.WatchPrice(new PriceRequest { ProductId = "p1" });
await foreach (var tick in call.ResponseStream.ReadAllAsync())          // 6. read the stream
    Console.WriteLine(tick.Price);
// Output:
// 19.99
// 20.99
// 21.99
```

Step by step:
1. `AddGrpc()` registers the gRPC framework.
2. `MapGrpcService<T>()` exposes the service at `/PriceGrpc.Pricing/GetPrice` and similar paths.
3. `Pricing.PricingBase` is generated from the `.proto`. You override its methods.
4. `IServerStreamWriter<T>.WriteAsync` sends one message of the stream.
5. `GrpcChannel` holds the HTTP/2 connection. Create it once and reuse it.
6. `ReadAllAsync()` turns the response stream into an `IAsyncEnumerable<T>`.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `builder.Services.AddGrpc()` | Registers gRPC services and settings. |
| `app.MapGrpcService<T>()` | Makes a gRPC service reachable. |
| `<Protobuf Include=... GrpcServices="Server/Client/Both">` | Tells `Grpc.Tools` which C# code to generate. |
| `GrpcChannel.ForAddress(url)` | Opens a reusable connection to a gRPC server. |
| `client.MethodAsync(request)` | Makes a unary call. |
| `IServerStreamWriter<T>.WriteAsync` | Sends one item in a server stream. |
| `ServerCallContext` | Call info: deadline, cancellation token, headers (metadata). |
| `RpcException` / `StatusCode` | gRPC errors use their own codes (`NotFound`, `DeadlineExceeded`...), not HTTP codes. |

### 🏢 Where It's Used in Real Projects

**1. Internal microservice calls with deadlines.** The checkout service gives the pricing call at most 500 ms.

```csharp
try
{
    var price = await client.GetPriceAsync(new PriceRequest { ProductId = "p1" },
        deadline: DateTime.UtcNow.AddMilliseconds(500));
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
{
    Console.WriteLine("Pricing too slow, using cached price");
    // Output (when pricing is slow): Pricing too slow, using cached price
}
```

**2. Exposing the same gRPC service as REST.** With **JSON transcoding** (.NET 7+, package `Microsoft.AspNetCore.Grpc.JsonTranscoding`), annotate the `.proto` with HTTP routes and call `AddGrpc().AddJsonTranscoding()`. Internal services use binary gRPC, and browsers use `GET /v1/prices/p1` with JSON, from one implementation.

```protobuf
import "google/api/annotations.proto";

rpc GetPrice (PriceRequest) returns (PriceReply) {
  option (google.api.http) = { get: "/v1/prices/{product_id}" };
}
```

More depth (interceptors, gRPC-Web, load balancing): [Communication and Clients](../03-Communication-and-Clients/README.md).

### 🔑 Key Takeaway

gRPC = **contract-first (`.proto`) + binary Protobuf + HTTP/2 + streaming**. Use it **between your own services**, not as your public browser API.

**Memory hook:** "gRPC is for **g**ood internal **R**oads: fast lanes between your own buildings."

---

## 4. GraphQL

### 🧭 In a Nutshell

**GraphQL** (created by Facebook) is a **query language for APIs**. The server publishes a **typed schema** (all the types and fields available). The client sends a **query** to **one endpoint** (usually `POST /graphql`) describing **exactly the fields it wants**, and gets back JSON in the same shape.

```http
POST /graphql HTTP/1.1
Content-Type: application/json

{ "query": "{ book(id: 1) { title author { name } } }" }

HTTP/1.1 200 OK
Content-Type: application/json

{ "data": { "book": { "title": "Clean Code", "author": { "name": "Robert Martin" } } } }
```

| Operation | Meaning | REST equivalent |
|---|---|---|
| ⭐ **Query** | Read data | GET |
| **Mutation** | Change data | POST / PUT / PATCH / DELETE |
| **Subscription** | Get pushed updates (often over WebSockets) | No direct equivalent |

### 🎯 Why Do We Need It?

GraphQL lets **the client decide the shape of the response**. A mobile screen that needs a book title and the author's name asks for just that, in **one request**. This solves two REST pains:

- **Over-fetching**: `GET /books/1` returns 30 fields when the screen needs 2.
- **Under-fetching**: the screen needs the book, its author and the latest reviews, so it calls `/books/1`, `/authors/7` and `/books/1/reviews`: three round trips on a slow mobile network.

It also gives front-end teams a self-documenting, strongly typed schema they can explore with tools, without waiting for the back end to add a new endpoint for each screen.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a buffet vs set menus.** REST is a restaurant with fixed set menus (each endpoint returns a fixed plate). GraphQL is a buffet with a menu card (schema): you fill one plate with exactly what you want in one trip.

**Real project view:** a retail company has a web shop, an iOS app and an Android app, each showing product data differently. A GraphQL **gateway** sits in front of the product, review and stock services, and each app writes its own queries.

What goes wrong if done carelessly:
- **N+1 queries**: a query for 50 books with authors runs 1 query for books plus 50 author queries. Fix with **DataLoader** (batches the 50 lookups into one).
- **Expensive or abusive queries**: a deeply nested query can hammer the database. Add depth and cost limits.
- **HTTP caching is lost**: everything is POST to `/graphql`, so CDNs can't cache by URL. Use persisted queries or application-level caching.

### 💻 Code Examples

**Simplest example: a Hot Chocolate GraphQL server** (package `HotChocolate.AspNetCore`). **Hot Chocolate** is the most widely used GraphQL server library for .NET.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddGraphQLServer().AddQueryType<Query>();

var app = builder.Build();
app.MapGraphQL();                                     // endpoint: /graphql
app.Run();

public class Query
{
    public string GetHello() => "Hello GraphQL";      // exposed as field "hello"
}
// Query:  { hello }
// Output: { "data": { "hello": "Hello GraphQL" } }
```

Hot Chocolate builds the schema from your C# classes. It drops the `Get` prefix and uses camelCase, so `GetHello()` becomes the field `hello`.

**Fuller example: types, arguments and a mutation.**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services
    .AddSingleton<Library>()
    .AddGraphQLServer()
    .AddQueryType<Query>()                            // 1. read operations
    .AddMutationType<Mutation>();                     // 2. write operations

var app = builder.Build();
app.MapGraphQL();
app.Run();

public record Author(int Id, string Name);
public record Book(int Id, string Title, int Year, Author Author);

public class Library
{
    public List<Book> Books { get; } =
    [
        new(1, "Clean Code", 2008, new Author(1, "Robert Martin")),
        new(2, "Refactoring", 1999, new Author(2, "Martin Fowler")),
    ];
}

public class Query
{
    public IEnumerable<Book> GetBooks(Library lib) => lib.Books;                 // 3. field "books"
    public Book? GetBook(int id, Library lib) => lib.Books.FirstOrDefault(b => b.Id == id);
}

public class Mutation
{
    public Book AddBook(string title, int year, Library lib)                     // 4. field "addBook"
    {
        var book = new Book(lib.Books.Count + 1, title, year, new Author(0, "Unknown"));
        lib.Books.Add(book);
        return book;
    }
}
```

```graphql
# Query: the client picks only the fields it needs
{ books { title author { name } } }
# Output: { "data": { "books": [
#   { "title": "Clean Code",  "author": { "name": "Robert Martin" } },
#   { "title": "Refactoring", "author": { "name": "Martin Fowler" } } ] } }

# Mutation
mutation { addBook(title: "DDD", year: 2003) { id title } }
# Output: { "data": { "addBook": { "id": 3, "title": "DDD" } } }
```

Step by step:
1. `AddQueryType<Query>()` turns public methods of `Query` into readable fields.
2. `AddMutationType<Mutation>()` does the same for write operations.
3. Method parameters like `int id` become GraphQL **arguments**. Services registered in DI (`Library`) are injected and do not appear in the schema.
4. The client chooses which fields of the returned `Book` it wants. Fields it doesn't ask for are never sent.

### 📋 Methods Explained

| API | What it does (plain words) |
|---|---|
| `AddGraphQLServer()` | Registers the Hot Chocolate engine. |
| `AddQueryType<T>()` | Uses class `T` as the root for read queries. |
| `AddMutationType<T>()` | Uses class `T` as the root for writes. |
| `AddSubscriptionType<T>()` | Uses class `T` for real-time pushed events. |
| `app.MapGraphQL()` | Exposes `/graphql` (and the Nitro IDE in the browser for exploring the schema). |
| DataLoader (`[DataLoader]` / `BatchDataLoader`) | Batches many lookups into one database call to fix N+1. |
| `AddMaxExecutionDepthRule(n)` | Rejects queries nested deeper than `n` levels. |

### 🏢 Where It's Used in Real Projects

**1. One back end for many front ends.** The mobile app asks for less than the web app, from the same schema, with no new endpoints.

```graphql
# Mobile list screen                 # Web detail page
{ books { title } }                  { book(id: 1) { title year author { name } } }
```

**2. Protecting the server from heavy queries.**

```csharp
builder.Services
    .AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMaxExecutionDepthRule(5);      // deeper queries get an error instead of hitting the DB
```

More depth (DataLoader, filtering, subscriptions, federation): [Communication and Clients](../03-Communication-and-Clients/README.md).

### 🔑 Key Takeaway

GraphQL = **one endpoint + typed schema + the client asks for exactly what it needs**. Great for rich UIs; you pay with harder caching, N+1 risk and query-cost control.

**Memory hook:** "REST serves set menus, GraphQL is a buffet with a menu card."

---

## 5. Comparing the Four Styles and Choosing One

### 🧭 In a Nutshell

All four move data between programs, but they put the "intelligence" in different places: REST in **URLs and HTTP verbs**, SOAP in an **XML contract and envelope**, gRPC in a **generated binary contract**, and GraphQL in a **schema the client queries**.

```text
REST     GET  /api/books/1            -> { full book JSON }
SOAP     POST /BookService.svc        -> <Envelope><Body><GetBook>...   (XML)
gRPC     POST /Books/GetBook          -> binary Protobuf over HTTP/2
GraphQL  POST /graphql                -> { "query": "{ book(id:1) { title } }" }
```

### 🎯 Why Do We Need It?

A clear comparison lets you **justify a design decision** in a design review or interview instead of saying "we always use REST". Real systems often mix styles: REST or GraphQL at the edge for browsers and partners, gRPC inside the cluster, and a SOAP client for one legacy partner.

### 🤔 Which One Should I Use?

**The big comparison table ⭐**

| Aspect | REST | SOAP | gRPC | GraphQL |
|---|---|---|---|---|
| Kind | Architectural style | Protocol (W3C standard) | RPC framework | Query language + runtime |
| Data format | JSON (usually) | XML only | Protobuf (binary) | JSON |
| Transport | HTTP (1.1, 2, 3) | HTTP, TCP, SMTP, queues | HTTP/2 only (gRPC-Web for browsers) | HTTP (POST mostly), WebSockets for subscriptions |
| Endpoints | Many URLs, one per resource | One URL per service | One method per call (`/Service/Method`) | One URL (`/graphql`) |
| Contract | Optional (OpenAPI) | Required (WSDL) | Required (`.proto`) | Required (schema) |
| Payload size | Medium | Large | ⭐ Smallest | Medium, but only requested fields |
| Speed | Good | Slowest | ⭐ Fastest | Good, depends on resolvers |
| Streaming | No (use SSE, SignalR) | No | ⭐ Yes, 4 call types | Subscriptions |
| HTTP caching | ⭐ Excellent (GET + headers) | None | None | Poor (POST to one URL) |
| Errors | HTTP status codes | SOAP Fault | gRPC status codes | `errors` array, often with HTTP 200 |
| Browser support | ⭐ Native | Poor | Needs gRPC-Web or transcoding | Native |
| Human readable / easy to test | ⭐ Yes (`curl`, Postman) | Verbose XML | No (binary, needs tools) | Yes (GraphQL IDEs) |
| Versioning | URL, header or query versions | New WSDL / namespace | Add fields, never renumber | Add fields, deprecate old ones |
| Learning curve | Low | High | Medium | Medium |
| .NET support | Minimal APIs, controllers | CoreWCF (server), `dotnet-svcutil` (client) | `Grpc.AspNetCore`, `Grpc.Net.Client` | Hot Chocolate, GraphQL.NET |
| Best for | Public APIs, CRUD, web and mobile | Legacy enterprise, WS-Security, transactions | Internal microservices, streaming, low latency | Many clients with different data needs, aggregating services |

**Decision flowchart**

```mermaid
flowchart TD
    A["New API: who calls it?"] --> B{"Must integrate with an existing SOAP or WCF system?"}
    B -->|"Yes"| SOAP["SOAP (CoreWCF or a generated client)"]
    B -->|"No"| C{"Only your own back-end services?"}
    C -->|"Yes"| D{"Need low latency, high volume or streaming?"}
    D -->|"Yes"| GRPC["gRPC"]
    D -->|"No"| REST1["REST (simple, easy to debug)"]
    C -->|"No: browsers, mobile or partners"| E{"Many clients needing very different data shapes from many sources?"}
    E -->|"Yes"| GQL["GraphQL"]
    E -->|"No"| REST2["REST (default choice)"]
```

**Quick rules**

| Situation | Pick |
|---|---|
| Public API for unknown third parties | ⭐ REST |
| Simple CRUD for your own web app | REST |
| Service-to-service calls inside a cluster | ⭐ gRPC |
| Real-time streaming between services | gRPC (or SignalR for browsers) |
| Mobile + web apps with different screens over many services | ⭐ GraphQL |
| Bank or government partner that offers only WSDL | SOAP client |
| Need message-level signing/encryption with WS-Security | SOAP |
| Want REST for browsers and gRPC internally from one codebase | gRPC + JSON transcoding |

### 🏢 Where It's Used in Real Projects

**A typical mixed architecture.**

```mermaid
flowchart LR
    Web["Web app"] -->|"GraphQL"| GW["API gateway / BFF"]
    Mobile["Mobile app"] -->|"GraphQL"| GW
    Partner["Partner system"] -->|"REST + OpenAPI"| GW
    GW -->|"gRPC"| Orders["Orders service"]
    GW -->|"gRPC"| Stock["Stock service"]
    Orders -->|"SOAP"| Bank["Legacy bank service"]
```

A **BFF** (Backend for Frontend) is a gateway built for one kind of client. Here it speaks GraphQL to apps, REST to partners and gRPC to internal services, and only the orders service talks SOAP to the bank.

```csharp
// One ASP.NET Core app can host REST, gRPC and GraphQL side by side
builder.Services.AddGrpc();
builder.Services.AddGraphQLServer().AddQueryType<Query>();

app.MapGet("/api/health", () => Results.Ok("healthy"));   // REST
app.MapGrpcService<PricingService>();                     // gRPC
app.MapGraphQL();                                         // GraphQL at /graphql
// Output: GET /api/health -> 200 "healthy"
```

### 🔑 Key Takeaway

**REST by default, gRPC inside, GraphQL for flexible front ends, SOAP only when a legacy system needs it.** Mixing styles in one system is normal.

**Memory hook:** "**R**eaders outside get REST, **G**ears inside get gRPC, **G**raph-hungry UIs get GraphQL, **S**ystems from the 2000s get SOAP."

---

## Common Mistakes and Gotchas

### REST

- Calling any JSON-over-HTTP API "RESTful". Verbs in URLs (`/getOrder?id=1`) and `200 OK` for every error are RPC over HTTP. See the [Richardson maturity model](01-REST-Constraints-and-Richardson-Maturity-Model.md).
- Returning huge objects to every client, then calling REST "slow". Use DTOs, paging or field selection before switching to another style.

```csharp
// ❌ RPC style dressed as REST
app.MapPost("/api/getOrder", (int id) => Results.Ok(new { Id = id }));

// ✅ Resource + verb
app.MapGet("/api/orders/{id:int}", (int id) => Results.Ok(new { Id = id }));
```

### SOAP

- Hand-building XML strings instead of generating a client from the WSDL. Namespaces and element order must match exactly.
- Expecting HTTP status codes to explain errors. SOAP errors arrive as a **Fault** in the body (often with HTTP 500). Catch `FaultException` and read the fault.
- Choosing SOAP for a new browser or mobile API. Use it only where a partner or legacy system requires it.

### gRPC

- Creating a new `GrpcChannel` per call. It is expensive; create one and reuse it (or use `AddGrpcClient<T>()` with the client factory).
- Renumbering or reusing Protobuf field numbers. Old clients will read the wrong data with no error. Mark removed fields `reserved`.
- Expecting it to work from a browser or through a proxy that only speaks HTTP/1.1. Enable gRPC-Web or JSON transcoding.

```protobuf
// ❌ Field 2 used to be "price"; reusing it breaks old clients
message PriceReply { string product_id = 1; string currency = 2; }

// ✅ Retire the old number, use a new one
message PriceReply { string product_id = 1; reserved 2; string currency = 3; }
```

### GraphQL

- Ignoring N+1: a resolver that queries the database for each parent item. Use DataLoader.
- Leaving queries unlimited. Add depth, cost and timeout limits on public GraphQL APIs.
- Checking only the HTTP status. GraphQL often returns **200 with an `errors` array**, so always inspect `errors` in the response.

```csharp
// ❌ Treats any 200 as success
var ok = response.IsSuccessStatusCode;

// ✅ Also check the GraphQL errors array
using var doc = JsonDocument.Parse(await response.Content.ReadAsStringAsync());
var hasErrors = doc.RootElement.TryGetProperty("errors", out _);
```

### Choosing a Style

- Picking a style because it is new ("let's use GraphQL everywhere"). Start from the clients and the traffic, then choose.
- Forcing one style on the whole system. Mixing REST at the edge and gRPC inside is normal and often best.

---

## Try It Yourself

1. **(Easy)** For each case, choose REST, SOAP, gRPC or GraphQL and give one reason: (a) a weather API for anyone on the internet, (b) a recommendation service called 5,000 times per second by your own checkout service, (c) a mobile app and a web app that show the same products very differently, (d) calling an insurer that only offers a WSDL.
2. **(Easy)** Write a `.proto` file for a `UserService` with a unary call `GetUser(GetUserRequest) returns (User)`, where `User` has `id`, `name` and `email`.
3. **(Medium)** Using Hot Chocolate, add a `GetBooksAfter(int year)` field to the `Query` class from section 4, then write the GraphQL query that returns only the titles of books published after 2000.

### Answers

1. (a) **REST**: anyone can call it with any HTTP client, and GET responses can be cached by CDNs. (b) **gRPC**: internal, high volume, binary Protobuf and HTTP/2 cut latency and CPU. (c) **GraphQL**: each app asks for exactly the fields its screens need in one request. (d) **SOAP**: generate a client with `dotnet-svcutil` from the WSDL.

2.
```protobuf
syntax = "proto3";

option csharp_namespace = "UserGrpc";

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
}

message GetUserRequest {
  int32 id = 1;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

3.
```csharp
public class Query
{
    public IEnumerable<Book> GetBooks(Library lib) => lib.Books;
    public IEnumerable<Book> GetBooksAfter(int year, Library lib)
        => lib.Books.Where(b => b.Year > year);       // exposed as field "booksAfter"
}
```

```graphql
{ booksAfter(year: 2000) { title } }
# Output: { "data": { "booksAfter": [ { "title": "Clean Code" } ] } }
```

---

## Interview Questions

### Q1. What are the main differences between REST, SOAP, gRPC and GraphQL? ⭐

> **Answer:** **REST** is an architectural style using resources, HTTP verbs and usually JSON. **SOAP** is an XML protocol with a strict WSDL contract and WS-* standards. **gRPC** is a contract-first RPC framework using binary Protobuf over HTTP/2 with streaming. **GraphQL** is a query language where clients ask one endpoint for exactly the fields they need.

| | REST | SOAP | gRPC | GraphQL |
|---|---|---|---|---|
| Format | JSON | XML | Protobuf | JSON |
| Contract | Optional (OpenAPI) | WSDL | `.proto` | Schema |
| Transport | HTTP | Any | HTTP/2 | HTTP |
| Best for | Public APIs | Legacy enterprise | Internal services | Flexible front ends |

---

### Q2. When would you choose gRPC over REST? ⭐

> **Answer:** For **internal service-to-service** communication where performance matters: high call volume, low latency, streaming, or polyglot services that benefit from a generated strongly typed contract. Keep REST for public APIs, browsers and partners, because gRPC needs HTTP/2 and Protobuf tooling and isn't easy to call from a browser.

---

### Q3. Why is gRPC faster than REST with JSON? ⭐

> **Answer:** Three reasons: **Protobuf** is a compact binary format that is smaller and faster to serialize than JSON text; **HTTP/2** multiplexes many calls over one connection with compressed headers; and the **generated code** avoids reflection-heavy parsing. The gain is biggest with many small, frequent calls.

---

### Q4. What problems does GraphQL solve, and what problems does it bring? ⭐

> **Answer:** It solves **over-fetching** (getting fields you don't need) and **under-fetching** (needing several round trips) by letting the client choose the response shape in one request. It brings **N+1 query** risk (fix with DataLoader), **expensive queries** (add depth and cost limits), **harder HTTP caching** (everything is POST to one URL) and more complex error handling (`errors` array with HTTP 200).

---

### Q5. What is a WSDL?

> **Answer:** **Web Services Description Language** is an XML document that describes a SOAP service: its operations, message types, bindings and endpoint address. Tools like `dotnet-svcutil` read it to generate a client proxy, so calling the service looks like calling a C# method.

---

### Q6. Is SOAP still used? Where?

> **Answer:** Yes, mainly in **banking, insurance, government, healthcare and older ERP systems**, where WS-Security, formal contracts and reliable messaging were required. In .NET you usually **consume** such services with a generated client, or **migrate** old WCF services to **CoreWCF** so existing clients keep working.

---

### Q7. What is a `.proto` file and why do field numbers matter? ⭐

> **Answer:** It is the gRPC contract written in Protocol Buffers syntax: services, methods and message types. C# code is generated from it for both client and server. In the binary format, fields are identified by **number, not name**, so changing or reusing a number breaks existing clients. Add new fields with new numbers and mark removed ones `reserved`.

---

### Q8. What are the four types of gRPC calls?

> **Answer:**

| Type | Request | Response | Example |
|---|---|---|---|
| Unary | 1 | 1 | Get user by ID |
| Server streaming | 1 | Many | Live price feed |
| Client streaming | Many | 1 | Upload readings, get a summary |
| Bidirectional | Many | Many | Chat |

---

### Q9. Can a browser call a gRPC service directly?

> **Answer:** Not with standard gRPC, because browser APIs don't give the low-level HTTP/2 control (frames, trailers) gRPC needs. Options: **gRPC-Web** (`app.UseGrpcWeb()` plus `.EnableGrpcWeb()` on the service, with a gRPC-Web client in JavaScript) or **gRPC JSON transcoding** (`AddJsonTranscoding()`), which exposes the same service as REST-style JSON endpoints.

---

### Q10. How do errors work in each style?

> **Answer:** REST uses **HTTP status codes** with a body such as ProblemDetails. SOAP returns a **Fault** element in the envelope (usually HTTP 500). gRPC uses its own **status codes** (`NotFound`, `InvalidArgument`, `DeadlineExceeded`...) sent in trailers, surfaced in .NET as `RpcException`. GraphQL usually returns **HTTP 200** with an `errors` array next to any partial `data`.

---

### Q11. How does caching differ between REST and GraphQL?

> **Answer:** REST GET requests have a unique URL per resource, so browsers, proxies and CDNs can cache them using `Cache-Control` and `ETag`. GraphQL sends most queries as POST to one URL, so standard HTTP caching doesn't work. GraphQL uses **client-side normalized caches** (like Apollo Client), **persisted queries** sent as GET, or server-side caching of resolver results.

---

### Q12. Can you use more than one API style in the same system? ⭐

> **Answer:** Yes, and it is common. A typical design is **REST or GraphQL at the edge** (for browsers, mobile apps and partners), **gRPC between internal services**, and a **SOAP client** only where a legacy partner requires it. In ASP.NET Core one app can host Minimal API endpoints, `MapGrpcService<T>()` and `MapGraphQL()` side by side.

---

### Q13. Is REST a protocol?

> **Answer:** No. REST is an **architectural style** defined by constraints (client-server, stateless, cacheable, uniform interface, layered system, optional code on demand). It usually runs on HTTP, but HTTP is the protocol, not REST. SOAP, by contrast, **is** a protocol with a formal specification. See [REST constraints](01-REST-Constraints-and-Richardson-Maturity-Model.md).

---

Prev: [HTTP/1.1 vs HTTP/2 vs HTTP/3](06-HTTP-Versions-1-1-2-and-3.md)

# WCF and ASMX Web Services

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. ASMX Web Services](#1-asmx-web-services)
- [2. WCF Fundamentals and the ABC of Endpoints](#2-wcf-fundamentals-and-the-abc-of-endpoints)
- [3. WCF Bindings, Instancing and Concurrency](#3-wcf-bindings-instancing-and-concurrency)
- [4. Replacing WCF and ASMX in Modern .NET](#4-replacing-wcf-and-asmx-in-modern-net)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

Long before REST and JSON took over, enterprise systems talked to each other with **SOAP web services**: XML messages with a strict, machine-readable contract. On .NET Framework you built them with **ASMX** (ASP.NET Web Services, 2002) and later with **WCF** (Windows Communication Foundation, 2006), a much bigger framework that could also do TCP, named pipes, message queues, transactions and advanced security. Banks, hospitals, telecoms and ERP integrations (SAP, Dynamics) still run thousands of these services. You need to read them, call them from modern .NET, and plan how to replace them. Interviewers ask about the **ABC of WCF**, **bindings**, **instancing modes**, and "what replaces WCF in .NET 8?".

This note covers:
- **ASMX web services**: `[WebService]`, `[WebMethod]`, SOAP and WSDL.
- **WCF fundamentals**: service contracts, data contracts, and the **Address, Binding, Contract** of an endpoint, plus hosting.
- **WCF bindings, instancing and concurrency**: `BasicHttpBinding`, `WSHttpBinding`, `NetTcpBinding`, `PerCall`, `PerSession`, `Single`.
- **Replacing them**: CoreWCF, gRPC, REST (ASP.NET Core Web API), and calling old SOAP services from .NET 8+.

**Summary to remember:** **ASMX** = simple SOAP over HTTP, hosted in IIS, legacy since 2006. **WCF** = one programming model for many transports, configured by **A**ddress + **B**inding + **C**ontract. Neither runs on ASP.NET Core as a server. Today use **REST** (Web API) for public HTTP APIs, **gRPC** for fast service-to-service calls, and **CoreWCF** when existing SOAP clients must keep working unchanged.

**Before you read this:** [Web API 2 and OWIN](01-Web-API-2-and-OWIN-Katana.md) for the legacy picture, and REST basics in [03-Web-API/01-REST-and-HTTP](../../03-Web-API/01-REST-and-HTTP/README.md). gRPC is covered in [03-Web-API/03-Communication-and-Clients](../../03-Web-API/03-Communication-and-Clients/README.md).

---

## 1. ASMX Web Services

### 🧭 In a Nutshell

An **ASMX web service** is a class in an `.asmx` file, hosted by ASP.NET in IIS, whose methods marked **`[WebMethod]`** can be called over HTTP with **SOAP** messages.

Three terms to know:

| Term | Plain meaning |
|---|---|
| ⭐ **SOAP** (Simple Object Access Protocol) | A message format: an XML **envelope** with an optional **header** (security, IDs) and a **body** (the method call or the result). Usually sent with HTTP POST. |
| ⭐ **WSDL** (Web Services Description Language) | An XML document describing the service: its methods, parameters, types and URL. Clients generate proxy code from it. |
| **Proxy** | A generated client class that looks like a normal C# class but turns your method calls into SOAP messages. |

```mermaid
sequenceDiagram
    participant Client
    participant ASMX as Calculator.asmx in IIS
    Client->>ASMX: GET Calculator.asmx?wsdl
    ASMX-->>Client: WSDL (contract)
    Note over Client: Generate proxy from WSDL
    Client->>ASMX: POST SOAP envelope: Add(2, 3)
    ASMX-->>Client: SOAP envelope: AddResult = 5
```

### 🎯 Why Do We Need It?

ASMX gave early .NET developers **the easiest way to expose a method over the internet**: add one attribute and you get a SOAP endpoint, an auto-generated WSDL, and a test page in the browser. Clients in Java, PHP or SAP could generate a proxy from the WSDL and call it with **strong typing** and no hand-written XML.

Today you need to know it because old integrations still call `.asmx` URLs, and you will either keep them running, call them from new code, or replace them.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: ordering by fax with an official form.** WSDL is the **printed order form** that says exactly which boxes to fill in. The SOAP message is the **filled-in form in an envelope** sent by post (HTTP). It is slow and formal, but everyone knows exactly what is allowed.

**Real project view:** a hospital lab system exposes `LabResults.asmx` (since 2008). Three partner clinics have proxies generated from its WSDL. Changing the method signature would break all three, so the team adds new methods instead and plans a move to a REST API with a compatibility period.

What goes wrong if done carelessly:
- **Breaking clients:** renaming a parameter changes the WSDL and every generated proxy fails with SOAP faults.
- **Slow, large payloads:** XML with envelopes is several times bigger than JSON, and parsing it costs CPU on both sides.

### 💻 Code Examples

**Simplest example: an ASMX service (.NET Framework).**

```csharp
// Calculator.asmx: <%@ WebService Language="C#" Class="Calculator" %>
using System.Web.Services;

[WebService(Namespace = "http://example.com/calc")]
public class Calculator : WebService
{
    [WebMethod]
    public int Add(int a, int b) => a + b;
}
// Browse to /Calculator.asmx      → auto-generated test page
// Browse to /Calculator.asmx?wsdl → the WSDL contract
// Calling Add(2, 3)               → 5
```

**What travels on the wire (the SOAP request and response):**

```xml
<!-- Request: POST /Calculator.asmx, SOAPAction: "http://example.com/calc/Add" -->
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Add xmlns="http://example.com/calc">
      <a>2</a>
      <b>3</b>
    </Add>
  </soap:Body>
</soap:Envelope>

<!-- Response -->
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <AddResponse xmlns="http://example.com/calc">
      <AddResult>5</AddResult>
    </AddResponse>
  </soap:Body>
</soap:Envelope>
```

**Fuller example: complex types, session and a SOAP fault.**

```csharp
public class Patient { public int Id { get; set; } public string Name { get; set; } }

[WebService(Namespace = "http://hospital.example/lab")]
public class LabService : WebService
{
    [WebMethod(Description = "Find a patient by id")]
    public Patient GetPatient(int id)
    {
        if (id <= 0)
            throw new SoapException("Invalid id", SoapException.ClientFaultCode);   // becomes a SOAP fault
        return new Patient { Id = id, Name = "Ana" };
    }

    [WebMethod(EnableSession = true)]        // uses ASP.NET Session (cookie-based)
    public int CountCalls()
    {
        Session["calls"] = (int)(Session["calls"] ?? 0) + 1;
        return (int)Session["calls"];
    }
}
// GetPatient(7)  → <Patient><Id>7</Id><Name>Ana</Name></Patient>
// GetPatient(0)  → SOAP fault: Invalid id
```

Step by step:
1. `Patient` is serialized with `XmlSerializer`: public properties become XML elements.
2. `SoapException` turns into a standard **SOAP fault** that any client platform understands.
3. `EnableSession = true` makes the service stateful through the ASP.NET session cookie (rarely a good idea for services).

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[WebService(Namespace = ...)]` | Marks the class as a web service and sets the XML namespace used in the WSDL. |
| `[WebMethod]` | Exposes a public method as a SOAP operation. |
| `WebMethod(EnableSession = true)` | Allows the method to use ASP.NET `Session`. |
| `WebMethod(CacheDuration = 60)` | Caches the result for 60 seconds per set of arguments. |
| `[ScriptService]` | Allows calling the service from JavaScript with JSON (old ASP.NET AJAX). |
| `SoapException` | Sends an error back as a SOAP fault. |
| `?wsdl` | URL suffix that returns the service contract. |
| `wsdl.exe` / "Add Web Reference" | Old tools that generate an ASMX client proxy. |

### 🔄 What Replaces It in ASP.NET Core

ASMX is **legacy technology** (Microsoft calls it that since WCF arrived) and does not exist on .NET Core / .NET 5+.

| ASMX | Modern replacement | Covered in |
|---|---|---|
| `[WebService]` class | `ControllerBase` or minimal API (REST + JSON) | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `[WebMethod]` | Controller action / `app.MapPost(...)` | [Controllers and actions](../05-MVC-Routing-and-Binding/01-MVC-Pattern-Controllers-and-Actions.md) |
| WSDL contract | OpenAPI (Swagger) document | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| SOAP service that clients can't change | CoreWCF `BasicHttpBinding` endpoint (same WSDL style) | [Section 4](#4-replacing-wcf-and-asmx-in-modern-net) |
| `SoapException` | `ProblemDetails` (RFC 7807 / 9457) | [Exception handling](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) |
| `EnableSession` | Stateless API + token; or distributed cache | [Distributed caching](../07-Performance-and-Caching/02-Distributed-Caching-and-HybridCache.md) |
| `CacheDuration` | Output caching | [Response and output caching](../07-Performance-and-Caching/03-Response-Caching-Output-Caching-and-Compression.md) |
| "Add Web Reference" client | `dotnet-svcutil` / "Add Connected Service" (WCF client) | [Section 4](#4-replacing-wcf-and-asmx-in-modern-net) |

The `Calculator` as a minimal API:

```csharp
app.MapGet("/calc/add", (int a, int b) => Results.Ok(new { result = a + b }));
// GET /calc/add?a=2&b=3 → {"result":5}
```

### 🔑 Key Takeaway

ASMX = `[WebMethod]` → SOAP over HTTP, with an auto-generated WSDL, hosted in IIS. Simple but legacy and Framework-only. Replace it with REST (or CoreWCF if clients must keep SOAP).

**Memory hook:** "**ASMX**: **A** **S**OAP **M**ethod e**X**posed."

---

## 2. WCF Fundamentals and the ABC of Endpoints

### 🧭 In a Nutshell

**WCF** (Windows Communication Foundation, `System.ServiceModel`) ⭐ is a framework for building **service-oriented** applications on .NET Framework. You write a service **once** and expose it over many **transports** (HTTP, TCP, named pipes, MSMQ queues) and protocols (SOAP, WS-* standards, even REST-ish with `WebHttpBinding`) just by changing **configuration**.

Every WCF service is reached through one or more **endpoints**, and every endpoint has three parts, the famous **ABC** ⭐:

| Letter | Part | Question it answers | Example |
|---|---|---|---|
| **A** | Address | **Where** is the service? | `net.tcp://server:8080/Orders` |
| **B** | Binding | **How** do I talk to it? (transport, encoding, security) | `NetTcpBinding` |
| **C** | Contract | **What** can it do? | `IOrderService` |

The contracts:

| Contract | Attribute | Describes |
|---|---|---|
| ⭐ Service contract | `[ServiceContract]` on an interface | The service as a whole |
| ⭐ Operation contract | `[OperationContract]` on methods | Each callable operation |
| ⭐ Data contract | `[DataContract]` + `[DataMember]` | The shape of data sent over the wire |
| Fault contract | `[FaultContract(typeof(T))]` | Typed errors the operation may return |
| Message contract | `[MessageContract]` | Exact control of the SOAP envelope (headers/body) |

### 🎯 Why Do We Need It?

WCF unified **five older Microsoft technologies** (ASMX, .NET Remoting, Enterprise Services/COM+, MSMQ, WSE) into **one model**. It gave you:

1. **One code base, many transports.** The same `IOrderService` could serve external partners over HTTP/SOAP and internal apps over fast binary TCP.
2. **Enterprise features built in.** Message security, reliable messaging, distributed transactions, duplex (server-to-client callbacks), queued calls.
3. **Interoperability.** Its WS-* SOAP bindings talk to Java and other platforms.

The price was **complexity**: huge XML configuration, many knobs, and Windows-only hosting. That is why it was not brought to .NET Core as a server.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a company's switchboard.** The **contract** is the list of departments and what each one does. The **address** is the phone number or postal address. The **binding** is the **way** you contact them: phone (TCP, fast), post (HTTP, universal), or a voicemail queue (MSMQ, offline). Same company, same services, different channels.

**Real project view:** a telecom billing platform exposes `IBillingService` on two endpoints: `basicHttpBinding` for an old Java CRM and `netTcpBinding` for internal .NET apps. It is hosted in a **Windows service** on three servers behind a load balancer.

What goes wrong if done carelessly:
- **Changing a `[DataMember]` name** breaks every client; add new optional members instead (data contracts version by adding, never renaming).
- **Not closing proxies:** each open client channel holds a session and a socket. Leaked proxies hit the default throttle limits and the service stops answering.

### 💻 Code Examples

**Simplest example: contract, implementation, and data contract.**

```csharp
using System.Runtime.Serialization;
using System.ServiceModel;

[ServiceContract(Namespace = "http://example.com/orders")]
public interface IOrderService
{
    [OperationContract]
    OrderDto GetOrder(int id);

    [OperationContract]
    [FaultContract(typeof(OrderFault))]
    int PlaceOrder(OrderDto order);
}

[DataContract]
public class OrderDto
{
    [DataMember] public int Id { get; set; }
    [DataMember] public string Product { get; set; }
    [DataMember] public decimal Total { get; set; }
}

[DataContract]
public class OrderFault { [DataMember] public string Reason { get; set; } }

public class OrderService : IOrderService
{
    public OrderDto GetOrder(int id) => new OrderDto { Id = id, Product = "Mouse", Total = 25m };

    public int PlaceOrder(OrderDto order)
    {
        if (order.Total <= 0)
            throw new FaultException<OrderFault>(new OrderFault { Reason = "Total must be positive" });
        return 42;
    }
}
// GetOrder(1)                 → { Id = 1, Product = "Mouse", Total = 25 }
// PlaceOrder(Total = 0)       → FaultException<OrderFault>: Total must be positive
```

**Configuration: the ABC in `web.config` / `app.config`.**

```xml
<system.serviceModel>
  <services>
    <service name="MyApp.OrderService">
      <!-- Endpoint 1: SOAP over HTTP for partners -->
      <endpoint address="http://localhost:8000/orders"
                binding="basicHttpBinding"
                contract="MyApp.IOrderService" />
      <!-- Endpoint 2: binary over TCP for internal apps -->
      <endpoint address="net.tcp://localhost:8001/orders"
                binding="netTcpBinding"
                contract="MyApp.IOrderService" />
      <!-- Metadata (WSDL) endpoint -->
      <endpoint address="mex" binding="mexHttpBinding" contract="IMetadataExchange" />
    </service>
  </services>
</system.serviceModel>
```

**Fuller example: self-hosting in a console app (or Windows service) and calling it.**

```csharp
// Host
using (var host = new ServiceHost(typeof(OrderService)))   // endpoints come from app.config
{
    host.Open();
    Console.WriteLine("Order service running. Press Enter to stop.");
    Console.ReadLine();
}

// Client (no generated proxy: share the contract interface)
var factory = new ChannelFactory<IOrderService>(
    new NetTcpBinding(), new EndpointAddress("net.tcp://localhost:8001/orders"));
IOrderService client = factory.CreateChannel();

try
{
    Console.WriteLine(client.GetOrder(1).Product);   // Output: Mouse
    ((IClientChannel)client).Close();                // close cleanly
}
catch (FaultException<OrderFault> f)
{
    Console.WriteLine(f.Detail.Reason);
    ((IClientChannel)client).Abort();
}
catch (CommunicationException)
{
    ((IClientChannel)client).Abort();                // a faulted channel must be aborted, not closed
}
```

Step by step:
1. `ServiceHost` reads the `<service>` config and opens a listener for **each endpoint**.
2. The client builds a channel with the **same binding** and the endpoint **address**, typed by the **contract**.
3. Calling `GetOrder` serializes the arguments with `DataContractSerializer`, sends them, and deserializes the reply.
4. On errors the channel may be **faulted**; then you must `Abort()` it, because `Close()` would throw.

**Hosting options:**

| Host | How | When |
|---|---|---|
| IIS / WAS | `.svc` file + `web.config` | HTTP services; WAS also allows TCP / named pipes in IIS |
| Windows service | `ServiceHost` inside a `ServiceBase` | Long-running internal services, TCP endpoints |
| Console / WinForms | `ServiceHost` in `Main` | Demos, tools, tests |

### 📋 Methods Explained

| Method / Property | What it does (plain words) |
|---|---|
| `[ServiceContract]` | Marks an interface as a WCF service contract. |
| `[OperationContract]` | Marks a method as callable by clients. Methods without it are hidden. |
| `[OperationContract(IsOneWay = true)]` | Fire-and-forget call; the client doesn't wait for a reply. |
| `[DataContract]` / `[DataMember]` | Opt-in: only marked members are serialized. |
| `[FaultContract(typeof(T))]` | Declares a typed error in the WSDL. |
| `FaultException<T>` | Throws that typed error to the client. |
| `ServiceHost.Open()` | Starts listening on all configured endpoints. |
| `ChannelFactory<T>.CreateChannel()` | Creates a client proxy from the contract interface. |
| `ClientBase<T>` | Base class of proxies generated by "Add Service Reference" / `svcutil`. |
| `IClientChannel.Close()` / `Abort()` | Close gracefully / tear down a faulted channel. |
| `mex` endpoint (`IMetadataExchange`) | Publishes the WSDL so tools can generate clients. |

### 🔄 What Replaces It in ASP.NET Core

| WCF piece | Modern replacement | Covered in |
|---|---|---|
| `[ServiceContract]` + `[OperationContract]` | gRPC `.proto` service, or REST controller | [Communication and clients (gRPC)](../../03-Web-API/03-Communication-and-Clients/README.md), [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `[DataContract]` / `[DataMember]` | Protobuf `message` (gRPC) or DTO + System.Text.Json (REST) | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `FaultException<T>` | gRPC `RpcException` with status codes, or `ProblemDetails` | [Exception handling](../04-Middleware-and-Filters/04-Exception-Handling-and-404-Pages.md) |
| `ServiceHost` in a Windows service | Kestrel in a Worker Service + `UseWindowsService()` | [Worker services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) |
| `web.config` `<system.serviceModel>` | Code in `Program.cs` + `appsettings.json` | [Program.cs](../02-ASP-NET-Core-Basics/01-Program-cs-and-WebApplicationBuilder.md) |
| Existing WCF service kept as-is | **CoreWCF** on .NET 8+ | [Section 4](#4-replacing-wcf-and-asmx-in-modern-net) |

### 🔑 Key Takeaway

WCF = one service model, many transports. Every endpoint = **Address** (where) + **Binding** (how) + **Contract** (what). Contracts: service, operation, data, fault, message.

**Memory hook:** "WCF is as easy as **ABC**: **A**ddress = **where**, **B**inding = **how**, **C**ontract = **what**."

---

## 3. WCF Bindings, Instancing and Concurrency

### 🧭 In a Nutshell

- A **binding** ⭐ is a pre-built bundle of three choices: **transport** (HTTP, TCP, pipes, MSMQ), **encoding** (text XML, binary, MTOM for large binary data) and **protocols** (security, reliable sessions, transactions).
- **Instancing** ⭐ (`InstanceContextMode`) decides **how many service objects** WCF creates: one per call, one per client session, or one for everybody.
- **Concurrency** (`ConcurrencyMode`) decides **how many threads** may use one service object at the same time.

### 🎯 Why Do We Need It?

Choosing the right binding gives you **interoperability or speed**: `BasicHttpBinding` talks to any SOAP client in the world; `NetTcpBinding` is several times faster between .NET apps. Choosing the right instancing gives you **scalability and correct state**: `PerCall` scales well and is stateless; `Single` can share a cache but needs thread safety. Getting these wrong is the most common cause of slow or buggy WCF services.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a call centre.**
- **PerCall**: a **new agent for every call**. Nobody remembers you, but the centre can handle many calls.
- **PerSession**: **your personal agent** for as long as you stay on the line. They remember your details, but each agent is tied up while you're connected.
- **Single**: **one agent for the whole country**. Everyone shares their notes; they must be very careful (thread safety) or everyone waits in a queue.

**Real project view:** a trading desk app uses `NetTcpBinding` + `PerSession` + duplex callbacks to push price updates. When users grew from 50 to 2,000, sessions hit the default `maxConcurrentSessions` throttle and new users timed out. The fix was raising the throttle and, later, moving price streaming to gRPC server streaming / SignalR.

### 💻 Code Examples

**Simplest example: setting instancing and concurrency.**

```csharp
[ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]   // new object per call
public class OrderService : IOrderService
{
    private int _calls;                                 // always 0 → 1: never shared
    public OrderDto GetOrder(int id) { _calls++; return new OrderDto { Id = id }; }
}
```

**Fuller example: a singleton with safe shared state.**

```csharp
[ServiceBehavior(
    InstanceContextMode = InstanceContextMode.Single,     // one object for all clients
    ConcurrencyMode = ConcurrencyMode.Multiple)]          // many threads at once
public class CounterService : ICounterService
{
    private int _count;

    public int Increment() => Interlocked.Increment(ref _count);   // thread-safe
}
// Client A: Increment() → 1
// Client B: Increment() → 2
// Client A: Increment() → 3
```

With `ConcurrencyMode.Single` (the default) WCF would **lock** the object so calls run one at a time: safe but slow under load.

**Choosing a binding in code:**

```csharp
var http = new BasicHttpBinding(BasicHttpSecurityMode.Transport);   // SOAP 1.1 over HTTPS
var tcp  = new NetTcpBinding(SecurityMode.Transport)
{
    MaxReceivedMessageSize = 10 * 1024 * 1024                        // default is only 64 KB
};
```

### 📋 Methods Explained

**Common bindings:**

| Binding | Transport / encoding | Use it for |
|---|---|---|
| ⭐ `BasicHttpBinding` | HTTP, text SOAP 1.1 | Max interoperability (Java, PHP, old ASMX clients) |
| ⭐ `WSHttpBinding` | HTTP, SOAP 1.2 + WS-* (message security, reliable sessions, transactions) | Interop with enterprise SOAP stacks needing WS-Security |
| ⭐ `NetTcpBinding` | TCP, binary | Fast .NET-to-.NET across machines |
| `NetNamedPipeBinding` | Named pipes, binary | Fastest, same machine only |
| `NetMsmqBinding` | MSMQ queues | Offline / queued, guaranteed delivery |
| `WSDualHttpBinding`, `NetTcpBinding` (duplex) | Two-way | Server calls back the client |
| `WebHttpBinding` | HTTP, XML/JSON, no SOAP | REST-style WCF (`[WebGet]`, `[WebInvoke]`) |

**Instancing modes:**

| `InstanceContextMode` | Objects created | State | Scales | Default? |
|---|---|---|---|---|
| ⭐ `PerCall` | One per call | None | Best | No |
| `PerSession` | One per client session | Per client | Medium | **Yes** (if the binding supports sessions) |
| `Single` | One for all | Shared by all | Needs thread safety | No |

**Concurrency modes:**

| `ConcurrencyMode` | Meaning |
|---|---|
| `Single` (default) | One thread at a time per object (WCF locks it). |
| `Reentrant` | One at a time, but the lock is released during outgoing calls (needed for callbacks). |
| `Multiple` | Many threads at once; **you** make it thread-safe. |

**Throttling** (`<serviceThrottling>`): `maxConcurrentCalls`, `maxConcurrentSessions`, `maxConcurrentInstances` limit load. Defaults (since .NET 4) scale with CPU count (16 calls / 100 sessions per processor).

### 🏢 Where It's Used in Real Projects

**1. Large file upload over WCF** needs bigger quotas and streaming:

```xml
<basicHttpBinding>
  <binding name="bigFiles" transferMode="Streamed" messageEncoding="Mtom"
           maxReceivedMessageSize="104857600" />   <!-- 100 MB -->
</basicHttpBinding>
```

**2. Mapping instancing to ASP.NET Core DI lifetimes** when migrating:

| WCF `InstanceContextMode` | Closest ASP.NET Core idea |
|---|---|
| `PerCall` | Scoped / transient services; controllers are created per request |
| `PerSession` | No direct match: keep state in a cache or database, keyed by user |
| `Single` | Singleton service (must be thread-safe) |

See [Service lifetimes](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md).

### 🔄 What Replaces It in ASP.NET Core

| WCF binding / feature | Modern replacement | Covered in |
|---|---|---|
| `BasicHttpBinding` (SOAP interop) | CoreWCF `BasicHttpBinding`, or REST + JSON | [Section 4](#4-replacing-wcf-and-asmx-in-modern-net), [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| `NetTcpBinding` (fast .NET-to-.NET) | **gRPC** (HTTP/2, binary Protobuf) | [Communication and clients](../../03-Web-API/03-Communication-and-Clients/README.md) |
| `NetNamedPipeBinding` | gRPC over named pipes / Unix domain sockets (Kestrel) | [Hosting models, Kestrel](../02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md) |
| Duplex callbacks | gRPC streaming or SignalR | [Communication and clients](../../03-Web-API/03-Communication-and-Clients/README.md) |
| `NetMsmqBinding` | Message broker (Azure Service Bus, RabbitMQ) + a worker | [Worker services](../06-Background-Services/01-IHostedService-BackgroundService-and-Worker-Services.md) |
| `WebHttpBinding` (REST-ish WCF) | ASP.NET Core Web API | [Building APIs](../../03-Web-API/02-Building-APIs/README.md) |
| Instancing modes | DI lifetimes | [Service lifetimes](../03-Dependency-Injection/02-Service-Lifetimes-and-Captive-Dependency.md) |
| WS-Security / message security | HTTPS + JWT / OAuth 2.0, mTLS | [08-Security](../../08-Security/README.md) |
| Throttling | Kestrel limits + rate limiting middleware | [Request pipeline](../04-Middleware-and-Filters/01-Request-Pipeline-Use-Run-Map-and-Ordering.md) |

### 🤔 Which One Should I Use?

Inside a legacy WCF app, picking a binding:

```mermaid
flowchart TD
    A["Who calls the service?"] --> B{"Non-.NET client (Java, SAP, PHP)?"}
    B -->|"Yes, basic SOAP"| C["BasicHttpBinding"]
    B -->|"Yes, needs WS-Security / transactions"| D["WSHttpBinding"]
    B -->|"No, .NET only"| E{"Same machine?"}
    E -->|"Yes"| F["NetNamedPipeBinding"]
    E -->|"No"| G{"Caller may be offline?"}
    G -->|"Yes"| H["NetMsmqBinding"]
    G -->|"No"| I["NetTcpBinding"]
```

### 🔑 Key Takeaway

Binding = transport + encoding + protocols. **Basic** for interop, **NetTcp** for speed, **NamedPipe** for same machine. Instancing: **PerCall** scales, **PerSession** remembers (default), **Single** shares and must be thread-safe.

**Memory hook:** "**Call** = new agent, **Session** = my agent, **Single** = one agent for all."

---

## 4. Replacing WCF and ASMX in Modern .NET

### 🧭 In a Nutshell

.NET Core and .NET 5+ **do not include a WCF or ASMX server**. Microsoft's guidance is to move to modern options. You have four main paths:

| Path | What it is |
|---|---|
| ⭐ **REST (ASP.NET Core Web API)** | JSON over HTTP, OpenAPI contract. Best for public and browser-facing APIs. |
| ⭐ **gRPC** | Contract-first (`.proto` files), binary Protobuf over HTTP/2. Best for fast internal service-to-service calls; closest to WCF's `NetTcpBinding` style. |
| ⭐ **CoreWCF** | A community project (supported by Microsoft, part of the .NET Foundation) that ports the WCF **server** to .NET 8+ on ASP.NET Core. Keeps the same contracts and SOAP wire format. |
| **WCF client libraries** | `System.ServiceModel.Http`, `.NetTcp`, `.Primitives` NuGet packages let .NET 8+ **call** existing WCF/ASMX SOAP services. |

### 🎯 Why Do We Need It?

Moving off WCF/ASMX gives you **cross-platform hosting** (Linux containers, Kubernetes), **current security and performance**, smaller payloads, and access to every new .NET release. Choosing the **right** path matters: rewriting a SOAP service used by 40 external partners as REST forces all 40 to change their code, while CoreWCF lets you move the server to .NET 8 with **zero client changes**.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: moving house.**
- **CoreWCF** is **moving your old furniture into a new house**: fast, everything still fits, but you keep old-style furniture.
- **gRPC / REST** is **buying new furniture**: more work and the guests (clients) must learn the new layout, but it suits the new house perfectly.
- Most companies do both: move the old furniture now, replace pieces over time.

**Real project view:** a bank has 120 WCF services. The plan: (1) move shared libraries to .NET Standard / .NET 8; (2) port services with external SOAP partners to **CoreWCF** on Linux containers; (3) rewrite internal `NetTcpBinding` services as **gRPC**; (4) expose new public features as **REST**; (5) call SAP's SOAP services from .NET 8 using `dotnet-svcutil`-generated clients.

What goes wrong if done carelessly:
- **Big-bang rewrite:** all clients must switch on the same day; one missed partner means an outage.
- **Assuming CoreWCF supports everything:** some features (for example parts of WS-* transactions or MSMQ in older versions) are missing or limited. Check the feature list before committing.

### 💻 Code Examples

**Simplest example: CoreWCF hosting the same `IOrderService` on .NET 8+.**

```csharp
// Packages: CoreWCF.Primitives, CoreWCF.Http
using CoreWCF;
using CoreWCF.Configuration;
using CoreWCF.Description;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddServiceModelServices();
builder.Services.AddServiceModelMetadata();                       // WSDL
builder.Services.AddSingleton<IServiceBehavior, UseRequestHeadersForMetadataAddressBehavior>();

var app = builder.Build();

app.UseServiceModel(sm =>
{
    sm.AddService<OrderService>();
    sm.AddServiceEndpoint<OrderService, IOrderService>(
        new BasicHttpBinding(), "/OrderService.svc");             // same URL and SOAP format as before
    sm.ConfigureServiceHostBase<OrderService>(host =>
        host.Description.Behaviors.Find<ServiceMetadataBehavior>()!.HttpGetEnabled = true);
});

app.Run();
// Existing SOAP clients call http://host/OrderService.svc unchanged
// http://host/OrderService.svc?wsdl → WSDL
```

The contract code stays almost the same; you change `using System.ServiceModel;` to `using CoreWCF;` (`[DataContract]` still comes from `System.Runtime.Serialization`).

**Fuller example: the same service rewritten as gRPC.**

```protobuf
// Protos/orders.proto
syntax = "proto3";
option csharp_namespace = "Orders.Grpc";

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (OrderReply);
}
message GetOrderRequest { int32 id = 1; }
message OrderReply { int32 id = 1; string product = 2; double total = 3; }
```

```csharp
// Server (package Grpc.AspNetCore)
public class OrderGrpcService : Orders.Grpc.OrderService.OrderServiceBase
{
    public override Task<OrderReply> GetOrder(GetOrderRequest request, ServerCallContext context)
    {
        if (request.Id <= 0)
            throw new RpcException(new Status(StatusCode.InvalidArgument, "id must be positive"));  // like a FaultException
        return Task.FromResult(new OrderReply { Id = request.Id, Product = "Mouse", Total = 25 });
    }
}

// Program.cs
builder.Services.AddGrpc();
app.MapGrpcService<OrderGrpcService>();

// Client (package Grpc.Net.Client)
using var channel = GrpcChannel.ForAddress("https://localhost:5001");
var client = new Orders.Grpc.OrderService.OrderServiceClient(channel);
var reply = await client.GetOrderAsync(new GetOrderRequest { Id = 1 });
Console.WriteLine(reply.Product);
// Output: Mouse
```

Step by step:
1. The `.proto` file is the **contract**, like `[ServiceContract]` + `[DataContract]` together.
2. The build generates a server base class and a client class from it.
3. `RpcException` with a status code replaces `FaultException<T>`.
4. HTTP/2 + binary Protobuf gives `NetTcpBinding`-like speed, but works cross-platform and through standard infrastructure.

**Calling an existing SOAP (WCF or ASMX) service from .NET 8+:**

```powershell
dotnet tool install --global dotnet-svcutil
dotnet-svcutil http://legacy-host/Calculator.asmx?wsdl --namespace "*,Legacy.Calc"
```

```csharp
// Generated client (uses System.ServiceModel.Http package)
var client = new Legacy.Calc.CalculatorSoapClient(
    Legacy.Calc.CalculatorSoapClient.EndpointConfiguration.CalculatorSoap);
int sum = await client.AddAsync(2, 3);
Console.WriteLine(sum);
// Output: 5
await client.CloseAsync();
```

### 📋 Methods Explained

| Method / tool | What it does (plain words) |
|---|---|
| `AddServiceModelServices()` | Registers CoreWCF in DI. |
| `AddServiceModelMetadata()` | Enables WSDL generation in CoreWCF. |
| `app.UseServiceModel(...)` | Adds CoreWCF services and endpoints to the ASP.NET Core pipeline. |
| `AddServiceEndpoint<TService, TContract>(binding, path)` | The ABC again: contract + binding + address. |
| `AddGrpc()` / `MapGrpcService<T>()` | Registers and maps a gRPC service. |
| `GrpcChannel.ForAddress(url)` | Opens a connection to a gRPC server (reuse it). |
| `RpcException` / `StatusCode` | gRPC's error model (replaces SOAP faults). |
| `dotnet-svcutil` | Generates a .NET 8+ client from a WSDL (WCF or ASMX). |
| "Add Connected Service" (Visual Studio) | Same as `dotnet-svcutil`, with a UI. |
| `System.ServiceModel.*` NuGet packages | WCF **client** runtime for modern .NET. |

### 🏢 Where It's Used in Real Projects

**1. Anti-corruption layer around a legacy SOAP service.** New code never touches generated SOAP types; one adapter translates them.

```csharp
public interface ICalculator { Task<int> AddAsync(int a, int b); }

public class SoapCalculatorAdapter(Legacy.Calc.CalculatorSoapClient soap) : ICalculator
{
    public Task<int> AddAsync(int a, int b) => soap.AddAsync(a, b);
}

// Program.cs
builder.Services.AddSingleton(_ => new Legacy.Calc.CalculatorSoapClient(
    Legacy.Calc.CalculatorSoapClient.EndpointConfiguration.CalculatorSoap));
builder.Services.AddScoped<ICalculator, SoapCalculatorAdapter>();
```

When the SOAP service is finally replaced by REST, only the adapter changes.

**2. Side-by-side endpoints during migration.** One ASP.NET Core app hosts the CoreWCF SOAP endpoint for old partners **and** a REST endpoint for new ones, both calling the same business service:

```csharp
app.UseServiceModel(sm => sm.AddService<OrderService>()
    .AddServiceEndpoint<OrderService, IOrderService>(new BasicHttpBinding(), "/OrderService.svc"));

app.MapGet("/api/orders/{id:int}", (int id, IOrderLogic logic) => logic.Get(id));
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Legacy WCF / ASMX service"] --> B{"Can all clients change?"}
    B -->|"No (external partners, SAP, devices)"| C["CoreWCF: same SOAP contract on .NET 8+"]
    B -->|"Yes"| D{"Who are the clients?"}
    D -->|"Browsers, mobile, public / 3rd party"| E["REST: ASP.NET Core Web API + OpenAPI"]
    D -->|"Internal .NET / polyglot microservices"| F["gRPC"]
    D -->|"Need server push"| G["gRPC streaming or SignalR"]
    A --> H{"Only need to CALL a SOAP service?"}
    H -->|"Yes"| I["dotnet-svcutil + System.ServiceModel client packages"]
```

| | CoreWCF | gRPC | REST (Web API) |
|---|---|---|---|
| Client changes needed | None | Full | Full |
| Contract | WSDL (from C# interfaces) | `.proto` | OpenAPI |
| Payload | SOAP XML (or binary with NetTcp) | Binary Protobuf | JSON |
| Speed | OK | ⭐ Fastest | Good |
| Browser-friendly | No | Limited (needs gRPC-Web) | ⭐ Yes |
| Best for | Lift-and-shift of SOAP | Internal service-to-service | Public APIs |

### 🔑 Key Takeaway

No WCF/ASMX server in .NET 5+. **Clients can't change → CoreWCF. Internal and fast → gRPC. Public → REST.** To only **call** SOAP, use `dotnet-svcutil` and the `System.ServiceModel` client packages.

**Rule of thumb:** "**Keep** the contract → CoreWCF. **Speed** the contract → gRPC. **Open** the contract → REST."

---

## Common Mistakes and Gotchas

### ASMX Web Services

- Changing `[WebMethod]` names or parameters on a live service. Every generated proxy breaks; add new methods instead.
- Returning interfaces or types without a parameterless constructor. `XmlSerializer` can't serialize them and the WSDL fails to generate.
- Using `EnableSession = true` for scale-out services. Session ties clients to one server (or needs a session store).

### WCF Fundamentals and the ABC of Endpoints

- Using a `using` block around a WCF client. `Dispose` calls `Close`, which throws on a faulted channel and **hides** the original exception.

```csharp
// ❌ Close() inside Dispose throws on a faulted channel and hides the real error
using (var client = new OrderServiceClient()) { client.GetOrder(1); }

// ✅ Close on success, Abort on failure
var c = new OrderServiceClient();
try { c.GetOrder(1); c.Close(); }
catch { c.Abort(); throw; }
```

- Mismatched bindings: client `BasicHttpBinding` vs server `WSHttpBinding` gives confusing errors (content type mismatch, 415). Both sides must use the same binding settings.
- Renaming or removing a `[DataMember]`. Version data contracts by **adding** optional members.
- Throwing plain exceptions. Clients receive a generic fault and the channel faults; throw `FaultException<T>` for expected errors.

### WCF Bindings, Instancing and Concurrency

- Hitting `MaxReceivedMessageSize` (default 64 KB). Large replies fail with `CommunicationException`; raise quotas on **both** client and server.
- Assuming `PerCall` is the default. It's **`PerSession`** when the binding supports sessions (`WSHttpBinding`, `NetTcpBinding`).
- `Single` + `ConcurrencyMode.Multiple` with unsynchronized fields. Data races; use `Interlocked`, `lock` or concurrent collections.
- Leaving default throttles on a busy `PerSession` service. New clients wait and time out.

### Replacing WCF and ASMX in Modern .NET

- Trying to `Add Service Reference` to host a WCF **server** in .NET 8. Modern .NET only has the **client**; use CoreWCF for the server.
- Exposing gRPC to browsers directly. Browsers can't do raw gRPC; use REST or gRPC-Web.
- Creating a new `GrpcChannel` per call. Channels are expensive; create one and reuse it (or use the gRPC client factory).
- Letting generated SOAP types leak everywhere. Wrap them in an adapter so the replacement is a one-file change.

---

## Try It Yourself

1. **(Easy)** Write a WCF service contract `IGreetingService` with one operation `string Greet(string name)` and a data contract `Person { Name, Age }`. Then write an endpoint configuration using `basicHttpBinding` at `http://localhost:8000/greet`.
2. **(Easy)** For each scenario pick CoreWCF, gRPC or REST: (a) a mobile app needs order history; (b) 30 insurance brokers call your SOAP quote service and won't change; (c) two internal .NET microservices exchange 10,000 messages per second.
3. **(Medium)** Rewrite `IGreetingService.Greet` as a gRPC service: write the `.proto` file, the server class, and the `Program.cs` registration.

### Answers

1.
```csharp
[ServiceContract]
public interface IGreetingService
{
    [OperationContract]
    string Greet(string name);
}

[DataContract]
public class Person
{
    [DataMember] public string Name { get; set; }
    [DataMember] public int Age { get; set; }
}

public class GreetingService : IGreetingService
{
    public string Greet(string name) => $"Hello {name}";
}
// Greet("Ana") → Hello Ana
```

```xml
<system.serviceModel>
  <services>
    <service name="MyApp.GreetingService">
      <endpoint address="http://localhost:8000/greet"
                binding="basicHttpBinding"
                contract="MyApp.IGreetingService" />
    </service>
  </services>
</system.serviceModel>
```

2. (a) **REST**: mobile and browser-friendly JSON. (b) **CoreWCF**: keeps the SOAP contract, no client changes. (c) **gRPC**: binary, HTTP/2, fastest for internal calls.

3.
```protobuf
syntax = "proto3";
option csharp_namespace = "Greeting.Grpc";

service Greeter {
  rpc Greet (GreetRequest) returns (GreetReply);
}
message GreetRequest { string name = 1; }
message GreetReply { string message = 1; }
```

```csharp
public class GreeterService : Greeting.Grpc.Greeter.GreeterBase
{
    public override Task<GreetReply> Greet(GreetRequest request, ServerCallContext context)
        => Task.FromResult(new GreetReply { Message = $"Hello {request.Name}" });
}

// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddGrpc();
var app = builder.Build();
app.MapGrpcService<GreeterService>();
app.Run();
// Greet { name = "Ana" } → { message = "Hello Ana" }
```

---

## Interview Questions

### Q1. What is the ABC of WCF? ⭐

> **Answer:** Every WCF endpoint has an **Address** (where the service is, e.g. `net.tcp://host:8001/orders`), a **Binding** (how to talk to it: transport, encoding, security, e.g. `NetTcpBinding`) and a **Contract** (what it offers, the `[ServiceContract]` interface). A service can have several endpoints with different addresses and bindings for the same contract.

---

### Q2. What is the difference between ASMX and WCF? ⭐

> **Answer:**

| | ASMX | WCF |
|---|---|---|
| Transports | HTTP only | HTTP, TCP, named pipes, MSMQ |
| Hosting | IIS only | IIS, WAS, Windows service, console |
| Serializer | `XmlSerializer` | `DataContractSerializer` (opt-in) |
| Protocols | Basic SOAP | SOAP 1.1/1.2, WS-*, REST-style |
| Features | Simple | Security, transactions, reliable messaging, duplex |
| Status | Legacy | Legacy server; client libraries on modern .NET; CoreWCF |

---

### Q3. What are SOAP and WSDL?

> **Answer:** **SOAP** is an XML message protocol: an envelope with a header and a body carrying the operation call or result (and faults for errors). **WSDL** is an XML document that describes a SOAP service's operations, message types, bindings and address, so tools can generate strongly typed client proxies.

---

### Q4. What contract types exist in WCF? ⭐

> **Answer:** **Service contract** (`[ServiceContract]`, the interface), **operation contract** (`[OperationContract]`, each method), **data contract** (`[DataContract]` / `[DataMember]`, the data types), **fault contract** (`[FaultContract]`, typed errors) and **message contract** (`[MessageContract]`, exact control of SOAP headers and body).

---

### Q5. Explain `BasicHttpBinding`, `WSHttpBinding` and `NetTcpBinding`. ⭐

> **Answer:** `BasicHttpBinding`: SOAP 1.1 over HTTP, no WS-* features, maximum interoperability (works with ASMX-era clients). `WSHttpBinding`: SOAP 1.2 with WS-Security, reliable sessions and transactions, message-level security by default. `NetTcpBinding`: binary encoding over TCP, fastest across machines but only for WCF/.NET clients.

---

### Q6. What are the WCF instancing modes? ⭐

> **Answer:** `PerCall` creates a new service object for every call (stateless, scales best). `PerSession` creates one object per client session and keeps state between calls (the default with session-capable bindings). `Single` uses one object for all clients (shared state, must be thread-safe or calls are serialized).

---

### Q7. What is `ConcurrencyMode` in WCF?

> **Answer:** It controls how many threads can use a service instance at once. `Single` (default): one at a time, WCF locks the instance. `Reentrant`: one at a time, but the lock is released during outgoing calls (needed for callbacks). `Multiple`: many threads at once, and you must make the code thread-safe.

---

### Q8. How do you handle errors in WCF?

> **Answer:** Declare expected errors with `[FaultContract(typeof(MyFault))]` and throw `FaultException<MyFault>`; the client catches `FaultException<MyFault>` and reads `Detail`. Unexpected exceptions become a generic fault (details hidden unless `IncludeExceptionDetailInFaults` is on, which you should not do in production) and may fault the channel, which the client must `Abort()`.

---

### Q9. Why shouldn't you wrap a WCF client in a `using` block?

> **Answer:** `Dispose()` calls `Close()`. If the channel is **faulted** (after a communication error), `Close()` throws a new exception that **hides the original one**. The correct pattern is: `Close()` on success, `Abort()` in the `catch`.

---

### Q10. Is WCF supported in .NET 8? ⭐

> **Answer:** The **client** side is: the `System.ServiceModel.*` NuGet packages let .NET 8+ call WCF and ASMX services (generate clients with `dotnet-svcutil`). The **server** side is not part of .NET; Microsoft recommends gRPC or REST for new work, and **CoreWCF** (a Microsoft-supported open-source port) to host existing WCF services on .NET 8+ with the same contracts.

---

### Q11. What is CoreWCF and when would you use it?

> **Answer:** An open-source port of the WCF server to modern .NET, running on top of ASP.NET Core (Kestrel). Use it for **lift-and-shift**: you need to move a SOAP service to .NET 8 / Linux / containers but cannot force existing clients to change. It supports the common bindings (`BasicHttpBinding`, `WSHttpBinding`, `NetTcpBinding`) but not every WCF feature.

---

### Q12. Why is gRPC considered the successor to WCF?

> **Answer:** Like WCF it is **contract-first** (`.proto` file instead of `[ServiceContract]`), generates strongly typed clients, uses compact binary messages (like `NetTcpBinding`), and supports streaming (like duplex). Unlike WCF it is cross-platform, cross-language, built on HTTP/2, and much simpler to configure. See [Communication and clients](../../03-Web-API/03-Communication-and-Clients/README.md).

---

### Q13. How would you migrate a large WCF estate? ⭐

> **Answer:**
> 1. Inventory services, bindings and **who the clients are**.
> 2. Move contracts and business logic into shared .NET Standard / .NET 8 libraries.
> 3. Services with clients that can't change → **CoreWCF** (same WSDL).
> 4. Internal `NetTcpBinding` services → **gRPC**; public or browser-facing → **REST**.
> 5. Replace WCF hosting (`ServiceHost`, Windows services) with ASP.NET Core / Worker Services; replace `InstanceContextMode` with DI lifetimes; replace WS-Security with HTTPS + JWT/OAuth.
> 6. Run old and new side by side, move clients gradually, then retire the old endpoints.

---

### Q14. What is the difference between `DataContractSerializer` and `XmlSerializer`?

> **Answer:** `XmlSerializer` (ASMX) serializes **all public** properties and fields, opt-out with `[XmlIgnore]`, and needs a parameterless constructor. `DataContractSerializer` (WCF default) serializes only members marked `[DataMember]` (**opt-in**), can include private members, and is faster. In modern .NET APIs, `System.Text.Json` (REST) or Protobuf (gRPC) take their place.

---

Prev: [HttpHandler, HttpModule and HttpContext](02-HttpHandler-HttpModule-HttpContext.md)

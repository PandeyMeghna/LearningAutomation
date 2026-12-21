# HTTP/1.1 vs HTTP/2 vs HTTP/3

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. HTTP 1.1 Keep-Alive and Head-of-Line Blocking](#1-http-11-keep-alive-and-head-of-line-blocking)
- [2. HTTP 2 Binary Framing, Multiplexing and HPACK](#2-http-2-binary-framing-multiplexing-and-hpack)
- [3. HTTP 3, QUIC and QPACK](#3-http-3-quic-and-qpack)
- [4. Enabling HTTP 2 and HTTP 3 in Kestrel and HttpClient](#4-enabling-http-2-and-http-3-in-kestrel-and-httpclient)
- [5. HTTP 1.1 vs HTTP 2 vs HTTP 3 Comparison](#5-http-11-vs-http-2-vs-http-3-comparison)
- [Common Mistakes and Gotchas](#common-mistakes-and-gotchas)
- [Try It Yourself](#try-it-yourself)
- [Interview Questions](#interview-questions)

## What Is This About?

The **meaning** of HTTP has stayed the same for decades: verbs, URLs, headers, status codes. What changed is **how the bytes travel on the wire**. A modern web page or microservice makes dozens or hundreds of requests, and the old way of sending them one after another on a few connections became the bottleneck. HTTP/2 and HTTP/3 keep the same semantics (your controllers don't change) but send requests in parallel, compress headers and, with HTTP/3, survive packet loss and network switches much better. As a .NET developer you need to know what each version fixes, why gRPC needs HTTP/2, and how to turn the newer versions on in Kestrel and `HttpClient`.

This note covers:
- **HTTP/1.1**: persistent (keep-alive) connections and the **head-of-line blocking** problem.
- **HTTP/2**: binary framing, **multiplexing** many requests over one connection, **HPACK** header compression.
- **HTTP/3**: **QUIC** over UDP, built-in TLS 1.3, no TCP head-of-line blocking, **QPACK**, connection migration.
- **Enabling them** in Kestrel and `HttpClient`, and how to check which version was used.
- **A side-by-side comparison** and when to use which.

**Summary to remember:** **HTTP/1.1** = text, one request at a time per connection. **HTTP/2** = binary, many streams on **one TCP** connection (but one lost packet stalls them all). **HTTP/3** = the same streams on **QUIC over UDP**, so a lost packet stalls only its own stream. Same verbs, same status codes, same headers in all three.

**Before you read this:** [HTTP headers and the request-response lifecycle](05-HTTP-Headers-and-Request-Response-Lifecycle.md). TCP vs UDP basics are in [11-CS-Fundamentals/04-Networking](../../11-CS-Fundamentals/04-Networking/README.md); Kestrel basics in [Hosting Models, Kestrel, IIS and Reverse Proxy](../../02-DotNet-and-ASP-NET-Core/02-ASP-NET-Core-Basics/02-Hosting-Models-Kestrel-IIS-Reverse-Proxy.md).

---

## 1. HTTP 1.1 Keep-Alive and Head-of-Line Blocking

### 🧭 In a Nutshell

**HTTP/1.1** (1997, today RFC 9112) is a **text** protocol: you can read requests and responses as plain lines. Its two key ideas:

- ⭐ **Persistent connections (keep-alive):** the TCP connection stays open after a response, so the next request skips the TCP and TLS handshakes. This is the default in HTTP/1.1 (HTTP/1.0 closed the connection after every response). `Connection: close` asks to close it.
- ⭐ **One request at a time per connection:** a connection carries request 1, waits for response 1, then request 2. **Pipelining** (sending several requests without waiting) exists in the spec, but responses must still come back **in order**, so it was buggy and browsers turned it off.

**Head-of-line (HOL) blocking** ⭐ = a slow item at the front of a queue blocks everything behind it, even if those items are ready.

```text
HTTP/1.1 on ONE connection (each request waits for the previous response)

time ─────────────────────────────────────────────────────────────►
conn 1: [req A]──────[ slow response A (2 s) ]──[req B][resp B][req C][resp C]
                                                  ▲
                         B and C are ready but must wait for A  = head-of-line blocking

Browser workaround: open ~6 connections per host
conn 1: [A........slow........]
conn 2: [B][C][D]
conn 3: [E][F]
 ...      (more handshakes, more memory, still a limit of 6)
```

### 🎯 Why Do We Need It?

Keep-alive gives you **cheap repeat requests**: without it every image, script and API call would pay for DNS + TCP + TLS again. Understanding HOL blocking explains **why** old performance tricks existed (bundling JS files, image sprites, spreading assets across `cdn1`, `cdn2` domains, called **domain sharding**) and why HTTP/2 was created. It also explains real .NET problems: a client that makes 50 parallel calls over HTTP/1.1 needs up to 50 connections.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a single-lane drive-through.** Keep-alive is staying in the lane instead of driving around the block for each item. HOL blocking is the car in front ordering for a whole football team: you only want a coffee, but you wait.

**Real project view:** a back-end service calls a downstream API with `HttpClient` in a `Task.WhenAll` loop of 200 requests over HTTP/1.1. The handler opens many connections (up to `MaxConnectionsPerServer`), the downstream load balancer hits its connection limit, and some calls time out. Moving to HTTP/2 (one connection, many streams) or limiting concurrency fixes it.

### 💻 Code Examples

**Simplest example: a raw HTTP/1.1 exchange with keep-alive.**

```http
GET /api/orders/1 HTTP/1.1
Host: shop.example.com
Connection: keep-alive

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 27
Keep-Alive: timeout=130

{"id":1,"status":"Shipped"}
```

**Seeing connection reuse in .NET:** `HttpClient` pools connections. The first call pays the handshake cost, later calls reuse the open connection.

```csharp
using System.Diagnostics;
using System.Net;

using var client = new HttpClient
{
    DefaultRequestVersion = HttpVersion.Version11,
    DefaultVersionPolicy = HttpVersionPolicy.RequestVersionExact
};

for (int i = 1; i <= 3; i++)
{
    var sw = Stopwatch.StartNew();
    var res = await client.GetAsync("https://example.com/");
    Console.WriteLine($"Call {i}: HTTP/{res.Version} in {sw.ElapsedMilliseconds} ms");
}
// Output (numbers vary):
// Call 1: HTTP/1.1 in 190 ms   ← DNS + TCP + TLS + request
// Call 2: HTTP/1.1 in 40 ms    ← keep-alive: same connection reused
// Call 3: HTTP/1.1 in 38 ms
```

### 📋 Methods Explained

| Setting | What it does (plain words) |
|---|---|
| `Connection: keep-alive` / `close` | Keep the TCP connection open after the response / close it. |
| `Keep-Alive: timeout=N` | Server hint: how long an idle connection stays open. |
| `KestrelServerLimits.KeepAliveTimeout` | How long Kestrel keeps an idle connection (default 130 s). |
| `SocketsHttpHandler.MaxConnectionsPerServer` | Max HTTP/1.1 connections `HttpClient` opens to one server (default: unlimited). |
| `SocketsHttpHandler.PooledConnectionIdleTimeout` | How long an unused pooled connection is kept. |

### 🔑 Key Takeaway

HTTP/1.1 reuses connections (keep-alive) but each connection does **one request at a time**, so a slow response blocks the ones behind it (**HOL blocking**). Browsers work around it with ~6 connections per host.

**Memory hook:** "HTTP/1.1 is a **single-lane road**: you can stay on it, but you can't overtake."

---

## 2. HTTP 2 Binary Framing, Multiplexing and HPACK

### 🧭 In a Nutshell

**HTTP/2** (2015, today RFC 9113) keeps HTTP's meaning but changes the transport format:

| Feature | Plain meaning |
|---|---|
| ⭐ **Binary framing** | Messages are split into small binary **frames** (HEADERS, DATA, SETTINGS...) instead of text lines. |
| ⭐ **Streams** | Each request/response pair is a **stream** with its own ID (1, 3, 5...). |
| ⭐ **Multiplexing** | Frames from many streams are **interleaved on one TCP connection**, so requests run in parallel and responses can arrive in any order. |
| ⭐ **HPACK** | Header compression: common headers become tiny index numbers, repeated headers are sent once. |
| **Pseudo-headers** | The request line becomes headers: `:method`, `:path`, `:scheme`, `:authority`; the status becomes `:status`. Header names are lowercase. |
| **Flow control** | Each stream has a "window" so one big download can't swamp the connection. |
| **Server push** | Server sends resources before they're asked for. **Deprecated**: browsers removed it; ignore it. |

```text
HTTP/2 multiplexing: ONE TCP connection, three streams interleaved

time ─────────────────────────────────────────────────────────►
TCP:  [H1][H3][H5][D3][D5][D1][D3][D5][D1][D1][D1]
       │   │   │
       │   │   └─ stream 5 (GET /api/prices)   → finishes early
       │   └───── stream 3 (GET /api/stock)    → finishes early
       └───────── stream 1 (GET /api/report, slow, big) → keeps going

H = HEADERS frame, D = DATA frame, number = stream ID
No request waits for another at the HTTP level.
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: One TCP + TLS connection
    C->>S: HEADERS stream 1 (GET /api/report)
    C->>S: HEADERS stream 3 (GET /api/stock)
    C->>S: HEADERS stream 5 (GET /api/prices)
    S-->>C: HEADERS + DATA stream 5 (done)
    S-->>C: HEADERS + DATA stream 3 (done)
    S-->>C: DATA stream 1 (part 1)
    S-->>C: DATA stream 1 (part 2, done)
```

**HPACK in one picture:**

```text
Request 1 headers:  :method GET  :path /api/stock  authorization Bearer eyJ... (800 bytes)
  → :method GET is static-table entry 2 → sent as 1 byte
  → authorization value is added to the dynamic table as entry 62
Request 2 headers:  same authorization
  → sent as "entry 62" → 1 byte instead of 800
```

### 🎯 Why Do We Need It?

HTTP/2 gives you **parallel requests on one connection** and **much smaller headers**. That means fewer connections to manage, fewer handshakes, no need for domain sharding or many parallel sockets, and big savings when every request carries the same large cookies or JWTs. It is also the base for **gRPC**, which needs HTTP/2's streams and trailers (headers sent after the body).

The pain it removes is HTTP-level head-of-line blocking: a slow response no longer holds up the others.

**But one problem remains: TCP head-of-line blocking.** ⭐ TCP delivers bytes **in order**. If one packet is lost, TCP holds back **all** later bytes until the lost one is re-sent, even bytes that belong to other streams.

```text
HTTP/2 over TCP, packet 2 is lost:

packets: [1: stream 1][2: stream 3  ✗ LOST][3: stream 5][4: stream 1]
TCP:     delivers 1 ... waits for 2 to be resent ... then 3, 4
Result:  stream 5 and stream 1 are stuck behind stream 3's lost packet
```

On a clean data-centre network this rarely matters. On lossy mobile networks it can make HTTP/2 slower than several HTTP/1.1 connections. That's what HTTP/3 fixes.

### 🌍 Real-Life Analogy and Real Project View

**Analogy: a multi-lane motorway that merges into one tunnel.** HTTP/2 lets many cars (streams) drive side by side and overtake each other (multiplexing). But they all go through one tunnel (TCP); if one car breaks down in the tunnel, everyone stops.

**Real project view:** a microservice calls a pricing service 2,000 times per second. Over HTTP/1.1 that needed a pool of hundreds of connections; over HTTP/2 a handful of connections carry it all, and HPACK cuts the repeated `Authorization` header cost. gRPC between services uses HTTP/2 for exactly this reason.

What goes wrong if misconfigured:
- **Streams limit:** Kestrel allows 100 concurrent streams per connection by default. A heavy client queues requests once it hits 100, unless the client is allowed to open extra connections (`EnableMultipleHttp2Connections`).
- **No HTTP/2 at all:** HTTP/2 without TLS ("h2c") isn't supported by browsers, and Kestrel's default `Http1AndHttp2` on a plain `http://` endpoint falls back to HTTP/1.1. gRPC then fails with a protocol error.

### 💻 Code Examples

**Simplest example: check which protocol the server sees.**

```csharp
var app = WebApplication.Create(args);
app.MapGet("/proto", (HttpRequest req) => req.Protocol);
app.Run();
// curl --http1.1 https://localhost:5001/proto   → Output: HTTP/1.1
// curl --http2   https://localhost:5001/proto   → Output: HTTP/2
```

Kestrel endpoints default to `Http1AndHttp2`: with HTTPS, the client and server agree on HTTP/2 during the TLS handshake using **ALPN** (Application-Layer Protocol Negotiation, a TLS extension where the client lists `h2`, `http/1.1` and the server picks one).

**Full example: many parallel calls over one HTTP/2 connection with `HttpClient`.**

```csharp
using System.Net;

var handler = new SocketsHttpHandler
{
    EnableMultipleHttp2Connections = true          // 1. open a 2nd connection if 100 streams are busy
};
using var client = new HttpClient(handler)
{
    BaseAddress = new Uri("https://localhost:5001"),
    DefaultRequestVersion = HttpVersion.Version20, // 2. ask for HTTP/2
    DefaultVersionPolicy = HttpVersionPolicy.RequestVersionOrLower // 3. fall back to 1.1 if needed
};

var tasks = Enumerable.Range(1, 50).Select(_ => client.GetAsync("/proto"));
var responses = await Task.WhenAll(tasks);         // 4. 50 streams on one connection

Console.WriteLine($"Versions used: {string.Join(", ", responses.Select(r => r.Version).Distinct())}");
Console.WriteLine($"Body: {await responses[0].Content.ReadAsStringAsync()}");
// Output:
// Versions used: 2.0
// Body: HTTP/2
```

Step by step:
1. `EnableMultipleHttp2Connections` lets the pool grow beyond one connection only when the server's stream limit is reached.
2. `DefaultRequestVersion` is the version `HttpClient` **asks for** (the default is 1.1).
3. `RequestVersionOrLower` means "try 2.0, accept 1.1 if the server can't". `RequestVersionExact` would fail instead.
4. All 50 requests become streams on one TCP + TLS connection: one handshake instead of up to 50.

### 📋 Methods Explained

| API / setting | What it does (plain words) |
|---|---|
| `HttpRequest.Protocol` | The protocol string the server saw: `HTTP/1.1`, `HTTP/2`, `HTTP/3`. |
| `HttpClient.DefaultRequestVersion` | The HTTP version requests ask for (default 1.1). |
| `HttpClient.DefaultVersionPolicy` | What to do if that version isn't available (see table below). |
| `HttpResponseMessage.Version` | The version **actually** used for this response. |
| `SocketsHttpHandler.EnableMultipleHttp2Connections` | Allow more than one HTTP/2 connection per server when streams run out. |
| `Limits.Http2.MaxStreamsPerConnection` | Kestrel: max parallel streams per connection (default 100). |
| `Limits.Http2.HeaderTableSize` | Kestrel: size of the HPACK dynamic table (default 4096 bytes). |
| `SocketsHttpHandler.KeepAlivePingDelay` | Send HTTP/2 PING frames to keep idle connections alive (useful for gRPC streams). |

| `HttpVersionPolicy` | Meaning |
|---|---|
| ⭐ `RequestVersionOrLower` (default) | Use the requested version or fall back to a lower one. |
| `RequestVersionOrHigher` | Use the requested version or upgrade (e.g. to HTTP/3 if advertised). |
| `RequestVersionExact` | Only that version, otherwise throw. Needed for h2c (HTTP/2 without TLS). |

### 🏢 Where It's Used in Real Projects

**1. gRPC between microservices** (HTTP/2 is required). See [03-Communication-and-Clients](../03-Communication-and-Clients/README.md) for gRPC itself.

```csharp
builder.Services.AddGrpc();
builder.WebHost.ConfigureKestrel(o =>
    o.ListenAnyIP(5002, l => l.Protocols = HttpProtocols.Http2));  // internal, plain-text h2c endpoint
```

**2. A high-traffic internal client** that sets HTTP/2 once on a named client:

```csharp
builder.Services.AddHttpClient("pricing", c =>
{
    c.BaseAddress = new Uri("https://pricing.internal");
    c.DefaultRequestVersion = HttpVersion.Version20;
    c.DefaultVersionPolicy = HttpVersionPolicy.RequestVersionOrLower;
});
```

### 🔑 Key Takeaway

HTTP/2 = **binary frames + many streams on one TCP connection + HPACK**. It fixes HTTP-level HOL blocking, but **TCP-level** HOL blocking remains on lossy networks.

**Memory hook:** "HTTP/2: **many lanes, one tunnel**."

---

## 3. HTTP 3, QUIC and QPACK

### 🧭 In a Nutshell

**HTTP/3** (2022, RFC 9114) is HTTP/2's ideas running on a new transport, **QUIC** (RFC 9000), instead of TCP.

- ⭐ **QUIC** is a transport protocol built **on top of UDP**. UDP just sends packets with no ordering or reliability; QUIC adds reliability, ordering **per stream**, congestion control and encryption itself.
- ⭐ **No TCP head-of-line blocking:** each stream is ordered independently. A lost packet delays only **its own** stream.
- ⭐ **TLS 1.3 built in:** the transport and crypto handshakes are combined, so a new connection is ready in **1 round trip** (and **0-RTT** when resuming a known server).
- **Connection migration:** a QUIC connection is identified by a **connection ID**, not by IP + port, so a phone switching from Wi-Fi to 4G keeps the same connection.
- **QPACK:** HTTP/3's header compression. Like HPACK, but designed so out-of-order streams don't block on the shared table.
- **Discovery:** a client usually starts with HTTP/1.1 or HTTP/2, sees the response header `Alt-Svc: h3=":443"` and switches to HTTP/3 for later requests (or finds it via a DNS `HTTPS` record).

```text
Same packet loss, HTTP/2 vs HTTP/3

HTTP/2 over TCP:   [s1][s3 ✗][s5][s1]   → s1 and s5 wait for s3's resend  (all streams stall)
HTTP/3 over QUIC:  [s1][s3 ✗][s5][s1]   → s1 and s5 delivered now, only s3 waits
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: HTTP/2: TCP handshake, then TLS 1.3 handshake
    C->>S: TCP SYN
    S-->>C: SYN-ACK
    C->>S: ACK + TLS ClientHello
    S-->>C: TLS ServerHello, certificate, Finished
    C->>S: GET request (after 2 round trips)
    Note over C,S: HTTP/3: QUIC handshake includes TLS 1.3
    C->>S: QUIC Initial (ClientHello)
    S-->>C: QUIC Initial + Handshake (ServerHello, certificate)
    C->>S: GET request (after 1 round trip)
```

### 🎯 Why Do We Need It?

HTTP/3 gives you **faster connection setup** and **steady performance on bad networks**: mobile users, trains, Wi-Fi with interference, long-distance links. Fewer round trips before the first byte, no stalls of all streams on one lost packet, and connections that survive network changes. TCP itself can't be fixed easily, because it lives in operating-system kernels and in millions of routers and firewalls; building on UDP let QUIC ship in user space and evolve quickly.

### 🌍 Real-Life Analogy and Real Project View

**Analogy:** HTTP/2 is many lanes merging into **one tunnel** (TCP). HTTP/3 gives **every lane its own tunnel** (QUIC streams): a breakdown blocks only that lane. Connection migration is like keeping your seat reservation when you switch trains, because the ticket has your name (connection ID), not the train number (IP address).

**Real project view:** a public API used by a mobile app enables HTTP/3 on Kestrel (or at the CDN edge, which is more common). Users on flaky 4G see fewer slow requests at the 99th percentile. Server-to-server traffic inside the data centre stays on HTTP/2, where packet loss is rare and UDP may be blocked by internal firewalls.

What goes wrong if you rely on it blindly:
- **UDP blocked:** many corporate firewalls block UDP 443. Clients must fall back to HTTP/2, so always keep HTTP/1.1 and HTTP/2 enabled too.
- **Missing dependency:** on Linux, Kestrel and `HttpClient` need the **libmsquic** package; without it HTTP/3 silently isn't offered.

### 💻 Code Examples

**Simplest example: the `Alt-Svc` header that advertises HTTP/3.**

```http
GET /api/orders HTTP/2
:authority: shop.example.com

HTTP/2 200
content-type: application/json
alt-svc: h3=":443"; ma=86400

[...]
```

`h3=":443"` means "HTTP/3 is available on UDP port 443"; `ma=86400` means "remember this for 86,400 seconds (1 day)". Kestrel adds this header for you when HTTP/3 is enabled.

**Checking HTTP/3 support from .NET code:**

```csharp
using System.Net.Quic;

Console.WriteLine($"QUIC supported here: {QuicListener.IsSupported}");
// Output (Windows 11 / Server 2022+, or Linux with libmsquic): QUIC supported here: True
// Output (machine without msquic):                             QUIC supported here: False
```

(`QuicListener` is marked as preview-only on some .NET versions and shows warning CA2252; that's fine for a quick check.)

The full Kestrel and `HttpClient` setup is in the next section.

### 📋 Methods Explained

| Term / API | What it does (plain words) |
|---|---|
| **QUIC** | UDP-based transport with streams, reliability and TLS 1.3 built in. |
| **0-RTT** | When resuming a known server, send the request in the very first packet. Only safe for idempotent requests (they can be replayed). |
| **Connection ID** | QUIC's connection label, so IP/port changes don't drop the connection. |
| **QPACK** | HTTP/3 header compression (HPACK adapted for out-of-order streams). |
| `Alt-Svc` header | Server tells clients "this service is also available via `h3` here". |
| `QuicListener.IsSupported` / `QuicConnection.IsSupported` | Whether the OS has the QUIC library .NET needs. |
| **msquic / libmsquic** | Microsoft's QUIC library that .NET uses (built into Windows 11 / Server 2022; a package on Linux). |

### 🔑 Key Takeaway

HTTP/3 = HTTP semantics on **QUIC over UDP**: independent streams (no TCP HOL blocking), TLS 1.3 built in (1-RTT, 0-RTT resume), connection migration and QPACK.

**Memory hook:** "HTTP/3: **every lane gets its own tunnel**, and your ticket follows you."

---

## 4. Enabling HTTP 2 and HTTP 3 in Kestrel and HttpClient

### 🧭 In a Nutshell

| Where | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| **Kestrel default** | ✅ On | ✅ On with HTTPS (`Http1AndHttp2`) | ❌ Off, opt in with `Http1AndHttp2AndHttp3` |
| **`HttpClient` default** | ✅ Asks for 1.1 | Opt in: `Version20` | Opt in: `Version30` |
| **Requirements** | None | TLS + ALPN (or `Http2`-only endpoint for h2c) | HTTPS, msquic, OS support, UDP open |

### 🎯 Why Do We Need It?

These switches let you **choose the right protocol per endpoint and per client**: HTTP/2 for gRPC and busy internal calls, HTTP/3 for public internet traffic, HTTP/1.1 as the universal fallback. Knowing the defaults stops the classic surprises: "gRPC works locally but not in Docker" (no TLS, so no HTTP/2), or "`HttpClient` is still on 1.1" (it asks for 1.1 unless told otherwise).

### 💻 Code Examples

**Simplest example: turn on HTTP/3 for all endpoints via `appsettings.json`.**

```json
{
  "Kestrel": {
    "EndpointDefaults": {
      "Protocols": "Http1AndHttp2AndHttp3"
    }
  }
}
```

**Full example: Kestrel with HTTP/1.1 + 2 + 3, and a client that uses HTTP/3.**

```csharp
using Microsoft.AspNetCore.Server.Kestrel.Core;

var builder = WebApplication.CreateBuilder(args);

builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listen =>
    {
        listen.Protocols = HttpProtocols.Http1AndHttp2AndHttp3;  // 1. all three on one port
        listen.UseHttps();                                       // 2. HTTP/2 (ALPN) and HTTP/3 need TLS
    });

    options.Limits.Http2.MaxStreamsPerConnection = 200;         // 3. optional tuning
    options.Limits.KeepAliveTimeout = TimeSpan.FromMinutes(2);
});

var app = builder.Build();
app.MapGet("/proto", (HttpRequest req) => req.Protocol);        // 4. report what was used
app.Run();
```

```csharp
using System.Net;

using var client = new HttpClient
{
    DefaultRequestVersion = HttpVersion.Version30,                     // 5. ask for HTTP/3
    DefaultVersionPolicy = HttpVersionPolicy.RequestVersionOrLower     // 6. fall back to 2 or 1.1
};

var res = await client.GetAsync("https://localhost:5001/proto");
Console.WriteLine($"Client saw HTTP/{res.Version}, server says {await res.Content.ReadAsStringAsync()}");
// Output (QUIC available):  Client saw HTTP/3.0, server says HTTP/3
// Output (UDP blocked):     Client saw HTTP/2.0, server says HTTP/2
```

Step by step:
1. `Http1AndHttp2AndHttp3` makes Kestrel listen on TCP 5001 (HTTP/1.1 and 2) **and** UDP 5001 (HTTP/3), and add `Alt-Svc`.
2. `UseHttps()` is required: HTTP/3 is always encrypted, and HTTP/2 over TLS is negotiated with ALPN.
3. Limits are optional; defaults are fine for most apps.
4. `req.Protocol` lets you confirm the version in logs or tests.
5. The client asks for HTTP/3 directly.
6. If QUIC isn't available (no msquic, UDP blocked), it falls back to HTTP/2, then HTTP/1.1.

**HTTP/2 without TLS (h2c) for internal gRPC:** the endpoint must be HTTP/2-only, and the client must say "exactly 2.0".

```csharp
// Server
builder.WebHost.ConfigureKestrel(o =>
    o.ListenLocalhost(5002, l => l.Protocols = HttpProtocols.Http2));

// Client
var req = new HttpRequestMessage(HttpMethod.Get, "http://localhost:5002/proto")
{
    Version = HttpVersion.Version20,
    VersionPolicy = HttpVersionPolicy.RequestVersionExact   // no TLS → no ALPN → must use "prior knowledge"
};
var r = await new HttpClient().SendAsync(req);
Console.WriteLine(r.Version);
// Output: 2.0
```

### 📋 Methods Explained

| API / setting | What it does (plain words) |
|---|---|
| `ConfigureKestrel(o => ...)` | Configure Kestrel's endpoints and limits in code. |
| `ListenAnyIP(port, l => ...)` / `ListenLocalhost` | Open an endpoint on a port. |
| `ListenOptions.Protocols` | Which HTTP versions this endpoint speaks (`Http1`, `Http2`, `Http1AndHttp2`, `Http3`, `Http1AndHttp2AndHttp3`). |
| `ListenOptions.UseHttps()` | Enable TLS on the endpoint. |
| `Kestrel:EndpointDefaults:Protocols` (config) | Same as `Protocols`, but for all endpoints from `appsettings.json`. |
| `HttpRequestMessage.Version` / `.VersionPolicy` | Per-request version and fallback rule. |
| `HttpClient.DefaultRequestVersion` / `.DefaultVersionPolicy` | The same, for every request of a client. |
| `HttpResponseMessage.Version` | What was actually negotiated. |

### 🏢 Where It's Used in Real Projects

**1. Behind a reverse proxy or CDN.** Often the **edge** (Azure Front Door, Cloudflare, Nginx, YARP) speaks HTTP/3 to browsers, and talks HTTP/1.1 or HTTP/2 to Kestrel inside the network. You get HTTP/3's benefits on the lossy public internet without enabling QUIC on every app server.

```text
Browser ──HTTP/3 (QUIC, UDP 443)──► CDN / gateway ──HTTP/2 or 1.1 (TCP)──► Kestrel pods
```

**2. Integration test that guards the protocol** (catches a config change that silently drops HTTP/2 for gRPC):

```csharp
var res = await client.SendAsync(new HttpRequestMessage(HttpMethod.Get, "/proto")
    { Version = HttpVersion.Version20, VersionPolicy = HttpVersionPolicy.RequestVersionExact });
Assert.Equal("HTTP/2", await res.Content.ReadAsStringAsync());
// Output: test passes when the endpoint speaks HTTP/2
```

### 🤔 Which One Should I Use?

```mermaid
flowchart TD
    A["Which HTTP version for this endpoint?"] --> B{"gRPC?"}
    B -->|"Yes"| C["HTTP/2 (required). h2c Http2-only inside the network, or TLS + Http1AndHttp2"]
    B -->|"No"| D{"Public, browser or mobile clients?"}
    D -->|"Yes"| E["Http1AndHttp2AndHttp3 (or HTTP/3 at the CDN edge), keep fallbacks on"]
    D -->|"No, internal service calls"| F{"Many parallel calls to the same host?"}
    F -->|"Yes"| G["HTTP/2 on the client (Version20)"]
    F -->|"No"| H["Default Http1AndHttp2 is fine"]
```

### 🔑 Key Takeaway

Kestrel: HTTP/1.1 + 2 on by default (HTTP/2 needs TLS), HTTP/3 is opt-in. `HttpClient`: asks for 1.1 unless you set `Version20`/`Version30`. Always keep a fallback.

**Rule of thumb:** "**Ask high, accept lower**": `Version30` + `RequestVersionOrLower`.

---

## 5. HTTP 1.1 vs HTTP 2 vs HTTP 3 Comparison

### 🧭 In a Nutshell

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Year / RFC | 1997 / RFC 9112 | 2015 / RFC 9113 | 2022 / RFC 9114 |
| Transport | TCP | TCP | ⭐ QUIC over **UDP** |
| Format | Text | ⭐ Binary frames | Binary frames |
| Requests per connection | One at a time | ⭐ Many in parallel (multiplexing) | Many in parallel |
| HTTP-level HOL blocking | ⭐ Yes | No | No |
| TCP-level HOL blocking | Yes (per connection) | ⭐ Yes (all streams) | ⭐ **No** (per stream) |
| Header compression | None | HPACK | QPACK |
| Encryption | Optional | Effectively required (browsers) | ⭐ Always (TLS 1.3 built in) |
| Handshake before first request (new connection) | TCP + TLS (2–3 round trips) | TCP + TLS (2–3 round trips) | 1 round trip (0 on resume) |
| Connection migration (Wi-Fi → 4G) | No | No | ✅ Yes |
| Typical connections per host | ~6 (browsers) | 1 | 1 |
| Needed for gRPC | No | ✅ Yes | Possible, not common yet |
| Debug with plain text tools | ✅ Easy | Needs tooling | Needs tooling |

### 🎯 Why Do We Need It?

A side-by-side view lets you answer the most common interview question ("what changed between versions?") in one breath and choose a version with reasons instead of habit. The core story: **each version removes one bottleneck of the previous one** while keeping HTTP's meaning identical.

```text
HTTP/1.1 problem: one request at a time per connection   → HTTP/2 fixes with multiplexing
HTTP/2 problem:   one lost TCP packet stalls all streams  → HTTP/3 fixes with QUIC streams
HTTP/3 cost:      UDP may be blocked, more CPU, newer     → keep HTTP/2 and 1.1 as fallback
```

### 🏢 Where It's Used in Real Projects

| Scenario | Usual choice |
|---|---|
| Public website / SPA / mobile API | HTTP/3 with HTTP/2 + 1.1 fallback (often terminated at the CDN) |
| Service-to-service REST in a cluster | HTTP/2 or HTTP/1.1 with connection pooling |
| gRPC microservices | HTTP/2 |
| Old clients, simple tools, some proxies | HTTP/1.1 |
| Webhooks to unknown third parties | HTTP/1.1 (widest support) |

### 🔑 Key Takeaway

Same HTTP, three transports: **text and one-at-a-time** (1.1) → **binary and multiplexed on TCP** (2) → **multiplexed on QUIC/UDP** (3).

**Memory hook:** "**1.1 queues, 2 multiplexes, 3 escapes TCP.**"

---

## Common Mistakes and Gotchas

### HTTP 1.1 Keep-Alive and Head-of-Line Blocking

- Creating a new `HttpClient` per call. Keep-alive only helps if the **same** client (handler) is reused.
- Thinking pipelining solves HOL blocking. Responses still return in order, and most clients and proxies don't support it.
- Sending `Connection: close` from a client "to be safe". Every request then pays the full handshake cost.

### HTTP 2 Binary Framing, Multiplexing and HPACK

- Assuming `HttpClient` uses HTTP/2 automatically. It asks for **1.1** unless you set `DefaultRequestVersion` or `request.Version`.

```csharp
// ❌ Still HTTP/1.1, even against an HTTP/2 server
var client = new HttpClient();

// ✅ Ask for HTTP/2, fall back if needed
var client2 = new HttpClient
{
    DefaultRequestVersion = HttpVersion.Version20,
    DefaultVersionPolicy = HttpVersionPolicy.RequestVersionOrLower
};
```

- Expecting HTTP/2 on a plain `http://` endpoint with the default `Http1AndHttp2`. Without TLS there's no ALPN, so Kestrel uses HTTP/1.1. For h2c, make the endpoint `Http2` only.
- Saying "HTTP/2 removed head-of-line blocking" without qualification. It removed the **HTTP-level** one; **TCP-level** HOL blocking remains.
- Relying on server push. It's deprecated and removed from major browsers.

### HTTP 3, QUIC and QPACK

- Enabling only `Http3`. Clients always discover HTTP/3 via an earlier HTTP/1.1 or HTTP/2 response (`Alt-Svc`) and need a fallback when UDP is blocked. Use `Http1AndHttp2AndHttp3`.
- Forgetting the firewall / load balancer: HTTP/3 needs **UDP** 443 open, not just TCP 443.
- Forgetting `libmsquic` on Linux containers. HTTP/3 then isn't offered, with no error.
- Allowing 0-RTT for non-idempotent requests. 0-RTT data can be **replayed** by an attacker; only safe methods like `GET` should use it.

### Enabling HTTP 2 and HTTP 3 in Kestrel and HttpClient

- Using `RequestVersionExact` with HTTP/3 on the public internet. It throws when UDP is blocked; prefer `RequestVersionOrLower`.
- Configuring protocols in code **and** in `appsettings.json` and forgetting which wins. Code that configures a specific endpoint overrides `EndpointDefaults`.
- Testing HTTP/3 with a browser on `localhost` with a dev certificate. Browsers are strict about HTTP/3 certificates and may silently stay on HTTP/2; test with `HttpClient` or `curl --http3` instead.

### HTTP 1.1 vs HTTP 2 vs HTTP 3 Comparison

- Thinking newer versions change your API code. Verbs, routes, headers and status codes are identical; only the transport changes.
- Assuming HTTP/3 is always faster. On fast, clean networks the gain is small, and QUIC can use more CPU than TCP.

---

## Try It Yourself

1. **(Easy)** Create a Minimal API with `app.MapGet("/proto", (HttpRequest r) => r.Protocol)`. Call it with `curl --http1.1 -k` and `curl --http2 -k` against the HTTPS URL. What does each print?
2. **(Medium)** Write a console app that sends 20 parallel requests to your `/proto` endpoint once with HTTP/1.1 and once with HTTP/2 (`RequestVersionExact`), and prints the distinct `response.Version` values for each run.
3. **(Medium)** Enable HTTP/3 on your Kestrel endpoint. Make a first request with HTTP/2 and print the `Alt-Svc` response header. Then make a request with `Version30` and print the version used.

### Answers

1. `curl --http1.1` prints `HTTP/1.1`; `curl --http2` prints `HTTP/2`. Kestrel's default `Http1AndHttp2` serves both on the same HTTPS port, and ALPN picks the version.

2.
```csharp
using System.Net;

using var client = new HttpClient { BaseAddress = new Uri("https://localhost:5001") };

foreach (var v in new[] { HttpVersion.Version11, HttpVersion.Version20 })
{
    var tasks = Enumerable.Range(1, 20).Select(_ => client.SendAsync(
        new HttpRequestMessage(HttpMethod.Get, "/proto")
        { Version = v, VersionPolicy = HttpVersionPolicy.RequestVersionExact }));
    var responses = await Task.WhenAll(tasks);
    Console.WriteLine($"Asked {v}: got {string.Join(",", responses.Select(r => r.Version).Distinct())}");
}
// Output:
// Asked 1.1: got 1.1   (several TCP connections opened in parallel)
// Asked 2.0: got 2.0   (one connection, 20 streams)
```

3.
```csharp
// Server: listen.Protocols = HttpProtocols.Http1AndHttp2AndHttp3; listen.UseHttps();

using var client = new HttpClient();

var first = await client.SendAsync(new HttpRequestMessage(HttpMethod.Get, "https://localhost:5001/proto")
    { Version = HttpVersion.Version20 });
Console.WriteLine($"Alt-Svc: {string.Join(", ", first.Headers.GetValues("Alt-Svc"))}");
// Output: Alt-Svc: h3=":5001"; ma=86400

var second = await client.SendAsync(new HttpRequestMessage(HttpMethod.Get, "https://localhost:5001/proto")
    { Version = HttpVersion.Version30, VersionPolicy = HttpVersionPolicy.RequestVersionOrLower });
Console.WriteLine($"Used HTTP/{second.Version}");
// Output: Used HTTP/3.0   (or 2.0 if QUIC isn't available on this machine)
```

---

## Interview Questions

### Q1. What are the main differences between HTTP/1.1, HTTP/2 and HTTP/3? ⭐

> **Answer:** HTTP/1.1 is a **text** protocol on TCP that handles **one request at a time per connection**. HTTP/2 uses **binary frames** and **multiplexes** many streams on one TCP connection with **HPACK** header compression. HTTP/3 keeps multiplexing but runs on **QUIC over UDP**, so packet loss affects only one stream, the handshake is faster (TLS 1.3 built in) and connections survive network changes. The semantics (verbs, headers, status codes) are the same in all three.

| | 1.1 | 2 | 3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC (UDP) |
| Multiplexing | No | Yes | Yes |
| Header compression | No | HPACK | QPACK |
| TCP HOL blocking | Yes | Yes | No |

---

### Q2. What is head-of-line blocking? ⭐

> **Answer:** When the first item in a queue is slow or lost, everything behind it has to wait. In **HTTP/1.1**, a slow response blocks later requests on the same connection (HTTP-level HOL). **HTTP/2** fixes that with multiplexing, but because TCP delivers bytes in order, a single lost packet still stalls **all** streams (TCP-level HOL). **HTTP/3** removes it by using QUIC, which orders each stream independently.

---

### Q3. What is multiplexing in HTTP/2? ⭐

> **Answer:** Sending many requests and responses **at the same time over one connection** by splitting them into frames tagged with a **stream ID** and interleaving the frames. Responses can finish in any order, so a slow response doesn't block fast ones, and the client needs only one connection per server.

---

### Q4. What is keep-alive (a persistent connection)?

> **Answer:** Keeping the TCP (and TLS) connection open after a response so later requests reuse it instead of repeating the handshakes. It's the default in HTTP/1.1 (`Connection: close` turns it off). In .NET, `HttpClient`'s connection pool provides it, which is why you should reuse `HttpClient` instances or use `IHttpClientFactory`.

---

### Q5. What is QUIC and why does HTTP/3 use UDP? ⭐

> **Answer:** **QUIC** is a transport protocol built on UDP that provides reliable, ordered **per-stream** delivery, congestion control and built-in **TLS 1.3**. HTTP/3 uses it because TCP can't be changed quickly (it's in OS kernels and network devices everywhere) and TCP's single ordered byte stream causes head-of-line blocking. Building on UDP let QUIC add independent streams, faster handshakes and connection migration.

---

### Q6. What are HPACK and QPACK?

> **Answer:** Header compression schemes for HTTP/2 (**HPACK**) and HTTP/3 (**QPACK**). Both use a **static table** of common headers and a **dynamic table** of recently sent headers, so repeated headers (cookies, `Authorization`) are sent as small index numbers. QPACK is changed so that streams arriving out of order don't block waiting for table updates.

---

### Q7. Why does gRPC require HTTP/2? ⭐

> **Answer:** gRPC relies on HTTP/2 features: **multiplexed streams** for many concurrent calls and long-lived bidirectional streaming on one connection, **binary framing** for efficient Protobuf messages, and **trailers** (headers sent after the body) to carry the gRPC status. HTTP/1.1 has none of these in a usable form.

---

### Q8. How do you enable HTTP/2 and HTTP/3 in Kestrel? ⭐

> **Answer:** HTTP/1.1 and HTTP/2 are on by default (`Http1AndHttp2`); HTTP/2 is negotiated via ALPN over HTTPS. For HTTP/3, set `Protocols = HttpProtocols.Http1AndHttp2AndHttp3` with HTTPS, either in `ConfigureKestrel` or `Kestrel:EndpointDefaults:Protocols` in config. HTTP/3 also needs msquic (built into Windows 11 / Server 2022, `libmsquic` on Linux) and UDP open.

```csharp
builder.WebHost.ConfigureKestrel(o => o.ListenAnyIP(5001, l =>
{
    l.Protocols = HttpProtocols.Http1AndHttp2AndHttp3;
    l.UseHttps();
}));
```

---

### Q9. How do you make `HttpClient` use HTTP/2 or HTTP/3?

> **Answer:** Set `DefaultRequestVersion` (or `HttpRequestMessage.Version`) to `HttpVersion.Version20` or `Version30`, and set `VersionPolicy`. `RequestVersionOrLower` (default) falls back if unavailable; `RequestVersionExact` fails instead (needed for h2c); `RequestVersionOrHigher` allows upgrades. Check `response.Version` to see what was actually used.

---

### Q10. How does a client discover that a server supports HTTP/3?

> **Answer:** Usually through the **`Alt-Svc`** response header on an HTTP/1.1 or HTTP/2 response, e.g. `Alt-Svc: h3=":443"; ma=86400`. The client then tries QUIC on that UDP port for later requests. A DNS **HTTPS record** can also advertise it before the first connection.

---

### Q11. Is HTTP/2 possible without TLS?

> **Answer:** Yes, it's called **h2c** (HTTP/2 cleartext), but **browsers don't support it**. In .NET it needs an `Http2`-only Kestrel endpoint and a client using `RequestVersionExact` ("prior knowledge"), because without TLS there is no ALPN to negotiate the version. It's typically used for internal gRPC traffic.

---

### Q12. What is connection migration in HTTP/3?

> **Answer:** QUIC identifies a connection by a **connection ID** rather than by the client's IP address and port. When a phone switches from Wi-Fi to mobile data, its IP changes but the connection ID stays, so the connection continues without a new handshake. TCP connections would break and have to be re-established.

---

### Q13. Is HTTP/3 always faster than HTTP/2?

> **Answer:** No. Its biggest wins are on **high-latency or lossy networks** (mobile, long distance) and for **new connections** (fewer handshake round trips). On fast, clean networks inside a data centre the difference is small, QUIC can cost more CPU, and UDP may be blocked. That's why HTTP/3 is usually enabled at the edge with HTTP/2 and HTTP/1.1 kept as fallbacks.

---

Prev: [HTTP Headers and the Request-Response Lifecycle](05-HTTP-Headers-and-Request-Response-Lifecycle.md) · Next: [REST vs SOAP vs gRPC vs GraphQL](07-REST-vs-SOAP-vs-gRPC-vs-GraphQL.md)

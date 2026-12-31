# mcpd: a shard for building MCP servers

**Status:** draft for discussion. Nothing is built. Everything below is a proposal to argue with.

## Summary

`mcpd` lets a Crystal developer publish functionality as an MCP server: write the tools,
resources and prompts, register them, and get a single static binary that speaks Streamable HTTP.

The analogy is a restaurant. The author is the chef and writes the dishes. `mcpd` runs the front of
house: it seats guests (HTTP), checks their reservations (authentication), speaks both of the
languages guests arrive with (the two protocol eras), and carries plates back and forth. The chef
never learns which language a guest spoke.

```mermaid
flowchart LR
    A["App author<br/>tools, resources, prompts"] --> B["mcpd<br/>protocol, HTTP, auth"]
    B --> C["One static binary"]
    C --> D["Container, VM or bare host"]
    style B stroke:#2a9d4f,stroke-width:3px
```

## Goals and non-goals

| Goal | Notes |
|---|---|
| Streamable HTTP only | stdio is out of scope, but the dispatcher stays free of HTTP so it could be added |
| Both protocol eras | Handshake (2024-11-05 to 2025-11-25), because today's clients speak it. Stateless (2026-07-28), because it is the future and the easier one to scale |
| Optional authentication | None, a static token, or a callback. OAuth 2.1 resource-server support later |
| One typed abstraction per capability | Tool, Resource, ResourceTemplate, Prompt |
| Deploys as one file | Static binary, environment-variable configuration, graceful shutdown, health endpoint |
| Macros as sugar | The macro layer must only generate code a person could have written by hand |

| Non-goal | Why |
|---|---|
| Acting as an OAuth authorization server | A server only validates tokens. Keycloak, Auth0 and friends issue them |
| A web framework | The shard serves one MCP endpoint, a health check and optional metadata |
| Proxying or gateways | Settled earlier: no gateway, so no shared core with `mcpc` is needed yet |
| Sampling, roots | Deprecated; revisit when asked for |
| A durable job queue or worker pool | Retries, scheduling and durability are a different product. The app owns them; see D6 |

## What the author writes

Two layers, and the second is optional. The first is plain Crystal that anyone can read and debug.
The second is macros that generate the first.

### Layer 1: explicit classes

```crystal
require "mcpd"

struct AddArguments
  include JSON::Serializable
  include MCPD::Schema

  @[MCPD::Describe("First addend")]
  getter a : Float64
  @[MCPD::Describe("Second addend")]
  getter b : Float64
end

class Add < MCPD::TypedTool(AddArguments)
  def name = "add"
  def description = "Adds two numbers"

  def call(arguments : AddArguments, context : MCPD::Context) : MCPD::ToolResult
    MCPD::ToolResult.text((arguments.a + arguments.b).to_s)
  end
end

server = MCPD::Server.new("calculator", "1.0.0")
server.add Add.new
server.listen
```

`TypedTool(T)` decodes the arguments, reports `T`'s JSON Schema as the tool's `inputSchema`, and
turns a bad argument into the right error. `MCPD::Schema` is the one unavoidable macro: it reads
the struct's instance variables and builds the schema. A tool that wants raw JSON subclasses
`MCPD::Tool` and works with `JSON::Any`. Constraint annotations such as `@[MCPD::Range(min: 1, max: 100)]`
go into the schema and are checked after decoding; see D4.

### Layer 2: annotated methods (nice to have)

```crystal
class Calculator
  include MCPD::Capabilities

  @[MCPD::Tool(description: "Adds two numbers")]
  def add(a : Float64, b : Float64) : Float64
    a + b
  end

  @[MCPD::Resource(uri: "calc://history", mime_type: "text/plain")]
  def history : String
    @log.join('\n')
  end
end

MCPD.serve Calculator.new, name: "calculator", version: "1.0.0"
```

A macro walks the class's methods and, for each annotated one, generates the arguments struct, the
`TypedTool` subclass and the registration. A parameter typed `MCPD::Context` is passed through and
left out of the schema. A return of `String` becomes text content, an object becomes
`structuredContent` plus a text rendering, and `MCPD::ToolResult` is used as it stands.

This is the part to treat with suspicion. Compile errors from generated code can be baffling, so the
macro must check its inputs and fail with a sentence, not a stack of generated names. If it turns
out heavy, Layer 1 is still a complete product.

### The other capabilities

| Class | Author supplies | Registered as |
|---|---|---|
| `MCPD::Tool`, `TypedTool(T)` | name, description, arguments, `call` | `server.add tool` |
| `MCPD::Resource` | uri, name, mime type, `read` | `server.add resource` |
| `MCPD::ResourceTemplate` | uri template, `read(uri, variables)` | `server.add template` |
| `MCPD::Prompt` | name, arguments, `render` | `server.add prompt` |

Each one is a small abstract class. A block form exists for one-liners:
`server.tool("echo", "Echoes text") { |args, ctx| ... }`.

### What a handler receives: `Context`

| Method | Does |
|---|---|
| `log(level, data)` | Sends a log message to the client |
| `progress(done, total)` | Sends progress, if the client asked for it |
| `cancelled?` | True once the client has given up on this call |
| `on_cancel { ... }` | Runs the block when the call is cancelled, so an outbound request or query can be abandoned |
| `elicit(key, message, schema)` | Asks the user for input; see D1 |
| `principal` | Who authenticated, or nil |
| `client_info`, `client_supports?(:elicitation)` | What the client said about itself |

Errors map to the protocol in one place:

| Author raises | Client sees |
|---|---|
| `MCPD::ToolError("no such city")` | A result with `isError: true`, so the model can read it and retry |
| `MCPD::InvalidParams` | JSON-RPC error -32602 |
| `MCPD::NotFound` (resources) | JSON-RPC error -32002 |
| Anything else | -32603 with a generic message. The exception is logged on the server and never sent |

Whether a bad argument should be a tool result or -32602 may differ between revisions. I have not
checked. Read the spec text for each revision before implementing, and let the era strategy choose.

## Architecture

The same discipline as `mcpc`: each layer knows nothing about the ones above it, and era
differences live in one layer.

```mermaid
flowchart TD
    APP[App's capabilities]
    REG["Registry<br/>tools, resources, prompts"]
    DIS["Dispatcher<br/>method name to handler"]
    ERA["Era strategy<br/>Handshake or Stateless"]
    HTTP["HTTP handler<br/>POST, GET, DELETE on /mcp"]
    GUARD["Guards<br/>Origin, Host, authentication"]
    NET[HTTP::Server]
    APP --> REG --> DIS --> ERA --> HTTP --> GUARD --> NET
    style ERA stroke:#2a9d4f,stroke-width:3px
```

| Layer | Owns |
|---|---|
| Capabilities and registry | The author's objects, name lookup, list-changed notifications |
| Dispatcher | `tools/list`, `tools/call`, `resources/read` and so on, as methods on the registry. Knows nothing of HTTP |
| Era strategy | Reading `_meta` or the session, `server/discover` or `initialize`, how input is requested |
| HTTP handler | Parsing the POST, choosing JSON or SSE for the reply, sessions, status codes |
| Guards | `Origin` and `Host` checks, then the `Authenticator` |

### How one POST travels

```mermaid
flowchart TD
    A[POST /mcp] --> B{{Origin and Host allowed?}}
    B -- no --> X1[403]
    B -- yes --> C{{Authenticator accepts?}}
    C -- no --> X2["401 with WWW-Authenticate"]
    C -- yes --> D{{Body is valid JSON-RPC?}}
    D -- no --> X3["400, error -32700 or -32600"]
    D -- yes --> E{{Which era?}}
    E -- "_meta has protocolVersion" --> S[Stateless strategy]
    E -- "initialize, or a session header" --> H[Handshake strategy]
    S --> V{{Header and _meta versions agree?}}
    V -- no --> X4["400, error -32020"]
    V -- yes --> R[Dispatch]
    H --> R
    R --> O[JSON reply, or SSE if the handler streamed]
    style X1 stroke:#c0392b,stroke-width:3px
    style X2 stroke:#c0392b,stroke-width:3px
    style X3 stroke:#c0392b,stroke-width:3px
    style X4 stroke:#c0392b,stroke-width:3px
```

### What each era needs from a server

| Concern | Handshake | Stateless |
|---|---|---|
| Opening | Answer `initialize`, issue `Mcp-Session-Id`, accept `notifications/initialized` | Answer `server/discover`; nothing else |
| State | A session table | None. Any replica can answer anything |
| Request validation | Session id, protocol-version header | `_meta` keys, header and `_meta` agree, `Mcp-Method` matches the body |
| Asking the user | Send `elicitation/create` on the open stream and wait | Return `input_required`, and the client retries |
| Server push | A GET stream | The client opens `subscriptions/listen` |
| Ending | `DELETE` | Nothing |

The stateless era is the cheaper one to serve. The handshake era is where the effort goes, because
sessions and server-to-client requests tie a conversation to one process.

### JSON or SSE: decided late

A reply may be plain JSON or a stream of events, and the content type must be chosen before the
first byte. Most calls never stream. The handler therefore writes into a sink that holds the
reply back until it knows.

```mermaid
sequenceDiagram
    participant H as Handler fiber
    participant K as ResponseSink
    participant C as Client
    H->>K: progress(1, 3)
    Note over K: first event arrives: commit to SSE
    K->>C: 200 text/event-stream
    K->>C: event: progress
    H->>K: result
    K->>C: event: result, then close
```

If the handler finishes without emitting anything, the sink sends `200 application/json` instead. A
client that disconnects makes the next write raise, which sets `context.cancelled?`.

## The HTTP decision: stdlib or Kemal?

**Recommendation: build on the standard library's `HTTP::Server` and `HTTP::Handler`, and ship the
MCP endpoint as an `HTTP::Handler` that can also be mounted inside Kemal, or anything else built on
handlers.**

This is a different question from the one the shard answers for its users. A shard author chooses
what the shard depends on; an app author who loves Kemal can still use `mcpd`.

| | Standard library | Kemal 1.15 |
|---|---|---|
| Routing need | One endpoint with three verbs, plus health and metadata | A router built for many routes; mostly unused here |
| Dependencies | None | `radix`, `exception_page` |
| Who owns the process | The caller | `Kemal.run` traps signals and sits on global `Kemal.config` |
| SSE | `response.flush` and a fiber. `mcpc`'s own test server already does exactly this | Same underneath, reached through its context |
| Mounting inside another app | A handler is the unit of reuse | Possible: `Kemal.config.add_handler` exists. The reverse, Kemal inside mcpd, would force Kemal on everyone |
| Binary and compile time | Smaller, faster | Larger, slower |
| Familiarity | Everyone who knows Crystal | Most Crystal web developers |

Reasons, in order of weight:

1. **A library should not own the process.** The deployment story needs graceful shutdown, a
   health check and configuration from the environment. Those are easier when `mcpd` controls the
   server it starts and a user who wants control can mount the handler themselves.
2. **The need is tiny.** Three verbs on one path is not routing. Adding a router for it would be
   like hiring a conductor for one violinist.
3. **Streaming needs direct control** of flushing and of noticing a dead connection. Both are plain
   stdlib operations.
4. **Dependencies are paid for by every user.** `mcpc` has none and `mcpd` can say the same.

What Kemal would give that we must write: a logging handler and an error handler. Each is a few
lines. If a future need grows into real routing (an admin UI, say), the handler design means we
can add Kemal as an optional integration without touching the core.

Two things to verify with a spike before committing, because this container has no Crystal
compiler: how the stdlib server notices a client that disconnects mid-stream, and how long a drain
on shutdown can safely wait.

## Authentication

An `Authenticator` is called with the request and returns a `Principal` or a refusal.

```crystal
abstract class MCPD::Authenticator
  abstract def authenticate(request : HTTP::Request) : Principal | Rejection
end
```

| Built in | Use |
|---|---|
| `Authenticator::None` | The default, and only on a loopback address |
| `Authenticator::StaticTokens` | One or more bearer tokens, compared in constant time. Reads from the environment |
| `Authenticator::Callback` | A block, for anything custom |
| JWT verification | Later, in an optional file or a companion shard. It needs signature code and key fetching |

Rules the shard enforces:

1. **Safe defaults.** The default bind address is `127.0.0.1`. Listening on `0.0.0.0` with no
   authenticator is refused unless the author says `insecure: true` out loud.
2. **`Origin` validation** on every request, to stop DNS-rebinding attacks. The specification
   requires it of servers, and `Host` checking is a cheap addition against the same attack. The
   allow-list is configurable.
3. **A rejection becomes a 401** with `WWW-Authenticate: Bearer`, and later a link to the
   protected-resource metadata document at `/.well-known/oauth-protected-resource`, which tells
   clients which authorization server to use.
4. **Authentication runs before anything is parsed.** Unauthenticated callers cannot reach the
   dispatcher or learn what tools exist.
5. **The `Principal` reaches handlers** through `context.principal`. Per-tool scopes are a later
   addition (`scopes: ["files:write"]` giving a 403), and the type should leave room for them.

The proposal stops short of OAuth 2.1 itself in the first release. The server's part, validating a
token, is small. The risky part is correct key handling, which deserves its own milestone.

## Deployment: one binary

Crystal compiles to a native executable. Linking it statically against musl on Alpine yields a file
with no runtime dependencies, which runs in a `scratch` image.

```dockerfile
FROM crystallang/crystal:latest-alpine AS build
WORKDIR /src
COPY . .
RUN shards build --release --static --no-debug

FROM scratch
COPY --from=build /src/bin/calculator /calculator
EXPOSE 8080
ENTRYPOINT ["/calculator"]
```

What `mcpd` provides so that this works:

| Need | Design |
|---|---|
| Configuration | `MCPD::Config.from_env`: `MCPD_HOST`, `MCPD_PORT`, `MCPD_AUTH_TOKENS`, `MCPD_ALLOWED_ORIGINS`, `MCPD_LOG_LEVEL`. Code can override any of it |
| Container binding | The default stays on loopback. The container's `MCPD_HOST=0.0.0.0` is explicit, and so is the authenticator |
| Health | `GET /healthz` returns 200 once the listener is up. It bypasses authentication and never touches capabilities |
| Shutdown | On `SIGTERM`: stop accepting, let in-flight calls finish up to a timeout, end open streams with a final event, exit |
| Limits | `request_timeout`, `max_concurrent_calls` (global and per tool, to protect a database), and an SSE keepalive so that proxies do not drop idle streams. See D6 |
| Logs | The standard `Log`, to stdout, one line each. A JSON formatter is an option |
| TLS | Terminate at the proxy or ingress. The stdlib can serve TLS, but a static OpenSSL is awkward, so verify before promising it |
| Scaling | Stateless era: add replicas freely. Handshake era: sessions live in memory, so use one replica or sticky routing. `SessionStore` is an interface so that a shared store can come later |

The README for the shard should carry the Dockerfile above, and a CI job should build it on
Alpine so that it cannot rot.

CPU-heavy tools block every fiber on the thread, and so does a C library that blocks, such as
SQLite. Drivers that use Crystal's own sockets cooperate with fibers. The documentation should say
so plainly, and should say what to do (run the work in a separate process or thread context). This
is a Crystal fact of life, not a flaw of the shard.

## Testing

Three levels, each cheap to write:

| Level | How |
|---|---|
| In-process | `MCPD::Testing::Session` calls the handler directly with no socket: `session.call_tool("add", {"a" => 1, "b" => 2})`. Authors use it in their own specs, and the shard uses it for most of its own |
| Over a socket | The shard's specs start a real server and drive it with `mcpc`, as a **development** dependency. Both eras are exercised, one with each `Era` |
| Conformance | The official suite, once the server is complete, as with `mcpc` |

The same handler is run under both eras in a spec, which is how decision D1
stays honest.

## Decisions

**D1. `context.elicit` follows the stricter era's contract.** `elicit(key, ...)` may run the handler
more than once. The author asks before any side effect and uses stable keys. The handshake era
pauses the handler and the stateless era replays it. Every example handler is run under both eras
in a spec, and a small `context.request_state` helper carries values between rounds, mirroring
`requestState`.

| Rejected | Why |
|---|---|
| Always replay | Handshake-era clients do not understand `input_required` |
| Pause in the handshake era, raise in the stateless era | The same tool would behave differently per era, which is the leak this shard exists to avoid |

**D2. Handshake-era sessions sit behind a `SessionStore` interface from the start.** The default
is in memory, which suits one replica. The interface costs about ten lines, and a shared store
(Redis, say) can be a later shard.

**D3. The dispatcher and the capabilities stay free of HTTP types.** Nothing under `dispatcher/`
or `capabilities/` mentions `HTTP::Request`, `HTTP::Headers` or a status code. The HTTP layer turns
headers into plain values first: the `Authorization` header becomes `context.principal`, and the
session id becomes a session object.

```crystal
def dispatch(message : JSONRPC::Request, context : Context) : JSONRPC::Response?
```

This keeps stdio possible later, even though it is a non-goal, and lets `MCPD::Testing::Session`
call the dispatcher without a socket. Review rule: no `HTTP::` inside those two directories.

**D4. Constraints are annotations that feed both the schema and a check.** The macro behind
`MCPD::Schema` already walks the struct, so the same annotations emit schema keywords and generate
a validation method that `TypedTool` runs after decoding.

```crystal
struct SearchArguments
  include JSON::Serializable
  include MCPD::Schema

  getter query : String

  @[MCPD::Range(min: 1, max: 100)]
  getter limit : Int32 = 10

  @[MCPD::OneOf("name", "date")]
  getter sort : String = "name"
end
```

| Setting | Behaviour |
|---|---|
| `Validation::Enforce` (default) | Constraints are advertised and checked. A violation is reported as an error in the form the era requires |
| `Validation::DecodeOnly` | Constraints are advertised but not checked, for tools that write their own error messages |

```crystal
server.argument_validation = MCPD::Validation::DecodeOnly
```

The first constraints are `Range`, `OneOf`, `Length` and `Pattern`, and more are added on request.
Unknown properties are ignored, as `JSON::Serializable` does, and the schema does not say
`additionalProperties: false`, so the two agree. Untyped tools, which write their own schema, get
no automatic check; they may override `validate(arguments)`. A general JSON Schema validator can
be an optional extra later. A per-tool override of the setting is easy to add if someone needs it.

| Rejected | Why |
|---|---|
| Decode only | The schema would promise limits the server does not enforce, and every tool author would re-check by hand |
| A general JSON Schema validator now | A dependency, or about 150 hand-written lines, for constraints that annotations cover |

**D5. Name and floor.** The module is `MCPD` and the shard is `mcpd`, in a repository called
`mcpd.cr`. The name has not been searched, so search the shards registry before implementation
starts. The Crystal floor is 1.20, matching `mcpc`.

**D6. Slow work: hold the request open, or use the protocol's tasks. mcpd tracks jobs but does
not queue them.** A tool that calls a database or an image service is ordinary handler code, and
fibers keep other requests moving while it waits. What changes is how long the caller waits.

```mermaid
flowchart TD
    A[A tool has to wait on something slow] --> B{{Does it finish within about 30 seconds?}}
    B -- yes --> P1["Hold the request open<br/>progress, cancellation, timeout, keepalive"]
    B -- no --> C{{Must the result survive a restart or a second replica?}}
    C -- yes --> P3["The app owns a durable queue<br/>the tool returns a job handle<br/>a status tool or resource link reads it"]
    C -- no --> D{{Do the clients support the tasks extension?}}
    D -- yes --> P2["mcpd tasks<br/>JobStore, background fiber,<br/>the protocol's own status and cancel"]
    D -- no --> P3
    style P1 stroke:#2a9d4f,stroke-width:3px
    style P2 stroke:#2a9d4f,stroke-width:3px
    style P3 stroke:#2c6fbb,stroke-width:3px
```

| Pattern | Owner | When |
|---|---|---|
| Hold the request open | mcpd | Seconds. Uses progress, cancellation and the controls below |
| Tasks (`io.modelcontextprotocol/tasks`) | mcpd implements the protocol side | Minutes, with clients that support the extension. **Deferred** until the spec text is read and client support is known |
| Job handle plus a status tool or resource link | The app | Any duration, and the only pattern that works with every client today |

Added now, as part of the streaming milestone:

| Control | Does |
|---|---|
| `request_timeout` | Ends a call that runs too long, and sets `cancelled?` |
| `max_concurrent_calls` | A limit for the whole server and an optional one per tool, so a burst cannot swamp a database |
| SSE keepalive | A periodic comment on open streams, since proxies often close idle ones at around 60 seconds |
| `context.on_cancel` | Lets a handler close its outbound call when the client gives up |

When tasks are built they follow the pattern of D2: a `JobStore` interface with an in-memory
default, because on the stateless era a status poll can land on any replica. The store records the
principal that started each job and returns it to that principal only. `SIGTERM` needs a policy for
jobs still running, and with the in-memory store they are lost on restart, which the documentation
must say.

| Rejected | Why |
|---|---|
| mcpd as a job queue | Durability, retries and worker pools are a different product, and a poor one is worse than none |
| Inventing a job API as ordinary tools | The protocol already defines tasks, so clients that support them would get nothing from a private convention |

## Still to check

| Item | How |
|---|---|
| Whether a bad argument should be a tool result or error -32602, per revision | Read the spec text for each revision before the validation code is written |
| How the stdlib server notices a client that disconnects mid-stream, and how long shutdown can wait to drain | A spike with the Crystal compiler |
| Whether a static OpenSSL build is workable, if TLS in the binary is ever wanted | A spike; until then TLS ends at the proxy |
| What the tasks extension requires of a server, and which clients support it | Read the spec text and survey clients before milestone 8 |
| Whether `-Dpreview_mt` and execution contexts matter | Wait until someone has CPU-heavy tools |

## Relationship to `mcpc`

Separate repository, no runtime dependency, `mcpc` as a development dependency for specs. The
protocol vocabulary (messages, error codes, content types, `Tool`, `Resource`, `Prompt`) will be
copied at first, into one directory so that it can later be extracted into a shared core by moving
files. The extraction would be a breaking rename for `mcpc`, so it should wait until the copy
shows what the server really needed to change.

The `mcpc` types are shaped for reading: getters only and unknown fields dropped. `mcpd` needs to
construct and serialize them, so the copies will diverge on day one. That is the evidence for
delaying extraction.

## Milestones

Each ends with something that runs and passes specs.

| # | Delivers | Proves |
|---|---|---|
| 1 | Handshake-era server over JSON replies: `initialize`, tools, resources, templates, prompts, static-token auth, `Origin` checks, `/healthz`, graceful shutdown, the Dockerfile | Basic shape, and the binary story |
| 2 | Stateless era: `server/discover`, `_meta` and header validation, one handler under both eras | The two-era abstraction |
| 3 | SSE replies: the sink, progress, logging, cancellation, and the D6 controls (`request_timeout`, `max_concurrent_calls`, keepalive, `on_cancel`) | Streaming, disconnect handling and slow calls |
| 4 | Elicitation in both eras | D1 holds in code |
| 5 | List-changed notifications, the GET stream, `subscriptions/listen` | Server push |
| 6 | Layer 2 macros | The sugar is worth its weight |
| 7 | OAuth protected-resource metadata, JWT verification | Production authentication |
| 8 | Tasks: `JobStore`, background runner, the protocol's status and cancel calls. Only after the spec is read | Long-running work without a private job API |

I would build 1 and 2 before anything else, in that order: milestone 1 gives you a server real
clients can use, and milestone 2 tests whether the abstraction really hides the eras.

## Risks

| Risk | Mitigation |
|---|---|
| Macros produce unreadable errors | Layer 1 stands alone, and the macro validates its inputs with clear messages |
| The handshake era's server-to-client requests are fiddly | Milestone 4 comes after streaming works, and `mcpc` is the test client |
| The specification keeps moving | Reuse the weekly spec-watch workflow from `mcpc` |
| An in-memory session store loses sessions on restart | Document it. Clients are told with a 404 and re-initialize |
| A slow tool exhausts the database or the server | `max_concurrent_calls`, `request_timeout` and cancellation propagation, all from milestone 3 |
| Jobs in an in-memory store are lost on restart or invisible to another replica | Say so in the documentation, point durable work at the handle pattern, and keep `JobStore` an interface |
| Authentication done badly is worse than none | Narrow built-ins, safe defaults, and OAuth only after the basics are tested |

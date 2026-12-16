# MCP Summit Labs architecture

## Objectives

Locate the host, client, server, transport, schema, and handler in a real tool
call. Distinguish what the protocol supports from what this repository implements.

## Prerequisites

Read [Lab 1](../lab-01-mcp-fundamentals.md). Be comfortable reading JSON requests
and asynchronous TypeScript functions.

## Architecture

The host coordinates user interaction and client connections. A client handles
protocol exchanges with a server. The server provides capabilities through
those exchanges. These roles follow the
[MCP architecture specification](https://modelcontextprotocol.io/specification/2025-11-25/architecture).

| Entry point | Protocol path | Tool catalog |
| --- | --- | --- |
| [Stdio](../../src/index.ts) | Client-launched child process with tested `2025-11-25` initialization. MCP messages use stdout and diagnostics use stderr. | `add_numbers`, `server_health`, `system_info`, `memory_usage`, `disk_usage`, `write_lab_note`. The note tool is advertised even when writes are disabled, which is the default. |
| [Streamable HTTP](../../src/http.ts) | Independent listener at `http://127.0.0.1:3100/mcp` by default. Stateless POST exchanges pin `2026-07-28`. | `system_info`, `memory_usage`, `disk_usage`. |

The controller and agent allow only the three monitoring tools on either
transport. The protocols below show the paths exercised by the repository's
clients and tests.

```mermaid
sequenceDiagram
    participant H as Host or test harness
    participant C as MCP client
    participant S as Server SDK
    participant T as Tool handler
    H->>C: Launch/connect
    C->>S: initialize
    S-->>C: Server identity and capabilities
    C->>S: notifications/initialized
    C->>S: tools/list
    S-->>C: Tool names and schemas
    C->>S: tools/call with name and arguments
    S->>S: Validate input
    S->>T: Invoke valid call
    T-->>S: Result or safe tool error
    S-->>C: JSON-RPC result
```

The sequence reflects the `2025-11-25` stdio clients. Lab 4C's stateless
`2026-07-28` HTTP path uses SDK `server/discover` and per-request protocol
metadata instead of this initialization session:

```mermaid
sequenceDiagram
    participant C as HTTP MCP client
    participant N as Loopback Node listener
    participant H as SDK handler factory
    C->>N: POST /mcp with discovery and protocol metadata
    N->>N: Validate address, Host, Origin, and limits
    N->>H: Adapt request with toNodeHandler
    H-->>C: SDK discovery response
    C->>N: Independent POST tool call
    N->>H: Fresh server exchange
    H-->>C: Validated tool result
```

The HTTP endpoint rejects legacy requests and handles each POST independently.
The listener survives client closure, while the stdio client owns its child
process.

Invalid monitoring arguments are rejected before collection. A collector
failure returns a tool result with `isError: true` and a safe message. Protocol
errors use a JSON-RPC `error` envelope.

## Implementation

| Component | Responsibility |
| --- | --- |
| [Monitoring registration](../../src/monitoring-tools.ts) and [collectors](../../src/monitoring.ts) | Both servers share the schemas, structured results, and OS reads. Metric definitions and examples live in [Lab 2](../lab-02-devops-monitoring.md). |
| [Note registration](../../src/note-tools.ts) and [note service](../../src/lab-notes.ts) | Stdio-only capability gated by an explicit startup flag on supported local Linux filesystems. [Lab 3](../lab-03-mcp-security.md) covers storage, audit, and failure handling. |
| [HTTP server](../../src/http-server.ts) and [policy](../../src/http-policy.ts) | SDK `createMcpHandler` with Node `toNodeHandler`, a fresh server instance per exchange, and local request guards and limits. |
| [Controller](../../src/controller/runner.ts) and [evaluator](../../src/controller/evaluator.ts) | Discover and call the required tools, validate structured evidence, and compute readiness and exit codes. |
| [Agent runner](../../src/agent/runner.ts) and [Gemini adapter](../../src/agent/gemini.ts) | Bound model-selected calls, enforce the allowlist, and project validated results for the model. The runner uses the same deterministic evaluator as the controller. |

The contract has several layers:

| Layer | Repository example |
| --- | --- |
| Request envelope | `jsonrpc`, `id`, `method`, and `params` in the stdio test. |
| Input contract | `a` and `b` must be numbers; monitoring tools require no arguments. |
| Handler result type | `Promise<CallToolResult>` in Lab 1 and monitoring handlers. |
| Runtime output contract | Lab 2 output schemas for `structuredContent`. |
| Presentation | Text content for readers; JSON text for health; readable monitoring summaries. |

Stdio uses newline-delimited messages through process streams; diagnostics use
stderr. The protocol describes that separation in the
[transport specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#stdio).

[OperationsSession](../../src/controller/model.ts) separates connection mechanics
from controller and agent logic so both clients can use stdio or HTTP. The model
can propose tool calls and explanations. Local policy validates the calls, and
the evaluator owns the readiness decision.

## Commands

Use the [learning guide's command reference](../README.md#commands) for local
workflows and the [Lab 4C walkthrough](../lab-04c-streamable-http.md#commands)
for the HTTP listener and its clients.

## Verification

[test/mcp.test.mjs](../../test/mcp.test.mjs) implements a sequential stdio client
with correlated request IDs. [test/monitoring.test.mjs](../../test/monitoring.test.mjs)
uses linked SDK in-memory transports and the same initialization/discovery/call
pattern. Lab 4 uses the official client SDK package for real stdio and HTTP
connections. Controller tests cover discovery and output validation; agent tests
use deterministic models/API stubs; [HTTP tests](../../test/http.test.mjs) check
modern stateless exchanges and readiness equivalence with isolated fixtures.

These tests exercise protocol behavior without an LLM. Their recorded results,
including the sandbox failure and local success, are in the
[learning guide](../README.md#verification).

## Troubleshooting

An empty terminal after startup can mean the server is waiting for input, not
that a tool failed. A malformed stdout line can break framing. A missing tool in
discovery can indicate the wrong executable or stale build. See
[stdio troubleshooting](../troubleshooting.md#stdio-startup-and-discovery).

## Security

The host's user permissions and the server process's OS permissions are separate
from schema validation. JSON structure does not authorize an operation, and a
read-only annotation is descriptive metadata. Read
[security fundamentals](security-fundamentals.md) for the actual boundaries.

## DevOps relevance

Separating transport, protocol contracts, and collection makes failures easier
to locate: launching a process, negotiating a session, discovering a tool, and
obtaining a valid measurement are different checks.

## Limitations

Both server entry points currently expose MCP tools. Resource and prompt APIs
are pending in [Milestone 5](../roadmap.md#current-milestone). The HTTP trust
boundary is the local machine. Host and Origin checks filter requests from
local clients. The endpoint has no client authentication. Readiness reports
are advisory operational evidence. Deployment execution and production
orchestration are outside the current application.

## Lessons learned

Treat tool discovery as an API contract and process streams as part of the
interface. A successful call can be tested with a deterministic client; a full
AI application is not required to verify a server.

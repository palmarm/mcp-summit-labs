# MCP Summit Labs

MCP Summit Labs began as preparation for MCP Dev Summit Nairobi. It has grown
into a personal AI agent engineering lab for research, hands-on experiments,
skill development, and reproducible verification. Its focus spans MCP, AI
agents, software and backend development, security, DevOps, and related
emerging technologies.

## What works today

- **Local MCP server.** The `first-mcp-server` stdio entry point offers six tools,
  including three read-only monitoring tools and an audited note writer with
  writes disabled by default.
- **Local Streamable HTTP.** A separate stateless loopback endpoint exposes the
  three monitoring tools for trusted local clients.
- **Operations controller and agent.** The controller evaluates validated
  monitoring data deterministically. The agent uses Gemini or an offline mock
  to select allowlisted tools. The same evaluator determines readiness and exit
  codes on either transport.

See the [architecture](docs/concepts/mcp-architecture.md) for the current
component and transport map, [security fundamentals](docs/concepts/security-fundamentals.md)
for trust boundaries, and the [roadmap](docs/roadmap.md) for milestone status.

## Quick start

Use Node.js 24 and npm from the repository root.

```sh
npm ci
npm run build
npm run agent -- --mock all --simulate healthy "Check deployment readiness"
```

This example uses deterministic model and monitoring fixtures and needs no
Gemini credentials. To connect a local MCP client, configure it to launch
`node /absolute/path/to/first-mcp-server/dist/index.js` over stdio. Choose its
working directory deliberately because the disk tool reports on the filesystem
containing that directory.

## Learn and verify

The [learning guide](docs/README.md) indexes all six lab guides and owns the
[development commands](docs/README.md#commands) and
[recorded verification](docs/README.md#verification). Start with
[Lab 1](docs/lab-01-mcp-fundamentals.md) for MCP fundamentals or
[Lab 4C](docs/lab-04c-streamable-http.md) for the local HTTP workflow.

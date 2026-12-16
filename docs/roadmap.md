# MCP Summit Labs roadmap

The [project README](../README.md) describes the lab's scope. The
[architecture guide](concepts/mcp-architecture.md) describes today's
implementation. Proposed milestones and research topics are candidates for
review and carry no delivery commitment.

## Completed summit labs

| Lab | Implemented outcome |
| --- | --- |
| [1. MCP fundamentals](lab-01-mcp-fundamentals.md) | Local stdio server with calculator and process-health tools. |
| [2. DevOps monitoring](lab-02-devops-monitoring.md) | Read-only system identity, memory, and disk tools with structured results. |
| [3. MCP security](lab-03-mcp-security.md) | Default-off note writing with input limits, restricted local storage, and auditing. |
| [4A. MCP operations controller](lab-04a-mcp-operations-controller.md) | Validated monitoring, deterministic readiness and exit codes, and offline simulations. |
| [4B. AI agent orchestration](lab-04b-ai-agent-orchestration.md) | Bounded Gemini tool selection, sanitized results, and offline mock workflows. |
| [4C. Streamable HTTP](lab-04c-streamable-http.md) | Independent, stateless loopback endpoint for the read-only monitoring tools. |

Each guide includes stage-specific evidence. The
[shared verification record](README.md#verification) captures the recorded test
runs, manual outcomes, and their limitations.

## Current milestone

**Milestone 5 — MCP Resources and Prompts. Architecture reviewed,
implementation pending.** The proposed design adds a read-only
`system://health/summary` resource and a validated
`deployment-readiness-review` prompt over stdio and local Streamable HTTP.
The existing controller remains the authority for readiness. Review decisions
include whether to expose live utilization, how to handle unavailable readings,
and which prompt arguments to require.

## Proposed engineering milestones

- **Observability and reliability.** Explore secret-safe diagnostics, request
  timing, failure classification, and repeatable lifecycle tests.
- **Authorization.** Define a threat model and evaluate client identity and
  capability access before expanding the local trust boundary.
- **Asynchronous MCP tasks.** Evaluate protocol and SDK compatibility,
  cancellation, timeouts, and task lifecycle behavior.
- **Containerization and CI/CD.** Explore reproducible builds, automated checks,
  and deployment verification. Check how container boundaries affect monitoring.

## Independent candidate research

- A2A interoperability and how agent-to-agent exchanges fit alongside MCP.
- Multi-agent collaboration, including bounded delegation and failure handling.
- Agent framework comparisons using a common task and test fixtures.
- Agent security and evaluation, including prompt injection defenses and
  measurement of task quality.
- Optional blockchain and cryptography infrastructure experiments.

When an experiment produces useful evidence, record the question, references and
versions, hypothesis and scope, design, tests and observations, security and
operational implications, findings, limitations, and possible follow-up.

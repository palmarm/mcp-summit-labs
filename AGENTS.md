# MCP Summit Labs agent instructions

This repository grew out of preparation for MCP Dev Summit Nairobi. Its current
application, `first-mcp-server`, supports local MCP and agent engineering
experiments. Read the [README](README.md) for scope, the [roadmap](docs/roadmap.md)
for status, and the [learning guide](docs/README.md) for workflows and verification.
Use the [architecture](docs/concepts/mcp-architecture.md) and
[security guide](docs/concepts/security-fundamentals.md) for system boundaries.

## Before making changes

- Read the relevant source, tests, package scripts, and documentation. When
  protocol behavior matters, check the official versioned specification and the
  installed SDK types and APIs against the lockfile.
- Work on one focused, independently reviewable task. Follow the existing
  TypeScript ESM, MCP SDK registration, runtime validation, and test fixture
  patterns. Reuse dependencies and explain any required dependency changes.
- Preserve user changes. Keep unrelated files and features outside the task.

## Security and verification

- Validate inputs and external results at their boundaries. Preserve least
  privilege, explicit allowlists, sanitized errors, and minimal data disclosure.
  Keep credentials in the approved environment and out of arguments, prompts,
  logs, fixtures, and documentation.
- Obtain explicit human review before implementing security-sensitive
  architecture changes or permission changes, including changes to network
  exposure and external data flow.
- Run relevant automated tests for behavior changes. Cover successful operations
  and meaningful denial, invalid-input, or failure cases. Report the commands
  run, results, limitations, and any skipped checks.
- Update the documentation that owns the affected topic. Link to canonical
  details and keep historical evidence distinct from current verification.

## Git workflow

Prefer focused feature branches. Branch creation and switching, staging,
commits, pushes, pull requests, and merges each require explicit user
authorization.

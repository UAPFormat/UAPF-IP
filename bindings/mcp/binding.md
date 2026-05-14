# MCP binding (informative)

The MCP binding maps UAPF-IP onto the [Model Context Protocol](https://modelcontextprotocol.io). It exists so AI agents — Claude.ai, Copilot, custom LangGraph/CrewAI/AutoGen agents — can inspect and invoke UAPF processes through the integration they already speak.

The MCP binding is **informative**. Implementations are not required to support it for v0.1 conformance. Implementations that do support it MUST follow the mapping below to ensure cross-implementation consistency.

## Audience

The MCP binding is **not** the right protocol for deterministic system-to-system orchestration (use the REST binding for that). It is the right protocol when:

- An AI agent wants to discover what processes exist and what they do.
- An AI agent wants to invoke a process and react to its result.
- A developer is authoring or debugging a UAPF package and wants Claude or another agent to help.
- A federation peer is an AI agent rather than a system.

## Mapping

### Tools

Each UAPF-IP runtime endpoint maps to one MCP tool:

| MCP tool | Maps to | Purpose |
|---|---|---|
| `uapf.list-packages` | `GET /uapf/packages` | Discover available packages |
| `uapf.describe-package` | `GET /uapf/packages/{id}` | Get package metadata and capability needs |
| `uapf.start-process` | `POST /uapf/start-session` | Begin process execution |
| `uapf.evaluate-decision` | `POST /uapf/evaluate-decision` | Synchronous DMN evaluation |
| `uapf.signal-session` | `POST /uapf/sessions/{id}/signal` | Send signal to running session |
| `uapf.inspect-session` | `GET /uapf/sessions/{id}` | Query session state |
| `uapf.validate-package` | `POST /uapf/validate` | Validate package conformance |

### Resources

UAPF artifacts are exposed as `uapf://` MCP resources:

- `uapf://packages/{packageId}/{version}/manifest` — the package manifest
- `uapf://packages/{packageId}/{version}/bpmn/{name}` — a BPMN artefact
- `uapf://packages/{packageId}/{version}/dmn/{name}` — a DMN artefact
- `uapf://sessions/{sessionId}` — a session record
- `uapf://sessions/{sessionId}/audit` — the audit chain for a session

### Claims

MCP's `claims_declare` and `claims_enforce` security modes map onto UAPF-IP's guardrails and capability access control. An AI agent declaring claims MUST have those claims verified against the package's guardrails before any tool is invoked.

## What does not map

- Host callback endpoints — MCP is one-directional from agent to server. Hosts that need bidirectional UAPF-IP traffic MUST use the REST binding.
- Long-running session resumption with state — MCP's session model is per-connection. For sessions that outlive a connection, expose session state via `uapf://sessions/{id}` resources and let the agent poll.

## Reference implementation

The `uapf-mcp` repository (`UAPFormat/uapf-mcp`) is the reference MCP binding. It wraps `uapf-engine` and exposes the seven tools and resource patterns above.

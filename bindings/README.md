# Bindings

A binding maps UAPF-IP's protocol semantics (capabilities, sessions, events) onto a concrete wire format. The same semantics can travel over different wires — REST for typical synchronous calls, MCP for AI-agent consumption, gRPC for low-latency scenarios, queue for asynchronous and long-running cases.

Implementations choose which binding(s) to expose. A v0.1-conformant implementation MUST implement the REST binding; everything else is optional.

## v0.1 bindings

| Binding | Status | Use when |
|---|---|---|
| [REST + JSON](./rest/binding.md) | Normative | Default for synchronous host↔runtime calls |
| [MCP](./mcp/binding.md) | Informative | When AI agents need to inspect or invoke processes |

## v0.2 bindings (planned)

| Binding | Status | Use when |
|---|---|---|
| gRPC | Planned | High-throughput, latency-sensitive scenarios |
| Queue (NATS / Kafka) | Planned | Asynchronous, long-running, decoupled workloads |

## Binding-agnostic guarantees

Regardless of binding, the following MUST hold:

- **Capability schemas are wire-format-independent.** A capability invocation looks the same in semantics whether it travels over REST, gRPC, or a queue.
- **Authentication is DID-VC across all bindings.** No binding may relax the signing requirement.
- **Audit events are CloudEvents v1.0 across all bindings.** The transport may differ; the event shape does not.
- **Capability matchmaking happens once per session, not per call.** Bindings MUST NOT require renegotiation per-invocation.

## Choosing a binding

REST is the default. Pick another only if:
- You're an AI agent host → MCP.
- You have hard latency requirements (<10ms p99) → gRPC (when v0.2 ships).
- You're doing async or long-running coordination → queue (when v0.2 ships).

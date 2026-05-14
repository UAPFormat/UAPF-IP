# UAPF Integration Protocol — Specification

**Version:** v0.1 (draft)
**Status:** Draft for review
**License:** MIT

## 1. Introduction

UAPF-IP defines the binding protocol between host systems and process execution runtimes. A *host* is any system that provides capabilities a process needs to run — read these data, assign these tasks, invoke these AI models. A *runtime* is any process execution engine that loads UAPF packages and orchestrates capability invocations against the host.

This specification covers what hosts MUST implement, what runtimes MUST implement, and what travels between them over the wire.

It does not specify:
- The internal architecture of a runtime (engine choice, persistence, scaling).
- The internal architecture of a host.
- The process modeling language itself (handled by the UAPF format specification — BPMN+DMN+CMMN).

## 2. Conformance language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

## 3. Terminology

| Term | Definition |
|---|---|
| **Host** | A system that hosts process execution by providing capabilities. Examples: SaaS apps, ERPs, document management systems, IoT gateways, AI agent platforms. |
| **Runtime** | A process execution engine that loads UAPF packages and orchestrates capability invocations. Examples: a reference `uapf-engine` instance, an embedded engine inside a host, a federated runtime across multiple hosts. |
| **Process** | An executable UAPF package containing BPMN+DMN+CMMN artifacts plus a declaration of capability needs. |
| **Capability** | A typed operation a host offers under a versioned namespace (e.g. `task.assign@1`). |
| **Capability Namespace** | A reserved or user-defined family of related capabilities (e.g. `task.*`). |
| **Session** | The execution context for a single process instance against a specific host instance. Carries tenant scope, capability bindings, guardrails, and audit chain reference. |
| **Event** | A CloudEvents v1.0-shaped record emitted at each significant step of process execution. |
| **Profile** | A named bundle of conformance requirements that hosts and runtimes can claim. |
| **Guardrails** | A policy snapshot attached to a session that constrains capability invocations (e.g. AI model allowlist, PII redaction requirement, autonomy boundary). |

## 4. Architecture overview

```
+----------------------+              +-------------------------+
|   Host system        |  <-------->  |   Runtime               |
|                      |              |                         |
|  Declares:           |  capability  |  Loads UAPF package     |
|   task.assign@1      |  matchmaking |  Reads required caps    |
|   data.read@1        |  at session  |  Invokes via binding    |
|   ai.classify@1      |  start       |  Emits CloudEvents      |
|                      |              |                         |
+----------+-----------+              +------------+------------+
           |                                       |
           +----------- UAPF-IP binding -----------+
                  (REST | MCP | gRPC | queue)
```

At session start, the host advertises its capabilities and the runtime verifies the process's declared needs can all be fulfilled. During execution, the runtime invokes host capabilities through the binding; the host invokes runtime operations (start, signal, complete, query) through the same binding in the opposite direction. Every invocation is signed and audited.

## 5. Capabilities

See [`capabilities/README.md`](./capabilities/README.md) for the full namespace model.

v0.1 reserves five capability namespaces as normative:

| Namespace | Purpose |
|---|---|
| `task.*` | Human-in-the-loop work item management |
| `data.*` | Structured data read/write/query |
| `document.*` | Documents and unstructured content |
| `ai.*` | AI model invocation with guardrails |
| `event.*` | Audit and domain event emission/subscription |

v0.2 will reserve four more (`notify.*`, `identity.*`, `time.*`, `process.*`).

Multi-tenancy is established at session start through the session context and is not modeled as a capability namespace. Hosts that operate across tenants MUST scope every capability invocation to the session's tenant.

User-defined namespaces (`com.example.*`, `org.acme.*`) MAY introduce custom capabilities not covered by the reserved set. User-defined namespaces MUST NOT use reserved root segments.

## 6. Sessions

Every process instance executes inside exactly one session. A session is created when the host requests process execution and is closed when the process completes, aborts, or is explicitly terminated.

Session lifecycle states: `created` → `active` → (`suspended`)* → (`completed` | `aborted` | `failed`).

A session record MUST contain:

- A globally unique session identifier.
- The package identifier and version being executed.
- The tenant identifier and issuing host DID.
- The capability binding map (which concrete host operation fulfills each declared capability need).
- The active guardrails policy snapshot (immutable for the lifetime of the session).
- A reference to the audit chain root.
- Start time and current state.

Sessions MAY persist across runtime restarts. Long-running sessions (the v0.2 Long-Running Planning profile) MAY persist across years.

## 7. Events

Every significant step of process execution MUST emit a [CloudEvents v1.0](https://github.com/cloudevents/spec) record. UAPF-IP defines extension attributes:

| Attribute | Required | Purpose |
|---|---|---|
| `uapfsessionid` | Yes | The session this event belongs to |
| `uapfpackageid` | Yes | The UAPF package identifier |
| `uapfpackageversion` | Yes | The UAPF package version |
| `uapfstepid` | Yes | The BPMN/DMN/CMMN element identifier |
| `uapfsignature` | Yes | DID-VC over the canonical event payload |
| `uapfguardrailshash` | Yes | Content hash of the active guardrails snapshot |
| `uapfprofile` | Recommended | The profile the runtime is claiming |

Events MUST be emitted at session creation, session completion, every task assignment, every decision evaluation, every AI invocation (with redacted inputs), every external capability invocation, and every state transition.

## 8. Bindings

See [`bindings/README.md`](./bindings/README.md).

v0.1 specifies two bindings:

- **REST + JSON** (normative). All conformant implementations MUST implement this binding.
- **MCP** (informative). Implementations MAY additionally expose the protocol as an MCP server for use by AI agents. The mapping is documented but compliance is not assessed against MCP support.

Future bindings (gRPC, queue) are tracked under the v0.2 milestone.

## 9. Conformance profiles

See [`profiles/README.md`](./profiles/README.md).

A host or runtime claims conformance to one or more profiles. A profile bundles a minimum capability set, binding requirements, event requirements, and operational constraints. The v0.1 profiles are:

| Profile | Identifier | Optimised for |
|---|---|---|
| Synchronous Decision | `uapf-ip-sync-decision` | DMN-only decision evaluation, single round-trip |
| Orchestrated Process | `uapf-ip-orchestrated` | BPMN with human tasks and callbacks |
| Federated Multi-Runtime | `uapf-ip-federated` | Cross-runtime processes via A2A |

Implementations advertise claimed profiles in their capability manifest. Audit consumers verify each event was emitted under the claimed profile's rules.

## 10. Security and trust

All capability invocations MUST be authenticated using verifiable credentials. The session establishment exchange MUST include mutual identity verification: the host verifies the runtime's DID; the runtime verifies the host's DID and capability manifest signature.

Guardrails attached to a session are policy-as-code and MUST be enforced by both ends. A capability invocation that violates the session's guardrails MUST be rejected by the host and MUST result in a `policy_violation` event.

Hosts MUST NOT escalate AI invocations beyond what the guardrails allow. Runtimes MUST NOT request capability invocations outside the bound capability set.

## 11. Worked example

See [`examples/sre-incident-response/`](./examples/sre-incident-response/) for a complete worked example exercising all three v0.1 profiles.

## 12. Appendices

- A. [Capability namespace registry](./capabilities/README.md)
- B. [REST binding reference](./bindings/rest/binding.md)
- C. [MCP binding reference](./bindings/mcp/binding.md)
- D. [Profile reference](./profiles/README.md)
- E. [Conformance criteria](./conformance/README.md)
- F. [RFC process](./rfcs/README.md)

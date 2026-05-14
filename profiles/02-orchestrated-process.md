# Profile: Orchestrated Process (`uapf-ip-orchestrated`)

## Purpose

The Orchestrated Process profile covers full BPMN execution: human tasks, callbacks, AI invocations, conditional branching, parallel paths. The runtime maintains session state; the host fulfills capabilities the process invokes during execution.

This is the profile most enterprise integrations target. It is what runs a Tiesībsargs-style complaint flow, an insurance claims investigation, a hospital discharge protocol, or an SRE incident response.

## When to use

- Multi-step workflows with human decision points.
- AI-assisted processes where humans approve AI suggestions.
- Anything spanning hours, days, or weeks of execution.

## When not to use

- Single-step decisions — use Synchronous Decision.
- Cross-organisation processes — use Federated Multi-Runtime.
- Anything where session state must persist for years — wait for the v0.2 Long-Running profile.

## Requirements

### Runtime MUST

- Implement the full session lifecycle (`POST /uapf/start-process`, signal, query, complete).
- Persist session state durably across runtime restarts.
- Implement capability dispatching back to host endpoints for `task.*` and any other declared capability needs.
- Emit audit events at each significant step (task assignment, decision evaluation, AI invocation, state transition, session completion).
- Honour the session's guardrails snapshot for the lifetime of the session — guardrails MUST NOT change mid-execution.

### Runtime SHOULD

- Support session resumption after partial failure.
- Provide an inspection API for in-flight sessions (`GET /uapf/sessions/:id`).

### Host MUST

- Implement callback endpoints for every capability it advertises.
- Enforce guardrails before invoking any AI capability.
- Sign every callback response.
- Acknowledge audit events emitted by the runtime.

### Host SHOULD

- Persist its callback state durably so a runtime can resume a session even after a host restart.

## Capability requirements

- `task.*` v1+ MUST be implemented.
- `event.*` v1+ MUST be implemented (for `event.emit` of domain events; audit events flow through the protocol's own channel).
- Any other capabilities the runtime's loaded packages declare needs for MUST be implemented.

## Audit requirements

Audit events emitted MUST include, at minimum:
- `session.created`
- `task.assigned` (for each `task.assign` invocation)
- `task.completed` (for each `task.complete` invocation)
- `decision.evaluated` (for each embedded DMN evaluation)
- `ai.invoked` (for each `ai.*` invocation, with redacted input and full output)
- `capability.invoked` (for any other capability call)
- `guardrail.enforced` (whenever the host rejects a capability call on policy grounds)
- `session.completed` | `session.aborted` | `session.failed`

# REST binding — runtime implementer's checklist

You're implementing a UAPF-IP runtime. This is the minimum surface to ship.

## You MUST implement

- [ ] `POST /uapf/start-session` — load the named package, verify capability availability against host manifest, initialise session, return session identifier.
- [ ] `POST /uapf/evaluate-decision` — synchronous DMN evaluation. Determinism is non-negotiable: same input + same package version => same output.
- [ ] `POST /uapf/sessions/{sessionId}/signal` — accept signals from the host (task completion, external event).
- [ ] `GET /uapf/sessions/{sessionId}` — return current session state.
- [ ] `POST /uapf/sessions/{sessionId}/abort` — allow host to terminate a session.
- [ ] Capability dispatch — when the loaded BPMN encounters a capability requirement, invoke `POST /uapf/host/capability/{namespace}/{operation}` on the host base URL.
- [ ] Audit emission — emit CloudEvents v1.0 records for every significant step. Sign each event with the runtime's DID.
- [ ] DID-based identity. Runtime has a DID; signs all outbound calls and events; verifies inbound VC bearer tokens.

## You SHOULD implement

- [ ] Durable session persistence (required for Orchestrated Process).
- [ ] Session resumption after partial failure.
- [ ] Concurrent session execution.
- [ ] Package caching against ProcessGit or equivalent registry.

## You MAY implement

- [ ] Multiple execution engine plugins (different BPMN/DMN evaluators).
- [ ] Federation (required for Federated Multi-Runtime).
- [ ] gRPC binding alongside REST.

## Conformance verification

To self-test:
1. Run the `uapf-conformance` test suite. It exercises every endpoint and profile.
2. Verify determinism: run the same Synchronous Decision package 1000 times with the same input; outputs MUST be byte-identical.
3. Run the SRE incident response example end-to-end against a reference host.

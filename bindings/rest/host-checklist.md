# REST binding — host implementer's checklist

You're implementing a UAPF-IP host. This is the minimum surface to ship.

## You MUST implement

- [ ] `GET /uapf/host/manifest` — return the host's capability manifest with valid VC signature.
- [ ] `POST /uapf/host/capability/{namespace}/{operation}` — one handler per advertised capability. Each MUST validate input against the capability schema, enforce session guardrails, perform the operation, and return a signed audit event alongside the result.
- [ ] `POST /uapf/host/audit` — accept audit events from the runtime. At minimum, persist them for later verification.
- [ ] DID-based identity. Host has a DID; signs all outbound responses; verifies inbound VC bearer tokens.

## You SHOULD implement

- [ ] Capability rate-limiting per session.
- [ ] Capability circuit-breaking when downstream systems are unavailable.
- [ ] Persistent task storage that survives host restarts (required if claiming Orchestrated Process and Long-Running profiles).
- [ ] Idempotency on capability invocations — accept `Idempotency-Key` headers and dedupe.

## You MAY implement

- [ ] User-defined capability namespaces beyond the reserved set.
- [ ] Alternative audit delivery (webhook, queue, polled).
- [ ] Multiple profile claims.

## Conformance verification

To self-test:
1. Run the `uapf-conformance` test suite against your host. It exercises every reserved capability you've claimed in the manifest.
2. Verify your audit chain — every emitted event MUST be VC-signed and chain back to the session root.
3. Run the SRE incident response example. If it completes end-to-end against your host, you've covered the Orchestrated Process profile.

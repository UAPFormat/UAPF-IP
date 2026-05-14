# REST binding (normative)

The REST binding is the v0.1 normative wire format for UAPF-IP. Every conformant implementation MUST implement this binding.

## Wire format

- HTTP/1.1 or HTTP/2.
- TLS 1.2 minimum; TLS 1.3 recommended.
- Request and response bodies are `application/json`.
- All requests carry `Authorization: Bearer <vc-jwt>` where `<vc-jwt>` is a JWT-encoded verifiable credential proving the caller's DID and current authorisations.

## Runtime endpoints (host calls runtime)

### `POST /uapf/start-session`

Start a new process session.

Request:
```json
{
  "packageId": "com.example.sre.incident-response",
  "packageVersion": "1.0.0",
  "processId": "incident-response",
  "input": { ... },
  "hostManifestRef": "did:web:host.example.com",
  "guardrailsRef": "package://com.example.sre.incident-response@1.0.0/resources/guardrails.yaml"
}
```

Response:
```json
{
  "sessionId": "sess_abc123",
  "state": "active",
  "auditChainRoot": "vc:..."
}
```

### `POST /uapf/evaluate-decision`

Evaluate a single decision (Synchronous Decision profile).

Request:
```json
{
  "packageId": "com.example.policy.access-control",
  "packageVersion": "2.1.0",
  "decisionId": "access-decision",
  "input": { ... }
}
```

Response:
```json
{
  "result": { ... },
  "rulesFired": ["R3", "R7"],
  "confidence": null,
  "auditEvent": "vc:..."
}
```

### `POST /uapf/sessions/{sessionId}/signal`

Send a signal to a running session (e.g. a human task has completed, an external system has notified an event).

### `GET /uapf/sessions/{sessionId}`

Inspect session state.

### `POST /uapf/sessions/{sessionId}/abort`

Abort a session before completion.

## Host endpoints (runtime calls host)

A host MUST expose callback endpoints under a configurable base path (default `/uapf/host`). The runtime invokes these to fulfill capability needs of the running process.

### `POST /uapf/host/capability/{namespace}/{operation}`

Invoke a host capability. The path identifies the namespace and operation; the body carries the input per the capability's input schema.

Example: `POST /uapf/host/capability/task/assign`

Request:
```json
{
  "sessionId": "sess_abc123",
  "stepId": "Task_AssignToOnCall",
  "input": {
    "role": "on-call-engineer",
    "payload": { ... },
    "guardrails": { ... }
  }
}
```

Response:
```json
{
  "output": {
    "taskInstanceId": "task_xyz789",
    "assignee": "alice@example.com",
    "accessUrl": "https://example.com/tasks/task_xyz789"
  },
  "auditEvent": "vc:..."
}
```

### `GET /uapf/host/manifest`

Return the host's capability manifest.

Response:
```json
{
  "hostDid": "did:web:host.example.com",
  "profiles": ["uapf-ip-orchestrated"],
  "capabilities": [
    { "namespace": "task", "operation": "assign", "version": 1 },
    { "namespace": "task", "operation": "complete", "version": 1 },
    { "namespace": "data", "operation": "read", "version": 1 },
    { "namespace": "ai", "operation": "classify", "version": 1 },
    { "namespace": "event", "operation": "emit", "version": 1 }
  ],
  "manifestSignature": "vc:..."
}
```

## Audit event delivery

By default, the runtime delivers audit events to a host endpoint:

### `POST /uapf/host/audit`

Request body: a single CloudEvents v1.0 record (or a batch — see batching below) with UAPF-IP extensions.

Hosts MAY opt to receive events via webhook, queue, or polled retrieval — the binding supports each. The choice is declared in the host manifest under `auditDelivery`.

## Batching

Endpoints that accept arrays MUST support a `Content-Type: application/cloudevents-batch+json` variant for efficiency. Implementations MUST NOT batch across sessions or across hosts.

## Error responses

All errors follow [RFC 7807 problem+json](https://www.rfc-editor.org/rfc/rfc7807) format with UAPF-IP extensions:

```json
{
  "type": "https://uapf.dev/errors/capability-not-available",
  "title": "Capability not available",
  "status": 422,
  "detail": "Host does not implement task.escalate@1",
  "uapf:sessionId": "sess_abc123",
  "uapf:capability": "task.escalate@1"
}
```

## Status codes

| Code | Meaning |
|---|---|
| 200 | Successful invocation, result in body |
| 202 | Accepted for async processing (long-running capabilities) |
| 400 | Schema validation failed |
| 401 | Missing or invalid VC credential |
| 403 | Caller authenticated but not authorised |
| 409 | Conflict (e.g. version mismatch on `data.write`) |
| 422 | Capability not available or guardrail violation |
| 429 | Rate-limited |
| 500 | Internal error |
| 503 | Capability temporarily unavailable |

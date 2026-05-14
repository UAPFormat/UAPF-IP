# OpenDMS document intake (executable demo)

The first UAPF process the v0.1 reference runtime executes end-to-end against a real document management host. Designed to be the smallest interesting demonstration of the protocol: linear flow, three steps, real DMN routing, real audit trail.

## Why this example exists

The [SRE incident response](../sre-incident-response/) example is the v0.1 spec's normative worked example — but its BPMN is a skeleton without sequence flows, its capability mix uses operations that aren't in the v0.1 reserved set, and it includes user tasks that need the v0.2 host-side task model. It's the right *normative* example for the spec text.

This example is different: it is **the demo process the v0.1 runtime can actually run**. Everything in it stays inside what the runtime supports today:

- Linear flow only (no gateways).
- Service tasks only (no user tasks, no human checkpoints).
- Capabilities limited to `ai.classify@1` and `event.emit@1` — the two operations a host needs to implement to participate.
- One business rule task evaluating a DMN decision table with the FIRST hit policy.

Run this against an OpenDMS host (or any host that advertises the two required capabilities) and the audit chain populates with concrete CloudEvents records you can read.

## The flow

```
StartEvent: Document received
   │ input: { documentDid, title, body, sender, receivedAt }
   ▼
ServiceTask: Classify topic              [capability: ai.classify@1]
   │ host returns: { topic, confidence }
   ▼
BusinessRuleTask: Route by topic         [decision: topic-routing]
   │ DMN returns: { team, priority }
   ▼
ServiceTask: Emit document.routed         [capability: event.emit@1]
   │ host emits: CloudEvent { documentDid, topic, team, priority }
   ▼
EndEvent: Routed
```

## Capability needs

| Capability | Purpose | Profile |
|---|---|---|
| `ai.classify@1` | Classify the document's topic from its title and body. AI guardrails apply per `resources/guardrails.yaml`. | Orchestrated Process |
| `event.emit@1` | Emit a `document.routed` CloudEvent so downstream OpenDMS subscribers can react (notifications, dashboards, etc). | Orchestrated Process |

A host that advertises these two capabilities in its manifest can run this process end-to-end.

## Files

| File | What |
|---|---|
| `process.uapf.yaml` | Package manifest with capability needs |
| `bpmn/document-intake.bpmn.xml` | BPMN with full sequence flows |
| `dmn/topic-routing.dmn.xml` | DMN decision table mapping topic → team + priority |
| `resources/guardrails.yaml` | Policy-as-code AI guardrails |
| `fixtures/sample-document.json` | Sample input the runtime accepts |

## Starting the process

```bash
curl -X POST http://localhost:4000/uapf/start-session \
  -H 'Content-Type: application/json' \
  -d '{
    "packageId": "dev.uapf.examples.opendms-document-intake",
    "processId": "document-intake",
    "input": {
      "documentDid": "did:opendms:doc/2026/05/14/abc123",
      "title": "Service complaint regarding May 11 outage",
      "body": "We were unable to access the portal...",
      "sender": { "name": "ACME Corp" }
    },
    "hostManifest": {
      "hostDid": "did:web:opendms.example.com",
      "hostBaseUrl": "http://opendms-host.example.com",
      "profiles": ["uapf-ip-orchestrated"],
      "capabilities": [
        { "namespace": "ai",    "operation": "classify", "version": 1 },
        { "namespace": "event", "operation": "emit",     "version": 1 }
      ]
    }
  }'
```

The runtime fetches the package, validates that the host's manifest covers both capabilities, walks the BPMN, calls back to the host for each service task, evaluates the DMN inline, and returns the final variables. The audit chain is available at `GET /uapf/sessions/{sessionId}/audit`.

## What an OpenDMS host implementation needs

For OpenDMS to host this process, it must expose two REST endpoints under its host base URL:

```
POST /uapf/host/capability/ai/classify
POST /uapf/host/capability/event/emit
GET  /uapf/host/manifest
```

A reference adapter showing how to wire these into OpenDMS lands in `uapf-host-adapters/opendms` once that repository is established. That work is the next session's focus.

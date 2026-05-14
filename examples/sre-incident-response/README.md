# SRE incident response

A complete worked example: a monitoring alert fires, a UAPF process kicks off, it orchestrates triage and response across several SaaS systems, and the post-incident audit trail reconstructs everything that happened.

## Scenario

03:00 UTC. A monitoring system (Datadog, Prometheus, similar) detects that the p99 latency on a critical API has exceeded its SLO threshold. The monitoring system fires a webhook into the UAPF runtime.

The runtime starts the process `com.example.sre.incident-response@1.0.0`. Over the next 45 minutes the process:

1. Reads the alert metadata and recent metrics from monitoring (`data.read`).
2. Classifies the alert's severity using an AI model under guardrails (`ai.classify`).
3. Routes by severity through a DMN table to determine the response track.
4. Looks up who is currently on-call from a rota system (`data.read`).
5. Assigns the incident as a task to the on-call engineer (`task.assign`).
6. Emits an `incident.opened` domain event so adjacent systems (Slack, status page, ticketing) can react (`event.emit`).
7. Waits for the engineer to either complete the task (`task.complete`) or escalate (`task.escalate`).
8. On completion, drafts a post-incident summary from the timeline using an AI model (`ai.complete`).
9. Writes the incident record to a ticketing system (`data.write`).
10. Emits `incident.closed` (`event.emit`).

## Why this is the right v0.1 example

- **Universally familiar.** Every engineer reading the spec has worked an incident.
- **Naturally federated across SaaS APIs.** The host capabilities are fulfilled by different real systems (monitoring vendor, rota tool, chat platform, ticketing). It demonstrates that capabilities are an abstraction over heterogeneity.
- **Exercises both profiles cleanly.** The severity-classification step alone is a Synchronous Decision; the full flow is Orchestrated Process. A version of this example also exists where remediation runbooks are themselves UAPF processes invoked from the parent process — that variant exercises Federated Multi-Runtime, but is deferred to v0.2 alongside the `process.*` namespace.
- **Naturally exercises AI guardrails.** The AI triage and the AI summary both require careful redaction of customer data and infrastructure secrets before model invocation. Guardrails are visibly load-bearing.
- **Cleanly testable.** No human domain knowledge needed to verify the example runs correctly — outputs are observable in the audit trail.

## Files in this directory

| File | What |
|---|---|
| [`README.md`](./README.md) | This document |
| [`process.uapf.yaml`](./process.uapf.yaml) | The UAPF package manifest |
| [`bpmn/incident-response.bpmn.xml`](./bpmn/incident-response.bpmn.xml) | The BPMN process diagram |
| [`dmn/severity-routing.dmn.xml`](./dmn/severity-routing.dmn.xml) | DMN table for severity → response track |
| [`resources/guardrails.yaml`](./resources/guardrails.yaml) | Guardrails policy for AI invocations |
| [`fixtures/sample-alert.json`](./fixtures/sample-alert.json) | Sample alert payload |
| [`fixtures/expected-audit-chain.json`](./fixtures/expected-audit-chain.json) | What the audit trail should look like at completion |

## Capability needs

The package declares these capability needs in its manifest:

```yaml
requires_capabilities:
  - data.read@1+
  - data.write@1+
  - ai.classify@1+
  - ai.complete@1+
  - task.assign@1+
  - task.complete@1+
  - task.escalate@1+
  - event.emit@1+
```

All v0.1 reserved namespaces. No v0.2 dependencies. Any host that implements those eight operations can run this process.

## Running the example

(Implementation TBD as the reference engine and SDK stabilise. Target shape: clone, point at a UAPF-IP-conformant host with the eight required capabilities, fire the sample alert, watch the audit chain populate.)

# Conformance profiles

A conformance profile is a named bundle of requirements that hosts and runtimes claim. A profile fixes a minimum capability set, binding requirements, event emission rules, and operational constraints. Implementations advertise their claimed profiles in their capability manifest; audit consumers verify each event was emitted under the claimed profile's rules.

The three v0.1 profiles target three distinct integration patterns. An implementation MAY claim more than one.

| Profile | Identifier | When to use |
|---|---|---|
| Synchronous Decision | `uapf-ip-sync-decision` | DMN-only decision evaluation completed in a single round trip. No human tasks, no long-running state, no AI invocations that require human review. |
| Orchestrated Process | `uapf-ip-orchestrated` | BPMN flows with human tasks, AI assistance, and callbacks. Session state persists for hours to days. |
| Federated Multi-Runtime | `uapf-ip-federated` | Cross-runtime processes where parts of the BPMN execute on different runtimes (different organisations, different trust zones), coordinated over A2A. |

See:
- [01-synchronous-decision.md](./01-synchronous-decision.md)
- [02-orchestrated-process.md](./02-orchestrated-process.md)
- [03-federated-multi-runtime.md](./03-federated-multi-runtime.md)

## Claiming conformance

A host or runtime claims one or more profiles in its capability manifest:

```yaml
profiles:
  - uapf-ip-sync-decision
  - uapf-ip-orchestrated
```

Claiming a profile is an assertion that the implementation meets every MUST in the profile's specification, can interoperate with any other implementation also claiming that profile, and emits the events required for audit verification.

## How profiles compose with capabilities

Each profile specifies a minimum capability namespace requirement:

| Profile | Required namespaces | Optional namespaces |
|---|---|---|
| Synchronous Decision | (none — DMN-only evaluation needs no host capabilities) | `event.*`, `data.*` |
| Orchestrated Process | `task.*`, `event.*` | `data.*`, `document.*`, `ai.*`, all v0.2 |
| Federated Multi-Runtime | `event.*`, `process.*` (v0.2) | All others |

A profile is not a capability subset; it's an interoperability contract layered on top of capabilities.

# Capability namespaces

Capabilities are the unit of integration between a host and a runtime. A capability is a typed operation a host provides (and a process may need): "assign this task to a role", "read this data record", "classify this text". The runtime invokes capabilities; the host fulfills them.

Capabilities live in **namespaces**. A namespace groups related operations, defines schemas for each, and assigns version numbers that can evolve independently. A namespace is identified by a dot-separated path (`task.*`, `data.*`, `com.acme.warehouse.*`); operations within a namespace are identified by the full path plus operation name (`task.assign`, `data.read`).

## Reserved namespaces

Reserved namespaces are part of the standard. Their schemas, semantics, and version progression are governed by the UAPF-IP specification and require an RFC to change.

### v0.1 (normative)

| Namespace | Purpose | File |
|---|---|---|
| `task.*` | Human-in-the-loop work item management | [task.yaml](./task.yaml) |
| `data.*` | Structured data read/write/query | [data.yaml](./data.yaml) |
| `document.*` | Documents and unstructured content | [document.yaml](./document.yaml) |
| `ai.*` | AI model invocation with guardrails | [ai.yaml](./ai.yaml) |
| `event.*` | Audit and domain event emission/subscription | [event.yaml](./event.yaml) |

### v0.2 (reserved, not yet specified)

| Namespace | Purpose |
|---|---|
| `notify.*` | Outbound communication: email, SMS, push, in-app |
| `identity.*` | Identity verification, authorization, attestation |
| `time.*` | Scheduling, deadlines, business calendars |
| `process.*` | Inspect and invoke other processes |

## User-defined namespaces

User-defined namespaces use reverse-DNS roots (`com.example.*`, `org.acme.*`, `lv.gov.varam.*`) and follow the same operation/version model as reserved namespaces. They allow host-specific or domain-specific capabilities without reserving space in the standard registry.

User-defined namespaces:
- MUST NOT use reserved root segments (`task`, `data`, `document`, `ai`, `event`, `notify`, `identity`, `time`, `process`).
- MUST publish their schemas alongside the host or domain that owns them.
- MAY be promoted to reserved status through the RFC process if adoption shows broad need.

## Multi-tenancy is not a capability

Multi-tenancy is established at session start through session context (issuer DID, tenant identifier). Every capability invocation already runs inside the session's tenant scope; there is no `tenant.*` namespace because there is nothing for a process to ask. Niche cross-tenant administrative operations belong in user-defined namespaces (`com.example.tenant.*`).

## Namespace file format

Each namespace is described by a single YAML document with the structure:

```yaml
namespace: <name>                    # e.g. "task"
title: <human-readable title>
abstract: <one paragraph>

status:
  spec_version: v0.1
  stability: reserved-normative      # | reserved-draft | user-defined
  introduced: 2026

operations:
  <namespace>.<operation>:
    version: <integer>
    summary: <one line>
    input: <JSON Schema>
    output: <JSON Schema>
    side_effects: [<tag>, ...]       # state_mutation, user_notification, external_call, etc.
    sla:
      invocation_timeout_ms: <int>
    failure_modes: [<tag>, ...]
```

See [task.yaml](./task.yaml) as the canonical exemplar.

## Version progression

Operations are versioned independently. A host declares which version of each operation it implements (`task.assign@1`). A process declares the minimum version it needs (`requires: task.assign@1+`). The runtime matches them at session start.

Breaking changes within a version are forbidden. Non-breaking additions (new optional fields, new failure modes) are allowed within a version. Breaking changes increment the version (e.g. `task.assign@2`); both versions MAY coexist during a transition window.

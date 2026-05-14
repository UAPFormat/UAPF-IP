# Profile: Synchronous Decision (`uapf-ip-sync-decision`)

## Purpose

The Synchronous Decision profile covers single-round-trip decision evaluation. A host calls the runtime with input; the runtime evaluates a DMN table (or chain of tables); the runtime returns the decision and audit record. No state persists between calls. No human tasks. No long-running processes.

This is the simplest profile and the fastest to implement. It is the right starting point for hosts that want to externalise business rules without adopting a full process orchestration model.

## When to use

- Eligibility decisions (loan approval, benefit qualification).
- Routing decisions (which queue, which specialist, which severity).
- Validation decisions (does this transaction pass policy).
- Pricing and discount calculations.

## When not to use

- Anything requiring human review or approval — use Orchestrated Process.
- Anything spanning multiple systems with their own state — use Orchestrated Process or Federated.
- Anything with significant latency from external systems — DMN evaluation is meant to be fast.

## Requirements

### Runtime MUST

- Implement `POST /uapf/evaluate-decision` per the REST binding.
- Return deterministic results: the same input against the same package version MUST produce the same output, including the rule-fired identifier and any computed values.
- Emit a `decision.evaluated` audit event per invocation.
- Reject invocations whose declared capability needs are not satisfied.

### Runtime MUST NOT

- Maintain session state across calls.
- Invoke capabilities other than read-only `data.*` or `event.emit`.
- Invoke AI capabilities without an explicit guardrail allowing it. (AI-augmented decisions are typically Orchestrated Process.)

### Host MUST

- Sign every invocation with its DID.
- Verify the runtime's signed response before acting on the decision.

### Host SHOULD

- Cache decision results when input is identical and the package version has not changed.

## Audit requirements

A `decision.evaluated` event MUST be emitted containing:
- The session identifier (single-shot session ID is acceptable).
- The package and version evaluated.
- The decision identifier within the package.
- The rule(s) fired.
- The input (with PII redactions applied per guardrails).
- The output.
- The runtime's signature.

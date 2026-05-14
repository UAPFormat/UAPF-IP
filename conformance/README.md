# Conformance

A conformance claim is an assertion that an implementation correctly implements one or more profiles of UAPF-IP. The claim is verifiable by running a standard test suite plus a published audit of emitted events.

## Claiming conformance

To claim conformance:

1. Implement the relevant profile(s) per the [profile specifications](../profiles/README.md).
2. Pass the `uapf-conformance` test suite for each claimed profile.
3. Publish a conformance statement at a stable URL with the structure below.
4. Maintain the implementation against subsequent test-suite revisions.

## Conformance statement format

```yaml
implementation:
  name: <implementation name>
  vendor: <vendor or maintainer>
  version: <semver>
  homepage: <url>
  source: <url, if open source>
  contact: <email or url>

claims:
  spec_version: v0.1
  profiles:
    - uapf-ip-sync-decision
    - uapf-ip-orchestrated
  bindings:
    - rest
  reserved_capabilities:
    - task.assign@1
    - task.complete@1
    - data.read@1
    - data.write@1
    - ai.classify@1
    - ai.complete@1
    - event.emit@1
  test_suite_version: <test suite revision>
  test_run_url: <url to the test result evidence>
  statement_signature: <vc:... over this statement>
```

## Test suite

The `uapf-conformance` repository (`UAPFormat/uapf-conformance`) hosts the test fixtures and runner. v0.1 of the test suite covers:

- Capability schema validation against the reserved namespaces.
- Session lifecycle correctness.
- Audit event emission requirements per profile.
- Determinism for the Synchronous Decision profile.
- Long-running session persistence for the Orchestrated Process profile.
- Federation token verification for the Federated Multi-Runtime profile.

## Verification by third parties

Any party with a conformance statement and the published test-run evidence can independently re-run the test suite against the implementation and verify the claim. Conformance is not gated by a central authority; it is verifiable by anyone.

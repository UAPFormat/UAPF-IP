# Profile: Federated Multi-Runtime (`uapf-ip-federated`)

## Purpose

The Federated Multi-Runtime profile covers processes that span multiple runtimes — typically because the participating systems are in different organisations, different trust zones, or different jurisdictions. A central coordinator runtime starts the process; portions of the BPMN delegate to other runtimes, each of which executes its portion against its own hosts.

This is the profile that lets a process invoke "VSAA's eligibility runtime" from "Latvija.gov.lv's portal runtime", or "Acme's pricing runtime" from "OEM's order-fulfilment runtime", without either runtime needing privileged access to the other's hosts.

## When to use

- Cross-organisation processes where each org keeps custody of its own systems and audit trail.
- Regulated domains where capability invocation across a trust boundary must be cryptographically attestable.
- Multi-tenant SaaS scenarios where each tenant's runtime is isolated but processes can compose across tenants with explicit consent.

## When not to use

- Single-organisation processes — use Orchestrated Process.
- Cases where one party is willing to host all capabilities — Orchestrated Process is simpler.

## Requirements

### Coordinator runtime MUST

- Implement the full Orchestrated Process requirements.
- Issue cryptographically signed delegation tokens for each cross-runtime invocation.
- Maintain a federation manifest declaring trusted peer runtimes and their accepted DIDs.
- Emit `delegation.issued` and `delegation.completed` audit events for every cross-runtime call.

### Peer runtime MUST

- Implement Orchestrated Process for its portion of the process.
- Verify delegation tokens against the federation manifest before accepting work.
- Emit its own audit chain rooted in the delegation token reference.
- Return signed results to the coordinator.

### Both MUST

- Use A2A (Agent-to-Agent specification, referenced by the UAPF format spec) for inter-runtime communication.
- Maintain independent audit chains that reference each other at delegation boundaries.

## Capability requirements

- `event.*` v1+ MUST be implemented.
- `process.*` v1+ (when reserved at v0.2) MUST be implemented; v0.1 implementations MAY use user-defined `com.uapf.process.*` capabilities until the namespace is formally reserved.

## Audit requirements

In addition to all Orchestrated Process audit events:
- `delegation.issued` — coordinator records that it has handed work to a peer.
- `delegation.accepted` — peer records it has accepted.
- `delegation.completed` — peer records the result; coordinator references this in its own audit chain.
- `delegation.rejected` — peer rejected the delegation (with reason).

The composite audit trail — coordinator chain plus peer chains, linked by delegation references — MUST allow any verifier with the federation manifest to reconstruct the full execution history end-to-end.

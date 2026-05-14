# RFC process

Substantial changes to UAPF-IP go through an RFC (Request for Comments) process. RFCs allow the community to review and discuss design changes before they land in the spec.

## When an RFC is required

- Adding a new reserved capability namespace.
- Breaking schema changes to an existing capability.
- New conformance profiles.
- New bindings (gRPC, queue, etc.).
- Removing anything currently in the spec.

## When an RFC is not required

- Editorial fixes (typos, clarifications, formatting).
- Non-breaking additions to existing capability schemas (new optional fields, new failure modes).
- New worked examples.
- New tests.
- Documentation improvements.

## Process

1. Copy [`0000-template.md`](./0000-template.md) to `NNNN-short-title.md` using the next available number.
2. Fill in the template.
3. Open a pull request. The PR is the discussion forum.
4. Maintainers tag the RFC with one of `proposed`, `accepted`, `rejected`, `withdrawn`.
5. Accepted RFCs land in `main` immediately. Implementation work tracks behind in subsequent PRs that reference the RFC number.

## RFC lifecycle

```
proposed -> accepted -> implemented
        \-> rejected
        \-> withdrawn
```

An RFC can be amended after acceptance via a follow-up RFC; the original is not retroactively edited.

# Contributing to UAPF-IP

UAPF-IP is developed in the open. Contributions of all sizes are welcome — typo fixes, schema refinements, new bindings, new conformance profiles, real-world adopter case studies.

## Where to start

- **Found a typo or unclear paragraph?** Open a pull request directly.
- **Proposing a schema change to a reserved capability namespace?** Open an issue first to discuss intent, then a PR with the schema diff plus a migration note.
- **Proposing a new reserved namespace?** Open an RFC under [`rfcs/`](./rfcs/). RFCs are required for any addition to the reserved namespace registry, any new conformance profile, and any breaking change to an existing namespace.
- **Adding a new binding (gRPC, queue, etc.)?** Open an RFC. New bindings affect every implementer and need community review.

## Pull request basics

- Branch from `main`.
- Keep PRs focused — one logical change per PR.
- Include a `Why` paragraph in the PR description: what problem does this solve, what's the alternative considered, what's the migration impact.
- Schema changes MUST include both the schema diff and a worked example showing the change in use.

## RFC process

RFCs live in `rfcs/NNNN-short-title.md`. The template is in `rfcs/0000-template.md`. The flow:

1. Copy the template, give it the next available number, propose your change.
2. Open a PR with the RFC. The PR is the discussion forum.
3. Maintainers tag the RFC `accepted`, `rejected`, or `withdrawn`.
4. Accepted RFCs land in `main` even before implementation; implementation tracks behind in subsequent PRs that reference the RFC.

## Code of conduct

Be respectful. Disagree with ideas, not with people. Assume good faith. If the discussion is getting heated, take a breath and come back.

## Licensing

By contributing, you agree your contributions are licensed under the MIT License, the same license as the rest of the project.

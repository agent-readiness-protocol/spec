---
name: agent-readiness-protocol
description: >
  The Agent Readiness Protocol specification — the open standard
  for defining and verifying readiness for enterprise rollouts.
  Loaded automatically by interf-draft and interf-preview.
user-invocable: false
---

# Agent Readiness Protocol

An open standard for defining and verifying readiness for enterprise rollouts.

## Contract Format

See [spec.md](./spec.md) for the `interf.yaml` schema:
- `requirements` — what you need, with `what` + `ready` acceptance criteria
- `optional` — nice-to-have dependencies
- `canonical` — optional reference to a canonical dependency type

## Examples

See [examples.md](./examples.md) for realistic contracts.

## Canonical Dependency Types

For canonical type reference when mapping dependencies, see:
https://github.com/agent-readiness-protocol/canonical-dependencies

## How It Works

1. **Draft** — Vendor drafts `interf.yaml` with every enterprise dependency.
2. **Deliver** — Contract is published to the Interf registry or sent directly to enterprise.
3. **Resolve** — Enterprise works through each requirement, audited against the `ready` criteria.
4. **Verify** — All requirements resolved. Rollout can proceed.

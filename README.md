# Open NET Open vSwitch Adapter

**Language:** [Deutsch](README.de.md)

## What is Open NET Open vSwitch Adapter?

The Open NET Open vSwitch Adapter is intended to become an independently
publishable library for provisioning approved communication rules in Open
vSwitch via the OVSDB management protocol using JSON-RPC and transactional
`transact` operations. Open NET defines the desired state, approvals, adoption,
and verification; the adapter is intended to implement the product-independent
target contract of the Open NET framework without its own runtime or database
and without changes to the core. It manages permissive ACL entries on approved
ports of a bound OVS instance; foreign ACL entries, ports, and bridges as well
as direct OpenFlow writes and general switch configuration are outside its
scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open NET Open vSwitch Adapter?

Open NET defines approved communication rules; Open vSwitch represents them as
ACL entries that take effect through a port's ACL relationship. This adapter is
intended to manage exactly these port bindings without configuring bridges,
ports, or OpenFlow flows directly. Foreign additive rules are detected and
reported; no isolation guarantee is made without proven enforcement.

## Core principle

Open NET remains authoritative for desired state, approvals, and verification;
the adapter implements only the approved target specification. Managed ACL
entries are intended to be identified through a fixed ownership field; their
UUID in OVSDB identifies the rule, so priority, order, or identical match
expressions alone never result in the takeover of foreign rules.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.

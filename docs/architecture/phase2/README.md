# Phase 2 architecture — projected, not implemented

**Status: APPROVED DESIGN / NOT YET DELIVERED.** This directory specifies Darkula v0.2 Phase 2 functionality to be implemented by [the Codegrinder Phase 2 roadmap](../../ROADMAP_V02_PHASE_2.md). It is not a statement that these capabilities exist on `main`. Historical PRs 17–20 are accepted in [Phase 1](../../ROADMAP_V02_PHASE_1.md); the currently implemented architecture remains documented by [ARCHITECTURE.md](../../ARCHITECTURE.md), [DOMAIN_MODEL.md](../../DOMAIN_MODEL.md), [SECURITY.md](../../SECURITY.md), [FAKE_WORLD.md](../../FAKE_WORLD.md), and the actual code.

## Approved projected components

- [Podman and test ObjectStore lifecycle](PODMAN_RESOURCE_MANAGEMENT.md): DPOD-FIX-A/B/C corrective prerequisites followed by DPOD-A/B, container/network/volume and separate local integration-test artifact cleanup, orphan recovery, image/cache scope and disk budget checks.
- [System boundaries and acceptance](SYSTEM_DESIGN.md): qualification, operator requests, promotion, activation, profiles and releases.
- [Tor transport](TOR_TRANSPORT.md): persistent shared Tor service, per-execution gateway, circuit isolation and transport gates.
- [Operator actions and promotion](OPERATOR_ACTIONS_AND_PROMOTION.md): PostgreSQL inbox, decision and task lifecycle, CLI, outbox notifications, Source promotion and collection activation.
- [Recursive and semantic discovery](SOURCE_DISCOVERY.md): inert hyperlinks, durable observations, idempotent candidate admission and grounded semantic claims.
- [Monitoring and credential access](MONITORING_AND_ACCESS.md): Python public application API, shared matching evidence, external `SecretResolver`, trusted authorization and access-state lifecycle.
- [Fake World and release qualification](FAKE_WORLD_QUALIFICATION.md): mandatory offline real-boundary qualification; separately authorized live HTTPS and Tor smoke.

## Documentation ownership and lifecycle

1. **Before implementation:** These documents are the approved **target contracts**, not delivered behavior. Refer to them in detailed Codegrinder plans. Do not claim that APIs, database tables, secret resolvers, Tor service, management CLI or approval actions already exist.
2. **During implementation:** Each Codegrinder implementation PR must satisfy its specific target contract and keep the projected text consistent where its delivered interface differs for an explicitly authorized reason. Merge/approval remains Codegrinder-owned. Do not edit the executable roadmap as an ordinary coding task.
3. **At the final D27-D qualification PR:** Verify all completed capabilities against implementation, real topology and test evidence; merge the accurate **delivered** contract into the canonical `docs/ARCHITECTURE.md`, `docs/DOMAIN_MODEL.md`, `docs/SECURITY.md`, `docs/CONFIGURATION.md`, `docs/FAKE_WORLD.md`, `docs/TESTING.md`, `docs/EVALUATIONS.md`, `docs/PRODUCTION_READINESS.md`, README and operations docs. Reconcile contradictions and remove/replace projected-only sections so no documentation claims a capability without execution evidence. Retain the historical Phase 1 record and any design-decision records as audit history.
4. **After Phase 2:** The canonical docs are authoritative for delivered behavior. This directory can remain explicitly labeled historical design or be archived in that final PR. Do not permanently maintain two competing descriptions of current architecture.

## Invariants

- Darkula remains an open-source reusable framework: no user accounts, no tenancy, no autonomous external account creation.
- PostgreSQL versioned stored functions and UnitOfWork own durable authoritative state; DataStream/outbox only transport small events/references. No DB transaction spans HTTP, Tor, browser, LLM, secret-resolution or broker I/O.
- Source and endpoint identity are distinct from discovered URI and from MonitoringProfile identity. Untrusted evidence never creates browsing or authorization permissions.
- Operator actions are durable, inspectable and fail closed; a notification is never the authoritative record of approval.
- The Fake World evaluator owns hidden truth; production Darkula consumes only synthetic rendered observations through its real application boundaries.
- Live acceptance is a distinct, opt-in authorization. Default CI never contacts public HTTPS, onion, real Tor relays, or actual credential providers.

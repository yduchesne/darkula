# Phase 2 system architecture — projected

**DESIGN ONLY — NOT CURRENT IMPLEMENTATION.** These are the agreed Phase 2 contracts. Current delivered behavior ends at Phase 1 (PRs 17–20). References to services and flows below are planned deliverables, not claims that their classes or tables exist yet.

## Podman host-safety prerequisite

**Before D21 Tor work:** DPOD-A and DPOD-B must qualify exact-owned, non-silent teardown, orphan recovery, bounded image reclamation, disk usage reporting and a safe low-space STOP. No ordinary Darkula test may globally prune an unowned/shared Podman store. The new [projected Podman resource contract](PODMAN_RESOURCE_MANAGEMENT.md) remains independent of Codegrinder's unfinished fixture framework.

## Source lifecycle and authorization

```text
Registry observations / collected inert references / grounded semantic claims
                         |
                         v
           DiscoveryObservation (durable evidence)
                         |
                         v
              Candidate admission/reconciliation
                         |
                         v
           CandidateQualificationPolicy
            /                        \
REGISTRY_POLICY (no LLM)       authorized AGENT_RECON
            \                        /
              QUALIFIED or pending
                         |
          operator-action request (durable)
                         |
            explicit promotion approval
                         |
       SourcePromotionService (atomic PostgreSQL)
                         |
     candidate PROMOTED + durable Source/endpoint link
     Source INACTIVE; approved endpoints INACTIVE
                         |
            independent activation request
                         |
       endpoint + collection policy activation
                         |
           existing CollectionScheduler/Worker
                         |
             authorized disposable sandbox
                         |
   evidence-backed source-owned collection and extraction
                         |
       one-to-many MonitoringProfile matches
                         |
            asynchronous typed Python API
```

The three authorities **must remain separate**:
1. **Qualification** evaluates source suitability and persists a method/evidence-backed decision. It never creates Source, endpoint, collection policy, secret or executable crawl authorization.
2. **Promotion** requires a deliberate operator-action approval, or an explicitly approved future policy (NOT in v0.2). A single short UnitOfWork links exactly one qualified candidate to a managed Source and approved endpoint set, appends its PROMOTED history, and ensures uniqueness/idempotency. Initial Source and endpoints are INACTIVE.
3. **Collection activation** is independently operator-authorized. It validates specific endpoint identities, current operator permission, transport, budgets, path restrictions, schedule and access readiness. It may create an initially inactive collection policy, but no runtime work is admitted until all current eligibility gates pass.

Never create a Source from a registry claim, inferred mirror, LLM output, unverified endpoint or a successful reconnaissance alone. A qualification decision is not reachability or collection permission. Source-to-endpoint relations require explicit verification and must not be inferred merely from equal URIs.

## Durable operator-action boundary

A common PostgreSQL-backed OperatorActionRequest service accepts bounded typed decision requests and human-intervention tasks; it has a queryable inbox, exact target/revision constraints, duplicate-suppression identity, immutable decision/transition history, and a transactional-outbox `operator.action_required` notification reference. The notification may be delayed or lost; the pending DB request remains accessible through a trusted Python service and operator CLI. See [OPERATOR_ACTIONS_AND_PROMOTION.md](OPERATOR_ACTIONS_AND_PROMOTION.md).

CI may exercise synthetic approval fixtures but cannot grant operational approval on its own. There is no Darkula user-account subsystem; trusted operator authority comes from the invoking deployment environment, and arbitrary untrusted freeform `approved_by` values are never treated as proof.

## Collection network topology

- **Public HTTPS (Phase 1 delivered):** separate default-off operator-approved exact-origin/path grant and per-crawl restricted CONNECT gateway, preserving Fake World v1.
- **Tor (Phase 2 planned):** shared persistent managed Tor service, separate ephemeral gateway per crawl, fresh per-crawl SOCKS isolation identity and private browser network. No direct clearnet fallback or host-published proxy.
- **Authenticated source collection (Phase 2 planned):** externally provisioned scoped opaque secret references; trusted `SecretResolver` resolving just-in-time; one-run restricted secret material delivered to approved sandbox only; successful validation before READY, explicit revocation before further collection. No vault tokens in containers.

## Profiles and programmatic interfaces

Source-owned collection and content-addressed ObjectStore bytes remain profile-agnostic. MonitoringProfile is an independent UUID identity with a globally unique correlation ID. Matching results link to immutable evidence and versioned policies; two profiles reuse one collection with no duplicate crawls. v0.2 exposes a typed asynchronous **in-process Python application API**, not an HTTP server. A future HTTP/CLI adapter must reuse the same service contract rather than duplicate business logic.

## Acceptance boundaries

**Functional v0.2 qualification** requires the approved deterministic Fake World scenarios, production application services, real Podman/Chromium, real PostgreSQL and Redpanda where applicable, correct failure/replay/cancellation semantics and complete hosted CI. Tor transport may be substituted at the **external Tor/SOCKS relay boundary** by a deterministic fake, never by faking the entire crawler or persistence pipeline.

**Live-qualified v0.2** is a second, separately tracked milestone requiring operator-authorized HTTPS and actual Tor/onion smoke, with bounded targets and retained safe evidence. Functional offline release can proceed without such approval; NOT_RUN is not PASSED and functional completion does not imply production readiness.

## Release-document merge

The final D27-D PR must reconcile these planned contracts with actual implementation and tested evidence, promote only verified claims to canonical docs, disclose unchanged or deferred cases, and remove stale planned claims. Codegrinder remains the owner of roadmap revisions, merges and release gates; the coding agent never edits the executable roadmap to retroactively claim success.

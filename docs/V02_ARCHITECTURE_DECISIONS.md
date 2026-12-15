# Darkula v0.2 — Cross-Phase Architectural Decisions

> Binding cross-phase requirements preserved from the original `ROADMAP_V02.md`. This is **not** a Codegrinder execution document. The historical scope is in [Phase 1](ROADMAP_V02_PHASE_1.md); the runnable unfinished PRs are in [Phase 2](ROADMAP_V02_PHASE_2.md).

## Release objective

Advance Darkula from the completed v0.1, validated against the synthetic Fake World, to a reusable **open-source, account-free, non-multitenant** framework that can discover and qualify source candidates, securely collect approved real HTTPS and Tor sources, retain provenance, and expose profile-scoped intelligence programmatically.

**Success is a bounded, evidence-backed source-discovery-to-monitoring workflow, not comprehensive darknet coverage, a commercial service, or a production-HA deployment.**

## Baseline and release boundary

The [v0.1 roadmap](ROADMAP_V01.md) records PRs 1–16 as delivered. Existing components include:

- `SourceCandidate`, `Source`, `SourceEndpoint`, candidate lifecycle, `ReconAssessment`, and `SourceAssessment` with PostgreSQL persistence;
- `ReconCoordinator` + `ReconAgent` for bounded, same-origin candidate inspection;
- `CollectionPolicy`, collection scheduling/workers, and deterministic `SourceCollectionService`;
- `CrawlerController` + `PodmanSandbox` + `CrawlerRuntime` with authorization and isolation;
- Redpanda/DataStream, transactional outbox, ObjectStore, normalization, deterministic/semantic/geographic/relationship extraction, SourceAnalyst, OTEL, evaluation, and Fake World.

**The baseline is not live darknet collection:** current sandbox/browser verification uses Fake World, has no authorized general Internet/Tor egress, and does not have autonomous source discovery, MonitoringProfiles, or source-management API. See [Production Readiness](PRODUCTION_READINESS.md). Do not represent v0.1's local integration validation as production readiness.

## Non-negotiable architectural invariants

1. **OSS framework only.** No users, accounts, organizations, tenants, billing, or Cyberinth-specific product behavior.
2. **Separate source collection from monitoring interests.** A logical Source and its approved endpoints are collected once; zero or more MonitoringProfiles can match the same observations. Neither profiles nor caller correlations create duplicate crawlers or source partitions.
3. **Stable identities.** Candidate UUID, logical Source UUID, endpoint locator, external provider identity, discovery observation, MonitoringProfile UUID, correlation ID, content hash, and object key have distinct semantics. Do not equate a URL with a Source or an LLM profile/version with a MonitoringProfile.
4. **Discovery is not crawl authorization.** Structured feeds, extracted URLs, link references, and agent assertions are untrusted observations. Only deterministic, policy-authorized coordinators can admit candidates, inspect endpoints, promote sources, or schedule collection.
5. **Preserve the existing trust boundary.** The trusted controller enforces authorization; network/browser/hostile processing runs only in disposable, default-deny sandbox workloads. Agents receive bounded observations, not browsers, arbitrary tools, network policy, credentials, or persistence rights.
6. **Provenance and conservative identity reconciliation.** Retain discovery source, time, source record/document, observed locator, extraction method, and claimed relationships. Suspected mirrors are claims, not evidence sufficient to merge Sources automatically.
7. **Reuse v0.1 infrastructure.** PostgreSQL remains authoritative. Production persistence continues through versioned stored functions and repositories/UnitOfWork, never application SQL. DataStream + outbox remain at-least-once/idempotent; no DB transaction spans network, LLM, sandbox, or ObjectStore I/O.
8. **Safe, bounded execution.** Explicit per-provider rate/cost budgets, per-source egress policies, artifact limits, retries, cancellation, retention settings, and content-free telemetry. Never accept arbitrary URLs as immediate crawler instructions.
9. **Synthetic and opt-in integration testing.** CI never needs criminal-source credentials, real onion services, or untrusted data dumps. Live external-network tests use explicit operator opt-in and permitted destinations.
10. **Explicit, operator-provisioned access.** Darkula never registers source accounts, acquires invitations, or circumvents access controls. A source's authentication readiness is separate from candidate/source lifecycle; unavailable credentials never imply analytical rejection. Credential references belong to an approved Source/endpoint, not a MonitoringProfile.
11. **Policy-routed qualification.** A preapproved, well-formed registry observation can be qualified deterministically without an LLM, provided all provider/record/identity-evidence gates pass; otherwise route to the existing ReconCoordinator or retain the candidate pending. Always persist qualification method, trusted policy/version, supporting evidence and outcome. A `ReconAssessment` is only produced by actual agent reconnaissance, never fabricated for registry decisions.
12. **No silent architecture replacement.** Preserve existing candidate lifecycle, `ReconCoordinator`, collection scheduling, ObjectStore content-addressing, Fake World, and evaluation boundaries. Amend the roadmap if necessary rather than redesigning implicitly.

## Planned capability flow

1. Structured registries (starting with RansomLook) and, later, collected-content discovery emit normalized **DiscoveryObservations** with locator, method, provider/source reference, timestamps, and evidence.
2. **SourceDiscoveryService** validates and deduplicates observations, reconciles known candidates/endpoints, and persists new `SourceCandidate` records. An unresolved source name without a concrete locator remains an unresolved reference, not an authorized crawl candidate.
3. A trusted **CandidateQualificationPolicy** routes admitted candidates: `REGISTRY_POLICY` can deterministically qualify eligible structured records with complete evidence; insufficient, ambiguous or contradictory records use `AGENT_RECON` via the existing ReconCoordinator, or remain pending. Both paths create a durable qualification decision; only actual agent reconnaissance creates a `ReconAssessment`. Neither path automatically promotes a candidate.
4. Reconnaissance preserves a separate, persistent access-readiness assessment. Sources requiring login without an authorized provisioned credential move to `CREDENTIALS_PENDING` instead of being rejected for lack of access. An operator provisions external-source accounts and credentials manually; the candidate may be qualified using available evidence or remain pending further reconnaissance.
5. Explicit promotion/approval creates a managed `Source`, `SourceEndpoint`, and `CollectionPolicy` as separately authorized steps.
6. **Existing SourceCollectionService** performs deterministic, policy-bounded collection using HTTPS/Tor transport capability added to the sandbox.
7. Ingestion/normalization/extraction/SourceAnalyst persist source-owned history; an independent **profile-matching** path evaluates evidence against MonitoringProfiles.
8. Profile-scoped programmatic operations address profiles by `monitoring_profile_id`. A dedicated correlation lookup resolves globally unique `correlation_id` to that UUID.

```text
Structured feeds ----+                               Existing source lifecycle
                     +--> DiscoveryObservation --> SourceCandidate --> QualificationPolicy
Collected references-+                                       |
                                          +------------------+----------------+
                                          |                                   |
                                   REGISTRY_POLICY                        AGENT_RECON
                                   (no LLM)                           (ReconCoordinator)
                                          +------------------+----------------+
                                                             |
                                                   QUALIFIED or pending
                                                             |
                                              explicit promotion
                                                             |
                                                             v
                                      Source + Endpoint + CollectionPolicy
                                                             |
                                                   Sandbox / HTTPS or Tor
                                                             |
                                           Content + Extraction + SourceAnalysis
                                                             |
                                      MonitoringProfile matching and result API
```

## Qualification routing — cross-PR v0.2 decision

**Principle:** registry provenance and structured metadata can be adequate to **qualify a candidate**, but must not be conflated with endpoint authenticity, reachability, authorization, or permission to collect. Do not require a model merely to repeat a well-established, policy-accepted classification.

A versioned, operator-controlled `CandidateQualificationPolicy` runs in trusted deterministic application code **after** discovery validation/reconciliation. It chooses exactly one path according to this decision matrix:

| Condition | Action | Decision provenance |
| --- | --- | --- |
| Provider on explicit trusted-adapter allowlist; feed acquired/parsed through approved adapter; locator normalized and permitted scheme; required source classification and identifiers present; record has durable provenance; no material source-identity contradiction; policy explicitly authorizes this record class | **Deterministic `REGISTRY_POLICY` qualification**; no LLM or required crawler reconnaissance | Provider identity, upstream record key/version, observed evidence references, normalized locator, trusted policy ID/version, rule IDs, evaluation time |
| Known provider but incomplete class/locator, ambiguous identity, disputed mirror claim, conflicting feeds, weak provenance, or record outside deterministic acceptance policy | **`AGENT_RECON`** via existing ReconCoordinator **when safe and authorized**, otherwise `RECONNAISSANCE_PENDING` | Decision to route/pending with reason and retained discovery observations; agent path uses its actual `ReconAssessment` |
| Invalid/unparseable/disallowed locator, unsupported scheme, or source with no resolvable endpoint | Reject invalid ingestion or retain unresolved reference as appropriate; **do not crawl or fabricate a qualified candidate** | Validation outcome/evidence; no invented endpoint |
| Known candidate/endpoint already reconciled | Reuse existing identity; update discovery/qualification evidence only as policy permits | Existing candidate/Source identity plus new evidence; no automatic duplication or promotion |

**Qualification record:** introduce an immutable, durable `QualificationDecision` (or an equivalent explicitly typed append-only record specified by PR 17) with method `REGISTRY_POLICY` or `AGENT_RECON`, candidate identity, outcome, evaluated timestamp, evidence references, applicable policy/provider ID and version, and optional actual `ReconAssessment` reference **only for** `AGENT_RECON`. A registry-path `QUALIFIED` candidate never acquires a fabricated `ReconAssessment`. If existing code assumes every `QUALIFIED` candidate has a `ReconAssessment`, extend the application/read models in PR 19 instead of emitting fake LLM outcomes. Persist the decision and the existing expected-state candidate transition/event atomically through versioned stored functions/UnitOfWork, with replay/race convergence.

**Boundaries:** deterministic qualification is **not** automatic Source promotion, endpoint approval, successful reachability validation, collection policy creation, or authenticated access. Public-source reachability can be checked separately in a permitted, sandboxed probe if required by downstream policy; it is not an LLM classification step and cannot widen crawl authority. A registry `requires_auth` claim may set evidence-backed `CREDENTIALS_PENDING` through trusted access policy and does not make credentials usable. Operators control which adapters/record classes are trusted and can revoke/disable deterministic qualification without rewriting immutable history. Agents cannot edit allowlists, policies or qualification records directly.

**Implementation ownership:** PR 17 defines the minimal qualification-decision domain and durable provenance contract; PR 18 supplies registry evidence but does not silently grant global trust; PR 19 implements policy routing, atomic qualification decisions, legacy reconnaissance integration, and fallback; PR 27 exercises both qualification paths, including no-agent assertions and negative/trust-revocation cases. No source discovery provider is implicitly authoritative solely because it is well known.

## Authenticated-source access readiness — cross-PR v0.2 decision

**Scope:** source/candidate authentication readiness is a separate orthogonal state, **not** another `CandidateStatus` or `SourceStatus`, and not part of MonitoringProfile identity. The precise persistence mapping (candidate versus managed Source, endpoint-specific overrides when different endpoints require different access) is finalized in PR 17's detailed design, without changing the v0.1 candidate lifecycle. Authentication requirements discovered during reconnaissance must be persisted, survive candidate promotion and retries, and be exposed for operator action.

| `AccessStatus` | Meaning | Collection eligibility |
| --- | --- | --- |
| `UNKNOWN` | Authentication needs have not been established | No authenticated collection authorization; public-only inspection can proceed under existing policy |
| `PUBLIC` | Approved endpoint is accessible without authentication | Eligible for unauthenticated collection when other policy gates pass |
| `CREDENTIALS_PENDING` | Authentication required; authorized credentials not yet provisioned and validated | Authenticated collection blocked; operator action required |
| `READY` | Source-scoped credentials are provisioned **and authentication was successfully validated** | Eligible for authenticated collection under explicit policy |
| `AUTH_FAILED` | Provided access no longer authenticates (expired/rejected/session invalid) | Authenticated collection suspended; bounded retries only, operator action required |
| `ACCESS_REVOKED` | Source access was deliberately disabled or authorization withdrawn | Collection forbidden until explicit operator reauthorization and validation |

- **Account creation is manual and external to Darkula.** Operators obtain access and provision secret references; Darkula does not create accounts, solve CAPTCHA/MFA automatically, procure access, or bypass restrictions. An account is an *external source credential*, not a Darkula user/account.
- **Discovery/recon:** structured registries and public inspection can indicate `requires_auth`, but a reported requirement is evidence to verify, not permission to log in. A useful candidate is not rejected merely for requiring credentials. Qualification using only public evidence is possible if sufficient; otherwise keep the existing retryable `RECONNAISSANCE_PENDING` lifecycle and independently mark `CREDENTIALS_PENDING`.
- **Access state and lifecycle are orthogonal.** Candidate eligibility, Source ACTIVE/INACTIVE, endpoint ACTIVE/INACTIVE, and CollectionPolicy authorization remain independent constraints. No new `CandidateStatus.CREDENTIALS_PENDING` or `SourceStatus.CREDENTIALS_PENDING`.
- **Credential ownership:** a Source/approved endpoint references an operator-provisioned secret; credentials do not belong to MonitoringProfiles. Different endpoint login requirements must not result in credential leakage across endpoints. `READY` requires a trusted successful authentication check; merely saving a reference leaves `CREDENTIALS_PENDING`.
- **Transitions:** `UNKNOWN` -> `PUBLIC` or `CREDENTIALS_PENDING` on verified evidence; `CREDENTIALS_PENDING` -> `READY` only after provisioning and validation; `READY` -> `AUTH_FAILED` on validated authentication failure; `AUTH_FAILED` -> `READY` after corrected access and successful validation; any active/pending state -> `ACCESS_REVOKED` by explicit operator revocation. Leaving `ACCESS_REVOKED` requires explicit operator reauthorization and revalidation. Public/protected reclassification must be backed by new observations and a trusted state transition.
- **Operator workflow:** persist state, reason, timestamps, and sanitized evidence; expose credentials-pending/failed/revoked views through operator API/CLI. Reconciliation and worker replays are idempotent, no endless authentication retries, and no automatic collection while blocked.
- **PR ownership:** PR 17 defines the access-state semantics and durable foundation; PR 19 integrates recognition, reconciliation, and pending-state transitions with candidate reconnaissance/admission; PR 26 implements the operator provisioning references, credential validation, session handling, failure/revocation handling and resumption gates. PR 27 tests the full lifecycle. Earlier PRs must never claim credentials are usable before PR 26.

## v0.2 acceptance scenario

1. From an allow-listed, machine-readable source registry, Darkula imports a new source locator with provider provenance and stable import identity.
2. Duplicate feed polls converge to the same candidate while preserving independent evidence observations.
3. An explicit qualification policy classifies a fully supported trusted registry record using `REGISTRY_POLICY` without agent/LLM access; an ambiguous or insufficiently supported record uses authorized ReconCoordinator/`AGENT_RECON` or remains pending. Both outcomes have durable method/evidence provenance; only agent inspection produces `ReconAssessment`. Explicit Source promotion remains separate.
4. A managed Source is collected through approved HTTPS or Tor transport with sandbox egress independently enforced.
5. Normalization, source-owned ObjectStore artifacts, extraction, relationship/geography resolution when available, and SourceAnalyst produce persistent evidence and assessment history.
6. An authenticated candidate discovered without credentials remains tracked as `CREDENTIALS_PENDING` and is never analytically rejected for that reason. When PR 26 is included, a controlled fixture proves operator-provisioned credentials, `READY` validation, failure/revocation suspension and authorized resume.
7. Two MonitoringProfiles independently match relevant observations, and results are retrieved by profile UUID while raw source content is collected once.
8. Replays, retries, source outages, rejected mirror assertions, policy changes, and aborted containers cannot create duplicate authoritative effects or expand permitted access.
9. The system produces useful, versioned telemetry and a documented report of evidence, safety tests, metrics and remaining deployment limitations.

## Explicit non-goals

- Multitenancy, users, user management, SSO, billing, reseller functionality, commercial/private collectors or Cyberinth product workflows.
- Rewriting ATI or developing a full threat investigation/SIEM platform.
- A comprehensive user-facing UI, broad messaging-platform harvesting, or a universal directory of all darknet services.
- Automatic acquisition of credentials, evasion of access controls, or unbounded downloading of data dumps.
- HA/distributed orchestration, exactly-once delivery guarantees, a global canonical entity graph, or a complete MISP/STIX/TAXII server.
- Silent changes to prior frozen migrations or v0.1 security invariants.

## Planning and change-control rules

- This is a **roadmap**, not a coding-agent implementation contract. Before starting PR 17 or any other PR, create a detailed plan compliant with [Detailed PR Plan Authoring Guide](DETAILED_PR_PLAN_AUTHORING_GUIDE.md), grounded in fresh main (domain, repositories/stored functions, adapter/SPI, config/composition, tests and security).
- One dominant architectural concern per PR; stop instead of improvising if upstream schema, provider permissions, sandbox restrictions or existing invariants make the plan invalid.
- Each PR must include an explicit test matrix, security/failure coverage, documentation changes and acceptance criteria; do not declare a workstream delivered until validated on the agreed environment.
- Treat roadmap P0/P1 as implementation priority, **not current completion state**. Any material reordering, P1 deferral, or change to the shared-artifact/profile-path decision requires explicit documentation review.

## Codegrinder execution ownership

Codegrinder is an external development orchestrator, never a Darkula runtime dependency. PRs 17–20 are trusted merged historical work and must not be reconciled, imported, or executed as Codegrinder PRs. The Phase 2 file owns the executable PR definitions. PLAN, REPLAN, REVIEW and BLOCKER agents are read-only; CODE alone edits approved files. Codegrinder owns worktree/Git publication, verification, CI and merge. The effective authoring guide is the Darkula-specific `docs/DETAILED_PR_PLAN_AUTHORING_GUIDE.md`. No uncertain security or architectural choice may be invented by a coding agent.

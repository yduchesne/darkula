# Darkula v0.2 — Phase 1: Completed Historical PRs

> **Completed historical baseline, trusted without Codegrinder reconciliation.** The original Darkula PRs 17–20 were merged before Codegrinder integration. Phase 1 is a historical record only; the executable unfinished work starts in [Phase 2](ROADMAP_V02_PHASE_2.md). Shared cross-phase architectural decisions are preserved in [V02_ARCHITECTURE_DECISIONS.md](V02_ARCHITECTURE_DECISIONS.md).

| Roadmap item | Merged GitHub PR |
| --- | --- |
| PR 17 — Discovery foundation | [#26](https://github.com/yduchesne/darkula/pull/26) |
| PR 18 — Structured registry ingestion | [#27](https://github.com/yduchesne/darkula/pull/27) |
| PR 19 — Candidate reconciliation and qualification | [#28](https://github.com/yduchesne/darkula/pull/28) |
| PR 20 — Controlled real-world HTTPS crawling | [#29](https://github.com/yduchesne/darkula/pull/29) |

**Known readiness gap:** Offline PR20 testing and GitHub CI passed, but the separately operator-approved live L20-01–L20-05 smoke cases were not run. This does not re-open accepted historical PRs, but it must not be misrepresented as proven live readiness.

## PR 17 — Discovery domain and provenance persistence (P0) — completed

### Status
completed

**Depends on:** completed v0.1. **Dominant concern:** normalize and persist discovery without attempting to browse.

> **Delivered:** immutable `DiscoveryObservation` (bounded enums, semantic replay tuple/digest, conflict-on-payload-change), deterministic I/O-free HTTP(S)/onion locator normalization, additive migration `0009_discovery_foundation.sql` with new versioned stored functions, `DiscoveryRepository`/`AccessRepository`/`QualificationRepository` through the existing UnitOfWork, in-memory parity fakes, `SourceDiscoveryService.ingest` (no candidate creation), orthogonal `CREDENTIALS_PENDING` evidence for already-existing candidates, and the atomic/immutable qualification decision + candidate event/status primitive. Scope note: ingest produces **zero** candidate lifecycle effects; PR 19 owns admission/reconciliation and trusted qualification policy. Live registry ingestion, crawling, credential provisioning, and MonitoringProfiles remain out of scope.

- Introduce a minimal versioned, provider-neutral discovery observation contract: asserted locator, normalized locator, source kind hint, observed/discovered timestamps, origin reference, provider identity, provenance/evidence, and confidence/validation status where meaningful.
- Distinguish a source-locator observation from a source-name-only reference. Preserve unverified classifications as claims.
- Define independent `AccessStatus` semantics and persist source/candidate access requirements/readiness and their provenance, without overloading v0.1 candidate/source statuses. Plan the candidate-to-managed-Source handoff and endpoint-specific access differences; credential secret resolution is not part of PR 17.
- Add durable provenance/observation persistence through existing UnitOfWork and *additive* versioned PostgreSQL migration/functions; do not edit migrations `0001`–`0008`.
- Define `SourceDiscoveryService` interface and provider adapter boundary. Avoid a generic workflow engine or a second candidate/recon model.
- Enforce URI normalization/validation, bounded field lengths, source type validation, canonical time handling, deterministic replay/idempotency, and safe storage of provider metadata.
- Define a separate immutable `QualificationDecision` contract with `REGISTRY_POLICY` / `AGENT_RECON` method, outcome, candidate ID, evidence references, policy/provider ID and version, and optional **actual** `ReconAssessment` linkage (agent path only). Design additive stored-function persistence to support an atomic qualification decision plus candidate event/status transition; do not create a second `ReconAssessment` type.

**Acceptance:** immutable qualification decisions preserve method/evidence/policy versions without fabricated agent assessments; duplicate observations replay without duplicate canonical candidate effects; recorded authentication requirements can persist as `CREDENTIALS_PENDING` independently of candidate status; distinct provider evidence remains retained; a name-only reference cannot trigger crawling; malformed/malicious URLs and source records fail safely; PostgreSQL and in-memory tests agree on identity/provenance semantics.

**Out of scope:** external feed network access, candidate promotion policy, crawling, MonitoringProfiles.

## PR 18 — Structured registry ingestion and RansomLook adapter (P0) — completed

### Status
completed

**Depends on:** PR 17. **Dominant concern:** ingest an allowed external registry into the common contract.

- **Delivered:** a bounded, provider-neutral one-shot polling/import path and one concrete RansomLook adapter over the documented, currently permitted anonymous read-only REST/JSON surfaces (`GET /api/groups`, `GET /api/group/{name}`).
- The adapter is fixed-origin, GET-only, redirect-denying, credential-free, and bounded (response bytes, JSON depth, index/locations/requests, timeout, one retry, 429 cooldown). It projects only `slug`/`fqdn`/`updated`/`private`; screenshots, source HTML, scraper settings, metadata, posts, and availability flags are never persisted or logged.
- Polling uses a deterministic bytewise keyset cursor over the sorted index and a durable PostgreSQL compare-and-swap checkpoint (`registry_poll_checkpoint`). The cursor advances only after every accepted observation for the entry committed; partial failures keep the cursor and safely replay. 429/404/5xx/timeouts are bounded and observable, and concurrent CAS losers never overwrite the winner.
- Provider record identity/revision, Darkula observation identity, and checkpoint position remain distinct; changed safe fields create a new immutable observation version, and a same-key payload difference is a conflict rather than an overwrite.
- Deterministic Fake World source-registry fixtures exercise all operational logic in CI; real provider calls are opt-in only.

**Acceptance (reconciled to the implemented architectural boundary):** reproducible import from fixture to persistent **`DiscoveryObservation` records and durable poll checkpoints**; repeated polling is idempotent across restarts; changed/missing fields do not destroy history; rate limits and provider outages are bounded and observable; zero `SourceCandidate`/source/endpoint/policy/run/outbox effects. Candidate creation/reconciliation remains **PR 19**.

**Live status:** anonymous read-only contract and CC BY 4.0 attribution are documented; the live `/api/group/{name}` response was not independently confirmed from the authoring environment. Live execution stays default-off and requires explicit operator opt-in (`--live` plus both enable flags).

**Out of scope:** a general MISP/STIX/TAXII platform, crawling candidate URLs, credentialed clandestine access.

## PR 19 — Candidate reconciliation, deduplication and admission (P0) — completed

### Status
completed

**Depends on:** PRs 17–18. **Dominant concern:** reason deterministically about known candidate and endpoint identity.

> **Delivered:** additive migration `0011_candidate_admission.sql` (admission ledger, normalized-locator slot, exact endpoint-match evidence, six versioned stored functions); `AdmissionRepository`/`PostgresAdmissionRepository` through the existing UnitOfWork; `CandidateAdmissionService` one-shot and bounded batch admission; deterministic exact-string reconciliation against `SourceEndpoint.uri` and `SourceCandidate.entrypoint`; bounded read-only possible-alias suggestions; `CandidateQualificationService` with the fixed default-deny `candidate-qualification`/`v1` `RANSOMLOOK_LOCATION_V1` rule; and provenance-aware `ReconCoordinator` integration that replaces (never duplicates) its final transition with the PR 17 atomic `AGENT_RECON` decision when a trusted admission context is supplied. Admission performs no network/LLM/crawler work and creates no Source, endpoint, policy, run, outbox record, promotion, or credential; auth-required claims record `CREDENTIALS_PENDING` only. Legacy `reconnoiter(candidate_id)` behavior is unchanged. Narrow documented limitation: only exact raw-text equality with an already normalized observation locator is an authoritative legacy match; a nonmatch is not proof of a different Source. Real HTTPS/Tor crawling (PR 20/21), promotion, credential provisioning (PR 26) and MonitoringProfiles remain out of scope.

- Define canonical locator normalization and candidate semantic keys without assuming one URL equals one Source.
- Reconcile new observations against candidate entrypoints and managed SourceEndpoints; record possible aliases/mirrors as **evidence-backed suggestions**.
- Repeated/multiple feed observations can enrich history; they must not silently promote a candidate, merge Sources, or rewrite Source identities.
- Implement a deterministic, versioned `CandidateQualificationPolicy` and routing decision matrix: accept only explicitly allowed registry adapters/record classes with complete metadata, normalized locator and durable evidence, with no conflicting identity claims; otherwise route to existing `ReconCoordinator` under authorization or remain pending. Do not invoke an LLM in the `REGISTRY_POLICY` success path.
- Preserve the existing `ReconCoordinator` for agent-assisted cases and persist `AGENT_RECON` decisions with references to genuine `ReconAssessment` records. The `REGISTRY_POLICY` path persists its own decision and the existing `QUALIFIED` candidate transition/event without inventing `ReconAssessment` rows.
- Commit qualification decision plus expected-state event/status transition atomically and idempotently via existing UnitOfWork and additive stored-function contracts. Reconcile consumers that assume all qualified candidates have agent assessments.
- Define explicit admission criteria/queueing to either qualification path, with limits and failure/retry behavior; keep final authorization with trusted application logic.
- When structured or recon evidence indicates a login gate, persist `CREDENTIALS_PENDING` while retaining candidate lifecycle status; qualify based on sufficient public evidence or remain `RECONNAISSANCE_PENDING` for further authorized inspection. Never reject solely because credentials are absent.

**Acceptance:** deterministic acceptance of a trusted, complete registry record performs zero agent/LLM calls, persists a `REGISTRY_POLICY` decision and `QUALIFIED` event without a fake `ReconAssessment`; ambiguous/conflicting/unknown records route to authorized agent reconnaissance or remain pending; provider disablement/revocation prevents new policy qualification; decision/transition replay/races converge, distinct claimed mirrors stay unmerged unless approved, known endpoints do not spawn duplicate source collection, rejected/inaccessible candidates retain auditable history, and an authentication-gated candidate is retained in `CREDENTIALS_PENDING` without an automatic `REJECT`.

## PR 20 — Controlled real-world HTTPS crawling (P0) — completed

### Status
completed

**Depends on:** v0.1 sandbox/crawler. **Dominant concern:** add a separate operator-approved real-network capability without relaxing Fake World isolation.

> **Delivered:** an explicit, default-off public-HTTPS path reusing `CrawlerController`, `CrawlerRuntime` and `PodmanSandbox`. Each authorized execution provisions one fresh internal-only network and a dedicated CONNECT gateway attached separately to the Darkula-owned `darkula-live-egress` network. The trusted controller enforces the global switch, exact-origin allowlist, per-call `PublicHttpsGrant`, path prefix and hard live budgets before any Podman work; Chromium performs every request through the gateway with full request/WebSocket interception; the gateway resolves the exact approved FQDN afresh, vets every A/AAAA answer, dials only the selected numeric IPv4 and never inspects TLS. Legacy v1 Fake World behavior, `darkula-intg` and the v1 JSON protocol are byte-for-byte unchanged; v2 is live-only. CI performs zero public network requests. Tor/onion transport (PR 21), recursive discovery (PR 22), authenticated sessions (PR 26) and Source promotion remain out of scope.

- Introduce narrowly scoped HTTPS destination authorization and network egress enforcement; handle DNS rebinding, IP-classification/private/link-local/metadata access, redirect chains, proxy configuration, and TLS/certificate failures.
- Preserve same-origin/allowed-path/budget checks in the trusted controller **and** independent sandbox network restrictions.
- Reuse `CrawlerController`, `CrawlerRuntime`, and `PodmanSandbox`; no direct HTTP/browser access from an agent or trusted app path.
- Add explicit opt-in integration with harmless, controlled public endpoints; default CI remains local Fake World.

**Acceptance:** an approved public endpoint is collected end-to-end, and cross-origin redirects, rebinding, forbidden networks, time/resource violations, and cancellation fail closed without sandbox escape or credential leakage. **Offline acceptance is delivered and gated in CI (U20/I20); operator-approved live L20 evidence is separate and was not required for the offline suite.**

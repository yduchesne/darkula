# Darkula v0.2 — Phase 2: Codegrinder Execution Roadmap

version: 2
roadmap-revision: darkula-v02-phase2-r1
base-branch: main
command-timeout-seconds: 7200
merge-mode: auto
required-checks:
- Quality gates
- Security gates
- Integration gates (Podman PostgreSQL + Redpanda)

## D21-A: Tor and onion authorization contracts (P0)

### Status
pending

### Goal
Create narrowly scoped Tor/onion locator, origin, allowed-path and request-budget contracts using existing CrawlerController, CrawlerRuntime and PodmanSandbox. Validate v3 .onion locators, reject invalid/ambiguous hosts and URL encoding, and define default-off operator authorization and backward-compatible runtime protocol. Pure policy only: no actual Tor transport, onion fetch, general proxy, or new agent tool. Preserve existing Fake World v1 and public HTTPS v2 boundaries.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- none

### Acceptance
- Exact explicit Tor origin/path grants are required; unsafe hosts, malformed URLs, userinfo, encoded bypasses and clearnet fallback are rejected pre-sandbox.
- Resource ceilings, redirect boundaries, unsupported auth and default-disabled state are deterministic and tested.
- Existing isolated and HTTPS modes and golden runtime protocol tests remain unchanged; CI issues zero live network calls.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D21-B: Isolated Tor transport and onion crawler (P0)

### Status
pending

### Goal
Implement the D21-A authorization using per-execution sandboxed crawler and a controlled Tor/SOCKS egress topology. Restrict the browser to a private gateway; no direct clearnet or host DNS, and never attach the crawler to an unrestricted network. Implement bounded proxy negotiation, retries, circuit failure, cancellation and owned-resource cleanup; deny cross-host redirects. Provide deterministic fake Tor/proxy integration using real Podman; live onion smoke requires separate operator approval and remains out of CI.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D21-A

### Acceptance
- An approved local fake-onion fixture can be crawled end-to-end through the real isolated network topology.
- Proxy bypass, clearnet fallback, DNS leaks, wrong destination, host/private/metadata reachability and unauthorized redirects fail closed.
- All retries/timeouts, request and page budgets and owned cleanup are bounded and tested; no live onion CI requests.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D22-A: Bounded out-of-origin hyperlink observation (P0)

### Status
pending

### Goal
Extend the existing crawler/runtime/normalization boundary to retain observed external links as inert, bounded, provenance-bearing data. Preserve the authorized navigation origin: external links are **never followed** and cannot expand network grants. Define deterministic URL normalization, source-page/content identity, anchor context, safe output bounds, compatibility with v1/v2 and new Tor protocol. No SourceDiscoveryService admission or persisted candidate effects in this PR.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D21-B

### Acceptance
- A cross-origin link produces a bounded observed reference with source-page provenance and no additional fetch.
- Unsafe schemes, userinfo, malformed, encoded, reserved/metadata or excessive references cannot grant navigation.
- Fake World fixtures and protocol regression tests prove capture without live calls or a second crawler.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D22-B: Durable link provenance and discovery admission (P0)

### Status
pending

### Goal
Bridge the D22-A inert link references through existing SourceDiscoveryService, immutable DiscoveryObservation and CandidateAdmissionService without duplicating those components. Persist bounded source-to-source reference claims, provenance and idempotent fan-out using short UnitOfWork transactions and new versioned stored functions if required. Deduplicate/loop-suppress exact evidence, never equate mirror names, automatically promote sources, or crawl newly observed URLs.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D22-A

### Acceptance
- One observed external hyperlink creates an auditable observation/admission without a destination fetch.
- Repeat and concurrent delivery converge; provenance survives duplicates, cycles and ambiguous mirror claims.
- Real PostgreSQL and Fake World tests prove bounded fan-out and no automatic source authorization/promotion.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D24: MonitoringProfile domain, identity and persistence (P0)

### Status
pending

### Goal
Introduce a reusable MonitoringProfile with generated UUID monitoring_profile_id, bounded name, typed optional entity definitions and globally unique correlation_id (UUID-string generated if absent). Enforce uniqueness atomically and race-safely with versioned PostgreSQL stored functions/repositories and UnitOfWork; expose application-level create/update/read and correlation-resolution contracts. Do not add accounts, tenants, profile matching or an HTTP server. Keep existing SourceAssessment profile identity distinct.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D22-B

### Acceptance
- UUID identity and global correlation ID uniqueness are enforced with deterministic conflict/replay behavior.
- Real PostgreSQL and fake parity tests cover concurrent creation, updates, validation and lookup.
- No source collection, new account/tenant, duplicate source artifact or reinterpretation of SourceAssessment profiles.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D25-A: Versioned provenance-backed profile matching (P0)

### Status
pending

### Goal
Implement deterministic, bounded entity matching over already-persisted normalized and extracted observations plus relevant SourceAssessment data. Specify exact matching decisions and versions in the approved plan; persist immutable match evidence linked to content/source/extractor spans via existing repository/UnitOfWork and versioned stored-function patterns. Two profiles must share one source crawl without collection duplication or profile-specific copies of content-addressed raw artifacts. No API endpoint yet.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D24

### Acceptance
- One crawl independently supplies distinct explainable matches to two profiles.
- Every result has profile UUID, policy/version and durable evidence provenance; replay/concurrency converge.
- Source-owned content-addressed artifacts remain shared; matching cannot authorize crawling or create accounts.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D25-B: Programmatic profile management and result retrieval (P0)

### Status
pending

### Goal
Expose minimal bounded programmatic create/update/read/lookup and profile-scoped match retrieval on the existing application services and composition. All profile operations use monitoring_profile_id UUID, except explicit correlation_id resolution. Define versioned DTOs, pagination, failure/idempotency rules, and operator deployment-perimeter requirements. Do not invent a public Internet endpoint, authentication/user system or new API framework; STOP if the available programmatic integration boundary cannot meet the contract.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D25-A

### Acceptance
- Profile reads and updates use UUIDs, exact correlation resolution and bounded pagination/errors.
- Match retrieval is explainable, immutable and read-only with no duplicate crawling or shared artifact rewriting.
- No accounts, tenants or implicit public network service; Fake World vertical slice covers two distinct profile results.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D23: Evidence-grounded semantic source references (P1)

### Status
pending

### Goal
Recognize indirect source mentions without direct links via existing LlmClient structured extraction and exact span grounding; persist only source-reference claims supported by immutable content evidence. Names, aliases and replacements remain unresolved unless validated through existing deterministic admission. Resist prompt injection and preserve Fake World truth isolation. No fabricated URLs/endpoints, agent browsing, source promotion or policy changes.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D22-B
- D25-B

### Acceptance
- Every semantic claim anchors to an exact source span, evidence ID and extractor/model version.
- Ambiguous names cannot create artificial endpoints or egress grants.
- Fake World evaluation includes repeated mentions, aliases, multilingual wording, false positives and hostile prompt text.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-A: Operator credential references and access contracts (P1)

### Status
pending

### Goal
Establish operator-managed source/endpoint-scoped credential references, trusted secret resolver SPI and AccessStatus persistence without passing actual secrets to crawlers. Preserve CREDENTIALS_PENDING independently of SourceCandidate status; provisioning alone never grants READY. Persist only safe references, audited revisions and expiry/revocation metadata with immutable versioned stored functions and validation. No account creation, login, session handling or web authentication yet.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D21-B
- D23

### Acceptance
- Only opaque secret references and sanitized access evidence are persisted; no secret bytes in logs/events.
- Provisioning does not imply READY; wrong Source/endpoint, stale revisions and cross-scope references fail closed.
- Unit and real PostgreSQL tests cover races, missing secret resolver and revocation without real credentials.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-B: Sandboxed login and trusted session validation (P1)

### Status
pending

### Goal
Extend authorized crawler/sandbox execution to support one-run, source-scoped credential delivery after trusted resolution, limited login attempts and positive validation in synthetic Fake World sources. Scope the session/cookies to the exact SourceEndpoint and enforce Tor/HTTPS egress restrictions independently. Only a verified validation may set READY. No automatic registration, purchasing, CAPTCHA/MFA bypass, or external credential use in CI.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D26-A

### Acceptance
- Controlled synthetic login succeeds only for approved matching source, endpoint and secret reference.
- No credential, cookie, session or secret value leaks to other sources, models, DataStream, ObjectStore or telemetry.
- Expiry, rejection, redirects, cancellation, wrong-scope secrets and bounded retries fail closed on real Podman.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-C: Authentication revocation, failure and resume gates (P1)

### Status
pending

### Goal
Complete the AccessStatus state machine and collection admission gates: CREDENTIALS_PENDING to READY after trusted validation; READY to AUTH_FAILED on rejection/expiry; ACCESS_REVOKED blocks all collection until explicit operator reauthorization and revalidation. Update existing CollectionScheduler/Worker, SourceCollectionService and durable outbox policies with bounded retries, sanitized failures, concurrency and recovery. Never auto-reactivate revoked access.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D26-B

### Acceptance
- AUTH_FAILED suspends protected collection with finite attempts and durable sanitized evidence.
- ACCESS_REVOKED cannot self-reactivate after stale jobs, retries or restart.
- Operator reauthorization and successful revalidation permit bounded resumption; no cross-source secret/session leakage.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D27-A: End-to-end v0.2 Fake World integration (P0)

### Status
pending

### Goal
Build reproducible integrated acceptance across existing discovery, qualification, authorized promotion, sandboxed HTTPS/Tor collection, normalization, extraction, SourceAnalyst and two MonitoringProfiles. Use real PostgreSQL, Redpanda/outbox and Podman with deterministic Fake World external boundaries. Trusted registry qualification must issue zero ReconAgent calls; ambiguous/untrusted observations use authorized genuine ReconCoordinator or stay pending. Verify auth pending/validated/revoked and retry/concurrency. Do not invent a second promotion mechanism; STOP on missing authorization design.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D22-B
- D25-B
- D23
- D26-C

### Acceptance
- Real-boundary Fake World vertical slice reaches two distinct profile results from one source crawl.
- Trusted deterministic qualification has no agent invocation; ambiguous/untrusted provenance remains review/pending or genuine authorized recon.
- Source promotion, replay, outbox, cancellation, access-state and immutable provenance are asserted without live providers.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D27-B: Adversarial hardening and v0.2 release qualification (P0)

### Status
pending

### Goal
Finalize security, replay/concurrency/cancellation, authorization and credential redaction qualification; measure reproducible discovery precision/yield, duplicate rates, latency and per-source collection costs without inventing universal thresholds. Update readiness and user docs with independently verified behavior and honest gaps. Real L20 public HTTPS and Tor smoke are separately operator-approved; absent approval means NOT_RUN, never a fabricated pass or live-readiness claim. STOP on unqualified release-critical contracts.

**Binding constraints:** PRs 17–20 are trusted completed historical prerequisites, not Codegrinder entries. Read `docs/ROADMAP_V02_PHASE_1.md`, `docs/V02_ARCHITECTURE_DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `AGENTS.md` and Darkula's selected authoring guide. Planning, re-planning, blocker and review stages are read-only. The coding agent must not edit this roadmap or improvise on unapproved security/architectural decisions: STOP instead. No live public/Tor requests are authorized by normal CI or checks.

### Dependencies
- D27-A

### Acceptance
- QA, security and real-Podman integration gates all pass in the appropriate topology.
- Adversarial DNS/redirect/Tor isolation, replay, stale work, secret handling and cleanup are independently tested.
- Recorded metrics and release documentation distinguish offline acceptance from live readiness; unrun L20/Tor cases remain explicitly NOT_RUN.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- migrations/**
- scripts/**
- config/**
- README.md
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/OBSERVABILITY.md
- docs/*OPERATIONS.md
- docs/*ACCESS*.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check


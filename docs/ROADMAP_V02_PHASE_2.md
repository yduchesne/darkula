# Darkula v0.2 — Phase 2: Codegrinder Execution Roadmap

version: 2
roadmap-revision: darkula-v02-phase2-r5
base-branch: main
command-timeout-seconds: 7200
merge-mode: auto
required-checks:
- Quality gates
- Security gates
- Integration gates (Podman PostgreSQL + Redpanda)

## DPOD-FIX-A: Isolate integration Podman from development and legacy resources (P0)

### Status
pending

### Goal
Give `./build.sh --intg` and its child processes a single, explicitly selected, reusable rootless Podman test store. Prove the boundary before the first service start or cleanup, including on a host whose ordinary store contains an old PostgreSQL volume or run-labeled containers without a manifest. Leave the ordinary store and manual service commands alone. Implement the [isolation contract and decision matrix](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md#corrective-prerequisites) on the current base. Use the existing real services, port mappings and Fake World suite. Do not depend on files or state from the suspended worktree.

### Dependencies
- none

### Acceptance
- A host-scoped nonblocking lock and verified test-store identity precede any mutation. Every shell, Python, pytest, nested Podman and cleanup path stays in the same scope. Ambiguous configuration, shared paths, remote connections, unavailable rootless operation, occupied host ports or lost isolation stop safely. No default-store fallback or per-attempt store growth is possible.
- Existing inactive resources outside the proven test boundary can coexist with a complete real integration run. Active conflicts still fail. Inside the boundary, this first increment admits only clean service slots. Preserve unexpected occupants, including tokenless volumes, without attaching to them. Failed preflight never arms legacy destructive cleanup.
- Agents can run deterministic tests with fake Podman and port probes. Independent VERIFY exercises real rootless isolation on the supported host, including Podman 4.9.3 compatibility, two successive invocations, nested clients, an externally held lock, port conflict, and two controlled stores with same-name sentinels. No operator data serves as a negative control.
- The new isolation gate emits the binding private check evidence and proves no change to sentinel identities, data or attachments, including after failed setup. Limit changes to the sandbox adapter to forwarding and verifying the selected test context. Preserve existing manual start/stop/clean behavior and all integration assertions. Document setup, capacity cost and safe refusal in testing and operations guidance.

### Allowed Paths
- build.sh
- scripts/**
- src/darkula/infrastructure/sandbox/podman.py
- tests/**
- docs/TESTING.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: bash scripts/qualify-v02-podman-isolation.sh
- host-only: ./build.sh --intg
- git diff --check

## DPOD-FIX-B: Persist run ownership and recover abandoned test resources (P0)

### Status
pending

### Goal
Give the isolated harness one durable run registry, resource identity model and recovery path shared by integration and qualification. Implement the [recovery rules](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md#corrective-prerequisites) in the actual service and test lifecycles on the merged base. A killed test, failed service start or failed cleanup must leave enough trusted evidence for safe reconciliation on the next invocation. Keep filesystem ObjectStore teardown and final combined qualification with DPOD-A.

### Dependencies
- DPOD-FIX-A

### Acceptance
- Persist a private store-bound manifest and lease before provisioning, then durable creation intent and identity for each temporary container, network and volume. Include short-lived test and qualification resources. Use full immutable IDs where provided and a fresh per-volume `darkula.volume.instance` token. Validate exact names, expected labels, scope, use references and owner liveness immediately before each mutation.
- Preflight automatically recovers provably abandoned runs under the same lock, including after worktree changes, partial creation and interrupted cleanup. Repeated recovery is idempotent. Missing, malformed, mismatched or active ownership evidence never permits adoption, deletion or relabeling. Keep the manifest until final exact absence is verified.
- Reuse the same implementation for service startup, teardown and recovery. Check real Podman 4.9.3 inspect and existence semantics. Distinguish absence from command failure, timeouts, unsupported metadata, replacement, an in-use network, stopped container references and a mounted volume. Preserve PR20-F1 containment and manual resources.
- Real rootless tests inject interruptions at durable boundaries and verify recovery from a fresh process without manual removal. Include post-create/pre-confirm interruption, death with a live child, restart with fresh runtime state, concurrent admission, repeated cleanup, incomplete inventory, and a replacement under the same name. Each refusal proves no unsafe side effect. Keep deterministic negative controls in QA and private result evidence for the real gate.

### Allowed Paths
- build.sh
- scripts/**
- src/darkula/infrastructure/sandbox/**
- tests/**
- docs/TESTING.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: bash scripts/qualify-v02-podman-isolation.sh
- host-only: bash scripts/qualify-v02-podman-recovery.sh
- host-only: ./build.sh --intg
- git diff --check

## DPOD-FIX-C: Make integration failures diagnosable and qualification self-cleaning (P0)

### Status
pending

### Goal
Make the integration runner and qualification harness use the merged isolation and recovery contracts. Preserve the initiating failure, each cleanup result and final inventory in independent sanitized evidence. Close the failure classes behind PostgreSQL and observability startup failures, nested integration exit 2, failed interrupted-run recovery and the next run's unknown-resource stop. Use the [case and result contract](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md#corrective-prerequisites) and real local services. Do not assume that an assertion proves a missing prerequisite.

### Dependencies
- DPOD-FIX-B

### Acceptance
- Replace suppressed integration teardown errors with independent bounded outcomes. Retain component, phase, safe cause, exit/timeout and whether provisioning or tests ran. Distinguish failed inspection from absence and readiness failure from an assertion. Attempt every independent safe cleanup, preserve the original error, verify final inventory and fail on any mandatory failure.
- The qualification parent owns exact fixtures and cleanup even when a child exits unexpectedly or a recovery assertion fails. Use separate child evidence directories, lease handoff and deterministic synchronization. Never hold a lock needed by the child. Prove actual recovery before fallback cleanup. A fallback cannot convert a failed case to success.
- Exercise normal real integration, PostgreSQL and observability startup failures, combined primary/cleanup failures, mid-run termination and an interrupted qualification parent. Assert the intended fault occurred, collect the matching child result, and run a subsequent clean integration without manual repair. Negative cases cannot leave untracked containers, volumes, networks, leases or stale control state.
- Check the complete version-1 result mapping, redaction, unsafe artifact paths and nested-result integrity with deterministic tests and real host evidence. A reproducible harness defect routes to TEST_FAILURE, a demonstrated prerequisite failure to ENVIRONMENT_FAILURE, and uncertain identity or evidence to UNKNOWN. Preserve all original DPOD-A gates for final integration.

### Allowed Paths
- build.sh
- scripts/**
- tests/**
- config/observability/**
- docs/TESTING.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: bash scripts/qualify-v02-podman-isolation.sh
- host-only: bash scripts/qualify-v02-podman-recovery.sh
- host-only: bash scripts/qualify-v02-podman-failures.sh
- host-only: ./build.sh --intg
- git diff --check

## DPOD-A: Reliable Podman and integration ObjectStore teardown (P0)

### Status
SUSPENDED

### Goal
Repair Darkula's existing rootless Podman test infrastructure so cleanup failures cannot be silently ignored. Replace the `./build.sh --intg` trap's suppressed `|| true` teardown contract with authoritative preservation of BOTH primary test status and each cleanup result; any test or mandatory cleanup failure must make the final check nonzero with sanitized diagnostics. Add bounded run-scoped identity, verified exact-owned resource tracking, safe detection and reconciliation of provably abandoned test resources, and a host-level concurrency/lease contract that refuses active or ambiguous cleanup. Reuse `scripts/darkula_crawler.sh`, `scripts/darkula_postgres.sh`, `scripts/darkula_redpanda.sh`, `scripts/darkula_observability.sh`, the PR20-F1 PodmanSandbox ownership/cleanup guarantees and existing Fake World harness. **Also repair filesystem-backed integration ObjectStore cleanup:** the existing real-artifact vertical slices use `LocalFileObjectStore(tmp_path / "objects")`, which is outside Podman and not guaranteed to be deleted after a successful test run. Introduce an isolated, manifest/lease-bound, test-run-owned local ObjectStore root and shared pytest fixture; adapt existing real-artifact integration slices to use it rather than relying on pytest temporary-path retention. Enforce safe per-test teardown and an integration EXIT fallback, verify exact absence, and recover only provably abandoned run-owned roots on a later preflight. Never delete development `var/darkula/objects`, a production store, other tests' directories, or remote S3/R2 buckets. Preserve persistent operator-managed resources and avoid any global prune. Detailed design, failure classification, allowed recovery and STOP rules are binding in [the projected Podman resource-management architecture](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md). Deliver two separately independently verifiable host-only qualification scripts: `scripts/qualify-v02-podman-teardown.sh` and `scripts/qualify-v02-objectstore-teardown.sh`, with sanitized Codegrinder `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` evidence.

### Dependencies
- DPOD-FIX-C

### Acceptance
- Failed testing or failed cleanup always results in a failed integration gate; both failure classes and cleanup results remain independently diagnosable without exposing sensitive data.
- Normal runs remove every exact-owned temporary Podman container, network and data volume **and** every test-run-owned filesystem ObjectStore directory, with verified absence; no orphan is silently pronounced clean.
- Interrupted-run recovery deletes only resources with verified exact Darkula ownership and provably abandoned run identity; active, foreign and ambiguous resources are preserved with explicit failure.
- Repeated and concurrent runs remain safe under a host-scoped lock/lease; all real-ObjectStore integration slices use an isolated, bounded per-run test root and never the development/production root; v1/PR20 isolation, cleanup containment and Fake World tests remain green.
- The declared host-only Podman teardown qualification executes real rootless Podman negative controls (test failure, cleanup failure, interrupted run, foreign/active resources, return codes) and emits sanitized valid evidence.
- A distinct host-only ObjectStore teardown qualification proves per-test cleanup, assertion/setup failures, forced cleanup failures, crash-orphan recovery, foreign/active/symlink-root protection, dev/production root non-interference and complete removal of test artifact bytes; all mandatory cases emit sanitized valid evidence.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- config/**
- pyproject.toml
- build.sh
- docs/ARCHITECTURE.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/PRODUCTION_READINESS.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/**

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- host-only: bash scripts/qualify-v02-podman-teardown.sh
- host-only: bash scripts/qualify-v02-objectstore-teardown.sh
- git diff --check

## DPOD-B: Bounded Darkula Podman image reclamation and disk-budget guard (P0)

### Status
pending

### Goal
Implement explicitly scoped, ownership-verified Darkula image and storage accounting that prevents repeated local/Codegrinder tests from exhausting the host disk **without pruning other projects' resources**. Report rootless Podman graphroot free space, exact owner-verified Darkula containers/networks/volumes/images, pinned images, and known-versus-unknown image/layer/cache attribution. Add immutable ownership labels to Darkula-built images and an exact-ID bounded selective reclamation of unused, nonpinned, proven Darkula-built image IDs with no container reference. Preserve pulled third-party images and all active/pinned images; on a shared store do NOT perform global builder/system pruning, and mark unattributable cache as unreclaimable safely. A dedicated Darkula-only Podman store may support separate operator-approved cache maintenance only after exact storage isolation is verified. Add a configurable host reserve and budget check that refuses further builds/provisioning if safe free space is insufficient after permitted reclamation; no fallback deletion outside ownership. Reuse DPOD-A run locks and avoid Codegrinder fixture dependencies. Binding design and STOP matrix are in [the projected Podman resource-management architecture](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md). Implement `scripts/qualify-v02-podman-storage.sh` as a host-only real-Podman gate with sanitized Codegrinder result evidence.

### Dependencies
- DPOD-A

### Acceptance
- Safe accounting distinguishes Darkula-attributable disk use from unknown/shared Podman space and never invents reclaimable bytes for shared layers.
- The default reclamation path removes only verified unused unpinned Darkula-built images by exact ID, and never deletes pinned/runtime, used, external, unowned or ambiguous resources.
- Unattributable build cache on shared storage is reported and left untouched; no `podman system prune`, globally scoped image/volume prune or unscoped builder prune is executed.
- A configured minimum filesystem reserve and project budget reject further provisioning on insufficient safe capacity with actionable bounded diagnostics; retries do not consume more space without an intervening safe change.
- Rootless-Podman host-only storage qualification proves safe bounded reclamation, adverse ownership/races, foreign-resource preservation, low-disk refusal, no leak, and valid `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` evidence.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- crawler-runtime/**
- build.sh
- docs/ARCHITECTURE.md
- docs/SECURITY.md
- docs/TESTING.md
- docs/PRODUCTION_READINESS.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/**

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- host-only: bash scripts/qualify-v02-podman-storage.sh
- git diff --check

## D21-A: Tor/onion URL and per-crawl authorization contracts (P0)

### Status
pending

### Goal
Establish a default-disabled, exact-origin v3 onion grant and parser, authorized scheme/port/allowed-path, browser request/redirect ceilings and bounded protocol identity. Implement deterministic validation before Podman provisioning, compatible with the delivered Fake World v1 and HTTPS v2 paths. Define explicit trusted controller, runtime and sandbox validation responsibilities. Do not implement an actual Tor daemon, shared service or proxy connection. Use the binding projected Tor and system design; no model/registry record may approve a crawl.

**Architectural contract:** [projected TOR_TRANSPORT.md](architecture/phase2/TOR_TRANSPORT.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- DPOD-B

### Acceptance
- Exact operator-granted v3 onion origin, path and finite budget pass both trusted controller and runtime contract validation.
- Invalid onion format, userinfo, ambiguous encoding/URL authority, unexpected scheme/port, redirect and default-off states are rejected before any host network access.
- Existing Fake World v1 and public HTTPS v2 request/result and security boundaries remain unchanged; negative tests prove no grant expansion.
- Unit and integration tests exercise controller/runtime policy independently of a real Tor proxy; no live Tor or Internet requests.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D21-B: Shared Tor service and isolated gateway topology (P0)

### Status
pending

### Goal
Implement a persistent, managed Tor-service lifecycle and durable guard-state ownership, a private SOCKS access network, and per-execution fresh CONNECT/SOCKS gateway with no clearnet route. The Tor service may establish relay egress; the gateway must reach only that service and the crawler only its internal gateway. No host-published SOCKS or container socket. Build rootless Podman ownership/readiness/cleanup logic reusing PR20's bounded exact-resource patterns. Provide a deterministic test-only SOCKS relay fixture; do not implement Chromium-to-Tor request routing in this PR.

**Architectural contract:** [projected TOR_TRANSPORT.md](architecture/phase2/TOR_TRANSPORT.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D21-A

### Acceptance
- Network graph proves crawler has no Tor-service/public route and gateway has no direct clearnet route or host port.
- Tor managed service retains correctly scoped state across runs while ephemeral crawler/gateway resources are independent.
- Missing/foreign/unready Tor or network, failed SOCKS handshake, stop/rm failure and cancellation fail closed with bounded exact-owned cleanup.
- Real-Podman integration uses a fake external SOCKS relay, not actual Tor relays, and proves no unauthorized routes.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D21-C: Tor browser/runtime routing and isolation qualification (P0)

### Status
pending

### Goal
Wire the approved D21-A origin/path/budget grant through the real crawler/Chromium and D21-B private gateway. Use a unique per-crawl SOCKS authentication identity with Tor IsolateSOCKSAuth, pass .onion names to SOCKS without clearnet resolution and refuse cross-origin redirects, side-channel requests, proxy bypass and protocol downgrades. Exercise the full real-Podman/browser topology against deterministic Fake World onion/SOCKS fixtures. Preserve PR20 HTTPS and v1 Fake World modes; operator live onion smoke stays opt-in and outside default CI.

**Architectural contract:** [projected TOR_TRANSPORT.md](architecture/phase2/TOR_TRANSPORT.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D21-B

### Acceptance
- Two concurrent executions use distinct SOCKS authentication identities and cannot share browser/gateway state.
- Real Chromium can collect an approved simulated onion fixture only through the restricted private gateway; invalid redirects/requests fail closed.
- No host DNS resolution, direct HTTP(S) fallback, unrelated addresses, metadata access, ambient proxies, unbounded retries or silent Tor downgrade.
- Failure, timeout, cancellation and cleanup are verified in real Podman with deterministic offline fixtures; live Tor acceptance remains NOT_RUN unless separately approved and executed.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D22-A: Inert cross-origin hyperlink capture (P0)

### Status
pending

### Goal
Extend delivered crawler/runtime contracts to return bounded cross-origin hyperlink references solely as untrusted inert evidence with exact originating page/content identity and context. Define stable extraction ordering and strict sizes; do not follow these links, alter any granted origin/path, persist observations or create candidates. Reuse current navigation interception and production normalization contracts, preserving existing Fake World and public HTTPS/Tor version compatibility.

**Architectural contract:** [projected SOURCE_DISCOVERY.md](architecture/phase2/SOURCE_DISCOVERY.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- none

### Acceptance
- Out-of-origin hyperlinks in synthetic pages are emitted with bounded exact provenance and no extra navigation or outbound connection.
- Malformed/unsupported/credential-bearing URLs and excessive links cannot become authorized destinations.
- Rendering, protocol bounds and output versions preserve completed Phase 1 behavior and any delivered Tor contract.
- Negative fixture proves a page-supplied URL cannot expand browser or gateway permission.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D22-B: Durable provenance for observed source links (P0)

### Status
pending

### Goal
Persist D22-A inert cross-source references through the existing immutable DiscoveryObservation/SourceDiscoveryService boundary. Add new versioned PostgreSQL functions and repository contracts only where existing APIs cannot hold exact origin content evidence. Preserve separate originating Source, endpoint, content and occurrence provenance; store bounded canonical values and deterministic replay identities. Do not admit candidates, create operator actions, resolve mirrors, fetch links or promote Sources in this PR.

**Architectural contract:** [projected SOURCE_DISCOVERY.md](architecture/phase2/SOURCE_DISCOVERY.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D22-A

### Acceptance
- A real PostgreSQL vertical slice preserves origin page/Source/evidence and distinct occurrences even for identical target URIs.
- Replay and races converge without duplicating authoritative observations or overwriting original evidence.
- Content-addressed ObjectStore dedup never merges link-observation provenance.
- No destination network access, new candidate, Source, endpoint, collection policy or operator action is created by this step.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## DOP-A: Durable operator-action request and decision contracts (P0)

### Status
pending

### Goal
Implement typed OperatorActionRequest/Decision domain records, single-source/endpoint target revisions, safe action vocabulary and bounded immutable evidence, with versioned PostgreSQL stored functions, repository/UnitOfWork and deterministic fake parity. Define PENDING, AWAITING_VERIFICATION, COMPLETED, REJECTED, SUPERSEDED and EXPIRED and a unique outstanding dedup key. Provide atomic compare-and-swap transitions and immutable history; no CLI, notification consumer, automatic approval or domain promotion yet. Preserve absence of Darkula user/tenant accounts.

**Architectural contract:** [projected OPERATOR_ACTIONS_AND_PROMOTION.md](architecture/phase2/OPERATOR_ACTIONS_AND_PROMOTION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- none

### Acceptance
- Concurrent create/replay returns one outstanding request for the same exact action, target and revision; distinct evidence remains distinct.
- One immutable decision wins a concurrent approve/reject race; stale/revoked/expired request cannot become COMPLETED.
- AWAITING_VERIFICATION does not grant access or imply a completed external task; secret/content fields are rejected.
- Real PostgreSQL function and fake-repository parity tests cover transitions, idempotency, race, target ownership and sanitization.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## DOP-B: OperatorActionService, local CLI and durable notifications (P0)

### Status
pending

### Goal
Implement bounded typed OperatorActionService list/show/approve/reject/fulfill/verification operations over DOP-A, plus a local operator CLI with no implicit network listener. Emit an IDs-only operator.action_required outbox record in the same UnitOfWork as new request creation and reuse the existing DataStream/outbox publisher. Make notification delivery optional and non-authoritative; permission is supplied by trusted deployment context, not an unauthenticated operator string. Define an action-specific transactional handler registry which defaults to rejecting unsupported domain effects: PROMOTE_CANDIDATE and ACTIVATE_COLLECTION cannot be marked COMPLETED before DPM-A/B register verified handlers. Expose safe pending counts and accurate status/revision diagnostics. Do not automatically approve or implement Source promotion in this PR.

**Architectural contract:** [projected OPERATOR_ACTIONS_AND_PROMOTION.md](architecture/phase2/OPERATOR_ACTIONS_AND_PROMOTION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- DOP-A

### Acceptance
- CLI and Python service query pending work with stable ordering, pagination, target evidence and safe bounded output.
- Requests survive restarts/outbox loss; repeated notifications never duplicate requests or grant decisions.
- An approval path cannot trust caller-supplied actor labels as authentication, transition a stale request or finalize a request whose domain-effect handler is not implemented.
- No passwords, raw hostile content, vault tokens or unrestricted URLs appear in CLI output/outbox/telemetry; no user-account system.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D22-C: Bounded link admission and actionable identity review (P0)

### Status
pending

### Goal
Route D22-B already-persisted source-link references through existing CandidateAdmissionService and versioned qualification policy, retaining exact origin evidence, bounded fan-out/cycle suppression and candidate/Source identity separation. When a genuine identity or mirror conflict needs human judgment, create a typed, deduplicated RESOLVE_IDENTITY_CONFLICT operator-action request through DOP-B. Never auto-crawl a link or infer Source alias/merge from URL equality or LLM text.

**Architectural contract:** [projected SOURCE_DISCOVERY.md](architecture/phase2/SOURCE_DISCOVERY.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D22-B
- DOP-B

### Acceptance
- An admitted reference creates a candidate/ledger event and retains source evidence with zero external navigation.
- Reprocessing/retries and loops remain bounded, deterministic and deduplicated without suppressing distinct provenance.
- Conflicting mirror/identity claims remain pending with one durable operator action; no automatic merge or Source promotion.
- Real PostgreSQL and Fake World integration verifies transactional rollback, races and no inferred egress permissions.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## DPM-A: Atomic qualified-candidate promotion (P0)

### Status
pending

### Goal
Create SourcePromotionService over qualified candidate and trusted completed PROMOTE_CANDIDATE operator decision, with durable candidate-to-Source link and exact approved endpoint associations. Recheck candidate status and target/revision authorization in one short UnitOfWork; atomically create managed Source, approved endpoints, PROMOTED candidate event/status, operator decision/effect, or return original identity for valid replay. All new Source and endpoints start INACTIVE. Do not create/activate a collection policy or call crawler/Tor/LLM.

**Architectural contract:** [projected OPERATOR_ACTIONS_AND_PROMOTION.md](architecture/phase2/OPERATOR_ACTIONS_AND_PROMOTION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- DOP-B
- D22-C

### Acceptance
- Unapproved, pending, rejected, stale, already-rejected or ambiguous candidates cannot be promoted.
- One authorized approval commits Source + approved endpoint identities + linkage + PROMOTED status/event + decision atomically.
- Replays/concurrent promotes converge or fail typed without duplicate Source/mirror identity; rollback leaves no partial Source.
- New Source/endpoints remain INACTIVE, no schedule/outbox work or network call occurs.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## DPM-B: Independent endpoint and collection-policy activation (P0)

### Status
pending

### Goal
Implement separate trusted ACTIVATE_COLLECTION approval to select managed Source/endpoint IDs, exact transport/origin/path/budgets and bounded schedule, creating/editing an initially inactive CollectionPolicy before activating it only after fresh authorization. Source/endpoint activation, policy status and current credential access remain independent gates. Reuse CollectionScheduler/Worker current-policy and endpoint validation; no implicit collection on promotion or operator notification. Preserve source-owned run/event/outbox identities and no unauthorized live egress.

**Architectural contract:** [projected OPERATOR_ACTIONS_AND_PROMOTION.md](architecture/phase2/OPERATOR_ACTIONS_AND_PROMOTION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- DPM-A

### Acceptance
- A promoted Source does not crawl until separately approved Source/endpoint/CollectionPolicy activation.
- Only explicitly approved endpoints belonging to the Source can become active, with bounded exact transport grants and schedule.
- Credential-pending or revoked access never becomes eligible for authenticated scheduling via activation alone.
- Activation races/replays and revocation fail closed; no run created before all current authorization gates.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D24: MonitoringProfile domain and persistence (P0)

### Status
pending

### Goal
Introduce MonitoringProfile with internal UUID, bounded name, versioned optional entity-interest definitions and globally unique caller correlation ID (UUID string generated if missing). Enforce idempotent create/update/read and correlation->UUID lookup with real PostgreSQL stored functions/repository, Domain/UnitOfWork and fake parity. Identity is independent of Source, candidate and existing SourceAssessment profile/version; no matching engine, HTTP server, user or tenant.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- none

### Acceptance
- UUID identity and globally unique correlation ID are atomic across concurrent creates and collision retries.
- Typed profile definitions validate bounds, updates, concurrency/revision and deterministic lookup in Postgres and fakes.
- Multiple profiles may refer to the same Source/evidence without owning/duplicating collection.
- No HTTP listener, account, tenant, SourceAssessment identity change or profile matching is added.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D25-A: Bounded deterministic MonitoringProfile matching rules (P0)

### Status
pending

### Goal
Implement the approved deterministic, explicit versioned matching algorithm over existing normalized content and extracted entities/SourceAssessment references, returning typed evidence-grounded match candidates without durable match persistence yet. Define exact match semantics, negative cases, multiple interests, bounds, ordering, and version identity before coding; reuse existing extraction and no new LLM/collector. One source crawl must be reusable by many profiles.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D24

### Acceptance
- Matching produces stable bounded evidence references and matching-rule/version for equal source content and profile revision.
- Multiple profiles have independent positive/negative matches without triggering additional Source crawling.
- Unsupported span/ambiguous input/oversize cases reject deterministically rather than inventing evidence.
- Unit and Fake World tests distinguish positive matches from plausible false positives and scope leakage.

### Allowed Paths
- src/**
- tests/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D25-B: Immutable profile-match persistence and replay (P0)

### Status
pending

### Goal
Persist D25-A evidence-grounded match decisions with distinct profile UUID, content/source/extractor identity, matching-rule/version and provenance, using versioned PostgreSQL functions and UnitOfWork. Immutable append-only results, no writing shared raw bytes and no DB transaction across ObjectStore or LLM I/O. Handle repeat events, concurrent profile evaluations and profile revisions without double storing or losing historical decisions. No Python public API in this PR.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D25-A

### Acceptance
- Real PostgreSQL matches retain exact Source/content/extraction evidence and rule/version across reads.
- Duplicate event replay returns original record; concurrent writes converge with immutable past profile revisions.
- Two profiles matching one source have distinct results but no duplicated source-owned ObjectStore bytes or crawls.
- Failures roll back atomically; results never grant browsing or promote a Source.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D25-C: Public typed asynchronous Python MonitoringProfile API (P0)

### Status
pending

### Goal
Expose an in-process, typed async Python application API delegating to D24/D25-B profile services for create/update/get/list, globally unique correlation resolution and bounded evidence-backed match retrieval. All ordinary calls use monitoring_profile_id UUID, with correlation_id only for an explicit resolution method. No HTTP server, user system, tenant, global side effect on import, new web framework or duplicated business logic. Future transport adapters reuse these services.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D25-B

### Acceptance
- Python API can create/query/update profiles and retrieve paginated evidence-backed matching results deterministically.
- Ambiguous/missing profile, invalid UUID/correlation, stale revision, paging bounds and conflicts produce typed safe errors.
- Importing the package creates no listener, network, credentials or background task; test profile independence.
- No HTTP adapter, user account or other-language transport is required for v0.2.

### Allowed Paths
- src/**
- tests/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- README.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D23: Grounded semantic source-reference recognition (P1)

### Status
pending

### Goal
Use existing FakeLlmClient/LlmClient structured extraction for aliases, renamed forums, unlinked names and possible replacement Source references, anchored to exact observed text spans and immutable source evidence. Persist only grounded bounded non-authorizing reference claims; do not fabricate locators, SourceEndpoints, approvals or identity merges. Add adversarial Fake World evaluation and explicit prompt-injection/leakage negative tests; model outputs never set permissions. No dependency on MonitoringProfile API.

**Architectural contract:** [projected SOURCE_DISCOVERY.md](architecture/phase2/SOURCE_DISCOVERY.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D22-C

### Acceptance
- Every semantic reference has verified exact source span, evidence/revision and model/extractor version.
- Unresolvable name-only or unsupported alias stays pending and never gains an invented URL or crawler grant.
- Fake World evaluates repeated names, multilingual claims, false positives and prompt injection with hidden truth isolated.
- Existing candidate qualification and Source authorization rules remain authoritative; no extra browsing tool is created.

### Allowed Paths
- src/**
- tests/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-A: External SecretResolver and scoped reference contract (P1)

### Status
pending

### Goal
Implement a provider-neutral, trusted external SecretResolver SPI supplied by the embedding operator and fail-closed production configuration, plus typed opaque credential-reference metadata scoped to one approved managed Source/SourceEndpoint. Integrate durable PROVISION_CREDENTIALS request and access-readiness evidence without storing any secret bytes in PostgreSQL, events or model context. Provisioning alone remains CREDENTIALS_PENDING. No sandbox secret injection, login or vendor vault requirement yet.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- DOP-B
- DPM-B

### Acceptance
- Only opaque references/scope/revision/expiry-safe metadata persist; secret values, vault tokens and cookies are excluded.
- Missing resolver, unknown Source/endpoint, wrong scope and stale/revoked reference fail closed.
- Manual external provisioning can move a request to AWAITING_VERIFICATION but cannot make access READY.
- Real PostgreSQL tests and deterministic FakeResolver prove no tenant/account/vault coupling.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-B: Just-in-time per-crawl secure credential delivery (P1)

### Status
pending

### Goal
Extend trusted collection controller/Sandbox execution to retrieve only the approved SourceEndpoint secret through external SecretResolver just before one authorized execution. Deliver only bounded execution-specific authentication material to a fresh crawler with verified source/endpoint/policy scope, never a vault client or master token. Keep public HTTPS/Tor default-deny egress, path and request limits; fail closed on missing secrets, revoked scope, cancellation, cross-Source attempts. No login/session validation or READY transition in this PR.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D26-A
- D21-C

### Acceptance
- Exactly one approved execution receives the minimal matching scoped secret; another Source/endpoint cannot reuse it.
- No credential or vault handle appears in logs, telemetry, artifacts, DataStream, persistent run snapshot or model prompts.
- Public HTTPS/Tor isolation, origin/path, output and cancellation constraints remain active; no unsandboxed fallback.
- Real Podman with synthetic Fake World secrets verifies delivery and redaction; no actual external accounts.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-C: Bounded synthetic login and trusted session validation (P1)

### Status
pending

### Goal
Implement bounded approved endpoint login/session handling within the isolated crawler, using Fake World authenticated-source cases and explicit typed proof of successful validation. Respect manual CAPTCHA/MFA and external account provisioning: never solve/bypass them. Bind session/cookies to exact SourceEndpoint, keep short TTL and finite attempts, deny redirect leaks, expiration and cross-Source reuse. Return secret-free structured validation evidence; do not implement full access-state machine/revocation logic yet.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D26-B

### Acceptance
- Controlled Fake World approved login succeeds with independently verifiable outcome; rejected/expired/MFA-required cases do not fabricate success.
- Sessions remain scoped to exact authorized SourceEndpoint and one disposable execution unless a separately approved safe mechanism exists.
- Timeout, retry, redirect, cancellation, unexpected browser output and redaction cases pass in real Podman.
- Default CI uses fake accounts; no live source credential provider, Tor relay or public login endpoint.

### Allowed Paths
- src/**
- tests/**
- crawler-runtime/**
- scripts/**
- pyproject.toml
- uv.lock
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/FAKE_WORLD.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-D: AccessStatus transitions, revocation and reauthorization (P1)

### Status
pending

### Goal
Implement durable trusted access-state lifecycle using existing AccessStatus and evidence with current Source/endpoint scope: UNKNOWN/PUBLIC/CREDENTIALS_PENDING/READY/AUTH_FAILED/ACCESS_REVOKED. READY requires D26-C independent validated success; AUTH_FAILED suspends access; ACCESS_REVOKED demands a new approved REAUTHORIZE_ACCESS request and fresh validation. Use immutable versioned PostgreSQL functions with expected-state CAS, audited transitions and no implicit rollback of revocation. Scheduler/worker enforcement is D26-E.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D26-C
- DOP-B

### Acceptance
- Provisioning is not READY and only validated current credentials can move CREDENTIALS_PENDING/AUTH_FAILED to READY.
- ACCESS_REVOKED cannot self-reactivate through stale decisions, retries or new evidence without operator reauthorization.
- Revocation/revalidation races converge atomically; each transition has bounded immutable sanitized evidence.
- Real PostgreSQL and Fake World tests cover rejection, expiration, current scope and replay.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D26-E: Access-aware scheduler/worker gating and bounded recovery (P1)

### Status
pending

### Goal
Integrate current AccessStatus and Source/endpoint authorization into CollectionScheduler, CollectionWorker and SourceCollectionService admission/execution; suspend protected work on pending, failed or revoked access and prevent old policy snapshots from bypassing new denial. Apply bounded retries, durable sanitized failure codes, interrupted-run recovery and operator-approved revalidation resume. Retain transactional outbox, lease/occurrence idempotency and no DB transaction across external I/O.

**Architectural contract:** [projected MONITORING_AND_ACCESS.md](architecture/phase2/MONITORING_AND_ACCESS.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D26-D
- DPM-B

### Acceptance
- Pending/failed/revoked SourceEndpoint never starts authenticated collection, even with stale queued run or retried message.
- Revocation during admission/running cannot create new unauthorized credentials or scheduled work; failure/cleanup is durable.
- Corrected operator provisioning plus reauthorization/validation allows safe resumed work without duplicating occurrences.
- PostgreSQL/Redpanda/Fake World tests exercise real worker leases, replay, retries, cancellation and no secret leaks.

### Allowed Paths
- src/**
- tests/**
- migrations/**
- scripts/**
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D27-A: Discovery-through-promotion Fake World vertical slice (P0)

### Status
pending

### Goal
Build an independently verifiable real-boundary Fake World flow from approved synthetic registry through DiscoveryObservation, policy-routed qualification with zero ReconAgent calls for trusted evidence, or genuine authorized recon/pending for ambiguous evidence, through durable operator-action queue to approved Source promotion and separately approved collection activation. Exercise real PostgreSQL and outbox, source identity, exact events and notification/dedup; do not perform unauthorized live network or real external account operations.

**Architectural contract:** [projected FAKE_WORLD_QUALIFICATION.md](architecture/phase2/FAKE_WORLD_QUALIFICATION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D22-C
- DPM-B
- D23

### Acceptance
- Trusted registry observation yields verified REGISTRY_POLICY decision, distinct Source state, operator request and approved promotion/activation.
- Untrusted/ambiguous observations route to legitimate ReconCoordinator/pending, not invented ReconAssessment or permissions.
- Duplicate/racing observations, stale approvals, identity conflicts and outbox replays cannot duplicate Source or start a crawl.
- Production application, repository, PostgreSQL and notification boundaries (not fake internal services) execute in Fake World tests.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- build.sh
- pyproject.toml
- uv.lock
- crawler-runtime/**
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D27-B: Collection-through-profiles Fake World vertical slice (P0)

### Status
pending

### Goal
Build the complementary real-boundary Fake World flow from approved Source activation to restricted HTTPS/onion gateway, actual Chromium/Podman collection, normalization/SourceAnalyst and two MonitoringProfile match results through the public Python API. Exercise synthetic credential-pending/valid/expired/revoked cases and preserve one shared Source collection. Use real PostgreSQL/Redpanda plus fake external HTTPS/SOCKS/secret/model boundaries only.

**Architectural contract:** [projected FAKE_WORLD_QUALIFICATION.md](architecture/phase2/FAKE_WORLD_QUALIFICATION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D27-A
- D25-C
- D26-E
- D21-C

### Acceptance
- One approved crawl supplies two independent evidence-backed profile matches without duplicated source crawl or ObjectStore source bytes.
- Both HTTPS and simulated onion traffic traverse real sandbox/gateway topology with no default live Internet/Tor egress.
- Authenticated Fake World source pending/validated/failed/revoked cases respect separate operator and runtime gates.
- Replay/cancellation and inherited v1 Fake World/Phase 1 regressions pass real integration.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- build.sh
- pyproject.toml
- uv.lock
- crawler-runtime/**
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- git diff --check

## D27-C: Adversarial Phase 2 security, concurrency and recovery (P0)

### Status
pending

### Goal
Qualify cross-component attack/error cases over actual application boundaries: hostile registry/HTML/LLM injection, mirror identity conflicts, stale approval and revocation races, wrong credential scope, fake SOCKS bypass/DNS leakage, resource cleanup, outbox duplication and crash/recovery. Define independent negative oracles and deterministic fault injection; no real protected sources. Add a host-only real-service adversarial qualification script retaining sanitized CODEGRINDER_CHECK_ARTIFACT_DIR/result.json evidence. Do not change implemented feature contracts to make tests pass.

**Architectural contract:** [projected FAKE_WORLD_QUALIFICATION.md](architecture/phase2/FAKE_WORLD_QUALIFICATION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D27-B

### Acceptance
- Adversarial tests exercise real affected application, persistence and Podman paths rather than fake downstream internals.
- No attempted unauthorized source promotion, network expansion, cross-source secret or stale approval succeeds.
- Crash/retry/replay races preserve exactly-once domain effects despite at-least-once messages.
- Approved host-only qualification executes all declared cases with valid evidence and no ignored failures or leaked resources.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- build.sh
- pyproject.toml
- uv.lock
- crawler-runtime/**
- docs/FAKE_WORLD.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/CONFIGURATION.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/architecture/phase2/**
- docs/TESTING.md
- docs/SECURITY.md
- docs/V02_ARCHITECTURE_DECISIONS.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- host-only: bash scripts/qualify-v02-podman-teardown.sh
- host-only: bash scripts/qualify-v02-podman-storage.sh
- host-only: bash scripts/qualify-v02-objectstore-teardown.sh
- host-only: bash scripts/qualify-v02-phase2-adversarial.sh
- git diff --check

## D27-D: Offline release qualification and canonical-document merge (P0)

### Status
pending

### Goal
Produce final, evidence-backed functional v0.2 acceptance: deterministic Fake World precision/yield/duplicate/mirror and latency/cost benchmarks without invented universal targets; run complete mandatory QA/security/integration and D27-C adversarial matrix. Record explicit PASS/FAIL/NOT_RUN for live HTTP/Tor tests, which require separate operator-approved milestone and are not required to mark functional v0.2 complete. Reconcile verified delivered architecture into the canonical docs (architecture, domain, security, config, Fake World, testing, evaluations, readiness and README); archive/mark superseded Phase 2 projected-only design to avoid competing current descriptions. Do not edit the executable roadmap or claim production readiness without evidence. Implement a host-only complete offline qualification script with CODEGRINDER_CHECK_ARTIFACT_DIR/result.json receipts.

**Architectural contract:** [projected FAKE_WORLD_QUALIFICATION.md](architecture/phase2/FAKE_WORLD_QUALIFICATION.md) and [phase2/SYSTEM_DESIGN.md](architecture/phase2/SYSTEM_DESIGN.md) are **projected binding design**, not current behavior. Historical PRs 17–20 are accepted completed work. Reuse the existing production architecture, and produce a detailed deterministic plan using Darkula's configured authoring guide. STOP if a necessary material design/authorization decision is not covered by the approved contracts; no coding-agent invention, weakened negative gates, arbitrary crawling, or manual roadmap edits. PLAN/REPLAN/REVIEW/BLOCKER are read-only; Codegrinder owns Git, independent VERIFY, hosted CI and merge. Use the existing Fake World and real infrastructure for offline acceptance; any real HTTPS/onion/provider test requires separate explicit operator approval.

### Dependencies
- D27-C

### Acceptance
- Every mandatory local QA/security/real-service integration and adversarial/offline qualification gate passed on a stable final candidate.
- Controlled Fake World metrics and baseline methodology are reproducible, cite exact runs and never fabricate acceptance thresholds.
- Canonical documentation reflects only implemented, verified Phase 2 behavior; projected-only text is removed/reconciled or explicitly archived.
- Historic L20 live and new Tor live smoke status remains truthful PASS/FAIL/NOT_RUN and cannot gate offline functional release or imply production readiness.

### Allowed Paths
- src/**
- tests/**
- scripts/**
- build.sh
- pyproject.toml
- uv.lock
- .github/workflows/ci.yml
- README.md
- AGENTS.md
- docs/ARCHITECTURE.md
- docs/DOMAIN_MODEL.md
- docs/SECURITY.md
- docs/CONFIGURATION.md
- docs/FAKE_WORLD.md
- docs/TESTING.md
- docs/EVALUATIONS.md
- docs/PRODUCTION_READINESS.md
- docs/HTTPS_EGRESS_OPERATIONS.md
- docs/CODEGRINDER.md
- docs/architecture/phase2/**
- docs/OBSERVABILITY.md
- docs/V02_ARCHITECTURE_DECISIONS.md

### Checks
- ./build.sh --qa
- host-only: ./build.sh --sec
- host-only: ./build.sh --intg
- host-only: bash scripts/qualify-v02-podman-teardown.sh
- host-only: bash scripts/qualify-v02-podman-storage.sh
- host-only: bash scripts/qualify-v02-objectstore-teardown.sh
- host-only: bash scripts/qualify-v02-phase2-adversarial.sh
- host-only: bash scripts/qualify-v02-phase2-offline.sh
- git diff --check


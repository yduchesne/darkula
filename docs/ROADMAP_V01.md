# Darkula v0.1 Roadmap

> **Status: complete.** PRs 1–16 are recorded as delivered against the v0.1 scope and synthetic Fake World integration. v0.1 completion does **not** mean production readiness or live Tor collection. For the successor, see the [completed v0.2 Phase 1 history](ROADMAP_V02_PHASE_1.md) and the [Codegrinder-executable Phase 2 roadmap](ROADMAP_V02_PHASE_2.md).

This roadmap sequences the architecture established by PR 1. PR boundaries after PR 1 are planning targets and may be refined by detailed plans and fresh-main review.

## PR 1 — Architecture and engineering foundation
Create AGENTS.md and the v0.1 architecture/domain/testing/evaluation/observability/configuration/Fake World/security documentation. No production code or detailed persistence schema.

### Status — delivered

## PR 2 — Project/tooling and foundational contracts
Establish Python project/tooling/CI and core typed contracts/value objects. Introduce initial SPI definitions for LlmClient, DataStream, ObjectStore, persistence boundary, and agent observability without premature provider coupling. Establish OTEL helper/decorator conventions and configuration skeleton.

### Status — delivered

PR 2 was implemented from `.plans/DARKULA_PR_2_DETAILED_PLAN.md` (commit baseline: PR 1 documentation set). Delivered: Python 3.14/uv/hatchling project, Ruff/strict mypy/pytest/coverage/pre-commit/PR CI, `src/darkula` package with `domain/identifiers.py`, the `app/` contracts (`llm.py`, `data_stream.py`, `object_store.py`, `persistence.py`, `agent_observability.py`), `config/settings.py` skeleton, `telemetry/decorators.py` contract, the contract test matrix, and `docs/DETAILED_PR_PLAN_AUTHORING_GUIDE.md`. No infrastructure adapter (Redpanda, PostgreSQL, S3/R2, LangChain/LangSmith/Langfuse, crawler) was introduced.

## PR 3 — Configuration, observability, and test fakes
Implement Pydantic Settings layering/profile/empty-env semantics, composition foundation, FakeLlmClient, FakeDataStream, InMemory/LocalFile ObjectStore baseline, and OTEL testable instrumentation primitives.

### Status — delivered

PR 3 was implemented from `.plans/DARKULA_PR_3_DETAILED_PLAN.md` (commit baseline: `09d856ab4e30ed02b543791b8c788cbeaecfc208`). Delivered: full layered TOML settings resolution in `config/` + `darkula/config/loader.py` with env-last precedence and redacted diagnostics; `darkula/testing/` FakeLlmClient + FakeDataStream; `darkula/infrastructure/object_store/` InMemoryObjectStore + LocalFileObjectStore (root-confined, streaming); OTEL SDK-backed `traced`/`timed`/`counted` with `attributes`/`tracing`/`metrics`/`setup` support modules and in-memory telemetry tests; and the narrow `darkula/composition.py` that fails fast on unavailable production drivers. No real infrastructure, no `--intg`, no OTLP exporters/Collectors.

## PR 4 — Source domain and persistence foundation
Implement SourceCandidate, event history, Source, SourceEndpoint, reconnaissance/assessment domain records and initial PostgreSQL persistence SPI/adapter. Detailed schema and migration plan must be designed from fresh main.

### Status — delivered

PR 4 was implemented from `~/Downloads/DARKULA_PR_4_DETAILED_PLAN.md` (commit baseline: `028f012aa0d799e8de930c147fd4489f939075a6`). Delivered: executable source-domain model (`domain/source.py`) with frozen enums/identity/time/JSON validation; aggregate-oriented repository contracts exposed through the existing `UnitOfWork`; versioned PostgreSQL schema + `*_v1` stored functions in `migrations/0001_initial.sql` (production SQL lives only in DB artifacts; repository Python carries only stored-function invocations); async PostgreSQL `PostgresDarkulaSpi`/`PostgresUnitOfWork`/repositories/mapping/errors with bounded, no-leak errors and cancellation-safe transactions; `PersistenceError` subtypes; database settings/composition; Darkula-owned Podman PostgreSQL pinned at `docker.io/library/postgres:18.2` published exactly `35432:5432`; `./build.sh --intg` + integration CI job; migrations tooling; unit + real-PostgreSQL test matrices (domain D*, UoW U*, mapping/errors M*, migrations P*, candidate C*, source S*, transactions T*, vertical slice). No Redpanda/outbox/crawler/collection/agent/extraction, no ORM.

## PR 5 — DataStream/Redpanda and reliable messaging
Implement producer/consumer DataStream semantics, Redpanda adapter, message envelope/versioning/correlation, idempotency foundations, transactional outbox, retries/failure semantics, and OTEL propagation/metrics. Use ATI as an implementation reference after inspecting its fresh main.

### Status — delivered

PR 5 was implemented from `~/Downloads/DARKULA_PR_5_DETAILED_PLAN.md` (commit baseline: `f058e3a...`). Delivered: `RedpandaDataStream` implementing the existing `DataStream` (aiokafka behind the boundary); deterministic versioned wire codec (envelope v1, canonical UTF-8 JSON, strict bounded rejection); publish routing keys + W3C trace headers, per-lane high-water acknowledgements, poll-never-acks, malformed-record bounded failure; transactional outbox + durable processed-message tables and stored functions in `migrations/0002_message_outbox.sql` (outbox append/claim/mark-published, atomic check+record idempotency, explicit lease/attempt retry state); `OutboxRepository`/`ProcessedMessageRepository` through the existing UnitOfWork; bounded `OutboxPublisher` (claim -> commit -> publish outside the transaction -> mark -> commit, partial acceptance fails closed); `ReliableConsumer` primitive (effect + marker + outgoing outbox atomic; ack only after commit; cancellation safe); typed Redpanda settings/composition (production driver, never silent fake); OTEL spans/counters/durations for datastream/outbox/consumer with bounded labels and header-based trace propagation; Darkula-owned Podman Redpanda at `docker.io/redpandadata/redpanda:v24.3.8` published exactly `39092:9092` with the same fail-closed ownership lifecycle as PostgreSQL; `./build.sh --intg` provisions PostgreSQL + Redpanda; real vertical slices V1–V5 including the PR 5B real-Podman PostgreSQL container/volume ownership regression; unit matrices DS1–DS16, O1–O12, C1–C10, I1–I10, and telemetry emission. No crawler/Fake World/collection/recon/extraction/agent work was introduced.

## PR 6 — Fake World foundation
Implement scenario/truth model and first realistic forum source with deterministic fixtures/rendering sufficient for crawler and recon tests.

### Status — delivered

PR 6 was implemented from `~/Downloads/DARKULA_PR_6_DETAILED_PLAN.md` (commit baseline: fresh main including GitHub PR #12). Delivered: `darkula/testing/fake_world/` (identifiers, model, truth, rendering, traceability, registry, scenarios/blackgate_v1) with canonical `blackgate-core` v1; immutable scenario/identity/version models with cross-reference validation at construction (FW1–FW10); independent `FakeWorldTruth` (actors/aliases/organizations/locations/relationships/events, hidden-alias and private-sale truth-only facts) (G1–G5); realistic BlackGate forum archetype (4 boards, aliases/reputation, paginated thread, registration/login gating with deterministic request-count session expiry, quotes/edits/deletions/reposts, multilingual content, one malformed legacy page, hostile prompt-injection-like text as plain content, safe synthetic attachments plus an inert unsafe-looking filename, redirects, 429 rate limiting, intermittent 503-then-200); deterministic transport-light `FakeWorldRenderer` (no network/filesystem/wall clock, fresh runtime state per test, source-level failures as responses) (R1–R24); Washington State hospital seed + separate Washington, D.C. reference for later geographic ambiguity; `FW-BG-*` behavior traceability manifest validated at construction (T1–T6); all-navigation-vertical-slice (`VSLICE`); AST/fresh-interpreter guards enforcing that production packages never import Fake World truth; docs updated (FAKE_WORLD/TESTING/EVALUATIONS/AGENTS). No crawler/sandbox, collection, recon agent, extraction/geocoding, LLM, evaluation framework, PostgreSQL/Redpanda dependency, or live criminal-resource access was introduced.

## PR 7 — Crawler contract and sandbox foundation

Delivered (PR 7, branch `dev/secure-crawler`): the application-facing
Crawler contract (`CrawlRequest -> CrawlResult`, origin-based authorization,
budgeted traversal, bounded observations), trusted `CrawlerController`
(least-capability policy derivation with an exact one-destination network
allowlist, budget clamping against settings maxima, exit-reason mapping,
invalid-output rejection, cancellation propagation, OTEL counters/timers),
a versioned bounded controller-runtime JSON protocol (v1), a first-class
`Sandbox` SPI with `PodmanSandbox` (fresh disposable one-container-per-
execution, ownership-label fail-closed lifecycle, no shell, bounded stdin/
stdout, timeout/cancellation cleanup, hardened rootless flags, pids/memory/
CPU ceilings, read-only rootfs + bounded tmpfs), a minimal sandboxed
`CrawlerRuntime` (deterministic BFS over sorted same-origin links, budgets,
one bounded 503-retry, 429/logout/fragment handling, single login with
post-login re-observation of bounced targets, bounded download samples for
attachments), and real-browser Fake World integration (internal network
`darkula-intg` with no egress and a single authorized destination
enforced below workload logic; Fake World HTTP service with session/rate/
failure semantics matching the PR 6 scenario renderer). Delivered tests:
unit contract/protocol/controller/engine/sandbox/podman/http-adapter
matrices plus the canonical real-Podman integration slice (real
controller → real sandbox → real container → real runtime → real
Playwright/Chromium → real HTTP → BlackGate), lifecycle/ownership/
resource-bound negatives, and network-isolation negatives (PostgreSQL,
Redpanda, unauthorized sibling, gateway/host, loopback, cloud metadata all
unreachable; positive control included). No unrestricted production
illicit-source crawling is enabled; ReconAgent/DeepAgent remains outside the
sandbox and is PR 10 scope.

## PR 8 — Normalization and artifact storage

**DELIVERED** (implementation baseline `b97a751e96e3de2682f45ee9b110b590abcdbd5d`):

- Domain: `ArtifactCompleteness`/`ArtifactKind`, `ContentArtifact`,
  `NormalizedContent`, `ContentObservation`, `ContentArtifactId`/
  `NormalizedContentId`, with frozen identity distinctions.
- Deterministic non-LLM normalization (`normalization_version="text-v1"` in
  `app/normalization.py`) with versioned canonicalization and typed bounded
  errors; content-addressed ObjectStore storage
  (`sha256/<2>/<64>`) with hash-first deduplication that preserves
  independent provenance (`app/artifacts.py`); `app/content.py`
  orchestration keeps ObjectStore I/O outside short PostgreSQL UoWs.
- Persistence via immutable `migrations/0003_content.sql`
  (`content_artifact`, `normalized_content`) and versioned stored
  functions, exposed through the new `ContentRepository` on the UnitOfWork.
- `S3CompatibleObjectStore` serving both `s3` and `r2` (boto3 1.43.x on
  Python 3.14, `asyncio.to_thread` isolation, bounded single-PUT streaming,
  provider errors mapped), S3/R2 composition/configuration, credential
  redaction.
- Tests: N/A/S/P/C unit matrices plus real-crawler -> normalization ->
  ObjectStore -> PostgreSQL vertical slice, dedup/provenance slice,
  changed-content slice, and failure slice (`./build.sh --intg`); static
  guards proving the crawler runtime stays ObjectStore/SDK-free.

PR 8 adds **no** CollectionPolicy/CollectionRun/SourceCollectionService
(PR 9), no ReconAgent/DeepAgent (PR 10), no extraction/analysis (PR 11-14),
no live provider crawling, and no rearchitecting of the PR 7 crawler.

## PR 9 — Collection
Implement CollectionPolicy, CollectionRun, SourceCollectionService, asynchronous crawl work, durable state transitions, and collection telemetry.

### Status — delivered

PR 9 was implemented from `~/Downloads/DARKULA_PR_9_DETAILED_PLAN.md`
(branch `dev/source-collection`). Delivered: typed CollectionPolicy/CollectionRun
with frozen revision + execution snapshot, finite run state machine,
deterministic interval scheduling with occurrence identity
`(policy_id, scheduled_for)`, `migrations/0004_collection.sql` (policy,
endpoint authorization, run tables + versioned stored functions), the
CollectionRepository over the existing UnitOfWork, transactional-outbox due
admission, IDs-only `collection.execute` v1 commands, the collection-specific
worker (lease recovery, bounded attempts, terminal-before-ack), and
SourceCollectionService over the existing PR 7 crawler + PR 8 ingestion with
no PostgreSQL transaction spanning external I/O. Tests: CP/CR/SCH/MAP/EX/WK/
CFG unit matrices, P1-P16/M1-M4 real-PostgreSQL+Redpanda integration, and the
canonical real-crawler vertical slice (Fake World + real sandbox/browser +
ObjectStore). Collection telemetry uses bounded labels only. Out of scope:
authenticated crawling (credential refs only, unauthenticated delivered
path), ReconAgent/DeepAgent (PR 10), extraction/SourceAnalyst (PR 11-14),
generic workflow engines, and live illicit/Tor collection.

## PR 10 — Recon workflow

### Status — delivered

PR 10 was implemented from
`~/Downloads/DARKULA_PR_10_DETAILED_PLAN.md` (branch `dev/coordinator-recon`, commit baseline
`e5d03ad`). Delivered: the bounded **Coordinator-owned reconnaissance
workflow** — `SourceCandidate -> ReconCoordinator -> ReconAgent -> trusted
inspection authorization -> PR 7 Crawler -> bounded evidence ->
ReconAssessment -> atomic lifecycle transition`; a discriminated
`ReconAgentDecision` (INSPECT | COMPLETE) protocol over the existing
`LlmClient`; `ReconAgent` with versioned untrusted-data prompts, bounded
evidence context, accounted structured-output repair, and content-free
`AgentObservability` scopes; `ReconCoordinator` with short start UoW,
no-UoW-across-external-I/O loop, and one atomic final UoW (assessment +
transition); same-origin `authorize_recon_inspection` mapping to existing
`CrawlRequest`s with settings-only budgets and `credentials=None`;
`ReconSettings` hard budgets; typed `ReconError` taxonomy with recoverable
`RECONNAISSANCE_PENDING` retry semantics (never analytical REJECT for
operational/protocol/budget failures) and cancellation propagation; the
**production/provider `LlmClient` adapter** (`OpenAiLlmClient` over
`openai==1.109.1`, one attempt = one call, `max_retries=0`, bounded timeout,
sanitized `LlmError` mapping, Python 3.14 verified); bounded OTEL recon
spans/counters/histograms; unit matrices RA/EV/IA/RC/RB/AG/LA/TS, the
real-PostgreSQL RP matrix, and the canonical real slice (real Coordinator ->
real ReconAgent -> FakeLlmClient -> real CrawlerController -> real
PodmanSandbox -> Chrome/Chromium -> BlackGate HTTP -> real PostgreSQL) with
qualify/cross-origin/needs-more/reject/concurrent-start scenarios; static
import guards. Docs updated (ARCHITECTURE/DOMAIN_MODEL/SECURITY/TESTING/
OBSERVABILITY/CONFIGURATION). No deterministic extraction (PR 11), no model
Backed extraction (PR 12), no relationships (PR 13), no SourceAnalyst
(PR 14), no LangSmith/Langfuse adapters or live-model eval framework
(PR 15), no automatic promotion/CollectionPolicy creation, no changes to PR
9 collection or the PR 7 sandbox, and no new migration (recon persistence
already existed in `0001_initial.sql`).

## PR 11 — Deterministic content extraction (delivered)
Delivered immutable/versioned `ExtractionResult` and provenance-bearing
`ExtractedEntity` occurrences with exact `SourceSpan`, extractor name/version,
and the exact historical extractor manifest; the fixed
`deterministic-observables/v1` profile with conservative IP/domain/URL/email/
hash extractors; an explicit `DeterministicExtractionService` that loads the
canonical normalized-text representation from ObjectStore (never the DB
preview) with size/hash/UTF-8 verification and no transaction spanning
ObjectStore I/O; `migrations/0005_extraction.sql` with versioned
`extraction_result_*_v1` / `extracted_entity_*_v1` stored functions; the
`ExtractionRepository` through the existing `UnitOfWork`; central composition;
content-free OTEL; unit DM/IP/URL/EM/DN/HS/AG/ES/TS matrices; a real-
PostgreSQL RP1-RP12 matrix (atomicity, semantic-key concurrency, coexisting
profile versions, identical-bytes/distinct-observations provenance); failure
and concurrency slices; and a canonical real slice (real CrawlerController ->
real PodmanSandbox -> Chromium -> Fake World -> real `ContentIngestService` ->
ObjectStore -> real PostgreSQL -> real deterministic extractors -> real
`ExtractionResult`/`ExtractedEntity`). No LLM, no relationships, no
`SourceAssessment`, no PR 12 semantic/geographic extraction, and no changes
to PR 7/PR 8/PR 9/PR 10 or migrations 0001-0004.

## PR 12 — Model-backed semantic extraction and geographic resolution (delivered)
Delivered a finite semantic entity vocabulary; a separate
`semantic-entities/v1` profile using the existing `LlmClient` structured-output
boundary; deterministic exact-source-span grounding that rejects ungrounded/
ambiguous model claims; bounded persisted extraction confidence; a
provider-neutral `GeographicResolver` SPI; `GeographicResolutionService` with
RESOLVED/AMBIGUOUS/UNRESOLVED outcomes using a separate resolution confidence;
immutable/versioned geographic persistence (additive `0006_semantic_geography.sql`,
stored-function-only, PR 11 v1 functions retained, no PostGIS required); a
deterministic `FakeGeographicResolver`; central composition/configuration;
content-free OTEL; the SD/GR/SE/GS/RP12/TS12 test matrices; concurrency and
failure slices; and a canonical real-browser slice (real crawler -> normalize ->
ObjectStore -> real PostgreSQL -> real semantic extraction/grounding -> real
geographic resolution) with BlackGate Washington State / Washington, D.C. /
ambiguous `Washington` cases. No relationships (PR 13), no SourceAnalyst or
SourceAssessment (PR 14), no global entity registry, no live geocoder, no
background workers, and no changes to migrations 0001-0005.

## PR 13 — Content-derived relationship assertions (delivered)
Delivered a finite `relationship-assertions/v1` predicate vocabulary; an
immutable/versioned `RelationshipExtractionResult`; provenance-bearing
`ExtractedRelationship` assertions whose endpoints are already-persisted
`ExtractedEntityId` occurrences; trusted invocation-local `E1..En` endpoint
refs (the model can never invent endpoints or offsets); exact canonical
support grounding (`text[start:end] == support_text`, span contains both
endpoints); a bounded structured response using the existing `LlmClient`;
additive stored-function-only persistence (`0007_relationships.sql`) with
endpoint/content integrity, self-edge rejection, and semantic-key uniqueness;
existing `UnitOfWork.relationships`; durable zero-count results and idempotent
replay/race convergence; content-free OTEL; the RD/EC/RP/RG/RS/RDB/RTS test
matrices; failure/concurrency slices; a cross-content provenance proof; and a
canonical real-browser slice (real crawler -> normalize -> ObjectStore -> real
PostgreSQL -> real semantic extraction -> real relationship assertions). No
global/canonical entity resolution, cross-document merge, graph framework,
SourceAnalyst/SourceAssessment (PR 14), ATT&CK/STIX/MISP/OpenCTI semantics,
background workers, or changes to migrations 0001-0006.

## PR 14 — Source analysis (delivered)
Delivered an explicit, caller/policy-triggered `SourceAnalysisRequest`
(`source_id`, inclusive `window_start`/`window_end`) rather than automatic
per-document analysis; a deterministic, bounded
`SourceAnalysisContextBuilder` whose source-to-content ownership is proven
from persisted `CollectionRun` request provenance (never URI matching); a
trusted evidence catalog (`A1..An`) over `CONTENT_OBSERVATION`,
`ENTITY_OCCURRENCE`, `GEOGRAPHIC_RESOLUTION`, `RELATIONSHIP_ASSERTION`, and
`COLLECTION_RUN` facts; a strict extra-forbid `SourceAnalyst` structured
response using the existing `LlmClient` with no browsing/persistence/tools;
trusted durable evidence grounding (`content:`/`entity:`/`geography:`/
`relationship:`/`collection-run:`) where unknown refs fail closed; immutable,
versioned `SourceAssessment` history with bounded `profile_name`/
`profile_version`; additive stored-function-only persistence
(`0008_source_analysis.sql`) with semantic uniqueness on
`(source_id, window_start, window_end, profile_name, profile_version)` and
preserved pre-PR14 `legacy/v0` rows; race-safe winner convergence without a
transaction spanning the model; bounded `SourceAnalysisSettings`; content-free
OTEL; the SA/AP/AC/SP/EG/AN/SS test matrices and static guards; real
PostgreSQL failure/concurrency slices; and a canonical real-browser slice
(BlackGate -> crawler/normalize -> Source-linked history -> extraction ->
SourceAnalyst -> persisted SourceAssessment). No scheduler/worker/DataStream
analysis messages, source lifecycle mutation, cross-source ranking, global
entity/relationship resolution, graph framework, ATT&CK/STIX/MISP/OpenCTI
semantics, report/UI, or changes to migrations 0001-0007.

## PR 15 — Expanded Fake World and evaluations (delivered)
Add marketplace/leak/mirror archetypes, cross-source scenarios, Recon/extraction/SourceAnalyst live-model evals, provider-neutral agent-observability integration, and experiment/result correlation.

**Delivered:** the additive `darkula-cross-source` v1 scenario (BlackGate
reused, AccessBay marketplace, NightLeak leak site, ShadowTalk forum, shared
truth, hidden truth, false/noisy claim, mirror facts); the evaluator-side
`src/darkula/evaluation/` package (bounded domain, deterministic metrics,
Recon/semantic/geography/relationship/SourceAnalyst evaluators, explicit
versioned case registry, atomic bounded artifacts, opt-in runner/CLI); the
LangSmith `AgentObservability` adapter with fail-fast composition and explicit
Langfuse unavailability; `./build.sh --eval`; and synchronized documentation.

**Security/architecture:** truth stays evaluator-side only; production never
imports evaluation; no eval-specific production agents; no production eval
DB schema and no migration change (head remains `0008_source_analysis.sql`);
no live illicit data, sandbox relaxation, live geocoder, global entity
resolution, LLM-as-judge, or arbitrary universal threshold; live evaluation
is opt-in and never part of ordinary CI.

**Validation:** `./build.sh --qa` and `./build.sh --sec` pass; the real
browser/sandbox integration slices require the provisioned Podman environment
(`./build.sh --intg`). Live-model acceptance runs are optional and manual;
lack of credentials does not block merge, provided runner/config validation
and deterministic coverage are complete. PR 16 owns full-stack hardening.

## PR 16 — v0.1 end-to-end hardening (delivered)
Exercise PostgreSQL + Redpanda + ObjectStore + sandbox + extraction + agents + OTEL stack end to end; test replay/idempotency/failures/security controls; document production-readiness gaps.

**Delivered:** an optional real OTLP/HTTP exporter path composed through the
existing `configure_telemetry`/`TelemetryRuntime` (bounded fail-open
`force_flush`/`shutdown`); a Darkula-owned, ownership-safe local observability
stack (`darkula_observability.sh` + Collector/Jaeger/Prometheus configs) on
explicit prefix-`3` host ports; trap-based `./build.sh --intg` cleanup that
preserves the primary exit status; a real OTLP export integration test
(Collector -> Jaeger traces + Prometheus metrics, with sensitive-sentinel
negatives); a v0.1 full-stack slice (async Redpanda collection -> sandbox/
browser/Fake World -> ObjectStore/PostgreSQL -> deterministic + semantic
extraction); the pinned migration-hash guard extended through `0008`; and
`docs/PRODUCTION_READINESS.md` with verified behavior vs accepted v0.1
limitations and pre-production gaps.

**Amendment #1:** the canonical full-stack slice now runs the complete
delivered chain from the real asynchronous PostgreSQL/outbox -> Redpanda ->
`CollectionWorker` path through deterministic extraction, semantic
extraction, geographic resolution, relationship extraction, the real
source-analysis context builder, `SourceAnalyst`, and `SourceAnalysisService`
to a persisted `SourceAssessment`, with replay convergence and no duplicate
model work at each stage. It also proves real Redpanda W3C trace-context
propagation into a downstream `datastream.poll` span (verified through Jaeger
trace/span lineage, with a no-context negative control) and one combined
transport-boundary publish failure -> outbox retry -> exactly one
authoritative collection effect. No production code changes, no new
domain/migration/orchestration, and only Fake World + `FakeLlmClient` +
`FakeGeographicResolver` are faked.

**Security/architecture:** no new orchestration layer or domain concept; no
PostgreSQL transaction across external I/O; at-least-once messaging stays
idempotent; sandbox controls unchanged; telemetry carries no content/prompts/
credentials/hidden-truth and is fail-open; migrations `0001`–`0008`
byte-identical and no `0009`; evaluation/Fake World truth remain out of
production; no live Internet/model/geocoder required by CI.

**Validation:** `./build.sh --qa`, `./build.sh --sec`, and `./build.sh --intg`
pass locally on the Podman-capable environment (199 integration tests,
including the canonical full-stack, OTLP export/trace-propagation, and
combined failure/recovery slices), with no leftover
Darkula-owned integration resources.

## Deferred beyond v0.1 unless required
Multi-tenancy; commercial/private collectors; ATI integration; full threat-investigation synthesis; detailed product UI; production-scale deployment architecture.

## Planning rule
Every implementation PR requires a detailed plan based on fresh main. Do not treat this roadmap as a substitute for inspecting current code and prior merged changes.

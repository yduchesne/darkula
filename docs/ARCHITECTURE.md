# Darkula Architecture

> **Documentation authority (December 2026): CURRENT implementation, not projected v0.2 Phase 2.** This document describes delivered v0.1 and [completed Phase 1](ROADMAP_V02_PHASE_1.md) implementation, including default-off controlled public HTTPS from PR 20. The **approved but not yet implemented** shared Tor topology, durable operator-action inbox, manual Source promotion, separate collection activation, Python MonitoringProfile API, external SecretResolver, expanded Fake World and release gates are specified under [projected Phase 2 architecture](architecture/phase2/README.md). The final D27-D work item will reconcile verified delivery back into canonical documentation; no Phase 2 design should be read as shipped functionality.

> **Integration storage lifecycle risk:** Current integration tests remove exact named owned Podman containers/networks and the test PostgreSQL volume but suppress cleanup failures and retain built/pulled images and builder cache. Real artifact slices use separate filesystem `LocalFileObjectStore(tmp_path / "objects")`, which Podman cleanup does not manage and which is not guaranteed to be deleted immediately after integration completion. Planned DPOD-A will require exact-owned per-run test artifact deletion without touching persistent ObjectStore roots. Future DPOD-A/B will provide truthful teardown, safe abandoned-run reconciliation, selective owner-proven image reclamation and safe disk-budget refusal; these are **planned**, not current behavior. See [projected resource architecture](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md). No shared-store global pruning is authorized.

## Purpose and scope
Darkula v0.1 is a generic secure framework for discovering sources, qualifying them, collecting them repeatedly, normalizing hostile content, extracting structured facts, and assessing source value. User accounts, multi-tenancy and product-specific commercial features are not part of the current reusable open-source Darkula framework.

## v0.2 extension — delivered Phase 1 (PRs 17–20) and historical planning context

> **Status.** PR 17 delivers the v0.2 *discovery/provenance foundation*: the immutable `DiscoveryObservation` domain, conservative locator validation, additive PostgreSQL persistence through versioned stored functions/UnitOfWork, orthogonal access-pending evidence, and an immutable atomic `QualificationDecision` persistence primitive. PR 18 delivers one bounded, read-only RansomLook registry adapter, provider-neutral one-shot polling with a durable CAS checkpoint, and a deterministic Fake World source-registry transport; it persists **observations and poll checkpoints only**. PR 19 delivers the explicit post-ingest **candidate admission** step: an additive admission ledger and normalized-locator slot, exact/conservative reconciliation against managed endpoints and legacy candidates, evidence-only possible-mirror suggestions, a default-deny versioned RansomLook registry qualification rule, and provenance-aware integration with the existing `ReconCoordinator` for genuine `AGENT_RECON` decisions. PRs 21–27 and the added operator-action/promotion workstreams remain **planned**: controlled HTTPS is delivered by PR20, whereas real Tor/onion transport, credential provisioning/validation, the operator-action/promotion workflow and MonitoringProfile are not implemented. The v0.1 architecture and PR 1–16 delivered sections remain the implementation baseline; the authoritative sequencing is in [v0.2 Roadmap](ROADMAP_V02_PHASE_2.md).

### Upstream discovery and admission

v0.1 begins with an externally supplied `SourceCandidate` and offers bounded, same-origin reconnaissance and collection. v0.2 introduces an upstream `SourceDiscoveryService` that creates candidates from multiple providers without acquiring crawl authority. It is a deterministic application service, **not another agent**.

```text
Machine-readable registries (RansomLook first) -----------+
                                                           |
Content references (v0.2 recursive/semantic discovery) ---+
                                                           v
                                            DiscoveryObservation
                                    (locator + provenance + evidence)
                                                           |
                                                           v
                                         SourceDiscoveryService
                                validate -> reconcile -> persist -> admit
                                                           |
                                                           v
                                         existing SourceCandidate
                                                           |
                                                      ReconCoordinator
                                                           |
                                      qualified -> explicit Source promotion
                                                           |
                                                   CollectionPolicy
                                                           |
                                    sandboxed collection -> shared corpus
                                                           |
                                             MonitoringProfile matching
```

A DiscoveryObservation is an untrusted claim and may refer to a URL, a named but unresolved source, a suspected mirror, or a provider-defined record. Preserve provider/source reference, detection method, time, original context/evidence, normalized locator where available, and relation assertions. The provider's classification or `available` flag must not become authorization or established truth. Names without validated locators cannot be scheduled for crawl.

**Delivered by PR 18 (hardened by PR 18-F):** a bounded, read-only RansomLook adapter (`GET /api/groups`, `GET /api/group/<encoded name>`) maps public group names/locations to the PR 17 `DiscoveryInput` contract. The transport is HTTPX asynchronous streaming with a per-physical-attempt elapsed deadline covering connect, headers and the raw body stream; timeout/cancellation closes the transfer (no worker thread), non-200 bodies are never consumed, and all network failures classify as a bounded transport failure. `RegistryPoller.poll_once` performs one manual, opt-in pass: read checkpoint -> one index GET -> per selected entry (deterministic bytewise keyset cursor) -> one detail GET -> exact PR 17 ingest of every accepted observation -> compare-and-swap checkpoint advance. The checkpoint advances **only after** the full selected entry committed; partial failures leave the cursor unchanged and safely replay. Contradictory provider records are a permanent provider-data failure (no cursor advance), distinct from a PR 17 immutable replay `ConflictError`. Ingestion remains pruned to safe persisted fields: upstream `screen`/`source` (base64), `header`/`init_script`/`browser`, `meta`, posts, and unavailable flags are ignored, never logged, hashed, or persisted; privacy flags are validated by exact JSON type. Live network is default-off and triple-gated; automated tests use the deterministic Fake World source registry plus loopback-only transport deadline tests. PR 18 creates **no** `SourceCandidate`, event, source, endpoint, policy, run, outbox record, credential, or collection authorization; PR 19 owns admission/reconciliation.

Delivered by PR 17: `SourceDiscoveryService.ingest` validates and persists one observation per call and **does not create, reconcile, or promote candidates**. Replay is idempotent on the stable provider tuple; distinct provider records/versions retain separate immutable evidence; a same-key payload difference fails as a conflict. Ingest never calls ReconAgent, the crawler, an LLM, or any external registry, and never grants access or crawl authority. Name-only observations carry no synthetic locator. Access-pending evidence (`CREDENTIALS_PENDING`) may only be appended, by an explicit operation, for an already existing candidate whose observation claims `requires_auth=True`; it never changes candidate lifecycle and never produces `READY`. The `QualificationDecision` contract and its atomic decision + candidate-event/status stored-function primitive were delivered by PR 17; **no PR 17 code decides qualification**.

**Delivered by PR 19:** `CandidateAdmissionService` is the explicit, bounded post-ingest batch/one-shot step (`DiscoveryObservation -> bounded reconciliation -> admission ledger outcome`). It is transactional: the durable admission-ledger row, the candidate + single `DISCOVERED` event (when required), the normalized-locator slot, exact endpoint-match evidence, and optional `CREDENTIALS_PENDING` evidence commit or roll back together. Matching is exact-string only (`source_endpoint.uri`, `source_candidate.entrypoint` against the persisted normalized locator); no case folding, slash guessing, DNS, fuzzy matching, ILIKE, or shortener expansion. More than 32 exact endpoint matches or more than one exact legacy candidate stay `REVIEW_REQUIRED` rather than choosing an apparently definitive winner. A locator slot is a **lookup key only**: `sha256(normalized_locator)` suppresses duplicate candidates for the same exact locator and never establishes logical Source equivalence; a digest/locator mismatch is a fatal `HASH_COLLISION` (rolled back), never aliasing. Possible mirrors/aliases are returned as bounded read-only claims (`SHARED_PROVIDER_ORIGIN`) and never merge Sources. No admission path performs HTTP, DNS, Tor, browser, crawler, LLM, or sandbox work, and none creates a `Source`, `SourceEndpoint`, `CollectionPolicy`, run, outbox record, promotion, or credential.

**Delivered by PR 19-F1 (trust-boundary hardening):** generic
`SourceDiscoveryService.ingest` is **unverified** and never records trusted
adapter provenance, regardless of provider fields. Only the *concrete*
fixed-origin RansomLook poller path (exact `RansomLookDiscoveryAdapter` type
plus exact `StdlibRegistryHttpTransport`, each checked with `type(...) is`,
never `isinstance`) may write the separate immutable
`trusted_registry_observation` marker in the **same unit of work** as the
observation. The marker records which application ingestion path was used; it
is not a cryptographic upstream attestation and grants no candidate,
Source, access, or collection authorization. Automatic `REGISTRY_POLICY`
qualification now additionally requires: operator trust ON, **every**
admission-linked claim to carry a marker (mixed verified/unverified evidence
fails closed), an existing normalized-locator slot, and **no** currently
committed exact managed `SourceEndpoint` for that slot. The endpoint guard is
a committed-state check: it does not serialize against a concurrently
committing `SourceEndpoint` insert. Historical registry-decision replay
preserves the original immutable decision identity while reporting the
candidate's *current* status (`QUALIFIED` or `PROMOTED`); an incompatible
status is a typed invariant error. `CREDENTIALS_PENDING` readiness and recon
dispatch use an indexed, constant-shape SQL `EXISTS` probe instead of
retrieving access-evidence history.

**Delivered by PR 19-F2 (stable historical replay):** historical
`REGISTRY_POLICY` replay resolves by candidate and the frozen
`(method, policy_id, policy_version)` tuple, **not** by the newest admitted
observation. Later admitted provider versions (same locator, new record
version) therefore no longer obscure the original decision: replay returns
the exact original decision identity and the candidate's current `QUALIFIED`
or `PROMOTED` status with no new decision, event, assessment, transition, or
admission row. Membership is bounded to two rows in one read-only SQL
function; two matching decisions are an invariant error rather than a choice
by time or key. The PR 17 atomic writer, PR 19-F1 trust/endpoint/access
guards, `AGENT_RECON` path, and admission semantics are unchanged.

The existing `SourceCandidate` identity and lifecycle remain authoritative. **v0.2 adds policy-routed qualification:** a trusted, versioned `CandidateQualificationPolicy` can qualify a complete, non-conflicting record from an explicitly approved registry adapter *without* ReconAgent or an LLM; incomplete/ambiguous records go through the existing `ReconCoordinator` (when authorized) or remain pending. The `ReconAgent` does not gain network tooling or persistence access. `QUALIFIED` remains distinct from `PROMOTED`. Discovery cannot silently promote Sources or manufacture CollectionPolicies.

Do not equate URI equality with logical Source identity. Repeated observations of one locator can converge while preserving every provider/evidence record. A claimed alias or mirror is only a proposed relationship pending verification/approval; source merging cannot be inferred solely from text, redirects, or provider claims. A `WebSearchProvider` may later contribute observations, but the initial v0.2 adapter is structured registry ingestion, not unrestricted agent search.

### Deterministic registry qualification versus ReconAgent

**Delivered by PR 19.** Discovery validation/reconciliation produces observations and candidates, then a trusted `CandidateQualificationPolicy` (`candidate-qualification`/`v1`, rule `RANSOMLOOK_LOCATION_V1`) selects `REGISTRY_POLICY`, `AGENT_RECON` or pending. The policy is fixed developer-controlled code, scoped to one explicit record class, versioned and fail-closed; registry trust is **disabled by default** via `qualification.ransomlook_location_trusted = false` and is operator-controlled. A provider's reputation alone does not make each record authoritative. Enabling the flag permits prospective decisions only; disabling it never reverses recorded decisions.

```text
DiscoveryObservation(s) -> SourceCandidate -> CandidateQualificationPolicy
                                               |                     |
                                       REGISTRY_POLICY           AGENT_RECON
                                    (no LLM; complete,         (existing
                                     trusted registry)         ReconCoordinator)
                                               |                     |
                                      QualificationDecision    ReconAssessment
                                               |                     |
                                               +--- QualificationDecision
                                                         |
                                               candidate QUALIFIED
                                                   (or pending)
                                                         |
                                           separately authorized promotion
```

Deterministic eligibility requires an allowlisted feed adapter with verified acquisition/parsed schema, supported normalized locator, a sufficiently complete source type and provider record identity, durable source evidence, and **no material conflicts** over source classification/identity or unverified mirror association. Where policy/evidence is insufficient, route to the existing agent only when authorized, otherwise leave pending. A sandboxed availability check may separately test an approved endpoint, but must not be construed as identity verification or browsing authorization.

An immutable **`QualificationDecision`** (or equivalent contract designed in PR 17) persists the candidate, qualification method `REGISTRY_POLICY | AGENT_RECON`, result, evidence references, policy/provider ID/version and evaluated timestamp. Only an actual agent run links to the existing `ReconAssessment`; **do not synthesize ReconAssessment** for a registry decision. PR 19 must adapt any existing downstream assumption that `QUALIFIED` requires a ReconAssessment. Status `QUALIFIED` and its corresponding historical event retain the v0.1 meaning and transition semantics; the decision, event and expected-state update commit atomically via versioned PostgreSQL stored functions and UnitOfWork. Replays and competing attempts must converge without duplicate authoritative decisions.

This qualification step does **not** approve a Source endpoint, configure egress, create a CollectionPolicy, grant credentials, or trigger collection. A registry assertion of a login gate can independently inform `CREDENTIALS_PENDING`. Trust policy changes affect future decisions, not previously recorded evidence/assessment history. The existing v0.1 `ReconCoordinator` path is unchanged when invoked without admission provenance; when PR 19 supplies a trusted `ReconQualificationContext`, the coordinator commits the genuine assessment, exactly one `AGENT_RECON` decision and one terminal event/status through the PR 17 atomic primitive in its existing final unit of work (never two transitions). Agent dispatch requires an explicit trusted `authorized=True` call and is never scheduled by admission.

### Authenticated-source access readiness — delivered access evidence, projected credential lifecycle

Completed PR17/19 defined immutable access evidence and the **separate AccessStatus vocabulary**, rather than adding `CREDENTIALS_PENDING` to existing CandidateStatus/SourceStatus. **Full source credential resolution, validated READY, revocation and collection gating remain projected Phase 2 features.** The approved status vocabulary is:

| Access status | Meaning | Action |
| --- | --- | --- |
| `UNKNOWN` | Authentication requirements unverified | Bound public-only reconnaissance |
| `PUBLIC` | Verified unauthenticated access possible | Normal unauthenticated collection subject to policy |
| `CREDENTIALS_PENDING` | Authentication required; usable credentials unavailable | Keep candidate/source; block authenticated collection; ask operator to provision |
| `READY` | Operator-provisioned credentials **successfully validated** | Permit authorized authenticated collection |
| `AUTH_FAILED` | Credentials/session expired or rejected | Suspend authenticated collection; bounded failure handling |
| `ACCESS_REVOKED` | Operator withdrew authorization | Block collection until explicit reauthorization and revalidation |

A discovered candidate may be analytically useful and `QUALIFIED` on public evidence even when `CREDENTIALS_PENDING`; if sufficient reconnaissance needs login, it remains `RECONNAISSANCE_PENDING`, **not** rejected for missing credentials. Keep the authentication status and sanitized, evidence-backed rationale across candidate promotion to Source. Per-endpoint requirements may differ; source-wide summaries cannot silently authorize an endpoint whose access has not been validated.

**External account creation and access acquisition are manual operator tasks.** Darkula will not register accounts, solve CAPTCHAs/MFA automatically, purchase access, or bypass authorization. Operators provision secrets through an appropriate secret manager; a CollectionPolicy stores only a Source/endpoint-specific *reference*. The trusted controller resolves it only for one authorized sandbox execution. Providing a reference does not confer `READY`: a verified successful login is required. Failed/revoked states block scheduling/execution of protected collection until validated resumption; bounded public reconnaissance may continue under its independent policy.

PR 17 establishes domain and durable access metadata; PR 19 connects discovery/reconciliation and reconnaissance to pending state; PR 26 supplies credential resolution, validation/session management, failure transitions and operator resumptions. PR 27 validates end-to-end behavior. This is **planned**, not v0.1 delivered functionality.

### Real-source crawling — controlled HTTPS delivered; Tor transport projected

The v0.1 default-deny Fake World sandbox remains intact. **PR20 delivered separately authorized, default-off public HTTPS**, without a general Internet-access toggle. **Tor is planned** as a shared long-running managed service with per-crawl isolated gateways and per-crawl SOCKS identities; see [projected Tor architecture](architecture/phase2/TOR_TRANSPORT.md). The trusted `CrawlerController` still validates `CrawlRequest` (source endpoint, origin/path, budgets), and the sandbox independently enforces egress restrictions. Handling of DNS, redirects, proxy/Tor transport, private-network/metadata ranges and TLS must be tested fail-closed. The crawler never follows arbitrary out-of-origin URLs; these can only become normalized **discovery observations** after crossing the bounded data/evidence boundary.

Real-source tests are explicitly opt-in and use permissible endpoints. CI remains reproducible with Fake World and controlled proxy/server fixtures. The first real-source stage is HTTPS, followed by isolated Tor transport; source-specific credential resolution is a later, separate security workstream.

### MonitoringProfile — PROJECTED caller interest, not source ownership

A `MonitoringProfile` is an application-level monitoring specification with:

- `monitoring_profile_id`: Darkula-assigned UUID, canonical identifier for profile-scoped calls;
- `name`: human-readable name;
- `correlation_id`: optional arbitrary caller-supplied string unique **across the Darkula instance**, generated as a UUID string if absent;
- an optional bounded set of entity-match criteria.

The projected in-process Python application API provides a dedicated correlation-resolution method mapping `correlation_id` to `monitoring_profile_id`. Profile-scoped API operations use the UUID; this resolution operation is the explicit exception. This is **not** an account, tenant, authorization principal, or namespace. Source discovery and collection are global to one framework instance; profile matching is a downstream, reusable projection over already persisted evidence.

The existing `SourceAssessment.profile_name`/`profile_version` denotes a **SourceAnalyst evaluation profile** and must not be renamed or interpreted as a MonitoringProfile.

### ObjectStore and projected profile-specific derived outputs

v0.1 uses content-addressed keys `sha256/<2>/<hash>` for raw/normalized source artifacts, with provenance in PostgreSQL. Preserve this immutable, deduplicated shared corpus. Putting the profile UUID on every raw artifact key would duplicate content when a source matches multiple profiles and violate v0.1's content-addressing contract.

The previous proposal to include a monitoring-profile ID in ObjectStore paths is therefore narrowed for v0.2: **profile-specific derived/export artifacts** use a prefix containing the profile UUID; **source-owned raw/normalized artifacts remain shared and content-addressed**. Each profile result carries durable evidence references into shared source history. Any further change to this contract requires an explicit design amendment before implementation.

### Programmatic surface and governance — PROJECTED

v0.2 will add a typed asynchronous **in-process Python application API** for profiles and a trusted local operator-action CLI; neither is implemented yet. There is **no new HTTP server or listener in v0.2**, no user account subsystem and no multi-tenancy. A possible later HTTP adapter must delegate to the Python application services and be protected by the deployment perimeter; account-free does not mean safe to expose unrestricted management on the Internet. All source and profile effects remain governed by explicit policies, short UnitOfWork transactions, stored-function-only production SQL, the outbox where asynchronous, bounded concurrency, idempotency, and content-free OTEL.

See [Domain Model](DOMAIN_MODEL.md), [Security](SECURITY.md), [Testing](TESTING.md), the [v0.2 Roadmap](ROADMAP_V02_PHASE_2.md) and [projected Phase 2 architecture](architecture/phase2/README.md) for approved future contracts and release gates.

## Primary flow (v0.1 delivered baseline)

```text
SourceCandidate -> Coordinator -> ReconAgent -> ReconAssessment
                                      |
                               qualify/promote
                                      v
                                    Source
                                      |
                              CollectionPolicy
                                      |
                           SourceCollectionService
                                      |
                                 CrawlRequest
                                      v
                         Crawler Worker/Controller
                                      |
                         [disposable sandbox]
                                      |
                                CrawlResult
                                      v
                              Normalization
                                      |
                              NormalizedContent
                                      v
                            Content Extraction
                                      |
                              ExtractionResult
                                      v
                               SourceAnalyst
                                      |
                              SourceAssessment
```

The Coordinator owns final reconnaissance/crawling decisions; agents recommend and provide evidence rather than silently mutating lifecycle state.

## Responsibilities
**ReconAgent** reasons about candidate identity, accessibility, structure, useful content, navigation, collection feasibility, overlap, and whether more reconnaissance is needed.

**SourceCollectionService** deterministically turns a Source and CollectionPolicy into bounded collection work. It is not an agent.

**Crawler** is the Darkula application-facing capability for bounded source inspection and collection. Its implementation is split across the trust boundary: a trusted `CrawlerController` validates and orchestrates work, while a minimal `CrawlerRuntime` performs hostile network interaction and rendering inside a disposable sandbox. The application-facing Crawler contract remains `crawl(CrawlRequest) -> CrawlResult`; callers do not control the sandbox or browser directly.

**Sandbox** is a first-class Darkula SPI independent of crawler semantics. It executes an allow-listed workload subject to explicit resource, network, filesystem, credential, time, input, and output constraints. The initial production/local adapter is expected to be `PodmanSandbox`; tests above this boundary may use `FakeSandbox`. The sandbox contract must not become a generic remote-shell API.

**Content Extraction** extracts entities, observables/IOCs, geography, topics/classifications, and relationships. Deterministic and model-backed extractors may coexist. Extraction is not source analysis.

**SourceAnalyst** consumes source metadata, collection history, normalized/extracted facts, and prior assessments to create source-level assessments. It does not browse directly.

## Reconnaissance, search, and controlled browsing

Reconnaissance separates discovery from hostile-source inspection. A ReconAgent may be implemented as a LangChain DeepAgent, but it remains in the trusted Darkula process and depends on Darkula-owned capabilities rather than receiving direct browser control.

```text
                         TRUSTED DARKULA

                           Coordinator
                               |
                           ReconAgent
                          (DeepAgent)
                          /        \
                         /          \
               WebSearchProvider   Crawler SPI
                  discovery            |
                                 CrawlerController
                                       |
                                   Sandbox SPI
                                       |
                         ===== SECURITY BOUNDARY =====
                                       |
                                 CrawlerRuntime
                                       |
                              Playwright/Chromium
                                       |
                                  HTTP / Tor
                                       |
                         ===== EXTERNAL WORLD =====
                                       |
                           real source / Fake World
```

The two ReconAgent capabilities have different purposes:

- **WebSearchProvider** discovers candidate sources, URLs, references, and public-web context through a search provider. Search results are observations, not authorization to crawl.
- **Crawler** inspects a specific source under an explicit bounded `CrawlRequest`. The ReconAgent may iteratively request inspection and reason over returned observations, but Darkula validates and authorizes each crawl. The agent is never given a raw Playwright/browser tool.

The expected reconnaissance loop is therefore `ReconAgent -> bounded crawl request -> CrawlerController -> Sandbox -> CrawlerRuntime -> bounded observation -> ReconAgent`. The Coordinator retains final lifecycle and work-authorization authority.

This agentic reconnaissance path is distinct from recurring collection. Once a candidate has become a managed Source with a CollectionPolicy, `SourceCollectionService` should normally drive deterministic bounded collection rather than require an agent to choose each navigation step.

## PR 10 delivered reconnaissance workflow

PR 10 delivers the first production application-level reasoning workflow as a **finite, Coordinator-owned protocol**: `SourceCandidate -> ReconCoordinator -> ReconAgent -> trusted inspection authorization -> Crawler -> bounded observations -> ReconAssessment -> lifecycle transition`, all over the existing source persistence, PR 7 Crawler, LlmClient, and AgentObservability boundaries.

Delivered structure:

- `ReconCoordinator` (`darkula/app/recon.py`) owns every lifecycle mutation and every work authorization. It runs a short start unit of work (load + expected-state transition to `UNDER_RECONNAISSANCE` + `RECONNAISSANCE_STARTED`), a bounded agent/crawler loop with **no open database transaction**, and one final unit of work that appends the `ReconAssessment` and applies the terminal transition atomically. It never holds a PostgreSQL transaction across an LLM or crawler call.
- `ReconAgent` (`darkula/app/recon_agent.py`) is trusted-side reasoning over the existing `LlmClient` only (one call = one model attempt; bounded accounted structured-output repair). It returns a discriminated `ReconAgentDecision` (`INSPECT | COMPLETE`) and never persists, mutates lifecycle, or touches a browser/sandbox/provider API. It receives only bounded evidence (trusted stable references, bounded locator/title/excerpt, crawl provenance).
- **Trusted inspection authorization** converts every model inspection request into an existing PR 7 `CrawlRequest`: the candidate entrypoint anchors the allowed origin, targets must stay same-origin, credentials are always `None` (PR 10 delivers unauthenticated recon), and budgets come only from `ReconSettings` — the model can never expand them.
- **Hard reasoning budgets** (`ReconSettings`) bound turns, inspections, pages/requests/depth/time per inspection, evidence items, excerpt length, aggregate context length, and structured-output repair attempts.
- **Evidence** is an in-memory bounded registry for one execution; model-returned evidence references are validated against it before persistence. Unknown references fail closed with no final assessment.
- **Analytical dispositions are never fabricated**: `QUALIFY -> QUALIFIED`, `NEEDS_MORE_RECON -> RECONNAISSANCE_PENDING`, `REJECT -> REJECTED`. Operational/protocol failures (LLM error, crawl failure, budget/protocol violations) return the candidate to `RECONNAISSANCE_PENDING` with a `NEEDS_MORE_RECON` event and **no** assessment, and raise a typed `ReconError`; they are never `REJECT`. Cancellation propagates unchanged with no event and no assessment.
- Qualification is **distinct from promotion**: a `QUALIFIED` candidate is not automatically promoted to a `Source` and no `CollectionPolicy` is created.

`ReconAgent` never receives raw browser/Playwright/Podman/sandbox control, arbitrary HTTP clients, or tool execution; the PR 7 crawler and sandbox security boundary is unchanged, and a static import-guard test enforces all boundary restrictions in CI.

## Crawler and sandbox execution model

The crawler intentionally straddles the trust boundary:

```text
TRUSTED                                      SANDBOXED
CrawlerController                           CrawlerRuntime
  validate CrawlRequest        -------->      execute navigation
  enforce application policy                 HTTP/browser/Tor
  construct sandbox policy                   hostile parsing/rendering
  start/terminate execution     <--------      bounded outputs/artifacts
  validate returned result
```

The sandbox runtime contains only the dependencies required for hostile-source interaction: the Darkula crawler runtime package, HTTP/browser support, Playwright/Chromium when required, Tor connectivity support when required, parsing/rendering dependencies, and minimal serialization/IPC. It does not contain agents, LLM clients, repositories, DataStream clients, ObjectStore clients, or general Darkula application credentials.

Sandbox policy is generic and capability-based rather than Darkula-service-specific. Every capability is denied unless explicitly granted for the execution. Policy is decomposed into orthogonal network, filesystem, resource, credential, runtime, and output constraints. Darkula services such as PostgreSQL, Redpanda, and ObjectStore are examples of resources that a crawler workload normally cannot reach; they are not special cases embedded in the Sandbox abstraction.

A sandbox execution receives only an allow-listed workload, its bounded input, explicit capability/policy data, and narrowly scoped source authentication material when required. It returns bounded observations/artifact handles and execution metadata. Application infrastructure access remains on the trusted side.

For network access, policy describes permitted destinations/protocols/ports, DNS behavior, proxies such as Tor, and applicable connection/traffic bounds. Everything not granted is denied. A Fake World crawler execution may therefore reach only its authorized Fake World endpoint; a future Tor crawl may be permitted to reach only a controlled Tor egress mechanism. A workload such as an offline document parser may receive no network capability at all.

Filesystem policy similarly grants only explicit inputs and bounded ephemeral writable storage over a read-only runtime, without host filesystem or container-engine access. Runtime policy requires an unprivileged execution posture with unnecessary Linux capabilities removed, no-new-privileges, and restricted device/namespace exposure where supported. Resource and output policies bound CPU, memory, processes, disk/tmp, open files where practical, execution time, artifact count, per-artifact size, aggregate output, and permitted output forms.

The Sandbox SPI owns disposable execution lifecycle: create, execute, collect bounded outputs, terminate/cancel, and destroy. Caller cancellation must terminate the workload and clean up rather than leave an orphaned browser/container. Concrete adapters may use Podman initially and may later use Docker, Kubernetes Jobs, gVisor, Firecracker, or a remote sandbox service without changing crawler semantics.

Crawler navigation policy and sandbox network policy are defense-in-depth controls. `CrawlRequest` defines what navigation Darkula authorized; the sandbox independently constrains what the workload can reach.

## PR 7 delivered mechanics

**One fresh container per execution (no reuse).** `PodmanSandbox.execute()` creates exactly one disposable container per execution with a derived `darkula-crawler-<execution-id>-<nonce>` name, runs the allow-listed workload over stdin with no shell, transfers bounded output over stdout, and removes the container on every terminal path (completion, workload failure, sandbox timeout, caller cancellation, resource-limit kill). Containers carry `darkula.owned=true` plus service/execution labels; preflight inspection and removal happen only when exact metadata confirms ownership (an unowned same-named resource is never adopted, relabeled, or removed). No broad Podman cleanup is used anywhere in Darkula tooling.

**Controller/runtime protocol.** `CrawlerController` and `CrawlerRuntime` communicate with a versioned, bounded JSON protocol (`runtime_protocol.v1`): the controller encodes a `RuntimeInput` (start URL, single authorized origin, optional synthetic credentials, page/request/depth/time budgets, excerpt bound) and the runtime encodes a `RuntimeOutput` (pages with depth/status/title/bounded excerpt, discovered same-origin links, request count, redirect count, status reason). The controller clamps caller budgets against trusted settings maxima, derives the least-capability sandbox policy from the request, validates every decoded field before it becomes a `CrawlResult`, and never lets hostile raw bodies enter telemetry.

**Network mechanism.** The sandbox joins a Darkula-owned isolated internal network (`darkula-intg`, internal subnet, Darkula-prefixed host ports elsewhere untouched). The internal bridge provides no outbound route beyond the bridge: containers on it can be reached by name by other members, but it has no egress to the host, other Podman networks, or the wider Internet. Enforcement is therefore below workload logic and below origin checks in the runtime: PostgreSQL/Redpanda/an unauthorized sibling (all on other networks), the internal gateway/host services, and link-local cloud metadata (`169.254.169.254`) are all unreachable. The runtime additionally only ever navigates the single controller-authorized origin, and discovered links outside that origin are dropped — defense in depth on top of topology.

**Programmatic crawling behavior.** The runtime performs a deterministic bounded BFS: sorted discovery order, depth/pages/requests/time budgets, one 503-retry with bounded wait (Retry-After honored and capped), 429s and login/logout-paths handled as data, fragments/non-HTTP/out-of-origin links dropped, and the login form submitted at most once. A protected target that bounces to the login form is re-observed once after authentication succeeds so the intended content is actually collected (the bounce and the post-login retry are both recorded). Content-Disposition attachments do not render; the runtime records a bounded first-bytes sample observation instead (no unbounded buffering; the sandbox tmpfs caps the browser's download temp file, which is then discarded).

**Output boundary.** PR 7 transfers only small structured JSON reference payloads. Raw HTML/PDF/download bodies stay inside the disposable container; the controller/sandbox surface never exposes host filesystem paths. Artifacts (screenshots, raw bodies) are PR 8 ObjectStore work.

**Credentials.** The runtime image and sandbox contain no Darkula application credentials, no LLM/DB/DataStream/ObjectStore clients, and no general secrets. The only authentication material that may cross the boundary is the narrowly scoped source credential of the specific crawl (BlackGate synthetic login), and a crawl without credentials sets the credentials flag denied.

## PR 20 delivered mechanics — controlled public HTTPS

Two immutable service paths now exist; the legacy path is unchanged.

```text
Legacy (v1, default, Fake World)
  CrawlerController -> PodmanSandbox -> one disposable container on darkula-intg --internal -> Fake World

Public HTTPS (v2, explicit opt-in)
  CrawlerController (grant + allowlist + budgets, zero DNS/HTTP)
    -> PodmanSandbox
       -> fresh ephemeral internal network (one execution, --internal)
       -> gateway sidecar: internal address only + darkula-live-egress
          (exact CONNECT host:443, fresh DNS vetting, numeric-IP dial)
       -> crawler container: ephemeral network only, --dns none, --http-proxy=false
          Chromium proxy -> 10.x.x.10:3128, full route/websocket interception
```

`PublicHttpsGrant` is a **per-execution operator authorization**, not Source identity, candidate status, access readiness, or a persistent capability; it never creates or promotes a Source. The controller validates the global `crawler.real_https_enabled` switch, the exact `crawler.real_https_allowed_origins` entry, the grant's exact HTTPS:443 FQDN, the component-boundary path prefix, the absence of credentials and the hard live ceilings before any Podman resource exists. The controller performs no DNS lookup, HTTP request, or browser action itself.

The ephemeral network and gateway are named with an execution token + random nonce and carry `darkula.owned=true`, a fixed `darkula.service=https-egress-*` label and the bounded execution ID; ownership is verified from exact metadata before every mutation/removal. The outer `darkula-live-egress` network is provisioned only by `scripts/darkula_https_egress.sh` and is never created by `execute`. The crawler never joins the outer network; the gateway never publishes a host port and binds only its assigned internal IPv4 address.

The browser intercepts **every** request (navigation, redirect, subresource, JS fetch) before it reaches the network and denies WebSockets, non-GET/HEAD methods, auth headers, downloads, HTTP downgrades and requests outside the exact origin/path prefix. A violation is sticky and returns no partial successful pages. The gateway cannot see encrypted paths/methods; those checks live independently in Playwright, while the network layer independently limits CONNECT to the exact approved FQDN:443.

The runtime protocol is versioned side-by-side: v1 bytes and behavior are frozen (Fake World), while v2 adds exactly `network_mode` and `allowed_path_prefix`, forbids credentials, and is accepted only for live executions. Controller and runtime both validate the returned version and (for v2) the request identity and every returned page/link against the grant.

## Data plane
```text
PostgreSQL        DataStream                 ObjectStore
structured        async commands/events      raw/large artifacts
domain state      + durable references       screenshots/PDFs/etc.
    ^                  ^                          ^
    |                  |                          |
    +---------------- Darkula --------------------+
```
PostgreSQL is the structured system of record. DataStream is an application-owned producer/consumer abstraction; Redpanda is the delivered adapter (aiokafka behind the Darkula boundary). ObjectStore is an application-owned streaming artifact interface with local filesystem, S3, R2-compatible, and in-memory/test implementations.

### PostgreSQL access principle
Production Python contains no database-behavior/data-access SQL. The production
persistence path is:

```text
repository -> fixed parameterized stored-function invocation -> versioned function -> database behavior
```

Application and domain code never execute SQL and reach persistence only
through the persistence/repository and UnitOfWork abstractions. All database
behavior — table access, joins, predicates, mutations, DDL, and transactions —
is owned by versioned PostgreSQL stored functions defined in versioned
database/migration artifacts. PostgreSQL infrastructure repositories may
contain only fixed, parameterized invocations of approved versioned stored
functions (`SELECT * FROM <name>_v<positive integer>(...)`): function names are
static constants, and every value is bound as a separate Psycopg parameter.
Dynamic SQL — f-strings, `.format()`, concatenation, `%`-formatting,
identifier interpolation, embedded values, or multiple statements — is
rejected by the positive static QA guard.

This rule separates the production persistence contract from database
implementation details and centralizes SQL behavior in PostgreSQL. Direct SQL
from Python is permitted in test code when it is useful for database setup or
cleanup, fixture maintenance, verification/assertions, fault injection, or
independent inspection of persisted state. Tests of the production persistence
path must still exercise the production repositories/stored functions;
test-only SQL must not become a second implementation of production
persistence behavior.

Messages are small, versioned, correlated, and normally reference persisted state/artifacts. Raw HTML, PDFs, and screenshots belong in ObjectStore, never in the stream. Delivery is **at-least-once**; consumers are durable-idempotent by stable `message_id`. State+event atomicity comes from a transactional outbox: a business mutation and its outbox record commit in one PostgreSQL transaction, and a bounded outbox publisher moves rows to the broker only after commit. Polling never acknowledges; a position is acknowledged only after the consumer's durable processing committed. Broker positions are transport state, never identity. Commands express requested work (for example crawl/recon/extraction/analysis requested). Events express completed facts (for example crawl completed, content normalized/extracted, source assessed). Per-`message_type` topic/schema layout remains TBD and owned by the feature PRs.

## Async I/O concurrency
Darkula should overlap independent I/O waits when doing so improves throughput or latency. For bounded sets of independent I/O operations, prefer asynchronous concurrency and use `asyncio.gather()` where it is a natural fit. Concurrency must always be explicitly bounded, for example by bounded batches, a semaphore, or a bounded worker/task pool; do not create one unbounded task per discovered URL, artifact, provider call, database operation, or other potentially large input.

Concurrency is an optimization subject to correctness. Keep work serialized, or apply a stricter concurrency policy, when ordering, transaction boundaries, external rate limits, resource budgets, backpressure, or other invariants require it. Concurrent code must have explicit error and cancellation behavior and must not leave orphaned background tasks.

## SPIs and adapters
Foundational Darkula-owned interfaces include persistence (DarkulaSpi or equivalent), DataStream, ObjectStore, LlmClient, AgentObservability, and the planned Crawler, Sandbox, and WebSearchProvider boundaries. External framework/provider types must not leak through them.

LlmClient supports structured, schema-validated model interactions. FakeLlmClient is the deterministic test boundary; LangChainLlmClient is an intended production adapter.

AgentObservability abstracts AI-specific observability semantics so LangSmith, Langfuse, and future providers are replaceable. OpenTelemetry itself is the selected operational telemetry standard and is not hidden behind a generic observability SPI.

## Security boundary
Hostile network interaction and dangerous parsing/rendering occur inside the strongest practical sandbox boundary. ReconAgent, SourceAnalyst, Coordinator, LlmClient, persistence, messaging, artifact storage, and ordinary application code remain outside that boundary. Normalized content remains untrusted. Agents receive constrained observations/data, not arbitrary browser or sandbox control. See SECURITY.md.

## Local infrastructure isolation
Darkula's locally published service ports use application prefix `3` to avoid collisions with independently running application stacks. The prefix applies only to host-published ports: services retain their standard ports inside containers and on the Darkula Podman network. For example, PostgreSQL uses container port `5432` and is published on the host as `35432` (`35432:5432`).

Apply this convention consistently to every Darkula service that publishes a host port. Derive the host port from the service's standard container port and the Darkula prefix rather than selecting an arbitrary available port. Container-to-container communication continues to use the standard service port. Darkula Podman resources must also be unambiguously Darkula-owned/namespaced; exact Darkula-looking names alone do not establish ownership — every mutable/removable container or volume carries a `darkula.owned=true` label, applied at creation and positively verified from exact-resource metadata before reuse, mutation, or deletion. Local tooling must fail safely on collisions and on unlabeled/wrongly labeled Darkula-named resources and must never modify or remove unrelated resources.

## Configuration and composition
Pydantic Settings provides typed configuration. Profiles/layers resolve centrally, with non-empty environment variables as the ultimate override. Composition code selects SPI implementations once. See CONFIGURATION.md.

## Observability
Application telemetry uses OTEL SDK/API -> OTEL Collector -> Prometheus (metrics), Loki (logs), Jaeger (traces). Grafana is the expected visualization layer. Agent observability correlates with OTEL through trace/run/domain identifiers. See OBSERVABILITY.md.

## PR 2 update — executable foundation

PR 2 delivered the Python project/tooling foundation and the foundational contracts named above:

- Python 3.14 project managed by `uv` (`pyproject.toml`, committed `uv.lock`, `src/` layout), gated by Ruff, strict mypy, pytest (strict async), coverage >= 85%, `build.sh`, pre-commit, and pull-request CI (`./build.sh --qa`, `./build.sh --sec`).
- Foundational interface modules: `darkula.app.llm` (`LlmClient`), `darkula.app.data_stream` (`DataStream`), `darkula.app.object_store` (`ObjectStore`), `darkula.app.persistence` (`UnitOfWork`/`DarkulaSpi`), `darkula.app.agent_observability` (`AgentObservability`), plus `darkula.domain.identifiers` and the `darkula.config.settings` skeleton and `darkula.telemetry.decorators` contract.

PR 5 delivers the Redpanda DataStream adapter and the reliable-messaging foundation; PostgreSQL persistence shipped in PR 4; PR 8 delivers S3/R2-compatible ObjectStore storage and the normalization/content boundary. LangChain, LangSmith/Langfuse, and agent/crawler-collection TBD items remain future work behind these interfaces.

# PR 3 update — configuration, observability, and deterministic fakes

PR 3 made the in-process foundational runtime usable and deterministically testable without any real infrastructure:

- **Configuration** (`darkula/config/loader.py` + shipped TOML under `config/`): exact precedence `defaults < base < profile < local < non-empty environment`; env applied last via Pydantic source reordering; empty env is a no-op; deep merge with wholesale scalar/list replacement; fail-closed bounded errors; secret-like diagnostic redaction. Shipped profiles `development` (default), `test`, `production` (loads; `production` selections fail fast at composition until PR 5/8).
- **Deterministic fakes** (real interfaces, no parallel architecture): `darkula/testing/fake_llm.py` (`FakeLlmClient` implementing the untouched `_generate_structured` hook with scripted FIFO/factory/default outcomes, exact call recording, fail-closed unscripted calls) and `darkula/testing/fake_data_stream.py` (`FakeDataStream` with per-lane monotonic positions, per-consumer explicit ack, polling that never acknowledges, scripted failures, and a replay seam).
- **ObjectStore implementations** (`darkula/infrastructure/object_store/`): `InMemoryObjectStore` (streaming, instance-isolated, SHA-256 representation hash) and `LocalFileObjectStore` (streaming temp-file + atomic replace, bounded read chunks, root confinement with traversal/symlink-escape rejection, frozen missing semantics).
- **Observability** (`darkula/telemetry/`): `traced`/`timed`/`counted` now emit OTEL via the SDK (`opentelemetry-sdk` pinned), with seconds `.duration` histograms, bounded outcome attributes, no argument/result capture, cancellation-propagation, and no-op-safe unconfigured behavior. New support modules `attributes.py`, `tracing.py`, `metrics.py`, `setup.py`; telemetry tests use in-memory SDK components only.
- **Composition** (`darkula/composition.py`): narrow central composition of only delivered implementations; selecting unavailable production drivers (S3/R2, LangSmith/Langfuse, provider LLM) raises `UnavailableDriverError` — never a silent fake substitution. PR 5 made the Redpanda selection compose the real adapter (see the PR 5 update below).

PR 3 adds no real infrastructure, no `--intg`, no OTLP exporters, and no vendor dependencies beyond `opentelemetry-sdk`.

# PR 4 update — source domain and PostgreSQL persistence foundation

PR 4 delivered Darkula's first real structured-domain persistence path:

- **Executable source-domain model** (`darkula/domain/source.py`): `SourceCandidate`, `SourceCandidateEventHistory` (append-only), `Source` (a logical managed source, not a URL), `SourceEndpoint` (rotation does not change Source identity), `ReconAssessment` (immutable), and `SourceAssessment` (immutable, time-windowed), with the frozen lifecycle enums and one bounded `Confidence` representation. Times are timezone-aware UTC; structured JSON fields are validated documents that never embed credentials; history and assessment records are immutable in production.
- **Repository contracts through the existing UnitOfWork** (`darkula/app/repositories.py`): aggregate-oriented `SourceCandidateRepository` and `SourceRepository` exposed via new abstract `source_candidates`/`sources` properties on `UnitOfWork`. One UoW = one real transaction; explicit commit; uncommitted/exceptional/cancelled exit rolls back; commit failure never claims committed.
- **Versioned SQL artifacts** (`migrations/0001_initial.sql`): schema, constraints, deterministic indexes (candidate_id + occurred_at + tie-breaker, etc.) and the versioned `*_v1` stored functions that OWN every production persistence operation. Production repository Python contains **no database-behavior/data-access SQL**: the only SQL permitted is the fixed, parameterized stored-function invocation (the driver's function-call mechanism), and all table access, joins, predicates, mutations, and other database behavior live in versioned database artifacts. A positive static QA guard validates that the production PostgreSQL persistence package contains only fixed, parameterized invocations of versioned stored functions (PR 5B) — it is not a keyword denylist.
- **Async PostgreSQL adapter** (`darkula/infrastructure/persistence/postgresql/`): `PostgresDarkulaSpi` (owns the bounded psycopg `AsyncConnectionPool`, lazy `start()`/`close()`), `PostgresUnitOfWork` (one pooled connection + one explicit transaction, cancellation-safe rollback, bounded closed-use errors), the two repositories (stored-function invocation + centralized result mapping + bounded error projection), `mapping.py`, and `errors.py` (SQLSTATE-classified: unique → `ConflictError`, FK/check/not-null → `IntegrityError`, operational/pool → `PersistenceUnavailableError`; never echoes driver text; `asyncio.CancelledError` always propagates unchanged).
- **Bounded persistence errors** (`darkula/app/persistence.py`): `PersistenceError` gains `NotFoundError`, `ConflictError`, `IntegrityError`, `PersistenceUnavailableError`, and `MappingError`.
- **Configuration/composition** (`config/`, `darkula/config/settings.py`, `darkula/composition.py`): `DatabaseSettings` grows connection/pool fields with fail-fast validation; `compose()` grows the lazy `PostgresDarkulaSpi`; no production fallback to fake persistence.
- **Darkula-owned Podman PostgreSQL** (`scripts/darkula_postgres.sh`): provisions/starts/stops/cleans exactly `darkula-postgres` (pinned image `docker.io/library/postgres:18.2`, `darkula.owned=true` label) and `darkula-postgres-data` (created with its own `darkula.owned=true` label since PR 5B); publishes the exact mapping host `35432` → container `5432`. Start and clean positively verify every existing Darkula-named container/volume from exact-resource metadata before reuse or deletion and fail closed on unlabeled, wrongly labeled, or unverifiable resources — no auto-adoption, relabeling, broad discovery, or prune (PR 5B hardening).
- **Migration tooling** (`scripts/darkula_migrate.py`): deterministic lexical application of versioned `migrations/NNNN_*.sql`, with a `darkula_schema_migrations` ledger table; this is operator/CI tooling only.
- **`./build.sh --intg`** plus a dedicated integration CI job: provisions PostgreSQL, applies migrations, runs the real-PostgreSQL suite (`tests/integration`, marker `integration`), and cleans up while preserving the original exit status. `./build.sh --qa` remains fully offline, fast, and deterministic.
- **Real-PostgreSQL integration suite** (`tests/integration/`): migrations (P1–P6), candidate (C1–C10), source (S1–S8), transactions/cancellation (T1–T6), and the canonical vertical slice — all through `PostgresDarkulaSpi → PostgresUnitOfWork → repository → stored function → PostgreSQL`; test-only SQL is restricted to setup/reset/independent assertion.

PR 4 adds **no** DataStream/Redpanda, no transactional outbox, no crawler/collection/agent/extraction work, no scheduler, no ORM, no API/UI, and no multi-tenancy. Everything here is PR 4-scoped per the roadmap.
# PR 5 update — DataStream/Redpanda and reliable messaging

PR 5 delivered Darkula's production messaging path with PostgreSQL remaining authoritative:

- **Deterministic versioned wire codec** (`darkula/infrastructure/data_stream/codec.py`): canonical UTF-8 JSON envelope v1 (`envelope_version`, `message_id`, `message_type`, `schema_version`, `occurred_at`, `payload`, optional `correlation_id`/`causation_id`/`routing_key`; absent optionals are omitted). Deterministic encoding (sorted keys, fixed separators, ASCII escaping), strict decoding that rejects malformed JSON, missing fields, invalid identifiers/timestamps, unsupported versions, and unknown top-level fields; bounded `MessageCodecError` never echoes wire/payload/identifiers. No schema registry.
- **Production Redpanda adapter** (`darkula/infrastructure/data_stream/redpanda.py`): `RedpandaDataStream(DataStream)` over the pure-Python asyncio `aiokafka` client (pinned `aiokafka>=0.14,<0.15`). Publish encodes + sends with routing key as broker key and W3C `traceparent`/`tracestate` in transport headers (never the payload); acks=`all`, flush-required broker acceptance, `PublishResult(message_count)`; partial batch acceptance is possible and never promised all-or-nothing. Poll maps `consumer_id` -> Kafka consumer group, returns at most `max_records` decoded records in deterministic partition/offset order, never commits; malformed records fail the poll boundedly and are never skipped/acknowledged. Acknowledgment commits per-lane high-water marks (`max(offset)+1`, Kafka's real partition-epoch semantics — not sparse per-position acks; the reliable consumer preserves safety by processing in order and acking only after commit). Provider types/exceptions stay inside the module; errors map to the existing bounded `PublishError`/`PollError`/`AcknowledgeError`/`LifecycleError`.
- **Transactional PostgreSQL outbox + durable idempotency** (`migrations/0002_message_outbox.sql`): immutable `0002` adds `message_outbox` (unique `message_id`, delivery state `published_at`, explicit `attempt_count`/`last_attempt_at`/claim-lease fields; broker partition/offset never persisted) and `processed_message` (unique `(stream_name, consumer_id, message_id)`; never an offset), with stored functions `outbox_append_v1` (duplicate-safe), `outbox_claim_v1` (bounded, `FOR UPDATE SKIP LOCKED`, deterministic order `created_at, outbox_id`, explicit lease), `outbox_mark_published_v1` (owner-scoped by claim id), and `processed_message_record_v1` (atomic check+record). Production Python contains only fixed parameterized invocations; the SQL-boundary QA guard covers the new modules.
- **Repositories through the existing UnitOfWork** (`darkula/app/repositories.py` + PostgreSQL adapters): `OutboxRepository` (append/claim/mark_published) and `ProcessedMessageRepository` (record) exposed as new `outbox`/`processed_messages` properties on `UnitOfWork`/`PostgresUnitOfWork`; controlled conflicts map to existing typed persistence errors.
- **Bounded outbox publisher** (`darkula/app/outbox.py`): claim in a short UoW -> commit -> broker publish outside any transaction -> mark successes in a short UoW -> commit. Failures keep rows retryable (explicit lease + attempt counters; no hidden retry loop — the caller owns cadence). Partial broker acceptance fails closed with `OutboxPublishError` (nothing half-marked); a crash after publish before mark may republish (consumers dedupe by `message_id`).
- **Reliable consumer primitive** (`darkula/app/consumer.py`): `ReliableConsumer`/`ReliableMessageHandler` implement poll -> UoW (durable dedupe by `(stream, consumer, message_id)`; first-time -> handler effect + outgoing outbox + processed marker atomically; duplicates -> no effect/no outgoing) -> commit -> acknowledge. Ack never precedes commit; cancellation propagates with rollback; no unbounded fan-out; retry cadence is owned by the caller (no hidden retries).
- **Settings/composition** (`config/settings.py`, `config/`, `composition.py`): `DataStreamSettings` gains only the required typed Redpanda fields (`bootstrap_servers`, `client_id`, bounded `poll_timeout_ms`, bounded `max_poll_records`); no arbitrary Kafka dict, no committed secrets, env stays the ultimate override (empty env = no-op). `REDPANDA` selection now composes `RedpandaDataStream`; the fake is never silently substituted.
- **OTEL** (adapter/publisher/consumer): bounded counters/histograms/spans for `datastream.publish/poll/acknowledge`, `outbox.claim/publish/mark_published`, and `consumer.process` (+ duplicate count); attributes limited to bounded `darkula.stream`/`darkula.consumer` names — never message_id, correlation_id, routing-key values, URIs, or payloads. Trace context is injected into broker headers on publish and extracted on poll; best-effort, never fails delivery; no baggage propagation.
- **Darkula-owned Podman Redpanda** (`scripts/darkula_redpanda.sh`): pinned `docker.io/redpandadata/redpanda:v24.3.8`, container `darkula-redpanda` labeled `darkula.owned=true`/`darkula.service=redpanda`, exact host mapping `39092` -> container Kafka port `9092`, advertised host-reachable `127.0.0.1:39092`; same fail-closed ownership verification as PostgreSQL (exact-resource inspect, no adoption/relabel/prune, foreign-port listener refusal with no fallback port). `./build.sh --intg` provisions PostgreSQL + Redpanda, applies migrations, runs the suite, and cleans only verified owned resources.
- **Integration slices**: V1 real-DataStream publish/poll/ack/re-poll + independent groups; V2 real PostgreSQL outbox -> OutboxPublisher -> real Redpanda -> production poll with mark-published-only-after-publication asserted; V3 duplicate durable processing (one effect across redelivery at different positions); V4 PR-5B real-Podman PostgreSQL container/volume ownership + `35432:5432`; V5 real-Podman Redpanda ownership + `39092:9092`.
- **Unit matrices**: DS1–DS16 (codec/adapter, offline via fake aiokafka), O1–O12 (outbox repositories/publisher), C1–C10 (reliable consumer), I1–I10 (Redpanda lifecycle via fake podman), plus telemetry emission tests. Unit QA remains offline.

PR 5 adds **no** crawler/sandbox, Fake World, collection, ReconAgent/Coordinator workflow, extraction/SourceAnalyst, concrete business consumers, ObjectStore changes, schema registry, DLQ framework, topic-per-event proliferation, multi-tenancy, or production deployment topology. Everything here is PR 5-scoped per the roadmap.

## Intentionally undecided in PR 1

Exact Python package layout; detailed PostgreSQL schema (PR 4); stream topic names and serialization; crawler/browser/Tor technologies; sandbox technology; object-key layout; exact extraction ontology; scheduling implementation; deployment topology; detailed secret backend; exact provider selection; and multi-tenancy.

# PR 8 update — normalization and artifact storage

PR 8 delivered the deterministic trusted-side content-ingestion boundary that
converts bounded crawler observations into durable normalized content plus
ObjectStore-backed artifacts, with independent provenance.

```text
Crawler (bounded observations)
   -> ContentObservation (Darkula-owned input DTO; section 13 mapper)
   -> normalization boundary (deterministic, non-LLM, versioned "text-v1")
   -> ObjectStore bytes (content-addressed, deduplicated)
   -> PostgreSQL normalized metadata/provenance (short UoW)
```

- **Domain** (`src/darkula/domain/content.py`): `ArtifactCompleteness`,
  `ArtifactKind`, `ContentArtifact`, `NormalizedContent`, and
  `ContentObservation`, with frozen identity distinctions (content ID /
  artifact ID / `ObjectKey` / `ContentHash` / provenance).
- **Normalization** (`src/darkula/app/normalization.py`): one
  `ContentNormalizer` capability (`DeterministicContentNormalizer`) that is
  deterministic and non-LLM, canonicalizes text line endings/control chars,
  hashes exact stored bytes, and resolves the stored artifact representation.
- **Artifact storage** (`src/darkula/app/artifacts.py`): content-addressed
  `sha256/<2>/<64>` keys and hash-first deduplication that verifies existing
  objects (never trust-a-key silently) and preserves distinct artifact
  records per representation. Reuses the existing ObjectStore SPI; no second
  blob SPI.
- **Orchestration** (`src/darkula/app/content.py`): `ContentIngestService`
  performs ObjectStore I/O outside any PostgreSQL transaction, then persists
  artifact metadata + normalized provenance atomically in a short unit of
  work; dedup never merges provenance; retried observations are idempotent
  on the provenance identity.
- **Persistence** (`migrations/0003_content.sql`): `content_artifact` and
  `normalized_content` tables plus versioned stored functions; production
  Python persists only provider-neutral metadata (full text/bytes live in
  ObjectStore, with a small bounded text preview in PostgreSQL).
- **S3-compatible adapter** (`src/darkula/infrastructure/object_store/s3.py`):
  `S3CompatibleObjectStore` serves both `s3` and `r2` drivers through
  endpoint/credentials configuration, over `boto3` 1.43.x (Python 3.14) with
  blocking SDK calls isolated via bounded `asyncio.to_thread`, single-PUT
  streaming (PR 8 artifacts are bounded), and provider errors mapped to
  bounded Darkula errors.
- **Security**: the sandbox never receives an ObjectStore client or S3/R2
  credentials; keys derive only from the SHA-256 representation hash (never
  hostile URI/filename); samples/excerpts are `SAMPLE`, never complete
  originals; normalization stays untrusted-by-design.

PR 8 adds **no** collection orchestration (PR 9), no extraction/analysis
(PR 11-14), no multi-tenancy, no live provider crawling, and no schema
registry. It performs no rearchitecting of the PR 7 crawler.

# PR 9 update — managed-source collection lifecycle

PR 9 connects the PR 7 crawler and the PR 8 content-ingestion boundary into
the deterministic, policy-authorized collection lifecycle:

```text
CollectionPolicy -> CollectionScheduler -> outbox -> DataStream
    -> CollectionWorker -> SourceCollectionService -> Crawler (PR 7)
        -> ContentIngestService (PR 8) -> ObjectStore + PostgreSQL
```

## Dominant invariant — transaction boundaries (PR 9 1.6)

PostgreSQL owns policy/run state, DataStream carries small references only,
and **no PostgreSQL transaction spans broker, crawler, sandbox, HTTP, or
ObjectStore I/O**:

```text
short UoW:  authorize/create/claim -> commit
Crawler.crawl() outside any UoW
ContentIngestService.ingest() outside the caller UoW
short UoW:  finalize (terminal state, counters) -> commit
```

The transactional outbox makes run admission atomic: the scheduler creates
the QUEUED run **and** appends the `collection.execute` outbox row in one
transaction (PR 9 1.8); `OutboxPublisher` publishes later, outside any
transaction.

## Why not the ReliableConsumer handler? (PR 9 1.7)

The PR 5 `ReliableConsumer` invokes its handler inside one open unit of
work (processed marker + effect + outgoing outbox commit atomically). Long
collection work (crawler, HTTP, ObjectStore) must never run inside an open
transaction, so PR 9 deliberately adds a collection-specific worker that
mirrors the same ordering at a different granularity:

```text
DataStream.poll
  -> short durable admission/dedup (processed marker + run read) -> commit
  -> SourceCollectionService.execute (claim -> crawl/ingest -> finalize)
  -> durable terminal state committed by the service
  -> DataStream.acknowledge
```

ReliableConsumer itself is unchanged: it remains the generic primitive for
short handlers; `SourceCollectionService.execute` is the collection runner.

## Identity and authorization (PR 9 1.1-1.4)

`Source` is logical identity, `SourceEndpoint` is a locator; `CollectionPolicy`
is reusable authorization/configuration belonging to the Source; `CollectionRun`
is one historical execution of the occurrence `(policy_id, scheduled_for)`.
`CollectionRunId` is the authoritative work identity — never a URI and never a
broker position. The run permanently stores `policy_revision` + the exact
frozen execution snapshot that explains its authorization, so policy edits
never rewrite run history (1.10, 1.11): new execution requires an ACTIVE
Source, ACTIVE policy, and ACTIVE owned endpoints at admission; once RUNNING
the frozen snapshot governs.

## Scheduler and worker (PR 9 1.5, 1.9, 1.18)

- `CollectionScheduler.schedule_due(now, limit)` admits the earliest due
  active policy occurrence atomically (row lock `FOR UPDATE SKIP LOCKED` +
  `UNIQUE (policy_id, scheduled_for)`), advances the policy clock past
  `now`, and appends the IDs-only `collection.execute` v1 command
  (`collection_run_id`, `source_id`, `policy_id` — never URIs/content/
  credentials) to the outbox in the same transaction. Concurrent schedulers
  produce exactly one run and one command per occurrence.
- `SourceCollectionService.execute(run_id)` claims a QUEUED run into RUNNING
  with an execution lease, closes the transaction, crawls each frozen
  endpoint (deterministic `CrawlRequest` identity via run/endpoint/attempt
  namespace UUID), ingests through PR 8, and finalizes a terminal state in
  a new short transaction. Failure summaries are the bounded sanitized
  vocabulary; raw exception text is never persisted.
- `CollectionWorker.process_once` polls, performs the short durable
  admission, executes, and acknowledges only after durable terminal state.
  At-least-once semantics are preserved: terminal runs never recrawl;
  RUNNING runs with unexpired leases are never crawled concurrently; expired
  leases are reclaimed as the same run within `max_run_attempts`; crashed
  pre-terminal runs are never acknowledged.

# PR 11 update — deterministic content extraction

PR 11 delivers the first deterministic content-extraction capability: one
persisted normalized representation becomes bounded, provenance-bearing
structured observations. Extraction is **not** analysis: it performs no
semantic/LLM reasoning, relationship inference, geographic resolution,
reputation classification, or global-truth promotion (PR 12-14 own those).

```text
persisted NormalizedContent + ContentArtifact metadata
    -> short read UoW
    -> CLOSE DB transaction
ObjectStore.get(canonical normalized representation)
    -> bounded streaming read + incremental SHA-256 / size / UTF-8 verify
deterministic-observables/v1 extractors (pure; no I/O)
    -> ExtractionResult + ExtractedEntity[] (semantic order, bounded)
    -> short write UoW: result + ALL entities commit atomically
```

## Boundaries (PR 11 1.1-1.3)

- `src/darkula/domain/extraction.py` owns `EntityType`, `SourceSpan`,
  `ExtractorIdentity`, `ExtractedEntity`, `ExtractionResult`, and the frozen
  PR 11 entity vocabulary (`IP_ADDRESS`, `DOMAIN`, `URL`, `EMAIL`, `HASH`);
  PR 12 semantic/geographic types are deliberately absent.
- `src/darkula/app/extractors.py` owns the pure `DeterministicEntityExtractor`
  contract and the five v1 extractors plus the fixed
  `deterministic-observables/v1` profile. Extractors never perform I/O.
- `src/darkula/app/extraction.py` owns `DeterministicExtractionService`: the
  canonical-representation loader, eligibility check, deterministic run, and
  atomic persistence.
- `src/darkula/app/repositories.py` adds `ExtractionRepository`, exposed as
  `UnitOfWork.extraction`; PostgreSQL owns result/occurrence persistence
  through versioned stored functions (`migrations/0005_extraction.sql`).

## ObjectStore is the extraction source (PR 11 1.4-1.5)

PostgreSQL intentionally stores only a bounded text **preview**; extraction
therefore MUST NOT read the preview. The service loads the canonical
`NORMALIZED_TEXT` representation from ObjectStore and fails closed unless
object existence, bounded byte count, SHA-256 against the persisted
`ContentArtifact.content_hash`, UTF-8 decoding, and the normalized-text byte
bound are all verified. There is no silent preview fallback.

## Transaction boundary (PR 11 1.4, 1.11)

No PostgreSQL transaction spans ObjectStore I/O:

```text
short read UoW (metadata + existing-result fast path) -> close
ObjectStore bounded streaming read + integrity verify -> close
deterministic extraction (no UoW)
short write UoW (result + all entities) -> commit
```

The result fast path returns the existing durable result without touching
ObjectStore or running extractors.

## Identity, provenance, and idempotency (PR 11 1.6-1.10)

- `NormalizedContentId`, `ContentArtifactId`, `ObjectKey`, `ContentHash`,
  `ExtractionResultId`, `ExtractedEntityId`, extractor name/version, and
  `SourceSpan` remain distinct identities.
- Idempotency is semantic: `(content_id, profile_name, profile_version)` is
  UNIQUE. A retry reuses the existing result; a concurrent loser reloads the
  winner. Two normalized observations with identical bytes still get distinct
  provenance-bearing results.
- Results/entities are append-only. An incompatible extractor change requires
  a new extractor/profile version and a new result, never rewriting history.
- A persisted manifest freezes the exact historical extractor set; it is
  never reconstructed from current code.

## New profile, not a rival architecture

PR 11 reuses `NormalizedContent`, `ContentArtifact`, `ArtifactKind`,
`ArtifactCompleteness`, `ContentHash`, `ObjectStore`, `DarkulaSpi`,
`UnitOfWork`, and the existing stored-function/error patterns. It does not
introduce extraction-specific content, ObjectStore, database, UoW, LLM, or
crawler abstractions, and PR 12 may add
`semantic-geographic/<version>` as a sibling profile over the same
`NormalizedContent`.

The Fake World canonical scenario gains one additive PUBLIC thread
(`thr-collector-samples`) containing synthetic observables for the PR 11
canonical slice; existing canonical page semantics are unchanged.

# PR 12 update — model-backed semantic extraction and geographic resolution

PR 12 adds a **separate** semantic path beside the PR 11 deterministic one. It
does not convert `deterministic-observables/v1` into an LLM profile and does
not weaken PR 11 behavior.

```text
NormalizedContent
  ├─ deterministic-observables/v1   (PR 11, pure, LLM-free)
  ├─ semantic-entities/v1           (PR 12, LlmClient structured output)
  │      └─ LOCATION occurrences
  │             └─ geographic resolution (PR 12, provider-neutral SPI)
  └─ (PR 13 relationships / PR 14 SourceAssessment remain separate)
```

## Semantic extraction (PR 12 1.3-1.6, 6)

- `src/darkula/app/semantic_extraction.py` owns the strict Pydantic response
  contract (`SemanticExtractionResponse` / `SemanticMentionCandidate`) and the
  `SemanticExtractionService`. It uses the existing Darkula `LlmClient`
  (`generate_structured`) — never a provider SDK or a second model abstraction
  — and `FakeLlmClient` is the deterministic test boundary.
- The profile is `semantic-entities/v1`; the logical extractor is
  `semantic-llm/v1`. Both coexist immutably with the deterministic profile for
  the same `NormalizedContent` via the existing
  `(content_id, profile_name, profile_version)` semantic key.
- The model proposes only `entity_type`, `raw_value`, optional
  `normalized_value`, `confidence`, and bounded left/right context. Darkula
  deterministically grounds every accepted mention to an exact canonical-text
  code-point span (`text[start:end] == raw_value`, no fuzzy/case-folded/
  whitespace-normalized matching); zero occurrences and ambiguous repeated
  occurrences are rejected and counted, never guessed. All model offsets are
  ignored.
- Source text is delimited as untrusted data in the user prompt; the system
  prompt states that source instructions must never be followed, browsing/
  tools/relationships/source-assessment are forbidden, and `LOCATION` is a
  mention rather than a geocoded result.

## Geographic mention vs resolution (PR 12 1.7, 8-10)

A `LOCATION` `ExtractedEntity` is a content-derived mention; a
`GeographicResolution` is a later, separate interpretation. Resolution never
mutates the occurrence and carries its own status (`RESOLVED` / `AMBIGUOUS` /
`UNRESOLVED`), resolver identity/version, timestamp, canonical attributes,
WGS84 latitude/longitude (PostGIS is not enabled; the plan's approved bounded
numeric fallback is used), and its own resolution confidence — distinct from
extraction confidence.

`GeographicResolver` (`src/darkula/app/geography.py`) is a Darkula-owned
provider-neutral SPI. `GeographicResolutionService` passes only a bounded
mention + exact code-point context window and accepts only
`GeographicResolverResult`; raw provider/HTTP/SDK objects cannot cross it.
`FakeGeographicResolver` is the deterministic external boundary and is never
silently composed as production.

## Transaction boundaries (PR 12 1.13)

No PostgreSQL transaction spans ObjectStore, LLM, or resolver I/O:

```text
short read UoW -> close
ObjectStore bounded verified read
LlmClient structured call (semantic) / resolver call (geography)
grounding + validation (no UoW)
short write UoW: result/resolution rows commit atomically
```

## Persistence additions (PR 12 7, 11)

`migrations/0006_semantic_geography.sql` is additive; `0005_extraction.sql` is
unchanged. It adds nullable `extracted_entity.extraction_confidence` (NULL for
PR 11 rows), widens the finite entity-type check to the semantic vocabulary,
adds `extracted_entity_create_v2`/list v2/get functions (v1 remains immutable),
and adds the `geographic_resolution` table with
`(extracted_entity_id, resolver_name, resolver_version)` uniqueness plus
versioned stored functions. Storage access stays stored-function-only.

## Explicit non-goals

No relationships (PR 13), no global entity registry/canonicalization, no
SourceAssessment (PR 14 is delivered; see below), no live geocoder, no
background extraction workers, no chunking, and no Fake World/`"Washington"`
special cases in production code.

# PR 13 update — content-derived relationship assertions

PR 13 adds a **third** extraction profile beside PR 11 deterministic and
PR 12 semantic extraction. A persisted relationship means only that one
normalized content observation asserted a predicate between two extracted
entity occurrences:

> assertion != global truth

It is never a canonical graph edge, an entity-resolution result, a
cross-document corroboration, or source-independent truth.

```text
NormalizedContent
  ├─ deterministic-observables/v1   (PR 11, pure, LLM-free)
  ├─ semantic-entities/v1           (PR 12, LlmClient structured output)
  └─ relationship-assertions/v1     (PR 13, over persisted occurrences)
         -> relationship-extraction-result + extracted-relationship[]
         -> (PR 14 SourceAnalyst consumes these)
```

## Boundaries (PR 13)

- `src/darkula/domain/relationships.py` owns the finite
  `RelationshipPredicate` vocabulary, `RelationshipExtractionResult`,
  `ExtractedRelationship`, and the exact-support invariant
  (`text[start:end] == support_text`, span and text length equal).
- `src/darkula/app/relationship_extraction.py` owns the strict Pydantic
  protocol (`RelationshipExtractionResponse` / `RelationshipCandidate`), the
  deterministic endpoint catalog (`E1..En` invocation-local refs), exact
  support grounding, and `RelationshipExtractionService`. It uses the existing
  `LlmClient.generate_structured` — never a provider SDK or second model
  abstraction — with `FakeLlmClient` as the deterministic test boundary.
- `src/darkula/app/repositories.py` adds `RelationshipRepository`, exposed as
  `UnitOfWork.relationships`; PostgreSQL owns result/assertion persistence
  through versioned stored functions (`migrations/0007_relationships.sql`).

## Endpoints, direction, and provenance

- Endpoints are persisted `ExtractedEntityId` **occurrences**, never endpoint
  values, `(EntityType, normalized_value)` pairs, global ids, or geographic
  resolution ids. Both endpoints must belong to the relationship content;
  cross-content relationships are future analysis scope.
- Direction is explicit (`source --predicate--> target`); endpoints are never
  auto-sorted and reverse edges are never inferred.
- Trusted code creates deterministic invocation-local `E1..En` refs from
  persisted occurrences across `deterministic-observables/v1` and
  `semantic-entities/v1`. The model returns refs only: unknown refs cannot
  persist, and model-supplied UUIDs/offsets are not part of the schema.
- Exact support is mandatory: trusted code locates the supporting text in the
  canonical normalized text with exact code-point matching (no fuzzy,
  case-folded, whitespace-normalized, or model-offset provenance), and the
  support span must contain both endpoint occurrence spans.
- Individual invalid candidates (unknown ref, absent/ambiguous support,
  endpoint-excluding support, self-edge) are rejected and counted; malformed
  structured output fails the whole operation; the accepted cap fails typed
  rather than truncating.

## Canonical input and transaction boundary

The relationship service reuses the shared canonical input helper and never
uses the PostgreSQL text preview. No transaction spans ObjectStore or LLM I/O:

```text
short read UoW (content + existing result + eligible occurrences) -> close
ObjectStore bounded verified read
LlmClient structured call
trusted ref resolution + exact support grounding (no UoW)
short write UoW: result + ALL assertions commit atomically
```

A successfully evaluated content/profile with no endpoint pair or no grounded
candidate records a durable zero-count result, distinguishing "processed, none
found" from "never processed".

## Identity and idempotency

`RelationshipExtractionResultId` identifies one result,
`ExtractedRelationshipId` one assertion occurrence, and
`(content_id, profile_name, profile_version)` is the UNIQUE semantic key. Same
bytes in two observations, and the same values at two spans or in two
documents, keep separate immutable provenance. A new profile version coexists;
history is never rewritten. A concurrent loser reloads the durable winner.

## Explicit non-goals

No global/canonical entity registry, no cross-document merge/corroboration, no
graph database/framework, no ATT&CK/STIX/MISP/OpenCTI semantics, no background
worker/DataStream messages, no reverse/transitive inference, and no automatic
global relationship truth.

# PR 14 update — policy-bounded source analysis

PR 14 adds the source-intelligence capability deliberately absent through
PR 13: one explicit, bounded historical window for one managed `Source`
becomes one immutable, historical `SourceAssessment`. It is **reasoning over
persisted Darkula observations**, never extraction and never a mutation of
`Source`.

```text
explicit SourceAnalysisRequest   (source_id, window_start, window_end)
  -> short read UoW: source + existing semantic assessment -> close
  -> SourceAnalysisContextBuilder (short DB reads only)
  -> SourceAnalyst over the existing LlmClient (no UoW open)
  -> trusted durable evidence grounding (no UoW open)
  -> short write UoW: append immutable SourceAssessment -> commit
  -> expected semantic race -> fresh UoW reload the winner
```

## Ownership: who decides what

- `SourceAnalysisService` decides *what* historical source window may be
  analyzed and owns durable assessment identity (`SourceAssessmentId`,
  `assessed_at`, window, profile). It is the only component that reaches
  persistence.
- `SourceAnalyst` reasons **only** over a bounded trusted
  `SourceAnalysisContext`. It receives no crawler, sandbox, ObjectStore,
  PostgreSQL/UoW, DataStream, provider SDK, or Fake World truth capability.
  One bounded `LlmClient.generate_structured` call, no tools.
- Analysis is explicitly caller/policy triggered. There is no automatic
  per-document analysis, no scheduler, no worker, and no DataStream message.

## Context, evidence, and grounding

`SourceAnalysisContextBuilder` selects evidence only from persisted
observations proven to belong to the requested `Source`/window. Ownership is
proven from persisted provenance: a normalized observation is eligible only
when its `crawl_request_id` is the deterministic request identity derived
from a persisted `CollectionRun` of that `Source`. **URI string matching is
never used to infer ownership.**

Evidence is ordered deterministically
(`observed_at -> content_id -> evidence kind -> durable occurrence identity`)
and assigned invocation-local refs `A1..An` only after ordering. The model may
return only supplied refs; unknown refs fail the whole operation, and trusted
code converts refs into durable references (`content:`, `entity:`,
`geography:`, `relationship:`, `collection-run:`). The model never constructs
durable identity. Context is bounded (evidence items, aggregate characters,
summary length, refs) and exposed `context_truncated=True` when bounded.

## Identity, idempotency, and immutability

The semantic key is
`(source_id, window_start, window_end, profile_name, profile_version)` and is
UNIQUE in PostgreSQL (`migrations/0008_source_analysis.sql`). The fixed
`source-analysis/v1` profile is developer-controlled, never runtime
configuration. Different windows or profile versions coexist; pre-PR14 rows
are preserved with the explicit `legacy/v0` profile. Concurrent analysis may
repeat model work but only one durable assessment wins; the loser reloads the
winner in a fresh unit of work. No transaction spans LLM or other external
I/O.

## Explicit non-goals

No automatic per-document analysis, scheduler, worker, or DataStream analysis
messages; no source lifecycle mutation; no cross-source ranking; no global
entity/relationship resolution or graph framework; no ATT&CK/STIX/MISP/
OpenCTI semantics; no report/UI work. PR 15 delivers the evaluation
subsystem; PR 16 owns full-stack hardening.


# PR 15 update — expanded Fake World and evaluation subsystem

## Fake World expansion is additive

PR 15 adds the versioned `darkula-cross-source` v1 scenario containing
BlackGate (reused unmodified), AccessBay (typed access/credential
marketplace), NightLeak (typed leak-publication site), and ShadowTalk
(secondary forum). The new archetypes are minimum typed observable models
(`MarketplaceSource`/`MarketplaceListing`/`LeakSource`/`LeakEntry`), not a
generic website DSL. `CrossSourceRenderer` dispatches one request to the
renderer matching its source archetype while sharing request/response/session
contracts. Existing `FW-BG-*` behavior IDs and BlackGate v1 semantics are
unchanged; new behaviors use `FW-AB-*`/`FW-NL-*`/`FW-ST-*`/`FW-XS-*`.

Mirror behavior is reconnaissance-observable only: no Tor rotation, no new
production endpoint resolver, and no automatic `SourceEndpoint` merging.

## Evaluation is evaluator-side and outside production

`src/darkula/evaluation/` is an evaluator-owned package that consumes
production contracts from outside the production pipeline. Production
domain/application/infrastructure/composition code never imports it (static
guard). Evaluation identity (`EvalCaseId`/`EvalRunId`/`EvalInvocationId`) is
distinct from production persistence identity; scenario/version and
evaluator/version are explicit. Evaluation reuses the delivered PR 10–14
capabilities and `LlmClient`/`AgentObservability`; it creates no eval-only
agent, extractor, crawler, or persistence architecture and no eval
PostgreSQL schema (no migration). Results are bounded JSON/JSONL artifacts
under `.eval-results/`, finalized atomically with a distinguishable partial
state.

Scoring is deterministic and versioned (precision/recall/F1, exact counts,
categorical correctness, grounding validity, rubric coverage); there is no
LLM-as-judge and no arbitrary universal threshold. Hidden versus observable
truth is explicit: hidden truth is used only for leakage detection, never for
recall.

## Agent observability adapter

PR 15 implements the existing provider-neutral `AgentObservability` SPI for
LangSmith in the infrastructure layer. Only bounded, content-free metadata is
mapped; the backend is fail-open and never alters application behavior or
swallows cancellation; provider SDK types stay infrastructure-only;
composition fails fast when LangSmith is selected without configuration.
Langfuse remains explicitly unavailable. `./build.sh --eval` is the only
opt-in evaluation entry point and is never part of `--qa`/`--sec`/`--intg` or
ordinary CI.

# PR 16 update — v0.1 full-stack hardening and OTLP telemetry

## No new orchestration layer

PR 16 verifies the assembled v0.1 system by executing the existing production
components together: PostgreSQL scheduler/admission -> transactional outbox ->
Redpanda -> `CollectionWorker` -> `SourceCollectionService` ->
`CrawlerController` -> `PodmanSandbox` -> `CrawlerRuntime`/Chromium -> Fake
World HTTP -> normalization -> local ObjectStore -> PostgreSQL -> deterministic
extraction -> semantic extraction (`FakeLlmClient`) -> geographic resolution
(`FakeGeographicResolver`) -> relationship extraction (`FakeLlmClient`) ->
`SourceAnalysisContextBuilder`/`SourceAnalyst` (`FakeLlmClient`) ->
`SourceAssessment`. Downstream stages are invoked explicitly through their
existing services; no `FullStackCoordinator`/pipeline/orchestrator is added.

Ownership is unchanged: Coordinator/application policy authorizes, the
CrawlerController validates, the Sandbox isolates, the CrawlerRuntime
interacts with the hostile world, ingestion normalizes/stores, extraction
derives facts, SourceAnalyst reasons over bounded persisted context, and
PostgreSQL remains authoritative. No model receives persistence/browser/
Podman/shell/network-policy authority. No PostgreSQL transaction spans
crawler/browser, ObjectStore, Redpanda, LLM, resolver, LangSmith, or OTLP I/O.

## Operational telemetry export

Operational telemetry remains OpenTelemetry. PR 16 extends the existing
`configure_telemetry`/`TelemetryRuntime` (no rival abstraction) with an
optional OTLP/HTTP path:

```text
Darkula decorators (OTEL API) -> OTLP/HTTP -> OTEL Collector
                                            -> Jaeger (traces)
                                            -> Prometheus (metrics)
```

- `export=none` preserves the PR 3 local-only providers;
- `export=otlp` composes a `BatchSpanProcessor` + OTLP/HTTP span exporter and
  a periodic OTLP/HTTP metric reader/exporter;
- composition registers the providers as process globals only when OTLP is
  selected, so decorator emission reaches the exporter;
- lifecycle (`force_flush`/`shutdown`) is bounded and fail-open; exporter
  failure never alters domain behavior or triggers business retries;
- exporter/SDK types stay in `darkula/telemetry/`; application/domain code
  gains no vendor telemetry dependency.

The local Collector/Jaeger/Prometheus stack is provisioned by
`scripts/darkula_observability.sh` on the Darkula-owned
`darkula-observability` network under the prefix-`3` host-port convention; it
is an integration backend, not a production telemetry deployment. See
`docs/OBSERVABILITY.md` and `docs/PRODUCTION_READINESS.md`.

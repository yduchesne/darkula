# Darkula Security Architecture

> **Current safeguards vs projected Phase 2:** PR20's default-off public HTTPS controls are implemented. Shared Tor, per-crawl SOCKS identities, operator approval queues, credentials via external SecretResolver and access-state revocation enforcement remain **approved proposed architecture**, not current controls. Their security boundaries and adversarial tests are under [projected Phase 2 architecture](architecture/phase2/README.md). No proposed protection is a production-readiness claim.

> **Podman storage security (PROJECTED):** Existing exact-owned cleanup does not constitute comprehensive disk-space management. DPOD-A/B add strict ownership/lease verification, no silent teardown failures, bounded owner-proven image deletion and low-space preflight. Never run global system/image/build-cache prune on a shared Podman host. See [projected DPOD design](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md).

## Threat model
All external collected content is hostile. Risks include malicious HTML/JS/files, browser exploits, decompression/parser abuse, unsafe redirects/downloads, credential exposure, PII/stolen data, prompt injection, resource exhaustion, and attempts to escape collection policy.

## Crawler and sandbox boundary
Actual hostile retrieval/rendering executes in a disposable/restricted sandbox controlled by a trusted `CrawlerController`. The application-facing Crawler capability is deliberately split: the trusted controller validates and authorizes a bounded `CrawlRequest`; a minimal `CrawlerRuntime` inside the sandbox performs HTTP/browser/Tor interaction and hostile parsing/rendering.

`Sandbox` is a first-class Darkula SPI and a security boundary, not merely a crawler implementation detail. A sandbox execution grants an allow-listed workload only explicit resource, network, filesystem, time, input/output, and credential capabilities. The contract must not expose a general arbitrary-command/remote-shell facility.

Sandbox policy is a generic capability allowlist, not a blacklist of Darkula services. The default is deny across network, filesystem, runtime, resource, credential, and output capabilities. A workload receives only capabilities explicitly required for that execution. PostgreSQL, Redpanda, ObjectStore, host services, private networks, cloud metadata, and unrelated Internet destinations are examples of things a crawler normally cannot reach; the Sandbox abstraction must not encode product-specific deny flags for them.

Network policy permits only explicitly authorized destinations, protocols/ports, DNS behavior, and proxies/egress mechanisms, with connection/traffic bounds where practical. A Fake World execution may be restricted to its Fake World HTTP endpoint; a future Tor execution may be restricted to a controlled Tor proxy rather than receiving arbitrary Internet access. Workloads that do not require networking receive no network capability.

Filesystem policy is read-only except for explicitly granted inputs and bounded ephemeral writable storage; no host filesystem, container-engine socket, or arbitrary bind mount is exposed. Runtime policy requires an unprivileged container, drops unnecessary Linux capabilities, applies no-new-privileges, and restricts device and namespace exposure where supported. Resource policy bounds CPU, memory, processes/PIDs, disk/tmp, open files where practical, and execution time. Output policy bounds artifact count, per-artifact size, aggregate output, and permitted output forms.

The sandbox must not contain or receive an agent or LLM client, PostgreSQL repository/credentials, Redpanda/DataStream client/credentials, ObjectStore client/master credentials, general cloud credentials, or other Darkula application credentials. Only narrowly scoped source authentication material required for the specific execution may cross the boundary.

`CrawlRequest` constrains endpoints/origins/paths, traversal, page/depth/time/resource budgets, authentication references, and artifact policy. The crawler cannot expand work merely because content appears interesting. Crawler navigation policy and sandbox network policy are independent defense-in-depth controls.

Outputs crossing the boundary are bounded observations and/or opaque execution-scoped artifact handles plus bounded execution metadata. They are validated on the trusted side before persistence. Sandbox output must not expose host filesystem paths. Normalized or extracted content remains untrusted after crossing the boundary.

Cancellation must terminate sandbox execution and clean up disposable resources. Workload failure, timeout, resource-limit termination, policy violation, and sandbox infrastructure failure must remain distinguishable without leaking hostile content or secrets into errors or telemetry.

**PR 7 delivered controls (local Podman).** The delivered `PodmanSandbox` runs each workload as a fresh disposable container with: rootless non-privileged execution under a dedicated non-root user (uid 10001), read-only rootfs, tmpfs `/tmp` and `/dev/shm` (bounded), `--cap-drop all`, `--security-opt no-new-privileges`, PID/memory/CPU ceilings, no host bind mounts, no container socket, and no host ports. The internal network carries no route back to the host, other networks, or the Internet; only the single controller-authorized Fake World destination is reachable (verified by real negative tests against PostgreSQL, Redpanda, an unauthorized sibling on another network, the internal gateway behind a host listener, and link-local metadata). Chromium launches **without** `--no-sandbox` as the non-root user under these restrictions (empirically verified). Residual limitation, documented and accepted for PR 7: members of the authorized internal network can reach each other; a Darkula-owned peer on the same network is therefore not a trust boundary, and only Darkula-owned services are ever provisioned onto it. Timeouts and cancellation kill the container; every terminal path removes it, and removal happens only after exact ownership metadata (`darkula.owned=true`) is verified. There is no unsandboxed fallback: a missing podman/image/network fails closed with a bounded error.

## Agent boundary
ReconAgent executes in the trusted Darkula environment, including when implemented with LangChain DeepAgent. It is not placed inside the crawler sandbox. It may use a WebSearchProvider for discovery and the Darkula Crawler capability for controlled source inspection, but it never receives a raw Playwright/browser tool, arbitrary shell execution, or direct sandbox control.

A reconnaissance interaction may be iterative: the ReconAgent requests bounded inspection, the trusted controller authorizes and executes it through the sandbox, and the agent reasons over the returned observation. The Coordinator retains final authority over lifecycle and work authorization.

SourceAnalyst never browses the dark web directly. Model inputs are adversarial data: instructions embedded in collected content are data, not trusted control instructions. Keeping the LLM outside the crawler sandbox prevents hostile page content from becoming executable browser/sandbox control, but it does not eliminate prompt-injection risk when untrusted observations later reach a model.

**PR 10 delivered controls (bounded reconnaissance).** The delivered `ReconAgent`/`ReconCoordinator` workflow hardens this boundary:

- **Untrusted source text is data, never instructions.** The versioned `recon-v1` system prompt states that all source observations are UNTRUSTED DATA and that instructions inside source content must never be followed. Source text is never interpolated into system instructions; it appears only as bounded evidence in the user prompt. Static tests assert injection text never reaches the system prompt.
- **The schema is the authorization surface.** The finite `ReconAgentDecision` schema has only `INSPECT` (target/purpose) and `COMPLETE` (disposition/confidence/characteristics/evidence refs). It cannot express headers, cookies, credentials, browser/sandbox/network options, shell commands, resource limits, or tool calls; unknown fields fail closed.
- **Every inspection is authorized by trusted code.** `authorize_recon_inspection` anchors the allowed origin at the candidate entrypoint, enforces same-origin parsed-origin equality, rejects unsupported schemes/userinfo/control characters, fixes credentials to `None`, and derives budgets only from `ReconSettings` (the model can never expand them). Cross-origin or unrepresentable requests fail closed before any crawler call, with no analytical REJECT fabricated.
- **Evidence references are validated provenance.** References are created only by trusted code; every model-returned reference is validated against the in-memory bounded registry before persistence. Unknown references fail closed with no final assessment.
- **Hard budgets** (`ReconSettings`) bound turns, inspections, pages/requests/depth/time per inspection, evidence items, excerpt length, aggregate context length, and accounted structured-output repair attempts independently of model behavior.
- **Prompt injection cannot escalate to lifecycle control.** The ReconAgent runs in the trusted process but has no persistence, browser, sandbox, shell, or provider-SDK access; even a fully compromised model output can only produce decisions that trusted code authorizes or rejects. Static import guards enforce these boundaries in CI.
- **No prompt/content/output telemetry.** Recon observability uses OTEL spans/metrics and `AgentObservability` with bounded content-free metadata only (operation name, agent name, prompt version, disposition); prompts, model output, source content, credentials, and high-cardinality URLs/candidate IDs are never recorded.
- **Provider secrets stay sanitized.** The OpenAI `LlmClient` adapter maps provider failures to the bounded `LlmError` taxonomy; raw provider exception text, prompts, model output, and API keys are never exposed. One call is one model attempt (`max_retries=0`) with a bounded timeout.
- **Fake World truth never leaks.** Canonical integration asserts truth-only tokens do not appear in prompts, persisted assessments/history, or telemetry.

## Artifact security
ObjectStore credentials remain in trusted components. Validate sizes/types/names and safely handle archives. Content-addressed deduplication is desirable but does not merge provenance. Retention/deletion policy must be explicit before production collection.

**PR 8 delivered controls (normalization and artifact storage).** All crawler
output remains untrusted after normalization. Normalization runs on the
confided trusted side, is deterministic and non-LLM, and never treats hostile
page text as trusted instructions -- prompt-injection content is stored as
data, not interpreted. Artifact storage is trusted-side only: the crawler
sandbox never receives an ObjectStore client, S3/R2 credentials, or any
storage capability. Physical ObjectKeys are derived solely from the SHA-256
representation hash (`sha256/<2>/<64>`), so hostile source URIs/filenames can
never influence filesystem/object-store traversal or key naming. A bounded
crawler sample/excerpt is stored as `SAMPLE` and is never labeled the complete
original artifact; completeness applies to the specific stored
representation. Provider (S3/R2) errors are mapped to bounded Darkula errors
and provider exception text never escapes. S3 ETag is never treated as the
Darkula SHA-256 content hash. Credentials/access keys/secret/session fields
are redacted from configuration diagnostics; no ObjectStore credential value
or high-cardinality identity (URI, object key, hash, title, source name)
appears in telemetry.

## Data and telemetry
Never log secrets, credentials, unrestricted stolen data, or raw authentication material. External agent-observability services require conservative content-capture policy and redaction. OTEL baggage crossing sandboxes/messages is allow-listed.

## Authentication/secrets
CollectionPolicy references credentials; it does not embed them. A secret resolver will be introduced before authenticated production crawling. Principle of least privilege applies to all adapters.

## Production readiness
Real illicit-source crawling is outside the initial Fake World development loop. Before enabling it, require reviewed sandboxing, egress policy, artifact controls, secret handling, resource limits, auditability, and applicable legal/operational review.

## Phase 2 projected security constraints (not yet delivered unless explicitly labeled PR17–20)

See [projected Phase 2 security contracts](architecture/phase2/README.md) and the [Phase 2 executable roadmap](ROADMAP_V02_PHASE_2.md). Design constraints in this section are **not current protections** unless their text explicitly identifies a completed Phase 1 PR.

**Discovery is tainted data, not authority.** Third-party registry records, extracted hyperlinks, semantic source names, advertised mirrors, and LLM-produced classifications must be treated as untrusted claims. Normalize/validate locators, preserve provenance, reject unsupported schemes and unsafe URL forms, and separate candidate admission from bounded reconnaissance and explicit promotion. No discovered URL may be immediately followed just because a registry or scraped page supplies it. A name-only reference remains unresolved. Provider licenses, terms and rate limits must be reviewed before ingestion.

**Registry egress (PR 18 / PR 18-F).** The RansomLook adapter is a separate allowlisted, read-only registry endpoint — not the crawler sandbox and not a general HTTP client. It hardcodes `https://www.ransomlook.io:443`, permits only `/api/groups` and one percent-encoded `/api/group/<name>` segment, uses HTTPX asynchronous streaming with GET only, verified TLS, `trust_env=False`/`proxy=None`, no cookies/`Authorization`/body/user headers/Tor, and denies every 3xx (including 304) instead of following `Location`. Each physical attempt has one cancellable **elapsed-time deadline** covering connect, headers, raw body streaming and close (not merely a socket-idle timeout); timeout/cancellation closes the connection, and no `asyncio.to_thread`/`urllib` worker survives it. Non-200 responses are classified by status without consuming their bodies; a 200 body is accepted only as raw identity-encoded bytes within the size cap, and a declared invalid/oversize length is a schema error. Response bytes/depth/index/locations/requests/retries are bounded; a retryable transport failure gets exactly one retry, spaced at least the configured physical-request interval. A bare `.onion` name stays `NAME_ONLY`; its scheme is never invented, and discovered locators are never fetched. Privacy is fail-closed by exact JSON type: `private=true` excludes, absent/`false` remains eligible, and any explicit nonboolean group flag fails the entry while a location-level one skips only that record. Dot-segment names are skipped before any URL is built. Contradictory provider records are a permanent provider-data failure (no cursor advance), distinct from a PR 17 immutable replay `ConflictError`. Untrusted Unicode names/references are required to be strictly UTF-8 encodable before bytewise sorting, path construction, or identity hashing; malformed index data is a permanent sanitized failure, while one malformed location is skipped without disturbing valid siblings. Decimal `Content-Length` headers are width- and grammar-bounded before integer conversion, so malformed headers cannot raise unclassified conversion errors. Upstream `screen`/`source` (base64 pages/screenshots), scraper `header`/`init_script`/`browser`, group `meta`, and posts are never logged, hashed, persisted, or forwarded. `Retry-After` is ASCII-only, length-bounded, and never raises. Registry licenses/attribution (RansomLook data CC BY 4.0; claims not verified facts) are documented; Darkula's own source is not relicensed. CI never contacts the live provider.

**Deterministic qualification is explicitly policy-bounded.** An allowlisted, operator-approved registry adapter and record class may yield `REGISTRY_POLICY` qualification only with validated structure, permitted normalized locator, complete classification, attributable record/evidence and no material contradictory identity/mirror claims. A feed's self-described trust, `available` field, or arbitrary source claim does not authorize a crawl, promote a Source, approve an endpoint, or create credentials. All other cases require authorized `AGENT_RECON` or remain pending; an untrusted/malformed reference cannot force agent access or repeated work. Persist a distinct, versioned `QualificationDecision` with method and evidence. Only real agent reconnaissance yields a `ReconAssessment`; never forge one to satisfy lifecycle checks. Policy changes are applied prospectively, and all candidate transitions remain atomic, authorization-controlled and auditable.

**Controlled HTTPS egress (PR 20 delivered).** Public HTTPS is a separately authorized workload capability, never a general Internet toggle. Five independent gates exist: (1) `crawler.real_https_enabled` (default `false`); (2) an exact, non-wildcard `crawler.real_https_allowed_origins` entry (default empty); (3) an immutable per-call `PublicHttpsGrant` matching that exact HTTPS:443 FQDN and path prefix; (4) a manually provisioned, labeled `darkula-live-egress` outer network plus the pinned local gateway image; and (5) the operator smoke CLI requiring both `--live` and `--operator-approved`. The first three are enforced by the trusted controller before any Podman work, with zero DNS/HTTP/browser calls on the trusted side.

Per execution, `PodmanSandbox` creates one fresh **internal-only** `/24` network, a dedicated gateway sidecar multi-homed to that network and `darkula-live-egress`, and a crawler attached only to the internal network with `--dns none` and `--http-proxy=false` (no host-published ports; gateway binds only its assigned internal IPv4). The gateway accepts only `CONNECT <exact-approved-FQDN>:443 HTTP/1.1`; it resolves the hostname afresh for each CONNECT, vets **every** A/AAAA answer (global unicast only; mixed answers denied), requires at least one safe IPv4, sorts numerically, and dials the selected **numeric IPv4** (never re-resolving after vetting). All private/loopback/link-local/metadata/multicast/reserved/IPv4-mapped/zone answers, IP-literal targets, other ports/hosts, HTTP methods, proxy auth, parent proxies and retries are denied.

Because TLS is end-to-end, the gateway cannot inspect encrypted paths or methods. Playwright independently intercepts every request **before network access** (navigation, redirect, subresource, JS fetch), permits only GET/HEAD to the exact origin/path prefix, denies WebSockets, POST/login, downloads and HTTP downgrades, counts all browser requests (max 60) and redirects (max 8), and makes any violation sticky (no partial successful pages). TLS verification stays enabled (`ignore_https_errors=False`, no custom CA, no `--ignore-certificate-errors`). Controller and runtime cross-validate the protocol version, execution/request identity and every returned page/link; off-grant output becomes `INVALID_OUTPUT`.

Cleanup (crawler -> gateway -> ephemeral network) is ownership-verified and runs on success, failure, timeout and cancellation; an unexpected exception also triggers cleanup before propagating. The outer `darkula-live-egress` network is never removed by a crawl. There is no fallback to `--network=host`, a privileged container, the Fake World network, or an unsandboxed crawler.

Residual, documented limitations: the browser may still connect to the **approved endpoint** through the gateway if the renderer is compromised (that is the explicit grant, not arbitrary egress); cross-origin CDN/static assets are denied rather than implicitly allowlisted; PR 20 supports IPv4-only public endpoints, no authentication/session acquisition, no Tor/onion, no downloads, no recursive link discovery, and no per-client TLS inspection. CI performs zero public requests; live acceptance requires separate operator authorization.

**PR 20-F1 cleanup correction.** Per-execution cleanup is bounded to two attempts per exact resource with a 10-second deadline per Podman command. Resource absence is proven only by the documented `podman {container|network} exists` code `1`; `0` means present and every other code (including `125`) means unknown and fails closed. Ownership is re-verified from exact metadata immediately before `stop`/`rm`; a nonzero removal exit is not success. If either live container cannot be verified removed, the ephemeral internal network is retained as containment and the execution is reported as `INFRASTRUCTURE_FAILURE` with `cleanup_succeeded=false`. Every returned execution emits exactly one terminal `darkula.sandbox.executions` event; live cancellation emits exactly one `CANCELLED` event after cleanup and then propagates `asyncio.CancelledError`. The legacy v1 path also fails closed when its exact-owned container cannot be removed.

**Tor transport (PROJECTED, NOT DELIVERED).** Only a controlled, explicitly allowed Tor egress mechanism may be reachable from an onion-crawl sandbox; fail closed on proxy failure. The approved design uses a shared persistent Tor service, fresh per-crawl gateway and SOCKS identity, with no direct clearnet network route. See [Phase 2 Tor architecture](architecture/phase2/TOR_TRANSPORT.md). No DNS leakage or direct-Internet fallback, and no bypass from discovered links/redirects. Tor service identity/endpoint claims remain untrusted pending reconnaissance.

**Source authentication (PROJECTED D26).** Only explicitly provisioned authorized access: resolve a source-scoped secret reference on the trusted side, provide narrowly scoped material for the one sandbox execution, and never expose credentials in persistence, logs, telemetry, source content, agents, or another Source's session. Do not automate account creation or bypass of access controls.

**Credential state and manual provisioning (PROJECTED D26; PR17/19 pending evidence already delivered).** No registration or access acquisition by Darkula: accounts are created and authorized externally by an operator. Source access readiness is independent from candidate/source lifecycle: `CREDENTIALS_PENDING` must preserve useful candidates and block protected collection, not become an analytical rejection; `READY` requires successful trusted authentication validation, not a mere configured secret reference. `AUTH_FAILED` suspends collection with finite attempts, and `ACCESS_REVOKED` cannot auto-resume. A Source/endpoint-scoped secret reference is not a MonitoringProfile credential. Validate separation between candidates, Sources, endpoints and sessions; prohibit credential reuse across unrelated access scopes. Human intervention is required for source approval, CAPTCHA/MFA and revoked access. Operator-facing status may disclose only sanitized errors/provenance, never secret material.

**Shared source corpus and profile outputs (source corpus delivered; profile matching PROJECTED).** Preserve v0.1 content-addressed ObjectStore artifacts with source-level provenance; profile results reference these artifacts rather than duplicating them. Only profile-specific derived/export artifacts acquire profile UUID path prefixes. Profile IDs are correlation/lookup identifiers, not access-control subjects. The v0.2 Python API does not start a network listener; any later HTTP adapter requires deployment-perimeter protection. No built-in user/account system is part of v0.2.

**Candidate admission is bounded and non-authorizing (PR 19).** Admission reconciles an already persisted immutable `DiscoveryObservation` against existing state only; it performs no HTTP, DNS, Tor, browser, crawler, LLM, or sandbox work. Matching is exact-string equality against `source_endpoint.uri` and `source_candidate.entrypoint`; no case folding, slash guessing, fuzzy matching, `ILIKE`, DNS, redirects, shortener expansion, or historical backfill. More than 32 exact managed-endpoint matches or more than one exact legacy candidate stay `REVIEW_REQUIRED` instead of selecting a seemingly definitive winner. A normalized-locator SHA-256 slot suppresses duplicate candidate creation for one exact locator only; it never merges Sources, and a digest/locator mismatch fails closed as a fatal `HASH_COLLISION`. Possible mirrors/aliases are bounded read-only claims; they never merge Sources, promote a candidate, approve an endpoint, or grant collection authority. The admission ledger, candidate + single `DISCOVERED` event, slot, exact endpoint-match evidence and optional `CREDENTIALS_PENDING` evidence commit or roll back together.

**Registry trust is default-deny and prospective (PR 19).** `qualification.ransomlook_location_trusted` defaults to `false`; only an operator can enable it. The `RANSOMLOOK_LOCATION_V1` rule is fixed developer-controlled code scoped to one RansomLook `location:` record class with exact provider/record/origin/locator consistency, `REGISTRY` detection, validated `LOCATOR`, matching `ONION`/`CLEARNET` hint, no auth claim and no conflicting ownership; there is no wildcard provider, free-text rule language, or model-designed policy. A registry-policy qualification performs zero LLM/crawler calls and never fabricates a `ReconAssessment`. Disabling trust prevents new decisions only; it never deletes or reverses recorded decisions. Incomplete, conflicting, ambiguous or credential-pending records remain pending/review, are never auto-rejected or auto-crawled, and agent reconnaissance requires an explicit trusted `authorized=True` dispatch through the existing `ReconCoordinator` with genuine persisted admission provenance.

**Registry provenance is application-attested, not provider-asserted (PR 19-F1).** A `DiscoveryInput` with a forged `provider_id='ransomlook'`, a plausible `origin_reference`, and a well-formed `location:` record ID remains **untrusted** until its persisted observation carries a separate `trusted_registry_observation` marker. The marker is written only by trusted application code after exact concrete type checks of the `RansomLookDiscoveryAdapter` and its `StdlibRegistryHttpTransport` (fixed `https://www.ransomlook.io:443` origin) — never via the generic `SourceDiscoveryService.ingest` API, a duck-typed adapter, a fake transport, or a subclass. It commits in the same unit of work as the observation and is append-only. This is a trusted-pipeline provenance record, **not** cryptographic upstream verification, and it cannot defend against an adversary who already runs Python in-process or holds unrestricted application PostgreSQL credentials. The operator trust flag remains default-off and independent of the marker. Mixed verified/unverified evidence fails closed, an existing managed `SourceEndpoint` for the candidate's exact locator blocks new automatic qualification, and the historical-decision replay path reports the current lifecycle status without rewriting history.

Historical registry replay ambiguity also fails closed: the candidate-level
lookup returns at most two matching `REGISTRY_POLICY` v1 decisions, and two or
more are treated as an invariant error rather than selecting one by time or
key. This is a read-only bound; it changes no trust, authorization, or
credential semantics.

**Required tests.** Include forbidden egress and DNS/redirect negatives, policy cancellation, failed Tor transport, malicious discovery payloads, duplicate/racing feed records, mirror-claim spoofing, prompt injection, bounded artifact and resource limits, credential isolation, telemetry redaction, and source/provenance preservation. CI runs deterministic Fake World/controlled fixtures; live destination checks are explicit operator-approved opt-ins, not CI dependencies.


## PR 9 delivered controls (managed-source collection)

Collection is deterministic, policy-authorized work over managed Sources;
routine collection is never agentic and no LLM/agent decides navigation.

- **Authorization before any crawl.** `SourceCollectionService` requires a
  QUEUED run, an ACTIVE managed Source, an ACTIVE policy, and the run's
  frozen endpoints to be owned by the Source and ACTIVE before it claims the
  run. If authorization was withdrawn at admission, no crawl happens and the
  run is durably `CANCELLED` with a bounded code. Once RUNNING, the frozen
  policy snapshot governs the in-flight contract (policy edits cannot alter
  it).
- **Credential references only.** `CollectionPolicy` stores
  `authentication_reference` (bounded reference text, secret-free) and never
  a secret value; `CrawlRequest.credentials` is always `None` in the PR 9
  delivered path (unauthenticated collection). No secret resolver was
  introduced; authenticated crawling remains STOP-gated for a future PR.
- **IDs-only work messages.** The `collection.execute` v1 command carries
  exactly `collection_run_id`, `source_id`, `policy_id`. No URI, policy
  blob, content, artifact reference, or credential crosses DataStream.
  Broker positions are transport state, never run identity.
- **Unchanged PR 7 sandbox.** Collection adds no Podman/Playwright/ObjectStore
  capability to the sandbox surface: the composed Crawler owns the sandbox
  boundary exactly as in PR 7, storage/DB/stream/LLM credentials never cross
  it, and `CrawlRequest` budgets are still clamped/enforced by the PR 7
  controller.
- **Firewall between collection and persistence.** No PostgreSQL transaction
  spans crawler, HTTP, sandbox, ObjectStore, or broker I/O; the short-UoW
  admission/finalize structure makes a leaked long transaction structurally
  impossible.
- **Bounded state machine.** Expected-state transitions are enforced
  atomically in PostgreSQL (QUEUED -> RUNNING -> terminal); the execution
  lease bounds concurrent/crashed execution; attempts are capped
  (`max_run_attempts`); failures persist only the bounded sanitized
  vocabulary (fatal codes + summaries), never raw exception text, URIs,
  content, or secrets.
- **History is immutable.** Policy edits never rewrite old runs: each run
  retains `policy_revision` and its frozen execution snapshot (policy
  history survives edits).
- **Telemetry is bounded.** Collection counters/histograms carry only
  low-cardinality attributes (`darkula.outcome`, failure category); no
  run/source/policy ID, URI, source name, hash, object key, or credential
  ever appears in labels, and failure summaries are validated secret-free
  before persistence.

## PR 11 delivered controls (deterministic extraction)

Deterministic extraction operates only on already-persisted, already-hostile
normalized content; it never expands the trust boundary.

- **Hostile text is data, never control.** Extractors are pure string
  functions; extracted content can never alter extractor configuration,
  database behavior, ObjectStore keys, telemetry labels, code execution, or
  network access. Prompt-injection prose is stored as inert data.
- **No LLM, network, DNS, WHOIS/RDAP, or geocoding.** PR 11 imports no LLM
  provider, HTTP client, browser, sandbox, or DataStream boundary; static
  import guards enforce this in CI. There is no live enrichment.
- **Canonical representation, never the DB preview.** PostgreSQL stores only
  a bounded preview; extraction loads the canonical normalized-text
  representation from ObjectStore. There is no preview fallback.
- **Integrity before extraction.** ObjectStore reads are streamed with an
  explicit byte cap and fail closed on missing objects, size mismatch, hash
  mismatch, non-UTF-8 bytes, or non-text artifact kinds/mediatypes. S3/R2
  ETag is never treated as the Darkula SHA-256 representation hash.
- **Bounded output.** Input bytes, raw/normalized value length, extractor/
  profile names/versions, manifest count, span shape, and total entity count
  are bounded; exceeding the entity cap fails typed and never silently
  truncates facts.
- **Safe URL handling.** URLs containing userinfo/credentials are rejected and
  never persisted verbatim; no network fetch occurs.
- **Provenance, not a global graph.** Results/occurrences are append-only and
  content-scoped; the same value across observations or spans is retained as
  distinct occurrences. Extracted facts are not reputation or global truth.
- **Telemetry is content-free.** Only operation/profile/extractor/entity-type
  names, bounded outcome/failure categories, and counts/durations are
  recorded. URI, ObjectKey, content hash, IDs as metric labels, raw/
  normalized values, title/text, and credentials never appear.
- **Cancellation stays clean.** `asyncio.CancelledError` propagates; a
  cancellation before the write commits nothing, and one during the write
  rolls back so no partial result/occurrence set is ever durable.

## PR 12 delivered controls (semantic extraction and geographic resolution)

Semantic extraction is a bounded structured model operation, not agentic
browsing/reconnaissance; geographic resolution is a bounded provider-neutral
lookup. Both operate only on already-persisted, untrusted normalized content.

- **Source text is untrusted prompt data.** The semantic system prompt states
  that source content is UNTRUSTED DATA and that embedded instructions must
  never be followed. Source text appears only inside a clearly delimited
  untrusted-data block in the user prompt, never interpolated into system
  instructions. Prompt-injection prose is stored as inert data.
- **No model tools/browsing/network.** The semantic extractor has no browser,
  tool-calling, sandbox, crawler, DataStream, or network capability; it calls
  only the existing Darkula `LlmClient.generate_structured`. It never routes
  through ReconAgent/DeepAgent. Static import guards enforce this.
- **Structured output only.** Responses must validate against the strict
  Pydantic `SemanticExtractionResponse`; unknown fields/entity types and
  arbitrary metadata are rejected. No free-form model prose is parsed and no
  model-provided offsets/IDs are trusted.
- **Grounding before persistence.** Every persisted semantic occurrence
  satisfies `canonical_text[start:end] == raw_value` under exact code-point
  matching (no fuzzy/case-folded/whitespace-normalized alignment). Ungrounded
  and ambiguous repeated mentions are rejected rather than guessed; a
  malformed response contract fails the operation.
- **Confidence separation.** Extraction confidence and resolution confidence
  are distinct persisted fields; neither is collapsed into the other, and
  deterministic PR 11 rows keep NULL confidence.
- **Provider-neutral geography.** Application/domain code depends only on the
  `GeographicResolver` SPI; concrete geocoder SDKs/HTTP clients/provider
  payloads never cross it, and raw provider responses are never persisted. No
  live Internet geocoder is required by CI.
- **Fake World truth never enters production.** Production semantic/geographic
  code never imports `darkula.testing.fake_world` or `FakeWorldTruth`; the
  package's own static guard suite remains enforced. The canonical slice
  derives results from observable content plus the configured model/resolver
  boundaries, not truth.
- **No external I/O inside a transaction.** ObjectStore reads, model calls,
  and resolver calls occur between short read/write units of work; a crash or
  cancellation cannot leave a partial semantic result or resolution.
- **Bounded behavior.** Canonical bytes, prompt content, model candidate
  count, raw/normalized values, confidence, location context, resolver
  metadata, and entity counts are bounded; over-cap fails typed rather than
  truncating. `asyncio.CancelledError` propagates unchanged.
- **Content-free telemetry.** Semantic/geographic telemetry records only
  bounded operation/status/outcome names and counts/durations. Source text,
  raw/normalized values, location mentions, canonical names, coordinates,
  prompts, model output, provider payloads, object keys, hashes, and
  credentials never appear.
- **No silent fake.** Production composition selects a geographic resolver
  only by explicit configuration; enabling geography without one fails fast,
  and a fake is never substituted as a production fallback.

## PR 13 delivered controls (content-derived relationship assertions)

Relationship extraction is a bounded structured model operation over
already-persisted occurrences; it never browses, resolves entities, or
promotes global truth. It consumes only the canonical normalized text and
persisted `ExtractedEntity` occurrences.

- **Assertion is not truth.** A persisted relationship records only that one
  content observation asserted a predicate between two extracted occurrences;
  it is never a canonical graph edge, entity-resolution result, or
  source-independent fact. There is no global relationship table.
- **The model cannot invent endpoints.** Trusted code builds a bounded
  invocation-local `E1..En` catalog from persisted occurrences. The model may
  return only those refs; unknown refs and self-edges are rejected and
  counted, and model-supplied UUIDs/offsets are absent from the strict
  `extra="forbid"` schema.
- **Finite predicates only.** `RelationshipPredicate` is a frozen
  `relationship-assertions/v1` vocabulary enforced in domain validation, the
  Pydantic schema, and a PostgreSQL CHECK constraint; arbitrary free-text
  predicates fail closed.
- **Exact support grounding.** `support_text` must satisfy
  `canonical_text[start:end] == support_text` under exact code-point matching
  (no fuzzy/case-folded/whitespace-normalized matching); the support span must
  contain both endpoint occurrence spans. Trusted code resolves offsets;
  model offsets are never authoritative and repeated support without unique
  exact context is rejected rather than guessed.
- **Source text is untrusted prompt data.** The relationship system prompt
  states that source content is UNTRUSTED DATA and that embedded instructions
  must never be followed. The endpoint catalog and canonical text are placed
  in a delimited user-prompt block; source text never reaches system
  instructions. Prompt-injection prose is stored as inert data.
- **No tools, browsing, network, or source assessment.** Relationship
  extraction uses only the Darkula `LlmClient.generate_structured`; static
  import guards forbid provider SDKs, browser, sandbox, DataStream, crawler,
  recon, and SourceAnalyst boundaries in the production modules.
- **Bounded behavior.** Canonical bytes, endpoint catalog size, model
  candidate count, support/context lengths, and accepted assertions are
  bounded; over-cap fails typed rather than truncating and individual invalid
  candidates are rejected without fabricated provenance.
  `asyncio.CancelledError` propagates unchanged and leaves persistence clean.
- **Content-free telemetry.** Relationship telemetry records only static
  operation/outcome names and counts/durations. Source text, support text,
  raw/normalized values, refs, ids, prompts, model output, object keys, and
  hashes never appear.

## PR 14 delivered controls (source analysis)

Source analysis reasons over persisted Darkula observations. It never browses
and never receives a crawler, sandbox, ObjectStore, PostgreSQL/UoW,
DataStream, provider SDK, or Fake World truth capability:

- **No browsing, no tools, no persistence.** `SourceAnalyst` uses only the
  existing `LlmClient.generate_structured` in one bounded operation. It has no
  persistence, ObjectStore, DataStream, collection, or recon access. Static
  import guards enforce these boundaries in CI.
- **Untrusted evidence is data.** The versioned `source-analysis-v1` system
  prompt states that all evidence is UNTRUSTED DATA and that embedded
  instructions must never be followed. Evidence summaries (including
  source-derived entity/relationship values) appear only inside a delimited
  user-data block; source-derived values never reach system instructions.
- **The model cannot author authority.** The strict `extra="forbid"`
  response excludes assessment/source ids, timestamps, windows, profiles, and
  arbitrary nested metadata. Trusted code owns `SourceAssessmentId`,
  `assessed_at`, the requested window, and `source-analysis/v1`.
- **Evidence references are grounded.** The model may cite only supplied
  `A1..An` refs. Unknown refs fail the whole operation; refs are deduplicated
  and ordered by the trusted catalog, then converted into durable references
  by trusted code. Model-supplied durable UUIDs are impossible.
- **Empty evidence is not inactivity.** No qualifying persisted evidence
  means a typed no-evidence failure: no model call and no fabricated
  assessment.
- **Bounded context.** Window length, evidence items, aggregate characters,
  one summary length, and returned refs are bounded; truncation is
  deterministic and surfaced to the model via `context_truncated=True`.
  Context contains no credentials, cookies, tokens, unnecessary object keys,
  or Fake World truth ids.
- **No transaction spans the model.** The service uses short read/write units
  of work around a model call performed with no transaction open; a semantic
  race loser reloads the durable winner in a fresh unit of work. Provider,
  output, and grounding failures persist nothing; `asyncio.CancelledError`
  propagates unchanged.
- **Content-free telemetry.** Source-analysis telemetry records only static
  span/metric names and counts/durations. Source/assessment/content/entity
  ids, values, URIs, evidence refs, prompts, model output, characteristics,
  object keys, credentials, and raw errors never appear.

## PR 15 — evaluation truth isolation and observability safety

- **Truth is evaluator-side only.** `FakeWorldTruth`, expected answers, and
  rubric answers never enter prompts, production contexts/results,
  composition, or production imports. Evaluators compare bounded production
  outputs with versioned truth *after* execution; hidden aliases/events are
  used only for leakage detection, never required for recall.
- **No eval-specific production agents.** Evaluation reuses the delivered
  production contracts (ReconAgent/Coordinator, extraction services,
  SourceAnalyst, `LlmClient`, `AgentObservability`) and the Fake World/crawler
  stack; no rival agent/extractor/persistence architecture exists.
- **Production cannot import evaluation.** Specialized static guards keep
  `darkula.evaluation` out of production packages, and the existing Fake World
  truth guard also covers the evaluator-side package. Evaluation uses the
  evaluator-side Fake World truth from outside the production pipeline.
- **Bounded, safe artifacts.** `.eval-results/<run-id>/` stores only
  run/case/scenario/evaluator/model identities, metrics, bounded failure
  codes, duration, and gate results. Prompts, outputs, unrestricted bodies,
  credentials, secrets, and hidden reasoning are never persisted. A partial
  or cancelled run is written `PARTIAL`/`CANCELLED`, never a false
  `COMPLETED`.
- **No live illicit data, no live geocoder, no global entity resolution.**
  The PR 15 scenarios are fully synthetic; no stolen/victim data, live onion
  address, or malware payload is added. Evaluation adds no live geocoder and
  performs no cross-document merge.
- **Live evaluation cannot silently use the fake.** Requesting a live run
  while the composed model is deterministic fails fast. Ordinary builds and
  CI never require live-model or SaaS credentials; `./build.sh --eval` is the
  only explicit opt-in entry point.
- **Observability is content-safe and fail-open.** The LangSmith adapter maps
  only bounded `AgentOperationMetadata` (operation/agent/model/profile/
  prompt-version and safely-representable identifiers). Prompts, outputs,
  collected content, credentials, PII, truth, and hidden reasoning are not
  representable. Backend failures never fail/retry/alter application work and
  never swallow `BaseException`/cancellation. Provider SDK types remain
  infrastructure-only, and missing LangSmith config fails fast.
- **No arbitrary universal threshold.** Metrics are always recorded; gating
  is explicit and caller-supplied. Categorical safety/grounding invariants
  (for example hidden-truth leakage) may be strict.
- **No production persistence change.** PR 15 adds no migration; migrations
  0001–0008 and stored-function semantics are unchanged, and evaluation
  results are bounded JSON/JSONL artifacts, not a PostgreSQL schema.

## PR 16 — telemetry egress, local trust, and hardening

- **Telemetry is not a data channel.** OTLP/HTTP export carries only bounded,
  low-cardinality spans/metrics produced by the Darkula decorators and
  instrumentation. Source content, prompts/responses, credentials,
  cookies/sessions, endpoint URIs, object keys, content hashes,
  high-cardinality IDs as labels, and Fake World hidden truth never cross the
  exporter boundary. The integration suite asserts known sentinels are absent
  from exported traces and metrics.
- **Telemetry failure is fail-open.** Collector/exporter/backend outage cannot
  partially commit domain state, change a decision, cause duplicate work, or
  trigger a business-operation retry. `force_flush`/`shutdown` are bounded and
  never raise into domain behavior, and cancellation semantics are unchanged.
- **Local observability trust boundary.** The Collector/Jaeger/Prometheus
  stack is a local, offline integration backend on the Darkula-owned
  `darkula-observability` network. It is not exposed beyond the host, has no
  auth/TLS in v0.1, and must never be treated as a production telemetry
  deployment (see `docs/PRODUCTION_READINESS.md`). Application/domain code
  gains no Prometheus/Jaeger/vendor client dependency; exporter SDK types stay
  inside `darkula/telemetry/`.
- **Sandbox controls are unchanged.** PR 16 adds no sandbox capability;
  the default-deny network/filesystem/runtime/resource policy and the
  authorized-origin check remain enforced, and the sandbox still receives no
  database/Redpanda/ObjectStore/LLM/application credentials.
- **Migration immutability is pinned through `0008`.**
  `tests/unit/app/test_source_analysis_security_guards.py` freezes the SHA-256
  of `0001`–`0008`; no new migration is added by PR 16.
- **No evaluation/Fake World truth in production.** The static guards that
  keep `darkula.evaluation` and `FakeWorldTruth` out of production packages
  remain enforced, and production SQL continues to flow only through
  fixed, parameterized versioned stored-function calls.
- **Ownership-safe infrastructure.** Observability lifecycle tooling refuses
  foreign or unverifiable resources and occupied ports, pins images (never
  `latest`), never prunes, and removes only `darkula.owned=true`-verified
  resources. `./build.sh --intg` cleans up on failure without masking the
  original exit status.

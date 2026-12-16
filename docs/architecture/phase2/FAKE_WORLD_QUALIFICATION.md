# Fake World qualification and release evidence — projected Phase 2

**DESIGN ONLY.** Existing Fake World and real offline infrastructure are delivered; additional scenarios and acceptance listed here are planned. Reuse `src/darkula/testing/fake_world/`, `tests/integration/`, the existing real Podman/Chromium harness, real PostgreSQL and real Redpanda. No second fake architecture or test-only production code.

## Prerequisite: Podman lifecycle and disk safety

DPOD-A/B precede D21-A. DPOD-A must independently prove **both** safe teardown/recovery of real rootless Podman resources and verified removal of local integration ObjectStore artifacts created through a run-owned filesystem fixture; no persistent developer or production artifact path is eligible for deletion. DPOD-B must prove pinned-image retention, safe selective reclamation and storage-reserve refusal. A distinct `qualify-v02-objectstore-teardown.sh` check runs on DPOD-A and again on D27-C/D27-D; it must not be replaced by a Podman volume assertion. Use the specifically declared host-only scripts and sanitized Codegrinder `result.json` evidence; do not prune shared builder caches. D27-C/D27-D repeat these as inherited regressions. See [projected Podman resource-management design](PODMAN_RESOURCE_MANAGEMENT.md).

## Two separate release qualification levels

**Level 1 — v0.2 functionally complete (required for the Phase 2 roadmap):**
- All selected feature PRs completed and merged with independent review, mandated local QA, security and real-service/Podman integration plus hosted CI.
- Real production Darkula domain/application/repository/UnitOfWork/collection flow over synthetic Fake World output, not mocked away.
- Real PostgreSQL versioned stored functions and real Redpanda/outbox correctness where exercised by a feature; every test has exact expected behavior and negative controls.
- Real crawler/Chromium/Podman isolation for HTTPS and onion-facing gateway behavior; substitute deterministic synthetic network fixtures only at the **external** boundaries: allowed HTTPS test server, Tor/SOCKS fake relay, registry provider, controlled authenticated source, and LLM provider via FakeLlmClient.
- Synthetic operator requests, decisions, promotion, activation, credential provisioning/revocation, mismatch/staleness and replay, with no implied production operator or account.
- Verifiable integrity of source evidence, identity, authorization, deduplication, policy versioning, credential redaction, retry/cancellation and resource cleanup, including **zero residual test-run-owned ObjectStore bytes** after successful integration tests.
- Actual test execution recorded against fixed candidate/environment and all prescribed gates passed.

**Level 2 — live-qualified (separate opt-in milestone, NOT a mandatory Phase 2 Codegrinder merge gate):**
- Level 1 passed, plus an explicitly approved inventory of benign public HTTPS and real Tor/onion smoke targets and their exact request/method/time/volume budgets.
- Operator approval of testing scope before any live access, separate real transport/network proof and safe receipts; no unauthorized Tor/HTTPS use or credential acquisition.
- Recorded case-wise PASS/FAIL/NOT_RUN for historic L20-01–L20-05 and relevant real-Tor smoke. An approval without an executed test is **NOT_RUN**, not PASS.
- Live qualification alone does **not** establish production readiness, legal authority for arbitrary sites, or unsupervised deployment eligibility.

Functional release must not be described as real-world Tor-qualified when only fake SOCKS integration passed. A live-approval request may use the operator-action inbox, but no completion of `AUTHORIZE_LIVE_TEST` can cause egress without a separate exact-grant policy check.

## Fake World scenario expansion

Use versioned, deterministic synthetic scenarios with independent hidden truth. Add or extend:
1. **Structured registry** claims: trusted complete, untrusted, altered, missing, spoofed and duplicate records (existing registry fixture extension).
2. **Synthetic HTTPS** pages: valid exact origin/path, cross-origin redirect and subresource denial, TLS error, DNS/private/metadata negative controls.
3. **Synthetic onion service** via controlled fake Tor/SOCKS external boundary: v3 onion locator, wrong host, proxy failure, circuit identity separation, restart, no clearnet fallback.
4. **Links and semantic references**: cross-site inert hyperlinks, cycles, apparent mirrors, known endpoint matches, name-only mentions and prompt injections.
5. **Operator requests**: pending promotion, double decision races, stale revision, wrong endpoint, rejected or superseded request, task verification, notification loss/replay.
6. **Promotion/activation**: qualified candidate -> approved inactive Source/endpoint -> separate collection policy activation; no pre-approval crawling.
7. **Authentication**: pending credentials, manually supplied fake secret, approved and failed validation, expiry, revocation, operator reauthorization, retry bounds.
8. **Profiles**: two independent MonitoringProfiles matched against one collected Source with separately explainable evidence and no duplicate crawl.
9. **Adversarial resource/replay**: interruptions, concurrent admissions, outbox duplicates, malformed evidence, strict cleanup failure and fresh authorization checks.

No real stolen data, executable malware, criminal-source credentials or live illicit services are permitted in fixtures. The hidden Fake World truth stays **outside** production code and prompts and is used only by the evaluator after an actual execution.

## Test ownership and evidence

- D21-C and subsequent transport PRs: focused real-Podman network isolation with controlled fake SOCKS/HTTPS endpoints, no live public/Tor traffic.
- DOP/DPM and D22/D25/D26: real PostgreSQL persistence/transaction/race and Fake World vertical-slice cases, with deterministic substitute external providers only.
- D27-A: discovery -> qualification -> operator approval -> promotion/activation, with actual source identity persistence and replay.
- D27-B: activation -> sandboxed collection -> extraction -> two profiles and authenticated fake-source lifecycle.
- D27-C: adversarial cross-component attacks, stale/revoked states, resource leakage, negative controls, crash/recovery.
- D27-D: reproducible discovery precision/yield, duplicate/mirror rate, latency and cost baselines; final complete offline qualification, truthful release readiness, and canonical-document merge.

**Codegrinder checks:** Every roadmap PR preserves `./build.sh --qa`, mandatory host-only `./build.sh --sec`, `./build.sh --intg`, `git diff --check`, and all three actual hosted GitHub check names. A mandatory host-only fixture/qualification script must be declared in the operator-owned roadmap before VERIFY can run it, and must emit sanitized `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` evidence under the current Codegrinder contract where applicable. Never invent a passing receipt, exclude a failing integration case, or lower the 85% coverage floor.

## Planned documentation merge

D27-D reconciles implemented API/domain/network contracts with the canonical architecture, domain, security, configuration, Fake World, testing, evaluations, readiness, README and operations docs. Only verified behavior becomes `delivered`. The roadmap and history remain separate, and this projected directory is archived or explicitly marked historical design once superseded.

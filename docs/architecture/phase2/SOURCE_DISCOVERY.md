# Phase 2 source-reference discovery — projected

**DESIGN ONLY.** Phase 1 implements structured registry observations and candidate admission. The additions below are not implemented yet.

## Inert cross-origin reference capture (D22-A)

Extend bounded crawler output to report external hyperlink targets **as inert observations**, never as navigation instructions. For every accepted reference preserve source crawl request, source page/content identity, raw-link occurrence span or DOM evidence locator, bounded text/context, normalized candidate locator (when supported), observation order, and the extraction/version context. The page's full raw body remains in its source-owned ObjectStore representation, not in a stream message. Do not persist raw hostile content in telemetry.

The browser/runtime must not navigate to a link outside its approved destination merely to determine if it exists. Every referenced URI is treated as tainted text, including apparent same-site mirrors. Paths/query normalization never relax the current navigation allowlist. Malformed, credential-bearing, unsupported-scheme, metadata/private-network and excessively large links fail closed at ingestion boundaries, without expanding crawl grants.

## Durable provenance (D22-B)

Convert bounded inert references to immutable, versioned discovery evidence using Phase 1 `DiscoveryObservation` and existing repository/UnitOfWork contracts. Preserve the *originating* managed Source/endpoint/content observation and extraction occurrence. Exact repeat ingestion must return existing identity and original acceptance timestamp, while a changed record under an immutable replay key is a conflict, not a silent overwrite. Distinct URLs and evidence records are not proof of distinct logical Sources. Use additive, versioned stored functions and short transactions; no PostgreSQL transaction spans crawler/broker/LLM calls.

## Candidate admission and operator identity conflicts (D22-C)

Reuse the existing `CandidateAdmissionService` and qualification policies after observation persistence. Apply bounded fan-out and cycle suppression on exact normalized locators/evidence keys without inventing identity; no automatically scheduled crawls or Source promotion. Any disputed mirror or ambiguous source relationship that genuinely requires an operator decision emits a bounded `RESOLVE_IDENTITY_CONFLICT` request through `OperatorActionService`; it must not automatically merge Sources or grant an unverified endpoint.

Deduplication is a processing optimization, never provenance compression. Replaying the same link observation retains original evidence; separately observed links with identical destination should preserve distinct origin evidence. Claiming two hostnames refer to one actor is not an authoritative Source identity decision.

## Grounded semantic recognition (D23)

Use existing LlmClient structured generation only for bounded **claim extraction** from observed normalized source content. A claim (unlinked alias, replacement name, allegedly affiliated source or forum) must refer to an independently validated exact source code-point span and immutable evidence record. Names with no validated locator remain unresolved name-only references; no LLM can fabricate SourceEndpoint IDs, approve mirror merges, grant egress or schedule a crawl.

Evaluation uses the existing Fake World truth boundary with deterministic FakeLlmClient and adversarial examples. The model sees bounded production observations, never evaluator hidden truth. Acceptance includes repeated mentions, near-misses, ambiguous identity, multilingual references, and explicit prompt injection attempts. No freeform model-authored URL or authorization is trusted.

## Implementation order and independent gates

D22-A captures references through the existing authorized crawler boundary (does not require new Tor behavior). D22-B durably preserves provenance. DOP-A/B establish operator-action infrastructure. D22-C integrates bounded candidate admission and actionable identity review. D23 follows after D22-C and does **not** depend on MonitoringProfile APIs.

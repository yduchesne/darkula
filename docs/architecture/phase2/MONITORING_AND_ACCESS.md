# Monitoring profiles and authenticated collection — projected Phase 2

**DESIGN ONLY.** No production MonitoringProfile API, external secret resolver or real-source login lifecycle is claimed as implemented.

## MonitoringProfile separation

A MonitoringProfile is an operator/caller-defined interest, **not** a Source partition, user identity or tenant. It has a generated `monitoring_profile_id` UUID, a bounded name, optional typed entity-match definitions and one globally unique `correlation_id` (generated as a UUID string if omitted). All ordinary profile operations use `monitoring_profile_id`; only an explicit correlation-resolution operation accepts the external correlation ID. Enforce uniqueness/races and immutable match evidence in real PostgreSQL through versioned stored functions and UnitOfWork.

The normalized/collected Source corpus remains shared and content-addressed (`sha256/<prefix>/<hash>`); profiles reference it by durable evidence IDs and do not trigger extra crawls or duplicate source artifacts. Matching uses bounded, explicit versioned rules and stable occurrence provenance. Two profiles may produce distinct match results over one already-performed collection.

## Programmatic interface decision

**v0.2 exposes a first-class typed asynchronous in-process Python application API only.** It delegates to existing application services and repositories, is side-effect-free on import, and does not start an HTTP listener, create user accounts, manage tenants or expose source content unauthenticated on the network.

API operations include create/update/get/list MonitoringProfiles; exact `correlation_id` -> `monitoring_profile_id` lookup; and paginated, deterministic, evidence-backed profile match-result retrieval. Typed validation, bounded page sizes, duplicate-correlation conflict, invalid profile ID and revision-race errors must be specified and tested. A later HTTP or local CLI adapter may wrap this API; it must not duplicate application logic. Deployment-perimeter network protection is a future adapter responsibility.

PR division: D24 domain/persistence; D25-A deterministic matching; D25-B immutable match persistence/replay; D25-C public Python API. D24 has **no** dependency on recursive link discovery; D23 semantic source-reference recognition does **not** depend on profile matching.

## Credentials and SecretResolver boundary

Darkula owns a typed, provider-neutral `SecretResolver` interface and the trusted source/endpoint access lifecycle, **not** credential storage. The embedding deployment supplies a secure external backend. The production composition fails closed if authenticated access is requested without a resolver. A deterministic fake resolver is used in CI; no real external passwords, accounts, vault sessions or token providers are contacted by default.

Only opaque bounded credential references and sanitized access metadata may be persisted. Credential references belong to **one approved managed Source and SourceEndpoint**, never a MonitoringProfile. A SecretResolver's global vault token or master key must never enter a crawler, task event, model context, telemetry or ContentArtifact.

Resolution is **just in time** after a trusted collection controller verifies current Source/endpoint/CollectionPolicy/operator authorization and access state. Only the exact execution-scoped credential material reaches the disposable sandbox through a bounded secret-safe channel; nothing about secret values is returned in ordinary results, debug logs or checkpoints. The sandbox never receives a general vault client.

## Access lifecycle and operator actions

`AccessStatus` is independent of CandidateStatus, SourceStatus, endpoint status and policy status. Retain the existing values:
- `UNKNOWN` — auth requirement not established.
- `PUBLIC` — verified public endpoint; normal public-only policy still applies.
- `CREDENTIALS_PENDING` — login needed but no successfully validated, authorized secret.
- `READY` — current Source/endpoint-scoped reference was **successfully authenticated and validated** under trusted policy.
- `AUTH_FAILED` — session/credential expired or rejected; suspend protected collection.
- `ACCESS_REVOKED` — explicit withdrawal; no protected collection or automatic reactivation, even if old run or token persists.

The transition to READY is not authorized by a submitted credential reference alone. `PROVISION_CREDENTIALS` is a durable operator task; after manual external provisioning the task can become `AWAITING_VERIFICATION`. A successful bounded authentication validation then closes the task and permits a separate, current-policy access transition. `REAUTHORIZE_ACCESS` explicitly requires operator approval followed by independent validation; revocation must always win over a stale completed credential or resumed worker.

Collection admission and worker execution must recheck current access and source/endpoint/policy identity, not trust a stale immutable policy snapshot as current authorization. Reject scopes that cross Sources/endpoints. On a secret-resolution failure, expired session, cancellation, stale reference, ambiguous claim, revocation or authentication rejection, fail closed with a bounded sanitized result and no infinite retry or data leak.

## Manual account limitations

Creating external-source accounts, obtaining invitations, solving CAPTCHAs/MFA, purchasing source access or bypassing account restrictions are **never** automated by Darkula. Only operator-provisioned, properly authorized source credentials can be used. Fake World authentication scenarios emulate success, failure, expiry, MFA-required and revocation without real accounts or protected data.

## PR boundaries

D26-A: `SecretResolver`/reference and source-scope contracts. D26-B: one-run secure sandbox credential transfer and isolation. D26-C: bounded login/session validation. D26-D: durable access-state changes and explicit revocation. D26-E: scheduler/worker recovery and current-state enforcement. DOP-A/B and DPM-A/B provide the operator and managed-source prerequisites.

# Operator-action inbox, promotion and activation — projected Phase 2

**DESIGN ONLY.** No OperatorActionService, approval CLI, database inbox or promotion transaction is claimed as delivered.

## Core decision

**Qualification, Source promotion, and collection activation are three different operations with different authorization.** There is no automatic promotion or activation merely because a candidate has been qualified. Operator approval is recorded and enforced through a **durable PostgreSQL inbox**, not freeform application logs or ephemeral prompts. For any action that changes domain authority, the OperatorActionService **must only finalize an approval through an explicitly registered action-specific transactional handler**. If no approved handler exists or the target contract is not yet implemented, the request remains PENDING (or is rejected with a typed unsupported-action error); it must never be marked COMPLETED as a placeholder. The same inbox tracks typed operator interventions (credential provisioning, identity-conflict resolution, endpoint review, access reauthorization and optional live-smoke authorization).

PostgreSQL owns the authoritative request and decision history. Existing Darkula versioned stored functions, repositories and UnitOfWork are mandatory; no raw SQL in production Python, direct database writes by the CLI, new message broker, or user-account/tenant infrastructure.

## Data contracts

`OperatorActionRequest` has immutable `request_id` (UUID), `action_type` and `request_kind` (DECISION or TASK), bounded target type and UUID, triggering subject/entity revision, immutable safe proposed-action parameters, bounded reason code, evidence references, created timestamp, status, scope and a unique **outstanding deduplication key**. It must never hold secrets, passwords, session cookies, unrestricted hostile source content or an unauthorized navigation grant.

An immutable `OperatorActionDecision` / transition history records the exact request, decision, trusted actor context (where available), recorded timestamp, sanitized reason, expected target revision and resulting effect IDs. An unverified arbitrary CLI `--actor` string must not be treated as proof of identity. Access to the operator service/CLI is controlled by the deployment operator, not an in-application user-management subsystem.

Proposed minimum status contract (names are normative for initial design):
- `PENDING` — operator action required; no authorization effect committed.
- `AWAITING_VERIFICATION` — operator reported an external task performed (for example secret provisioning), but independent proof of the required effect remains outstanding. No authorization grant yet.
- `COMPLETED` — a decision and its authorized in-database effect committed atomically, or an external task passed required independent verification. One replay returns the original durable result.
- `REJECTED` — explicit denial of the requested action, with immutable decision evidence.
- `SUPERSEDED` — source/evidence/revision changed and the request must not be applied.
- `EXPIRED` — the explicitly bounded approval scope/time window lapsed; the request is no longer actionable.

No arbitrary state transition to COMPLETED is permitted; `AWAITING_VERIFICATION` cannot be mistaken for `READY`. For a DB-local approval, apply decision history and domain effect in **one short transaction**; for an external task, first record intent, perform external I/O **outside** the DB transaction, then independently validate and finalize a short transaction. Store operational failures as bounded sanitized evidence; failed notification or external task must not erase pending work.

## Required request classes

| Action kind | Trigger | Fulfillment | No automatic side effect |
| --- | --- | --- | --- |
| `PROMOTE_CANDIDATE` | Qualified candidate passes preconditions | Approve or reject; atomic Source and candidate link | Never auto-create a Source |
| `APPROVE_ENDPOINT` | Unverified endpoint or mirror claim | Accept/reject explicit endpoint association | Never trust provider mirror claims automatically |
| `ACTIVATE_COLLECTION` | Inactive managed Source/endpoint and proposed policy | Explicitly authorize exact endpoint identities, origin/path, budgets and schedule | Never start collection on promotion alone |
| `PROVISION_CREDENTIALS` | Access required and no verified secret reference | Operator provisions externally and submits opaque reference; validation separate | Never set READY based on reference alone |
| `REAUTHORIZE_ACCESS` | Deliberate revocation and new operator authorization | Explicit authorization followed by independent credential validation | Never self-reactivate ACCESS_REVOKED |
| `RESOLVE_IDENTITY_CONFLICT` | Evidence contradicts candidate/Source/endpoint identity | Deliberate scoped identity decision | Never merge Sources by URI or LLM confidence |
| `AUTHORIZE_LIVE_TEST` | Optional operator-approved live release smoke | Approve a narrow external target, method, time and budget | Never enable general egress or count approval as passed test |

Not every observation creates an action: the trusted application policy must first establish a supported, bounded, actionable request. Unresolved arbitrary strings/URLs are retained as discovery evidence, not spammed into operator approval or implicitly authorized.

## Exposure and notification

`OperatorActionService` provides typed bounded operations: `list_pending` (deterministic stable sort and pagination), `inspect` (immutable evidence references), `approve`, `reject`, `submit_fulfillment`, and `verify_fulfillment`, subject to action type. A local **CLI** delegates to that service and offers list/show/approve/reject/fulfill commands. DOP-B supplies the registration/dispatch contract and must refuse `PROMOTE_CANDIDATE` or `ACTIVATE_COLLECTION` completion until their DPM-A/DPM-B handlers exist; ordinary CLI approval never substitutes for a domain-side atomic effect. These names are project-target interfaces, not currently executable commands. No public HTTP server or browser dashboard is required.

Creating a request commits an outbox event (for example `operator.action_required`) in the same transaction as the request. Event payload contains **IDs and safe bounded category metadata only**. Consumers may send notifications, but a missed, repeated or delayed notification cannot remove, approve, duplicate or resolve a request. PostgreSQL `PENDING` rows remain the durable operator inbox. A scheduled CLI/query or external system can poll; CI can test synthetic requests but cannot unconditionally approve production items.

## Freshness, conflicts, concurrent decisions

- The outstanding dedup key is scoped to action type, target identity, relevant evidence and target revision, so retries return the same pending request.
- Before applying an approval, re-read current candidate/Source/endpoint state and authorization in the same transaction. Stale target revision, changed trust evidence or withdrawn operator authority must fail closed, marking the request SUPERSEDED where applicable.
- Concurrent approve/reject on one request has exactly one winner; opposing outcomes cannot both affect the domain.
- A request that is rejected, expired or superseded cannot later be approved by replay. A new request requires a new explicit evidence/version basis.
- Admission and notification are idempotent under at-least-once events and crashes.

## Qualified candidate promotion (DPM-A)

`SourcePromotionService` accepts an eligible `QUALIFIED` SourceCandidate, a trusted approved `PROMOTE_CANDIDATE` request and explicitly reviewed Source identity and endpoint associations. In a single short UnitOfWork it:
1. Revalidates the candidate's current status, qualification provenance, request revision and endpoint authorization.
2. Creates **exactly one** managed Source and reviewed endpoints, or detects an existing durable candidate-to-Source link and returns its original result without creating duplicates.
3. Persists a durable immutable candidate-to-Source relation (not inferred from source URL).
4. Appends one `PROMOTED` candidate event and transitions its status; finalizes the operator request and immutable decision/effect receipts atomically.
5. Leaves new Source and endpoints **INACTIVE**. Never create an active CollectionPolicy in this operation.

No LLM, HTTP, Tor, crawler, secret resolution or broker I/O occurs inside the transaction. A reviewer's candidate may point to an already managed Source only under an explicit verified identity decision, not automatic endpoint similarity.

## Collection activation (DPM-B)

Only a separate `ACTIVATE_COLLECTION` request can authorize endpoint membership and creation/activation of a bounded CollectionPolicy. The operation binds managed Source UUID, a finite approved endpoint-ID set, allowable path/origin, transport/egress mode, budgets, schedule and current AccessStatus. Every referenced endpoint must belong to the Source and have an independently approved association. New policy defaults INACTIVE until the explicit activation succeeds. A credential-pending Source can be managed while remaining ineligible for protected collection; LIVE HTTPS/Tor additionally needs its own per-execution transport grant at execution time.

CollectionScheduler/Worker and SourceCollectionService remain the routine deterministic execution path; they recheck current Source, endpoint, CollectionPolicy and access/transport eligibility. Promotion does not enqueue a collection run. Repeated activation requests are idempotent and revalidate target revisions; revocation disables future admission even if an old policy snapshot was frozen.

## PR boundaries

`DOP-A`: request/decision entities, append-only persistence, transitions, dedup and CAS. `DOP-B`: service, CLI, operator views and transactional-outbox notification references. `DPM-A`: candidate promotion and atomic linked identity. `DPM-B`: explicit endpoint/collection activation and independent policy gating.

Mandatory tests use fake operator decisions over **real application services and PostgreSQL**, with adverse races, stale decisions, outbox replay, pending credential tasks and no implicit browser/network access.

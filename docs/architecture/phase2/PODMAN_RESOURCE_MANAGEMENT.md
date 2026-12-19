# Podman resource lifecycle and disk-safety architecture — projected Phase 2

**DESIGN ONLY — NOT CURRENT IMPLEMENTATION.** The existing `./build.sh --intg` runs ownership-verified cleanup of named Darkula containers, networks and PostgreSQL volume. This **does not** currently reclaim retained images/build layers/cache or reliably report every cleanup failure. Separately, existing real-artifact integration tests use filesystem `LocalFileObjectStore(tmp_path / "objects")`; pytest retention is not a guarantee that this data is immediately removed at integration completion. Neither Podman teardown nor image pruning manages those filesystem objects. The reviewed sequence before D21-A is `DPOD-FIX-A → DPOD-FIX-B → DPOD-FIX-C → DPOD-A → DPOD-B`. Darkula does not depend on completion of Codegrinder's separate fixture roadmap.

## Constraints and ownership

1. **Never globally prune on a shared Podman store.** `podman system prune`, `podman system prune -a --volumes`, `podman image prune -a` and unscoped `podman builder prune` are prohibited by the normal Darkula test/maintenance workflow. The absence of an active container does **not** establish that an image/volume/cache item belongs exclusively to Darkula.
2. **Scope deletion to provably owned resources.** For containers, volumes and networks, require exact expected Darkula resource names/labels, and inspect live identity/ownership immediately before mutation; another project's labels, similarly named resource, or unknown/failed inspection means **no delete**. A label alone is not permission to delete a resource that is currently active or leased by another test session.
3. **Protect shared service and pinned images.** Retain approved pinned Postgres, Redpanda, observability, crawler/Fake World and HTTPS/Tor runtime images while actively referenced or explicitly pinned by the project. Image deletion requires verified Darkula-specific build ownership, no live references from **any** container, and an exact selected image ID/digest. Generic external images pulled from registries are not automatically Darkula-exclusive and are not deleted merely because Darkula uses them.
4. **Disk safety is a host policy, never a license to cross ownership boundaries.** If the host is low on space and no safely attributable disposable resource can be reclaimed, stop provisioning with a bounded, actionable `INSUFFICIENT_SAFE_CAPACITY` diagnostic. Do not delete unknown resources or lower budgets.
5. **Never modify Codegrinder's Podman resources.** Darkula may read total host storage usage as diagnostics, but cannot claim all consumed bytes are Darkula bytes. Only Darkula-owned, verifiable resources are eligible for mutation.

## Corrective prerequisites

**Projected, binding for DPOD-FIX-A through DPOD-FIX-C and the return to DPOD-A.** The observed failures establish that ownership could not be proved, a recovery assertion failed, and service startup diagnostics were incomplete. They do not establish who removed a manifest, why a service failed, or that any particular host resource may be removed. Reproduce the failure classes with synthetic fixtures. Never use an operator's leftovers as test inputs.

### DPOD-FIX-A — select the test boundary before discovery

The integration entry point and all Podman qualification gates explicitly select a dedicated local rootless Podman test store **before** running discovery. Manual service commands keep the ordinary store. This choice is fixed for the lifetime of the run. There is no switch to another store after a discovery error. Leave resources outside this proven boundary untouched and exclude them from cleanup totals. Never report them as removed.

- Use one stable test identity per host and user across checkouts, worktrees and attempts. Place the private control directory under `$XDG_STATE_HOME/darkula/integration` (default `~/.local/state/darkula/integration`). Keep persistent storage separate from control records. Runtime files may be volatile. On first use initialize only a proven fresh private location under the lock. If storage already exists, refuse a missing established identity, wrong owner, unsafe mode, symlink, path overlap or inconsistent mapping. Never reset, replace or recursively remove a store to get a clean run.
- Take the same nonblocking host lock before admission, provisioning, recovery and final inventory across all worktrees. Keep leases separate from the lock. A subordinate process either inherits the authorized session through a validated handoff or acquires the released lock and revalidates the session. It cannot bypass locking by setting a flag or replaying a run ID.
- Prove effective local rootless identity, distinct persistent and runtime storage, volume location, network state and the correct Podman endpoint for every caller. This includes subprocesses in service scripts, pytest, `PodmanSandbox`, Fake World, image builds, probes and cleanup. Use process-scoped configuration only. Reject remote overrides, unverified defaults and divergent children. Test actual behavior on rootless Podman 4.9.3 and the supported CI runtime. A path string, label, container prefix or separate network alone proves no isolation.
- Preserve the documented host ports, internal ports, service DNS names, image pins and network restrictions. Ports, disk capacity and other host effects remain shared. Check admission and readiness without taking over a listener or accepting a response from another stack. Bound storage growth by reusing the test store and retaining only the intended image cache. Preserve DPOD-B's separate capacity and image decisions.
- At this stage require positively empty temporary service slots before starting, record the resources created by this invocation, and clean only those exact resources. Keep cleanup disabled on a rejected preflight. Keep failed cleanup visible and retain the ownership record when any resource remains. The next increment adds automatic recovery of earlier runs. The isolation gate uses controlled, bounded test sentinels in a second disposable test context, never the user's ordinary store. Verify both identity and sentinel payload before and after each case. Prove a child losing its configuration fails before mutation.

### DPOD-FIX-B — make recovery independent of the failed process

Keep the authoritative run record outside worktrees, pytest temporary paths, volatile runtime directories and Codegrinder check artifacts. Use private, versioned records with atomic replacement and durable file and parent-directory writes. Bind the store generation, run ID, boot and process-start identities, lease owner, children, operation phase and exact resources. A PID, timestamp, process exit code or expired timeout is insufficient by itself. Conflicting or unreadable records cannot be treated as an empty registry.

1. Under the lock, discover exact resources through the registry and narrowly scoped Darkula-owned queries. Reconcile both directions, including resources absent from the manifest and manifests with no live objects. Include integration, qualification and child-created resources. Do not enumerate unrelated projects for cleanup.
2. Persist an exclusive creation intent **before** the first side effect. Include a fresh unpredictable instance token, expected kind, name, service and run, plus a positive empty-slot observation. Create with the complete binding labels. Reinspect and durably bind the full container or network ID, or the immutable-at-creation volume token `darkula.volume.instance`. If creation returned ambiguously, reconcile that same intent before any retry. Never backfill a token.
3. On restart, reconstruct a missing confirmation only from the original durable intent and a unique live match on every binding including its precommitted instance token. Check any recorded immutable ID and prove exclusive creation, owner inactivity and absence of competing use. A conflicting ID, missing token, missing intent or uncertain creation history forbids reconstruction. A record proving only a name and run label is insufficient.
4. Recheck ownership, immutable identity, lease and attachments immediately before every stop or removal. A verified live service container can outlive its abandoned test owner. Stop it only with that proof and no other users. Honor PR20-F1 containment ordering. Reconcile owned dependents first, then networks and volumes. Include created, running and stopped references, external network endpoints and active volume mounts. Never force removal or detach another session.
5. Verify each deletion independently and repeat the final inventory. Keep all unresolved identities and failure evidence for the next invocation. Retire the manifest last, after every tracked child and resource has reached proven absence, including any DPOD-A test ObjectStore root once integrated. Preserve sufficient evidence to distinguish an interrupted retirement from a new run.

### Decisions for preflight, cleanup and qualification

Each detailed plan must map these cases to executable tests, observed evidence and a bounded next action. A stop applies to the affected operation. Never admit provisioning or declare a clean gate while an unresolved hazard remains **inside** its boundary.

| Observed condition | Decision and corrective action | Required proof or escalation |
| --- | --- | --- |
| Selected store, lock, empty slots and required ports verified | CONTINUE with normal setup and checks | Record store identity, preflight and lease result |
| Old tokenless PostgreSQL volume or manifestless service and qualification containers in a separate store | DEFER AND CONTINUE within the preselected test store only | Prove disjoint storage and no host conflict. Leave the other store unchanged |
| Same evidence inside the selected store, including `created`, `exited` or zero mounts | HARD STOP before reuse or cleanup of the suspect object | Report `UNKNOWN_RUN_RESOURCE` and the missing binding. Require trusted provenance or separate operator handling. Never auto-adopt or relabel |
| Lock busy, active lease, surviving worker or occupied service port | HARD STOP on conflicting work | Report the conflict and retry only after release. Never signal an unverified process, steal a lease or reassign ports |
| Stale PID, reboot or missing runtime files | AUTO-RESOLVE only when durable identity, owner inactivity, child termination and exclusive use are independently proved | Revalidate remaining objects under the lock. Otherwise preserve and stop |
| Valid abandoned run, including an interrupted qualification fixture | AUTO-RESOLVE exact verified resources, then continue | Reinspect before mutation, verify absence and record each disposition. Repeat preflight to prove idempotence |
| Partial create or lost acknowledgment | AUTO-RESOLVE only the identical proven intent under the rule above | Record the recovered binding or positive absence. Never create a second object on uncertainty |
| Inspection timeout, launch failure, malformed or contradictory output, replacement, foreign attachment or missing lease proof | HARD STOP for that resource and retain evidence | Distinguish unknown from absent. Never infer ownership from a name, an exit code, or an empty listing after a failed command |
| Exact object already absent or disappears during removal | AUTO-RESOLVE the inventory only after a successful kind-specific absence probe | Keep any earlier command failure in this attempt's result. A replacement is a new identity |
| Setup, test, cleanup or inventory failure | CONTINUE independent safe teardown, then return failure | Record the primary outcome and all cleanup results, including actions blocked by containment. Never erase an earlier failure |
| No authorized host available to a coding agent | DEFER AND CONTINUE deterministic work | Leave real gates to independent VERIFY. An unexecuted gate never counts as a pass |

### DPOD-FIX-C — qualify the failure path itself

Use a bounded parent supervisor and the same production test lifecycle as `./build.sh --intg`. Give each case a distinct run identity and private child evidence directory. Record the parent-child link before launch. Synchronize on a durable resource-ready milestone, terminate only the controlled child in interruption cases, and wait for independently observed termination. Qualify both a live survivor that blocks recovery and an abandoned service that must be recovered. Prove the ordinary next preflight performed the recovery **before** any parent fallback. Parent cleanup always tries independently safe work and records its own failures. An interrupted parent leaves a durable, recoverable manifest.

- Reproduce the nested `normal_real_intg` and `mid_run_termination_recovery` cases. Distinguish an inner exit from a failed outer expectation. Require the exact injected fault and its observable effect. A failed recovery assertion fails the gate even if fallback cleanup succeeds. Test re-entry from a different worktree with the same persistent control root. End with a fresh successful real integration run and verified absence of all test-owned residue.
- Cover PostgreSQL volume creation, inspection and readiness separately. Distinguish observability network setup, Jaeger, Prometheus and collector startup from readiness. Capture a bounded reason for the first failed operation, the process outcome and all later skipped or cleanup phases. No readiness bypass, fixed sleep as the sole oracle, raw inspect dump or suppressed cleanup failure is acceptable.
- For every affected script under independent VERIFY, publish one private regular `result.json` in the supplied `CODEGRINDER_CHECK_ARTIFACT_DIR` with exactly `version` (integer 1), `outcome`, `exit_code` equal to the actual process exit, and `reason_code` matching `[A-Z][A-Z0-9_]{0,79}`. Keep it within 16 KiB. Use a private directory and mode 0600 files. No symlinks, aliasing or reuse across attempts. Only the parent publishes the top-level report. Standalone invocations preserve exits and safe diagnostics without requiring Codegrinder.
- Use `PASS`/0 for complete success, `TEST_FAILURE`/1 for a demonstrated contract or assertion failure, `ENVIRONMENT_FAILURE`/2 for a proved unavailable prerequisite, and `UNKNOWN`/3 for unresolved ownership, incomplete inventory or inconsistent evidence. Expected negative controls pass only on verified refusal and preservation. For simultaneous unexpected failures, prioritize unresolved safety evidence, then demonstrated defects, then known environment failures. Record every contributing result. A crash or missing child report never becomes a synthetic pass.
- In separate private `cases.json` evidence include stable case and phase IDs, bounded status, reason, exact validated Darkula identity where safe, store/run binding, lease proof, references, before/after presence, attempted action, timeout or launch status and next safe action. Bound and sanitize untrusted fields. Never emit credentials, raw commands with secrets, environment dumps, payloads or private endpoints. Test malformed and missing child receipts and prove the evidence distinguishes a failure from the same case with its fault removed.

### Return to DPOD-A

Reconcile the retained candidate with the merged helpers and qualification evidence. Maintain **one** lock, registry, inspection policy and cleanup owner per action. Replace overlapping local implementations with the verified shared ones while retaining every original acceptance obligation. Integrate the distinct filesystem lifecycle below. The original Podman teardown gate must exercise the new isolation, recovery and failure cases through shared case implementations with independent results. Keep the separate ObjectStore gate, fresh full verification, review and hosted CI. No prerequisite receipt qualifies the returned candidate. Leave image reclamation to DPOD-B.

## DPOD-A — teardown and orphan recovery

### Baseline before the corrective prerequisites

- `build.sh --intg` registers a shell `EXIT` trap before provisioning and invokes four resource-specific `clean` scripts, but currently uses `|| true` and redirects output, so a failed cleanup can produce a successful overall command.
- The scripts remove exact owned service containers/network and `darkula-postgres-data` volume; ephemeral crawler cleanup is bounded and owner-verified. A crawler integration assertion detects `darkula-crawler-*` containers, but does not prove that **all** namespaces/resources were reclaimed.
- A process killed before the trap, an ambiguous ownership error, an attached network, or interrupted removal can leave residual resources. These cannot safely be treated as absent.

### Required lifecycle contract

The corrective prerequisites deliver the common harness behavior below first. DPOD-A must integrate and requalify that behavior on its own candidate.

1. Record the primary test/provisioning exit and each cleanup action **separately**. Execute all independently safe cleanup steps even if one fails. The final exit must be nonzero if **either** the primary test failed **or** any mandatory cleanup failed. Preserve both error classes and a concise, sanitized failure summary. Never mask a failure with a successful later clean step.
2. Add a stable per-run execution identifier and **exclusive resource-manifest/lease protocol** for resources controlled by the integration harness. Do not rely on a PID alone: old/rewritten PID, stale run directory, concurrency and interrupted host tests must be handled. A host-scoped lock prevents unsafe overlapping cleanup; never forcibly seize an active lock. A valid expired/inactive owner can be reconciled only with verified exact resources and an appropriate stale-run proof; otherwise leave untouched and STOP with instructions.
3. Before provisioning, safely inventory stale **Darkula-labeled** resources (read-only discovery is allowed) and reconcile those provably attributable to an abandoned Darkula test run. Re-inspect ownership, run identity and attachments before deletion. Preserve other Darkula sessions' resources and any unverified name/label or ambiguous lifecycle.
4. For every destructive operation, distinguish **absent**, **removed and re-verified absent**, **still present**, **foreign**, and **unknown** (error/timeout/unreadable). Only positive, resource-specific verified absence counts as cleanup success. Preserve the intentional fail-closed containment behavior of PR 20-F1 when a gateway/crawler may remain.
5. Report exactly which containers, networks and temporary volumes were removed, retained due to active use, or left unverified, without private endpoint/credential data. Do not invent a new source of truth for Darkula's production state.
6. Integrate with the existing `build.sh --intg`, owned `scripts/darkula_*.sh` scripts and real Podman/Fake World fixture lifecycle. Preserve ability to run `--qa` without Podman and to use persistent manually provisioned services without treating them as stale test artifacts.

### Host-only qualification

Declare `host-only: bash scripts/qualify-v02-podman-teardown.sh` as a mandatory Codegrinder VERIFY check **on DPOD-A**. The coding agent must implement the script and unit fault-injection harness, but not run the host-only command. On a rootless-Podman host prove:
- normal setup/teardown leaves **no specifically test-created** containers, networks or volumes;
- cleanup command fails / inspection returns unknown / mid-run interruption -> nonzero gate and retained diagnostics, without deleting foreign resources;
- unrelated Podman resources and concurrent Darkula ownership remain unchanged;
- recovery reclaims only proven abandoned, exact-owned resources and refuses ambiguous/active cases;
- test-failure and cleanup-failure both propagate truthfully;
- separate filesystem ObjectStore qualification proves test-owned artifact directory cleanup and fails closed for unsafe persistent, symlinked or active paths.

The script must write sanitized case results and a valid `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` with the installed Codegrinder evidence protocol, including actionable failure mapping. It must not require or contact live Internet/Tor/real criminal sources.

### Integration-test ObjectStore lifecycle (DPOD-A, separate filesystem scope)

This is **test-only filesystem cleanup**, not production ObjectStore retention/garbage collection and not a Podman image/volume cleanup operation. The existing development profile resolves its local ObjectStore to `var/darkula/objects`; **no test cleanup may remove that directory**, any configured production store, the source checkout, an unrelated pytest tmp root, another test's artifacts, or any remote S3/R2 bucket.

1. **Own the test root.** Create a dedicated Darkula integration-test ObjectStore root with a unique run ID, manifest, trusted host lease and canonical path. All integration tests using real `LocalFileObjectStore` (normalization, collection, extraction, semantic and relationship extraction, source analysis and end-to-end Fake World) must obtain per-test child storage through a common fixture under that root. Do not rely on ambient `[object_store]` settings or pytest's historical `tmp_path` retention as a deletion guarantee. The root and child directory must not coincide with any persistent artifact root. Missing/unsafe configuration fails before writing.
2. **Always verify containment.** Before creating or deleting a path, revalidate exact run ownership, correct canonical parent, identity/lease and the absence of symlink escapes or traversal. No deletion of a supplied arbitrary path or parent `$TMPDIR` directory is allowed. Never delete when ownership is unknown or another test/session may be using the root.
3. **Clean per test and per integration run.** On normal pytest fixture teardown (including assertion failure and safe setup errors) remove only that test's bounded owned directory and verify absence; `build.sh --intg` EXIT cleanup independently reconciles the entire completed test-run root, checks exact post-clean absence, and reports its own status. Any mandatory test or filesystem-cleanup failure makes the integration gate nonzero and produces sanitized diagnostics; later successful Podman cleanup cannot mask it. An early cancellation/timeout executes cleanup when the host process still runs.
4. **Account for crashes honestly.** `SIGKILL`, host loss and abrupt runner termination can prevent immediate deletion. The next preflight may reclaim a directory **only** after proving its Darkula test-run provenance, root identity and abandoned lease; otherwise preserve it and report an actionable failure. No global deletion of pytest session directories.
5. **Keep storage modes distinct.** In-memory ObjectStore requires no filesystem reclamation. Future explicitly opt-in remote-store test buckets/prefixes need separate scoped retention and deletion policy, not this local test-directory command. Preserve PostgreSQL evidence and ObjectStore cleanup as independent effects; normal integration database volume cleanup does not establish filesystem artifact cleanup.
6. **Keep receipts clean.** Permit bounded sanitized failure/test metadata outside the artifact directory; never retain raw Fake World content, credentials or potentially hostile bytes merely to diagnose a failed test.

**Independent mandatory host-only gate:** `host-only: bash scripts/qualify-v02-objectstore-teardown.sh` must use a real `LocalFileObjectStore` and synthetic bounded artifact bytes, and test successful teardown, test/fixture failure, deletion failure, safe interruption/recovery, duplicate cleanup, active/foreign/mismatched/symlink roots, dev and production ObjectStore preservation, and zero test-owned residual bytes. The script produces a valid sanitized `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json`, and a failed mandatory case fails the gate. Run it for DPOD-A and as a retained regression in D27-C and D27-D; it is independent of the existing `qualify-v02-podman-teardown.sh` rootless-Podman check.

## DPOD-B — storage accounting, selective reclamation and budget guard

### Image and build-artifact accounting

Apply the guard to the actual integration store selected in DPOD-FIX-A. Include its filesystem and any shared free-space constraints. Store isolation alone grants no image or cache deletion authority. Inventory `podman system df --verbose` (or equivalent supported read-only Podman inspection), the actual rootless graphroot, host-filesystem free space, exact image IDs/repo tags, ownership labels, container references and any reliably exposed build cache. Explain shared layers and non-additive reclaim estimates. Report **unknown attribution** explicitly; a global reclaimed-bytes estimate is not proof of Darkula ownership.

Image creation under Darkula-controlled Containerfiles must include **immutable or versioned Darkula-owned provenance metadata**, and setup should preserve pinned image tags. An image built by a past Darkula revision without provable ownership **is not** automatically eligible for deletion. An external registry image should only be removed by a separate exact, operator-authorized command and only after verifying no other references; it is never selected by normal automated cleanup.

### Safe reclamation modes

- **Default automated:** remove provably unused, old, Darkula-built image IDs that are not part of the approved current pinned runtime set and not referenced by *any* container, after exact immutable identity/labels/tag re-verification. Delete no unknown or cross-project object. Resource age or retained-set policy is explicitly configured and deterministic. Preserve current runtime and any images needed for pending tests. Use bounded deletion counts/time and record results.
- **Build-cache:** on a shared store, do **not** invoke global cache prune; cache entries without project-attributable ownership must be reported as `UNATTRIBUTABLE_CACHE`, not deleted. In an **independently verified dedicated Darkula-only Podman store** (isolated storage root, not just a label or network), a separate explicitly operator-enabled maintenance command may prune cache within that dedicated store after confirming no active workloads and its scope. Do not switch stores implicitly or alter other projects' Podman configuration.
- **Low-disk preflight:** inspect rootless graphroot filesystem free bytes and configured minimum safety reserve / max project-attributable growth. After permitted cleanup, if safe margin remains insufficient, return `INSUFFICIENT_SAFE_CAPACITY` nonzero **before** building/pulling new layers or provisioning. This is an availability stop, not permission to delete shared cache. CI may explicitly configure the reserve using an approved setting and must not silently disable the safety check.

### Host-only qualification

Declare `host-only: bash scripts/qualify-v02-podman-storage.sh` as a mandatory Codegrinder VERIFY check **on DPOD-B**. The test script must be safe for a shared rootless host:
- measure actual storage before/after bounded synthetic Darkula-owned image churn;
- preserve pinned/runtime, in-use and foreign images; only proven unused Darkula-built images may be reclaimed;
- demonstrate `UNATTRIBUTABLE_CACHE` without pruning the shared builder cache;
- exercise low-disk preflight, budget-reached stop, unreadable/unknown graphroot and concurrent run protection;
- verify no unintended volume or network deletion and no extra residual test resources;
- record sanitized evidence and a valid `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` according to the installed Codegrinder contract.

The qualification must not fill the host disk, depend on Codegrinder fixtures, or run outside the explicitly owned Darkula test identities. Use small, bounded local build fixtures and synthetic free-space probes for threshold failure. Do not rely on guessed global byte accounting.

## Decision matrix for all plans

| Condition / verified evidence | Decision | Authorized action | Prohibited action |
| --- | --- | --- | --- |
| Planned safe task and valid ownership/lease | CONTINUE | Execute approved bounded step and record evidence | Stop for routine reconfirmation |
| Previous test failed, cleanup succeeds | CONTINUE / failure result | Preserve primary failed status, complete safe cleanup | Return success |
| Tests passed, one cleanup failed | CONTINUE / failure result | Finish other safe cleanup and return failed cleanup outcome | Swallow stderr/exit |
| Exact resource definitely absent | AUTO-RESOLVE | Treat that resource as cleaned; continue | Guess from failed inspect |
| Proven abandoned Darkula run; resource identity reverified | AUTO-RESOLVE | Recover exact owned container/network/temporary volume | Remove active or foreign objects |
| Container/network/volume ownership or lease is unknown | HARD STOP for that resource | Preserve and report precise identity/diagnosis | Force-remove or broad prune |
| Pinned/used/shared-registry image | CONTINUE retaining | Keep and report | Remove under global unused heuristic |
| Exact unused Darkula-built unpinned image with approved policy | AUTO-RESOLVE | Delete exact verified ID and verify absence | Delete another digest/tag |
| Shared-store cache with no per-project provenance | DEFER AND CONTINUE | Report bytes/unknown; perform independent safe work | Global builder/system prune |
| Safe free-space reserve cannot be met | HARD STOP before provision | Report graphroot/reserve/current free bytes and next operator action | Build anyway or remove foreign data |
| Host-only verification unavailable | DEFER AND CONTINUE | Implement/test independently safe work; report gate pending for VERIFY | Claim pass or invent alternate check |

Any unclassified destructive cleanup case, unsupported Podman output or discrepancy between ownership evidence and candidate IDs is a **HARD STOP** for the affected operation. Continue unrelated safe work only if isolation is independently proven. Never use permission to run a test as permission to delete general Podman resources.

## Roadmap sequence and acceptance

`DPOD-A` must merge before `DPOD-B`; `DPOD-B` must merge before `D21-A`. Neither requires or waits for Codegrinder's incomplete fixture roadmap. D27-C/D27-D must preserve these checks as regression evidence and record any real test-host disk/storage residual risk before declaring offline functional v0.2 complete. At final D27-D, merge verified delivered behavior into canonical architecture/testing/security and archive or supersede the projected design.

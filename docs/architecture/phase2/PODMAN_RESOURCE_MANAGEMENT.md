# Podman resource lifecycle and disk-safety architecture — projected Phase 2

**DESIGN ONLY — NOT CURRENT IMPLEMENTATION.** The existing `./build.sh --intg` runs ownership-verified cleanup of named Darkula containers, networks and PostgreSQL volume. This **does not** currently reclaim retained images/build layers/cache or reliably report every cleanup failure. Separately, existing real-artifact integration tests use filesystem `LocalFileObjectStore(tmp_path / "objects")`; pytest retention is not a guarantee that this data is immediately removed at integration completion. Neither Podman teardown nor image pruning manages those filesystem objects. This document specifies two **new prerequisites before any D21 Tor work**: `DPOD-A` and `DPOD-B`. Darkula does not depend on completion of Codegrinder's separate fixture roadmap.

## Constraints and ownership

1. **Never globally prune on a shared Podman store.** `podman system prune`, `podman system prune -a --volumes`, `podman image prune -a` and unscoped `podman builder prune` are prohibited by the normal Darkula test/maintenance workflow. The absence of an active container does **not** establish that an image/volume/cache item belongs exclusively to Darkula.
2. **Scope deletion to provably owned resources.** For containers, volumes and networks, require exact expected Darkula resource names/labels, and inspect live identity/ownership immediately before mutation; another project's labels, similarly named resource, or unknown/failed inspection means **no delete**. A label alone is not permission to delete a resource that is currently active or leased by another test session.
3. **Protect shared service and pinned images.** Retain approved pinned Postgres, Redpanda, observability, crawler/Fake World and HTTPS/Tor runtime images while actively referenced or explicitly pinned by the project. Image deletion requires verified Darkula-specific build ownership, no live references from **any** container, and an exact selected image ID/digest. Generic external images pulled from registries are not automatically Darkula-exclusive and are not deleted merely because Darkula uses them.
4. **Disk safety is a host policy, never a license to cross ownership boundaries.** If the host is low on space and no safely attributable disposable resource can be reclaimed, stop provisioning with a bounded, actionable `INSUFFICIENT_SAFE_CAPACITY` diagnostic. Do not delete unknown resources or lower budgets.
5. **Never modify Codegrinder's Podman resources.** Darkula may read total host storage usage as diagnostics, but cannot claim all consumed bytes are Darkula bytes. Only Darkula-owned, verifiable resources are eligible for mutation.

## DPOD-A — teardown and orphan recovery

### Problem established in the current code

- `build.sh --intg` registers a shell `EXIT` trap before provisioning and invokes four resource-specific `clean` scripts, but currently uses `|| true` and redirects output, so a failed cleanup can produce a successful overall command.
- The scripts remove exact owned service containers/network and `darkula-postgres-data` volume; ephemeral crawler cleanup is bounded and owner-verified. A crawler integration assertion detects `darkula-crawler-*` containers, but does not prove that **all** namespaces/resources were reclaimed.
- A process killed before the trap, an ambiguous ownership error, an attached network, or interrupted removal can leave residual resources. These cannot safely be treated as absent.

### Required lifecycle contract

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

Inventory `podman system df --verbose` (or equivalent supported read-only Podman inspection), the actual rootless graphroot, host-filesystem free space, exact image IDs/repo tags, ownership labels, container references and any reliably exposed build cache. Explain shared layers and non-additive reclaim estimates. Report **unknown attribution** explicitly; a global reclaimed-bytes estimate is not proof of Darkula ownership.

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

# Codegrinder — Darkula v0.2 Phase 2

## Purpose and historical boundary

Codegrinder is Darkula's **external development orchestrator**; it is not a Darkula runtime component, and it does not introduce user accounts, tenants or new network authority.

The [Phase 1 roadmap](ROADMAP_V02_PHASE_1.md) records trusted, completed PRs 17–20. The active [Phase 2 roadmap](ROADMAP_V02_PHASE_2.md) contains **26 pending implementation PRs** from `DPOD-A` through `D27-D`. No historical state or historical PR branch is imported or reconciled. The cross-phase architecture and acceptance decisions formerly embedded in `ROADMAP_V02.md` remain in [V02_ARCHITECTURE_DECISIONS.md](V02_ARCHITECTURE_DECISIONS.md).

The initial Codegrinder bootstrap PR is implemented and merged **outside** the Codegrinder runner. Only then should the runner select DPOD-A.

## Podman storage-safety prerequisite (projected)

[DPOD-A/B architecture](architecture/phase2/PODMAN_RESOURCE_MANAGEMENT.md) requires reliable test teardown, verified stale-run cleanup, image retention and safe reclaim, free-space budget refusal and independent host-only proof before D21-A. It does **not** depend on Codegrinder's unfinished fixture roadmap. Existing test cleanup is not yet sufficient to guarantee that repeated builds will not exhaust disk space.

## Architectural design and documentation lifecycle

[Phase 2 projected architecture](architecture/phase2/README.md) is the **approved future implementation contract**, never a claim of delivered classes or runtime support. The canonical `docs/ARCHITECTURE.md`, `docs/DOMAIN_MODEL.md`, `docs/SECURITY.md`, `docs/CONFIGURATION.md`, `docs/FAKE_WORLD.md` and other existing docs remain the current implementation reference. The final `D27-D` PR verifies implementation against evidence and merges only delivered behavior into those canonical docs; any superseded projected design is archived or clearly labeled historical.

The 26 PRs begin with DPOD-A/B (safe Podman teardown, stale-run recovery and bounded storage reclamation), then include DOP-A/B (durable operator-action inbox, CLI and notification events), DPM-A/B (qualified-candidate promotion and separate activation), Tor D21-A/B/C, source discovery D22-A/B/C, MonitoringProfile D24/D25-A/B/C and D23, authenticated collection D26-A through D26-E, and offline release qualification D27-A through D27-D. Codegrinder does not reconcile historical PRs 17–20.

## Effective configuration

`grind.toml` is version-controlled and points explicitly to **`docs/ROADMAP_V02_PHASE_2.md`** and **`docs/DETAILED_PR_PLAN_AUTHORING_GUIDE.md`**. The explicit `[plan.guide]` overrides the generic guide seeded under `.codegrinder/prompts/`. That generic file is retained as the normal Codegrinder init seed and reference, but **is not the effective guide** with this TOML configuration.

`.codegrinder/prompts/` contains version-controlled Codegrinder plan/replan/review/blocker templates, with default-first prompt lookup. `.codegrinder/` is not a runtime state directory and must never be globally ignored. Execution state, logs, worktrees, plans and attempt traces remain external to the repository under Codegrinder's XDG-backed state root. No provider credentials or local runtime state belong in version control.

The selected coding step is Pi with DeepSeek; Codex is used for read-only planning/review and inherited blocker handling. No Codex coding override is configured. Exact model identifiers and provider authentication require preflight on the operator's installed CLIs; Codegrinder does not silently substitute an unavailable model.

## Workflow ownership

- **PLAN/REPLAN:** generate the detailed plan in the structured `plan_markdown` output; do not modify files or execute host-only checks.
- **CODE:** implement the validated plan and decision matrix within allowed paths, run available local checks and report real evidence.
- **VERIFY:** independently run ordered roadmap checks, including `host-only:` checks on the approved host.
- **REVIEW/BLOCKER:** independent read-only examination; report findings, correction plan or precise operator-required blocker without altering files.
- **Codegrinder orchestrator:** worktrees, Git changes, commits, PR creation, CI reconciliation, merge, historical workflow state and recovery.

An agent may not edit the Phase 2 roadmap within its ordinary PR, guess a new trust boundary, invent a network service or bypass a mandatory check.

## Preflight and operation

Run from the root of a clean Darkula checkout after merging the bootstrap PR:

```bash
grind explain -c config -d
grind explain -c roadmap -d
grind explain -c prompts -d
```

Confirm the active roadmap has 26 pending entries and `DPOD-A` is the next PR, the effective guide is Darkula's guide and the exact CI check names match the GitHub workflow. Confirm GitHub, Pi and Codex authentication, exact model support, and rootless Podman for independent verification. If these checks fail, correct the configuration/environment; do not start work.

```bash
grind run
```

Codegrinder processes the next unfinished PR, keeps durable recovery state and advances only after independently verified checks and a GitHub-confirmed merge. Configured auto-merge remains subject to repository protection and CI requirements.

## Mandatory verification and checks

Every Phase 2 PR declares the following minimum checks (DPOD-A/B add exact rootless-Podman qualification scripts; D27-C/D27-D also repeat them and add adversarial/full-offline qualification scripts):

```text
./build.sh --qa
host-only: ./build.sh --sec
host-only: ./build.sh --intg
git diff --check
```

DPOD-A adds **two independent** checks: `host-only: bash scripts/qualify-v02-podman-teardown.sh` and `host-only: bash scripts/qualify-v02-objectstore-teardown.sh`; DPOD-B adds `host-only: bash scripts/qualify-v02-podman-storage.sh`. These are **future implementation deliverables**, not scripts present on the bootstrap branch; Codegrinder VERIFY must execute each on its final candidate with valid sanitized `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` evidence. D27-C/D27-D repeat **all three** mandatory regression checks. The ObjectStore check proves deletion of only run-owned filesystem test artifacts; test isolation must not depend on pytest's default temporary-directory retention and must never use the development/production local ObjectStore, nor delete S3/R2 objects. Shared-store global pruning is prohibited.

The coding agent executes unmarked checks; the trusted independent VERIFY stage owns host-only gates. The `--intg` script provisions Darkula-owned PostgreSQL, Redpanda and Podman Fake World resources, and must preserve failed check exit status and cleanup. The three required hosted check names are exactly `Quality gates`, `Security gates`, and `Integration gates (Podman PostgreSQL + Redpanda)`.

New or repaired qualification scripts must follow the installed Codegrinder `CODEGRINDER_CHECK_ARTIFACT_DIR` and `result.json` evidence-retention contract when applicable. No unit-only substitution counts as actual host-only integration evidence. Standard verification/CI must issue **zero** public HTTPS, Tor or authenticated live-source requests.

## Release readiness

The Codegrinder D27-C/D27-D host-only scripts are planned deliverables, not scripts currently present on `main`. Only independent VERIFY runs them on the approved host, with sanitized `CODEGRINDER_CHECK_ARTIFACT_DIR/result.json` evidence. Full functional offline release uses Fake World as the external data boundary and the actual Darkula application/Podman/PostgreSQL/Redpanda logic; real Tor circuits are not inferred from a fake SOCKS fixture.


PR 20's historical implementation is accepted, while its operator-approved **L20-01 through L20-05** live HTTPS smoke tests remain unrun. Live Tor onion acceptance is likewise operator-approved and separate. Phase 2 D27-D must distinguish actual executed live acceptance evidence from offline CI; missing approval must be recorded as NOT_RUN rather than a pass. This separation must not re-open historical PRs or silently relax network policy.

## Roadmap status and amendments

Codegrinder supports `completed` (normalized to DONE), but not `delivered`, in the dedicated `### Status` field. The Phase 1 file uses human-readable `completed` and is **not** Codegrinder-parsed. The Phase 2 status fields start at `pending`. After accepted completion and actual GitHub merge, operator-controlled status annotations may be updated.

The Codegrinder execution definition is pinned. Future decomposition, check additions or scope changes need a reviewed roadmap amendment at a safe checkpoint. Never modify a pending roadmap PR's definition during its Codegrinder coding cycle to bypass checks.

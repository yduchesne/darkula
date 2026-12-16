# Tor transport architecture — projected Phase 2

**DESIGN ONLY.** No current Darkula Tor deployment is implied by this document.

## Dependency: approved Podman host resource safety

D21-A cannot start until DPOD-A/B have been merged and their host-only rootless Podman checks have passed. Safe shared Tor provisioning requires no ignored cleanup failures, verified run ownership and sufficient disk capacity, as specified in [projected Podman resource management](PODMAN_RESOURCE_MANAGEMENT.md). This requirement is independent of the unfinished Codegrinder fixture roadmap.

## Deployment decision: shared Tor, isolated crawl execution

One operator-managed, **persistent shared Tor service** runs as a Darkula-owned restricted service. Its Tor data directory/guard state persist across crawling runs and service restarts, with no unrelated sensitive host mounts. Operators provision a labeled, dedicated Tor egress network and configure a SOCKS endpoint reachable only from Darkula's restricted network topology. No SOCKS listener is published on the host, and the crawler has no Tor network membership.

Every authorized crawl provisions:
1. A fresh internal-only per-execution network.
2. A fresh, Darkula-owned gateway joining the internal crawler network and a tightly restricted Tor-service-access network. It has **no route to clearnet** except the specifically controlled Tor SOCKS service; do not attach it to public Internet egress.
3. A fresh crawler attached **only** to its internal network, with disabled ambient DNS/proxy inheritance and no host port.
4. A per-execution unique SOCKS username/password identity with Tor configured for `IsolateSOCKSAuth`. Different crawls must not share a SOCKS authentication identity. This isolates Tor stream-to-circuit reuse by SOCKS credentials; it does **not** promise independent Tor processes, complete anonymity or automatic new guards.

The Tor service alone may establish relay connections to the public Internet; its traffic is constrained by Tor's configured network path. The gateway must establish only an authorized SOCKS connection to that service, never direct destination TCP. No direct-IP fallback, clearnet HTTP(S) fallback, DNS resolution of `.onion` by the host/browser/gateway, `--network=host`, broad proxy use or external parent proxy.

## Trust and URL authorization

D21-A owns a strict, separately enabled and operator-authorized v3 `.onion` destination grant, including exact hostname, scheme, port, path prefix and nonnegotiable time/page/request budgets. Validate origin/path and the complete redirected/subresource request graph both in the trusted controller and at the browser/network enforcement boundary. A recorded onion locator is an untrusted observation, not an implicit crawl grant. Unsupported .onion forms, cross-origin redirects, self-declared mirrors, loopback, private or metadata targets are not eligible. No web page, registry entry, LLM or browser can expand the grant.

The gateway's acceptable SOCKS destination and connection limits are fixed by a trusted per-execution authorization, not supplied by the crawled page. Fail closed if Tor readiness or SOCKS authentication isolation cannot be verified. The service's persistent circuit state is not accessible to crawler/gateway containers.

## Lifecycle and failure

- Service startup/shutdown and persistent Tor state are separate from individual crawl cleanup; per-crawl failure must not destroy the shared Tor service.
- Per-crawl cleanup is crawler -> gateway -> temporary network, with exact-name/ownership verification, bounded retry and no deletion of foreign containers/networks. If one container may remain, preserve its internal network and report unsuccessful cleanup.
- Startup timeout, unready Tor, circuit failure, SOCKS rejection, DNS escape attempt, unauthorized redirect, exhaustion and cancellation have bounded terminal outcomes. No silent mode downgrade or broadened destination selection.
- No Tor live traffic is part of default QA, security checks or CI.

## Offline qualification

Use the existing **Fake World** as the synthetic source ecosystem and a deterministic test-only SOCKS/onion-facing fixture standing in for the *external Tor relay/network boundary*. Exercise the real crawler, Chromium, gateway, Podman network topology, request routing, expiry/cancellation and negative egress controls. A fake SOCKS response alone does not establish functional Tor circuits or live onion reachability. Live smoke requires a separately approved real onion fixture/target and evidence of actual Tor routing; it is recorded independently from offline acceptance.

## PR boundaries

- D21-A: immutable destination authorization, onion URL validation and compatibility contracts.
- D21-B: shared Tor service and gateway network isolation/readiness/failure and resource ownership.
- D21-C: browser/runtime SOCKS routing, per-crawl circuit identity, enforcement and offline real-Podman integration.

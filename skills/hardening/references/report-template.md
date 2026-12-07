# Hardening Assessment — <project>

## Scope and provenance

| Field | Value |
|---|---|
| Upstream | `<url>` |
| Branch / commit | `<branch>` / `<sha>` |
| Licence | `<licence>` |
| Local path | `<path>` |
| Mode | assess / assess+harden |
| Date | `<date>` |

## Executive verdict

- **Decision:** ready to harden / requires owner decision / blocked
- **Primary blockers:**
- **Expected effort:**
- **Main risks:**

## Summary

Short statement of what the project does, what it sends over the network, what
updates automatically, and what is already local-first.

## Findings

| ID | Category | Evidence | Confidence | Severity | Impact | Recommendation |
|---|---|---|---|---|---|---|
| H-01 | update | `path:line` | observed / inferred | high |  |  |
| H-02 | telemetry | `path:line` | observed / inferred | high |  |  |
| H-03 | tracking | `path:line` | observed / inferred | medium |  |  |
| H-04 | build pinning | `path:line` | observed / inferred | medium |  |  |
| H-05 | offline | `path:line` | observed / inferred | low |  |  |

Severity: blocker / high / medium / low / info.

## Network and lifecycle map

| Endpoint / mechanism | Trigger | Purpose | Required? | Disable/remove path |
|---|---|---|---|---|
| `<url>` | startup / timer / user action / build | update / telemetry / other | yes/no | `path:line` |

## Update policy

- Startup check:
- Background check:
- Download/install/restart:
- Remote manifest:
- Manual update remains?
- Proposed policy:

## Telemetry and tracking policy

- Analytics:
- Crash/error reporting:
- Metrics/OTLP:
- Heartbeats/activation/device identity:
- Persistent identifiers:
- Proposed policy:

## Dependency and toolchain pinning

| Item | Current | Required change |
|---|---|---|
| Lockfile |  |  |
| Toolchain |  |  |
| Vendored deps |  |  |
| Build-time fetches |  |  |
| CI pinning |  |  |

## Offline readiness

- Build:
- Runtime:
- Degraded modes:
- Required local assets/manifests:
- Remaining network dependencies:

## Hardening plan

### P0 — blockers

1. `<file/subsystem>`: `<exact change>`

### P1 — required policy

1. `<file/subsystem>`: `<exact change>`

### P2 — follow-up

1. `<file/subsystem>`: `<exact change>`

## Verification plan

- Build command:
- Targeted tests:
- Offline build/run:
- Static removal check:
- Runtime network check:
- Update-path check:
- Publication check (only if requested):

## Residual risks and open decisions

- 
- 

## Artefacts

- Assessment: `<path>`
- Hardening policy: `<path>`
- Fork provenance: `<path>`
- Commit(s): `<sha>`
- Remote: `<url>` / `<visibility>` (only if authorised)

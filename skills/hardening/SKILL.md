---
name: hardening
description: Clone and assess, or assess and harden, a third-party project for local-first operation with no tracking, no telemetry, no automatic updates, offline-friendly builds, and pinned dependencies.
---

# Local-First Hardening

Use this skill when a project must be cloned, studied and made suitable for
local-first use: no tracking, no telemetry, no automatic update, no background
phone-home, and reproducible/pinned builds.

The skill has two explicit modes. They differ in **authority**, not just output.

## Modes

### Mode A — Assess

**Default when the request is ambiguous.**

- Clone the upstream project at a recorded commit.
- Perform a read-only assessment.
- Produce a comprehensive report with findings, evidence and recommendations.
- Do not modify source, dependencies, build scripts or remotes.
- Do not install packages, run post-install scripts or execute untrusted
  binaries merely to satisfy curiosity.
- Do not push. A report may be committed locally only if the owner asks.

Use this mode for "analyse", "assess", "audit", "review", "what would it take",
or "clone and report".

### Mode B — Assess and Harden

Use only when the owner explicitly asks to **harden**, **remove**, **disable**,
**apply**, **make offline-first**, or otherwise change the project.

- Complete the Mode A assessment first.
- Implement the hardening in the same clone or worktree.
- Add the assessment, hardening notes and provenance documentation.
- Build and verify the result.
- Commit the source changes.
- Push or publish only when the owner explicitly asks for that remote and
  visibility.

Mode B does not stop after the assessment or the plan. It continues through
implementation, verification and the requested publication step.

## Authority and safety

- Cloning is not permission to execute the project. Assessment is static first.
- Do not run installers, build scripts, `postinstall`, test hooks or release
  binaries from untrusted code in the assessment pass. If a dynamic check is
  essential, ask for an isolated environment and explain why.
- Never run a hardening build against a production data directory or a shared
  service. Use a disposable worktree, container or isolated prefix.
- Do not overwrite an existing checkout. If one exists, confirm its remote and
  commit; use a new clone or worktree rather than mixing histories.
- Do not use `/tmp`, `/var/tmp` or a global cache as the durable home for the
  clone or report. Use a project-local path and record it.
- No secrets in prompts, reports, commits or logs. Do not print tokens.
- Preserve upstream licence, notices and attribution. A modified fork must say
  so.
- Push only to the remote and visibility the owner names. Never push to a
  third-party upstream or an unapproved origin.

## 1. Acquire and record provenance

1. Resolve the exact repository URL and requested branch/tag.
2. Record the remote HEAD and the commit that will be assessed.
3. Clone normally (not a shallow partial clone unless the owner asks) into a
   project-local path such as `<workspace>/<project>-hardened`.
4. Record:
   - upstream URL and branch;
   - base commit SHA;
   - licence;
   - submodules and whether they are vendored;
   - local path;
   - whether this is an existing clone or a new one.
5. Keep the upstream history. Do not squash or rewrite upstream commits.
6. If a new remote will eventually be used, set the upstream remote distinctly
   from `origin`; do not change remotes in assessment mode.

## 2. Assessment

Work from source, manifests, lockfiles, CI/release configuration, build scripts
and documented behaviour. Every material claim needs `file:line` evidence, or an
explicit `[INFERENCE]` label.

### A. Update and release paths

Find and map:

- startup update checks and periodic update checks;
- self-update, download, install, delta-update and restart paths;
- release-manifest and version-channel fetches;
- signature/checksum verification and update telemetry;
- package-manager update assumptions;
- remote feature flags or configuration that can trigger downloads.

### B. Tracking and telemetry

Find and map:

- analytics, usage metrics, product analytics and event SDKs;
- crash reporting, error reporting, OTLP/OpenTelemetry, Sentry-style services;
- heartbeat, presence, licence-validation, activation or device-identity pings;
- remote logging and diagnostics;
- persistent identifiers and locally stored tracking state;
- consent/defaults, including "opt-out after first run" behaviour.

Do not treat a disabled setting as removed. Record both the default and the code
path that can re-enable it.

### C. Network inventory

For every outbound path, record:

- protocol and endpoint/domain;
- when it is triggered (startup, background timer, user action, build, test);
- whether it is required for core functionality or for update/telemetry only;
- authentication and identifiers sent;
- failure/offline behaviour;
- source location and any configuration override.

Also inspect build-time downloads, package-manager hooks, remote assets, remote
manifests and dynamic plugin loading.

### D. Offline and local-first behaviour

- Can the project build with network access disabled after dependencies are
  provisioned?
- Can it run without network access? Which features degrade, and do they fail
  safely?
- Are local data, assets, schemas and manifests bundled or fetched?
- Are there startup blockers when the remote is unavailable?
- Are there hardcoded CDNs, telemetry endpoints or “phone home” retries?

### E. Dependency and toolchain pinning

- `Cargo.lock`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`,
  `poetry.lock`, `requirements.txt` with hashes, `go.sum`, vendored trees;
- exact toolchain files (`rust-toolchain.toml`, `.nvmrc`, `.python-version`);
- Git/path dependencies, floating ranges, `latest`, unversioned installers;
- build scripts and package hooks that fetch or execute code;
- vendored patches and their upstream provenance;
- generated lockfile drift and CI checks.

### F. Licensing and provenance

- Project licence and third-party notices;
- whether a fork may be published under the intended terms;
- required NOTICE/attribution changes;
- licence/telemetry interactions (for example, activation services).

## 3. Assessment report

Write the report to a project-local path. Default:

```text
docs/hardening/ASSESSMENT.md
```

If the project has no `docs/`, use `HARDENING-ASSESSMENT.md` at the repo root.
Never leave the report in a temp directory.

Use [`references/report-template.md`](references/report-template.md). At
minimum it must contain:

1. **Scope and provenance** — URL, branch, commit, licence, clone path, mode.
2. **Executive verdict** — safe to harden, blockers, likely effort, key risks.
3. **Findings table** — ID, category, `file:line`, observed/inferred, severity,
   impact, recommended change.
4. **Update/telemetry/network map** — what runs when, and what can be removed.
5. **Dependency/toolchain pinning** — gaps and exact fixes.
6. **Offline readiness** — build, runtime, degraded modes.
7. **Hardening plan** — prioritised, file-level, testable; no vague “remove
   telemetry”.
8. **Verification plan** — build, tests, offline run, static and runtime checks.
9. **Open questions and residual risks** — including anything that requires
   owner policy or a decision about manual update support.

Use these severities:

| Severity | Meaning |
|---|---|
| **Blocker** | Hardening or redistribution cannot proceed without a decision or major rewrite. |
| **High** | Automatic update, telemetry or tracking path is active by default; material privacy or control impact. |
| **Medium** | Optional path, build-time fetch, weak pinning, or offline degradation. |
| **Low** | Minor metadata, documentation or redundant endpoint. |
| **Info** | Useful context; no action required. |

## 4. Hardening implementation (Mode B only)

Implement the smallest coherent patch series that achieves the policy. Prefer
removal or a compile-time exclusion over a runtime setting that still ships the
endpoint.

### Required outcomes

- **No tracking/telemetry:** no analytics, crash reporting, metrics, presence,
  heartbeat, activation or usage upload by default. Remove the code path where
  practical; if something must remain for explicit diagnostics, make it opt-in,
  clearly documented, and inactive by default.
- **No automatic update:** remove or hard-disable startup and background update
  checks, download/install/restart paths and remote update manifests. A manual,
  user-invoked update may remain only if the owner wants it; it must be
  documented and must not run automatically.
- **Local-first:** no required network for normal local operation. Bundle
  required manifests/assets; fail gracefully when offline; no background
  retries to a remote service.
- **Pinned builds:** commit the lockfile; pin the toolchain and vendored
  components; avoid floating versions and build-time fetches. Document any
  dependency substitution.
- **Reproducible evidence:** keep the upstream commit, the patch series and the
  build/test commands. Add `VENDOR.md` for a maintained fork and
  `docs/hardening/HARDENING.md` for the final policy and limitations.
- **Licence compliance:** preserve licence files, notices and attribution;
  record modifications.

### Implementation discipline

- Keep changes scoped to the hardening objective. Do not refactor unrelated
  code or redesign the product.
- Follow existing project patterns; do not add a second configuration system.
- Do not remove a feature that the owner still needs just to satisfy a
  “no network” rule; record the tradeoff and choose the safe default.
- Do not claim a setting is removed if it remains reachable through a hidden
  env var, feature flag or fallback.
- Do not add a network-blocking shim as the only fix if the underlying endpoint
  can still be invoked. Remove the path or obtain an explicit exception.
- Commit logically separated changes with clear messages. Do not rewrite
  upstream history.

## 5. Verification

Run the project's own build and targeted tests with the pinned toolchain. Then
verify the policy directly:

- static search for removed/disabled endpoints, update URLs and telemetry SDKs;
- build with network disabled after dependency provisioning, where the platform
  supports it;
- run the binary/app with network disabled and exercise the local core path;
- inspect for background timers, retry loops and startup blocking;
- verify package/toolchain pins and lockfile cleanliness;
- confirm no secrets or private identifiers were introduced;
- check the final diff and licence/notice changes.

A timeout or a missing test is not a pass. State exactly what was run, what
passed, and what remains unverified. Use
[`references/assessment-checklist.md`](references/assessment-checklist.md)
during both modes.

## 6. Commit, remote and publication

- Assessment only: commit the report as a documentation change only if asked;
  do not push.
- Hardening: commit the source and documentation in the target repository.
- Publishing a fork or remote requires explicit owner approval for the target
  URL and visibility. Set the new remote distinctly; never push to upstream.
- If a public remote is requested, verify:
  - repository visibility;
  - default branch;
  - pushed HEAD equals the local final commit;
  - no secrets or private data in the pushed tree.

## Stop conditions

- **Mode A:** stop after the report and its evidence. Do not mutate source.
- **Mode B:** stop only after implementation, verification, commit and any
  explicitly requested push. Do not stop at the assessment or plan.
- A real external blocker is valid: preserve the completed work, record the
  exact blocker, and do not fake a pass or a push.

## References

- [`references/assessment-checklist.md`](references/assessment-checklist.md) —
  the concrete audit checklist.
- [`references/report-template.md`](references/report-template.md) — the
  report structure and required fields.

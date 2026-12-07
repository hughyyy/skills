# Assessment Checklist

Use in both modes. In Mode A, mark findings only; do not change code.

## Provenance

- [ ] Exact repository URL, branch and commit recorded.
- [ ] Licence and third-party notices identified.
- [ ] Clone path and mode recorded.
- [ ] Submodules/vendored components identified and pinned.
- [ ] Existing checkout/remote state preserved; no overwrite.

## Update paths

- [ ] Startup update check found or excluded.
- [ ] Background/periodic update check found or excluded.
- [ ] Self-update/download/install/restart path found.
- [ ] Release channel/manifest URL found.
- [ ] Signature/checksum verification understood.
- [ ] Package-manager update assumptions recorded.
- [ ] Remote feature flags/config that can trigger updates found.

## Tracking and telemetry

- [ ] Analytics SDKs and event calls found.
- [ ] Crash/error reporting and OTLP/OpenTelemetry export found.
- [ ] Usage/metrics/heartbeat/presence calls found.
- [ ] Licence activation/device identity/phone-home calls found.
- [ ] Persistent identifiers and local tracking state found.
- [ ] Default consent/opt-out behaviour recorded.
- [ ] Hidden re-enable path via env/config/feature flag checked.

## Network inventory

For every outbound dependency:

- [ ] Protocol, endpoint and trigger recorded.
- [ ] Source location recorded with `file:line`.
- [ ] Required vs optional for core function classified.
- [ ] Identifiers/payload recorded.
- [ ] Offline/failure behaviour recorded.
- [ ] Build-time downloads and post-install hooks checked.
- [ ] Remote assets, manifests, plugins and dynamic config checked.

## Offline-first

- [ ] Build works with dependencies provisioned and network disabled, or the
  blocker is documented.
- [ ] Runtime core path works offline.
- [ ] Remote startup blockers identified.
- [ ] Local assets/schemas/manifests are bundled or cached.
- [ ] Retry/background timers do not create hidden network traffic.
- [ ] Degraded behaviour is honest and safe.

## Dependency and toolchain pinning

- [ ] Lockfile exists and is committed.
- [ ] Toolchain is pinned.
- [ ] Vendored dependencies and patches have provenance.
- [ ] Floating versions, `latest`, unversioned installers and Git deps listed.
- [ ] Build scripts/post-install hooks do not fetch unpinned code.
- [ ] CI verifies lockfile and toolchain.
- [ ] Reproducibility gap documented.

## Licensing and publication

- [ ] Licence permits the intended fork/publication.
- [ ] NOTICE/attribution requirements recorded.
- [ ] Modified-fork statement planned.
- [ ] No third-party secrets or private data in the tree.
- [ ] Remote URL and visibility are explicitly authorised before publication.

## Report quality

- [ ] Every material finding has `file:line` evidence or an explicit inference.
- [ ] Severity and confidence are stated.
- [ ] Recommendations name exact files or subsystems.
- [ ] Verification plan is observable, not “run tests”.
- [ ] Residual risks and open owner decisions are explicit.

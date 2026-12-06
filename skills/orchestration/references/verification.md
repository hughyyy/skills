# Verification

A worker's report is a claim. Verification is the evidence that the claim is
true. Match the evidence to the kind of change; do not substitute a build for a
runtime check.

## Evidence by change type

| Change | Minimum evidence |
|---|---|
| Code behavior | Run the specific test or exercise the changed path; observe the result. |
| CLI / TUI | Launch the real program; exercise the interaction; check output and exit state. |
| Web UI | Open the actual surface; perform the action; capture the visual or DOM result. |
| Data / migration | Apply to a representative database; verify counts, constraints and rollback. |
| Documentation | Check the rendered links, commands and paths; ensure no stale or private data. |
| Infrastructure / deploy | Inspect the real target; check health, routes and logs; do not infer from config alone. |
| Package / fork | Build with the pinned toolchain; check the artifact version; verify the remote and pushed SHA. |

Unit tests alone are insufficient when the changed surface has a runtime. Run
the thing.

## Worker-claim checks

Before accepting a completed job:

1. Read the worker's report and the exact changed path.
2. Check the branch, status and diff. Confirm no unrelated files were changed.
3. Re-run the named verification or independently exercise the scenario.
4. Confirm artifacts exist at the promised path and are not empty or fake.
5. Confirm ownership boundaries: no unexpected push, deploy, deletion or secret
   exposure.
6. For a fork or public artifact, verify visibility and the remote HEAD.

## Failure handling

- A timeout is not proof of failure; inspect the live state.
- A non-zero exit is not automatically a product failure; read the error.
- If a check cannot run, say why and what remains unverified. Do not claim a pass
  you did not observe.
- If a worker claims completion and the changed path is absent, treat the job as
  incomplete even if the transcript says otherwise.
- If a regression is plausible, add a focused regression check or document the
  gap. Do not pin incidental implementation details just to make a test pass.

## Final report

State:

- what was changed;
- what command or scenario was actually run;
- the observed result;
- what was not verified;
- residual risk or follow-up.

Short, specific and reproducible is better than a broad claim.

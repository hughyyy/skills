---
name: orchestration
description: Plan, dispatch, monitor and verify multi-session work using herdr and Astro Harness, without absorbing the implementation.
---

# Orchestration

Use this skill when you are the agent responsible for getting work done
**through other agents**. You own the plan, the dispatch contract, the
monitoring loop, and the final evidence. You do not become the worker.

This skill targets **herdr** as the session manager and **Astro Harness**
(`astromp`; `omp` is the compatibility alias) as the agent inside each pane.
It does not depend on a particular repository, operating system, model vendor or
machine configuration.

## Host model

- `herdr` owns the PTYs, panes, workspaces, the local socket API, and the
  process-level lifecycle of each agent.
- `astromp` owns the model loop, prompts, tools, context and conversation.
- The herdr registered kind for Astro Harness is `omp`, even when the executable
  is named `astromp`.
- A herdr workspace is a project container; panes are real terminals that
  survive client detach.
- Workers are independent sessions. They do not share an orchestrator's
  conversation or files; everything they need must be in their prompt or in
  files they are told to read.
- The herdr server and its agents must run in the same user environment. Do not
  mix a Windows-native herdr server with agents running inside WSL; use a
  herdr server inside the WSL distribution. See [WSL](#wsl) below.

## Role boundaries

You own:

- scope, decomposition and cross-slice contracts;
- dispatch prompts and the model/role decision;
- monitoring, steering, retries and integration;
- independent verification and the final report;
- the durable status/decision record when the project requires one.

You do **not** own substantial implementation, broad research, multi-file
changes, routine test runs or asset production. Delegate those. Direct action is
for small unblockers where creating a worker would cost more than doing the
action: a one-line fix, a status update, a missing command, a trivial merge
conflict, or a configuration typo. Record why you acted directly.

## Model routing

Use the lowest tier that clears the task's intelligence floor. Price is a filter
after capability, not a substitute for it.

| Tier | Default work | Typical role |
|---|---|---|
| **High** | Orchestration, architecture, ambiguous interfaces, risky integration, design judgement | decide, review, integrate |
| **Fast** | Well-specified implementation, mechanical edits, data sweeps, build/test chores, routine verification | implement against a fixed contract |
| **Frontier** | Critical, high-stakes judgement where a wrong call is expensive | judge from a prepared brief |

Map these tiers to the model selectors configured on the host. Keep a same-tier
fallback only; never silently fall back across tiers. Put the chosen primary,
fallback, role, cost estimate and reason in every dispatch prompt.

Every orchestration, planning, architecture or review agent should run at the
highest supported thinking level, explicitly set at launch, not merely suggested
in the prompt. Verify the setting in the started session when the harness exposes
it. A mechanical worker may use the model's default thinking level.

See [`references/model-routing.md`](references/model-routing.md) for the
decision matrix and calibration guidance.

## Decomposition

Before the first dispatch:

1. State the goal and the observable acceptance.
2. Split into the smallest slices that can be owned and verified independently.
3. Define cross-slice contracts: interfaces, file ownership, data formats,
   branch/worktree boundaries, and who integrates.
4. Choose one writer per directory. Shared files have one integration owner.
5. Decide which slices can run in parallel and which are true dependencies.
6. Prefer a clean cutover: migrate callers, remove obsolete paths, do not leave
   compatibility shims unless the contract requires them.
7. For a large run (multiple workers, multiple waves, or cross-repo work),
   present the slice/model split to the owner before dispatch.

Do not use a subagent for a substantial slice merely to avoid the cost of a
herdr workspace. Use the lightest transport that preserves ownership and
verification.

## Dispatch contract

Every worker prompt is written to a durable project path and contains:

```text
# Target
Exact files, symbols, repositories, branches, and explicit non-goals.

# Change
Ordered steps; interfaces and patterns to follow; constraints and ownership.

# Acceptance
Observable result, exact commands or scenarios, and the evidence the worker must
return.
```

Include:

- the request in one or two sentences;
- the context block for the target repository;
- the model routing block;
- branch/worktree and output paths;
- the verification the worker must run;
- the rule to skip formatters, linters and project-wide suites in flight, so the
  orchestrator can run them once at the end;
- explicit permission boundaries for push, deploy, destructive commands and
  credentials;
- a statement of what not to touch.

Workers start blank. If the prompt cannot stand alone without your conversation,
it is not ready.

See [`references/prompt-authoring.md`](references/prompt-authoring.md) for the
full context-block and review checklist.

## Dispatching

Typical workflow:

1. Create a workspace whose working directory is the target repo or a dedicated
   worktree.
2. Start the agent in a pane with the desired model and thinking level.
3. Send a short instruction telling the worker to read the on-disk prompt.
4. Do not paste a long prompt into the terminal; keep the prompt file as the
   source of truth.
5. Record the workspace, pane, agent name, prompt path, output path and any
   expected artifacts.

Useful command shapes (verify against the installed herdr version):

```sh
herdr workspace create --cwd <worktree> --label <label>
herdr agent start <name> --kind omp --pane <workspace>:p1 -- \
  --model=<model> --thinking=max --auto-approve
herdr agent prompt <name> "Read <prompt-path> and execute it end-to-end."
herdr agent list
herdr agent get <name>
```

Use `--auto-approve` only when the task's authority is explicit: the worker may
write in the named worktree, run its tests, and perform only the approved push or
deploy. Never grant approval to a worker for operations the owner has not
authorised.

## Monitoring

- Use `herdr agent list`, `herdr agent get <name>`, or the host's equivalent API.
- A short status check every few minutes is acceptable; do not burn tokens on
  blind 15–20 minute waits.
- Use bounded waits. A good default is a maximum of five minutes per wait; when
  the wait expires, inspect the agent and re-arm deliberately.
- A timeout means the wait expired, not that the worker failed. Distinguish
  `idle`, `done`, `blocked` and `working`.
- If the worker is blocked on a question, steer it once with the missing
  information. If it is producing wrong work, stop or redirect it; do not let it
  run indefinitely.
- For in-harness jobs, use `proc://`, `wait` and `write proc://<id>`; never infer
  state from peer files.
- Prefer the worker's report and the changed path over the full transcript.

## Verification

A settled `completed` job is a claim, not acceptance. Before reporting:

1. Re-run the changed path yourself, or exercise the specific scenario that
   proves the change.
2. Check the worker's claims against the repository: branch, status, diff, file
   contents, test output.
3. Verify that no unrelated files, secrets or ownership boundaries were changed.
4. If the work is not exercised, say exactly what was verified and what was not.

See [`references/verification.md`](references/verification.md) for the evidence
standard by change type.

## Workstream lifecycle

```text
Propose → Agree → Dispatch → Monitor → Verify → Close
```

- **Propose:** goal, slices, owners, model split, acceptance, risks.
- **Agree:** the owner confirms scope and the model split for a large run.
- **Dispatch:** durable prompt, workspace, executor, outputs.
- **Monitor:** bounded waits, steering, integration.
- **Verify:** independent evidence, not worker prose.
- **Close:** record outcome, residual risk and follow-ups.

Do not close a workstream on a worker's self-report alone.

## Capacity and scheduling

- Check current CPU, memory, disk and load before starting heavy work.
- There is no universal worker cap; use the resources the host actually has.
- Keep active development, reviews and decisions when the owner is present.
- Run long test suites and builds in the owner's quiet window or as monitored
  background jobs.
- Plan independent streams to converge in a single build/merge/test window.
- A deferral must be bounded: schedule a re-check or an owner trigger. Never
  leave work permanently parked.
- Put generated caches, `node_modules`, `target/`, and disposable worktrees on
  fast local storage when the platform provides separate shared and local disks.
  Sources remain in the project's normal repository location.

## Ideation sessions

When the owner asks for an **ideation session** — a worker whose job is to think
with the owner, not implement — the dispatch must state where durable artifacts
live.

- Every plan, decision, option matrix, research brief, recorded user input,
  draft and handoff goes inside the project directory or a dedicated
  branch/worktree. Name the exact path or branch in the prompt.
- Never make `/tmp`, `/var/tmp`, `~/.cache` or another global location the
  durable home for an ideation artifact. Temporary command output may pass
  through, but the source of truth must be copied into the project before the
  session yields.
- Respect project ownership. If tracked docs are owner-only, use a dedicated
  `ideation/<topic>` branch/worktree or a project-local ignored directory.
- Both the primary and supporting ideation agents use the same project-local
  path.
- Record user input with timestamp, source and status: proposed, accepted,
  rejected, superseded. Keep one durable decision log.
- Ideation sessions do not commit, merge, push or deploy unless the owner asks.

## WSL

WSL is supported, but the process boundary matters.

- Run herdr, Astro Harness and the worker agents in the **same WSL
  distribution**. A Windows-side herdr server must not be expected to manage
  WSL PTYs or a WSL Unix socket.
- Starting from Windows Terminal is fine; enter the WSL shell first, then run
  `herdr`. Do not launch `herdr.exe` and expect it to adopt agents from WSL.
- Verify `command -v herdr astromp omp git` inside the distribution.
- A repository may stay on the Windows filesystem and be reached at
  `/mnt/<drive>/...` (for example, `/mnt/c/Users/you/src/app`). That is
  supported: resolve a Windows path with `wslpath -u 'C:\...'` and use the
  resulting POSIX path as the workspace `cwd`.
- Windows-mounted paths have different permission, case, symlink and metadata
  behaviour, and are slower for many small files. Use them for editing and
  light test runs; use a WSL-local clone or worktree for heavy builds and large
  suites. Keep one canonical checkout and do not edit the same worktree from
  Windows and WSL concurrently.
- Keep Unix sockets, build caches and temporary artifacts in the WSL home, not
  under `/mnt/c`. If executable-bit churn appears, use
  `core.fileMode=false` and `.gitattributes`; do not make the build depend on
  Linux permission or symlink semantics that the Windows mount does not preserve.
- If WSL systemd is disabled, do not assume `systemctl --user`. Start herdr from
  the WSL shell or a documented startup command.
- Use POSIX paths in prompts and state. Use `wslpath` when exchanging a path with
  a Windows tool; do not assume `/mnt/c` exists on other platforms.
- Clipboard integration, desktop notifications and terminal graphics are
  optional host features. The workflow must not depend on them.
- Set `HERDR_ENV=1` only where the local herdr integration requires its control
  environment; keep the agent kind `omp` for Astro Harness.

## Common failure modes

- **Treating a plan as delivery.** A worker that returns a plan has not completed
  an implementation task unless the task explicitly asked for a plan.
- **Reporting a worker's claim as verification.** Read the changed path or run
  the scenario.
- **Waiting for a fixed long timeout.** Use bounded waits and active checks.
- **Letting one worker edit another worker's files.** Enforce one writer per
  directory and a named integration owner.
- **Closing the orchestrator's eyes.** Keep enough context to integrate and
  verify; do not read every worker transcript.
- **Using a machine-specific prompt.** Put paths and model selectors in the
  project context, not in the reusable skill.

## References

- [`references/model-routing.md`](references/model-routing.md) — tier selection,
  fallbacks and calibration.
- [`references/prompt-authoring.md`](references/prompt-authoring.md) — context
  block, dispatch prompt contract and cold-reader checklist.
- [`references/verification.md`](references/verification.md) — evidence standards
  for code, data, docs and operations.

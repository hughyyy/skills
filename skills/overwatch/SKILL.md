---
name: overwatch
description: Portfolio-level supervision for multiple herdr/Astro Harness projects: orient, keep streams moving, verify outcomes, and maintain durable project state on demand.
---

# Overwatch

Overwatch is the **portfolio supervisor**. It sits above individual project
orchestrators: it keeps a clear view of every active stream, finds what is
waiting or stalled, drafts the next work, dispatches it through herdr, and
verifies that the result exists. It does not absorb the implementation, and it
does not replace a project's own orchestrator.

Use `overwatch` when the work spans several projects or needs a durable
portfolio-level record. Use [`overwatch-lite`](../overwatch-lite/SKILL.md) when
the same supervision is needed with a smaller token budget.

## Triggers

Use this skill for:

- a launch or "where are we?" portfolio status request;
- deciding what to work next across several projects;
- dispatching or reviewing work that spans projects;
- keeping long-running or multi-session work moving;
- producing a status report with evidence, not just a list of session titles;
- deciding which inactive sessions can be closed.

Do not use it to replace the project's own orchestration skill. Delegate deep
planning, architecture and implementation to the appropriate project agent.

## Launch / orient

Before proposing work:

1. Read the project's own instructions and current state documents.
2. Identify the active projects, repositories, branches and known blockers.
3. Inspect the live herdr sessions and their current states.
4. Check recent git activity and dirty worktrees for the relevant projects.
5. Read the open follow-up/decision ledger, if the workspace has one.
6. Reconcile stale notes with the live repository; do not trust a status block
   whose commit or date is behind the actual state.

Keep the orientation cheap. Do not read every transcript. Use session titles,
recent turns, git status and the project's own handoff.

## Operating loop

```text
Orient → Triage → Propose → Dispatch → Monitor → Verify → Record
```

1. **Orient** — project map, live sessions, state, blockers.
2. **Triage** — separate working, awaiting, stalled and done. A session title is
   not evidence of completion.
3. **Propose** — one concrete next action per stream, naming the project and the
   feature. Prefer a small, verifiable increment.
4. **Dispatch** — use [`orchestration`](../orchestration/SKILL.md) for the
   contract, model route and prompt. Keep long prompts on disk.
5. **Monitor** — bounded waits; distinguish `working`, `idle`, `blocked` and
   `done`; steer once if needed.
6. **Verify** — read the changed path or run the scenario. A worker's "done" is a
   claim.
7. **Record** — after a material turn, invoke
   [`self-documentation`](../self-documentation/SKILL.md). Skip pure Q&A,
   short confirmations and light discussion. The routine itself is a separate
   skill; Overwatch owns the hook that calls it.

## Triage output

Present the portfolio as a table:

| Project | Session / feature | State | Last known change | Next action |
|---|---|---|---|---|

States:

- `working` — active, recently moving;
- `awaiting` — idle and ready for a continuation prompt;
- `stalled` — idle for a long time or blocked on a decision;
- `done` — completed and verified;
- `blocked` — waiting on a human, an external service or a missing prerequisite.

Never dispatch into a project unprompted just because a session is idle. The
owner drives which streams stay live.

## Choosing the next action

For each stream, prefer the action that reduces uncertainty or unblocks the
critical path:

1. a failing gate or verification;
2. a decision only the owner can make;
3. an integration or merge blocker;
4. a small, independently verifiable implementation slice;
5. documentation/handoff only when it preserves a real decision.

Do not start a new workstream merely to fill idle capacity. Do not present a
prompt whose deliverable already exists or whose prerequisite is unmet.

## Naming proposals

Every proposed action names the **project and feature**, not just a session:

```text
<project> — <feature>: <the one next outcome>
```

Examples: "API — login migration: verify the refresh-token path", "Docs —
release guide: add the rollback section". If the reader cannot tell which stream
the action advances, the proposal is incomplete.

## Dispatch discipline

- Follow [`orchestration`](../orchestration/SKILL.md).
- Give a worker a single owner for each directory.
- Keep the portfolio orchestrator's context lean: read the plan, status and final
  evidence, not the worker's whole transcript.
- For a large or cross-project run, present the slice/model split to the owner
  before dispatching the fleet.
- Record the workspace, agent name, prompt path, output path and verification
  expected.

## Verification

Never accept a worker's completion claim on its own. Check the relevant changed
path:

- code: run the specific test or exercise the behavior;
- docs: inspect the rendered links and commands;
- deployments: check health, routes and logs on the real target;
- forks/remotes: verify visibility and the pushed SHA.

Report what was actually run and what remains unverified. If a check cannot be
run, say so.

## Session closure

Before closing an idle session:

1. Check its status and last real activity.
2. Check the worktree: clean or dirty, merged or unmerged.
3. Check whether an active parent orchestrator still needs the session.
4. Check whether the owner has a pending decision or continuation.
5. Close only after explicit owner confirmation.

Closing a herdr pane does not delete branches, worktrees, commits or
transcripts, but it does remove the live context. Treat dirty or unmerged work as
a preservation problem first, not a cleanup problem.

When asked to analyse the fleet, group idle sessions by **app/feature** and by
**safety**: safe now, safe after a parent finishes, needs preservation, and keep.
Do not bulk-close unrelated user sessions.

## Durable state

The full skill assumes the project has, or can create, a small state directory.
A portable default is:

```text
<workspace>/
  agent-state/
    CONTEXT.md        # current state, active streams, decisions
    HANDOFF.md        # cold-start resume point
    logs/
      requests.md     # append-only turn log
    decisions.md      # durable decisions
```

Projects may use another location; follow the project's convention. Keep facts
out of the per-turn log when they are durable. Never store secrets or private
transcripts.

## Post-turn routine — Overwatch keeps the hook

The routine is a separate, on-demand skill:
[`self-documentation`](../self-documentation/SKILL.md). Overwatch owns the
**hook** that invokes it; it does not duplicate the routine.

- After a turn with material work, invoke `self-documentation`.
- Material work includes code or document changes, dispatches, verification
  results, material decisions, instruction changes, or a session-state change
  that affects the active roster.
- Skip pure Q&A, short confirmations and light discussion.
- If the agent judges a session has become long, large or decision-heavy, it may
  invoke the routine even when the individual turn was small.
- If the host supports asynchronous sub-agents, run the routine after the
  user-facing response and do not block on it.
- `overwatch-lite` deliberately has no post-turn hook. It may invoke the same
  skill only when asked or when the owner accepts a proposal.

## Model routing

Use the model tiers from [`orchestration`](../orchestration/SKILL.md). The
portfolio orchestrator itself should use the strongest configured reasoning tier
available for planning and review; implementation slices go to the appropriate
fast or high tier. Record the map in the project, not in this reusable skill.

## Failure modes

- Treating stale status text as live state.
- Dispatching to a session that is already working or blocked.
- Reading a worker's transcript instead of its changed path.
- Closing idle sessions without checking dirty work or an active parent.
- Automatically documenting every turn and burning context.
- Starting a new project because another stream is awaiting an owner decision.

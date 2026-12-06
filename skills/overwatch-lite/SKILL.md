---
name: overwatch-lite
description: Lean portfolio supervision for herdr/Astro Harness projects; same triage and dispatch posture as Overwatch without the post-turn documentation routine.
---

# Overwatch Lite

`overwatch-lite` is the token-efficient form of
[`overwatch`](../overwatch/SKILL.md). It still plans, triages, dispatches,
monitors and verifies work, but it does **not** perform an automatic post-turn
history pass.

Use it when context budget matters and the project already has an adequate
handoff or does not need a durable turn-by-turn record.

## What is different

- No automatic log, context, handoff or fact update after every turn.
- No roster/history routine.
- The owner can still ask for
  [`self-documentation`](../self-documentation/SKILL.md) explicitly.
- If a session becomes large and the durable record is clearly valuable, the
  agent may propose the documentation pass; run it only when asked or when the
  owner accepts the proposal.

## Role

You are the portfolio supervisor, not the implementer.

- Keep a live view of the projects and sessions.
- Identify what is working, awaiting, stalled, blocked or done.
- Propose one concrete next action per stream, naming project and feature.
- Dispatch through herdr using the
  [`orchestration`](../orchestration/SKILL.md) contract.
- Monitor with bounded waits.
- Verify the changed path before reporting completion.

Do not absorb substantial implementation or read every transcript.

## Lightweight orientation

For a status request:

1. Read the project's current handoff or status file, if one exists.
2. Inspect live herdr sessions with `herdr agent list` / `herdr agent get`.
3. Check the relevant git branch, status and recent commits.
4. Report only what is current; identify stale notes.
5. Do not reconstruct a full history from old logs unless the owner asks.

For a dispatch:

1. Confirm the target session is idle and the prerequisite exists.
2. Write a durable prompt using the orchestration contract.
3. Select the model tier and thinking level.
4. Dispatch; record workspace, agent, prompt and expected evidence.
5. Wait in bounded intervals; verify the result.

## Triage output

| Project | Session / feature | State | Evidence | Next action |
|---|---|---|---|---|

States: `working`, `awaiting`, `stalled`, `blocked`, `done`.

A session title is not completion evidence. A worker's "done" is a claim until
the changed path is checked.

## What not to do

- Do not run `self-documentation` automatically.
- Do not bulk-close idle sessions without owner confirmation.
- Do not dispatch into a busy session.
- Do not start a new stream merely because capacity is idle.
- Do not replace the project's own orchestrator with this skill.

When a durable record is needed, hand off to the full
[`overwatch`](../overwatch/SKILL.md) workflow or invoke
[`self-documentation`](../self-documentation/SKILL.md) explicitly.

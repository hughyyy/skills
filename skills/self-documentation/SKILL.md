---
name: self-documentation
description: On-demand post-turn documentation for an agent session; capture decisions, update durable state and handoff, and preserve evidence without making every turn pay the token cost.
---

# Self-Documentation

This is the **explicitly invoked** post-turn routine. It preserves what a future
agent needs after a long, large or decision-heavy session. It is deliberately
separate from the orchestration and Overwatch skills so that routine turns do not
pay the cost.

## Trigger

Run it when:

- the owner asks for a documentation pass;
- the agent judges that the session is long, large or decision-heavy enough that
  losing the context would be costly;
- a workstream or handoff is closing and the next agent would otherwise have to
  reconstruct the state from a transcript.

Do not run it automatically for pure Q&A, a short confirmation, a status lookup
or light discussion. If the agent proposes an unsolicited pass, state why in one
line and keep it to one pass; do not repeatedly negotiate the routine.

## Inputs

- the current session's recent turns and outcomes;
- the project's existing state directory, handoff, log, decision record and
  relevant facts;
- the actual repository state: branch, status, recent commits and changed paths;
- the evidence produced by any test, run, build or visual verification.

Do not reconstruct a transcript dump. Document the durable facts and the
evidence that can be checked later.

## Outputs

Use the project's existing convention. If it has none, propose a project-local
state directory such as:

```text
<project>/agent-state/
  CONTEXT.md        # current state, active streams, decisions
  HANDOFF.md        # cold-start resume point
  logs/
    requests.md     # append-only turn record
    archive/        # older entries, preserved in full
  decisions.md      # optional durable decision log
```

Never make `/tmp`, `/var/tmp`, `~/.cache` or another global location the durable
home for project state. Use the project directory or a dedicated branch/worktree.
Never write another instance's or another project's state.

## Procedure

1. **Read current state.** Read the existing log tail, context/status block and
   handoff. Reconcile them with git status and the live session state; do not
   trust a stale block.
2. **Append the turn entry.** Newest last:
   ```text
   ## YYYY-MM-DD HH:MM — <session or turn> — <one-line subject>
   - Request: <what was asked>
   - Actions: <concrete actions, ordered>
   - Decisions: <choice and reason>
   - Outcomes: <verified result and evidence>
   - Open threads: <what remains or is parked>
   ```
3. **Update the state block.** Last updated, active streams, blockers, in-flight
   work, last known commit or run state, and the next action.
4. **Update the handoff.** A cold reader must be able to resume exactly:
   in-flight items, waiting-on-user items, next priorities and residual risks.
5. **Write durable facts.** Only reusable knowledge: interfaces, invariants,
   environment-independent gotchas, model calibration, verified operational
   facts. One concern per file; date-stamp claims and include the evidence.
   Recurring per-turn trivia belongs in the log, not in facts.
6. **Archive if needed.** When the log grows beyond a comfortable recent window,
   move older entries in full to an archive file and leave a header pointing to
   it. Never delete the history.
7. **Commit only the state paths.** Use explicit paths, never `git add -A`.
   Do not stage another project's files or unrelated user changes.
8. **Publish only on request.** Push only if the owner has authorised the remote
   and the push. If shared instruction or skill files changed, ask before
   publishing them separately.

## Optional roster / handoff roll-up

If the project maintains a named roster or a set of active seats, update it after
the pass:

- list every defined seat in the project's required order;
- state working / inactive / blocked;
- when a continuation prompt is being recommended, give the current state, the
  prompt's scope and the deliverable;
- give the prompt path when a prompt is actually queued;
- do not invent a prompt or a seat that has no work.

The reusable skill does not hardcode any owner-specific names, models or paths;
those belong to the project's own configuration.

## Quality bar

- The log tells the story even if the conversation is lost.
- The handoff is sufficient to resume without reading the transcript.
- Facts are reusable and evidence-backed; trivia is not promoted to facts.
- The commit contains only the intended state paths.
- No fabricated dates, outcomes, test results or visibility claims.
- No secrets, private transcripts or personal data.

## Cost discipline

Documentation is value, not ritual. Use one pass, summarize rather than replay,
and prefer the project's existing template. On a tight budget, update the handoff
and decisions only; skip optional facts and archival.

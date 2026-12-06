# Model Routing

Routing is a design decision, not a model-name lookup. Choose the lowest tier
that clears the task's intelligence floor; use a stronger tier only when the
cost of a wrong call justifies it.

## Tiers

| Tier | Use for | Do not use for |
|---|---|---|
| **High** | Orchestration, architecture, ambiguous interfaces, risky integration, design judgement, high-risk review | Mechanical edits if a fixed contract is enough |
| **Fast** | Well-specified implementation, refactors to a fixed contract, build/test chores, data sweeps, docs, routine verification | Discovery, ambiguous requirements, final architectural judgement |
| **Frontier** | Critical analysis, high-stakes planning, verdict-grade review where a wrong call is expensive | Broad retrieval, routine implementation, git choreography |

Map the names to the model selectors configured on the host. The skill does not
assume a vendor, account or model version.

## Selection rules

1. **Fix the contract first.** If the interface, acceptance and file ownership
   are clear, a fast worker can implement. If they are not, keep the design on a
   high-tier agent.
2. **Use a frontier model for judgement, not retrieval.** A lower-cost agent
   compiles the evidence and options into a brief; the frontier model reads the
   brief, spot-checks citations only where needed, and returns a decision.
3. **Fallbacks are same-tier only.** Do not silently downgrade a high-tier
   decision to a fast model. If the primary is unavailable, use the configured
   same-tier fallback or wait.
4. **One writer per directory.** Model strength does not fix conflicting
   ownership.
5. **Thinking level is a launch setting.** For orchestration, planning,
   architecture and review, set the highest supported thinking level explicitly
   and verify the session recorded it.
6. **No per-session spend cap by default.** Estimate the cost, record it, and
   report the actual; an owner may set a policy separately.

## Dispatch routing block

Every prompt carries:

```markdown
# Routing & plumbing
- Tier: high | fast | frontier
- Primary: <exact selector configured on this host>
- Fallback: <same-tier selector>
- Thinking: <max where required, otherwise default>
- Role: generate | verify | both
- Estimated cost: <input/output tokens, cost, wall time>
- Why: <one line: floor and risk>
- Outputs: <exact folder or single file>
```

The dispatcher chooses. The worker must not choose its own model or silently
switch tiers.

## Calibration

After a run, compare the predicted cost/quality with the realised outcome:

- Did the worker need to be re-dispatched because the task was under-specified?
- Did a cheaper tier produce a change that needed material rework?
- Did a stronger tier spend tokens on retrieval or mechanical edits?

Record durable calibration facts in the project, not in this reusable skill. The
skill describes the method; the project records the host-specific model map and
actual costs.

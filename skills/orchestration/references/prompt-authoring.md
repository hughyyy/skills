# Prompt Authoring

A worker starts blank. The prompt must carry everything the worker needs:
context, contract, scope, constraints, model route and acceptance.

## Prompt format

```text
# Target
Exact files, symbols, repository, branch and explicit non-goals.

# Change
Ordered steps; APIs or patterns to follow; ownership boundaries.

# Acceptance
Observable result; exact commands or scenarios; evidence to return.
```

Use a structured output schema when another tool or model will parse the result.
Name the exact durable output path. For anything feeding a stronger model, carry
`file:line` citations, the commit SHA, and a clear separation between measured
and claimed facts.

## Context block

Tailor this to the target repository; omit sections that do not apply.

```markdown
# Environment
- OS/architecture and supported runtimes.
- Commands that are available and commands that are not.
- Agent host: herdr manages the panes; Astro Harness (`astromp`, alias `omp`)
  runs inside them.
- Platform constraints: WSL boundary, path semantics, permissions.

# Workspace rules
- Repository root and branch/worktree.
- Dirty/untracked files that must be preserved.
- Offline-only repositories or no-push rules.
- Visibility and remote rules.
- Destructive-command policy.
- Where artifacts live; do not use global temp directories as durable homes.

# Project facts
- Build, test and smoke commands.
- Canonical project instructions.
- Relevant interfaces and existing patterns.
- What not to touch.

# Routing & plumbing
- Tier, primary selector, same-tier fallback, thinking level and role.
- Estimated cost and reason for the tier.
- Worktree/branch and exact output paths.

# Task
<Target / Change / Acceptance>

# Verification
- The specific command or scenario that proves completion.
- Project-wide suites, formatters and linters are run by the orchestrator once,
  not by every worker in flight.
```

## Cold-reader checklist

Before dispatch, read the prompt as someone with no conversation context:

- Can the worker identify the exact files and the non-goals?
- Does it know its model tier, thinking level and fallback?
- Does it know where to write every artifact?
- Can it prove completion with the named check?
- Does it know what it is not allowed to touch or push?
- Are the environment and platform assumptions explicit?
- Would a WSL worker run the same commands in the same userspace as herdr?

If any answer is no, fix the prompt before dispatch.

## Dispatch hygiene

- Keep the long prompt on disk; send only a short instruction to read it.
- Give one writer per directory.
- Set `HERDR_ENV=1` only where the local integration requires it.
- Do not paste secrets into prompts. Use the host's secret mechanism.
- Do not use absolute paths from the author's machine as if they were
  universal. Mark project-specific paths as parameters of the project context.
- Use `--auto-approve` only for a task whose write/test/push authority has been
  explicitly granted.

## Review before dispatch

A good prompt is not long; it is complete. Prefer explicit contracts and a short
acceptance over a transcript of the orchestrator's reasoning.

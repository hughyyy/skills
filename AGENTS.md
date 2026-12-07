# Repository Instructions — Agent Skills

This repository stores portable, reusable skills for orchestrating AI coding
agents with **herdr** and **Astro Harness** (`astromp`; `omp` compatibility
alias). It is a public repository.

## Purpose

Keep the skills host-agnostic and directly usable outside the author's machine.
A skill describes a role, contract, workflow and verification method. It does
not describe one PC's paths, credentials, session IDs, hardware or owner roster.

## Rules

- **No machine-specific configuration.** Do not add absolute home directories,
  workspace mount paths, instance IDs, hostnames, VM sizes, model credentials,
  private URLs, or local session paths.
- **Target herdr and Astro Harness.** It is valid to name `herdr`, `astromp`,
  `omp`, the `omp` herdr kind, local sockets, panes, workspaces, and their
  lifecycle states. Do not replace those with generic "agent runner" language.
- **Portable by default.** Prefer POSIX shell examples. WSL instructions must
  run inside a WSL Linux shell; do not imply Windows-native herdr can manage
  WSL PTYs.
- **Relative references only.** A skill's `SKILL.md` may link to files within
  its own directory using relative paths. Never link to a path outside the
  repository or to a machine-local skill installation.
- **One entry point per skill.** Each skill directory contains a `SKILL.md`
  with YAML frontmatter (`name`, `description`) and a clear trigger.
- **No secrets or private data.** This repository is public. Do not commit
  tokens, private transcripts, personal data, internal endpoints or
  confidential project material.
- **Do not assume automatic network access.** Skills may describe local-only
  operation and explicit update decisions; they must not require a background
  update or telemetry service.
- **Keep documentation honest.** If a command or path is an example, label it
  as one. Do not present a local convention as a platform requirement.
- **Preserve the separation of concerns:**
  - `orchestration`: planning, dispatch, monitoring and verification.
  - `hardening`: clone/assess/harden third-party software for local-first use;
    assessment is read-only unless hardening is explicitly requested.
  - `overwatch`: portfolio supervision with durable history.
  - `overwatch-lite`: the same supervision without automatic documentation cost.
  - `self-documentation`: the explicitly invoked post-turn record.
- **No automatic post-turn routine in the lite skill.** Documentation is
  opt-in or invoked by the full Overwatch skill only when justified.

## Adding or changing a skill

1. Keep the directory name and SKILL.md `name` aligned.
2. State when to use the skill and when not to use it.
3. Give concrete contracts: inputs, outputs, ownership boundaries, verification.
4. Keep host-specific examples out; use `<project>`, `<workspace>`, `<model>`
   placeholders where the value is environment-specific.
5. Check every relative Markdown link.
6. Verify any shell snippet in a POSIX-compatible shell; for WSL, test inside a
   WSL distribution when possible.
7. Commit only documentation and skill files. Do not add build artifacts,
   caches, secrets or transcripts.

## Repository layout

```text
README.md
AGENTS.md
skills/<skill-name>/SKILL.md
skills/<skill-name>/references/*.md   # optional, local to that skill
```

## Publishing

This repository is intentionally public. Do not change its visibility or add a
remote without the owner's explicit instruction. Do not push private project
material or generated session logs.

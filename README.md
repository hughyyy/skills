# Agent Skills

Reusable skills for orchestrating AI coding agents with **herdr** and
**Astro Harness** (`astromp`; `omp` is its compatibility alias).

The skills are deliberately host-agnostic. They describe roles, contracts and
workflows, not one machine's paths, model credentials, session IDs or hardware.
They work on Linux, macOS, and Windows through WSL, and assume only that
`herdr` and `astromp`/`omp` are available in the same user environment.

## Skills

| Skill | Use it for | Token profile |
|---|---|---|
| [`orchestration`](skills/orchestration/SKILL.md) | Plan work, split it into slices, dispatch herdr workers, monitor, verify, and close. | Full orchestration contract. |
| [`hardening`](skills/hardening/SKILL.md) | Clone and assess, or assess and apply local-first hardening: no tracking/telemetry, no automatic updates, offline-friendly builds, pinned dependencies. | Assessment-only by default; implementation only on request. |
| [`overwatch`](skills/overwatch/SKILL.md) | Portfolio and multi-session supervision: orient, keep streams moving, verify, and maintain durable project history. | Full; keeps the post-turn hook and invokes self-documentation after material work. |
| [`overwatch-lite`](skills/overwatch-lite/SKILL.md) | The same supervision posture without the post-turn documentation routine. | Lean; no automatic post-turn history pass. |
| [`self-documentation`](skills/self-documentation/SKILL.md) | The on-demand post-turn routine: capture a durable record, update state/handoff, and preserve decisions. | On demand only. |

`overwatch` and `overwatch-lite` are styles of the same role. Use the lite
version when context budget matters; use the full version when the work needs a
reliable long-lived record. Both can call `self-documentation` explicitly.

## Layout

```text
.
├── AGENTS.md
├── README.md
└── skills/
    ├── orchestration/
    │   ├── SKILL.md
    │   └── references/
    │       ├── model-routing.md
    │       ├── prompt-authoring.md
    │       └── verification.md
    ├── hardening/
    │   ├── SKILL.md
    │   └── references/
    │       ├── assessment-checklist.md
    │       └── report-template.md
    ├── overwatch/
    │   └── SKILL.md
    ├── overwatch-lite/
    │   └── SKILL.md
    └── self-documentation/
        └── SKILL.md
```

Each skill is a self-contained directory with a `SKILL.md` entry point. Large
contracts may live in a local `references/` directory; all links are relative so
the tree can be copied or installed without a fixed root path.

## Install

Install by copying or symlinking individual skill directories into the Astro
Harness user skill directory:

```sh
mkdir -p "${ASTROMP_AGENT_DIR:-$HOME/.omp/agent}/skills"
ln -s "$PWD/skills/orchestration" "${ASTROMP_AGENT_DIR:-$HOME/.omp/agent}/skills/orchestration"
```

Repeat for `overwatch`, `overwatch-lite`, or `self-documentation`. On systems
without symlink support, copy the directory instead. Restart or reload the
agent if its skill index does not refresh automatically.

## WSL

WSL is a first-class host, but it has one important boundary: the herdr server
and the agents it supervises must live in the **same Linux userspace**.

Use these rules:

- Launch `herdr` and `astromp`/`omp` **inside WSL**, not from a Windows-native
  herdr instance. A Windows process cannot manage the Unix PTYs and socket of a
  WSL herdr server.
- Starting from Windows Terminal is fine: enter the WSL distribution first,
  then run `herdr` from a WSL shell. Do not launch `herdr.exe` and expect it to
  adopt WSL agents.
- Keep the herdr socket and agent state in the WSL home filesystem.
- Windows-hosted repositories are supported through `/mnt/<drive>/...` (for
  example, `C:\Users\you\src\app` is `/mnt/c/Users/you/src/app`). This is a
  normal way to work when the canonical checkout must stay on Windows, but use
  it deliberately:
  - prefer it for editing and light test runs; heavy Rust/Node/Python builds
    and large test suites are noticeably slower on the Windows mount;
  - for heavy work, use a WSL-local clone or worktree and keep the Windows copy
    as the canonical checkout or sync through Git; do not edit the same
    worktree from both sides at once;
  - watch mode may need polling because inotify behaviour on the Windows mount
    is not equivalent to a Linux filesystem;
  - keep Unix sockets, build caches and temporary artifacts in the WSL home,
    never under `/mnt/c`;
  - if executable-bit churn appears, set `core.fileMode=false` in the WSL
    checkout and use `.gitattributes` for line-ending policy;
  - case sensitivity and symlink behaviour differ; keep filenames unambiguous
    and avoid build steps that require Linux symlink or permission semantics.
- If WSL systemd is disabled, do not assume `systemctl --user` is available.
  Start herdr per shell or through an explicit WSL startup command.
- Ensure `astromp`/`omp`, `git`, and `herdr` resolve inside WSL. Verify with
  `command -v herdr astromp omp`.
- Prefer POSIX paths in prompts and state files. Use `wslpath` when exchanging
  paths with a Windows-side tool, and never assume `/mnt/c` exists on Linux or
  macOS.
- Clipboard, notifications and terminal graphics are host-specific. Treat them
  as optional; the orchestration contract must not depend on them.
- Set `HERDR_ENV=1` when a tool requires herdr's control environment, and keep
  the herdr agent kind as `omp` when launching Astro Harness.

## Design rules

- **No machine configuration:** no user home paths, server names, VM sizes,
  instance IDs, secrets, or owner-specific model credentials.
- **Target herdr and Astro Harness:** use their real process model, agent kind,
  socket/CLI concepts and worker lifecycle.
- **Portable commands:** prefer POSIX shell and neutral placeholders. A WSL
  example must work inside a normal WSL shell.
- **Relative references:** links inside a skill stay inside that skill
  directory.
- **Public by design:** this repository is public. Never commit private
  transcripts, tokens, internal URLs or personal data.
- **On-demand documentation:** durability is a deliberate cost, not an
  automatic tax on every turn.

## License

No license file is included yet. Add one before redistributing the content
under a specific license.

# Project instructions

@/home/antisatori/.codex/RTK.md
@~/.agents/moonbit-base.md

## Project context

This repository packages MoonBit development skills for coding agents. It is not itself a MoonBit module because it has no root `moon.mod.json`, `moon.pkg`, or MoonBit test target.

## Commands

Use these from the repository root:

```bash
rtk ./install.sh
rtk ./uninstall.sh
rtk git submodule update --init --recursive
rtk bash -n install.sh
rtk bash -n uninstall.sh
rtk rg --files -g SKILL.md
```

Do not run `moon check` from the repo root. If a future skill or submodule contains its own `moon.mod.json`, run MoonBit commands from that module root.

## Documentation

Use `README.md` for repository layout and installation behavior.

Each skill's `SKILL.md` is the source of truth for trigger rules and workflow. Read only the directly relevant `references/`, `scripts/`, tutorial, or asset files for the skill being edited.

`moonbit-base.md` contains shared MoonBit conventions and is linked into `~/.agents/` by `install.sh`.

## Project-specific notes

- `install.sh` links top-level directories containing `SKILL.md` into `~/.agents/skills` and `~/.claude/skills`.
- `install.sh` also installs three skills directly from the `moonbit-agent-guide/` submodule: `moonbit-agent-guide`, `moonbit-c-binding`, and `moonbit-refactoring`. Top-level copies of these were removed to eliminate drift between vendored and upstream versions.
- `moonbit-agent-guide/` is a git submodule pointing at `moonbitlang/moonbit-agent-guide`; treat upstream content separately from local community skills.
- Local-only extensions to vendored skills live in `patches/` as unified diffs against the submodule. See `patches/README.md`. Do not re-create top-level copies of vendored skills to apply changes; either reapply the patch over the submodule, or open an upstream PR.
- `uninstall.sh` removes symlinks that point back to this repository, including old compatibility links under `~/.codex/skills`.
- For Codex-only setup, do not create `.claude/` hooks or edit `.codex/config.toml` unless explicitly requested.
- Keep skill files concise. Store durable language-level MoonBit conventions in `moonbit-base.md` instead of repeating them in every skill.

## Agent skills

### Issue tracker

This repository's work items are managed in GitHub Issues. See `docs/agents/issue-tracker.md` for details.

### Triage labels

Use the five standard triage labels. See `docs/agents/triage-labels.md` for details.

### Domain docs

Use a single-context layout with a root `CONTEXT.md` and `docs/adr/`. See `docs/agents/domain.md` for details.

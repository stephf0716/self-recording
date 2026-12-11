# self-recording

An agent skill that sets up a folder of Markdown files as persistent memory across sessions and AI clients, with git-backed undo.

Works with any file-capable client (Claude Code, Hermes, Codex, Copilot, Cursor, etc.). The memory itself is plain Markdown plus an `AGENTS.md` contract, so switching clients does not require migrating notes.

## Install

The skill is the `skills/self-recording/` directory (`SKILL.md`, `scripts/`, `templates/`, `reference/`). Copy the whole directory, not just `SKILL.md`.

### Hermes Agent

```bash
mkdir -p "${HERMES_HOME:-$HOME/.hermes}/skills"
cp -R skills/self-recording \
  "${HERMES_HOME:-$HOME/.hermes}/skills/self-recording"
```

Start a new session and ask it to set up a notes folder as persistent memory, or paste the prompt in `HANDOFF.md`.

Do not run `hermes skills install` with a URL to `SKILL.md` alone; that omits `scripts/`, `templates/`, and `reference/`.

### Claude Code

```bash
claude plugin marketplace add stephf0716/self-recording
claude plugin install self-recording@stephf
```

Or use `/plugin` inside Claude Code. Without the plugin system:

```bash
mkdir -p ~/.claude/skills
cp -R skills/self-recording ~/.claude/skills/
```

### Other clients

Copy `skills/self-recording` into the client's skills directory, or open this repo and tell the agent to follow `skills/self-recording/SKILL.md`.

See `skills/self-recording/INSTALL.md` for details.

## Usage

Open the folder you want to use as memory, load the skill, and ask to set it up. The skill asks five questions about your setup (existing notes, version history, cloud sync, clients, folder layout) before creating any files.

If the folder was already set up with an earlier version of this skill, ask to upgrade instead of re-running setup. `scripts/upgrade.sh` only replaces unmodified scripts and leaves `AGENTS.md` and journals untouched (see `reference/upgrading.md`).

## How it works

Two rules underpin the setup:

1. **Version history before unreviewed writes.** Agents append to journals as you work without asking for approval, which is only safe if every write can be reverted. The skill sets up git history first (detached outside the folder if it is cloud-synced, so sync clients cannot corrupt `.git`).
2. **Agents cannot write `confidence: confirmed`.** Anything an agent infers is marked `probable`, keeping model-written notes separable from what you stated directly:

```bash
grep -rn "confidence: probable" --include=JOURNAL.md .
```

## Features

- **Per-project journals (`<project>/JOURNAL.md`)**: append-only, newest entry first, stored alongside the project files.
- **Provenance metadata**: `type`, `status`, `confidence`, `source`, and optional `review_after` fields, searchable with `grep`.
- **Detached git history**: keeps `.git` outside cloud-synced folders, accessed via a `_tools/vgit` wrapper.
- **Auto-commit**: Claude Code hooks (`Stop`, `SessionEnd`, `SessionStart`), a macOS `launchd` sweep for sandboxed or non-hook clients, or a Hermes cron job. Rules stay in `AGENTS.md`.
- **`## Current state` summary**: a pointer block at the top of each journal (the only section rewritten in place), checked for staleness by `scripts/check-current-state.sh`.
- **Journal rollover**: `scripts/rotate-journal.sh` moves older entries verbatim into `<project>/journal/YYYY-MM.md` once a journal exceeds ~60 KB.
- **Rejected alternatives**: decision entries record discarded options alongside what was chosen.
- **Project archiving**: `scripts/archive-project.sh` moves inactive projects to `_archive/<Folder-Name>/` without renaming. Only top-level `JOURNAL.md` files count as active projects.
- **Nightly consolidation (optional)**: a scheduled job (`templates/DREAM.md`, Hermes cron example) that logs unrecorded decisions and corrections from the day's sessions and regenerates `_agent/GUIDANCE.md`, which agents read at session start. Each line cites its source journal entry, entries are never marked `confirmed`, and each run produces one commit.

## Repository layout

| Path | Description |
|---|---|
| `skills/self-recording/SKILL.md` | Setup workflow (interview, history, contract, automation, verification) |
| `reference/design-decisions.md` | Four configuration choices and their tradeoffs |
| `reference/pitfalls.md` | Known failure modes (cloud sync, line endings, hooks, sandboxing, rotation, consolidation) |
| `reference/upgrading.md` | Per-version upgrade instructions for existing vaults |
| `reference/nightly-consolidation.md` | Optional nightly consolidation job setup and verification |
| `templates/` | `AGENTS.md`, client pointers (`CLAUDE.md`, `HERMES.md`), `MEMORY-SCHEMA.md`, `JOURNAL.md`, `_archive/README.md`, `DREAM.md` |
| `scripts/` | History setup, hook installer, auto-commit, launchd sweep, current-state checker, journal rotation, project scaffolder, archiver, upgrader, dream commit wrapper |
| `tests/test-skill.sh` | Regression tests for scripts and templates |

Run the test suite from the repository root:

```bash
bash skills/self-recording/tests/test-skill.sh
```

## Requirements

- `git` (on Windows, Git for Windows for Git Bash).
- Claude Code is only required for the session hooks; other clients work from `AGENTS.md`.
- The scheduled sweep uses `launchd` (macOS only).
- No database, Obsidian plugin, embeddings, or MCP server required.

## License

MIT. Version 0.6.0.

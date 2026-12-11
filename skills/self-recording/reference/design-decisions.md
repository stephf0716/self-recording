# Configuration forks

Walk through these four choices with the owner before scaffolding. Recommend a default, explain the tradeoffs, and let them decide.

---

## Fork 1: Direct writes vs. review gate

### Option A: Review gate (proposals staged, owner promotes)

The AI appends to an inbox file; the owner reviews and promotes entries.

- **Use when:** there is no version history, the notes are high-stakes (regulated, safety-critical, externally reported), or multiple people rely on them being accurate.
- **Tradeoff:** requires manual review for every fact. In practice, inboxes tend to stop being drained and memory stops growing.

### Option B: Direct writes, review by diff (recommended when history exists)

The AI writes directly to journals as it works, marked `confidence: probable`. Every write is auto-committed, and the owner reviews by diff on demand.

- **Requires:** version history.
- **Tradeoff:** unreviewed content sits in project folders. Append-only dated entries, git revert, and the `confidence: probable` marker mitigate this without eliminating it.

Review gates are usually needed because there is no version history. Once git is in place, the safety check can move from before the write to after it.

---

## Fork 2: Where memory lives

### Option A: Per-project journals (recommended for project-shaped work)

`<project>/JOURNAL.md` next to the project files.

- **Use when:** the owner opens and works inside project folders.
- **Benefit:** recording requires no context switch.
- **Tradeoff:** memory is spread across folders, which matters less when the whole tree is indexed together (Obsidian vault, `rg`/`grep`).

### Option B: Central knowledge base

All durable notes go into one folder.

- **Use when:** the owner works in one central notebook or most notes are cross-cutting (research, writing, personal).
- **Tradeoff:** capturing a decision requires switching away from the project folder.

### Option C: Both (local journals plus central digest)

- **Tradeoff:** a central rollup is a second copy that drifts from the source. Prefer generating cross-project digests on demand.

A per-journal `## Current state` block is the one summary worth maintaining: it lives inside the journal it summarizes, holds only pointers citing dated entries, and `check-current-state.sh` detects drift mechanically.

Cross-cutting notes (meetings, people, org-level facts) still need a dedicated folder under Option A.

---

## Fork 3: Version history

### Option A: Detached git dir (recommended for cloud-synced folders)

Keep the git directory outside the synced folder and point `core.worktree` at the vault. No `.git` directory sits inside the vault.

```bash
git init --bare -b main ~/vault-history.git
git --git-dir=~/vault-history.git config core.bare false
git --git-dir=~/vault-history.git config core.worktree /path/to/vault
```

- **Benefit:** the sync client never touches `.git/index` or `.git/objects`, and the folder stays free of git metadata.
- **Tradeoff:** plain `git` will not recognize the repo. Provide `_tools/vgit` and explain it upfront so `git status` failing does not look broken.
- **Tradeoff:** commit history is per-machine (files sync, commits do not).

### Option B: Standard `git init`

- **Use when:** the folder is not cloud-synced, or is already a git repo.
- **Tradeoff:** with cloud sync across multiple machines, concurrent writes to `.git` can corrupt the object store or index.

### Option C: Cloud-sync versioning only

Dropbox, OneDrive, and iCloud keep per-file version history.

- **Limitation:** per-file history in a web UI cannot show what a single session changed across multiple files.
- **If this is the only history available:** keep the review gate (Fork 1, Option A).

### Option D: None

Use Fork 1, Option A (review gate).

---

## Fork 4: Automation

### Option A: Turn and lifecycle hooks (recommended for Claude Code)

`Stop` commits after every turn; `SessionEnd` commits on clean exit; `SessionStart` sweeps missed drift and injects the contract.

- **Tradeoff:** client-specific. Keep all rules in `AGENTS.md` and use hooks only for commits so other clients still follow the rules.
- **Tradeoff:** `Stop` produces smaller, per-turn commits (`checkpoint:`) instead of one commit per session.
- **Note:** `SessionEnd` does not fire on window close, crash, or sleep (8 of 10 exits in a live vault). Use `Stop` as the primary hook and `SessionStart` as the fallback; do not rely on `SessionEnd` alone.

### Option B: Manual commits

- **Use when:** not using Claude Code, or the owner prefers no background tooling.
- **Tradeoff:** easy to forget, which breaks the undo guarantee.

### Option C: Scheduled sweep (`launchd` / cron / Task Scheduler) in addition to A

Commits uncommitted changes every N minutes regardless of which client wrote them. `scripts/install-autocommit-agent.sh` installs a macOS `launchd` job running every 120 seconds (no-op on a clean tree).

- **Use when:** any client is **sandboxed to the vault folder** (e.g., Osaurus trusted-folder mode) and cannot reach a detached git dir outside it, or when multiple clients/machines write to the same synced folder.
- **Tradeoff:** `sweep:` commits are time-based rather than turn-based.
- **Tradeoff (macOS):** `launchd` needs Full Disk Access for `/bin/bash` to read vaults under `~/Library/CloudStorage` or iCloud. That grant applies to all bash jobs (see `pitfalls.md` 4b).
- **Failure mode:** fails silently. If it stops, edits from sandboxed clients go uncommitted until another commit runs. Check `--status` after macOS updates.

---

## What to skip initially

**Semantic search / embeddings.** Under ~100K tokens of working text, scoped file reads and `grep` are enough. If added later, keep any embedding index strictly regenerable from the Markdown.

**An MCP server.** Only needed if multiple clients require a unified read/write interface and filesystem access falls short. It also introduces another security boundary.

**An index-rebuilding script.** Hand-maintained index files usually mix prose with generated lists. Only regenerate files that are 100% derived.

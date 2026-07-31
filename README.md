# beads-conventions

A Claude Code skill that defines a git branching and issue tracking workflow built on top of [beads](https://github.com/gastownhall/beads), the AI-native issue tracker backed by Dolt.

## What it does

Beads tracks issues project-wide — not per-branch. Without conventions, working across multiple features or resuming after a context compaction leaves Claude guessing which issue to work on and what to do next. This skill fills that gap by defining:

- **Branch naming**: issue IDs embedded in branch names (`feat/<id>-<desc>`) so the current task is always unambiguous
- **Branching hierarchy**: epic branches from master; child issue branches from the epic branch; merge back on completion
- **Pre-work protocol**: the exact steps to follow before touching any file, for every scenario (new epic, child issue, standalone task, out-of-repo work, throwaway work)
- **Session start**: how to resume cleanly after compaction or a new session
- **Branch cleanup**: delete branches immediately after merging — no accumulation of stale refs
- **Issue types and priorities**: correct use of beads' built-in types (`epic`, `feature`, `task`, `bug`, `chore`) and priority scale (0–4)
- **JSONL handling**: `.beads/issues.jsonl` is a passive export — don't commit it as part of workflow
- **Worktrees**: use `bd worktree create` (not raw `git worktree`) for parallel feature work
- **Formulas**: when to encode a repeatable workflow as a beads formula instead of creating issues manually

## Why it exists

Beads is deliberately minimal about git integration — the official docs cover issue tracking comprehensively but say nothing about branching strategy. This skill is the missing layer: the conventions that make beads + git work predictably for an AI agent across sessions, compactions, and parallel workstreams.

## Fair warning

**This skill is opinionated.** It reflects one particular way of working with beads and git — one that emerged from a specific project and may not fit yours. In particular:

- It assumes a **single-remote, local-first** git workflow. Teams using GitHub Flow, trunk-based development, or PR-centric workflows will need to adapt or replace the branching model.
- It creates **a branch per issue**, including small chores. If you prefer fewer branches, the protocol will feel heavy.
- It treats **master as the integration branch** for epics. If your project uses `main`, `develop`, or another default branch, update accordingly.
- The **pre-work hook** in `settings.json` warns before every Edit/Write when no beads issue is claimed. Some will find this helpful; others will find it noisy.
- It is built for **AI agent use** — the session start protocol and disambiguation logic are designed for Claude, not necessarily for human developers working directly in a terminal.

Use what fits. Discard or adapt what doesn't.

## Installation

Copy `SKILL.md` to `~/.claude/skills/beads-conventions/SKILL.md`. Claude Code picks it up automatically from that directory.

## Maintaining the skill

When you need to change `SKILL.md`:

1. **Create a beads issue** for the change (always — even for skill updates)
2. **Create a branch**: `git checkout -b chore/<issue-id>-<desc>`
3. **Claim the issue**: `bd update <issue-id> --claim`
4. **Edit the source** `SKILL.md` (this repo)
5. **Commit and push**, then create a **GitHub PR**
6. **Wait for approval** before merging
7. **After PR is merged**: sync to installed location
   ```bash
   cp SKILL.md ~/.agents/skills/beads-conventions/SKILL.md
   ```

The installed copy (`~/.agents/skills/` or `~/.claude/skills/`) should always be in sync with source. Never edit the installed copy directly — always edit the source, PR it, then sync.

For the optional pre-work hook, see the **First-Time Project Setup** section in `SKILL.md`.

## Requirements

- [beads](https://github.com/gastownhall/beads) v0.60.0+
- Claude Code with skills support
- A git repository initialized with `bd init`

# beads-conventions

A Claude Code skill that defines a git branching and issue tracking workflow built on top of [beads](https://github.com/gastownhall/beads), the AI-native issue tracker backed by Dolt.

## What it does

Beads tracks issues project-wide, independent of git branches. This skill layers a set of conventions on top of beads to better match common branching and merging expectations with beads usage. This skill defines:

- **Branch naming**: issue IDs embedded in branch names (`feat/<id>-<desc>`) so the active task is always unambiguous
- **Branching hierarchy**: epic branches from master; child issue branches from the epic branch; merge back on completion
- **Pre-work protocol**: the steps to follow before touching any file, for every scenario (new epic, child issue, standalone task, out-of-repo work, throwaway work)
- **Session start**: how to resume cleanly after context compaction or a new session
- **Branch cleanup**: delete branches immediately after merging
- **Issue types and priorities**: consistent use of beads' built-in types (`epic`, `feature`, `task`, `bug`, `chore`) and priority scale (0–4)
- **JSONL handling**: `.beads/issues.jsonl` is a passive export — don't commit it as part of workflow
- **Worktrees**: use `bd worktree create` (not raw `git worktree`) for parallel feature work
- **Formulas**: when to encode a repeatable workflow as a beads formula instead of creating issues manually

## Why it exists

Beads handles issue tracking — branching strategy is yours to decide. This skill captures an opinionated approach that emerged from a specific project.

If you already have a branching strategy you're happy with, you may only want pieces of this.

## Caveats

**This skill is opinionated.** It reflects one way of working with beads and git, and may not fit every project or team:

- It assumes a **single-remote, local-first** git workflow. Teams using GitHub Flow, trunk-based development, or PR-centric workflows will need to adapt or replace the branching model.
- It creates **a branch per issue**, including small chores. If you prefer fewer branches, the protocol will feel heavy.
- It treats **master as the integration branch** for epics. If your project uses `main`, `develop`, or another default branch, update accordingly.
- The **pre-work hook** in `settings.json` warns before every Edit/Write when no beads issue is claimed. Some will find this helpful; others will find it noisy.
- It is built for **AI agent use** — the session start protocol and disambiguation logic are designed for Claude, not necessarily for human developers working directly in a terminal.

Use what fits. Discard or adapt what doesn't.

## Installation

Copy `SKILL.md` to `~/.claude/skills/beads-conventions/SKILL.md`. Claude Code picks it up automatically from that directory.

```bash
cp SKILL.md ~/.claude/skills/beads-conventions/SKILL.md
```

For the optional pre-work hook, see the **First-Time Project Setup** section in `SKILL.md`.

## Requirements

- [beads](https://github.com/gastownhall/beads) v0.60.0+
- Claude Code with skills support
- A git repository initialized with `bd init`

## Customizing

`SKILL.md` is plain text — edit it to match your project's branch naming, issue types, or preferred workflow. If you change the installed copy, make sure to keep the source in this repo in sync so your changes aren't lost.

---
name: beads-conventions
description: Use when starting any work in a beads-tracked project, resuming after compaction, working across multiple features with git worktrees, or determining which issue to work on from the current branch context.
---

# Beads Conventions

## MANDATORY: Pre-Work Protocol

**Before touching ANY file, running ANY git command, or making ANY change** — including docs, README edits, skill updates, and config changes — you MUST:

1. Create or identify a beads issue for the work
2. Create a branch matching the issue (or skip the branch only for out-of-repo work per the rules below)
3. Claim the issue with `bd update <id> --claim`

This is not optional. This is the entire point of this skill. Skipping it — even for "small" changes — defeats the workflow.

## Core Problem

Beads issues are **project-wide**, not branch-scoped. `bd list` always shows all issues regardless of which git branch or worktree you're in. Without conventions, "pick up where we left off" is ambiguous and it's easy to work on the wrong feature, use the wrong issue type, or skip tracking entirely.

## Issue Types

Use the right type — it affects filtering, reporting, and clarity:

| Type | Use for |
|------|---------|
| `epic` | Large features decomposed into child tasks |
| `feature` | A discrete new capability |
| `task` | Tests, docs, refactoring, implementation work |
| `bug` | Something broken that needs fixing |
| `chore` | Maintenance: dependencies, tooling, config, renaming |

**Common mistakes:** using `task` for everything. Skill updates, CLAUDE.md changes, and renaming are `chore`. A new keybinding or command is `feature`. Only use `task` for implementation work that isn't a new capability.

## Priority Scale

| Level | Label | Examples |
|-------|-------|---------|
| 0 | Critical | Security issues, data loss, broken builds |
| 1 | High | Major features, important bugs |
| 2 | Medium | Nice-to-have features, minor bugs |
| 3 | Low | Polish, optimization |
| 4 | Backlog | Future ideas |

Don't default everything to `2` — think about what the work actually is.

## Branching Model

The git branch hierarchy mirrors the beads issue hierarchy:

```
master
  └── feat/<epic-id>-<desc>           ← epic branch (from master)
        ├── feat/<issue-id>-<desc>    ← feature branch (from epic branch)
        ├── fix/<issue-id>-<desc>     ← bug branch (from epic branch)
        ├── task/<issue-id>-<desc>    ← task branch (from epic branch)
        └── chore/<issue-id>-<desc>   ← chore branch (from epic branch)
              ↓ each merged back into epic branch
          when all children closed → merge epic → master → close epic
```

**Standalone issues** (no parent epic) branch directly from master and merge back to master.

### Branch Type Prefix

Match the prefix to the issue type:

| Type | Prefix |
|------|--------|
| epic | `feat/` |
| feature | `feat/` |
| bug | `fix/` |
| task | `task/` |
| chore | `chore/` |

## Pre-Work Protocol

**Before touching any files**, determine scope and follow the right path:

### New epic

```bash
bd create --title="..." --type=epic --priority=1
git checkout master && git checkout -b feat/<epic-id>-<desc>
bd update <epic-id> --claim
```

### New issue within an epic (use --parent)

```bash
# From the epic branch:
bd create --title="..." --type=feature --priority=2 --parent <epic-id>
# Child auto-assigned dot-notation ID: <epic-id>.1, <epic-id>.2, etc.
git checkout -b feat/<child-id>-<desc>
bd update <child-id> --claim
# ... work ...
git checkout feat/<epic-id>-<desc>
git merge feat/<child-id>-<desc>
bd close <child-id> --reason "..."
```

### Standalone issue (no epic)

```bash
bd create --title="..." --type=<type> --priority=<level>
git checkout master && git checkout -b <type>/<id>-<desc>
bd update <id> --claim
# ... work ...
```

### Creating a Pull Request (Required)

**After work is complete and tested**, push your branch and create a GitHub PR instead of merging directly to master:

```bash
# Push the branch to GitHub
git push -u origin <type>/<id>-<desc>

# Create a PR via GitHub CLI and assign to the current user:
GITHUB_USER=$(gh api user --jq '.login')
gh pr create --title "<prefix>: <short description>" \
  --body "Closes <id> — <description of changes>" \
  --assign "$GITHUB_USER"

# Or manually via GitHub web UI:
# https://github.com/<owner>/<repo>/pull/new/<type>/<id>-<desc>
# Then assign the PR to yourself.
```

**Wait for human review and approval** before proceeding to merge. Do NOT merge the PR automatically. The PR should be assigned to you (the current GitHub user) so reviewers know who to ping.

### After PR Approval

Once approved and merged by a human:

```bash
# Update local master
git checkout master && git pull --rebase

# Delete your local branch
git branch -d <type>/<id>-<desc>

# Close the beads issue
bd close <id> --reason "<reason>"

# Sync beads state to remote
bd dolt push
```

### Closing an epic

When `bd show <epic-id>` shows all children closed:

```bash
git checkout master
git merge feat/<epic-id>-<desc>
bd close <epic-id> --reason "..."
git branch -d feat/<epic-id>-<desc>
bd dolt push   # sync beads DB to remote so all contributors see the closed state
```

### Branch cleanup

Delete branches after every merge — keep the branch list clean:

```bash
# After merging a child into its epic branch:
git branch -d <type>/<child-id>-<desc>

# After merging an epic or standalone issue into master:
git branch -d feat/<epic-id>-<desc>

# After merging a standalone issue into master:
git branch -d <type>/<id>-<desc>
```

Use `-d` (safe delete — refuses if unmerged). Only use `-D` when the branch has no real commits (e.g. out-of-repo work, JSONL-only commits).

### Work outside the repo

When a task's work product lives entirely outside the repository (e.g. skill files in `~/.claude/skills/`, global settings in `~/.claude/settings.json`), skip the branch — the beads issue still tracks the work, but a branch adds no value.

```bash
bd create --title="..." --type=chore --priority=3
bd update <id> --claim
# work directly on master
bd close <id> --reason "..."
```

### Ephemeral / throwaway work

For local experiments or scratch work that shouldn't pollute the issue list, use wisps instead of `bd create`:

```bash
bd wisp "explore ovpn-mode config options"
# Stored in .beads-wisp/ (gitignored), auto-expires after completion
```

## Branch Naming Convention

**Always include the issue ID in the branch name.** This is the single source of truth for "what am I working on."

```
feat/doom_d-t98-kubernetes-vpn-integration    ← epic
feat/doom_d-t98.1-add-packages               ← child of that epic
fix/doom_d-4ld-discomfort-integration-bugs   ← standalone bug
chore/doom_d-kco-update-skill                ← standalone chore
```

## Session Start Protocol

```bash
git branch --show-current     # parse the issue ID from the branch name
bd show <id>                  # load full context
bd update <id> --claim        # mark in_progress before touching any code
```

**"Pick up where we left off"** → parse issue ID from branch name → `bd show <id>`.

## Disambiguation Decision

```
"Which issue should I work on?"
        |
        v
  Parse issue ID from current branch name
        |
   Found ID? ──yes──> bd show <id> → work on that issue
        |
       no
        |
   bd list --status=in_progress
        |
   One result? ──yes──> work on that issue
        |
       no
        |
   Ask the user
```

## JSONL Export

`.beads/issues.jsonl` is a **passive export** — not the source of truth. The canonical store is `refs/dolt/data`. Do not commit JSONL changes as part of normal workflow. If it causes merge conflicts when switching branches, resolve by taking either side — it will be regenerated.

## Multi-Tasking with Worktrees

Use `bd worktree create` (not raw `git worktree`) — it auto-configures beads database redirects:

```bash
bd worktree create .worktrees/feat-auth --branch feat/<epic-id>-auth
```

Each worktree's branch name carries its issue ID, keeping parallel work unambiguous across a shared beads database.

## Formulas for Repeatable Workflows

When a workflow repeats the same pattern of child issues (e.g., every new Emacs package needs: declare in `packages.el`, configure in `config.el`, add keymap), encode it as a beads formula in `.beads/formulas/` rather than creating issues manually each time:

```bash
bd pour add-package --var name=kubel
# Creates epic + standard child issues automatically, correctly typed and linked
```

See the beads formulas docs for TOML/JSON template syntax.

## First-Time Project Setup

Verify the pre-work hook exists in `~/.claude/settings.json`:

```bash
jq '.hooks.PreToolUse // "missing"' ~/.claude/settings.json
```

If missing, use the `update-config` skill to add this hook (warns when no beads issue is claimed before Edit/Write):

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "GIT_ROOT=$(git rev-parse --show-toplevel 2>/dev/null) || exit 0; [ -d \"$GIT_ROOT/.beads\" ] || exit 0; bd list --status=in_progress 2>/dev/null | grep -q '.' || printf '{\"systemMessage\":\"No active beads issue. Run: bd create then bd update <id> --claim before editing.\"}'"
      }]
    }]
  }
}
```

## Quick Reference

| Situation | Action |
|-----------|--------|
| New epic | `bd create --type=epic` → branch from master → claim |
| New child issue | `bd create --type=<type> --parent <epic-id>` → branch from epic branch → claim |
| New standalone issue | `bd create --type=<type>` → branch from master → claim |
| Throwaway work | `bd wisp "..."` — no branch, no persistent issue |
| Resume session | Parse ID from branch → `bd show <id>` → claim |
| Work complete | `git push -u origin <type>/<id>-<desc>` → create GitHub PR → wait for approval |
| After PR approved | Merge PR on GitHub → `git pull --rebase` → `git branch -d` → `bd close <id>` → `bd dolt push` |
| Child complete | Push PR → wait approval → merge → `bd close <child-id>` |
| Epic complete | All children closed → merge epic PR → `bd close <epic-id>` → `bd dolt push` |
| Worktree | `bd worktree create .worktrees/<name> --branch <type>/<id>-<desc>` |

## Common Mistakes

- **Using `task` for everything** — use `chore` for maintenance, `feature` for new capabilities
- **Using `bd dep add` for parent-child** — use `bd create --parent <epic-id>` instead; gets dot-notation ID automatically
- **Branching child from master** — child branches come from their epic's branch
- **Committing `issues.jsonl`** — it's a passive export; don't include it in workflow commits
- **Working without a beads issue** — create the issue first; use `bd wisp` if it's truly throwaway
- **Branch without issue ID** — rename with `git branch -m <old> <type>/<id>-<desc>`
- **Merging directly to master** — always create a PR and wait for human review/approval first
- **Closing beads issue before PR is merged** — close the issue AFTER the PR lands and is merged
- **Leaving branches after merging** — delete with `git branch -d` immediately after the PR is merged
- **Creating a branch for out-of-repo work** — if the work product is outside the repo (skills, global settings), skip the branch; the issue tracks it, the branch doesn't add value
- **Raw `git worktree` instead of `bd worktree`** — misses beads database redirect setup

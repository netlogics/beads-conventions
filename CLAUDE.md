# beads-conventions skill

This repository contains the `beads-conventions` Claude Code skill — a git branching and issue tracking workflow built on top of [beads](https://github.com/gastownhall/beads).

## Repository Structure

- **`SKILL.md`** — the skill itself, loaded by Claude Code from `~/.claude/skills/beads-conventions/`
- **`README.md`** — human-facing description, rationale, and fair warning

## Working on the Skill

Edit `SKILL.md` directly in this repo. After editing, sync the installed copy:

```bash
cp SKILL.md ~/.claude/skills/beads-conventions/SKILL.md
```

Then commit and push:

```bash
git add SKILL.md README.md
git commit -m "..."
git push
```

## Installed Location

Claude Code loads skills from `~/.claude/skills/`. The installed copy lives at:

```
~/.claude/skills/beads-conventions/SKILL.md
```

Keep this in sync with the repo — the repo is the source of truth.

## Publishing Changes

```bash
git push origin master
```

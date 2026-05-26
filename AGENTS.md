# Agent Instructions

This repo contains a Claude Code skill (`model-picker`) that recommends the right model + thinking level for coding tasks in Claude Code.

## Repo structure

```
SKILL.md          ← the skill definition (edit this)
evals/evals.json  ← evaluation scenarios
README.md
AGENTS.md
```

## Making changes

Edit `SKILL.md` directly. The file has a YAML frontmatter block (name, description) followed by the skill body in Markdown. The `description` field controls when the skill auto-triggers — keep it precise.

## Installing / updating locally

The skill lives in `~/.claude/skills/model-picker/SKILL.md`. To apply changes from this repo:

```bash
cp SKILL.md ~/.claude/skills/model-picker/SKILL.md
```

Restart Claude Code (or open a new session) for changes to take effect.

First-time install:

```bash
mkdir -p ~/.claude/skills/model-picker
cp SKILL.md ~/.claude/skills/model-picker/SKILL.md
```

## Pushing updates to GitHub

After editing `SKILL.md`:

```bash
git add SKILL.md
git commit -m "Update skill: <description of change>"
git push
```

# claude-code-model-picker

A Claude Code skill that recommends the right model + thinking level for your current coding task.

> **Note:** This is a Claude Code skill (for the CLI / IDE). If you're looking for a model picker for general chat and writing on claude.ai, see [`clauude-model-picker`](https://github.com/slaymaker1907/slaymaker1907-claude).

## What it does

When invoked (or triggered automatically), it outputs a terse recommendation:

```
Recommendation: Sonnet 4.6 — high
Why: Standard multi-file debugging — Sonnet's daily-driver sweet spot.
Fallback (cheaper): Sonnet 4.6 — medium, if the bug turns out to be shallow.
Level: If already at high or above: no change needed. If at medium: bump up.
```

Covers Sonnet 4.6 (low through max) and Opus 4.7, with guidance on cost/power trade-offs, cache-aware switching, and the Opus-to-plan → Sonnet-to-execute handoff. Haiku is not recommended — Sonnet low is a better choice for lightweight tasks.

## Installation

Claude Code skills are installed locally by copying the skill directory into `~/.claude/skills/`:

```bash
# Clone or download this repo, then:
mkdir -p ~/.claude/skills/model-picker
cp SKILL.md ~/.claude/skills/model-picker/SKILL.md
```

Restart Claude Code and the skill will appear in your available skills list.

## Updating

After pulling changes from this repo:

```bash
cp SKILL.md ~/.claude/skills/model-picker/SKILL.md
```

Then restart Claude Code (or open a new session).

## Usage

Type `/model-picker` in Claude Code, or just ask "what model should I use?" — the skill also self-triggers when it detects repeated tool-loop failures or plan/implementation drift.

## Files

- `SKILL.md` — the skill definition
- `evals/evals.json` — evaluation scenarios used during development
- `AGENTS.md` — instructions for editing and maintaining this skill

# claude-code-model-picker

A Claude Code skill that recommends the right model + thinking level for your current coding task.

> **Note:** This is a Claude Code skill (for the CLI / IDE). If you're looking for a model picker for general chat and writing on claude.ai, see [`clauude-model-picker`](https://github.com/slaymaker1907/slaymaker1907-claude).

## What it does

When invoked (or triggered automatically), it outputs a terse recommendation:

```
Recommendation: Sonnet 4.6 — high
Why: Standard multi-file debugging — Sonnet's daily-driver sweet spot.
Fallback (cheaper): Sonnet 4.6 — medium, if the bug turns out to be shallow.
```

It covers Haiku 4.5, Sonnet 4.6, and Opus 4.7 across all thinking levels, with guidance on cost/power trade-offs, context window limits, and the Opus-to-plan → Sonnet-to-execute handoff pattern.

## Installation

Claude Code skills are installed locally by copying the skill directory into `~/.claude/skills/`:

```bash
# Clone or download this repo, then:
cp -r model-picker ~/.claude/skills/
```

Or manually: create `~/.claude/skills/model-picker/SKILL.md` and paste in the contents of [`SKILL.md`](SKILL.md).

Restart Claude Code and the skill will appear in your available skills list.

## Usage

Type `/model-picker` in Claude Code, or just ask "what model should I use?" — the skill also self-triggers on model-mismatch signals (burning thinking on trivial edits, repeated tool-loop failures, user comments about cost or latency).

## Files

- `SKILL.md` — the skill definition
- `evals/evals.json` — evaluation scenarios used during development

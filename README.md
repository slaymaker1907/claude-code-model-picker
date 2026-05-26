# claude-code-model-picker

A Claude Code skill that recommends the right model + thinking level for your current coding task.

## What it does

When invoked (or triggered automatically), it outputs a terse recommendation:

```
Recommendation: Sonnet 4.6 — high
Why: Standard multi-file debugging — Sonnet's daily-driver sweet spot.
Fallback (cheaper): Sonnet 4.6 — medium, if the bug turns out to be shallow.
```

It covers Haiku 4.5, Sonnet 4.6, and Opus 4.7 across all thinking levels, with guidance on cost/power trade-offs, context window limits, and the Opus-to-plan → Sonnet-to-execute handoff pattern.

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```
~/.claude/skills/model-picker/SKILL.md
```

Optionally copy `evals/evals.json` alongside it for use with the skill-creator eval framework.

## Usage

Type `/model-picker` in Claude Code, or just ask "what model should I use?" — the skill self-triggers on model-mismatch signals (burning thinking on trivial edits, repeated tool-loop failures, user comments about cost/latency).

## Files

- `SKILL.md` — the skill definition
- `evals/evals.json` — evaluation scenarios used during development

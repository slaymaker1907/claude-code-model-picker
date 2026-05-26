---
name: model-picker
description: Recommend the right Claude Code model + thinking level (Sonnet 4.6 or Opus 4.7) for the current coding task. Use whenever the user asks "what model should I use", "is this the right model", mentions `/model`, complains about cost / latency / quality of responses, OR when you (Claude) notice the active model is mismatched — e.g., hitting repeated tool-loop failures and losing the plot on a complex multi-file change. Self-trigger proactively on those signals; don't wait to be asked. Output a single recommendation with a brief justification — the user configures via `/model`.
---

# Model Picker

Pick one model + thinking level for the task at hand. Be terse: a recommendation, a one-line justification, and an optional cheaper fallback. **Do not run `/model`** — the user configures it themselves.

## Models in scope (Claude Code)

| Model | Thinking levels | Input / Output ($/MTok) | Context | Max output |
|---|---|---|---|---|
| Haiku 4.5 ⚠️ | *(single mode — no thinking dial)* | $1 / $5 | **200k** | 64k |
| Sonnet 4.6 | low, medium, high, max | $3 / $15 | 1M | 64k |
| Opus 4.7 | low, medium, high, **xhigh**, max | $5 / $25 | 1M | 128k |

`xhigh` exists **only** on Opus 4.7. Haiku has no thinking-level setting in Claude Code.

## Power ranking (weakest → strongest)

1. Haiku 4.5 *(not recommended — see selection guidelines)*
2. Opus 4.7 — low *(thinking-starved; underperforms a thinking Sonnet on agentic loops)*
3. Sonnet 4.6 — low
4. Sonnet 4.6 — medium
5. Opus 4.7 — medium
6. Sonnet 4.6 — high
7. Sonnet 4.6 — max
8. Opus 4.7 — high
9. Opus 4.7 — xhigh
10. Opus 4.7 — max

Power and cost don't move in lockstep — a high-effort Sonnet beats a low-effort Opus, because agentic work needs thinking headroom that Opus-low refuses to spend.

## Cost ranking (cheapest → most expensive)

Relative multipliers vs. a non-thinking Haiku session = 1x. Thinking tokens bill at the **output** rate (5x input), so higher effort levels scale superlinearly on dense tool loops.

| Tier | ~Multiplier |
|---|---|
| Haiku | 1x |
| Sonnet — low | 3x |
| Sonnet — medium | 4x |
| Opus — low | 5x |
| Sonnet — high | 6x |
| Opus — medium | ~7x *(estimate, less commonly used)* |
| Sonnet — max | 10x |
| Opus — high | 12x |
| Opus — xhigh | 20x |
| Opus — max | 40x |

Approximate — actual burn depends on how much the model chooses to think.

## Switching costs

Cache is per model ID. A `/model` switch invalidates **everything** — system prompt, tool definitions, and message history — all rewritten at the 1.25× cache-write surcharge. A thinking-level-only change (same model, different level) is meaningfully cheaper: system prompt and tool *definitions* stay warm; only message history is rewritten. That advantage is largest early in a session (system+tools dominate context) and shrinks as tool-call results accumulate in message history.

**When switching models is fine:**
- **Small context (early session, few turns):** switch freely — the absolute cost is trivial regardless of how many turns you plan.
- **Model demonstrably failing:** repeated loop errors, wrong outputs, stuck retries → switch regardless of context size. Failed thinking tokens bill at 5× the input rate; a handful of failed turns can exceed the entire switch penalty.
- **Large context + committing to many turns on the new model:** the cache write amortizes across the session.

**When to use a fresh thread instead:** Large context + only need the new model for 1–2 turns (e.g. one Opus planning pass). Open a fresh thread with a context summary, get the output, paste it back as plain text.

**Before recommending a model switch:** always check first whether cranking the current model's thinking level higher would suffice. Same-model thinking bumps preserve most cached state and are significantly cheaper.

## Context windows

- **Haiku 4.5: 200k tokens.** Disqualifies Haiku for big-codebase sweeps or huge log dumps.
- **Sonnet 4.6: 1M tokens.**
- **Opus 4.7: 1M tokens.**

If task description + already-loaded context clearly exceeds 200k, Haiku is off the table even for mechanical work.

## Selection guidelines

**Haiku 4.5 — ⚠️ Not recommended.** Despite its low cost, Haiku produces noticeably weaker results that require significantly more back-and-forth to correct — the correction overhead erases the cost savings. It also requires manual user approval for every tool call, compounding the friction. **Use Sonnet 4.6 — low instead** for any task you'd consider Haiku for. Sonnet-low is nearly as cheap, far more reliable, and doesn't require per-tool approval.

**Sonnet 4.6 (low / medium / high / max)** — *"Sonnet for the work."* The daily workhorse for full-time coding:
- `low` — mechanical one-shot tasks: grep sweeps, throwaway scripts, syntax checks, simple lookups. Covers everything Haiku was intended for, without the quality issues or approval friction.
- `medium` — simple feature work, light bug fixes, routine edits in a known codebase.
- `high` — general implementation, interactive CLI sessions, normal debugging. Sensible default.
- `max` — complex multi-file refactors, dense runtime debugging, tricky edge-case test writing.

**Opus 4.7 (high / xhigh / max)** — *"Opus for the plan."* Architectural work:
- `high` — planning, foreign-language / custom-grammar parsing without docs, solid design work.
- `xhigh` — deep cross-file analysis, sweeping structural changes, dependency mapping.
- `max` — peak architectural reasoning across very large (1M-token) codebases.

A common efficient pattern: use Opus at `high`+ to draft the plan, then drop to Sonnet to execute the edits.

**Avoid Opus on `low`** — it minimizes thinking and consistently loses to a thinking Sonnet on agentic loops while costing more per token.

## When to self-trigger this skill

Auto-trigger **only on upgrade signals** — cases where the current model is clearly too weak for the task. Do not auto-trigger on downgrade/overpower signals: the skill cannot verify the current thinking level, so those signals are unreliable and produce false positives.

**Upgrade signals (auto-trigger):**
- Repeated tool-call failures or retries on the same operation.
- Losing the thread across files in a multi-file change.
- Plan/implementation drift — code doesn't match the stated intent.

**Downgrade signals (user-invoked only):** Do not self-trigger for overpower detection. The skill cannot confirm the current thinking level, so it cannot reliably tell whether visible thinking time is "overkill" or appropriate. Let the user invoke explicitly if they want a downgrade recommendation.

**Anti-loop guard:** Invoke this skill **at most once per task segment.** Do not re-invoke on the next turn after making a recommendation. Only trigger again if the task type has materially changed or if the previous recommendation clearly hasn't resolved the issue after several turns. Repeated invocations add their own token cost and can create a recommendation loop.

## Classification cheat sheet

| Task signal | Recommendation |
|---|---|
| grep across repo, throwaway script, one-shot regex | Sonnet — low |
| Routine feature, single-file bug fix, known patterns | Sonnet — medium or high |
| Multi-file refactor, tricky debugging, edge-case tests | Sonnet — max |
| "Design …", "how should I architect …", `/create-plan` | Opus 4.7 — high or xhigh |
| Sweeping changes across 1M+ token codebases, foreign grammar | Opus 4.7 — xhigh or max |
| Plan handoff to execution | Opus to plan → Sonnet to execute |
| Current model struggling, session is long/tool-heavy | Try same model at higher thinking level before switching |

## Output format

When invoked, produce **exactly** this shape — nothing more:

```
Recommendation: <Model> — <level>
Why: <1–2 sentences tying the task to the choice>
Fallback (cheaper): <Model> — <level>, if <condition>   [optional]
Switch: in-place | fresh thread — <one-line rationale>  [only for cross-model moves; omit for same-model level changes]
Level: <decision tree or low-context note>              [always include; see rules below]
Ask: <one clarifying question>                          [only if genuinely blocked]
```

**`Switch:` rules** (cross-model recommendations only):
- `in-place` — context is small (early session), OR model is demonstrably failing, OR committing to many turns on the new model.
- `fresh thread` — large context + only need the new model briefly (1–2 turns). Note what to summarize and paste.
- Omit entirely for same-model thinking-level adjustments.

**`Level:` rules** (always include — the skill does not know the current thinking level):
- **Small context / early session:** "Context is small — switching is cheap. Just apply the recommendation."
- **Large context, cross-model move:** omit the tree (Switch line covers it).
- **Same-model thinking-level adjustment, any context size:** include a 2–3 branch tree, e.g.:
  > "If already at `high` or above: no change needed. If at `medium`: bump to `high`. If at `low`: jump to `high`."

**When recommending Opus 4.7 at high/xhigh/max**, the `Fallback` line should usually surface the *plan → execute* handoff rather than a cheaper Opus level:

> `Fallback (cheaper): Sonnet 4.6 — high once the plan is set, to execute the edits at ~3x lower cost.`

Don't paste the ranking tables. Don't lecture. The user reads the recommendation and runs `/model` themselves.

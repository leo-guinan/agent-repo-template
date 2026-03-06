# MODEL_REQUIREMENTS.md — Minimum Viable Model Guide

> **What model do you actually need for each capability?**
> This file helps operators choose models and estimate costs before deploying.
> Fill in the ACTUAL column as you run the agent and observe what works.

---

## Task → Model Map

| Task | Min Viable Model | Recommended | Cost/call (est.) | Notes |
|------|-----------------|-------------|-----------------|-------|
| Heartbeat check (simple) | gpt-4.1-nano | gpt-4.1-nano | ~$0.001 | Cheap, fast, adequate for status checks |
| Content generation | claude-3-haiku | claude-3-haiku | ~$0.005 | Good enough for social posts, summaries |
| Analysis + reasoning | claude-3-sonnet | claude-3-sonnet | ~$0.02 | Most tasks land here |
| Long-context synthesis | claude-3-sonnet | claude-3-sonnet | ~$0.05 | Memory-heavy tasks |
| Complex judgment | claude-sonnet-4 | claude-sonnet-4 | ~$0.10 | Architecture decisions, edge cases |
| Critical / novel | claude-opus-4 | claude-opus-4 | ~$0.50 | Use sparingly — when it matters |

*Update with your actual task categories and observed quality thresholds.*

---

## Provider Config

```
# Cheapest / fastest (simple tasks)
DEFAULT_MODEL=openai/gpt-4.1-nano

# Balanced (most tasks)
REASONING_MODEL=anthropic/claude-3-haiku

# Full capability (important tasks)
FULL_MODEL=anthropic/claude-sonnet-4

# Override per-run: node run.mjs --model anthropic/claude-opus-4
```

---

## Daily Cost Estimate

Fill in after first week of operation:

| Scenario | Calls/day | Avg model | Est. cost/day |
|----------|-----------|-----------|---------------|
| Heartbeat only (24/day) | 24 | nano | ~$0.02 |
| Heartbeat + active work | 50 | mixed | ~$0.50 |
| Heavy usage | 200 | mixed | ~$2.00 |

---

## "Can Nano Do It?" Test

Before upgrading the model, test with the cheapest first:

1. Run the task with `gpt-4.1-nano` 3 times
2. Rate the output: good / acceptable / inadequate
3. If inadequate: step up one tier, repeat
4. Document the minimum that produced acceptable output

*Most heartbeats and status checks run fine on nano. Most reasoning tasks need at least haiku. Judgment calls need sonnet. Opus is for when the other models noticeably fail.*

---

## Claude Code / Amp Mode

When running via Claude Code or Amp (interactive terminal agents), model selection is handled by the tool, not this config. These modes use the full model by default — appropriate for interactive use but expensive for automation. Use API mode for scheduled/headless tasks.

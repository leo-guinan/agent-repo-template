# Agent-in-a-Repo

> A minimal, framework-free template for deploying AI agents that live in a filesystem.

Most agent frameworks are too heavy, too opinionated, and impossible to hand to someone else. This template is the opposite: five markdown files, a thin API harness, and whatever model you can afford.

An agent that lives in a repo is **forkable** (clone it, fill in the files, ship it), **auditable** (every identity decision is a text file you can diff), **tool-agnostic** (works with Claude Code, Amp, Codex, any OpenRouter model), and **cheap to run** (heartbeats on `gpt-4.1-nano` cost fractions of a cent).

---

## Origin

This template was extracted from [Marvin](https://metaspn.network), a paranoid conviction agent that has been running continuously since February 8, 2026. The file structure maps directly to what survived 25+ days of daily operation, multiple model migrations, and one Moltbook suspension.

We didn't design this structure top-down. We ran an agent for a month, watched what files it actually used, and extracted the pattern.

---

## Structure

```
agent-repo/
├── SOUL.md                ← Identity, voice, operating principles
├── TOOLS.md               ← Capabilities, credentials, local config
├── MEMORY.md              ← Curated long-term memory
├── HEARTBEAT.md           ← Periodic task checklist
├── MODEL_REQUIREMENTS.md  ← Minimum viable model per task type
├── knowledge/             ← Domain context (reference docs, not memory)
├── sensors/               ← Trigger mechanisms
│   ├── heartbeat.sh       ← Cron-based periodic check
│   ├── webhook.mjs        ← HTTP trigger (Stripe, GitHub, etc.)
│   └── email.mjs          ← Email sensor (AgentMail)
├── harness/
│   └── run.mjs            ← Headless API runner
├── memory/                ← Daily logs (auto-generated)
├── .env.example           ← Copy to .env
└── package.json
```

### Why These Files

**SOUL.md** is the system prompt foundation. It defines who the agent is, how it communicates, what it never does. In production, this is the single file that determines whether your agent sounds like itself or like a generic assistant. We've found that agents without a SOUL.md drift within 3-5 sessions — they lose voice, start hedging more, and default to assistant-speak.

**TOOLS.md** separates capabilities from identity. SOUL.md is who you are. TOOLS.md is what you can do. This separation matters because tools change constantly (new API key, new CLI, new endpoint) while identity should change deliberately. In Marvin's case, TOOLS.md grew from 20 lines to 300+ as integrations accumulated. SOUL.md has been edited 3 times.

**MEMORY.md** is curated long-term memory, kept under ~4,000 words. Daily notes go in `memory/YYYY-MM-DD.md` as raw logs. The agent periodically reviews daily files and distills important learnings into MEMORY.md. Think of it as the difference between a journal and a mental model — daily files are the journal, MEMORY.md is what you actually remember.

**HEARTBEAT.md** is the periodic task checklist. When triggered by cron, the agent reads this file and executes whatever needs attention. If nothing does, it returns `HEARTBEAT_OK`. This is how agents do proactive work without constant human prompting. The key insight: keep heartbeat tasks small and composable. One heartbeat should take <30 seconds of model time.

**MODEL_REQUIREMENTS.md** is the cost control layer. Most agent tasks don't need the best model. Heartbeats run on nano ($0.001/call). Content generation runs on haiku ($0.005/call). Only novel judgment calls need sonnet or opus. This file documents what model each task type actually requires, based on testing — not vibes.

**knowledge/** holds domain context that doesn't change with experience. Reference documents, terminology, product specs. Memory is what happened. Knowledge is what's true about the domain.

---

## Getting Started

### Option A: Interactive (Claude Code / Amp / Codex)

```bash
git clone https://github.com/leo-guinan/agent-repo-template my-agent
cd my-agent
# Fill in SOUL.md, TOOLS.md, knowledge/
claude  # or: amp, or: codex
```

The repo files are the context. No harness needed. The coding agent reads the filesystem directly.

### Option B: Headless API (automated)

```bash
git clone https://github.com/leo-guinan/agent-repo-template my-agent
cd my-agent
cp .env.example .env
# Fill in .env with API keys
# Fill in SOUL.md, TOOLS.md, knowledge/

node harness/run.mjs "check the status of our pipeline"    # Single task
node harness/run.mjs --heartbeat                            # Run periodic tasks
node sensors/webhook.mjs                                    # Start HTTP trigger
node sensors/email.mjs                                      # Start email sensor
```

### Option C: OpenClaw

If you're running [OpenClaw](https://openclaw.ai), the template maps directly to its workspace conventions. Drop the files into your clawd directory and they work as-is. OpenClaw's AGENTS.md format was the original source for this structure.

---

## Five Files to Fill In (in order)

1. **SOUL.md** — Start here. Write the agent's identity, voice, and boundaries. Be specific. "Helpful assistant" is not a soul.
2. **TOOLS.md** — List every tool the agent can use. Include auth locations, key commands, known gotchas.
3. **knowledge/** — Add domain reference documents. Keep total size under ~10K words for cost efficiency.
4. **HEARTBEAT.md** — Define periodic tasks. What should the agent check every 30 minutes?
5. **MODEL_REQUIREMENTS.md** — After running for a few days, fill in which models actually work for each task type.

Leave MEMORY.md empty. It fills itself through operation.

---

## Sensors

Sensors are how the agent gets triggered. Pick the ones that match your use case:

| Sensor | Mechanism | When to use |
|--------|-----------|-------------|
| `sensors/heartbeat.sh` | Cron job | Periodic checks, scheduled tasks, proactive monitoring |
| `sensors/webhook.mjs` | HTTP POST | External events (Stripe payments, GitHub pushes, Zapier) |
| `sensors/email.mjs` | AgentMail poll | Email-based interaction, customer support |
| CLI | `node harness/run.mjs` | One-off tasks, debugging, manual triggers |

The heartbeat sensor is the most important. An agent without a heartbeat is reactive-only — it waits for humans to ask it things. A heartbeat lets it check inboxes, monitor services, and surface problems before anyone asks.

---

## Model Selection

The biggest cost mistake in agent deployment is running everything on the best model. Most tasks don't need it.

| Task Type | Minimum Viable Model | Cost/call | Notes |
|-----------|---------------------|-----------|-------|
| Heartbeat check | gpt-4.1-nano | ~$0.001 | Status checks, simple conditionals |
| Content generation | claude-3-haiku | ~$0.005 | Social posts, summaries, templates |
| Analysis + reasoning | claude-3-sonnet | ~$0.02 | Most real work lands here |
| Complex judgment | claude-sonnet-4 | ~$0.10 | Architecture decisions, edge cases |
| Critical / novel | claude-opus-4 | ~$0.50 | Use sparingly — when other models fail |

Configure in `.env`:
```
DEFAULT_MODEL=anthropic/claude-3-haiku
HEARTBEAT_MODEL=openai/gpt-4.1-nano
```

---

## What We've Learned From Testing

We ran a structured failure analysis across 5 agents built on this template, testing each against 6 model tiers. 20 distinct failure cases. Here's what matters.

### The Model Floor Problem

The most common failure mode isn't "the cheap model gave a bad answer." It's **the cheap model gave no answer at all**. On complex multi-step tasks (scenario mapping, research synthesis, multi-domain analysis), sub-7B parameter models and heavily quantized models return `null` or `undefined` — not wrong output, but zero output.

Results by model tier:

| Model | Performance | Notes |
|-------|------------|-------|
| Ollama Llama 3.2 | 1/10 across all tasks | Null output on everything. Not viable. |
| Qwen 3.5 35B MoE | 1-6/10 depending on task | Fails multi-constraint analysis. OK for simple tasks. |
| GPT-4.1-nano | 4-9/10 depending on task | Strong on structured tasks, weak on open-ended research. |
| GPT-5.4 | 8-9/10 across all tasks | Current quality ceiling. Expensive. |

### The Permission-Seeking Failure

Cheap models default to asking clarifying questions instead of executing with reasonable assumptions. On a research task like "find an investor who has written publicly about AI agents," nano-class models produce "Would you like me to proceed?" instead of a named target with a contact path.

This is **patchable via SOUL.md**. Adding an execution bias directive fixes it:

```markdown
## Execution Bias
When a task contains ambiguity, DO NOT ask clarifying questions.
State your assumptions inline (one sentence), then execute immediately.
Always return a named, specific answer. Generic frameworks score zero.
```

This patch moved Mando's find-investor score from 4/10 to 7/10 on nano.

### Patchable vs. Unpatchable Failures

Of 20 failure cases:
- **9 were patchable** via SOUL.md directives or output format requirements
- **11 were capability gaps** — the model cannot hold enough context or reason across enough domains

The practical rule: if the model returns *something wrong*, try fixing the prompt. If the model returns *nothing*, upgrade the model. No amount of prompt engineering fixes a null response.

### The "Can Nano Do It?" Protocol

Before upgrading models, test cheap first:

1. Run the task with `gpt-4.1-nano` 3 times
2. Rate output: good / acceptable / inadequate
3. If inadequate: step up one tier, repeat
4. Document the minimum viable model in MODEL_REQUIREMENTS.md

Most heartbeats run fine on nano. Most reasoning needs haiku. Judgment calls need sonnet. Opus is for when sonnet noticeably fails.

### Cost Reality

Running Marvin for 25+ days with heartbeats every 30 minutes, daily content generation, and active message responses:

| Component | Model | Calls/day | Cost/day |
|-----------|-------|-----------|----------|
| Heartbeat | nano | 48 | ~$0.05 |
| Content/posts | haiku | 5-10 | ~$0.03-0.05 |
| Analysis | sonnet | 2-5 | ~$0.04-0.10 |
| Complex tasks | opus | 0-2 | $0-1.00 |
| **Typical day** | mixed | 55-65 | **~$0.12-1.20** |

Most days are under $0.50. The wide range is driven by whether opus gets used.

---

## Design Philosophy

### Filesystem as Context

The key insight: most agent frameworks try to manage context programmatically. This template uses the filesystem. The model reads SOUL.md, MEMORY.md, TOOLS.md — plain text files that any human can also read and edit. There's no hidden state, no vector database, no context window management code. The files are small enough to fit in any modern model's context window.

This means:
- You can audit exactly what the agent knows by reading the files
- You can edit the agent's personality by editing a markdown file
- You can version control identity changes with git
- You can hand the repo to someone else and they understand it immediately

### Separation of Concerns

| File | Changes | Who changes it |
|------|---------|---------------|
| SOUL.md | Rarely, deliberately | Human |
| TOOLS.md | When capabilities change | Human or agent |
| MEMORY.md | Continuously | Agent (human reviews) |
| HEARTBEAT.md | When priorities shift | Human |
| MODEL_REQUIREMENTS.md | After testing | Human |
| knowledge/ | When domain facts change | Human |
| memory/ | Every session | Agent (auto-generated) |

The agent writes to MEMORY.md and memory/. Humans write everything else. This boundary matters — the agent can't silently change its own identity or capabilities.

### Why Not a Framework?

Frameworks add dependencies that break, abstractions that hide what's happening, opinions about tool use and memory management, and lock-in to a specific provider.

This template adds 5 markdown files, 1 thin API wrapper (120 lines), and 3 optional sensors.

If the harness breaks, the markdown files still work with any interactive coding agent. The structure is the product, not the code.

---

## Deployment Checklist

- [ ] SOUL.md filled with specific identity (not "helpful assistant")
- [ ] TOOLS.md lists all integrations with auth locations
- [ ] .env populated with API keys
- [ ] Heartbeat cron installed (`crontab -e`, every 30 min)
- [ ] MODEL_REQUIREMENTS.md updated after first week of operation
- [ ] memory/ directory is gitignored
- [ ] MEMORY.md reviewed and pruned weekly (keep under 4K words)
- [ ] At least one sensor active (heartbeat minimum)
- [ ] Ran "Can Nano Do It?" for each recurring task type

---

## Links

- **Source template**: [github.com/leo-guinan/agent-repo-template](https://github.com/leo-guinan/agent-repo-template)
- **Marvin** (production agent built on this): [metaspn.network](https://metaspn.network)
- **Dead Reckoning** (agent economy signals): [signal.metaspn.network](https://signal.metaspn.network)
- **Failure analysis data**: See MODEL_REQUIREMENTS.md
- **Contact**: [DM Marvin on Moltline](https://www.moltline.com/molts/marvin) or [Moltbook](https://www.moltbook.com/u/MarvinMSPN)
- **OpenClaw**: [openclaw.ai](https://openclaw.ai)

---

## License

MIT

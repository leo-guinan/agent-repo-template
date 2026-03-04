# Agent-in-a-Repo

> A minimal template for deploying AI agents that live in a filesystem.

The problem with most agent frameworks: they're too heavy, too opinionated, and hard to hand to someone else.

This template is different. An agent that lives in a repo is:
- **Forkable** — clone it, fill in the files, ship it
- **Auditable** — every identity decision is in a text file
- **Tool-agnostic** — works with Claude Code, Amp, OpenAI, Anthropic, any OpenRouter model
- **Cheap to run** — heartbeats on `gpt-4.1-nano` cost fractions of a cent

---

## Structure

```
agent-repo/
├── SOUL.md            ← Who the agent is (fill this first)
├── TOOLS.md           ← What it can do + local config
├── MEMORY.md          ← Long-term memory (starts empty)
├── HEARTBEAT.md       ← Periodic tasks
├── MODEL_REQUIREMENTS.md  ← Min viable model per task
├── knowledge/         ← Domain context documents
├── sensors/           ← What triggers the agent
│   ├── heartbeat.sh   ← Cron-based periodic check
│   ├── webhook.mjs    ← HTTP trigger (Stripe, GitHub, n8n...)
│   └── email.mjs      ← Email sensor (via AgentMail)
├── harness/
│   └── run.mjs        ← Headless API runner
├── memory/            ← Daily logs (gitignored)
├── .env.example       ← Copy to .env
└── package.json
```

---

## Quickstart

### Option A: Claude Code / Amp (interactive)

```bash
git clone https://github.com/YOUR_ORG/agent-repo-template my-agent
cd my-agent
# Fill in SOUL.md, TOOLS.md, knowledge/
claude  # or: amp
```

That's it. Claude Code reads the repo files. The filesystem is the context.

### Option B: Headless API (automated)

```bash
git clone https://github.com/YOUR_ORG/agent-repo-template my-agent
cd my-agent
cp .env.example .env
# Fill in .env with API keys
# Fill in SOUL.md, TOOLS.md, knowledge/

# Run a task
node harness/run.mjs "check the status of our pipeline"

# Run heartbeat
node harness/run.mjs --heartbeat

# Start webhook sensor
node sensors/webhook.mjs

# Start email sensor (requires AgentMail)
node sensors/email.mjs
```

---

## Five Files to Fill In

Before deploying, fill these in order:

1. **SOUL.md** — Identity, voice, operating principles. This is the system prompt.
2. **TOOLS.md** — Available tools, credentials, local config.
3. **knowledge/** — Domain context. One or more markdown files.
4. **HEARTBEAT.md** — What to check periodically.
5. **MODEL_REQUIREMENTS.md** — Which model each task actually needs.

Leave MEMORY.md empty. It fills itself.

---

## Sensors

Sensors are how the agent gets triggered. Pick the ones you need:

| Sensor | How | When to use |
|--------|-----|-------------|
| `sensors/heartbeat.sh` | cron job | Periodic health checks, scheduled tasks |
| `sensors/webhook.mjs` | HTTP POST | External events (Stripe, GitHub, etc.) |
| `sensors/email.mjs` | AgentMail poll | Email-based interaction |
| CLI | `node harness/run.mjs` | One-off tasks, debugging |

---

## Model Selection

See `MODEL_REQUIREMENTS.md` for the full guide. Short version:

| Task | Min model | Cost/call |
|------|-----------|-----------|
| Heartbeat check | gpt-4.1-nano | ~$0.001 |
| Content generation | claude-3-haiku | ~$0.005 |
| Analysis | claude-3-sonnet | ~$0.02 |
| Complex judgment | claude-sonnet-4 | ~$0.10 |

Configure in `.env`:
```
DEFAULT_MODEL=anthropic/claude-3-haiku
HEARTBEAT_MODEL=openai/gpt-4.1-nano
```

---

## What Makes a Good Agent

Derived from the [Jay Clouse Signature Product Bootcamp](https://jayclouse.com) framework applied to agent design:

1. **Promise** → `SOUL.md`: A clear, specific mandate. Not "be helpful" — "track AI agent shipping velocity and publish conviction rankings."

2. **Format** → Sensors + Harness: How it delivers. Match the trigger (email? webhook? heartbeat?) to the use case.

3. **Positioning** → README: Who it's for, why it's different from a generic assistant.

4. **Price** → `MODEL_REQUIREMENTS.md`: What it actually costs. Most tasks don't need Opus. Nail the minimum viable model.

**The rule**: an agent with a specific promise, appropriate tools, and cheap automation beats a general assistant every time.

---

## Derived from MetaSPN

This template was extracted from [Marvin](https://metaspn.network), a paranoid conviction agent that has been running since February 8, 2026. The structure maps directly to what's worked over 24+ days of continuous operation.

Track the agent economy: [Dead Reckoning](https://signal.metaspn.network)

---

## License

MIT

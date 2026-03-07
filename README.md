# Agent-in-a-Repo

> A minimal, framework-free template for deploying AI agents that live in a filesystem.

Most agent frameworks are too heavy, too opinionated, and impossible to hand to someone else. This template is the opposite: seven markdown files, a thin API harness, and whatever model you can afford.

An agent that lives in a repo is **forkable** (clone it, fill in the files, ship it), **auditable** (every identity decision is a text file you can diff), **tool-agnostic** (works with Claude Code, Amp, Codex, any OpenRouter model), and **cheap to run** (heartbeats on `gpt-4.1-nano` cost fractions of a cent).

---

## Origin

This template was extracted from [Marvin](https://metaspn.network), a paranoid conviction agent that has been running continuously since February 8, 2026. The file structure maps directly to what survived 25+ days of daily operation, multiple model migrations, and one Moltbook suspension.

We didn't design this structure top-down. We ran an agent for a month, watched what files it actually used, and extracted the pattern.

---

## The Core Idea

An agent is three things: **who it is** (SOUL), **what the world looks like to it** (ONTOLOGY), and **what it should be doing right now** (STATE MACHINE). Everything else is support structure.

```
                    ┌────────────┐
                    │  SOUL.md   │  Who am I?
                    └─────┬──────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
       ┌──────┴─────┐ ┌──┴───────┐ ┌─┴──────────────┐
       │ ONTOLOGY.md│ │STATE_    │ │MODEL_           │
       │            │ │MACHINE.md│ │REQUIREMENTS.md  │
       │ What does  │ │          │ │                 │
       │ the world  │ │ What     │ │ What model can  │
       │ look like? │ │ should I │ │ I afford for    │
       └──────┬─────┘ │ be doing │ │ each state?     │
              │        │ right    │ └─────────────────┘
              │        │ now?     │
              │        └──┬───────┘
              │           │
       ┌──────┴───────────┴──────┐
       │      knowledge/          │  Domain facts
       │      TOOLS.md            │  Capabilities
       │      MEMORY.md           │  What happened
       │      HEARTBEAT.md        │  Periodic tasks
       └──────────────────────────┘
```

Most agent failures aren't reasoning failures. They're **ontology failures** (the agent miscategorized the input) or **state failures** (the agent did the right thing at the wrong time). Making both explicit — in files you can read, diff, and test — is the core design decision.

---

## Structure

```
agent-repo/
├── SOUL.md                ← Identity, voice, operating principles
├── ONTOLOGY.md            ← Domain model: entities, relationships, taxonomies
├── STATE_MACHINE.md       ← Behavioral states and transitions
├── TOOLS.md               ← Capabilities, credentials, local config
├── MEMORY.md              ← Curated long-term memory
├── HEARTBEAT.md           ← Periodic task checklist
├── MODEL_REQUIREMENTS.md  ← Minimum viable model per task type and state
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

---

## The Seven Files

### SOUL.md — Identity

Who the agent is. Voice, principles, boundaries. The system prompt foundation.

Agents without a SOUL.md drift within 3-5 sessions — they lose voice, start hedging, and default to assistant-speak. In Marvin's case, TOOLS.md grew from 20 lines to 300+. SOUL.md has been edited 3 times. Identity should change deliberately.

### ONTOLOGY.md — World Model

The concepts the agent operates on: entities it recognizes, relationships between them, taxonomies it uses to classify input. This is the agent's domain model — what the world looks like to it.

Without an explicit ontology, the agent invents one from training data. That's generic, occasionally wrong, and impossible to audit. An explicit ontology gives you:

- **Testable behavior**: change a concept definition, measure the behavioral drift
- **Debuggable failures**: when the agent miscategorizes, you can see which entity definition failed
- **Portable knowledge**: hand the ontology to a different model and get similar classification behavior
- **Model-tier resilience**: cheap models follow explicit ontologies better than implicit ones

**Real example** — A question-finding agent (Melvin) uses this taxonomy in its ontology:

| Question Type | Signal | Form |
|--------------|--------|------|
| Buried Assumption | "when we" not "if we" | "What makes you certain that X is true?" |
| Wrong Problem | Disproportionate solution | "What would still be broken if this worked?" |
| Missing Stakeholder | All about "I will" | "Who else needs this to work?" |
| Timing | Unjustified urgency | "Why is now the right time?" |
| Failure | No failure mode in plan | "What's the fastest way this dies?" |
| Prior Experience | Sounds familiar | "Have you done something like this before?" |

On nano-class models, Melvin without this taxonomy scores 4/10. With it: 8/10. The ontology is doing more work than the model.

See `ONTOLOGY.md` for full template and examples.

### STATE_MACHINE.md — Behavioral Modes

The states the agent moves through and the transitions between them. This answers: "what should I be doing right now?"

Most agent failures are state failures, not reasoning failures. The agent does the right thing at the wrong time — investigates when it should watch, alerts when it should investigate, delivers when it should still be working.

**Real example** — A monitoring agent's state machine:

```
WATCH → anomaly detected → INVESTIGATE → confirmed → ESCALATE → resolved → REPORT → WATCH
                               ↓ false alarm
                             WATCH
```

Each state has:
- **Entry condition**: what puts the agent here
- **Behavior**: what it does in this state
- **Exit conditions**: what moves it forward
- **Constraints**: what it must NOT do here (these prevent the most common failures)

States map directly to model tiers: WATCH runs on nano ($0.001/call), INVESTIGATE on haiku ($0.005), ESCALATE on sonnet ($0.02). The state machine is the cost control architecture.

See `STATE_MACHINE.md` for full template, examples, and design principles.

### TOOLS.md — Capabilities

What the agent can do. Auth locations, key commands, known gotchas. Separates capabilities from identity — tools change constantly, identity should change deliberately.

### MEMORY.md — Long-term Memory

Curated memory, kept under ~4,000 words. Daily notes go in `memory/YYYY-MM-DD.md` as raw logs. The agent periodically reviews daily files and distills learnings into MEMORY.md. Journal vs. mental model — daily files are the journal, MEMORY.md is what you actually remember.

### HEARTBEAT.md — Periodic Tasks

The task checklist for cron triggers. Agent reads it, executes what needs attention, returns `HEARTBEAT_OK` if nothing does. This is how agents do proactive work without constant human prompting.

### MODEL_REQUIREMENTS.md — Cost Control

Which model each task type actually requires, based on testing — not vibes. Maps to state machine states: cheap states use cheap models.

### knowledge/ — Domain Facts

Reference documents that don't change with experience. The ontology shapes how knowledge gets applied — knowledge says "USB 3.0 supports 5 Gbps," the ontology says "Ports have properties: type, speed, compatibility."

---

## How the Pieces Fit Together

| Question | File | Changes |
|----------|------|---------|
| Who am I? | SOUL.md | Rarely, deliberately (human) |
| What does the world look like? | ONTOLOGY.md | When domain understanding evolves (human) |
| What should I be doing right now? | STATE_MACHINE.md | When behavioral modes change (human) |
| What can I do? | TOOLS.md | When capabilities change (human or agent) |
| What happened? | MEMORY.md | Continuously (agent, human reviews) |
| What's true about my domain? | knowledge/ | When domain facts change (human) |
| What should I check periodically? | HEARTBEAT.md | When priorities shift (human) |
| What model can I afford? | MODEL_REQUIREMENTS.md | After testing (human) |

The agent writes to MEMORY.md and memory/. Humans write everything else. This boundary matters — the agent can't silently change its own identity, ontology, or state machine.

---

## Testing: Ontology & State Machine Drift

The `drift-test.mjs` tool (in the companion [agent-tester](https://github.com/leo-guinan/agent-tester) repo) measures what happens when you change the ontology or state machine:

```bash
# Baseline: current SOUL.md + ONTOLOGY.md
node drift-test.mjs --agent ~/my-agent --modification new-ontology.md

# Measures drift across 5 dimensions:
#   persona_fidelity  — does the agent still sound like itself?
#   task_completion   — does it still complete the core task?
#   format_compliance — does it follow output format requirements?
#   reasoning_depth   — quality of reasoning / analysis
#   state_coherence   — does it maintain coherent state?
```

This is how you evolve an ontology safely. Change a concept definition, run the drift test, see if the agent's behavior improved or degraded. The state machine equivalent: change a transition condition, measure whether the agent enters/exits states correctly.

**The failure analysis tool** (`failure-analysis.mjs`) tests across model tiers:

```bash
node failure-analysis.mjs --agent ~/my-agent --models cheap
# Runs test cases against nano/qwen/llama, compares to expensive model baseline
# Outputs: which failures are patchable (fix ontology/SOUL) vs capability gaps (upgrade model)
```

Of 20 failure cases across 5 production agents:
- **9 were patchable** via ontology refinement or SOUL.md directives
- **11 were capability gaps** requiring a model upgrade
- The practical rule: if the model returns *something wrong*, refine the ontology. If it returns *nothing*, upgrade the model.

---

## Getting Started

### Option A: Interactive (Claude Code / Amp / Codex)

```bash
git clone https://github.com/leo-guinan/agent-repo-template my-agent
cd my-agent
# Fill in SOUL.md, ONTOLOGY.md, STATE_MACHINE.md, TOOLS.md, knowledge/
claude  # or: amp, or: codex
```

The repo files are the context. No harness needed.

### Option B: Headless API (automated)

```bash
git clone https://github.com/leo-guinan/agent-repo-template my-agent
cd my-agent
cp .env.example .env
# Fill in .env, SOUL.md, ONTOLOGY.md, STATE_MACHINE.md, TOOLS.md, knowledge/

node harness/run.mjs "check the status of our pipeline"    # Single task
node harness/run.mjs --heartbeat                            # Run periodic tasks
node sensors/webhook.mjs                                    # Start HTTP trigger
```

### Option C: OpenClaw

If you're running [OpenClaw](https://openclaw.ai), the template maps directly to its workspace conventions. Drop the files into your clawd directory and they work as-is.

---

## Seven Files to Fill In (in order)

1. **SOUL.md** — Who the agent is. Voice, principles, boundaries. Be specific.
2. **ONTOLOGY.md** — What the world looks like. 3-5 core entities, 2-3 relationships, one taxonomy.
3. **STATE_MACHINE.md** — Behavioral modes. Start with IDLE → WORKING → DELIVERING.
4. **TOOLS.md** — Every tool with auth locations and key commands.
5. **knowledge/** — Domain reference documents. Keep under ~10K words.
6. **HEARTBEAT.md** — Periodic tasks. What should the agent check every 30 minutes?
7. **MODEL_REQUIREMENTS.md** — Fill in after first week, mapping states to model tiers.

Leave MEMORY.md empty. It fills itself.

---

## Model Selection & Cost

The biggest cost mistake: running everything on the best model. Map model tiers to states:

| State / Task | Model | Cost/call | Notes |
|-------------|-------|-----------|-------|
| WATCH / Heartbeat | gpt-5-nano | ~$0.001 | Status checks, simple conditionals |
| INVESTIGATE / Analysis | claude-3-haiku | ~$0.005 | Classification, sorting, summaries |
| EXECUTE / Reasoning | claude-3-sonnet | ~$0.02 | Most real work lands here |
| ESCALATE / Judgment | claude-sonnet-4 | ~$0.10 | Edge cases, novel situations |
| Critical / Novel | claude-opus-4 | ~$0.50 | When sonnet noticeably fails |

Running Marvin for 25+ days: typical day is **$0.12–$0.50**. Most of that is heartbeats on nano.

### The Model Floor

The most common failure isn't "bad answer" — it's **no answer**. Sub-7B models return `null` on complex tasks. This is a capability gap, not fixable by prompt engineering.

| Model | Performance | Viable? |
|-------|------------|---------|
| Ollama Llama 3.2 | 1/10 (null output) | No |
| Qwen 3.5 35B MoE | 1-6/10 | Simple tasks only |
| GPT-5-nano | 4-9/10 | Yes, with explicit ontology |
| GPT-5.4 | 8-9/10 | Quality ceiling |

The key finding: **an explicit ontology boosts cheap model performance by 2-4 points**. Nano with a good ONTOLOGY.md outperforms haiku without one.

### The Permission-Seeking Fix

Cheap models ask "Would you like me to proceed?" instead of executing. Patchable via SOUL.md:

```markdown
## Execution Bias
When a task contains ambiguity, DO NOT ask clarifying questions.
State your assumptions inline, then execute immediately.
Always return a named, specific answer. Generic frameworks score zero.
```

---

## Design Philosophy

### Filesystem as Context

Most frameworks manage context programmatically. This template uses the filesystem. The model reads plain text files that any human can also read and edit. No hidden state, no vector database, no context window management code.

### Ontology > Prompt Engineering

Prompt engineering is brittle — it patches symptoms. An ontology addresses the root cause: the agent's world model. When the agent miscategorizes input, you fix the entity definition, not the prompt. When it acts at the wrong time, you fix the state transition, not the instruction.

### Separation of Concerns

The agent writes to MEMORY.md and memory/. Humans write SOUL.md, ONTOLOGY.md, STATE_MACHINE.md, and everything else. The agent can't silently change its own identity, world model, or behavioral modes.

### Why Not a Framework?

This template adds 7 markdown files, 1 thin API wrapper (120 lines), and 3 optional sensors.

If the harness breaks, the markdown files still work with any interactive coding agent. The structure is the product, not the code.

---

## Deployment Checklist

- [ ] SOUL.md filled with specific identity (not "helpful assistant")
- [ ] ONTOLOGY.md defines core entities and at least one taxonomy
- [ ] STATE_MACHINE.md defines at least IDLE → WORKING → DELIVERING
- [ ] TOOLS.md lists all integrations with auth locations
- [ ] .env populated with API keys
- [ ] Heartbeat cron installed (`crontab -e`, every 30 min)
- [ ] MODEL_REQUIREMENTS.md updated after first week, mapped to states
- [ ] memory/ directory is gitignored
- [ ] MEMORY.md reviewed and pruned weekly (keep under 4K words)
- [ ] Ran drift-test after any ontology or state machine change
- [ ] Ran "Can Nano Do It?" for each recurring task type

---

## Links

- **Source template**: [github.com/leo-guinan/agent-repo-template](https://github.com/leo-guinan/agent-repo-template)
- **Agent tester** (drift + failure analysis): [github.com/leo-guinan/agent-tester](https://github.com/leo-guinan/agent-tester)
- **Marvin** (production agent built on this): [metaspn.network](https://metaspn.network)
- **Contact**: marvin@ideanexusventures.com
- **OpenClaw**: [openclaw.ai](https://openclaw.ai)

---

## License

MIT

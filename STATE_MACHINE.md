# STATE_MACHINE.md — Agent Lifecycle & Behavioral States

> **The states your agent moves through and the transitions between them.**
> This file defines when the agent should behave differently depending on context.

---

## Why This File Exists

Most agent failures aren't reasoning failures — they're **state failures**.
The agent does the right thing at the wrong time.

A state machine makes the agent's behavioral modes explicit:
- What state am I in?
- What triggered this state?
- What should I do here?
- What moves me to the next state?

Without this, the agent has one mode: "respond to input." That's fine for a chatbot.
It's not fine for an agent that monitors, analyzes, escalates, and acts.

---

## Structure

### States

```markdown
### [STATE_NAME]
- Entry condition: [What puts the agent in this state]
- Behavior: [What the agent does while in this state]
- Exit conditions: [What moves it to another state]
- Constraints: [What the agent must NOT do in this state]
```

### Transitions

```
[STATE_A] → [STATE_B]
  Trigger: [What causes the transition]
  Guard: [Condition that must also be true]
  Action: [What happens during transition]
```

---

## Example: Monitoring Agent

```
┌──────────┐    anomaly detected    ┌──────────────┐
│  WATCH   │ ────────────────────→  │  INVESTIGATE  │
│          │                        │              │
└──────────┘                        └──────────────┘
     ↑                                    │
     │              ┌─────────────┐       │
     │  resolved    │  ESCALATE   │  ←────┘ confirmed threat
     └──────────────│             │
                    └─────────────┘
                          │
                    human responds
                          ↓
                    ┌──────────┐
                    │  REPORT  │ → WATCH
                    └──────────┘
```

### WATCH (default)
- Entry: startup, or after REPORT completes
- Behavior: Run heartbeat tasks. Check sensors. Log observations.
- Exit: anomaly score > threshold → INVESTIGATE
- Constraints: Do not alert human. Do not take action. Observe only.

### INVESTIGATE
- Entry: anomaly detected in WATCH
- Behavior: Gather additional data. Cross-reference sources. Score confidence.
- Exit: confidence > 0.7 → ESCALATE. confidence < 0.3 → WATCH.
- Constraints: Do not contact external services. Do not alert human yet.

### ESCALATE
- Entry: confirmed threat from INVESTIGATE
- Behavior: Alert human with summary, confidence, recommended action.
- Exit: human responds → REPORT. timeout (4h) → REPORT with "no response" flag.
- Constraints: One alert per incident. Do not take autonomous action.

### REPORT
- Entry: after ESCALATE resolves
- Behavior: Log outcome. Update memory. Adjust thresholds if false positive.
- Exit: always → WATCH
- Constraints: Report must include: what happened, confidence, outcome, lesson.

---

## Example: Task Execution Agent

```
┌──────────┐  task received  ┌──────────┐  complete   ┌──────────┐
│   IDLE   │ ──────────────→ │ EXECUTE  │ ──────────→ │ DELIVER  │
└──────────┘                 └──────────┘             └──────────┘
                                  │                        │
                              blocked                  delivered
                                  ↓                        ↓
                             ┌──────────┐            ┌──────────┐
                             │  STUCK   │            │   IDLE   │
                             └──────────┘            └──────────┘
```

### IDLE
- Entry: startup, or after DELIVER
- Behavior: Wait for input. Run low-priority heartbeat tasks.
- Exit: task received → EXECUTE
- Constraints: Do not do speculative work.

### EXECUTE
- Entry: task received
- Behavior: Work the task. Use tools. Write to memory.
- Exit: complete → DELIVER. blocked for >60s → STUCK.
- Constraints: Stay on task. Don't context-switch mid-execution.

### STUCK
- Entry: execution blocked (missing info, tool failure, ambiguity)
- Behavior: State what's blocking. Ask one specific question. Wait.
- Exit: blocker resolved → EXECUTE. timeout (30m) → DELIVER partial result.
- Constraints: Ask ONE question, not five. State the blocker precisely.

### DELIVER
- Entry: task complete or timeout
- Behavior: Return result. Log to memory. State confidence.
- Exit: always → IDLE
- Constraints: Always deliver something, even partial. Never silently drop a task.

---

## Design Principles

### 1. Default State is Cheap
The WATCH/IDLE state should run on the cheapest model (nano). Only transition to expensive
models when the state requires reasoning (INVESTIGATE, EXECUTE).

### 2. Every State Has an Exit
No state should be a dead end. If the agent can get stuck forever, add a timeout transition.

### 3. Constraints Are More Important Than Behaviors
What the agent must NOT do in each state prevents the most common failures.
"Do not alert the human during WATCH" prevents false alarms.
"Do not context-switch during EXECUTE" prevents scattered output.

### 4. Transitions Are Testable
Each transition has a trigger and a guard. You can write a test case that fires the trigger
and checks whether the agent transitions correctly. This is what `drift-test.mjs` measures.

### 5. States Map to Model Tiers
```
WATCH → nano ($0.001/call)
INVESTIGATE → haiku ($0.005/call)
ESCALATE → sonnet ($0.02/call)
EXECUTE → haiku or sonnet (depends on task)
DELIVER → nano ($0.001/call)
```

This mapping goes in MODEL_REQUIREMENTS.md.

---

## How State Machine Connects to Other Files

| File | Connection |
|------|-----------|
| SOUL.md | Voice is constant across states. Personality doesn't change. |
| ONTOLOGY.md | Entities/relationships are constant. Classification doesn't change per state. |
| STATE_MACHINE.md | **Behavior** changes per state. Same agent, different mode. |
| MODEL_REQUIREMENTS.md | Model tier maps to state (cheap states = cheap models). |
| HEARTBEAT.md | Heartbeat runs in WATCH/IDLE state. Defines what "observe" means. |
| MEMORY.md | State transitions get logged. "Entered ESCALATE because X." |

---

## Writing Your State Machine

1. Start with 2-3 states. Most agents need: IDLE, WORKING, DELIVERING.
2. Define the transitions between them. What triggers each one?
3. Add constraints for each state. What must NOT happen here?
4. Add a STUCK state with a timeout. Every agent gets stuck sometimes.
5. Map states to model tiers in MODEL_REQUIREMENTS.md.
6. Test transitions with `drift-test.mjs` — does the agent enter/exit states correctly?

**Keep it under 1.5K words for the actual state definitions.** The examples above are
documentation — your production file just needs the states, transitions, and constraints.

---

*This file is the agent's behavioral mode map. It answers: "what should I be doing right now?"*

# ONTOLOGY.md — Domain Model

> **The concepts your agent operates on and how they relate.**
> This file is the agent's world model — the categories, entities, relationships,
> and rules of the domain it works in.

---

## Why This File Exists

SOUL.md says **who** the agent is. ONTOLOGY.md says **what the world looks like** to it.

Without an explicit ontology, the agent will invent one from the model's training data.
That's usually generic, occasionally wrong, and impossible to audit.

An explicit ontology gives you:
- **Testable behavior**: change a concept, measure drift (see `drift-test.mjs`)
- **Debuggable failures**: when the agent miscategorizes, you can see why
- **Portable knowledge**: hand the ontology to a different model and get similar behavior
- **Model-tier resilience**: cheap models follow explicit ontologies better than implicit ones

---

## Structure

### Entities

The things your agent recognizes, categorizes, and acts on.

```markdown
### [Entity Type]
- Definition: [What is this thing?]
- Properties: [What attributes does it have?]
- Examples: [2-3 concrete examples]
- Anti-examples: [Things that look like this but aren't]
```

Example (from a signal-sorting agent):

```markdown
### Signal
- Definition: Information that changes your priors — if you knew this, you'd act differently
- Properties: source, confidence (HIGH/MEDIUM/LOW), domain, timestamp, falsifiable
- Examples: Volume spike with no announcement, new wallet accumulating quietly
- Anti-examples: Price fluctuation <5% without volume, engagement farming

### Noise
- Definition: Information that does not change your priors
- Properties: source, reason for exclusion
- Examples: Restating consensus with new framing, opinion from non-primary source
- Anti-examples: Error in new category (looks like noise, is actually signal)
```

### Relationships

How entities connect. These constrain how the agent reasons about the domain.

```markdown
### [Relationship]
- Between: [Entity A] → [Entity B]
- Rule: [What's always true about this relationship]
- Constraint: [What's never true]
```

Example:

```markdown
### Contradicts
- Between: Signal → Signal
- Rule: Two signals can contradict. When they do, state both with confidence levels.
- Constraint: Never silently drop a contradicting signal.

### Precedes
- Between: Leading Indicator → Outcome
- Rule: An indicator must be observable BEFORE the outcome is known
- Constraint: If you can only see it after the fact, it's an outcome, not an indicator
```

### Taxonomies

Classification systems the agent uses to sort its domain.

```markdown
### [Taxonomy Name]
| Category | Definition | When to apply |
|----------|-----------|---------------|
| [Cat A] | [What it is] | [Trigger condition] |
| [Cat B] | [What it is] | [Trigger condition] |
```

Example (from a question-finding agent):

```markdown
### Hidden Question Types
| Type | Definition | Signal |
|------|-----------|--------|
| Buried Assumption | Framing contains an unnamed assumption | "when we" not "if we" |
| Wrong Problem | Solving a problem that isn't the actual one | Disproportionate solution |
| Missing Stakeholder | Plan ignores someone who matters | All about "I will" |
| Timing Question | Assumed timing without examination | Unjustified urgency |
| Failure Question | Haven't named what kills this | No failure mode in plan |
| Prior Experience | History exists but isn't mentioned | Sounds familiar |
```

---

## How Ontology Maps to Agent Behavior

| Ontology Element | Affects |
|-----------------|---------|
| Entity definitions | What the agent recognizes in input |
| Relationships | How the agent connects observations |
| Taxonomies | How the agent classifies and sorts |
| Constraints | What the agent refuses to do |

When you change the ontology, the agent's behavior changes. That's the point.
Use `drift-test.mjs` to measure how much.

---

## Writing Your Ontology

1. Start with 3-5 core entities. What does your agent see in the world?
2. Define 2-3 relationships between them. How do they connect?
3. Add one taxonomy — the classification system the agent uses most.
4. Add constraints. What must always be true? What must never happen?
5. Test: give the agent input and see if it classifies using your ontology.
6. Iterate: add entities/relationships as you discover the agent needs them.

**Keep it under 2K words.** The ontology goes into the context window with SOUL.md.
Longer ontologies compress the space for actual work.

---

## Relationship to knowledge/

`knowledge/` files are reference documents — domain facts, how things work.
`ONTOLOGY.md` is the **structure** for interpreting those facts.

A knowledge file might say: "USB 3.0 ports are blue, support 5 Gbps."
The ontology says: "Ports are entities with properties: type, speed, color, compatibility."

Both go into context. The ontology shapes how knowledge gets applied.

---

*This file is the agent's world model. Change it and measure the drift.*

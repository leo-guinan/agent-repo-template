# TOOLS.md — Capabilities & Local Config

> **What this agent can do and where things live on this machine.**
> Update this whenever you add a new tool or integration.

---

## Available Tools

### Built-in (always available)
- Read/write files in this repo
- Execute shell commands (via harness, if enabled)
- Web search (if configured)
- Memory read/write (MEMORY.md + memory/)

### Integrations
Document each integration your agent uses:

```
### [Tool Name]
- Type: [API / CLI / SDK]
- Auth: [where the key lives — e.g. ~/.secrets/toolname-key]
- Key commands:
  - [command 1]
  - [command 2]
- Notes: [gotchas, rate limits, known issues]
```

---

## Local Config

Things specific to THIS deployment (not shared in the repo):

```
- Machine: [hostname or description]
- Timezone: [e.g. America/New_York]
- Default model: [e.g. anthropic/claude-haiku-3]
- Memory location: [default: ./memory/]
```

---

## What Goes Here vs. SOUL.md

**SOUL.md** = who the agent is (identity, values, voice)  
**TOOLS.md** = what the agent can do (capabilities, credentials, config)

SOUL.md is public-safe. TOOLS.md may reference secrets — keep it out of public repos or use `TOOLS.local.md` (gitignored) for sensitive entries.

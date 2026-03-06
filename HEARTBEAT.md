# HEARTBEAT.md — Periodic Tasks

> **What the agent checks and does when triggered on a schedule.**
> The heartbeat sensor runs this on a cron. Keep tasks small and composable.
> If nothing needs attention, the agent replies: HEARTBEAT_OK

---

## Always Check (every heartbeat)

- [ ] [Task 1 — e.g. check inbox for urgent messages]
- [ ] [Task 2 — e.g. verify services are healthy]

## Rotate (2-4x per day)

- [ ] [Periodic task 1]
- [ ] [Periodic task 2]

## Alert Human If

- [Condition 1 — e.g. error rate exceeds threshold]
- [Condition 2 — e.g. specific event occurs]

## State Tracking

Track last-checked timestamps in `memory/heartbeat-state.json`:
```json
{
  "lastChecks": {
    "inbox": null,
    "health": null
  }
}
```

## Otherwise

HEARTBEAT_OK

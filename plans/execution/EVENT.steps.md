# Steps: EVENT Module

| Field | Value |
|-------|-------|
| Source | [../modules/04-event.aps.md](../modules/04-event.aps.md) |
| Task | EVENT-001 — IPC event subscription |
| Status | Draft |

## Prerequisites

- [ ] IPC-001 complete
- [ ] IPC-005 complete (multi-client support needed for long-lived subscriptions)

## Steps

### 1. Add persistent connection mode to IPC

- **Checkpoint:** IPC socket supports long-lived connections (not just request/response)

### 2. Implement subscribe/unsubscribe actions

- **Checkpoint:** Client sends subscribe with event types; server tracks subscriptions per connection
- **Validate:** Subscribe request returns acknowledgment; connection stays open

### 3. Push events to subscribers

- **Checkpoint:** When events occur, all subscribed connections receive event messages
- **Validate:** Subscribe to `surface-created`, create split, subscriber receives event JSON

### 4. Clean up subscriptions on disconnect

- **Checkpoint:** Client disconnect automatically removes all its subscriptions

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: EVENT-004 — Config-file event hooks

| Field | Value |
|-------|-------|
| Source | [../modules/04-event.aps.md](../modules/04-event.aps.md) |
| Task | EVENT-004 — Config-file event hooks |
| Status | Draft |

## Prerequisites

- [ ] EVENT-002 complete
- [ ] EVENT-003 complete
- [ ] D-005 decided

## Steps

### 1. Add hook config directives

- **Checkpoint:** Config accepts `hook-on-bell`, `hook-on-title-change`, etc.
- **Pattern:** `src/config/Config.zig` — config directive pattern

### 2. Execute hooks as shell commands

- **Checkpoint:** When event fires, configured command runs with event context in environment
- **Validate:** `hook-on-bell = notify-send "bell"` in config; `printf '\a'` triggers notification

### 3. Provide event context to hooks

- **Checkpoint:** Hook commands receive `GHOSTTY_SURFACE_ID`, `GHOSTTY_EVENT`, and event-specific vars

### 4. Handle hook failures gracefully

- **Checkpoint:** Hook command failure is logged but does not affect Ghostty operation

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

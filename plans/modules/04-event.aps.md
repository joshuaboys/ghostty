<!--
APS Module: Event System & Hooks
=================================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: EVENT
-->

# Event System & Hooks

| ID | Owner | Status |
|----|-------|--------|
| EVENT | @joshuaboys | Draft |

## Purpose

Enable reactive multi-agent orchestration by allowing external processes to
subscribe to Ghostty events over IPC, and by allowing users to configure
event-driven hooks in the Ghostty config file. Without events, orchestrators
must poll for state changes. With events, they can react immediately to surface
creation, command completion, errors, and other lifecycle transitions.

## In Scope

- IPC event subscription (client subscribes, server pushes events)
- Surface lifecycle events (created, closed, focused, unfocused)
- Bell event (agent signaling via `\a`)
- Title change event (agent status updates via OSC 2)
- Working directory change event (OSC 7)
- Config-file hooks: run a shell command on specific events
- Event filtering (subscribe to specific event types, specific surfaces)

## Out of Scope

- Output streaming (continuous feed of terminal output — too high bandwidth)
- Custom event types defined by agents (use title changes or bell instead)
- Webhook/HTTP callbacks (socket push is sufficient)
- Shell integration command-completion events (depends on shell integration
  protocol evolution; possible future addition)

## Interfaces

**Depends on:**

- IPC module — transport for event subscriptions and push messages
- `apprt/action.zig` — surface lifecycle hooks
- `config/Config.zig` — hook configuration directives

**Exposes:**

- `subscribe` IPC action — register for event types, receive push messages
- `unsubscribe` IPC action — stop receiving specific events
- Config directives: `hook-on-surface-created`, `hook-on-surface-closed`,
  `hook-on-bell`, `hook-on-title-change`

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] IPC module is Ready or Complete
- [ ] D-005 (hook config format — shell command vs DSL) decided
- [ ] At least one task defined

## Tasks

### EVENT-001: IPC event subscription

- **Intent:** Clients can subscribe to event streams over the IPC socket
- **Expected Outcome:** A connected client sends `subscribe` with event types; server pushes JSON event messages as they occur
- **Validation:** Subscribe to `surface-created`, create a new split, receive event with new surface ID
- **Dependencies:** IPC-001, IPC-005
- **Confidence:** medium

### EVENT-002: Surface lifecycle events

- **Intent:** Surface creation, close, focus, and unfocus are observable events
- **Expected Outcome:** Events fire for all surface lifecycle transitions with surface ID and metadata
- **Validation:** Subscribe, then create/close/focus surfaces; each transition emits correct event
- **Dependencies:** EVENT-001, SURF-001
- **Confidence:** high

### EVENT-003: Bell and title-change events

- **Intent:** Agents can signal status through bell and title changes, orchestrators can react
- **Expected Outcome:** Bell (`\a`) and title change (OSC 2) in any surface emit events to subscribers
- **Validation:** `printf '\a'` in a pane triggers bell event; `printf '\e]2;status\a'` triggers title-change event
- **Dependencies:** EVENT-001
- **Confidence:** high

### EVENT-004: Config-file event hooks

- **Intent:** Users can define shell commands in config that run automatically on events
- **Expected Outcome:** Config directives like `hook-on-bell = notify-send "Bell in $GHOSTTY_SURFACE_ID"` execute on the event
- **Validation:** Configure bell hook, trigger bell in a pane, desktop notification appears
- **Dependencies:** EVENT-002, EVENT-003
- **Confidence:** medium

### EVENT-005: Event filtering by surface

- **Intent:** Subscribers can filter events to specific surfaces or surface tags
- **Expected Outcome:** `subscribe` accepts optional `surface-id` or `tag` filter; only matching events are pushed
- **Validation:** Subscribe with filter for surface X; events from surface Y are not received
- **Dependencies:** EVENT-001, SURF-004
- **Confidence:** medium

## Execution

Steps: [../execution/EVENT.steps.md](../execution/EVENT.steps.md)

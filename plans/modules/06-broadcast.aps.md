<!--
APS Module: Broadcast Input
============================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: BCAST
-->

# Broadcast Input

| ID | Owner | Status |
|----|-------|--------|
| BCAST | @joshuaboys | Draft |

## Purpose

Allow keyboard input to be sent to multiple surfaces simultaneously. In
multi-agent workflows, an operator often needs to send the same command to
several agents at once (e.g., "stop all workers," "pull latest config,"
"report status"). Broadcast mode eliminates the need to repeat input in each
pane manually.

## In Scope

- Broadcast mode toggle: send keyboard input to all surfaces in current tab
- Broadcast to tagged subset: send input only to surfaces matching a tag
- Broadcast via IPC: send text to multiple surfaces in a single request
- Visual indicator when broadcast mode is active
- Keybinding for toggling broadcast on/off

## Out of Scope

- Broadcast to surfaces in other windows (security/confusion boundary)
- Synchronized output display (output remains independent per surface)
- Input recording/replay (related but separate feature)

## Interfaces

**Depends on:**

- SURF module — surface tags for targeted broadcast
- `apprt/action.zig` — new `toggle_broadcast` action
- `input/Binding.zig` — keybinding for broadcast toggle

**Exposes:**

- `toggle_broadcast` runtime action (all-in-tab or by-tag)
- `send-text` IPC action with multi-target support (list of surface IDs or tag)
- Visual indicator (tab bar or status area) showing broadcast mode state
- Keybind action: `toggle_broadcast` / `toggle_broadcast:tag=workers`

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] SURF module is Ready or Complete
- [ ] At least one task defined

## Tasks

### BCAST-001: Broadcast mode toggle

- **Intent:** Users can toggle a mode where keyboard input goes to all panes in the current tab
- **Expected Outcome:** Activating broadcast mode sends each keystroke to every surface in the active tab
- **Validation:** Toggle broadcast, type `echo hello`, all panes in tab show `echo hello`
- **Confidence:** high

### BCAST-002: Visual broadcast indicator

- **Intent:** Users can see at a glance whether broadcast mode is active
- **Expected Outcome:** Tab bar or surface border shows a distinct visual indicator during broadcast
- **Validation:** Toggle broadcast on — indicator appears; toggle off — indicator disappears
- **Dependencies:** BCAST-001
- **Confidence:** high

### BCAST-003: Tag-filtered broadcast

- **Intent:** Broadcast input only to surfaces matching a specific tag
- **Expected Outcome:** `toggle_broadcast:tag=workers` sends input only to surfaces tagged "workers"
- **Validation:** Tag 2 of 4 panes as "workers"; broadcast with tag filter; only tagged panes receive input
- **Dependencies:** BCAST-001, SURF-004
- **Confidence:** medium

### BCAST-004: Multi-target send-text via IPC

- **Intent:** External scripts can send text to multiple surfaces in a single IPC call
- **Expected Outcome:** `send-text` IPC action accepts a list of surface IDs or a tag; text is delivered to all matching surfaces
- **Validation:** `ghostty +send-text --tag=workers "git pull\n"` sends to all worker-tagged surfaces
- **Dependencies:** IPC-002, SURF-004
- **Confidence:** high

## Execution

Steps: [../execution/BCAST.steps.md](../execution/BCAST.steps.md)

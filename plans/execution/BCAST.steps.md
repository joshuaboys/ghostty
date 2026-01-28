# Steps: BCAST Module

| Field | Value |
|-------|-------|
| Source | [../modules/06-broadcast.aps.md](../modules/06-broadcast.aps.md) |
| Task | BCAST-001 — Broadcast mode toggle |
| Status | Draft |

## Prerequisites

- [ ] SURF-001 complete (surface identity needed for tracking broadcast targets)

## Steps

### 1. Add broadcast action to action system

- **Checkpoint:** `toggle_broadcast` action exists in `apprt/action.zig`
- **Pattern:** `src/apprt/action.zig:57` — Action union pattern

### 2. Add keybinding for broadcast

- **Checkpoint:** `toggle_broadcast` is bindable in config
- **Pattern:** `src/input/Binding.zig` — keybind action pattern

### 3. Implement input fan-out

- **Checkpoint:** When broadcast is active, keyboard input is sent to all surfaces in current tab
- **Validate:** Toggle broadcast, type text, all panes in tab show the text

### 4. Track broadcast state per tab

- **Checkpoint:** Broadcast mode is per-tab, not global; switching tabs doesn't carry broadcast state

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: BCAST-003 — Tag-filtered broadcast

| Field | Value |
|-------|-------|
| Source | [../modules/06-broadcast.aps.md](../modules/06-broadcast.aps.md) |
| Task | BCAST-003 — Tag-filtered broadcast |
| Status | Draft |

## Prerequisites

- [ ] BCAST-001 complete
- [ ] SURF-004 complete

## Steps

### 1. Accept tag parameter in broadcast action

- **Checkpoint:** `toggle_broadcast` action accepts optional tag filter

### 2. Filter broadcast targets by tag

- **Checkpoint:** Only surfaces with matching tag receive broadcast input
- **Validate:** Tag 2 of 4 panes; broadcast with tag; only tagged panes receive input

### 3. Support multiple simultaneous tag filters

- **Checkpoint:** Multiple tags can be specified (OR logic — surface matches any tag)

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

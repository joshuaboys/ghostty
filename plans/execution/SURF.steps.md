# Steps: SURF Module

| Field | Value |
|-------|-------|
| Source | [../modules/02-surface.aps.md](../modules/02-surface.aps.md) |
| Task | SURF-001 — Assign surface IDs |
| Status | Draft |

## Prerequisites

- [ ] D-004 (surface ID format) decided

## Steps

### 1. Add ID field to surface struct

- **Checkpoint:** `Surface` struct contains a unique ID assigned at creation
- **Pattern:** `src/Surface.zig` — core surface struct

### 2. Generate unique IDs

- **Checkpoint:** IDs are unique across the process lifetime and stable (no reuse)

### 3. Expose ID to child processes

- **Checkpoint:** `GHOSTTY_SURFACE_ID` environment variable is set in child shell
- **Validate:** `echo $GHOSTTY_SURFACE_ID` prints unique value; two panes print different values

### 4. Include ID in action target

- **Checkpoint:** `apprt/action.zig` Target can reference surfaces by ID in addition to pointer
- **Pattern:** `src/apprt/action.zig:14` — existing Target union

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: SURF-003 — List surfaces

| Field | Value |
|-------|-------|
| Source | [../modules/02-surface.aps.md](../modules/02-surface.aps.md) |
| Task | SURF-003 — List surfaces |
| Status | Draft |

## Prerequisites

- [ ] SURF-001 complete
- [ ] IPC-002 complete

## Steps

### 1. Collect surface metadata

- **Checkpoint:** App runtime can enumerate all surfaces with ID, title, cwd, pid
- **Pattern:** `src/apprt/gtk/App.zig` or `src/apprt/embedded.zig` — surface tracking

### 2. Expose as IPC action

- **Checkpoint:** `list-surfaces` IPC action returns JSON array of surface metadata
- **Validate:** `ghostty +list-surfaces` outputs JSON with correct data for all open panes

### 3. Include tab and split position

- **Checkpoint:** Each surface entry includes tab index and split position within tab

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: SURF-004 — Surface tagging

| Field | Value |
|-------|-------|
| Source | [../modules/02-surface.aps.md](../modules/02-surface.aps.md) |
| Task | SURF-004 — Surface tagging |
| Status | Draft |

## Prerequisites

- [ ] SURF-001 complete
- [ ] IPC-002 complete

## Steps

### 1. Add tag storage to surface

- **Checkpoint:** Surface struct stores key-value string tags

### 2. Tag set/get via IPC

- **Checkpoint:** `set-tag` and `get-tag` IPC actions modify and read surface tags
- **Validate:** Set tag via IPC, query via `list-surfaces`, tag appears

### 3. Tag set via escape sequence

- **Checkpoint:** Processes inside the terminal can set tags via an OSC sequence
- **Validate:** `printf '\e]...\a'` from inside pane sets a tag visible in `list-surfaces`

### 4. Include tags in list-surfaces

- **Checkpoint:** `list-surfaces` output includes tags for each surface

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

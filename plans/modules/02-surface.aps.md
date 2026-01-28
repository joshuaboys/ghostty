<!--
APS Module: Surface Identity & Targeting
=========================================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: SURF
-->

# Surface Identity & Targeting

| ID | Owner | Status |
|----|-------|--------|
| SURF | @joshuaboys | Draft |

## Purpose

Give every Ghostty surface (pane) a stable, unique identifier and allow IPC
commands and keybindings to target specific surfaces by ID, title, or tag.
Without addressable surfaces, IPC actions can only target "the focused surface"
or "the app," which is insufficient for multi-agent orchestration where an
external script needs to interact with a specific agent's pane.

## In Scope

- Assigning unique IDs to surfaces at creation time
- Exposing surface ID to child processes via environment variable
- Targeting surfaces by ID in IPC requests
- Targeting surfaces by title pattern (glob/regex) in IPC requests
- User-defined tags/labels on surfaces (key-value metadata)
- Tag assignment via IPC and via OSC escape sequence from within the terminal
- Surface listing (enumerate all surfaces with their IDs, titles, tags)

## Out of Scope

- Surface content reading (see QUERY module)
- Surface creation/destruction (handled by existing actions + IPC module)
- Visual indicators for surface IDs (possible future enhancement)

## Interfaces

**Depends on:**

- `apprt/surface.zig` — surface struct to add ID field
- `apprt/action.zig` — action targeting to support surface ID
- IPC module — for surface-targeted requests

**Exposes:**

- `GHOSTTY_SURFACE_ID` environment variable in child process
- Surface ID field on all IPC responses involving surfaces
- `list-surfaces` IPC action returning ID, title, tags, cwd, pid for each surface
- Tag read/write via IPC and OSC 1337 (or custom OSC)

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] D-004 (surface ID format) decided
- [ ] At least one task defined

## Tasks

### SURF-001: Assign surface IDs

- **Intent:** Every surface gets a unique, stable identifier at creation time
- **Expected Outcome:** Surface ID is available in the surface struct and passed to child process as env var
- **Validation:** `echo $GHOSTTY_SURFACE_ID` in a new pane prints a non-empty unique value
- **Confidence:** high

### SURF-002: Surface targeting in IPC

- **Intent:** IPC requests can specify which surface to act on by ID
- **Expected Outcome:** Actions like `send-text` and `close-surface` accept a `target` field with surface ID
- **Validation:** `ghostty +send-text --surface-id=<id> "hello"` sends text to the correct pane
- **Dependencies:** SURF-001, IPC-002
- **Confidence:** high

### SURF-003: List surfaces

- **Intent:** External tools can enumerate all active surfaces and their metadata
- **Expected Outcome:** `list-surfaces` returns ID, title, cwd, pid, tab index, split position for each surface
- **Validation:** `ghostty +list-surfaces` outputs JSON with all open panes
- **Dependencies:** SURF-001, IPC-002
- **Confidence:** high

### SURF-004: Surface tagging

- **Intent:** Surfaces can be labeled with user-defined key-value tags for grouping and filtering
- **Expected Outcome:** Tags can be set via IPC and from within the terminal via escape sequence; `list-surfaces` includes tags
- **Validation:** Set tag via IPC, then `list-surfaces` shows the tag; set tag via `printf '\e]...\a'` from inside pane, then query confirms it
- **Dependencies:** SURF-001, IPC-002
- **Confidence:** medium

### SURF-005: Target by title pattern

- **Intent:** IPC requests can target surfaces by title glob/regex instead of ID
- **Expected Outcome:** Actions accept `title-match` as an alternative to `surface-id`; matches multiple surfaces when appropriate
- **Validation:** With two panes titled "worker-1" and "worker-2", targeting `worker-*` affects both
- **Dependencies:** SURF-002
- **Confidence:** medium

## Execution

Steps: [../execution/SURF.steps.md](../execution/SURF.steps.md)

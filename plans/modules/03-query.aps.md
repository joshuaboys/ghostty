<!--
APS Module: State Query APIs
=============================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: QUERY
-->

# State Query APIs

| ID | Owner | Status |
|----|-------|--------|
| QUERY | @joshuaboys | Draft |

## Purpose

Allow external processes to read terminal state: surface text content,
scrollback, cursor position, and layout topology. This is essential for
multi-agent orchestration where a controller needs to monitor what agents are
doing without switching focus — the programmatic equivalent of looking at a
pane.

## In Scope

- Read visible screen content of any surface by ID
- Read scrollback buffer (paginated, with line limits)
- Query cursor position and terminal dimensions
- Query layout topology (which surfaces exist, tab/split structure)
- Query surface process info (running command, pid, cwd)

## Out of Scope

- Modifying terminal content (that's input, not query)
- Real-time streaming of output (see EVENT module for subscriptions)
- Screenshot/image capture of rendered output

## Interfaces

**Depends on:**

- IPC module — transport for queries
- SURF module — surface ID targeting
- `terminal/Screen.zig` — screen buffer access
- `terminal/Terminal.zig` — terminal state (cursor, dimensions)

**Exposes:**

- `get-text` IPC action — returns text content of a surface
- `get-cursor` IPC action — returns cursor position and style
- `get-layout` IPC action — returns tab/split tree structure
- `get-surface-info` IPC action — returns process info for a surface

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] IPC module is Ready or Complete
- [ ] SURF module is Ready or Complete
- [ ] At least one task defined

## Tasks

### QUERY-001: Get surface text content

- **Intent:** External tools can read what's visible on any terminal surface
- **Expected Outcome:** `get-text` returns the screen content (and optionally scrollback) as plain text with line breaks
- **Validation:** `ghostty +get-text --surface-id=<id> --lines=25` returns the visible screen content matching what's displayed
- **Dependencies:** IPC-002, SURF-001
- **Confidence:** high

### QUERY-002: Get scrollback with pagination

- **Intent:** Large scrollback buffers can be read without overwhelming the IPC channel
- **Expected Outcome:** `get-text` supports `--offset` and `--limit` for paginated scrollback access
- **Validation:** Query first 100 lines, then next 100 lines; concatenated result matches full scrollback
- **Dependencies:** QUERY-001
- **Confidence:** high

### QUERY-003: Get layout topology

- **Intent:** Orchestrators can discover the tab/split structure to understand agent placement
- **Expected Outcome:** `get-layout` returns a tree structure: windows → tabs → splits, each node with surface ID
- **Validation:** With 2 tabs, one having 3 splits, `get-layout` returns correct tree with all 4 surface IDs
- **Dependencies:** IPC-002, SURF-001
- **Confidence:** medium

### QUERY-004: Get surface process info

- **Intent:** External tools can determine what command is running in each surface
- **Expected Outcome:** `get-surface-info` returns pid, cwd, title, dimensions, and running command for a surface
- **Validation:** `ghostty +get-surface-info --surface-id=<id>` returns JSON with correct pid and cwd
- **Dependencies:** IPC-002, SURF-001
- **Confidence:** high

## Execution

Steps: [../execution/QUERY.steps.md](../execution/QUERY.steps.md)

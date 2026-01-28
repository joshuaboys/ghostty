<!--
APS Module: Layout Management
==============================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: LAYOUT
-->

# Layout Management

| ID | Owner | Status |
|----|-------|--------|
| LAYOUT | @joshuaboys | Draft |

## Purpose

Enable declarative definition and programmatic creation of terminal layouts —
the tab/split topologies that represent agent workspaces. Users should be able
to describe a multi-agent layout in a file and spin it up with a single
command, then save a running layout back to a file for later reuse.

This is the "infrastructure as code" layer for terminal-based agent topologies.

## In Scope

- Declarative layout format (file-based topology description)
- Apply layout: create tabs, splits, and optionally run commands in each surface
- Save current layout to file (snapshot running topology)
- Restore layout from file
- Layout creation via IPC (programmatic, not just file-based)
- Integration with surface tags (tag surfaces during layout creation)

## Out of Scope

- Visual layout editor / drag-and-drop
- Layout templates in config (possible future; config is not the right layer)
- Restoring terminal content/scrollback (only structure + commands)
- Session persistence across Ghostty restarts (related but separate feature)

## Interfaces

**Depends on:**

- IPC module — for programmatic layout commands
- SURF module — for surface IDs and tagging during creation
- QUERY module — `get-layout` provides the snapshot data
- `apprt/action.zig` — `new_tab`, `new_split` actions

**Exposes:**

- `apply-layout` IPC action — create topology from layout spec
- `save-layout` IPC action — export current topology to layout spec
- `ghostty +apply-layout <file>` CLI command
- `ghostty +save-layout <file>` CLI command
- Layout file format (JSON or TOML)

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] IPC, SURF, QUERY modules are Ready or Complete
- [ ] Layout file format decided
- [ ] At least one task defined

## Tasks

### LAYOUT-001: Define layout file format

- **Intent:** A portable, human-readable format for describing terminal topologies
- **Expected Outcome:** Spec for layout files covering windows, tabs, splits (with direction/ratio), commands, tags, and titles
- **Validation:** A sample layout file can be parsed without errors and its structure matches the described topology
- **Dependencies:** D-004 (surface IDs)
- **Confidence:** medium

### LAYOUT-002: Apply layout from file

- **Intent:** A single command creates a full multi-pane workspace from a layout file
- **Expected Outcome:** `ghostty +apply-layout agents.layout` creates the described tabs, splits, and runs specified commands
- **Validation:** Apply a layout with 2 tabs and 3 splits; resulting topology matches the spec
- **Dependencies:** LAYOUT-001, IPC-002, SURF-001
- **Confidence:** medium

### LAYOUT-003: Save current layout to file

- **Intent:** Capture the current terminal topology so it can be reproduced later
- **Expected Outcome:** `ghostty +save-layout workspace.layout` exports current tabs, splits, titles, cwds, and running commands
- **Validation:** Save layout, close all, apply saved layout; resulting topology matches original
- **Dependencies:** LAYOUT-001, QUERY-003
- **Confidence:** medium

### LAYOUT-004: Apply layout via IPC

- **Intent:** Orchestrator scripts can create layouts programmatically without CLI
- **Expected Outcome:** `apply-layout` IPC action accepts layout spec inline (not just file path)
- **Validation:** Send layout spec via socket; topology is created matching the spec
- **Dependencies:** LAYOUT-002, IPC-002
- **Confidence:** medium

## Execution

Steps: [../execution/LAYOUT.steps.md](../execution/LAYOUT.steps.md)

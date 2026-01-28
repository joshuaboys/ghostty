# Steps: LAYOUT Module

| Field | Value |
|-------|-------|
| Source | [../modules/05-layout.aps.md](../modules/05-layout.aps.md) |
| Task | LAYOUT-001 — Define layout file format |
| Status | Draft |

## Prerequisites

- [ ] D-004 (surface IDs) decided

## Steps

### 1. Draft layout schema

- **Checkpoint:** JSON schema defines windows, tabs, splits (direction, ratio), commands, tags, titles

### 2. Validate with representative topologies

- **Checkpoint:** Schema covers: single pane, multi-tab, nested splits, mixed directions
- **Validate:** Sample layouts for all patterns parse against schema without errors

### 3. Document format in plans/decisions

- **Checkpoint:** ADR documents the format choice with rationale

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: LAYOUT-002 — Apply layout from file

| Field | Value |
|-------|-------|
| Source | [../modules/05-layout.aps.md](../modules/05-layout.aps.md) |
| Task | LAYOUT-002 — Apply layout from file |
| Status | Draft |

## Prerequisites

- [ ] LAYOUT-001 complete
- [ ] IPC-002 complete
- [ ] SURF-001 complete

## Steps

### 1. Parse layout file

- **Checkpoint:** Layout file is read and validated against schema

### 2. Create topology sequentially

- **Checkpoint:** Tabs and splits are created in dependency order (tab before its splits)
- **Pattern:** `src/apprt/action.zig` — `new_tab`, `new_split` actions

### 3. Run commands in surfaces

- **Checkpoint:** Each surface with a configured command starts that command
- **Validate:** Apply layout specifying `htop` in one pane; `htop` is running in that pane

### 4. Apply tags and titles

- **Checkpoint:** Layout-specified tags and titles are set on created surfaces
- **Validate:** `ghostty +list-surfaces` shows tags and titles matching layout spec

### 5. CLI entry point

- **Checkpoint:** `ghostty +apply-layout <file>` is a working CLI command
- **Validate:** `ghostty +apply-layout agents.layout.json` creates described topology

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

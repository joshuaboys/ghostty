# Steps: QUERY Module

| Field | Value |
|-------|-------|
| Source | [../modules/03-query.aps.md](../modules/03-query.aps.md) |
| Task | QUERY-001 — Get surface text content |
| Status | Draft |

## Prerequisites

- [ ] IPC-002 complete
- [ ] SURF-001 complete

## Steps

### 1. Access screen buffer by surface ID

- **Checkpoint:** IPC handler resolves surface ID and reads screen content
- **Pattern:** `src/terminal/Screen.zig` — screen buffer access

### 2. Serialize screen content as plain text

- **Checkpoint:** Visible screen lines are returned as newline-separated text
- **Validate:** `ghostty +get-text --surface-id=<id>` output matches visible pane content

### 3. Support line limits

- **Checkpoint:** `--lines` parameter controls how many lines are returned
- **Validate:** `--lines=5` returns exactly 5 lines

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: QUERY-003 — Get layout topology

| Field | Value |
|-------|-------|
| Source | [../modules/03-query.aps.md](../modules/03-query.aps.md) |
| Task | QUERY-003 — Get layout topology |
| Status | Draft |

## Prerequisites

- [ ] IPC-002 complete
- [ ] SURF-001 complete

## Steps

### 1. Traverse window/tab/split tree

- **Checkpoint:** App runtime provides tree structure of all windows, tabs, and splits

### 2. Serialize topology as JSON tree

- **Checkpoint:** `get-layout` returns nested JSON: windows → tabs → splits with surface IDs
- **Validate:** With known topology, JSON matches expected tree structure

### 3. Include split dimensions and ratios

- **Checkpoint:** Each split node includes direction (horizontal/vertical) and size ratio

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

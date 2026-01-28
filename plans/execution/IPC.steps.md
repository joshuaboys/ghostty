# Steps: IPC Module

| Field | Value |
|-------|-------|
| Source | [../modules/01-ipc.aps.md](../modules/01-ipc.aps.md) |
| Task | IPC-001 — Socket listener lifecycle |
| Status | Draft |

## Prerequisites

- [ ] D-001 (wire format) decided
- [ ] D-002 (socket path convention) decided

## Steps

### 1. Create socket server module

- **Checkpoint:** New module under `src/apprt/` accepts Unix socket connections
- **Pattern:** `src/apprt/ipc.zig` — existing IPC action pattern

### 2. Integrate socket lifecycle with app startup/shutdown

- **Checkpoint:** Socket is created on app init and removed on app deinit
- **Pattern:** `src/apprt/gtk/App.zig` init/deinit — app lifecycle hooks

### 3. Advertise socket path to child processes

- **Checkpoint:** `GHOSTTY_SOCKET` env var is set for all child shells
- **Validate:** `echo $GHOSTTY_SOCKET` in a new terminal prints the socket path

### 4. Handle request parsing and response serialization

- **Checkpoint:** Incoming messages are parsed, dispatched, and responses written back
- **Validate:** `echo '{"version":1,"action":"ping"}' | socat - UNIX:$GHOSTTY_SOCKET` returns `{"ok":true}`

### 5. Wire socket requests to action dispatch

- **Checkpoint:** Socket requests invoke the existing action system
- **Pattern:** `src/apprt/action.zig` — `Action` union dispatch pattern

### 6. Clean shutdown and stale socket handling

- **Checkpoint:** Socket file is removed on clean exit; stale sockets from crashes are detected and replaced
- **Validate:** Kill ghostty, restart; new instance starts without "address already in use" error

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

---

# Steps: IPC-004 — CLI socket integration

| Field | Value |
|-------|-------|
| Source | [../modules/01-ipc.aps.md](../modules/01-ipc.aps.md) |
| Task | IPC-004 — CLI socket integration |
| Status | Draft |

## Prerequisites

- [ ] IPC-001 complete
- [ ] IPC-002 complete

## Steps

### 1. Add socket discovery to CLI

- **Checkpoint:** CLI commands locate running instance via `GHOSTTY_SOCKET` or well-known path
- **Pattern:** `src/cli/ghostty.zig` — CLI action dispatch

### 2. Route existing CLI actions through socket

- **Checkpoint:** `ghostty +new-window` works via socket on all platforms
- **Validate:** `ghostty +new-window` on macOS creates a window (previously only worked on Linux via D-Bus)

### 3. Add `+list-surfaces` CLI command

- **Checkpoint:** New CLI command queries running instance for surface list
- **Validate:** `ghostty +list-surfaces` outputs surface IDs and titles

### 4. Fallback chain: socket → D-Bus → error

- **Checkpoint:** CLI tries socket first, falls back to D-Bus on Linux, errors clearly if neither available

## Completion

- [ ] All checkpoints validated
- [ ] Task marked complete in source module

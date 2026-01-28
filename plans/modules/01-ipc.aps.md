<!--
APS Module: IPC Socket Foundation
=================================
AGENT RULES:
- Purpose/Scope = WHAT this module does (not how)
- Tasks = execution authority (add only when status=Ready)
- Task fields: Intent + Outcome + Validation (required)
- NO implementation detail in tasks
See: plans/aps-rules.md

ID: IPC (2-6 uppercase chars)
-->

# IPC Socket Foundation

| ID | Owner | Status |
|----|-------|--------|
| IPC | @joshuaboys | Draft |

## Purpose

Provide a cross-platform Unix socket control protocol that allows external
processes to send commands to a running Ghostty instance. This is the
foundational layer that all other multi-agent features build on. It replaces
the need for platform-specific IPC (D-Bus on Linux only) with a universal
mechanism that works on macOS, Linux, and eventually Windows (named pipes).

## In Scope

- Unix domain socket lifecycle (create, listen, accept, close)
- Socket path discovery and advertisement (environment variable, file)
- Request/response protocol with versioning
- Mapping IPC requests to existing `apprt/action.zig` actions
- CLI integration (`ghostty +` commands routing through socket)
- Authentication/authorization (same-user file permissions)
- Concurrent client handling

## Out of Scope

- D-Bus deprecation (D-Bus continues to work alongside socket)
- GUI for IPC configuration
- Network/TCP socket binding (security boundary)
- Custom scripting language or plugin runtime

## Interfaces

**Depends on:**

- `apprt/action.zig` — action dispatch for executing commands
- `apprt/surface.zig` — surface lifecycle for targeting
- `config/Config.zig` — socket enable/disable and path configuration

**Exposes:**

- Unix socket accepting structured requests from any local process
- `GHOSTTY_SOCKET` environment variable for child processes to discover socket
- Protocol version negotiation for forward compatibility
- Response stream for query results and event subscriptions

## Ready Checklist

Change status to **Ready** when:

- [ ] Purpose and scope are clear
- [ ] Dependencies identified
- [ ] D-001 (wire format) decided
- [ ] D-002 (socket path convention) decided
- [ ] At least one task defined

## Tasks

### IPC-001: Socket listener lifecycle

- **Intent:** Ghostty creates and tears down a Unix socket that accepts connections
- **Expected Outcome:** Socket is created on app start, advertised via env var, removed on clean shutdown
- **Validation:** `echo '{"version":1,"action":"ping"}' | socat - UNIX:$GHOSTTY_SOCKET` returns a response
- **Dependencies:** D-001, D-002
- **Confidence:** high

### IPC-002: Action dispatch over socket

- **Intent:** IPC requests map to existing runtime actions and return results
- **Expected Outcome:** All actions in `apprt/action.zig` are invocable via socket with appropriate parameters
- **Validation:** `ghostty +new-window` creates a window via socket instead of D-Bus
- **Dependencies:** IPC-001
- **Confidence:** high

### IPC-003: Protocol versioning and error handling

- **Intent:** Protocol supports version negotiation and structured error responses
- **Expected Outcome:** Version mismatch returns clear error; malformed requests don't crash the server
- **Validation:** Sending invalid JSON or wrong version returns structured error, socket stays alive
- **Dependencies:** IPC-001
- **Confidence:** high

### IPC-004: CLI socket integration

- **Intent:** `ghostty +` CLI commands use socket when available, falling back to D-Bus or direct
- **Expected Outcome:** All existing CLI actions work through socket on all platforms
- **Validation:** `ghostty +list-surfaces` works on macOS (where D-Bus is unavailable)
- **Dependencies:** IPC-002
- **Confidence:** medium

### IPC-005: Multi-client concurrency

- **Intent:** Multiple clients can connect to the socket simultaneously without blocking
- **Expected Outcome:** Two concurrent `socat` sessions both get responses; no deadlocks
- **Validation:** Parallel requests from multiple clients all return correct responses
- **Dependencies:** IPC-001
- **Confidence:** medium

## Execution

Steps: [../execution/IPC.steps.md](../execution/IPC.steps.md)

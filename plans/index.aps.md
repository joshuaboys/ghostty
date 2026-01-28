<!--
APS Index
=========
AGENT: This is NON-EXECUTABLE. Do not create tasks here.
Focus on: intent, scope, modules, risks — NOT implementation.
See: plans/aps-rules.md
-->

# Ghostty Multi-Agent Workflow Support

| Field | Value |
|-------|-------|
| Status | Draft |
| Owner | @joshuaboys |
| Created | 2026-01-28 |

## Problem

Terminal-based multi-agent workflows (multiple AI agents, build workers,
monitors running concurrently) have no first-class support in Ghostty. Users
resort to tmux, external scripts, or manual pane management. Ghostty has strong
primitives (splits, tabs, shell integration, keybind tables, OSC sequences) but
no programmatic control surface to compose them into orchestrated workflows.

Competing terminals (Kitty `kitty @`, Wezterm `wezterm cli`, iTerm2 Python API)
already offer remote-control interfaces. Ghostty needs a cross-platform IPC
layer and the surrounding features to enable scriptable multi-agent topologies.

## Success Criteria

- [ ] External scripts can create/destroy splits, tabs, and windows programmatically
- [ ] Each surface has a stable identifier that can be targeted by IPC and keybindings
- [ ] Orchestrators can read terminal content and send input to any surface by ID
- [ ] Configuration supports event-driven hooks (surface lifecycle, bell, command completion)
- [ ] Full pane layouts can be saved to and restored from a declarative spec
- [ ] Input can be broadcast to multiple surfaces simultaneously

## Constraints

- Must work cross-platform (macOS, Linux; Windows when supported)
- Must not regress single-user, non-agent workflows (zero overhead when unused)
- IPC protocol must be secure (socket permissions, no remote network exposure)
- Must integrate cleanly with existing action system (`apprt/action.zig`)
- Zig-only implementation (no external runtime dependencies)
- Must not break existing D-Bus integration on Linux — extend, don't replace

## Modules

| Module | Purpose | Status | Dependencies |
|--------|---------|--------|--------------|
| [IPC](./modules/01-ipc.aps.md) | Cross-platform Unix socket control protocol | Draft | — |
| [SURF](./modules/02-surface.aps.md) | Surface identity, targeting, and metadata | Draft | IPC |
| [QUERY](./modules/03-query.aps.md) | State query APIs (text, layout, surfaces) | Draft | IPC, SURF |
| [EVENT](./modules/04-event.aps.md) | Event subscription and config hooks | Draft | IPC |
| [LAYOUT](./modules/05-layout.aps.md) | Layout save/restore and programmatic creation | Draft | IPC, SURF |
| [BCAST](./modules/06-broadcast.aps.md) | Broadcast input to multiple surfaces | Draft | SURF |

## Milestones

| Milestone | Modules | Description |
|-----------|---------|-------------|
| M1: Foundation | IPC, SURF | Socket listener, surface IDs, basic actions via IPC |
| M2: Observability | QUERY, EVENT | Read surface content, subscribe to events |
| M3: Orchestration | LAYOUT, BCAST | Declarative layouts, broadcast input |

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Security: socket allows arbitrary terminal control | High | File-permission-based access control, same-user-only, no network binding |
| Complexity: IPC layer touches all platform runtimes | High | Abstract behind `apprt` action system; socket layer is platform-agnostic, dispatch reuses existing actions |
| Protocol stability: early API churn frustrates users | Medium | Version the protocol from day one; start minimal, extend additively |
| Performance: state queries on large scrollback | Medium | Pagination, line limits, async responses |
| macOS sandboxing: socket creation may be restricted | Medium | Use `$TMPDIR` or App Group container; test in sandbox early |

## Open Questions

- [ ] JSON vs. MessagePack vs. line protocol — what's the right wire format?
- [ ] Should the CLI (`ghostty +action`) reuse the socket protocol or remain D-Bus-only on Linux?
- [ ] How do surface IDs survive tab/split reordering? UUID vs. sequential?
- [ ] Should event hooks in config be shell commands or a restricted DSL?
- [ ] How does this interact with tmux control mode (avoid duplicate abstractions)?

## Decisions

- **D-001:** Wire format for IPC protocol — *pending*
- **D-002:** Socket path convention across platforms — *pending*
- **D-003:** Whether to deprecate D-Bus in favor of socket or run both — *pending*
- **D-004:** Surface ID format and lifecycle — *pending*

## What's Next

1. Finalize D-001 (wire format) and D-002 (socket path)
2. Move IPC module to Ready
3. Begin IPC-001: socket listener implementation

# Ghostty Multi-Agent Workflow Brainstorm

## Context

Ghostty has a rich set of primitives — splits, tabs, keybindings, shell
integration, D-Bus IPC, escape sequences, tmux control mode, and a C embedding
API — that can be composed into powerful multi-agent orchestration patterns.
This document explores concrete strategies for command-and-control, visibility,
and coordination across multiple autonomous agents running in a single Ghostty
instance.

---

## 1. Spatial Layout as Agent Topology

### The Idea
Use Ghostty's split pane system as a physical representation of your agent
topology. Each pane is one agent. The spatial arrangement encodes the
relationship between agents.

### Patterns

**Pipeline (left-to-right splits)**
```
[ Agent A: fetch ] | [ Agent B: transform ] | [ Agent C: load ]
```
Each agent's stdout feeds context to the next. Use named pipes or `tee` to
bridge them.

**Hub-and-Spoke (center + surrounding splits)**
```
[ monitor ]  [ worker-1 ]
[ orchestrator ]
[ worker-2 ]  [ worker-3 ]
```
Center pane runs the orchestrator. Surrounding panes are worker agents. The
orchestrator communicates via files, sockets, or named pipes.

**Dashboard (horizontal strips)**
```
[ logs / event stream          ]
[ agent-1 ] [ agent-2 ] [ ... ]
[ command input                ]
```
Top pane tails a shared log. Bottom pane is your interactive command surface.
Middle row is the agent pool.

### How to Set Up Programmatically

```bash
# Launch ghostty with initial command, then use keybind actions
# to create the layout. On Linux, D-Bus can trigger actions:
gdbus call --session \
  --dest com.mitchellh.ghostty \
  --object-path /com/mitchellh/ghostty \
  --method org.gtk.Actions.Activate new-window [] []
```

Currently splits can only be created via keybindings. A scriptable split
creation mechanism (see Section 8) would unlock full programmatic layout.

---

## 2. Tab-per-Concern Separation

### The Idea
Use tabs to separate orthogonal concerns, and splits within tabs for related
agents.

### Example Layout

| Tab | Purpose | Panes |
|-----|---------|-------|
| 1 - Orchestrator | Command & control | Single pane: orchestrator process |
| 2 - Workers | Active agents | 2-4 splits, one per worker agent |
| 3 - Monitoring | Observability | `top`, log tails, metrics |
| 4 - Staging | Review & QA | Git diff, test runners |

### Keybind Shortcuts for Fast Navigation

```
# ghostty config
keybind = ctrl+1=goto_tab:1
keybind = ctrl+2=goto_tab:2
keybind = ctrl+3=goto_tab:3
keybind = ctrl+4=goto_tab:4

# Quick cycle through agent panes
keybind = alt+n=goto_split:next
keybind = alt+p=goto_split:previous
```

---

## 3. Shell Integration for Agent Awareness

### The Idea
Ghostty's shell integration already tracks prompts and working directories.
Extend this to make Ghostty aware of what each agent is doing.

### Techniques

**Custom window/tab titles per agent**
```bash
# Set pane title to agent identity (OSC 2)
printf '\e]2;agent:fetcher:running\a'

# Set tab title
printf '\e]1;Worker Pool\a'
```

**Prompt marking for jump-to-prompt navigation**
With shell integration enabled, `jump_to_prompt` lets you skip between command
boundaries across agent output. Useful for reviewing what each agent did.

**Working directory reporting (OSC 7)**
Each agent's shell reports its cwd. Ghostty tracks this per-surface, so you
always know where each agent is operating.

---

## 4. Escape Sequence Control Channel

### The Idea
Use OSC and CSI escape sequences as a lightweight control channel between a
script and Ghostty, without needing IPC infrastructure.

### Useful Sequences

| Sequence | Purpose |
|----------|---------|
| `OSC 2` | Set window title (agent status) |
| `OSC 7` | Report working directory |
| `OSC 8` | Create clickable hyperlinks in output |
| `OSC 9` / `OSC 777` | Desktop notifications (agent alerts) |
| `OSC 52` | Read/write clipboard (share data between panes) |
| `OSC 4` / `OSC 10-11` | Change colors (visual status coding) |

### Agent Status via Color Coding

```bash
# Agent is idle - green background
printf '\e]11;#1a2b1a\a'

# Agent is working - blue background
printf '\e]11;#1a1a2b\a'

# Agent hit an error - red background
printf '\e]11;#2b1a1a\a'
```

Each pane gets a visual status without needing to read output.

### Desktop Notifications for Critical Events

```bash
# OSC 9 (iTerm2-style, supported by Ghostty)
printf '\e]9;Build failed in worker-3\a'

# OSC 777 (rxvt-style)
printf '\e]777;notify;Agent Alert;Task completed\a'
```

---

## 5. Clipboard as Shared Memory (OSC 52)

### The Idea
OSC 52 lets any pane read/write the system clipboard. Use this as a simple
shared-memory mechanism between agents.

```bash
# Agent A writes result to clipboard
printf '\e]52;c;%s\a' "$(echo -n 'result-data' | base64)"

# Agent B reads from clipboard
printf '\e]52;c;?\a'
```

### Limitations
- Single clipboard = single value (no structured sharing)
- Race conditions if multiple agents write simultaneously
- Better suited as a "last result" register than a message bus

### Better Alternatives for Structured Sharing
- Named pipes (`mkfifo`)
- Shared files with `inotifywait`
- Unix domain sockets
- Redis/SQLite as a lightweight message broker

---

## 6. Tmux Control Mode Integration

### The Idea
Ghostty has tmux control mode support (`src/terminal/tmux/`). This is a
powerful but underexplored vector for multi-agent orchestration.

### How Tmux Control Mode Works
When a tmux client connects in control mode (`tmux -CC`), tmux sends
structured text commands instead of drawing to the terminal. Ghostty parses
these and manages windows/panes natively.

### Multi-Agent Pattern with Tmux

```bash
# Start tmux session with named windows for each agent
tmux new-session -d -s agents -n orchestrator
tmux new-window -t agents -n worker-1
tmux new-window -t agents -n worker-2
tmux new-window -t agents -n monitor

# Send commands to specific agents
tmux send-keys -t agents:worker-1 './run-agent.sh fetch' Enter
tmux send-keys -t agents:worker-2 './run-agent.sh transform' Enter
tmux send-keys -t agents:monitor 'tail -f /tmp/agent-events.log' Enter

# Connect Ghostty in control mode for native pane rendering
ghostty -e tmux -CC attach -t agents
```

### Benefits
- Full programmatic control over pane layout
- Send commands to any pane by name
- Capture pane output (`tmux capture-pane`)
- Resize, create, destroy panes via script
- Session persistence (agents survive terminal close)

---

## 7. D-Bus Orchestration (Linux)

### The Idea
On Linux, Ghostty exposes actions via D-Bus. Build an orchestrator that drives
Ghostty entirely through D-Bus calls.

### Current D-Bus Interface

```bash
# Create a new window
gdbus call --session \
  --dest com.mitchellh.ghostty \
  --object-path /com/mitchellh/ghostty \
  --method org.gtk.Actions.Activate \
  new-window [] []

# With a specific command
gdbus call --session \
  --dest com.mitchellh.ghostty \
  --object-path /com/mitchellh/ghostty \
  --method org.gtk.Actions.Activate \
  new-window "[<['./agent.sh', 'worker-1']>]" []
```

### What's Missing for Full Orchestration
The D-Bus surface currently only exposes `new_window`. To enable full
orchestration, these actions would need D-Bus exposure:

- `new_tab` - Create tabs for agent grouping
- `new_split` - Create panes for agent placement
- `goto_tab` / `goto_split` - Navigate to specific agents
- `close_surface` - Terminate an agent's pane
- `reload_config` - Hot-reload configuration changes
- **State queries** - List tabs, list splits, get pane content

---

## 8. Proposed: Unix Socket Control Protocol

### The Idea
A cross-platform IPC mechanism (not D-Bus-dependent) that allows full
programmatic control of Ghostty. Similar to what Kitty (`kitty @`), Wezterm
(`wezterm cli`), and iTerm2 (Python API) offer.

### Strawman Protocol

```bash
# Socket at $XDG_RUNTIME_DIR/ghostty/$PID.sock or similar

# List all surfaces
echo '{"action": "list-surfaces"}' | socat - UNIX:$GHOSTTY_SOCK

# Create a new split in a specific tab
echo '{"action": "new-split", "target": "tab:2", "direction": "right", "command": "./agent.sh"}' \
  | socat - UNIX:$GHOSTTY_SOCK

# Get content of a surface
echo '{"action": "get-text", "target": "surface:5", "lines": 50}' \
  | socat - UNIX:$GHOSTTY_SOCK

# Send input to a surface
echo '{"action": "send-text", "target": "surface:3", "text": "ls -la\n"}' \
  | socat - UNIX:$GHOSTTY_SOCK

# Subscribe to events
echo '{"action": "subscribe", "events": ["surface-created", "surface-closed", "title-changed"]}' \
  | socat - UNIX:$GHOSTTY_SOCK
```

### Why This Matters for Multi-Agent
- **Create** agent panes programmatically
- **Monitor** agent output without switching focus
- **Send** commands to specific agents
- **React** to agent events (completion, errors)
- **Query** layout state for dashboard building

---

## 9. Keybind Tables as Agent Modes

### The Idea
Ghostty supports named keybind tables (modal keybinding). Use this to create
an "agent control mode" where keys map to agent operations.

### Configuration

```
# Enter agent control mode with ctrl+a
keybind = ctrl+a=activate_key_table:agent_control

# Agent control mode bindings
keybind = agent_control/1=goto_tab:1
keybind = agent_control/2=goto_tab:2
keybind = agent_control/3=goto_tab:3
keybind = agent_control/r=reload_config
keybind = agent_control/n=new_split:right
keybind = agent_control/x=close_surface
keybind = agent_control/z=toggle_split_zoom
keybind = agent_control/e=equalize_splits
keybind = agent_control/escape=deactivate_key_table
```

This gives you a tmux-like prefix key specifically for agent management,
without conflicting with the agents' own keybindings.

---

## 10. Write-to-File Actions for Agent Output Capture

### The Idea
Ghostty has `write_scrollback_file`, `write_screen_file`, and
`write_selection_file` actions. These dump terminal content to files that an
orchestrator can process.

### Pattern: Periodic Output Scraping

```bash
# Orchestrator script (pseudocode)
while true; do
    # Trigger scrollback dump via keybind or (future) IPC
    # Read the dumped file
    content=$(cat /tmp/ghostty-scrollback-*)

    # Parse agent output for status
    if echo "$content" | grep -q "ERROR"; then
        notify-send "Agent error detected"
    fi

    sleep 5
done
```

### Better with IPC
If the socket protocol (Section 8) existed, you could `get-text` from any
surface without needing keybind-triggered file writes.

---

## 11. Multi-Instance Coordination

### The Idea
Run multiple Ghostty instances, each responsible for a different agent cluster.
Coordinate them externally.

### GTK Single-Instance Mode

```
# Config: force separate instances
gtk-single-instance = false
```

Each instance gets its own D-Bus name and can be targeted independently.

### Instance Identification

```
# Use --class to name instances
ghostty --class=ghostty-workers &
ghostty --class=ghostty-monitors &

# Target specific instance via D-Bus
gdbus call --session \
  --dest com.mitchellh.ghostty-workers \
  --object-path /com/mitchellh/ghostty \
  --method org.gtk.Actions.Activate new-window [] []
```

---

## 12. Practical Recipes

### Recipe A: Claude Code Multi-Agent Setup

```bash
#!/bin/bash
# Launch a Ghostty session for running multiple Claude Code agents

# Tab 1: Orchestrator agent
ghostty -e claude --project /path/to/project &

# Use tmux for pane management within the session
tmux new-session -d -s claude-agents -n planner
tmux send-keys -t claude-agents:planner 'claude "Plan the implementation"' Enter

tmux new-window -t claude-agents -n frontend
tmux send-keys -t claude-agents:frontend 'claude "Implement the React components"' Enter

tmux new-window -t claude-agents -n backend
tmux send-keys -t claude-agents:backend 'claude "Implement the API endpoints"' Enter

tmux new-window -t claude-agents -n tests
tmux send-keys -t claude-agents:tests 'claude "Write comprehensive tests"' Enter

# Attach in Ghostty
ghostty -e tmux attach -t claude-agents
```

### Recipe B: Agent Event Log with Desktop Notifications

```bash
#!/bin/bash
# Wrapper that adds Ghostty-native status reporting to any agent

AGENT_NAME="$1"
AGENT_CMD="${@:2}"

# Set pane title
printf '\e]2;%s: starting\a' "$AGENT_NAME"

# Set status color (blue = working)
printf '\e]11;#1a1a2b\a'

# Run the agent
if $AGENT_CMD; then
    printf '\e]2;%s: done\a' "$AGENT_NAME"
    printf '\e]11;#1a2b1a\a'  # green = success
    printf '\e]9;%s completed successfully\a' "$AGENT_NAME"
else
    printf '\e]2;%s: FAILED\a' "$AGENT_NAME"
    printf '\e]11;#2b1a1a\a'  # red = error
    printf '\e]9;%s FAILED - check output\a' "$AGENT_NAME"
fi
```

### Recipe C: Shared Event Bus via Named Pipes

```bash
#!/bin/bash
# Set up a simple event bus that agents can publish/subscribe to

EVENT_PIPE="/tmp/ghostty-agent-events"
mkfifo "$EVENT_PIPE" 2>/dev/null

# Monitor pane: tail the event bus
# (run in one Ghostty split)
tail -f "$EVENT_PIPE"

# Agents publish events:
echo "$(date +%T) [worker-1] task:complete id:42" > "$EVENT_PIPE"
echo "$(date +%T) [worker-2] task:error id:43 msg:timeout" > "$EVENT_PIPE"
```

---

## 13. Feature Wishlist for Multi-Agent Workflows

Ranked by impact:

1. **Cross-platform IPC socket** - The single biggest enabler. Allow external
   scripts to create splits/tabs, send input, read output, and subscribe to
   events. This is table stakes for Kitty and Wezterm.

2. **Surface identification** - Expose surface IDs and allow targeting specific
   surfaces by ID or title in keybindings and IPC.

3. **Event hooks in config** - Execute commands on events like
   `surface-created`, `surface-closed`, `command-completed`, `bell`. This
   enables reactive orchestration without polling.

4. **Broadcast input mode** - Type once, send to all panes (or a tagged subset).
   Useful for running the same command across multiple agents.

5. **Pane read-back API** - Programmatically read the last N lines of any pane.
   Essential for monitoring agent output from an orchestrator.

6. **Surface tagging/metadata** - Attach key-value metadata to surfaces. An
   orchestrator could tag panes with agent roles and query by tag.

7. **Layout save/restore** - Snapshot and restore a full layout (tabs, splits,
   commands). Lets you define agent topologies as config and spin them up
   instantly.

8. **Conditional keybindings on surface title** - Bind different keys depending
   on which agent is focused (based on title or tag).

---

## Summary

Ghostty already has strong primitives for multi-agent work:
- **Splits + tabs** for spatial organization
- **Shell integration** for command awareness
- **OSC sequences** for status signaling and notifications
- **Tmux control mode** for programmatic pane management
- **Keybind tables** for modal agent-control interfaces
- **D-Bus** (Linux) for external automation

The main gap is a **cross-platform IPC protocol** that enables full
programmatic control. Until that exists, tmux control mode is the most
powerful bridge for orchestration, and OSC sequences are the best lightweight
signaling mechanism.

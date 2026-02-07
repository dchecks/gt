# Gas Town Orchestration Reference

Gas Town is a multi-agent orchestration system for Claude Code with persistent work tracking.
This file contains everything needed to operate as an orchestrator in this town.

## Architecture

```
~/gt/                         Town root
├── .beads/                   Town-level beads (hq-* prefix)
│   ├── issues.jsonl          JSONL export (git-native)
│   ├── beads.db              SQLite primary storage
│   ├── config.yaml           bd configuration
│   └── formulas/             Formula templates (.formula.toml)
├── mayor/                    Mayor agent home
├── deacon/                   Deacon agent + dogs
│   ├── heartbeat.json        Deacon freshness tracker
│   └── dogs/boot/            Boot agent (ephemeral watchdog)
├── daemon/                   Go daemon (mechanical heartbeat)
├── settings/                 Town config (escalation, etc.)
├── logs/                     System logs
└── <rig>/                    Project container (NOT a git clone)
    ├── config.json           Rig identity
    ├── .repo.git/            Bare repo shared by worktrees
    ├── mayor/rig/            Mayor's clone (canonical .beads/)
    ├── witness/              Monitor agent (no git clone)
    ├── refinery/rig/         Worktree on main branch
    ├── crew/<name>/rig/      Persistent human workspaces
    └── polecats/<name>/rig/  Ephemeral worker worktrees
```

## Roles

### Town-Level

| Role | Location | Lifecycle | Purpose |
|------|----------|-----------|---------|
| **Mayor** | `mayor/` | Persistent singleton | Global coordinator, creates convoys, distributes work |
| **Deacon** | `deacon/` | Long-running patrol loop | Background supervisor, monitors system health |
| **Boot** | `deacon/dogs/boot/` | Ephemeral (fresh each tick) | Watchdog triage - decides if Deacon needs waking |
| **Daemon** | `daemon/` | Persistent Go process | Mechanical 3-min heartbeat, spawns Boot |

### Rig-Level

| Role | Location | Lifecycle | Purpose |
|------|----------|-----------|---------|
| **Witness** | `<rig>/witness/` | Persistent | Monitors polecats, manages lifecycle, dispatches work |
| **Refinery** | `<rig>/refinery/rig/` | Persistent | Merge queue processor, rebases and merges to main |
| **Polecat** | `<rig>/polecats/<name>/rig/` | Ephemeral | Worker agent - spawns, works, self-cleans via `gt done` |
| **Crew** | `<rig>/crew/<name>/rig/` | Persistent | Human workspace, never auto-garbage-collected |

## The Propulsion Principle (GUPP)

**"If there is work on your Hook, YOU MUST RUN IT."**

- No supervisor polling. Work on your hook is a deliberate assignment.
- Delays stall the entire engine. Other agents may be blocked on your output.
- On startup: Check hook -> If hooked, EXECUTE immediately. If empty, check mail.
- Hooked means assigned work triggering autonomous mode.

## Core Concepts

### Beads
Git-backed atomic work units stored in JSONL. The fundamental tracking unit.
- ID format: `<prefix>-<5char>` (e.g., `hq-k9z`, `hq-cv-zmds2`)
- Statuses: `open`, `in_progress`, `hooked`, `done`
- Types: `task`, `bug`, `epic`, `agent`, `convoy`, `molecule`, `gate`

### Convoys
Persistent tracking units for batched work. Primary dashboard visibility.
- ID prefix: `hq-cv-*`
- Track issues via `tracks` dependency type
- Auto-created on single-issue slings for visibility
- States: open (active) or closed/landed (all issues done)

### Molecules
Multi-step workflow instances. Each step is a tracked bead.
```
Formula (TOML) → bd cook → Protomolecule → bd mol pour → Molecule (persistent)
                                          → bd mol wisp → Wisp (ephemeral)
```
- **Molecule**: Persistent, synced, audit trail
- **Wisp**: Ephemeral, for patrol cycles, burned after use
- Navigate with `bd ready`, `bd mol current`, `bd close <step> --continue`

### Hooks
Pinned bead on an agent. The agent's primary assignment.
- Check with `gt hook`
- GUPP: if hooked, execute immediately

## Polecat Lifecycle

Three layers, each independent:

| Layer | Component | Persistence |
|-------|-----------|-------------|
| **Session** | Claude (tmux pane) | Cycles per step/handoff |
| **Sandbox** | Git worktree | Until nuke |
| **Slot** | Pool name allocation | Until nuke |

Three states (NO idle state):

| State | Meaning |
|-------|---------|
| **Working** | Actively performing tasks |
| **Stalled** | Session interrupted, never restarted |
| **Zombie** | Completed work but failed to terminate |

### Lifecycle Flow
```
gt sling <bead> <rig>
→ Allocate slot (e.g., onyx)
→ Create sandbox (worktree on new branch)
→ Start session (Claude in tmux)
→ Hook molecule to polecat
→ Work happens (sessions may cycle via handoff)
→ gt done (self-cleaning)
  → Push branch to origin
  → Submit to merge queue
  → Request self-nuke
  → Exit immediately
→ Refinery merges from MQ
  → On conflict: spawns FRESH polecat (never sends back)
```

### Polecat Contract
- **DO**: Execute hooked work, push branch, submit via `gt done`
- **DO NOT**: Push to main, close own issue, wait for merge, handle rebase conflicts

## Watchdog Chain

```
Daemon (Go, 3min tick) → Boot (AI, ephemeral) → Deacon (AI, patrol loop) → Workers
```

### Heartbeat Freshness

| Age | State | Boot Action |
|-----|-------|-------------|
| < 5 min | Fresh | Nothing |
| 5-15 min | Stale | Nudge if pending work |
| > 15 min | Very stale | Wake (possible hang) |

### State Files

| File | Purpose | Updated By |
|------|---------|-----------|
| `deacon/heartbeat.json` | Deacon freshness | Deacon (each cycle) |
| `deacon/dogs/boot/.boot-running` | In-progress marker | Boot spawn |
| `deacon/dogs/boot/.boot-status.json` | Last triage result | Boot |
| `daemon/daemon.pid` | Daemon process ID | Daemon startup |
| `daemon/daemon.log` | Activity log | Daemon |

## Commands Quick Reference

### Work Assignment (gt sling)

```bash
# Auto-spawn polecat in rig
gt sling <bead> <rig>

# Batch sling (parallel polecats)
gt sling <bead1> <bead2> <bead3> <rig>

# Specific target
gt sling <bead> <rig>/polecats/<name>
gt sling <bead> crew
gt sling <bead> mayor

# With formula
gt sling mol-polecat-work --on <bead> <rig>

# With instructions
gt sling <bead> <rig> --args "focus on security"

# Create polecat if missing
gt sling <bead> <rig> --create

# Dry run
gt sling <bead> <rig> --dry-run
```

### Beads (bd)

```bash
# Issue CRUD
bd create --title "..." --type bug --priority 1 --description "..."
bd show <id>
bd update <id> --status in_progress
bd close <id>
bd list
bd search <query>

# Dependencies
bd dep add <issue> <depends-on> --type tracks|blocks|parent-child
bd dep list <id>
bd dep tree <id>

# Formulas & Molecules
bd formula list
bd cook <formula>
bd mol pour <proto>
bd mol wisp <proto>
bd mol current
bd mol squash <id>
bd mol burn <id>
bd ready

# Sync
bd sync
```

### Convoy Management

```bash
gt convoy create "Name" <issue-ids>
gt convoy list
gt convoy show <id>
gt convoy summary
gt convoy detail

# Add issues to convoy via dependency
bd dep add <convoy-id> <issue-id> --type tracks
```

### Agent & Session Management

```bash
gt agents                    # List active agents
gt session list              # Active sessions
gt session attach <name>     # Connect to session
gt session kill <name>       # Terminate session
gt up                        # Start all agents
gt shutdown                  # Stop all agents
gt doctor                    # Validate environment
gt health                    # System health summary
```

### Communication

```bash
gt mail send <addr> -s "Subject" -m "Body"
gt mail inbox
gt mail read <id>
gt mail check --inject       # Check and inject into context

# Address format: <rig>/<role> or <rig>/<type>/<name>
# Examples: bonished/witness, bonished/polecats/onyx, mayor/, deacon/
```

### Escalation

```bash
gt escalate --severity high -s "Subject" -m "Body"
gt escalate list
gt escalate ack <id>
gt escalate stale            # Re-escalate unacknowledged
gt escalate close <id>
```

### Emergency

```bash
gt panic                     # Emergency shutdown
gt recover                   # Recovery after panic
gt reset                     # Complete system reset
```

### Merge Queue

```bash
gt mq list
gt mq add <branch>
gt mq remove <branch>
```

### Context & Lifecycle

```bash
gt prime                     # Context recovery (run at session start)
gt hook                      # What's on my hook
gt done                      # Signal completion (polecat self-clean)
gt handoff -s "..." -m "..." # Hand off to fresh session
gt costs record              # Record session costs
```

## Mail Protocol

### Message Types

| Type | Route | Purpose |
|------|-------|---------|
| `POLECAT_DONE` | Polecat -> Witness | Signal work completion |
| `MERGE_READY` | Witness -> Refinery | Branch ready for merge |
| `MERGED` | Refinery -> Witness | Merge confirmed, safe to nuke |
| `MERGE_FAILED` | Refinery -> Witness | Non-conflict merge failure |
| `REWORK_REQUEST` | Refinery -> Witness | Rebase needed (conflicts) |
| `WITNESS_PING` | Witness -> Deacon | Second-order health monitoring |
| `HELP` | Any -> Mayor | Request intervention |
| `HANDOFF` | Agent -> self | Session continuity |

### Completion Flow
```
Polecat: gt done → POLECAT_DONE
Witness: verifies → MERGE_READY
Refinery: merges → MERGED
Witness: nukes polecat sandbox
```

## Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `GT_ROLE` | Agent role type | `mayor`, `polecat`, `crew` |
| `GT_ROOT` | Town root directory | `/Users/danski/dev/gt` |
| `GT_RIG` | Rig name | `bonished` |
| `GT_POLECAT` | Polecat worker name | `onyx` |
| `GT_CREW` | Crew worker name | `danski` |
| `BD_ACTOR` | Agent identity for attribution | `bonished/polecats/onyx` |
| `BEADS_DIR` | Beads database location | path to `.beads/` |
| `BEADS_NO_DAEMON` | Disable beads daemon | `1` (polecat/crew) |

## Settings & Configuration

### Settings Inheritance
Claude Code searches upward from working directory:
```
polecats/<name>/rig/.claude/settings.json   (most specific)
polecats/<name>/.claude/settings.json
polecats/.claude/settings.json              (shared by all polecats)
<rig>/.claude/settings.json
~/gt/.claude/settings.json
```

### Hooks Management
```bash
gt hooks sync                # Regenerate all settings.json
gt hooks diff                # Preview changes
gt hooks base                # Edit shared base config
gt hooks override <target>   # Edit role/rig-specific overrides
gt hooks list                # Show managed locations
gt hooks init                # Bootstrap from existing files
```

### Default Hook Events
- **SessionStart**: `gt prime --hook` (context injection)
- **PreCompact**: `gt prime --hook` (re-inject on compression)
- **UserPromptSubmit**: `gt mail check --inject` (check mail)
- **Stop**: `gt costs record` (record costs)

### Rig Config (`config.json`)
```json
{
  "type": "rig",
  "name": "bonished",
  "git_url": "https://github.com/...",
  "beads": { "prefix": "hq" }
}
```

### Beads Routing
Commands route based on issue ID prefix via `~/gt/.beads/routes.jsonl`.
Debug with: `BD_DEBUG_ROUTING=1 bd show <id>`

## Escalation Severity

| Level | Route |
|-------|-------|
| Low | Bead only |
| Medium | Bead + Mayor mail |
| High | Bead + Mayor + human email |
| Critical | All channels (bead + mail + email + SMS) |

Unacknowledged escalations auto-bump severity after 4 hours (up to 2x).

## Landing the Plane (Session End)

**Mandatory steps when ending any work session:**

1. File issues for remaining work
2. Run quality gates (tests, linters)
3. Update issue status
4. **PUSH TO REMOTE**:
   ```bash
   git pull --rebase
   bd sync
   git push
   ```
5. Clean up stashes, prune branches
6. Verify all changes committed AND pushed
7. Hand off context for next session

**Work is NOT complete until `git push` succeeds.**

## Common Orchestration Patterns

### Create and dispatch parallel work
```bash
# Create beads
bd create --title "Fix A" --type bug --priority 1
bd create --title "Fix B" --type bug --priority 1
bd create --title "Feature C" --type task --priority 2

# Batch sling to rig (auto-spawns one polecat per bead)
gt sling hq-xxx hq-yyy hq-zzz bonished

# Or create convoy first for tracking
gt convoy create "Sprint work" hq-xxx hq-yyy hq-zzz
```

### Track work with convoy
```bash
gt convoy create "UI fixes" hq-k9z hq-s14 hq-1tj
# Or add to existing convoy
bd dep add hq-cv-zmds2 hq-k9z --type tracks
```

### Check on agents (REAL health check)

Metadata lies. Sessions existing doesn't mean work is happening. Beads being hooked doesn't mean progress. The ONLY way to know actual agent state is to read what's on screen.

**Step 1: Capture every active pane**
```bash
# For each active session, read the last 30 lines of actual terminal output
tmux capture-pane -t gt-bonished-<name> -p | tail -30
```

**Step 2: Classify each agent by what you SEE**

| You see | Real state | Action |
|---------|------------|--------|
| Active tool calls, streaming output | **Working** | Leave it alone |
| Welcome screen / "Try how do I..." | **Stalled** | Never started. Nuke and re-sling |
| Idle prompt after pushing branch | **Zombie** | Finished but never ran `gt done` |
| Pushed to main/master directly | **Zombie + contract violation** | Nuke, check damage |
| Error messages, repeated retries | **Stuck** | Nuke and re-sling |
| Waiting for user input | **Stalled** | Nuke and re-sling (polecats are autonomous) |

**Step 3: Check the pipeline is flowing**
```bash
gt mail inbox                # Does witness have POLECAT_DONE messages?
gt mq list                   # Are there branches in the merge queue?
```
If polecats show done but witness has no mail and MQ is empty, the completion flow is broken.

**Do NOT rely on these alone — they only confirm allocation, not progress:**
```bash
gt agents                    # Who's allocated (not who's working)
gt convoy list               # What's tracked (not what's moving)
gt session list              # What tmux panes exist (not what they're doing)
gt health                    # System-level checks
gt doctor                    # Environment validation
```

### Handle stuck polecat
```bash
gt session list              # Find the session
# Check what's actually on screen:
tmux capture-pane -t gt-<rig>-<name> -p | tail -30
# If truly stuck:
gt polecat nuke <name>       # Witness nukes sandbox
gt sling <bead> <rig>        # Respawn fresh
```

## Common Mistakes

1. **Using dogs for user work** - Dogs are Deacon infrastructure helpers, not workers
2. **Confusing crew with polecats** - Crew is persistent/human-managed, polecats are transient/Witness-managed
3. **Waiting for confirmation when hooked** - The hook IS your assignment (GUPP)
4. **Thinking polecats can be idle** - No idle state exists. Non-working = stalled or zombie
5. **Manually reading formula files** - Use `bd ready` to navigate molecules, not raw TOML
6. **Not pushing before ending session** - Work is stranded until pushed
7. **Sending work back to completed polecats** - They're gone after `gt done`. Spawn fresh.

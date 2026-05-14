```
     ______  ______  ____  ____  ______  __  __   __
    /\  ___\/\  __ \/\  _-\ \  _-\/\__  _\/\ \/\ \ /\ \
    \ \ \___\ \  __ \ \ \/ \ \ \/ \/_/\ \/\ \ \_\ \\ \ \
     \ \_____\ \_\ \_\ \____-\ \____-  \ \_\ \ \_____\\ \_\
      \/_____/\/_/\/_/\/____/ \/____/   \/_/  \/_____/ \/_/

              ~  ~  ~  ~  ~  ~  ~  ~  ~  ~  ~  ~
          __|__         FIRST MATE REPORTING       __|__
        _/__|__\_      Every voyage, charted.    _/__|__\_
       |   | |   |    Every port, committed.    |   | |   |
   ____|___|_|___|____  Every barnacle, scraped. |___|_|___|____
  /\                 /\                         /\             /\
 /  \_______________/  \~~~~~~~~~~~~~~~~~~~~~~~/ \____________/ \
/____\             /____\                     /____\          /____\
```

# Captain

**A pirate-guided state machine for executing any complex multi-step task in Claude Code or Cursor CLI.**

Captain turns your implementation plan into a structured voyage: lettered nodes on an ASCII helm, human-in-the-loop gates where you choose them, and a git checkpoint at every port so you can always sail back.

---

## Why It Exists

Complex tasks with AI coding agents tend to go sideways in predictable ways:

- The agent charges ahead and you lose track of where things stand
- Something breaks in step 4 and you have no clean way to roll back to step 2
- You wanted to review a critical decision before the agent bulldozed past it
- The whole thing completes but you have no idea what happened at each step

Captain solves all of that. Every plan becomes a voyage. Every step is a node on the helm. You control which nodes require your sign-off. Every node completion gets a git commit and tag so rollback is `git reset --hard` away. And First Mate (the agent) speaks only in pirate — because building software should have some joy in it.

---

## How It Works

### 1. Invoke Captain

In any Claude Code or Cursor CLI session with a plan ready:

**Claude Code:**
```
/captain
```

**Cursor CLI:**
```
@captain
```

No plan yet? First Mate will either help you write one or parse whatever you have.

### 2. First Mate Charts the Course

Captain parses your plan into lettered nodes and presents them for approval:

```
Ahoy Captain! First Mate parsed the treasure map into these ports:

  [A] DB Schema         — Create users/sessions tables
  [B] Auth Middleware   — JWT verification
  [C] Login Route       — POST /api/login
  [D] Session Mgmt      — Refresh, revoke, cleanup
  [E] Tests             — Integration tests for auth flow
  [F] Docs              — API documentation update

Does this look right, or should First Mate adjust the course?
```

### 3. Set Your HITL Gates

Choose which nodes require your personal inspection before sailing on:

```
  [1] First Mate recommends: A, B, E  ← Recommended
  [2] All nodes — ye trust no one
  [3] Custom — pick yer gates
  [4] No HITL — full speed ahead, ye madlad
```

### 4. The Helm

Captain renders a live ASCII helm that tracks the entire voyage:

```
 ╔═════════════════════════════════════╗
 ║  CAPTAIN'S HELM — Auth System       ║
 ║  [████░░░░░░] 33%   [a] Almanac    ║
 ╠═════════════════════════════════════╣
 ║  ┌───┐ Anchored   ┏━━━┓ At Sea     ║
 ║  ┌ ─ ┐ Pending    ⊘ Skipped        ║
 ║  ⚓ = HITL gate                     ║
 ╚═════════════════════════════════════╝

      ┌───────────────────────┐
      │ [A] DB Schema       ⚓ │   ← anchored (done)
      └───────────────────────┘
                  │
                  ▼
      ┏━━━━━━━━━━━━━━━━━━━━━━━┓
      ┃ [B] Auth Middleware  ⚓ ┃   ← at sea (current)
      ┗━━━━━━━━━━━━━━━━━━━━━━━┛
                  │
                  ▼
      ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐
      │ [C] Login Route        │   ← pending
      └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
```

### 5. HITL Gates

At each gate, you get three options:

```
 ⚓ HITL — [B] Auth Middleware complete.
 Orders, Captain?  [a] accept  [d] redirect  [r] rewind
```

- **`[a]` Accept** — Sail onward to the next node
- **`[d]` Redirect** — Redo this node with new instructions (resets to pre-node git snapshot)
- **`[r]` Rewind** — Roll back to any previous node (hard reset + forward re-execution)

### 6. Git Checkpoints

Every node completion creates a commit and tag automatically:

```
git commit -m "captain: [B] Auth Middleware — anchored"
git tag captain/node-b-auth-middleware
```

Rewind to any node at any time:

```bash
git reset --hard captain/node-a-db-schema
```

### 7. The Almanac

Press `a` at any time to see the full node almanac — every step, its status, and a pirate proverb:

```
 ╔═══════════════════════════════════════════════╗
 ║  NODE ALMANAC                                 ║
 ╚═══════════════════════════════════════════════╝

 [A] DB Schema                        ANCHORED
 ─────────────────────────────────────────────────
 "Ye can't build a ship without a keel, savvy?"
 Create the users and sessions tables. Define
 schema migrations.

 [B] Auth Middleware               >>> AT SEA <<<
 ─────────────────────────────────────────────────
 "Every ship needs a gatekeeper at the gangplank."
 Implement JWT verification middleware. Attach
 to protected routes. Handle token refresh.
```

---

## Execution Strategies

For each node, First Mate can:

| Strategy | When to use |
|----------|-------------|
| **Direct** | First Mate handles it inline |
| **Subagent — Cabin boy** (haiku) | Mechanical tasks, clear specs, 1–2 files |
| **Subagent — Able seaman** (sonnet) | Multi-file, moderate judgment |
| **Subagent — Seasoned quartermaster** (opus) | Architecture, complex judgment |
| **Manual** | You take the helm, First Mate waits |

---

## What Happens When It Goes Wrong

Barnacles happen. When an error surfaces mid-voyage:

```
 ~~~ BARNACLE SPOTTED! ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 Blimey! A barnacle on the hull at Node [E] Tests!

 Error: 3 tests failing in auth.test.ts

 First Mate be scraping the barnacle... stand by...
 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

If First Mate can't fix it automatically, it escalates to a HITL gate regardless of your settings. The voyage never auto-advances past an unresolved error.

---

## Setup

This directory is a dedicated workspace for running Captain voyages. The `.claude/settings.local.json` is pre-configured with the permissions Captain needs when running in Claude Code.

**Claude Code:** Open this directory and invoke `/captain`.

**Cursor CLI:** Open this directory and use `@captain` or paste the Captain skill prompt directly into the chat.

---

## The Vocabulary

| Normal | Pirate |
|--------|--------|
| Done | Anchored |
| Current step | At sea |
| Error / bug | Barnacle |
| Plan | Treasure map |
| Codebase | The ship |
| Files | Scrolls |
| Deploy | Set sail |
| Tests | Test the hull |
| Code review | Captain's inspection |
| Subagent | Press-ganged sailor |
| Blocked | Run aground |

---

*"A pirate who speaks proper be no pirate at all." — First Mate*

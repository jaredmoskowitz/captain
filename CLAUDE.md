# CLAUDE.md

## What this is

Captain: a pirate-themed, human-in-the-loop state machine for running multi-step plans in Claude Code (`/captain`) or Cursor CLI (`@captain`). A plan becomes lettered nodes on an ASCII "helm", with optional HITL gates and a git commit + tag per completed node.

## Current state of the repo

- The repo contains **only `README.md`**. There is no skill/command file, no code, no manifest, no tests.
- No install, build, test, or lint commands exist. Do not invent any.
- The README refers to a pre-configured `.claude/settings.local.json` and a "Captain skill prompt"; **neither is checked in**. If asked to make `/captain` work, those are the pieces that need to be created (e.g. a `.claude/commands/captain.md` or a plugin layout), and README setup instructions updated to match.

## Behavior the README specifies (the spec to implement against)

- Parse a plan into lettered nodes `[A]`, `[B]`, ... and confirm them with the user.
- HITL gate selection: recommended / all / custom / none. Errors always escalate to a gate; never auto-advance past an unresolved error.
- Gate options: `[a]` accept, `[d]` redirect (reset to pre-node snapshot, redo with new instructions), `[r]` rewind (hard reset to an earlier node, re-execute forward).
- `a` at any time shows the "Almanac" (all nodes, status, a pirate proverb).
- Per-node git checkpoint:
  - `git commit -m "captain: [B] Auth Middleware — anchored"`
  - `git tag captain/node-b-auth-middleware`
- Execution strategies per node: direct, subagent by model tier (haiku = "cabin boy", sonnet = "able seaman", opus = "seasoned quartermaster"), or manual.
- The agent ("First Mate") speaks only in pirate; see the vocabulary table in README.md (Done = Anchored, current = At sea, error = Barnacle, etc.).

## Gotchas

- Rewind/redirect rely on `git reset --hard` against `captain/node-*` tags: destructive to uncommitted work in the target repo. Any implementation should confirm with the user before resetting.
- Remote: `github.com/jaredmoskowitz/captain`, default branch `main`.

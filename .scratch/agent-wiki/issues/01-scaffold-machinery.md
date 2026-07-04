Type: task
Status: resolved
Owner: agent

# Scaffold the wiki machinery (INDEX + STYLE + folders)

## Question

Build the wiki's load-bearing bones — independent of game code, so it's ready to capture each system as it lands. The prerequisite for every other wiki ticket.

## Checklist

- [ ] Create `docs/wiki/` with category folders: `system-deep-dives/`, plus top-level `architecture-map.md`, `operations.md`, `gotchas.md`.
- [ ] **`docs/wiki/INDEX.md`** — the routing spine. For each question type an agent might have, point at the right place: *"How does X work? → system-deep-dives/X.md · Why did we pick X? → ../../docs/adr/ · What does term Y mean? → ../../CONTEXT.md · What's the current plan/state? → ../../.scratch/protect-the-middle/map.md · Agent conduct/rules? → ../../AGENTS.md · Where things are → architecture-map.md · How to run → operations.md · Traps → gotchas.md."*
- [ ] **`docs/wiki/STYLE.md`** — the page template + style rules.
  - Fixed deep-dive structure: *What this does → The data → Walkthrough of the code (real `file:line` refs + snippets) → Why it's this way (ADR link) → Gotchas → Status (built/planned).*
  - Style rules: first-principles & bottom-up; concrete real-code refs (no abstract description); narrative prose, not bullet catalogs; how + why together; one page = one system, self-contained; honest about built-vs-planned.
- [ ] Seed `architecture-map.md`, `operations.md`, `gotchas.md` as stubs with a one-line "fill in when…" note and an honest `Status: not yet built` where applicable.

## Notes

- `STYLE.md` sets the style bar for the whole effort — **human approval recommended** on this one (it's taste, like game feel).
- Anti-rot: stubs must say "not yet built" where true; do not pre-write deep content for unbuilt systems.

## Blocked by

_(none — frontier)_

## Answer

Executed by a fresh `@fixer` session (fix-1); reviewed and corrected by the orchestrator. The wiki machinery is live under `docs/wiki/`:

- **`INDEX.md`** — routing spine: 2-sentence opener (layers on, not duplicates) + a 10-row routing table + the anti-rot / transactional-maintenance closing note.
- **`STYLE.md`** — the load-bearing style standard: (A) fixed 7-section page template (`# <System>` → What this does → The data → Walkthrough of the code → Why it's this way → Gotchas → Status); (B) the six Karpathy attributes as do/don't pairs; canonical-example pointer; transactional-maintenance note.
- **`architecture-map.md`** — stub: the 6 intended game systems as `planned` rows, each wired to its real game ticket (04–08) and its future deep-dive.
- **`operations.md`**, **`gotchas.md`** — honest stubs (`Status: not yet built` / `empty so far`).
- **`system-deep-dives/README.md`** — folder purpose + the land-with-the-code rule.

**Reconciled fix-1's 5 flags:** kept the added "how should a page be written → STYLE.md" routing row and the `CONTEXT.md`→`domain.md` parenthetical; **fixed a wrong asset path** I'd put in the spec (`../../assets/...` → the real `../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md`) in both `INDEX.md` and `STYLE.md`; wired the arch-map's per-system rows to the real game tickets (04–08) instead of placeholders; **adopted `godot-4.7-api.md` as the canonical filename** (pinned in ticket 02).

**✅ `STYLE.md` approved by the user** — the style bar is sealed; ticket 02 pattern-matches it as-is.

Frontier after this: **02, 03, 04** are now unblocked (each was blocked only by 01).

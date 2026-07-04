Type: task
Status: open
Owner: agent

# Pathfinding deep-dive (first real system page)

## Question

The first real system deep-dive — written when the game's pathfinding (ticket 04 in the game effort) lands. Establishes the pattern every later system deep-dive follows.

## Checklist

- [ ] Follow `STYLE.md` exactly; match the depth of the canonical example (ticket 02).
- [ ] Walk the real pathfinding code (`AStarGrid2D` wiring, `set_point_solid`, `get_id_path`, the no-path `[]` wall-off signal, 4-dir mode) with real `file:line` refs and snippets from the implemented code.
- [ ] "Why it's this way" → link the engine-builtins `AGENTS.md` rule and the game's core decisions (maze-building + allow-wall-off).
- [ ] `Status: built` once the game ticket lands.
- [ ] Add to `INDEX.md` routing.

## Notes

- **Couples to the game.** Cannot be written until `.scratch/protect-the-middle/issues/04` is resolved (real pathfinding code exists). This is correct coupling, not a blocker to remove.
- This ticket is the template for all future system deep-dives (towers, enemies, projectiles, loop) — each spawns as its game system lands, per the sibling rule in ticket 03.

## Blocked by

02, .scratch/protect-the-middle/issues/04 (game: pathfinding core)

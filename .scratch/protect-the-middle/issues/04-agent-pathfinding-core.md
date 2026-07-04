Type: task
Status: open
Owner: agent

# Implement the AStarGrid2D pathfinding core

## Question

Build the pathfinding substrate all movement depends on, using Godot's built-in `AStarGrid2D` (API verified in ticket 01; grid contract from ticket 03).

## Checklist

- [ ] Instantiate `AStarGrid2D` sized to the authored tilemap (use the contract from ticket 03).
- [ ] Initialize solid cells from the tilemap's blocked cells.
- [ ] Expose a function: given a start cell and the center cell, return the path (list of cells) — or signal "no path" (empty result).
- [ ] Expose `set_tower(cell, solid)` / `remove_tower(cell)` so tower placement (ticket 05) updates the grid at runtime and live enemies can reroute.
- [ ] Convert between world coords and grid cells (helper), using the tilemap contract.
- [ ] Keep the grid in sync: a destroyed tower (ticket 05/06) frees its cell.

## Notes

- Wall-off is **allowed** (ticket 00, decision 4) — do NOT add a build-validity gate. A "no path" result is expected and is the signal for the enemy attack behavior in ticket 06.
- **No-path signal (verified, ticket 01):** `get_id_path` returns an **empty `PackedVector2Array`** — detect with `.is_empty()`. Keep `allow_partial_path = false`.
- **4-directional movement:** set `diagonal_mode = AStarGrid2D.DIAGONAL_MODE_NEVER`. (8-dir lets enemies cut diagonals and undermines maze-building; confirm during playtest, ticket 09.)
- Unit-test first: place/remove solids and assert path results before wiring movement.
- Full API + snippets: see [`assets/godot-4.7-api-reference.md`](../assets/godot-4.7-api-reference.md) §1.

## Blocked by

01, 03

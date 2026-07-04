Type: task
Status: open
Owner: manual

# Author the arena tilemap

## Question

Hand-author the arena tilemap in the Godot editor. This is the sequential prerequisite for all systems code, which reads the tilemap to build the pathfinding grid.

## Checklist

- [ ] Decide grid dimensions (e.g. 20×20) and **cell size** (e.g. 32×32 or 64×64). Record both — every systems ticket depends on them.
- [ ] Decide which cells are **walkable** vs **blocked** (border / decor). Edge cells are where enemies spawn; the center cell is the objective.
- [ ] Mark a clear **center cell** (the thing being protected).
- [ ] Author the tilemap visually (placeholder tiles / colored fills are fine).
- [ ] Record the **contract** systems will consume, in the answer: cell size, grid origin (world position of cell `(0,0)`), and how a "blocked" cell is identified from code (tile source/coords or a collision layer). Tickets 04+ read this.

## Notes

- Manual by design — tilemap authoring is faster in the editor than via text.
- Do not add towers or enemies here; systems handle those.
- This ticket blocks the entire agent systems lane, so it's on the critical path.

## Blocked by

02

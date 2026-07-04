Type: research
Status: resolved
Owner: agent

# Verify the Godot 4.7 API surface for this prototype

## Question

Before any systems code is written, confirm the exact Godot 4.7 API for the facilities this prototype depends on, so agent sessions code against verified APIs (not memory). Cover at minimum:

- `AStarGrid2D` — creation, `set_cell_solid` / `is_point_solid`, `get_id_path`, coordinate systems (cell vs world), updating solids at runtime, performance on small grids.
- `TileMapLayer` — reading which cells are filled/blocked from code, cell size, origin, and how its coordinate space maps to `AStarGrid2D`.
- Spawning / scene instancing — `PackedScene`, `instantiate`, adding enemies to the tree at runtime.
- Tower range detection — `Area2D` + collision shapes for "nearest enemy in circular range," or a manual distance check; tradeoffs.
- Projectile + collision — `CharacterBody2D` / `RigidBody2D` / `Area2D` options for a traveling bullet that damages on contact.
- Enemy movement — moving along an `AStarGrid2D` path waypoint-by-waypoint each frame.
- Project structure — recommended node layout for the arena; where the grid and the shared tunables live.

Deliverable: a markdown summary (linked as an asset from this ticket) with code snippets and the chosen node types, so tickets 04–08 implement directly. Flag any place the engine genuinely lacks a built-in and hand-rolling is justified.

## Blocked by

_(none — pure research; no project files required)_

## Answer

Research complete. Godot 4.7 ships **built-ins for the entire stack** — no hand-rolling needed anywhere. Full verified reference (GDScript snippets + gotchas): [`assets/godot-4.7-api-reference.md`](../assets/godot-4.7-api-reference.md).

**Chosen architecture (one paragraph):** a single `AStarGrid2D` on a `Pathfinder` autoload singleton; `TileMapLayer` for terrain/walls; enemies are `CharacterBody2D` moving along `get_id_path` waypoints; towers are `Node2D` + a child `Area2D` (`CircleShape2D`) for range; projectiles are `Area2D` scenes; game state (grid solidity, center HP, spawn rate) on autoload singletons, tunables centralised there.

**Critical finding — the wall-off signal:** `AStarGrid2D.get_id_path(from, to)` returns an **empty `PackedVector2Array`** (not an error) when no path exists — whether `from`/`to` is solid or all routes are blocked. Robust check: `.is_empty()`. This is exactly what the wall-off-allowed design (core decision 4) needs: after `set_point_solid()`, an empty query tells enemies to switch to "attack the blocking tower" (ticket 06). Keep `allow_partial_path = false` so `[]` stays authoritative.

**8 sub-decisions surfaced; 6 already answered** by core decisions or `AGENTS.md` (targeting = nearest; `TileMapLayer` not legacy `TileMap`; `AStarGrid2D` not hand-rolled; etc.). The 2 that land on build tickets: **4-directional movement** (`DIAGONAL_MODE_NEVER` — 8-dir undermines maze-building) → ticket 04; **physics-layer allocation** (terrain / enemies / projectiles / tower-range) → tickets 05–07.

Note: the prototype uses a **subset** of this reference — no waves, no gold, 1 tower, 1 enemy (core decision 1). The wave/economy/variety APIs in the asset are documented for later.

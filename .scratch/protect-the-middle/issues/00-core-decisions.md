Type: grilling
Status: resolved
Owner: orchestrator

# Core loop & architecture decisions for the prototype

## Question

Surface and resolve the foundational design decisions for the protect-the-middle prototype before any build tickets are charted.

## Answer

Resolved via a `/grilling` session. Decisions:

1. **Scope = thinnest feel-test slice.** One arena, a center with HP, one tower type, one enemy type. Enemies spawn at edges, walk to center; towers auto-fire; lose when center HP hits 0. **No** waves, gold, upgrades, menu, or win condition. Endless rising spawn is the pressure source. Goal: judge whether defending feels good before building any metagame.

2. **Identity = maze-building.** Towers block movement; enemies re-path around them; placement *is* the strategy. (Chosen over fixed-lane.)

3. **Pathfinding = Godot `AStarGrid2D` over the tile grid.** Built-in grid pathfinder; tower cells marked solid via `set_cell_solid`; `get_id_path` serves spawns and reroutes. No hand-written A\*. (A hand-written A\* was initially proposed; corrected after the user flagged the built-in — recorded as repo rule in `AGENTS.md` → "Engineering conduct".)

4. **Wall-off = allowed.** A placement may fully seal the center; the escape valve is **enemies attack and destroy towers**. Consequence: towers are destructible (have HP); enemy AI must target a blocking tower when no path to center exists. No build-validity gate.

5. **Combat + spawn baseline.** 1 tower, 1 enemy. Spawn from random edge tiles at a rising rate; no wave director. Tower auto-targets **nearest enemy in circular range**, fires a **visible projectile** (not hitscan). Enemy paths to center; when blocked, attacks the adjacent tower; on reaching center, damages center. Both have HP. **Lose** at center HP 0. **No win** — endurance. All stats are single tunable constants in one place.

6. **Manual/agent boundary + sequencing.** Manual: project setup, tilemap, art, playtest, feel. Agent: systems, scenes, glue, tunables. **Sequential** — tilemap authored before systems (no stub-grid parallel). v1 art = colored-shape placeholders.

These decisions are foundational; downstream build tickets assume them. Reopen via `/grilling` if a playtest invalidates any.

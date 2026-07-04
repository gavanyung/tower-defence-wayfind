# Godot 4.7 API Reference — Maze-Building Tower-Defence Prototype

> Target engine: **Godot 4.7** (GDScript 2.0, typed).
> Sources: docs.godotengine.org/en/4.7 official class references.
> Produced by ticket `01-research-godot-api`. Note: the **prototype** uses a subset of this — no waves (endless rising spawn), no gold, 1 tower type, 1 enemy type. The wave/economy/variety APIs below are documented for completeness; pull them only when those fog items graduate.

---

## Architecture Summary

The game uses a **tile-grid world** where every logical cell is tracked by a single `AStarGrid2D` instance held on an autoloaded `Pathfinder` singleton. Visuals and physics collision for walls live on `TileMapLayer` nodes (one for terrain, one for tower placement overlays). Enemies are `CharacterBody2D` nodes that move along waypoints derived from `AStarGrid2D.get_id_path()`. Towers are `Node2D` scenes with a child `Area2D` for range detection. Projectiles are lightweight `Area2D` scenes instanced by towers and freed on hit. **All mutable game state** (grid solidity, active enemies, center HP, spawn counters) lives on autoload singletons — not inside scene scripts — so that any node can query it without cross-referencing the tree.

---

## 1. AStarGrid2D — Pathfinding Grid

### Recommended Approach

Create **one** `AStarGrid2D` covering the entire play-field at game start. Mark occupied cells solid with `set_point_solid()`. Call `get_id_path()` to obtain the route as an array of `Vector2i` grid coordinates. The grid does **not** need `update()` after every `set_point_solid()` call — only after changing `region`, `cell_size`, or `offset`.

### Minimal GDScript Snippet

```gdscript
# pathfinder.gd  —  Autoload singleton
extends Node

var grid := AStarGrid2D.new()
var entry_cell: Vector2i
var exit_cell: Vector2i

func _ready() -> void:
    grid.region = Rect2i(Vector2i.ZERO, Vector2i(32, 18))  # 32×18 map
    grid.cell_size = Vector2(32, 32)                         # 32 px tiles
    grid.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_NEVER     # 4-directional
    grid.update()

## Returns an empty PackedVector2Array when no path exists.
func find_path(from: Vector2i, to: Vector2i) -> PackedVector2Array:
    return grid.get_id_path(from, to)

## Call when placing/removing a tower.
func set_solid(cell: Vector2i, solid: bool) -> void:
    grid.set_point_solid(cell, solid)

## Robust "no path?" check — see detailed note below.
func is_path_blocked(from: Vector2i, to: Vector2i) -> bool:
    return grid.get_id_path(from, to).is_empty()
```

### How `get_id_path` Signals "No Path Exists" — Critical Detail

`AStarGrid2D.get_id_path(from, to)` returns a **`PackedVector2Array`**. The contract:

| Condition | Return value |
|---|---|
| Valid path found | Non-empty `PackedVector2Array` (≥ 1 element, first == `from`) |
| `from` cell is **solid** | **Empty** `PackedVector2Array` (even if `from == to`) |
| `from` valid, `to` unreachable (all routes blocked by solids) | **Empty** `PackedVector2Array` |
| `from` valid, `to` **itself** is solid | **Empty** `PackedVector2Array` |
| `allow_partial_path = true` and `to` is unreachable | Non-empty array ending at **closest reachable** cell |

> **Godot 4.6+ note** (applies to 4.7): `get_id_path` / `get_point_path` now return an empty path when the `from_id` is a disabled or solid point. Previously this could return `[from]`; now it is always `[]`.

**Robust detection pattern** (enemies decide "attack the blocking tower" vs. "follow the path"):

```gdscript
## After a tower is placed, check if the enemy's current path is now blocked.
func on_tower_placed(tower_cell: Vector2i) -> void:
    set_solid(tower_cell, true)
    if is_path_blocked(entry_cell, exit_cell):
        # Center fully walled off — tell enemies to retarget the blocking tower.
        _retarget_enemies_to_tower(tower_cell)
```

**Per-enemy replan** (inside the enemy script):

```gdscript
var path: PackedVector2Array
var path_index: int = 0

func replan() -> void:
    var current_cell := Pathfinder.grid.local_to_map(global_position)
    path = Pathfinder.find_path(current_cell, Pathfinder.exit_cell)
    if path.is_empty():
        state = State.ATTACKING_TOWER   # no route → attack the obstacle
        return
    path_index = 0
```

### Gotchas

1. **`get_id_path` returns `PackedVector2Array`, not `Array[Vector2i]`.** Elements are `Vector2` values that are integer-aligned; use `Vector2i(v)` when you need an integer key.
2. **`update()` is required** after changing `region`/`cell_size`/`offset`/`default_compute_heuristic`. Not required after `set_point_solid()`.
3. **`set_point_solid` is immediate** — the next `get_id_path` call already respects it.
4. **`allow_partial_path`** (default `false`) — if `true`, an unreachable target returns a path to the closest reachable cell, which can mask the wall-off signal. Keep it `false`.
5. **Out-of-bounds queries** error and return `[]`. Always bounds-check: `if not grid.is_in_bounds(cell.x, cell.y): return`.
6. **Performance**: `get_id_path` runs A* synchronously; negligible (< 0.1 ms) on a ~32×18 grid. If the grid grows large, batch replans across frames.

### Hand-Roll Only If

You need hierarchical pathfinding for a very large map (> 200×200). For a small grid, `AStarGrid2D` is strictly superior to any hand-rolled A*.

---

## 2. TileMapLayer — Map Visuals & Physics

### Recommended Approach

Use `TileMapLayer` nodes (Godot 4.3+, standard in 4.7 — the legacy combined `TileMap` node is deprecated). Each layer is a **separate Node2D** sharing a single `TileSet` resource.

### Minimal GDScript Snippet

```gdscript
@onready var terrain: TileMapLayer = $TerrainLayer

func place_tower(cell: Vector2i, tower_scene: PackedScene) -> void:
    Pathfinder.set_solid(cell, true)                       # mark blocked
    terrain.set_cell(cell, WALL_SOURCE_ID, WALL_ATLAS_COORDS)  # wall tile
    var tower: Node2D = tower_scene.instantiate()
    tower.position = terrain.map_to_local(cell)            # center of cell
    add_child(tower)
```

### Gotchas

1. **`TileMapLayer` is a Node2D, not a Resource.** Each layer is its own node. Prefer `TileMapLayer.set_cell(coords, ...)` over the legacy `TileMap.set_cell(layer, ...)`.
2. **`map_to_local` returns the CENTER of the cell** by default — offset sprites whose origin is top-left.
3. **Physics layers live in the TileSet**, not on `set_cell`. You must paint collision polygons in the TileSet editor.
4. **The contract to expose to the pathfinder**: cell size, the world position of cell `(0,0)` (grid origin), and how a "blocked" cell is identified (a specific tile source/atlas coords, or a collision layer). Record this in ticket 03's answer.

### Hand-Roll Only If

Procedural map generation at runtime (build the `TileSet` via `TileSet.add_source()` / `TileSetAtlasSource.create_tile()`). For a pre-authored tile set, use the editor.

---

## 3. Spawning & Instancing

Preload `PackedScene` resources; `.instantiate()` and `add_child()` into a dedicated `Enemies` container. For the prototype's endless rising spawn, drive it with a `Timer` whose `wait_time` decreases over time rather than a wave director.

```gdscript
@export var enemy_scene: PackedScene
@onready var enemies_container: Node2D = $Enemies
@onready var spawn_timer: Timer = $SpawnTimer

func _on_spawn_timer_timeout() -> void:
    var enemy: CharacterBody2D = enemy_scene.instantiate()
    enemy.position = terrain.map_to_local(Pathfinder.entry_cell)
    enemies_container.add_child(enemy)
```

### Gotchas

1. **Always add to a container node** so `enemies_container.get_children()` works for targeting.
2. **`instantiate()` is synchronous** — spread spawns with a timer to avoid frame spikes.
3. **Don't query the pathfinder in enemy `_ready()`** before the NavigationServer/physics has synced; set the path from the spawner after `add_child()`, or `await get_tree().physics_frame`.

### Hand-Roll Only If

An object pool for hundreds of simultaneous enemies (reuse instead of `instantiate()`/`queue_free()`).

---

## 4. Tower Range Detection ("nearest enemy in circular range")

Each tower has an `Area2D` child with a `CircleShape2D` (radius = range in pixels), `collision_mask` = enemy layer. Use `get_overlapping_bodies()` each physics step to find targets, or `body_entered`/`body_exited` signals for event-driven tracking.

```gdscript
func _get_closest_enemy() -> CharacterBody2D:
    var closest: CharacterBody2D = null
    var min_dist := INF
    for body in range_area.get_overlapping_bodies():
        var d: float = global_position.distance_to(body.global_position)
        if d < min_dist:
            min_dist = d
            closest = body
    return closest
```

### Gotchas

1. **`get_overlapping_bodies()` updates once per physics step** — call it in `_physics_process()`, not `_process()`.
2. **`is_instance_valid(target)`** before accessing — enemies can be `queue_free()`'d between shots.
3. Put enemies on a dedicated physics layer so `body_entered` fires only for them.

### Hand-Roll Only If

Custom range shapes (cone, line-of-sight with occlusion) — use `PhysicsShapeQueryParameters2D` + `SpaceState.intersect_shape()`.

---

## 5. Projectile & Collision

Projectiles are `Area2D` scenes. Instance at the tower, move in `_physics_process`, detect hit via `body_entered`, apply damage, `queue_free()`.

```gdscript
# projectile.gd
extends Area2D
@export var speed: float = 400.0
@export var damage: int = 10
var velocity: Vector2 = Vector2.ZERO

func start(from: Vector2, target_pos: Vector2) -> void:
    global_position = from
    var dir := (target_pos - from).normalized()
    velocity = dir * speed
    rotation = dir.angle()

func _physics_process(delta: float) -> void:
    position += velocity * delta

func _on_body_entered(body: Node2D) -> void:
    if body.has_method("take_damage"):
        body.take_damage(damage)
    queue_free()
```

### Gotchas

1. **Use `Area2D`, not `CharacterBody2D`** for projectiles — lighter, detects overlaps without joining the physics solver.
2. **`body_entered` (not `area_entered`)** since enemies are `CharacterBody2D`.
3. **Projectile `collision_layer = 0`, `collision_mask` = enemy layer** to prevent projectile-to-projectile detection.
4. **Target died mid-flight**: validate `is_instance_valid(target)` (homing), or just let `body_entered` fire on whatever it actually hits.

### Hand-Roll Only If

Instant-hit raycast towers — use `PhysicsDirectSpaceState2D.intersect_ray()` instead of instancing a scene. (Prototype uses traveling projectiles by decision.)

---

## 6. Enemy Movement Along the Path

Enemies extend `CharacterBody2D`. In `_physics_process`, move toward `path[path_index]` in world coords; advance the index when within `arrival_threshold`. Replan when the grid changes.

```gdscript
# enemy.gd
extends CharacterBody2D
@export var move_speed: float = 120.0
@export var arrival_threshold: float = 4.0

var path: PackedVector2Array = PackedVector2Array()
var path_index: int = 0
enum State { MOVING, ATTACKING_TOWER, DEAD }
var state: State = State.MOVING

func _physics_process(_delta: float) -> void:
    match state:
        State.MOVING: _move_along_path()
        State.ATTACKING_TOWER: _attack_blocking_tower()

func _plan_path() -> void:
    var cell := Pathfinder.grid.local_to_map(global_position)
    path = Pathfinder.find_path(cell, Pathfinder.exit_cell)
    path_index = 0
    if path.is_empty():
        state = State.ATTACKING_TOWER   # wall-off signal

func _move_along_path() -> void:
    if path.is_empty() or path_index >= path.size():
        _reached_center(); return
    var target_pos: Vector2 = path[path_index] * Pathfinder.grid.cell_size \
                              + Pathfinder.grid.cell_size * 0.5
    velocity = global_position.direction_to(target_pos) * move_speed
    move_and_slide()
    if global_position.distance_to(target_pos) < arrival_threshold:
        path_index += 1
```

### Gotchas

1. **`move_and_slide()` handles wall-tile collision** via the TileMapLayer's physics bodies — no raycasts needed for wall avoidance.
2. **`path` holds grid coords, not world positions** — multiply by `cell_size` + half-cell. (Or use `get_point_path()` for world positions directly.)
3. **Use `distance_to() < threshold`**, not equality, to detect arrival.
4. **Replan cost**: cheap per enemy on a small grid, but stagger replans across frames if 50+ enemies.

### Hand-Roll Only If

Flow-field pathfinding for hundreds of enemies sharing one destination — a single BFS flood-fill from the exit gives every cell a direction (O(n) total).

---

## 7. Project & Scene Structure

```
res://
├── project.godot
├── scenes/
│   ├── main.tscn              # Game world root
│   ├── enemy.tscn             # CharacterBody2D + Sprite + CollisionShape
│   ├── tower.tscn             # Node2D + RangeArea(Area2D) + FireTimer
│   └── projectile.tscn        # Area2D + CollisionShape
├── scripts/
│   ├── autoload/
│   │   ├── pathfinder.gd      # AStarGrid2D singleton
│   │   └── game_manager.gd    # center HP, spawn rate, lose state
│   ├── enemy.gd
│   ├── tower.gd
│   ├── projectile.gd
│   └── spawner.gd
├── resources/tilesets/main_tileset.tres
└── (tunables live on the GameManager autoload, or a dedicated Tunables const script)
```

### Autoloads (project.godot)

```ini
[autoload]
Pathfinder="*res://scripts/autoload/pathfinder.gd"
GameManager="*res://scripts/autoload/game_manager.gd"
```

### Gotchas

1. **Autoload order matters** — `Pathfinder` before `GameManager` if the latter's `_ready()` queries the grid.
2. **Don't query the scene tree in an autoload's `_ready()`** that depends on the main scene — autoloads load first. Use `call_deferred()` or `await get_tree().process_frame`.
3. **Keep scenes self-contained** (all children in the `.tscn`) — don't add required children in code.

### Hand-Roll Only If

Modular, hot-swappable game modes with fundamentally different node trees. Otherwise one `main.tscn` + autoloads/state machines.

---

## Open Decisions Surfaced (for the team)

1. **Diagonal movement**: snippet uses `DIAGONAL_MODE_NEVER` (4-dir). 8-dir lets enemies cut diagonals, which **undermines maze-building** — recommend keeping 4-dir. → recorded in ticket 04.
2. **`get_id_path` vs `get_point_path`**: grid coords vs world positions. Either returns `[]` for blocked paths. → impl detail in tickets 04/06.
3. **`allow_partial_path`**: keep `false` so `[]` is the authoritative wall-off signal. → recorded in ticket 04.
4. **Enemy replan timing**: instant (simple, possible spike) vs staggered. Decide when peak enemy count is known. → impl detail in ticket 06.
5. **Tower targeting**: core decision 5 already fixed this — **nearest enemy in range** (closest-to-tower). No action.
6. **Physics layers** (proposed): L1 terrain/walls · L2 enemies · L3 projectiles (layer 0, mask L2) · L4 tower range (layer 0, mask L2). → impl contract for tickets 05/06/07.
7. **`TileMapLayer` vs legacy `TileMap`**: `TileMapLayer` (4.7) — already decided. No action.
8. **`AStarGrid2D` vs hand-rolled A\***: built-in, per `AGENTS.md` — already decided. No action.

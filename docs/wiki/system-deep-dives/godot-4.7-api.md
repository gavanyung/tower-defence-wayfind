# Godot 4.7 API — Maze-Building Tower-Defence Prototype

> Canonical example — match this page's depth and style.
>
> Target engine: **Godot 4.7** (GDScript 2.0, typed). Sources: docs.godotengine.org/en/4.7 official class references. Origin: promoted from [`../../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md`](../../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md) (research output of game ticket `01-research-godot-api`).

## What this does

This page is the verified, engine-level API surface the prototype builds on — not game code (that lands system by system), but the Godot 4.7 classes and contracts the game systems *assume*. The problem it solves: every later deep-dive (pathfinding, spawning, towers, projectiles, enemy movement) will reference `AStarGrid2D`, `TileMapLayer`, `Area2D` range detection, and the instancing/lifecycle patterns below, and needs one stable place that pins the exact return contracts and gotchas — most critically the fact that `get_id_path` returns `[]` as the authoritative "the player has walled off the center" signal. Read it once to calibrate; deep-dives link back here rather than re-explaining engine behavior.

Note the prototype itself uses a *subset* of this surface — no waves (endless rising spawn), no gold, 1 tower type, 1 enemy type. The wave/economy/variety APIs are documented for completeness; pull them only when those fog items graduate.

## The data

The world model is a **tile-grid**: every logical cell is tracked by a single `AStarGrid2D` instance held on an autoloaded `Pathfinder` singleton. Visuals and physics collision for walls live on `TileMapLayer` nodes (one for terrain, one for tower-placement overlays). Enemies are `CharacterBody2D` nodes that move along waypoints derived from `AStarGrid2D.get_id_path()`. Towers are `Node2D` scenes with a child `Area2D` for range detection. Projectiles are lightweight `Area2D` scenes instanced by towers and freed on hit.

The load-bearing design choice: **all mutable game state** (grid solidity, active enemies, center HP, spawn counters) lives on autoload singletons — not inside scene scripts — so that any node can query it without cross-referencing the scene tree. The pathfinder's grid is the single source of truth for "which cell is blocked," and the `get_id_path` return value is the single channel for "is the center reachable."

State held, and where:

- **`Pathfinder.grid` (`AStarGrid2D`, autoload singleton)** — cell solidity, region, cell size, diagonal mode. Input: `set_point_solid(cell, bool)`. Output: `PackedVector2Array` from `get_id_path(from, to)`.
- **`TileMapLayer` nodes** — visual + physics representation of cells. Input: `set_cell(...)`. Output: world positions via `map_to_local`.
- **Enemy nodes (`CharacterBody2D`)** — hold their own `path: PackedVector2Array` and `path_index`, replanned when the grid changes.
- **Tower nodes (`Node2D` + child `Area2D`)** — read overlapping bodies each physics step; instance projectile scenes.
- **Projectile nodes (`Area2D`)** — fly, detect `body_entered`, apply damage, `queue_free()`.

The seven subsystems below trace the full path a single game tick takes: the grid decides reachability, tiles render it, the spawner instanced enemies onto it, towers scan for targets in it, projectiles travel through it, and enemies move along it.

## Walkthrough of the code

### 1. AStarGrid2D — the pathfinding grid

The recommended approach: create **one** `AStarGrid2D` covering the entire play-field at game start, mark occupied cells solid with `set_point_solid()`, and call `get_id_path()` to obtain the route as an array of `Vector2i` grid coordinates. The grid does **not** need `update()` after every `set_point_solid()` call — only after changing `region`, `cell_size`, or `offset`.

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

#### How `get_id_path` signals "no path exists" — critical detail

`AStarGrid2D.get_id_path(from, to)` returns a **`PackedVector2Array`**. The contract:

| Condition | Return value |
|---|---|
| Valid path found | Non-empty `PackedVector2Array` (≥ 1 element, first == `from`) |
| `from` cell is **solid** | **Empty** `PackedVector2Array` (even if `from == to`) |
| `from` valid, `to` unreachable (all routes blocked by solids) | **Empty** `PackedVector2Array` |
| `from` valid, `to` **itself** is solid | **Empty** `PackedVector2Array` |
| `allow_partial_path = true` and `to` is unreachable | Non-empty array ending at **closest reachable** cell |

> **Godot 4.6+ note** (applies to 4.7): `get_id_path` / `get_point_path` now return an empty path when the `from_id` is a disabled or solid point. Previously this could return `[from]`; now it is always `[]`.

This is the contract that makes wall-off detection cheap and authoritative. The robust detection pattern — where enemies decide "attack the blocking tower" vs. "follow the path" — falls straight out of it:

```gdscript
## After a tower is placed, check if the enemy's current path is now blocked.
func on_tower_placed(tower_cell: Vector2i) -> void:
    set_solid(tower_cell, true)
    if is_path_blocked(entry_cell, exit_cell):
        # Center fully walled off — tell enemies to retarget the blocking tower.
        _retarget_enemies_to_tower(tower_cell)
```

And per-enemy replan, inside the enemy script, reads the same `[]` as a state change:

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

The gotchas that will bite if you skim the contract: `get_id_path` returns `PackedVector2Array`, not `Array[Vector2i]` — elements are integer-aligned `Vector2` values, so use `Vector2i(v)` when you need an integer key. `update()` is required after changing `region`/`cell_size`/`offset`/`default_compute_heuristic`, but *not* after `set_point_solid()` (which is immediate — the next `get_id_path` already respects it). Keep `allow_partial_path` at its default `false`, because if `true` an unreachable target returns a path to the closest reachable cell, which **masks the wall-off signal** the whole game depends on. Always bounds-check before querying: `if not grid.is_in_bounds(cell.x, cell.y): return` — out-of-bounds calls error and return `[]`. Performance is a non-issue at this scale: `get_id_path` runs A\* synchronously and takes < 0.1 ms on a ~32×18 grid; batch replans across frames only if the grid grows large.

You'd hand-roll A\* only for hierarchical pathfinding on a map > 200×200. For a small grid, `AStarGrid2D` is strictly superior to any hand-rolled equivalent.

### 2. TileMapLayer — map visuals & physics

Use `TileMapLayer` nodes (Godot 4.3+, standard in 4.7 — the legacy combined `TileMap` node is deprecated). Each layer is a **separate Node2D** sharing a single `TileSet` resource. Placing a tower touches three systems in one call sequence: the pathfinder marks the cell solid, the tile layer paints the wall, and the tower scene is instanced into the tree.

```gdscript
@onready var terrain: TileMapLayer = $TerrainLayer

func place_tower(cell: Vector2i, tower_scene: PackedScene) -> void:
    Pathfinder.set_solid(cell, true)                       # mark blocked
    terrain.set_cell(cell, WALL_SOURCE_ID, WALL_ATLAS_COORDS)  # wall tile
    var tower: Node2D = tower_scene.instantiate()
    tower.position = terrain.map_to_local(cell)            # center of cell
    add_child(tower)
```

The subtleties: `TileMapLayer` is a Node2D, not a Resource — each layer is its own node, and you should prefer `TileMapLayer.set_cell(coords, ...)` over the legacy `TileMap.set_cell(layer, ...)`. `map_to_local` returns the **center** of the cell by default, so offset sprites whose origin is top-left. Physics layers live in the `TileSet`, not on `set_cell` — you paint collision polygons in the TileSet editor. The contract the tile layer must expose to the pathfinder is: cell size, the world position of cell `(0,0)` (grid origin), and how a "blocked" cell is identified (a specific tile source/atlas coords, or a collision layer).

You'd hand-roll the TileSet only for procedural map generation at runtime (building it via `TileSet.add_source()` / `TileSetAtlasSource.create_tile()`). For a pre-authored tile set, use the editor.

### 3. Spawning & instancing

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

Always add to a container node so `enemies_container.get_children()` works for targeting. `instantiate()` is synchronous, so spread spawns with a timer to avoid frame spikes. Don't query the pathfinder in an enemy's `_ready()` before the NavigationServer/physics has synced — set the path from the spawner after `add_child()`, or `await get_tree().physics_frame`. An object pool (reusing instances instead of `instantiate()`/`queue_free()`) is worth it only for hundreds of simultaneous enemies.

### 4. Tower range detection — nearest enemy in circular range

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

`get_overlapping_bodies()` updates once per physics step, so call it in `_physics_process()`, not `_process()`. Always check `is_instance_valid(target)` before accessing — enemies can be `queue_free()`'d between shots. Put enemies on a dedicated physics layer so `body_entered` fires only for them. Custom range shapes (cone, line-of-sight with occlusion) are the one case to drop down to `PhysicsShapeQueryParameters2D` + `SpaceState.intersect_shape()`.

### 5. Projectiles & collision

Projectiles are `Area2D` scenes: instance at the tower, move in `_physics_process`, detect hit via `body_entered`, apply damage, `queue_free()`.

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

Use `Area2D`, not `CharacterBody2D`, for projectiles — it's lighter and detects overlaps without joining the physics solver. Use `body_entered` (not `area_entered`) since enemies are `CharacterBody2D`. Set the projectile's `collision_layer = 0`, `collision_mask` = enemy layer to prevent projectile-to-projectile detection. For a target that dies mid-flight, either validate `is_instance_valid(target)` (if homing) or just let `body_entered` fire on whatever it actually hits. Instant-hit raycast towers would use `PhysicsDirectSpaceState2D.intersect_ray()` instead of instancing a scene — the prototype uses traveling projectiles by decision.

### 6. Enemy movement along the path

Enemies extend `CharacterBody2D`. In `_physics_process`, move toward `path[path_index]` in world coords; advance the index when within `arrival_threshold`. Replan when the grid changes — and crucially, an empty path flips the enemy into `ATTACKING_TOWER`.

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

`move_and_slide()` handles wall-tile collision via the TileMapLayer's physics bodies — no raycasts needed for wall avoidance. Note `path` holds grid coords, not world positions — multiply by `cell_size` + half-cell (or use `get_point_path()` for world positions directly). Detect arrival with `distance_to() < threshold`, never equality. Per-enemy replan cost is cheap on a small grid, but stagger replans across frames if there are 50+ enemies. Flow-field pathfinding (a single BFS flood-fill from the exit giving every cell a direction, O(n) total) is the right answer for hundreds of enemies sharing one destination.

### 7. Project & scene structure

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

Autoloads, declared in `project.godot`:

```ini
[autoload]
Pathfinder="*res://scripts/autoload/pathfinder.gd"
GameManager="*res://scripts/autoload/game_manager.gd"
```

Autoload order matters — `Pathfinder` before `GameManager` if the latter's `_ready()` queries the grid. Don't query the scene tree in an autoload's `_ready()` that depends on the main scene, since autoloads load first; use `call_deferred()` or `await get_tree().process_frame`. Keep scenes self-contained (all children in the `.tscn`) — don't add required children in code. You'd hand-roll a modular, hot-swappable scene structure only for game modes with fundamentally different node trees; otherwise one `main.tscn` + autoloads/state machines is the right shape.

## Why it's this way

Two design rules load-bear this whole page, and both are deliberate.

**Engine built-ins over hand-rolled code.** The pathfinder uses Godot's `AStarGrid2D` rather than a custom A\* — and the tiles use `TileMapLayer` rather than a hand-rolled grid renderer — because the engine already solves these problems and a hand-roll would only re-derive a worse version. This is the standing conduct rule in [`../../../AGENTS.md`](../../../AGENTS.md) (*"Prefer engine/platform built-ins over hand-rolled code"*), and it's the reason every "hand-roll only if" note in this page sets a high bar (hierarchical pathfinding for > 200×200 maps, procedural TileSet generation, flow-field for hundreds of enemies, modular game modes). The rule isn't "never hand-roll" — it's "hand-roll only at the margin where the built-in genuinely can't reach."

**One authoritative channel for wall-off.** The decision to treat `get_id_path` returning `[]` as *the* wall-off signal — rather than, say, a separate flood-fill check or a boolean flag on `GameManager` — collapses two systems (pathfinding and win/lose detection) onto one source of truth. The player has walled off the center if and only if the pathfinder says there's no path. That's why `allow_partial_path` must stay `false`: it's the single knob that would desynchronize the two. See the forward link below for the pathfinding deep-dive that will expand on this.

## Gotchas

The per-system traps are inline in the walkthrough above (each has its own "gotchas" list). The ones that span systems and deserve to be re-stated here — and will be mirrored in [`../gotchas.md`](../gotchas.md) as the project-wide list grows:

- **`[]` is the wall-off signal, and `allow_partial_path = true` silently breaks it.** This is the easiest way to ship a maze-builder where the player can't actually lose.
- **`get_id_path` returns `PackedVector2Array`, not `Array[Vector2i]`.** Integer-aligned `Vector2`s; cast with `Vector2i(v)` when you need keys.
- **`update()` after `region`/`cell_size`/`offset`, not after `set_point_solid`.** Misordering here produces either stale paths or wasted work each frame.
- **Bounds-check before `get_id_path`.** Out-of-bounds calls error *and* return `[]`, so an unchecked call looks identical to a genuine wall-off.
- **Autoload order: `Pathfinder` before `GameManager`.** And never query the scene tree from an autoload's `_ready()`.
- **`get_overlapping_bodies()` in `_physics_process`, not `_process`.** And `is_instance_valid(target)` before touching it — enemies can die between shots.
- **Projectiles: `Area2D` (not `CharacterBody2D`), `body_entered` (not `area_entered`), `collision_layer = 0`.**

## Status

**Built** — this is reference content documenting Godot 4.7's stable engine API, verified against docs.godotengine.org/en/4.7 and promoted from the research output of game ticket [`01-research-godot-api`](../../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md). It is *not* a game system and does not couple to a game ticket; it describes the engine surface the game systems will build on.

The first game system to consume this surface — pathfinding core (`AStarGrid2D` + the `[]` wall-off contract in a live scene) — will land at [`pathfinding-core.md`](pathfinding-core.md) (planned, game ticket 05). Until then, this page is the depth and style target every later deep-dive pattern-matches.

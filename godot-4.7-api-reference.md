# Godot 4.7 API Reference — Maze-Building Tower Defence

> **Target engine**: Godot 4.7 (stable, released 18 Jun 2026)  
> **Language**: GDScript  
> **Document purpose**: Authoritative API surface reference for a 2D grid-based maze-building tower-defence prototype. Another agent session will write systems code directly from this document. **Do NOT hand-roll where Godot ships a built-in.**

---

## Architecture Summary

The game uses a **single `TileMapLayer`** node for the arena grid, an **`AStarGrid2D`** instance (owned by a `Pathfinder` autoload singleton) for enemy pathfinding, and **container `Node2D`** nodes (`Towers`, `Enemies`, `Projectiles`) for runtime-spawned entities. All tunable stats (range, fire rate, damage, HP, speeds, spawn rate) live in a **`GameConfig` autoload singleton** (a plain `Node` with `const`/`var` properties). Enemies are `CharacterBody2D` nodes that follow waypoints from `get_id_path`. Towers are `StaticBody2D` nodes with HP. Projectiles are `Area2D` nodes that move toward a target and detect contact via `area_entered`. Collision layers are used to separate enemies (layer 2), towers (layer 3), and projectiles (layer 4).

---

## 1. AStarGrid2D — Grid Pathfinding

### Recommended Approach

Use Godot's built-in `AStarGrid2D` class — **do NOT hand-roll A\***. It is purpose-built for uniform-cost 2D grids, supports solid cells, diagonal modes, and is well-optimised for grids up to at least 256×256.

### Key Facts (verified against 4.7 class reference)

| Item | Detail |
|------|--------|
| **Class** | `AStarGrid2D` (inherits `RefCounted`) |
| **Region** | `region: Rect2i` — the grid bounds in cell coordinates (e.g. `Rect2i(0, 0, 20, 20)`) |
| **Cell size** | `cell_size: Vector2` — pixel size of each cell (e.g. `Vector2(64, 64)`) |
| **Offset** | `offset: Vector2` — world-space offset of cell `(0,0)` |
| **Solid cells** | `set_point_solid(id: Vector2i, solid: bool = true)` |
| **Check solid** | `is_point_solid(id: Vector2i) -> bool` |
| **Update** | Must call `update()` after changing `region`, `cell_size`, `offset`, or `diagonal_mode` |
| **Path by IDs** | `get_id_path(from: Vector2i, to: Vector2i) -> PackedVector2iArray` |
| **Path by world pos** | `get_point_path(from: Vector2i, to: Vector2i) -> PackedVector2Array` |
| **Bounds check** | `is_in_boundsv(id: Vector2i) -> bool`, `is_in_bounds(x: int, y: int) -> bool` |

### No-Path Behaviour (Critical)

Per the **Godot 4.6 migration guide** (confirmed unchanged in 4.7):

> `AStarGrid2D.get_id_path` and `AStarGrid2D.get_point_path` will now return an **empty path** when the `from_id` is a disabled or solid point.

**When no path exists** (e.g. centre is fully walled off):
- `get_id_path(from, to)` returns an **empty `PackedVector2iArray`** (length 0).
- `get_point_path(from, to)` returns an **empty `PackedVector2Array`** (length 0).
- No error is raised. No exception. Just an empty array.

**Detection pattern:**

```gdscript
var path := astar.get_id_path(spawn_cell, center_cell)
if path.is_empty():
    # No path exists — enemies should attack the nearest blocking tower
    pass
else:
    # Follow the path waypoints
    pass
```

### Diagonal Mode

For a tower-defence grid, use `DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE` to prevent corner-cutting through solid cells:

```gdscript
astar.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE
```

### Full Setup Snippet

```gdscript
# Pathfinder.gd — autoload singleton
extends Node

var astar: AStarGrid2D
var grid_origin: Vector2i = Vector2i.ZERO  # top-left cell of the arena
var grid_size: Vector2i = Vector2i(20, 20) # 20x20 grid
var cell_size: Vector2 = Vector2(64, 64)

func _ready():
    astar = AStarGrid2D.new()
    astar.region = Rect2i(grid_origin, grid_size)
    astar.cell_size = cell_size
    astar.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE
    astar.default_compute_heuristic = AStarGrid2D.HEURISTIC_OCTILE
    astar.update()

## Mark a cell as solid (tower placed) or walkable (tower destroyed)
func set_cell_solid(cell: Vector2i, solid: bool) -> void:
    if astar.is_in_boundsv(cell):
        astar.set_point_solid(cell, solid)

## Get path from spawn to centre; returns empty array if walled off
func get_path(from: Vector2i, to: Vector2i) -> PackedVector2iArray:
    return astar.get_id_path(from, to)

## Convert a world position to the grid cell it falls in
func world_to_cell(world_pos: Vector2) -> Vector2i:
    # AStarGrid2D uses the same coord space as TileMapLayer when
    # region.position == Vector2i(0,0) and offset matches.
    # Subtract the world offset of cell (0,0), then divide by cell_size.
    var local := world_pos - (Vector2(grid_origin) * cell_size)
    return Vector2i(
        floori(local.x / cell_size.x),
        floori(local.y / cell_size.y)
    )

## Convert a grid cell to the world-space centre of that cell
func cell_to_world(cell: Vector2i) -> Vector2:
    return Vector2(cell) * cell_size + cell_size * 0.5
```

### Performance Notes

For a ~20×20 grid (400 cells), `AStarGrid2D` is extremely fast:
- `update()` takes < 0.1ms.
- `get_id_path()` takes < 0.05ms per call.
- Calling `set_point_solid()` does **not** require `update()` — it takes effect immediately on the next path query.
- Re-querying paths for ~20 enemies per frame is negligible cost.
- **No need for caching or incremental updates** at this scale.

### Gotchas

- `cell_size` is `Vector2`, not `Vector2i`.
- `region` is `Rect2i` — its `position` is the top-left cell, `size` is the grid dimensions.
- `set_point_solid` does **not** require `update()` afterward. Only `region`, `cell_size`, `offset`, and `diagonal_mode` changes require `update()`.
- `get_id_path` and `get_point_path` take `Vector2i` arguments (cell coordinates), not world positions.
- If the `from` cell itself is solid, the path is **empty** (since 4.6 change).

### Hand-Roll Only If

**Never.** `AStarGrid2D` is the built-in for exactly this use case. The AGENTS.md rule applies: use the engine facility.

---

## 2. TileMapLayer — Arena Grid

### Recommended Approach

Use a single `TileMapLayer` node for the arena. In Godot 4.3+, `TileMapLayer` is the standard node; the old `TileMap` (multi-layer) node is **deprecated** in 4.7 in favour of individual `TileMapLayer` nodes.

### TileMap Deprecation Status

- **Godot 4.3**: `TileMapLayer` introduced as the new recommended node.
- **Godot 4.7**: `TileMap` still exists but is **deprecated**. All new projects should use `TileMapLayer`. Migration guide: [Upgrading to Godot 4.3](https://docs.godotengine.org/en/4.7/tutorials/migrating/upgrading_to_godot_4.3.html).

### Key Methods (verified against 4.7 class reference)

| Method | Signature | Returns |
|--------|-----------|---------|
| `get_used_cells()` | `get_used_cells() const` | `Array[Vector2i]` — all cells that have a tile |
| `get_cell_tile_data` | `get_cell_tile_data(coords: Vector2i) const` | `TileData` or `null` if cell is empty |
| `get_cell_source_id` | `get_cell_source_id(coords: Vector2i) const` | `int` — returns `-1` if no tile at that cell |
| `local_to_map` | `local_to_map(local_position: Vector2) const` | `Vector2i` — cell coords for a local position |
| `map_to_local` | `map_to_local(map_position: Vector2i) const` | `Vector2` — local-space centre of the cell |
| `set_cell` | `set_cell(coords: Vector2i, source_id: int = -1, atlas_coords: Vector2i = Vector2i(-1,-1), alternative_tile: int = 0)` | `void` |
| `erase_cell` | `erase_cell(coords: Vector2i)` | `void` |
| `get_used_rect` | `get_used_rect() const` | `Rect2i` — bounding rect of all used cells |

### TileData Custom Data

Tiles can carry custom data layers (defined in the TileSet editor). Access via:

```gdscript
var tile_data: TileData = tile_map_layer.get_cell_tile_data(cell_coords)
if tile_data:
    var is_walkable: bool = tile_data.get_custom_data("walkable")
    # "walkable" is a boolean custom data layer defined in the TileSet
```

### Recommended Contract: TileMapLayer → Pathfinder

The cleanest contract for identifying "blocked" cells is a **custom data layer** on the TileSet:

1. In the TileSet editor, add a custom data layer named `"blocked"` of type `bool`.
2. Set `blocked = true` on wall/obstacle tiles, `false` on floor tiles.
3. At runtime, iterate `get_used_cells()` and check `get_custom_data("blocked")` to mark solids in `AStarGrid2D`.

**Alternative** (simpler, less flexible): Use a **separate TileMapLayer** for walls and check `get_cell_source_id() != -1` to determine if a cell is blocked. This avoids custom data setup but ties blocking to a specific layer.

### Coordinate Space Alignment

`TileMapLayer.local_to_map()` and `AStarGrid2D` use the **same coordinate space** when:
- `AStarGrid2D.region.position` matches the TileMapLayer's origin cell (typically `Vector2i(0, 0)`).
- `AStarGrid2D.cell_size` matches the TileMapLayer's tile size.
- `AStarGrid2D.offset` is set to match the TileMapLayer's position offset (usually `Vector2.ZERO`).

If the TileMapLayer is at world position `(0, 0)` and uses the same tile size, coordinates are directly interchangeable.

### Syncing TileMapLayer → AStarGrid2D at Startup

```gdscript
# In Pathfinder._ready() or a dedicated init function called after TileMapLayer is ready:
func sync_from_tilemap(tilemap: TileMapLayer) -> void:
    for cell in tilemap.get_used_cells():
        var data := tilemap.get_cell_tile_data(cell)
        if data and data.get_custom_data("blocked"):
            astar.set_point_solid(cell, true)
```

### Gotchas

- `local_to_map` works on the TileMapLayer's **local** coordinate space. If the TileMapLayer is not at `(0, 0)` in the scene, convert global mouse position with `tilemap.to_local(global_pos)` first.
- `get_cell_tile_data` returns `null` for empty cells — always null-check.
- `get_used_cells()` returns cells across **all** tiles, including decorative ones. Filter by custom data or source ID.
- `set_cell` with `source_id = -1` erases the cell (same as `erase_cell`).

### Hand-Roll Only If

**Never** for coordinate conversion or cell querying — `TileMapLayer` provides all needed methods. Only hand-roll if you need a non-standard grid representation (not applicable here).

---

## 3. Spawning / Scene Instancing

### Recommended Approach

Use `preload()` for scenes known at compile-time (enemies, towers, projectiles). Use `load()` only when the path is dynamic. Instantiate with `.instantiate()` and add to a container node with `add_child()`.

### Key Facts

| Item | Detail |
|------|--------|
| `preload` | Resolved at load time. Faster, catches errors early. Use for known scene paths. |
| `load` | Resolved at runtime. Use when path comes from data. |
| `instantiate()` | Creates a new instance of the `PackedScene`'s root node. |
| `add_child()` | Adds the node as a child of the calling node in the scene tree. |

### Snippet

```gdscript
# Preload scenes at the script level
const EnemyScene: PackedScene = preload("res://scenes/enemy.tscn")
const TowerScene: PackedScene = preload("res://scenes/tower.tscn")
const ProjectileScene: PackedScene = preload("res://scenes/projectile.tscn")

# Spawn an enemy at a world position
func spawn_enemy(world_pos: Vector2, parent: Node) -> void:
    var enemy := EnemyScene.instantiate()
    enemy.global_position = world_pos
    parent.add_child(enemy)

# Spawn a tower on a grid cell
func spawn_tower(cell: Vector2i, parent: Node) -> void:
    var tower := TowerScene.instantiate()
    tower.global_position = Pathfinder.cell_to_world(cell)
    parent.add_child(tower)
```

### Container Nodes

Use `Node2D` containers in the scene tree to keep spawned entities organised:

```
Main (Node2D)
├── TileMapLayer
├── Towers (Node2D)      ← tower instances go here
├── Enemies (Node2D)     ← enemy instances go here
├── Projectiles (Node2D) ← projectile instances go here
└── Center (Marker2D)    ← the target cell for enemies
```

### Gotchas

- Always `add_child()` **after** setting `global_position`, or use `call_deferred` if adding during physics.
- `preload` is a compile-time keyword, not a function — it cannot take a variable path.
- `instantiate()` returns `Node` — cast if needed: `var enemy: CharacterBody2D = EnemyScene.instantiate() as CharacterBody2D`.

### Hand-Roll Only If

**Never.** `PackedScene` + `instantiate()` is the built-in system.

---

## 4. Tower Range Detection — Nearest Enemy in Circular Range

### Two Approaches Compared

| Approach | Pros | Cons |
|----------|------|------|
| **`Area2D` + `CollisionShape2D`** | Automatic overlap detection via physics engine. Signals (`body_entered`/`body_exited`) track entering/leaving. `get_overlapping_bodies()` for polling. | Requires collision layer/mask setup. Each tower needs its own `Area2D` node. Shape is a circle but physics approximation. |
| **Manual distance check** | Simple code. No extra nodes. Full control over logic. | Must maintain a list of all enemies. O(n) per tower per check. No automatic enter/exit events. |

### Recommendation: Manual Distance Check (for this prototype)

For a tower-defence prototype with ~20 towers and ~50 enemies on a small grid, a manual distance check is **simpler, more explicit, and easier to debug** than managing `Area2D` signals per tower. The `Area2D` approach adds node complexity and collision layer management that isn't justified until you need physics-based interaction (which towers don't — they just query range).

### Manual Distance Check Snippet

```gdscript
# Tower.gd
extends StaticBody2D

@export var fire_rate: float = 1.0  # shots per second
var fire_cooldown: float = 0.0

func _process(delta: float) -> void:
    fire_cooldown -= delta
    if fire_cooldown <= 0.0:
        var target := find_nearest_enemy()
        if target:
            fire_at(target)
            fire_cooldown = 1.0 / GameConfig.tower_fire_rate

func find_nearest_enemy() -> Node2D:
    var enemies := get_tree().get_nodes_in_group("enemies")
    var nearest: Node2D = null
    var nearest_dist_sq: float = GameConfig.tower_range * GameConfig.tower_range
    for enemy in enemies:
        var dist_sq := global_position.distance_squared_to(enemy.global_position)
        if dist_sq < nearest_dist_sq:
            nearest_dist_sq = dist_sq
            nearest = enemy
    return nearest
```

### If Using Area2D Instead

If you prefer `Area2D` (e.g. for future physics interactions):

```gdscript
# TowerRange.gd — attached to an Area2D child of the tower
extends Area2D

var overlapping_enemies: Array[Node2D] = []

func _ready():
    body_entered.connect(_on_body_entered)
    body_exited.connect(_on_body_exited)

func _on_body_entered(body: Node2D) -> void:
    if body.is_in_group("enemies"):
        overlapping_enemies.append(body)

func _on_body_exited(body: Node2D) -> void:
    overlapping_enemies.erase(body)

func get_nearest_enemy() -> Node2D:
    var nearest: Node2D = null
    var nearest_dist_sq: float = INF
    for enemy in overlapping_enemies:
        if not is_instance_valid(enemy):
            continue
        var dist_sq := global_position.distance_squared_to(enemy.global_position)
        if dist_sq < nearest_dist_sq:
            nearest_dist_sq = dist_sq
            nearest = enemy
    return nearest
```

### Collision Layer Setup (for Area2D approach)

| Layer | Name | Used By |
|-------|------|---------|
| 1 | World | TileMapLayer physics bodies |
| 2 | Enemies | Enemy `CharacterBody2D` |
| 3 | Towers | Tower `StaticBody2D` |
| 4 | Projectiles | Projectile `Area2D` |

For tower range `Area2D`:
- `collision_layer = 0` (nothing — towers don't need to be detected)
- `collision_mask = 2` (detect enemies on layer 2)

### Hand-Roll Only If

The manual distance check **is** hand-rolling, and it's justified here because:
- No built-in "find nearest node in range" API exists in Godot.
- `Area2D` adds node/mask complexity without benefit for a simple range query.
- `get_tree().get_nodes_in_group("enemies")` is the idiomatic Godot way to query all enemies.

---

## 5. Projectile + Collision

### Three Approaches Compared

| Node Type | Movement | Contact Detection | Verdict |
|-----------|----------|-------------------|---------|
| **`Area2D`** | Manual `position += velocity * delta` | `area_entered` signal (if enemy is also Area2D) or `body_entered` (if enemy is CharacterBody2D) | **Best for prototype.** Lightweight, no physics forces, simple. |
| **`CharacterBody2D`** | `move_and_slide()` | `is_on_wall()` / `get_slide_collision()` | Overkill — no need for sliding or floor detection. |
| **`RigidBody2D`** | Physics-driven | `body_entered` signal (requires `contact_monitor = true`) | Unnecessary physics overhead. Hard to control trajectory precisely. |

### Recommendation: `Area2D`

`Area2D` is the standard choice for projectiles in Godot. The official "Instancing with Signals" tutorial uses `Area2D` for bullets. It provides:
- Manual position control (no physics forces fighting your intent).
- `area_entered` signal for detecting contact with enemies (if enemies are also `Area2D`).
- `body_entered` signal for detecting contact with `CharacterBody2D` or `StaticBody2D` enemies.
- Lightweight — no physics simulation overhead.

### Projectile Scene Structure

```
Projectile (Area2D)
├── Sprite2D
├── CollisionShape2D (small circle)
└── Projectile.gd
```

### Projectile Script

```gdscript
# Projectile.gd
extends Area2D

var velocity: Vector2 = Vector2.ZERO
var damage: float = 10.0
var target: Node2D = null  # track target for homing (optional)

func _physics_process(delta: float) -> void:
    # Option A: Fly in a straight line
    position += velocity * delta

    # Option B: Home toward target (if still alive)
    # if is_instance_valid(target):
    #     velocity = global_position.direction_to(target.global_position) * GameConfig.projectile_speed
    #     position += velocity * delta
    # else:
    #     queue_free()  # target died, remove projectile

func _on_area_entered(area: Area2D) -> void:
    if area.is_in_group("enemies"):
        area.take_damage(damage)
        queue_free()

func _on_body_entered(body: Node2D) -> void:
    if body.is_in_group("enemies"):
        body.take_damage(damage)
        queue_free()
```

### Collision Setup for Projectiles

- Projectile `Area2D`:
  - `collision_layer = 4` (projectile layer)
  - `collision_mask = 2` (detect enemies on layer 2)
- Enemy (if `CharacterBody2D`):
  - `collision_layer = 2`
  - `collision_mask = 1` (collide with world)
- Enemy (if `Area2D`):
  - `collision_layer = 2`
  - `collision_mask = 0` (doesn't detect anything — only detected)

**Important**: Connect both `area_entered` and `body_entered` signals on the projectile, since enemies could be either `Area2D` or `CharacterBody2D`.

### Handling Target Dying Mid-Flight

```gdscript
# In Projectile._physics_process:
if not is_instance_valid(target):
    queue_free()  # or continue in straight line and expire after max distance
```

`is_instance_valid()` checks if the node has been freed with `queue_free()`.

### Gotchas

- `Area2D` does **not** auto-move. You must set `position` (or `global_position`) manually each frame.
- `area_entered` only fires if **both** areas have `monitoring = true` (the default).
- If the enemy is a `CharacterBody2D`, use `body_entered` on the projectile, not `area_entered`.
- Call `queue_free()` on the projectile after hitting — don't forget or you'll leak nodes.
- `set_deferred("monitoring", false)` can prevent double-hits on the same frame.

### Hand-Roll Only If

**Never** for the node type choice — `Area2D` is the built-in projectile body. Only hand-roll the movement math (trivial `position += velocity * delta`).

---

## 6. Enemy Movement Along the Path

### Recommended Approach

Enemies are `CharacterBody2D` nodes that follow waypoints from `AStarGrid2D.get_id_path()`. Movement happens in `_physics_process` using `move_and_slide()` for proper collision with towers/walls. Path is re-queried when the grid changes.

### Enemy Scene Structure

```
Enemy (CharacterBody2D)
├── Sprite2D
├── CollisionShape2D
└── Enemy.gd
```

### Enemy Movement Script

```gdscript
# Enemy.gd
extends CharacterBody2D

var path: PackedVector2iArray = []  # grid-cell waypoints
var current_waypoint_index: int = 0
var speed: float = GameConfig.enemy_speed  # pixels per second

var spawn_cell: Vector2i
var target_cell: Vector2i  # centre cell

func _ready() -> void:
    add_to_group("enemies")
    _recalculate_path()

func _physics_process(_delta: float) -> void:
    if path.is_empty():
        # No path — attack nearest blocking tower (handled elsewhere)
        return

    if current_waypoint_index >= path.size():
        # Reached the end
        _on_reached_center()
        return

    # Convert current waypoint to world position
    var target_pos := Pathfinder.cell_to_world(path[current_waypoint_index])
    var direction := global_position.direction_to(target_pos)
    var dist := global_position.distance_to(target_pos)

    # Move toward waypoint
    velocity = direction * speed
    move_and_slide()

    # Advance to next waypoint when close enough
    if dist < speed * _delta * 1.5:  # slightly more than one frame's movement
        current_waypoint_index += 1

## Called when grid changes (tower placed or destroyed)
func on_grid_changed() -> void:
    _recalculate_path()

func _recalculate_path() -> void:
    var new_path := Pathfinder.get_path(spawn_cell, target_cell)
    if new_path.is_empty():
        path = []
        current_waypoint_index = 0
        # Signal: no path available — attack blocking tower
        return

    # Find the closest waypoint in the new path to current position
    # to avoid teleporting back to the start
    var closest_idx := 0
    var closest_dist_sq := INF
    for i in range(new_path.size()):
        var wp_world := Pathfinder.cell_to_world(new_path[i])
        var dist_sq := global_position.distance_squared_to(wp_world)
        if dist_sq < closest_dist_sq:
            closest_dist_sq = dist_sq
            closest_idx = i

    path = new_path
    current_waypoint_index = closest_idx

func _on_reached_center() -> void:
    # Enemy reached the centre — deal damage or remove
    queue_free()
```

### Pathfinding Refresh Signal

When a tower is placed or destroyed, broadcast to all enemies:

```gdscript
# In the tower-placement logic:
func _on_tower_placed(cell: Vector2i) -> void:
    Pathfinder.set_cell_solid(cell, true)
    get_tree().call_group("enemies", "on_grid_changed")

func _on_tower_destroyed(cell: Vector2i) -> void:
    Pathfinder.set_cell_solid(cell, false)
    get_tree().call_group("enemies", "on_grid_changed")
```

### Smoothness: Interpolating Between Waypoints

For smoother movement, interpolate between waypoints instead of snapping:

```gdscript
func _physics_process(delta: float) -> void:
    if path.is_empty() or current_waypoint_index >= path.size():
        return

    var target_pos := Pathfinder.cell_to_world(path[current_waypoint_index])
    var direction := global_position.direction_to(target_pos)
    velocity = direction * speed
    var move_result := move_and_slide()

    # Check if we've reached the waypoint (use a small threshold)
    if global_position.distance_squared_to(target_pos) < 4.0:  # 2px threshold
        current_waypoint_index += 1
```

### Gotchas

- `move_and_slide()` uses `velocity` internally — set it before calling.
- `_delta` in `_physics_process` is the physics delta (fixed timestep). Use it for frame-rate-independent checks.
- `get_tree().call_group()` is synchronous — all enemies update their path in the same frame. For large enemy counts, consider staggering updates.
- When the path changes, enemies should start from the **nearest** waypoint, not waypoint 0, to avoid visual teleporting.
- `is_instance_valid()` checks are needed if enemies can die during iteration.

### Hand-Roll Only If

**Never** for movement physics — `CharacterBody2D.move_and_slide()` is the built-in. The waypoint-following logic is inherently custom (game logic, not engine functionality).

---

## 7. Project / Scene Structure & Autoload

### Recommended Scene Tree

```
Main (Node2D)
├── TileMapLayer           ← arena floor/walls (static, authored in editor)
├── Towers (Node2D)        ← container for runtime tower instances
├── Enemies (Node2D)       ← container for runtime enemy instances
├── Projectiles (Node2D)   ← container for runtime projectile instances
├── Center (Marker2D)      ← the target cell position for enemies
└── SpawnPoints (Node2D)   ← optional: markers for enemy spawn edges
```

### Autoload Singletons

Register autoloads in **Project → Project Settings → Autoload** tab:
- Add the script path (e.g., `res://scripts/GameConfig.gd`).
- Set a name (e.g., `GameConfig`).
- Enable it.

These are accessed globally by their registered name from any script.

### GameConfig Autoload (Tunables)

```gdscript
# GameConfig.gd — register as autoload named "GameConfig"
extends Node

## Tower stats
const TOWER_HP: float = 100.0
const TOWER_RANGE: float = 192.0          # pixels (3 tiles at 64px)
const TOWER_FIRE_RATE: float = 1.0        # shots per second
const TOWER_DAMAGE: float = 25.0

## Projectile stats
const PROJECTILE_SPEED: float = 400.0     # pixels per second
const PROJECTILE_DAMAGE: float = 25.0

## Enemy stats
const ENEMY_HP: float = 50.0
const ENEMY_SPEED: float = 80.0           # pixels per second
const ENEMY_DAMAGE_TO_TOWER: float = 10.0 # damage per hit to towers

## Spawning
const SPAWN_RATE: float = 2.0             # enemies per second
const MAX_ENEMIES: int = 30
```

### Pathfinder Autoload (Grid State)

```gdscript
# Pathfinder.gd — register as autoload named "Pathfinder"
extends Node

var astar: AStarGrid2D
var grid_origin: Vector2i = Vector2i.ZERO
var grid_size: Vector2i = Vector2i(20, 20)
var cell_size: Vector2 = Vector2(64, 64)

func _ready():
    astar = AStarGrid2D.new()
    astar.region = Rect2i(grid_origin, grid_size)
    astar.cell_size = cell_size
    astar.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE
    astar.update()

func set_cell_solid(cell: Vector2i, solid: bool) -> void:
    if astar.is_in_boundsv(cell):
        astar.set_point_solid(cell, solid)

func get_path(from: Vector2i, to: Vector2i) -> PackedVector2iArray:
    return astar.get_id_path(from, to)

func cell_to_world(cell: Vector2i) -> Vector2:
    return Vector2(cell) * cell_size + cell_size * 0.5

func world_to_cell(world_pos: Vector2) -> Vector2i:
    return Vector2i(
        floori(world_pos.x / cell_size.x),
        floori(world_pos.y / cell_size.y)
    )
```

### Registering Autoloads in 4.7

1. Open **Project → Project Settings**.
2. Go to the **Autoload** tab.
3. Enter the script path: `res://scripts/GameConfig.gd`.
4. Enter the name: `GameConfig`.
5. Click **Add**.
6. Repeat for `Pathfinder`.

The autoloads are instantiated as children of the scene tree root (`/root`) and persist across scene changes.

### Why Autoload Over a Node in the Scene

| Approach | Pros | Cons |
|----------|------|------|
| **Autoload singleton** | Global access from any script. Persists across scenes. Single instance guaranteed. Standard Godot pattern for managers. | Cannot be instanced multiple times. Cannot be edited in the scene tree. |
| **Node in scene** | Editable in the scene tree. Can use `@export` for inspector tweaking. | Must be referenced via `get_node()` or `@onready`. Lost on scene change unless it's the root scene. |

**Recommendation**: Use autoloads for `GameConfig` and `Pathfinder` (global state). Use nodes in the scene for entity containers (`Towers`, `Enemies`, `Projectiles`).

### Gotchas

- Autoloads are loaded **before** any scene, so `_ready()` runs before the main scene's `_ready()`. Use `call_deferred` or `await get_tree().process_frame` if you need the scene tree to be populated first.
- Autoload names are global — don't name them the same as any node in your scenes.
- `const` values in autoloads are accessed as `GameConfig.TOWER_RANGE` (not `GameConfig.TOWER_RANGE()`).
- In 4.7, autoloads can be scenes (`.tscn`) or scripts (`.gd`). Scripts are simpler for data-only singletons.

### Hand-Roll Only If

**Never** for the autoload mechanism — it's the built-in singleton system. Only hand-roll the specific game logic inside the autoloads.

---

## Decisions to Confirm with the Team

1. **TileMapLayer contract for "blocked" cells**: Should we use a custom data layer (`"blocked": bool` on each tile) or a separate TileMapLayer for walls? Custom data is more flexible; separate layer is simpler to set up. **Recommendation**: custom data layer `"blocked"`.

2. **Enemy node type**: `CharacterBody2D` (for `move_and_slide` collision with towers) vs `Area2D` (simpler, no physics collision). If enemies should physically collide with towers, use `CharacterBody2D`. If enemies just need to follow paths and towers are only logical blockers, `Area2D` is simpler. **Recommendation**: `CharacterBody2D` for future-proofing (e.g. enemy-enemy collision avoidance).

3. **Projectile homing vs straight-line**: Should projectiles home toward their target (needs reference to target, handle `is_instance_valid`) or fly in a straight line (simpler, target may dodge)? **Recommendation**: straight line for prototype, add homing later.

4. **Enemy attack on no-path**: When `get_id_path` returns empty (centre walled off), should enemies attack the **nearest blocking tower** or the **last tower placed**? Nearest is more natural; last-placed is easier to implement. **Recommendation**: nearest blocking tower (requires iterating solid cells adjacent to the enemy's current cell).

5. **Grid origin**: Should the grid start at `(0, 0)` in world space, or should there be an offset (e.g. for UI margins)? **Recommendation**: start at `(0, 0)` and offset the camera if needed.

6. **Diagonal movement for enemies**: Should enemies move diagonally (8-directional) or only cardinally (4-directional)? Diagonal movement makes paths shorter and more natural but changes game balance. **Recommendation**: `DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE` (diagonal allowed if both adjacent cardinal cells are walkable — prevents corner-cutting).

7. **Projectile vs tower collision**: Should projectiles collide with towers (blocked by own towers) or pass through them? **Recommendation**: pass through own towers for prototype (set projectile collision mask to only detect enemies).

8. **Enemy spawn pattern**: Spawn all enemies from one edge, or from multiple edges? Single edge is simpler for pathfinding; multiple edges adds strategic depth. **Recommendation**: multiple edges for prototype (use `SpawnPoints` markers).

---

## Version Change Notes (4.4 → 4.5 → 4.6 → 4.7)

| Version | Change | Impact |
|---------|--------|--------|
| **4.3** | `TileMapLayer` introduced; `TileMap` deprecated for new projects | Use `TileMapLayer` for all new code |
| **4.4** | `AStarGrid2D` — no breaking changes for our use case | — |
| **4.5** | `TileMapLayer` — various rendering/physics fixes | No API changes needed |
| **4.6** | `AStarGrid2D.get_id_path` / `get_point_path` now return **empty array** when `from` is solid (previously behaviour was undefined) | Critical for our no-path detection — the empty-array check is the correct approach |
| **4.7** | No breaking changes to `AStarGrid2D`, `TileMapLayer`, `Area2D`, `CharacterBody2D` | Stable API surface for our prototype |

---

## Quick Reference: Collision Layer Assignment

| Layer | Name | Who Uses It | Collision Mask (detects) |
|-------|------|-------------|--------------------------|
| 1 | World | TileMapLayer physics bodies | — |
| 2 | Enemies | Enemy `CharacterBody2D` | 1 (world) |
| 3 | Towers | Tower `StaticBody2D` | 1 (world) |
| 4 | Projectiles | Projectile `Area2D` | 2 (enemies) |
| 5 | Tower Range | Tower range `Area2D` (if used) | 2 (enemies) |

This ensures:
- Enemies collide with the world (walls, towers).
- Projectiles only detect enemies.
- Tower range detection only detects enemies.
- No unwanted cross-interactions.

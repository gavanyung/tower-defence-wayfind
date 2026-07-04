# Architecture map

Where every system, asset, and artifact lives in this repo. The "file tree" answer for the routing index.

**Fill in when code lands.** This map is derived content — it should reflect the real tree, not a plan of one. Re-index periodically as systems land (see `STYLE.md` → Maintenance).

**Status: not yet built.** The Godot project does not exist yet (see `../../.scratch/protect-the-middle/map.md`). The table below lists the game's *intended* systems as stub rows, each marked `planned`; their future deep-dive and game-ticket links are placeholders until those tickets and pages land.

## Intended systems (planned)

| System | One-line purpose | Future deep-dive | Game ticket | Status |
| --- | --- | --- | --- | --- |
| Pathfinding core | Route enemies across the tile grid via `AStarGrid2D`; `get_id_path` returning `[]` is the wall-off signal. | [`system-deep-dives/pathfinding-core.md`](system-deep-dives/pathfinding-core.md) (planned) | [`game 04`](../../.scratch/protect-the-middle/issues/04-agent-pathfinding-core.md) | planned |
| Towers | Placeable maze-building units; destructible so wall-off is allowed. Range via `Area2D`. | [`system-deep-dives/towers.md`](system-deep-dives/towers.md) (planned) | [`game 05`](../../.scratch/protect-the-middle/issues/05-agent-tower-placement.md) | planned |
| Enemies | Traverse the computed path; `CharacterBody2D`-based. | [`system-deep-dives/enemies.md`](system-deep-dives/enemies.md) (planned) | [`game 06`](../../.scratch/protect-the-middle/issues/06-agent-enemy-movement.md) | planned |
| Projectiles | Travel from tower to target on fire. | [`system-deep-dives/projectiles.md`](system-deep-dives/projectiles.md) (planned) | [`game 07`](../../.scratch/protect-the-middle/issues/07-agent-projectile-firing.md) | planned |
| Spawner / loop | Endurance core loop — spawns enemies and drives the session; no win state. | [`system-deep-dives/spawner-loop.md`](system-deep-dives/spawner-loop.md) (planned) | [`game 08`](../../.scratch/protect-the-middle/issues/08-agent-spawner-loop-lose.md) | planned |
| Center | The structure being defended; distinct marker; loss condition when reached. | [`system-deep-dives/center.md`](system-deep-dives/center.md) (planned) | [`game 08`](../../.scratch/protect-the-middle/issues/08-agent-spawner-loop-lose.md) (center HP + lose state) | planned |

When a system ships, promote its row: fill the real game-ticket link, set `Status: built`, and land its deep-dive page (anti-rot: no deep-dive before the code exists).

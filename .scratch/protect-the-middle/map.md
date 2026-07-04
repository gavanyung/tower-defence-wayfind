# Wayfinder map: Protect-the-middle prototype

## Notes

**Domain.** 2D maze-building tower-defence survival game. First artifact is a *prototype* — a thin feel-test of the core loop, not a vertical slice of the full game. Built in **Godot 4.7** (latest stable at charting, 18 Jun 2026; `TileMapLayer` is standard at this version).

**Skills every session should consult.**
- `/grilling` + `/domain-modeling` for any reopened design decision.
- `@librarian` for any Godot API fact — do not propose hand-rolled code before checking engine built-ins (see repo `AGENTS.md` → "Engineering conduct").
- `/prototype` for cheap concrete artifacts when "how should it look/behave" is the question.
- `/research` when knowledge outside the working directory is needed.

**Standing preferences for this effort.**
- **Thin slice only.** No economy/gold, no wave director, no upgrades, no tower/enemy variety, no menu/win-screen. Those are post-prototype *fog* — do not pull them forward.
- **Manual vs agent split.** Manual = Godot project setup, tilemap authoring, art/theme, playtesting, feel judgment. Agent = all systems code, scene/script scaffolding, glue, tunables. Every ticket carries an `Owner:` line (`manual` or `agent`) so the split is scannable.
- **Sequential, not parallel.** The tilemap is authored (manual) *before* systems are built against it — no stub-grid detour.
- **v1 art = colored-shape placeholders** (square tower, circle enemy, distinct center marker). Real tileset authoring is later.
- **All tunable stats live in one place** for fast retune during playtests.

## Decisions so far

- [Core loop & architecture decisions](issues/00-core-decisions.md) — maze-building TD; `AStarGrid2D` on a tile grid; wall-off allowed (towers destructible); projectiles; endurance, no win; thin-slice scope; manual/agent split with sequential tilemap-first.
- [Verify Godot 4.7 API surface](issues/01-research-godot-api.md) — Godot 4.7 has built-ins for the whole stack (`AStarGrid2D`, `TileMapLayer`, `Area2D` range/projectiles, `CharacterBody2D` enemies); `get_id_path` returns `[]` on no-path = the wall-off signal; full reference at `assets/godot-4.7-api-reference.md`.

## Fog

- **Metagame.** Waves, gold/economy, tower upgrades, multiple tower & enemy types — all deferred until the core loop feels good. One fog patch likely to graduate into several tickets.
- **Real art / tileset theme.** Decide after placeholders validate the feel. Likely a manual ticket cluster.
- **Balance / difficulty curve.** Can't be specified until a playtest exists; emerges from ticket 09.
- **Enemy-vs-tower edge cases.** What happens when a tower is placed on a tile an enemy is currently traversing, or when the path reroutes under live enemies — may surface during ticket 06. Handle there or graduate a ticket.
- **Export / target platform.** PC only for prototype; mobile/web are fog.
- **Performance.** Fine on a small prototype grid; revisit if the arena scales up.

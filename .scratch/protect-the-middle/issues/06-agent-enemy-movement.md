Type: task
Status: open
Owner: agent

# Enemy scene, movement, and obstacle-attacking

## Question

Build the enemy entity: it walks the path to the center, and when that path is blocked, it attacks the tower in its way.

## Checklist

- [ ] Enemy scene: a colored circle (placeholder), with **HP** and move speed.
- [ ] Each frame: follow the current path from ticket 04 toward the center cell, waypoint by waypoint.
- [ ] **Reroute on grid change** — when a tower is placed or removed (ticket 04 signals it), recompute the path.
- [ ] **Blocked behavior:** when `get_id_path` returns no path (center walled off, ticket 00 decision 4), target and attack the adjacent tower blocking the route, dealing damage until it breaks — then reroute.
- [ ] On reaching the center cell: damage the center.
- [ ] On HP 0: die and free resources.
- [ ] Hold tunables (HP, speed, contact damage, tower-attack damage) in the shared tunables location.

## Notes

- Edge case to resolve here or graduate as a new ticket: a tower placed on a tile an enemy is currently traversing (see map Fog).

## Blocked by

04

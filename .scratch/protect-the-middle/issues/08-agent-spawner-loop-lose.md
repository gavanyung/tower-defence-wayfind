Type: task
Status: open
Owner: agent

# Spawner, game loop, and lose state

## Question

Wire the loop: enemies spawn from edges at a rising rate, the center has HP, and the game ends when the center falls.

## Checklist

- [ ] **Spawner:** pick random edge cells, instance enemies (ticket 06) at a rising spawn rate over time (no wave director).
- [ ] **Center:** HP; takes damage from arriving enemies (ticket 06). Visual = a distinct marker.
- [ ] **Lose state:** when center HP hits 0, show a simple "defeated" state and allow restart. (No win condition — endurance, ticket 00 decision 5.)
- [ ] Main arena node that owns the grid, spawner, and loop.
- [ ] Hold tunables (center HP, spawn-rate curve) in the shared tunables location.

## Notes

- Integration glue — assumes tickets 04–07 landed.

## Blocked by

06, 07

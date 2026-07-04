Type: task
Status: open
Owner: agent

# Tower scene, placement, and destructibility

## Question

The player's only verb: place towers that block and shoot. Build the tower entity and the placement interaction.

## Checklist

- [ ] Tower scene: a colored square (placeholder), with **HP**, position snapped to a grid cell.
- [ ] On placement click over a walkable cell: instance the tower and mark that cell solid via ticket 04's `set_tower`.
- [ ] Towers are **destructible** (wall-off escape valve, ticket 00 decision 4): expose HP, take damage, free their cell (`remove_tower`) on death.
- [ ] Placement rules: only on walkable, in-bounds, unoccupied cells. Remember wall-off is allowed — do NOT reject sealing placements.
- [ ] Hold the tunables (HP, etc.) in the shared tunables location.

## Notes

- Firing / targeting is a separate ticket (07); this ticket is the body + placement + HP.

## Blocked by

04

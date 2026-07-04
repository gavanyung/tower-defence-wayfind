Type: task
Status: open
Owner: agent

# Projectile scene and tower auto-firing

## Question

Make towers shoot. Towers auto-target the nearest enemy in circular range and fire visible projectiles (ticket 00 decision 5).

## Checklist

- [ ] Projectile scene: a small colored shape that travels from tower to target at bullet speed.
- [ ] Tower targeting: each fire interval, pick the **nearest enemy within circular range**.
- [ ] Fire at the tunable fire rate; spawn a projectile toward the target.
- [ ] On projectile–enemy contact: apply damage; destroy the projectile. Handle target-died-mid-flight.
- [ ] Hold tunables (range, fire rate, damage, bullet speed) in the shared tunables location.

## Notes

- Projectiles chosen over hitscan deliberately for feel — keep the shot visible.

## Blocked by

05, 06

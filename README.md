# Voxel Skeld: The Dark

A survival shooter set on The Skeld spaceship with voxel graphics and torch-lit exploration.

## Enemy AI System

The enemies use a state-based AI with the following behaviors:

### Line of Sight
- Enemies can only see and shoot the player if there's a clear line between them
- The `hasLineOfSight()` function checks for walls blocking the view by stepping through grid cells between enemy and player

### Combat States

**When enemy CAN see player:**

| Distance | Behavior |
|----------|----------|
| > 10 units | **Chase** - Move toward player at speed 4 |
| 6-10 units | **Strafe** - Side-to-side movement while shooting |
| < 6 units | **Retreat** - Back away from player at speed 3 |

**When enemy CANNOT see player:**

1. **Investigation** - If player was recently seen, move to last known position
2. **Patrol** - Wander randomly, changing direction every 2-4 seconds

### Obstacle Avoidance
- When blocked by a wall, enemies try moving perpendicular to their desired direction
- A "stuck timer" detects when enemies aren't moving and forces a direction change

### Shooting
- Enemies only shoot when they have line of sight
- Cooldown: 1.0 - 1.5 seconds between shots
- Range: 15 units maximum

### Code Location
The AI logic is in `updateEnemies()` function in `index.html`.

## Controls

- **WASD** - Move and turn
- **SPACE** - Shoot

## Game Objective

Eliminate all 3 enemies while surviving. You have 100 health, enemies have 50 health each.

# Gameplay Validation Checklist

> **Note:** These are test notes from a specific playtest session, not a claim that every possible case is covered.

## Verified Items

- **Player movement** including diagonal movement
- **Camera follow** — camera tracks the player correctly
- **Wall collision** — player cannot pass through walls
- **Local visibility occlusion** by walls — surfaces hidden from direct line of sight
- **Lidar wall detection** — lidar pulse reveals wall surfaces as points
- **Pause/resume** — game can be paused and resumed without issues
- **Layout checks** — generated layouts pass structural validation
- **Chest → key → exit → win scenario** — full win path is achievable

## Not Re-verified in Final Test

- **Shop purchase** using naturally accumulated coins — was not manually verified in the final test.
- **Monster contact** — had been verified in a prior Play Mode check but was not re-run in the final exit test.

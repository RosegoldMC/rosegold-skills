# Blind tree rows on the CivMC facade

Use this when the facade exposes no block, entity, or world reads and no mining-time inspection. The script works from a declared layout and confirms progress through inventory counts only. Verify every method below against the pinned facade; if one is missing, say so and don't reach into core.

## Declared layout

The caller supplies each row's coordinates: the standing cell beside the trunk, the trunk cell, the dirt cell under it, and the log count. The script never discovers or validates them. Treat a wrong layout as an unconfirmed result, not something to repair by reading the world.

## Movement

- `move_to` steers x and z only and ignores the target y. Give it flat-ground waypoints.
- Walking into a standing trunk or other solid block raises `MovementStuck` after the stuck timeout. Cut the obstructing logs first, or route around, before stepping into a trunk cell. Don't rescue with retries.
- Leaves can block the eye ray to upper logs, and the first block on the ray is the one that gets hit. Dig from a cell next to a log face you can see.

## Aim

Aim at the center of the face nearest your eye, not the block center, which can sit behind a neighbor's face. Core's `BlockFace#+(block)` gives that point, for example `BlockFace::South + log` as a `Vec3d` look target. Where the facade offers a block-targeted dig (`dig(ticks, block : Vec3i)` or `start_digging(block)`), prefer it: it does this geometry for you.

## Choose a dig length blind

Scripts can't read mining time, so compute it from vanilla's rule:

- per-tick progress = tool speed / hardness / 30 when the block drops with what you hold, or / 100 when it needs a tool you lack (logs drop by hand, so hand counts as speed 1 / 30)
- ticks = ceil(1 / progress)

Oak log, hardness 2.0:

| Tool | Speed | Ticks |
|---|---|---|
| Hand | 1 | 60 |
| Wooden axe | 2 | 30 |
| Stone axe | 4 | 15 |
| Iron axe | 6 | 10 |
| Diamond axe | 8 | 8 |
| Netherite axe | 9 | 7 |
| Golden axe | 12 | 5 |

Efficiency and Haste shorten this; Mining Fatigue lengthens it. Not standing on the ground makes it 5 times slower, so cut from the ground.

`dig(ticks)` holds attack for that many ticks and doesn't stop at the break. After an instant break the held attack can start the next eligible block, so hold the computed length plus a small margin, not a generous one. Clamp to a positive cap.

Mining uses the main-hand item. Select the axe slot before digging. `place_block_against` pins the main hand, so reselect the axe after planting.

## Confirm through inventory deltas

Never mark a log cut from elapsed ticks. Compare inventory counts before and after: logs for a cut, saplings for a replant. A delta of zero means unconfirmed; recheck before repeating.

## Recipe for one row

1. Select the axe. Walk to the standing cell beside the trunk.
2. Cut the bottom logs from the side at the computed length.
3. Step into the trunk cell only once the logs obstructing it are cut.
4. Look up and cut upward, one log at a time, each with its own bounded hold. Stop when the log count delta stops growing.
5. Select the sapling slot and `place_block_against(dirt_cell, BlockFace::Top)`.
6. Confirm by the sapling count delta, then reselect the axe.
7. Bound every loop, and release held inputs in `ensure`.

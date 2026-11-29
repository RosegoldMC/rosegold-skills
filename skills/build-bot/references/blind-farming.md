# Blind tree rows on the CivMC facade

Use this when the facade exposes no block, entity, or world reads and no mining-time inspection. Work from a declared layout and use inventory counts as the only progress signal. Verify every method below against the pinned facade; if one is missing, say so and don't reach into core.

## Declared layout

The caller supplies each row's coordinates: the standing cell beside the trunk, the trunk cell, the dirt cell under it, and the log count. The script never discovers or validates them. Treat a wrong layout as an unconfirmed result, not something to repair by reading the world.

## Movement

- `move_to` steers x and z only and ignores the target y. Give it flat-ground waypoints.
- Try cutting the obstructing logs from the side before attempting to enter the trunk cell, or route around it. Set a positive stuck timeout. If `move_to` raises `MovementStuck`, abort or skip the row instead of retrying blindly.
- Leaves can block the eye ray to upper logs, and the first block on the ray is the one that gets hit. Dig from a cell next to a log face you can see.

## Aim

Aim at the center of a face you can see: from the cell beside a trunk, the side face toward you; from inside a trunk cell, the bottom face of the log above. The nearest face can be covered (a log's top face is hidden by the log above), and aiming at the block center can put a neighbor's face first on the ray. The portable form is `bot.dig(ticks, face + log)`; core's `BlockFace#+` gives a `Vec3d` look target. If your pinned facade has the `Vec3i` overloads `dig(ticks, block, face = nil)` and `start_digging(block, face = nil)`, use them: without a face they pick the side toward you, or the top or bottom face when your eye is within the block's footprint.

## Choose a dig length blind

Scripts can't read mining time, so compute it from vanilla's rule:

- per-tick progress = tool speed / hardness / 30 when the block drops with what you hold, or / 100 when it needs a tool you lack (logs drop by hand, so hand counts as speed 1 / 30)
- ticks = ceil(1 / progress)

Oak log (hardness 2.0), grounded and dry, unenchanted tool, no effects:

| Tool | Speed | Ticks |
|---|---|---|
| Hand | 1 | 60 + 1 for Float32 rounding |
| Wooden axe | 2 | 30 |
| Stone axe | 4 | 15 |
| Iron axe | 6 | 10 |
| Diamond axe | 8 | 8 |
| Netherite axe | 9 | 7 |
| Golden axe | 12 | 5 |

Efficiency and Haste shorten this; Mining Fatigue lengthens it. Not standing on the ground makes it 5 times slower, so cut from the ground.

`dig(ticks)` performs that many tick waits, each of which can time out. After a staged break sends `FINISH`, a held attack waits 5 eligible ticks, then starts whatever block the crosshair hits next (another log, leaves, etc.). Add about 1–4 ticks of margin to the table length (the hand row's rounding tick is already listed). A new hold can spend up to 5 leftover delay ticks from the previous break before progress starts, and waiting idle doesn't spend them. Don't pad every hold by 5: if no delay remains, the extra ticks reach the next block on the crosshair. A hold that ran at least 5 ticks on the block spent any leftover delay, so one repeat of the same hold can finish a short break. But a missing pickup doesn't prove the log is still there, so repeat only where you know the next hit on the ray and accept it, such as looking straight up a trunk from inside its cell when the target isn't the top log; otherwise stop and leave the cut unconfirmed. Clamp to a positive cap. `dig` releases only after its waits return, with no `ensure`, so wrap it with `stop_digging` in your own `ensure`.

Mining uses the selected main-hand item. `place_block_against` also uses the selected slot and doesn't change it. Select the sapling first and reselect the axe after the placement attempt has had time to sync.

## Track progress through inventory deltas

Counts are aggregate. A gain of 1 log shows a pickup; it doesn't tell you which log broke or whether the trunk cell is clear. A sapling decrement shows consumption without telling you which cell was planted. Elapsed ticks tell you neither.

Block drops have a 10-tick pickup delay, and drops from upper logs need to fall into range. After releasing attack, wait at a safe position for a bounded settle window (e.g. up to 20 tick waits) before reading the log delta. If the window ends without the expected change, leave the attempt unconfirmed.

## Recipe for one row

1. Select the axe. Walk to the standing cell beside the trunk.
2. Try cutting the bottom logs from the side with bounded holds. Compare log counts across each hold and settle window.
3. If the counts show progress, attempt the move into the trunk cell with a positive stuck timeout. On `MovementStuck`, abort or skip the row.
4. Aim at the upper logs one at a time, with a bounded hold and settle window for each. Cap attempts at the declared log count for the whole column. If the expected pickup doesn't show by the end of a window, repeat that log's hold once if it isn't the top log (the repeat counts toward the cap); otherwise, or if the repeat also shows nothing, stop and leave the result unconfirmed.
5. Record the sapling count, select the sapling slot, and call `place_block_against(dirt_cell, BlockFace::Top)`. It queues use and returns without waiting.
6. Keep the sapling selected through a bounded inventory sync window, then read its count and reselect the axe. If the count hasn't dropped, leave the replant unconfirmed.
7. Bound every loop, and release held inputs in `ensure`.

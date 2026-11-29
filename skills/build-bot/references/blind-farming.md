# Blind tree rows on the CivMC facade

Use this when the facade exposes no block, entity, or world reads and no mining-time inspection. Work from a declared layout and use your own inventory as the only progress signal: the held tool's durability and item counts. Verify every method below against the pinned facade; if one is missing, say so and don't reach into core.

## Declared layout

The caller supplies each row's coordinates: the standing cell beside the trunk, the trunk cell, the dirt cell under it, and the log count. The script never discovers or validates them. Treat a wrong layout as an unconfirmed result, not something to repair by reading the world.

## Movement

- `move_to` steers x and z only and ignores the target y. Give it flat-ground waypoints.
- Cut the base log and the log above it (base+1) from the side before entering the trunk cell: the bot is two blocks tall, so both must be gone. Attempt entry only after both cuts show a durability drop. That doesn't prove the cell is clear, so `MovementStuck` is still the guard: set a positive stuck timeout, and if `move_to` raises it, abort or skip the row instead of retrying blindly.
- Move one axis at a time between declared cells. To go from one row to the next through the home rows, use axis-aligned waypoints, for example `[(x1, z1), (x1, z_home), (x2, z_home), (x2, z2)]`, and never cut diagonally across a drop. After each `move_to`, check your own position; it can return without arriving. If you are off the expected cell, stop.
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

`dig(ticks)` performs that many tick waits, each of which can time out. After a staged break sends `FINISH`, a held attack waits 5 eligible ticks, then starts whatever block the crosshair hits next (another log, leaves, dirt). That countdown advances only while a mineable block is under the held attack, and waiting idle doesn't spend it. Whatever the rest of the hold leaves unspent carries into the next hold, all 5 ticks when the ray met air after the break, so the next hold makes no progress for up to 5 ticks. Size each hold from the table length (the hand row's rounding tick is already listed):

- After a break that may have left delay pending, where overshoot on the intended ray is safe, budget table length + 5 + 1–4 ticks of margin. Looking straight up a trunk column from inside its cell is safe when the target isn't the top log: the next hit is the column's next log. Give the hold just below the top log exactly 5 ticks of margin past its break, so it spends the new delay on the top log and the top log's own hold starts clean. With a tool that breaks the log in 5 ticks or fewer (a golden axe, or Efficiency or Haste), that margin can cut the top log too; its own hold then shows no drop, so count the column by its log total instead.
- Everywhere else, including where overshoot would hit something you must not break (such as the dirt under a side-cut base), add only 1–4 ticks of margin and rely on the bounded retry. If no delay remains, extra ticks reach the next block on the crosshair. A hold that ran at least 5 ticks on the block spent any leftover delay, so one repeat of the same hold can finish a short break.

A missing durability drop or pickup is the cue to repeat, but only where you know the next hit on the ray and accept it, as in the trunk column above; otherwise stop and leave the cut unconfirmed. Clamp to a positive cap.

Budget attempts as one initial hold per declared log plus a separate small retry cap (for example 2 per column). A retry never spends another log's hold. When the budget runs out, report the column as unconfirmed. `dig` releases only after its waits return, with no `ensure`, so wrap it with `stop_digging` in your own `ensure`.

Mining uses the selected main-hand item. `place_block_against` also uses the selected slot and doesn't change it. Select the sapling first and reselect the axe after the placement attempt has had time to sync.

## Track progress through inventory deltas

Your own inventory is readable, including durability: `bot.main_hand` returns a detached copy of the held item, and `Rosegold::Slot#damage` and `#durability` work on it (check the names at your pinned core). Rosegold doesn't predict durability. The damage arrives in the server's slot update after it processes the break, at least one round trip after the break and with no pickup delay, so it's the fastest break cue you have. It assumes survival mode, a damageable tool without Unbreaking, and a block with nonzero hardness; a bare hand, creative mode, Unbreaking's random skip, or a zero-hardness block shows no drop. It doesn't say which block broke or whether the trunk cell is clear. An axe loses one point per such block broken, so extra damage means it also broke other blocks with nonzero hardness (leaves, dirt) or hit an entity (2 points); swings that break nothing cost nothing. Elapsed ticks tell you nothing.

Use durability as the primary check after each hold: wait a bounded few ticks (for example up to 10) for the damage on the still-selected tool to increase, and stop waiting at the first increase. If the tool breaks, the main hand empties and damage reads 0; handle tool loss or replacement separately, not as a cue. A late update from an earlier hold can fall inside the window, so an increase is a cue, not proof of this hold's break. This replaces waiting out a pickup window before the next action. A missing drop is unconfirmed, not proof that nothing broke: the update may still be in flight. Apply the repeat rule above or leave the cut unconfirmed.

Log and sapling counts are the aggregate check at the end of the row. A gain of 1 log shows a pickup; a sapling decrement shows consumption without telling you which cell was planted. Drops have a 10-tick pickup delay and upper logs need to fall into range, so after the last hold wait at a safe position for a bounded settle window (e.g. up to 20 tick waits) before reading the log delta. A pickup or decrement can also come from an earlier delayed drop. After any retry, mark the row uncertain rather than confirmed. If the window ends without the expected change, leave the attempt unconfirmed.

## Recipe for one row

1. Select the axe. Walk to the standing cell beside the trunk.
2. Cut the base log and base+1 from the side with bounded holds of table length + 1–4 ticks, waiting a bounded few ticks for the axe's durability to drop after each hold.
3. Attempt the move into the trunk cell only after both cuts show a durability drop. The drop doesn't prove the cell is clear; `MovementStuck` is still the guard, so on it abort or skip the row.
4. Aim at the upper logs one at a time, with a bounded hold and a durability check for each. Size each hold by the rule above: + 5 for every log but the top one, and exactly 5 ticks of margin on the log just below the top. Stay within the attempt budget above. If a hold shows no durability drop, repeat it once if it isn't the top log (the repeat comes from the retry cap); otherwise, or if the repeat also shows nothing, stop. If only the top hold showed no drop and the column's earlier holds broke every other log, check the column by its log total (the hold below may have cut the top log); otherwise leave the column unconfirmed.
5. Record the sapling count, select the sapling slot, and call `place_block_against(dirt_cell, BlockFace::Top)`. `BlockFace` is a top-level constant; `Rosegold::BlockFace` doesn't exist. It queues use and returns without waiting.
6. Keep the sapling selected through a bounded inventory sync window, then read its count and reselect the axe. If the count hasn't dropped, leave the replant unconfirmed.
7. Compare log and sapling counts after a bounded settle window; mark the row uncertain if any step was retried.
8. Bound every loop, and release held inputs in `ensure`.

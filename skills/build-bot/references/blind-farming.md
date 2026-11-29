# Blind tree rows on the CivMC facade

Use this when the facade exposes no block, entity, or world reads. See [Bot tips](bot-tips.md) for the general principles behind this recipe. Work from a declared layout and use your own inventory as the only progress signal: the held tool's durability and item counts. Verify every method below against the pinned facade; if one is missing, say so and don't reach into core.

## Declared layout

The caller supplies each row's standing cell beside the trunk, trunk cell, dirt cell, and log count. To use corner aims, the layout must also name the open side beside each trunk (left or right as you face it) and declare clear every cell the side-cut rays can reach past their targets, including the cells beside the base and base+1 and any cells the rays cross below them (for example, a clear drop). The script never discovers or validates the layout. Treat a wrong layout as an unconfirmed result, not something to repair by reading the world.

## Movement

- `move_to` steers x and z only and ignores the target y. Give it flat-ground waypoints.
- Cut the base log and the log above it (base+1) from the side before entering the trunk cell: the bot is two blocks tall, so both must be gone. Attempt entry only after both cuts show a durability drop. That doesn't prove the cell is clear, so `MovementStuck` is still the guard: set a positive stuck timeout, and if `move_to` raises it, abort or skip the row instead of retrying blindly.
- Move one axis at a time between declared cells. To go from one row to the next through the home rows, use axis-aligned waypoints, for example `[(x1, z1), (x1, z_home), (x2, z_home), (x2, z2)]`, and never cut diagonally across a drop. After each `move_to`, check your own position; it can return without arriving. If you are off the expected cell, stop.

## Aim

The held attack hits the first block on the ray, and after a break it can start whatever the ray meets next. Only rely on a long hold when the declared layout and aim leave nothing on that ray within reach except air, the next log of the same trunk, or leaves.

- Side cuts (base and base+1): before each cut, `move_to` the standing `Vec3i` (the column center) and check that `bot.x` and `bot.z` are each within 0.1 block of the center (`x + 0.5`, `z + 0.5`). Re-center or skip the cut if the bot is farther off.
- With a declared clear side, aim on the near face 0.35 block toward that side from face center. Also aim 0.25 block above the base's face center: the eye is 1.62 above your feet, and aiming at mid-height lets the ray leave the side face only 0.02 block above the dirt with a centered stance. The raised aim clears the dirt until the eye is about 0.17 block off center toward the open side. Past the base the ray keeps descending, so the declaration must cover the cells below within reach too (4.5 blocks from the eye in survival by default).
- Upper logs: from inside the trunk cell, set `bot.pitch = -90` and start the hold without an aim point. Looking straight up from the actual eye keeps the ray in the trunk column even when the bot is slightly off-center.

```crystal
def side_cut_point(log : Rosegold::Vec3i, near : BlockFace, open : BlockFace, rise : Float64) : Rosegold::Vec3d
  (near + log) + open.to_vec3d(0.35) + Rosegold::Vec3d.new(0.0, rise, 0.0)
end

base_point = side_cut_point(trunk, near, open, 0.25)
above_point = side_cut_point(trunk + Rosegold::Vec3i.new(0, 1, 0), near, open, 0.0)
```

`near` is the trunk face toward you, `open` the side the layout declares open, and core's `BlockFace#+` gives a face's center as a `Vec3d`. Pass the point to `bot.look_at(point)`, `bot.dig(ticks, point)` or `bot.start_digging(point)`. The facade's `Vec3i` overloads `dig(ticks, block, face)` and `start_digging(block, face)` aim at the face center; verify the overloads at your pinned facade.

## Choose a dig length

On facade versions that have `estimated_break_ticks`, select the tool, then ask per block instead of hard-coding counts, so the hold adapts to the tool, Efficiency and Haste:

```crystal
length = bot.estimated_break_ticks("oak_log", buffer_ticks: 0)
```

Name the block by its bare id, such as `"oak_log"`; an unknown name raises `ArgumentError`. The estimate reads your held main-hand item, your own effects, Aqua Affinity on your own helmet, and the server's block tags. Declare the rest: `on_ground: false` when airborne, `submerged: true` when your eyes are in water, `creative: true` for creative timing. Server attribute modifiers aren't included, so the server can differ. The estimate also skips the Float32 rounding of a held dig's progress, which can add a tick or more on slow breaks (oak by hand: estimate 60, held dig 61). The hold's margin covers that for the table's cases; widen it for slower breaks. A result of 0 means don't dig: for example creative, an unbreakable block, or zero speed. A result of 1 is an instant break (see below). The estimate excludes the post-break delay. `buffer_ticks:` adds to a nonzero estimate, never to 0, and a negative value raises; keep it at 0 and add the margins yourself so the +5 stays separate. Verify the method exists at your pinned facade.

Without the method, compute it from vanilla's rule (it also explains the estimate):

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

Efficiency and Haste shorten this; Mining Fatigue lengthens it. Not standing on the ground makes it 5 times slower, so cut from the ground. Below, "length" means the estimate, or the table value without the method.

### The post-break delay

After a staged break sends `FINISH`, a held attack waits 5 eligible ticks, then on the 6th starts whatever block the ray meets next. The countdown advances only while a mineable block is under the held attack, so a delay left unspent when the ray met air carries into the next hold, which then makes no progress for up to 5 ticks.

An instant break (length 1) sets no delay: a held attack starts the next block on the ray on the next tick. Hold it for one tick with `dig(1, point)` (or `dig(1)` if already aimed). `dig(ticks, ...)` releases only after its tick waits return, each of which can time out, with no `ensure`, so call `stop_digging` in your own `ensure`.

### Stop on wear

Hold until the server reports wear on the still-selected tool, capped at length + 5 + 2–4 ticks so a carried delay can't stall the hold:

```crystal
def hold_until_wear(bot, target : Rosegold::Vec3d?, length : Int32, margin = 3) : Symbol
  tool = bot.main_hand
  return :no_tool if tool.empty?
  baseline = tool.damage
  bot.start_digging(target)
  (length + 5 + margin).times do
    bot.wait_tick
    return :disconnected unless bot.connected?
    held = bot.main_hand
    return :tool_changed if held.empty? || held.item_id_int != tool.item_id_int
    return :worn if held.damage > baseline
  end
  :unconfirmed
ensure
  bot.stop_digging
end
```

`:no_tool` and `:tool_changed` are tool loss or a swap; handle them separately. Releasing at the first increase usually ends the hold before the next block starts. On a laggy connection the cap may overshoot into whatever the ray meets next. The corner aim keeps that overshoot clear of blocks you need only when the layout declares the ray's path clear and the stance check passes.

Without a declared clear side, skip the corner aim: for a staged break, aim at the near face center and hold for the estimate plus 1–4 ticks, accepting a bounded retry if the ray is safe to reuse or an unconfirmed cut otherwise. Use it only on a log you have reason to think still stands; with the log gone, that ray points straight at the block behind it.

A cap reached with no wear is unconfirmed: the block may still stand, Unbreaking may have skipped the damage, or the update is late. Wait a bounded few ticks (for example up to 10) for a late increase, so it doesn't end the next hold early. If there's still no wear, repeat the hold once from the retry cap only if the ray is safe even with the target gone; otherwise leave the cut unconfirmed.

### Budget

Budget attempts as one initial hold per declared log plus a separate small retry cap (for example 2 per column). A retry never spends another log's hold. When the budget runs out, report the column as unconfirmed.

Mining uses the selected main-hand item. `place_block_against` also uses the selected slot and doesn't change it. Select the sapling first and reselect the axe after the placement attempt has had time to sync.

## Track progress through inventory deltas

Your own inventory is readable, including durability: `bot.main_hand` returns a detached copy of the held item, and `Rosegold::Slot#damage` and `#durability` work on it (check the names at your pinned core). Rosegold doesn't predict durability. The damage arrives in the server's slot update after it processes the break, at least one round trip after the break and with no pickup delay, so it's the fastest break cue you have. It assumes survival mode, a damageable tool without Unbreaking, and a block with nonzero hardness; a bare hand, creative mode, Unbreaking's random skip, or a zero-hardness block shows no drop. It doesn't say which block broke or whether the trunk cell is clear. An axe loses one point per such block broken, so extra damage means it also broke other blocks with nonzero hardness (leaves, dirt) or hit an entity (2 points); swings that break nothing cost nothing. Elapsed ticks tell you nothing.

Durability is the primary per-hold check: the stop-on-wear hold uses it as its exit, and the bounded wait after an unconfirmed hold catches a late increase. If the tool breaks, the main hand empties and damage reads 0; handle tool loss or replacement separately, not as a cue. A late update from an earlier hold can arrive during a later hold or window, so an increase is a cue, not proof of this hold's break. This replaces waiting out a pickup window before the next action. A missing drop is unconfirmed, not proof that nothing broke: the update may still be in flight.

Log and sapling counts are the aggregate check at the end of the row. A gain of 1 log shows a pickup; a sapling decrement shows consumption without telling you which cell was planted. Drops have a 10-tick pickup delay and upper logs need to fall into range, so after the last hold wait at a safe position for a bounded settle window (e.g. up to 20 tick waits) before reading the log delta. A pickup or decrement can also come from an earlier delayed drop. After any retry, mark the row uncertain rather than confirmed. If the window ends without the expected change, leave the attempt unconfirmed.

## Recipe for one row

1. Select the axe. Walk to the standing cell beside the trunk.
2. Size each hold with `estimated_break_ticks` (or the table); skip any block where it returns 0. Re-center and check your stance before each side cut. Use the corner aim and stop-on-wear hold for the base and base+1 only with a declared clear side; otherwise use the fixed hold above and check for wear.
3. Attempt the move into the trunk cell only after both cuts show wear. Wear doesn't prove the cell is clear; `MovementStuck` is still the guard, so on it abort or skip the row.
4. Set `bot.pitch = -90` and cut each upper log within the attempt budget above. Use the stop-on-wear cap only where the layout declares what lies above the column (leaves, air or the next log); with anything you must keep overhead within reach, use the fixed hold. For a staged cut, pass `nil` as the target to `hold_until_wear` so it keeps that aim.
5. Record the sapling count, select the sapling slot, and call `place_block_against(dirt_cell, BlockFace::Top)`. `BlockFace` is a top-level constant; `Rosegold::BlockFace` doesn't exist. It queues use and returns without waiting.
6. Keep the sapling selected through a bounded inventory sync window, then read its count and reselect the axe. If the count hasn't dropped, leave the replant unconfirmed.
7. Compare log and sapling counts after a bounded settle window; mark the row uncertain if any step was retried.
8. Bound every loop, and release held inputs in `ensure`.

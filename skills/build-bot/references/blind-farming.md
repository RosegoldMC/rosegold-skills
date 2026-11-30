# Blind work on the CivMC facade

Work from a declared layout and only use observations the facade allows, such as your own position and inventory. Verify methods at the pin. If one is missing, say so and don't reach into core.

## Signatures (verify at the pin)

- `bot.move_to(x, z, stuck_timeout_ticks)` steers x and z only and can return without arriving. It raises `Rosegold::Physics::MovementStuck` if stuck; `move_to_cell` converts that to `false`. `bot.x`, `bot.z`, `bot.wait_tick`.
- `bot.dig(ticks, Vec3i, ::BlockFace)`, `bot.start_digging(Vec3i, ::BlockFace)`, `bot.stop_digging`. Faces are `::BlockFace::{Top, Bottom, North, South, East, West}`, not `Rosegold::BlockFace`.
- `bot.main_hand` is a detached copy: `.empty?`, `.damage`, `.item_id_int`. `bot.inventory.pick!(id)`, `bot.inventory.count(id)`.
- `bot.place_block_against(Vec3i, ::BlockFace::Top)` waits for the aim, then queues use of the selected slot (no wait for placement confirmation).
- `bot.estimated_break_ticks("oak_log", buffer_ticks: 0)` takes a bare block id and raises `ArgumentError` for an unknown one. Assumes grounded and dry unless told otherwise, excluding server attribute modifiers and the post-break delay.
- Crystal: `JSON::Any#as_i`, not `as_i32`; `sleep(n.seconds)`; no `Int32#between?`; don't name a top-level method `select`.

## Preferred helpers (rosegold-civmc 0.4.0, on main until tagged)

- `bot.dig_until_wear(block : Vec3i, face = nil, *, block_name : String? = nil, cap_ticks : Int32? = nil, late_ticks = 10, on_ground = true, submerged = false) : DigCue` releases at the first wear (given `block_name`, wear before the estimate while staged is treated as stale), on tool change or disconnect, or at the cap. It also releases when core isn't staging `block`, for example on a finish, an instant break, a miss, or another block or entity in the way. With no cue yet, it polls `late_ticks` more for late wear. Core can still start another block on the release tick, and a release doesn't cancel a press already queued. Pass a positive cap or give `block_name` to size it as below (a `block_name` estimated at 0 returns `NotDiggable` even with a cap); declare `on_ground` and `submerged` when they differ from the defaults. Handle all cues: `Worn`, `Unconfirmed`, `NotDiggable`, `NoTool`, `ToolChanged`, `Disconnected`. It needs a damageable main-hand item; for a diggable target a bare hand returns `NoTool`.
- `bot.move_to_cell(x : Int, z : Int, stuck_timeout_ticks = 60, tolerance = 0.1) : Bool` checks that horizontal distance to the cell center is within tolerance and the feet ended no more than 0.5 below the start. A stuck move returns `false`. No overall deadline: the timeout counts consecutive stuck ticks.

## Movement

Move one axis at a time through declared cells and check arrival after each leg. Stop, back off or skip on `false`. The bot is two blocks tall: clear its feet and head cells before stepping in.

## Aim

Check the eye ray against the layout before and after the break. From an adjacent cell, aiming at the center of a side face at foot level sends the ray into the block beneath the target once it's gone. Use the helper's early release, or a hold that can't outlast the break. If the release tick could still hit something you need, pick a stance and aim that the layout makes safe. A block above you is usually easiest from below: step into its cleared column and aim at Bottom faces from the center, keeping the ray in the column. Don't cut off-path blocks, leaves included, to reach a target; change stance.

## Dig length

Per tick progress is tool speed / hardness / divisor. The divisor is 30, or 100 if the block needs a tool you lack. Estimate ticks as ceil(1 / progress). Oak log, hardness 2, grounded and dry, no enchants:

| Tool | Ticks |
|---|---|
| Hand | 60 |
| Iron axe | 10 |
| Diamond axe | 8 |

Float32 accumulation can add a tick on slow breaks (61 by hand here). Use `estimated_break_ticks` after selecting the tool.

A staged finish leaves a 5-eligible-tick delay that can carry into the next hold. For a default cap, 0 means don't dig, 1 means hold for one tick, and otherwise use estimate + 5 + 3.

`dig(ticks, ...)` has no `ensure`, so call `stop_digging` in your own `ensure`.

## Progress through inventory

Bound every dig and placement by time. `dig_until_wear` polls for you; poll your own waits each tick and end them when the cue arrives, never a fixed sleep. Wear can be late, come from another hit, or be skipped by Unbreaking, so it never identifies a block or confirms a break.

Give drops a bounded window to fall and become collectable before comparing counts. Counts show aggregate progress and can't confirm a cell. No gain after the window suggests the block may still stand: retry only under the [capped retry rule](../SKILL.md#blind-bots); otherwise leave the cut unconfirmed and carry on.

Let a tick pass after any dig before placing, including right after `dig_until_wear` returns: a use tap is dropped during a staged dig. Select the item, place, poll up to a few ticks for its count to drop, then reselect the tool.

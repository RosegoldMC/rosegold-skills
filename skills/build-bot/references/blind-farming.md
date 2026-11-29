# Blind work on the CivMC facade

Work from a declared layout and only use observations the facade allows, such as your own position and inventory. Verify methods at the pin. If one is missing, say so and don't reach into core.

## Signatures (verify at the pin)

- `bot.move_to(x, z, stuck_timeout_ticks)` steers x and z only and can return without arriving. It raises `Rosegold::Physics::MovementStuck` if stuck; `move_to_cell` converts that to `false`. `bot.x`, `bot.z`, `bot.wait_tick`.
- `bot.dig(ticks, Vec3i, ::BlockFace)`, `bot.start_digging(Vec3i, ::BlockFace)`, `bot.stop_digging`. Faces are `::BlockFace::{Top, Bottom, North, South, East, West}`; `Rosegold::BlockFace` doesn't exist.
- `bot.main_hand` is a detached copy: `.empty?`, `.damage`, `.item_id_int`. `bot.inventory.pick!(id)`, `bot.inventory.count(id)`.
- `bot.place_block_against(Vec3i, ::BlockFace::Top)` waits for the aim and queues a use on the selected slot without waiting for placement confirmation.
- `bot.estimated_break_ticks("oak_log", buffer_ticks: 0)` takes a bare block id and raises `ArgumentError` for an unknown one. It assumes grounded and dry unless declared otherwise, and excludes server attribute modifiers and the post-break delay.
- Crystal: `JSON::Any#as_i`, not `as_i32`; `sleep(n.seconds)`; no `Int32#between?`; don't name a top-level method `select`.

## Preferred helpers (rosegold-civmc 0.4.0, on main until tagged)

- `bot.dig_until_wear(block : Vec3i, face = nil, *, block_name : String? = nil, cap_ticks : Int32? = nil, late_ticks = 10, on_ground = true, submerged = false) : DigCue` releases at the first wear, on tool change or disconnect, or at the cap. It also releases when core isn't staging `block`, for example on a finish, an instant break, a miss, or another block or entity in the way. It doesn't wait for server confirmation; it polls for up to `late_ticks` after release for late wear if no cue has arrived. Core can still start another block on the release tick, and a release doesn't cancel a press already queued (a tool change during the aim still sends one). Pass a positive cap or give `block_name` to size it as below (a `block_name` estimated at 0 returns `NotDiggable` even with a cap); declare `on_ground` and `submerged` when they differ from the defaults. Handle all cues: `Worn`, `Unconfirmed`, `NotDiggable`, `NoTool`, `ToolChanged`, `Disconnected`. It needs a damageable main-hand item; for a diggable target a bare hand returns `NoTool`.
- `bot.move_to_cell(x : Int, z : Int, stuck_timeout_ticks = 60, tolerance = 0.1) : Bool` checks that horizontal distance to the cell center is within tolerance and the feet ended no more than 0.5 below the start. A stuck move returns `false`. Neither `move_to_cell` nor `stuck_timeout_ticks` gives an overall deadline: the timeout counts consecutive stuck ticks.

## Movement

Move one axis at a time through declared cells and check arrival after each leg. Stop, back off or skip on `false`. Clear obstructions at feet and head height before stepping into a cell.

## Aim

Check the eye ray against the layout both before and after the break. From an adjacent cell, aiming at the center of a side face at foot level sends the ray into the block beneath the target once it's gone. Use the helper's early release for a staged break, or a hold that can't outlast the break. If the release tick could still hit something you need, pick a stance and aim that the layout makes safe. For a block directly above, aim at its Bottom face from the center of the column to keep the ray in that column.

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

An increase in `bot.main_hand.damage` is a cue. It can come from an entity hit or a late update for an earlier hold and never identifies a block. Extra damage is ambiguous too. The block may still stand, Unbreaking may have skipped the wear, or the update may be late. Leave a cut with no wear unconfirmed.

Don't lengthen or repeat a hold on missing wear alone. Allow at most one capped retry, only if a later observation (failed arrival, missing count) suggests the block may still stand and the ray is safe with the target gone.

Wait a bounded window for pickups before comparing item counts; drops take time to fall and become collectable. Counts show aggregate progress and can't confirm a particular cell.

Let a tick pass after any dig before placing, including right after `dig_until_wear` returns: a use tap is dropped during a staged dig. Select the item, place, wait a bounded few ticks for its count to drop, then reselect the tool. If the count didn't drop, leave placement unconfirmed.

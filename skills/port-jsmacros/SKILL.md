---
name: port-jsmacros
description: Port a JavaScript or JRuby JsMacros Minecraft script to a Crystal Rosegold bot. Use when asked to convert or migrate JsMacros, WagYourTail macros, keyBind holds, Client.waitTick, Player.getPlayer, or their JRuby equivalents into Rosegold. Read the source macro without executing it.
---

# Port a JsMacros script to Rosegold

Read the macro and any required helpers as source text. Work from a behavior description if that is all the user wants ported; ask for source only when a necessary behavior is missing. Find the target server and the consuming project's `require` lines, `shard.yml`, `shard.lock`, and installed library. Follow the server facade if the project uses one. A missing facade checkout is a verification gap. It does not authorize an unrestricted-core draft or a substitute method the facade doesn't expose. Use the [Rosegold idiom guide](https://github.com/RosegoldMC/rosegold.cr/blob/main/guide/idioms.md) as an index. Some examples describe a newer core than the consuming project.

For a CivMC port, start from [the facade's migration guide](https://github.com/RosegoldMC/civmc.cr/blob/main/MIGRATION.md). For example, `rosegold-civmc` v0.2.1 exposes `Rosegold::CivMC::Bot`, `start_digging`, `stop_digging`, `connected?` and `wait_tick`. Its `wait_tick` returns `Nil`, so do not use it as a Boolean check for a tick. It exposes neither `block_at` (even at a configured coordinate) nor `estimated_break_ticks`. If the macro's next step depends on seeing air, leave the outcome unconfirmed and omit that conditional advance; use a different workflow only if its inputs and outcome work under the target rules.

## Translate behavior

1. Identify the macro's goal, readiness conditions, inputs, waits, events, exit paths, observations, and what it treats as success. Preserve the human-facing behavior and failure handling. Replace literal routes, account details, and server-specific defaults with configuration when making a general example.
2. Map forward and direction holds to supported movement controls or short `move_to` segments. Check the actual position and handle stuck movement. Do not pretend the framework plans a route. Map `Client.waitTick` or `wait_tick` to the pinned tick API, not a wall-clock assumption.
3. Keep taps and holds distinct. A `key.attack` hold maps to `start_digging`, a bounded wait, and `stop_digging` in `ensure`. A dig hold continues past the first break to whatever the crosshair hits next, and the release lands on the next tick, so keep the wait short and never rely on the hold ending itself. Do the equivalent for a held use key. A tap maps to `attack` or `use_hand`, as appropriate. Confirm any hand-selection or same-tick ordering behavior in the installed version. Do not replace held input with direct mining packets. Release controls on errors and cancellation as well as normal exits.
4. Inventory clicks, screen readiness, and item checks should use the public menu and inventory operations at that revision. Where an event confirms an action, subscribe before acting, match the relevant content, wait with a bound, and remove temporary handlers. Treat an unrelated event, a timeout, and a confirmed outcome differently.
5. Mark operators' decisions that do not translate. If a macro depends on a client mod, block/entity observation, or other input the target facade excludes, identify the missing behavior. Use a permitted input such as an operator-configured target when it meets the goal. Don't recover the excluded signal through timing, raw packets, another client, or a different import. Report any remaining feature gap.

## Hand back the port

Separate the new Crystal entrypoint, required configuration, and behavior differences. Check errors, stops, and resumed sessions as well as the normal path. Type-check with the resolved dependency if available. Do not run the source macro, launch the bot, or connect to a server during translation. State what was checked and what could not be verified.

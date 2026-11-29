---
name: build-bot
description: Build or improve a Minecraft bot in Crystal with Rosegold. Use when the user wants a new Rosegold script or help implementing its movement, mining, events, inventory, containers, or session lifecycle. For an existing JsMacros port, use port-jsmacros; for a final review against server rules, use audit-bot-legality.
---

# Build a Rosegold bot

## Pick the API first

1. Find out where the bot will run and what it needs to do. Check the project configuration before asking. For a new local example, use a test server the operator controls. For a named server, don't assume it allows every core capability.
2. Read `shard.yml`, `shard.lock` and the entrypoint's `require` lines. Check the installed source in `lib/`, including the resolved core and facade if any. For a missing dependency, say which revision you can verify and what remains unverified. Don't silently change the pin.
3. For CivMC, use `require "rosegold-civmc"` and `Rosegold::CivMC::Bot`. Read the facade's agent guide (the installed copy at `lib/rosegold-civmc/guide/agents.md` first, then [GitHub main](https://github.com/RosegoldMC/civmc.cr/blob/main/guide/agents.md) as a fallback), its [bot legality checklist](https://github.com/RosegoldMC/civmc.cr/blob/main/guide/bot-legality.md), then the [migration guide](https://github.com/RosegoldMC/civmc.cr/blob/main/MIGRATION.md). Verify the exact methods it delegates; don't fall back to core internals for an omitted operation. For unrestricted core work, use the [core agent guide](https://github.com/RosegoldMC/rosegold.cr/blob/main/guide/agents.md) and the [Bot reference](https://rosegoldmc.github.io/rosegold.cr/Rosegold/Bot.html) as indexes, then confirm signatures at the pin.

## Write the smallest working script

- Own the session. For a manually managed bot, `join_game` waits for spawn; disconnect in `ensure`. Use `Bot.run` for reconnects only if the pinned API provides it, and initialize script state inside each session. Reconnecting doesn't make replay safe.
- Use public actions. Movement is straight-line, so give it reachable waypoints and handle a stuck move. Use tick waits for game actions, and bound scripts that wait for state. Event callbacks run synchronously in the emitting fiber; put work that waits in a separate fiber and prevent duplicate workers.
- Hold inputs with public start and stop methods and release in `ensure`. A tap queues an input; a held use or attack continues across ticks. Check the installed revision for release and tap order. Let Rosegold handle the mining lifecycle.
- On core revisions that expose it, `bot.estimated_break_ticks("deepslate", buffer_ticks: 0)` estimates ticks for the named block using the current tool and mining modifiers. It does not identify the target or confirm a break. If asked to hold for the estimate, use it as the loop limit (clamped to a positive caller-provided cap) in a `start_digging`/`ensure`/`stop_digging` sequence. Run short callbacks between tick waits. A blocking callback cannot be preempted by that loop, and a tick wait may time out. Do not just compute the estimate and then hold for an unbounded callback.
- Where the facade offers no world reads (CivMC), work from a declared layout and read [Bot tips](references/bot-tips.md). For [tree rows](references/blind-farming.md), use corner aims and holds capped at the estimate plus the post-break delay and a small margin only when the layout names the open side for each row, declares the side-cut rays clear within reach, and the stance check passes. Release at the first wear on the held tool (which doesn't prove which block broke). Without a declared clear side, aim at the near face center for staged breaks and use a fixed hold of the estimate plus 1–4 ticks, accepting a bounded retry if the ray is safe to reuse or an unconfirmed cut otherwise.
- Never mark a particular block mined from elapsed ticks, a pickup, durability loss, or a packet acknowledgement alone. If permitted, verify the known target using a fresh received-state read; distinguish unknown or unloaded state from air. If no permitted observation establishes the result, keep it unconfirmed.
- Use supported menu helpers and check what their return values mean. A menu-observed count is different from a confirmed transfer. Recheck state after a timeout before repeating an action that may have happened.
- Keep hosts, routes, and secrets out of example code. Use explicit configuration and do not run on a public server as part of the build. If you add a spectator listener for a local test, keep it on loopback; it does not authenticate viewers.

## Verify and hand back

Type-check against the installed pin, for example `crystal build --no-codegen path/to/bot.cr` from the bot project. Run existing offline checks when appropriate. Don't connect a bot, sign in, or run server integration tests without authorization for the specific target. Report the selected API and revision, results checked, and any unknowns. For server-rule decisions, point the operator to a separate audit of the finished code and intended use.

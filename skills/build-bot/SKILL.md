---
name: build-bot
description: Build or improve a Minecraft bot in Crystal with Rosegold. Use when the user wants a new Rosegold script or help implementing its movement, mining, events, inventory, containers, or session lifecycle. For an existing JsMacros port, use port-jsmacros; for a final review against server rules, use audit-bot-legality.
---

# Build a Rosegold bot

## Pick the API first

1. Find out where the bot will run and what it needs to do; check the project configuration before asking. For a named server, don't assume it allows every core capability.
2. Read `shard.yml`, `shard.lock` and the entrypoint's `require` lines, then the installed source in `lib/`. For a missing dependency, say which revision you can verify and what remains unverified. Don't change the pin silently.
3. For CivMC, use `require "rosegold-civmc"` and `Rosegold::CivMC::Bot`, and read the installed `lib/rosegold-civmc/guide/agents.md`. Use only what the facade delegates; don't reach into core for an omitted operation. For core work, use the [core agent guide](https://github.com/RosegoldMC/rosegold.cr/blob/main/guide/agents.md).

## Write the smallest working script

- Own the session: `join_game` waits for spawn, and `disconnect` goes in `ensure`. Use `Bot.run` for reconnects only if the pin has it; initialize state inside each session.
- Use the public start and stop methods and release held inputs in `ensure`. A tap queues one input; a hold continues across ticks.
- Event callbacks run synchronously and a tick-loop bound cannot preempt them. Spawn work that waits.
- In core, use the public `estimated_break_ticks` (it defaults to `buffer_ticks: 10` and reads live state, so the blind cap rule below does not carry over). After a timeout, recheck state before repeating an action that may have happened.
- Keep spectate and viewer servers on loopback. The core spectate server does not authenticate viewers.
- Keep hosts, routes and secrets out of example code. Don't run on a public server as part of the build.

## Blind bots

Where the facade has no world reads (CivMC), read [blind-farming](references/blind-farming.md) and follow these:

- Work from a declared layout: the cells you stand in, target and rely on being clear. Never read or repair the world to fix a wrong layout; report it unconfirmed.
- Check the attack ray against the layout: any block in front of the target, leaves included, takes the hit, and once the target is gone the ray can hit whatever is behind or beneath it.
- Size the cap from the current tool's break estimate: 0 means don't dig, 1 means a one-tick hold, otherwise use estimate + 5 (post-break delay) + 3.
- Bound waits, holds and loops. Move one axis at a time between known-clear cells and check arrival; a move can return without arriving.
- Wear is a cue. It can come from an entity hit or a late update for an earlier hold, and never identifies a block. No wear proves nothing; leave the cut unconfirmed. Don't mark a block mined from elapsed ticks, a pickup or an acknowledgement alone.
- Don't lengthen or repeat a hold on missing wear alone. Allow at most one capped retry, only if a later observation (failed arrival, no gain after the pickup window) suggests the block may still stand. Retry from a new stance or aim whose ray, per the layout, is clear and safe once the target is gone; never the same aim.

## Verify and hand back

Type-check against the installed pin (`crystal build --no-codegen path/to/bot.cr`). Don't connect, sign in, or run server tests without authorization for that target. Report the API and revision, what you checked, and any unknowns. Point server-rule questions to a separate audit.

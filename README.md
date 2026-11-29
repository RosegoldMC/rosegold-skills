# Rosegold Skills

**Early preview (0.1.4).** Three agent skills for writing Minecraft bots in Crystal with [Rosegold](https://github.com/RosegoldMC/rosegold.cr). Use them to start a bot, port a macro, or check an existing script before running it. The skills have had a few synthetic tests; review generated code and check the current server rules before running a bot.

## Install in Claude Code

From Claude Code in your bot project:

```text
/plugin install rosegold-skills --marketplace RosegoldMC/rosegold-skills
```

| Skill | Try asking |
| --- | --- |
| `/rosegold-skills:build-bot` | Write a bot that joins my local server, prints its position, and disconnects. |
| `/rosegold-skills:port-jsmacros` | Port `mine.js` to the Rosegold API my project already uses. |
| `/rosegold-skills:audit-bot-legality` | Review this bot for CivMC before I run it. Cite the rules and the code. |

The plugin adds instructions only. It has no hooks, servers, or startup jobs. The audit reads the bot and reports findings; it doesn't run or fix the bot. A clean report covers the code and rules reviewed. It does not imply staff approval.

For a different agent that supports [Agent Skills](https://agentskills.io/), use the individual folders under [`skills/`](skills/), including their reference files. The Claude Code manifest is separate from the skills. Other platforms may use a different install path.

## References

Rosegold's [Bot reference](https://rosegoldmc.github.io/rosegold.cr/Rosegold/Bot.html) and [agent guide](https://github.com/RosegoldMC/rosegold.cr/blob/main/guide/agents.md) describe the core. Check your installed revision before copying a recipe. For CivMC, start with [the facade](https://github.com/RosegoldMC/civmc.cr) and its [bot legality checklist](https://github.com/RosegoldMC/civmc.cr/blob/main/guide/bot-legality.md). Get the current rules from the server; the checklist is based on a dated snapshot.

To try a local checkout without installing it, start Claude Code from your bot project with `claude --plugin-dir /path/to/rosegold-skills`.

`evals/evals.json` holds prompts and expected behaviors in the skill-creator format. Its cases are graded by running each prompt with the plugin loaded and checking the answer against its expectations.

From the skills checkout, validate with `claude plugin validate --strict .claude-plugin/plugin.json` and `claude plugin validate --strict .claude-plugin/marketplace.json`.

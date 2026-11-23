# Bot review checklist

Use the target server's actual rules. These are questions to trace, not a second rulebook.

| Area | What to look for |
| --- | --- |
| Observation | Record what the script and its helpers read and how the values affect decisions. Check indirect sources, client mods, spectator output, event payloads and nested menu fields as well as named APIs. A human-viewer exception may not extend to a script. Separate state Rosegold uses internally to model vanilla actions from observations the script can read or use. The internal read alone does not establish a script observation. |
| Actions | Verify that the bot uses ordinary movement, reach, occlusion, use and held attack. Look for direct packets, fallback paths, custom cadence, and combat assistance. Determine if the rule applies to what the code does, not just the library name. |
| Mining | Trace how a hold starts and ends. A timer can bound a hold; it cannot establish the target or mark it broken. Let the interaction layer handle mining actions. Check what happens when the world changes or input is interrupted. |
| Results and retries | Find what counts as a confirmed result. Acknowledgements, pickups, durability changes and timed waits do not prove a particular block was mined. Timeout or disconnect does not prove an action failed. Check conditions before replay. |
| Operator responsibilities | Check the intended accounts, hosting, supervision, interaction with other players and other relevant rule sections. If only the operator or staff can answer, say so. |
| Evidence | List current first-party rules, dated snapshots, source reads, test results and any unverifiable paths separately. A passing build or an available facade method cannot clear a rule question. |

A script that times a held attack using a configured block assumption and then records a break has a confirmation bug. That fact alone does not prove a server rule conflict. If the same script sends a fixed finish action itself, examine the actual rule on non-vanilla mining and cite the call site; do not run the workflow to prove the concern.

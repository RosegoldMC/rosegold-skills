# Bot tips

- **Aim so overshoot is harmless.** For an attack or use hold, choose an aim whose ray past the target can reach only air or something you're fine with affecting. Keep blocks you need out of that path; aim fixes what timing can't.
- **Declare what's safe.** When the bot can't read its surroundings, put the safe directions and any cells you rely on being clear in the layout.
- **Size actions from the API.** Use estimates the API exposes, such as `estimated_break_ticks`, so a hold adapts to the current tool and effects instead of using a hard-coded tick count.
- **Stop on the earliest permitted cue.** Release at the first allowed sign of progress, such as tool wear or an inventory change. Cap the hold to account for known delays and leave it unconfirmed if no cue arrives.
- **Know what the cue tells you.** Inventory changes can arrive a server round trip or more later. They tell you something happened, without identifying which block was affected.
- **Check your stance.** Re-center and check your own position before an action that depends on where you're standing.
- **Bound waits, holds, and loops.** Give each a cap and release held inputs in `ensure`.
- **Don't guess.** Retry within a separate cap or report the result as unconfirmed.

---
name: play-test-spell
description: Use when the user invokes "play test spell" to try a game interaction. Skip quoted examples and ordinary test or build requests without the cue.
---

# Play test spell

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "keep cooking", load `cook`. For "show proof", load `show-proof`.

Run the requested interaction at least once in the game or build the user actually uses. Follow its normal launch path, controls and settings. Replay the steps in order, keeping the player state, input state and world coordinates distinct. Carry each result into the next step. Check the state immediately before and after each input transition, then verify the visible outcome.

If a fix is in scope, repeat the same sequence on the final build. Report the build or module, action sequence, expected and observed states, and any runtime errors.

If the game is unavailable or outside your permissions, say so and leave in-game behavior unverified. Run the supplied module in its intended runtime if possible. Import it or compile the original source directly. You may simulate inputs and stub missing dependencies, but never rewrite the behavior under test. Identify this as a module check and show the command and results.

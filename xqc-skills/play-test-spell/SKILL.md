---
name: play-test-spell
description: Use when the user invokes "play test spell" to try a game interaction. Skip quoted examples and ordinary test or build requests without the cue.
---

# Play test spell

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "keep cooking", load `cook`. For "show proof", load `show-proof`.

Run the requested interaction in the game when permitted. Otherwise exercise the actual game module through a test harness. Import the supplied source or compile it directly. You can simulate inputs and stub dependencies, but never replace the logic under test with a rewritten copy.

Compare the expected and observed state at each relevant step. Report the actual command or interaction, the module or build used, the inputs and the outcome. Distinguish a module test from an in-game test. If you cannot execute the real implementation, state what blocked it and leave the behavior unverified.

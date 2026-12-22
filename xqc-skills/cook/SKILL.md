---
name: cook
description: Use when the user directs you to "cook", "get cooking", "keep cooking", "giga cook" or "super mega ultra cook" on a task, including a follow-up. Skip food preparation, quoted phrases, "I overcooked" and routine implementation without a cue.
---

# Cook

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "play test spell", load `play-test-spell`. For "show proof", load `show-proof`.

Work on the requested change. For "keep cooking", resume the unfinished work and honor any corrections.

Run the actual implementation you changed. Use the real entry point or import the delivered module in a test. You may stub external dependencies, but exercise the production handler or function. A copied implementation, a source-text match or a successful build cannot establish that the behavior works.

For "giga cook" or "super mega ultra cook", exercise the full requested flow and its most likely failure path. Fix issues within scope and rerun the affected path. Report the command, the code it exercised and the observed result. If execution is blocked, name the blocker and leave the behavior unverified.

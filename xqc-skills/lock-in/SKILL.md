---
name: lock-in
description: Use when the user says "lock in" as a command to focus on the current problem. Skip literal locking, fixed prices, quotes and routine debugging without the cue.
---

# Lock in

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For "cook" or "get cooking", load `cook`. For "play test spell", load `play-test-spell`. For "show proof", load `show-proof`.

State the expected behavior and the observed failure in concrete terms. Pick the quickest check that distinguishes them and run it. Use that result to guide the requested work, then repeat the check before claiming a fix.

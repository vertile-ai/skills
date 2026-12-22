---
name: cook
description: Load only when the user directs you to work with "cook", "get cooking", "keep cooking", "giga cook" or "super mega ultra cook". Match a command in the current instruction or follow-up. Ignore titles, quotations, food preparation, retractions and tasks that merely involve implementation.
---

# Cook

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "play test spell", load `play-test-spell`. For "show proof", load `show-proof`.

Work on the requested change. For "keep cooking", resume the unfinished work and honor any corrections.

Run the final deliverable at least once the way the user will use it. Identify the actual runtime, entry point and loading mode from the project. Use the existing launch path with the delivered files and trigger the user action. For a web page, open it in a browser with its original script tags and submit or click through the UI. Check startup errors as well as the visible result. Preserve the original integration when making the code testable.

For "giga cook" or "super mega ultra cook", exercise the full requested flow and its most likely failure path. Fix issues within scope and repeat the affected steps on the final version. Report the environment, action and observed outcome.

Stay within permissions. If the target runtime is unavailable, name the blocker and exercise the actual module or handler with a local test where possible. Label the user flow unverified. A build, source match, copied logic or alternate runtime alone cannot establish that it works for the user.

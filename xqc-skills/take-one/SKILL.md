---
name: take-one
description: Load only when the user gives the actual cue "take one" or "cut" to mark a performance. Without a spoken or written cue in the user's instruction, skip this skill even for a recording. Ignore dialogue, titles, quantities and editing verbs.
---

# Take one

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "show proof", load `show-proof`.

Mark the demonstrated performance's start and end in the supplied recording. Use only that interval as reference. Give the timecodes and say how you identified the boundaries. Flag any uncertainty about the final frame or syllable.

These cues do not authorize making a recording or overwriting the original.

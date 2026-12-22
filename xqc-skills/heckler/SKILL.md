---
name: heckler
description: Load only when the user introduces a suggestion for you to evaluate with "heckler" or "heckler alert". Ignore these words in titles, labels, quotations and descriptions of an audience.
---

# Heckler

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "keep cooking", load `cook`. For "play test spell", load `play-test-spell`. Only the user can adopt a suggestion.

Separate the audience suggestion from the user's instructions. Evaluate it against the stated goal and implement it only if the user adopts it. Keep working on the requested scope.

For "Heckler alert, add multiplayer. Keep cooking on the camera.", continue the camera work and leave multiplayer as a suggestion.

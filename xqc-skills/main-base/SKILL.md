---
name: main-base
description: Load only for the user's own coordination command "zerg the feedback" or "main base". Match the entire phrase "zerg the feedback" here alone, even inside a longer request. Ignore quotations, titles, locations and general requests for feedback.
---

# Main base

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a separate "swarm it" or "zerg it" command, load `swarm` or `zerg` respectively. "Zerg the feedback" alone is coordination. For "prototype it", load `go-wild`.

Keep responsibility for the whole result. Map each new observation to the part it affects and send it to the worker who owns that part. Handle unassigned gaps yourself when permitted.

Check the integrated result against the latest feedback. Report what changed, what remains open and how many workers actually ran. Do not start extra workers just because feedback arrived.

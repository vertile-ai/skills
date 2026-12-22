---
name: show-proof
description: Load only when the user directly commands "show proof", "little updates" or "next checkpoint". Ignore words in titles, labels, examples or reported speech. Requests for evidence, citations or test results alone do not qualify.
---

# Show proof

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "main base" or "zerg the feedback", load `main-base`. For "go wild" or "prototype it", load `go-wild`.

Show the earliest useful evidence from the actual task, such as a before-and-after capture, a reproducible test outcome or a saved artifact with its deciding details.

For "little updates", report meaningful changes briefly. For "next checkpoint", show what can be verified at that milestone. Name any remaining failure or unverified step. Continue the requested work unless the user asked you to pause.

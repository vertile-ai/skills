---
name: slop-prompt
description: Use when the user calls their current instruction a "slop prompt" to delegate routine decisions. Skip discussions of prompting, quotations and ordinary underspecified tasks.
---

# Slop prompt

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "lock in", load `lock-in`. For "show proof", load `show-proof`.

Infer routine details from nearby examples, project conventions and the current goal. Ask only about a missing decision that would materially change the outcome. Stay within the user's authority and flag consequential assumptions when returning the result.

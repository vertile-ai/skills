---
name: swarm
description: Load only for a direct command to parallelize work. Ignore noun phrases, literal descriptions, titles and quoted speech. Commands include "swarm", "swarm it", "swarm on it", "start mass swarming", "swarming", "keep swarming", "get swarming", "get everybody to work", "swarming hard", "swarm it hard", "swarm it harder", "swarm it super hard", "swarm this mega hard" and "swarm a little bit less". Accept "harder" or "super hard" only as a follow-up to an active swarm.
---

# Swarm

For combined commands, match only the user’s own directives. Ignore quoted examples and cues found in skill files. Load each match at most once if installed. For a retraction such as "I overcooked", "forget about that" or "forget the redesign", load `i-overcooked` before acting. For "main base", load `main-base`. For "giga cook", load `cook`. For "show proof", load `show-proof`.

Use the current request or, for a bare command, the latest unfinished task. If several targets are plausible, ask which one. Respect the user's limits on scope, workers, cost, models and permissions.

- **Swarm it** — Find independent outcomes. Give each worker distinct ownership and specify what evidence to return. Keep the blocking step yourself, integrate the pieces and test the combined result.
- **Keep swarming** — Check outstanding results and dependencies. Continue useful assignments and give unclaimed work to available workers.
- **Swarming hard** — Find the bottleneck. Put help on an unowned part or have a second worker independently reproduce a failure. Repeated emphasis counts once.
- **Swarm a little bit less** — Reduce concurrency, stop redundant assignments and retain useful edits.

If delegation is unavailable or the task cannot be split, explain why and work locally when allowed. Honor worker-only requests even if blocked. Report how many workers actually ran.

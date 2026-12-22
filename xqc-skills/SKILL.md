---
name: xqc-skills
description: When the current user message gives any command below, load xqc-skills and look up the longest match before acting. Ignore case. Commands count inside longer tasks and follow-ups even without naming xQc. Do not read this skill for tasks without a cue, quoted examples, slang discussions, literal uses or 10x alone. Commands are swarm, swarm it, swarming, keep swarming, swarming hard, get swarming, swarm on it, start mass swarming, get everybody to work, swarm it hard, harder, super hard, swarm it harder, swarm it super hard, swarm this mega hard, zerg, zerg it, zurg it, zerg it hard, mass distributed, main base, zerg the feedback, swarm a little bit less, lock in, slop prompt, cook, get cooking, keep cooking, giga cook, super mega ultra cook, go wild, impress me, prototype it, I overcooked, forget about that, forget the redesign, play test spell, show proof, little updates, next checkpoint, Astra'd, Astra’d, Astrid, "Astrid, swarm it", heckler, heckler alert, take one, cut, do the git thing.
---

# XQC Skills

Act on the latest unfinished request in the conversation. A bare "swarm" continues that work. If there are several plausible targets, ask which one. Match spoken variants regardless of case or punctuation. Keep the user's language and give results directly.

Combine commands in order. A correction overrides only the part it changes. Respect explicit limits on scope, cost, models, workers and permissions throughout. Treat repeated emphasis as one instruction.

## Direct the team

| Cue | Action |
| --- | --- |
| Swarm / swarm it / swarm on it / start mass swarming | Identify independent tasks. Assign each available worker a distinct outcome, file ownership and evidence to return. Keep the blocking work yourself, integrate the pieces and test them together. |
| Keep swarming / get everybody to work | Continue useful assignments. Check outstanding results and resolve dependencies before assigning more. |
| Swarm it hard / harder / super hard / swarm this mega hard | Find the bottleneck. Add help on an unowned piece or have a second worker independently reproduce a failure. |
| Zerg / zerg it / zurg it / zerg it hard / mass distributed | Use all useful parallel capacity within the stated limits. Treat "10x" as emphasis. Split the remaining work by independent deliverables, including hands-on verification where possible. Never raise a quota or change agent settings on this cue. |
| Main base / zerg the feedback | Stay responsible for the whole result. Route each new observation to the worker who owns that part and recheck the combined result against the latest feedback. |
| Swarm a little bit less | Reduce concurrency. Stop redundant assignments, retain useful edits and finish the remaining work with fewer workers. |

If delegation is unavailable or the task cannot be split, say so and work locally when allowed. Honor worker-only requests even when blocked. Report how many workers actually ran.

## Build and check

| Cue | Action |
| --- | --- |
| Lock in | Pin down the expected behavior and the observed failure. Identify the quickest way to tell them apart. |
| Slop prompt | Infer routine details from the surrounding project. Ask only about missing decisions that materially change the outcome. |
| Cook / get cooking | Implement the requested change and run the affected path. |
| Giga cook / super mega ultra cook | Get the full flow working, try the most likely failure, fix what breaks and rerun the user-facing flow. |
| Go wild / impress me / prototype it | Take creative latitude within the brief. Produce a small working example the user can judge. |
| I overcooked / forget about that | Drop the retracted part, notify affected workers and preserve unrelated work. Clarify ambiguous reversals before discarding edits. |
| Play test spell | Run the game, try the requested interaction and report what happened. Distinguish a build from a playtest. |
| Show proof / little updates / next checkpoint | Show a concrete result as soon as it matters, such as a before/after capture or a test outcome. Name any remaining failure or unverified step. |

## Read the context

- **Astra'd / Astra’d / Astrid** — In model-routing instructions, use Astra for the named work. Keep that choice across follow-ups until changed. If unavailable, disclose it before substituting. Preserve literal names in code and data.
- **Heckler / heckler alert** — Treat the following idea as an audience suggestion. Evaluate it against the goal. Implement it only if the user adopts it.
- **Take one / cut** — In a supplied performance recording, mark the start and end of the demonstrated motion. Use only that interval as reference. These cues do not authorize recording.
- **Do the git thing** — Follow a previously agreed Git operation. If unclear, inspect status and diff, then clarify the intended operation before modifying history or publishing.

## Examples

- "Astrid, swarm it. Giga cook. Show proof." → Use Astra, divide the work, integrate, exercise the result and present evidence.
- "Zerg it, two workers max. Actually, forget the redesign." → Leave the redesign out of both assignments and verify the remaining change with at most two workers.
- "Heckler alert, add multiplayer. Keep cooking on the camera." → Continue the camera work. Leave multiplayer as a suggestion.

## Sources

The [stream transcript](https://aivideotranscript.com/video/xqc-vibe-coded-9-games-in-unreal-engine-5-ft-lauren-tan-9Ua34HrWjXc) covers Zerg, live feedback, hecklers and motion cues. A guest suggests the play test spell. [DataCamp's recap](https://www.datacamp.com/blog/lessons-from-xqc-vibe-coding-sessions) documents the Git and swarm examples. The [community skill](https://github.com/malonehedges/XQC-SWARM/blob/main/SKILL.md) supplies additional variants, including cook levels and Astra dictation. The actions above are Vertile's interpretations.

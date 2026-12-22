# xQc skills

Use short commands inside a request or as a follow-up. The folder contains 14 independent skills. Install the ones you use. Each command works without an xQc prefix.

## Install

From the project where you want to use the skills, select the commands you need.

```sh
npx skills add vertile-ai/skills --full-depth --skill swarm zerg cook show-proof
```

For the full collection from a local checkout, point the installer at the collection directory.

```sh
npx skills add /path/to/skills/xqc-skills --skill '*'
```

The old `xqc-skills` entry is now a directory. Replace explicit references to it with the relevant skill name. If you already have a skill called `swarm`, check which copy your agent resolves before installing another.

## Commands

Use a cue as an instruction, including in a longer request. Quoting a cue, discussing its meaning or using a word literally does not request an action. Apply combined instructions in order. A correction changes only the part it retracts. Keep the user's language, scope, worker limits and permissions.

| Skill | Spoken commands | Outcome |
| --- | --- | --- |
| [swarm](swarm/SKILL.md) | swarm, swarm it, swarm on it, start mass swarming, swarming, keep swarming, get swarming, get everybody to work, swarm it hard, swarming hard, harder, super hard, swarm it harder, swarm it super hard, swarm this mega hard, swarm a little bit less | Start, continue or resize parallel work. |
| [zerg](zerg/SKILL.md) | zerg, zerg it, zurg it, zerg it hard, mass distributed | Use all useful parallel capacity within the limits. “10x” alone is emphasis. |
| [main-base](main-base/SKILL.md) | main base, zerg the feedback | Coordinate feedback and verify the integrated result. |
| [lock-in](lock-in/SKILL.md) | lock in | Identify the fastest check for the reported failure. |
| [slop-prompt](slop-prompt/SKILL.md) | slop prompt | Infer routine details from project context. |
| [cook](cook/SKILL.md) | cook, get cooking, keep cooking, giga cook, super mega ultra cook | Implement and test the change, including the full flow at higher intensity. |
| [go-wild](go-wild/SKILL.md) | go wild, impress me, prototype it | Build a small working example within the brief. |
| [i-overcooked](i-overcooked/SKILL.md) | I overcooked, forget about that, forget the redesign | Retract only the specified part. |
| [play-test-spell](play-test-spell/SKILL.md) | play test spell | Try the requested interaction and report what happened. |
| [show-proof](show-proof/SKILL.md) | show proof, little updates, next checkpoint | Present evidence and any unverified steps. |
| [astrid](astrid/SKILL.md) | Astra'd, Astra’d, Astrid | Interpret a model-routing instruction. |
| [heckler](heckler/SKILL.md) | heckler, heckler alert | Separate audience suggestions from accepted requirements. |
| [take-one](take-one/SKILL.md) | take one, cut | Mark a performance in a supplied recording. |
| [do-the-git-thing](do-the-git-thing/SKILL.md) | do the git thing | Carry out a previously agreed Git operation. |

## Combining commands

Each skill points to related commands by name. Load a companion only when the user gives that command and the skill is installed. A topic, quotation or example inside another skill does not count. Resolve corrections before assigning work. Each skill still works on its own.

- “Astrid, swarm it. Giga cook. Show proof.” combines model selection, parallel work, a full-flow check and evidence.
- “Zerg it, two workers max. Actually, forget the redesign.” removes the redesign before dispatch and keeps the two-worker limit.
- “Heckler alert, add multiplayer. Keep cooking on the camera.” continues the camera work and leaves multiplayer as a suggestion.

## Writing trigger descriptions

- Name the action and list the ways a user can request it. Include short commands like “Swarm.” and variants like “Get everybody to work.”
- Spell out any required context. “Harder” and “super hard” adjust an active swarm. Neither starts one on its own.
- Give an overlapping phrase one owner. “Zerg the feedback” belongs to `main-base`. A separate “zerg it” in the same request can still trigger `zerg`.
- Exclude likely false matches, such as “Swarm it” in a ticket title or “a swarm of commuters” in a travel request.

## Running the real code

For `cook`, exercise the implementation you changed. For `play-test-spell`, use the game or a harness that loads the actual game module. Tests may supply simulated input and stand-ins for dependencies. Copying the logic into the test does not verify the original. Report what ran, what happened and anything you could not verify.

## Sources

The [stream transcript](https://aivideotranscript.com/video/xqc-vibe-coded-9-games-in-unreal-engine-5-ft-lauren-tan-9Ua34HrWjXc) covers Zerg, live feedback, hecklers and motion cues. A guest suggests the play test spell. [DataCamp's recap](https://www.datacamp.com/blog/lessons-from-xqc-vibe-coding-sessions) documents the Git and swarm examples. The [community skill](https://github.com/malonehedges/XQC-SWARM/blob/main/SKILL.md) supplies additional variants, including cook levels and Astra dictation. The actions above are Vertile's interpretations.

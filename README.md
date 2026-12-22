## Agent Skills

A collection of opinionated, battle-tested skills for AI agents. They cover coding workflows, product UI, and writing.

## 2 Major Principles

1. Every skill must be written and verified by a human. AI enhancement is acceptable, but no AI slop.
2. Every skill is battle-tested in a real-world environment.

## Repository Structure

- Each top-level folder with a `SKILL.md` is one skill.
- `xqc-skills/` groups 14 independent command skills.

## How It Works

Find the skill that suits your needs and install it using:

```bash
npx skills add https://github.com/vertile-ai/skills --skill <skill-name>
```

Use the folder name, for example `mission-workflow`.

You can find the full list in the [Full List](#full-list) section below.

## Full List

### Skills

| Skill | Description |
|-------|-------------|
| `australian-legal-writing` | Draft, edit, and cite Australian legal documents (letters of demand, advice, submissions, affidavits, contract clauses, privacy and consumer-law text) in plain English with AGLC4 citations and only verified authorities. |
| `marketing-writing` | Write or rewrite marketing copy for landing pages, product intros, emails, social posts, and CTAs, leading with the strongest true claim and never inventing proof. |
| `mission-workflow` | Run a coding task as a mission: freeze a testable contract, build the smallest V1 in verified milestones, and keep only proven review findings. |
| `modern-web-app-ui` | Design, refine, or audit web app screens for visual hierarchy, icon-first actions, concise copy, and progressive disclosure. |
| `pitch` | Turn verified selling points into strong openings and persuasive copy for READMEs, video scripts, launch posts, and presentations. |
| [`stemina-skin-release`](stemina-skin-release/SKILL.md) | Prepare STEMina seasonal artwork, Champion outfits, social exports and a locally verified release with Vertile Flags. |

### xQc commands

The [xQc collection](xqc-skills/README.md) contains 14 independent skills. Use the command name directly, including `swarm`, `zerg`, `cook` and `show-proof`. To discover the nested skills from the repository root, include `--full-depth`.

```bash
npx skills add vertile-ai/skills --full-depth --skill swarm zerg cook show-proof
```

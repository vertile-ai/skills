---
name: mission-workflow
description: Run a non-trivial coding task as a mission. A coordinator freezes a testable contract, workers build the smallest working V1 in verified milestones, and an independent reviewer keeps only proven findings. Use when the user asks for a mission workflow, Factory mission structure, an implementation/review loop, fresh-context validation, or an independent review gate around a coding task.
---

# Mission Workflow

Define correctness before implementation, build the smallest thing that meets it, and have someone who did not build it try to break it.

Skip the mission for a surgical edit with an obvious approach. Make the edit, check it, and say so.

## Roles

Start with three agents: the main agent as coordinator, one worker, and one reviewer. This is a starting shape, not a limit. Add an agent only when it owns a separate slice or a review lens nobody else covers.

- **Coordinator.** Owns the contract, scope, integration, and final verification. Reads every diff and checks results directly instead of relaying agent reports.
- **Worker.** Owns one milestone and its evidence. Never approves its own work.
- **Reviewer.** Starts from fresh context and never edits the reviewed tree. Runs the change, and keeps any repro scripts in a scratch location.

If the environment cannot provide an independent context, do the work directly and disclose that the review was not independent.

Use the models the user has configured for each role. With no configuration, inherit the current model.

## 1. Frame the contract

Restate the user's goal and the smallest change that meets it. Read enough of the code to write this contract before any implementation:

- `goal`: the outcome the user will see.
- `non-goals`: what stays out, including hardening deferred past V1.
- `assertions`: a finite list of observable behaviors, each one a run could prove false.
- `evidence`: the command, artifact, or observation that proves each assertion.
- `constraints`: repository rules, write boundaries, and actions that need approval.
- `stop condition`: the check that ends the mission.

```text
VAL-001: A valid user can sign in and reaches the dashboard.
Evidence: browser flow plus POST /api/auth/login -> 200.
```

Settle a technical question with a quick prototype instead of asking the user. Ask only about product or preference choices that no run can settle, and before irreversible actions.

Freeze the contract. Change it only when the user's goal, a constraint, or a discovered fact changes, never to make the current patch pass. The contract is the whole bar: no agent adds gates, sign-offs, or review rounds above it.

Keep the contract in the task context. Persist it only when the mission spans sessions, in the repository's existing planning location.

## 2. Slice into milestones

A milestone is one vertical outcome that leaves the repository working, satisfies at least one assertion, and can be verified and reverted alone. It is not a layer or a task list.

- Put the riskiest unknown first.
- Capture the baseline before changing behavior: the failing repro for a bug, current output for a refactor, or a measurement for performance work.
- Verify each milestone before starting the next.
- Treat about 800 changed lines, excluding generated and vendored code, as a prompt to reconsider the split. Never split or pad to hit a number.

Run dependent work in sequence. Run work in parallel only when write scopes are disjoint and it shortens the critical path. If two workers would write the same file or resource, split the target first or serialize them. Create branches or worktrees only when the user or repository rules allow it.

## 3. Implement

Every worker brief stands alone. Give it:

- The goal, the milestone, its assertions, and the expected evidence.
- File pointers, write scope, repository commands, and constraints.
- The main data shape, chosen before any logic is written.
- The V1 boundary and the complexity gate below.

The worker makes the smallest change that passes, fixes root causes rather than symptoms, and removes attempts that did not help. It reports changed files, commands with their real output, and anything unverified.

### Complexity gate

Build one working path from input to observable result. Prefer clear failure over automatic recovery, and synchronous, local, concrete code over asynchronous, distributed, generalized code.

Admit a non-trivial mechanism only when the worker can name which of these is true:

- An assertion cannot pass without it.
- An existing in-scope repository or production contract requires it.
- A reproduced current failure demonstrates the need.
- Omitting it creates an immediate severe security, privacy, financial, or irreversible data-corruption risk.

Otherwise remove or defer it. This covers retries, queues, idempotency, replay, caching, configuration, extension points, speculative abstractions, and tests that repeat evidence the real run already gives. "Production-ready" and "might need it later" are not reasons.

Historical compatibility is out of scope unless an assertion names the old inputs and the expected behavior. Do not add migrations, dual paths, or shims because old data might exist. If the change would destroy existing data and the contract does not cover it, stop and report the conflict.

## 4. Review

Give the reviewer the contract, the exact diff or commit SHA, the changed files, and raw evidence. Do not give it the worker's reasoning, your preferred verdict, or suspected findings.

The reviewer covers two lenses:

- **Behavior.** Exercise the result as a user or external caller, against each assertion.
- **Code.** Look for bugs, security problems, regressions, and mechanisms that fail the complexity gate.

Each behavioral finding needs the command or steps, the observed output, and the output the contract requires. A complexity finding needs the file and line, plus the admission condition the mechanism fails to meet. Drop style preferences and hypothetical risks. Report problems the base already had in one line, without blocking on them. No findings is a valid result.

Verdicts:

- `PASS`: every assertion in scope has direct evidence.
- `ISSUES`: at least one proven finding breaks an assertion, causes a regression or security problem, or fails the complexity gate. List every one.
- `BLOCKED`: a named external condition prevents verification.

Inconclusive evidence, a missing run, or a check on the wrong surface is not a pass.

## 5. Adjudicate and correct

Check each finding before acting on it: rerun behavioral findings and read the cited code for complexity findings. Keep only those that hold, and merge findings that share a root cause. The verdict is evidence, not authority.

Send corrections to a fresh worker with the original brief, later directives, the prior report, and the verified findings. Resume the earlier worker only when it holds state that is costly to move, such as a running process or uncommitted work in its own checkout. Review again after a material correction.

When two fixes built on the same premise fail the same check, stop fixing. Write the premise down in one sentence, then make an observation that would come out differently if it were false. Report a concrete blocker when no testable next step remains.

## 6. Verify and commit

The coordinator runs the decisive check on the final state:

1. Run deterministic checks first: compile, types, lint, and focused tests.
2. Then exercise the real artifact: the browser flow, API call, CLI run, or rendered output.

Passing tests do not prove a user-visible assertion. A deterministic local check is enough when it fully covers the assertion. If something passes too easily, suspect the check before trusting the result.

When the user or repository policy allows commits, make one commit per verified milestone and no WIP commits. Otherwise leave the changes uncommitted and say so.

Finish only when every assertion has evidence or a named reason it could not be checked, the diff contains nothing unrelated, and no spawned agent is still running.

## Report

Lead with what changed for the user.

```text
Changed:
- <behavior and files>

Verified:
- <assertion>: <command or observation> -> <result>

Reviewed:
- <verdict>, <independent | not independent>, <findings fixed or dropped>

Open:
- <unverified assertions, deferred work, or none>
```

## With pstack

The workflow above is complete without [pstack](https://github.com/cursor/plugins/tree/main/pstack). When it is installed, read the matching skill's `SKILL.md` for the step that needs it. The mission contract, complexity gate, and user's rules still apply.

| Need | pstack skill |
|------|--------------|
| Design types or module boundaries across functions | `architect` |
| Compare competing implementations | `arena` |
| Partition or race many parallel workers | `swarm` |
| Challenge a contested or high-risk change with several models | `interrogate` |
| Design a workflow for a large migration or unattended work | `figure-it-out` |
| Keep a decision log during a long run | `show-me-your-work` |

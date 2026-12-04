---
name: do-work
description: "Deliver planned work fast and exactly to scope. Works from a local plan file (from plan-work), a GitHub leaf issue, or an epic. The main session writes the code when the work shares files; subagents only read in parallel or build truly independent areas. Verification follows the user's stated preference (default: one check per observable phase, in the running system). Reviews are one pass and can never add scope. Use when asked to work on, implement, continue, or finish a plan, issue, epic, or feature."
argument-hint: "[path to plan | issue number | epic number] (omit to continue the current plan)"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Agent
  - AskUserQuestion
  - Skill
  - TaskCreate
  - TaskUpdate
---

# Do work

Build what the plan says, nothing more, and show it working. Speed comes from fewer handoffs, not more agents.

## Three inputs, one loop

| Input | Source of truth for progress | Extra steps |
| --- | --- | --- |
| A plan file (local, from `plan-work` when the repo has no GitHub remote) | the plan's to-do table | none |
| A leaf issue | GitHub issue and board | `reference/github.md` (claim, dates, branch, PR) |
| An epic or programme | GitHub sub-issues | `reference/campaign.md` on top of `reference/github.md` |

Say which input you have before starting. The loop below is the same for all three.

## The scope lock

The scope is the plan's Ask and its to-do items (or the issue's acceptance criteria). Nothing else.

- Mid-flight discovery has two legal moves: it is strictly required to finish an item (do it, say so), or it is not (one line under **Noticed, not done** in your report or the plan, with file:line). Never a new phase, never a "while I'm here".
- Reviewer and agent findings follow the same rule. A finding is only actionable if the shipped change is wrong against the scope: wrong numbers, wrong user-visible behaviour, broken "must not change" items, or a project rule violated. Everything else is Noticed.
- A new user message overrides the plan. Re-read it, update the plan's Ask and to-do, then continue. Do not keep executing a plan the user has moved past.

## Before starting: say the cost

State in two lines: the phases you will run, how each is verified, and the estimate in minutes. If verification would take longer than the code, say so and offer the cheaper option. If the user has said how they want testing done ("no tests, browser at the end", "targeted tests only"), that is the plan; do not add gates.

## The loop, per phase

1. **Re-check the code the phase names.** If it already exists or contradicts the plan, stop and report. Do not improvise a new plan.
2. **Write the code in the main session.** Read the files once, change them, commit. Delegate implementation to a subagent only when the phase is in a separate area from everything else in flight (different repo or module, no shared files) and running it in parallel actually saves time. Phases that touch the same managers, models or modules are written sequentially by one context.
3. **Verify with the phase's check** (for a GitHub leaf, its `Pass when` line), as the user asked: in the running system by default, targeted tests only when the system cannot show it, never the full suite. Before running a check, name what result would fail it; if nothing could, skip it and say so. A check passed on code that has not been restarted or reloaded is not a pass.
4. **Mark the to-do**: `code done` after commit, `verified` only after the check passed. Report one line to the user: what is now true, the commit, the check result.
5. **Next phase.** Do not stop to ask between phases unless a stop condition fires.

If the user asked for code first: run step 2 for every phase, then one verification pass for all of them, then fix and re-check only what failed.

## Run to completion

Once started, keep going until the whole input is delivered: every phase of a plan file, or every leaf of an epic up to the epic PR into `develop`. That PR is the one place the work waits for the human.

- A finished phase, leaf or wave gets one report line, never a question. No "shall I continue", no pause for approval of the cost statement, no check-in between waves.
- The only things that end a run early are the stop conditions below.
- In an epic, a failure in one leaf is not a stop: park that leaf, say why, and carry on with every leaf that does not depend on it (`reference/campaign.md`).
- A leaf issue that belongs to an epic is still one leaf. To run the epic, pass the epic.

## Leave nothing behind

Every worktree and every `wbs/` branch is temporary. A merged leaf has no worktree, no local branch and no remote branch, and that is part of merging it, not a later tidy-up.

- Merge, then in the same step: remove the worktree, delete the local branch, confirm the remote branch is gone.
- Before each new wave, and before reporting an epic done, run the sweep in `reference/campaign.md` section 6. `git worktree list` must show only the main clone plus leaves in flight, and `git branch --list 'wbs/*'` only branches with an open PR.
- Anything the sweep keeps (a parked leaf, a branch with no merged PR) is listed in the final report with the reason, so nothing is left unexplained.

## Shared state

A migration, an env var, a config key, a background job, a dependency: add one only when the plan names it. If the work seems to need one the plan does not name, first look for what already serves. If nothing does, it is a decision the plan lacks: stop (plan file, single leaf) or park the leaf (epic). What the plan does name is built additively: old code keeps working on the new schema, and the app boots without the new setting. The merge gate checks this mechanically: a diff that touches a migration, env, config, job or dependency file the leaf does not list does not merge (`reference/pr.md`, item 8).

## Subagents

- **Read in parallel, write in one place.** Parallel read-only agents for discovery across many files or repos. One writer per area.
- **Brief like a peer**: the files, the exact change or question, the constraints that bind, the return shape. Never "read the plan and figure it out".
- **No long unattended runs.** Do not chain phases inside one workflow or agent the user cannot see into. Run one phase, see the result, run the next. Use orchestration workflows only when the user asks for one. The one exception is campaign mode: handing over an epic is the user asking for waves to run unattended, and `reference/campaign.md` with the merge gate in `reference/pr.md` is what makes that safe.
- **Never trust an agent's "pass".** An agent's summary is a claim. Before marking `verified`, see the check pass yourself: in the main session read the diff and run the check; in campaign mode the supervisor re-runs the leaf's `Pass when` check on the PR head (merge gate) instead of reading diffs into its own context.

## Review

Default: none beyond your own read of the diff. One reviewer pass, on the final diff, when the change moves money, permissions, a shared contract, or destructive data. One round only. Blocking means wrong against the scope (see the scope lock), judged by you, not by the reviewer's label: any user-visible wrong copy or wrong number is blocking even if the reviewer calls it minor. Fixes are not re-reviewed: the fix is confirmed by re-running the check, and a fix that cannot be trusted that way means the leaf is parked and reported, not cycled. This is the only review rule; the references apply it and do not add rounds.

## Implementation standards

`reference/implementation.md`: no narrative comments, minimal docstrings, reuse before writing, no copied logic, no avoidable coupling, no new files the plan does not name. No em or en dashes anywhere. No attribution trailers in commits. Never `git stash`. Tests per `reference/testing.md`.

## Stop conditions

Stop, report, and ask when:
- the plan contradicts the code, or a phase needs a decision the plan does not contain;
- the user's latest message conflicts with what you are doing;
- anything destructive or outward-facing is next: a migration against a non-throwaway database, a push, a deploy, a secret, a shared-branch move, a real message to a real person. Two exceptions, for GitHub inputs only: when the input is a leaf issue, pushing your own leaf branch and opening its PR is the expected end of the work; and in campaign mode, merging a leaf PR into the epic integration branch after the merge gate passes. With a local plan file every push is still a stop. Force pushes and anything reaching `develop` or `main` always stop;
- the same check fails twice after a fix (in an epic: park that leaf and continue; stop only if nothing else can proceed);
- verification time is running past the estimate you gave by 2x (plan files and single leaves only; an epic reports it and continues).

## Reporting

During: one line per phase (what is true now, commit, check result). End: what was built, what was verified and how, what was not verified, the Noticed list. Short. The user reads the report, not your process.

## Reference map

| When | File |
| --- | --- |
| Input is a GitHub issue | `reference/github.md` |
| Input is an epic or programme | `reference/campaign.md`, `reference/agents.md`, `reference/cross-repo.md` |
| Picking from a GitHub queue | `reference/pick.md`, `reference/epic-context.md` |
| Claiming and dates | `reference/status.md`, `reference/dates.md` |
| Branching | `reference/branching.md` |
| Writing code | `reference/implementation.md` |
| Tests | `reference/testing.md` |
| Opening or merging a PR | `reference/pr.md` |

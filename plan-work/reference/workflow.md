# From an ask to workable leaves

The one-page flow. `SKILL.md` holds the rules; this file shows how the pieces connect and where `plan-work` hands over to `do-work`.

```
Ask -> Gate A -> Gate B -> Gate C -> Gate D -> Gate E -> Ship + audit -> do-work
       triage    scope     survey    decide    decompose
```

Four ideas hold it together:

- **The Ask is the scope.** Every leaf traces to it. What does not trace is Noticed, not planned.
- **You cannot plan work on a system you have not looked at.** Plan without the survey and you rebuild something that exists and miss the callers that break.
- **Decisions are made at plan time.** A decision found at build time stops an agent mid-leaf.
- **A leaf is workable when an agent that was not in the conversation can finish it without a question:** it knows what to build, which files, how to check it, and what must land first.

## What each gate must produce

| Gate | Question | Output |
| --- | --- | --- |
| A: triage | Real, new, and how big? | Ask written verbatim, duplicate check, tier |
| B: scope | What is true when this is done? | Outcome, acceptance criteria, out of scope |
| C: survey | What exists and what depends on it? | Exists / close / nothing, touched surfaces, dependents with counts, reuse lines, current state of shared things, how to run and check |
| D: decide | Which choices change the code? | Decisions list, every item answered; anything destructive approved with a rollback |
| E: decompose | Is each piece usable alone? | Leaves with trace, Delivers, Touches, Size, acceptance criteria, Pass when, Depends on |
| Ship | Does GitHub match the plan? | Epic, native sub-issues, relationships, audit passed |

Nothing moves forward until its output exists. If Gate C shows the work already exists, stop there: that is a successful plan.

## Sorting what the survey finds

The survey turns up more than the Ask needs. Sort each finding once:

| Finding | Goes to |
| --- | --- |
| A caller, reader or consumer that breaks when the planned change lands | Inside the leaf that makes the change; its own leaf only when usable alone |
| Something that already serves what the plan wanted to add (a column, a setting, a job) | Reuse it; the addition is dropped |
| Existing data left in the wrong shape by the change | A leaf, or a human step if it runs against production |
| A choice between two ways to build it | Gate D, as a question |
| A bug, smell, or improvement next to the work | Noticed, not planned |
| Something a reader would assume is included and is not | Out of scope |

## Handing over to do-work

`plan-work` creates issues with no assignee, no workflow status and no dates. `do-work` owns everything after that:

```
Ready -> In progress (claim) -> In review (PR open) -> Done (merged)
```

- **Git:** each epic names an integration branch `feature/<epic-n>-<slug>`. Leaf PRs use `wbs/<wbs-id>-<slug>` and merge into it. `develop` receives one PR when the epic is ready. A standalone work package PRs straight into `develop`.
- **Order:** hard sequence is the `Depends on` lines and the native relationships. Among unblocked leaves, `do-work` picks by first shippable slice, then by how many leaves each one unblocks.
- **Parallelism:** `do-work` runs leaves at the same time only when their Touches lists do not overlap. A leaf with no Touches list runs alone, so a vague Touches list costs real time.
- **Verification:** `do-work` runs each leaf's Pass when check, and the epic does not land until the leaf that proves the epic acceptance criteria has passed. A human reviews the epic PR into `develop`.

## When new work appears mid-build

Two legal moves, the same ones `do-work` uses:

1. It is required to finish a leaf: do it in that leaf and say so.
2. It is not: one line on the Noticed list.

A dependent discovered at build time rather than at Gate C means the survey was thin. Say so; the same gap is probably in the next plan.

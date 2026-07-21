# From a task to workable items

The flow that takes a raw ask and turns it into items someone can pick up and finish.

A raw task and a workable item are not the same thing. A raw task is what someone says. A
workable item is a deliverable with a boundary, a definition of done, and one owner. The job of
this process is to move an ask through a small number of **gates**, each with one question.
Nothing moves forward until its question is answered.

```
Intake -> Triage -> Scoping -> Survey -> Decomposition -> Ship+Audit -> Sequencing -> Execution -> Verification
          (gate A)  (gate B)   (gate C)   (WBS, gate D)   (shipping.md)   (board)                   (gate E)
```

Three rules hold the whole thing together:

- **The WBS decides scope and hard sequence. The board decides soft order.** Scope is the tree.
  Hard implementation sequence is declared on every leaf as `Depends on <WBS id>` / `(none)` and
  shipped as `Blocked by #N`. Soft preferences (which unblocked leaf to pull next) stay on the
  board — do not re-litigate hard blockers there.
- **You cannot plan work on a system you have not looked at.** Scope is always relative to what
  already exists. Plan without checking and you will rebuild something you already have.
- **An item is workable when someone who was not in the conversation could finish it.** If it
  only makes sense to the person who filed it, it is not ready, no matter how urgent it is.
- **Plan quality ≠ ship quality.** A correct WBS shipped as a markdown checklist with no native
  parents, no blockers, and pre-assigned owners is still a failed plan.

## Stage 1: Intake

An ask arrives. A customer complains, an alert fires, someone has an idea in standup.

At this point it is **not an issue yet**. Do not open a template-filled issue for every passing
thought. Capture it in one line somewhere cheap. The only question is whether it survives
contact with a day.

When it does, someone opens an issue using the right template
(`bug.yml`, `feature.yml`, `task.yml`). It lands with `needs-triage` and no owner.

The filer's job is not to plan it. The filer's job is to state the problem well enough that a
triager can decide what it is.

## Stage 2: Triage

**Gate A: is this real, is it ours, and is it new?**

Triage happens on a fixed cadence, not continuously. Someone owns the `needs-triage` queue for
the week. Working through it, for each issue:

1. **Duplicate?** Close and link. This is most of the value of triage.
2. **Real?** A bug that cannot be reproduced and has no logs goes back to the filer with a
   question, not into the backlog. The backlog is where unclear issues go to rot.
3. **Type correct?** Move it if the template was wrong. A "task" that changes user-facing
   behavior is a feature.
4. **Priority.** The filer proposed one. Triage decides one. These are allowed to differ, and
   the board field wins over the issue body.
5. **Area labels.** From the Affected areas checkboxes.
6. **Milestone.** This milestone, a later one, or the backlog.

Then the size call, which is the one that matters — pick a ceremony tier:

- **Work package.** One deliverable, one owner, under 80 hours, and you can already write the
  acceptance criteria (plus journey stage / stories / FR / NFR when user-facing). Send it
  straight to `Ready`. Do not decompose it. A WBS for a two-hour fix is ceremony.
- **Small epic.** Needs breakdown, roughly ≤8 leaves. Full gates (including journey, stories,
  FR/NFR) + native sub-issues + deps.
- **Large epic.** More leaves, multiple subsystems/repos, or a breaking cutover. Adds Why,
  assumptions, non-blast risks, S/M/L sizes, first shippable slice (earliest journey win),
  integration leaf.

Anything larger than a work package goes to `Needs breakdown` and stops there until someone
scopes it.

Triage removes `needs-triage`. Nothing else does.

## Stage 3: Scoping

**Gate B: can we state the outcome and the boundary?**

An owner is assigned to *plan* the issue. This is not the same as owning the implementation, and
for anything large it usually should not be the same person for both.

The scoper fills in, on the parent issue:

- **Why** (large epic). Problem, who feels it, why now.
- **Customer journey.** Ordered real-world stages for the primary outcome; which stages this
  work owns; what must not break upstream/downstream. See [requirements.md](requirements.md).
- **User stories.** `As a <role>, I want …, so that …`, each mapped to journey stage(s).
- **Functional requirements (FR)** and **non-functional requirements (NFR).** Checkable,
  real-world behaviors and constraints derived from the stories — not internal rewrite goals.
- **Proposed behavior / primary outcome**, described from the outside. What a user or an API
  caller sees when this is done. Not how it works. **One primary outcome per epic**; two
  unrelated success stories are two epics (or an explicit coupled release).
- **Acceptance criteria** for the issue as a whole. Observable, checkable without reading the
  diff. Cite FR/NFR ids. At least one criterion needs an integration / end-to-end **journey**
  proof no single leaf can fake.
- **Out of scope.** What this explicitly does not cover.
- **Assumptions and constraints** (large epic). Decisions already taken, contracts you must not
  break, timeboxes.
- **Non-blast-radius risks** (large epic). Capacity, vendors, deploy order, money paths.

The gate is a real test, not a formality: **if you cannot write FRs and acceptance criteria that
fit the customer's world, you do not yet understand the issue, and decomposing it will only
produce confident nonsense.** Go find out more. Ask the customer. Read the code. Reproduce the
bug. Then come back.

`Out of scope` is not padding either. It is what makes the next stage's claim ("everything else
is in the tree") mean anything.

## Stage 4: Survey the ground

**Gate C: what already exists, what will we change, and what else depends on it?**

Do not skip this and do not do it from memory. Open the code.

Scope is always relative to the system you already have. A WBS built without looking at the
codebase will invent leaves for things that already exist, miss the callers that break, and
produce an estimate that is confidently wrong. This is the stage that pays for itself.

Three questions, in order.

### 1. What is already there?

Search before you plan. Look for the thing you are about to build, and for the thing that is
almost it. Then decide, explicitly:

- **It already exists.** Close the issue, or reduce it to the gap. This outcome is a success,
  not a wasted trip.
- **Something close exists.** Extend it. A second implementation of a concept the codebase
  already has is a bug you are choosing to write. If the existing one is wrong, the deliverable
  is "fix and reuse it", not "build a parallel one".
- **Nothing exists.** Say so explicitly in the issue. "Greenfield, nothing to reuse, searched
  for X and Y" is a real finding and it stops the next person repeating the search.

Write down what you found and where, with paths. If a helper, service, or column already does
half of this, name it.

### 2. What will be touched?

List the existing surfaces this will modify, separately from what it will create. New code is
cheap and predictable. **Changed code is where the risk lives**, and the two should never be
lumped together in an estimate.

Cover code, but do not stop at code: database schema and existing rows, config and environment
variables, background jobs, API contracts, provider integrations.

### 3. What is the blast radius?

For everything in the "touched" list, ask who else depends on it.

- Who else **calls** this function, endpoint, or service?
- Who else **reads** this column or table, including jobs, exports, and dashboards?
- Who else **relies on the current behavior**, including clients we do not control?
- What **existing data** is now in the wrong shape? Changing what the code writes does not fix
  what is already written. That is a backfill, and it is a deliverable.
- What **breaks silently** rather than loudly? Those are the ones that reach production.

**Every side effect you find is a node in the WBS.** This is the point of the exercise. A blast
radius that gets discovered during code review becomes scope creep. The same blast radius
discovered here is just a leaf on the tree, estimated with everything else.

This survey goes in the issue, under `What already exists` and `Blast radius`. Both fields are
required for a reason: a blank one is a claim that you looked and found nothing, and that claim
is checkable. Quantify call sites and consumers where you can.

**Survey surprise is blocking.** Record something the issue text did not mention that the
codebase did (with a path), or write "Survey was thin: searched X, Y, Z; nothing unexpected."
Neither present → Gate C is not done.

## Stage 5: Decomposition

**Gate D: is every leaf ownable?**

Now build the WBS, on top of what the survey found and the journey / FR / NFR spine from Gate B.
The full rules are in [wbs.md](wbs.md) and [requirements.md](requirements.md); the short version:

- Decompose into **deliverables, not actions**. Nodes are things that exist when you are done,
  not things you do.
- **Journey-shaped series.** Predecessor edges advance the customer journey: early leaves unlock
  later journey stages / FRs, not only more modules. First shippable slice = earliest journey win.
- **Traceability.** Every leaf serves an FR (or explicit enabler); every FR has coverage; binding
  NFRs are owned.
- **100% rule.** Children sum to exactly the parent. Include the interim work the survey turned
  up: migrations, backfills, updated callers, feature flags, docs, rollback. This is the step
  where activity-oriented lists silently drop the unglamorous half of the job.
- **Stop at the work package**: estimable, ownable by one person, 8 to 80 hours.
- **Size leaves** S/M/L on large epics; split or justify every L.
- **Predecessors on every leaf** — `Depends on <WBS id>` or `(none)`. Edge rollup must match.
  Shipping writes both `Depends on` and `Blocked by #N`.
- **First shippable slice** and **integration leaf** on large epics.
- Run the checklist at the bottom of `wbs.md` before you commit to the tree.

Do it with more than one person in the room. A WBS built alone reflects one person's blind
spots, and the blind spots are the expensive part.

Then turn the tree into GitHub — follow [shipping.md](shipping.md) exactly, including the
**post-create audit**:

- The **summary table** goes on the epic (branch → issues). No leaf checklist as hierarchy.
- The epic body names the **Integration branch** (`feature/<epic-n>-<slug>`).
- **One native sub-issue per work package**, titled `[<WBS id>] <name>`. Each carries its own
  acceptance criteria, size when required, `Depends on <WBS id>` or `(none)`, and `Blocked by #N`
  for every hard predecessor.
- The parent becomes a container. It gets closed by its children **and** its own acceptance
  criteria (owned by the integration leaf), not by its own leaf PR. Its git land is the
  `feature/…` → `develop` PR when ready.
- **No assignees and no workflow labels** at create time.

If the tree came out with only two or three leaves and the whole thing is under 80 hours, treat
it as a **work package** (ceremony tier): one issue with AC, no WBS theatre, PR into `develop`.
Do not open a fake epic with a body checklist. Match the ceremony to the size.

Anything in `Out of scope` that is real work gets opened as its own issue now and linked, **not**
parented. Follow-ups may be thin (problem + worth-doing-when) and labeled so they are not Ready.
This is how scope creep gets converted into visible backlog instead of quiet PR bloat.

## Stage 6: Sequencing

Hard sequence was already declared at Gate D and shipped as `Depends on <WBS id>` +
`Blocked by #N`. Soft ordering (which ready leaf to pull next among unblocked ones) happens here
on the board. Do not invent a conflicting sequence that ignores open blockers.

`/plan-work` leaves issues **without** workflow status (no Ready / In progress labels at create).
**`/do-work` owns the board transitions:** ensure Ready → In progress on claim → In review when
the PR opens → Done after merge. See the do-work `reference/status.md`.

At ship time, `/plan-work` **does** set native issue meta when available: **Type**, **Priority**
(and Effort), and **Relationships** (`blocked_by`). See [issue-meta.md](issue-meta.md).

**Git isolation (epic integration branch).** Every epic ships with a named
`feature/<epic-n>-<slug>` integration branch in the epic body. Leaf work uses
`wbs/<wbs-id>-<slug>` branches and merges into that feature branch. `develop` receives one PR when
the epic is ready to land. Standalone work packages (no epic) still PR into `develop`. Full rules:
do-work `reference/branching.md`.

Set on each sub-issue when humans triage: **Priority**, **Size**, **Iteration**. Assignees and
Status are claimed/moved by whoever picks the leaf up (human or `/do-work`). Do not assign at
plan time.

Board columns:

```
Inbox  ->  Backlog  ->  Needs breakdown  ->  Ready  ->  In progress  ->  In review  ->  Done
```

`Ready` has one meaning and it is strict: **a work package with acceptance criteria, no open
blockers, and enough context that someone who was not in the planning conversation could pick it
up.** Follow-ups without AC are never Ready. If it does not meet that bar it is not Ready, it is
Backlog with an owner.

Guard the WIP limit. Work in `In progress` that nobody has touched in a week is a signal that
something was mis-scoped, not that someone is slow. Pull it back and re-scope it.

## Stage 7: Execution

One sub-issue, one branch, one PR. The PR references the sub-issue and the sub-issue's acceptance
criteria are what the reviewer checks.

When new work is discovered mid-flight, and it always is, there are exactly two legal moves:

1. It is genuinely part of this deliverable and was missed. Add it to the tree, openly, and say
   the estimate moved.
2. It is not. Open a linked issue. Do not fold it into the PR.

There is no third option where it quietly grows the diff. The 100% rule cuts both ways: the tree
must contain everything in scope, and the PR must not contain anything outside it.

A blast radius discovered here, rather than at Gate C, is worth noticing out loud. It means the
survey was thin, and the same thinness is probably in the next issue too.

## Stage 8: Verification

**Gate E: did someone other than the author check the criteria?**

A sub-issue closes when its acceptance criteria are checked, by someone else, against the running
system. Not against the diff. "The tests pass" is not the same claim as "the criterion is met".

The parent closes when every child is closed **and** the parent's own acceptance criteria hold —
including the integration leaf named at planning time. These are different checks. A set of
individually correct work packages can still fail to add up to the outcome, and that gap is
exactly what the parent's criteria exist to catch.

Check the blast radius list one more time before closing. Every consumer named at Gate C either
still works or was deliberately updated. An unvisited name on that list is an open question, not
a finished issue.

Anything left in `Out of scope` that still matters is already an open issue. It goes back to
triage like anything else.

## Who does what

| Role | Owns |
| --- | --- |
| Filer | Stating the problem well enough to triage |
| Triager (rotating, weekly) | Gate A. Duplicates, type, priority, milestone, size call |
| Scoper | Gates B, C and D. Outcome, boundary, survey, and the WBS |
| Implementer | One work package, end to end |
| Reviewer | Gate E. Checking criteria against the system, not the diff |

For small work these collapse into one person and that is fine. For anything with sub-issues,
scoper and implementer being different people is the cheapest quality control available, because
it forces the plan to be legible to someone who was not in your head when you wrote it.

The scoper is the one role that must be able to read the codebase. Gate C is not a paperwork
exercise and it cannot be delegated to someone who will fill it in from memory.

## The short version

```
Ask                  -> capture cheaply, let it survive a day
Issue                -> filed on a template, needs-triage
Gate A: triage       -> real? ours? new? which ceremony tier?
Gate B: scoping      -> why, journey, stories, FR/NFR, outcome, AC, boundary?
Gate C: survey       -> what exists? blast radius? surprise?
WBS                  -> deliverables along the journey; 100% rule; sizes; side-effect leaves
Gate D: predecessors -> every leaf Depends on <id> or (none); series advances journey
Ship + audit         -> [id] titles, Depends on + Blocked by, native subs; fail-closed
Board                -> soft order among unblocked Ready leaves
Execution            -> one leaf, one PR, no quiet scope growth
Gate E: verification -> someone else checks criteria against the system
```

The gates are the process. Everything else is bookkeeping.

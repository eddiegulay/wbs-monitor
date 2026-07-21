# Work Breakdown Structure

How we turn a task into a working plan before anyone opens an editor.

A WBS is a decomposition of **scope**, not a schedule and not a task list. It answers "what must
exist when this is done", broken down until each piece is small enough to estimate and own.
Sequencing, assignees and dates live on the Project board. Keep them out of the tree — except
that hard predecessors on leaves must advance the **customer journey** in series (see below and
[requirements.md](requirements.md)).

Gate B produces the journey, stories, FRs, and NFRs. The WBS is how those requirements get
delivered; it does not replace them.

## The two rules that make a WBS correct

### 1. The 100% rule

The WBS contains 100% of the work in scope, no more and no less. It applies at every level:
the children of any node sum to exactly the parent, and the root sums to exactly the issue.

Two consequences people miss:

- It includes **interim and internal deliverables**, not just the shippable ones. Migrations,
  backfill scripts, feature flags, and the docs update are all work, so they are all nodes.
- Anything **not in the tree is out of scope**, by definition. This is what makes the WBS a
  scope-creep detector rather than a to-do list. When new work appears mid-flight, either it
  goes in the tree (and the estimate changes, openly) or it becomes a linked follow-up issue.

The `Out of scope` field on the issue template is the 100% rule made operational. It is what
turns "everything else is in the tree" into a claim someone can check.

### 2. Mutually exclusive elements

No two siblings may overlap in work or deliverables. If you cannot say cleanly which node a
piece of work belongs to, the decomposition is wrong, and the cost shows up later as duplicated
effort and "I thought you were doing that".

## Build the tree on what already exists

A WBS is a decomposition of the work **remaining**, on the system you **actually have**. It is
not a decomposition of the feature in the abstract.

So the tree cannot be built before the survey at Gate C (see [workflow.md](workflow.md)) **or**
before the journey / FR / NFR spine at Gate B (see [requirements.md](requirements.md)). Plan from
memory and you will invent leaves for things that already exist, miss the callers that break, and
produce an estimate that is confidently wrong. Plan without a journey and you will ship subsystems
while the customer still cannot finish their path.

Three consequences for the tree itself:

**Reuse is not a leaf. Rebuilding is a bug.** If something in the codebase already does half of
this, the tree extends it. A node that recreates an existing concept under a new name is work you
are choosing to do twice, and the second copy is the one that drifts.

**Changed surfaces and new surfaces are different nodes.** New code is cheap and predictable.
Changed code carries the risk, because it has callers. Never lump them into one estimate.

**Every side effect is a leaf.** This is the whole payoff of the survey. Updated callers, a
migration, a backfill for rows already written in the old shape, a dashboard that reads the
column you are renaming: each is a deliverable, sitting on the tree, estimated with everything
else. A blast radius discovered at planning time is a leaf. The same blast radius discovered at
code review time is scope creep, an argument, and a slipped date.

The test: for every consumer the survey named, point at the node that handles it, or at the line
in `Out of scope` that says why it does not need one. There is no third answer.

## Name deliverables, not actions

Every node is named as an **outcome**, not an activity.

| Write this | Not this |
| --- | --- |
| Positional and named placeholder extractor | Refactor the extractor |
| Pre-send parameter guard | Add validation before sending |
| Backfilled `params` on existing templates | Run the backfill script |

This is the rule most teams break, and it is not pedantry.

An outcome name states what must exist when you are done, which is checkable. An action name
prescribes the method, which over-constrains whoever picks it up and hides the acceptance
condition. It also makes the 100% rule enforceable: you can ask "is every deliverable here?"
You cannot meaningfully ask "is every possible action here?"

**Smell test:** if a node name starts with a verb, it is probably an activity. Rename it.

## Journey-shaped sequence

The WBS is still a decomposition of **scope** (deliverables), not a copy of the customer journey
as node names. Journey stages stay in Gate B. What changes is how you set **predecessors**:

- Completing leaf A then B then C should move the customer through journey stages in order (or
  unlock the FRs for the next stage), not only unlock "more backend".
- Prefer predecessor chains that make an early **journey-complete** slice possible — that is the
  first shippable slice on large epics.
- Do **not** name nodes "Stage 2: checkout" or "Phase 1". That smuggles a schedule into scope and
  breaks the deliverable-naming rule.
- Pure enablers (migrations, shared extractors) may precede a stage; say which FR/stage they
  unlock.
- Traceability: every leaf cites the story/FR it serves (or "enables FR-n"); every FR has ≥1 leaf;
  every binding NFR is owned by a leaf or the integration leaf.

**Smell test:** if the full predecessor chain can complete while the customer's first incomplete
journey stage is still impossible until the last leaf, the sequence is module-shaped, not
journey-shaped. Reorder or re-slice.

## How deep to go

Stop at the **work package**: the lowest level at which you can estimate effort and hand it to
one person. Three heuristics for knowing you are there.

- **8/80.** A work package is no less than 8 hours and no more than 80 hours of effort. Below 8
  you are micromanaging. Above 80 you cannot see inside it and the estimate is fiction.
- **Reporting period.** Nothing spans more than one review cycle. If we review weekly, nothing
  takes longer than a week.
- **If it makes sense.** The point of decomposing is control. Stop when splitting further stops
  improving control.

Every node gets a coded id (`1.2.3`) so the hierarchy stays legible when it is pasted into an
issue, a PR description, or a standup note. **That id is the leaf's reference number.** The
GitHub issue title must be `[1.2.3] <deliverable name>` so `/do-work` can sort and resolve
`Depends on 1.2.3` to the right issue.

## Predecessors — implementation sequence on every leaf

The WBS is still a decomposition of **scope** (what must exist), not a list of phases. But every
work package must still declare **implementation sequence** by naming what has to exist first.

On each leaf, write one of:

- `Depends on 1.1.1` — one predecessor
- `Depends on 1.1.1, 1.2.1` — several; all must be done before this leaf starts
- `(none)` — true root; nothing in this epic blocks it

**Omitting the field is not allowed.** A missing predecessor line is treated as an incomplete
plan, not as "unblocked." That is how sequence survives contact with a backlog of 30 issues.

Present the tree with predecessors visible on every leaf:

```
1.2.1 Single source of truth for body parameter names     [M]  Depends on 1.1.1
1.2.2 Pre-send parameter guard                            [S]  Depends on 1.2.1
1.3.1 Backfill script                                     [M]  Depends on 1.2.1
1.1.1 Placeholder extractor (positional + named)          [S]  (none)
```

Collect the same data as an edge list for the epic body. Shipping writes both forms onto each
issue:

1. `Depends on 1.1.1` — durable, works before/without remembering GitHub numbers; `/do-work`
   resolves it via the `[1.1.1]` title prefix.
2. `Blocked by #196` — once issue numbers exist; machine-readable for humans and boards.

Prose ("needs the model first") is not a predecessor.

| Allowed | Not a predecessor |
| --- | --- |
| `Depends on 1.1.1` | "after the model exists" |
| `Depends on 1.1.1, 1.2.1` | "blocked by the foundation work" |
| `(none)` | leaving the section out |

Same-release couplings are predecessors. Soft "nice to do first" preferences are board-only.

## Size every leaf

After the tree exists, tag each work package **S / M / L**:

| Tag | Rough effort | Meaning |
| --- | --- | --- |
| **S** | ≤ ~1 day | Clearly inside 8/80; one focused PR |
| **M** | ≤ ~1 week | Default healthy leaf |
| **L** | Approaches 80h | Split, or write why it cannot |

Optional confidence **H / M / L** next to the size. Sizes are planning signals for capacity and
for catching leaves that failed the 8/80 rule — they are not a schedule.

**Any L leaf must include a split proposal** (or an explicit reason it cannot split). A tree that
is mostly L is a milestone pretending to be an epic.

## Dependency edges (rollup of per-leaf predecessors)

The edge list is not a second source of truth — it is the per-leaf `Depends on` lines collected
in one place for the epic. If a leaf says `Depends on 1.1.1` and the edge list omits it (or the
reverse), the plan is wrong.

```text
1.1.2 blocked by 1.1.1
1.2.1 blocked by 1.1.1
1.3.1 blocked by 1.2.1
6.3   blocked by 6.1      # same-release coupling
```

Shipping turns each edge into `Blocked by #N` **and** keeps `Depends on <WBS id>` on the child
issue body.

## First shippable slice

On a large epic, name the smallest set of leaves that delivers the **earliest customer-journey
win** (or real risk reduction on that path) before the rest lands. Write it as leaf ids + one
sentence of value tied to a journey stage / FR.

If you cannot name a slice, you have probably merged two primary outcomes into one epic. Prefer
splitting, or get explicit agreement to a coupled release.

## Integration leaf

At least one epic-level acceptance criterion must be owned by a specific leaf (end-to-end journey
proof, parity suite, cutover, contract tests). Locally-green children can still fail the outcome;
the integration leaf is what makes parent close criteria real. Record: "Epic does not close until
`<leaf id>` …".

## The failure modes to check for

Run the tree against these before you commit to it.

- **Lopsided branches.** One branch three levels deep, another seven. Averages hide this.
  Look at each top-level branch on its own and ask whether its depth matches its real complexity.
- **Single-child nodes.** A parent with exactly one child adds a layer and zero information.
  It is a sign of filling in a template rather than thinking.
- **Orphan work.** Work attached to a summary node instead of a work package. It means the
  decomposition stopped early and someone is going to improvise.
- **A schedule in disguise.** If your nodes are "Phase 1, Phase 2, Phase 3" or journey stage
  names ("Checkout", "Onboarding"), you have written a plan, not a decomposition of scope.
  Sequence belongs on `Depends on`; journey belongs in Gate B.
- **Module-shaped series.** Predecessor chain only unlocks layers while the customer's first
  incomplete stage stays blocked until the end. Re-slice for an early journey win.
- **No definition of done per leaf.** Element names are too terse to carry it. Each work
  package needs one line saying what is true when it is complete. That is the acceptance
  criteria on the sub-issue — cite FR/NFR ids where relevant.
- **Orphan FRs / stories.** An FR with no leaf, or a leaf with no story/FR (and no "enables FR-n"),
  means Gate B and Gate D disagree.
- **Two primary outcomes smuggled into one root.** If the epic success story needs "and" between
  unrelated wins, split or name a first shippable slice and a coupled-release decision.
- **Implicit dependencies.** If leaf B cannot start without A and that is only in someone's head
  or in prose, the predecessor line is incomplete. Every leaf needs `Depends on …` or `(none)`.
- **Missing WBS id on the issue title.** Without `[1.2.3]` prefixes, `Depends on 1.2.3` cannot be
  resolved and `/do-work` cannot sort the queue.
- **No integration leaf.** Every child can pass while the parent outcome fails.

## Mapping to GitHub

| WBS | GitHub |
| --- | --- |
| Root (the whole scope) | The epic issue |
| Intermediate nodes (branches) | Rows in the epic's **summary table** — one row per branch |
| Work packages (leaves) | **Native sub-issues** titled `[<WBS id>] <name>` |
| WBS dictionary | The acceptance criteria on each sub-issue |
| Per-leaf predecessors | `Depends on <WBS id>` or `(none)` on each leaf body |
| Dependency edges (rollup) | Same data + `Blocked by #N` once numbers exist |
| Out of scope | Separate issues, linked from the epic body but **not** parented to it |
| Soft order, owner, dates, workflow status | Project board fields. Not the tree. Not create-time labels. |
| Epic git isolation | Epic body `**Integration branch:** \`feature/<epic-n>-<slug>\``; leaf PRs use `wbs/<id>-<slug>` into that branch (not `develop`) |

Work packages are attached with GitHub's sub-issue API, not a markdown checklist — see
[shipping.md](shipping.md) for the commands, the summary-table format, and the two gotchas
(`sub_issue_id` is a database id, not an issue number; bulk-fetch or you will time out).

## Worked example

Taking a real one: Meta was rejecting sends with error `#132000` (parameter count mismatch) on
templates that use named placeholders. The cause was that the placeholder extractor only matched
positional `{{1}}` syntax, so named templates were stored with `params = []`, and dispatch then
sent zero body parameters while the UI showed correctly substituted text.

The survey (Gate C) found three things the issue text did not mention: the extractor had **three
call sites**, not one; every template **already stored in the database** was still holding an
empty `params` list and would keep failing after the code fix; and the Infobip importer wrote its
own separate placeholder field, which looked like the same concept but was not. All three become
nodes below. None of them would have appeared in a plan written from memory.

**Bad WBS (activity-oriented, sequenced, no scope boundary):**

```
1. Investigate the bug
2. Fix the extractor
3. Test it
4. Deploy
```

Every node is a verb. None of them is checkable. "Fix the extractor" could mean anything, "Test
it" has no acceptance condition, and nothing here tells you the existing rows in the database
are still broken. This is a schedule pretending to be a plan.

**Good WBS (deliverable-oriented, predecessors on every leaf):**

```
1. Correct template parameter handling for named placeholders

  1.1 Extraction
    1.1.1 Placeholder extractor that recognises both positional and named syntax
          [S]  (none)
    1.1.2 All call sites reading placeholder names through the shared extractor
          [S]  Depends on 1.1.1

  1.2 Send path
    1.2.1 Single source of truth for body parameter names, format-agnostic
          [M]  Depends on 1.1.1
    1.2.2 Pre-send guard that rejects a mismatch between expected and supplied params
          [S]  Depends on 1.2.1

  1.3 Existing data
    1.3.1 Backfill script for templates already stored with empty params
          [M]  Depends on 1.2.1
    1.3.2 Backfill executed against production, with a record of rows touched
          [S]  Depends on 1.3.1

  1.4 Confidence
    1.4.1 Test coverage for named, positional, and mixed templates
          [M]  Depends on 1.2.2
    1.4.2 Regression test proving a mismatch is caught before it reaches Meta
          [S]  Depends on 1.2.2, 1.4.1
         ^ integration leaf for parent AC

Edge rollup:
  1.1.2 <- 1.1.1
  1.2.1 <- 1.1.1
  1.2.2 <- 1.2.1
  1.3.1 <- 1.2.1
  1.3.2 <- 1.3.1
  1.4.1 <- 1.2.2
  1.4.2 <- 1.2.2, 1.4.1

First shippable slice: 1.1.* + 1.2.2 + 1.4.2 — earliest journey win: stops #132000 on named
templates at Send / Fix-a-failure before backfill/UI.

Out of scope:
  - Header and button parameters. Body params only. (Follow-up: #___)
  - The Infobip importer's own placeholder field.
```

Journey / requirements spine this tree serves (from Gate B, abbreviated):

```
Journey:  Edit template → Send message → Fix a failure
US-1 / FR-1  Named placeholders stored on save
US-2 / FR-2  Mismatch rejected before provider
NFR-1        No provider call on mismatch; positional templates stay compatible
```

Every leaf is a thing that either exists or does not. Each one can carry its own acceptance
criteria. `1.3` exists only because of the 100% rule: fixing the code leaves every already-broken
row still broken, and an activity-oriented list will silently drop that. `1.2.2` exists because
the same class of bug had already shipped twice from a different direction, so the deliverable is
not "the fix", it is "the thing that makes the next one impossible". The predecessor series unlocks
**Send** and **Fix a failure** before the backfill branch — journey-shaped, not "finish data last
by accident".

The `Out of scope` block is what stops "while we are in here, let's do headers too" from
happening in the PR review.

## Checklist

Before you commit to a WBS:

- [ ] Gate B spine exists: customer journey, user stories, FR, NFR (or internal-chore exception).
- [ ] You opened the codebase. Nothing here was planned from memory.
- [ ] Nothing in the tree already exists. You searched, and you said where you looked.
- [ ] Anything close that exists is being extended, not rebuilt alongside.
- [ ] Every consumer named in the blast radius has a node, or a line in Out of scope saying why not.
- [ ] Changed surfaces are separate nodes from new ones.
- [ ] Children of every node sum to exactly the parent. Nothing missing, nothing extra.
- [ ] No two siblings overlap.
- [ ] Every node is named as a deliverable. No node name starts with a verb.
- [ ] Every leaf has a coded WBS id; issue titles will be `[id] name`.
- [ ] Every leaf has `Depends on <WBS id(s)>` or explicit `(none)` — never omitted.
- [ ] Predecessor series advances the customer journey (early journey win possible); not module-only.
- [ ] Every FR has ≥1 leaf; every leaf traces to a story/FR or "enables FR-n"; binding NFRs owned.
- [ ] Edge rollup matches the per-leaf predecessor lines exactly.
- [ ] Every leaf is estimable and ownable by one person (8 to 80 hours).
- [ ] Every leaf has a one-line definition of done (cite FR/NFR where relevant).
- [ ] Every leaf has Size S/M/L when this is a large epic; every L has a split proposal or reason.
- [ ] Large epic: first shippable slice is named (leaf ids + journey value).
- [ ] An integration leaf owns at least one parent-level / end-to-end journey acceptance criterion.
- [ ] One primary outcome (or an explicit coupled-release decision) — not two silent epics.
- [ ] No single-child parents.
- [ ] Branch depth matches branch complexity.
- [ ] Interim work is present: migrations, backfills, updated callers, flags, docs, rollback.
- [ ] Out of scope is written down, and follow-ups are linked.
- [ ] Scope structure is not a phase list or journey-stage labels; sequence is via predecessors.
- [ ] Survey surprise (or thin-survey admission) is recorded.

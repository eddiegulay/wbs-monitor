# Decomposing into leaves

Read this before Gate E. It covers how to cut the scope into work packages that `do-work` can build fast, in parallel, and without a question.

## What a WBS is here

A work breakdown structure decomposes **scope**, not time. It answers "what will exist when this is done", never "what happens first". Sequence is a `Depends on` line on each leaf.

The scope it decomposes is the **Ask**, plus whatever the Ask breaks if left unhandled. Nothing else is in the tree.

## The leaf

**A leaf is one PR: one deliverable, one check that can fail, and a file set of its own.**

Every leaf carries all of these. A leaf missing one is not finished:

| Field | Content | Why `do-work` needs it |
| --- | --- | --- |
| WBS id and name | `1.2 Pre-send parameter guard` | Title `[1.2] ...` is how `Depends on 1.2` resolves |
| Trace | `Ask: "<quoted sentence>"` or `Required by: 1.1` | Proof the leaf is in scope |
| Touches | Paths changed or created | Leaves run in parallel only when these do not overlap |
| Size | `S` or `M` | Sets effort and the claim's end date |
| Acceptance criteria | Observable, checkable without reading the diff | The definition of done |
| Pass when | One command or one action in the running system, and the passing result | The check the builder and the merge gate both run |
| Depends on | WBS ids, or `(none)` | Hard sequence |

### Naming

Deliverables, not actions. Name what will exist: "Pre-send parameter guard", not "add validation". A name that starts with a verb gets renamed. The name plus the acceptance criteria must make sense to someone who was not in the conversation.

### Sizing

Sizes describe an agent's run, not a person's week.

| Size | Shape |
| --- | --- |
| `S` | One focused change. A few files in one module. One check proves it. |
| `M` | Several files in one area, or one change with real callers to update. Still one check. |
| Too big | Spans areas, needs two unrelated checks, or you cannot list what it touches. Split it. |

There is no `L`. Something that large is two leaves or an unfinished survey.

### How far to split

**Split until a leaf has one check and one file set, then stop.** Every leaf costs a claim, a branch, a PR, a review decision and a merge, so more leaves is slower, not safer.

Merge two candidate leaves when:

- they touch the same files (they could never run in parallel anyway),
- one cannot be checked without the other,
- one is only the tests, docs or wiring for the other.

Keep them apart when:

- a dependency edge separates them (others build on the first),
- one is a risk boundary: a migration, a shared contract, a money or permission path that should be reviewed alone,
- they live in different repos.

### Touches

List paths as precisely as the survey allows: files where you know them, a directory where you do not. `src/dispatch/params.py, tests/dispatch/test_params.py` beats `backend`.

Two leaves with overlapping Touches and no dependency between them is a planning error: either merge them or add the edge. A leaf with no Touches list runs alone in `do-work`, which removes the parallelism the plan exists to enable.

### Pass when

One check, written so it can fail:

```text
Pass when: `pytest tests/dispatch/test_params.py -k named` passes, and sending template
"order_update" from the sandbox returns 200 with 2 body parameters in the request log.
```

Not a check: "tests pass", "works as expected", "reviewed". If the only possible check is in the running system, say exactly what to do and what to see.

### Tests, docs and cleanup

- The test that proves a criterion ships in the leaf that makes it true. There is no "test coverage" leaf.
- Docs change in the leaf whose behaviour they describe.
- Cleanup that the Ask does not need is Noticed, not a leaf.

## The 100% rule

The leaves sum to exactly the Ask plus what it requires. Check both directions:

- **Nothing missing:** every sentence of the Ask is traced by a leaf, and every dependent the survey marked "breaks without handling" has one.
- **Nothing extra:** every leaf has a trace. A leaf whose trace you have to argue for is Noticed.

## What the survey adds, and what it does not

| Survey finding | In the tree? |
| --- | --- |
| A caller or consumer that breaks when a planned change lands | Yes. Its own leaf, or folded into the leaf that changes the thing if the files overlap. `Required by: <id>` |
| Existing data in the old shape that the change makes wrong | Yes, as a leaf for the code path (migration, backfill job). Running it on production is a human step. |
| A bug, smell or gap next to the work that the change does not cause or worsen | No. Noticed. |
| A second copy of the logic you are changing | If it serves the same behaviour the Ask is about: yes. Otherwise Noticed. |

## Structure

- **Number by scope:** `1.1`, `1.2`, `1.2.1`. Use an intermediate node only when it groups three or more leaves that share a boundary. A small epic is usually flat: `1.1` to `1.6`.
- **No phase nodes.** "Phase 1", "Backend", "Testing" and journey-stage names are a schedule in disguise.
- **No single-child nodes.** A parent with one child adds a layer and no information.
- **No work on a summary node.** If a branch has work that is not in a leaf, the decomposition stopped early.

## Dependencies

Every leaf has `Depends on <ids>` or `Depends on: (none)`.

- Record only **hard** predecessors: B cannot be built or checked until A has merged. Preference is not a dependency.
- Fewer edges means wider waves. Before adding an edge, ask whether B really needs A merged, or only needs to know A's interface. If the interface is settled under Decisions, B does not depend on A.
- Two leaves that must release together: one depends on the other, or both are one leaf. Do not leave it in prose.
- A predecessor in another repo is still `Depends on <WBS id>` (ids are shared across the programme), plus a body line `Blocked by OWNER/REPO#N`, because native relationships do not cross repos.

## The leaf that proves the epic

Locally green leaves can still miss the outcome. Name the leaf whose Pass when check proves the epic acceptance criteria end to end, and record it on the epic: `Epic does not close until <id> passes`.

Usually this is the last leaf on the main path, with an end-to-end criterion added to it. Create a separate integration leaf only when no leaf's own check can show the whole outcome (several repos, a cutover).

## First shippable slice (large epic)

The smallest set of leaves that delivers the earliest real win. Write it as leaf ids plus one sentence of value. If you cannot name one, two outcomes are probably merged in one epic.

## Human steps

A production backfill, a deploy, a flag flip, a vendor console change: an agent cannot and should not do these. List them on the epic under Decisions as `Human step: <what>, after <leaf id>`. They are not leaves.

## Worked example

**Ask (issue text):** "Sends fail with Meta error #132000 on templates that use named placeholders. Make named-placeholder templates send."

**Survey:** the extractor in `core/templates/placeholders.py:41` matches only positional `{{1}}`. Named templates are stored with `params = []`. Dispatch (`dispatch/meta/payload.py:88`) builds body parameters from that list. Two other callers read the list: the preview endpoint and the cost estimator. Both index it by position, so once 1.1 stores names they raise on every named template. 212 stored templates have named placeholders and an empty list. Also seen: the estimator rounds differently from billing (`billing/estimate.py:57`), unrelated to placeholders.

**Decision asked:** existing rows, re-extract on read or backfill once? Answer: backfill once.

**Tree:**

```text
1.1 Named-placeholder extraction                                   S
    Trace: Ask: "Make named-placeholder templates send"
    Touches: core/templates/placeholders.py, tests/core/test_placeholders.py
    Pass when: pytest tests/core/test_placeholders.py passes with a named and a mixed template
    Depends on: (none)

1.2 Dispatch body parameters for named placeholders                M
    Trace: Ask: "Sends fail with Meta error #132000"
    Touches: dispatch/meta/payload.py, tests/dispatch/test_payload.py
    Pass when: sandbox send of a named template returns 200 and the request log shows
               one body parameter per placeholder
    Depends on: 1.1
    Proves the epic.

1.3 Stored-template backfill command                               S
    Trace: Required by: 1.2 (212 stored templates have params = [])
    Touches: core/templates/management/backfill_params.py, tests/core/test_backfill.py
    Pass when: the command run on a database copy leaves 0 named templates with empty params
    Depends on: 1.1

1.4 Preview and cost estimate on named placeholders                S
    Trace: Required by: 1.1 (both index params by position and raise once names are stored)
    Touches: api/templates/preview.py, billing/estimate.py, their two test files
    Pass when: pytest -k "preview or estimate" passes with a named template fixture
    Depends on: 1.1
```

**Human step:** run the backfill command on production, after 1.3.

**Noticed, not planned:** estimator rounding differs from billing (`billing/estimate.py:57`).

What this shows: four leaves, not twelve. The backfill is in the tree because the Ask fails for stored templates without it, and the two extra callers because the change would break them. The rounding bug is real and is not in the tree. After 1.1 merges, 1.2, 1.3 and 1.4 touch different files and run as one wave.

## Checklist before shipping

- [ ] Every leaf has a trace to the Ask or `Required by`.
- [ ] Every leaf name is a deliverable, not an action.
- [ ] Every leaf has Touches, Size, acceptance criteria, Pass when, and Depends on.
- [ ] Every Pass when names a command or an action and could fail.
- [ ] No two leaves without an edge between them share a path in Touches.
- [ ] No leaf exists only for tests, docs or cleanup.
- [ ] Every dependent the survey marked as breaking has a leaf; nothing from Noticed does.
- [ ] No phase nodes, no single-child nodes.
- [ ] Every edge is a hard dependency.
- [ ] One leaf is named as proving the epic.
- [ ] No open decision that changes the code remains.
- [ ] No em dashes or en dashes anywhere in the plan.

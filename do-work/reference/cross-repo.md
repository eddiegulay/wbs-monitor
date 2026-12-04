# Cross-repo programmes

Read this when the programme spans more than one repository. A cross-repo feature is not three
campaigns that happen to share a name: it is **one dependency graph whose edges cross repository
boundaries**, and the whole point of driving it from one supervisor is that those edges get
honoured.

## The shape

`/plan-work` ships a cross-repo feature as **one epic per repo, sharing one WBS numbering**. A leaf
keeps its WBS id in whichever repo its code lives in, so `1.6.4` exists exactly once across the
programme, and a dependency on it resolves the same way from any repo.

```
BRIQ-BLOCK/BRIQ-PILOt#539          [1.1.1] [1.2.2] [1.6.3] [1.6.5] …
BRIQ-BLOCK/BriqMessageEngine#9     [1.6.4] [1.6.11] …
BRIQ-BLOCK/BriqPilot-Frontend#174  [1.4.3] [1.6.14] …
```

Each repo has **its own integration branch**, conventionally the same slug in all of them
(`feature/customer-email-channel`). Each repo's leaves PR into that repo's branch. There is no
cross-repo branch and no cross-repo PR.

## Resolving a dependency across repos

`Depends on <WBS id>` is repo-agnostic and always resolvable: search every epic in the programme
for the child whose title starts with `[<id>]`. There is exactly one, or the plan is broken.

`Blocked by` is written with the repo when it crosses:

```text
Blocked by BRIQ-BLOCK/BriqMessageEngine#13
```

Resolve it as written. Also honour the native relationship where the org supports it, remembering
it only records **same-repo** blockers:

```bash
gh api repos/<repo>/issues/<n>/dependencies/blocked_by --jq '.[] | {number, state}'
```

So a cross-repo blocker exists **only** in the body text. Parse it. An open cross-repo predecessor
blocks the leaf exactly as a same-repo one does, and the most common way a cross-repo campaign goes
wrong is treating a body-only blocker as advisory.

## Contract-first

When an edge crosses repos it is almost always a **wire**: a queue name, a job payload shape, a
column, an HTTP contract, an environment variable. Three rules:

1. **The contract leaf lands before either side.** If the programme has a wire-contract leaf, it is
   a predecessor of both the producer and the consumer, and nothing that touches the wire runs
   before it is merged.
2. **Producer before consumer**, always, unless the change is additive on the producer side. A
   consumer merged first reads a field nobody writes.
3. **Producer and consumer never share a wave**, even when the graph technically allows it. The
   consumer's implementer must be able to read the merged producer, not guess at it.

## Additive steps beat co-deploys

A cross-repo change that requires both repos to deploy at the same instant is a change that will be
deployed wrongly at least once. Where the plan replaced a rename with additive steps (add the new
column, dual-write behind a flag, switch reads, drop the old constraint), **do not helpfully
collapse them back into one leaf** because it looks like less work. The steps exist because the
intermediate states must each be independently deployable.

If a leaf's diff would break the other repo's currently deployed code, that leaf is wrong even if
its acceptance criteria pass.

## Coupled leaves

When two leaves genuinely cannot land apart, the plan says `Ships with`. Then:

- They enter a wave **together or not at all**.
- Each still gets its own worktree, branch, PR, and reviewer, in its own repo.
- **Both merge in the same close-out**, back to back, or neither merges. If one clears review and
  the other is rejected, hold the approved one unmerged and re-run the rejected one. If the second
  fails twice, park both.
- Each PR body links the other.

## Keeping the repos moving together

A cross-repo programme starves one repo unless the frontier is ordered for it. The out-degree
ordering in `campaign.md` mostly handles this, but check per wave: if one repo has had no leaf in
flight for two consecutive waves while it has ready leaves, admit one even if a higher-out-degree
leaf elsewhere loses its slot. A repo that finishes last by three weeks is a delivery date, not a
detail.

Watch for the opposite failure too: a repo whose leaves are all blocked on another repo is not
starving, it is waiting correctly. Say which it is in the campaign comment rather than reordering
on a hunch.

## The epic gate, multiplied

Every repo in the programme reaches its epic gate before **any** of the develop PRs opens. Then
open them all, and state the required **merge and deploy order** on each PR body:

```text
Merge order: BriqMessageEngine#9 then BRIQ-PILOt#539 then BriqPilot-Frontend#174.
The engine writes the new column, the backend reads it, the frontend surfaces it.
Deploying the backend before the engine leaves the field null for live traffic.
```

Getting the order wrong at the end wastes the care taken to get it right for 50 leaves. It is the
last thing the supervisor does and it is worth being explicit about.

## Reporting

Each repo's epic gets its own campaign status comment, and each names the programme-wide position:

```text
Programme: 41 / 52 done. This repo: 24 / 29.
Waiting on: BriqMessageEngine#13 (blocks 1.6.5, 1.6.6 here).
```

Someone reading one epic should be able to tell whether the feature is on track without opening
the other two.

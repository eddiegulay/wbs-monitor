# GitHub issue mode

Read when the input is a GitHub issue or epic. These steps wrap the loop in SKILL.md: preflight, pick, epic context, claim, re-verify, branch, verify, PR. The scope lock, verification and review rules in SKILL.md still govern; where this file says "implement", the main session writes the code unless SKILL.md's subagent rule applies.

## Step 0: Preflight

Before touching anything.

**Decide the mode first.** If the argument is an epic (it has native sub-issues), or the user asked
to finish a feature rather than an issue, go to `reference/campaign.md` after this preflight and run
the campaign cycle. The preflight below runs either way, once, in the supervisor.

**The working tree must be clean.** If it is dirty, **stop and ask**. Do not stash, do not reset,
do not discard. Someone else's uncommitted work is not yours to move, and a stash is not a safe
place to put it: stashes collide and get lost.

**Sync and prune:**

```bash
git fetch --all --prune
```

**Establish the gitflow topology** for this repo (do not assume it, check):

```bash
git branch -r          # is there a develop? a master as well as a main?
```

**Discover how this repo tracks board status and execution dates** (once per run). See
`reference/status.md` and `reference/dates.md`:

```bash
gh label list
# If the org/repo uses Projects V2, find the Status field
# (Backlog / Ready / In progress / In review / Done)
# Discover org issue fields, including Start date + End date / Target date
```

**Clean up finished branches from previous runs.** This is a **safety net, not the primary place**.
A campaign deletes each leaf's branch and worktree in its own close-out (`campaign.md` section 6), so
in a healthy campaign this step finds nothing. What it catches is leaf mode, whose PRs are merged by
a human later, and runs that died mid-leaf:

```bash
gh pr list --state merged --author @me --limit 20 --json number,headRefName,baseRefName,closingIssuesReferences
```

For each merged PR:

1. Move linked issues to **Done** on the board (status field / labels) if not already. Do **not**
   `gh issue close` yourself if GitHub already closed them via `Closes #N`. If they are still open
   after merge, comment and ask; do not silently close.
2. Remove its worktree if one is left, then delete the local branch and the remote branch if it
   still exists. Report what you cleaned. The sweep in `campaign.md` section 6 does all three.
   - Head `wbs/…` merged into `feature/<epic-…>`: delete the `wbs/` branch only. Keep the epic
     `feature/` branch.
   - Head `feature/<epic-…>` merged into `develop`: delete the epic feature branch (leaves should
     already be gone).
   - Squash merges need `branch -D`, so **match every branch against a merged PR before deleting
     it**, one by one. Do not force-delete a `wbs/` branch on the assumption that it must be done.
   - Check the clone is on its trunk and clean (`git rev-parse --abbrev-ref HEAD`). A dead run, or an
     agent that ignored its briefing, can leave the shared clone sitting on a leaf branch, and that
     also blocks deleting it.

If `delete-branch-on-merge` is off for the repo, say so and offer to turn it on:

```bash
gh repo view --json deleteBranchOnMerge -q .deleteBranchOnMerge
gh repo edit --delete-branch-on-merge          # only with the human's agreement
```

**Clean up stale worktrees** from previous runs, so `git worktree add` does not fail later:

```bash
git worktree list
git worktree prune
```

Remove any `.worktrees/<wbs-id>-…` whose leaf is merged or closed. If one has uncommitted changes,
**stop and ask**, same as a dirty tree.

**WIP cap.** Count your open, unmerged PRs **based on `develop`** (or the repo trunk). If you have
**2+** awaiting human review, **ask** before opening another. That is the human's queue and flooding
it defeats the process.

Leaf PRs based on an epic integration branch are **not** counted against this cap in campaign mode:
the supervisor reviews and merges them itself within the wave, so they never sit in a human's queue.
Wave width bounds them instead (`campaign.md`).

## Step 1: Pick

**Campaign mode does not run this step as written.** It applies the same filters to every leaf at
once to build the ready frontier, then selects a wave from it (`campaign.md` sections 3 and 4).
Read this step for the filters and the ordering; read `campaign.md` for what to do with them.

If given an issue number, **still run every Ready / Unblocked / Eligible check below.** Do not
skip to Claim. On failure: report why, do not claim, offer `/plan-work` or a different issue.

Otherwise, pick. Fetch open issues (raise the limit or filter by label/milestone if the repo is
large; `limit 100` is a starting point, not a guarantee):

```bash
gh issue list --state open --limit 100 \
  --json number,title,body,labels,assignees,url
```

Apply the filters in `reference/pick.md`, in order: **Eligible -> Ready -> Unblocked**, then sort
(dependency order, then first-shippable-slice preference inside an epic, then WBS id within that
epic, then priority).

Report what you picked and, briefly, what you passed over and why. A silent pick is unauditable.

### Step 1b: not ready

No acceptance criteria, missing predecessors section, missing `[WBS id]` title on a work package,
an epic filed as if it were a leaf, or an open decision in the body means a planning problem. A
missing journey, stories, FR/NFR, `Serves:`, `Touches` or `Pass when` is not one (`pick.md`).

Invoke `/plan-work <number>` on it. That skill surveys, decomposes, and **asks the human before
creating anything**. Once workable sub-issues exist, resume Step 1.

Do not work an unplanned issue by inferring what it probably meant.

### Step 1c: ensure Ready on the board

Before claiming, the issue must show **Ready** on the board (see `reference/status.md`).

- If it is `Backlog` / `Ideas` / unset but passes Ready filters, move it to **Ready**, then continue.
- If it is already `In progress` or `In review` and assigned to someone else, it is not eligible.
- If it is already `In progress` and assigned to you from a crashed run, confirm with the human
  whether to resume or release.

## Step 2: Load the parent epic (before claim)

**Do this before claiming and before writing code.** A leaf without epic context is how Decisions
and Out of scope get violated.

Resolve the parent (native sub-issue parent, or `Parent: #N` / `Part of #N` in the body). Then
read the epic fully. Follow `reference/epic-context.md`.

You must be able to state, before claiming:

1. **Primary outcome** and epic-level acceptance criteria
2. **What this leaf is for:** its `Trace` line (the part of the epic's Ask it delivers, or the
   leaf that requires it). On a large epic, also the journey stage and FR from its `Serves:` line
3. **Decisions / assumptions** that bind this leaf
4. **Out of scope** (binding; do not expand into it)
5. **Where this leaf sits in the flow**: predecessors, what it unblocks, first shippable slice,
   integration leaf / ships-with constraints
6. **Blast-radius notes** on the epic that still apply

If there is no parent (true standalone work package), say so and continue with the issue alone.

If the epic context contradicts the leaf (or the leaf is orphaned from a checklist epic with no
native parent), **stop and ask**. Do not guess.

## Step 3: Claim + dates + In progress

**Self-assign the issue to yourself** (the logged-in `gh` account). This is the claim, and it is
the durable record of who took the issue: keep it assigned through completion. Only remove it on
abort (see Abort hygiene). Never assign someone else.

```bash
gh issue edit <n> --add-assignee @me
```

Immediately set **Start date** to today's local date and **End date** to the target completion
date, following `reference/dates.md`. Do this only now, after claim, never during planning,
triage, or Ready. `dates.md` always yields an end date; do not stop to ask for one.

For an epic leaf, inspect native sibling work packages and roll up boundary dates:

- First WBS item to start: set the parent epic Start date from this leaf.
- Last WBS item to start: set the parent epic End date to the latest target End date across all
  leaves.
- One-leaf epic: set both parent dates.

Do not identify first/last by WBS number or issue creation order. Follow `reference/dates.md`.

Then move board status **Ready -> In progress** (`reference/status.md`). Verify both date fields
on the leaf, any required epic rollup, and the status transition.

Comment on the issue: starting work, chosen **leaf branch** and **PR base** (epic
`feature/<epic-n>-…` or `develop` for standalone), Start date, target End date, epic date rollup
(first / last / unchanged), and one line on which epic outcome this serves. Claim before working,
not after. It is what stops two runs colliding.

**Abort hygiene.** On any stop after claim (stale plan, blocked mid-flight, user abort, cannot
meet an AC): **unassign yourself**, move status back to **Ready** (or **Backlog** if it must
return to planning), and comment why. Preserve the Start date as history and identify the End date
as no longer active. A claimed-and-abandoned issue bricks the queue.

## Step 4: Re-verify the plan against the current code

**Do not skip this. It is cheap and it catches the worst failure mode.**

The issue's "What already exists" / "What gets touched" sections are claims about the codebase
made at planning time. Code moves. Someone may have already done this. Re-check against the epic
Decisions too: the leaf may be fine while the approach violates an epic constraint.

Open the files the issue names. Confirm they exist and still say what the issue thinks they say.

- **The issue is stale** (work already done, file gone, code no longer matches): **stop**. Report,
  comment, unassign, status -> Ready or Backlog per abort hygiene. Do not improvise a new plan.
- **The issue holds up**: continue.

## Step 5: Branch, under gitflow (epic isolation)

One issue, one branch, one PR, unless `reference/epic-context.md` says this leaf **ships with**
another (lockstep). Then stop and ask: one PR, stacked PRs, or defer.

**Do not land epic leaves on `develop`.** Follow `reference/branching.md` in full. Short version:

- **Parent epic exists:** ensure `feature/<epic-n>-<slug>` exists (create from `origin/develop` if
  needed). Cut `wbs/<wbs-id>-<slug>` from that epic branch. PR **into the epic branch**.
- **No parent (standalone):** `feature/<n>-<slug>` (or `bugfix/…`) from `develop`, PR into
  `develop`.
- **Hotfix only:** from `main`, PR into `main` and `develop`, after asking.

Measure that `develop` is actually the trunk before creating or updating an epic branch. Names lie:

```bash
git fetch --all --prune
git log -1 --format="%h %ad %s" --date=short origin/develop origin/main origin/master
git rev-list --left-right --count origin/develop...origin/master
```

- `develop` current: use it as the root of the epic integration branch.
- `develop` **behind** the active trunk: **stop and ask.**

**Cut from `origin/<base>`, not from a dirty local trunk.** Check branch-name collisions on
`git branch -r`.

| Issue | Branch | Cut from | PR base |
| --- | --- | --- | --- |
| Epic leaf (has parent) | `wbs/<wbs-id>-<slug>` | epic `feature/<epic-n>-…` | epic `feature/<epic-n>-…` |
| Standalone feature/chore | `feature/<n>-<slug>` | `develop` | `develop` |
| Standalone bug (not prod) | `bugfix/<n>-<slug>` | `develop` | `develop` |
| Production emergency | `hotfix/<n>-<slug>` | `main` | `main` **and** `develop` |

Use `feature/` for epic integration and standalone features, never `feat/`. Use `wbs/` for every
leaf under an epic. Never commit to `main`, `master`, `develop`, or the epic `feature/` branch
while doing leaf work.

**Multi-repo.** If the issue or epic names another repository, do not pretend one integration
branch covers it. State which remotes you will touch, which bases, and how PRs will link, or ask.

Build what the issue's acceptance criteria describe. Match surrounding code for naming and
structure. Follow `reference/implementation.md`: minimal comments and docstrings, no copied
logic, no new coupling you would regret at scale.

**Scope discipline.** Mid-flight discovery has exactly two legal moves:

1. Genuinely part of this deliverable and missed: add it, say so in the PR.
2. Not part of it: one line under **Noticed, not done** in the PR body, with `file:line`. Do not
   grow the diff, and do not open an issue unless the user asks.

### Blast radius (outside the working tree)

Read before any migration, control run, or push.

- **Never trust a DB URL you set.** Print the DSN the *app* resolves and assert on it. Use a
  throwaway DB. Test upgrade and downgrade.
- **Commit before toggling files** for control runs. Never `git stash`.
- **Never move shared branches** without explicit agreement. Know what CI/deploy a push triggers.
- Baseline global counts and failing tests against `origin/<base>` before claiming ownership of
  failures.

## Step 6: Verify against the criteria

**Run the leaf's `Pass when` check first.** It is the one check the plan chose because it can
fail; record the command or action and what you observed. Before running it, name the result that
would fail it. A leaf with no `Pass when` (older plan): pick the one check that proves the main
criterion and say which.

Then go through the acceptance criteria **one at a time** and confirm each is covered by that check
or exercise it separately.

Prefer the **running system** when the AC implies end-to-end behaviour. For pure model / library
leaves, unit or contract tests named by the AC are enough; do not fake an E2E run. If the issue
lists specific test files, run them.

For each criterion, record **what you did and what you observed**. That evidence goes in the PR.

If a criterion **cannot** be met: stop, do not tick it, abort hygiene (unassign + status). An
honest miss beats a lying checklist.

## Step 7: Open the PR + In review

Bring the branch up to date with **its PR base** (epic `feature/…` for leaves, `develop` for
standalone), push, open the PR. Follow `reference/pr.md` (body template and **post-create audit**).

```bash
# Epic leaf (default when parent exists):
git fetch origin feature/<epic-n>-<slug>
git rebase origin/feature/<epic-n>-<slug>    # or merge, if that is the repo convention
git push -u origin wbs/<wbs-id>-<slug>
gh pr create --base feature/<epic-n>-<slug> --title "[<wbs-id>] ..." --body-file <file>

# Standalone only:
# gh pr create --base develop ...

# Hotfix only (after asking):
# gh pr create --base main ...  (+ second PR into develop)
```

**Leaf `--base` must be the epic integration branch**, not `develop`. Retarget if you got it wrong.
`--base develop` is correct only for standalone work packages and for the eventual epic-landing PR.

Then move board status **In progress -> In review**. Comment on the issue with the PR URL.

Confirm:

```bash
gh pr view --json baseRefName,headRefName,url
```

Run the PR audit in `reference/pr.md`. Fail-closed: fix before you report done.

## Step 8: Stop, or continue the campaign

**Leaf mode terminal state: PR open, issue In review, awaiting review.** You do not close the issue
and you do not merge the PR.

Report: epic outcome this served, Start and target End dates, what you built, AC evidence, status
transitions you made, anything you could not verify, anything you opened.

Then end the run. Do not ask whether to continue: a leaf was requested and it is delivered. Name the
next ready leaf in one line so the user can pass it, or pass the epic to run the rest.

**Campaign mode does not stop here.** The supervisor takes the returned leaf through the merge gate
(`reference/pr.md`), merges it into the epic integration branch, marks it Done, comments, removes
the worktree and deletes the leaf branch (local and remote), compacts, and continues the cycle. It stops only at the epic gate or a stop condition
in `reference/campaign.md`, and it does not ask permission between leaves: the user asked for the
feature, not for each leaf.

## Hard rules

**The two gates that never move**

- **Never merge an epic branch into `develop`, and never close an epic.** Landing a feature on the
  trunk is the human's decision, in both modes.
- **Never merge a leaf PR in leaf mode.** Leaf mode's terminal state is a PR awaiting review.
  Merging leaves is a campaign-mode power, and only after the merge gate in `reference/pr.md`.

**Claiming and the board**

- **Always self-assign on claim** (`@me`), and keep the assignment through completion. Remove it
  only on abort or park. Never assign anyone else. In a campaign the **supervisor** claims, not the
  agent, so a dead agent still leaves a truthful board.
- **Never populate Start / End date during planning, triage, or Ready.** Set both only on claim;
  verify the values.
- **Never invent an End date.** Use an explicit target or the size rule in `reference/dates.md`.
- **Never miss epic date rollup.** First WBS claim sets epic Start; last sets epic End from the
  latest leaf target. Determine boundaries from native siblings, not WBS numbering.
- **Never leave board status stale**, and never leave an issue silent. Claim, PR, merge, park, and
  abort each get a comment; each epic carries one campaign comment, edited in place.
- **On abort or park after claim: unassign, fix board status, comment the reason.** A
  claimed-and-abandoned issue bricks the queue.

**Picking**

- **Never skip Ready / Unblocked filters** because a number was passed in.
- **Never start without loading the parent epic** when one exists.
- **Never work an issue with no acceptance criteria**, or missing predecessors / WBS id when
  required. Send it to `/plan-work`.
- **Never start a blocked issue**, and never treat a body-only cross-repo `Blocked by` as advisory.
- **Never start half of a coupled pair** without a ships-with plan.
- **Never re-dispatch a parked leaf.** Parking is a decision; clearing it is a human's.

**Branching**

- **Never commit to `main`, `master`, `develop`, or an epic `feature/` branch** during leaf work.
- **Never open an epic-leaf PR with `--base develop`.** Base is the epic integration branch.
- **Never run two concurrent leaves in one working tree.** One worktree per in-flight leaf.
- **Never create a second integration branch name** for an epic. Reuse the recorded one.
- **Never `git stash`, reset, or discard someone else's uncommitted work**, and never discard your
  own via checkout toggles. Commit first.
- **Never move a shared branch or force-push** without explicit agreement.

**Building**

- **Never grow the diff beyond the issue.** New work is a Noticed line, and an issue only if the
  user asks.
- **Never replicate existing logic** when extension or reuse is possible.
- **Never introduce avoidable coupling** between modules that should stay independent.
- **Never add narrative comments** or padded docstrings. See `reference/implementation.md`.
- **Never add attribution lines to commits** (no `Co-authored-by`, `Generated with`, tool sign-off).
- **Never use em dashes or en dashes** in code, comments, docs, commits, PRs, or issue text.

**Verifying**

- **Never tick a criterion you did not verify.** A criterion you cannot exercise is not met: abort.
- **Never write a test that proves no acceptance criterion**, and never run a full suite where a
  targeted run proves the AC. See `reference/testing.md`.
- **Never report a green suite you have not baselined** against `origin/<base>`, and never claim
  ownership of a failure you inherited.
- **Never merge over a failing check** on the grounds that it looks unrelated. Baseline it first.
- **Never merge on an unfixed reviewer REJECT**, and never use `gh pr merge --admin`.
- **Never re-review a fix, and never dispatch a reviewer for a leaf a quick pass can clear.** One
  round is the budget; anything non-blocking is a Noticed line in the PR body.
- **Never run a DB write without proving which database the app hits.**


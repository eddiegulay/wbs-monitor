# Campaign mode: drive a programme to delivery

Read this when the argument is an epic, a set of epics, or the user asks to "finish the feature"
rather than "do issue N".

Leaf mode does one issue and stops. **Campaign mode keeps going until the programme is delivered
or a stop condition fires.** It does that by repeating one cycle:

```
derive progress  ->  compute ready frontier  ->  select a wave
      ^                                                |
      |                                                v
 compact  <-  merge + mark done  <-  review  <-  implement (parallel agents)
```

Every cycle derives its state from GitHub and discards its detail on the way out, so the campaign
runs at a bounded context cost no matter how many leaves it drives.

The main session is the **supervisor**. In a campaign of many independent leaves it delegates implementation so its context holds the graph. Leaves that share files (same managers, models or modules) are not parallel work: run them sequentially, and the supervisor writes them itself when that is faster than briefing an agent. See `agents.md`.

## 1. Resolve the programme

The unit of work is a **programme**: every epic that shares one WBS numbering, across every repo.

```bash
gh issue view <epic> --json number,title,body,url
```

From the epic body, collect:

- **Sibling epics.** Cross-repo programmes name each other (`Also: <repo>#<n>`) and the epic body
  carries the shared WBS summary table. Follow every reference and read those epics too.
- **Integration branch** per repo.
- **First shippable slice**, **integration leaf**, **Decisions**, **Out of scope**, **blast radius**.

Then list the leaves of every epic in the programme:

```bash
gh api repos/<repo>/issues/<epic>/sub_issues?per_page=100 \
  --jq '.[] | {number, title, state}'
```

Follow-ups linked from the epic body are **not** members. Only native sub-issues are.

State the programme once, before doing anything:

```text
Programme: customer email channel
  BRIQ-BLOCK/BRIQ-PILOt#539        29 leaves   feature/customer-email-channel
  BRIQ-BLOCK/BriqMessageEngine#9   11 leaves   feature/customer-email-channel
  BRIQ-BLOCK/BriqPilot-Frontend#174 12 leaves  feature/customer-email-channel
  52 leaves, shared WBS numbering
```

If the argument is a single leaf, this is not campaign mode. Run leaf mode.

## 2. Derive progress from GitHub, every cycle

**There is no local state file.** Progress is a query, so a killed run leaves nothing to repair and
a human looking at the board sees exactly what the supervisor sees.

Per leaf, derive one of:

| State | How it is derived |
| --- | --- |
| **done** | issue closed, or its PR merged into the epic integration branch |
| **in flight** | assigned to you and an open PR exists, or an agent is running for it now |
| **parked** | open, has a `do-work:parked` comment from this campaign with a reason |
| **blocked** | open, and at least one predecessor is not done |
| **ready** | open, unassigned, passes the Ready filters in `pick.md`, all predecessors done |

```bash
gh pr list --repo <repo> --base feature/<slug> --state merged --limit 100 \
  --json number,title,headRefName,closingIssuesReferences
gh issue list --repo <repo> --state all --limit 200 \
  --json number,title,state,assignees,labels
```

A leaf whose PR merged but whose issue is still open is **not** done: close the loop (board Done,
close the issue) before continuing. That is the most common drift.

Resuming an interrupted campaign is the same code path as starting one. Do not special-case it.

## 3. Compute the ready frontier

For every open leaf, resolve predecessors using `pick.md` (`Depends on <WBS id>`, `Blocked by #N`,
and the native `dependencies/blocked_by` relationship, which is authoritative when present).
Cross-repo refs resolve per `cross-repo.md`.

The **frontier** is every leaf whose predecessors are all done and which passes Ready.

- **Frontier empty, open leaves remain, nothing in flight:** deadlock. Print the open leaves and
  their unmet predecessors, and stop. Do not guess an order.
- **Frontier empty, work in flight:** wait for the wave, do not start a new one.
- **Frontier empty, no open leaves:** the programme is complete. Go to the epic gate (section 8).

## 4. Select a wave

A **wave** is the set of frontier leaves that will run concurrently. Order the frontier:

1. Leaves on the **first shippable slice** first.
2. Leaves that unblock the most other leaves next (highest out-degree in the dependency graph).
   This is what keeps a cross-repo programme from starving one repo.
3. Ascending WBS id inside the same epic.

Then walk that order and admit a leaf into the wave only if it collides with nothing already
admitted. **Collision rules, all hard:**

- **Same file.** Two leaves whose declared touched paths intersect. Serialize them.
- **Same migration head.** At most **one** migration-authoring leaf per repo per wave. Two agents
  writing alembic revisions in parallel produce two heads and a manual merge.
- **Same shared module.** Two leaves that both name the same dispatcher, service, or router as
  changed, even if the exact files differ.
- **Producer and consumer of the same wire.** A leaf that changes a cross-repo payload, queue name,
  or column, and a leaf that reads it, never share a wave even when the graph allows it.
- **Coupled leaves** (`Ships with`) are admitted **together or not at all**. See `cross-repo.md`.

Touched paths come from the leaf's `### Touches` section plus the Step 4 re-verification. If a
leaf does not say what it touches (an older plan), ask one read-only agent for the paths it will
change before selecting the wave; if that is still unclear, treat it as colliding with everything in
its repo and run it alone.

**Wave width: default 3, hard cap 6.** Width is bounded by merge serialization and review capacity,
not by how many leaves are ready. Without a subagent mechanism, width is 1 and everything else in
this file is unchanged.

Announce the wave before starting it:

```text
Wave 4  (3 leaves, frontier had 7)
  [1.6.3] BE #558  add recipient_email column          worktree .worktrees/1.6.3-recipient-email
  [1.4.3] FE #178  email section shell                 worktree .worktrees/1.4.3-email-shell
  [1.2.2] BE #549  IMAP fields on EmailSendingConfig    worktree .worktrees/1.2.2-imap-fields
  held back: 1.6.4 (consumer of 1.6.3), 1.1.10 (same file as 1.2.2), 1.6.11, 1.5.2, 1.9.1
```

## 5. Run the wave

For each leaf in the wave, in one dispatch so they run concurrently:

1. **Claim it in the supervisor**, not in the agent: assign `@me`, set Start and End dates
   (`dates.md`), move board to In progress, comment the claim. Claiming centrally is what stops
   two waves colliding, and it means a dead agent still leaves a truthful board.
2. **Create the worktree** from the repo's integration branch (`branching.md`).
3. **Dispatch an implementer agent** with the briefing in `agents.md`.
4. When it returns, **decide whether it needs a review at all** (`agents.md` risk triggers). Most
   leaves do not: they merge on the implementer's AC evidence and the supervisor's re-run of the
   `Pass when` check (`pr.md` merge gate, item 4). Dispatch a reviewer only for tenancy
   or authorization, money, a contract others build on, something destructive or irreversible, or a
   leaf whose implementer flagged doubt. One round, no re-review.

Implementer and reviewer for different leaves overlap freely. Do not wait for the whole wave to
finish implementing before closing out any of it.

## 6. Close out each leaf

As each leaf clears review, and one leaf at a time (merges serialize):

1. **Gate.** Every check in the merge gate of `pr.md` must pass. An unfixed reviewer `REJECT` never
   merges; a fixed one merges on the implementer's report without a second review.
2. **Merge the leaf PR into the epic integration branch**, squash, delete the branch:
   ```bash
   gh pr merge <n> --repo <repo> --squash --delete-branch
   ```
3. **Close the issue yourself.** `Closes #N` does **not** fire here: GitHub auto-closes only on merge
   to the repository's default branch, and every leaf merges into the epic integration branch. So the
   supervisor closes it (`gh issue close <n> --reason completed`), moves the board to **Done**, and
   comments the outcome. Keep `Closes #N` in the PR body anyway: it is the durable PR-to-issue link,
   and it does the closing later when the epic branch reaches the trunk.
4. **Remove the worktree and delete the leaf branch.** Both, now, in the same close-out. A leaf that
   is merged and Done has no branch and no worktree left anywhere.
   ```bash
   git -C <repo> worktree remove ../.worktrees/<wbs-id>-<slug>
   git -C <repo> worktree prune
   git -C <repo> branch -D wbs/<wbs-id>-<slug>
   ```
   Three things make this fiddlier than it looks:
   - `gh pr merge --delete-branch` deletes the **remote** branch only. The local one survives every
     time, which is how a repo ends up with a drawer of dead `wbs/` branches.
   - `git branch -d` **refuses** after a squash merge, because the squash commit is not a descendant
     of the leaf tip. `-D` is required. That makes it your job to confirm the PR actually merged
     before forcing: check `gh pr view <n> --json state,mergedAt` (or match the branch against
     `gh pr list --state merged`), and never `-D` a branch you have not confirmed.
   - The branch cannot be deleted while something is checked out on it. If an agent checked it out in
     the shared clone despite being told not to, `git -C <repo> rev-parse --abbrev-ref HEAD` shows it:
     restore the clone to its trunk first, after confirming it is clean. Removing the worktree does
     not undo a checkout someone made in the shared clone.
5. **Prove it is gone.** The close-out is not finished until both of these print nothing for this
   leaf:
   ```bash
   git -C <repo> fetch --prune -q
   git -C <repo> worktree list | grep '<wbs-id>-<slug>'
   git -C <repo> branch -a --list '*wbs/<wbs-id>-<slug>'
   ```
6. **Update the campaign comment** on that repo's epic (section 9).
7. **Compact** (section 7). The leaf is finished; nothing about it needs to stay in context.

**Merge order inside a wave is ascending WBS id**, so the epic branch history reads in plan order.

**Sweep.** Per-leaf cleanup gets skipped when an agent dies or a merge is retried, so do not rely on
it alone. Run this in each repo at the start of a campaign, before selecting every wave, and before
the epic gate. It deletes a branch only when a merged PR has exactly that branch's tip commit, so a reused branch name with new commits is never touched, and it never forces a worktree with uncommitted changes. It reports the rest:

```bash
cd <repo> && git fetch --prune -q && git worktree prune
for b in $(git for-each-ref --format='%(refname:short)' 'refs/heads/wbs/*'); do
  tip=$(git rev-parse "$b")
  pr=$(gh pr list --head "$b" --state merged --json number,headRefOid \
       -q "[.[] | select(.headRefOid == \"$tip\")][0].number // empty")
  wt=$(git worktree list --porcelain | grep -B2 "^branch refs/heads/$b$" | sed -n 's/^worktree //p')
  if [ -z "$pr" ]; then
    echo "KEPT $b (no merged PR for its current tip)"
  elif [ -n "$wt" ] && [ -n "$(git -C "$wt" status --porcelain)" ]; then
    echo "KEPT $b (worktree $wt has uncommitted changes)"
  else
    [ -n "$wt" ] && git worktree remove "$wt"
    git branch -D "$b" && echo "removed $b (PR #$pr merged)"
    [ "$(git rev-parse -q --verify "origin/$b")" = "$tip" ] && git push -q origin --delete "$b"
  fi
done
git worktree prune; git worktree list; git branch --list 'wbs/*'
```

After the sweep, the worktree list is the main clone plus leaves in flight, and every remaining
`wbs/` branch has an open PR or is a parked leaf. Anything else it kept: say what it is in the report
and leave it; an unmerged branch may be someone's work. The wave-check worktree and any reviewer
worktree are removed by whoever created them, in the same step that used them.

A **parked** leaf loses its worktree at once. Its branch is pushed first if it has commits, then the
local branch is deleted, so the work survives on the remote and the clone stays clean.

**Wave check.** Each leaf passed alone; the wave has not passed together. After the last merge of a
wave, on the epic branch head, run once the command-style `Pass when` checks of the leaves merged in
that wave (one targeted run, not the full suite). Run it in a throwaway worktree at the epic branch
head (`git worktree add ../.worktrees/wave-check origin/feature/<epic-n>-<slug>`), never by checking
the epic branch out in the shared clone, and remove the worktree after. A failure here is a merge interaction: hand it to
the implementer of the later-merged leaf with the failing output. Do not select the next wave on a
red epic branch.

If a merge conflicts with the epic branch head, hand the leaf back to its implementer to rebase onto
the new head, then re-run its `Pass when` check and merge. Do not re-review a rebase. **Conflicts twice: park the leaf**
and give it a solo wave later. Never resolve a conflict in the supervisor by guessing.

**A leaf that fails does not stop the campaign.** Park it (`do-work:parked` comment with the
reason, unassign, board back to Ready), carry on with the rest of the programme, and report every
parked leaf at the end. The exception is a leaf that other ready leaves depend on: parking it
shrinks the frontier, which is correct and visible.

## 7. Compact at every closure

A 52-leaf campaign cannot carry 52 leaves of detail. The supervisor's context must be bounded by
design, so **every leaf closure ends with a compaction step**, not just the ones where context
happens to feel full.

**Discard, the moment a leaf closes:** the implementer's and reviewer's returned blocks, the diff,
file contents, command output, the PR body, and every path list. That work is finished and it is
already recorded in three durable places: the merged commit, the issue comments, and the epic
campaign comment.

**Keep, per closed leaf, one line:**

```text
[1.6.3] BE #558 done  merged a1b2c3d  adds campaign_recipients.recipient_email  unblocks 1.6.4
```

**Keep, for the campaign:** the programme header, the ledger of those one-liners, the parked list
with reasons, and the current wave. Nothing else. If a fact about a closed leaf turns out to matter
later, re-derive it from GitHub. That is cheaper than carrying it for the whole campaign, and it is
current rather than remembered.

**Write the resume anchor** before continuing, so compaction is lossless and a killed run costs
nothing:

```bash
cat > <scratchpad>/campaign-<epic>.md <<'ANCHOR'
Programme: <epics, repos, integration branches>
Ledger:    <one line per closed leaf>
Parked:    <leaf: reason>
Wave:      <n>, in flight: <leaves>
ANCHOR
```

The anchor is a **convenience, never the source of truth.** Section 2 rebuilds the same picture from
GitHub, and when the two disagree, GitHub wins and the anchor is rewritten.

This is what makes the campaign **compaction-safe by construction**: because progress is a query and
the leaf record lives on GitHub, the supervisor can lose its entire conversation at any leaf
boundary and resume the next cycle with nothing missing. Wave boundaries and leaf closures are
therefore the right moments for the harness to compact automatically, and the right moments to
suggest it to the human if context is climbing anyway.

Two things must not be compacted away, so restate them in the ledger header if they ever risk it:
the epic **Decisions** and **Out of scope**. Those bind every remaining leaf.

## 8. The epic gate: where autonomy ends

When every leaf of an epic is done:

1. Confirm the **integration leaf** satisfied the epic acceptance criteria. If the epic says it does
   not close until `#X` proves parent AC, and `#X`'s evidence does not speak to those criteria,
   stop and say so.
2. Run the end-to-end proof the epic names (`Epic does not close until`).
3. Open **one** PR: `feature/<epic-n>-<slug>` into `develop`, carrying the epic outcome and the
   per-leaf evidence roll-up.
4. Run the sweep (section 6). At this point the repo has no `wbs/` branch and no worktree for this
   epic except parked leaves, which you list.
5. Move the epic board to **In review**, comment the PR URL on the epic, and **stop**.

**You never merge the epic into `develop`, and you never close an epic.** Shipping a feature into
the trunk is the human's call. That is the review gate the campaign preserves in exchange for
merging its own leaves.

For a cross-repo programme, all repos reach this gate before you open any of the develop PRs, and
you state the required **merge order** across repos (`cross-repo.md`).

## 9. Reporting

Two channels, both mandatory.

**Per leaf**, on its own issue: the claim comment, the PR URL, and the close-out comment naming
the AC evidence and the merge commit. Unchanged from leaf mode.

**Per epic**, one **campaign status comment that you edit in place** rather than a new comment per
wave:

```bash
gh issue comment <epic> --repo <repo> --edit-last --create-if-none --body-file status.md
```

```markdown
### Campaign status: wave 4 complete

**18 / 29 done, 3 in flight, 1 parked, 7 blocked**

| WBS | Issue | State | Note |
| --- | --- | --- | --- |
| 1.1.1 | #540 | done | merged a1b2c3d |
| 1.6.3 | #558 | in flight | wave 5 |
| 1.5.4 | #556 | parked | AC 3 needs a decision on template variables |
| 1.6.11 | #563 | blocked | BriqMessageEngine#13 |

Next wave: 1.6.4, 1.5.2, 1.9.1
```

The point of editing in place is that a 15-wave campaign leaves one readable comment, not fifteen.

## Stop conditions

Stop the campaign, report, and ask. Do not work around any of these.

- The **epic gate** is reached (this is success, not failure).
- The **frontier is empty** with open leaves and nothing in flight (deadlock or a broken plan).
- A leaf's plan is **stale** against the code in a way that changes other leaves. One stale leaf is
  a park; a stale premise is a stop.
- The **epic branch is red after a wave** (the wave check in section 6 fails) and the cause is not a
  single leaf you can hand back.
- Anything **destructive or outward-facing**: a migration against a database that is not a
  throwaway, a force push, a shared-branch move, a secret, a deploy, a production control run.
- The **base branch is not what the epic assumed** (`develop` behind the active trunk).
- A leaf needs a **decision the plan does not contain**. Park it and keep going; stop only if the
  decision blocks the frontier.
- **Half of a coupled pair** cannot be delivered.
- The user interrupts.

## What campaign mode does not change

Every rule in leaf mode still binds inside an implementer agent: claim before work, load the epic,
re-verify the plan, one branch per leaf, AC evidence or abort, no scope growth, no em dashes, no
attribution lines. Campaign mode changes **who** runs those steps and **what happens after the
PR**, nothing else.

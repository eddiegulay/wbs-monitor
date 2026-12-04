# Agent roles and dispatch

Read this before running a wave. It defines who does what, what each agent is told, what it must
return, and how to run the same design on Claude Code and on Cursor.

## Roles

| Role | Runs where | Writes code | Holds |
| --- | --- | --- | --- |
| **Supervisor** | the main session | when leaves share files, or briefing costs more than coding | the programme graph, the board, the merges |
| **Implementer** | one subagent per leaf | yes, in its own worktree | one leaf and its files |
| **Reviewer** | one subagent per leaf, after its implementer | never | one diff and one AC list |
| **Integrator** | one subagent per wave close-out, optional | no | the epic branch after the wave |

### Supervisor

The supervisor is the session the human is talking to. Its whole job is sequencing.

It **does**: resolve the programme, derive progress, compute the frontier, select waves, claim
issues, create and remove worktrees, dispatch agents, apply the merge gate, merge leaf PRs, move
the board, comment on issues and epics, and stop at the epic gate.

It **delegates** implementation for independent leaves in separate areas, because a supervisor that
holds every leaf's code runs out of context and loses the graph. It **writes** code itself when the
leaves share files and must run in sequence anyway: there, every handoff re-reads the same code and
costs more than it saves.

It **does** read enough to merge: the quick pass below is a grep, a diff stat, a targeted test run.
Reading two functions to clear a leaf is cheaper than an agent, and keeps the graph intact. What it
must not do is start exploring.

Its context is the graph and the board. Keep it that way.

### Implementer

One per leaf, one worktree, one branch, one PR. Runs leaf-mode Steps 2, 4, 5, 6, 7 for its leaf:
load the epic, re-verify the plan against the code, implement, verify each acceptance criterion,
open the PR. It does **not** claim (the supervisor already did), does **not** touch the board, and
does **not** merge.

### Reviewer

**Default: no reviewer agent at all.** On delivery the supervisor does a **quick pass** and merges:
skim the diff stat, confirm the PR says `Closes #N` and targets the integration branch, confirm the
implementer reported every AC met with evidence it actually ran, and spot-check the one thing the
leaf most plausibly got wrong with a single grep or a single targeted test run. That is the gate for
almost every leaf. It costs one or two tool calls, not an agent.

**Dispatching a separate reviewer agent is the exception**, for when a leaf trips a risk trigger
below *and* the quick pass cannot settle it. If a grep answers the question, grep; do not spend an
agent to be told what a grep would have said.

**Risk triggers, any one is enough:**

- **Tenancy or authorization.** Anything scoping data by workspace, user, or account, or any change
  to who can read or write what.
- **Money.** Billing, allocation, reservation, capture, refund, pricing.
- **A contract others build on.** A wire format, a shared predicate, a rule table, a documented
  payload, a seam several later leaves will copy.
- **Destructive or irreversible.** A migration that drops or rewrites, a backfill, a delete path.
- **The implementer says so.** Returned `partial`, flagged a deviation, or says it is unsure.

A leaf that trips none of these merges on the quick pass. A rename, a constant, a nav entry, an
added test, a docs fix: quick pass, merge, move on.

Even on a trigger, prefer the cheapest check that settles the question. "Did any caller get missed?"
is a grep. "Do the billing cases still map the same?" is reading one function on each side. Reach for
an agent only when the answer needs real work across several files.

**One round, no cycling.** The reviewer returns findings once. Blocking findings go back to the same
implementer to fix, and the fix merges once the `Pass when` check passes on the new head. **There is
no second review and no reject-fix-rereview loop.** If a blocking finding is too large to fix in one
pass, the leaf is parked once, now, and reported. A blocking finding never merges unfixed. Do not spend three round trips converging on one diff.

**Short output.** The reviewer returns a verdict and a numbered blocking list with `file:line`.
It does not narrate what it verified, restate the diff, or list everything it checked and found fine.

### Integrator

Optional, once per wave, when the wave touched shared surfaces: after the wave's merges, confirm the
epic branch still installs, imports, boots, and passes the targeted checks the wave's leaves named.
Not a full suite run (`testing.md`).

## Isolation: one worktree per concurrent leaf

Parallel agents in one checkout trample each other. Give every concurrent leaf its own git
worktree. Plain git, so it behaves identically in both tools.

```bash
cd <repo>
git fetch origin
git worktree add -b wbs/<wbs-id>-<slug> \
  ../.worktrees/<wbs-id>-<slug> origin/feature/<epic-n>-<slug>
```

After the leaf merges or parks, remove the worktree **and** delete its branch, in that close-out:

```bash
git worktree remove ../.worktrees/<wbs-id>-<slug>
git worktree prune
git branch -D wbs/<wbs-id>-<slug>        # merged leaves only, confirm the PR merged first
```

A parked leaf keeps its branch (the work is unfinished and someone will come back to it); only the
worktree goes. See `campaign.md` section 6 for why `-D` is needed and what to check before forcing.

Rules:

- The worktree is cut from **`origin/<integration branch>`**, never from a local trunk.
- One worktree per leaf. Never two agents in one worktree.
- Tell the implementer its worktree path and forbid it from leaving that path.
- A parked leaf's worktree is removed too. Stale worktrees break the next `git worktree add`.
- Do not use the tool's built-in throwaway-worktree isolation for this: the worktree must be pinned
  to the integration branch and must survive until the PR merges.
- **Nobody checks out a branch in the shared clone.** A reviewer that runs `git checkout` in the main
  repo leaves it on a detached HEAD or someone else's branch, and the next person to open that
  directory finds a checkout they did not make. Reviewers read the shared clone or use `git show`;
  when a reviewer genuinely needs the base checked out, give it its own throwaway worktree and
  remove it afterwards.

### Namespace everything a concurrent agent writes

Concurrent agents share one scratchpad directory, so **every scratch file is namespaced per leaf**:
`pr-<issue>-<wbs-id>.md`, never `pr.md`.

This is not hypothetical tidiness. A generic `pr.md` was overwritten by another leaf's agent between
one agent creating its PR and editing it, and the edit published the wrong leaf's body onto the
wrong PR. Nothing in git was harmed and it was caught, but the same collision on a `--body-file`
that is never re-read would have shipped silently. State the naming rule in every briefing.

## Dispatching

**Claude Code:** the `Agent` tool, `subagent_type: general-purpose`. Issue all of a wave's
implementer calls **in a single message** so they run concurrently. Do not pass
`isolation: "worktree"`; the explicit `git worktree add` above owns isolation.

**Cursor:** subagent delegation, with the same briefings. Project agents live in `.cursor/agents/`
and user agents in `~/.cursor/agents/` if you want the roles as named agents rather than inline
briefings.

**Neither available:** run the roles sequentially in the main session with wave width 1. The
supervisor then does hold code context, so re-derive the frontier from GitHub between leaves rather
than trusting what you remember.

Whatever the mechanism, the briefing and the return contract below do not change. That is what keeps
the two tools running the same skill.

## Implementer briefing

Hand it everything it needs and nothing else. An implementer that has to go discover the programme
burns context rediscovering what the supervisor already knows.

```text
You are implementing ONE work package. Follow the do-work skill's leaf rules
(reference/implementation.md, reference/testing.md, reference/pr.md).

Worktree:      <abs path>. Work only here. Do not cd out of it.
Branch:        wbs/<wbs-id>-<slug>   (already created, already checked out)
PR base:       feature/<epic-n>-<slug>
Repo:          <owner/repo>

Issue:         #<n> [<wbs-id>] <title>
<full issue body>

Epic:          #<E> <title>
Outcome:       <one line>
Trace:         <the leaf's Trace line: the part of the Ask it delivers, or what requires it>
Pass when:     <the leaf's check, verbatim; or the one check you chose if the leaf has none>
Run and check: <the epic's "How to run and check": start commands, test command, sandbox>
Decisions that bind you:   <list>
Out of scope, do not touch: <list>
Predecessors, already merged: <wbs ids + what they landed>
This unblocks:  <wbs ids>
Cross-repo contract in play: <none | the wire, and which side owns it>

Do:
  1. Re-verify the issue against the current code before writing anything. If the work is
     already done, or the files it names are gone, or the code contradicts the issue, STOP
     and return status=stale with what you found. Do not improvise a new plan.
  2. Implement exactly the acceptance criteria. Nothing adjacent.
  3. Run the Pass when check from inside your worktree and record the command and what you
     observed. If it needs the running system, start it from the worktree on a port and a
     throwaway database of your own; never use a shared instance another agent may be
     changing. Then confirm each criterion. If you cannot run the check here, return
     status=partial and say exactly what you could not run. Do not report it as met.
  4. Open the PR into the base above, body per reference/pr.md, with "Closes #<n>".

Do not: claim or assign the issue, touch board status, merge anything, push to any branch
other than your own, edit files outside your worktree, check out anything in the shared
clone, or grow the diff past the AC. Add no migration, env var, config key, job or dependency
that the leaf's Touches or Operational impact does not name. If the leaf cannot be finished
without one, return status=partial and say what is needed and what already exists.
The merge gate compares your changed files with the leaf's Touches list and rejects the rest.

Name every scratch file you write for this leaf alone: pr-<issue>-<wbs-id>.md, never pr.md.
Other agents are writing to the same scratchpad directory right now.

Return exactly this block and nothing else:

STATUS:   done | stale | blocked | partial
PR:       <url or none>
CHECK:    the Pass when command or action you ran, and the observed result
AC:       one line per criterion: met|not-met, and the evidence
TOUCHED:  every file path you changed
TESTS:    what you added or changed, and why each one earns its place
NOTES:    noticed-not-done items with file:line, anything the next leaf should know
```

## Reviewer briefing

Keep it short. Name the risk that triggered the review and point the reviewer at it; do not restate
the whole epic.

```text
You are reviewing ONE leaf PR. READ-ONLY: gh pr diff, git show <ref>:<path>. Do not edit
anything and do not check out a branch in the shared clone.

PR: <url>   Issue: #<n> [<wbs-id>]
Why reviewed: <the risk trigger, one line>
Implementer's claims: <the returned block>

Focus on the trigger above. Then check only:
  1. Each acceptance criterion is actually met by the diff. Evidence describing something
     the diff does not do is blocking.
  2. Nothing beyond the AC, nothing out of scope: <list>.
  3. No epic Decision violated: <list>.

Report only what is wrong. Do not narrate what you verified and found fine.

Return exactly:
VERDICT: APPROVE | REJECT
BLOCKING: numbered, each with file:line and the specific change needed
```

**One round.** A `REJECT` goes back to the same implementer with the blocking list, and the fix
merges once the `Pass when` check passes on the new head. Do not re-review. If the fix cannot be trusted without a second
look, the leaf was mis-scoped and should be parked once and reported, not cycled.

**The reviewer can be wrong about the fix while being right about the defect.** Send the finding
plus a suggested remedy, and tell the implementer to satisfy the intent rather than apply the
suggestion literally. An implementer that shows the prescribed fix would not have worked, and does
something better, has done its job.

**Findings that are not blocking are Noticed, not another pass.** List them under "Noticed, not
done" in the PR body, and merge. Open an issue only if the user asks.

## Cost discipline

The supervisor is the only long-lived context in the campaign, and it is the one that must not fill
up. So:

- Never paste a file into the supervisor. Delegate the reading.
- Never dispatch an agent to answer something the graph already answers.
- **Review only on a risk trigger, one round, never a panel.** The programme's quality gate is the
  epic gate plus the integration leaf, not an opinion on every diff.
- **Never re-review a fix.** One round is the budget; the check re-run is what confirms it.
- **Never read a diff into the supervisor to judge it.** Re-run the leaf's `Pass when` check instead
  (`pr.md` merge gate). A command result is cheaper and harder to fool than a summary.
- Do not re-dispatch a leaf that is parked. Parking is a decision, not a retry.
- **Keep briefings and reports short.** A briefing that restates the epic, and a report that lists
  everything checked and found fine, both cost real money and neither changes a decision. Name the
  risk, name the constraints that bind, and stop.
- Prefer one wider leaf over two narrow ones when they touch the same files. Every extra leaf is a
  worktree, a dispatch, a PR, and a merge.

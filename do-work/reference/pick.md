# Pick: queue filters

Read this at Step 1. **Every filter runs even when the user passed an issue number.**

In **campaign mode** these same filters define the ready frontier: a leaf is on the frontier when it
passes Eligible, Ready, and Unblocked. The difference is what happens next. Leaf mode picks one and
stops; campaign mode selects a whole wave from the frontier and keeps cycling. See `campaign.md`
for wave selection, and read the Sort section here as frontier ordering.

## Filters (in order)

### 1. Eligible

- State: open
- **Unassigned** (or assigned only to you from a crashed run you are explicitly resuming, or claimed
  by the supervisor for the wave now being dispatched)
- **Not parked.** A leaf carrying a `do-work:parked` comment from the current campaign is out of the
  frontier until a human clears it. Parking is a decision, not a retry queue
- No **open** PR already referencing it (`gh pr list --search "linked:#N" --state open` or check
  timeline / `development` status)
- **Not an epic container.** If it has native sub-issues, it is not a work package. In leaf mode,
  pick a child, or send the epic to `/plan-work` if children are missing. **An epic passed as the
  argument is not an error: it selects campaign mode** (`campaign.md`), which drives its children.
- **Not a planning leftover:** skip labels `follow-up`, `needs-breakdown`, `needs-triage` (match
  whatever the repo actually uses; run `gh label list` first)

Assignment is the claim mechanism. If someone else holds it, it is not yours.

### 2. Ready (definition of ready for execution)

All must hold:

1. **Acceptance criteria** present in the body (a real list, not an empty template).
2. **Predecessors declared:** a `### Predecessors` / `Depends on` section with either
   `Depends on <WBS id>` / `Depends on a, b` or explicit `(none)` / `Depends on: (none)`.
   **Missing section means not ready** (send to `/plan-work`). Do not treat silence as unblocked.
3. **WBS id in title** for work packages: title matches `^\[\d+(\.\d+)*\] ` e.g. `[1.2.3] …`.
   Standalone non-WBS chores may skip this only if there is no parent epic; if it has a parent
   epic, require the prefix.
4. Enough context that someone cold could execute (paths, AC). If the body is a stub, not ready.
5. **No open decision.** A leaf body that says "TBD", "to be decided", or asks a question that
   changes the code is not ready.

`### Touches` and `### Pass when` are what current plans ship, and they make a leaf faster: Touches
lets it share a wave, Pass when is the check you run. They are **not** Ready conditions. A leaf from
an older plan without them is still Ready: take the check from its acceptance criteria at Step 4,
and in a campaign run it alone (`campaign.md`). Likewise a journey, stories, FR/NFR or a `Serves:`
line exist only on large epics; their absence never fails Ready.

Failing Ready goes to Step 1b (`/plan-work`), not improvisation.

### 3. Unblocked

Parse the body for:

- `Depends on <WBS id>` (every id; ignore `(none)`)
- `Blocked by #N` or `Blocked by OWNER/REPO#N` (every match; current plans write this only for
  cross-repo predecessors, older plans for every one)

A predecessor blocks this leaf while that predecessor issue is **still open**.

**Resolving `Depends on 1.2.3`:**

1. Identify this leaf's **parent epic** (native parent or `Part of #N` / `Parent: #N`).
2. List that epic's native sub-issues (or issues that declare the same parent).
3. Find the child whose title starts with `[1.2.3]` (exact id prefix, then space or end).
4. If **zero** matches: stop; plan is broken; comment and ask (do not pick a same-id leaf from
   another epic).
5. If **multiple** matches inside the epic: stop and ask.

Also honour `Blocked by #N` even when WBS resolve fails; numbers are authoritative once present.
When the org supports Relationships, also treat `GET .../issues/{n}/dependencies/blocked_by` as
authoritative: an open issue listed there blocks this leaf even if the body section is stale.

**Same-release / ships-with.** If the body or epic says this leaf must ship with another and the
partner is not done and you do not have an agreed dual-PR plan, treat as blocked for solo pick
(see `epic-context.md`).

**Cycles.** If A depends on B and B depends on A with both open, do not pick either; comment on
both and ask.

## Sort (among issues that passed filters)

1. Still never pick a blocked issue (already filtered).
2. Prefer leaves on the parent epic's **first shippable slice** when that set is named and any of
   them are eligible.
3. **Highest out-degree next:** the leaf that unblocks the most other leaves. Draining a leaf that
   nothing depends on while a bottleneck sits ready is how a programme finishes late with most of
   its work done. This matters most across repos, where one unmerged leaf can idle a whole repo.
4. Within one epic: ascending **WBS id** (`[1.1.1]` before `[1.1.2]` before `[1.2.1]`).
5. Across epics in the **same programme** (shared WBS numbering): the rules above already order
   them; do not ask which epic to drain, drain the frontier.
6. Across **unrelated** epics: do not sort by bare WBS id (ids collide). Prefer higher **priority**
   label (`URGENT`, `P0`..`P3`) or ask which epic to drain.
7. Priority as final tiebreak.

## Report

State: picked `#N [WBS] title`, parent epic `#E`, predecessors (none or list + open/closed),
why others were skipped (blocked / no AC / assigned / follow-up / WIP). A silent pick is
unauditable.

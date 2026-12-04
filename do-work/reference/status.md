# Board status transitions

`/plan-work` creates issues **without** workflow status. `/do-work` moves them so humans can
monitor progress.

Start and End date metadata follow the same ownership boundary: plan-work leaves both empty;
do-work sets both when Step 3 claims the issue. For epic leaves, the first WBS claim sets the
epic Start date and the last WBS claim sets its End date. See [dates.md](dates.md).

## Canonical statuses

```
Backlog -> Ready -> In progress -> In review -> Done
```

| Status | Meaning | Who sets it |
| --- | --- | --- |
| **Backlog** | Captured; not executable as-is, or returned to planning | Plan / abort-to-planning |
| **Ready** | Workable leaf: AC + predecessors declared + unblocked enough to claim | Plan (optional) or **do-work Step 1c** |
| **In progress** | Claimed; Start + End dates set; branch active | **do-work Step 3** |
| **In review** | PR open against the leaf's integration base (epic `feature/…` or `develop`); awaiting human review | **do-work Step 7** |
| **Done** | PR merged into that base (leaf into epic branch, or standalone/epic-land into `develop`) | **do-work Step 0** on a later run, the **campaign supervisor** at leaf close-out, or a human |

Never set **Done** because you opened a PR. Never set **In review** before the PR URL exists.

**Mode changes who sets Done, not what it means.** In leaf mode, Done is set on a later run once a
human has merged. In campaign mode the supervisor merges the leaf into the epic integration branch
itself, and then sets Done in the same close-out (`campaign.md`). Either way Done means merged, and
an epic reaches Done only when a human merges it into `develop`.

**Parked** is not a status, it is a comment plus a return to Ready. A leaf the campaign could not
finish is unassigned, moved back to **Ready**, and carries a `do-work:parked` comment with the
reason. It stays off the frontier until a human clears it.

Optional upstream column **Ideas** (or Inbox): treat like Backlog for execution. Move to Ready
only when Ready filters pass.

## Discover the repo's mechanism (every run)

Prefer **GitHub Projects V2 Status** when the issue is on a project whose Status options map to
the canonical names above. Fall back to **labels** only if there is no project card / no Status
field.

```bash
gh label list
# Projects: list org/user projects, then field-list for Status options
gh project list --owner OWNER
gh project field-list <number> --owner OWNER --format json
```

Map canonical names onto whatever the board actually uses (case or emoji prefixes are fine if the
meaning matches). Record the mapping once per run:

```text
Status via: project "<name>" field Status
  Ready -> "Ready"
  In progress -> "In progress"
  In review -> "In review"
  Done -> "Done"
```

If both project Status and workflow labels exist, **Project Status is authoritative.** Do not
leave labels contradicting the project field. Clear stale workflow labels when you move Status,
or update both in lockstep if the team relies on labels in filters.

**Note:** some repos have an `in-review` *label* that means "merged, awaiting QA." That is **not**
the same as board **In review** (PR open). Prefer the Project Status field; do not blindly toggle
ambiguous labels.

## When to transition

| Moment | From | To |
| --- | --- | --- |
| Step 1c: passed Ready filters, about to claim | Backlog / Ideas / unset | **Ready** |
| Step 3: claimed | Ready | **In progress** |
| Step 7: PR opened and audit passed | In progress | **In review** |
| Step 0: linked PR merged since last run | In review (or In progress) | **Done** |
| Abort after claim: needs rework, still valid leaf | In progress | **Ready** |
| Abort: must return to planning | In progress / Ready | **Backlog** (+ `/plan-work`) |
| Campaign: leaf PR merged into the epic branch | In review | **Done** (supervisor, same close-out) |
| Campaign: leaf parked (blocker, a review finding it cannot fix in one pass, or a second merge conflict) | In progress | **Ready** (+ parked comment) |
| Campaign: every leaf done, epic PR opened into `develop` | In progress | **In review** (on the epic) |

Skip no-ops (already on the target status). Never jump **Ready -> In review** without In progress
unless you are recovering a crashed run that already had a PR. Then set **In review** and say so.

At Step 3, setting In progress and execution dates is one transition. Do not leave an issue
In progress with empty Start / End date fields when those fields are available.

## How to set Project Status

Issues must be items on the project. If the card is missing, add it first, then set Status.

Pattern (adapt IDs from `field-list` / item-list):

```bash
# Find item id for issue N on project P
gh project item-list P --owner OWNER --format json

# Set Status option (use the option id from field-list)
gh project item-edit --id <ITEM_ID> --project-id <PROJECT_NODE_ID> \
  --field-id <STATUS_FIELD_ID> --single-select-option-id <OPTION_ID>
```

If `gh project` auth or permissions fail, say so, fall back to labels if available, and ask the
human to fix project access. Do not pretend the board moved.

## Label fallback

If the repo uses workflow labels (`ready`, `in-progress`, `in-review`, `done`; **match real
names** from `gh label list`):

- Moving to a status = add that label, **remove** the other workflow labels in the set.
- Do not remove type/kind/priority labels (`bug`, `enhancement`, `P0`, …).

## Visibility

Every transition gets a one-line issue comment when it is non-obvious, for example:

```text
Board: Ready -> In progress (claimed for implementation).
Board: In progress -> In review. PR: <url>
Board: In review -> Done (PR #X merged).
Board: In progress -> Ready (abort: AC #3 not met: <reason>).
```

Progress monitoring depends on these updates. Skipping them is a failed run even if the PR is fine.

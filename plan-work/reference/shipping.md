# Shipping the plan

How a WBS becomes issues. Read this at the "Ship it" step, after the user has approved the plan.

**Creating issues is not the finish line.** The finish line is a backlog that passes the
post-create audit. A brilliant plan shipped as a markdown checklist with no `[WBS id]` titles,
no `Depends on` / `Blocked by` predecessors, and everyone pre-assigned is a failed ship — fix it
before you stop.

The output is always three tiers:

| WBS | GitHub | Parented to the epic? |
| --- | --- | --- |
| Root (the whole scope) | One **epic** issue | — |
| Work packages (leaves) | One issue each, with its own acceptance criteria | **Yes** — native sub-issues |
| Out of scope | One issue each | **No** — body-linked only |

## Why native sub-issues, not a task list

A markdown checklist in the epic body *describes* a hierarchy. GitHub sub-issues *are* one. The
difference is not cosmetic:

- The epic gets a real progress bar that tracks closure, with no one maintaining checkboxes.
- Every child shows its parent, so someone who lands on a leaf from search knows what it serves.
- A child cannot be silently orphaned by an unrelated body edit.

So: **sub-issues are the default.** Fall back to a body task list only if the API is unavailable
(e.g. an old GHES), and say that you did — then still run every other audit check you can.

**Do not also paste a leaf checklist into the epic body.** The summary table is branch → issues;
GitHub renders the sub-issue list. Duplicating leaves as `- [ ] #N` is how plans drift from the
real hierarchy.

## Labels

Do not guess label names — `gh label list` first and match what the repo already uses. Common
conventions are `epic` / `task` / `follow-up`, but `type:feature` / `type:task` exist too. Add a
kind label (`bug`, `enhancement`, `tech-debt`) where it is clear from the finding.

**On create, only type/kind/area labels.** Never apply workflow or status labels
(`in-progress`, `in-review`, `ready`, `done`, …). Those are board state. Applying them at plan
time makes the queue look mid-flight when nothing has started.

**Follow-ups** get a follow-up / needs-breakdown style label (whatever the repo uses) so they
cannot be mistaken for Ready work. They do not need full acceptance criteria until promoted.

**Never `--add-assignee` when shipping.** Assignment is the claim mechanism in `/do-work`.
Mass-assigning the planner locks the queue for everyone else.

## The epic body

In this order:

1. One paragraph: what this is, and a sentence stating that the work **extends** what exists and
   rebuilds none of it. (If the survey found nothing exists, say that instead.)
2. **Work breakdown at a glance** — the summary table, immediately below the intro, before any
   other section. It is the first thing a reader sees.
3. **Why** (large epic), **Outcome**, and **Acceptance criteria** for the whole scope. Name the
   integration leaf: `Epic does not close until #<n> satisfies parent AC #…`.
4. **First shippable slice** (large epic): leaf ids + what risk/value that slice lands early.
5. **Assumptions and constraints** / **Decisions taken** (large epic).
6. **Risks** beyond blast radius (large epic): deploy order, money paths, cross-repo contracts.
7. Survey findings: what exists (with `file:line`), live defects found, blast-radius table,
   survey surprise (or thin-survey admission).
8. **Dependencies** — per-leaf predecessors using WBS ids, plus the edge rollup with issue
   numbers once known (edit after create if needed):

```markdown
## Dependencies

| Leaf | Depends on (WBS) | Blocked by |
| --- | --- | --- |
| [1.1.1] #196 | (none) | — |
| [1.1.2] #197 | 1.1.1 | #196 |
| [1.2.1] #199 | 1.1.1 | #196 |
```

9. Out of scope, each item linked to its follow-up issue.

The summary table maps **branch → its issues**, one row per branch:

```markdown
## Work breakdown at a glance

| Branch | Issues |
| --- | --- |
| 1.1 Answer integrity | #99, #100, #101, #102 |
| 1.2 Form authoring surface | #103, #104, #105, #106 |
| 1.3 Attendee completion flow | #107, #108, #109, #110, #111 |

**18 work packages** across 5 branches, tracked as native GitHub sub-issues of this epic.
```

One row per **branch**, not per leaf — the branch is the unit a reader scans for. The leaves are
already enumerated by the sub-issue list GitHub renders for you, so do not duplicate them as a
checklist as well.

## Work-package body

Each leaf body must include:

1. Opening line: `**Parent:** #<epic> — WBS \`1.2.3\`` (plus size tag when used: `Size: M`)
2. Short context — what must exist, with paths from the survey where relevant
3. `### Acceptance criteria` — observable checks; without this the leaf is not workable
4. `### Predecessors` — **required on every leaf**, using WBS ids (this is the implementation
   sequence). Exactly one of:
   - `Depends on 1.1.1` or `Depends on 1.1.1, 1.2.1`
   - `Depends on: (none)` for true roots
5. `### Blocked by` — one `Blocked by #N` line per predecessor **after** those issues exist.
   Omit only when predecessors are `(none)`. Must agree with `### Predecessors`.
6. Closing: `Part of #<epic>`

`/do-work` reads both `Depends on <WBS id>` (matched to titles `[<id>] …`) and `Blocked by #N`.
Ship both. WBS ids are the plan language; issue numbers are the board join key.

Same-release couplings: each leaf lists the other under `Depends on`, or both depend on a shared
gate leaf — pick one convention and be consistent inside the epic.

Example:

```markdown
**Parent:** #195 — WBS `1.2.1`
**Size:** M

…

### Acceptance criteria
- …

### Predecessors
Depends on 1.1.1

### Blocked by
Blocked by #196

Part of #195
```

## Follow-up body

Thin is fine:

- Problem statement (with path if survey-found)
- `Worth doing when: …`
- `Deferred from #<epic>. Explicitly out of scope there.`

No fake AC. No parent. Label as follow-up / needs-breakdown.

## Sequence

Create the epic first (you need its number), then the work packages, then the follow-ups, then
link native sub-issues, then write `Blocked by #N` (now that numbers exist), then edit the
summary table and dependency section into the epic.

```bash
# 0. labels that exist
gh label list

# 1. epic — type/kind only, no assignee, no workflow labels
gh issue create --title "..." --body-file epic.md --label epic

# 2. one per work package — title MUST be [WBS-id] name
#    body: ### Acceptance criteria, ### Predecessors (Depends on … or (none)),
#    ### Blocked by (fill numbers after all creates)
gh issue create --title "[1.2.3] <deliverable name>" --body-file 123.md --label task

# 3. one per out-of-scope item — NOT parented
gh issue create --title "..." --body-file fu.md --label follow-up

# 4. link native sub-issues (script below) — work packages only
# 5. map WBS id -> issue number; gh issue edit leaves to set Blocked by #N
#    (Depends on <WBS id> was already in the body at create time)
# 6. gh issue edit on epic to finalize summary table + dependency section
# 7. run the post-create audit — fail-closed
```

**Title format is mandatory:** `[1.2.3] <deliverable name>`. The bracketed WBS id is the
reference number. Without it, `Depends on 1.2.3` cannot be resolved and `/do-work` cannot sort
or enforce sequence.

## Linking sub-issues

Two things will bite you, so use the script below rather than improvising.

**`sub_issue_id` is the REST database id, not the issue number.** Passing `123` for issue #123
silently parents the wrong issue or 404s. You must resolve number → id.

**Resolving ids one at a time is slow enough to time out.** One `GET /issues/{n}` per child plus
one POST is two round-trips each; at ~50 children that blows a two-minute budget. Bulk-fetch the
ids in one paginated call.

Make the script **idempotent** — read the existing sub-issues first and skip them — so a timeout
mid-run is resumable rather than a source of duplicates.

```python
import json, subprocess
REPO   = "OWNER/REPO"
EPIC   = 97
CHILDREN = [99, 100, 101]          # work packages only — NOT follow-ups

def gh(*a):
    r = subprocess.run(["gh", *a], capture_output=True, text=True)
    if r.returncode != 0: raise SystemExit(f"FAIL {a}\n{r.stderr}")
    return r.stdout

# number -> REST database id, in bulk (paginate if >100 issues)
ids = {i["number"]: i["id"]
       for p in (1, 2)
       for i in json.loads(gh("api", f"repos/{REPO}/issues?state=all&per_page=100&page={p}"))}

have = {s["number"] for s in json.loads(
    gh("api", f"repos/{REPO}/issues/{EPIC}/sub_issues?per_page=100"))}

for n in [c for c in CHILDREN if c not in have]:      # idempotent
    gh("api", "--method", "POST", f"repos/{REPO}/issues/{EPIC}/sub_issues",
       "-F", f"sub_issue_id={ids[n]}")
    print(f"+#{n} -> #{EPIC}")
```

Verify when done — the count is the whole check:

```bash
gh api "repos/OWNER/REPO/issues/97/sub_issues?per_page=100" -q 'length'
```

Also confirm via GraphQL that follow-ups are **not** in the sub-issue list.

## What does not get parented

**An issue can have only one parent**, so parenting is a claim about ownership, not a way to draw
lines between related things.

- **Follow-ups / out-of-scope issues.** They are deliberately *not* part of the epic's 100% scope.
  Parenting them folds them back into it and inflates the progress bar with work nobody committed
  to. Link them from the body under `## Out of scope` instead.
- **Other epics.** Never nest an epic under an epic — the child loses top-level standing and its
  own sub-issues get buried a level deeper than anyone will look.
- **Issues that already have a parent.** Check before you link; re-parenting is a decision for a
  human, not a side effect of a planning run.

When you filter the epic body's `#nnn` references down to the ones you will parent, filter by
label (`task`, and not `epic` / `follow-up`) rather than by number range, and **print the skip
list** so the user can see what you excluded and why.

## Post-create audit (fail-closed)

Run this after linking. **Every line must pass.** If one fails, fix it (edit/link/recreate) before
reporting done. Do not hand the user a "mostly shipped" epic.

```bash
REPO=OWNER/REPO
EPIC=97
# planned leaf numbers (work packages only)
LEAVES=(99 100 101)
# planned follow-ups (must NOT be sub-issues)
FOLLOWUPS=(110 111)
```

Checks:

1. **Native sub-issue count** equals `len(LEAVES)`:
   `gh api "repos/$REPO/issues/$EPIC/sub_issues?per_page=100" -q 'length'`
2. **Every leaf number** appears in that sub-issue list; **no follow-up number** does.
3. **Epic body** contains `Work breakdown at a glance` and a table row per branch (not a leaf
   checklist as the hierarchy).
4. **Epic body** names the integration close rule (`Epic does not close until`).
5. **Every leaf** body contains `### Acceptance criteria` (or `Acceptance criteria`).
6. **Every leaf title** matches `^\[\d+(\.\d+)*\] ` (WBS reference number prefix).
7. **Every leaf** body has `### Predecessors` with either `Depends on <WBS id>` or
   `Depends on: (none)` / `(none)`. Missing section = fail.
8. **Every hard predecessor** also appears as `Blocked by #N` on that leaf (skip only when
   `(none)`). Cross-check: for each `Depends on 1.2.3`, the corresponding issue number's title
   starts with `[1.2.3]` and appears in `Blocked by`.
9. **No new leaf or epic is assigned**:
   `gh issue view N --json assignees -q '.assignees|length'` → `0` for each shipped issue.
10. **No workflow labels** on shipped issues (`in-progress`, `in-review`, `ready`, …). Type/kind
    only — compare against what you intended to apply.
11. **Large-epic extras** (if that tier): epic body has first shippable slice, assumptions/decisions,
    and each leaf body or title area carries Size S/M/L.

Print a pass/fail line per check. On any fail: fix, re-run, then stop.

### Minimal verification snippet

```bash
# Example shape — adapt REPO/EPIC; exit non-zero on failure
REPO=OWNER/REPO
EPIC=97
SUBS=$(gh api "repos/$REPO/issues/$EPIC/sub_issues?per_page=100" -q '.[].number' | sort -n)
echo "sub-issues: $SUBS"
test "$(gh issue view "$EPIC" --repo "$REPO" --json assignees -q '.assignees|length')" = "0"
gh issue view "$EPIC" --repo "$REPO" --json body -q .body | grep -q "Work breakdown at a glance"
gh issue view "$EPIC" --repo "$REPO" --json body -q .body | grep -q "Epic does not close until"
echo "$SUBS" | while read -r n; do
  [ -z "$n" ] && continue
  meta=$(gh issue view "$n" --repo "$REPO" --json title,body,assignees)
  title=$(echo "$meta" | jq -r .title)
  echo "$title" | grep -Eq '^\[([0-9]+\.)*[0-9]+\] ' || { echo "FAIL #$n title missing WBS id"; exit 1; }
  body=$(echo "$meta" | jq -r .body)
  echo "$body" | grep -qi 'Acceptance criteria' || { echo "FAIL #$n missing AC"; exit 1; }
  echo "$body" | grep -Eqi '(Depends on|Depends on: \(none\)|^\(none\))' \
    || { echo "FAIL #$n missing Predecessors / Depends on"; exit 1; }
  test "$(echo "$meta" | jq '.assignees|length')" = "0" || { echo "FAIL #$n has assignees"; exit 1; }
done
echo "AUDIT OK"
```

Report the issue URLs and the audit result to the user when done.

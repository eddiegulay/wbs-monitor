# Shipping the plan

How the tree becomes issues. Read this at "Ship it", after the user approved the plan, together with [issue-meta.md](issue-meta.md) (Type, Priority, Relationships).

**Code investigation is a different path.** An error whose evidence is already written down is investigated in the repository code and filed by [`investigate-problem`](../../investigate-problem/SKILL.md). That skill does not investigate infrastructure. It sets the title, the body, the dedupe, and the assignee (`eddiegulay`). Issues this file ships stay unassigned. This file ships plans only.

**Creating issues is not the finish line.** The finish line is a backlog that passes the post-create audit, because that is what `do-work` can pick up without a question.

| WBS | GitHub |
| --- | --- |
| Root (the whole scope) | One **epic** issue |
| Leaves | One issue each, attached to the epic as a **native sub-issue** |
| Out of scope, Noticed | Lists on the epic body. No issues unless the user asks. |

A single work package (Gate A's smallest tier) is one issue and no epic. It uses the leaf body below with `**Ask:**` (verbatim) in place of Parent and Trace, no `[id]` in the title, no `Part of` line, and `Depends on: (none)` kept so `do-work` reads it as unblocked.

## Native sub-issues, not a task list

A checklist in the epic body describes a hierarchy. Sub-issues are one: the epic gets a real progress bar, every child shows its parent, and a body edit cannot orphan a child. Do not also paste a `- [ ] #N` checklist into the epic.

Fall back to a body task list only if the sub-issue API is unavailable, and say that you did.

## Labels, assignees, dates

- `gh label list` first; use the names the repo already has. Prefer native Type over a kind label (see [issue-meta.md](issue-meta.md)).
- **Only type, kind and area labels on create.** Never workflow labels (`ready`, `in-progress`, `in-review`, `done`).
- **Never assign anyone.** Assignment is how `do-work` claims a leaf.
- **Never set Start or End date.** `do-work` sets both on claim.

## The epic body

In this order. Sections marked (large) appear only on a large epic.

```markdown
## Ask

> <the request, verbatim>

## Integration branch

**Integration branch:** `feature/<epic-n>-<slug>`

Leaf work uses `wbs/<wbs-id>-<slug>` branches. PRs target this integration branch, not `develop`.
One PR lands it into `develop` when the epic is ready.

## Work breakdown at a glance

| Leaf | Issue | Size | Depends on |
| --- | --- | --- | --- |
| 1.1 Named-placeholder templates send | #196 | M | (none) |
| 1.2 Stored named templates send | #197 | S | 1.1 |

**2 work packages**, tracked as native sub-issues of this epic.

## Outcome

<what a user or an API caller sees when this is done>

## Acceptance criteria

- [ ] ...
- [ ] ...

Epic does not close until #197 passes (it proves the criteria above end to end).

## Decisions

- <choice>: <reason>
- Human step: run the backfill command on production, after 1.2.

## How to run and check

<start commands, single-file test command, sandbox or throwaway database>

## Survey

- Exists: <what, with file:line>
- Changes: <existing surfaces>
- Creates: <new surfaces>
- Depends on what changes: <callers, readers, data, with counts>
- Adds: <each new migration, env var, job or dependency: what was searched, why nothing existing serves>
- Not known from the repo: <production counts, deployed values that matter>

## Out of scope

- ...

## Noticed, not planned

- <one line> (`file:line`)
```

Notes:

- `<slug>` comes from the epic title. `do-work` creates the branch from `develop` on the first leaf.
- The summary table is the only dependency rollup. Do not add a separate dependencies section; the leaf bodies and native relationships are the record.
- With more than about 12 leaves, group table rows by branch (`1.1`, `1.2`) and keep one row per leaf.
- (large) After Outcome add `## Customer journey`, `## User stories`, `## Functional requirements`, `## Non-functional requirements` ([requirements.md](requirements.md)); after Acceptance criteria add `## First shippable slice`; after Decisions add `## Risks` for what a grep cannot show (deploy order, money paths, cross-repo contracts).
- Every item under Decisions is answered. An open question does not ship.

## The leaf body

```markdown
**Parent:** #195, WBS `1.1`
**Size:** M
**Trace:** Ask: "Sends fail with Meta error #132000"
**Delivers:** A merchant who creates a template with named placeholders can send it.

Dispatch builds body parameters from the stored params list (`dispatch/meta/payload.py:88`),
which is empty for named templates.

### Touches
- dispatch/meta/payload.py
- tests/dispatch/test_payload.py

### Acceptance criteria
- [ ] A template with named placeholders sends one body parameter per placeholder, in declared order.
- [ ] A template with positional placeholders sends exactly as before.

### Pass when
Sandbox send of template "order_update" returns 200 and the request log shows 2 body parameters.

### Predecessors
Depends on: (none)

Part of #195
```

Rules:

1. Title is `[<WBS id>] <deliverable name>`. Without the bracketed id, `Depends on 1.1` cannot be resolved.
2. `**Trace:**` is either `Ask: "<quoted>"` or `Required by: <WBS id> (<what breaks>)`. `**Delivers:**` is one sentence saying who can do or see what once this leaf alone has merged.
3. Context is two or three lines with paths from the survey. Do not restate the epic.
4. `### Touches`, `### Acceptance criteria`, `### Pass when` and `### Predecessors` are all required. Roots write `Depends on: (none)`.
5. **Dependencies are written once.** `Depends on <WBS id>` in the body, plus the native `blocked_by` relationship ([issue-meta.md](issue-meta.md)). Add a `### Blocked by` section with `Blocked by OWNER/REPO#N` lines only for predecessors in another repo, or for every predecessor when the org has no relationships API.
6. A leaf whose Touches includes a migration, existing data, config, env, job or dependency adds `### Operational impact` after Pass when ([safe-change.md](safe-change.md)).
7. (large) Add `**Serves:** <journey stage>, <story and FR ids>` under Trace.
8. Close with `Part of #<epic>`.
9. No em dashes or en dashes.

## Follow-up issues

Only when the user asks for one. Thin is fine: the problem with a path, `Worth doing when: ...`, and `Deferred from #<epic>`. Not parented, labelled as follow-up, Priority Low, no acceptance criteria until promoted.

## Sequence

```bash
# 0. discovery (labels, issue types, issue fields; see issue-meta.md)
gh label list
gh api "orgs/$OWNER/issue-types" --jq '.[].name'
gh api "orgs/$OWNER/issue-fields" --jq '.[] | {id,name,options:[.options[]?.name]}'

# 1. epic: Type via API, kind label, no assignee, no workflow labels
gh api --method POST "repos/$REPO/issues" \
  -f title='...' -f body="$(cat epic.md)" -f type='Feature' -f labels[]='epic'

# 2. one per leaf: title MUST be [WBS-id] name
gh api --method POST "repos/$REPO/issues" \
  -f title='[1.2] <deliverable name>' -f body="$(cat 12.md)" -f type='Task' -f labels[]='task'

# 3. link native sub-issues (script below)
# 4. per predecessor: POST repos/$REPO/issues/$N/dependencies/blocked_by -F issue_id=BLOCKER_REST_ID
# 5. Priority (and Effort if the field exists) via issue-field-values
# 6. edit the epic: issue numbers into the summary table and the "does not close until" line
# 7. post-create audit
```

Write all leaf bodies to files first, then create them in one pass. Creates are independent; only steps 3 to 6 need the numbers.

## Linking sub-issues

Two things bite, so use the script.

- **`sub_issue_id` is the REST database id, not the issue number.** Passing `123` for issue #123 parents the wrong issue or returns 404.
- **Resolve ids in bulk.** One GET per child is slow enough to time out on a large epic.

The script is idempotent, so a timeout mid-run can be resumed.

```python
import json, subprocess
REPO   = "OWNER/REPO"
EPIC   = 97
CHILDREN = [99, 100, 101]          # leaves only

def gh(*a):
    r = subprocess.run(["gh", *a], capture_output=True, text=True)
    if r.returncode != 0: raise SystemExit(f"FAIL {a}\n{r.stderr}")
    return r.stdout

# number -> REST database id, in bulk (add pages if the repo has more issues)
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

The same `ids` map gives the blocker ids for the `blocked_by` relationships.

## What does not get parented

An issue has one parent, so parenting is a claim about scope.

- **Follow-ups.** They are outside the epic's 100%. Parenting them inflates the progress bar.
- **Other epics.** Never nest an epic under an epic.
- **Issues that already have a parent.** Re-parenting is a human decision.

## Post-create audit (fail closed)

Run after linking. Every check passes, or you fix it and re-run before reporting. Checks 1 to 5 are about substance: they decide whether `do-work` can build the leaf. Checks 6 to 10 are structure.

**Substance, per leaf (read each body):**

1. **Trace** present, and it quotes the Ask or names a leaf that exists. **Delivers** present, names something a person or caller can do or see, and does not rely on another open leaf. For an approved removal leaf, Delivers states what is gone and what was verified unaffected.
2. **Acceptance criteria** present, and each one is observable without reading the diff. "Works", "handled", "improved" fail.
3. **Pass when** present, names a command or an action, and could fail.
4. **Touches** present and names paths. No two leaves without a dependency between them share a path.
5. **No open decision:** no "TBD", "to be decided", "assume", or question in a leaf body or in the epic's Decisions. A question mark inside the quoted Ask or a Trace line does not count.

5a. **Operational impact** present on every leaf whose Touches names a migration, existing data, config, env, job or dependency path, with a rollback line. Nothing destructive unless the epic's Decisions records the approval.

**Structure:**

6. Native sub-issue count equals the number of leaves, and every leaf number is in the list.
7. Every leaf title matches `^\[\d+(\.\d+)*\] `.
8. Every leaf has `Depends on <WBS id>` or `Depends on: (none)`, and every hard predecessor is in `GET .../dependencies/blocked_by` (or in a body `Blocked by` line where the API is unavailable or the predecessor is in another repo).
9. Epic body has `## Ask`, `**Integration branch:**`, `Work breakdown at a glance`, and `Epic does not close until`.
10. No assignees, no workflow labels, no Start or End date on any shipped issue. Type and Priority set where the org supports them ([issue-meta.md](issue-meta.md)).

(large) Also: the epic has the four spine sections and a first shippable slice, and every leaf has a `**Serves:**` line.

Print one pass or fail line per check.

### Structure checks as a script

```bash
REPO=OWNER/REPO
EPIC=97
BODY=$(gh issue view "$EPIC" --repo "$REPO" --json body -q .body)
for s in "## Ask" "Integration branch" "Work breakdown at a glance" "Epic does not close until"; do
  echo "$BODY" | grep -q "$s" || { echo "FAIL epic missing: $s"; exit 1; }
done
test "$(gh issue view "$EPIC" --repo "$REPO" --json assignees -q '.assignees|length')" = "0"
gh api "repos/$REPO/issues/$EPIC/sub_issues?per_page=100" -q '.[].number' | while read -r n; do
  [ -z "$n" ] && continue
  meta=$(gh issue view "$n" --repo "$REPO" --json title,body,assignees)
  title=$(echo "$meta" | jq -r .title)
  body=$(echo "$meta" | jq -r .body)
  echo "$title" | grep -Eq '^\[([0-9]+\.)*[0-9]+\] ' || { echo "FAIL #$n title missing WBS id"; exit 1; }
  for s in "Trace:" "Delivers:" "### Touches" "### Acceptance criteria" "### Pass when" "Depends on"; do
    echo "$body" | grep -q "$s" || { echo "FAIL #$n missing: $s"; exit 1; }
  done
  if echo "$body" | sed -n '/### Touches/,/### Acceptance/p' | grep -Eiq 'migrat|\.env|backfill|requirements.*\.txt|package\.json|pyproject'; then
    echo "$body" | grep -q "### Operational impact" || echo "WARN #$n may touch shared state, no Operational impact (see check 5a)"
  fi
  test "$(echo "$meta" | jq '.assignees|length')" = "0" || { echo "FAIL #$n has assignees"; exit 1; }
done
echo "STRUCTURE OK"
```

The script cannot judge checks 1 to 5. Read the bodies.

Report the issue URLs and the audit result to the user when done.

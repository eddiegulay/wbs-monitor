# GitHub issue meta fields

Read this at Ship it, before creating issues. An issue opened from an error with its evidence already in hand follows [`investigate-problem`](../../investigate-problem/SKILL.md) for its title, body, dedupe, and assignee. That skill investigates the code only. The Type, Priority, and Relationship steps below are for issues a plan ships.

Prefer **native GitHub sidebar fields**
(Type, Priority / issue fields, Relationships) over encoding the same facts only as labels
or body prose. Labels remain for kind/area when the org still uses them; they are not a
substitute for Type or Priority when those fields exist.

The UI surfaces these under the issue sidebar:

- **Type** (system): Feature / Bug / Task / … (org-configured)
- **Fields** (org issue fields): typically **Priority**, often **Effort**, Start / End dates, …
- **Relationships**: blocked by / blocking (and parent/sub-issue elsewhere)

Body `Depends on <WBS id>` is required on every leaf for `/do-work` parsing. When Relationships
are available, write the native `blocked_by` edge too; that pair is the whole dependency record.
A body `Blocked by` line is written only for a predecessor in another repo, or when the org has no
Relationships API.

## Discover once per ship (do not guess)

Resolve owner/org from `gh repo view --json nameWithOwner`.

```bash
OWNER=ORG   # org login, or skip fields if user-owned
REPO=OWNER/REPO

# Issue types (Type sidebar). Empty / 404 => Type unavailable; say so and continue.
gh api "orgs/$OWNER/issue-types" --jq '.[].name'

# Issue fields (Priority, Effort, …). Empty / 404 => Fields unavailable.
gh api "orgs/$OWNER/issue-fields" \
  --jq '.[] | {id, name, data_type, options: [.options[]?.name]}'
```

Record the mapping for this run:

```text
Type via: org issue-types -> Feature | Bug | Task | …
Priority field id: <id> options: Urgent | High | Medium | Low | …
Effort field id: <id> options: High | Medium | Low | …   # if present
Relationships: dependencies/blocked_by API (yes/no after first probe)
```

User-owned repos and some orgs will not have issue fields. **Fail soft:** still ship labels +
body predecessors; report which meta APIs were unavailable.

## Type

Set on every shipped issue. Match names **exactly** from `issue-types` (case-sensitive as
returned).

| Kind | Prefer Type (when present) |
| --- | --- |
| Epic / large feature container | `Feature` (or org's closest; never invent a type) |
| Work-package leaf | `Task` |
| Bug leaf | `Bug` |
| Follow-up / out of scope | `Task` (plus follow-up label) |

Create via REST so Type is set at birth (`gh issue create` has no `--type` flag):

```bash
gh api --method POST "repos/$REPO/issues" \
  -f title='[1.2.3] Deliverable name' \
  -f body="$(cat 123.md)" \
  -f type='Task' \
  -f labels[]='task'
# capture .number from the response
```

Or patch after `gh issue create`:

```bash
gh api --method PATCH "repos/$REPO/issues/$N" -f type='Task'
```

Verify: `gh api "repos/$REPO/issues/$N" --jq '.type.name'` is not `null`.

## Fields (Priority, Effort, …)

After the issue exists, set org issue fields by **field id** + option **name**:

```bash
# Priority (example ids from discovery; always use live ids)
gh api --method POST "repos/$REPO/issues/$N/issue-field-values" \
  --input - <<EOF
{"issue_field_values":[{"field_id":PRIORITY_FIELD_ID,"value":"High"}]}
EOF
```

### Defaults when the human did not specify

| Issue | Priority | Effort (if field exists) |
| --- | --- | --- |
| Epic | from triage / ask; else `Medium` | omit or `High` if large |
| Leaf with Size S | `Medium` unless stated | `Low` |
| Leaf with Size M | `Medium` | `Medium` |
| Follow-up | `Low` | omit |

If the plan or human named Urgent / P0 / P1, map onto the closest **exact** option name
(`Urgent`, `High`, …). Do not invent options.

**Do not set execution date fields while planning**, even when the plan or human names a target:

- Leave `Start date` empty because work has not started.
- Leave `End date` / `Target date` empty because `/do-work` sets both fields together on claim.
- Preserve any proposed target in the issue body or milestone so `/do-work` can use it.

Dates are execution state, like In progress and assignment. See `/do-work`
`reference/dates.md`.

Verify:

```bash
gh api "repos/$REPO/issues/$N/issue-field-values" \
  --jq '.[] | {name: .issue_field_name, value}'
```

## Relationships (blocked by)

Native Relationships replace an empty "None yet" sidebar. For every hard predecessor:

1. Keep the body line `Depends on <WBS id>` (required for `/do-work`).
2. Add the dependency via API (issue **database id**, not number):

```bash
# BLOCKER_ID = REST id of the predecessor issue
# N = issue number of the blocked leaf
gh api --method POST "repos/$REPO/issues/$N/dependencies/blocked_by" \
  -F issue_id=BLOCKER_ID
```

Resolve number -> id from the bulk id map already used for sub-issues (see `shipping.md`).

Idempotent: list first; skip if already present:

```bash
gh api "repos/$REPO/issues/$N/dependencies/blocked_by" --jq '.[].number'
```

Parent/child is **not** a Relationships row: that is native sub-issues (`shipping.md`). Do both.

Follow-ups (only when the user asked for one): do not parent them and leave Relationships empty.

## Projects (optional)

If the repo/org uses a Project board and the human wants cards at plan time:

```bash
gh issue create ... --project "Project title"
# or: gh project item-add ...
```

Still **do not** set workflow Status (Ready / In progress / …). `/do-work` owns Status.

## Sequence (meta after create)

1. Discover types + fields.
2. Create epic + leaves (with Type on create or immediate PATCH).
3. Link native sub-issues.
4. Set Priority / Effort on each issue. Leave Start / End date empty.
5. For each leaf predecessor: `POST .../dependencies/blocked_by` (body `Blocked by` only for
   cross-repo predecessors or when the API is unavailable).
6. Finalize the epic summary table with issue numbers.
7. Run post-create audit including meta checks.

## Post-create audit additions

Alongside `shipping.md` checks:

1. Every shipped issue has `type.name` set (when org issue-types exist).
2. Every shipped issue has Priority set (when a Priority issue field exists).
3. Every leaf with a hard predecessor has that predecessor in
   `GET .../issues/{n}/dependencies/blocked_by` (titles match the `Depends on` WBS ids).
4. No workflow Status set at plan time.
5. No Start / End date field set at plan time.

Print pass/fail per check. Fail-closed when the API exists and the value is missing; skip with
an explicit "n/a: issue-fields not enabled" when discovery returned empty/404.

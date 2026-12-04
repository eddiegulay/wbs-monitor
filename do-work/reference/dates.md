# Start and end dates

Read this before Step 3. Date metadata belongs to execution, not planning.

## When to set dates

Set both fields only when the issue is claimed and moves to **In progress**:

- **Start date:** the local calendar date on which work is claimed (`YYYY-MM-DD`).
- **End date:** the current target completion date, set at the same time.

Do not populate either date while creating, planning, triaging, or merely moving an issue to
Ready. Dates signal active work.

## Discover the fields

Do not guess field names or ids. Discover org issue fields once per run:

```bash
OWNER=ORG
REPO=OWNER/REPO

gh api "orgs/$OWNER/issue-fields" \
  --jq '.[] | {id, name, data_type, options: [.options[]?.name]}'
```

Match date-type fields case-insensitively:

- Start: `Start date` (or the org's exact start-date equivalent)
- End: `End date` or `Target date` (use the exact field the org exposes)

If there are multiple plausible fields, stop and ask. If date fields are unavailable or the repo
is user-owned, report `n/a`; do not replace them with labels or body prose.

## Choose the end date

Use the first available source:

1. An explicit target/deadline already stated by the human, issue, milestone, or parent epic.
2. The leaf size. Leaves are sized for one agent run, so the target is close:
   - **S:** the start date
   - **M:** the next working day
   - **L** (older plans only) or **no size:** the second working day after the start date

There is always an answer, so never stop to ask for an end date. Weekends do not count as working
days. These are target completion dates, not promises. Never shorten an explicit date to fit a size.
If a leaf is still open past its End date when you next touch it, move the End date to that day's
target by the same rule and say so in the comment.

## Write and verify

Use live field ids and ISO dates:

```bash
gh api --method POST "repos/$REPO/issues/$N/issue-field-values" \
  --input - <<EOF
{"issue_field_values":[
  {"field_id":START_FIELD_ID,"value":"YYYY-MM-DD"},
  {"field_id":END_FIELD_ID,"value":"YYYY-MM-DD"}
]}
EOF

gh api "repos/$REPO/issues/$N/issue-field-values" \
  --jq '.[] | select(.issue_field_name == "Start date" or .issue_field_name == "End date" or .issue_field_name == "Target date") | {name: .issue_field_name, value}'
```

The claim is incomplete until both discovered fields contain the intended values. If the API
write fails definitively, do not pretend it succeeded: apply abort hygiene (unassign, return to
Ready), report the permission/API blocker, and leave a comment stating the intended dates.

## Roll dates up to the parent epic

For a WBS leaf with a parent epic, inspect all **native work-package sub-issues** before writing
dates. Exclude follow-ups and unrelated body links.

### First WBS item to start

This leaf is the first item when no sibling work package has a Start date. When claiming it:

1. Set the leaf Start and End dates normally.
2. Set the epic **Start date** to the same date as the leaf.
3. Do not overwrite an existing earlier epic Start date. If the epic already has a later date,
   correct it to the leaf's earlier start and explain the correction.

The epic begins when its first real leaf begins, not when planning created the epic.

### Last WBS item to start

This leaf is the last item when every other native work-package sibling already has a Start date.
When claiming it:

1. Set the leaf Start and End dates normally.
2. Set the epic **End date** to the latest target End date among all of its work-package leaves.
3. Never shorten the epic End date below a later explicit epic target. If the calculated leaf
   maximum conflicts with an explicit target, preserve the later date and call out the variance.

This is the first moment the whole epic has an execution-backed date range. Do not infer "last"
from the numerically highest WBS id, dependency depth, or issue creation order.

If the epic has exactly one work-package leaf, that leaf is both first and last: set both epic
Start and End dates during the same claim.

### Verify the rollup

After either boundary event, read back both the leaf and epic fields. The claim comment must say
which rollup occurred:

```text
Epic dates: Start set from first WBS item | End set from last WBS item | unchanged
```

If parent resolution or the native child list is ambiguous, stop and ask. Do not update a guessed
epic.

## Resume and abort

- **Resume:** preserve the original Start date. Keep End date if still credible; if it is past or
  scope changed, set a new target and state why in the issue comment.
- **Abort after claim:** preserve Start date as execution history. Preserve End date as the last
  forecast, and state in the abort comment that it is no longer an active commitment.
- **Do not set End date to the PR-open or merge date.** It is the target chosen at start.

## Claim comment

Include the dates:

```text
Started: YYYY-MM-DD
Target end: YYYY-MM-DD
```

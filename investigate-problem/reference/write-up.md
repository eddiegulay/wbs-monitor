# Writing the issue

Read this at Step 4, after triage, the code survey, and the prevention pass. The sections follow `plan-work/reference/issue-templates/bug.yml`: what is broken (Summary), who it hits (Impact), what happens versus what should happen (Current vs expected), what else in the code the cause touches (What else is affected), and the given error line (Evidence). One concrete next step replaces the template's free-text notes. `Done when` is the observable stand-in for that template's acceptance criteria.

These issues leave out the rest of `bug.yml`: the repro checkbox list, the area checkboxes, the priority choices, and the preflight checkbox. The duplicate search already happened in Step 1.

## Title

```text
[logs] <service>: <plain-English problem> (<error type>)
```

- `<service>` is the service, not a process role. Omit `-main`, `-replica`, and worker-role suffixes.
- The middle is a short statement a person can understand. The error type sits in the parentheses, so the middle does not need the class name, the file name, or the word "unhandled".
- The title is a full phrase. It does not end mid-word.

Reject the title and write another one when any of these is true:

- It contains `<N>`, `unexplained`, `unhandled exception`, or `cause unconfirmed`.
- It is cut off. A title that ends mid-word, or that uses `<N>` in place of a number, is this failure. Use the full phrase from the given line.
- The middle is only an exception class and a file name.

## Body

In this order. No other sections.

```markdown
## Summary

<One or two sentences. The plain-English problem, the service, and the error type. Say if the cause is in our code or outside it.>

## Impact

<none | internal | customer <who> lost <what>>
<A count only when the given evidence already states it. Say that it came from the given evidence.>

## Current vs expected

Current: <what the given line shows>
Expected: <what the code should do instead>

## Evidence

- Error: <the given error line, 2000 characters at most>
- Count: <only if the given evidence states one; quote it>
- Window: <only if the given evidence states one>
- Where: <only if the given evidence names the process>
- First seen / last seen: <only if the given evidence states them>

## Likely cause

<in our code | outside our code>. <One sentence. If outside our code, this sentence is the whole cause investigation.>
Confidence: <confirmed | likely | unconfirmed>
Evidence: `<the given line>`
Path: `<file:line, or "no frame in the given evidence">`
Handling: <retried | swallowed | fatal> (`path:line` of the try/except, or "nothing catches it")

## What else is affected

- Other call sites: <grep count and paths, or "not checked">
- Other code paths that raise the same error: <paths, or "none found">
- Code gaps: <path:line, or "none found">

## Other ways this can happen & prevention

Other code paths, inputs, and gaps. Not anything outside the repo.

| Cause | Status | Prevention |
| --- | --- | --- |
| <code path, input, or gap> | <seen \| possible \| ruled out> | <one code measure. Owner: code. A ruled-out row has the evidence and no new measure.> |

## Next step

<One code action. It names a path when there is one, and it matches the exception in the given evidence.>

## Done when

<The cause is recorded, the code preventions are in place, and the failure does not come back outside a recorded restart or other known event.>
```

Rules for the fields:

- **Impact** is `none`, `internal`, or a customer loss with a real who and a real what from the given evidence. No customer in the given lines means `internal` or `none`. Do not write "customers affected" without a name or a count you can point at.
- **Evidence** quotes the given error line and any count, window, or process name already written there. Cut a line at 2000 characters and mark it cut. Do not fill `<omitted>` gaps, `<PHONE>`, `<REDACTED>`, or `<N>`. Do not promote a redaction token into a phone number, a customer, or a count of either. Do not replace the given count with a new one.
- **Likely cause** is `in our code` or `outside our code`. `unconfirmed` only when the exception line is absent from the given evidence. **Handling** is `retried`, `swallowed`, or `fatal`, with the `try`/`except` path. "Unhandled" in a drafted title is not handling. Outside our code: one sentence, then the handling. Do not continue into the outside system.
- **Other ways** lists code paths, inputs, and gaps only. Each `seen` or `possible` row, and each gap, has one code measure (a retry, an idempotency guard, a timeout, or a validation check). Owner: `code`. A `ruled out` row cites the evidence and adds no measure.
- **Next step** is one sentence about the code. It matches the exception in the given evidence. Do not paste a fix for a different status or a different exception. "unclear - inspect the sample" is not a next step. The prevention table is not a second next step.
- **Done when** includes the code preventions, not only a note about this occurrence. A one-off that has already stopped uses this shape: the cause is recorded on the issue, and there is no recurrence outside a recorded restart or other known event, and each code measure in the table is true. "Investigate" and "watch" are not done conditions. Do not wait for a fresh copy of an incident that has already stopped.
- No em dashes or en dashes.

The survey surprise from Step 2 stays in your notes. It enters the body only when it changes the cause or the code paths, and then it goes in **Likely cause** or **What else is affected**.

## Create

Use the labels the target repo already has. `gh label list` first. Add `bug` and `logs` when those names exist. Do not invent a `severity:*` label on create. On a correction, keep the issue's existing `severity:*` label. Do not add, remove, or replace it. Two processes of the same service are still one issue. Do not open the second one.

```bash
gh label list --repo OWNER/REPO
gh issue create --repo OWNER/REPO \
  --title "[logs] <service>: <problem> (<error type>)" \
  --body-file issue.md \
  --assignee eddiegulay \
  --label bug --label logs
```

Skip a `--label` the repo does not have. If assign fails, say so in the output. Do not leave it unassigned without saying so.

On a duplicate, edit the kept issue's title, cause, and next step. The replacement body still has the Evidence section (the given error line, and any count or window the given evidence already stated) and the prevention table. Leave every `severity:*` label as it is. Then comment with the corrected cause, title, and next step, and say the severity label was unchanged.

```bash
gh issue edit N --repo OWNER/REPO --title "..." --body-file issue.md --add-assignee eddiegulay
gh issue comment N --repo OWNER/REPO --body "..."
gh issue reopen N --repo OWNER/REPO   # only when the duplicate is closed and the failure is current
```

## Reject before create

Read the title and the body once more. Fix and re-read before `gh issue create`.

1. Title matches `[logs] <service>: <plain-English problem> (<error type>)`.
2. Title has none of `<N>`, `unexplained`, `unhandled exception`, `cause unconfirmed`, and it is not cut off.
3. Impact is present and uses no invented count or name.
4. The evidence line is from the given sample and is at most 2000 characters.
5. Cause is `in our code` or `outside our code`. Confidence is `unconfirmed` only if the exception line is missing.
6. Exactly one next step, and it matches the exception in Evidence.
7. Handling is `retried`, `swallowed`, or `fatal`, with a path.
8. The prevention table is code only. Each live row has one code measure. Owner: `code`.
9. `Done when` includes those measures. A stopped one-off records the cause and bars recurrence outside a recorded restart or known event.
10. A correction does not change `severity:*`.
11. Assignee is `eddiegulay`.
12. No em dashes or en dashes.

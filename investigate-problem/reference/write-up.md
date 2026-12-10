# Writing the log issue

Read this at Step 3, after triage and the survey. The sections follow `plan-work/reference/issue-templates/bug.yml`: what is broken (Summary), who it hits (Impact), what happens versus what should happen (Current vs expected), what else the cause touches (What else is affected), and the log detail that template puts under environment and logs (Evidence). One concrete next step replaces the template's free-text "additional" notes. `Done when` is the observable stand-in for that template's acceptance criteria.

Log issues leave out the rest of `bug.yml`: the repro checkbox list, the area checkboxes, the priority dropdown, and the preflight checkbox. The duplicate search already happened in Step 1.

## Title

```text
[logs] <service>: <plain-English problem> (<error type>)
```

- `<service>` is the service, not the container role. Drop `-main`, `-replica`, and worker-role suffixes. Use the repo's service name when the container abbreviates it (`briqpilot-main` in repo `briq-pilot` is `briq-pilot`).
- The middle is a short statement a person can understand. The error type sits in the parentheses, so the middle does not need the class name, the file name, or the word "unhandled".
- The title is a full phrase. It does not end mid-word.

Reject the title and write another one when any of these is true:

- It contains `<N>`, `unexplained`, `unhandled exception`, or `cause unconfirmed`.
- It is cut off. voice-engine #4 (`Failed to clos`, with `<N>` in place of the version and the line) is this failure. The sample's own line is the full sentence: `Failed to close conn: tls: failed to send closeNotify alert (but connection was closed anyway)`.
- The middle is only an exception class and a file (`unhandled ConnectionRefusedError in dial_jobs.py`). voice-engine #5 was that title, and the handler retries.

## Body

In this order. No other sections.

```markdown
## Summary

<One or two sentences. The plain-English problem, the service, and the error type.>

## Impact

<none | internal | customer <who> lost <what>>
<Counts only when you can point at the log field or the query. Say where the count came from.>

## Current vs expected

Current: <what the log shows, including the error text the operator would see>
Expected: <what should have happened instead>

## Evidence

- Error: <the error line, 2000 characters at most>
- Count: <your count, the query it came from. If the monitor's count differs, write both and say which you kept.>
- Window: <first> to <last>, EAT. Log clocks are UTC (+3h).
- Container: `<container>` / <host>
- First seen / last seen: <from the sample>

## Likely cause

<our code | dependency | infrastructure | customer side>. <One sentence.>
Confidence: <confirmed | likely | unconfirmed>
Evidence: `<the line>`
Path: `<file:line, or "no frame in the sample">`
Handling: <retried | swallowed | fatal> (`path:line` of the try/except, or "nothing catches it")

## What else is affected

- Other call sites: <count and paths, or "not checked">
- Other services in the same window: <containers the lookback names, or "none named">
- Bad data: <what, or "none shown">

## Other ways this can happen & prevention

The same symptom, not only this occurrence. One row per cause or gap from Step 3.

| Cause | Status | Prevention |
| --- | --- | --- |
| <cause or gap> | <seen \| possible \| ruled out> | <one measure and owner: code, infra, or customer. A ruled-out row has the evidence and no new measure.> |

## Next step

<One action. A person can do it. It names the path when there is one, and it matches the status and the exception you quoted.>

## Done when

<This occurrence is explained, the preventive measures are in place, and the symptom does not come back outside a recorded restart or other known event.>
```

Rules for the fields:

- **Impact** is `none`, `internal`, or a customer loss with a real who and a real what. No customer in the sample means `internal` or `none`. Do not write "customers affected" without a name or a count you can point at. `none` is right when the line itself says the operation finished (the connection was already closed) and nothing else in the sample shows a loss.
- **Evidence** quotes the log. Cut a line at 2000 characters and mark it cut. Do not fill `<omitted>` gaps, `<PHONE>`, `<REDACTED>`, or `<N>`. Do not promote a redaction token into a phone number, a customer, or a count of either. If your count and the monitor's count disagree, write both and keep yours. voice-engine #5 said 6 errors; Loki on `{container="briq_voice_engine"}` showed 3 `dial job loop failed` ERROR lines, so the body says 3.
- **Likely cause** uses `unconfirmed` only when that exception line is absent. Quote the line that carries the confidence. **Handling** is `retried`, `swallowed`, or `fatal`, with the `try`/`except` path. "Unhandled" in the monitor's title is not handling.
- **Other ways** lists every cause you considered. Each `seen` or `possible` row, and each code gap, has one measure and an owner (`code`, `infra`, or `customer`). A `ruled out` row cites the evidence and adds no measure.
- **Next step** is one sentence. It matches this error. A customer webhook that returned HTTP 404 gets a 404 next step (the URL or the route). It does not get the HTTP 525 SSL sentence. message-engine #94 is a 404 (`last_error=HTTP 404`) and its drafted next step still describes the 525 SSL handshake fix. That draft fails this check. "unclear - inspect the sample" is not a next step. The prevention table is not a second next step.
- **Done when** includes the preventive measures, not only a fix for this occurrence. A one-off that has already stopped uses this shape: the cause is recorded on the issue, and there is no recurrence outside a recorded restart or other known event, and each measure in the table is true (announced, guarded, or written into the runbook). "Investigate" and "monitor" are not done conditions. Do not wait for a fresh copy of an incident that has already stopped.
- No em dashes or en dashes.

The survey surprise from Step 2 stays in your notes. It enters the body only when it changes the cause or the blast radius, and then it goes in **Likely cause** or **What else is affected**.

## Create

Use the labels the target repo already has. `gh label list` first. Add `bug` and `logs` when those names exist. Do not invent a `severity:*` label on create. On a correction, keep the issue's existing `severity:*` label. Do not add, remove, or replace it. Main and replica are still one issue; the way to stop two severities is to not open the second issue.

```bash
gh label list --repo OWNER/REPO
gh issue create --repo OWNER/REPO \
  --title "[logs] <service>: <problem> (<error type>)" \
  --body-file issue.md \
  --assignee eddiegulay \
  --label bug --label logs
```

Skip a `--label` the repo does not have. If assign fails, say so in the output. Do not leave it unassigned without saying so.

On a duplicate, edit the kept issue's title, cause, and next step. The replacement body still has the Evidence section (error line, count, EAT window, container, first and last seen) and the prevention table. Leave every `severity:*` label as it is. Then comment with the corrected cause, title, and next step, and say the severity label was unchanged.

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
4. The evidence line is from the sample and is at most 2000 characters.
5. Confidence is `unconfirmed` only if that exception line is missing.
6. Exactly one next step, and it matches the status and the exception in Evidence.
7. Handling is `retried`, `swallowed`, or `fatal`, with a path.
8. A disagreed count names both numbers and keeps yours.
9. The prevention table is present. Each live cause and each gap has one measure and an owner.
10. `Done when` includes those measures. A stopped one-off records the cause and bars recurrence outside a recorded restart or known event.
11. A correction does not change `severity:*`.
12. Assignee is `eddiegulay`.
13. No em dashes or en dashes.

---
name: investigate-problem
description: "Use when an error and its evidence are already in hand and a new GitHub issue should be opened, and not for a routine comment on an issue that already tracks that failure. Investigate the code only: the failing file and line, its callers, whether the error is retried, swallowed, or fatal, and other code paths that can produce the same error. If the cause is outside our code, say so in one line, show the handling, and stop. Name a code-level prevention for each code gap. Read-only. Does not plan, size, assign a work package, or change code."
argument-hint: "[error text and the log lines already given]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Investigate a problem

You diagnose the code. Then you either stop, correct an existing issue, or open one issue.

The input is the error and the evidence already given: the issue text and the log lines in front of you. You do not go looking for more evidence outside the repository.

This is the investigation half of `plan-work`: Gate A (triage) and a code survey in the spirit of Gate C, then a pass over other code paths that can produce the same error, then a bug write-up taken from `plan-work/reference/issue-templates/bug.yml`. It has no scope gate, no decisions gate, and no decomposition. No user stories, requirements, WBS, sizing, or work-package assignment.

**Write no code.** No pull request. Prevention is named in the issue. It is not implemented here.

The investigation stays inside the repository: the failing file and line, its callers, its error handling, and other code paths that can raise the same error. If the cause is outside our code, say so in one line, show how the code handles it, and stop. Do not investigate what sits outside the repo.

## When to run

Run this skill only when the error and its evidence are already in hand and you are about to open a **new** issue.

Do not run it for a routine comment on an issue that already tracks this failure ("N more occurrences", a recovery note, a fresh sample of the same cause). Those comments stay short. They do not re-diagnose, and they do not get a new title.

## Step 1: triage

Same job as `plan-work` Gate A, aimed at the given error line.

1. **Restate the problem in one sentence**, in plain English, from the error line. A file name, an exception class, or a drafted title is not the restatement.

2. **Decide.** An ERROR with impact, or WARN / known noise.
   - Read the level on the given line. `WARN` is not an issue. `INFO` and `DEBUG` are not issues.
   - Known noise, including when a drafted title treats the line as an error: `user initiated abort`, `received packet too old`, `could not get packet from bucket`. A user closing a connection is noise.
   - Impact may be `none` or `internal`. An ERROR with no customer named is still an ERROR. Lack of a customer name does not make it noise.
   - If it is noise, stop. The whole output is:

     ```text
     no issue
     <one-sentence restatement>
     <the line that makes it noise>
     ```

     Do not create an issue. Do not comment. A count of phone numbers, endpoints, or people is not real when the given lines contain none. Output: `no issue`.

3. **Search for a duplicate** before any create. Closed issues count.

   ```bash
   gh issue list --repo OWNER/REPO --state all --limit 100 --search "<dedupe key>"
   ```

   Some `gh` versions return only open issues once `--search` is set. If the result looks open-only, run the closed search too (`--state closed`, or `is:closed` in the query) before calling the failure new.

   - **One service.** `main`, `replica`, and workers are the same service. Omit `-main`, `-replica`, and worker-role suffixes (`-worker`, and role suffixes such as `-ig-worker`) before you search and before you title.
   - **Dedupe key**, taken from the given evidence:
     - Webhooks: `app_id` plus the URL host in the given line.
     - A named error code, when the given evidence has one.
     - Everything else: the cause (the exception or the error text), not the process name and not the severity.
   - Search on that key. A search on the process name alone misses the twin.
   - One open issue per key. A second process of the same service is not a second issue. Do not open it.

4. **If a duplicate exists, do not open another issue.** Keep going through the code survey, the prevention pass, and the write-up, then use that write-up to comment on the existing issue and correct its **cause**, **title**, and **next step**. Leave its `severity:*` label as it already is. Do not add or replace a severity label on a correction. Assign `eddiegulay` if the issue has no assignee. If the failure is happening now and the issue is closed, reopen it in that same update. If two issues already exist for the same key, correct the older one's cause, title, and next step, leave its `severity:*` label unchanged, and comment on the newer that it is the same failure. Point the comment at the kept issue. Do not change the newer issue's `severity:*` label either.

Finding a duplicate is a success. After the correction, report the URL and what you changed, then stop.

## Step 2: survey the code

**Open the repo. Nothing in the cause comes from memory or from a drafted "likely cause" you did not check against the file.**

The drafted text is a lead. It is often wrong: it marks the cause unconfirmed while the exception is already in the given lines, and it calls a caught retry "unhandled".

1. **Open the file and line** in the traceback, in the repo the evidence names, at that line. `gh api repos/OWNER/REPO/contents/<path>` when the tree is not checked out. Read the function. If the given sample has no frame, say so and continue from the error line.
2. **Read the handling around that line.** Find the `try` / `except` (or the equivalent) that wraps it. State one of: `retried`, `swallowed`, or `fatal`, and quote the handler with `path:line`.
   - `retried`: the handler logs and tries again (a sleep, a loop, a retry helper).
   - `swallowed`: the handler continues without a retry and without failing the operation.
   - `fatal`: nothing catches it, or the handler re-raises or exits.
3. **Classify the cause** as one of two:
   - `in our code`, with `path:line` and the line that raises or builds the error.
   - `outside our code`.
   - Put a confidence next to it, and quote the evidence line from the given sample.
   - `confirmed`: the exception or error line states the cause.
   - `likely`: that line and the file you opened agree, and one detail is inferred.
   - `unconfirmed`: the exception line is genuinely missing from the given sample. Use this word only then. A line you do not have a stored pattern for is not unconfirmed. The last line of the given traceback is the exception line.
   - **If the cause is outside our code, stop the cause investigation.** One line that says so, the evidence line, and how the code handles it (`retried`, `swallowed`, or `fatal`, with `path:line`). Do not explain the outside system. Step 3 still runs, and it stays inside the repo: other code paths and code gaps only.
4. **Callers and other code paths.** Grep the repo. Write each item only when you can point at it. Otherwise write `not checked`.
   - Other call sites of the same function, with the count the grep returned.
   - Other functions in this repo that raise or build the same error.
5. **One survey surprise**, with `path:line`. If you found nothing you did not expect, say the survey was thin and name the file you opened. A survey you did not open is thin. Say that.

Use counts and names only when they are already in the given evidence or in a grep you ran in the repo. Do not invent a count, a phone number, or a customer. A redaction token (`<PHONE>`, `<REDACTED>`, `<N>`) is not data. Do not copy "N distinct phone numbers" or "N distinct endpoints" when the given lines do not contain them. Do not go outside the repo to recount the given lines.

## Step 3: other ways this can happen + prevention

The investigation is finished only when the same failure is harder to meet again in **this code**. This step is still diagnosis. Name the measure. Do not edit the code.

Start from the confirmed cause and the failing path. List other code paths and inputs that can trigger the same failure. Mark every row:

- `ruled out`, with the evidence (`path:line` or a given line).
- `possible`, with the code check that would decide it.
- `seen`, with the line or path that shows it.

Find code gaps on that path. Look for a write that sits outside a `try`, a missing retry or idempotency guard, a missing timeout, or input that is not validated.

For each cause that is `seen` or `possible`, and for each gap, give **one** code-level prevention: a retry, an idempotency guard, a timeout, or a validation check. The owner is `code`. A `ruled out` row stays in the table with its evidence and no new measure.

## Step 4: write-up

Read `reference/write-up.md`, `reference/example.md`, and `reference/example-voice-engine-5.md`. The sections follow `bug.yml` (summary, impact, current, expected, what else is affected, plus the given error line and one next step). These issues do not use that template's repro steps, area checkboxes, priority choices, or acceptance-criteria checklist. The prevention pass becomes the section `Other ways this can happen & prevention`.

`Done when` covers this occurrence and the code preventions. A one-off that has already stopped uses: cause recorded on the issue, and no recurrence outside a recorded restart or other known event, plus those measures.

If Step 1 found a duplicate, this write-up is the correction: edit and comment, keep the existing `severity:*` label, and do not create. Otherwise create the issue with `gh`, assigned to `eddiegulay`. Then stop.

## Output

One of these, and nothing else:

- `no issue`, the one-sentence restatement, and the noise line.
- The existing issue URL, and the cause, title, and next step you corrected. Say that `severity:*` was left as it was.
- The new issue URL.

## Quality bar

- The one-sentence restatement can be read without the log line.
- Noise never reaches `gh issue create`.
- The cause is `in our code` with a path, or `outside our code` in one line plus the handling.
- The handling is `retried`, `swallowed`, or `fatal`, with `path:line`.
- Impact is `none`, `internal`, or `customer <who> lost <what>` with a count you can point at in the given evidence.
- Evidence quotes the given error line. It does not add a count you went and fetched.
- The prevention table is code paths and code gaps only. Each live row has one code measure.
- `Done when` includes those measures. A stopped one-off does not wait on a fresh copy of the same incident.
- The title passes the reject list in `reference/write-up.md`.
- There is exactly one next step, and it matches the error in the given evidence.
- A correction does not change `severity:*`.

## Hard rules

- **Code only.** The failing file and line, its callers, its handling, and other code paths in this repo. If the cause is outside our code, one line, the handling, and stop.
- **Read-only.** No code change, pull request, user story, requirement, WBS, size, or work-package assignment.
- **New issues only.** A routine recurrence comment does not run this skill.
- **No second issue for the same dedupe key.** `gh issue list --state all`. Main, replica, and workers are one service.
- **On a correction, keep the existing `severity:*` label.**
- **Dedupe keys:** webhooks by `app_id` plus the URL host in the given evidence, a named error code when the evidence has one, everything else by cause.
- **`unconfirmed` only when the exception line is missing from the given evidence.**
- **Never invent counts or names.** Quote a count only when the given evidence or a repo grep states it.
- **Error text in the body is at most 2000 characters.** Do not reconstruct truncated or redacted spans.
- **State whether the error is retried, swallowed, or fatal.**
- **Prevention is code-level only.** One measure for each live code path or gap. Owner: `code`.
- **Assign the issue to `eddiegulay`.**
- **Never use em dashes or en dashes** in the title or the body.
- **Say when the survey was thin.** Do not fill the cause from a pattern you did not read in the file.

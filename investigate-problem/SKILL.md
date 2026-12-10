---
name: investigate-problem
description: "Diagnose a Grafana or Loki error before a new GitHub issue is opened. Restate it, drop WARN and known noise, dedupe main/replica/workers as one service, confirm the cause from the log line and the code, and write one issue. Use only when opening a new log issue, not for a routine comment on a recurring one. Read-only. Does not plan, size, assign a work package, or change code."
argument-hint: "[Loki or Grafana finding | log excerpt | container and error line]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Investigate a problem

You diagnose. Then you either stop, correct an existing issue, or open one issue.

This is the investigation half of `plan-work`: Gate A (triage) and Gate C (survey), then a bug write-up taken from `plan-work/reference/issue-templates/bug.yml`. It has no scope gate, no decisions gate, and no decomposition. No user stories, requirements, WBS, sizing, or work-package assignment.

**Write no code.** No pull request, no restart, no dashboard edit, no migration.

## When to run

Run this skill only when a Grafana/Loki finding is about to become a **new** issue.

Do not run it for a routine comment on an issue that already tracks this failure ("N more occurrences", a recovery note, a fresh sample of the same cause). Those comments stay short. They do not re-diagnose, and they do not get a new title.

## Step 1: triage

Same job as `plan-work` Gate A, aimed at a log line.

1. **Restate the problem in one sentence**, in plain English, from the error line. A file name, an exception class, or the monitor's title is not the restatement.

2. **Decide.** An ERROR with impact, or WARN / known noise.
   - Read the level on the line. `WARN` is not an issue. `INFO` and `DEBUG` are not issues.
   - Known noise, including when the monitor's query matched the line: `user initiated abort`, `received packet too old`, `could not get packet from bucket`. A user closing a connection is noise.
   - Impact may be `none` or `internal`. An ERROR with no customer named is still an ERROR. Lack of a customer name does not make it noise.
   - If it is noise, stop. The whole output is:

     ```text
     no issue
     <one-sentence restatement>
     <the line that makes it noise>
     ```

     Do not create an issue. Do not comment. Example, from voice-engine #6: the line is `WARN` at `buffer/buffer_base.go:1232`, `could not get packet from bucket`, error `received packet too old`. The sample contains no phone numbers, so "6 distinct phone numbers" is not a count you can file. Output: `no issue`.

3. **Search for a duplicate** before any create. Closed issues count.

   ```bash
   gh issue list --repo OWNER/REPO --state all --limit 100 --search "<dedupe key>"
   ```

   Some `gh` versions return only open issues once `--search` is set. If the result looks open-only, run the closed search too (`--state closed`, or `is:closed` in the query) before calling the failure new.

   - **One service.** `main`, `replica`, and workers are the same service. Strip `-main`, `-replica`, and worker-role suffixes (`-worker`, and role suffixes such as `-ig-worker`) before you search and before you title. `briq-message-engine` and `briq-message-engine-replica` are one service. `briqpilot-main` and a `briqpilot-*-worker` are one service. Unrelated containers in the same repo stay separate: `briq_livekit` and `briq_voice_engine` are not the same service.
   - **Dedupe key.**
     - Webhooks: `app_id` + URL host.
     - Karibu: the error code.
     - Everything else: the cause (the exception or the error text), not the container and not the severity.
   - Search on that key. A search on the container name alone misses the twin.
   - One open issue per key. A second container is not a second issue, and it does not get a different severity. message-engine #92 (`severity:watch`, replica) and #93 (`severity:red`, main) are one webhook failure (same `app_id`, same host).

4. **If a duplicate exists, do not open another issue.** Keep going through the survey and the write-up, then use that write-up to comment on the existing issue and correct its **cause**, **title**, and **next step**. Assign `eddiegulay` if the issue has no assignee. If the failure is happening now and the issue is closed, reopen it in that same update. If main and replica already have two issues, correct the older one (cause, title, next step, one severity) and comment on the newer that it is the same failure, with the same cause and the same severity. Point the comment at the kept issue.

Finding a duplicate is a success. After the correction, report the URL and what you changed, then stop.

## Step 2: survey

Same discipline as `plan-work` Gate C. **Open the repo. Nothing in the cause comes from memory, from the monitor's "likely cause", or from a pattern name you did not read.**

The monitor's draft is a lead. It is often wrong: it marks the cause unconfirmed while the exception is in the sample (pilot #831 ends on `httpx.ReadTimeout`; voice-engine #5 includes `the database system is shutting down`), and it copies a next step from a different error (message-engine #94 is HTTP 404 and still suggests the SSL 525 fix).

1. **Open the file and line** in the traceback, in the repo the log names, at that line. `gh api repos/OWNER/REPO/contents/<path>` when the tree is not checked out. Read the function. If the sample has no frame, say so and continue from the error line.
2. **Classify the cause** as one of: `our code`, `dependency`, `infrastructure`, `customer side`.
   - Put a confidence next to it, and quote the evidence line.
   - `confirmed`: the exception or error line states the cause.
   - `likely`: that line and the file you opened agree, and one detail is inferred.
   - `unconfirmed`: the exception line is genuinely missing from the sample. Use this word only then. A line you do not have a stored pattern for is not unconfirmed. The last line of the traceback is the exception line, including `httpx.ReadTimeout`.
   - When the sample contains several exceptions, pick the one that explains the failure. In voice-engine #5 the database is shutting down (`asyncpg.exceptions.CannotConnectNowError`), and the `ConnectionRefusedError` to port 5432 follows. The cause is the shutdown.
   - Webhook `last_error=HTTP <status>` at a customer host is `customer side`, `confirmed`. The status in the next step is the status in the line.
3. **Blast radius.** Write each item only when you can point at it. Otherwise write `not checked`.
   - Other call sites of the same function: grep, with the count you got.
   - Other services that actually error in the same window. Name only containers the lookback names. Several services failing together on connect (a database shutting down) is one incident, not one bug per container.
   - Bad data already written, and where.
4. **One survey surprise**, with `path:line`. If you found nothing you did not expect, say the survey was thin and name the file you opened. A survey you did not open is thin. Say that.

Do not invent a count, a phone number, a customer, or a host. A redaction token (`<PHONE>`, `<REDACTED>`, `<N>`) is not data. Every count you keep comes from a log field or a query you ran. If you cannot point at it, leave it out. Do not copy "N distinct phone numbers", "N distinct endpoints", or a rate the sample does not support.

Production row counts, deployed timeouts, and traffic are not in the repo. Do not assume them. If one of them is the whole question, the next step is to check that fact, and the cause stays at the confidence the log supports.

## Step 3: write-up

Read `reference/write-up.md` and `reference/example.md`. The sections follow `bug.yml` (summary, impact, current, expected, what else is affected, plus the log evidence and one next step). Log issues do not use that template's repro steps, area checkboxes, priority dropdown, or acceptance-criteria checklist.

If Step 1 found a duplicate, this write-up is the correction: edit and comment, and do not create. Otherwise create the issue with `gh`, assigned to `eddiegulay`. Then stop.

## Output

One of these, and nothing else:

- `no issue`, the one-sentence restatement, and the noise line.
- The existing issue URL, and the cause, title, and next step you corrected.
- The new issue URL.

## Quality bar

- The one-sentence restatement can be read without the log.
- Noise never reaches `gh issue create`.
- The cause in the issue is a line from the sample, with a path when the sample has one, a class, and a confidence.
- Impact is `none`, `internal`, or `customer <who> lost <what>` with a count you can point at.
- The body has the time window in EAT, the container, and first and last seen.
- The title passes the reject list in `reference/write-up.md`.
- There is exactly one next step, and it matches the error you quoted.

## Hard rules

- **Read-only.** No code, pull request, restart, user story, requirement, WBS, size, or work-package assignment.
- **New issues only.** A routine recurrence comment does not run this skill.
- **No second issue for the same dedupe key.** `gh issue list --state all`. Main, replica, and workers are one service and one severity.
- **Dedupe keys:** webhooks by `app_id` + host, Karibu by error code, everything else by cause.
- **`unconfirmed` only when the exception line is missing.**
- **Never invent counts or names.**
- **Error text in the body is at most 2000 characters.** Do not reconstruct truncated or redacted spans.
- **Assign the issue to `eddiegulay`.**
- **Never use em dashes or en dashes** in the title or the body.
- **Say when the survey was thin.** Do not fill the cause from a pattern you did not read.

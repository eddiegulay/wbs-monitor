# Worked example: handler and a code gap

Voice-engine issue 5. Nothing was posted. This example keeps two code findings from the trial and the frames in the original issue: the retry loop, and a write that sits outside the `try`. The filed title called the error an unhandled `ConnectionRefusedError` in `dial_jobs.py`. That title is rejected: the middle is an exception class and a file name, and the handler retries.

The existing `severity:watch` label stays. A correction does not pick a new severity. Assignee `eddiegulay` was already set.

## The failing call

The given sample shows `dial job loop failed`. `run_forever` at `src/service/providers/dial_jobs.py:59` calls `fail_stale`. The traceback also names `fail_stale` at `src/service/db/dial_jobs.py:52`. The sample ends in `ConnectionRefusedError`.

Cause: **outside our code.** The exception is raised from that call. One line is the whole cause. The handler is what the issue records next. This example does not investigate why the call failed.

## Handling

**Retried.** `run_forever` at `src/service/providers/dial_jobs.py` lines 58-66 is `try/except Exception`. The handler logs `dial job loop failed` and sleeps 1.5 s, then the loop continues. The filed "unhandled" error was caught. It was not swallowed (it is logged) and not fatal.

Survey surprise: `src/service/providers/dial_jobs.py:58-66`.

## Code gap

`mark_sent` at `dial_jobs.py:36`, in `_dial`, sits outside the `try`, after a successful send. If `mark_sent` fails, the job stays `sending`, and `fail_stale` marks it failed with "outcome unknown" 5 minutes later even though the send succeeded. Jobs still `queued` are untouched, because `claim` fails before it changes a row. The trial did not see this gap in the incident.

## What the skill writes

Title:

```text
[logs] voice-engine: dial loop retries the connection error (ConnectionRefusedError)
```

Body:

```markdown
## Summary

`run_forever` catches the connection error, logs `dial job loop failed`, and retries after 1.5 s. The filing called this unhandled. It is not. The cause is outside our code: the exception is raised from the call at `src/service/providers/dial_jobs.py:59`.

## Impact

internal. The given issue names no customer.

## Current vs expected

Current: the given sample logs `dial job loop failed` from `run_forever` line 59, and the sample ends in `ConnectionRefusedError`. `fail_stale` is at `src/service/db/dial_jobs.py:52`.
Expected: the loop retries, which the handler at lines 58-66 already does.

## Evidence

- Error: `ConnectionRefusedError` from `run_forever` at `src/service/providers/dial_jobs.py:59` (`stale = await jobs_db.fail_stale(STALE_MINUTES)`), via `fail_stale` at `src/service/db/dial_jobs.py:52`. The given log message is `dial job loop failed`.
- The given issue text is the source of this line. It is under 2000 characters.

## Likely cause

outside our code. The exception is raised from the `fail_stale` call. This sentence is the whole cause.
Confidence: confirmed
Evidence: `ConnectionRefusedError` at `src/service/providers/dial_jobs.py:59`
Path: `src/service/providers/dial_jobs.py:59`
Handling: retried. `try/except Exception` at lines 58-66 logs and sleeps 1.5 s.

## What else is affected

- Other call sites: the given trial found 1 caller of `fail_stale`, at `dial_jobs.py:59`.
- Other code paths that raise the same error: not part of this example.
- Code gaps: `mark_sent` at `dial_jobs.py:36` sits outside the `try`.

## Other ways this can happen & prevention

| Cause | Status | Prevention |
| --- | --- | --- |
| Unhandled crash in `run_forever` | ruled out | `try/except Exception` at `src/service/providers/dial_jobs.py:58-66` logs and sleeps 1.5 s. No new measure. |
| `mark_sent` at `dial_jobs.py:36` sits outside the `try`, after a successful send | possible (gap) | An idempotency guard so a successful send is not marked "outcome unknown" when `mark_sent` fails. Owner: code. |

## Next step

Move the code's attention to `mark_sent` at `dial_jobs.py:36`: it sits outside the `try` after a successful send, so a failed `mark_sent` leaves the job `sending` until `fail_stale` marks it "outcome unknown".

## Done when

The cause is recorded on this issue (outside our code; `run_forever` lines 58-66 already retry), and the failure does not come back outside a recorded restart or other known event. `mark_sent` no longer sits where a failed write leaves a successful send to be marked "outcome unknown".
```

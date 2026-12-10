# Worked example: voice-engine #5

A read-only trial of this skill on briq-voice-engine #5. Nothing was posted. Facts below are only from that issue and from the trial notes. The trial's outcome was a correction of #5 (same failure), not a new issue. Labels left in place: `bug`, `logs`, `severity:watch`, `briq_voice_engine`. Assignee `eddiegulay` was already set. `severity:watch` stays; a correction does not pick a new severity.

This example is the one that shows handling, a disagreed count, blast radius across main and replica, and prevention. The title correction for a different issue is `example.md`.

## What was filed

Title:

```text
[logs] briq_voice_engine: unhandled ConnectionRefusedError in dial_jobs.py
```

That title is rejected. The middle is an exception class and a file, and it says the error was unhandled.

The body says:

- Problem: "Unhandled ConnectionRefusedError in dial_jobs.py: 6 errors in `briq_voice_engine`".
- Likely cause: "cause unconfirmed - final exception is shown below but no known pattern explains it." Confidence: unconfirmed. Final exception quoted there: `ConnectionRefusedError: [Errno 111] Connect call failed ('54.234.152.154', 5432)`. Innermost app frame: `src/service/db/dial_jobs.py:52 in fail_stale`.
- Also erroring within ±2 min: `briq-message-engine`, `briq-message-engine-replica`, `briqpilot-ig-worker`.
- Expected: the operation should complete without raising, or retry and succeed.
- Next step: "Open the frame above and handle/fix that exception; see the traceback context. Start at `src/service/db/dial_jobs.py:52`."
- No impact.
- Container `briq_voice_engine` / briq-media. Repo `BRIQ-BLOCK/briq-voice-engine`. Count stated as 6, Wed 09 Dec 03:31:59 to 03:32:02 EAT. A rate of ~3.0/h is also printed. The correction below does not repeat that rate. It uses the Loki count of ERROR lines.

The same error sample already contains `asyncpg.exceptions.CannotConnectNowError: the database system is shutting down` (twice), then `ConnectionRefusedError: [Errno 111] Connect call failed ('54.234.152.154', 5432)`. The frames that are present name `src/service/providers/dial_jobs.py` line 59 in `run_forever` (`stale = await jobs_db.fail_stale(STALE_MINUTES)`) and `src/service/db/dial_jobs.py` line 52 in `fail_stale` (`status = await pool().execute(`). A WARNING in the same sample says `Failed to restore the pool connection floor; retrying`. The log message on the ERROR lines is `dial job loop failed`.

## What the survey found

Handling: **retried**. `run_forever` lines 58-66 are `try/except Exception`. The handler logs `dial job loop failed` and sleeps 1.5 s, then the loop continues. The filed "unhandled" `ConnectionRefusedError` was caught. It was not swallowed (it is logged at ERROR) and not fatal.

Count: the issue says 6. A Loki query on `{container="briq_voice_engine"}` found 3 `dial job loop failed` ERROR lines, at 03:31:59, 03:32:01, and 03:32:02 EAT, and 3 `Failed to restore the pool connection floor; retrying` WARNING lines. The issue keeps 3.

Other services in the same minute, from the trial's Loki pass (03:31 to 03:32 EAT):

- `briq-message-engine-replica`: 14 matching lines, 03:31:34 to 03:32:00, `Connect call failed ('54.234.152.154', 5432)`. Its `cron:dlr_poll:onfon` run at 03:32:00 returned `success: False`.
- `briq-message-engine` (main): no matching lines. Main can be empty while the replica has the lines. They are one service, so the replica's 14 lines count.
- `briqpilot-main`: 5 lines, 03:31:34 to 03:32:02, Redis `Connection closed by server`, then `ConnectionRefusedError`.
- `briqpilot-ig-worker`: 2 lines at 03:31:34, Redis `54.234.152.154:6379` connection reset.
- Not briq-pilot #829, which is a 07 Dec statement timeout.

`fail_stale` has 1 caller (`dial_jobs.py:59`). `pool()` is used 46 times in `src/` and they share one pool (`connection.py`, max 5 connections, 10 s command timeout).

No customer is named. No dial-job loss is in the logs: no `dial jobs: ... stale job(s) marked failed` warning and no `dial job ... crashed` error between 03:00 and 06:00 EAT on 09 Dec, or in the 7 days before. No `dial job loop failed` line before or after this window in the 7 days to 10 Dec 15:00 EAT. Rows in `voice_dial_jobs` were not checked (the monitor has no database access; Sirius can check).

Code gap, not seen in this incident: `mark_sent` at `dial_jobs.py:36` in `_dial` sits outside the try, after a successful provider send. If the database is down at that moment the job stays `sending`, and `fail_stale` marks it failed with "outcome unknown" 5 minutes later even though the call was placed. Jobs still `queued` are untouched, because `claim` fails before it changes any row.

Survey surprise: `dial_jobs.py:58-66`. The issue calls the exception unhandled; the handler retries every 1.5 s.

The reason the database shut down is not in the logs or the code. Confidence is confirmed for "the database was shutting down" and unknown for why.

## What the skill writes instead

Title:

```text
[logs] briq-voice-engine: dial job loop retried while the database was shutting down (CannotConnectNowError)
```

Body:

```markdown
## Summary

The voice engine's dial job loop could not reach Postgres for about 3 seconds on Wed 09 Dec because the database server was shutting down. The loop caught the error, logged it, and retried; it was not an unhandled crash. The same database host also dropped Redis connections for other Briq services at 03:31 EAT, so this is one infrastructure incident, not a bug in dial_jobs.py. Error type: asyncpg CannotConnectNowError, then ConnectionRefusedError.

## Impact

internal. No customer is named in the sample, and the logs show no dial-job loss: no "dial jobs: ... stale job(s) marked failed" warning and no "dial job ... crashed" error between 03:00 and 06:00 EAT on 09 Dec, or in the 7 days before. Rows in `voice_dial_jobs` were not checked (no database access from the monitor; Sirius can check).

## Current vs expected

Current: `ERROR:src.service.providers.dial_jobs:dial job loop failed`, with `asyncpg.exceptions.CannotConnectNowError: the database system is shutting down`, then `ConnectionRefusedError: [Errno 111] Connect call failed ('54.234.152.154', 5432)`. The loop retried every 1.5 s and stopped logging errors after 03:32:02 EAT.
Expected: the database stays up, or a planned restart is announced so the 3 seconds of errors are known and not alarming.

## Evidence

- Error: `asyncpg.exceptions.CannotConnectNowError: the database system is shutting down`, followed by `ConnectionRefusedError: [Errno 111] Connect call failed ('54.234.152.154', 5432)` (raised at `src/service/providers/dial_jobs.py:59` in `run_forever`, from `src/service/db/dial_jobs.py:52` in `fail_stale`)
- Count: 3 `dial job loop failed` ERROR lines (03:31:59, 03:32:01, 03:32:02 EAT) and 3 `Failed to restore the pool connection floor; retrying` WARNING lines, from a Loki query on `{container="briq_voice_engine"}`. The original issue said 6 errors. The Loki query found 3 ERROR lines, so the count kept is 3.
- Window: 03:31:59 to 03:32:02 EAT, Wed 09 Dec. Log clocks are UTC (+3h).
- Container: `briq_voice_engine` / briq-media
- First seen / last seen: 03:31:59 / 03:32:02 EAT. No `dial job loop failed` line before or after this window in the 7 days to 10 Dec 15:00 EAT.

## Likely cause

infrastructure. The Postgres server at 54.234.152.154:5432 was shutting down or restarting, and the same host's Redis (port 6379) dropped connections 25 seconds earlier.
Confidence: confirmed for "the database was shutting down". The reason for the shutdown is unknown.
Evidence: `asyncpg.exceptions.CannotConnectNowError: the database system is shutting down`
Path: `src/service/providers/dial_jobs.py:59` (`stale = await jobs_db.fail_stale(STALE_MINUTES)`)
Handling: retried. `try/except Exception` at `dial_jobs.py` lines 58-66 logs and sleeps 1.5 s.

## What else is affected

- Other call sites: `fail_stale` has 1 caller (`dial_jobs.py:59`). `pool()` is used 46 times in `src/` and all share the same pool (`connection.py`, max 5 connections, 10 s command timeout).
- Other services in the same window (Loki, 03:31 to 03:32 EAT): `briq-message-engine-replica` (14 matching lines, 03:31:34 to 03:32:00, `Connect call failed ('54.234.152.154', 5432)`; its `cron:dlr_poll:onfon` run at 03:32:00 returned `success: False`), `briqpilot-main` (5 lines, 03:31:34 to 03:32:02, Redis `Connection closed by server`, then `ConnectionRefusedError`), `briqpilot-ig-worker` (2 lines at 03:31:34, Redis `54.234.152.154:6379` connection reset). `briq-message-engine` (main) had no matching lines. Main empty and replica non-empty are still one service. Not the same as briq-pilot #829, which is a 07 Dec statement timeout.
- Bad data: none shown.

## Other ways this can happen & prevention

The symptom is a dial-loop connection failure against 54.234.152.154. The shutdown reason is not in the sample, so the causes a shutdown can have stay possible, and the check is the one already named: ask whoever runs that host.

| Cause | Status | Prevention |
| --- | --- | --- |
| Postgres shutting down (`CannotConnectNowError: the database system is shutting down`) | seen | Announce a planned restart so a few seconds of errors are expected. Owner: infra. |
| `ConnectionRefusedError` to 54.234.152.154:5432 after that shutdown | seen | Same incident, next line in the sample. Covered by the restart announcement. Owner: infra. |
| Redis on the same host (port 6379) dropped in the same minute | seen | `briqpilot-main` and `briqpilot-ig-worker` at 03:31:34 EAT, 25 seconds before the dial-loop errors. Record the host-level reason with the Postgres reason. Owner: infra. |
| Planned restart, OOM kill, full disk, `max_connections` exhausted, network or firewall, credential rotation | possible | The sample does not say which. Check: ask whoever runs 54.234.152.154 and write the answer on this issue. Owner: infra. One runbook for this host that records which of these it was, and an announcement before the next planned restart. |
| Pool misconfiguration (max 5 connections, 10 s command timeout, 46 `pool()` callers) | ruled out | The server said it was shutting down, and Redis on the same host failed too. A voice-engine pool setting does not close Redis. No new measure. |
| Unhandled crash in `run_forever` | ruled out | `try/except Exception` at `dial_jobs.py` lines 58-66 logs and sleeps 1.5 s. Three ERROR lines, then no further `dial job loop failed` through 10 Dec 15:00 EAT. No new measure. |
| `mark_sent` at `dial_jobs.py:36` sits outside the try, after a successful provider send | possible (gap; not seen this incident) | No "stale job(s) marked failed" and no "dial job ... crashed" from 03:00 to 06:00 EAT on 09 Dec, or in the 7 days before. Jobs still `queued` stay untouched because `claim` fails before it changes a row. If the database drops before `mark_sent`, the job stays `sending` and `fail_stale` marks it "outcome unknown" 5 minutes later even though the call was placed. Prevention: an idempotency guard so a placed call is not marked "outcome unknown". Owner: code. |

## Next step

Ask whoever runs the database host at 54.234.152.154 why Postgres shut down at about 03:31 EAT on 09 Dec (the same minute Redis dropped connections on that host) and record the answer in this issue. No change to `dial_jobs.py` is required to explain this incident.

## Done when

The cause is recorded on this issue (Postgres at 54.234.152.154 was shutting down at 03:31 EAT on 09 Dec, and the reason is written here), and Loki shows no `dial job loop failed` from `briq_voice_engine` outside a recorded restart or other known event. Planned restarts of that host are announced beforehand (infra). A call that was already placed is not marked "outcome unknown" when the database drops before `mark_sent` (code).
```

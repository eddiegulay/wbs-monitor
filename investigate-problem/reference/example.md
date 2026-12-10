# Worked example

briq-pilot #831, using only what that issue contains. Handling, a count that disagrees with the monitor, blast radius across main and replica, a kept `severity:*` label, and the prevention table are in `example-voice-engine-5.md`.

The routine update comment on it (Thu 10 Dec 00:24 EAT, 23 more occurrences, the same "cause unconfirmed" line pasted over the same `httpx.ReadTimeout`) is a recurrence comment. This skill does not run for that comment. The correction below is how the original filing should have been written.

## What was filed

Title:

```text
[logs] briqpilot-main: unhandled exception (cause unconfirmed) in beem_balance.py
```

That title is rejected. It contains `unhandled exception` and `cause unconfirmed`, and it names the container role (`briqpilot-main`) and the file instead of the problem. The repo line on the issue is `BRIQ-BLOCK/briq-pilot`.

The body says:

- Problem: "Unhandled exception (cause unconfirmed) in beem_balance.py: 8 errors in `briqpilot-main`".
- Likely cause: "cause unconfirmed - the final exception line was not found in the logs." Confidence: unconfirmed.
- Next step: "unclear - inspect the sample and context lines Start at `app/services/beem_balance.py:29`."
- No impact.

The same issue already has the exception. The error sample is `Beem balance watch fetch failed`, the frame `app/services/ops_alerts.py` line 866 in `_build_snapshot` calls `fetch_balance()`, and `app/services/beem_balance.py` line 29 in `fetch_beem_credit_balance` runs `response = await client.get(BEEM_BALANCE_URL, headers=headers)`. The direct cause named in the sample is `httpcore.ReadTimeout`. The traceback ends at `httpx.ReadTimeout`.

Also in the issue: 8 errors, container `briqpilot-main` on host briq-large, Wed 09 Dec, first seen 19:00:40 EAT, last seen 20:00:40 EAT, first time in the 1 day lookback, "no correlated errors in other containers found". The sample names no customer and no failed send. Details also state a rate of ~4.0/h. This write-up keeps the count of 8 and the EAT window, the figures attached to first and last seen.

The survey surprise is the sample itself: the cause calls the final exception line missing, and the last line of the error sample is `httpx.ReadTimeout` at `app/services/beem_balance.py:29`. On a live finding the skill still opens that file in `BRIQ-BLOCK/briq-pilot`. The file is not in the issue, so this example does not quote it, and it does not invent a timeout value the issue never states.

## What the skill writes instead

Title:

```text
[logs] briq-pilot: Beem balance watch fetch timed out (httpx.ReadTimeout)
```

Body:

```markdown
## Summary

The Beem balance watch in briq-pilot failed because the GET in `fetch_beem_credit_balance` raised `httpx.ReadTimeout`. The sample shows 8 errors.

## Impact

internal. The log message is `Beem balance watch fetch failed` from `ops_alerts`. The sample names no customer and no failed send.

Count: 8 errors, from the issue's own count for `briqpilot-main` (first 19:00:40 EAT, last 20:00:40 EAT, Wed 09 Dec).

## Current vs expected

Current: `ops_alerts` logs `Beem balance watch fetch failed`. The traceback goes through `_build_snapshot` (`app/services/ops_alerts.py:866`) into `fetch_beem_credit_balance` (`app/services/beem_balance.py:29`), on `client.get(BEEM_BALANCE_URL)`, and ends in `httpx.ReadTimeout`. The sample names `httpcore.ReadTimeout` as the direct cause.
Expected: the balance fetch completes without raising, or it retries and succeeds.

## Evidence

- Error (the sample as filed; framework frames were already omitted there; under 2000 characters): `Beem balance watch fetch failed`, then `httpcore.ReadTimeout` as the direct cause, then `File "/app/app/services/ops_alerts.py", line 866, in _build_snapshot` calling `fetch_balance()`, then `File "/app/app/services/beem_balance.py", line 29, in fetch_beem_credit_balance` on `response = await client.get(BEEM_BALANCE_URL, headers=headers)`, ending in `httpx.ReadTimeout`.
- Count: 8 (the count stated for this container and window)
- Window: Wed 09 Dec 19:00:40 to 20:00:40 EAT. Clocks inside the log lines are UTC (+3h).
- Container: `briqpilot-main` / briq-large
- First seen / last seen: 19:00:40 / 20:00:40 EAT

## Likely cause

dependency. The HTTP client timed out reading the Beem balance URL.
Confidence: confirmed
Evidence: `httpx.ReadTimeout` (direct cause `httpcore.ReadTimeout`)
Path: `app/services/beem_balance.py:29`

## What else is affected

- Other call sites: the sample shows one caller, `_build_snapshot` at `app/services/ops_alerts.py:866`. No other caller is listed.
- Other services in the same window: none named ("no correlated errors in other containers found").
- Bad data: none shown.

## Next step

Open `app/services/beem_balance.py:29` and check the `client.get(BEEM_BALANCE_URL)` that raised `httpx.ReadTimeout` (direct cause `httpcore.ReadTimeout`) on the 8 Beem balance watch fetches between 19:00:40 and 20:00:40 EAT.

## Done when

A Beem balance watch fetch on this path completes without `httpx.ReadTimeout`, or it retries and succeeds.
```

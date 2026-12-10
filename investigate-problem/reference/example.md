# Worked example: frames only

Issue 831. The given evidence already contains the traceback. This example uses those frames and nothing else. It does not invent a `try` / `except` the issue text never shows. Handling and a code gap are in `example-voice-engine-5.md`.

## What was filed

The title said "unhandled exception (cause unconfirmed)" and named `beem_balance.py`. That title is rejected. It contains `unhandled exception` and `cause unconfirmed`.

The body said the final exception line was not found, with confidence unconfirmed, and the next step was "unclear - inspect the sample". There was no impact.

The same given sample already has the exception. `Beem balance watch fetch failed`. `_build_snapshot` at `app/services/ops_alerts.py:866` calls `fetch_balance()`. `fetch_beem_credit_balance` at `app/services/beem_balance.py:29` runs `response = await client.get(BEEM_BALANCE_URL, headers=headers)`. The direct cause named in the sample is `httpcore.ReadTimeout`. The traceback ends at `httpx.ReadTimeout`.

## What the skill keeps

Cause: **outside our code.** The given line is `httpx.ReadTimeout` on that `client.get`. One line is the whole cause. This example does not go on to explain the remote side.

Handling: not in the given evidence. The sample shows the call and the caller. It does not show a `try` / `except`. This example does not invent one. A real run opens `app/services/beem_balance.py:29` and states `retried`, `swallowed`, or `fatal` before it writes the issue.

Callers in the given sample: one, `_build_snapshot` at `app/services/ops_alerts.py:866`.

Stop there.

# Changing what is already running

Read this at Gate C and Gate D whenever the plan touches the database, existing data, config or env vars, background jobs, queues, or dependencies. It applies to every tier, including a single work package.

The failure this prevents: a plan that reaches for a new migration or a new env var because that is the quickest thing to write, without looking at what is there or what the change does to the system that is serving users now.

## 1. Reuse before add

Search first. For each thing the plan wants to add, write one line on the epic under Survey:

```text
Adds column messages.send_at: searched models/message.py and migrations for schedule, send_at,
deliver_at; only created_at and sent_at exist (models/message.py:31); neither can hold a future time.
Adds no env var: poll interval reuses WORKER_TICK_SECONDS (config/settings.py:88).
```

| Wanting to add | Look for first |
| --- | --- |
| A column or table | A column that already holds it, a JSON or metadata field in use, a table for the same concept |
| A migration | Whether the change needs a schema change at all |
| An env var or config key | An existing setting, a constant, a per-tenant setting table, a feature-flag system |
| A job, queue or cron | A scheduler or worker that already runs and can take one more task |
| A dependency | The standard library, a package already installed, an in-repo helper |

An addition with no line is not planned.

## 2. Record the current state

For each shared thing the plan changes, the survey records, with `file:line`:

- **Schema:** the table's current columns and constraints, the migration head, every reader and writer (grep the model and the table name, count them), and whether more than one service or repo uses it.
- **Config and env:** where it is loaded and validated, what happens at boot when a value is missing, and every place a value is set: `.env.example`, deploy manifests, CI, compose files, docs.
- **Jobs and integrations:** what runs today, how often, against which provider or queue, and what a second run or a retry would do.

## 3. What the repo cannot tell you

The code shows shape, not load. It does not show how many rows production has, what the deployed env values are, how long a migration will lock a table, or who is mid-flow at deploy time.

Do not assume any of these. If one changes the plan, it is a Gate D question ("how many rows does `messages` have in production?") or a human step. Write the unknown on the epic.

## 4. Additive by default

The running system keeps working at every merge and every deploy step.

| Safe by default | Needs an explicit Gate D answer and a rollback |
| --- | --- |
| New nullable column, or one with a default | Dropping or renaming a column or table |
| New table | Changing a column type or tightening a constraint |
| New index (created without a long lock where the database supports it) | `NOT NULL` with no default on an existing table |
| New optional env var whose default keeps today's behaviour | A required env var (boot fails without it) |
| New code path behind the existing one | Rewriting or deleting existing rows |
| New job that is idempotent | Changing what an existing job or webhook does for current data |

Two tests for every change to shared state:

- **Old code on new schema:** if the migration runs and the code deploy is delayed or rolled back, does the current version still work?
- **New code without the new setting:** if the code deploys and nobody set the env var, does it boot and behave as it does today?

If either answer is no, redesign it as additive. When the Ask truly needs the destructive form, split it: add the new shape, move readers and writers, and only then remove the old shape, as a separate leaf after the user said yes. Removing the old shape is often out of scope; say so instead of planning it.

## 5. On the leaf

A leaf whose Touches includes a migration, existing data, config, env, job or dependency carries one more section:

```markdown
### Operational impact
- Change: adds nullable column `messages.send_at` and an index on it. No existing column changes.
- Existing data: untouched. Existing rows have `send_at = NULL` and send immediately, as today.
- Running system: old code ignores the column. No new env var. Reuses the existing worker tick.
- Rollback: revert the PR; the migration's down step drops the column and index.
- Not known from the repo: production row count of `messages` (index build time). Human step
  confirms before deploy.
```

Leaves that touch none of these do not get the section.

## 6. Human steps

Running a migration or backfill on production, setting a real env value, rotating a secret: listed on the epic as `Human step: <what>, after <leaf id>`. The leaf builds and proves the code path on a throwaway database. It never runs against production.

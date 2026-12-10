# wbs-monitor

Agent skills for turning an ask into a **work breakdown** (`plan-work`) and delivering planned work **fast and exactly to scope** (`do-work`).

`investigate-problem` is the read-only diagnosis step for a **new** GitHub issue opened from a Grafana or Loki error. It does not plan, and it does not write code. A routine comment on an existing log issue does not use it.

They are meant for Claude Code / Cursor (and similar agents that load `SKILL.md` folders). Use them as a paired loop: plan first, then build. For a log line that should become an issue, investigate first.

**License:** [MIT](./LICENSE)

## Skills

| Skill | Role |
| --- | --- |
| [`investigate-problem/`](./investigate-problem/) | Decide whether a Grafana/Loki error is a real issue, dedupe it, name the cause from the log and the code, list how the same symptom is prevented, and write the issue. Read-only. Runs only when opening a new log issue. |
| [`plan-work/`](./plan-work/) | Turn an ask into the smallest plan that delivers exactly what was asked, through five gates (A: triage, B: scope, C: survey, D: decide, E: decompose), then ship it as an epic with native sub-issues. Ceremony scales with size: work package, small epic or large epic. Writes no code. |
| [`do-work/`](./do-work/) | Build what the plan says, nothing more, and show it working. Takes a local plan file, a GitHub leaf issue, or an epic. |

## How investigate-problem files a log issue

- **New issues only.** A routine comment on an issue that already tracks the failure ("N more occurrences") does not run this skill.
- **Noise stops.** A `WARN`, or a known line such as a user-initiated abort or a packet that is too old, ends as `no issue`.
- **One issue per cause.** Main, replica, and workers are one service. Webhooks dedupe on app id plus host, Karibu on error code, everything else on the cause. A correction leaves the issue's existing `severity:*` label in place.
- **The cause is the line in the log.** `unconfirmed` is only for a sample with no exception line. Say whether the error is retried, swallowed, or fatal. If your count disagrees with the monitor's, the issue uses yours and says so. The write-up names impact, quotes the error (2000 characters at most), lists other ways the same symptom can happen with one prevention each, and gives one next step. `Done when` includes those preventions. Counts and names come from the log.
- **Then it stops.** The issue is assigned to `eddiegulay`. No plan, no pull request, no code.

## How plan-work keeps plans small and buildable

- **Scope lock.** The ask is written down verbatim. Every leaf traces to it, or to another leaf that cannot ship without it. Anything else found in the survey goes on a **Noticed, not planned** list, never into the tree.
- **Survey before planning.** The codebase is opened, not remembered. Callers and existing data that break when the change lands are planned work; adjacent bugs and cleanups are not.
- **Decisions before issues.** Every choice that changes the code is asked and answered at plan time, so no leaf reaches `do-work` with an open question.
- **Nothing risky to what is running.** Before adding a migration, env var, job or dependency, the plan checks what already exists and reuses it. New changes to shared state are additive; anything destructive needs your explicit answer and a rollback.
- **Every leaf is usable on its own.** Work is sliced by capability, not by layer: after a leaf merges alone, someone can do or see something new. A piece that only exists for another leaf is folded into the first leaf that uses it.
- **A leaf is one PR.** Each one names the files it touches, a size (S or M), acceptance criteria, and one **Pass when** check that can fail. Leaves that share files are merged into one; leaves with separate files can run in parallel.
- **Light by default.** Customer journey, user stories and FR/NFR are written only for large epics.
- **Audit on substance.** The post-create audit checks that each leaf can be built and checked, then the structure (native sub-issues, `[id]` titles, dependencies).

## How do-work stays fast

- **Scope lock.** The plan's ask and to-do items (or the issue's acceptance criteria) are the whole scope. Anything else found mid-flight goes on a **Noticed, not done** list.
- **Say the cost first.** Two lines up front: the phases, how each is verified, and the estimate.
- **One loop per phase.** Re-check the code, write it in the main session, verify with the phase's check, mark the to-do, report one line, move on.
- **Read in parallel, write in one place.** Subagents read in parallel or build truly independent areas. Work that shares files is written by one context.
- **Verification follows the user.** Default is one check per observable phase in the running system. Targeted tests only when the system cannot show it, never the full suite.
- **One review pass at most,** only for money, permissions, shared contracts or destructive data. Reviews can never add scope.
- **Checks are re-run, not trusted.** In campaign mode the supervisor re-runs each leaf's Pass when check on the PR head before merging, and runs the wave's checks together on the epic branch before starting the next wave.
- **Stop conditions** for plan/code contradictions, destructive or outward-facing steps, repeated failures, and blown estimates.

## Inputs to do-work

| Input | Source of truth | Extra reference |
| --- | --- | --- |
| Local plan file (from `plan-work`, when the repo has no GitHub remote) | the plan's to-do table | none |
| GitHub leaf issue | issue and board | `reference/github.md` |
| Epic or programme | GitHub sub-issues | `reference/campaign.md`, `reference/agents.md`, `reference/cross-repo.md` |

## Branching model (GitHub inputs)

```text
develop
  └── feature/<epic-n>-<slug>          epic integration branch
        ├── wbs/<wbs-id>-<slug>        leaf PR merges here
        └── wbs/<wbs-id>-<slug>
```

Leaf work does not land on `develop`. When the epic is ready, one PR lands `feature/<epic-n>-…` into `develop`. Standalone work packages PR straight to `develop`. Details in `do-work/reference/branching.md`.

## Install (manual)

**Claude Code** (personal skills, all projects):

```bash
git clone https://github.com/eddiegulay/wbs-monitor.git /tmp/wbs-monitor
mkdir -p ~/.claude/skills
rsync -a --delete /tmp/wbs-monitor/investigate-problem/ ~/.claude/skills/investigate-problem/
rsync -a --delete /tmp/wbs-monitor/plan-work/ ~/.claude/skills/plan-work/
rsync -a --delete /tmp/wbs-monitor/do-work/ ~/.claude/skills/do-work/
```

**Cursor / other agents:** same with `~/.cursor/skills/` or `~/.agents/skills/`.

Start a new agent session after installing so the skills are discovered.

## How to use

1. **Investigate (log errors only):** ask the agent to use `investigate-problem` when a Grafana/Loki error should become a new issue. It files or corrects that issue and stops. A routine comment on an existing log issue does not use it.
2. **Plan:** ask the agent to use `plan-work` on a task, issue number, or URL. Approve the plan before it opens issues. It runs a post-create audit and fixes anything that fails.
3. **Execute:** ask the agent to use `do-work` with a plan path, issue number, or epic number (omit to continue the current plan).
4. **Review:** for a single issue, a human reviews and merges the leaf PR. For an epic, `do-work` merges leaf PRs into the epic branch after its merge gate passes, and a human reviews the one epic PR into `develop`.

Example prompts:

- `Use investigate-problem on this Loki error before opening an issue`
- `Use plan-work on https://github.com/ORG/REPO/issues/123`
- `Use do-work on #196`
- `Use do-work on docs/plans/billing-retries.md`
- `Use do-work` (continue the current plan)

## Optional: wbs-audit

`scripts/wbs-audit` is a standalone checker for plans, ready issues and PRs. The skills do not require it.

```bash
./scripts/wbs-audit audit-plan <epic-issue-number> [--repo OWNER/REPO]
./scripts/wbs-audit audit-ready <issue-number> [--repo OWNER/REPO]
./scripts/wbs-audit audit-pr <pr-number> [--repo OWNER/REPO]
```

## Copy this prompt (AI install)

```text
Install the wbs-monitor agent skills from https://github.com/eddiegulay/wbs-monitor

1. Clone the repo to a temp directory.
2. Install all three skills (rsync --delete investigate-problem/, plan-work/, and do-work/ into ~/.claude/skills/ and/or ~/.cursor/skills/ or ~/.agents/skills/).
3. Preserve the full skill trees (SKILL.md and reference/). Do not flatten.
4. Confirm with ls and the first lines of each SKILL.md.
```

## Repo layout

```text
wbs-monitor/
  LICENSE
  README.md
  scripts/wbs-audit     # optional
  investigate-problem/
    SKILL.md
    reference/
  plan-work/
    SKILL.md
    reference/
  do-work/
    SKILL.md
    reference/
```

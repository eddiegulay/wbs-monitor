# wbs-monitor

Agent skills for turning an ask into a **work breakdown** (`plan-work`) and turning a ready issue into a **reviewed PR** (`do-work`).

They are meant for Claude Code / Cursor (and similar agents that load `SKILL.md` folders). Use them as a paired loop: plan first, then execute under gitflow with board status updates.

**License:** [MIT](./LICENSE)

## Skills

| Skill | Role |
| --- | --- |
| [`plan-work/`](./plan-work/) | Survey the codebase, scope an outcome, build a deliverable WBS, open an epic + native sub-issues with WBS ids, `Depends on`, and `Blocked by` |
| [`do-work/`](./do-work/) | Load the parent epic, claim a ready leaf, move board status (`Ready` -> `In progress` -> `In review` -> `Done`), implement, verify acceptance criteria, open a PR to `develop` |

Each skill has a `SKILL.md` plus a `reference/` directory. Read those before changing the workflow.

## Install (manual)

**Cursor** (personal skills, all projects):

```bash
git clone git@github.com:eddiegulay/wbs-monitor.git /tmp/wbs-monitor
mkdir -p ~/.cursor/skills
rsync -a /tmp/wbs-monitor/plan-work/ ~/.cursor/skills/plan-work/
rsync -a /tmp/wbs-monitor/do-work/ ~/.cursor/skills/do-work/
```

**Claude Code** (personal skills):

```bash
git clone git@github.com:eddiegulay/wbs-monitor.git /tmp/wbs-monitor
mkdir -p ~/.claude/skills
rsync -a /tmp/wbs-monitor/plan-work/ ~/.claude/skills/plan-work/
rsync -a /tmp/wbs-monitor/do-work/ ~/.claude/skills/do-work/
```

HTTPS clone if you prefer:

```bash
git clone https://github.com/eddiegulay/wbs-monitor.git /tmp/wbs-monitor
```

Start a new agent session after installing so the skills are discovered.

## How to use

1. **Plan:** ask the agent to use `plan-work` on a task, issue number, or URL. Approve the plan before it opens issues.
2. **Execute:** ask the agent to use `do-work` (with an issue number, or omit to pick the next ready leaf).
3. **Review:** humans review and merge PRs. The agent does not merge or close its own issues.

Example prompts:

- `Use plan-work on https://github.com/ORG/REPO/issues/123`
- `Use do-work on #196`
- `Use do-work` (pick next ready issue)

## Copy this prompt (AI install)

Paste into Cursor or Claude Code when you want the skills fetched and installed for you:

```text
Install the wbs-monitor agent skills from https://github.com/eddiegulay/wbs-monitor

1. Clone the repo to a temp directory (git@github.com:eddiegulay/wbs-monitor.git or https://github.com/eddiegulay/wbs-monitor.git).
2. Install both skills for me:
   - Cursor personal: rsync plan-work/ and do-work/ into ~/.cursor/skills/
   - Claude Code personal: rsync the same into ~/.claude/skills/
   Install to both locations if both directories exist; otherwise install to whichever is present.
3. Preserve the full skill trees (SKILL.md and reference/). Do not flatten or rename.
4. Confirm the install with `ls` of the target skill directories and the first lines of each SKILL.md.
5. Summarize how to invoke plan-work and do-work in one short paragraph.

Do not modify the skill contents unless I ask. MIT license applies (see LICENSE in the repo).
```

## Repo layout

```text
wbs-monitor/
  LICENSE
  README.md
  plan-work/
    SKILL.md
    reference/
  do-work/
    SKILL.md
    reference/
```

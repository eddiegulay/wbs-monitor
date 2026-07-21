# wbs-monitor

Agent skills for turning an ask into a **work breakdown** (`plan-work`) and turning a ready issue into a **reviewed PR** (`do-work`).

They are meant for Claude Code / Cursor (and similar agents that load `SKILL.md` folders). Use them as a paired loop: plan first, then execute under gitflow with epic-isolated branches and board status updates.

**License:** [MIT](./LICENSE)

## Skills

| Skill | Role |
| --- | --- |
| [`plan-work/`](./plan-work/) | Capture customer journey, user stories, FR/NFR; survey the codebase; build a journey-sequenced deliverable WBS; open an epic + native sub-issues with WBS ids, `Depends on`, `Blocked by`, Integration branch, and native GitHub meta (Type, Priority, Relationships). Leaves Start/End dates empty. |
| [`do-work/`](./do-work/) | Load the parent epic, claim a ready leaf, set Start/End dates on claim (first WBS claim sets epic Start; last sets epic End), move board status (`Ready` -> `In progress` -> `In review` -> `Done`), cut `wbs/<id>-…` from the epic `feature/…` branch, implement, verify acceptance criteria, open a PR **into the epic branch** (not `develop`). Standalone issues still PR to `develop`. |

Each skill has a `SKILL.md` plus a `reference/` directory. Read those before changing the workflow.

## Branching model

```text
develop
  └── feature/<epic-n>-<slug>          epic integration branch
        ├── wbs/<wbs-id>-<slug>        leaf PR merges here
        └── wbs/<wbs-id>-<slug>
```

Leaf work does not land on `develop`. When the epic is ready, one PR lands `feature/<epic-n>-…` into `develop`.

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

Install to **both** locations when you use both products. Alternatively, keep one real copy and symlink the other (for example `~/.cursor/skills/plan-work` -> `~/.claude/skills/plan-work`).

HTTPS clone if you prefer:

```bash
git clone https://github.com/eddiegulay/wbs-monitor.git /tmp/wbs-monitor
```

Start a new agent session after installing so the skills are discovered.

## How to use

1. **Plan:** ask the agent to use `plan-work` on a task, issue number, or URL. Approve the plan before it opens issues.
2. **Execute:** ask the agent to use `do-work` (with an issue number, or omit to pick the next ready leaf).
3. **Review:** humans review and merge leaf PRs into the epic branch, then the epic PR into `develop`. The agent does not merge or close its own issues.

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
    reference/          # requirements.md, issue-meta.md, shipping.md, wbs.md, …
  do-work/
    SKILL.md
    reference/          # dates.md, branching.md, pick.md, pr.md, …
```

# wbs-monitor

Agent skills for turning an ask into a **work breakdown** (`plan-work`) and turning a ready issue into a **reviewed PR** (`do-work`).

They are meant for Claude Code / Cursor (and similar agents that load `SKILL.md` folders). Use them as a paired loop: plan first, then execute under gitflow with epic-isolated branches and board status updates.

**License:** [MIT](./LICENSE)

## Agent reliability (read this)

Agents skip long handbooks. These skills are built so skips fail loudly:

1. **Thin `SKILL.md` routers** — forced gate/step path only; deep rules stay in `reference/`.
2. **Checklists** — `reference/checklists/*.md`. Fill and paste before the next gate/step. Unfilled = stop.
3. **Fail-closed audits** — run before shipping issues or opening PRs:

```bash
./scripts/wbs-audit audit-plan <epic-issue-number> [--repo OWNER/REPO]
./scripts/wbs-audit audit-ready <issue-number> [--repo OWNER/REPO]
./scripts/wbs-audit audit-pr <pr-number> [--repo OWNER/REPO]
```

Non-zero exit means fix before continuing.

## Skills

| Skill | Role |
| --- | --- |
| [`plan-work/`](./plan-work/) | Capture journey, stories, FR/NFR; survey; WBS; open epic + native sub-issues. No code. |
| [`do-work/`](./do-work/) | Claim ready leaf; dates + board status; branch under epic isolation; PR into epic `feature/…` (not `develop`). Never self-merge / self-close. |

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
git clone https://github.com/eddiegulay/wbs-monitor.git /tmp/wbs-monitor
mkdir -p ~/.cursor/skills
rsync -a /tmp/wbs-monitor/plan-work/ ~/.cursor/skills/plan-work/
rsync -a /tmp/wbs-monitor/do-work/ ~/.cursor/skills/do-work/
```

**Claude Code** (personal skills): same with `~/.claude/skills/`.

Install to both locations when you use both products. Start a new agent session after installing so the skills are discovered.

Also copy `scripts/wbs-audit` onto your PATH (or call it from the clone) so audits run.

## How to use

1. **Plan:** ask the agent to use `plan-work` on a task, issue number, or URL. Approve the plan before it opens issues. Agent must paste gate checklists and run `audit-plan`.
2. **Execute:** ask the agent to use `do-work` (issue number, or omit to pick next ready leaf). Agent must paste step checklists and run `audit-ready` / `audit-pr`.
3. **Review:** humans review and merge leaf PRs into the epic branch, then the epic PR into `develop`.

Example prompts:

- `Use plan-work on https://github.com/ORG/REPO/issues/123`
- `Use do-work on #196`
- `Use do-work` (pick next ready issue)

## Copy this prompt (AI install)

```text
Install the wbs-monitor agent skills from https://github.com/eddiegulay/wbs-monitor

1. Clone the repo to a temp directory.
2. Install both skills (rsync plan-work/ and do-work/ into ~/.cursor/skills/ and/or ~/.claude/skills/).
3. Preserve the full skill trees (SKILL.md, reference/, checklists). Do not flatten.
4. Ensure scripts/wbs-audit is executable and reachable.
5. Confirm with ls and the first lines of each SKILL.md.
```

## Repo layout

```text
wbs-monitor/
  LICENSE
  README.md
  scripts/wbs-audit
  plan-work/
    SKILL.md
    reference/          # plus checklists/
  do-work/
    SKILL.md
    reference/          # plus checklists/
```

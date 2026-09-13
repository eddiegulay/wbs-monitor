---
name: do-work
description: "Pick up the next ready issue and work it under gitflow with epic isolation: load the parent epic, claim it, set Start and End date metadata only when work starts, move board status through Ready to In progress to In review, re-verify the plan, implement on a leaf branch, and open a PR into the epic branch. Standalone issues PR into develop; only the finished epic lands on develop. Use when asked to work on, pick up, start, or implement an issue, or work through a backlog. Never closes its own issue or merges its own PR."
argument-hint: "[issue number] (omit to pick the next ready issue)"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Agent
  - AskUserQuestion
  - Skill
  - TaskCreate
  - TaskUpdate
---

# Do work (router)

Consume a ready issue into a reviewable PR. Planning is `/plan-work`.

**STOP rules (non-negotiable):**
- **STOP** on a dirty working tree; ask; never stash.
- **STOP** if the issue is not Ready/Unblocked/Eligible; do not claim.
- **STOP** if epic context is missing or contradicts the leaf; ask.
- **STOP** if an epic leaf PR would target `develop`/`main` (base must be epic `feature/…`).
- **STOP** if any acceptance criterion cannot be met; abort hygiene (unassign, Ready/Backlog, comment).
- **STOP** before merge/close: you never merge your own PR and never close your own issue.
- **STOP** if `scripts/wbs-audit audit-ready <n>` or `audit-pr <pr>` exits non-zero (fix first).

No em dashes or en dashes in code, comments, commits, PR bodies, or issue comments.

## Branching (short)

```
develop
  └── feature/<epic-n>-<slug>     epic integration (leaf PRs merge here)
        └── wbs/<wbs-id>-<slug>   leaf branch
```

Standalone (no parent): PR into `develop`. Hotfix: ask first.

## Forced path

At **every** step: Read the checklist, fill it, paste it, then proceed. Unfilled = **STOP**.

### Step 0: Preflight
- Read: `reference/checklists/preflight.md`, `reference/status.md`, `reference/dates.md`
- Fetch/prune; discover board+dates; clean merged branches; WIP cap

### Step 1: Pick
- Read: `reference/pick.md`, `reference/checklists/pick.md`
- Optional: `scripts/wbs-audit audit-ready <n>` before claim (must exit 0 when claiming a WBS leaf)
- If not workable: run `/plan-work <n>`

### Step 2: Epic context
- Read: `reference/epic-context.md` (before claim)

### Step 3: Claim + dates + In progress
- Read: `reference/dates.md`, `reference/checklists/claim.md`
- Self-assign; set Start/End; Ready → In progress; comment

### Step 4: Re-verify plan vs code
- Part of claim checklist; stale plan → abort hygiene

### Step 5: Branch + implement
- Read: `reference/branching.md`, `reference/implementation.md`, `reference/checklists/verify.md`
- Cut branch; build only AC; mid-flight extras → linked issue

### Step 6: Verify AC
- Evidence per criterion (see verify checklist)

### Step 7: PR + In review
- Read: `reference/pr.md`, `reference/checklists/pr.md`
- Open PR; run `scripts/wbs-audit audit-pr <pr#>` (exit 0); In progress → In review
- Do not merge; do not close

## Abort hygiene

After claim, any stop: unassign yourself, status → Ready (or Backlog if replanning), comment why. Keep Start date as history.

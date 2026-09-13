---
name: plan-work
description: "Turn a task, ask, or GitHub issue into a working plan: capture customer journey, user stories, functional and non-functional requirements, survey what already exists, scope the boundary, decompose into a deliverable WBS sequenced along that journey, and open the sub-issues. Use when asked to plan, scope, break down, or estimate work, when handed an issue number or URL to plan, or before starting anything large enough to need more than one PR. Does not write code."
argument-hint: "[issue number | issue URL | description of the task]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Agent
  - AskUserQuestion
  - Write
---

# Plan work (router)

Turn a raw ask into workable GitHub items. **Write no implementation code.**

**STOP rules (non-negotiable):**
- **STOP** if you skip a gate or run gates out of order.
- **STOP** before creating issues until the human approves the presented plan.
- **STOP** if Gate C has neither a survey surprise (with path) nor an explicit thin-survey admission.
- **STOP** if any leaf lacks a WBS id title `[id] …` or lacks `Depends on …` / `(none)`.
- **STOP** if you assign people, set workflow labels, or set Start/End dates at create time.
- **STOP** if `scripts/wbs-audit audit-plan <epic#>` exits non-zero after create (fix before you finish).

Deep rules live under `reference/`. This file is only the forced path.

## Ceremony

| Tier | When | Required |
| --- | --- | --- |
| Work package | One deliverable, one owner, under ~80h, AC clear | One issue; no WBS. Stop after Gate B AC. |
| Small epic | Needs breakdown, roughly ≤8 leaves | Gates B–D + Ship it |
| Large epic | >~8 leaves or multi-subsystem / breaking cutover | Small + Why, risks, S/M/L, first slice, integration leaf |

## Forced path

```
Gate A triage -> Gate B scope -> Gate C survey -> Gate D decompose -> Ship it
```

At **every** gate:
1. **Read** the listed reference / checklist file(s) **before** doing the gate.
2. Fill the checklist. Paste the filled checklist into your reply to the human (or a comment).
3. Unfilled checklist = **STOP**.

### Gate A: triage
- Read: `reference/checklists/gate-a.md`
- Also: `reference/workflow.md` (flow overview) if unclear
- Do: load issue or restate ask; duplicate search; pick ceremony tier

### Gate B: scoping
- Read: `reference/requirements.md` then `reference/checklists/gate-b.md`
- Do: journey, stories, FR/NFR, outcome, AC, out of scope, assumptions/risks

### Gate C: survey
- Read: `reference/checklists/gate-c.md`
- Do: open the codebase; exists/close/nothing with paths; touched; blast radius; surprise

### Gate D: decompose
- Read: `reference/wbs.md` then `reference/checklists/gate-d.md`
- Do: deliverable WBS; Depends on; sizes; first slice; integration leaf

### Ship it
- Read: `reference/shipping.md`, `reference/issue-meta.md`, `reference/checklists/ship-it.md`
- Present plan; get approval; open epic + native sub-issues
- Run: `scripts/wbs-audit audit-plan <epic#>` (must exit 0)

Issue forms: `reference/issue-templates/`.

## Hard rules (summary)

- No implementation code in plans or issues.
- Never ship user-facing work without journey + stories + FR + NFR (see requirements.md).
- Never invent a leaf for something that already exists; search first.
- Sequence is `Depends on <WBS id>`, not phase node names.
- Work packages are native sub-issues, never a body checklist hierarchy.
- After numbers exist: both `Depends on` and `Blocked by #N`.
- Post-create audit is fail-closed (`reference/shipping.md`).

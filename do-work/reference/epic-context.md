# Epic context: load before claim

Read this at Step 2. **Understanding the parent is mandatory when a parent exists.** It tells you
the outcome, the binding decisions, and where this leaf sits in the implementation flow.

## Resolve the parent

Try, in order:

1. Native GitHub parent / sub-issue relationship:
   `gh api graphql` for `parent` on the issue, or repo `sub_issues` from candidate epics.
2. Body markers: `**Parent:** #N`, `Part of #N`, `Parent: #N`.
3. Title/WBS only is **not** enough to guess the epic when multiple epics share `1.x` numbering.

If none: standalone work package; document "no parent epic" and continue.

If markers disagree (two different parents): **stop and ask**.

## What to extract from the epic

Read the full epic body. Capture:

| Section | Why you need it |
| --- | --- |
| Ask / Outcome | What this leaf is in service of; the Ask is the scope |
| Customer journey / User stories / FR / NFR | Large epics only. When present, leaf **Serves:** must not contradict. Absent is normal |
| Acceptance criteria (epic) | Especially which leaf proves the epic (`Epic does not close until`) |
| Decisions / assumptions / constraints | Binding; do not violate in the PR |
| Out of scope | Binding; note it under Noticed instead of growing the diff |
| Work breakdown / summary table | Where this WBS id sits; siblings |
| Work breakdown table (or Dependencies table on older epics) | Predecessors and what this leaf unblocks |
| How to run and check | Start commands, test command, sandbox. Pass it to implementers |
| Noticed, not planned | Known and deliberately not in scope. Do not fix these |
| First shippable slice | Prefer these when picking; say if this leaf is on/off slice |
| Blast radius / notes | Cross-repo, billing, flags, landmines |
| **Integration branch** | Git branch leaves PR into (`feature/<epic-n>-…`); see `branching.md` |
| Ships-with / lockstep / coupled release | Must not land alone |

Also skim open/closed state of **direct predecessors** and **immediate successors** (issues that
`Depends on` this leaf's WBS id). That is the local flow: what must exist before you start, what
you enable when this merges.

## Binding rules while implementing

- Epic **Decisions** override local convenience.
- Epic **Out of scope** overrides drive-by expansion.
- If this leaf is named as the **integration leaf**, your AC evidence must speak to the *epic*
  criteria you own, not only the leaf's narrow checklist.
- If the epic says **first shippable slice** is `{…}` and you were handed an off-slice leaf while
  slice leaves are still open and unblocked, confirm with the human before proceeding.

## Ships-with / lockstep

When the epic or leaf says two packages must ship together (same release, breaking API + frontend):

- **Do not** open a solo PR that would break the epic branch's integratable state, or `develop` /
  production if someone landed the epic early.
- Both halves still use `wbs/` branches and PR into the **same** epic `feature/` branch
  (`branching.md`).
- Options (ask the human which): one PR covering both issues; stacked PRs into the epic branch
  with clear merge order; defer until the partner can be claimed in the same session.
- Record the choice in the PR body. Never send either half to `develop` alone.

## Multi-repo

If the epic blast radius lists other repos:

- Name each repo and base branch you will touch.
- Open/link PRs across remotes; do not land a change that requires a sibling-repo change without
  that PR existing or being called out as blocked.
- Status transitions still happen on the **issue's** repo/project card.

## Output before claim

In your run notes (and briefly in the claim comment), state:

```text
Epic: #E: <title>
Integration branch: feature/<epic-n>-<slug>
Outcome: …
Trace (part of the Ask this leaf delivers): …
This leaf: [WBS]: serves branch …; git branch wbs/<wbs-id>-<slug> -> PR into integration branch
Predecessors: … (all closed / blocked on …)
Unblocks: …
Decisions that bind me: …
Out of scope I will not touch: …
Ships-with: none | #A + #B (plan: …)
```

If you cannot fill this block, you are not ready to claim.

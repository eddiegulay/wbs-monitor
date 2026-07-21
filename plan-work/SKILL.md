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

# Plan work

Take a raw ask and turn it into items someone can pick up and finish.

A raw task and a workable item are not the same thing. A raw task is what someone says. A
workable item is a deliverable with a boundary, a definition of done, and one owner. Your job is
to move the ask through the gates below. **Do not skip a gate and do not run them out of order.**

You are planning, not building. **Write no implementation code.** If the user wants it built,
that is a separate request after the plan is agreed.

**Plan quality and ship quality are different checks.** A brilliant survey packaged as a markdown
checklist with implicit deps and everyone pre-assigned is a failed plan. Gate D can pass and Ship
it can still fail — and when Ship it fails, you do not create issues.

## Ceremony by size

Match the overhead to the work. Gate A chooses the tier; do not apply the large-epic checklist to
a two-hour fix.

| Tier | When | Required |
| --- | --- | --- |
| **Work package** | One deliverable, one owner, under ~80h, AC already clear | One issue with journey stage(s), stories (if user-facing), FR/NFR, and AC. No WBS. Stop. |
| **Small epic** | Needs breakdown, roughly ≤8 leaves | Gates B–D + Ship it (journey, stories, FR/NFR, native subs, deps, summary table). Sizes optional. |
| **Large epic** | More than ~8 leaves, or multiple subsystems / repos / a breaking cutover | Everything in small epic, plus: Why, assumptions & constraints, non-blast risks, S/M/L on every leaf, first shippable slice (earliest journey win), named integration leaf for parent AC. |

## The gates

```
Gate A: triage       -> real? ours? new? which ceremony tier?
Gate B: scoping      -> why, journey, stories, FR/NFR, outcome, boundary, assumptions?
Gate C: survey       -> what exists? what gets touched? blast radius? surprise?
Gate D: decompose    -> deliverables along the journey; WBS ids; Depends on / (none) on every leaf
        ship it      -> [id] titles + Depends on + Blocked by #N; audit fail-closed
```

Full rules: `reference/workflow.md` (the flow), `reference/requirements.md` (journey, stories,
FR/NFR), and `reference/wbs.md` (decomposition). Read `reference/requirements.md` before finishing
Gate B, `reference/wbs.md` before Gate D, and `reference/shipping.md` plus `reference/issue-meta.md`
before you open any issue. The issue forms these map to are in `reference/issue-templates/`.

## Gate A: triage

Establish what you were handed.

- **An issue number or URL?** `gh issue view <n> --json title,body,labels,comments`. Plan what is
  there. Do not silently re-scope it. If the issue is wrong, say so.
- **A freeform ask?** Restate it in one sentence and get agreement before spending effort.

Then, before anything else:

- **Check for duplicates.** `gh issue list --search "<keywords>" --state all`. Finding one is a
  success. Report and stop.
- **Make the size call** using the ceremony table above. **A WBS for a two-hour fix is theatre.**

## Gate B: scoping

Before you decompose, you must be able to state the real-world spine, then the boundary. Read
`reference/requirements.md` and produce its artifacts (skip journey/stories only for pure
internal chores with no user-visible path).

- **Why** (large epic; recommended otherwise). The problem, who feels it, why now. Not the
  solution. One short paragraph is enough.
- **Customer journey.** Ordered real-world stages for the primary outcome. Mark which stages this
  work owns and which upstream/downstream stages must not break. **One primary journey per epic.**
- **User stories.** `As a <role>, I want <capability>, so that <outcome>`, each mapped to journey
  stage(s). Roles are real people or system actors, not "we" or "the system".
- **Functional requirements (FR).** Checkable system behaviors derived from the stories. Concrete
  domain nouns; no implementation how. Every FR cites story id(s).
- **Non-functional requirements (NFR).** Real-world constraints (latency, reliability, security,
  compat, operability, …) that are measurable or falsifiable — not slogans. Every binding NFR is
  cited from epic or leaf AC later.
- **The primary outcome**, from the outside. What a user or an API caller sees when this is done.
  **One primary outcome per epic.** If you have two unrelated success stories (e.g. "canonicalize
  templates" and "bill WhatsApp"), that is two epics, or one epic with an explicit coupled-release
  note and a named first shippable slice — not a silent merge.
- **The acceptance criteria** for the whole thing. Observable, checkable without reading the diff.
  Cite **FR/NFR ids**. At least one criterion must be something **no single leaf can fake** — an
  integration or end-to-end **journey** proof — so the epic cannot close on a pile of
  locally-green children.
- **What is out of scope.** Explicitly.
- **Assumptions and constraints** (required on large epic; short bullets). Decisions already taken,
  APIs you must not break, "we assume X still owns Y", timeboxes, no-compat-shim, etc.
- **Non-blast-radius risks** (required on large epic). Capacity, external vendors, deploy order,
  billing/money paths, cross-repo wire contracts — things a code grep will not show.

This gate is a real test. **If you cannot write FRs and acceptance criteria that fit the customer's
world, you do not understand the task, and decomposing it will produce confident nonsense.** Do
not paper over it. Go read the code, reproduce the bug, or use AskUserQuestion to ask the human
the specific thing you are missing. Vagueness here becomes rework later.

## Gate C: survey the ground

**This is the gate that pays for itself, and it is the one you will be tempted to skip.**

Scope is always relative to the system that already exists. Open the codebase. Do not answer any
of this from memory, from the issue text, or from what a similar project usually looks like. For
anything non-trivial, dispatch an `Explore` agent to sweep the codebase; grep and read directly
when the surface is small.

Three questions, in order.

### 1. What is already there?

Search for the thing you are about to plan, and for the thing that is *almost* it. Search by
concept, not just by name: the existing implementation will not be called what you would call it.

Then commit to one of three answers:

- **It already exists.** Say so and stop, or reduce the plan to the actual gap. This is a
  success, not a wasted trip. Report it as one.
- **Something close exists.** The plan **extends** it. A second implementation of a concept the
  codebase already has is a bug you are choosing to write, and the copy is the one that drifts.
  If the existing one is wrong, the deliverable is "fix and reuse it", never "build a parallel
  one".
- **Nothing exists.** Say so, and say what you searched for. "Nothing found, searched for X, Y,
  Z" is a real finding that stops the next person repeating the search.

Report paths. Vague claims of having looked are worthless.

### 2. What gets touched?

List existing surfaces this will **change**, separately from what it will **create**. New code is
cheap and predictable. **Changed code carries the risk, because it has callers.** Never lump them
into one estimate.

Do not stop at application code: database schema and existing rows, config and environment
variables, background jobs, API contracts, provider integrations, infrastructure.

### 3. What is the blast radius?

For every item on the touched list:

- Who else **calls** this function, endpoint, or service? (grep the call sites, do not guess)
- Who else **reads** this column or table? Jobs, exports, dashboards, analytics.
- Who **relies on the current behavior**, including clients you do not control?
- What **existing data** is now in the wrong shape? Changing what the code writes does not fix
  what is already written. **That is a backfill, and it is a deliverable.**
- What breaks **silently** rather than loudly? Those are the ones that reach production.

Quantify where you can (N call sites, N test files). A vibes paragraph is not a blast radius.

**Every side effect you find becomes a leaf on the tree.** This is the entire point of the
survey. Found here, a blast radius is a leaf with an estimate. Found at code review, the same
blast radius is scope creep, an argument, and a slipped date.

### Survey surprise (blocking)

Before leaving Gate C, record **what surprised you** — something the issue text did not mention
that the codebase did, with a path. If nothing surprised you, write explicitly: "Survey was thin:
searched X, Y, Z; nothing unexpected." A plan with neither a surprise nor that admission does not
pass Gate C.

## Gate D: decompose

Read `reference/wbs.md` first. Build the tree on what the survey found **and** on the journey /
FR / NFR spine from Gate B — not on the feature in the abstract.

- **Deliverables, not actions.** Nodes are things that exist when you are done, not things you
  do. "Pre-send parameter guard", not "add validation". If a node name starts with a verb,
  rename it. This is the rule that is easiest to break and most expensive to break.
- **Journey-shaped series.** Predecessor edges should advance the customer journey in order:
  finishing an early leaf unlocks a later journey stage (or the FRs for that stage), not only
  unlocks more modules. First shippable slice = earliest real journey win. Do **not** rename
  nodes as journey stages or "Phase 1"; stages stay in Gate B, sequence stays on `Depends on`.
- **Traceability.** Every leaf serves at least one FR (or an explicit enabling deliverable for
  an FR, e.g. migration). Note story/FR ids on the leaf when shipping. Every FR has ≥1 leaf; every
  binding NFR is owned by a leaf or the integration leaf.
- **100% rule.** Children sum to exactly the parent, no more and no less. Include the unglamorous
  half the survey turned up: migrations, backfills, updated callers, feature flags, docs,
  rollback. Anything not in the tree is out of scope by definition.
- **Mutually exclusive siblings.** No overlap. If you cannot say which node owns a piece of work,
  the decomposition is wrong.
- **Stop at the work package**: estimable, ownable by one person, 8 to 80 hours of effort.
- **Changed surfaces are separate nodes from new ones.**
- **Every consumer the survey named has a node, or a line in Out of scope saying why not.** There
  is no third answer.
- **Every node gets a stable WBS id** (`1`, `1.2`, `1.2.3`). Leaves keep that id for life — it is
  the reference number on the GitHub issue title: `[1.2.3] <deliverable name>`.
- The tree describes **scope structure**, not a phase list. Do not rename nodes "Phase 1 / Phase 2".
  **Implementation sequence is still mandatory** — it lives on each leaf as predecessors (below),
  not as ordered phase buckets.

### Size every leaf (required on large epic; recommended on small)

Tag each leaf **S / M / L** (roughly ≤1 day / ≤1 week / approaches 80h). Optional confidence
H/M/L. **Any L leaf must come with a split proposal or an explicit reason it cannot split.** A
tree full of L leaves is a milestone pretending to be an epic.

### Predecessors on every leaf (required — this is how sequence is enforced)

Every work package must declare **what must be done before it can start**, using **WBS ids**:

```text
1.1.1  (none)
1.1.2  Depends on 1.1.1
1.2.1  Depends on 1.1.1
1.3.1  Depends on 1.2.1, 1.1.2
6.3    Depends on 6.1          # same-release coupling
```

Rules:

- **Write predecessors on the leaf itself** in the WBS presentation (`Depends on 1.1.1` or
  `(none)`). A leaf with neither is incomplete — silent roots are how sequence gets lost.
- Use **WBS ids**, not hand-wavy prose ("after the model exists"). `/do-work` parses
  `Depends on <WBS id>` and matches titles that start with `[<id>]`.
- List **all** hard predecessors, comma-separated. Soft preferences ("nice to do X first") stay
  off this list and on the board.
- Same-release couplings are predecessors too (each leaf lists the other, or both list a shared
  gate leaf).
- After shipping, **also** write `Blocked by #N` for each predecessor once GitHub numbers exist.
  WBS refs are the durable plan language; issue numbers are what the board and `/do-work` join on.

The dependency edge list is just the predecessors collected in one place — every edge must appear
on its blocked leaf. If the edge list and the per-leaf `Depends on` disagree, fix before ship.

### First shippable slice (required on large epic)

Name the smallest set of leaves that delivers the **earliest customer-journey win** (or real risk
reduction on that path) **before** the rest of the epic lands. If you cannot name one, you likely
merged two outcomes — split the epic or say so and get agreement.

### Integration leaf for parent AC

Point at the leaf (or small set) that proves the **epic-level** acceptance criteria — end-to-end
journey proof, parity suite, cutover, contract tests. Write on the epic: "Epic does not close
until #<integration> satisfies parent AC #N." Locally-green children are not enough.

Run the checklist at the bottom of `reference/wbs.md` against your tree before you present it.
Fix what fails. Say what you fixed.

## Ship it

Present the plan to the user **before** creating anything:

1. **Why** (if large), **customer journey**, **user stories**, **FR / NFR**, **outcome**, and
   acceptance criteria (citing FR/NFR ids) — including which leaf owns the integration /
   journey proof.
2. **Assumptions / constraints** and **non-blast risks** (if large).
3. **Survey findings**: what exists (with paths), what gets touched, blast radius (quantified),
   and the **survey surprise** (or thin-survey admission).
4. **The WBS**, as a numbered tree — every leaf shows its **WBS id**, **Depends on … / (none)**,
   journey stage / FR served (short), and **S/M/L** when required. Call out how the predecessor
   series advances the journey.
5. **Dependency edges** (the predecessor list collected in one place).
6. **Integration branch** name (`feature/<epic-n>-<slug>`): leaf git PRs target this; `develop`
   gets one PR when the epic lands.
7. **First shippable slice** (if large) — earliest journey win.
8. **Out of scope**, with the follow-ups it implies.
9. **Ceremony tier** you are on, and anything you are uncertain about.

Then ask whether to open the issues. On approval, follow `reference/shipping.md` and
`reference/issue-meta.md` — commands, Type / Priority / Relationships, labelling, linking, and
the **post-create audit**. If the audit fails, fix it before you stop; do not leave a checklist
epic "for later."

The shape is always the same:

- **One epic** for the root, carrying why/outcome, **customer journey**, **user stories**,
  **FR / NFR**, survey, blast radius, dependency summary, first slice (if any), a **summary
  table** mapping each WBS branch to its issues, and an **Integration branch** name
  (`feature/<epic-n>-<slug>`). Leaf git work targets that branch; only the finished epic lands on
  `develop` (see `/do-work` `reference/branching.md`).
- **One issue per work package**, titled `[<WBS id>] <deliverable name>`, each carrying **its
  own acceptance criteria** (citing FR/NFR where relevant), the story/FR/journey stage it serves,
  size (when required), `Depends on <WBS id>` for every predecessor (or an explicit `(none)`),
  and `Blocked by #N` once numbers exist.
- **Work packages are attached to the epic as native GitHub sub-issues**, not as a task list in
  the body. A checklist in markdown is a description of a hierarchy; sub-issues *are* one.
- **One issue per real item in Out of scope**, linked from the epic body but **not** parented to
  it. Follow-ups may be thin (problem + "worth doing when"); label them so they cannot be mistaken
  for Ready work. Promote with AC later.
- **No assignees, workflow/status labels, Start date, or End date** on create. Assignment,
  execution dates, and In progress are set together when `/do-work` claims the issue. Proposed
  targets may stay in the body/milestone, not the date fields.
- **Set native issue meta when the org supports it:** Type, Priority (and Effort if present), and
  Relationships (`blocked_by`) for every hard predecessor. See `reference/issue-meta.md`.

If the repo has no GitHub remote, write the plan to a file and say where.

## Hard rules

- **No implementation code.** Not in the issues, not in the plan, not "just a sketch". The plan
  says what must exist. The PR says how.
- **Never ship user-facing work without journey + stories + FR + NFR** (see
  `reference/requirements.md`). Internal-only chores may omit journey/stories; NFRs still bind.
- **Never write FRs/NFRs that only make sense inside the codebase.** They must fit the real
  world and be checkable without reading the diff.
- **Never fill in the survey from memory.** If you did not open the file, you do not know.
- **Never invent a leaf for something that already exists.** Search first. Every time.
- **Do not encode sequence as phase nodes or as journey-stage node names.** Scope structure and
  implementation order are different: order is declared per leaf via `Depends on <WBS id>` /
  `(none)`, and that order must advance the customer journey in series.
- **Every leaf has a WBS id in its GitHub title:** `[1.2.3] …`. No bare titles on work packages.
- **Every leaf declares predecessors.** `Depends on 1.1.1` or explicit `(none)`. Missing means
  incomplete, not "unblocked."
- **Every FR has coverage in the tree; every leaf traces to a story/FR** (or an explicit enabler).
- **Work packages are native sub-issues, never a body checklist.** And an epic always carries the
  branch → issues summary table **and** an **Integration branch** name. See `reference/shipping.md`.
- **Never parent a follow-up or another epic to an epic.** Out-of-scope work is linked, not owned;
  an issue gets exactly one parent, so spend it correctly.
- **Never assign people, apply workflow labels, or set Start / End dates when shipping.** Leaves
  start unassigned and undated; `/do-work` sets both dates only when work starts.
- **Never ship without both** `Depends on <WBS id>` **and** `Blocked by #N` for every hard
  predecessor (after numbers exist). Prose is not a blocker. When Relationships APIs work, also
  POST `dependencies/blocked_by`.
- **Never leave Type or Priority as "No type" / unset** when the org exposes those fields.
  Discover, set, audit (`reference/issue-meta.md`).
- **Never skip the post-create audit** in `reference/shipping.md`. Fail-closed.
- **Say when the plan is uncertain.** A confidently wrong WBS is worse than an honest "I could
  not tell whether X still uses this, someone needs to check".

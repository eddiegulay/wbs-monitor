---
name: plan-work
description: "Turn a task, ask, or GitHub issue into the smallest plan that delivers exactly what was asked: lock the ask, survey what already exists, settle every decision that changes the code, decompose into agent-sized work packages that each name the files they touch and one check that can fail, and open the sub-issues. Use when asked to plan, scope, break down, or estimate work, when handed an issue number or URL to plan, or before starting anything large enough to need more than one PR. Hands off to do-work. Does not write code."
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

Produce the smallest plan that lets `do-work` build exactly what was asked, with every decision already made. A plan is judged by what it leaves out, and by whether a leaf can be picked up and finished without a question.

You are planning, not building. **Write no implementation code.**

## The scope lock (read first, applies to every gate)

The request is the scope. Write it down verbatim as **Ask** (the user's words, or the issue's title and the sentences that state what is wanted) and keep it at the top of the plan and the epic.

- **Every leaf traces to the Ask.** Either to a sentence in it (`Ask: "..."`) or to another leaf that cannot ship without it (`Required by: 1.2`). Write the trace on the leaf.
- **"Required" has one test: does the Ask break, or does something that works today break, if this is left out?** A caller of a function you change, existing rows in the old shape, a consumer of a column you rename: required, so they are in the tree, inside the leaf that makes the change or as their own leaf when usable alone. An adjacent bug, a cleanup, a hardening idea, a nicer structure: not required.
- **Everything else goes on a `Noticed, not planned` list:** one line each, with `file:line`. Never a leaf, never an acceptance criterion, never an issue. The user may promote an item; you may not.
- Research and subagents report facts. They do not add work.
- If the Ask is unclear, ask. Do not widen it to be safe.

## Ceremony by size

Gate A picks the tier. Do not apply a larger tier's checklist to smaller work.

| Tier | When | What the plan contains |
| --- | --- | --- |
| **Work package** | One PR delivers it | One issue: Ask, acceptance criteria, Touches, Pass when. No WBS. Stop. |
| **Small epic** | 2 to about 8 leaves, one repo | Ask, outcome, epic acceptance criteria, decisions, survey, the leaves, out of scope, Noticed. |
| **Large epic** | More leaves, several repos, or a breaking cutover | Small epic, plus the requirements spine (`reference/requirements.md`), risks a grep cannot show, and a first shippable slice. |

Journey, user stories, FR and NFR are large-epic tools. Below that tier the Ask and the acceptance criteria carry the same information in a tenth of the words.

## The gates

```
Gate A: triage     -> real? new? which tier? Ask written down verbatim
Gate B: scope      -> outcome, acceptance criteria, out of scope
Gate C: survey     -> what exists, what gets touched, who depends on it
Gate D: decide     -> every choice that changes the code is answered
Gate E: decompose  -> usable slices with trace, Delivers, Touches, Size, Pass when
        ship it    -> confirm in under 15 lines, create issues, audit
```

Read `reference/wbs.md` before Gate E and `reference/shipping.md` plus `reference/issue-meta.md` before creating any issue. Read `reference/safe-change.md` whenever the plan touches schema, existing data, config, env, jobs or dependencies. `reference/requirements.md` is for large epics only. `reference/workflow.md` is the one-page flow.

## Gate A: triage

- **An issue number or URL:** `gh issue view <n> --json title,body,labels,comments`. Plan what is there. If the issue is wrong, say so; do not silently re-scope it.
- **A freeform ask:** write it down verbatim. Restate it in one sentence and confirm only if it is ambiguous.
- **Duplicates:** `gh issue list --search "<keywords>" --state all`. Finding one is a success. Report and stop.
- **Pick the tier.** A WBS for work one PR delivers is theatre.

## Gate B: scope

State, briefly:

- **Outcome**, from the outside: what a user or an API caller sees when this is done. One outcome per epic. Two unrelated outcomes are two epics.
- **Acceptance criteria** for the whole thing: observable, checkable without reading the diff. For an epic, at least one criterion that no single leaf can fake (an end-to-end proof).
- **Out of scope:** what a reader might assume is included and is not.

If you cannot write acceptance criteria, you do not understand the task. Read the code, reproduce the bug, or ask the one specific thing you are missing.

## Gate C: survey the ground

**Open the codebase. Nothing here comes from memory, the issue text, or what similar projects look like.** Dispatch an `Explore` agent for a wide surface; grep and read directly when it is small. Record `file:line`.

1. **What is already there?** Search by concept, not just by name. Commit to one answer:
   - It exists: say so and stop, or reduce the plan to the gap.
   - Something close exists: the plan extends it. A second implementation of a concept the codebase already has is a bug you are choosing to write.
   - Nothing exists: say what you searched for.
2. **What gets touched?** Existing surfaces this will **change**, listed apart from what it will **create**. Include schema and existing rows, config, jobs, API contracts, provider integrations.
3. **Who depends on what changes?** For each changed surface: who calls it, who reads it, what existing data is now in the wrong shape, what breaks silently. Grep the call sites; count them.

4. **Reuse before add.** Before the plan adds a migration, a table or column, an env var or config key, a background job, a queue, or a dependency, search for the one that already serves. Each addition that survives gets one line: what you searched, what exists, and why it does not serve. No line, no addition.
5. **Current state of every shared thing the plan changes**, with `file:line`:
   - schema: the table's current shape, the migration head, and who else reads or writes it;
   - config and env: where it is loaded, and every place a new value must be set (`.env.example`, deploy manifests, CI, docs);
   - jobs, queues, external providers: what runs today, on what schedule, against what.
6. **What the repo cannot show.** Production row counts, deployed env values, traffic, who is mid-flow during a deploy. Never assume these. Each one that matters becomes a Gate D question or a human step.

Then sort every finding with the scope-lock test. **Breaks without handling: in the tree. Everything else: Noticed.** A survey that finds nothing unexpected is a normal result; say what you searched and move on.

If the survey shows the user's picture of the system is wrong, say so with `file:line` before planning on top of it.

Also record **how to run and check** the system: the commands that start it, the test command for one file, and what a throwaway database or sandbox looks like here. `do-work` agents need this and should not have to rediscover it per leaf.

## Gate D: decide

**Any choice that changes the code is settled now, not at build time.** A leaf that reaches `do-work` with an open decision stops or gets parked, which is the most expensive place to find it.

- Read before you ask. Never ask what the code answers.
- One AskUserQuestion batch (1 to 4 questions), each with a recommended option first and its consequence. Two rounds is the limit unless an answer opens a new fork.
- Record each answer under **Decisions** on the epic: the choice and the reason, one line.
- Choices that do not change the code (go-live date, who runs the production step) are listed, not asked.
- **Changes to shared state are additive by default** (`reference/safe-change.md`). The running system must keep working at every merge: old code runs on the new schema, and new code boots without the new env var because the default keeps today's behaviour. A drop, rename, type change, `NOT NULL` without a default, a required env var, or a rewrite of existing rows is planned only when the Ask cannot be met additively, and then only with an explicit answer here and a written rollback.
- No "recommended defaults" and no written assumptions that agents will silently build on. If it is unverified and it changes the code, it is a question.

## Gate E: decompose

Read `reference/wbs.md`. Build the tree on what the survey found.

**A leaf is one PR that delivers something usable on its own:** after it merges, with nothing else from this plan, someone can do or see something they could not before. One check that can fail, and a file set that does not overlap any leaf that could run at the same time.

- **Slice by capability, not by layer.** "Schedule a message through the API" (table, endpoint and worker together) is a leaf. "Add the scheduled_at column", "worker job" and "endpoint" are three partial steps that deliver nothing until the last one lands. A piece that exists only so another leaf can use it is folded into the first leaf that uses it.
- **A leaf may depend on another leaf, but never on a later one to be useful.** If you cannot write its `Delivers` line without mentioning another open leaf, it is a partial step: merge it into that leaf.

- **Deliverables, not actions.** "Pre-send parameter guard", not "add validation". A leaf name that starts with a verb gets renamed.
- **Sized for the agent that will build it.** `S`: one focused change in a few files. `M`: several files in one area. Anything that spans areas or cannot be checked with one check is split.
- **Do not split further than that.** Every leaf costs a claim, a branch, a PR and a merge. Two leaves that touch the same files are one leaf. An additive migration ships inside the slice that first uses it. A destructive step (a drop, a rename) is out of scope by default; when the user approved it at Gate D it is its own leaf, after the leaf that stops using the old shape.
- **Tests are not a leaf.** The test that proves a criterion ships in the leaf that makes it true.
- **Every leaf carries**, and is incomplete without:

  | Field | Content |
  | --- | --- |
  | WBS id and name | `1.2 Pre-send parameter guard`; the issue title becomes `[1.2] Pre-send parameter guard` |
  | Trace | `Ask: "..."` or `Required by: 1.1` |
  | Delivers | One sentence: after this merges, who can do or see what. |
  | Touches | Paths it changes or creates, as precise as the survey allows. This is what lets leaves run in parallel. |
  | Size | `S` or `M` |
  | Acceptance criteria | Observable, checkable without reading the diff |
  | Pass when | One command or one action in the running system, and the result that passes. It must be able to fail. |
  | Depends on | WBS ids of hard predecessors, or `(none)` |
  | Operational impact | Only when Touches includes a migration, existing data, config, env, job or dependency: what changes for the running system, why it is safe, how to roll back. |

- **100% rule.** The leaves sum to the Ask plus what is required for it, no more and no less. Anything not in the tree is out of scope or Noticed.
- **One leaf proves the epic.** Name the leaf whose check proves the epic acceptance criteria end to end. Add a separate integration leaf only when no leaf's own check can do it.
- **Steps a human must run** (a production backfill, a deploy, a vendor console change) are listed under Decisions as human steps. They are not leaves for an agent.
- **First shippable slice** (large epic): the smallest set of leaves that delivers the earliest real win.

Run the checklist at the bottom of `reference/wbs.md`. Fix what fails.

## Ship it

**Confirm in under 15 lines before creating anything:** the Ask, the corrected premise if any, the outcome, the decisions taken, the leaves as a numbered list (id, name, size, depends on), the leaf that proves the epic, out of scope, and what is Noticed but not planned. Ask: create the issues, or adjust.

An error whose evidence is already in hand is investigated in the code by `investigate-problem`. That skill does not investigate infrastructure. `reference/shipping.md` points at it. The list below is how a plan is shipped, and those issues stay unassigned.

On approval, follow `reference/shipping.md` and `reference/issue-meta.md`. The shape:

- **One epic** carrying the Ask, integration branch name, summary table, outcome, acceptance criteria, decisions, how to run and check, survey, out of scope, and the Noticed list.
- **One issue per leaf**, titled `[<WBS id>] <deliverable>`, attached to the epic as a **native sub-issue**, never as a checklist in the body.
- **Dependencies are recorded once per leaf:** `Depends on <WBS id>` in the body, plus the native `blocked_by` relationship. A body `Blocked by` line is written only for a predecessor in another repo, or when the org has no relationships API.
- **No follow-up issues unless the user asks.** Out of scope and Noticed live on the epic body.
- **No assignees, workflow labels, or dates.** `do-work` sets those when it claims a leaf.
- **Run the post-create audit** in `reference/shipping.md` and fix what fails before reporting.

If the repo has no GitHub remote, write the plan to a file and say where. `do-work` takes the file.

## Quality bar

- Every leaf traces to the Ask. Nothing in the tree came from a subagent's opinion.
- No open decision that changes the code remains.
- Every leaf has Delivers, Touches, Size, acceptance criteria, one Pass when that could fail, and Depends on.
- Every leaf is usable on its own once merged. No leaf is a partial step toward another.
- No leaf says "improve", "harden", "clean up", "refactor" or "test coverage" without a criterion that names what becomes true.
- No two parallel leaves touch the same file.
- Every migration, env var, config key, job and dependency the plan adds has a reuse line, and every leaf that carries one has Operational impact. Nothing destructive without a Gate D answer.
- The plan a human confirms fits on one screen.

## Hard rules

- **No implementation code.** Not in the issues, not in the plan.
- **Never fill in the survey from memory.** If you did not open the file, you do not know.
- **Never plan a leaf for something that already exists.** Search first.
- **Never turn a Noticed item into a leaf, a criterion, or an issue.** Only the user promotes.
- **Never plan a migration, env var, job or dependency without checking what exists.** Reuse first; additive when new.
- **Never plan a destructive change to shared state** (drop, rename, rewrite, required env var) without the user's explicit answer at Gate D and a rollback.
- **Never ship an open decision.** Ask it or do not plan the leaf.
- **Never encode sequence as phase nodes.** Order is `Depends on` per leaf.
- **Leaves are native sub-issues with `[id]` titles.** Never a body checklist.
- **Never assign people, apply workflow labels, or set dates when shipping.**
- **Never use em dashes or en dashes** in issue titles or bodies. `do-work` and the repos it serves ban them.
- **Say when the plan is uncertain.** "I could not tell whether X still uses this" is a question for Gate D, not a footnote.

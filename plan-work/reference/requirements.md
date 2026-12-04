# Requirements spine (large epics only)

Read this at Gate B **only when Gate A picked the large-epic tier.** A work package or a small epic does not get a journey, stories, FR or NFR: the Ask and the acceptance criteria already say what must be true, and `do-work` does not require the spine.

On a large epic the spine earns its cost. With many leaves across repos, each one can pass while the customer still cannot finish their path. The spine is how you notice.

## What to write

| Artifact | Question it answers | Length |
| --- | --- | --- |
| **Customer journey** | What ordered path does a real person walk, and which stages does this work own? | One line of stages, plus `Owns:` and `Must not break:` |
| **User stories** | Whose job improves, and why? | One line each, 2 to 5 stories |
| **Functional requirements (FR)** | What must the system do, in observable terms? | One line each, each citing a story |
| **Non-functional requirements (NFR)** | Under what constraints must that hold? | Only the ones that bind this work; often 1 to 3 |

Every line must still trace to the Ask. The spine describes the Ask in more detail. It does not add to it. A story nobody asked for goes on the Noticed list.

## Shapes

```text
Journey: Edit template -> Send message -> See delivery -> Fix a failure
Owns: Send message, Fix a failure. Must not break: Edit template.

US-1 [Send message] As a merchant, I want named placeholders to send correctly,
     so that my customer receives the message I previewed.

FR-1 (US-1) When a template uses named placeholders, dispatch sends one body
     parameter per placeholder, in declared order.

NFR-1 (Compat) Templates with positional placeholders send exactly as before.
```

Rules:

- **Stages are real-world moments**, not engineering phases. "Send message", not "Backend work".
- **Roles are real people or system actors**, never "we" or "the system".
- **An FR is checkable in the running system by someone who has not read the diff.** "Better onboarding" is not a requirement.
- **An NFR is measurable or falsifiable.** "Scalable" and "secure" are slogans. "p95 under 300 ms at 50 rps" and "no caller outside the org can read another org's templates" are requirements.
- Do not invent NFRs to fill the section. If none binds this work, write "none beyond the repo's existing standards".

## How the spine connects to the tree

- Epic acceptance criteria cite FR and NFR ids.
- Each leaf carries a `**Serves:**` line next to its trace: journey stage and FR ids, or `enables FR-1` for a leaf that exists only so another can ship.
- An FR with no leaf, or a leaf that serves no FR and enables none, means Gate B and Gate E disagree. Fix the one that is wrong.
- The first shippable slice is the smallest set of leaves that completes the earliest owned journey stage.

## Where it goes on the epic

After Outcome, before the epic acceptance criteria: `## Customer journey`, `## User stories`, `## Functional requirements`, `## Non-functional requirements`. See `shipping.md` for the full epic body order.

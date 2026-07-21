# Requirements, stories, and customer journey

How Gate B grounds a plan in the real world before Gate D decomposes it.

A plan that only names technical deliverables drifts: leaves pass while the customer still cannot
complete their path. Requirements, user stories, and a customer journey are the spine that keeps
descriptions honest and the WBS ordered toward a finished journey, not a pile of subsystems.

Read this before finishing Gate B. Read [wbs.md](wbs.md) before Gate D.

## What must exist before you decompose

For anything user-facing (features, epics, customer-facing bugs with a workflow), Gate B must
produce these four artifacts. For pure internal chores (no user-visible path), skip journey and
stories; still write NFRs that bind the change (perf, safety, rollback).

| Artifact | Question it answers |
| --- | --- |
| **Customer journey** | What ordered path does a real person walk, and where does this work sit on it? |
| **User stories** | Whose job improves, and why does that matter to them? |
| **Functional requirements (FR)** | What must the system *do* or *allow*, in observable terms? |
| **Non-functional requirements (NFR)** | Under what real-world constraints must those behaviors hold? |

**If you cannot write FRs that a stranger could check in production, you do not understand the
task yet.** Vague product copy ("better onboarding", "faster dashboard") is not a requirement.
Go ask, reproduce, or read the current flow — then come back.

## Customer journey

Name the **ordered stages** a customer (or primary user) moves through for the outcome of this
work. Stages are real-world moments, not engineering phases.

```text
Discover → Sign up → Connect channel → Send first message → See delivery → Fix a failure
```

Rules:

- **One primary journey per epic.** If you need two unrelated journeys, that is two epics (or an
  explicit coupled-release note with a named first shippable slice).
- **Stages are outside-in.** Use the customer's verbs and objects. Not "API layer" / "worker".
- **Mark the stage this epic owns**, and name the stages it must not break upstream/downstream.
- **Every user story maps to at least one stage.** Orphans mean the story is out of scope or the
  journey is incomplete.
- **The WBS predecessor chain must advance the journey in series.** Completing early leaves should
  unlock a later journey stage, not only unlock more code. See [wbs.md](wbs.md) "Journey-shaped
  sequence".

Work-package ceremony (single issue): still name the journey stage(s) this leaf serves, even if
the full journey lives elsewhere.

## User stories

Write stories in the classic form, one primary actor per story:

```text
As a <role>, I want <capability>, so that <real-world outcome>.
```

Rules:

- **Role is a real person or system actor** (merchant admin, end customer, on-call engineer), not
  "the system" or "we".
- **Capability is what they can do**, not how we build it. No "so that the database is normalized".
- **Outcome is why they care** in their world (close a sale, trust a receipt, recover from a
  failed send).
- Map each story to **journey stage id(s)** and later to **FR ids** it implies.
- Prefer a short set that covers the journey. Do not invent stories for every leaf; leaves serve
  stories, stories do not mirror the WBS one-to-one.

Example:

```text
US-1  [Send first message]  As a merchant, I want to send a template with named placeholders,
      so that the customer receives the correct personalised text on the first try.
US-2  [Fix a failure]       As an ops agent, I want a clear pre-send rejection when params
      do not match, so that I can fix the template before Meta bills a failed attempt.
```

## Functional requirements (FR)

FRs are **checkable system behaviors** derived from the stories. They are what acceptance
criteria will prove.

Format:

```text
FR-1  When a named-placeholder template is saved, the system stores the ordered parameter
      names extracted from the body.
FR-2  When dispatch would send a body-param count that does not match the template, the
      system rejects the send before it reaches the provider and records a typed error.
```

Rules:

- **Observable.** A reviewer can verify without reading the diff: UI state, API response, log
  event, persisted row, outbound request shape.
- **Fit the real world.** Prefer concrete nouns from the domain (template, send, receipt) over
  internal abstractions ("orchestrator emits a normalized DTO").
- **Traceable.** Every FR cites the user story id(s) it serves. Every user-facing acceptance
  criterion on the epic cites an FR id.
- **No how.** Implementation belongs in the PR. "Use Redis" is not an FR unless the requirement
  *is* the contract (e.g. "clients must reconnect within 5s after failover").
- **Negative / edge paths count.** Failure, empty, permission denied, partial data — if the
  story depends on them, they are FRs.

## Non-functional requirements (NFR)

NFRs are the constraints that stop a "correct" FR from being useless or unsafe in production.

Cover only what binds this work. Typical categories:

| Category | Examples of real-world binding |
| --- | --- |
| Performance / latency | p95 send path < 800ms; list page usable at 50k rows |
| Reliability / availability | no silent drop of outbound messages; retry with idempotency |
| Scale | supports N concurrent dispatches without queue stall |
| Security / privacy | no PII in logs; role X cannot read Y |
| Compliance / audit | every send attempt retains provider request id |
| Operability | feature flag off restores prior path within one deploy |
| Compatibility | existing API clients on v1 keep working; no forced upgrade |
| Accessibility / UX | keyboard-complete for the owned journey stage |
| Cost | does not add unbounded provider calls on retry |

Format:

```text
NFR-1  (Reliability)  A param mismatch never results in a provider call; rejection is local.
NFR-2  (Compat)       Existing positional {{1}} templates keep sending without migration.
NFR-3  (Operability)  Kill-switch / flag disables the new guard and restores prior send path.
```

Rules:

- **Measurable or falsifiable.** "Fast" and "secure" alone fail. Numbers, invariants, or clear
  pass/fail conditions.
- **Grounded.** Prefer constraints you can defend from traffic, contracts, or incidents — not
  aspirational SLOs nobody owns.
- **Traced.** NFRs that stories depend on are cited from epic AC or from leaf AC when a leaf
  owns the constraint.
- **Do not invent a second product.** If an NFR expands scope past the journey outcome, move it
  to Out of scope or a follow-up.

## How these feed the rest of the plan

```
Customer journey (ordered stages)
        │
        ▼
User stories (mapped to stages)
        │
        ▼
FRs + NFRs (checkable, real-world)
        │
        ▼
Epic acceptance criteria (cite FR/NFR ids; integration proof)
        │
        ▼
WBS leaves (deliverables) + Depends on … advancing journey stages in series
```

Gate C (survey) still decides what already exists. Gate D builds deliverables that **satisfy**
the FRs/NFRs; it does not replace them. Shipping puts journey, stories, FR, and NFR on the epic
(and the served story/FR on each leaf). See [shipping.md](shipping.md).

## Ceremony by size

| Tier | Required |
| --- | --- |
| **Work package** | Journey stage(s) served; ≥1 user story if user-facing; FRs that AC will prove; NFRs that bind this change |
| **Small epic** | Full journey for the outcome; stories covering owned stages; FR + NFR sets; AC cite FR/NFR; WBS sequence advances journey |
| **Large epic** | Everything in small, plus: explicit stage ownership, upstream/downstream "do not break" stages, first shippable slice = earliest journey win, integration leaf proves end-to-end journey AC |

## Failures that mean Gate B is not done

- Outcome written as an internal rewrite with no customer path
- Stories that only say what engineering will do
- FRs that cannot be checked without reading code
- NFRs that are slogans ("scalable", "secure") with no test
- Journey stages that are really "Phase 1 / Phase 2" engineering buckets
- A WBS whose predecessor chain only unlocks modules while the customer's first incomplete stage
  stays blocked until the final leaf

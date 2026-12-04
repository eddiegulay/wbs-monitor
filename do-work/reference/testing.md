# Testing: prove the criteria, write nothing else

Read this before Step 6, and apply it in every implementer agent.

Tests exist to prove an acceptance criterion. A test that proves no criterion is not a safety net,
it is drag: it costs time to write, time to run on every leaf after it, and it fails for reasons
unrelated to the change that broke it. In a 52-leaf programme that drag compounds into the thing
that makes the programme late.

**So: one test per acceptance criterion, at the outermost layer that can prove it. Then stop.**

**The user's stated preference wins.** If they said "no tests, check in the browser" or "code first, verify at the end", do exactly that and add no extra gates. A check is only worth running if you can name the result that would fail it.

## The rule

For each acceptance criterion, ask what would convince a skeptic that it holds, then write exactly
that and nothing adjacent.

- **Outermost layer that proves it.** One route or worker test that exercises the real path beats
  five unit tests with mocks between them. The mocked version proves your mocks agree with each
  other.
- **One per criterion.** Not one per function, per branch, per parameter.
- **The AC decides the kind.** "The migration applies and rolls back" is proved by running the
  migration up and down, not by a pytest file. "The endpoint returns 403 for another workspace" is
  proved by calling it. Do not convert a runtime criterion into a unit test because a unit test is
  easier to write.
- **If a criterion is already covered** by an existing test, extend or point at it. Say so in the
  PR. Do not add a parallel test for the same behaviour.

## Do not write

- Tests for framework behaviour: that FastAPI validates a Pydantic model, that SQLAlchemy persists a
  column, that React renders a prop.
- Tests for constants, enums, config values, getters, setters, or `__repr__`.
- Tests whose assertion is that a mock was called, where the mock is the only thing under test.
- Tests for error message wording.
- Characterization tests for code this leaf did not change.
- A second test that differs from the first only by input value, unless the boundary itself is the
  criterion.
- Tests added to raise a coverage number. Coverage is not an acceptance criterion unless an NFR
  says so in a number.
- A test whose failure would tell the next reader nothing about whether the feature works.

If you wrote one of these, delete it before opening the PR. The reviewer flags ceremony tests as
loudly as it flags missing ones.

## Running: targeted, not exhaustive

**Run the tests your criteria name, plus the file you touched. Do not run the full suite.**

Full-suite runs on every leaf are the largest single time cost in a campaign, and in a repo with
pre-existing failures they are also the least informative: you spend the run separating your
failures from the ones that were already there. That separation is CI's job, and CI runs on the
PR anyway.

```bash
pytest tests/path/to/the_file_the_ac_names.py -q
npm test -- src/path/TheThing.test.tsx
```

Two exceptions where a broader run earns its cost:

- The **integration leaf** that closes epic acceptance criteria.
- A leaf that changes a **shared surface** many callers use (a dispatcher, a base model, a shared
  hook). Then run the callers' tests, still not everything.

## Baseline before you own a failure

If a test fails and you did not touch it, check it against the base branch before you spend time on
it:

```bash
git stash list                      # confirm nothing of yours is parked
git worktree add ../.worktrees/baseline origin/feature/<epic-n>-<slug>
# run the same targeted command there
```

A failure that also fails on the base is **not yours**. Say so in the PR, do not fix it in this
leaf, and open an issue if nobody has. Never report a green suite you did not baseline, and never
claim ownership of a failure you inherited.

Know the repo's test preconditions before deciding a failure is real: a suite that needs an
environment variable, a seeded database, or a schema that migrations built is failing about its
setup, not about your diff.

## Evidence, not assertion

Every acceptance criterion in the PR body carries **what you ran and what you observed**:

```markdown
- [x] Sending with a workspace profile records email_config_id on the row.
      Evidence: pytest tests/email/test_send.py::test_records_config_id, 1 passed;
      row inspected: email_config_id = 7f3a…
- [x] Migration applies and rolls back on a throwaway database.
      Evidence: alembic upgrade head then downgrade -1 against briqpilot_scratch, both clean.
```

"Tested manually" and "all tests pass" are not evidence. A criterion you could not exercise is
**not met**: say so and abort the leaf rather than ticking it.

## The trade this makes

Fewer tests means the suite catches less on its own. That is deliberate, and it is paid for
elsewhere: risky leaves (money, permissions, contracts, destructive) get one review pass, every acceptance criterion carries
observed evidence, the epic does not close until the leaf named on the epic proves the outcome end to
end, and a human still reviews the epic before it reaches `develop`.

What this does not license is skipping the check entirely. **Fewer tests, each of which actually
proves something, is the goal. Zero tests and a confident PR body is a failed leaf.**

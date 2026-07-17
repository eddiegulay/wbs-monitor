# PR body and post-create audit

Read this at Step 7. No em dashes or en dashes in titles or bodies.

## Title

Prefer: `[<WBS id>] <short deliverable>` or match the issue title closely enough to search.

## Body template

```markdown
## Summary
<1-3 sentences: what exists now that did not before. Reference epic #E and WBS id.>

Closes #<issue>

## Epic context
- Epic: #<E>: <outcome this leaf serves>
- Integration branch: `feature/<epic-n>-<slug>` (this PR's base)
- Decisions honoured: …
- Out of scope left untouched: …
- Ships-with: none | …

## Acceptance criteria
- [x] <criterion 1>. Evidence: <command/result or test name + outcome>
- [x] <criterion 2>. Evidence: …
- [ ] <criterion 3>. **Not met:** <reason>

## Scope
- In leaf: …
- Added mid-flight (still this deliverable): … | none
- New issues opened: #… | none

## Implementation notes
- Reuse: <existing modules extended, or "none">
- Coupling avoided: <brief, or "n/a">

## Test plan
- [ ] <commands you ran>
- Baselined against `origin/<base>`: yes / n/a. <notes>

## Risk / rollback
<flags, migrations, how to turn off>
```

Use `Closes #<n>` so merge closes the issue. **You** still do not merge or `gh issue close`.

## Create

```bash
git push -u origin HEAD
# Epic leaf (parent exists):
gh pr create --base feature/<epic-n>-<slug> --title "[<wbs-id>] ..." --body-file pr.md
# Standalone only:
# gh pr create --base develop --title "..." --body-file pr.md
# Hotfix only: --base main, plus second PR into develop
```

## Post-create audit (fail-closed)

Every line must pass before you move the board to **In review** or report completion:

1. `gh pr view --json baseRefName -q .baseRefName` equals the **intended base**:
   - epic leaf -> `feature/<epic-n>-<slug>` (fail if it is `develop`)
   - standalone -> `develop`
   - agreed hotfix -> `main`
2. Head ref matches `wbs/<wbs-id>-…` for epic leaves (or `feature|bugfix|hotfix/<n>-…` for
   standalone / hotfix).
3. Body contains `Closes #<issue>` for the claimed issue.
4. Every AC item is either ticked **with evidence** or explicitly **Not met** (and then you should
   have aborted; do not open a "success" PR against unmet required ACs unless the human agreed
   to a partial).
5. Epic Decisions / Out of scope called out; no silent violation. Body names the integration
   branch when a parent epic exists.
6. Ships-with partner linked if any.
7. Diff respects `implementation.md` (no em/en dashes, no narrative comments, no needless
   duplication or coupling). Spot-check the diff.
8. CI: checks have started, or you stated why they will not (`gh pr checks` / wait briefly).
9. Issue comment posted with PR URL.
10. Board status moved to **In review** (`status.md`).

On any fail: fix (edit PR, retarget base, amend status) and re-run the audit.

## Partial delivery

If the human agrees to open a PR that does not meet every AC (spike, WIP behind a flag):

- Do **not** use `Closes #N`. Use `Refs #N` or `Part of #N`.
- Keep board at **In progress** (or ask), not **In review** pretending near-Done.
- List unmet ACs prominently.

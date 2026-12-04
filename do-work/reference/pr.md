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

## Pass when
<the leaf's check, verbatim>. Ran: <command or action>. Observed: <result>.

## Acceptance criteria
- [x] <criterion 1>. Evidence: <command/result or test name + outcome>
- [x] <criterion 2>. Evidence: …
- [ ] <criterion 3>. **Not met:** <reason>

## Scope
- In leaf: …
- Added mid-flight (still this deliverable): … | none
- Noticed, not done: <one line each, with file:line> | none

## Implementation notes
- Reuse: <existing modules extended, or "none">
- Coupling avoided: <brief, or "n/a">

## Test plan
- [ ] <the targeted commands you ran, per reference/testing.md>
- Tests added: <one line per test, and which AC it proves> | none, covered by <existing test>
- Baselined against `origin/<base>`: yes / n/a. <notes>

## Risk / rollback
<flags, migrations, how to turn off>
```

Use `Closes #<n>`. Note it will **not** auto-close a leaf issue: GitHub closes on merge to the
default branch only, and leaf PRs target the epic integration branch. Keep the line regardless (it
links PR to issue, and closes it when the epic reaches the trunk), and close the issue explicitly at
close-out.

**Who merges depends on the mode.** In leaf mode you never merge: the PR is the terminal state. In
campaign mode the supervisor merges the leaf PR into the **epic integration branch** after the merge
gate below passes, and then closes the issue explicitly. Nobody, in either mode, merges an
epic branch into `develop` or closes an epic.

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
4. Body has `## Pass when` with the command or action run and the observed result, and every AC
   item is either ticked **with evidence** or explicitly **Not met** (and then you should
   have aborted; do not open a "success" PR against unmet required ACs unless the human agreed
   to a partial).
5. Epic Decisions / Out of scope called out; no silent violation. Body names the integration
   branch when a parent epic exists.
6. Ships-with partner linked if any.
7. Diff respects `implementation.md` (no em/en dashes, no narrative comments, no needless
   duplication or coupling). Spot-check the diff.
7b. Tests respect `testing.md`: every test maps to an acceptance criterion, and no test exists that
   does not. Delete ceremony tests before opening, not after review asks.
8. CI: checks have started, or you stated why they will not (`gh pr checks` / wait briefly).
9. Issue comment posted with PR URL.
10. Board status moved to **In review** (`status.md`).

On any fail: fix (edit PR, retarget base, amend status) and re-run the audit.

## Merge gate (campaign mode only, fail-closed)

Before `gh pr merge`, every line must hold. This gate is what replaces the human leaf review, so a
soft pass here is the whole campaign's quality problem.

1. **If the leaf was reviewed, its blocking findings are resolved.** Most leaves are not reviewed at
   all: review happens only on a risk trigger (`agents.md`), and a leaf that trips none merges on the
   implementer's AC evidence plus the check re-run in item 4. Where a review did run, an unfixed
   REJECT never merges, and a fixed one merges once item 4 passes on the new head. **Never re-review
   a fix**; one round is the budget (`SKILL.md`, Review).
2. **The post-create audit above passed**, including the base being the epic integration branch.
3. **Every acceptance criterion is ticked with observed evidence.** A criterion marked not met means
   abort, not merge.
4. **The check passed where you can see it.** An implementer's "met" is a claim, so one of these
   must be true:
   - CI ran on this PR, is green, and covers the leaf's `Pass when` check:
     ```bash
     gh pr checks <n> --repo <repo>
     ```
   - or the supervisor re-ran the leaf's `Pass when` check on the PR head, in the leaf's worktree
     before removing it, and saw it pass. **This is mandatory when the repo runs no checks on this
     base**, and when `Pass when` is an action in the running system that CI does not perform. A
     leaf with no `Pass when` uses the targeted test command from the implementer's report.

   Record which one in the merge comment, with the command and the result. Run the command; do not
   read the diff into the supervisor to judge it.
   Never merge over a failing check on the grounds that the failure looks unrelated. Baseline it
   first (`testing.md`); if it is genuinely pre-existing, say so in the merge comment with the
   baseline evidence.
5. **Mergeable without conflict** against the current epic branch head:
   ```bash
   gh pr view <n> --repo <repo> --json mergeable,mergeStateStatus
   ```
   Conflicted means the implementer rebases and item 4 runs again on the new head. That is a
   re-run of the check, not a second review. Never merge with `--admin`.
6. **Coupled partner ready** if this leaf ships with another (`cross-repo.md`). Both merge together
   or neither does.
7. **No cross-repo wire broken:** the other repo's deployed code still works against this diff, or
   the diff is additive.
8. **No unplanned change to shared state.** The diff adds no migration, env var, config, job or
   dependency file that the leaf does not name. Run this; it compares the PR's changed files with
   the issue's `### Touches` list (the whole body when the issue has no such section):
   ```bash
   REPO=<repo>; PR=<n>; ISSUE=<leaf issue>
   body=$(gh issue view "$ISSUE" --repo "$REPO" --json body -q .body)
   touches=$(echo "$body" | sed -n '/^### Touches/,/^### /p'); [ -z "$touches" ] && touches=$body
   paths=$(echo "$touches" | tr ',` ()' '\n' | grep -E '[/.]' | sed 's/^- *//; s/[.:;]*$//')
   bad=0
   for f in $(gh pr diff "$PR" --repo "$REPO" --name-only | grep -Ei \
       'migrat|alembic|(^|/)\.env|(^|/)(settings|config)[^/]*\.(py|ts|js|ya?ml|toml|json)$|docker-compose|(^|/)(requirements[^/]*\.txt|pyproject\.toml|package\.json|go\.mod|Gemfile|Cargo\.toml)$|cron|schedule|(^|/)(jobs|tasks|workers?)/'); do
     ok=0
     for t in $paths; do
       case "$f" in "$t"|"${t%/}"/*) ok=1;; esac
       case "$t" in *"$(basename "$f")") ok=1;; esac
     done
     [ $ok = 1 ] || { echo "UNPLANNED $f"; bad=1; }
   done
   if gh pr diff "$PR" --repo "$REPO" | grep -E '^\+' | grep -Eq 'os\.environ|getenv\(|process\.env\.|env\('; then
     echo "$body" | grep -q '### Operational impact' || { echo "UNPLANNED env read, issue has no Operational impact"; bad=1; }
   fi
   [ $bad = 0 ] && echo "SHARED STATE OK"
   ```
   Any `UNPLANNED` line means no merge. The implementer gets one fix: drop the addition and use
   what already exists. If the leaf truly cannot be finished without it, that is a decision the
   plan lacks: park the leaf with the file and the reason. Never edit the issue's Touches list to
   make the gate pass, and never merge on the grounds that the addition looks harmless. Lock files
   regenerated by a dependency the leaf names are not a failure.

Then:

```bash
gh pr merge <n> --repo <repo> --squash --delete-branch
```

Squash, so the epic branch carries one commit per WBS leaf and its history reads like the plan.
Never `--admin`. Never `--auto` as a way to avoid waiting for the gate.

After merging: **close the issue explicitly** (`gh issue close <n> --reason completed`, since
`Closes #N` does not fire on a non-default base), move the board to **Done**, comment the outcome and
the merge SHA on the issue, **remove the worktree and delete the local leaf branch**, update the epic
campaign comment, and compact (`campaign.md`).

`--delete-branch` above removes the **remote** branch only, so the local `wbs/…` branch has to go
explicitly, in this close-out and not in some later run's preflight:

```bash
git -C <repo> worktree remove ../.worktrees/<wbs-id>-<slug> && git -C <repo> worktree prune
git -C <repo> branch -D wbs/<wbs-id>-<slug>
```

`-D` rather than `-d`: a squash merge leaves the leaf tip outside the epic branch's ancestry, so git
does not believe it is merged. That safety check is yours instead. Confirm the PR merged before
forcing, and see `campaign.md` section 6 for the shared-clone checkout case.

## Partial delivery

If the human agrees to open a PR that does not meet every AC (spike, WIP behind a flag):

- Do **not** use `Closes #N`. Use `Refs #N` or `Part of #N`.
- Keep board at **In progress** (or ask), not **In review** pretending near-Done.
- List unmet ACs prominently.

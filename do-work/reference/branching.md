# Branching: epic integration branch + wbs leaves

Read this at Step 5. The goal is to keep `develop` clean: leaf work lands on the **epic
feature branch**, not on `develop`. Only the finished epic (or a true standalone work package)
opens a PR into `develop`.

## Topology

```
develop
   |
   +-- feature/<epic-n>-<slug>          <- epic integration branch (long-lived)
          |
          +-- wbs/<wbs-id>-<slug>       <- leaf PR merges HERE
          +-- wbs/<wbs-id>-<slug>
          +-- …
```

| Kind | Branch name | Cut from | PR base |
| --- | --- | --- | --- |
| Epic integration | `feature/<epic-n>-<slug>` | `develop` | `develop` (when epic is ready to land) |
| Epic leaf (has parent) | `wbs/<wbs-id>-<slug>` | epic `feature/…` | epic `feature/…` |
| Standalone work package (no parent) | `feature/<n>-<slug>` or `bugfix/<n>-<slug>` | `develop` | `develop` |
| Production emergency | `hotfix/<n>-<slug>` | `main` | `main` **and** `develop` |

Use `feature/`, never `feat/`. Use `wbs/` for every leaf under an epic. Hotfixes need an explicit
human call. Never commit to `main`, `master`, `develop`, or the epic `feature/` branch itself
while implementing a leaf (commit on `wbs/…` only).

## Resolve the epic integration branch

From the parent epic (Step 2 / `epic-context.md`):

1. Prefer an explicit line in the epic body:
   `**Integration branch:** \`feature/<epic-n>-<slug>\``
2. Else derive: `feature/<epic-n>-<short-slug-from-epic-title>`.
3. Record the name in the claim comment and the leaf PR body.

If the epic names a branch that does not exist yet, **create it** (do not invent a second name):

```bash
git fetch --all --prune
# confirm develop is the active trunk first (see SKILL Step 5)
git checkout -B feature/<epic-n>-<slug> origin/develop
git push -u origin feature/<epic-n>-<slug>
```

If it exists, cut the leaf from `origin/feature/<epic-n>-<slug>`, not from a stale local copy.

Comment on the epic the first time you create the branch:

```text
Integration branch created: feature/<epic-n>-<slug> (from origin/develop).
Leaf PRs target this branch until the epic lands on develop.
```

If the epic body lacked the Integration branch line, edit it in (or ask the human to) so the next
run does not guess differently.

## Leaf branch + PR

```bash
git fetch origin
git checkout -B wbs/<wbs-id>-<slug> origin/feature/<epic-n>-<slug>
# … implement, commit …
git fetch origin feature/<epic-n>-<slug>
git rebase origin/feature/<epic-n>-<slug>   # or merge, if that is the repo convention
git push -u origin wbs/<wbs-id>-<slug>
gh pr create --base feature/<epic-n>-<slug> --title "[<wbs-id>] …" --body-file pr.md
```

**`--base` must be the epic integration branch**, not `develop`. A leaf PR into `develop` is a
failed run: retarget before you move the board to In review.

WBS id in the branch name uses dots as in the issue title (`wbs/1.2.3-pre-send-guard`). If the
remote rejects dots, substitute `-` consistently (`wbs/1-2-3-…`) and note the mapping in the PR.

## When does anything hit develop?

- **Leaf merge:** human merges `wbs/…` -> `feature/<epic-n>-…`. Board **Done** for that leaf.
  `develop` is untouched.
- **Epic land:** when the epic is ready (integration leaf satisfied / human says ship), open
  **one** PR: `feature/<epic-n>-…` -> `develop`. That PR carries the epic outcome and closes or
  references the epic per repo convention. You still do not merge it.
- **Standalone** (no parent): leaf-style work uses `feature/<n>-…` -> `develop` directly.
- **Hotfix:** unchanged (`main` + follow-up into `develop`).

Do not open per-leaf PRs into `develop` "to get feedback early" unless the human explicitly
overrides this model for that leaf.

## Keep the epic branch current

Before cutting a new `wbs/` branch or opening the epic->develop PR:

```bash
git fetch origin
git checkout feature/<epic-n>-<slug>
git merge --ff-only origin/develop    # or rebase, if that is the repo convention
git push origin feature/<epic-n>-<slug>
```

If fast-forward is impossible, **stop and ask** (shared branch). Do not force-push the epic
branch without agreement.

## Ships-with / lockstep

Both leaves still cut `wbs/` branches from the **same** epic integration branch and PR into it.
Ask whether one PR covers both issues or two stacked PRs into the epic branch. Do not send either
half to `develop` alone.

## Step 0 pruning (matches this model)

- Merged PR whose base was `feature/<epic-…>`: leaf is done; delete `wbs/…` local+remote; board
  Done on the leaf.
- Merged PR whose base was `develop` and head was `feature/<epic-…>`: epic landed; delete the
  epic feature branch; board Done on the epic if linked.
- Never delete an epic `feature/` branch while leaf PRs into it are still open.

## Hard rules (branching)

- **Never open a leaf PR with `--base develop` when a parent epic exists.** Base = epic
  integration branch.
- **Never commit leaf work directly on the epic `feature/` branch.** Use `wbs/…`.
- **Never land intermediate leaves on `develop`.** That is the pollution this model prevents.
- **Never create a second integration branch name** for the same epic. Reuse the recorded one.

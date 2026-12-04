# Implementation standards

Apply on every change in Step 5. Match the repo's existing naming and layout, then apply these
rules on top. If a local file already violates them, do not spread the violation; leave unrelated
code alone.

## No em dashes or en dashes

Do not use `—` (em) or `–` (en) anywhere you write: source, comments, docstrings, commits, PR
bodies, issue comments. Prefer commas, colons, parentheses, or separate sentences.

## Commit authorship: no attribution lines

The logged-in `gh` / git account is already the commit author. Do not add attribution or
co-author trailers to commit messages, PR bodies, or issue comments:

- No `Co-authored-by:` trailers.
- No `Generated with …`, `Made with …`, or tool/agent sign-off lines.
- No `🤖` or "on behalf of" attribution.

Write the commit message about the change only. Authorship is recorded by git identity, not by a
line in the body.

## Comments: only when necessary

Comments explain **non-obvious intent or constraints**, not what the next line does.

**Write a comment when:**
- A legal, safety, or protocol constraint is invisible in the code (billing must hit both ack
  paths; do not call X because it requires a batch row).
- A workaround exists for a known external bug and someone might "clean it up."
- An invariant must hold across callers and tests will not make that obvious.

**Do not write:**
- Narration: `# increment counter`, `# loop over items`, `# return the result`
- Changelog voice: `# Fixed the bug where...`, `# Added support for...`
- Restating the function or variable name in prose
- Commented-out code left behind "just in case"
- TODOs that are really new work (put it on the Noticed list instead)

If deleting the comment would not change a future reader's decisions, delete it.

## Docstrings: minimal

Prefer no docstring when the name and signature are enough.

When a docstring is warranted (public module API, non-obvious contract, side effects):
- One short summary line.
- Add Args/Returns/Raises only when the types or failures are not obvious from signatures and
  types already in the codebase.
- No essay. No restating every parameter in different words.

Do not add module banners, decorative separators, or "Author:" headers.

## No code replication

Before writing a new helper, type, or block of logic:

1. Search for the same behaviour (and near-misses) in the repo.
2. If it exists, **call or extend it**. Do not paste a second copy under a new name.
3. If it is almost right, fix or parameterize the existing one. A parallel implementation is how
   large codebases drift.
4. If you must introduce a seam, extract once and point both call sites at it in the same change
   when that is in scope; otherwise note the second copy under Noticed rather than adding a third.

Copy-paste across packages (API vs worker vs another service in the monorepo) counts as
replication. Share via an existing shared module; do not invent a third copy "for speed."

## Avoid coupling

Projects grow. Favour boundaries that keep change local.

- Depend on **narrow interfaces** already used in the repo, not on concrete siblings' internals.
- Do not reach through another module's private helpers, tables, or request shapes to "save a
  hop."
- Do not create import cycles, god services, or shared mutable singletons to glue features
  together.
- New feature code should not need to know about unrelated domains. If your leaf needs a fact
  from another domain, use the existing public API or ask; do not deep-import that domain's
  models into yours.
- Prefer composing small units over one module that imports half the app.
- Feature flags and config stay at the edges; domain logic should not hard-code deploy topology.

When a design would couple two large areas for a small convenience, stop and either open a thin
port, reuse an existing one, or ask. Coupling is expensive at scale; convenience is not worth it.

## Tests: prove the criteria, write nothing else

Test policy is in [testing.md](testing.md) and it binds every leaf. The short version: one test per
acceptance criterion, at the outermost layer that proves it, and nothing else. Tests that prove no
criterion are drag, not safety, and they get deleted before the PR opens rather than after review
asks. Run targeted commands, not the full suite.

## Quick self-check before commit

- [ ] No `—` or `–` in the diff
- [ ] No attribution / co-author / generated-by lines in the commit message
- [ ] No narrative comments; only constraint/intent comments that earn their keep
- [ ] Docstrings absent or one-liners unless a real contract needs more
- [ ] No new duplicated logic; searched first
- [ ] No new tight coupling across unrelated domains
- [ ] Every test I added maps to an acceptance criterion; no ceremony tests left behind

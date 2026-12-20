# Warp 2.6.1 upstream update

Warp moves from 2.6.0 to 2.6.1 and pins
[`warpdotdev/common-skills@9b5c6382de5459fcb7aeb9a8de4aa9bb9a821e9d`](https://github.com/warpdotdev/common-skills/commit/9b5c6382de5459fcb7aeb9a8de4aa9bb9a821e9d),
previously `8792394ff1b655e0af451b8fabb68ef0cfcbd208`.
Upstream publishes no release tags, so the default-branch commit is pinned.
This is a contract migration: every changed path is an adapted resource, and a
resource description and on-demand prerequisites change, all outside the
README's closed upstream-refresh allowance.

## Reviewed changes

Upstream adds three commits, all inside the Pack closure. No skill is added,
removed or moved; all 29 upstream skills remain represented.

- `brandalf`: Warp documentation work first reads the target
  `warpdotdev/docs` checkout's `AGENTS.md`, positioning, terminology and
  compliance guidance, which take precedence over the hosted brand skill; a
  missing guide pauses docs work rather than falling back to best-effort
  branding.
- `readout`: adds a scope boundary that routes public Warp docs to the docs
  checkout's `draft_docs` skill or `write-feature-docs`, and the description
  limits readouts to personal or team documents.
- `review-pr`: public-docs PRs also read the docs checkout's
  `review-docs-pr` criteria without changing the output contract.
- `write-feature-docs`: loads the docs checkout's canonical guidance from a
  separate worktree current with `origin/main`, applies Gate 0 before
  planning, adds a usability-validation step, and replaces the inline style,
  screenshot and fixed-reviewer rules with the checkout's `create_pr` policy.
- `skill-doctor`: `collect_sessions.py` records Pi `bashExecution`
  messages, with a matching test.

Each native `SKILL.md` is the new upstream file plus its unchanged reviewed
execution prerequisites block; the skill-doctor scripts are byte-exact copies.
The catalog `ACCESS.md` entries port the same changes while keeping the
on-demand context, reviewed execution context, adapted readout description,
`warp:`-qualified sibling names and the host-question adaptation.
`readout` names `warp:write-feature-docs` in its scope boundary.

The new external inputs are recorded as reviewed prerequisites:

- `brandalf` adds the target `warpdotdev/docs` checkout and its canonical
  guidance for documentation work, in both on-demand variants, both plugin
  exports and the native prerequisites block. Its access context notes that
  the branding fallback does not cover missing docs guidance.
- `write-feature-docs` now requires a separate `warpdotdev/docs` worktree
  current with `origin/main`, with its canonical guidance. Its access context
  adds that guidance and the `create_pr` reviewer policy, replacing tagging.

The readout manifest description and both variant descriptions gain the new
upstream sentence. The historical on-demand coverage inventory is left
unchanged.

The changes refine explicitly invoked procedures without new resources,
dependencies, bindings or exports, so the version is a patch. MIT notices and
all unrelated Warp resources are preserved, and every other Pack retains its
version and content.

## Verification

```sh
./scripts/test.sh
./scripts/validate.sh /path/to/clean-baseline --json
git diff --check
```

All 78 tooling tests pass. Validation against a clean `2b2e314` baseline
reports `valid`, and only Warp's version changes. A source comparison against
the pinned origin finds every non-entry upstream file byte- and mode-identical,
and every native `SKILL.md` equal to upstream apart from its prerequisites
block, except the pre-existing `merge-risk` adaptation that this update does
not touch.

No skill procedure, model workflow or helper script is executed. Commit, push,
snapshot publication, and installed-skill updates remain separate operations.

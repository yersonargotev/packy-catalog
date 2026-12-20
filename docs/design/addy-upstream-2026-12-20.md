# Addy upstream review

Reviewed against clean catalog baseline
`2b2e314` on December 20, 2026.

## Addy 5.4.0 contract migration

Addy moves from 5.3.0 to 5.4.0 and pins
[`addyosmani/agent-skills@6d9652ef3c1d10676d2bd61284e66c86cd3c6b41`](https://github.com/addyosmani/agent-skills/commit/6d9652ef3c1d10676d2bd61284e66c86cd3c6b41)
(release tag `0.6.20`), previously `e997ac5b9a74eab332d5e9793bb38a38c8cfdd74`
(`0.6.18`). New files inside declared skill trees and changed adaptations
fall outside the README's closed Refresh rule, so this is a contract
migration. The closure gains reference content and no resource, binding or
dependency changes, which warrants a minor version increase.

### Upstream changes in the closure

- `references/agent-first-clis.md` (new shared checklist) defines support
  criteria for recommending CLIs. Upstream ships byte-exact copies under
  `references/shared/` in `code-review-and-quality`, `context-engineering`,
  `debugging-and-error-recovery` and `git-workflow-and-versioning`, whose
  `SKILL.md` files now link them.
- `webperf` and `web-performance-auditor` capture Core Web Vitals with
  `performance_start_trace`; `lighthouse_audit` no longer counts as a
  performance source because it excludes the performance category.
- `accessibility-engineering/scripts/audit-a11y.sh` passes temporary report
  paths to Node as arguments instead of interpolating them (mode 0755 kept).
- `constraint-driven-development` uses placeholders in the `CONSTRAINTS.md`
  template and corrects the size-limit and dependency-cruiser setup.
- `security-checklist` resolves allowed roots before comparing;
  `security-and-hardening` hardening patterns key the rate limiter on the
  proxied client and update only allowed fields.
- Wording and example fixes in `browser-testing-with-devtools`,
  `ci-cd-and-automation`, `deprecation-and-migration`,
  `documentation-and-adrs` (shallow-clone drift check),
  `frontend-ui-engineering`, `git-workflow-and-versioning`,
  `performance-optimization` (broader trigger description),
  `shipping-and-launch` and `source-driven-development`.
- The other role documents, commands, shared checklists and `LICENSE` are
  unchanged.

### Decisions

- **Exact copies.** Every upstream skill tree is refreshed byte-for-byte,
  including the four new `references/shared/agent-first-clis.md` copies and
  executable modes. The six adapted skill trees
  (`accessibility-engineering`, `constraint-driven-development`,
  `debugging-and-error-recovery`, `incremental-implementation`,
  `spec-driven-development`, `using-agent-skills`) differ from upstream only
  by their catalog `ACCESS.md`.
- **On-demand entries unchanged.** No upstream change alters a description of
  an adapted skill or adds a required sibling handoff. The new
  `debugging-and-error-recovery` reference is a relative path inside the
  prepared tree, so its `ACCESS.md`, dependencies and `reference_files`
  stay as reviewed.
- **No new asset.** The seven `assets/` remain exact copies of their upstream
  `references/` files at the new commit (`security-checklist` changes).
  `references/agent-first-clis.md` is not added as an eighth asset: no role
  document or command references it, and every skill that uses it carries its
  own `references/shared/` copy. The eleven Claude compositions keep their
  seven assets.
- **Adaptations.** `web-performance-auditor` and `webperf` port the upstream
  trace-based capture text while keeping the catalog's skill invocation and
  stop-when-unavailable wording. All five role documents re-pin their
  `docs/agents.md` link to the new commit.
- **Descriptions.** Manifest descriptions are unchanged; the
  `performance-optimization` summary still covers its broader trigger.
- **Out of closure.** Upstream evals, hooks, scripts, plugin manifests, docs
  and `.claude`/`.gemini` command copies are not declared resources.

## Verification

With the declared `requirements-tooling.txt` installed, run:

```sh
./scripts/validate.sh /path/to/clean-baseline --json
./scripts/test.sh
```

The complete baseline validation reports `result: valid`, 14 Packs and 468
fitness rows; Addy is 5.4.0 with 90 files and every other Pack retains its
version. A separate source comparison confirms that every declared skill tree
and asset matches the new commit byte-for-byte apart from the six catalog
`ACCESS.md` files. The tooling suite passes all 78 tests, and
`git diff --check` passes.

`scripts/probes/addy-native.py` was not usable as evidence: with the pinned
Packy v0.2.40 it stops at `packy status` because the probe seeds a Catalog
Store layout that predates catalog registrations. The probe fails the same way
on the unchanged baseline, so the failure is independent of this update.

# Addy upstream review

Reviewed against clean catalog baseline `f8ad701` on December 23, 2026.

## Addy 5.4.1 contract migration

Addy moves from 5.4.0 to 5.4.1 and pins
[`addyosmani/agent-skills@702dac3bb2282d8c88c003acb15070e21331cd08`](https://github.com/addyosmani/agent-skills/commit/702dac3bb2282d8c88c003acb15070e21331cd08)
(plugin manifests 0.6.21), previously `6d9652ef3c1d10676d2bd61284e66c86cd3c6b41`.
Changes to adapted resources fall outside the README's closed Refresh rule. No
resource, binding or dependency changes, so this is a patch version.

- `api-and-interface-design`: the idempotency example records a declined charge.
- `deprecation-and-migration`: keeps inserts working in the contract step and
  states that this step is not reversible.
- `performance-optimization`: breaks pagination ties and separates private from
  public API caching.
- `security-and-hardening`: points to the 2025 OWASP ordering.
- `spec-driven-development`: plan and tasks share one review.
- `test-driven-development`: follows the repository's policy for full-suite runs.

The on-demand entries are unchanged. The five role documents re-pin their
`docs/agents.md` link, whose target is unchanged upstream. Upstream evals, hooks,
scripts, plugin manifests and docs are not declared resources.

## Verification

- `./scripts/validate.sh <clean f8ad701 checkout> --json`: `result: valid`,
  14 Packs. Only Addy's version changes.
- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- Every declared skill tree matches the new commit byte-for-byte apart from the
  six catalog `ACCESS.md` files.

No skill procedure or model workflow is executed.

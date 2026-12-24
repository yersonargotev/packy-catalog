# HumanLayer upstream review

Reviewed against clean catalog baseline `f8ad701` on December 23, 2026.

## HumanLayer 4.3.0 contract migration

HumanLayer moves from 4.2.0 to 4.3.0 and pins
[`humanlayer/skills@4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329`](https://github.com/humanlayer/skills/commit/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329),
previously `ca7c8088db69e315a8b2deea43820270457f8f3c`.
The six existing skills and the license are unchanged. Upstream adds `rpi`, which
warrants a minor version and keeps the Pack covering every upstream skill.

### `rpi`

- The skill tree is a byte-exact copy. It researches a change, works through its
  design and implements it, one phase per session, from local documents.
- Its description limits it to explicit invocation by name.
- It needs no Catalog dependencies. It carries its own `show-me` and prose
  references, and names `/visual-pr` only as a separate follow-up.
- The upstream plugin also registers five Claude custom roles. They are not
  declared as Pack resources: the skill ships the same roles under
  `references/subagents/` and passes them to a generic subagent, or follows them
  directly, when the named roles are unavailable.
- It is self-contained, so on-demand access and both plugin formats are declared.

Upstream `scripts/`, plugin manifests and README changes are outside the closure.

## Verification

- `./scripts/validate.sh <clean f8ad701 checkout> --json`: `result: valid`,
  14 Packs. Only HumanLayer's version changes.
- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `scripts/probes/generation.py --pack humanlayer --skill rpi --access
  humanlayer:rpi`, on a disposable commit of this content (Packy v0.2.40):
  passed on Agents and Claude, including installation, on-demand access and export.

No skill procedure or model workflow is executed.

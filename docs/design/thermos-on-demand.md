# Thermos: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
Thermos stays at 3.1.0: no Pack content changes.

## Result

`thermo-nuclear-review` and `thermo-nuclear-code-quality-review` keep the
declarations from #161. `thermos` stays an On-demand Coverage Exception with a
reviewed reason that replaces the pending one.

## Review findings

- **The pending reason was imprecise.** `thermos` has no native template
  tokens. Its two `../<rubric>/SKILL.md` paths are backed by native
  `skill:` `requires` edges and would resolve inside a prepared tree, as in
  the [Emil review](emil-on-demand.md).
- **Its agent edges block on-demand preparation.** `thermos` also natively
  requires `agent:thermo-nuclear-review-subagent` and
  `agent:thermo-nuclear-code-quality-review-subagent`. Packy v0.2.40 accepts
  only skill, asset and notice resources in an on-demand closure. A local
  candidate with a declaration on `thermos` fails catalog construction with
  `unsupported on-demand dependency
  thermos:agent:thermo-nuclear-code-quality-review-subagent`.
- **No reviewed workaround exists.** Dropping the agent edges would change
  native installation. Moving the rubrics into generic workers contradicts the
  procedure, which forbids substituting generic workers and requires the named
  reviewer roles. On-demand access for `thermos` needs engine support for
  agent resources in access closures.

## Reviewed matrix

| Skill | On demand | Prerequisites | Review notes |
| --- | --- | --- | --- |
| `thermo-nuclear-code-quality-review` | Declared (#161) | explicit user or parent request for this review; read access to the target codebase; target Git repository | Unchanged. No sibling paths or access tokens. |
| `thermo-nuclear-review` | Declared (#161) | explicit user or parent request for this review; read access to the target codebase; target Git repository | Unchanged. No sibling paths or access tokens. |
| `thermos` | Exception | n/a | Native `agent:` requires are outside the v0.2.40 on-demand closure; the procedure requires those named reviewer roles. |

## Verification

A local candidate built from the working tree prepares both rubric skills on
`agents` and `claude`; `thermos` returns `incompatible_resource` on both, as
its exception records.

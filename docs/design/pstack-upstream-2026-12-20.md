# pstack 6.4.0 upstream update

pstack moves from 6.3.1 to 6.4.0 and pins
[`cursor/plugins@6e5454d3122958dd6a90e7299668a37cf2440ec3`](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack),
upstream plugin version 0.15.51. The previous pin was
`41e400932eca14f289e7db717a70455256b6d388` (0.15.48). This is a contract
migration. The update adds a skill, adds statechart runtime files, and changes
adaptations, so it falls outside the README's exact-copy upstream-refresh
allowance.

The reviewed range contains three upstream pstack commits. `4d5593e` adds Lean 4
proof compilation to `/statechart`. `eb55343` tightens the statechart skill
text. `aa9d1df` adds `/no-prose`, adds controls to the Eval playbook, and adds a
`/reframe` recipe. The Claude Code harness copies under
`harness/pstack/claude-code` differ from the Cursor originals only by their
adapter preface line. Upstream `docs/`, `README.md` and plugin metadata are not
in the Pack closure.

## Reviewed changes

- **New skill.** `no-prose` audits agent-facing prose, replaces enforceable
  rules with code, types, lints or tests, and prunes the rest by blinded
  ablation. Its hosts differ only in the execution preface, so it uses one
  host-neutral `skills/shared/no-prose` tree for both surfaces, with explicit
  invocation on both hosts. The original is retained byte-exact. It requires
  `principle-encode-lessons-in-structure` and `poteto-mode`, whose Eval
  playbook it follows. The on-demand entry links both as prepared qualified
  dependencies and names `playbooks/ACCESS-eval.md`. It has no plugin export
  because `poteto-mode` has no reviewed export metadata. The Pack now has 60
  skills on each surface and 62 logical resources.
- **Eval playbook.** The original and all four adaptations follow upstream's
  preregistration, control arm, ablation, repeated trials, deterministic
  grading, contamination audit and blinded-pairs steps.
- **poteto-help.** The original, both adaptations and both `ACCESS` entries add
  the `no-prose` route and its close call with `correct`, and describe
  `statechart` as covering TLA+ models and Lean 4 proofs. The recipes add the
  `reframe` and `no-prose` prompts. The Agents native help still has no
  `statechart` row, as at the baseline.
- **Statechart.** The shared runtime retains the updated `statechart.ts` and
  `worker.ts`, the rewritten `references/render.md`, and the 22 new
  `scripts/lean` production files, including `Extract.lean`.
  `references/upstream-SKILL.md` matches the new entry. The adapted entry and
  on-demand access carry the new text. `references/upstream-files.json` records
  all 498 upstream files at the new commit. Of those, 443 are development tests
  and Lean or TLC corpus fixtures, and 54 are retained originals.

## Adaptation decisions

The Eval playbook adaptations keep their existing host replacements. Each
candidate's host-exposed session record replaces Cursor's
`agent-transcripts/` path and the `~/.cursor/projects` warning. A lower
supported reasoning level or effort replaces the concrete
`claude-opus-5-5-medium-fast` slug. On-demand entries keep the qualified
`pstack:arena` link.

`no-prose` lists host rule and skill directories (`.cursor/rules/**`,
`.cursor/skills/**`, `.agents/skills/**` and `.claude/skills/**`) in its
inventory step instead of Cursor's directories alone. Its shared host execution
section matches `teach`, because the ablation step delegates replicates and a
judge and reads run transcripts.

The statechart Packy execution section adds the Lean 4 runtime boundary.
Lean and Lake `v4.34.1` come from `LEAN_SYSROOT`, `PATH`, or an installed mise
with authorized network access for the pinned download. A Lake package is
copied into owned scratch first, because `lake setup-file` writes `.lake/` and
may create `lake-manifest.json` in place. The on-demand prerequisites gain the
matching Lean line and name proof inputs. The `statechart` description follows
the new original.

No upstream skill is excluded. No resource is removed or moved.

## Verification

Validation used a clean baseline at `2b2e314` and the pinned Packy v0.2.40
release. No
installed user Pack or selected user snapshot was changed.

- `./scripts/validate.sh <baseline> --json` returned `valid` for 14 Packs and
  470 fitness rows, with on-demand coverage at 207 of 213 skills declared and 6
  excepted. pstack 6.4.0 has 610 closure files. Every other Pack version is
  unchanged.
- `./scripts/test.sh` passed 78 ordinary tests with three Pack helper
  execution sentinels. The opt-in probe suite passed 13 tests.
- `pstack-helpers.py` ran the watcher help and decision-log checks on both
  adaptations. Authored and installed bytes were unchanged.
- `pstack-statechart.py --upstream <checkout at 6e5454d>` passed for
  all 498 upstream records, 54 retained files and 59 distributed files.
- `pstack-native.py` passed on the committed candidate for both surfaces. It
  installed and verified all 60 skills per surface, recovered six access roots
  with pinned dependencies, and uninstalled the Pack with temporary state
  removed.
- A byte comparison of all 60 `exact-copy` resources against the new upstream
  commit found no differences. Every upstream pstack skill is in the Pack.
- `git diff --check` passed.

Upstream's statechart test suite and the TLC and Lean runtimes were not run.
These checks do not establish client loading, model-backed workflow execution,
or Lean or TLC execution. The update does not publish a snapshot or update user
installations.

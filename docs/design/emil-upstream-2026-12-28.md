# Emil upstream review

Reviewed against clean catalog baseline
`c3342f0` on December 28, 2026.

## Emil 5.0.0 contract migration

Emil moves from 4.4.0 to 5.0.0 and pins
[`emilkowalski/skills@3ee2f065beba5b627beba0217d79d17b9c2a8423`](https://github.com/emilkowalski/skills/commit/3ee2f065beba5b627beba0217d79d17b9c2a8423),
previously `82d613b20ae1ef6e8c1951232d8f8edabf784f95`. Upstream has no release
tags; the pin is its `main` HEAD. Six skills disappear, files move between
trees, and dependencies, descriptions, prerequisites and exports change, so
this is a contract migration under the README's closed Refresh rule. Removing
six public skill names breaks installed selections and invocations, which
warrants a major version. Upstream makes the same call: its own plugin
metadata moves from 1.0.0 to 2.0.0.

## Retired skills

The six skills and their files are removed without aliases or compatibility
copies. Anyone who selected, invoked or depended on one moves as follows:

| Retired in 5.0.0 | Use instead | Where the content went |
| --- | --- | --- |
| `emil:animate` | `emil:emil-design-eng` | Build sequence merged into `SKILL.md`; `RECIPES.md` moves with it; `TECHNIQUES.md` is new |
| `emil:find-animation-opportunities` | `emil:improve-animations`, mode `find` | `FIND.md` |
| `emil:interrupt-ui` | `emil:improve-animations`, mode `interrupt` | `INTERRUPT.md` |
| `emil:animation-performance` | `emil:improve-animations`, mode `performance` | `PERFORMANCE.md` |
| `emil:remove-animations` | `emil:improve-animations`, mode `remove` | `REMOVE.md` |
| `emil:review-animations` | `emil:improve-animations`, mode `review` | `REVIEW.md`; `STANDARDS.md` is replaced by the shared `RULES.md` |

What `improve-animations` did in 4.4.0 is now its `audit` mode, still the
default for "improve the animations". Name a mode after the skill
(`/improve-animations review`) or describe the problem and the skill picks one.

## Decisions

- **`improve-animations` can now edit code.** `remove` and `interrupt` edit
  the target project and `performance` does when asked to fix; `review` and
  `find` are read-only and `audit` writes only plans. The old description's
  "read-only" claim is gone. On-demand prerequisites name the mode each one
  belongs to: an executor subagent and isolated worktree (`audit execute`), a
  running app with demo data (`interrupt`), approval before removing a
  dependency (`remove`), a writable plan directory (`audit`) and a writable
  project (`interrupt`, `remove`, requested `performance` fixes).
- **`improve-animations` drops `review-animations` from `requires`** because
  that content is now in its own tree. It keeps `choreograph`: `RULES.md`,
  `REVIEW.md` and `FIND.md` send the agent there for stagger details.
- **`improve-animations` is exportable to Agent Plugins again.** The
  [4.0.0 review](emil-upstream-2026-11-24.md) removed that format only because
  `review-animations` was Claude-only. Its sole remaining dependency supports
  both formats. The export prerequisite now covers only the executor subagent;
  audit subagents have been optional since 4.4.0.
- **`review-animations`' manual-only policy is retired.** It applied to a whole
  skill, and neither `disable-model-invocation` nor `agents/openai.yaml` can
  apply to one mode. Extending it to `improve-animations` would block automatic
  use of modes that were already model-invocable in 4.4.0, and contradict
  upstream's description, which asks for it on review requests. The effect is
  that an agent may now start a review by itself; `review` never edits files.
  The two modes that always edit, `remove` and `interrupt`, were already
  model-invocable as separate skills.
- **`emil-design-eng` keeps `requires: choreograph`** (`RECIPES.md` tells the
  agent to follow it for group entrances) and gains the
  `writable target project` prerequisite, since it now writes the code.
- **`emil-design-eng` does not require `pick-ui-library`,** although `animate`
  did. Upstream now reads `../pick-ui-library/SKILL.md` only "if it's
  installed". A required edge would also remove the Agent Plugins export of the
  Pack's main skill, because `pick-ui-library` is Claude-only. The whole Pack
  still installs both; a single-skill selection of `emil-design-eng` no longer
  brings the library picker along.
- **`apple-design` has no `requires` edge.** Its literal
  `../animation-performance/SKILL.md` path became a by-name pointer to
  `/improve-animations performance` for one conditional check. As with the
  same pointer in `gestures`, that is a recommendation, not a dependency.
- **`fix-layout-shift`** now fixes a single visible shift without running the
  app, so its "running target app" prerequisite is scoped to the whole-app
  workflow.
- **`ask-emil`** loses the six retired routes from `ACCESS.md` and
  `on_demand.dependencies`, leaving 16. `ACCESS.md` also explains that a word
  after `/improve-animations` is a mode of that skill, not another skill.

The manifest descriptions of `animate-expo`, `break-ui`, `emil-design-eng`,
`fix-layout-shift`, `improve-animations` and `mobile-native` follow their
updated upstream entries.

## Other upstream changes

- `animate-expo` fixes a press recipe that crashed on Reanimated 4 (custom
  curves use `cubicBezier(…)`, not a CSS string), adds reduced motion to it,
  and makes a flick back cancel a swipe.
- `gestures` judges a flick by its last move instead of Motion's averaged
  velocity, treats `pointercancel` as a cancel, and fires hold-to-confirm from
  a timer.
- `mobile-native` scopes tap-highlight and pull-to-refresh fixes to the
  problem at hand and avoids counting the safe-area inset twice.
- `apple-design` handles reduced transparency and increased contrast per theme;
  `animation-vocabulary` adds "Sliding tab indicator" and "Count-up".
- `break-ui`, `choreograph` and `prototype` only update skill names.

The review found no instructions aimed at the reviewer, no bundled scripts and
no new network access. `LICENSE` is unchanged.

## Preserved adaptations

`ask-emil/ACCESS.md` and the `agents/openai.yaml` files of `ask-emil`,
`learn-taste`, `pick-ui-library` and `prototype` keep
`allow_implicit_invocation: false`, adapted provenance and their export
eligibility. Every other skill is an exact copy. Upstream's README and
`.claude-plugin` metadata remain outside the declared Pack closure.

## Verification

With the declared `requirements-tooling.txt` installed in a disposable virtual
environment:

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 470 fitness rows. Every other Pack retains its baseline version.
- `python3 -B scripts/check_on_demand_coverage.py`: 207/213 declared,
  6 excepted.
- A Git mode and blob comparison finds all 33 upstream skill files and the
  notice identical to the pinned commit. The Pack's other five files, besides
  its manifest, are `ACCESS.md` and the four `agents/openai.yaml` files.
- A search of `packs/`, `scripts/`, `.agents/` and the README finds no
  reference to the six retired skills. Dated records under `docs/design` and
  `docs/research` keep theirs.
- `git diff --check` passes.

On a committed local candidate, the opt-in generation probe
`scripts/probes/generation.py --pack emil --skill <skill> --access emil:ask-emil`
passes for `improve-animations`, `emil-design-eng`, `apple-design` and
`fix-layout-shift`: it installs, verifies and removes each skill on Agents and
Claude, exports it in both plugin formats, and prepares `ask-emil` with its
rendered access routes. No skill procedure or model workflow is executed.

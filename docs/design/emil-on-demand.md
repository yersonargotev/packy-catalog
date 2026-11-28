# Emil: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
Emil moves from 4.1.0 to 4.2.0. The upstream pin
(`emilkowalski/skills@64eb3deb9a5fbfa041faf783e0bc3fd635872e9c`) is unchanged;
this is a Catalog contract change, not an upstream refresh.

## Result

All 20 Emil skills now declare `on_demand` with `skill-tree-v1`. The five
skills declared earlier (`animation-vocabulary`, `ask-sonner`, `learn-taste`,
`pick-ui-library`, `write-swift`) are unchanged. The 15 reviewed here leave
`docs/on-demand-exceptions.json`.

## Review findings

- **Literal sibling paths need no adaptation.** Upstream reads siblings through
  paths such as `../choreograph/SKILL.md`, and each one is already backed by a
  native `requires` edge (see the [4.0.0 review](emil-upstream-2026-11-24.md)).
  Packy prepares the transitive `requires` closure in the Pack layout, so the
  same relative paths resolve inside the prepared tree. This was confirmed on a
  local candidate for every skill on both hosts.
- **Named sibling mentions are scope boundaries, not calls.** Phrases like
  "that's `review-animations`" or "use `animate`" tell the agent where the
  skill's job ends. As in the Matty review, they stay recommendations, not
  graph edges. The `packy-cli` skill already tells the agent to request any
  follow-up skill with the initiating surface and snapshot.
- **The router depends on every route.** `ask-emil` tells the agent to read a
  skill's `SKILL.md` before recommending it and names routes with slash
  syntax, which has no on-demand meaning. Its reviewed `ACCESS.md` entry keeps
  the source frontmatter, routes to the unchanged `SKILL.md`, and links all 19
  routes with `{{packy.access:emil:...}}`. This follows the #159 decision.

All upstream skill files keep their exact bytes and modes. `ask-emil` already
had adapted provenance; it gains only `ACCESS.md`.

## Reviewed matrix

Both hosts use the same declaration. Prerequisites are reported as unverified
known requirements; obtaining a skill does not satisfy or run them.

| Skill | Prepared skill edges | Prerequisites | Review notes |
| --- | --- | --- | --- |
| `animate` | `choreograph`, `pick-ui-library` (native `requires`) | writable target project | Construction skill. Sibling paths `../pick-ui-library/SKILL.md` and `../choreograph/SKILL.md` resolve through native `requires`. Named `review-animations`, `improve-animations`, `find-animation-opportunities`, `animate-expo` are scope boundaries, not calls. |
| `animate-expo` | None | Expo or React Native target project; real device release build for feel checks; writable target project | Construction skill for Expo/React Native; `npx expo install` stays a target-project action. Real-device release builds judge feel. `animate` and `gestures` mentions are scope boundaries. |
| `animation-performance` | None | None | Diagnostic reference; reports which findings need a device recording. Sibling mentions are scope boundaries. |
| `apple-design` | `animation-performance` (native `requires`) | None | Reference. `../animation-performance/SKILL.md` resolves through native `requires`. |
| `ask-emil` | 19 Emil skills (`on_demand.dependencies`) | None | User-only router. Reviewed `ACCESS.md` maps each slash route to a prepared entry with `{{packy.access:emil:...}}`, so the procedure can read the chosen skill before recommending it. Recommending is not invoking; the chosen skill keeps its own policy. |
| `break-ui` | None | user selection before fixing reported breaks; writable target project | Dev-only fixtures and a toggle in the target project; reports before fixing and waits for `fix ...`. Browser screenshots are optional. Sibling mentions are scope boundaries. |
| `choreograph` | None | None | Reference and recipes for multi-element motion. Sibling mentions are scope boundaries. |
| `emil-design-eng` | `choreograph` (native `requires`) | None | Reference. `../choreograph/SKILL.md` resolves through native `requires`. |
| `find-animation-opportunities` | `choreograph` (native `requires`) | None | Read-only. `../choreograph/SKILL.md` resolves through native `requires`; `improve-animations plan` is a suggested handoff, not a call. |
| `gestures` | `pick-ui-library` (native `requires`) | writable target project | Construction skill. `../pick-ui-library/SKILL.md` resolves through native `requires`; the `animation-performance` pointer is a conditional recommendation the agent can request with the same snapshot. |
| `improve-animations` | `choreograph`, `review-animations` (native `requires`) | background subagent and isolated Git worktree for execute mode; writable plan directory in the target project | Writes only under `plans/` (or `animation-plans/`). `execute <plan>` delegates to a subagent in an isolated worktree and reviews against `../review-animations/STANDARDS.md`, which resolves through native `requires`, as does `../choreograph/SKILL.md`. |
| `mobile-native` | None | real mobile hardware for verification; writable target project | Platform-layer fixes in the target project; the procedure requires testing on real hardware. Sibling mentions are scope boundaries. |
| `prototype` | None | browser to view the variant picker; user choice of variant before promotion; writable target project | Isolated prototype surface in the target project or a standalone HTML file; stops for the user's choice before promoting a variant. `PICKER.md` stays inside its tree. |
| `remove-animations` | None | user approval before removing a dependency; writable target project | Subtract-only edits; asks before removing a dependency; lists badly built motion for `improve-animations` without calling it. |
| `review-animations` | `choreograph` (native `requires`) | None | Review of motion code. `../choreograph/SKILL.md` resolves through native `requires`. |

## Verification

- `./scripts/test.sh`: 78 tests OK.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 460 fitness rows.
- `scripts/check_on_demand_coverage.py`: 168/208 declared, 40 excepted.
- A local candidate built from the working tree prepares all 20 Emil skills on
  `claude` and `agents` (40 retrievals). Every `../<skill>/<FILE>.md` path in
  each prepared root resolves, and `ask-emil`'s rendered `ACCESS.md` links
  resolve to the 19 prepared entries.

No skill procedure or model workflow is executed.

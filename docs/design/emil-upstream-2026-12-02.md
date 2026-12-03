# Emil upstream review

Reviewed against clean catalog baseline
`a4321f6` on December 2, 2026.

## Emil 4.3.0 contract migration

Emil moves from 4.2.0 to 4.3.0 and pins
[`emilkowalski/skills@f2a50de0df80919bea4a498af1c7d2b38bce5ebf`](https://github.com/emilkowalski/skills/commit/f2a50de0df80919bea4a498af1c7d2b38bce5ebf),
previously `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c`.
A new skill, a new `ask-emil` access dependency and an updated manifest
description require a contract migration under the README's closed Refresh
rule. The change is additive: no resource, binding, export or edge is removed,
so it is a minor version increase.

Upstream changes three declared skills:

- `gestures` and `pick-ui-library` now default drawers and bottom sheets to
  Base UI's Drawer instead of Vaul; `gestures` keeps Vaul for projects that
  already use it and adds the `data-swiping` and
  `data-base-ui-swipe-ignore` rules. The `gestures` manifest description
  follows its updated upstream entry.
- `ask-emil` routes layout-shift problems to `/fix-layout-shift`. Its
  `SKILL.md` keeps its exact upstream bytes; the catalog-authored
  `ACCESS.md` gains the matching `{{packy.access:emil:fix-layout-shift}}`
  route and `on_demand.dependencies` gains `emil:fix-layout-shift`.

## New skill

`fix-layout-shift` finds, fixes and proves layout shifts on load and after
interaction. It is an exact copy of the whole upstream tree with native Agents
and Claude bindings and export eligibility for both plugin formats, like
`break-ui`. It has no literal sibling paths; its `review-animations`,
`animation-performance`, `break-ui` and `emil-design-eng` mentions are
scope boundaries, so it declares no `requires` edges.

The tree includes `scripts/shifts.cjs`, a Playwright helper the agent copies
into the target project and runs against the user's local app. It throttles
the network, records layout shifts and videos under `out/layout-shift/`, and
uses `ffmpeg` for side-by-side comparisons. Its `login` command lets the user
sign in in a headed browser and saves a `storageState` file, so credentials
never pass through the agent; upstream's Snyk follow-up also names moved
elements by selector rather than rendered text and treats page content as
data. The review found no network access beyond the configured `baseURL` and
no writes outside the working directory's `out/` tree and the configured
session file. The catalog does not execute it.

Two upstream quirks are retained rather than adapted, to keep exact-copy
provenance:

- The tree contains a stray 46-byte `Untitled` text file with one README
  sentence. It is inert.
- `SKILL.md` suggests `npx playwright-core install ffmpeg`, while
  `compare` invokes `ffmpeg` from `PATH`. The on-demand prerequisite
  therefore names `ffmpeg` explicitly.

On-demand prerequisites are Node with `playwright-core`, Google Chrome and
`ffmpeg` for measured runs and videos; a running target app; user sign-in for
authenticated pages; and a writable target project. Without a browser the
procedure falls back to DevTools or code reading and says which findings were
inferred.

All 21 upstream skill trees are represented. Every upstream skill file and
the MIT notice retain their exact bytes and modes. The new upstream
`.claude-plugin` marketplace files and README changes remain outside the
declared Pack closure.

## Verification

With the declared `requirements-tooling.txt` installed in a disposable virtual
environment:

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 462 fitness rows; on-demand coverage 203/209 declared, 6 excepted.
  Every other Pack retains its baseline version.
- A source comparison finds all 33 upstream skill files and the notice
  byte- and mode-identical; the Pack's other six files are the catalog-only
  `ACCESS.md` and five `agents/openai.yaml` files.
- `git diff --check` passes.

On a committed local candidate, the opt-in generation probe
`scripts/probes/generation.py --pack emil --skill fix-layout-shift` passes:
it installs, verifies and removes the skill on Agents and Claude and exports it
in both formats. `--access emil:ask-emil` also passes. The same probe for
`gestures` fails at its Agent Plugins export, as on the baseline, because
`gestures` is eligible only for Claude plugins. No skill procedure, model
workflow or `shifts.cjs` run is executed.

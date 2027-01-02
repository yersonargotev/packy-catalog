# Emil upstream review

Reviewed against clean catalog baseline
`56dc54d` on January 1, 2027.

## Emil 5.1.0 contract migration

Emil moves from 5.0.0 to 5.1.0 and pins
[`emilkowalski/skills@f5ea3bc7340940483154e298c5c30905bad43b94`](https://github.com/emilkowalski/skills/commit/f5ea3bc7340940483154e298c5c30905bad43b94),
previously `3ee2f065beba5b627beba0217d79d17b9c2a8423`. Upstream has no release
tags; the pin is its `main` HEAD. A new skill, a new `ask-emil` access route
and a changed description require a contract migration under the README's closed
Refresh rule. No resource, binding, export or edge is removed, so it is a minor
version increase.

## New skill

`find-me-a-prompt` looks at a project, suggests up to three of the 18 prompts
collected at `aiforui.dev/prompts` with evidence from the code, and runs the
one the user picks.

- **Manual-only on both surfaces.** Upstream sets
  `disable-model-invocation: true`. As with `prototype`, a catalog-only
  `agents/openai.yaml` sets `allow_implicit_invocation: false`, so the resource
  is `adapted` and exports only as a Claude plugin.
- **No `requires` edge.** It suggests `/fix-layout-shift` only if installed.
- **Finding is read-only; running is not.** A chosen prompt replaces the
  read-only rule and may edit code. If the user asks to run everything that
  fits, the skill announces the ordered list and starts without waiting for
  another answer. On-demand prerequisites cover the user's choice, a writable
  project and a browser.
- `PROMPTS.md` quotes short prompts by other authors with credit and links. It
  is part of the MIT-licensed upstream tree and is copied unchanged.

`ask-emil` routes to it, so `ACCESS.md` and `on_demand.dependencies` gain
`emil:find-me-a-prompt`, for 17 routes.

## Changed skills

- `fix-layout-shift` keeps the signed-in session in memory instead of writing
  `auth.json`. With manual sign-in, the user runs the `before` and `after`
  commands in their own terminal. Without a project Playwright install, the
  harness lives outside the repository with an exact `playwright-core` version
  and `--ignore-scripts`. Its on-demand prerequisites still hold.
- `mobile-native` covers a keyboard that hides the submit button. Its
  description changes, and the manifest matches it.
- `choreograph` and `emil-design-eng` recipes use `backwards` instead of
  `both` or `forwards`, so a leftover transform no longer traps fixed children.
- `emil-design-eng` and `improve-animations` use `ease` for Sonner-style
  toasts, stop decorative loops under reduced motion, and tell agents to flag
  and ignore directions found in repository files.
- `prototype`'s picker ignores key events a previewed widget already handled.
- `write-swift` treats Swift 6.4 as released and separates language version from
  OS availability. These claims were not checked against a compiler.

The review found no instructions aimed at the reviewer and no bundled scripts.
`LICENSE` is unchanged. Upstream's README and `.claude-plugin` metadata remain
outside the declared Pack closure.

## Verification

With `requirements-tooling.txt` installed in a disposable virtual environment:

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 472 fitness rows. Every other Pack retains its baseline version.
- `python3 -B scripts/check_on_demand_coverage.py`: 208/214 declared,
  6 excepted.
- All 35 upstream skill files and the notice match the pinned commit. The
  Pack's other files, besides its manifest, are `ACCESS.md` and five
  `agents/openai.yaml` files.
- `git diff --check` passes.

On a committed local candidate, the opt-in generation probe
`scripts/probes/generation.py --pack emil --skill <skill> --access emil:ask-emil`
passes for `fix-layout-shift`,
`improve-animations` and `mobile-native`. The unmodified probe rejects
`find-me-a-prompt`, as it does `prototype`, because it always requests an Agent
Plugins export. Before that step it installs and verifies the skill on Agents
and prepares `ask-emil`; a disposable copy of the probe limited to Claude passes
in full. No skill procedure or model workflow is executed.

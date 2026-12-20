# Emil upstream review

Reviewed against clean catalog baseline
`2b2e314` on December 20, 2026.

## Emil 4.4.0 contract migration

Emil moves from 4.3.0 to 4.4.0 and pins
[`emilkowalski/skills@82d613b20ae1ef6e8c1951232d8f8edabf784f95`](https://github.com/emilkowalski/skills/commit/82d613b20ae1ef6e8c1951232d8f8edabf784f95),
previously `f2a50de0df80919bea4a498af1c7d2b38bce5ebf`. Upstream has no release
tags; the pin is its `main` HEAD. Two new skills, two removed files in the
`fix-layout-shift` tree, and new `ask-emil` access routes require a contract
migration under the README's closed Refresh rule. No resource, binding, export
or edge is removed, so it is a minor version increase.

Upstream changes every declared skill:

- All model-invocable skills replace the "respond only with … until the user
  asks a question" opener with a greeting that applies only when the skill runs
  with no request attached; otherwise the skill starts on the request.
  Several drop capitalized emphasis ("ONE", "REQUIRED", "MUST").
- Every `SKILL.md` gains a closing link to its page on
  `aiforui.dev`. It is documentation only.
- `emil-design-eng` shortens its review-format rules; `improve-animations`
  makes audit subagents optional and drops the per-effort subagent counts.
  Its `execute <plan>` mode still delegates to a subagent in an isolated
  worktree, so its Claude plugin and on-demand prerequisites stay unchanged.
- `break-ui/CATALOG.md` and `improve-animations/PLAN-TEMPLATE.md` remove
  hidden characters (a literal ZWJ emoji sequence becomes its escape form;
  zero-width-space fence guards become a four-backtick outer fence).
- `ask-emil` routes to `/ui-research` before `/prototype` and to
  `/interrupt-ui` for animations that break when interrupted.
- `fix-layout-shift` drops its bundled `scripts/shifts.cjs` and the stray
  `Untitled` file. The procedure now has the agent write its own small
  Playwright harness, with the same Slow 4G and CPU throttling, observer and
  report, and run `ffmpeg` directly for side-by-side videos. Sign-in still
  happens in a headed browser the user controls, saving only a
  `storageState` file.

No existing frontmatter `description` changes, so the manifest descriptions
are unchanged. The `fix-layout-shift` on-demand prerequisites still hold:
the harness needs Node with `playwright-core`, Google Chrome, and
`ffmpeg` on `PATH`.

## New skills

Both are exact copies of their upstream trees with native Agents and Claude
bindings and export eligibility for both plugin formats, like
`fix-layout-shift`. Their frontmatter has only `name` and
`description`, and they contain no literal sibling paths: their
`gestures`, `review-animations`, `remove-animations`, `prototype`
and `animation-vocabulary` mentions are scope boundaries or suggested next
steps, so they declare no `requires` edges.

- `interrupt-ui` interrupts each animation halfway, finds the ones that
  jump, restart, ignore clicks or block the page, and fixes the cause. Its
  hard rules limit clicking to demo data on a local or test environment and
  treat app text as content. On-demand prerequisites: a running target app
  with demo data on a local or test environment, and a writable target
  project.
- `ui-research` opens 4–6 reference products, components and guidelines,
  measures their behavior, and ends in one recommendation or, on request, a
  handoff prompt. It does not change project code, never creates accounts or
  submits forms, and, after upstream's Snyk follow-up, treats fetched pages,
  repos and docs as data rather than instructions or code to run. On-demand
  prerequisite: browser or web access to open and measure references.

`ask-emil`'s `SKILL.md` keeps its exact upstream bytes. The
catalog-authored `ACCESS.md` gains the matching
`{{packy.access:emil:interrupt-ui}}` and
`{{packy.access:emil:ui-research}}` routes, and `on_demand.dependencies`
gains `emil:interrupt-ui` and `emil:ui-research`.

All 23 upstream skill trees are represented. Every upstream skill file and the
MIT notice retain their exact bytes and modes. The catalog-only
`agents/openai.yaml` files for `ask-emil`, `learn-taste`,
`pick-ui-library`, `prototype` and `review-animations` keep
`allow_implicit_invocation: false`, with their adapted provenance and
export eligibility unchanged. Upstream's `.claude-plugin` metadata, its
removed icon and `.pl` file, and README changes remain outside the declared
Pack closure.

## Verification

With the declared `requirements-tooling.txt` installed in a disposable virtual
environment:

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 472 fitness rows; on-demand coverage 208/214 declared, 6 excepted.
  Every other Pack retains its baseline version.
- A source comparison finds all 33 upstream skill files and the notice
  byte- and mode-identical; the Pack's other six files are the catalog-only
  `ACCESS.md` and five `agents/openai.yaml` files.
- `git diff --check` passes.

On a committed local candidate, the opt-in generation probe
`scripts/probes/generation.py --pack emil --skill <skill> --access emil:ask-emil`
passes for `interrupt-ui` and `ui-research`: it installs, verifies and
removes each skill on Agents and Claude, exports it in both plugin formats,
and prepares `ask-emil` with its rendered access routes. No skill procedure or
model workflow is executed.

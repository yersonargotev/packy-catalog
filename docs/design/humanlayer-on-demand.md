# HumanLayer: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
HumanLayer moves from 4.1.0 to 4.2.0. The upstream pin
(`humanlayer/skills@ca7c8088db69e315a8b2deea43820270457f8f3c`) is unchanged;
this is a Catalog contract change, not an upstream refresh.

## Result

All 6 HumanLayer skills now declare `on_demand` with `skill-tree-v1`. The four
skills declared earlier (`design-control-loop`, `improve-claude-md`,
`narrow-react-prop-types`, `show-me`) are unchanged. The two reviewed here
leave `docs/on-demand-exceptions.json`.

## Review findings

- **Neither skill calls a sibling.** The exception heuristic flagged both for
  naming another HumanLayer skill. In each case the named skill's content is
  already shipped inside the skill's own tree, and the procedure reads that
  copy by a relative path. No `on_demand.dependencies` edge is needed.
- **`build-iterated-agentic-loop` names `narrow-react-prop-types` as its
  "concrete reference pattern".** That pattern is in the tree as
  `references/example-skill.md`, beside the workflow, prompt, memory, skill,
  response and runner templates the procedure reads. The mention describes the
  example; it is not a call. An agent that wants the full source skill can
  request `humanlayer:narrow-react-prop-types` through `packy-cli` with the
  same surface and snapshot, as for any follow-up skill.
- **`visual-pr` names `/show-me` as a style.** "`/show-me`-inspired" and
  "`/show-me`-style views" describe the shape of the PR outline. Step 3 reads
  `references/show-me.md`, the in-tree copy of those conventions. The slash
  syntax is never invoked.
- **No entry document is needed.** Without a sibling edge, both skills keep
  `SKILL.md` as the entry. No `ACCESS.md` is added, so every file keeps its
  exact bytes and the existing `adapted` provenance is unchanged.

## Reviewed matrix

Both hosts use the same declaration. Prerequisites are reported as unverified
known requirements; obtaining a skill does not satisfy or run them.

| Skill | Prepared skill edges | Prerequisites | Review notes |
| --- | --- | --- | --- |
| `build-iterated-agentic-loop` | None | GitHub Actions and push access in the target repository for the dry run; YAML parser for workflow validation; coding agent credentials for a CI secret; read access to the target codebase; user answers to setup questions; writable target repository | Explores the target repo, asks nine setup questions, then writes a repo-local skill, workflow, memory file and optional `agent-iteration.ts`. Every `references/*` path resolves in the prepared tree. The dry run pushes a temporary trigger and watches Actions. The `narrow-react-prop-types` mention is a described example shipped as `references/example-skill.md`. |
| `visual-pr` | None | GitHub CLI authenticated with push and pull request access; explicit user invocation by name; writable target Git repository | User-invoked only, per its description. May commit and push the current branch, creates or edits the PR with `gh`, and saves the body under `.humanlayer/tasks/` in the target repository. `/show-me` is a style reference read from `references/show-me.md`. Template placeholders such as `{pr_url}` are filled at run time, not links. |

## Verification

- `./scripts/test.sh`: 78 tests OK.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 460 fitness rows.
- `scripts/check_on_demand_coverage.py`: 170/208 declared, 38 excepted.
- A local candidate built from the working tree prepares all 6 HumanLayer
  skills on `claude` and `agents` (12 retrievals). Each prepared tree matches
  its source byte for byte, every relative Markdown link and `references/`
  path in it resolves, and no access token is left unrendered.

No skill procedure or model workflow is executed.

# Argote: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
Argote moves from 5.3.0 to 5.4.0. This is a Catalog contract change; the
`mattpocock/skills` pin is unchanged.

## Result

All four Argote skills now declare `on_demand` with `skill-tree-v1`. The three
declared in #160 (`espera-que`, `formalize`, `home-repo`) are unchanged.
`issue-delivery` leaves `docs/on-demand-exceptions.json`.

## Review findings

- **The Matty calls are real edges.** `issue-delivery` stops at Bootstrap
  step 2 unless `/tdd` and `/code-review` load, and its implementation gate
  and vendored `references/implement.md` run both. They are declared as
  `on_demand.dependencies` on `matty:tdd` and `matty:code-review`. Matty is in
  this Catalog, so the edges stay inside one Catalog Snapshot (Packy ADR 0046)
  and grant resource access only, not a native Matty installation. This is the
  Catalog's first cross-Pack access edge; Packy v0.2.40 prepares it, with
  `matty:codebase-design` reached transitively through `matty:tdd`.
- **The entry maps slash calls to prepared entries.** The reviewed `ACCESS.md`
  keeps the source frontmatter, routes to the unchanged `SKILL.md`, and links
  `/tdd` and `/code-review` with `{{packy.access:matty:...}}`. It names the
  qualified Matty skills because pstack also ships `tdd`. Bootstrap step 2 is
  satisfied when both prepared entries are readable.
- **Gate references need no adaptation.** `references/*.md` are plain
  relative links inside the skill tree. They keep their bytes; the entry tells
  the agent to apply its mapping where they name a slash call.
- **On demand stays Agents-only.** `issue-delivery` keeps its reviewed
  Codex-only native availability, so it has no Claude binding and Claude
  retrieval fails with `unsupported_surface`. Lifting that exclusion is a
  native availability decision outside #159.

`issue-delivery` already had adapted provenance from Matt Pocock's
`implement`; it gains only `ACCESS.md`.

## Reviewed matrix

Prerequisites are reported as unverified known requirements, combined with the
Pack's `gh` and `git`; obtaining a skill does not satisfy or run them.

| Skill | Surfaces | Access edges | Prerequisites | Review notes |
| --- | --- | --- | --- | --- |
| `espera-que` | `agents`, `claude` | None | None | Unchanged from #160. |
| `formalize` | `agents`, `claude` | None | issue tracker and remote repository access; target Git repository with local changes | Unchanged from #160. |
| `home-repo` | `agents`, `claude` | None | read access to the local repositories; user answers and plan approval; writable target directory | Unchanged from #160. |
| `issue-delivery` | `agents` | `matty:code-review`, `matty:tdd` (`on_demand.dependencies`) | consumer-owned `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` in the target repository; explicit user request naming one ready issue; issue tracker, CI and protected merge access for the target repository; writable target Git repository | User-only delivery workflow. Reviewed `ACCESS.md` maps both slash calls to prepared Matty entries and keeps every gate, pause and authority limit. Matty's own prerequisites (fixed-point diff, parallel review agents, confirmed test seams) travel with its entries. |

## Verification

- `./scripts/test.sh`: 78 tests OK.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 460 fitness rows.
- `scripts/check_on_demand_coverage.py`: 169/208 declared, 39 excepted.
- A local candidate built from the working tree prepares all four Argote
  skills on `agents` and the three Claude-bound ones on `claude`. Every
  relative Markdown link in each prepared tree resolves, and
  `issue-delivery`'s rendered `ACCESS.md` links resolve to the prepared
  `matty:tdd` and `matty:code-review` entries.

No skill procedure or model workflow is executed.

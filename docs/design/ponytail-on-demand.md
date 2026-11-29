# Ponytail: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
Ponytail moves from 3.1.0 to 3.2.0. The upstream pin
(`DietrichGebert/ponytail@09c434ab73ca43761c5d8b0c5d341926c2fba710`) is
unchanged; this is a Catalog contract change, not an upstream refresh.

## Result

All six Ponytail skills now declare `on_demand` with `skill-tree-v1`. The
`ponytail` skill, declared earlier, is unchanged. The five reviewed here
(`ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`,
`ponytail-review`) leave `docs/on-demand-exceptions.json`.

## Review findings

- **No skill calls another skill.** The exception reason was the coverage
  heuristic ("references other skills"). On review, no Ponytail skill reads,
  invokes or depends on a sibling's files, and none uses a `../<sibling>/`
  path. No `dependencies`, `entry_document` or `ACCESS.md` is needed.
- **`ponytail:` is a comment marker, not a skill reference.** `ponytail-audit`,
  `ponytail-review` and `ponytail-debt` treat legacy `ponytail:` comments as
  recorded shortcuts in the target code.
- **Named sibling mentions are suggestions.** `ponytail-gain` suggests
  `ponytail-debt` or `ponytail-audit` for local evidence "if those skills are
  installed". As in the Matty and Emil reviews, that is a recommendation, not a
  graph edge. The `packy-cli` skill already tells the agent to request a
  follow-up skill with the initiating surface and snapshot.
- **`ponytail-help` is descriptive help, not a router.** It explains the Packy
  edition, lists the six skills with their purpose, and gives install commands
  for the user. It never reads a listed skill or picks one for the user's
  situation, so the #159 router rule (as applied to `emil:ask-emil`) does not
  apply. Its install, update and verify commands stay user instructions; the
  skill itself does not run them.

All skill files keep their exact bytes and modes. Provenance is unchanged:
`ponytail-audit`, `ponytail-debt` and `ponytail-review` remain exact copies;
`ponytail-gain` and `ponytail-help` keep their existing adapted provenance.

## Reviewed matrix

Both hosts use the same declaration. Prerequisites are reported as unverified
known requirements; obtaining a skill does not satisfy or run them.

| Skill | Prepared skill edges | Prerequisites | Review notes |
| --- | --- | --- | --- |
| `ponytail` | None | read access to the target codebase | Declared earlier; unchanged. Conversational lite/full/ultra mode. |
| `ponytail-audit` | None | read access to the target codebase | One-shot, read-only report over a named scope or the whole repo; changes no code. |
| `ponytail-debt` | None | Git CLI for the marker scan; optional writable target location for a persisted ledger; read access to the target codebase | Scans with `git grep --no-index --exclude-standard`, which also works outside a Git repository. `git blame` owners are an opt-in extra. Writes a ledger file only when the user asks. |
| `ponytail-gain` | None | None | One-shot explanation of pinned upstream benchmark results and their limits; the report link is cited, not fetched. Sibling mentions are suggestions. |
| `ponytail-help` | None | None | Read-only help. Lists the Pack's skills and the user's install choices without running commands or changing modes. |
| `ponytail-review` | None | read access to the target codebase; target Git repository | Reviews uncommitted changes, the last commit, a branch, a PR link or named files, and reads connected code; changes no code. |

## Verification

- `./scripts/test.sh`: 78 tests OK.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 460 fitness rows.
- `scripts/check_on_demand_coverage.py`: 173/208 declared, 35 excepted.
- A local candidate built from the working tree prepares all six Ponytail
  skills on `claude` and `agents` (12 retrievals) with no prepared
  dependencies, and every relative link in each prepared root resolves. No
  Ponytail entry renders `packy.access` tokens.

No skill procedure or model workflow is executed.

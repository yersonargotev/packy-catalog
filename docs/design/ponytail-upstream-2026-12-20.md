# Ponytail upstream review

Reviewed against clean catalog baseline
`2b2e314` on December 20, 2026.

## Ponytail 3.3.0 contract migration

Ponytail moves from 3.2.0 to 3.3.0 and pins
[`DietrichGebert/ponytail@c01848810e995f356b91dfcf5d1d24fa8c5dda67`](https://github.com/DietrichGebert/ponytail/commit/c01848810e995f356b91dfcf5d1d24fa8c5dda67),
previously `09c434ab73ca43761c5d8b0c5d341926c2fba710`. The pin is the
upstream `main` HEAD, 33 commits ahead, matching the previous commit-based
pin. Release `v5.4.0` (`4b36f09`) has the same skill, guidance and license
bytes; the later commits change only the band, README and assets.

A new skill, its `requires` edge and on-demand dependency, and the updated
manifest and help descriptions require a contract migration under the
README's closed Refresh rule. The change is additive: no resource, binding,
export or edge is removed, so it is a minor version increase.

Upstream changes two declared skills:

- `ponytail-review` checks the values just below and above every limit
  against the rule the code follows. It remains an exact copy.
- `ponytail-help` lists the new skill. The catalog adaptation keeps its
  Packy edition text and adds a `ponytail-task-to-pr` row; the complete Pack
  now has seven skills. Upstream's Codex and OpenCode invocation lines remain
  outside the adaptation.

## New skill

`ponytail-task-to-pr` turns a task into a GitHub PR, then runs up to ten
review rounds, each with a fresh agent applying `ponytail-review`, and fixes,
answers and resolves the findings. It pushes, opens a PR and posts and
resolves review comments on GitHub, after the user approves the plan; it
leaves the PR open for the user to merge.

- Its `SKILL.md` keeps its exact upstream bytes, including
  `disable-model-invocation: true`. Like `emil:learn-taste`, it adds
  catalog-only `agents/openai.yaml` with `allow_implicit_invocation: false`
  and has adapted provenance. It has native Agents and Claude bindings.
- It loads `ponytail-review` or reads its `SKILL.md` from the same skills
  folder, so it declares a native `requires` edge on `skill:ponytail-review`.
- On-demand access uses a catalog-only `ACCESS.md` entry that follows the
  source procedure and replaces the sibling path with the prepared
  `ponytail:ponytail-review` entry, declared as an on-demand dependency.
  Prerequisites are explicit user invocation and plan approval, Git and a
  writable GitHub repository, a signed-in `gh` CLI, and fresh-context
  subagents or a headless agent CLI.
- It is not exported: `ponytail-review`, its required sibling, has no
  plugin export, and Agent Plugins rejects its user-only frontmatter.

All seven upstream skill trees are represented. The four exact-copy skill
files, the new `SKILL.md` and the MIT notice match the new commit
byte-for-byte; upstream `AGENTS.md`, `ponytail`, `ponytail-gain`, the
audit and debt skills and `LICENSE` are unchanged, so their adaptations
need no change. The upstream band, hooks, plugin manifests, OpenClaw and
OpenCode copies, README and assets remain outside the declared Pack closure.
The opt-in content probe's Ponytail skill list includes the new skill.

## Verification

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean main checkout>`: valid, 14 Packs, 470
  fitness rows; on-demand coverage 207/213 declared, 6 excepted. Every other
  Pack retains its baseline version.
- A source comparison finds every exact-copy file and the notice byte-identical
  to the new commit; the other catalog-only files are `ACCESS.md`,
  `agents/openai.yaml` and the existing `ponytail-plugin` export source.
- `git diff --check` passes.

On a committed local candidate, the opt-in generation probe
`scripts/probes/generation.py --access ponytail:ponytail-task-to-pr` passes:
it retrieves the new skill on demand on Agents and Claude, by snapshot, and
installs, verifies, removes and exports the default `ponytail` skill in both
formats.

No skill procedure, model workflow or GitHub action is executed.

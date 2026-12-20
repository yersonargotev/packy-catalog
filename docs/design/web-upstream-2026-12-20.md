# Web upstream review

Reviewed against clean catalog baseline
`2b2e314` on December 20, 2026.

## Web 4.2.0 contract migration

Web moves from 4.1.0 to 4.2.0 and pins both origins to new commits:

- `vercel-agent-browser`:
  [`vercel-labs/agent-browser@d0f06133e8e30f699c6ac7d435e4dd04c899beea`](https://github.com/vercel-labs/agent-browser/commit/d0f06133e8e30f699c6ac7d435e4dd04c899beea)
  (release `v0.45.1`), previously `aff6125c023b810ea3f2e5deec5379e9a4270bdc`
  (`v0.38.1`). The previous pin followed a release tag, so this one does too.
  The default branch is 16 commits past `v0.45.1` but changes nothing under
  the declared paths.
- `vercel-agent-skills`:
  [`vercel-labs/agent-skills@18e8440f8e9eebe072fe1617bf19af957e942a97`](https://github.com/vercel-labs/agent-skills/commit/18e8440f8e9eebe072fe1617bf19af957e942a97),
  previously `063bee94c3f4df8453406c830b0a7df0f2860278`.

Upstream renames each compiled guide from `AGENTS.md` to `REFERENCE.md` so
that agents do not auto-load it as project instructions. A renamed path
changes closure topology, so this is a contract migration under the README's
closed Refresh rule. Resource ids, bindings, plugin exports, on-demand entries
and notices are unchanged; the guide moves and the content is refreshed, so it
is a minor version increase.

## Reviewed changes

- `agent-browser`: the discovery stub drops the `npx agent-browser`
  allowed-tool pattern and the observability dashboard section, describes
  `skills get core --full` as an opt-in, and lists the new `webmcp-gen`,
  `modern-web-guidance` and renamed `vercel` specialized skills that the CLI
  serves. The Apache 2.0 `LICENSE` is unchanged.
- `composition-patterns` and `react-best-practices`: `AGENTS.md` becomes
  `REFERENCE.md` with identical bytes; `SKILL.md` and `README.md` point at
  the new name. Rule files and metadata are unchanged.
- The upstream `README.md` change rewrites only the deploy skill entry. The
  adapted MIT notice is unaffected.

No upstream skill was added in either repository. The other agent-skills
skills (`deploy-to-vercel`, `react-native-skills`,
`react-view-transitions`, `vercel-cli-with-tokens`, `vercel-optimize`,
`web-design-guidelines`, `writing-guidelines`) existed at the previous pin
and remain outside the Pack.

## Preserved adaptation

The `react-best-practices-adapted` variant used on Agents and Claude is
rebuilt from the new upstream tree. Its only change is still the three
aggregate guide links that point at `./rules/<rule>.md`, now carried in
`REFERENCE.md` instead of `AGENTS.md`. The original upstream tree stays
byte-exact in the declared closure.

`scripts/probes/generation.py` reads the aggregate guide under its new
`REFERENCE.md` name.

## Verification

- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `./scripts/validate.sh <clean 2b2e314 checkout> --json`: `result: valid`,
  14 Packs, 468 fitness rows; on-demand coverage 206/212 declared, 6 excepted.
  Only Web's version changes.
- A source comparison against `git archive` of both pins finds the
  `agent-browser`, `composition-patterns` and `react-best-practices` trees
  and the Apache 2.0 notice byte-identical, with no executable files.
- `git diff --check` passes.

On the committed candidate, the opt-in probe
`scripts/probes/generation.py --pack web --skill react-best-practices` passes on
Agents and Claude with Packy v0.2.40: native installations and both plugin
exports keep the three `./rules/` guide links in `REFERENCE.md`, the adapted
variant differs from the original only in that file, and the MIT legal closure
and adapted provenance hold. No skill procedure or model workflow is executed.

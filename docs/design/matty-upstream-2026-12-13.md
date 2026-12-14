# Matty 5.1.0 upstream update

Matty moves from 5.0.2 to 5.1.0 and pins
[`mattpocock/skills@dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf`](https://github.com/mattpocock/skills/commit/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf),
previously `d65391149dbb5fe76478e76fa8d5122b2aa5a70e`.
This is a contract migration: a new resource, a removed reference file and
adapted on-demand entries fall outside the README's closed upstream-refresh
allowance.

## Reviewed changes

Upstream adds 43 commits. Changesets, `.out-of-scope/`, docs, plugin metadata,
`AGENTS.md`/`CLAUDE.md`, README files and scripts are outside the Pack closure.
Every original file in the closure is again a byte-exact copy of the new pin.

Procedure refinements carried by the originals and their on-demand entries:

- `ask-matt`: three on-ramps; `implement` runs from the ticket and its spec.
- `code-review`: reviews `git diff --merge-base <fixed-point>` plus untracked
  files, so uncommitted work is included.
- `implement`: fetches a ticket's spec and commits before `code-review`,
  committing review fixes on top.
- `implement-spec`: delegates all hands-on work, including debugging; a draft
  PR gets a rewritten body and the review reports as comments.
- `improve-codebase-architecture`: loads `grilling` and `domain-modeling`
  together before the grilling loop.
- `retro`: scopes the `writing-for-agents` style guide to steering files.
- `tdd`: adds the mock-drift anti-pattern.
- `wayfinder`: prototype tickets defer to the `prototype` skill; resolutions
  go under the map's `## Decisions so far` heading.
- `handoff`: dates the document and warns that its claims may be stale.
- `setup-ts-deep-modules`: explains 0-module runs; the config ignores
  type-only cycles and enables `tsPreCompilationDeps`.
- `domain-modeling`, `grilling`, `prototype`, `setup-matt-pocock-skills`,
  `to-tickets` and `wizard` change only in originals their entries read
  directly.

Inline on-demand entries port each change while keeping qualified
`matty:<skill>` access links in place of Skill-tool calls. No access
dependency, binding or plugin export changes for existing skills.

`teach` drops `GLOSSARY-FORMAT.md` upstream; the catalog copy is removed with
it. Its entry delegates to the source procedure, so no adaptation changes.
The historical on-demand coverage inventory is left unchanged.

`perfect-docs` is new: a model-invoked reference for the target state of a
library documentation site, with six topic files. All files are byte-exact
copies. A catalog-authored `ACCESS.md` reads the source procedure. It needs no
Catalog dependencies, so Agents and Claude native use, on-demand access, and
both Agent Plugins and Claude plugin exports are declared. Matty now contains
36 skills; frozen `skills/misc` resources remain excluded.

A new skill warrants a minor version. MIT notices and all unrelated Matty
resources are preserved, and every other Pack retains its version and content.

## Verification

```sh
./scripts/test.sh
./scripts/validate.sh /path/to/clean-baseline --json
python3 -B scripts/probes/matty-update.py --upstream /path/to/mattpocock-skills
```

All 78 tooling tests pass. Validation against a clean `16691e4` baseline
reports `valid`, and only Matty's version changes. From a committed candidate,
with a clean checkout of the pinned origin, the probe passes on both surfaces
with Packy v0.2.40: 108 original files match in bytes and modes, all 36 native
and on-demand trees match, the chief-of-staff closure and retained access hold,
chief-of-staff exports are rejected, software-factory exports to Claude only,
and cleanup completes.

The probe neither executes workflows nor establishes client loading or
model-backed success. Commit, push, snapshot publication, and installed-skill
updates remain separate operations.

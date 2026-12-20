# Matty 6.0.0 upstream update

Matty moves from 5.1.0 to 6.0.0 and pins
[`mattpocock/skills@6634aff3416b6cd9cc6ac825ab68349096ff35eb`](https://github.com/mattpocock/skills/commit/6634aff3416b6cd9cc6ac825ab68349096ff35eb),
previously `dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf`.
This is a contract migration: a renamed resource and adapted on-demand entries
fall outside the README's closed upstream-refresh allowance.

## Reviewed changes

Upstream adds 13 commits. Changesets, `.out-of-scope/`, and the
`skills/in-progress` and `skills/misc` READMEs are outside the Pack closure.
The removed `skills/misc/setup-pre-commit` was never selected, because frozen
`skills/misc` resources remain excluded. Every original file in the closure is
again a byte-exact copy of the new pin.

Procedure refinements carried by the originals and their on-demand entries:

- `code-review`: sub-agent briefs no longer cap reports at 400 words.
- `implement`: reviews all commits made in this session.
- `improve-codebase-architecture`: names the `codebase-design` skill instead
  of a slash command; the entry uses the qualified `matty:codebase-design`.
- `wayfinder`: research tickets always block a grilling ticket; with no
  frontier left, ask how to turn **Not yet specified** into tickets.
- `setup-matt-pocock-skills`: drops the symlink line; the GitLab tracker uses
  `glab mr note create`.
- `teach`: cites only URLs opened in the session.
- `wizard`: `template.sh` re-prompts for an undecodable saved `.env` value.

`setup-matt-pocock-skills`, `teach` and `wizard` entries delegate to their
source procedures, so only their originals change.

## chief-of-staff becomes ea

Upstream renames the experimental `chief-of-staff` skill to `ea`, reframed as
an executive assistant that keeps its context clear by delegating and remembers
what it learns. Its Delegate, Remember and After friction sections are
unchanged. The resource follows the upstream name: id, source, origin path and
both native bindings become `ea`, and the description tracks the new framing.
`SKILL.md` and `agents/openai.yaml` are byte-exact copies of the new pin.
`ACCESS.md` ports the new frontmatter and opening paragraph while keeping the
on-demand context, experimental-use note and qualified `matty:retro`,
`matty:to-spec`, `matty:to-tickets` and `matty:implement-spec` links. Its
prerequisites, dependencies, nine-skill procedure closure and rejected plugin
exports are unchanged. The Matty update probe now checks `ea`.

Removing the `matty:chief-of-staff` qualified skill and native binding breaks
existing invocations, so this compatibility change warrants 6.0.0. Matty still
contains 36 skills. MIT notices and all unrelated Matty resources are
preserved, and every other Pack retains its version and content.

## Verification

```sh
./scripts/test.sh
./scripts/validate.sh /path/to/clean-baseline --json
python3 -B scripts/probes/matty-update.py --upstream /path/to/mattpocock-skills
```

All 78 tooling tests pass. Validation against a clean `2b2e314` baseline
reports `valid`, and only Matty's version changes. From a committed candidate,
with a clean checkout of the pinned origin, the probe passes on both surfaces
with Packy v0.2.40: 108 original files match in bytes and modes, all 36 native
and on-demand trees match, the ea closure and retained access hold, ea exports
are rejected, software-factory exports to Claude only, and cleanup completes.

The probe neither executes workflows nor establishes client loading or
model-backed success. Commit, push, snapshot publication, and installed-skill
updates remain separate operations.

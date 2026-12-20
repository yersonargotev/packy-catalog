# Argote 5.6.1 upstream update

Argote moves from 5.6.0 to 5.6.1 and pins
[`mattpocock/skills@6634aff3416b6cd9cc6ac825ab68349096ff35eb`](https://github.com/mattpocock/skills/commit/6634aff3416b6cd9cc6ac825ab68349096ff35eb),
previously `84fdeffd12f2ee307994d1eb6feb48173b6e0502`. The redundant `revision` label, which repeated the old
commit, is dropped. This is a contract migration: the only origin-linked
resource, `issue-delivery`, is an `adapted` copy of `skills/engineering/implement`,
so its update falls outside the README's closed upstream-refresh allowance.

## Reviewed changes

Upstream is 200 commits ahead. Within the declared origin path
`skills/engineering/implement`, only `SKILL.md` changes (six commits); its
`agents/openai.yaml` and the repository `LICENSE` are unchanged, so
`references/LICENSE-matt-pocock` still matches byte-for-byte. Upstream's latest
release tag, `v1.3.2`, predates both the previous Matty pin and these changes,
so the pin follows `main` as before.

The vendored `implement` procedure now:

- fetches a passed ticket reference and its spec, states its title, and asks
  when the reference is ambiguous;
- calls the Skill tool with `tdd` and `code-review` instead of naming slash
  calls;
- commits before `code-review`, reviews all commits made in the session, and
  commits fixes on top.

`references/implement.md` carries the new instruction body verbatim and links
the new pin.

## Preserved adaptation

Issue Delivery's implementation gate already committed an exact candidate
before review, so upstream now agrees with its ordering. The gate keeps its
stricter sequence: the qualified starting commit is the review's fixed point,
every repair is a new candidate commit, and full-suite, review and manual
evidence bind to the exact SHA. Its opening paragraph now names the issue
fetched during qualification as the ticket reference and maps the Skill-tool
calls to `/tdd` and `/code-review`.

The on-demand `ACCESS.md` extends its mapping to the Skill-tool wording, so
both calls still resolve to the prepared `matty:tdd` and `matty:code-review`
entries. Bindings, the Codex-only availability, access dependencies and
prerequisites are unchanged. No Argote resource is added or removed, and the
other skills do not depend on the origin.

A refined vendored procedure with an unchanged contract warrants a patch
version. Every other Pack retains its version and content.

## Verification

```sh
./scripts/test.sh
./scripts/validate.sh /path/to/clean-baseline --json
python3 -B scripts/check_on_demand_coverage.py
```

All 78 tooling tests pass. Validation against a clean `2b2e314` baseline
reports `valid` with 468 fitness rows, and only Argote's version changes.
On-demand coverage passes. No skill procedure or model workflow is executed.

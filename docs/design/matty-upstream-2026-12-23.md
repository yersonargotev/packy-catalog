# Matty upstream review

Reviewed against clean catalog baseline `f8ad701` on December 23, 2026.

## Matty 6.0.1 contract migration

Matty moves from 6.0.0 to 6.0.1 and pins
[`mattpocock/skills@688f28b1fffc493a91d0d92f4a41ec1a8a853194`](https://github.com/mattpocock/skills/commit/688f28b1fffc493a91d0d92f4a41ec1a8a853194),
previously `6634aff3416b6cd9cc6ac825ab68349096ff35eb`.

`domain-modeling` gains a rule to qualify a generic noun with the concept that
owns it when it would mean two things in one context. The resource is adapted,
which places the change outside the README's closed Refresh rule. Its on-demand
entry reads the source procedure, so `ACCESS.md` is unchanged. No resource,
binding or dependency changes, so this is a patch version.

The other upstream changes are docs and a changeset outside the closure. Argote
shares this origin but keeps its pin: its adapted `implement` source is unchanged.

## Verification

- `./scripts/validate.sh <clean f8ad701 checkout> --json`: `result: valid`,
  14 Packs. Only Matty's version changes.
- `./scripts/test.sh`: 78 tests OK, with the three Pack helper execution
  sentinels.
- `scripts/probes/matty-update.py`, on a disposable commit of this content
  (Packy v0.2.40): passed on Agents and Claude, 108 original files and 36 skills.

No skill procedure or model workflow is executed.

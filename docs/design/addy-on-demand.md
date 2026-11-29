# Addy: reviewed on-demand access

Part of [#159](https://github.com/yersonargotev/packy-catalog/issues/159).
Addy moves from 5.2.0 to 5.3.0. The upstream pin
(`addyosmani/agent-skills@e997ac5b9a74eab332d5e9793bb38a38c8cfdd74`) is
unchanged; this is a Catalog contract change, not an upstream refresh.

## Result

31 of the 36 Addy skills now declare `on_demand` with `skill-tree-v1`. The
five declared earlier (`browser-testing-with-devtools`, `code-simplification`,
`context-engineering`, `documentation-and-adrs`, `performance-optimization`)
are unchanged. The 26 reviewed here leave `docs/on-demand-exceptions.json`.
`a11y`, `review`, `ship`, `test` and `webperf` stay there with a
reviewed reason.

## Review findings

- **Role-bound commands stay excepted.** These five skills natively `requires`
  a custom role (`agent:...`). A `skill-tree-v1` closure admits only skill,
  asset and notice resources and does not register roles. Declaring
  `on_demand` on `test` fails complete-catalog validation with
  `unsupported on-demand dependency addy:agent:test-engineer`. Offering them
  needs a Packy change for role edges or a native contract change, both outside
  this review.
- **Claude composites get a distinct entry.** `build`, `code-simplify`,
  `constraints`, `plan`, `spec` and `using-agent-skills` use
  `claude-composite-skill` on Claude. Each reviewed `ACCESS.md` keeps the
  source frontmatter, routes to the unchanged `SKILL.md`, and links the skills
  the procedure invokes with `{{packy.access:addy:...}}`. The command skills'
  links are direct native `requires` edges, so they declare no access
  dependencies.
- **The router depends on every route.** `using-agent-skills` routes to 25
  workflow skills and declares and links all of them, as `ask-emil` does. Every
  command skill natively requires it, so each command prepares those 25 routes
  too.
- **Procedural handoffs are edges with a linked entry.** Five skills hand a
  required step to a sibling: `debugging-and-error-recovery` and
  `incremental-implementation` take test-command discovery from
  `test-driven-development`; `constraint-driven-development` Step 2 follows
  `interview-me`; `spec-driven-development` Plan, Tasks and Implement follow
  four skills; `accessibility-engineering` Phase 1 routes to
  `../frontend-ui-engineering/SKILL.md`. Each declares the siblings as
  `on_demand.dependencies` and gets a reviewed `ACCESS.md` that routes to the
  unchanged `SKILL.md` and links every dependency with
  `{{packy.access:addy:...}}`, so an on-demand reader has a path from "follow
  X" to the prepared entry. `spec-driven-development`'s entry maps each
  upstream-root path `skills/<skill>/SKILL.md`, and
  `accessibility-engineering`'s maps the `../frontend-ui-engineering/SKILL.md`
  sibling path, to the matching link.
- **Named mentions are scope boundaries.** "See X", "not for X, use Y",
  related-skill lists and conditional handoffs ("when a test fails, follow
  `debugging-and-error-recovery`") stay recommendations, as in the Emil and
  Matty reviews. The `packy-cli` skill tells the agent to request a follow-up
  skill with the initiating surface and snapshot.

All upstream skill files keep their exact bytes and modes. `using-agent-skills`
and the five handoff skills above move from `exact-copy` to `adapted` because
their trees gain `ACCESS.md`; validation rejects an additional path under
`exact-copy`. Their `SKILL.md` files and references are unchanged. The five
command skills were already adapted.

## Reviewed matrix

Both hosts use the same declaration. Prerequisites are reported as unverified
known requirements; obtaining a skill does not satisfy or run them.

| Skill | Entry | Prepared skill edges | Prerequisites | Review notes |
| --- | --- | --- | --- | --- |
| `accessibility-engineering` | `ACCESS.md` | `frontend-ui-engineering` (`on_demand.dependencies`) | Node.js with npx and network access for the pinned audit tools; browser and screen reader for manual checks; running target application URL; writable target project for remediation | Audit and remediation. Phase 1 routes new UI work to `../frontend-ui-engineering/SKILL.md`; `ACCESS.md` maps that path to the linked prepared entry. The See Also `../../agents/accessibility-auditor.md` names the native role and does not resolve on demand; the audit does not need it. |
| `api-and-interface-design` | `SKILL.md` | None | None | Design reference. The `deprecation-and-migration` mention is a recommendation. |
| `build` | `ACCESS.md` | `debugging-and-error-recovery`, `doubt-driven-development`, `incremental-implementation`, `planning-and-task-breakdown`, `spec-driven-development`, `test-driven-development`, `using-agent-skills` (native `requires`) | Git target repository with a clean baseline for autonomous mode; runnable target test and build commands; user approval of the plan before autonomous execution; writable target project | Claude composite. `ACCESS.md` links the six skills it invokes (native `requires`). `build auto` is a mode argument; telling the user to invoke `spec` stays the user's choice. |
| `ci-cd-and-automation` | `SKILL.md` | None | CI provider access; writable target repository | Pipeline construction in the target repository. Test-failure triage via `debugging-and-error-recovery` is a conditional handoff. |
| `code-review-and-quality` | `SKILL.md` | None | clean checkout of the reviewed ref with runnable tests; user approval before deleting dead code | Review with a mutation probe on a clean checkout; asks before deleting dead code. `security-and-hardening` and `performance-optimization` mentions are scope boundaries. |
| `code-simplify` | `ACCESS.md` | `code-review-and-quality`, `code-simplification`, `using-agent-skills` (native `requires`) | runnable target test and build commands; writable target project | Claude composite. `ACCESS.md` links `code-simplification` and `code-review-and-quality` (native `requires`). |
| `constraint-driven-development` | `ACCESS.md` | `interview-me` (`on_demand.dependencies`) | package manager access to install selected checkers; running target URL for accessibility and performance dimensions; user answers to the intake questions; writable target Git repository | Writes `CONSTRAINTS.md` and installs selected checkers. Step 2 follows the `interview-me` one-question discipline, linked from `ACCESS.md`. `/build`, `/test`, `/review`, `/ship` name check placement, not calls. |
| `constraints` | `ACCESS.md` | `constraint-driven-development`, `using-agent-skills` (native `requires`) | package manager access to install selected checkers; running target URL for accessibility and performance dimensions; user answers to at most four intake questions; writable target Git repository | Claude composite. `ACCESS.md` links `constraint-driven-development` (native `requires`) and maps `/constraints <sub-command>` to a request argument. |
| `debugging-and-error-recovery` | `ACCESS.md` | `test-driven-development` (`on_demand.dependencies`) | target project runtime and test commands; writable target project | Triage with the repository's own commands. Test-command discovery defers to `test-driven-development`'s Discover the Stack First section, linked from `ACCESS.md`. |
| `deprecation-and-migration` | `SKILL.md` | None | consumer usage evidence before removal; writable target project | Process guide; checks consumer usage before removal. `incremental-implementation` mention is a recommendation. |
| `doubt-driven-development` | `SKILL.md` | None | fresh-context reviewer subagent spawned from the main session; user authorization before any external cross-model CLI review | Main-session orchestration; Step 3 spawns a fresh-context reviewer and falls back to a generic subagent when a persona is absent. Cross-model CLI review only after explicit user authorization. Sibling mentions are scope boundaries. |
| `frontend-ui-engineering` | `SKILL.md` | None | writable target project | Construction skill; reports checks it could not run. |
| `git-workflow-and-versioning` | `SKILL.md` | None | writable target Git repository | Git practice in the target repository. `code-review-and-quality` and `deprecation-and-migration` pointers are conditional recommendations. |
| `idea-refine` | `SKILL.md` | None | user answers and confirmation of the final direction; writable target project when saving the one-pager | Interactive ideation; reads its in-tree frameworks and saves the one-pager after confirmation. Its script runs by path from the target project. |
| `incremental-implementation` | `ACCESS.md` | `test-driven-development` (`on_demand.dependencies`) | runnable target test and build commands; writable target Git repository | Slice, test, build and commit. Per-increment verification defers to `test-driven-development`'s Discover the Stack First section, linked from `ACCESS.md`. |
| `interview-me` | `SKILL.md` | None | user answers and explicit intent confirmation; writable target project when saving the confirmed intent | Interactive intent interview; stops its turn instead of invoking a downstream skill. |
| `observability-and-instrumentation` | `SKILL.md` | None | staging environment and telemetry backend access for verification; writable target project | Adds telemetry and runbooks; verification induces a failure in staging. Sibling mentions are scope boundaries. |
| `plan` | `ACCESS.md` | `planning-and-task-breakdown`, `using-agent-skills` (native `requires`) | user review of the plan; writable target project | Claude composite. `ACCESS.md` links `planning-and-task-breakdown` (native `requires`). |
| `planning-and-task-breakdown` | `SKILL.md` | None | user approval of the plan before implementation; writable target project | Writes `tasks/plan.md` and the task list; asks before replacing an incomplete plan. `/build` is a later consumer. |
| `security-and-hardening` | `SKILL.md` | None | target project package manager for the native dependency audit; user approval before ask-first security changes | Construction and audit guidance; ask-first changes need human approval. Sibling mentions are scope boundaries. |
| `shipping-and-launch` | `SKILL.md` | None | deployment and monitoring access for the target service | Pre-launch checklist and rollout plan; after-deploy checks need the live service. |
| `source-driven-development` | `SKILL.md` | None | web access to official documentation; writable target project | Fetches and cites official docs; the `security-and-hardening` mention splits scope. |
| `spec` | `ACCESS.md` | `spec-driven-development`, `using-agent-skills` (native `requires`) | user answers and confirmation before proceeding; writable target project | Claude composite. `ACCESS.md` links `spec-driven-development` (native `requires`). |
| `spec-driven-development` | `ACCESS.md` | `context-engineering`, `incremental-implementation`, `planning-and-task-breakdown`, `test-driven-development` (`on_demand.dependencies`) | user answers and approval at each phase gate; writable target repository | Gated workflow that stops after the spec. Plan, Tasks and Implement follow the four edges; `ACCESS.md` links each one and maps the upstream-root paths `skills/<skill>/SKILL.md` to them. |
| `test-driven-development` | `SKILL.md` | None | target project test commands; writable target project | Red-green-refactor with the target's own commands. `browser-testing-with-devtools` is a conditional recommendation. |
| `using-agent-skills` | `ACCESS.md` | 25 Addy workflow skills (`on_demand.dependencies`) | None | Router. Reviewed `ACCESS.md` links all 25 routes; choosing a skill is not invoking it. Claude composite. |

## Reviewed exceptions

| Skill | Natively required role | Review notes |
| --- | --- | --- |
| `a11y` | `accessibility-auditor` | Delegates the audit to the role and stops when it is unavailable. |
| `review` | `code-reviewer` | Requests the role for the five-axis review. |
| `ship` | `code-reviewer`, `security-auditor`, `test-engineer` | Parallel fan-out to three roles, then a go/no-go merge. |
| `test` | `test-engineer` | The body names no role, but the native closure (and the Claude composite) includes it. |
| `webperf` | `web-performance-auditor` | Delegates the audit to the role and stops when it is unavailable. |

## Verification

- `./scripts/test.sh`: 78 tests OK.
- `./scripts/validate.sh <clean main checkout> --json`: `result: valid`,
  14 Packs, 460 fitness rows; Addy is 5.3.0 with 86 files.
- `scripts/check_on_demand_coverage.py`: 194/208 declared, 14 excepted.
- A local candidate built from the committed working tree with
  `./scripts/packy.sh catalog build` prepares all 31 declared Addy skills on
  `claude` and `agents` through `./scripts/packy.sh catalog candidate ... --
  get skill addy:<skill> --surface <surface> --json` (62 retrievals). In every
  prepared root, each Markdown link and each `../`, `references/`,
  `scripts/` and `skills/` path resolves, except the informational
  `../../agents/accessibility-auditor.md` above. Rendered `ACCESS.md` links
  resolve, and every prepared source file matches its Catalog bytes.

No skill procedure or model workflow is executed.

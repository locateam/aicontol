# Sources and design influences

Reviewed on 2026-10-27. These upstream projects are references, not required dependencies or instructions automatically activated by this package. No upstream skill body is bundled. The procedures and templates here are original adaptations of common engineering practices.

| Source | Useful idea | Adaptation / deliberate limit |
|---|---|---|
| [Matt Pocock skills](https://github.com/mattpocock/skills), [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md), [grill-with-docs](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) | Clarify domain language and durable decisions; compose focused helpers | Use a bounded interview, a domain glossary and meaningful decision notes. Consolidate docs at review boundaries; do not impose continuous file rewrites or endless grilling. |
| [Superpowers](https://github.com/obra/superpowers), [verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) | Support completion claims with actual verification evidence | Tie commands/results to revisions and inspect actual output. Do not adopt mandatory TDD, delegation or a different gate process implicitly. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | Connect product specification, technical plan, implementation tasks and validation | Trace requirements through module contracts to evidence. Do not require its CLI or duplicate every artifact in a second documentation system. |
| [GSD Core](https://github.com/open-gsd/gsd-core) | Maintain resumable phase state and include user verification | Keep compact state and explicit next authorized actions. Do not assume a specific context size, autonomous mode or subagent infrastructure. |

## Gemini Deep Research brief

The project owner supplied “Полный цикл профессиональной разработки ПО”. The scope of the adaptation follows the decisions an agent needs to make during project work.

| Brief section | How AIContol uses it |
|---|---|
| 1. Discovery and MVP | [MVP steps](references/PIPELINE.md#phase-1--mvp) cover the four product risks, success and guardrails, short decision records, journey slicing, observable acceptance criteria and an initial runnable slice. |
| 2. Post-MVP work | [Stabilization](references/PIPELINE.md#phase-2--iteration-and-stabilization) covers triage, a bounded work queue, separate refactoring, review and debt. [Verification](references/VERIFICATION.md) covers UI states, usability walkthroughs, boundary values, decision tables, transitions and selecting tests by failure type. |
| 3. Release readiness | [Phase 3](references/PIPELINE.md#phase-3--pre-release-verification-reserved) preserves the readiness questions for future workflow design and handoff. |
| 4. Agent workflow | [Continuity](references/CONTINUITY.md) uses one Markdown checkpoint to carry work between hosts. The workflow scales review to risk, uses existing executable checks, preserves evidence and asks for human decisions at boundaries. Independent review is useful for high-impact work when available and authorized. |

Tool choices, committee structures, CI time budgets, line limits, legal standards and vendor statistics from the brief depend on context and are outside the reusable workflow. Machine-enforced safeguards belong to the project's CI and permissions.

## Recommended borrowing order

1. Evidence-backed completion claims and honest unverified status.
2. Domain glossary and small, useful architecture decisions.
3. Requirement-to-module-to-test traceability.
4. Durable state for handoff and context recovery.
5. Optional specialized helpers after inspecting their exact rules.

A useful future addition is a set of host-specific behavioral test harnesses. It should measure stage-boundary violations, unnecessary reapproval, missed human edits and unsupported completion claims. Add a harness only when there is a real target host and a safe evaluation environment; no placeholder orchestration framework is included now.

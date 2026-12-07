# Phase 1 — MVP

Read the current step and relevant dependency sections, not every procedure on every turn. The working agreement chooses artifact locations and review granularity. The filenames below are examples; map to existing documents. Steps define required outcomes, not a quota of files.

## Step 1 — Working agreement

**Entry:** the human requests use of this workflow, not merely a discussion or edit of it.

Explain the agent/human split, eight steps, approval boundaries, stop phrase and helper-conflict policy. Propose `PIPELINE OVERRIDE:` and ask the human to accept or replace it. Establish workspace, new/existing project, key constraints, permitted actions, language and desired module/batch size. List already known choices rather than asking again. Start with read-only inspection only where authorized.

Choose review depth by the impact of the work. For a small fix in an adopted project, a short acceptance example and the affected check can fit in one iteration. For a solo MVP, a short brief and a demonstrable core journey are enough to guide most decisions. For shared interfaces, costly migrations or sensitive behavior, record the alternatives and failure consequences, and agree on stronger evidence and who reviews it. Existing project checks and required approvals still apply.

**Output:** accepted process and phrase, scope of autonomy, working artifact locations and initial state. Reuse existing approval history when the human confirms its applicability.

**Gate:** accept the agreement and authorize discovery. No implied installation, scaffold, publication or execution of future steps. After agreement, initialize or reuse the [project state](../assets/PROJECT_STATE.md) at the agreed path. For existing work or a returning project, follow [continuity](CONTINUITY.md).

## Step 2 — Discovery and brainstorming

**Entry:** accepted step 1 or an explicit override.

Decide whether the work is a disposable experiment or the foundation for the MVP. Gather users, core task, current workaround, expected outcome, examples, inputs/outputs, constraints, sensitivity, scale, environment, budget/time and definition of success. Separate must-have behavior, optional ideas and non-goals. Offer alternatives, including simpler solutions. Investigate existing repository/documentation and authoritative sources when relevant, applying the untrusted research content rules in SKILL.md.

Keep the blitz questionnaire focused; collect independent questions together. Brainstorm with the human, then narrow. Capture unknowns with consequences and a proposed resolution point. Do not prematurely lock a stack because a tutorial uses it.

Check the assumptions that could change the decision to build:

| Risk | Question | Useful evidence |
|---|---|---|
| Value | What would make the intended user switch from their current workaround? | A real past attempt, measured cost of the workaround or observed demand |
| Usability | Can the user finish the task without the team's help? | A walkthrough of the task with a representative user or a clearly labeled proxy |
| Feasibility | Which data, integration or performance constraint could make the idea fail? | Existing evidence or a bounded experiment with a threshold and stopping point |
| Viability | Can the team operate, afford and support it within the known constraints? | A cost or support estimate and a review of material operational constraints |

Pick the highest-impact uncertainty and the cheapest useful check. Record the desired outcome, how to observe it, and any guardrail that would make a nominal success unacceptable. Reduce scope, change direction or stop if the evidence calls for it. Reuse this approach in later iterations when a new feature rests on an untested product assumption.

**Output:** a short problem brief, concrete acceptance examples, non-goals, assumptions and open decisions. A project may legitimately stop here if it is not worth pursuing.

**Gate:** approve the problem/scope and authorize technical design. If scope changes, revise this brief before downstream design.

## Step 3 — Stack, architecture and engineering policy

**Entry:** accepted brief.

Propose the least complex architecture that satisfies the brief. Compare consequential alternatives. Explain runtime/deployment, data ownership, API boundaries, resource constraints, permissions and major failure paths. Inspect licenses/maintenance/runtime compatibility where they materially affect selection. Pin exact versions when a compatible set has actually been resolved; label unresolved version choices honestly.

Define project rules: coding conventions, test loop, dependency changes, secret handling, backups/rollback, documentation language, review gates and optional helper use. Existing organizational rules remain applicable. Legal/compliance facts must come from appropriate evidence, not invented universal checklists.

Record consequential decisions with their rationale, rejected alternative and conditions for revisiting them. Use a short note for a reversible choice. For a durable boundary the project repeatedly breaks, propose a check through the existing test or lint system, such as a rule forbidding direct UI imports from the persistence layer.

**Output:** architecture/stack baseline with rationale, trade-offs, risky assumptions and policy. No production scaffolding yet. A proposed research spike belongs to step 6 unless the human explicitly allows it now.

**Gate:** approve technical baseline and authorize the documentation baseline. Approval does not authorize all future libraries, installations or deployments.

## Step 4 — Durable documentation

**Entry:** accepted technical baseline.

Create or align a compact set of project artifacts: brief, glossary, architectural decisions, working rules, action/approval history, current state and pointers to sources. Merge into existing files without overwriting unrelated instructions. Avoid copying entire chat histories, secrets or private datasets into reports.

Document what the agent may do, what requires a review, how overrides are recorded, how to resume after interruption and how to restore changed architectural files. Use Git where already available; use scoped snapshots when suitable. Do not initialize Git or create a repository unless authorized.

Consolidate earlier notes here and refresh them at review boundaries. Keep build, run and test commands, module entry points, and the most important invariants easy to find. Link to scoped rules and decisions where necessary. Reuse the project's instruction files and issue tracker where they already serve these purposes.

**Output:** navigable, internally consistent project knowledge, clear source ownership and resumable state. Optional translations are refreshed after the canonical batch, not after every edit.

**Gate:** accept the documentation baseline and authorize module/architecture prototyping.

## Step 5 — Module contracts and architectural prototypes

**Entry:** accepted baseline.

Decompose into meaningful responsibilities. For each module describe inputs/outputs, invariants, state transitions, dependencies, errors, data access, acceptance examples and likely file boundaries. Explain cross-module flows and integration seams. Use mock screens, sequence diagrams, schemas or paper prototypes as needed; mark fixtures as fixtures.

Map the user's core journey in order, then choose the smallest slice that completes it end to end. Defer work that does not change whether that journey succeeds. Give requirements observable outcomes, for example: "When a save fails, the editor keeps the draft and offers a retry." Link each important example to the interface or module that owns the outcome and the check that will verify it. Use a short contract for a small change. A UI sketch verifies presentation assumptions only.

Propose bounded feasibility questions for step 6, the order of prototype work, and the later incremental implementation plan. Separate hard dependency constraints from reorderable work. Include test strategy and human walkthroughs. The human may edit the module notes or graph directly.

**Output:** module contracts, dependency map and proposed execution plan with acceptance criteria. No automatic prototype implementation before the gate.

**Gate:** approve contracts and order, authorize the exact first prototype or named batch. Later execution-plan changes require a scoped update; do not silently reorder dependencies.

## Step 6 — Bounded feasibility prototypes, per module

**Entry:** an approved module contract and explicit scope for its feasibility work.

Resolve concrete risks with the smallest useful experiment: document extraction quality, schema integration, model/runtime compatibility, interaction feasibility or performance. Reuse evidence for established mechanisms rather than writing throwaway code for every trivial function. If a module needs no experiment, present the evidence and request a prototype waiver/acceptance rather than pretending an experiment ran.

Code here is exploratory and labelled. Work in a bounded location/branch as agreed, keep synthetic/mock inputs explicit, and avoid production data or external mutations without authorization. Install only justified dependencies within permission. Prefer one small model or representative sample when that answers the question.

**Loop:** implement experiment -> run relevant checks -> inspect output/UI -> fix where necessary -> record findings. Distinguish a successful smoke test from quality, security or scalability validation. Human edits are preserved.

**Output per module:** question, artifact, observed result, limits and keep/rework/discard recommendation. Update contracts when evidence changes an assumption; invalidate affected downstream approvals before implementation.

**Gate per module:** human accepts findings and authorizes the next prototype or explicitly named batch. When all planned prototypes are accepted/waived, present their consolidated impact and request authorization for the first step 7 increment. Earlier agreement on order is not permission to code it.

## Step 7 — Working implementation, per increment

**Entry:** approved contracts and prototype outcomes/waivers; named increment authorized.

Build a small working slice in the agreed dependency order. Demonstrate the core journey across the real boundaries the MVP requires. Identify any mocked dependencies and agree what they leave unverified. Reuse prototype code only after reviewing its fitness; do not keep mock authorization, hard-coded data or exploratory shortcuts unnoticed. Wire real boundaries progressively so integration defects surface before step 8.

Prioritize the first runnable end-to-end slice over completing every layer in isolation. For an app with persistence, prove that a representative write reaches storage and can be read back through the normal entry point. For a CLI or library, prove the equivalent through its supported interface. Keep the environment reproducible with the project's existing commands and document any fixture or configuration it needs.

**Mandatory loop:** implement a clear version -> test meaningful behavior/failure cases and inspect changed code -> render/interact with affected UI -> fix/polish if needed -> rerun affected checks. Add regression coverage for fixed defects where useful. TDD is optional unless the project explicitly selected it.

Use [verification](VERIFICATION.md) to choose checks for the behavior and risk. Preserve evidence tied to the current revision. If a required environment is unavailable, state which claims remain unverified and request a scoped decision rather than marking success.

**Output per increment:** working change, evidence, human acceptance walkthrough, known limitations and updated docs at the boundary.

**Gate per increment:** wait for human acceptance and permission for the next increment. A bug report authorizes correction in scope, not skipping ahead. After all accepted increments, request step 8 system verification.

## Step 8 — MVP verification and handoff

**Entry:** accepted increments and authorized integrated verification.

Test full user journeys across modules, configuration, relevant access controls, failure/retry/cancellation behavior, deployment/startup in the agreed test environment and restore/upgrade paths where in scope. Include realistic/independent acceptance data; synthetic self-graded examples are not enough to establish quality. For interfaces inspect representative sizes and empty/error/loading states. Recheck documentation commands where a runnable product exists.

Trace requirements to implementation and current evidence; identify missing coverage, failed checks and deferred risks. Fix integration defects within the approved repair scope, updating the affected module and checks. Contract changes reopen only affected approvals. Agree a bounded repair scope if the problem grows beyond the accepted work; do not spin through indefinite polishing.

**Output:** integrated acceptance report, reproducible run/restore instructions, known limitations, delivery contents and maintenance handoff. Keep agent-verified results, human-reviewed results and explicitly waived checks separate.

**Phase gate:** demonstrate the agreed core journey in a reproducible environment, show relevant failing-path checks and document remaining gaps. The human accepts the MVP or requests repairs. Confirm the first iteration's scope before starting phase 2. Record readiness accurately, including partial/unverified status where relevant. Deployment, pushing code, opening external PRs, publication and other external actions require their own applicable authorization.

## Transition examples

- Step 3 accepted, step 4 not authorized: ask whether to prepare the documentation baseline; do not create production code.
- Step 6 M02 accepted and "continue to M03 prototype": work on M03 prototype, not M02 production implementation.
- Step 7 M02 changes the shared session contract: reopen affected M02/M07 contracts and evidence; preserve unrelated M03 document-parser acceptance.
- A direct scoped override can waive an otherwise mandatory workflow item. Record its missing evidence and effect; do not silently rewrite history to show it passed.

# Phase 2 — Iteration and stabilization

**Entry.** A working MVP or an existing product with an accepted baseline. Choose one improvement or a small batch the human can review. The phase can repeat after release. For a contract or architecture change, use the relevant MVP design steps within the iteration and reopen affected decisions only.

1. **Triage and agree on the slice.** Keep one active slice by default and reuse the project's queue for the rest. Separate severity (impact on users, data or service) from urgency (when it needs attention). Record the symptom, expected result and acceptance checks before editing. For a defect, collect the reproduction, conditions and affected revisions where feasible. If it cannot be reproduced, record what is known and agree on investigation or a narrow fix backed by other evidence. For an improvement, choose the smallest useful outcome.
2. **Implement and verify.** Trace the behavior through the affected callers and contracts. Fix the root cause or deliver the agreed improvement. If preparatory refactoring is needed, keep it separately reviewable and run existing checks before changing behavior. Follow [verification](VERIFICATION.md), including relevant regression tests and live UI inspection. If two changes need different reviewers or test plans, split them.
3. **Review and checkpoint.** Review the actual diff for changed behavior, contract and migration impact, test coverage and complexity. Show the user the change, how to verify it, actual results and remaining defects. Record material technical debt with its consequence and revisit trigger. For recurring defects, identify why the existing check missed them and propose a targeted test or rule. Save the review outcome and exact next action in project state. Start the next iteration once its scope is authorized.

**Phase gate.** If the user wants release preparation, summarize whether the agreed critical journeys pass and whether release blockers remain. Record the human's readiness decision and remaining checks. While phase 3 is reserved, continue approved fixes here or hand off the readiness work. No release follows from accepting this phase.

# Phase 3 — Pre-release verification (reserved)

For future design, preserve the open readiness questions with the handoff: intended behavior and evidence, compatibility and architecture, security and privacy, performance and recovery, accessibility, operational ownership, and rollout and rollback. Record existing evidence and open blockers in project state if release preparation is requested. The dedicated workflow and release decision criteria are reserved. Existing testing and security obligations apply throughout phases 1 and 2. Explicitly requested checks can follow the project's own procedures within the authorized scope.

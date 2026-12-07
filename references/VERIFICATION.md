# Choose verification by behavior and risk

Use the agreed outcome and failure consequences to choose the smallest set of checks that could prove the change wrong. Define expected results from the requirement or contract before copying behavior from the implementation. Reuse existing test tools and environments.

## Select checks that match the change

| Change | Evidence to prefer |
|---|---|
| Local logic or calculation | Focused tests for the rule, including representative invalid inputs and relevant boundary values |
| API, persistence or integration | Exercise the actual public interface and the relevant dependency. Check observable results, error handling and state after failure. Use a labeled test double where the real dependency is unavailable |
| Workflow with multiple states or rules | Use a decision table for interacting rules or list allowed and disallowed transitions. Include retries, cancellations and duplicate requests where they change the outcome |
| User journey crossing several layers | Run a representative journey from the normal entry point. Keep the end-to-end check focused and verify details at the layer that owns them |
| High-impact change to data, access or shared contracts | Agree on the trusted environment, effect on existing callers and stronger evidence. Examples include a compatibility check, a restore check on disposable data or a focused review by the responsible maintainer |

For a reproducible defect, check the same triggering conditions before and after the fix when feasible. Keep a regression test if it can distinguish broken behavior from the agreed outcome. Type, lint and build checks answer different questions from behavioral checks. Run affected existing checks and let the project's CI handle broader suites at their normal gates. Record intermittent failures and their disposition. A passing rerun alone leaves the original failure unresolved.

## Inspect changed UI in use

Run the relevant path in an actual build. Check the states the path can reach:

| State | What to verify |
|---|---|
| Populated | Key content and actions work with realistic data |
| Empty | First use, no results and filtered results lead to an appropriate next action |
| Partial | Missing fields, sparse or partial results and long text remain understandable |
| Loading | Pending work has honest feedback and relevant actions stay usable or clearly unavailable |
| Error | Inputs survive where possible, the user understands what failed, and retry or recovery is available |

Include relevant viewports and keyboard interactions. Review the change against the project's components and visual rules. For a usability change, walk the task from the user's starting point and record where they hesitate, fail or need help. Label an agent walkthrough as such; observed user sessions are separate evidence. Promote a repeated problem to an automated check when it can reliably detect the regression.

## Preserve review evidence

Keep acceptance checks independent of the fix. If a change requires updating a contract or existing expectation, show the reason and the before/after behavior in review. Preserve required gates and record commands, exit status, revision and a safe evidence link or short result. Mark checks skipped, blocked or unrun explicitly. Remove secrets and private data from saved evidence.

For high-impact changes, propose review of the diff and independently derived acceptance cases before asking the human to accept the result. Use a person or a separate agent when available and authorized. If the same agent implements and reviews, report that scope accurately. Bound retry attempts and return unresolved failures with the evidence gathered.

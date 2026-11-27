# Architecture review prompts

Reusable English prompts for any software project. This directory is a prompt library: its location does not determine the review target or impose the host repository's requirements or design constraints. Each method has its own file with embedded common constraints for standalone use. Sources appear at the end of each method file. These prompts are practical adaptations, not official quotations or validated automated audit methods.

## Entry point: the review-fix loop

Copy the complete prompt from [08-review-fix-loop.md](08-review-fix-loop.md) and provide the target project, scope, and optional review methods. The current working project can be used when unambiguous; clarification is needed only when the target is unclear.

The loop is **establish a baseline → review and validate findings → apply minimal fixes → test → re-review affected behavior → finish or start another batch**. File 08 works independently or with the companion method prompts. It controls edit permissions for each phase; files 01–07 supply analytical perspectives.

- Invoking review-fix authorizes routine in-scope code and test fixes without per-fix confirmation. Merely storing or discussing the prompt does not authorize running it against another project.
- Automatically fix only confirmed defects supported by evidence. Report conditional risks and optional improvements separately; do not automatically turn them into refactoring tasks.
- Default limits are 3 fix batches and 2 unsuccessful fix attempts for the same root cause, adjustable by the user. Reaching a limit means reporting incomplete work, not declaring success or resetting the counter by renaming a finding.
- Re-review affected paths after fixes. Finish when the selected review scope is covered, confirmed defects are resolved, relevant validation passes, and no further actionable defects are found.
- Report blocked or unverified work explicitly when validation infrastructure or a product decision is missing; continue independent work where possible.
- Do not automatically deploy, push, or perform destructive operations. Any separate user authorization remains applicable.

Example invocation:

```text
Use the review-fix loop in 08-review-fix-loop.md for /path/to/target-project.
Scope: background job execution and retry recovery.
Select the relevant review lenses and apply minimal fixes for confirmed defects.
Use the default loop budget and report verification results and remaining gaps.
```

## Method files and recommended order

| File | Purpose |
| --- | --- |
| [00 Common constraints](00-common-review-constraints.md) | Evidence, scope, finding classification, and execution modes; already embedded in 01–07, so no separate execution is needed |
| [01 Invariants and safety/liveness](01-invariants-safety-liveness.md) | Invalid states, business invariants, and workflows that cannot make progress |
| [02 Concurrency and consistency](02-concurrency-consistency.md) | Concurrent interleavings, duplicate effects, and atomicity boundaries |
| [03 Failure propagation and overload](03-failure-propagation-overload.md) | Timeouts, retry amplification, resource exhaustion, and recovery |
| [04 Property-based and metamorphic tests](04-property-metamorphic-tests.md) | Tests derived from independent business properties and counterexamples |
| [05 Parnas information hiding](05-parnas-information-hiding.md) | Module boundaries and abstraction value assessed through realistic changes |
| [06 ATAM quality tradeoffs](06-atam-quality-tradeoffs.md) | Quality scenarios, targets, measurements, and costs of changes |
| [07 Axiomatic Design FR–DP](07-axiomatic-design-fr-dp.md) | Relationships between functional requirements and design parameters in a specific subsystem |
| [08 Review-fix loop](08-review-fix-loop.md) | Coordination of review, fixes, validation, and bounded iteration |

For stateful, concurrent, or asynchronous services, start with **01 → 02 → 03**, using 04 for verification during fixes. Select 05 and 06 as needed; 07 is optional. For a computation module, prioritize 01 + 04; for module boundary concerns, start with 05; for unclear quality goals, start with 06. Numbers are for navigation, not a requirement to run every method or to wait until the other files have been executed before using 08.

## Scope and execution modes

Use the target project's requirements, implementation, configuration, and supported deployment constraints as evidence. Identify the target revision and workflow or module. With only design documents, perform design-level analysis; demo code does not establish production behavior. Label uncertain requirements rather than deriving new requirements from prompt examples.

Files 01–03 and 05–07 default to read-only when used standalone. File 04 defaults to design-only, with an explicit implement-and-run-tests option. Under 08, review phases are read-only, the fix phase permits in-scope production changes, and validation permits focused test implementation and execution. Standalone defaults do not prohibit fixes authorized by the loop.

The loop does not require additional agents or process documents. One agent can perform every phase and maintain a compact finding ledger; save a report when continuity across sessions requires it. Deduplicate by root cause, preserve closed findings and their evidence, and avoid endless whole-project reviews.

## Suggested report format

Include the target revision and scope, selected methods and coverage, confirmed defects/conditional risks/optional improvements, changes, actual validation results, unresolved items, iteration counts, and stop reason. Confirmed defects require a concrete execution trace or change scenario, the violated requirement, file/line or document-section references, observable consequences, and a minimal correction. Unexecuted tests are not passing tests; uncovered scope is not reviewed scope.

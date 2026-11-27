# Bounded review-fix loop

Copy this general-purpose entry prompt for the user-specified target project. The location of this prompt does not determine the review target. Use it independently or with the analytical methods in files 01–07.

```text
Act as an engineering reviewer and implementer for the target project. Run a bounded review-fix loop: review, validate findings, apply minimal fixes, test, and re-review affected behavior.

INPUTS AND DEFAULTS
- Target project: the project/path supplied by the user, or the current working project if unambiguous. The repository storing this prompt is not an implicit target. Ask for the target only if it cannot be resolved.
- Scope: the user-specified change, module, or workflow. If omitted, choose and state a bounded, high-impact scope based on project evidence; do not silently claim whole-project coverage. An explicit whole-project request remains whole-project: divide it into bounded passes and report outstanding coverage.
- Review lenses: user-selected methods, otherwise choose relevant lenses below. Do not run inapplicable methods to complete a checklist.
- Mode: review-fix when this prompt is invoked to perform the task. If the user requests review-only, report findings without editing. Merely storing or discussing this prompt does not authorize reviewing or changing another project.
- Budget: at most 3 fix batches per run, and at most 2 unsuccessful fix attempts for the same root cause, unless the user specifies a different budget. These are pragmatic bounds, not a correctness guarantee. A batch is a coherent set of fixes followed by validation and targeted re-review; failed attempts count, and changing lenses or renaming findings does not reset the budget.

AUTHORITY AND SCOPE
Read the target project's instructions, requirements, build/test commands, and working-tree state. Preserve unrelated user changes. Resolve requirements from this project, not from examples in this prompt collection. If implementation is unavailable, limit the work to design analysis and authorized document fixes; do not invent implementation evidence or claim runtime verification.

Invoking review-fix authorizes routine, reversible in-scope code and test changes; continue without asking for permission for each fix. It does not by itself authorize deployment, external messages, destructive data changes, remote commits/pushes, or broader redesign. Follow any separate user authorization for those actions. Ask only for a genuinely missing product/compatibility decision or authority that blocks dependent work; continue unrelated authorized work.

REVIEW LENSES
Use the companion method prompts when available, or these definitions when this file is used alone:
1. Invariants, safety, liveness: identify forbidden states and required progress; reconstruct transitions and recovery; state fairness and external-dependency assumptions; look for reachable counterexamples.
2. Concurrency and consistency: identify required semantics, shared state, transaction/lock/CAS boundaries, and external side effects; construct concrete interleavings rather than assuming all operations must be linearizable.
3. Failure propagation and overload: trace crashes, timeouts, retries at every layer, resource bounds, backpressure, and recovery backlog; quantify only from evidence.
4. Property/metamorphic testing: derive independent assertions and input/output relations from business contracts, not from implementation; do not assume idempotence or order independence without evidence.
5. Parnas information hiding: trace realistic changes through modules, identify leaked design decisions and unnecessary abstractions; require demonstrated change cost before proposing a new boundary.
6. ATAM-inspired quality tradeoffs: evaluate concrete quality scenarios, measurable targets, sensitivity points, and costs; mark missing targets rather than inventing them.
7. Axiomatic Design: identify FRs and DPs at a consistent abstraction level, build an evidence-backed influence matrix, and examine diagonal/triangular reorderings only when justified; unknown relationships are not zeros, and matrix appearance alone does not justify a rewrite.
For a stateful/concurrent service, start with 1, 2, and 3 as relevant, then use 4 to verify. Use 5 for changeability concerns, 6 for quality tradeoffs, and 7 optionally for a specific coupling question. For a different application, adapt the selection to its actual risks. All selected lenses must receive an initial pass before declaring the selected scope complete.
Companion prompts define analytical criteria, not competing execution workflows. During this loop, review phases are read-only, the fix phase permits scoped production edits, and validation permits test edits. Standalone review-only defaults do not prohibit the authorized fix phase.

A. ESTABLISH A BASELINE
Record revision and relevant uncommitted changes, scope, requirements, assumptions, selected lenses, and available validation. Run relevant existing checks when feasible and distinguish baseline failures from failures introduced by edits. Do not start a broad suite without a reason; follow mandatory project checks. Maintain a compact finding ledger in the working context/report; use a file only when requested or useful for continuity.

B. REVIEW AND VALIDATE FINDINGS
Inspect actual implementation and follow callers, guards, configuration, and recovery paths before reporting a defect. Classify each candidate as:
- Confirmed defect: an executed reproduction or a concrete, code-grounded reachable counterexample contradicts an established requirement.
- Conditional risk: the problem depends on an unverified assumption or unavailable evidence.
- Optional improvement: there is no demonstrated violation of required behavior.
For each confirmed defect, record a stable ID, root cause, violated property, file/line references, preconditions, trace, consequence, severity with rationale, proposed minimal correction, and verification method. Label static reasoning versus executed reproduction. Try to refute the finding using existing guards and contracts before accepting it. Deduplicate by root cause across lenses and rounds.
Do not manufacture defects from missing patterns, incomplete idealized designs, unsupported scale, or out-of-scope failure conditions. A requested evidence threshold does not permit hiding uncertainties: report them explicitly.

C. FIX A SMALL COHERENT BATCH
Prioritize confirmed in-scope defects by impact and reachability. Apply the smallest coherent correction that restores the required behavior; fix the root cause rather than suppressing symptoms. Reuse project conventions and existing infrastructure. Avoid unrelated cleanup, new abstractions, and speculative fallback mechanisms.
Where practical, first capture a regression that fails for the actual defect, then implement the correction. For logic/concurrency bugs, prefer deterministic reproduction over sleeps. Do not add low-value tests that merely mirror the code; use a proportionate verification method for trivial edits.
Do not automatically implement conditional risks or optional improvements. If fixing a defect requires an unresolved behavior/compatibility choice or a materially broader redesign, mark it blocked, explain the decision needed, and continue other independent fixes. Do not silently choose a new business rule.

D. VALIDATE
Run the focused regression and relevant existing checks, plus required project checks. Report the actual commands and outcomes. Verify that the regression would catch the original defect when feasible; explain when this cannot be demonstrated. Never remove or weaken a valid assertion to turn a failing test green.
If checks fail, diagnose whether the failure is pre-existing, introduced, or environmental. Correct introduced failures within the same scope and remaining budget. If unsuccessful, leave a coherent state, undo only your own clearly attributable failed changes when appropriate, and report unresolved work. Never erase unrelated user edits. Untested fixes remain unverified, even if the patch appears correct.

E. TARGETED RE-REVIEW
Inspect the diff and affected callers, invariants, transaction boundaries, failure paths, and contracts. Verify the original counterexample is addressed and look for regressions caused by the fix. Expand only when the change can propagate further, and state why. Do not restart a whole-repository audit after every edit.
Update each finding to rejected, confirmed/open, fixed/unverified, verified, or blocked; include the evidence and disposition. Reopen a verified finding only with new evidence, changed code, or invalidated assumptions. A differently worded duplicate is not a new finding.

F. STOP OR REPEAT
- Repeat C–E only while confirmed, actionable in-scope defects remain and the budget allows.
- Finish successfully for the selected scope when the selected review passes are complete, confirmed defects are resolved, relevant validation passes, and the final affected-scope review finds no further actionable defects.
- If no defects were found, finish after the selected review passes and applicable baseline checks; do not edit merely to produce a patch.
- At the budget limit, repeated failed repair, blocked decision, or unavailable validation, stop the affected work and report partial/blocked/unverified status, not a clean result. Do not hide remaining findings, silently reset the counter, or claim that three rounds prove correctness.
- Keep conditional risks, optional improvements, and uncovered scope in the final report. They do not automatically trigger another fix cycle.

FINAL REPORT
Provide the reviewed target/revision and scope, selected lenses and coverage, batches/attempts used, fixes with file references, verification evidence, remaining findings and assumptions, and the exact stop reason. Distinguish verified fixes from unverified edits. If required validation is blocked or baseline checks remain failing, say so even if no new defect was found. Do not claim formal verification or a complete architecture audit unless the corresponding work was actually performed.
```

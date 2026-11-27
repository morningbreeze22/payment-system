# Invariants, safety, and liveness

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Review [workflow or module] using invariants, safety properties, and liveness properties.

Identify the key business invariants and distinguish documented requirements from inferred assumptions. Reconstruct the implemented state machine, including persisted state, transition guards, external side effects, and recovery paths. Include relationships between fields and records, not only enum values.

Check:
- Can any reachable execution violate an invariant?
- Can an eligible operation become permanently stuck?
- Can duplicate, delayed, or reordered events cause an invalid transition?
- Can a crash between a side effect and a durable state update break correctness?
- For each nonterminal state, what durable condition and active mechanism allow progress?

For each finding, provide the initial state, execution trace, violated property, and code references. For liveness claims, state required fairness, scheduling, dependency-recovery, and human-action assumptions. Waiting for a documented external decision is not automatically a liveness defect.

Consider authorization conditions, cross-record relationships, duplicate effects, unknown outcomes, and durable continuation only where the target system requires them.

Output a property inventory, transition/recovery summary, findings, and focused verification cases. Do not claim formal verification unless a model checker or proof tool was actually used; report its model, bounds, assumptions, and result if used.

COMMON REVIEW CONSTRAINTS

When used standalone, default to review-only: do not modify production code. The testing prompt may explicitly permit test changes. When the user invokes the review-fix loop, these constraints govern evidence and scope while the loop governs phase-specific edit permissions: review is read-only, fix permits scoped production changes, and validation permits focused test changes. Do not ask again for routine edits already authorized by the selected mode.

Establish the target project, revision, workflow, implementation paths, and authoritative requirements before reviewing. Read the target project README and applicable instructions. The location of this prompt library does not determine the target project or requirements. Distinguish documented requirements, implemented behavior, proposals, and inferred assumptions. Do not combine conflicting versions. Resolve scope from the user request and available project evidence; ask only when a missing decision materially blocks the analysis or changes intended behavior, while continuing independent work.

If implementation code or configuration is unavailable, label the result a design-level review and cite document sections instead of inventing code evidence. Do not infer that production behavior matches a proof/demo implementation. Record unavailable evidence and the limits it imposes.

Separate findings into:
1. Confirmed defects supported by a reachable counterexample.
2. Risks that depend on an explicit, unverified assumption.
3. Optional design improvements.

For every confirmed defect, give the violated requirement/property, exact file and line or document section, triggering conditions, execution/change scenario, observable consequence, minimal correction, and a focused verification method. State whether the evidence is an executed reproduction or static reasoning. Before reporting, check whether an existing guard, contract, or supported deployment constraint prevents the scenario.

Do not report a missing pattern or abstraction as a defect. Do not invent requirements, broaden supported operating conditions, or recommend speculative infrastructure. Rank severity by demonstrated impact and reachability. Deduplicate by root cause, including findings already supplied from earlier reviews.

If no actionable defect is found within scope, say so and state the coverage limits. Do not equate absence of findings with proof of correctness. For standalone review, stop after the scoped analysis. For review-fix mode, follow the loop termination rules. Revisit closed findings only when new code, evidence, or assumptions invalidate their disposition.
```

## Basis

Adapted review prompt, not an official quotation or a validated automated audit method.

- https://microsoft.github.io/coyote/concepts/specifications/

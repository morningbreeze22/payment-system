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

For payment workflows, consider approval validity, amount relationships, duplicate effects, unknown outcomes, and scanner/orchestrator continuation only where the selected baseline requires them.

Output a property inventory, transition/recovery summary, findings, and focused verification cases. Do not claim formal verification unless a model checker or proof tool was actually used; report its model, bounds, assumptions, and result if used.

COMMON REVIEW CONSTRAINTS

Review only; do not modify production code. A test-implementation mode, when explicitly selected for the testing prompt, permits test changes only.

Establish the repository, revision, workflow, implementation paths, and authoritative requirements/design track before reviewing. Read the repository README and applicable instructions. Distinguish documented requirements, implemented behavior, proposals, and inferred assumptions. Do not combine conflicting design tracks. If the target track is ambiguous, ask only for that missing choice while continuing independent discovery.

If implementation code or configuration is unavailable, label the result a design-level review and cite document sections instead of inventing code evidence. Do not infer that production behavior matches a proof/demo implementation. Record unavailable evidence and the limits it imposes.

Separate findings into:
1. Confirmed defects supported by a reachable counterexample.
2. Risks that depend on an explicit, unverified assumption.
3. Optional design improvements.

For every confirmed defect, give the violated requirement/property, exact file and line or document section, triggering conditions, execution/change scenario, observable consequence, minimal correction, and a focused verification method. State whether the evidence is an executed reproduction or static reasoning. Before reporting, check whether an existing guard, contract, or supported deployment constraint prevents the scenario.

Do not report a missing pattern or abstraction as a defect. Do not invent requirements, broaden supported operating conditions, or recommend speculative infrastructure. Rank severity by demonstrated impact and reachability. Deduplicate by root cause, including findings already supplied from earlier reviews.

If no actionable defect is found within scope, say so and state the coverage limits. Do not equate absence of findings with proof of correctness. Stop after the scoped analysis; revisit closed findings only when new code, evidence, or assumptions invalidate their disposition.
```

## Basis

Adapted review prompt, not an official quotation or a validated automated audit method.

- https://microsoft.github.io/coyote/concepts/specifications/

# Parnas information hiding

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Evaluate the modularity of [scope] using Parnas's information-hiding principle.

For each major module, identify the design decision it hides and the knowledge its callers must possess.

Select three realistic change scenarios grounded in requirements or project history. Trace which modules would need to change and explain why. For payment software, possible scenarios include changing provider integration, retry policy, or approval rules, but use them only if relevant to the selected baseline.

Identify leaked implementation decisions, duplicated business knowledge, and abstractions that add indirection without isolating a meaningful change. Distinguish necessary coordination from accidental coupling. A call dependency or multiple changed files alone is not evidence of poor modularity.

Recommend a boundary change only when a concrete change scenario demonstrates its benefit. Consider removing or merging abstractions as well as adding them. Explain migration cost and any newly introduced coordination.

Support findings with code references. Do not treat module count, interface count, or design-pattern usage as measures of architectural quality.

Output a module/hidden-decision table, change-impact traces, and evidence-backed minimal improvements.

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

- https://doi.org/10.1145/361598.361623

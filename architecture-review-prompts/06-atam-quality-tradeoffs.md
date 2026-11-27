# ATAM-inspired architecture evaluation

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Perform a lightweight, ATAM-inspired evaluation of [system or workflow].

Identify the most important quality goals from the available requirements. Turn them into concrete scenarios describing the stimulus source, stimulus, operating environment, affected component, expected response, and measurable acceptance criteria.

Do not invent acceptance thresholds, workload, freshness limits, recovery targets, or priorities. Mark missing targets as unresolved; perform only the analysis supported without them.

For each scenario, trace the relevant architecture and implementation. Identify risks, sensitivity points, and tradeoffs between quality attributes. Explain both what the current design already handles and what remains uncertain.

Evaluate the current design before suggesting alternatives. Explain which requirement each proposed change improves, what it costs, and which other quality attribute it may weaken. Include an evidence-gathering experiment when measurement would resolve uncertainty more cheaply than redesign.

Output prioritized scenarios, architecture evidence, tradeoffs, findings, and missing measurements/decisions. This is a scoped review inspired by ATAM, not a claim of a complete formal ATAM evaluation.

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

- https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/

# Property-based and metamorphic testing

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Identify high-value property-based and metamorphic tests for [module].

Standalone mode: [design-only (default) | implement-and-run-tests]. In design-only mode, propose tests without editing files. In implement-and-run-tests mode, implement focused tests using the existing framework and run relevant checks; do not change production code to make them pass. When used inside the review-fix loop, use design-only during review and implement-and-run-tests during validation. Production corrections belong to the loop fix phase; never weaken a valid assertion to hide a defect.

Derive properties from business requirements or an independent specification, not by restating the implementation. Reuse confirmed properties and counterexamples from earlier reviews, verifying that they apply to the current revision.

For each property specify:
- The business rule, evidence, and preconditions.
- Generated inputs or operation sequences, including validity constraints.
- An independent assertion/oracle or relationship between outputs.
- The defect class it could expose.
- How a failing example can be reproduced and minimized.

Consider duplicate delivery, replay, boundary values, and input transformations only where the business contract supports them. Do not assume commutativity, order independence, or idempotence without evidence. Do not assume operations are independent if they share a documented resource or cross-entity constraint.

Prioritize properties that expose meaningful business defects rather than implementation details. Avoid introducing a new testing framework when existing tools suffice. If this checkout contains only design documents or proof code, state what can actually be tested and avoid extrapolating to production.

Output prioritized properties, proposed or implemented tests, and exact execution results. Record commands, seeds/examples where applicable, failures, and checks not executed. Do not claim implementation or execution in design-only mode.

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

- https://www.hillelwayne.com/post/metamorphic-testing/

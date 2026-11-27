# Axiomatic Design: FR–DP matrix

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Analyze [workflow or subsystem] using Axiomatic Design, developed by Nam P. Suh at MIT.

1. Identify functional requirements (FRs): what the system must accomplish independently of implementation. Distinguish documented requirements from inferred ones.
2. Identify corresponding design parameters (DPs): implementation mechanisms or design choices used to satisfy those requirements. Keep a consistent abstraction level. Do not force one DP per FR merely to obtain a square matrix.
3. Construct an FR–DP influence matrix with FRs as rows and DPs as columns. Mark an entry as nonzero when changing that DP affects satisfaction of that FR. Support each nonzero entry with code/document evidence and a concrete change scenario. Mark uncertain relationships as unknown, not zero. Explain the evidence and scope supporting zeros. Do not equate calls or dependencies with functional coupling.
4. For a justified square matrix, determine whether it is diagonal or can be made triangular by reordering rows and columns. Show the permutations and explain the required order of adjustment. A diagonal matrix with nonzero diagonal entries represents an uncoupled design; a triangular matrix with nonzero diagonal entries represents a decoupled design. Upper versus lower triangular form depends on ordering. Classify as coupled only when the evidence supports that no such ordering exists. For a rectangular or uncertain matrix, explain why the simple classification is insufficient instead of forcing a verdict.
5. Explain the practical consequences of remaining coupling with specific change scenarios. Recommend only minimal changes addressing demonstrated costs. Do not propose broad refactoring merely to obtain a cleaner matrix.

Output FR/DP definitions, the evidence-backed matrix and any reordering, practical findings, and scope limitations. This software influence model is a review aid, not a mathematical proof of overall architectural quality. Do not hide coupling by merging everything into one FR or DP.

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

- https://web.mit.edu/2.882/www/chapter1/chapter1.htm

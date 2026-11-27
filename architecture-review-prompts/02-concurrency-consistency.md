# Concurrency and consistency

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Review the concurrency correctness of [operation or workflow].

First identify the business semantics and consistency guarantees actually required. Distinguish linearizability, serializability, and weaker sufficient guarantees. Do not assume every operation requires linearizability.

Identify shared state, transaction boundaries, isolation levels, locks, compare-and-set operations, uniqueness constraints, idempotency mechanisms, and external side effects. Verify the scope of any single-writer assumption, including recovery and alternate entry points.

Construct concrete concurrent histories involving two workers, retries, and process crashes. Check whether each history satisfies the required semantics.

Where atomic behavior is claimed, identify the candidate linearization point and explain whether it covers the entire business operation or only a local update. Do not assume database atomicity extends to an external service, or that a losing local update undoes an external effect.

For each violation, show the interleaving step by step with reads, writes, commits, and side effects. Cite relevant code and propose the smallest correction and a deterministic regression test. Distinguish a missing provider guarantee from an established violation.

Output the required guarantees, enforcement mechanisms and their scope, concurrent histories, and findings.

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

- https://jepsen.io/consistency/models

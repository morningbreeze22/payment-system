# Failure propagation and overload

Copy the following prompt and replace the scope/mode placeholders. The common review constraints are embedded so this file can be used independently.

```text
Analyze failure propagation and overload behavior in [workflow or service].

Trace the complete request and retry path, including SDK retries, application retries, message redelivery, and scheduled retries. Use actual configuration and distinguish attempts from retries.

Evaluate:
- Retry amplification across layers, distinguishing immediate fan-out from retries spread over time.
- Timeout budgets, cancellation, and work that continues after a caller times out.
- Thread, connection, and queue exhaustion.
- Backpressure, admission control, and contention with unrelated healthy work.
- Recovery behavior and backlog drain when a dependency becomes available again.
- Durable recovery after a process crash or a lost notification.

Construct a concrete failure timeline showing how a local slowdown or outage could affect otherwise healthy work. Quantify amplification and resource bounds where evidence permits; otherwise identify the missing configuration or measurement. Do not fabricate workload or capacity numbers.

Recommend only controls that address a demonstrated failure path. Do not automatically add retries, circuit breakers, queues, or fallback systems.

Output the dependency/resource map, failure timelines, findings, and targeted fault-injection or load-test proposals. Do not run disruptive tests against shared or production systems.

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

- https://sre.google/sre-book/addressing-cascading-failures/

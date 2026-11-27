# Payment Orchestration System

This repository contains the implementation baseline and supporting design material for the payment orchestration system.

## Start here

- [`modular-payment-design/`](modular-payment-design/) — 2026-10-09 design discussion: selected obligation/reservation/attempt state model, audit events, five extension categories, Spring Modulith, orchestration, durable continuation, and API intake. A separate design track; see its status and relationship to older baselines before implementation.

- [`requirment-v4.md`](requirment-v4.md) — canonical requirements baseline for the existing implementation playbooks and derived views. The separately identified modular-payment design track above is not yet incorporated into this baseline. The filename misspelling is KNOWN and kept intentionally — renaming would churn every cross-reference; revisit only at a major version.
> All `.html` artifacts below are NON-NORMATIVE explanatory snapshots, refreshed manually — where they and `requirment-v4.md` disagree, the requirement doc wins.

- [`payment-state-playground.html`](payment-state-playground.html) — animated state-model map: every state and legal transition, playable scenario stories, rule inspector.
- [`open-questions-board.html`](open-questions-board.html) — interactive tracker for all open questions (§18 + §20) with answer capture and import/export; run locally in any browser.
- [`payment-system-explained.html`](payment-system-explained.html) — interactive system guide (architecture, money model, simulator).
- [`failure-recovery-walkthrough.md`](failure-recovery-walkthrough.md) — every failure scenario with its recovery path, tiered T0 (prevented) → T4 (external reconciliation); the gap review artifact.
- [`db-schema-dictionary.md`](db-schema-dictionary.md) — conceptual dictionary of every table and column (why it exists, how it is used); derived from §2 + CA-4/CA-9/CA-10, which stay authoritative.
- [`failure-recovery-map.html`](failure-recovery-map.html) — interactive visualization of the failure/recovery catalog: filter by domain and tier, expand each scenario's recovery chain.
- [`portable-implementation-playbook/`](portable-implementation-playbook/) — **the maintained implementation playbook**: per-phase task cards, minimal-context packets, execution sequence, mechanics reference, go-live verification. This is what implementing agents load.
- [`implementation-playbook.md`](implementation-playbook.md) — ARCHIVED single-file snapshot of the playbook (frozen 2026-07-11; no longer updated — the portable package is the only maintained form; kept for one-file human reading).
- [`ops-console-proposal.md`](ops-console-proposal.md) — operations-console proposal (future work; `ops-console-proposal.html` is a superseded rendering kept for layout, `ops-console-mockup.html` is the visual mockup).
- [`docs/superpowers/specs/`](docs/superpowers/specs/) — session design specs.
- [`event-model-design/03-legacy-migration-and-delta-approval.md`](event-model-design/03-legacy-migration-and-delta-approval.md) — proposed extension for the implemented event model: lazy legacy-data migration, current-delta approval, refresh/re-entry, and event/witness integration.

## Architecture review prompts

- [`architecture-review-prompts/`](architecture-review-prompts/) — project-agnostic English prompts for correctness, concurrency, recovery, testing, modularity, quality tradeoffs, and Axiomatic Design; includes a bounded review-fix loop and method-selection guidance. This repository hosts the prompt library; it is not the implicit review target. These are review aids, not normative requirements or completed review results.

## Review provenance

The annotated requirement (`requirment-v4-annotated.md`) and the `design-review-v1…v14` round documents are **maintained locally by the design owner and intentionally excluded from this repository** (see `.gitignore`); they are available on request. The baseline's Status header in `requirment-v4.md` summarizes what those rounds hardened.

## Repository scope

Earlier requirement drafts, generated HTML copies of reviews, duplicate proposal rendering, and planning screenshots are intentionally excluded. The v4 document is the implementation baseline.

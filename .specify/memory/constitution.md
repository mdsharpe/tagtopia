# Tagtopia Constitution

## Core Principles

### I. Identity Rests on Evidence

Identity, matching and correctness claims MUST be grounded in deterministic,
inspectable evidence wherever possible. LLM output and embedded metadata are
untrusted inputs, not authorities. A model may propose or explain, but MUST
NOT be the sole basis for an irreversible action. LLM-driven automation is
permitted when explicitly enabled; this principle governs the evidence behind
claims, not whether models may be used.

### II. Mutation Is Explicit, Auditable and Recoverable

Read-only or dry-run operation is the default. Every mutation MUST be
deliberately enabled, recorded with before-and-after evidence, and covered by
a recovery path. Actions SHOULD be idempotent where practicable. Genuinely
irreversible actions require explicit maintainer acceptance.

### III. Autonomy Is Bounded and Stoppable

Automation is opt-in: enabled per capability, or globally through an explicit
all-auto mode. Each autonomous capability requires a spec defining its
eligible actions, evidence thresholds, treatment of ambiguity, evaluation
results, audit records, rollback and stop mechanism.

### IV. The Maintainer Retains Control

Tagtopia is local-first and maintainer-controlled. Library data, credentials
and configuration remain under the maintainer's control. External calls MUST
be minimal and documented, with no silent telemetry or hidden network
requests. Mandatory hosted dependencies or recurring charges require explicit
maintainer approval.

### V. Legibility Is a Safety Requirement

The maintainer MUST be able to understand what the system did and why from
reports, diffs and audit logs, without reading the code. Changes include a
human summary of intent, trade-offs and evidence; safety-critical decisions
stay explainable by the maintainer.

### VI. Intent and Behaviour Are Reconciled Explicitly

Specs state intent; code and checks are evidence of actual behaviour.
Discrepancies MUST be surfaced and resolved through reviewed spec changes.
Changes need proportionate automated verification on real-world fixtures;
matching, prompt, model or retrieval changes need versioned evaluation with
retained results.

### VII. Work Is Small, Resumable and Deliberate

Changes are divided into reviewable units that can be paused and resumed
without reconstructing lost context. Speculative infrastructure,
integrations and agent machinery are prohibited. Significant dependencies or
architectural choices require a user-serving justification.

### VIII. Design for Real Users

Tagtopia is a useful public tool for technical self-hosters, not a
demonstration artifact. Scope and polish decisions MUST serve real users;
legible evidence and practical utility matter more than appearances.

## Governance

This constitution changes only with the maintainer's explicit acceptance;
specs may refine but never silently contradict it, and conflicts stop work for
explicit resolution. Significant decisions — irreversible actions, new
autonomous capabilities, significant spec/code discrepancies, and significant
dependencies or architectural choices — require an ADR recording context,
options and rationale. Amendments follow semantic versioning
(MAJOR/MINOR/PATCH); all pull requests verify compliance. Detailed
requirements, release scope, interface choices and acceptance criteria live
in specs and ADRs.

**Version**: 1.0.0 | **Ratified**: 2027-01-01 | **Last Amended**: 2027-01-01

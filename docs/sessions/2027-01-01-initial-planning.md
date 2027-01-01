# Tagtopia: initial planning session summary and working agreements

- **Date:** 2027-01-01
- **Repository:** [mdsharpe/tagtopia](https://github.com/mdsharpe/tagtopia)
- **Historical state:** Spec Kit initialization and constitution v1.0.0 were merged. Product implementation had not yet started.

> **Status:** This is a historical planning record, not an approved feature spec or ADR. The [constitution](../../.specify/memory/constitution.md) is the authoritative statement of governance. Session agreements are inputs to future specs; approved specs and ADRs refine them and take precedence for their respective scope.

## 1. Project purpose and scope

Tagtopia, “a utopia for your music tags,” is a public, Apache-2.0, self-hosted music-collection curation bot.

It is intended to:

- Find mis-tagged albums, ambiguous releases and poor artwork.
- Explain collection-health issues and propose fixes.
- Support a digital music collection generally, not only FLAC.
- Support formats only where the toolchain can fingerprint and tag them verifiably, with FLAC first.
- Work with a collection served by Navidrome on `matt-server`.

It is not a music-recommendation system.

CD auto-ripping is a later feature, not the core project. It would follow an approved mutation workflow and include ripping to FLAC, identification through MusicBrainz/AcoustID, and filing into Navidrome.

The long-term direction is low-effort, opt-in automation, potentially including full-time operation. This remains subject to the merged constitution and capability-specific specs and ADRs. It is not permission for unaudited or unrecoverable mutation.

## 2. Agreements for the initial MVP spec

These are session agreements to carry into the first feature spec, rather than constitution principles:

- The MVP is a **read-only collection health report**.
- It must not modify library files.
- The MVP interface is **CLI-only**.
- Output must include concise human-readable terminal text and machine-readable JSON.
- Read-only or dry-run operation is the default.
- Proposed changes are expressed as reviewable diffs.
- An append-only audit log and idempotent re-runs are required.
- Any additional interface requires an ADR demonstrating that it reduces maintainer effort without weakening auditability or safe defaults.

Usability direction for the CLI:

- Automatic work stays quiet.
- `review` shows only exceptions requiring attention.
- `status` provides a short collection-health summary.
- Future `pause` and `rollback` operations should be single explicit commands.

## 3. Deterministic core and LLM boundary

The deterministic core is responsible for identity and correctness evidence:

- AcoustID fingerprints.
- MusicBrainz metadata.
- Track duration and track-count verification.
- Cover Art Archive evidence.

The optional LLM layer uses a bring-your-own key or Ollama endpoint. Its intended ambiguous-case work includes:

- Cue sheets and file-per-disc structures.
- Release resolution with explanations.
- Artwork arbitration.
- Tag normalisation to the maintainer’s taxonomy.

For the current read-only MVP, the LLM proposes and never decides. Library data, credentials and configuration remain under maintainer control. External calls must be explicit, minimal and documented, with no silent telemetry or hidden network requests.

## 4. Merged constitution

The authoritative document is [`.specify/memory/constitution.md`](../../.specify/memory/constitution.md), ratified as **version 1.0.0** through [PR #2](https://github.com/mdsharpe/tagtopia/pull/2). Earlier chat drafts and the original stock template are superseded.

Its eight principles are:

1. **Identity rests on evidence.**
   Identity, matching and correctness claims must use deterministic, inspectable evidence wherever possible. LLM output and embedded metadata are untrusted inputs. A model must not be the sole basis for an irreversible action. LLM-driven automation is explicitly permitted when enabled.

2. **Mutation is explicit, auditable and recoverable.**
   Read-only or dry-run operation is the default. Mutation must be deliberately enabled, recorded with before-and-after evidence and covered by a recovery path. Actions should be idempotent where practicable. Irreversible actions require explicit maintainer acceptance.

3. **Autonomy is bounded and stoppable.**
   Automation is opt-in per capability or through an explicit global all-auto mode. Each autonomous capability requires a spec defining eligible actions, evidence thresholds, ambiguity treatment, evaluation results, audit records, rollback and a stop mechanism.

4. **The maintainer retains control.**
   Tagtopia is local-first and maintainer-controlled. External calls must be minimal and documented. Mandatory hosted dependencies or recurring charges require explicit maintainer approval.

5. **Legibility is a safety requirement.**
   Reports, diffs and audit logs must let the maintainer understand what happened without reading all the code. Changes include a human summary of intent, trade-offs and evidence. Safety-critical decisions remain explainable by the maintainer.

6. **Intent and behaviour are reconciled explicitly.**
   Specs state intent; code and checks provide evidence of actual behaviour. Discrepancies must be surfaced and resolved through reviewed spec changes. Verification must be proportionate and use real-world fixtures. Matching, prompt, model or retrieval changes require versioned evaluation with retained results.

7. **Work is small, resumable and deliberate.**
   Changes are divided into reviewable units that can be paused and resumed. Speculative infrastructure, integrations and agent machinery are prohibited. Significant dependencies or architectural choices require user-serving justification.

8. **Design for real users.**
   Tagtopia is a useful public tool for technical self-hosters, not a demonstration artifact. Scope and polish decisions must serve real users. Legible evidence and practical utility matter more than appearances.

### Governance

- Amendments require explicit maintainer acceptance.
- Specs may refine the constitution but must not silently contradict it.
- Conflicts stop work for explicit resolution.
- Significant decisions require an ADR recording context, options and rationale. These include irreversible actions, new autonomous capabilities, significant spec/code discrepancies, and significant dependencies or architectural choices.
- Constitution amendments follow semantic versioning: MAJOR, MINOR or PATCH.
- All pull requests verify constitution compliance.
- Detailed requirements, release scope, interface choices and acceptance criteria live in specs and ADRs.

## 5. Artifact roles and change control

A key session takeaway is that the constitution is **not the final or complete expression of requirements**. It is relatively stable governing principles, not a frozen requirements catalogue.

- **Constitution:** enduring principles, cross-cutting constraints and governance.
- **Feature spec:** intended behaviour and acceptance criteria for a bounded change.
- **Plan:** technical approach derived from the spec and constitution.
- **Tasks:** execution breakdown.
- **ADR:** context, options and rationale for significant decisions.
- **Code and executable checks:** evidence of actual behaviour.

Specs are living statements of intent. Code must not silently become the specification by default. Specific tools, thresholds, release scope and interface choices belong in specs or ADRs rather than being added to the constitution.

## 6. Engineering and quality agreements

- Use small, plan-first, reviewable slices.
- Keep one concern per pull request.
- Keep the build standing.
- Require human review of every diff.
- Require a human summary before each slice merges.
- Use proportionate automated verification with representative real-world fixtures.
- Plan golden and differential matching tests against known MusicBrainz answers.
- Require versioned, retained evaluation for matching, prompt, model or retrieval changes.
- Pin model versions where reproducibility matters.
- Add zero-unintended-modification tests for the read-only MVP.
- Add OpenTelemetry metrics and per-call token/cost logging when the LLM layer is introduced.
- Do not introduce speculative MCP servers, subagents, hooks or dependencies without an accepted ADR and user-serving justification.

Recommended automation implementation patterns, to be confirmed in capability specs or ADRs, include deterministic high-confidence fixes first, shadow-mode comparison, backups, before-and-after hashes, rate limits and a kill switch.

## 7. Enumerated target capabilities and requirements

The project is aiming to address all of the following:

1. **Python implementation and comprehension.**
   Build a substantial Python project while keeping the design explainable by the maintainer.

2. **Real-world music metadata curation.**
   Handle mis-tagged albums, ambiguous releases, artwork problems, cue sheets and file-per-disc layouts.

3. **Deterministic identification.**
   Use AcoustID, MusicBrainz, duration/count checks and Cover Art Archive evidence.

4. **Optional, user-controlled AI assistance.**
   Support bring-your-own-key or Ollama inference for explicitly bounded ambiguous cases.

5. **Safe mutation and automation.**
   Provide explicit enablement, audit records, recovery, rollback and stop controls before any unattended operation.

6. **CLI and machine-readable reporting.**
   Provide concise terminal output and JSON suitable for scripting and automation.

7. **CI, containers and deployment.**
   Add GitHub Actions CI with tests, publish a Docker image to GHCR at `ghcr.io/mdsharpe/tagtopia`, and later provide a Helm chart plus a Terraform example for self-hosters.

8. **Observability.**
   Add OpenTelemetry metrics and LLM token/cost logging when relevant.

9. **Evaluation quality.**
   Create a small labelled eval set from real collection cases, with golden/differential tests and retained versioned results.

10. **Optional semantic tag normalisation.**
    Evaluate sentence-transformers embeddings as an optional aid, not as a replacement for deterministic identity checks.

11. **Public, open-source usability.**
    Make the project useful to technical self-hosters and legible to real users.

12. **Later collection ingestion.**
    Add approved mutation and then CD auto-ripping only after the earlier safety and identity foundations exist.

Every scope addition must deliver user value rather than exist only as a demonstration artifact.

## 8. Maintainer working agreements

- The maintainer is a passive consumer of implementation code day to day but an active consumer of evidence: reports, eval results, proposed diffs and audit logs.
- Never accept an ADR that the maintainer does not understand.
- Read the human summary of each slice before it merges.
- Definition of done includes the maintainer being able to explain the design.
- Use continuous micro-habits rather than fixed checkpoints, scheduled sessions or streaks.
- Keep the project flexible around daily life.
- Use specs and ADRs as the memory that allows work to resume after an absence.

## 9. Tooling and repository state

- Development is repo-first rather than organised around a separate Vibe Work Project.
- The maintainer’s laptop has an immutable OS and should not accumulate host dev tooling.
- The one-off Spec Kit setup used a cloud sandbox and ephemeral `uvx`, avoiding host installation.
- The initialization command was:

  `uvx --from specify-cli specify init --here --force --integration vibe --non-interactive --script sh`

- [PR #1](https://github.com/mdsharpe/tagtopia/pull/1) merged Spec Kit 1.5.1 initialization, `.specify/` infrastructure and nine `.vibe/skills/speckit-*` skills. It did not add product code.
- README.md, LICENSE and the root `.gitignore` were preserved during initialization.
- No `AGENTS.md` was generated initially because no feature spec or ADRs existed. Create a thin pointer version once those artifacts exist.
- [PR #2](https://github.com/mdsharpe/tagtopia/pull/2) merged constitution v1.0.0, a README Development section and workflow metadata.
- Reported verification included shell syntax checks, Python AST parsing, YAML/JSON parsing and all 22 manifest SHA-256 hashes.
- ShellCheck and Spec Kit CLI end-to-end execution were not run in the review sandbox.
- No product test suite exists yet.

## 10. Open decisions and next actions

### Open decisions

- Exact formats supported beyond the initial FLAC path.
- Report contents, JSON schema, CLI commands, output and exit-code behaviour.
- Acceptance criteria and real-world fixtures for the first feature.
- Automation category eligibility, evidence thresholds and ambiguity handling.
- Shadow-mode and evaluation criteria for enabling autonomy.
- Backup, recovery, rate-limit, rollback and kill-switch implementation details.
- Safeguards for the constitution’s explicit global all-auto mode.
- Allocation of guidance among `AGENTS.md`, specs/ADRs and `.vibe/config.toml`.
- Design of the eval harness using real collection cases.
- Any future graphical or web interface, which requires an ADR.

### Next actions

1. Run `/speckit-specify` for the bounded read-only, CLI-only MVP.
2. Put supported formats, report contents, CLI behaviour and acceptance criteria in that feature spec.
3. Review the spec with a human summary before merging it.
4. Add a thin `AGENTS.md` pointing to the constitution, specs and ADRs; keep Vibe-specific settings in `.vibe/config.toml`.
5. Design the eval harness from real collection cases.
6. Defer mutation and automation until separate specs or ADRs define their categories, thresholds, ambiguity handling, evaluation, audit, recovery and stop controls.
7. Address CI/GHCR, Helm/Terraform, OpenTelemetry, the labelled eval set and optional embeddings as later user-serving scope.

# GELA Phase 2 Decision Register v0.1

**Status:** DRAFT — FOR OWNER REVIEW — NO DECISIONS FINALIZED

**Related design:** [Phase 2 Technical Specification v0.2](PHASE_2_TECHNICAL_SPEC_v0.2.md)

**Prepared:** 2026-12-18

> This register organizes the 13 open decisions in Section 13 of the v0.2 specification. Candidate approaches are discussion material only; none is selected, approved, or final. This document does not authorize implementation, tests, commits, pushes, merges, deployment, or operational use.

## 1. Purpose and status boundaries

This register is intended to make owner review of the open design decisions explicit. Each entry identifies the question, candidate approaches for consideration, key risks, and the human decision or evidence needed before the decision can be closed.

The register does not itself resolve a decision. A decision may be marked **CLOSED** only after its owner-approved outcome, rationale, date, and any required supporting evidence are recorded. Where a decision depends on an external governance process, security review, or data-handling review, that prerequisite must be recorded separately and must not be inferred from this register.

| Activity | Status |
|---|---|
| Decision Register preparation | Authorized for documentation preparation |
| Phase 2 v0.2 content review | PASS WITH CONDITIONS, as reported by the reviewer |
| Decisions 1–13 | PENDING OWNER REVIEW |
| Threat-model review | PENDING |
| Data-handling review | PENDING |
| Independent security review | PENDING |
| Source-code implementation | NOT AUTHORIZED |
| Automated tests or test infrastructure | NOT AUTHORIZED |
| Commit / push / merge | NOT AUTHORIZED |
| Deployment or operational use | NOT AUTHORIZED |

This register records the authorization boundary stated for its preparation; it does not independently establish a person's real-world identity, office, or legal authority.

## 2. Decision register

### D1 — Initial evidence types and claims

**Question:** Which evidence types and claims, if any, may an initial prototype accept?

**Candidate approaches for owner consideration (not selected):**
- Define a very small allowlist of evidence types with bounded, testable validation requirements.
- Defer evidence acceptance until a specific use case and its threat/data-handling requirements are reviewed.
- Permit no real or sensitive evidence in an initial prototype; use synthetic examples only if later authorized.

**Risks and dependencies:** A broad or vague scope increases ambiguity, resource-exhaustion exposure, and the chance that users mistake syntactic verification for truth. A narrow allowlist may exclude useful cases. Evidence types must have defined validation, signature, freshness, and data-classification requirements.

**Human decision/evidence needed:** Owner-approved scope and examples of in-scope/out-of-scope claims; mapping of each accepted type to validation and data-handling rules.

**Status:** PENDING OWNER REVIEW.

### D2 — Verifier trust, registry governance, and offline revocation

**Question:** What makes a verifier trusted, who may approve registry changes, and how are revocations provisioned offline?

**Candidate approaches for owner consideration (not selected):**
- Establish a documented, named human approval process for registry creation and every change, with versioned snapshots and recorded digests.
- Define explicit key scopes, activation/suspension/revocation procedures, distribution controls, and a maximum acceptable snapshot age.
- If approval, integrity, or freshness cannot be established, block verification that depends on the registry.

**Risks and dependencies:** A digest identifies a snapshot but does not prove who authorized it. Offline snapshots cannot reflect later revocation. A claimed snapshot timestamp and an untrusted local clock cannot establish snapshot freshness.

**Human decision/evidence needed:** Governance owner, authorized approvers and scopes, registry change/revocation procedure, distribution and integrity mechanism, and an explicit freshness rule with its trusted basis.

**Status:** PENDING OWNER REVIEW.

### D3 — Cryptographic library and signature format

**Question:** Which maintained cryptographic library and signature format should be selected after dependency and security review?

**Candidate approaches for owner consideration (not selected):**
- Compare maintained libraries and supported signature formats against the eventual language/runtime, threat model, maintenance health, and required algorithms.
- Select only after dependency security/advisory review and independent technical review; use library APIs rather than custom cryptographic code.
- If the supported format or implementation cannot be validated, leave that verification path unsupported and fail closed.

**Risks and dependencies:** Premature selection can lock in an unsuitable or vulnerable dependency. Library support does not by itself establish correct key provisioning, payload binding, or implementation.

**Human decision/evidence needed:** Documented comparison, dependency/security review results, supported-format rationale, and explicit owner approval of the selected dependency and profile.

**Status:** PENDING OWNER REVIEW.

### D4 — Canonical serialization and digest profile

**Question:** What canonical serialization and digest algorithm/version will be used?

**Candidate approaches for owner consideration (not selected):**
- Evaluate established serialization and canonicalization profiles against deterministic encoding, duplicate-field rejection, Unicode handling, number/timestamp representation, and ecosystem support.
- Specify a versioned profile and exact digest preimage for evidence bundles and signed payloads before implementation.
- Reject unsupported algorithms and noncanonical or ambiguous inputs; do not silently normalize them.

**Risks and dependencies:** Different interpretations of the same input can produce inconsistent digests or signatures. A format name alone does not define canonical bytes, field binding, or compatibility behavior.

**Human decision/evidence needed:** Reviewed format/profile, field ordering and normalization rules, digest algorithm/version, exact bundle and signature preimages, migration/versioning policy, and owner approval.

**Status:** PENDING OWNER REVIEW.

### D5 — Local storage, access, backup, retention, deletion, and recovery

**Question:** Which local storage format and data lifecycle controls are required?

**Candidate approaches for owner consideration (not selected):**
- Define least-privilege access controls for evidence, policies, keys, and logs, and document whether evidence is processed in place or copied.
- Specify temporary-file permissions and cleanup, backup protection and recovery, retention periods, and deletion behavior before accepting real data.
- Restrict the initial prototype to synthetic/non-sensitive data until the data-handling design is separately reviewed and approved.

**Risks and dependencies:** Temporary files, backups, logs, or crash recovery can retain data beyond expected deletion. Append-only audit records may conflict with deletion obligations if they contain evidence or personal data.

**Human decision/evidence needed:** Approved data-handling design covering file access, temporary storage, backups, retention, deletion, recovery, log minimization, and any applicable legal or organizational requirements.

**Status:** PENDING OWNER REVIEW.

### D6 — Human identity, authority, independence, and key custody

**Question:** How are human identities, authority, independence, and key custody established outside the core?

**Candidate approaches for owner consideration (not selected):**
- Define an external governance process that provisions principal references, role scopes, status, validity, and key associations into a versioned local policy.
- Require the external process to establish whether reviewer and authorizer are distinct people; different keys alone are not sufficient.
- Treat missing, stale, ambiguous, suspended, or revoked authority information as indeterminate and block the dependent state.

**Risks and dependencies:** The core cannot prove real-world identity, legal authority, independence, or good faith. Collusion, coercion, false identity claims, and compromised credentials remain residual risks.

**Human decision/evidence needed:** Named governance responsibility, identity/authority verification procedure, separation-of-duties rules, key lifecycle/custody process, revocation/suspension procedure, and documented residual-risk acceptance where applicable.

**Status:** PENDING OWNER REVIEW.

### D7 — Human review and authorization scopes

**Question:** What review and authorization scopes are permitted, and who may authorize within each scope?

**Candidate approaches for owner consideration (not selected):**
- Define separate, non-overlapping reviewer and authorizer roles and explicit scopes for each.
- Prohibit an evidence submitter/assembler from satisfying the independent-review role.
- Bind each attestation to the exact evidence, policy/registry snapshots, review record, and scope; require a new attestation when any bound material changes.

**Risks and dependencies:** Broad scopes or unclear authority can turn a technical attestation into an implied operational permission. Different keys do not establish different people. This core must not create or infer attestations.

**Human decision/evidence needed:** Approved role/scope matrix, permitted decisions per scope, separation rules, validity/revocation requirements, and explicit statement that a recorded attestation is not deployment or execution permission.

**Status:** PENDING OWNER REVIEW.

### D8 — Allowed data classifications and redaction

**Question:** Which data classifications may be handled, and what must be excluded or redacted?

**Candidate approaches for owner consideration (not selected):**
- Exclude personal, classified, and otherwise sensitive evidence from the initial prototype.
- Allow an exception only after a separate data-handling design identifies lawful basis, minimization, access, storage, backup, retention, deletion, and incident requirements and receives human approval.
- Minimize or redact evidence content in reports, errors, and audit events; prefer references and digests.

**Risks and dependencies:** Local-only operation does not eliminate exposure through host access, backups, temporary files, or logs. Redaction may remove context needed for review and must be specified.

**Human decision/evidence needed:** Data classification policy, allowed/excluded data matrix, redaction/minimization rules, storage and retention controls, and review/approval by the responsible data-governance authority.

**Status:** PENDING OWNER REVIEW.

### D9 — Threat-model and independent security-review gates

**Question:** What threat-model review and independent security review are required before implementation and before any later deployment consideration?

**Candidate approaches for owner consideration (not selected):**
- Complete and approve the threat model, assumptions, data classifications, handling design, and residual-risk record before implementation is considered.
- Define independent review scope, reviewer independence, findings severity thresholds, remediation evidence, and re-review triggers before any use beyond local development.
- Treat unresolved high-impact risks or failed prerequisites as blockers; do not convert review completion into deployment approval.

**Risks and dependencies:** A review performed only after implementation may leave foundational design flaws. “Independent review” is ambiguous unless independence, scope, evidence, and acceptance criteria are defined.

**Human decision/evidence needed:** Owner-approved review gates, qualified reviewer criteria, threat-model and data-handling acceptance records, finding disposition rules, and separate authorization for any subsequent implementation or deployment step.

**Status:** PENDING OWNER REVIEW.

### D10 — Duplicate evidence, cross-bundle replay, freshness, and local history

**Question:** How should replay, duplicate submission, and freshness be defined and handled?

**Candidate approaches for owner consideration (not selected):**
- Distinguish duplicate detection from rejection: identify repeated IDs/bytes/digests, then let an explicit versioned policy decide whether reuse is permitted for a defined type, scope, and age.
- Block cross-bundle reuse by default; if reuse is permitted, require a new verification and review bound to the current bundle and policy. Never carry forward an earlier review or authorization as approval for changed inputs or scope.
- Define an evidence-type-specific freshness rule and the trustworthy time basis needed to evaluate it; without that basis, return indeterminate and block time-dependent use.
- Decide what local history/index is required to detect prior submissions. If history is missing, corrupt, or cannot be verified, do not claim replay prevention; choose an explicit fail-closed or limited-use behavior.

**Risks and dependencies:** A local index can be deleted, rolled back, or tampered with; a hash chain without an external checkpoint cannot prove completeness. Treating every duplicate as invalid may reject legitimate reuse, while allowing reuse without verified history can miss replay.

**Human decision/evidence needed:** Reuse policy by evidence type/scope, history/index storage and integrity requirements, recovery behavior when history is unavailable, freshness fields/limits, and trusted-time assumptions.

**Status:** PENDING OWNER REVIEW.

### D11 — Key/authorization validity, revocation freshness, and untrusted time

**Question:** How are key validity, revocation, and authorization expiry evaluated when local time is untrusted and no trusted timestamp is available?

**Candidate approaches for owner consideration (not selected):**
- Explicitly separate capture time, claimed signature time, local observation time, key validity, authorization validity, and revocation snapshot time.
- Do not use a self-asserted timestamp or local clock alone to prove historical validity or snapshot freshness.
- For any policy requiring a time comparison, define an accepted trusted-time basis and its provenance; if none is available or its freshness cannot be established, return indeterminate and block that time-dependent decision.
- Define how expired/not-yet-valid, revoked, suspended, and policy-stale keys or authorities are handled without an online lookup.

**Risks and dependencies:** A revocation snapshot's `revocation_snapshot_time` is itself only a claim unless independently trusted. Offline operation cannot discover revocations after snapshot creation. A stale snapshot may appear current if evaluated with a manipulated clock.

**Human decision/evidence needed:** Accepted time sources/evidence (if any), snapshot freshness and maximum-age rules, offline revocation procedure, validity semantics, and explicit owner acceptance of residual limitations. No trusted timestamp capability is presumed.

**Status:** PENDING OWNER REVIEW.

### D12 — Unsigned evidence status and reporting semantics

**Question:** What status and reporting semantics apply to unsigned evidence, and how are they kept distinct from signed evidence?

**Candidate approaches for owner consideration (not selected):**
- Make each evidence type's signature requirement explicit as required or optional.
- Require unsigned records to omit signature-only fields; reject contradictory or ambiguous signature-mode representations.
- Report digest verification and signature verification separately. An unsigned record may report `UNSIGNED` and, if its bytes match, `DIGEST_VERIFIED`, but never `SIGNATURE_VERIFIED`.
- Block unsigned evidence whenever policy requires a signature; do not silently downgrade an invalid signed record to unsigned.

**Risks and dependencies:** A single generic “verified” label can imply authenticity or truth. Optional-signature policy can be misread as equivalent assurance unless the report and downstream consumers preserve the distinction.

**Human decision/evidence needed:** Per-type signature policy, schema semantics, exact report states/field meanings, and review of how downstream readers will interpret unsigned and digest-only results.

**Status:** PENDING OWNER REVIEW.

### D13 — Audit recovery, truncation detection, sequence resets, and continuity

**Question:** How are audit recovery, truncation detection, sequence resets, and continuity checks handled?

**Candidate approaches for owner consideration (not selected):**
- Verify existing event sequence and hash links before relying on history; append stage-specific events and require successful appends and final chain verification before publishing success.
- Define trusted checkpoints or independently retained heads if detection of truncation must extend beyond the locally available chain.
- Never silently reset a sequence or claim continuity after recovery. Record an explicit new segment and report discontinuity if a verified prior head cannot be established.
- If audit append or integrity verification fails, do not publish a successful result; use a safe error channel that does not falsely claim the failure was logged.

**Risks and dependencies:** A local hash chain is tamper-evident, not immutable. Without a trusted checkpoint or independent copy, truncation or complete rewriting may be undetectable. A privileged local attacker is outside the protection claimed by this design.

**Human decision/evidence needed:** Checkpoint/anchor mechanism (if any), sequence and segment rules, recovery authorization, failure reporting, backup/retention interaction, and accepted continuity limitations.

**Status:** PENDING OWNER REVIEW.

## 3. Cross-cutting closure requirements

Before any decision is marked closed, record:

- The exact owner-selected outcome and alternatives rejected or deferred.
- Rationale, scope, assumptions, residual risks, and any conditions.
- Required supporting artifacts (for example, policy text, threat-model/data-handling review, dependency review, or external governance procedure).
- The human decision-maker's role/authority as provisioned by the applicable governance process, and the decision date.
- Any dependent decision IDs and whether they remain open.
- A decision must not be marked `CLOSED` solely because the Founder approved it if the decision requires independent security review, data-governance approval, or another designated authority. Record each required approval separately.

Closing this register's design decisions would not, by itself, authorize source-code implementation, tests, commits, pushes, merges, deployment, or operational use. Those activities require separate explicit authorization and completion of their applicable security and governance gates.

## 4. Revision history

| Version | Status | Changes |
|---|---|---|
| v0.1 | Draft; no decisions finalized | Initial register mapping all 13 Section 13 decisions to candidate approaches, risks, required human decisions/evidence, and explicit status boundaries |

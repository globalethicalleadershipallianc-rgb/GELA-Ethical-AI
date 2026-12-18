# GELA Phase 2 Technical Specification v0.2

**Status:** DRAFT — PROPOSED DESIGN — NOT IMPLEMENTED

**Implementation authorization:** NOT AUTHORIZED

**Automated tests and test infrastructure:** NOT AUTHORIZED

**Deployment:** NOT AUTHORIZED

**Review date:** 2026-12-18

> This document is a design proposal for an offline, evidence-based verification core. It does not describe existing software, establish an operational approval process, or authorize implementation, testing, deployment, or use for real decisions.

## Revision history

| Version | Status | Changes |
|---|---|---|
| v0.1 | Draft; not implemented | Initial proposed boundaries, architecture, data model, verification rules, failure behavior, audit requirements, threat model, and future acceptance criteria |
| v0.2 | Draft; not implemented | Clarifies authorization-attestation state, human identity and role limits, canonicalization and cryptographic binding requirements, time/revocation/replay semantics, audit event ordering and recovery limits, signed/unsigned evidence, data handling, and adds four open decisions |

## 1. Purpose

Define a small, offline core that can validate structured evidence records, check evidence against an explicitly provisioned verifier registry, enforce a fail-closed review gate, and record auditable events. The core must preserve the separation between technical evidence review, independent human review, and separate human authorization.

The core reports verification facts and blockers. It does not decide whether a real-world action is ethical, lawful, safe, or authorized, and it cannot authorize deployment or execution of an action.

## 2. Status and decision record

| Decision | Status |
|---|---|
| Offline, evidence-based verification core as the first technical direction | AGREED direction |
| This specification | Proposed for review |
| Source-code implementation | NOT AUTHORIZED |
| Automated tests or test infrastructure | NOT AUTHORIZED |
| AI engine, agents, autonomous decisions | Out of scope |
| External API, blockchain, payments, production deployment | Out of scope |

Agreement on the direction is not implementation approval. Implementation requires a separate, explicit owner decision after review of this specification and the open decisions below.

## 3. System boundaries

### 3.1 In scope for a future implementation

- Strict validation of locally supplied records and configuration.
- Deterministic evidence hashing and verification using explicitly provisioned local verifier keys.
- A registry that describes which verifier keys are trusted for which evidence types and time periods.
- A fail-closed gate that reports verification state and unmet requirements.
- A local, append-only-by-interface audit event log with a hash chain.
- Separate records for independent human review and a distinct human authorization attestation.
- Clear, machine-readable results that do not imply deployment approval or permission to act.

### 3.2 Explicitly out of scope

- AI models, agents, generated findings, or autonomous decision-making.
- Network access, remote evidence retrieval, external APIs, or automatic registry updates.
- Blockchain, tokens, financial transactions, payment handling, or membership services.
- Deployment, release orchestration, execution of operational actions, or control over infrastructure.
- Establishing real-world identity, legal authority, institutional legitimacy, or the truth of source material.
- Judging the ethical or political merits of a proposal.
- Providing a guarantee that a log is immutable or that a workstation is uncompromised.

### 3.3 Trust boundary

The core can establish that supplied bytes match a digest and that a signature validates under a key in the loaded registry. It cannot independently establish that the key belongs to a particular person or institution, that the registry or human-authorization policy was provisioned legitimately, or that a signed statement is true. Those trust decisions require an external, documented human governance process and are not solved by this software.

The core can enforce only the identity and role distinctions represented in its provisioned policies. Distinct keys do not prove that two keys belong to two different people. No cryptographic result alone proves human identity, legal authority, independence, or good faith.

## 4. Proposed architecture

The design is technology-agnostic. No programming language, cryptographic dependency, serialization format, storage engine, or user interface is selected by this specification.

```text
Local inputs + local policy snapshots
    |
    v
Verify existing audit-chain continuity ---- failure ----> BLOCKED; do not rely on history
    |
    v
Append review-start event ------------------ failure ----> STOP; no successful report
    |
    v
Input Validator ---- invalid/unsupported --> append rejection event; BLOCKED
    |
    v
Evidence Record Parser / Canonicalizer
    |
    +----> Verifier Registry and Human Authorization Policy
    |       (explicit local snapshots; no network updates)
    |
    v
Evidence Verifier ---- failed/unknown/indeterminate --> append result; BLOCKED
    |
    v
Review Gate ------------ unmet requirement ----------> append blocker; BLOCKED
    |
    v
Independent Human Review Attestation ----> append review event
    |
    v
Separate Human Authorization Attestation -> append authorization event
    |
    v
Append final verification report event
    |
    v
Verify event sequence and hash links; append failure or inconsistency --> no successful report
    |
    v
Verification report (never deployment approval or permission to act)
```

Audit events are appended at the stages shown and for every accepted, rejected, blocked, indeterminate, review, authorization, and failure outcome that can be recorded. Audit logging is not a final-only step.

Each component has one responsibility and communicates through versioned, validated records. A component failure, timeout, unsupported format, ambiguous result, audit failure, or policy uncertainty must not be interpreted as success.

## 5. Module responsibilities and interfaces

| Module | Responsibility | Must not do |
|---|---|---|
| Input Validator | Enforce schema, encoding, size, and type constraints before processing | Fetch data, infer missing values, or silently coerce invalid input |
| Evidence Record Parser / Canonicalizer | Parse a versioned evidence envelope and apply a reviewed canonicalization profile | Treat claims or free text as verified facts; accept ambiguous representations |
| Verifier Registry | Supply an explicitly loaded snapshot of allowed verifier keys, scopes, validity, and revocation state | Discover or trust keys dynamically |
| Human Authorization Policy | Supply locally provisioned principal identifiers, role scopes, status, validity, and policy version | Establish real-world identity or legal authority itself |
| Evidence Verifier | Recompute digests; verify signatures when required and supported; report digest and signature results separately | Claim evidence content is true because a digest or signature verifies |
| Review Gate | Evaluate required evidence and review predicates; return blockers for unmet or indeterminate predicates | Approve a real-world action, deployment, or operational permission |
| Human Review Recorder | Record an independent review attestation bound to exact digests and scope | Create a human attestation or infer identity/independence from different keys |
| Human Authorization Recorder | Record a separate human authorization attestation bound to the review and evidence digests | Treat technical verification as authorization or authorize execution automatically |
| Audit Event Writer / Verifier | Append typed, hash-linked events and verify sequence and continuity | Edit or delete prior events through the application interface; claim immutability |
| Report Renderer | Present states, evidence references, verification distinctions, limitations, and blockers | Omit warnings or describe a recorded attestation as permission to act |

### 5.1 Interface conventions

- Every persisted or exchanged object has an explicit `schema_version`.
- Reject unsupported versions, malformed encodings, invalid types, and ambiguous representations.
- Do not use permissive parsing, implicit defaults for security-relevant fields, or success-shaped fallbacks.
- Results must be deterministic for the same bytes, canonicalization profile, registry snapshot, human-authorization policy, review policy, and verifier implementation.
- Errors must identify the failed check without echoing secrets or unnecessarily exposing sensitive input.
- Evidence digest verification and signature verification must be separate result fields and separate report concepts.

## 6. Data model

The following fields define a proposed minimum. Exact serialization, canonicalization, digest, and signature profiles remain open decisions and require review before implementation.

### 6.1 Evidence record

| Field | Requirement |
|---|---|
| `schema_version` | Required supported version |
| `evidence_id` | Required identifier; unique within a bundle. Cross-bundle reuse is governed by explicit replay/freshness policy |
| `evidence_type` | Required enumerated type; unknown types fail closed |
| `subject` | Required identifier for the proposition or artifact being reviewed; no unrestricted personal data |
| `claim` | Required concise statement of what evidence is offered to support; always treated as an unverified claim |
| `content_digest` | Required digest of exact evidence bytes, with an explicitly supported algorithm identifier |
| `source_description` | Required provenance description; descriptive only unless independently verified |
| `captured_at` | Optional unless required by the evidence-type policy; if present, timestamp with timezone, treated as a claim unless trusted timestamp evidence is separately accepted |
| `submitted_by` | Required principal or key reference for accountability; does not establish identity by itself |
| `signature_mode` | Required policy-compatible value, such as `SIGNED` or `UNSIGNED`; exact enum is to be fixed in schema design |
| `verifier_key_id` | Required only when `signature_mode` is `SIGNED`; absent for `UNSIGNED` |
| `signature_algorithm` | Required when `signature_mode` is `SIGNED`; must match an explicitly supported allowlist |
| `signature` | Required when `signature_mode` is `SIGNED`; never silently ignored if malformed or unsupported |

The evidence-type policy must explicitly declare whether signatures are required or optional. If a signature is required, `UNSIGNED` evidence is rejected or blocked. If a signature is optional, `UNSIGNED` evidence may be evaluated only under an explicit policy and must never be reported as signature-verified. If `signature_mode` is `SIGNED`, the key identifier, algorithm, and signature are all mandatory and must be verified even when policy permits unsigned evidence. Signature fields on an `UNSIGNED` record are rejected; they must not be silently discarded.

Reports must distinguish at least:

- `DIGEST_VERIFIED`: exact supplied bytes match the declared digest; this says nothing about truth.
- `SIGNATURE_VERIFIED`: the signature verifies over the specified canonical signed payload under a currently acceptable registry key.
- `UNSIGNED`: no signature verification was performed; this is not equivalent to `SIGNATURE_VERIFIED`.
- `BLOCKED`: required checks failed, were unavailable, or could not be determined.

Evidence bytes are provided locally. The core does not retrieve a URL or treat a URL as evidence content. Personal, classified, and otherwise sensitive evidence is excluded from the initial prototype unless a separately reviewed and approved data-handling design permits it.

### 6.2 Canonical representation and cryptographic binding

Before implementation, a canonical serialization profile must be selected and documented. It must define:

- Accepted serialization format and profile version.
- Deterministic field ordering, character encoding, Unicode normalization, number representation, timestamp format, and treatment of absent, null, and default-valued fields.
- Rejection behavior for duplicate keys, unknown security-relevant fields, invalid Unicode, noncanonical encodings, and ambiguous representations.
- The exact evidence-bundle digest preimage: canonical metadata plus each evidence item's exact byte digest, stable item identity, type, and ordering rules.
- The exact signed payload and fields bound by a signature, including the evidence bytes digest and all security-relevant metadata, signer key identifier, evidence type, subject, capture-time claim when present, canonicalization profile, and schema version.
- How registry snapshot digest, policy version/digest, scope, review record, and authorization attestation are bound into their respective records. Changing any bound field invalidates the associated verification or attestation.
- Explicit allowlists and version identifiers for digest and signature algorithms; unsupported or ambiguous algorithms fail closed.

No specific serialization format, algorithm, or cryptographic library is selected in v0.2. These remain owner-review decisions. Use maintained, reviewed cryptographic libraries; do not implement custom cryptography.

### 6.3 Verifier registry entry

| Field | Requirement |
|---|---|
| `registry_version` | Version of the complete loaded registry snapshot |
| `key_id` | Stable, unique key identifier |
| `public_key` | Public verification key in a supported encoding |
| `allowed_evidence_types` | Explicit allowlist; no wildcard trust by default |
| `valid_from`, `valid_until` | Explicit validity interval |
| `status` | `active`, `revoked`, or `suspended`; only `active` may verify |
| `policy_reference` | Human-readable reference to the rule authorizing this key's scope |
| `registry_digest` | Digest of the exact registry snapshot used in the decision |
| `revocation_snapshot_time` | Claimed creation/update time for the loaded revocation information; not trusted time by itself |

The registry is supplied as a local snapshot and its digest is recorded with each verification. Registry creation, authorization, key enrollment, revocation, secure distribution, and maximum acceptable snapshot age require a documented owner-controlled procedure before implementation. Missing or policy-stale revocation data blocks time-sensitive verification; offline status cannot establish that no later revocation exists.

### 6.4 Human authorization policy

The human authorization policy is a separately provisioned, versioned local snapshot. Its proposed entries identify a principal reference, permitted role scopes (such as independent reviewer or authorizer), status (`active`, `suspended`, or `revoked`), validity interval, key references, policy version, and policy digest.

The policy must be authorized and distributed through a documented external human governance process. The core can check that a supplied attestation maps to an active principal and allowed scope in this snapshot; it cannot establish that the principal's real-world identity or legal authority is genuine.

Reviewer and authorizer scopes must be distinct. A principal that submitted or assembled the evidence cannot satisfy the independent-review role. Distinct principals and keys are required by policy, but different keys alone do not prove different human beings. If the external process cannot establish and provision distinct people, independence is NOT VERIFIED and the gate blocks the required state.

Suspension and revocation must be reflected in the loaded policy. An offline core cannot learn of changes after snapshot creation. Missing, stale, invalid, or ambiguous human-authorization policy blocks. The policy's provisioning, freshness, trusted time, and revocation procedure remain external trust dependencies.

### 6.5 Time fields and semantics

Keep the following times distinct; none may be inferred from local file metadata:

| Time | Meaning | Trust limitation |
|---|---|---|
| Evidence capture time | When the source claims evidence was captured | A record timestamp alone does not prove when capture occurred |
| Signature creation time | When the signer claims the signature was created | A self-asserted time is not a trusted timestamp |
| Local verification observation time | Local system time when the core processed the record | Local clock may be wrong or manipulated |
| Key validity time | Registry-declared interval for key use | Evaluating historical validity requires reliable time evidence and policy |
| Human authorization validity time | Registry/policy-declared authorization interval | Expiry cannot be reliably assessed using an untrusted clock alone |

Without a trusted timestamp or trusted clock source explicitly accepted by policy, the core cannot independently establish historical signature validity, key validity at an earlier time, revocation ordering, or authorization validity at a past instant. It must report this limitation and block decisions whose policy depends on such a determination. v0.2 does not invent or provide trusted timestamp capability.

### 6.6 Verification result and states

The result records:

- `review_id`, schema version, canonicalization profile identifier, review policy version/digest.
- Evidence-bundle digest, registry snapshot digest, and human-authorization policy digest.
- Per-evidence digest and signature outcomes, verifier identifiers, and time/replay limitations.
- Overall state and machine-readable blocker codes.
- Local verification observation time, explicitly marked as untrusted local time.
- Audit event references and verified event-chain sequence/head digest.

Proposed overall states:

| State | Meaning |
|---|---|
| `BLOCKED` | One or more requirements failed, were missing, or could not be determined |
| `EVIDENCE_VERIFIED` | Required technical evidence checks passed; this is not human approval |
| `HUMAN_REVIEW_RECORDED` | A distinct human review attestation was recorded and technically validated against the loaded policy; this is not authorization |
| `HUMAN_AUTHORIZATION_ATTESTATION_RECORDED` | A separate human authorization attestation was recorded and technically validated against the loaded policy and bound digests; this does not mean deployment approval, operational permission, or authorization to execute an action |

No state means “deployment approved,” “safe,” “authorized to act,” or permission to execute. The core must not expose such a state.

### 6.7 Review and authorization attestation records

The review record must bind the reviewer attestation to the exact evidence-bundle digest, registry digest, human-authorization policy digest, review-policy version/digest, canonicalization profile, scope, limitations, and review outcome.

The authorization attestation must bind a separate human decision-maker's attestation to the exact review-record digest, evidence-bundle digest, registry and human-authorization policy digests, scope, stated decision, and validity period. A change to any bound material invalidates the association and requires fresh verification and attestations.

The reviewer and authorizer must be distinct principals under the loaded human-authorization policy and use keys assigned in that policy. Different keys alone do not prove different people. Identity, authority, role separation, and independence must be provisioned by the external documented human governance process. The core must not create, infer, or attest to a human identity or decision.

### 6.8 Replay, duplicates, and freshness

Duplicate evidence identifiers within one bundle are invalid. Repeated evidence bytes or the same evidence digest in another bundle must be detected and reported as a duplicate/replay condition. Cross-bundle reuse is blocked by default unless a versioned policy explicitly permits reuse, defines permitted scope and age, and requires a new review bound to the new bundle and policy. A prior review or authorization attestation must never be carried forward as approval for changed scope or changed inputs.

Evidence freshness must be an explicit, evidence-type-specific policy requirement, including a maximum age and the time field against which it is evaluated. If the required time is absent, untrusted, or cannot be evaluated, the freshness result is indeterminate and the gate blocks. No general freshness duration is set in v0.2.

## 7. Verification rules

1. Verify existing audit-chain continuity before relying on its history or starting a review.
2. Validate input structure, resource limits, schema, and signature-mode semantics before processing evidence.
3. Load explicit registry, human-authorization policy, and review-policy snapshots; record their digests. Missing, invalid, unsupported, or policy-stale snapshots block.
4. Recompute the digest from the exact supplied evidence bytes and canonical metadata. Missing or unsupported algorithm, digest mismatch, or noncanonical representation blocks.
5. Apply the evidence-type policy. If signatures are required, require a valid supported signature over the exact canonical signed payload. If signatures are not required, report unsigned and digest outcomes separately; never label unsigned evidence signature-verified.
6. Resolve signer key by exact `key_id`. Unknown, inactive, suspended, revoked, expired, not-yet-valid, or out-of-scope keys block when signature verification is required. If validity time cannot be trusted, historical validity is indeterminate and blocks time-dependent claims.
7. Check revocation snapshot status and freshness. A missing, stale, or unverifiable offline revocation snapshot blocks; do not imply no later revocation exists.
8. Apply duplicate, replay, and evidence freshness rules from the explicit versioned policy. Missing or indeterminate rules block.
9. Require the evidence type's configured verifier checks. No applicable verifier, conflicting verifier results, or an indeterminate result blocks.
10. Evaluate the versioned review policy. A missing policy, unsupported policy version, or unmet requirement blocks.
11. Record technical evidence verification separately from independent human review and authorization attestation.
12. Validate human attestations only against the loaded human-authorization policy. Require the policy-defined distinct reviewer/authorizer principals and roles; separate keys alone are insufficient evidence of separate people.
13. Require independent human review and separate human authorization attestation for any future consequential use. Neither technical verification nor AI output can substitute for either record.
14. Bind all results and attestations to exact canonical digests of inputs, bytes, registry, human-authorization policy, review policy, scope, and records. Any relevant change requires re-verification and new attestations.
15. Append audit events at each required processing stage. If append or chain verification fails, stop and do not issue a successful final report.
16. Return blockers explicitly. Never convert an exception, missing field, timeout, unsupported case, uncertain time, or stale policy into a pass.

The verifier's result is about conformance to specified checks, not the truth, completeness, legality, freshness beyond policy, or ethical adequacy of the evidence.

## 8. Failure behavior

| Condition | Required behavior |
|---|---|
| Malformed, ambiguous, unsupported, or oversized input | Reject input; append a safe rejection event if the audit writer is available |
| Evidence missing or digest mismatch | `BLOCKED`; identify the evidence reference and blocker |
| Signature required but absent, invalid, or unsupported | `BLOCKED`; never downgrade silently to unsigned |
| Unsigned evidence under a policy that disallows it | `BLOCKED` |
| Unknown, revoked, suspended, expired, not-yet-valid, or out-of-scope verifier | `BLOCKED`; no fallback trust |
| Revocation or human-authorization policy missing, stale, or invalid | `BLOCKED`; do not infer active status |
| Conflicting, unavailable, or indeterminate verifier result | `BLOCKED`; preserve the indeterminate reason |
| Duplicate identifier, replay, or freshness rule cannot be evaluated | `BLOCKED` or explicit duplicate result that blocks consequential use |
| Untrusted time required to evaluate validity, revocation ordering, or freshness | `BLOCKED`; do not substitute file timestamps |
| Reviewer and authorizer do not map to distinct provisioned principals/roles | `BLOCKED`; different keys alone do not satisfy separation |
| Authorization attestation does not bind to current review/evidence/policies/scope | `BLOCKED`; require new review and attestation |
| Existing audit history fails sequence or hash-link validation | Stop; do not rely on history or issue successful report |
| Audit event cannot be appended | Stop; no successful final result. Report the audit failure through a safe channel that does not claim it was logged |
| Unexpected internal error | Fail closed, return a non-sensitive error identifier where possible, and do not emit a pass |

Blocking a verification workflow does not imply the evidence itself is false. It means the system cannot establish that the defined requirements passed.

## 9. Audit requirements

### 9.1 Event ordering and contents

Before a new review, verify the existing event sequence and hash-link continuity. Do not rely on prior audit history if validation fails.

Append an event at each processing stage where a state change or result occurs, including:

1. Review start and loaded policy/registry snapshot digests.
2. Input accepted or rejected and schema/limit outcome.
3. Evidence digest, signature mode/result, verifier outcome, duplicate/replay, and freshness result.
4. Gate pass, blocker, or indeterminate result.
5. Human review attestation received/validated/rejected.
6. Human authorization attestation received/validated/rejected.
7. Processing, verification, or audit failure.
8. Final report prepared and its result digest.

An accepted, rejected, blocked, indeterminate, review, authorization, and failure outcome must be recorded at the appropriate stage. Do not defer all audit events until after human review or authorization.

Events should include a schema version, sequence number, event type, prior-event digest, event digest, local observation time, review identifier, relevant canonical input/registry/policy digests, actor principal/key reference where applicable, result, and blocker codes. Local observation time is untrusted unless separately established by a trusted mechanism.

### 9.2 Append, verification, and failure

The application interface must provide append operations only; it must not provide update or delete operations for prior events. Each event digest covers the canonical event representation and prior event digest. Sequence numbers must be contiguous according to the active log segment's documented continuity rules.

Before publishing a successful final report, verify the chain from the accepted starting checkpoint through the final report event, including sequence and hash-link consistency. If any append fails or the chain cannot be verified, do not publish a successful result.

### 9.3 Recovery, truncation, and limitations

A local hash chain can detect internal edits or truncation only when compared with a trusted prior head/checkpoint or independently retained copy. If the log is truncated and no trusted checkpoint exists, the core cannot prove that events are missing. Recomputing a chain after tampering does not restore trust.

Recovery must not silently reset sequence numbers or present a new chain as continuous with the old one. A new segment must be explicitly identified as a recovery/reset, linked to a verified prior head if one exists, and reported as discontinuous if continuity cannot be established. Exact checkpoint, recovery, retention, and sequence-reset policy remain open decisions.

This hash chain is **tamper-evident, not immutable**. A user with file-system or privileged administrative access could alter or truncate a local log and recompute the chain. This design does not claim protection against a privileged local attacker. Independent anchoring, protected storage, backups, and trusted timestamps are not included and require separate decisions. Reports must disclose these limitations.

Do not put secrets, private keys, payment data, identity-document contents, or unnecessary personal data in the log. Prefer stable references and digests over copying evidence into the audit stream.

## 10. Security assumptions, data handling, and threat model

### 10.1 Assets and assumptions

Assets:

- Evidence bytes and provenance metadata.
- Registry snapshot, public keys, verifier scopes, and revocation information.
- Human-authorization policy and review policy.
- Human review and authorization attestations.
- Audit event history and local configuration.

Assumptions:

- The initial prototype is local/offline and handles no personal, classified, or otherwise sensitive evidence.
- Registry, human-authorization policy, and review policy snapshots are explicitly provisioned through a documented external human process.
- The host operating system and local storage are not guaranteed secure by this core.
- Local clock values and self-asserted evidence/signature timestamps are untrusted absent separately approved trusted-time evidence.

### 10.2 Threats and proposed controls

| Threat | Proposed control | Residual limitation |
|---|---|---|
| Malformed, ambiguous, or adversarial input | Strict schema, canonicalization, bounded parsing, size/resource limits, no implicit coercion | Parser/library defects remain possible |
| Evidence substitution | Digest exact bytes; bind canonical metadata and policy/registry digests | Digest does not establish truth |
| Evidence replay or duplicate submission | Detect duplicate IDs/digests; apply explicit cross-bundle reuse and freshness policy | Policy cannot establish source truth or freshness without trustworthy time |
| Forged or out-of-scope verifier | Exact registry key, scope, status, validity, and algorithm checks | Registry provisioning and key ownership are external trust decisions |
| Registry or policy tampering | Record snapshot digests; controlled provisioning procedure | A local attacker can replace snapshot and local digest absent an external trust anchor |
| False identity or authority claim | Validate principal and scope against provisioned policy; report limits | Core cannot establish real-world identity or legal authority |
| Reviewer/authorizer collusion, coercion, or role confusion | Distinct provisioned principals and scopes; reject same principal; require external identity governance | Collusion, coercion, false identity, and distinct keys controlled by one person cannot be prevented by this core |
| Revocation or suspension after offline snapshot | Record snapshot age; block when stale or unavailable under policy | Offline core cannot learn later changes; local clock does not prove snapshot freshness |
| Authorization replay or scope expansion | Bind attestation to digests, scope, and validity; reject mismatch/expiry | Trusted time and real-world authority require external policy |
| Local-clock manipulation | Mark local time untrusted; block time-dependent decisions without trusted-time basis | No trusted timestamp capability is provided |
| Audit log alteration/truncation/reset | Sequence numbers, hash chain, prior-head checks, explicit discontinuity on recovery | Local chain is not immutable; privileged local attacker may rewrite it |
| Private-key or credential compromise | Keep private keys outside core; reviewed signing tools; provision revocation/suspension | Compromised credentials may be used before revocation reaches the local snapshot |
| Sensitive-data exposure | Exclude sensitive data initially; minimize/redact; access controls and storage policy | Local files, backups, or host may still expose data |
| Resource exhaustion | Enforce size, count, nesting, decompression, and processing limits before/during parsing; fail closed | Limits require implementation-specific review |
| Availability or audit-writer failure | Explicit blocked/error state; no success without audit append and integrity verification | Failure prevents a successful result |

### 10.3 Data-handling requirements

Before implementation, a separate data-handling design must define:

- Local file permissions and least-privilege access for evidence, policies, keys, and logs.
- Whether evidence is copied or processed in place; temporary-file creation, permissions, cleanup, and crash recovery.
- Backup contents, protection, access, retention, and recovery; backups may preserve sensitive data after local deletion.
- Retention periods and deletion procedures for evidence and derived records. Audit-log append-only behavior does not itself justify retaining sensitive evidence; minimize sensitive content in logs and document any deletion/retention conflict.
- Redaction and data minimization for reports, errors, and logs.
- Maximum input size, evidence count, nesting depth, archive/decompression limits, CPU/time limits, and safe handling of malformed files to reduce resource-exhaustion risk.
- Explicit exclusion of personal, classified, and otherwise sensitive evidence from the initial prototype unless the data-handling design is separately reviewed and approved.

These are design requirements only; no data controls have been implemented.

### 10.4 Security properties not claimed

This design does not claim cryptographic proof of a reviewer's humanity, identity, independence, legal authority, or good faith. A valid signature proves only that the corresponding private key signed the bound bytes, subject to the cryptographic implementation and key-handling assumptions.

## 11. Test plan and acceptance criteria

These are **proposed acceptance criteria for a future implementation**. Creating or running tests is not authorized by this design task.

### 11.1 Input validation and canonicalization

- Valid supported records canonicalize deterministically under a selected, versioned profile.
- Missing required fields, wrong types, malformed or ambiguous encodings, duplicate keys, invalid Unicode, oversized values, excessive nesting, and unsupported schema/profile versions are rejected.
- Semantically ambiguous values never normalize silently to a valid record.
- Invalid input never produces a verified or attestation-recorded state.
- Error output does not echo secrets or full sensitive evidence.

### 11.2 Registry, time, and evidence verification

- A valid signature from an active, in-scope, in-period registry key verifies over the exact canonical signed payload.
- Digest mismatch, invalid signature, unknown/revoked/suspended/expired key, scope mismatch, unsupported algorithm, and registry digest mismatch each block.
- Unsigned evidence under a signature-required policy blocks; permitted unsigned evidence reports digest status separately and never reports signature verification.
- Untrusted local time cannot establish historical key validity, revocation ordering, freshness, or authorization expiry.
- Missing/stale revocation snapshots block according to policy; no network request or implicit fallback occurs.
- Duplicate/replayed evidence is detected and handled by explicit policy; reuse never inherits prior review/authorization.

### 11.3 Fail-closed gate

- Missing evidence, failed checks, conflicting results, indeterminate checks, missing policy, and verifier exceptions all produce `BLOCKED`.
- Exceptions, timeouts, audit-writer failures, and chain-validation failures cannot yield a pass or success-shaped default.
- A technical evidence pass alone never yields a human-review or authorization-attestation state.

### 11.4 Human separation

- Review and authorization from the same provisioned principal are rejected even if different keys are used.
- Different principals/keys without a policy basis for distinct human identities do not establish independence.
- Authorization not bound to exact review, evidence, registry, human-authorization policy, review policy, and scope is rejected.
- Missing, expired, suspended, revoked, or out-of-scope human authority blocks; time-dependent validity with untrusted time is indeterminate and blocks.
- No AI output or technical verification result can create or satisfy a human attestation.
- Reports use `HUMAN_AUTHORIZATION_ATTESTATION_RECORDED` only to mean a technically validated, digest-bound attestation was recorded, never permission to act.

### 11.5 Audit log and recovery

- Events are appended in defined stage order, sequential, and hash-linked; valid chains verify deterministically.
- Altered, deleted, reordered, truncated, reset, or incorrectly linked events are detected when a trusted prior checkpoint permits detection; without one, the report states continuity is not established.
- Recovery never silently resets sequence numbers or claims continuity without evidence.
- A failed append or chain validation prevents a successful final report.
- Logs contain no private keys, credentials, or unnecessary sensitive evidence.
- Reports state the chain is tamper-evident, not immutable, and disclose privileged-local-attacker limitations.

### 11.6 Data protection, reproducibility, and boundaries

- Tests verify configured size/resource limits and safe rejection of malformed or oversized inputs.
- Temporary-file cleanup, file access controls, retention/deletion behavior, and backup limitations meet the separately approved data-handling design.
- Repeated verification with identical bytes, canonicalization profile, registry, human-authorization policy, review policy, and verifier version produces the same decision and blocker set.
- Tests demonstrate no outbound network, AI/model calls, blockchain calls, payment handling, or deployment side effects.
- End-to-end tests cover a valid evidence path, unsigned and signed paths, every blocked path above, audit append failures, and separation of review from authorization.

## 12. Proposed implementation sequence (not authorized)

If separately authorized after design review, the proposed sequence is:

1. Review and document the threat model, security assumptions, data classifications, data-handling requirements, and residual risks. Obtain the required owner decision before implementation.
2. Resolve and document all open design decisions in Section 13.
3. Complete design review of schemas, canonical serialization, cryptographic requirements, registry trust, time/replay semantics, audit recovery, and human-authorization boundaries.
4. Implement schema validation and deterministic evidence records, only if separately authorized.
5. Implement local registry loading and verifier adapters using reviewed cryptographic dependencies.
6. Implement fail-closed policy evaluation and explicit blocker reporting.
7. Implement distinct human review and authorization-attestation records.
8. Implement hash-linked audit events and log verification.
9. Add unit, negative, integration, and boundary tests from the approved test plan.
10. Conduct independent security review before considering any use beyond local development.

This sequence is a proposal, not permission to start any step. Implementation, tests, and deployment remain NOT AUTHORIZED until separate owner decisions are recorded.

## 13. Open decisions for review before implementation

1. Which evidence types and claims, if any, should the initial prototype accept?
2. What policy defines a “trusted verifier,” who approves registry changes, and how are revocations delivered offline?
3. Which maintained cryptographic library and signature format will be selected after dependency/security review?
4. What exact canonical serialization and digest algorithm/version will be used?
5. Which local storage format, file permissions, backup, retention, deletion, and recovery requirements apply?
6. How are human identities, authority, independence, and key custody established outside the core?
7. What is the approved set of human-review and authorization scopes, and who is authorized to authorize them?
8. What data classifications are allowed, and which data must be excluded or redacted?
9. What threat-model review and independent security review are required before implementation and before any later deployment consideration?
10. How will evidence replay, duplicate submission, and freshness be defined and handled?
11. How will key validity, revocation, and authorization expiry be evaluated when the local clock is untrusted and no trusted timestamp is available?
12. What verification status and reporting semantics will apply to unsigned evidence, and how will they remain distinct from signed evidence?
13. How will audit recovery, truncation detection, sequence resets, and continuity checks be handled?

Until these decisions are reviewed, implementation-specific interfaces and cryptographic choices remain intentionally unspecified. None is silently resolved by v0.2.

## 14. Limitations

- This is a proposed design only; no modules, interfaces, security controls, or test results described here have been implemented or verified.
- The core cannot determine whether evidence is true, complete, representative, or ethically sufficient.
- Offline operation limits freshness and prevents independent retrieval of revocation or source data.
- Registry and human-authorization policy trust, human identity, authority, independence, and key custody require external governance.
- A local append-only interface and hash chain do not provide immutable or independently witnessed audit storage and do not protect against privileged local modification.
- An untrusted local clock cannot establish historical signature validity, revocation ordering, or expiry without a separately accepted trusted-time source.
- This document is not legal advice, a security certification, deployment approval, or authorization to make consequential decisions.

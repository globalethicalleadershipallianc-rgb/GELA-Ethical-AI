# GELA Phase 2 Technical Specification v0.1

**Status:** DRAFT — PROPOSED DESIGN — NOT IMPLEMENTED

**Implementation authorization:** NOT AUTHORIZED

**Review date:** 2026-12-18

> This document is a design proposal for an offline, evidence-based verification core. It does not describe existing software, establish an operational approval process, or authorize implementation, testing, deployment, or use for real decisions.

## 1. Purpose

Define a small, offline core that can validate structured evidence records, check evidence against an explicitly provisioned verifier registry, enforce a fail-closed review gate, and record auditable events. The core must preserve the separation between technical evidence review and human authorization.

The core reports verification facts and blockers. It does not decide whether a real-world action is ethical, lawful, safe, or authorized, and it cannot authorize deployment.

## 2. Status and decision record

| Decision | Status |
|---|---|
| Offline, evidence-based verification core as the first technical direction | AGREED direction |
| This specification | Proposed for review |
| Source-code implementation | NOT AUTHORIZED |
| Automated tests or test infrastructure | NOT AUTHORIZED |
| AI engine, agents, autonomous decisions | Out of scope |
| External API, blockchain, payments, production deployment | Out of scope |

Agreement on the direction is not implementation approval. Implementation requires a separate, explicit owner decision after review of this specification.

## 3. System boundaries

### 3.1 In scope for a future implementation

- Strict validation of locally supplied records and configuration.
- Deterministic evidence hashing and verification using trusted, locally provisioned verifier keys.
- A registry that describes which verifier keys are trusted for which evidence types and time periods.
- A fail-closed gate that reports verification state and unmet requirements.
- A local, append-only-by-interface audit event log with a hash chain.
- Separate records for independent human review and human authorization.
- Clear, machine-readable results that do not imply deployment approval.

### 3.2 Explicitly out of scope

- AI models, agents, generated findings, or autonomous decision-making.
- Network access, remote evidence retrieval, external APIs, or automatic registry updates.
- Blockchain, tokens, financial transactions, payment handling, or membership services.
- Deployment, release orchestration, execution of operational actions, or control over infrastructure.
- Establishing real-world identity, legal authority, institutional legitimacy, or the truth of source material.
- Judging the ethical or political merits of a proposal.
- Providing a guarantee that a log is immutable or that a workstation is uncompromised.

### 3.3 Trust boundary

The core can establish that supplied bytes match a digest and that a signature validates under a key present in the loaded registry. It cannot independently establish that the key belongs to a particular person or institution, that the registry was provisioned legitimately, or that a signed statement is true. Those trust decisions require an external, documented human process and are not solved by this software.

## 4. Proposed architecture

The design is technology-agnostic. No programming language, cryptographic dependency, storage engine, or user interface is selected by this specification.

```text
Local input
    |
    v
Input Validator ---- invalid/unsupported ----> REJECTED / BLOCKED
    |
    v
Evidence Record Parser
    |
    +----> Verifier Registry (loaded local snapshot; no network updates)
    |
    v
Evidence Verifier ---- missing/unknown/invalid ----> BLOCKED
    |
    v
Review Gate ---- requirements unmet -------------> BLOCKED
    |
    v
Independent Human Review Record
    |
    v
Separate Human Authorization Record
    |
    v
Audit Event Writer (hash-linked local events)
    |
    v
Verification report (not deployment approval)
```

Each component has one responsibility and communicates through versioned, validated records. A component failure, timeout, unsupported format, or ambiguous result must not be interpreted as success.

## 5. Module responsibilities and interfaces

| Module | Responsibility | Must not do |
|---|---|---|
| Input Validator | Enforce schema, encoding, size, field, and type constraints before processing | Fetch data, infer missing values, or silently coerce invalid input |
| Evidence Record Parser | Parse a versioned evidence envelope and canonicalize permitted fields | Treat claims or free text as verified facts |
| Verifier Registry | Supply an explicitly loaded snapshot of allowed verifier keys, scopes, validity, and revocation state | Discover or trust keys dynamically |
| Evidence Verifier | Recompute digests; verify supported signatures and verifier scope against the loaded registry | Claim that evidence content is true merely because its signature is valid |
| Review Gate | Evaluate required evidence and review predicates; return blockers on any unmet or indeterminate predicate | Approve a real-world action or deployment |
| Human Review Recorder | Record an independent review attestation over an exact evidence-bundle digest | Create human approval or accept an AI-generated identity |
| Human Authorization Recorder | Record a separate, properly scoped human authorization that binds to the review and evidence digests | Treat technical verification as authorization |
| Audit Event Writer | Append typed events with sequence numbers and hash links | Edit or delete events through the application interface |
| Report Renderer | Present results, evidence references, limitations, and blockers | Omit warnings or describe a blocked/verified result as approved |

### 5.1 Interface conventions

- Every persisted or exchanged object has an explicit `schema_version`.
- Reject unknown required fields, unsupported versions, malformed encodings, and invalid types.
- Do not use permissive parsing, implicit defaults for security-relevant fields, or success-shaped fallbacks.
- Results must be deterministic for the same inputs, registry snapshot, policy version, and supported verifier implementation.
- Errors must identify the failed check without echoing secrets or unnecessarily exposing sensitive input.

## 6. Data model

The following fields define a proposed minimum. Exact serialization and canonicalization rules remain an implementation decision that must be reviewed before coding.

### 6.1 Evidence record

| Field | Requirement |
|---|---|
| `schema_version` | Required supported version |
| `evidence_id` | Required unique identifier within the review bundle |
| `evidence_type` | Required enumerated type; unknown types fail closed |
| `subject` | Required identifier for the proposition or artifact being reviewed; must not contain unrestricted personal data |
| `claim` | Required concise statement of what the evidence is offered to support; treated as an unverified claim |
| `content_digest` | Required digest of exact evidence bytes, including declared algorithm |
| `source_description` | Required provenance description; descriptive only unless independently verified |
| `captured_at` | Required timestamp with timezone if time-sensitive; never inferred from local file metadata |
| `submitted_by` | Required identifier or key reference; identity is not established by this field alone |
| `verifier_key_id` | Required key reference for signed evidence |
| `signature` | Required for evidence types whose verifier policy requires a signature |

Evidence bytes are provided locally. The core does not retrieve a URL or treat a URL as evidence content. Personal, classified, or otherwise sensitive records are not suitable for the initial implementation unless a separately reviewed data-handling design permits them.

### 6.2 Verifier registry entry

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

The registry is supplied as a local snapshot and its digest is recorded with each verification. Registry creation, authorization, key enrollment, revocation, and secure distribution are outside the core and must have a documented owner-controlled procedure before implementation.

### 6.3 Verification result

The result records:

- `review_id`, `schema_version`, and policy version.
- Evidence bundle digest and registry snapshot digest.
- Per-evidence outcomes and verifier identifiers.
- Overall state and machine-readable blocker codes.
- Timestamp from the local system, marked as locally observed and not a trusted timestamp.
- Audit event references.

Proposed overall states:

| State | Meaning |
|---|---|
| `BLOCKED` | One or more requirements failed, were missing, or could not be determined |
| `EVIDENCE_VERIFIED` | Required technical evidence checks passed; this is not human approval |
| `HUMAN_REVIEW_RECORDED` | A distinct human review attestation is present and valid |
| `HUMAN_AUTHORIZATION_RECORDED` | A separate human authorization is present and valid for the exact review and evidence digests |

No state means “deployment approved,” “safe,” or “authorized to act.” The core must not expose such a state.

### 6.4 Review and authorization records

The review record must bind the reviewer attestation to the exact evidence-bundle digest, registry digest, policy version, scope, limitations, and review outcome.

The authorization record must bind a separate human decision-maker's attestation to the exact review-record digest, evidence-bundle digest, scope, decision, and validity period. A change to any bound material invalidates the association and requires a new review and authorization.

The reviewer and authorizer must be distinct principals and distinct keys. A person who submitted or assembled the evidence must not satisfy the independent-review role. Identity and authority claims must be validated against a separately provisioned human authorization policy; the core cannot establish them itself.

## 7. Verification rules

1. Validate input structure and limits before parsing evidence.
2. Load one explicit registry snapshot and record its digest. Registry loading failure blocks all verification.
3. Recompute the digest from the supplied evidence bytes. A missing algorithm, digest mismatch, or unsupported algorithm blocks.
4. Resolve the signer key by exact `key_id`. Unknown, inactive, suspended, revoked, expired, not-yet-valid, or out-of-scope keys block.
5. Verify signatures only with a reviewed, maintained cryptographic implementation selected during implementation planning. Do not design or implement custom cryptography.
6. Require the evidence type's configured verifier checks. No applicable verifier, conflicting verifier results, or an indeterminate result blocks.
7. Evaluate a versioned review policy. A missing policy, unsupported policy version, or unmet requirement blocks.
8. Record technical evidence verification separately from human review and authorization.
9. Require independent human review and separate authorization for any future consequential use. Neither a technical pass nor an AI output can substitute for either record.
10. Bind review and authorization to immutable digests of the exact inputs, registry, and policy. Any change requires re-verification.
11. Record every accepted, rejected, blocked, and indeterminate processing result in the audit event stream, subject to safe error redaction.
12. Return blockers explicitly. Never convert an exception, missing field, timeout, or unsupported case into a pass.

The verifier's result is about conformance to the specified checks, not the truth, completeness, legality, or ethical adequacy of the evidence.

## 8. Failure behavior

| Condition | Required behavior |
|---|---|
| Malformed, oversized, or unsupported input | Reject input; record a safe failure event |
| Evidence missing or digest mismatch | `BLOCKED`; identify the evidence reference and blocker |
| Unknown, revoked, suspended, expired, or out-of-scope verifier | `BLOCKED`; do not attempt fallback trust |
| Invalid signature or unsupported cryptographic algorithm | `BLOCKED` |
| Conflicting, unavailable, or indeterminate verifier result | `BLOCKED`; preserve the indeterminate reason |
| Registry or policy absent, invalid, or unsupported | `BLOCKED`; no default registry or policy |
| Review and authorization use the same principal/key | `BLOCKED` |
| Authorization does not bind to current review/evidence/policy | `BLOCKED`; require new review and authorization |
| Audit event cannot be appended or hash link is inconsistent | Stop processing; do not report a successful final result |
| Clock missing or untrusted for a time-sensitive rule | `BLOCKED` for that rule; do not substitute file timestamps |
| Unexpected internal error | Fail closed, return a non-sensitive error identifier, and do not emit a pass |

Blocking a verification workflow does not imply the evidence itself is false. It means the system cannot establish that the defined requirements passed.

## 9. Audit requirements

### 9.1 Event contents

Events should include a schema version, sequence number, event type, prior-event digest, event digest, local observation time, review identifier, relevant input/registry/policy digests, actor key reference where applicable, result, and blocker codes.

Do not put secrets, private keys, payment data, identity-document contents, or unnecessary personal data in the log. Prefer stable references and digests over copying evidence into the audit stream.

### 9.2 Append-only and tamper evidence

The application interface must provide append operations only; it must not provide update or delete operations for prior events. Each event digest covers a canonical representation of the event and the previous event digest.

This hash chain is **tamper-evident, not immutable**. A user with file-system access could alter or truncate a local log and recompute the chain. Independent anchoring, access controls, protected storage, backups, and trusted timestamps are not included in this design and require separate decisions. The core must disclose this limitation in reports.

## 10. Security assumptions and threat model

### 10.1 Assets

- Evidence bytes and provenance metadata.
- Registry snapshot, public keys, and verifier scopes.
- Review policy and its version.
- Human review and authorization records.
- Audit event history and local configuration.

### 10.2 Threats and proposed controls

| Threat | Proposed control | Residual limitation |
|---|---|---|
| Malformed or adversarial input | Strict schema, size limits, safe parsers, no implicit coercion | Parser/library defects remain possible |
| Evidence substitution or replay | Content digests; bind evidence, policy, and registry digests into records | Digest does not establish truth or freshness by itself |
| Forged or out-of-scope verifier | Exact registry key, scope, status, and validity checks | Registry provisioning and key ownership are external trust decisions |
| Registry tampering | Record registry digest; distribute snapshot through a documented controlled process | Local attacker can replace both registry and local digest unless an external trust anchor exists |
| Reviewer/authorizer collusion or role confusion | Distinct principals and keys; bind separate records; reject same-key approval | Coercion, collusion, or false identity cannot be prevented by this core |
| Authorization replay or scope expansion | Bind authorization to digests, scope, and validity; reject mismatch/expiry | Trusted time and real-world authority require external policy |
| Audit log alteration/truncation | Sequence numbers and hash chain; verify chain on read | Local append-only interface is not immutable storage |
| Private-key compromise | Keep private keys outside the core; use reviewed signing tools; support registry revocation | Compromised keys may be used until revocation is provisioned |
| Host compromise or malicious administrator | Minimal privileges and documented local controls at deployment time | This specification cannot secure a compromised host |
| Sensitive data leakage | Data minimization, redaction, no network access, no secrets in logs | Local files may still be exposed by the operating system or backups |
| Availability failure | Explicit blocked/error state; preserve prior valid events | No availability guarantee; failure prevents a pass |

### 10.3 Security properties not claimed

This design does not claim cryptographic proof of a reviewer's humanity, identity, independence, legal authority, or good faith. A valid signature proves only that the corresponding private key signed the bound bytes, subject to the cryptographic implementation and key-handling assumptions.

## 11. Test plan and acceptance criteria

These are **proposed acceptance criteria for a future implementation**. Creating or running tests is not authorized by this design task.

### 11.1 Input validation

- Valid supported records parse deterministically.
- Missing required fields, wrong types, malformed encodings, unknown required fields, oversized values, and unsupported schema versions are rejected.
- Invalid input never produces a verified or authorized state.
- Error output does not echo secret values or full sensitive evidence.

### 11.2 Registry and evidence verification

- A valid signature from an active, in-scope, in-period registry key verifies.
- Digest mismatch, invalid signature, unknown/revoked/suspended/expired key, scope mismatch, unsupported algorithm, and registry digest mismatch each block.
- No network request or implicit trust fallback occurs.
- Every result records the exact registry and policy digests used.

### 11.3 Fail-closed gate

- Missing evidence, failed checks, conflicting results, indeterminate checks, missing policy, and verifier exceptions all produce `BLOCKED`.
- Exceptions and timeouts cannot yield a pass or success-shaped default.
- A technical evidence pass alone never yields a human-review or human-authorization state.

### 11.4 Human separation

- Review and authorization from the same principal or key are rejected.
- Authorization not bound to the exact review, evidence, registry, policy, or scope is rejected.
- Missing, expired, or out-of-scope human authorization blocks.
- No AI output or technical verification result can create or satisfy a human attestation.

### 11.5 Audit log

- Events are sequential and hash-linked; valid logs verify deterministically.
- Altered, deleted, reordered, truncated, or incorrectly linked events are detected when validating an existing log.
- A failed append or chain validation prevents a successful final verification result.
- Logs contain no private keys, credentials, or unnecessary sensitive evidence.
- Reports state that a local hash chain is tamper-evident, not immutable.

### 11.6 Reproducibility and boundaries

- Repeated verification with identical inputs, registry, policy, and verifier version produces the same decision and blocker set.
- Tests demonstrate no outbound network, AI/model calls, blockchain calls, payment handling, or deployment side effects.
- End-to-end tests cover a valid evidence path, every blocked path above, and separation of review from authorization.

## 12. Proposed implementation sequence (not authorized)

If separately authorized after design review:

1. Decide and document the open decisions below.
2. Implement schema validation and deterministic evidence records.
3. Implement local registry loading and verifier adapters using reviewed cryptographic dependencies.
4. Implement fail-closed policy evaluation and explicit blocker reporting.
5. Implement distinct human review and authorization records.
6. Implement hash-linked audit events and log verification.
7. Add unit, negative, integration, and boundary tests from Section 11.
8. Conduct independent security review before considering any use beyond local development.

This sequence is a proposal, not permission to start any step.

## 13. Open decisions for review before implementation

1. Which evidence types and claims, if any, should the initial prototype accept?
2. What policy defines a “trusted verifier,” who approves registry changes, and how are revocations delivered offline?
3. Which maintained cryptographic library and signature format will be selected after dependency/security review?
4. What exact canonical serialization and digest algorithm/version will be used?
5. Which local storage format, file permissions, backup, retention, and recovery requirements apply?
6. How are human identities, authority, independence, and key custody established outside the core?
7. What is the approved set of human-review and authorization scopes, and who is authorized to authorize them?
8. What data classifications are allowed, and which data must be excluded or redacted?
9. What threat-model review and independent security review are required before implementation and before any later deployment consideration?

Until these decisions are reviewed, implementation-specific interfaces and cryptographic choices remain intentionally unspecified.

## 14. Limitations

- This is a proposed design only; no modules, interfaces, security controls, or test results described here have been implemented or verified.
- The core cannot determine whether evidence is true, complete, representative, or ethically sufficient.
- Offline operation limits freshness and prevents independent retrieval of revocation or source data.
- Registry trust, human identity, authority, independence, and key custody require external governance.
- A local append-only interface and hash chain do not provide immutable or independently witnessed audit storage.
- This document is not legal advice, a security certification, deployment approval, or authorization to make consequential decisions.

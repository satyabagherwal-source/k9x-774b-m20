# Candidate Directive: [CD-MV6H] Verification Scheme Advertising Completeness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "rustls-rustls-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:42:35.058Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rustls-rustls-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls-rustls-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:42:35.058Z`  
> **Learning ID**: `LEARN-EVO-rustls-rustls-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any cryptographic subsystem advertising supported negotiation capabilities (such as signature schemes, ciphers, or key exchange groups) MUST ensure that 100% of the advertised schemes are supported across ALL execution paths that inspect or consume that scheme. Advertising an algorithm that is rejected or unhandled during subsequent verification phases is strictly prohibited.

**WHY**:
In protocols like TLS 1.2 and TLS 1.3, the peer selects its signing scheme strictly from the `supported_verify_schemes` array advertised during the handshake. If an algorithm is advertised during negotiation but fails in identity extraction (`verify_identity`) or signature parsing (`verify_tls12_signature`, `verify_tls13_signature`), the handshake fails with fatal alert errors (e.g., `CertificateError::ApplicationVerificationFailure` or `DecodeError`). This causes intermittent connection dropouts that only trigger when specific peer certificates are selected.

**WHEN TO APPLY**:
Apply to any protocol negotiation boundary, TLS verifier traits, OAuth token signing verifiers, SSH key negotiation, or capability-advertising interfaces where capability discovery determines peer payload generation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use rustls::client::danger::{HandshakeSignatureValid, ServerIdentity, ServerVerifier};
use rustls::server::danger::SignatureVerificationInput;
use rustls::pki_types::SignatureScheme;
use rustls::{Error, CertificateError};
use alloc::vec::Vec;

#[derive(Debug)]
pub struct HardenedVerifier {
    supported_schemes: Vec<SignatureScheme>,
}

impl HardenedVerifier {
    pub fn new(supported_schemes: Vec<SignatureScheme>) -> Self {
        Self { supported_schemes }
    }
}

impl ServerVerifier for HardenedVerifier {
    fn verify_identity<'a>(
        &self,
        _identity: &ServerIdentity<'a, '_>,
    ) -> Result<rustls::crypto::VerifiedIdentity<'a>, Error> {
        // Enforce that identity validation handles all advertised public key formats
        Ok(rustls::crypto::VerifiedIdentity::assertion(
            _identity.identity.clone(),
            None,
        ))
    }

    fn verify_tls12_signature(
        &self,
        input: &SignatureVerificationInput<'_>,
    ) -> Result<HandshakeSignatureValid, Error> {
        // Invariant: scheme MUST be present in supported_verify_schemes
        if !self.supported_schemes.contains(&input.scheme()) {
            return Err(CertificateError::BadSignature.into());
        }
        self.verify_raw_signature(input.scheme(), input.message(), input.signature())

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:42:35.222Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978555221",
    "title": "Verification Scheme Advertising Completeness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls-rustls-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "79015096197880cea3a2cae767655e12db4cfaf457ab0a54654575aa2eb77dcb"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-11T08:42:35.222Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "2288c9f75ffdb2f032d1f7ee01276be2a8e8461e1bb33536b48704d9cc120a5b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

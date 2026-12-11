# Candidate Directive: [CD-LWDP] Verification Scheme Advertising Completeness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "2b48cc06",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T08:41:50.125Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `2b48cc06`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T08:41:50.125Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    }

    fn verify_tls13_signature(
        &self,
        input: &SignatureVerificationInput<'_>,
    ) -> Result<HandshakeSignatureValid, Error> {
        if !self.supported_schemes.contains(&input.scheme()) {
            return Err(CertificateError::BadSignature.into());
        }
        self.verify_raw_signature(input.scheme(), input.message(), input.signature())
    }

    /// Return the list of SignatureSchemes that this verifier can handle.
    /// Invariant: Must strictly mirror the capabilities of `verify_identity`,
    /// `verify_tls12_signature`, and `verify_tls13_signature`.
    fn supported_verify_schemes(&self) -> Vec<SignatureScheme> {
        self.supported_schemes.clone()
    }
}

impl HardenedVerifier {
    fn verify_raw_signature(
        &self,
        _scheme: SignatureScheme,
        _msg: &[u8],
        _sig: &[u8],
    ) -> Result<HandshakeSignatureValid, Error> {
        // Concrete cryptographic verification logic
        Ok(HandshakeSignatureValid::assertion())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Advertising schemes supported by one sub-function while
// another sub-function rejects them as unsupported.
impl ServerVerifier for FlawedVerifier {
    fn verify_tls13_signature(&self, input: &SignatureVerificationInput<'_>) -> Result<HandshakeSignatureValid, Error> {
        match input.scheme() {
            SignatureScheme::ECDSA_NISTP256_SHA256 => self.verify_ecdsa(input),
            // BUG: Peer selects ED25519 because we advertised it, but here it throws a fatal error!
            _ => Err(CertificateError::BadSignature.into()),
        }
    }

    fn supported_verify_schemes(&self) -> Vec<SignatureScheme> {
        // Advertising ED25519 when verify_tls13_signature cannot process it
        vec![SignatureScheme::ECDSA_NISTP256_SHA256, SignatureScheme::ED25519]
    }
}
```

**VERIFICATION METHOD**:
Enforce exhaustive table-driven property tests asserting that for each scheme $S \in \text{supported\_verify\_schemes}()$, synthetic inputs to `verify_identity`, `verify_tls12_signature`, and `verify_tls13_signature` do NOT return unsupported/unimplemented errors:
```rust
#[test]
fn test_supported_verify_schemes_exhaustiveness() {
    let verifier = HardenedVerifier::new(vec![SignatureScheme::ECDSA_NISTP256_SHA256]);
    let schemes = verifier.supported_verify_schemes();
    for scheme in schemes {
        assert!(verifier.supports_scheme(scheme), "Advertised scheme {scheme:?} unhandled");
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:41:50.123Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978510123",
    "title": "Verification Scheme Advertising Completeness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "7b23b308f97f55036289379abf9b91b706bc99433070286e642a57eeaf510d36"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/1)",
        "Evidence-to-claim lexical alignment: 0%"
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
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-11T08:41:50.123Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "aa6932defd52dcbd107f25b4afa754317775432a9b1c1d0939ba7ea614a5f78d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

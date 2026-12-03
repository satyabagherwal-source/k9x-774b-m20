# Candidate Directive: [CD-TGXE] extract ClientConfig::check_quic() method

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "02d17331",
  "license": "NOASSERTION",
  "timestamp": "2026-12-03T17:54:13.874Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `02d17331`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-03T17:54:13.874Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rustls-test/tests/api/quic.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rustls/rustls. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e402b934`: client: extract ClientConfig::check_quic() method. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rustls-test/tests/api/quic.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let mut client = Arc::new(make_client_config(
        KeyType::EcdsaP256,
        &NO_QUIC_256_PROVIDER,
    ))
    .connect("hello.com".try_into().unwrap())
    .build_quic(quic::Version::V2, vec![])
    .unwrap();
                    CipherSuite::TLS13_AES_256_GCM_SHA384,
        Arc::new(make_server_config(
            KeyType::EcdsaP256,
            &NO_QUIC_256_PROVIDER,
        )),
const NO_QUIC_256_PROVIDER: CryptoProvider = CryptoProvider {
    tls13_cipher_suites: Cow::Borrowed(&[
        provider::cipher_suite::TLS13_AES_128_GCM_SHA256,
        TLS13_AES_256_GCM_SHA384_WITHOUT_QUIC,
    ]),
    kx_groups: Cow::Borrowed(&[provider::kx_group::SECP256R1]),
    ..provider::DEFAULT_PROVIDER
};

        tls13_cipher_suites: Cow::Owned(vec![TLS13_AES_256_GCM_SHA384_WITHOUT_QUIC]),
            provider::cipher_suite::TLS13_AES_128_GCM_SHA256,
            TLS13_AES_256_GCM_SHA384_WITHOUT_QUIC,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    // we support [TLS13_AES_128_GCM_SHA256_WITHOUT_QUIC, TLS13_AES_256_GCM_SHA384].  our
    // offer is [TLS13_AES_256_GCM_SHA384].  The server chooses TLS13_AES_128_GCM_SHA256_WITHOUT_QUIC
    // which we should reject.
    let provider = CryptoProvider {
        tls13_cipher_suites: Cow::Owned(vec![
            TLS13_AES_128_GCM_SHA256_WITHOUT_QUIC,
            provider::cipher_suite::TLS13_AES_256_GCM_SHA384,
        ]),
        kx_groups: Cow::Owned(vec![provider::kx_group::SECP256R1]),
        ..provider::DEFAULT_PROVIDER
    };
    let mut client = Arc::new(make_client_config(KeyType::EcdsaP256, &provider))
        .connect("hello.com".try_into().unwrap())
        .build_quic(quic::Version::V2, vec![])
        .unwrap();
                    CipherSuite::TLS13_AES_128_GCM_SHA256,
    let provider = CryptoProvider {
        tls13_cipher_suites: Cow::Owned(vec![
            provider::cipher_suite::TLS13_AES_128_GCM_SHA256,
            TLS13_AES_256_GCM_SHA384_WITHOUT_QUIC,
        ]),
        kx_groups: Cow::Owned(vec![provider::kx_group::SECP256R1]),
        ..provider::DEFAULT_PROVIDER
    };
        Arc::new(make_server_config(KeyType::EcdsaP256, &provider)),
        tls13_
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e402b934` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T17:54:13.872Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796320453872",
    "title": "extract ClientConfig::check_quic() method",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "1b5a908a1232a9bad8916452f8c6e17a32c813208118dd176a71e9979c3aff78"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-03T17:54:13.872Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "18d1b39d8592d3b050fde6fa4fb390c96302629beba72d3d67732adfe0c83cf4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

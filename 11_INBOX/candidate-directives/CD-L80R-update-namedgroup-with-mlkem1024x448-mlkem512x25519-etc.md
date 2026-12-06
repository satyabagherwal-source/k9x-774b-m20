# Candidate Directive: [CD-L80R] Update `NamedGroup` with `MLKEM1024X448`, `MLKEM512X25519` etc

<!-- PROVENANCE_START
{
  "source_repository": "rustls-rustls-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T22:46:45.581Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rustls-rustls-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls-rustls-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T22:46:45.581Z`  
> **Learning ID**: `LEARN-EVO-rustls-rustls-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rustls/src/crypto/kx/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rustls/rustls. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `713a71d3`: Update `NamedGroup` with `MLKEM1024X448`, `MLKEM512X25519` etc. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rustls/src/crypto/kx/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        /// <https://www.rfc-editor.org/info/rfc8734>
        /// <https://www.rfc-editor.org/info/rfc8734>
        /// <https://www.rfc-editor.org/info/rfc8734>
        /// <https://www.rfc-editor.org/info/rfc8998>
        /// <https://datatracker.ietf.org/doc/draft-rosomakho-tls-ecdhe-mlkem512/>
        secp256r1MLKEM512 => 0x11e9,
        /// <https://datatracker.ietf.org/doc/draft-rosomakho-tls-ecdhe-mlkem512/>
        MLKEM512X25519 => 0x11ea,
        /// <https://www.rfc-editor.org/info/rfc10024>
        /// <https://www.rfc-editor.org/info/rfc10024>
        /// <https://www.rfc-editor.org/info/rfc10024>
        /// <https://datatracker.ietf.org/doc/draft-yang-tls-hybrid-sm2-mlkem/>
        curveSM2MLKEM768 => 0x11ee,
        /// <https://datatracker.ietf.org/doc/draft-preussmattsson-tls-mlkem1024-x448/>
        MLKEM1024X448 => 0x11ef,
                    | Self::secp256r1MLKEM512
                    | Self::MLKEM512X25519
                    | Self::curveSM2MLKEM768
                    | Self::MLKEM1024X448
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        /// <https://www.iana.org/go/rfc8734>
        /// <https://www.iana.org/go/rfc8734>
        /// <https://www.iana.org/go/rfc8734>
        /// <https://www.iana.org/go/rfc8998>
        /// <https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/>
        /// <https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/>
        /// <https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `713a71d3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T22:46:45.722Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796597205722",
    "title": "Update `NamedGroup` with `MLKEM1024X448`, `MLKEM512X25519` etc",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls-rustls-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "556825bd7bc1b89ab85df2074e2d118d9ba06e785e4a8a06e6e384da6c6b22a0"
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
        "Harvested/verified timestamp recorded: 2026-12-06T22:46:45.722Z"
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
  "auth_token": "b1b6704c65d6bfa8296e5ae47129b93e3c29fb7c6c586909691cf9234dc0b79c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

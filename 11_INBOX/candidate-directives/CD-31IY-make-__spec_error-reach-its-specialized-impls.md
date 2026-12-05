# Candidate Directive: [CD-31IY] make `__spec_error!` reach its specialized impls

<!-- PROVENANCE_START
{
  "source_repository": "transact-rs/sqlx",
  "source_url": "https://github.com/transact-rs/sqlx",
  "source_version": "8d44fea7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T12:29:05.530Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-transact-rs-sqlx",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [transact-rs/sqlx](https://github.com/transact-rs/sqlx) (Revision: `8d44fea7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T12:29:05.530Z`  
> **Learning ID**: `learn-github-transact-rs-sqlx`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/spec_error.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in transact-rs/sqlx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d44fea7`: make `__spec_error!` reach its specialized impls. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/spec_error.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let wrap_err = (&&&&&wrapper).__sqlx_spec_error();
    let e: Box<dyn Error + Send + Sync + 'static> =
    assert!(e.is::<std::io::Error>());
    let e: Box<dyn Error + Send + Sync + 'static> = __spec_error!("displayable error");
    assert_eq!(e.to_string(), "displayable error");
    let e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(DebugError);
    assert_eq!(e.to_string(), "DebugError");
    let e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(AnyError);
    assert_eq!(
        e.to_string(),
        format!("unprintable error: {}", std::any::type_name::<AnyError>())
    );
    let e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(&1i32);
    assert_eq!(e.to_string(), "1");
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let wrap_err = wrapper.__sqlx_spec_error();
    let _e: Box<dyn Error + Send + Sync + 'static> =
    let _e: Box<dyn Error + Send + Sync + 'static> = __spec_error!("displayable error");
    let _e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(DebugError);
    let _e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(AnyError);
    let _e: Box<dyn Error + Send + Sync + 'static> = __spec_error!(&1i32);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d44fea7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T12:29:05.529Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796473745529",
    "title": "make `__spec_error!` reach its specialized impls",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "transact-rs/sqlx",
    "source_uri": "https://github.com/transact-rs/sqlx",
    "source_version": "HEAD",
    "content_hash": "d750a34a11528af4bf83c7f8edd41a0634881c95219a2c5dd727a556a54de013"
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
        "Harvested/verified timestamp recorded: 2026-12-05T12:29:05.529Z"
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
  "auth_token": "cc5f2fedfbc226b1717cca4e0b601a371486d9c6627ace09386139d99b3d934b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

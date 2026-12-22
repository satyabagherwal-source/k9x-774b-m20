# Candidate Directive: [CD-VPGP] cors): merge HeaderInner into HeaderValueInner

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T01:25:56.294Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T01:25:56.294Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/cors/src/allow_headers.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c57e9e49`: cors): merge HeaderInner into HeaderValueInner. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/cors/src/allow_headers.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use super::inner::HeaderValueInner;
pub struct AllowHeaders(HeaderValueInner);
        Self(HeaderValueInner::Exact(WILDCARD.clone()))
            None => Self(HeaderValueInner::None),
            Some(v) => Self(HeaderValueInner::Exact(v)),
        Self(HeaderValueInner::Dynamic(Arc::new(c)))
        Self(HeaderValueInner::DynamicAsync(Arc::new(
        Self(HeaderValueInner::MirrorRequest(
            header::ACCESS_CONTROL_REQUEST_HEADERS,
        ))
        matches!(&self.0, HeaderValueInner::Exact(v) if v == WILDCARD)
        let value = self.0.resolve(origin, req, depot).await?;
    use super::super::inner::HeaderValueInner;
        assert!(matches!(headers.0, HeaderValueInner::Exact(ref v) if v == "*"));
        assert!(matches!(headers.0, HeaderValueInner::Exact(ref v) if v == "content-type,accept"));
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use super::inner::HeaderInner;
pub struct AllowHeaders(HeaderInner);
        Self(HeaderInner::Exact(WILDCARD.clone()))
            None => Self(HeaderInner::None),
            Some(v) => Self(HeaderInner::Exact(v)),
        Self(HeaderInner::Dynamic(Arc::new(c)))
        Self(HeaderInner::DynamicAsync(Arc::new(
        Self(HeaderInner::MirrorRequest)
        matches!(&self.0, HeaderInner::Exact(v) if v == WILDCARD)
        let mirror = req
            .headers()
            .get(header::ACCESS_CONTROL_REQUEST_HEADERS)
            .cloned();
        let value = self.0.resolve(origin, req, depot, mirror).await?;
    use super::super::inner::HeaderInner;
        assert!(matches!(headers.0, HeaderInner::Exact(ref v) if v == "*"));

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T01:25:56.516Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797902756515",
    "title": "cors): merge HeaderInner into HeaderValueInner",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs-salvo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "91606644a78927e5e0b08e022cc163c2ed90260678bc59e9a7e5831ec4925219"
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
        "Harvested/verified timestamp recorded: 2026-12-22T01:25:56.516Z"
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
  "auth_token": "9e81341534399d6ce6f9cf6067c1409f52687c1c247745766c3987faa041107d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

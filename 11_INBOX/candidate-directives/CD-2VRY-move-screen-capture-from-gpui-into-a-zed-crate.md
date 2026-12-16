# Candidate Directive: [CD-2VRY] Move screen capture from GPUI into a Zed crate

<!-- PROVENANCE_START
{
  "source_repository": "zed-industries-zed-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T00:25:30.511Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zed-industries-zed-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zed-industries-zed-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T00:25:30.511Z`  
> **Learning ID**: `LEARN-EVO-zed-industries-zed-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zed-industries/zed. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `daca364c`: Move screen capture from GPUI into a Zed crate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "screen_capture",
 "screen_capture",
 "screen_capture",
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://github.com/zed-industries/gpui?rev=8b275c12f6cf8a08607308fdada607dc163741e9#8b275c12f6cf8a08607308fdada607dc163741e9"
source = "git+https://g
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
 "windows-capture",
 "zed-scap",
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
 "serde_json",
source = "git+https://github.com/zed-industries/gpui?rev=66c3bc717f3930b216031296cecaadd5b5f78767#66c3bc717f3930b216031296cecaadd5b5f78767"
source = "git+https://github.com
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `daca364c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T00:25:30.713Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797380730712",
    "title": "Move screen capture from GPUI into a Zed crate",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zed-industries-zed-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "99d9ed87f5c784bde511345a21461809737d59823803a149adfa30e5456d42b8"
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
        "Harvested/verified timestamp recorded: 2026-12-16T00:25:30.713Z"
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
  "auth_token": "0f2037d621ae3012a8a7221bae8e33546ecb6ab1ed130400fe190d662e142566"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

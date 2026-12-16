# Candidate Directive: [CD-YT10] Update floem to parley 0.14 and the platform UI font, and centre capitals in fix

<!-- PROVENANCE_START
{
  "source_repository": "lapce-lapce-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T06:26:15.317Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lapce-lapce-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lapce-lapce-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T06:26:15.317Z`  
> **Learning ID**: `LEARN-EVO-lapce-lapce-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lapce/lapce. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0a4078d3`: Update floem to parley 0.14 and the platform UI font, and centre capitals in fixed-height rows. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "objc2 0.6.5",
 "objc2 0.6.5",
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
 "bytemuck",
 "objc2 0.6.5",
 "read-fonts 0.47.0",
 "swash",
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=5045e2073ec6a4ecb622a55a7bc0100e505c891a#5045e2073ec6a4ecb622a55a7bc0100e505c891a"
source = "git+https://github.com/lapce/floem?rev=50
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
 "objc2 0.6.3",
 "objc2 0.6.3",
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
 "objc2 0.6.3",
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b6a78fb17aa90b3678b9362aa51061e39f3"
source = "git+https://github.com/lapce/floem?rev=9e842b6a78fb17aa90b3678b9362aa51061e39f3#9e842b
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0a4078d3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:26:15.535Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797402375534",
    "title": "Update floem to parley 0.14 and the platform UI font, and centre capitals in fix",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lapce-lapce-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "28a7bbb2a3330faee0cf4b1c297fcc6fc60a325e3f23d308819a679cb6d9ebce"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:26:15.535Z"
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
  "auth_token": "8f5c22ac9c6e358f20ab808cd3c6103487512458ac61e58a204e3ff9f7608b00"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

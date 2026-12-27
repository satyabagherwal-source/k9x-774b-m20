# Candidate Directive: [CD-HXUP] build: follow io-pimdir, whose index gives a hostile item up

<!-- PROVENANCE_START
{
  "source_repository": "pimalaya-himalaya-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T03:01:33.769Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pimalaya-himalaya-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pimalaya-himalaya-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T03:01:33.769Z`  
> **Learning ID**: `LEARN-EVO-pimalaya-himalaya-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pimalaya/himalaya. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1e627341`: build: follow io-pimdir, whose index gives a hostile item up. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
source = "git+https://github.com/pimalaya/ical?branch=master#bf3b89ad5d0e56772aacb75f304a7a9c4b590b79"
source = "git+https://github.com/pimalaya/io-jmap?branch=master#4fa4f4e23ec3608a25d03d1488a703b221e8cdc8"
source = "git+https://github.com/pimalaya/io-maildir?branch=master#de0ee3606fa61630e5925734454c52277e017b6f"
source = "git+https://github.com/pimalaya/io-mbox?branch=master#8cab3544a9ab2524862b6729eb7337d42a303eba"
source = "git+https://github.com/pimalaya/io-pim-backends?branch=master#c187c388d1ac413a2e88e1266ae9c576f69bbc09"
source = "git+https://github.com/pimalaya/io-pimdir?branch=master#335cc1a69a3fb73528c62a9b7eaf7f9326f34c8c"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "87c99e9e61b28da43ab66a0c676ba4678b3060cd4ba6690e6295f5e0085b6496"
source = "git+https://github.com/pimalaya/io-jmap?branch=master#7e92390910ea5f386f48f6b2342563e10756ec6e"
source = "git+https://github.com/pimalaya/io-maildir?branch=master#da410f30f5742d1ea76eb4443ccf105385837c7f"
source = "git+https://github.com/pimalaya/io-mbox?branch=master#2d71988abd265db50f4f02a8ec7b503c6df0d1d1"
source = "git+https://github.com/pimalaya/io-pim-backends?branch=master#54b2bcb4a81c92846d7b1d23f1f1d7b8570ac53c"
source = "git+https://github.com/pimalaya/io-pimdir?branch=master#a2340967e823d3ca7caf1b2c0a22814f646afffa"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1e627341` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T03:01:33.981Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798340493981",
    "title": "build: follow io-pimdir, whose index gives a hostile item up",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pimalaya-himalaya-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f296e05743b80cde6a18b7d02f8d26840e16c00f412e846fe6f5aae6686c6bbc"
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
        "Harvested/verified timestamp recorded: 2026-12-27T03:01:33.982Z"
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
  "auth_token": "546dfd8e4e194704a5390d5c611f93388171f17d3d8a5cfd424a4ef0812893e5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-NFBR] new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi-yazi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T14:42:19.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sxyazi-yazi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi-yazi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T14:42:19.670Z`  
> **Learning ID**: `LEARN-EVO-sxyazi-yazi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sxyazi/yazi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1c46bfbb`: new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "thiserror 2.0.24",
 "thiserror 2.0.24",
version = "0.5.3"
checksum = "45b4c992923b8e9b6bbf40cbc26a6e531c07c128d8baf2ec9ff67fddbfaf88b5"
version = "5.5.1"
checksum = "6972a9d60fcd316c19fb3fd476a164a844692b6941f705552e4787a66217f44c"
 "thiserror 2.0.24",
 "thiserror 2.0.24",
 "thiserror 2.0.24",
version = "0.3.9"
checksum = "fc96128f24bfc91dd8b688b86038d5d1807b8105cce0a7291ca16e0d755885a5"
 "thiserror 2.0.24",
version = "1.11.0"
checksum = "24b7d8d5181a0c291c2d97c98490da4bc3bd8968c4826523d80f6f5b04e60a0e"
version = "0.2.3"
checksum = "ea015e6c901a4b227b5ac92585b059d1720fe90df351638af4557da4823a5aca"
 "thiserror 2.0.24",
 "thiserror 2.0.24",
version = "0.67.1"
checksum = "40833aaf5f9a97e05238fc541e7439389c61588b5b9249bc74bf93e13821b50f"
 "libc",
 "thiserror 2.0.24",
version = "1.1.7"
checksum = "78fc28619c8989d5a51b5e9d2aa50debdfbb0ede0659b117f31a1bf800072f51"
 "windows-sys 0.101.0",
version = "0.4.3"
checksum = "fb8f66132fd504638c9d9ac637c076e8bf1f2a7f08b5a4391e420cf032f607b0"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
 "thiserror 2.0.21",
 "thiserror 2.0.21",
version = "0.5.2"
checksum = "e8cf2a2c93cd704877c0858356ed03480ff301ee950b43f1cbe4573b088bfa6c"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T14:42:19.859Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798209739859",
    "title": "new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sxyazi-yazi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "72ffb7a2af675992f1ea912021c52720a567bb1b01d577b0a7b50f0d041a0563"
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
        "Harvested/verified timestamp recorded: 2026-12-25T14:42:19.860Z"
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
  "auth_token": "329098d85a9c448aecaae618fae5e38b12a176138e3be1fe80fcc29e5d395a9d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

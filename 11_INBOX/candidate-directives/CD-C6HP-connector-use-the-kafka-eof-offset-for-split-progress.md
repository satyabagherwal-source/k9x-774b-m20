# Candidate Directive: [CD-C6HP] connector): use the Kafka EOF offset for split progress

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T11:04:15.919Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T11:04:15.919Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `600d4e56`: connector): use the Kafka EOF offset for split progress. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=d2758e24ac35947ea8673d61558681af5a6608a0#d2758e24ac35947ea8673d61558681af5a6608a0"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
source = "git+https://github.com/risingwavelabs/madsim.git?rev=445ad746e7aef82764f60e95882ade730d3d5d68#445ad746e7aef82764f60e95882ade730d3d5d68"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `600d4e56` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T11:04:16.090Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797505456090",
    "title": "connector): use the Kafka EOF offset for split progress",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs-risingwave-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1904b3ed1a029908a0969df60f2813aca2c6a76379e7c38aa6d5c266e5d3fa64"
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
        "Harvested/verified timestamp recorded: 2026-12-17T11:04:16.090Z"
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
  "auth_token": "d4948d1ea142b7bd5e026d76f7028cdaf783b4b4cb58c567ca6d08f42e1fb4f8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-BI0H] release): Windows ctx_graph impact keys, migration test resume, rustdoc link

<!-- PROVENANCE_START
{
  "source_repository": "yvgude-lean-ctx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T02:28:47.565Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yvgude-lean-ctx-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yvgude-lean-ctx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T02:28:47.565Z`  
> **Learning ID**: `LEARN-EVO-yvgude-lean-ctx-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `PUBLIC-EXPORT-RECEIPT.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yvgude/lean-ctx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `00a30aff`: release): Windows ctx_graph impact keys, migration test resume, rustdoc link. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `PUBLIC-EXPORT-RECEIPT.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
   "blob": "2662d081a7e594584bb0ce91516d1a10005f6865",
   "sha256": "ac7033a66f7e3c4adcc01c6a9d288449e00c88a6a3076f78aea563d844a3a161",
   "size": 49080
   "blob": "bc268ff7f2a0b90929d21d98cbe1b98f4c5eef60",
   "sha256": "b81d7af0b7fafba805c568432f95f285567258b584664e2e881d755ae5200973",
   "size": 12471
   "blob": "b9240dc25537659d9923b635fcf7eb93d6ece80c",
   "sha256": "9e60ffb875874d36651b5dc9301104bd68720925f0eec2177951e5c66ba99901",
   "size": 42078
 "source_commit": "d90e2ce6080ddabd8ff2befbb5c7856e400c0166",
 "tree_sha256": "5d5968bf92040947d2ef69151e3a8c1c9b4f92ff57a9411ec5b10a0df738dded"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
   "blob": "1bb4fb733af8642a8577f9cd0154c4f4f95ff7b4",
   "sha256": "29397e492604e237cb70ea82593fd742d1238bcff4b14dd7765048108ff215b1",
   "size": 48006
   "blob": "cf93478917d1cd2af6afb1aafc2a770d7e6e8b33",
   "sha256": "22a0e012ac3a420b1852276247990f43e302af9efd7fa6035e4fdce23d58fad3",
   "size": 11820
   "blob": "e2e2b6405ea587ae1971568373483d16e6011b48",
   "sha256": "9d8db6e4859270686beaf183b1cdc2f732fa5da8800acc4b352a2b3ba027e46f",
   "size": 42039
 "source_commit": "b7bb059b743705f29ea7b36d2d3c40c467e7b998",
 "tree_sha256": "df114f163953c2916650c801b747df39b50ef66131b43649ac30ddd8214cd5d7"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `00a30aff` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T02:28:47.725Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796178527725",
    "title": "release): Windows ctx_graph impact keys, migration test resume, rustdoc link",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yvgude-lean-ctx-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "550c1be6538a38783154bdedd26028a7b45c8f74778e723e7b67cd0861abcb4a"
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
        "Harvested/verified timestamp recorded: 2026-12-02T02:28:47.725Z"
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
  "auth_token": "eec8ec6709ca4d662e3f54399d65b7aedc710abf7bfa4b10261925ce61676020"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

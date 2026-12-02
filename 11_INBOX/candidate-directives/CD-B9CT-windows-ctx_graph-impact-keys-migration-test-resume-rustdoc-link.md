# Candidate Directive: [CD-B9CT] Windows ctx_graph impact keys, migration test resume, rustdoc link

<!-- PROVENANCE_START
{
  "source_repository": "yvgude/lean-ctx",
  "source_url": "https://github.com/yvgude/lean-ctx",
  "source_version": "6bc61600",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T02:28:36.509Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yvgude-lean-ctx",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) (Revision: `6bc61600`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T02:28:36.509Z`  
> **Learning ID**: `learn-github-yvgude-lean-ctx`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-02T02:28:36.507Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796178516507",
    "title": "Windows ctx_graph impact keys, migration test resume, rustdoc link",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yvgude/lean-ctx",
    "source_uri": "https://github.com/yvgude/lean-ctx",
    "source_version": "HEAD",
    "content_hash": "24ea394db3e2bddd0098d49baa333a90d6b54304fd6f7bca197e938593b6fda7"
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
        "Harvested/verified timestamp recorded: 2026-12-02T02:28:36.507Z"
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
  "auth_token": "04d1453c9c313d4b42cb7653170de84fb7c91ff31d9b2aa563deef92688abb76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

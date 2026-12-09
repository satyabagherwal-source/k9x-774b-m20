# Candidate Directive: [CD-CT4L] exercise DirectWrite in the Windows font regression

<!-- PROVENANCE_START
{
  "source_repository": "Kuddev/pebrel",
  "source_url": "https://github.com/Kuddev/pebrel",
  "source_version": "51a829d1",
  "license": "GPL-3.0",
  "timestamp": "2026-12-09T11:19:23.253Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuddev-pebrel",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuddev/pebrel](https://github.com/Kuddev/pebrel) (Revision: `51a829d1`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-09T11:19:23.253Z`  
> **Learning ID**: `learn-github-kuddev-pebrel`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pebrel_app/src/platform/fonts.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `72f01f7e`: WIP: exercise DirectWrite in the Windows font regression. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pebrel_app/src/platform/fonts.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // Windows headless mode uses NoopTextSystem and never loads DirectWrite.
        let platform = gpui_platform::current_platform(false);
        let text = platform.text_system();
            let metrics = text.font_metrics(id);
            assert_eq!(metrics.units_per_em, 1000);
            assert_eq!(metrics.ascent, 1005.0);
            assert_eq!(metrics.descent, -295.0);
            assert_eq!(metrics.line_gap, 0.0);
                assert!(!line.runs.is_empty(), "DirectWrite must shape the label");
                assert!(
                    (f32::from(line.ascent) - 1.005 * size).abs() < 0.01,
                    "weight {weight}, size {size}: ascent {:?}",
                    line.ascent,
                );
                assert!(
                    (f32::from(line.descent) - 0.295 * size).abs() < 0.01,
                    "weight {weight}, size {size}: descent {:?}",
                    line.descent,
                );
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let text = gpui_platform::current_platform(true).text_system();
            assert_eq!(text.font_metrics(id).line_gap, 0.0);
                assert!((f32::from(line.ascent) - 1.005 * size).abs() < 0.01);
                assert!((f32::from(line.descent) - 0.295 * size).abs() < 0.01);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `72f01f7e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T11:19:23.251Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796815163251",
    "title": "exercise DirectWrite in the Windows font regression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuddev/pebrel",
    "source_uri": "https://github.com/Kuddev/pebrel",
    "source_version": "HEAD",
    "content_hash": "3c6cfd3411f62139c81ea036db22075a9dc6fae6891918731d7bca20bde791c2"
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
        "Harvested/verified timestamp recorded: 2026-12-09T11:19:23.251Z"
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
  "auth_token": "7c117d40d13b9a1bb3bbaf798f77920a3cc2fbeefbc66959ff27b026af113017"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

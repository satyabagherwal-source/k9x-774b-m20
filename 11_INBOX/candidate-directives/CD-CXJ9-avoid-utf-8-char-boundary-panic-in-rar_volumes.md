# Candidate Directive: [CD-CXJ9] avoid UTF-8 char boundary panic in rar_volumes

<!-- PROVENANCE_START
{
  "source_repository": "ouch-org/ouch",
  "source_url": "https://github.com/ouch-org/ouch",
  "source_version": "60284cfa",
  "license": "NOASSERTION",
  "timestamp": "2026-12-31T21:16:06.214Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ouch-org-ouch",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ouch-org/ouch](https://github.com/ouch-org/ouch) (Revision: `60284cfa`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-31T21:16:06.214Z`  
> **Learning ID**: `learn-github-ouch-org-ouch`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/utils/volumes.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ouch-org/ouch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `14017953`: volumes): avoid UTF-8 char boundary panic in rar_volumes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/utils/volumes.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let base = stem.trim_end_matches(|c: char| c.is_ascii_digit());
    let number = &stem[base.len()..];
    let new_style = (!number.is_empty() && base.to_ascii_lowercase().ends_with(".part")).then_some((base, number));

    #[test]
    fn rar_volumes_handles_multibyte_utf8_names() {
        let dir = tempfile::tempdir().unwrap();

        // Non-ASCII stem ending in a multi-byte UTF-8 character or digit after a multi-byte char
        let plain = dir.path().join("café.rar");
        let plain_next = dir.path().join("café.r00");
        std::fs::write(&plain, b"").unwrap();
        std::fs::write(&plain_next, b"").unwrap();
        assert_eq!(rar_volumes(&plain), vec![plain_next]);

        let digit_after_utf8 = dir.path().join("café1.rar");
        std::fs::write(&digit_after_utf8, b"").unwrap();
        assert!(rar_volumes(&digit_after_utf8).is_empty());

        let part1 = dir.path().join("café.part01.rar");
        let part2 = dir.path().join("café.part02.rar");
        std::fs::write(&part1, b"").unwrap();
        std::fs::write(&part2, b"").unwrap();
        assert_eq!(rar_volumes(&part1), vec![part2]);
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let new_style = stem
        .rfind(|c: char| !c.is_ascii_digit())
        .map(|end| stem.split_at(end + 1))
        .filter(|(base, number)| !number.is_empty() && base.to_ascii_lowercase().ends_with(".part"));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `14017953` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T21:16:06.211Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798751766211",
    "title": "avoid UTF-8 char boundary panic in rar_volumes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ouch-org/ouch",
    "source_uri": "https://github.com/ouch-org/ouch",
    "source_version": "HEAD",
    "content_hash": "4e6a2b9b748ce392132b84b5cc441e033664f48bc3f56ba808bb5b9aa7b2cc94"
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
        "Harvested/verified timestamp recorded: 2026-12-31T21:16:06.211Z"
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
  "auth_token": "5fdd6fa39cf4b335487e29aa9725028871308e3303937df56845662b7fab3666"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

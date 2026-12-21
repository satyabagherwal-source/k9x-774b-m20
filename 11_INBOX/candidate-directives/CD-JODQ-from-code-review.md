# Candidate Directive: [CD-JODQ] from code review.

<!-- PROVENANCE_START
{
  "source_repository": "Orange-OpenSource/hurl",
  "source_url": "https://github.com/Orange-OpenSource/hurl",
  "source_version": "14db97e2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T16:24:42.542Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-orange-opensource-hurl",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Orange-OpenSource/hurl](https://github.com/Orange-OpenSource/hurl) (Revision: `14db97e2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T16:24:42.542Z`  
> **Learning ID**: `learn-github-orange-opensource-hurl`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/hurl/src/util/path.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Orange-OpenSource/hurl. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ddbe6de1`: from code review.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/hurl/src/util/path.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // appended as written, so its components are not normalized.
        // As this method is mainly use for curl command conversion and curl interprets '-' as standard
        // input, we patch a potential file `-` to be displayed as `./-`.
        let path = base_dir.join(filename);
        if path.as_os_str() == "-" {
            Path::new(".").join(path)
        } else {
            path
        }
    #[cfg(unix)]

    #[test]
    #[cfg(windows)]
    fn absolute_path_of_non_existing_path_is_normalized() {
        // The existing prefix `C:\` is canonicalized by `std::fs::canonicalize`, which returns
        // the verbatim form `\\?\C:\`.
        assert_eq!(
            absolute_path(Path::new(r"C:\hurl-not-found\a\b")),
            Path::new(r"\\?\C:\hurl-not-found\a\b")
        );
        assert_eq!(
            absolute_path(Path::new(r"C:\hurl-not-found\a\..\b\.\c")),
            Path::new(r"\\?\C:\hurl-not-found\b\c")
        );
        assert_eq!(
            absolute_path(Path::new(r"C:\hurl-not-found\..\..\..\a")),
            Path::new(r"\\?\C:\a")
        );
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        // appended as written, so its components are not normalized (for instance, `./-` must not
        // become `-`, which curl interprets as standard input/output).
        base_dir.join(filename)
        // Filename is kept as written.
        assert_eq!(
            ctx.display_path(Path::new("./-")).to_string_lossy(),
            "a/b/./-"
        );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ddbe6de1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T16:24:42.540Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797870282540",
    "title": "from code review.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Orange-OpenSource/hurl",
    "source_uri": "https://github.com/Orange-OpenSource/hurl",
    "source_version": "HEAD",
    "content_hash": "cb6b6b1aad55ba8c18054e0a21819456c1468fee9d1cfd9818de1332554620ea"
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
        "Harvested/verified timestamp recorded: 2026-12-21T16:24:42.540Z"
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
  "auth_token": "8a24d543eac7c92e3105ff37ba500e4b223ae8fa26228dec0e263dec9f4f0dd9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

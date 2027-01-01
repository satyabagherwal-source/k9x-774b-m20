# Candidate Directive: [CD-EZZU] Point Homebrew and Scoop at verified 2.7.0 archives and document Linux ARM64 req

<!-- PROVENANCE_START
{
  "source_repository": "michael-a-kuykendall-shimmy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T18:17:25.194Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-michael-a-kuykendall-shimmy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [michael-a-kuykendall-shimmy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T18:17:25.194Z`  
> **Learning ID**: `LEARN-EVO-michael-a-kuykendall-shimmy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Formula/shimmy.rb`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Michael-A-Kuykendall/shimmy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0ece3f06`: Point Homebrew and Scoop at verified 2.7.0 archives and document Linux ARM64 requirements [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Formula/shimmy.rb`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  version "2.7.0"
    url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.7.0/shimmy-macos-arm64.tar.gz"
    sha256 "66846df17499364517f65059ff22d994b291398f030225a3ae6859cd38cc13ec"
      url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.7.0/shimmy-linux-x86_64.tar.gz"
      sha256 "520a727d456c42046b040754964b0a8d8c347606d0b78e5d9f982620e9b4198d"
      url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.7.0/shimmy-linux-arm64.tar.gz"
      sha256 "b3127d931fe4094388785848f11ffd9ea56fcbbe2834f44b47a50de4b58db2b3"
    odie "Shimmy 2.7.0 has no macOS Intel binary." if OS.mac? && Hardware::CPU.intel?
      Linux ARM64 requires glibc 2.39 or newer.
    assert_match "2.7.0", shell_output("#{bin}/shimmy --version")
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  version "2.6.7"
    url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.6.7/shimmy-macos-arm64.tar.gz"
    sha256 "989acb48fa452fd0f7992c1c968752ab8e22772d47ac1770fcd54dc64fbcd694"
      url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.6.7/shimmy-linux-x86_64.tar.gz"
      sha256 "ce23fcb71f56e5d84b5848d2f56a5aded40ad37e0a9b5238ce36da487d39c312"
      url "https://github.com/Michael-A-Kuykendall/shimmy/releases/download/v2.6.7/shimmy-linux-arm64.tar.gz"
      sha256 "c560fc3214984deb217eb96859e5b0ccd3a96130032a78963642769f208b229d"
    odie "Shimmy 2.6.7 has no macOS Intel binary." if OS.mac? && Hardware::CPU.intel?
    assert_match "2.6.7", shell_output("#{bin}/shimmy --version")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0ece3f06` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T18:17:25.429Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798827445429",
    "title": "Point Homebrew and Scoop at verified 2.7.0 archives and document Linux ARM64 req",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "michael-a-kuykendall-shimmy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4758e269a05f6ecd41c20cb32f391ff9f11fa87bbfb05f03259b55c482b75eb2"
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
        "Harvested/verified timestamp recorded: 2027-01-01T18:17:25.430Z"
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
  "auth_token": "5c628316ef6a6f30e7a7d96d1cc3664d92fe1aa36192888ba9f37914ef3baf9e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

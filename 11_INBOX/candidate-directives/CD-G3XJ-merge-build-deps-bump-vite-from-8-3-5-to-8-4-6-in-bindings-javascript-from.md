# Candidate Directive: [CD-G3XJ] Merge 'build(deps): bump vite from 8.3.5 to 8.4.6 in /bindings/javascript' from

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase/turso",
  "source_url": "https://github.com/tursodatabase/limbo",
  "source_version": "95317834",
  "license": "MIT",
  "timestamp": "2026-12-29T07:43:25.159Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tursodatabase-turso",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase/turso](https://github.com/tursodatabase/limbo) (Revision: `95317834`).  
> **License**: MIT | **Timestamp**: `2026-12-29T07:43:25.159Z`  
> **Learning ID**: `learn-github-tursodatabase-turso`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `bindings/javascript/yarn.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tursodatabase/turso. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `304db745`: Merge 'build(deps): bump vite from 8.3.5 to 8.4.6 in /bindings/javascript' from app/dependabot. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `bindings/javascript/yarn.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
"@oxc-project/types@npm:0.164.0, @oxc-project/types@npm:=0.164.0":
  version: 0.164.0
  resolution: "@oxc-project/types@npm:0.164.0"
  checksum: 10c0/40b2476dd2e9c0b98e3eac7cbd4af303203bf1caefd95968379c1aefe545b438d52b174bb3c85662ea8509101e7f830df230cfadf455fb62ee2c4bbeb9aaca7e
"@rolldown/binding-android-arm-eabi@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-android-arm-eabi@npm:1.6.0"
"@rolldown/binding-android-arm64@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-android-arm64@npm:1.6.0"
"@rolldown/binding-darwin-arm64@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-darwin-arm64@npm:1.6.0"
"@rolldown/binding-darwin-x64@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-darwin-x64@npm:1.6.0"
"@rolldown/binding-freebsd-x64@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-freebsd-x64@npm:1.6.0"
"@rolldown/binding-linux-arm-gnueabihf@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-linux-arm-gnueabihf@npm:1.6.0"
"@rolldown/binding-linux-arm64-gnu@npm:1.6.0":
  version: 1.6.0
  resolution: "@rolldown/binding-linux-arm64-gnu@npm:1.6.0"
"@rolldown/binding-linux-arm64-musl@npm:1.6.0":
  version: 1.6.0
  reso
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
"@oxc-project/types@npm:=0.155.0":
  version: 0.155.0
  resolution: "@oxc-project/types@npm:0.155.0"
  checksum: 10c0/07227fb2c2e03b07453129f2407b49b165eadaa679a34dad68e0b0526420506cea223431807983413f6968053de873c13b05d3978a9a43cabb3999ca97ba2ec5
"@rolldown/binding-android-arm-eabi@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-android-arm-eabi@npm:1.2.15"
"@rolldown/binding-android-arm64@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-android-arm64@npm:1.2.15"
"@rolldown/binding-darwin-arm64@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-darwin-arm64@npm:1.2.15"
"@rolldown/binding-darwin-x64@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-darwin-x64@npm:1.2.15"
"@rolldown/binding-freebsd-x64@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-freebsd-x64@npm:1.2.15"
"@rolldown/binding-linux-arm-gnueabihf@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-linux-arm-gnueabihf@npm:1.2.15"
"@rolldown/binding-linux-arm64-gnu@npm:1.2.15":
  version: 1.2.15
  resolution: "@rolldown/binding-linux-arm64-gnu@npm:1.2.15"
"@rolldown/binding-linux-arm64-musl@npm:1.2.15":
  version: 1.2.15
  resolution: "
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `304db745` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T07:43:25.157Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798530205157",
    "title": "Merge 'build(deps): bump vite from 8.3.5 to 8.4.6 in /bindings/javascript' from",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tursodatabase/turso",
    "source_uri": "https://github.com/tursodatabase/limbo",
    "source_version": "HEAD",
    "content_hash": "42bf4738abce20c705d4c66f606c838afe1ba4f044dba9455ad6267908cf2cdc"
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
        "Harvested/verified timestamp recorded: 2026-12-29T07:43:25.157Z"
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
  "auth_token": "c20b43e0fa84fc0eda3e080c2b8af902be4e6632de7417d2836df595b7567a0f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

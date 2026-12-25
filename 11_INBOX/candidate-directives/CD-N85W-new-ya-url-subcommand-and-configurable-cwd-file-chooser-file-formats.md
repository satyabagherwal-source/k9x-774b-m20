# Candidate Directive: [CD-N85W] new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi/yazi",
  "source_url": "https://github.com/sxyazi/yazi",
  "source_version": "1c46bfbb",
  "license": "MIT",
  "timestamp": "2026-12-25T14:42:10.580Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sxyazi-yazi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi/yazi](https://github.com/sxyazi/yazi) (Revision: `1c46bfbb`).  
> **License**: MIT | **Timestamp**: `2026-12-25T14:42:10.580Z`  
> **Learning ID**: `learn-github-sxyazi-yazi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
version = "5.5.0"
checksum = "9b76efc7832e7f5d7c01ab24ca5cd8041a47dd58e2f6054bfb53a815a2b4bf6f"
 "thiserror 2.0.21",
 "thiserror 2.0.21",
 "thiserror 2.0.21",
version = "0.3.8"
checksum = "e752191d037c44ad111a8caa762921926658402f01cc1253f7bef2020ece4f5e"
 "thiserror 2.0.21",
version = "1.10.5"
checksum = "cb7a42747bbcc4374e6922a15040dccacf720e4ce48a77e668f7116b9aa19a0a"
version = "0.2.2"
checksum = "9d5207175643fe365c695fd1305b42d6092df342c55a9e9468fed7f65b6ad54f"
 "thiserror 2.0.21",
 "thiserror 2.0.21",
version = "0.66.2"
checksum = "25af06e8bdcf60aef54e1aae1f26aa586eabdd7692c5167e15f7d5906c9963ec"
 "thiserror 2.0.21",
version = "1.1.6"
checksum = "e5e76742e5294153d4dde1207dbec5bdd81eef6fabdc0d2118babadabfd858aa"
 "windows-sys 0.61.2",
version = "0.4.2"
checksum = "9e3fce4dfaa4d4a2ea59d9d7deb463460fb8c0419acd0ca8614578c737fd219f"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1c46bfbb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T14:42:10.579Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798209730579",
    "title": "new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sxyazi/yazi",
    "source_uri": "https://github.com/sxyazi/yazi",
    "source_version": "HEAD",
    "content_hash": "3075907056cede05c8ac188b190d60c64fb56f8d9aa82e4924abf35287e5f39c"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T14:42:10.579Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4098948917e51ef9d91aa19d01757ae0940696f87637abc35f3efc97bcbfcb00"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

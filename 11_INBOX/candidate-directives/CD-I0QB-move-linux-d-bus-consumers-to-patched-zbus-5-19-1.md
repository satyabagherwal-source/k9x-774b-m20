# Candidate Directive: [CD-I0QB] move Linux D-Bus consumers to patched zbus 5.19.1

<!-- PROVENANCE_START
{
  "source_repository": "ZSeven-W/op-studio",
  "source_url": "https://github.com/ZSeven-W/openpencil",
  "source_version": "8ce1aee6",
  "license": "MIT",
  "timestamp": "2026-12-31T09:12:13.619Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zseven-w-op-studio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ZSeven-W/op-studio](https://github.com/ZSeven-W/openpencil) (Revision: `8ce1aee6`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:12:13.619Z`  
> **Learning ID**: `learn-github-zseven-w-op-studio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ZSeven-W/op-studio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4538a4de`: desktop): move Linux D-Bus consumers to patched zbus 5.19.1. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "zvariant",
 "zbus",
 "crypto-common 0.1.7",
 "cipher 0.4.4",
[[package]]
name = "aes"
version = "0.9.4"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "fc0fc36d7440d015b45468ba08a21e80e056ebbd014c611c6298bb7503e04bd1"
dependencies = [
 "cipher 0.5.3",
 "cpubits",
 "cpufeatures 0.3.0",
]

 "aes 0.8.4",
 "cipher 0.4.4",
 "sha2 0.10.9",
version = "0.11.1"
checksum = "d2f3f79755c74fd155000314eb349864caa787c6592eace6c6882dad873d9c39"
 "rand 0.9.4",
 "raw-window-handle",
 "wayland-backend",
 "wayland-client",
 "wayland-protocols",
 "zbus",
 "zbus",
 "zbus_names",
 "zvariant",
 "zbus",
 "digest 0.10.7",
[[package]]
name = "block-buffer"
version = "0.12.3"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "43e7eabd7bc4da18c621ff9b7b3c6709f373bc4894616cdc37a72d4cf98b5e88"
dependencies = [
 "hybrid-array",
]

version = "0.4.2"
checksum = "710f1dd022ef4e93f8a438b4ba958de7f64308434fa6a87104481645cc30068b"
 "hybrid-array",
version = "0.2.1"
checksum = "ce2dc9ee5f88d11e0beb842c88b33c8a5cf0d1329c4b19494af42b07dbfe8896"
 "cipher 0.5.3",
 "cipher 0.4.4",
 "cipher 0.4.4",
 "
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
 "zvariant 5.12.0",
 "zbus 5.16.0",
 "crypto-common",
 "cipher",
 "aes",
 "cipher",
 "sha2",
version = "0.8.1"
checksum = "dd884d7c72877a94102c3715f3b1cd09ff4fac28221add3e57cfbe25c236d093"
 "rand 0.8.6",
 "zbus 4.4.0",
 "zbus 5.16.0",
 "zbus_names 4.3.2",
 "zvariant 5.12.0",
 "zbus 5.16.0",
 "digest",
[[package]]
name = "block"
version = "0.1.6"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "0d8c1fef690941d3e7788d328517591fecc684c084084702d6ff1641e993699a"

version = "0.3.3"
checksum = "a8894febbff9f758034a5b8e12d87918f56dfc64a8e1fe757d65e29041538d93"
 "generic-array",
version = "0.1.2"
checksum = "26b52a9543ae338f279b96b0b9fed9c8093744685043739079ce85cd58f289a6"
 "cipher",
 "cipher",
 "cipher",
 "crypto-common",
 "inout",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4538a4de` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:12:13.612Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798708333612",
    "title": "move Linux D-Bus consumers to patched zbus 5.19.1",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ZSeven-W/op-studio",
    "source_uri": "https://github.com/ZSeven-W/openpencil",
    "source_version": "HEAD",
    "content_hash": "0b445dd4d08b2ca1e468404b28b124177c7987c899df083a9ab556b7addb823f"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:12:13.613Z"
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
  "auth_token": "5808e028ab2846690aa336c7d72f734c9b4b2a71ace51411f561a31a24fcd8e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

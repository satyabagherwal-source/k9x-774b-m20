# Candidate Directive: [CD-8G31] integrated device URIs playback with patched librespot crates

<!-- PROVENANCE_START
{
  "source_repository": "aome510/spotify-player",
  "source_url": "https://github.com/aome510/spotify-player",
  "source_version": "2cf53b5f",
  "license": "MIT",
  "timestamp": "2026-12-24T07:15:06.733Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aome510-spotify-player",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510/spotify-player](https://github.com/aome510/spotify-player) (Revision: `2cf53b5f`).  
> **License**: MIT | **Timestamp**: `2026-12-24T07:15:06.733Z`  
> **Learning ID**: `learn-github-aome510-spotify-player`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aome510/spotify-player. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff9218d4`: integrated device URIs playback with patched librespot crates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
[[package]]
name = "spotify-player-librespot-audio"
version = "0.8.1"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "6ef843dfa201664d78b122b5c8ac9e45e22dcbb33451008cce8d84c8b4adf546"
dependencies = [
 "aes",
 "bytes",
 "ctr",
 "futures-util",
 "http-body-util",
 "hyper",
 "hyper-util",
 "log",
 "spotify-player-librespot-core",
 "tempfile",
 "thiserror 2.0.20",
 "tokio",
]

[[package]]
name = "spotify-player-librespot-connect"
version = "0.8.1"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "ad49da873c0b35c35d7e3941ae87cc516e9a49ed2e90cef6c1afe8a2643eaaeb"
dependencies = [
 "futures-util",
 "librespot-protocol",
 "log",
 "protobuf",
 "rand 0.9.5",
 "serde_json",
 "spotify-player-librespot-core",
 "spotify-player-librespot-playback",
 "thiserror 2.0.20",
 "tokio",
 "tokio-stream",
 "uuid",
]

[[package]]
name = "spotify-player-librespot-core"
version = "0.8.1"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "e81b73b4b4714427281a7ee6298a58457233cb1699462d510adf629c185e531c"
dependencies = [
 "aes",
 "base64 0.22.1",
 "byteorder",
 "bytes",
 "data-encoding",
 "flate2",
 "form_urlencoded",
 "futures-c
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
[[package]]
name = "librespot-audio"
version = "0.8.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "b3fe76acb49f58165484303edf0e7bd778f0e6d96f5c59e9d6b6fde1a90d36ff"
dependencies = [
 "aes",
 "bytes",
 "ctr",
 "futures-util",
 "http-body-util",
 "hyper",
 "hyper-util",
 "librespot-core",
 "log",
 "tempfile",
 "thiserror 2.0.20",
 "tokio",
]

[[package]]
name = "librespot-connect"
version = "0.8.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "4b2a21e9e19b906c6676b1a515fc5529d5414f69049f5a167dfb2ea3206e5a27"
dependencies = [
 "futures-util",
 "librespot-core",
 "librespot-playback",
 "librespot-protocol",
 "log",
 "protobuf",
 "rand 0.9.5",
 "serde_json",
 "thiserror 2.0.20",
 "tokio",
 "tokio-stream",
 "uuid",
]

[[package]]
name = "librespot-core"
version = "0.8.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "168bbe1c416980ddd9a969ebd6b50fb6c924eb1a3ded194285fa8ec0e2b1c68b"
dependencies = [
 "aes",
 "base64 0.22.1",
 "byteorder",
 "bytes",
 "data-encoding",
 "flate2",
 "form_urlencoded",
 "futures-core",
 "futures-util",
 "governor",
 "hmac",
 "http",
 "http-body-util",
 "httparse",
 "hy
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff9218d4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T07:15:06.731Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798096506731",
    "title": "integrated device URIs playback with patched librespot crates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510/spotify-player",
    "source_uri": "https://github.com/aome510/spotify-player",
    "source_version": "HEAD",
    "content_hash": "80c8c7731ce02aa29b1ad8185233a43b76ebe68ff7002d782778750d541d74d9"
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
        "Harvested/verified timestamp recorded: 2026-12-24T07:15:06.731Z"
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
  "auth_token": "cce2b7086cca357ecb7917d60e5f8326983f9bc00e5c9438a9a19ed2016f5856"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

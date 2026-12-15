# Candidate Directive: [CD-K3F0] Runtime-Decoupled Shared State via Bit-Preserving Atomicity

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs/webrtc",
  "source_url": "https://github.com/webrtc-rs/webrtc",
  "source_version": "cb0c6dcf",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T08:19:07.212Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-webrtc-rs-webrtc",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc) (Revision: `cb0c6dcf`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T08:19:07.212Z`  
> **Learning ID**: `learn-github-webrtc-rs-webrtc`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When publishing high-frequency numerical protocol feedback (e.g., Congestion Control bitrates, RTT measurements) across runtime-agnostic boundaries where third-party watch channels cannot be linked, the producer MUST store the floating-point values into an `AtomicU64` using `f64::to_bits` with `Ordering::Release` (or `Relaxed` when sampled independently) and the consumer MUST reconstruct via `f64::from_bits` with `Ordering::Acquire` (or `Relaxed`).

**WHY**:
Async WebRTC implementations must operate identically across Tokio, Smol, or custom single-threaded microcontrollers. Relying on `tokio::sync::watch::Sender` tightly couples interceptors and bandwidth estimation filters to a heavy runtime dependency. Using an atomic bit-preserving pattern eliminates all lock contention, prevents data races, guarantees zero-allocation cross-task observability, and allows readers that miss an update to safely sample the latest coherent value on the next frame.

**WHEN TO APPLY**:
Subsystems providing telemetry, dynamic bitrate adjustment, loss fraction estimation, or sensor readings shared between protocol interceptor pipelines and external streaming/encoding worker threads.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};

pub struct BitratePublisher {
    bitrate_bits: Arc<AtomicU64>,
}

pub struct BitrateSubscriber {
    bitrate_bits: Arc<AtomicU64>,
}

impl BitratePublisher {
    pub fn new(initial_bitrate_bps: f64) -> (Self, BitrateSubscriber) {
        let atomic = Arc::new(AtomicU64::new(initial_bitrate_bps.to_bits()));
        (
            Self { bitrate_bits: Arc::clone(&atomic) },
            BitrateSubscriber { bitrate_bits: atomic },
        )
    }

    #[inline(always)]
    pub fn update(&self, new_bitrate: f64) {
        // Canonical f64 to u64 bitcast preserving IEEE-754 bit pattern
        self.bitrate_bits.store(new_bitrate.to_bits(), Ordering::Release);
    }
}

impl BitrateSubscriber {
    #[inline(always)]
    pub fn sample(&self) -> f64 {
        f64::from_bits(self.bitrate_bits.load(Ordering::Acquire))
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forcing a specific async runtime's watch channel into a generic protocol core
use tokio::sync::watch; // Hard dependency on Tokio!

pub struct NonPortableEstimator {
    // Fails to compile under --no-default-features or with runtime-smol
    sender: watch::Sender<f64>,
}
```

**VERIFICATION METHOD**:
Compile target with `--no-default-features --features runtime-smol` and run concurrency fuzzing ensuring round-trip exact bit fidelity across threads:
```rust
#[test]
fn test_f64_atomic_roundtrip() {
    let (pub_node, sub_node) = BitratePublisher::new(1_250_000.50);
    assert_eq!(sub_node.sample(), 1_250_000.50);
    pub_node.update(3_000_000.75);
    assert_eq!(sub_node.sample(), 3_000_000.75);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:19:07.211Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322747211",
    "title": "Runtime-Decoupled Shared State via Bit-Preserving Atomicity",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs/webrtc",
    "source_uri": "https://github.com/webrtc-rs/webrtc",
    "source_version": "HEAD",
    "content_hash": "0e3cdc6914c8705d8125a2085183e4d6e90012d83f54ac8351f094a02a44c77b"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:19:07.211Z"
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
  "auth_token": "e36c377da80937dd2c8ac7a9893ef0ca7cfa9e778b8833a2ea2d58bbfe0e95ba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

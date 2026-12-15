# Candidate Directive: [CD-M4IJ] Runtime-Decoupled Shared State via Bit-Preserving Atomicity

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs-webrtc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:20:41.744Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrtc-rs-webrtc-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs-webrtc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:20:41.744Z`  
> **Learning ID**: `LEARN-EVO-webrtc-rs-webrtc-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:20:41.946Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322841946",
    "title": "Runtime-Decoupled Shared State via Bit-Preserving Atomicity",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs-webrtc-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "931d62eaeacb007cc506c03ce3246c5229f7d2583ed41e82be8a8fc21ef4017d"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:41.946Z"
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
  "auth_token": "5f977b78da075df8da2762ad03dbc69c7c3fbc903949d4fcffaba2eb6a745370"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

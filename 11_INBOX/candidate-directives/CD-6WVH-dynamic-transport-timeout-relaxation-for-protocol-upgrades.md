# Candidate Directive: [CD-6WVH] Dynamic Transport Timeout Relaxation for Protocol Upgrades

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:31:12.947Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:31:12.947Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Network transport servers utilizing idle and write-stall safety fuses MUST provide an explicit, thread-safe relaxation mechanism that suspends read/write timeouts on the underlying transport connection prior to yielding execution to upgraded bidirectional stateful protocols (e.g., WebSockets, HTTP CONNECT tunnels, WebTransport).

**WHY**:
HTTP servers enforce short read/write timeouts (e.g., 5-30 seconds) to mitigate slowloris attacks and dead client starvation. Stateful protocols layered over upgraded HTTP connections remain intentionally idle for extended periods while awaiting bidirectional events. Without an explicit timeout relaxation mechanism, the HTTP fuse will aggressively terminate valid upgraded tunnels during normal idle periods.

**WHEN TO APPLY**:
Any HTTP/1.1, HTTP/2, or HTTP/3 server framework supporting protocol upgrades via `101 Switching Protocols` or `CONNECT` tunnels.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;

pub struct TransportFuse {
    relax: AtomicBool,
}

impl TransportFuse {
    #[inline]
    pub fn relax_timeouts(&self) {
        // Relaxed ordering is sufficient for transport poll checks without fences
        self.relax.store(true, Ordering::Relaxed);
    }

    #[inline]
    pub fn is_relaxed(&self) -> bool {
        self.relax.load(Ordering::Relaxed)
    }

    pub fn check_idle_timeout(&self, elapsed_idle: std::time::Duration, limit: std::time::Duration) -> Result<(), std::io::Error> {
        if self.is_relaxed() {
            return Ok(()); // Bypassed for active WebSocket/Tunnel
        }
        if elapsed_idle > limit {
            Err(std::io::Error::new(std::io::ErrorKind::TimedOut, "connection idle timeout"))
        } else {
            Ok(())
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forgetting to suspend timeouts or dropping connection control upon upgrade
async fn handle_upgrade(mut req: Request) -> Response {
    tokio::spawn(async move {
        let ws = req.websocket().await.unwrap();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:31:13.132Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797755473132",
    "title": "Dynamic Transport Timeout Relaxation for Protocol Upgrades",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs-salvo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c1dbbdd8df7fa4a332b2ad17b3588125d2b955ada24661f6879c5fe6da46cfb1"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:31:13.132Z"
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
  "auth_token": "bdae290b5f142413bb4432bd8ba7c8c839bb56b5ca2d2d8fdcb3442f34e04734"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

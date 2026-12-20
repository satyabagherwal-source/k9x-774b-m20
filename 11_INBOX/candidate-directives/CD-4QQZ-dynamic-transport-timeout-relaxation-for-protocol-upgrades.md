# Candidate Directive: [CD-4QQZ] Dynamic Transport Timeout Relaxation for Protocol Upgrades

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs/salvo",
  "source_url": "https://github.com/salvo-rs/salvo",
  "source_version": "e40971dd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T08:29:31.883Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-salvo-rs-salvo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs/salvo](https://github.com/salvo-rs/salvo) (Revision: `e40971dd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T08:29:31.883Z`  
> **Learning ID**: `learn-github-salvo-rs-salvo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        // FUSE TIMEOUT CRASH: The parent connection stream still enforces HTTP idle timer!
        // After 30s of client silence, transport drops, killing the WebSocket abruptly.
        run_websocket_loop(ws).await;
    });
    Response::new(StatusCode::SWITCHING_PROTOCOLS)
}
```

**VERIFICATION METHOD**:
Integration test simulating a WebSocket connection staying idle for $2 \times$ the configured `connection_idle_timeout` and verifying that no `TimedOut` socket reset occurs.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:29:31.883Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797755371883",
    "title": "Dynamic Transport Timeout Relaxation for Protocol Upgrades",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs/salvo",
    "source_uri": "https://github.com/salvo-rs/salvo",
    "source_version": "HEAD",
    "content_hash": "8a7d8b4424f12d5b82571edc2a7b470c83c6ad507f487248b6af8ccea37bb327"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:29:31.883Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0e112e2f0c90635b03b97356a58b992d3a7f1f93120285ac9d8c85f81235b750"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

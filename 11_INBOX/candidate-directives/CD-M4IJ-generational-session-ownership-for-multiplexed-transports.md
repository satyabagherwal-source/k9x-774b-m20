# Candidate Directive: [CD-M4IJ] Generational Session Ownership for Multiplexed Transports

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When multiplexing multiple logical sessions (e.g., ICE candidates, WebRTC DataChannels) over a shared physical transport or socket demultiplexer, every peer connection registration MUST include a monotonically increasing `generation` counter (`u64`), and all asynchronous termination or teardown signals MUST pass `(session_id, generation)` to prevent race-induced cancellation of reincarnated sessions.

**WHY**:
In high-concurrency environments or web reconnect scenarios, a client session may disconnect and rapidly reconnect using the identical session identifier while the previous connection's teardown event is still traversing asynchronous channel pipelines. If the teardown listener purges entries from the routing table solely by `session_id`, it will inadvertently terminate the newly registered session, triggering a connection failure cascade (TOCTOU).

**WHEN TO APPLY**:
Stateful network multiplexers (UDP mux, TCP mux), signaling handlers, HTTP/WebSocket connection managers, and distributed connection brokers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashMap;
use std::sync::Arc;

pub struct MultiplexRouter<T> {
    next_generation: u64,
    sessions: HashMap<String, ActiveSession<T>>,
}

pub struct ActiveSession<T> {
    pub generation: u64,
    pub session_handle: Arc<T>,
}

impl<T> MultiplexRouter<T> {
    pub fn new() -> Self {
        Self {
            next_generation: 0,
            sessions: HashMap::new(),
        }
    }

    pub fn register(&mut self, id: String, session_handle: Arc<T>) -> Result<u64, &'static str> {
        if self.sessions.contains_key(&id) {
            return Err("Session conflict: ID already active");
        }
        let generation = self.next_generation;
        self.next_generation = self.next_generation.checked_add(1)
            .expect("Generation counter overflow");
        
        self.sessions.insert(id, ActiveSession {
            generation,
            session_handle,
        });
        Ok(generation)
    }

    pub fn handle_disconnect(&mut self, id: &str, generation: u64) -> bool {
        if let Some(active) = self.sessions.get(id) {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:20:41.947Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322841947",
    "title": "Generational Session Ownership for Multiplexed Transports",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs-webrtc-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3e29b40dbf34f1a860400e86fec72f9e21e40a0c264241aa2a46c2457d79a082"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:41.947Z"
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
  "auth_token": "e2e246d42de28137cc41b49bd4167f39f52a837c2f4fcb3640d223f052f14ba4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

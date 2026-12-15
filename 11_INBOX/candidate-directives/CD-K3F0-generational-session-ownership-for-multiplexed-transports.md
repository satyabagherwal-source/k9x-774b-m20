# Candidate Directive: [CD-K3F0] Generational Session Ownership for Multiplexed Transports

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
            // Guard: Only remove if the generation matches the one that failed
            if active.generation == generation {
                self.sessions.remove(id);
                return true;
            }
        }
        false // Stale teardown event safely ignored
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// DEFECT PATTERN: Naked ID teardown without generational fence
pub fn handle_disconnect_leaky(sessions: &mut HashMap<String, Arc<Peer>>, id: &str) {
    // If a new session with the same ID was registered while this signal was queued,
    // this removes the NEW active session!
    sessions.remove(id); 
}
```

**VERIFICATION METHOD**:
Create a concurrent test simulating rapid reconnection:
1. Register session `"sess-1"` (generation 0).
2. Queue teardown signal for `"sess-1"` with generation 0.
3. Unregister generation 0, immediately register `"sess-1"` (generation 1).
4. Dispatch the queued generation 0 teardown signal.
5. Assert that `"sess-1"` (generation 1) remains in the session table.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:19:07.212Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322747212",
    "title": "Generational Session Ownership for Multiplexed Transports",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs/webrtc",
    "source_uri": "https://github.com/webrtc-rs/webrtc",
    "source_version": "HEAD",
    "content_hash": "9f4c7ef4b640309edaf07d5be97b622b319f3aa2cf5cf9b4cb246f1ae13614e1"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:19:07.212Z"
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
  "auth_token": "b98e1f4907fa5b2ace0916a39bebb21dfb54c6d0aa7f559fd7216f8803bbe414"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-PLX7] State-Projection Decoupling from Atomic Persistence Actors

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/codewhale-hq/Codewhale",
  "source_version": "dd8238db",
  "license": "MIT",
  "timestamp": "2026-12-14T09:03:43.675Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) (Revision: `dd8238db`).  
> **License**: MIT | **Timestamp**: `2026-12-14T09:03:43.675Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Secondary UI/telemetry projections derived from core entity state (such as to-do trees, work graphs, or badge statuses) **MUST NOT** return fatal errors through the primary entity persistence pipeline. If a derived projection detects that its target state has been superseded by a newer concurrent modification, the rejection **MUST** be classified as a stale projection discard, and **MUST NOT** trigger a persistence rollback or surface as an operational write failure.

**WHY**:
Conflating state storage persistence with projection cache freshness results in false-positive "Save Failed" alarms when the database or disk write succeeded, but an in-flight UI view update was intentionally discarded due to monotonic timestamp or sequence checks. This degrades operator trust and can induce cascading recovery loops.

**WHEN TO APPLY**:
Apply in any event-driven or actor-based persistence layer where serialized documents are written to disk/DB while simultaneously publishing real-time updates to UI components, TUI screens, or notification brokers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum SaveOutcome {
    Success { bytes_written: usize, projection_updated: bool },
    SavedWithStaleProjectionPending { reason: &'static str },
}

pub enum PersistenceError {
    DiskIo(std::io::Error),
    Serialization(serde_json::Error),
    LockPoisoned,
}

pub fn persist_session_state(
    disk_writer: &mut SessionStore,
    projection: &mut WorkGraphProjection,
    session: &SessionData,
    latest_work_version: u64,
) -> Result<SaveOutcome, PersistenceError> {
    // 1. Primary write MUST be authoritative and atomic
    let bytes = disk_writer.atomic_write(&session.id, session)?;

    // 2. Projection update is evaluated strictly within its own boundary
    if session.work_version < latest_work_version {
        // Discard stale projection publication without poisoning persistence status
        return Ok(SaveOutcome::SavedWithStaleProjectionPending {
            reason: "Active work projection has advanced beyond session snapshot version",
        });
    }

    projection.apply_update(&session.work_graph);
    Ok(SaveOutcome::Success { bytes_written: bytes, projection_updated: true })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER propagate stale in-memory projection mismatches as persistence failures
pub fn persist_vulnerable(store: &mut SessionStore, proj: &WorkGraphProjection, session: &SessionData) -> Result<(), String> {
    store.atomic_write(&session.id, session).map_err(|e| e.to_string())?;
    
    // ANTI-PATTERN: Raising an error on projection staleness forces callers to assume disk save failed!
    if !proj.matches(session) {
        return Err("Session could not be saved (a newer Work update remains pending)".to_string());
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Queue a synthetic checkpoint save carrying an older state version while concurrently triggering a newer Work update in an integration test. Assert:
1. The snapshot exists and is valid on disk.
2. The UI does not emit a `SessionSaveFailed` toast/alarm.
3. The latest Work graph state in memory is preserved without rollback.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:03:43.674Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239023674",
    "title": "State-Projection Decoupling from Atomic Persistence Actors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/codewhale-hq/Codewhale",
    "source_version": "HEAD",
    "content_hash": "9df275dab50763f5c96a69fb481da8df1b1fc426a228fc2f4603b0c5f73bc62d"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:03:43.674Z"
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
  "auth_token": "48a5a706acf58fb91179ae9f7f5e2834de659deefce5c1db8efd01a781fafd5c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

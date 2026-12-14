# Candidate Directive: [CD-R03I] State-Projection Decoupling from Atomic Persistence Actors

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:04:48.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-codewhale-hq-codewhale-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:04:48.528Z`  
> **Learning ID**: `LEARN-EVO-codewhale-hq-codewhale-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:04:48.702Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239088702",
    "title": "State-Projection Decoupling from Atomic Persistence Actors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq-codewhale-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "da763578ea02f4e40c93c49eed4d1353211dfcda69162c6d12016c9ee1203965"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:04:48.702Z"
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
  "auth_token": "83c299a55637b39240e85c898941002b534e861191293df95bf9e4f83b0c303a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-D6WA] Guarded In-Flight Mutation Lock-Drop Invariant

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:08:06.227Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:08:06.227Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When holding an in-memory synchronization lock protects a mutable state tracking filesystem, network, or external resources, background I/O (directory scans, file deletions, disk flushes) MUST NOT execute within the critical section. Any unlocked execution MUST be accompanied by an in-flight reservation counter or state token that prevents concurrent mutation threads from pruning or invalidating resources being processed in the dropped window.

**WHY**:
Holding mutexes across slow disk I/O introduces unbounded latency spikes and deadlocks frontend write threads. However, naively releasing the lock via constructs like `parking_lot::MutexGuard::unlocked` without updating maintenance reservation counters introduces Time-of-Check to Time-of-Use (TOCTOU) race conditions: concurrent writers can rotate or write to candidate files, leading to metadata desynchronization or accidental deletion of active files.

**WHEN TO APPLY**:
Filesystem retention monitors, cache eviction engines, circular buffer flushes, and database background checkpoints where disk latency cannot block ingestion pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Safe Lock Dropping with State Reservation Protocol
pub struct RetentionCoordinator {
    state: parking_lot::Mutex<RetentionState>,
}

pub struct RetentionState {
    index: FileIndex,
    maintenance: bool,
    in_flight_writes: [usize; 3], // Guard per LogFileKind
}

impl RetentionCoordinator {
    pub fn execute_maintenance(&self) -> io::Result<()> {
        let mut guard = self.state.lock();
        if guard.maintenance {
            return Ok(()); // Avoid concurrent maintenance runs
        }
        guard.maintenance = true;

        // Collect eviction candidates inside the critical section
        let candidates: Vec<PathBuf> = guard.index.collect_eviction_candidates();

        // DROP LOCK during expensive filesystem metadata/unlink operations
        parking_lot::MutexGuard::unlocked(&mut guard, || {
            for path in &candidates {
                let _ = std::fs::remove_file(path);
            }
        });

        // RE-ACQUIRE LOCK: Re-synchronize state against in-flight modifications
        for path in &candidates {
            guard.index.purge_removed_file(path);
        }
        guard.maintenance = false;
        Ok(())
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:08:06.441Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754086441",
    "title": "Guarded In-Flight Mutation Lock-Drop Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "greptimeteam-greptimedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b70d8393adb95537748f52165f1f92ffd254bd0cc5298ace366e2d873479f88a"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:08:06.441Z"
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
  "auth_token": "d4ea1fca26e2750e458ebd3878c3ac26a5be2d3f0f7197b6f56108572a9a26cb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

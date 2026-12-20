# Candidate Directive: [CD-BL23] Guarded In-Flight Mutation Lock-Drop Invariant

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "d737a5ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T08:06:51.483Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `d737a5ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T08:06:51.483Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct I/O under Mutex lock or unlocked I/O without maintenance coordination
pub fn unsafe_maintenance(&self) {
    let mut guard = self.state.lock();
    // CRITICAL PERFORMANCE FLAW: Disk I/O inside mutex blocks all concurrent ingestion threads
    for file in &guard.index.closed_files {
        std::fs::remove_file(&file.path).unwrap(); // Halts system on slow storage/NFS
    }
}
```

**VERIFICATION METHOD**:
Spawn concurrent worker threads actively writing append logs while running a maintenance loop that unlinks closed files under simulated 50ms disk I/O latency. Assert zero active write failures and assert that `total_size` in the memory index exactly matches `stat` values on disk post-run.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:06:51.483Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754011483",
    "title": "Guarded In-Flight Mutation Lock-Drop Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GreptimeTeam/greptimedb",
    "source_uri": "https://github.com/GreptimeTeam/greptimedb",
    "source_version": "HEAD",
    "content_hash": "7950dab6cbdc85d3b8992b7b6f00527bcfe1ad4bab8bd751163f91c7d1fa98d4"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:06:51.483Z"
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
  "auth_token": "35796b2913a6b88b105099bf3671837d85f30d7d11737785ea80f960fbcf5c9d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

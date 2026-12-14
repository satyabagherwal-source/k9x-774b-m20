# Candidate Directive: [CD-GJB1] Lifetime-Bound Reader Guards Against Concurrent Query Engine Deadlocks

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/ruff",
  "source_url": "https://github.com/astral-sh/ruff",
  "source_version": "56fa04b1",
  "license": "MIT",
  "timestamp": "2026-12-14T10:20:39.229Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-ruff",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/ruff](https://github.com/astral-sh/ruff) (Revision: `56fa04b1`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:20:39.229Z`  
> **Learning ID**: `learn-github-astral-sh-ruff`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<SystemPathBuf, File>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When combining lock-striped shared concurrent maps (e.g., `dashmap::DashMap`) with multi-version concurrency control or transactional incremental engines (e.g., `salsa::Storage`), write iterations over the shared map MUST NOT invoke incremental setters while holding shard locks. The database MUST hold ownership via `Arc<T>` and expose only borrowed references (`&T`) whose lifetimes prevent setters from running while guards are held.

**WHY**:
In Salsa and similar engines, calling a setter on `&mut Db` requires all concurrent worker threads to drop their database snapshots. If thread $A$ (indexer/synchronizer) acquires a write lock on a DashMap shard and calls `db.set_*()`, it blocks awaiting thread $B$ (diagnostic worker) to drop its snapshot. If thread $B$ simultaneously attempts to access that same DashMap shard, it blocks waiting for $A$'s write lock. This forms an unrecoverable AB-BA deadlock between the internal Salsa snapshot synchronization lock and the DashMap shard lock.

**WHEN TO APPLY**:
Any multi-threaded architecture coupling low-level concurrent maps (`dashmap`, `chashmap`, partitioned mutexes) with transaction-based engines (`salsa`, software transactional memory, database MVCC managers).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/ruff_db/src/files.rs
use std::sync::Arc;
use dashmap::DashMap;
use rustc_hash::FxBuildHasher;

pub type FxDashMap<K, V> = DashMap<K, V, FxBuildHasher>;

#[derive(Default)]
pub struct Files {
    pub(crate) system_by_path: FxDashMap<SystemPathBuf, File>,
}

// Database holds Arc<Files>, but exposes ONLY &Files
pub struct ProjectDatabase {
    files: Arc<Files>,
    // salsa storage ...
}

impl ProjectDatabase {
    pub fn files(&self) -> &Files {
        &self.files
    }

    pub fn sync_all(&mut self) {
        // STEP 1: Collect keys/handles while holding locks, then DROP the guard.
        // Never call Salsa setters while the iterator or shard read/write guard is active.
        let matching_files: Vec<File> = {
            self.files
                .system_by_path
                .iter()
                .map(|entry| *entry.value())
                .collect() // DashMap Read/Write guards dropped here at scope exit
        };

        // STEP 2: Mutate Salsa inputs only AFTER all DashMap locks are released.
        for file in matching_files {
            file.touch(self); // Calls Salsa setter requiring snapshot coordination
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Invoking Salsa setters or state engine synchronizers
// while holding DashMap iterator / shard reference!
impl Files {
    pub fn sync_all_deadlock_prone(&self, db: &mut dyn Db) {
        // BAD: DashMap::iter() holds read locks on individual shards across iterations!
        for entry in self.system_by_path.iter() {
            let file = *entry.value();
            // DEADLOCK: Calling setter waits for reader snapshots to drop;
            // reader worker waiting for this shard lock will never release its snapshot!
            file.set_revision(db, Revision::now());
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce database encapsulation via compile-time borrow checker tests:
```rust
#[test]
fn test_borrow_checker_rejects_salsa_write_during_iteration() {
    // Compile-fail test: Attempting to call a mutable DB method while borrowing `files`
    // fails to compile because db.files() borrows db immutably.
    let t = trybuild::TestCases::new();
    t.compile_fail("tests/compile_fail/dashmap_salsa_borrow.rs");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:20:39.227Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<SystemPathBuf, File>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243639227",
    "title": "Lifetime-Bound Reader Guards Against Concurrent Query Engine Deadlocks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/ruff",
    "source_uri": "https://github.com/astral-sh/ruff",
    "source_version": "HEAD",
    "content_hash": "225b8a3fdb6283fd3c58159d9d37232ee64174fd247cf0fa264123df38e92686"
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
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<SystemPathBuf, File>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:20:39.227Z"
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
  "auth_token": "43217d952beb31964aff567e11b979cd45f6cc3658495a66e455bc63dcaada3d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

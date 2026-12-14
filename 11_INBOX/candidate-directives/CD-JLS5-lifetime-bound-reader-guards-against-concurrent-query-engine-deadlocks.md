# Candidate Directive: [CD-JLS5] Lifetime-Bound Reader Guards Against Concurrent Query Engine Deadlocks

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh-ruff-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:02.221Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-astral-sh-ruff-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh-ruff-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:02.221Z`  
> **Learning ID**: `LEARN-EVO-astral-sh-ruff-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<SystemPathBuf, File>"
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:23:02.403Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<SystemPathBuf, File>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243782402",
    "title": "Lifetime-Bound Reader Guards Against Concurrent Query Engine Deadlocks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh-ruff-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a28765249cd999836cf7081714e162442b1a7bbfe0665e28e4350fb9da495bdc"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:23:02.403Z"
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
  "auth_token": "75d524fb4f5bc75907565f6d87ee1b81b018f6244e21eb3e6ca6f13098f01e46"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

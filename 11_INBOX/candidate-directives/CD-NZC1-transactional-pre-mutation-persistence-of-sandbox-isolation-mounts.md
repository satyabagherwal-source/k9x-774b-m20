# Candidate Directive: [CD-NZC1] Transactional Pre-Mutation Persistence of Sandbox Isolation Mounts

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "3a362c9d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:06:50.401Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `3a362c9d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:06:50.401Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before publishing, activating, or passing any filesystem isolation directory or mount point to an untrusted worker, the host system MUST flush all pending directory and target identities to durable storage via atomic rename and directory synchronization (`fsync`). If zero changes occurred, disk I/O MUST be skipped.

**WHY**:
If a process crashes or is killed by an OS signal (e.g., `SIGKILL`, OOM killer) between the time a physical directory structure is mounted/linked into a sandbox and the time its journal metadata is committed, an abort-and-cleanup recovery routine will read an outdated mount registry. Consequently, target bind-mounts or exposed host directories will remain orphaned, leaking privileged directories into subsequently spawned sandboxes or leaving orphaned locks across reboots. Conversely, flushing every individual mount element synchronously during assembly induces $O(N)$ disk sync thrashing.

**WHEN TO APPLY**:
- Local-first execution sandboxes (Landlock, bubblewrap, Docker runtimes, mount namespaces).
- Filesystem workspace projections where host paths are exposed to agent workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, File, OpenOptions};
use std::path::{Path, PathBuf};

pub struct MountRegistry {
    directory: PathBuf,
    targets: Vec<Target>,
    persisted_targets: usize,
    root: PathBuf,
}

impl MountRegistry {
    /// Atomic batch-persisting of mount records
    pub fn persist(&mut self) -> Result<(), std::io::Error> {
        // Fast path: avoid disk write & fsync thrashing if no new targets were registered
        if self.persisted_targets == self.targets.len() {
            return Ok(());
        }

        let pending = self.directory.join("pending.json");
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .truncate(true)
            .open(&pending)?;

        serde_json::to_writer(&mut file, &self.targets)?;
        file.sync_all()?;

        // Atomic swap to target record file
        let record = self.directory.join("RECORD");
        fs::rename(&pending, &record)?;

        // Force directory entry updates to disk on POSIX systems
        File::open(&self.directory)?.sync_all()?;
        File::open(&self.root)?.sync_all()?;

        self.persisted_targets = self.targets.len();
        Ok(())
    }

    pub fn finish(mut self) -> Result<MountLease, std::io::Error> {
        self.persist()?;
        Ok(MountLease { directory: self.directory })
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER persist each individual mount target incrementally without batching,
// and NEVER hand over access before persisting the journal.
impl MountRegistry {
    pub fn register_bad(&mut self, target: Target) -> Result<(), std::io::Error> {
        self.targets.push(target);
        // ANTI-PATTERN 1: Extreme IO degradation: Calling fsync on every single addition
        // ANTI-PATTERN 2: Writing directly to live journal (corrupted file if killed mid-write)
        let record = self.directory.join("RECORD");
        let file = OpenOptions::new().write(true).create(true).open(record)?;
        serde_json::to_writer(file, &self.targets)?;
        // Missing sync_all and directory entry sync!
        Ok(())
    }
}
```

**VERIFICATION METHOD**:
Verify that crashes before the lease is finalized allow full recovery of registered targets:
```rust
#[test]
fn published_targets_are_recoverable_before_finish() {
    let temp = tempfile::tempdir().unwrap();
    let dir = temp.path();
    let parent = dir.join("parent");
    let file = parent.join("file");
    
    let mut registry = MountRegistry::open_in(dir).unwrap();
    registry.create(&parent, true).unwrap();
    registry.create(&file, false).unwrap();
    
    // Simulate abrupt termination without explicit finish
    drop(registry);
    
    // Recovery routine MUST locate the parent target in RECORD and clean it up
    let mut abort_registry = MountRegistry::open_in(dir).unwrap();
    abort_registry.abort().unwrap();
    assert!(!parent.try_exists().unwrap(), "Orphaned directory remained after crash recovery");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:06:50.400Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189610400",
    "title": "Transactional Pre-Mutation Persistence of Sandbox Isolation Mounts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "7422bd849ad7c021ca7eace163912a9c7f9920c312b4ab181c8c34e9b4a6ce63"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:06:50.400Z"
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
  "auth_token": "b1513efddf90745371adc014d0197a0a8ed3cb5f21ffc567f7f087ad7fe3ebf7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

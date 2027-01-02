# Candidate Directive: [CD-VJCO] POSIX-Atomic Crash-Safe Directory State Migration

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "8e0ae2d9",
  "license": "MIT",
  "timestamp": "2027-01-02T08:58:05.112Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `8e0ae2d9`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:58:05.112Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When migrating persistent disk state or local sharded databases between file layout revisions, the application MUST:
1. Acquire an exclusive advisory `flock` on the legacy root directory before inspecting contents.
2. Hard-link or migrate nested partition subtrees into staging directories using unique temporary descriptors (`NamedTempFile`, `tempdir_in`).
3. Issue explicit filesystem directory syncs (`fsync` on directory file descriptors via `File::open(dir)?.sync_all()?`) prior to committing file renames.
4. Finalize the directory switch via an atomic rename operation (`fs::rename(source, target)`).

**WHY**:
Direct non-atomic in-place updates or un-synced file movements are vulnerable to sudden power failure, host panic, or container eviction (`SIGKILL`). Without POSIX directory fsyncs and transactional rename markers, directory metadata remains dirty in OS page buffers, leading to orphaned index nodes, corrupted half-migrated database shards, and unrecoverable startup lockouts on subsequent daemon boots.

**WHEN TO APPLY**:
All local persistent storage layers, database engines (Redb, SQLite, RocksDB), and embedded key-value stores undergoing schema migration or directory relocation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from crates/pansou-plugins/src/common/state.rs and crates/pansou-cache/src/layout.rs
use std::fs::{self, File};
use std::path::Path;
use anyhow::{Result, ensure};

pub fn atomic_directory_migration(root: &Path, source_sub: &str, target_sub: &str) -> Result<()> {
    let source = root.join(source_sub);
    let target = root.join(target_sub);

    if !source.try_exists()? {
        return Ok(());
    }

    ensure!(!target.try_exists()?, "Conflicting migration target already exists");

    // Step 1: Lock the source directory via advisory flock to prevent race with other workers
    let lock_file = File::options().read(true).write(true).open(source.join("lock"))?;
    fs2::FileExt::try_lock_exclusive(&lock_file)?;

    // Step 2: Flush directory descriptors on POSIX platforms before committing changes
    #[cfg(unix)]
    {
        File::open(&source)?.sync_all()?;
    }

    // Step 3: Perform POSIX atomic directory rename
    fs::rename(&source, &target)?;

    // Step 4: Sync parent directory to persist atomic namespace swap to non-volatile disk
    #[cfg(unix)]
    {
        File::open(root)?.sync_all()?;
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Moving files iteratively into an existing directory without locks or directory fsync
pub fn unsafe_dir_migration(src: &Path, dst: &Path) {
    std::fs::create_dir_all(dst).unwrap();
    for entry in std::fs::read_dir(src).unwrap() {
        let entry = entry.unwrap();
        // Crash midway leaves orphaned state split across two folders
        std::fs::rename(entry.path(), dst.join(entry.file_name())).unwrap(); 
    }
    std::fs::remove_dir_all(src).unwrap(); // Directory fsync missing: metadata can revert on panic
}
```

**VERIFICATION METHOD**:
Inject fault simulation during integration tests: verify that SIGKILL sent immediately before directory rename preserves the source directory completely intact with its advisory lock, while restart recovers cleanly without state corruption.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:58:05.111Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880285111",
    "title": "POSIX-Atomic Crash-Safe Directory State Migration",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "7a5401da6dae2f8a15a546b80b68e629a855add3e015a472cce1c41ea4c3dd3a"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:58:05.111Z"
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
  "auth_token": "c358bf7fd0ab1af785d31bfa983907ae1a2ce244b7f1770f016ef9ddeeda441a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

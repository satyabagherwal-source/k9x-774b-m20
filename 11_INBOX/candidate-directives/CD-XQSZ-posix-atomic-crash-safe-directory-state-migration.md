# Candidate Directive: [CD-XQSZ] POSIX-Atomic Crash-Safe Directory State Migration

<!-- PROVENANCE_START
{
  "source_repository": "fish2018-pansou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:59:47.815Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fish2018-pansou-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018-pansou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:59:47.815Z`  
> **Learning ID**: `LEARN-EVO-fish2018-pansou-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:59:48.083Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880388083",
    "title": "POSIX-Atomic Crash-Safe Directory State Migration",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018-pansou-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3af1521a599973e54e252c3e70b42b4352c2d5510338b5032b6de20da4ca0a84"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:59:48.083Z"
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
  "auth_token": "781fd90441044dde13dfd1e1d5818abb9d0aec6c2ec4768aa558d704414197ff"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

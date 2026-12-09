# Candidate Directive: [CD-LK6A] Identity Verification for Concurrent File-System Locks via Inode and Device Matching

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T10:30:12.164Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T10:30:12.164Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When acquiring a file-system advisory lock on a lockfile residing in a directory subject to concurrent lifecycle operations (such as unlinking, pruning, or directory rename rotations), the lock acquirer **MUST** verify that the file descriptor held matches the current directory entry by checking `(st_dev, st_ino)` equality between the open handle and a subsequent `stat` on the target path while holding the lock. If they differ or the path is missing, the acquirer **MUST** close the handle and retry with a bounded backoff loop.

**WHY**:
In concurrent architectures, a cleanup daemon may hold the lock, rename the active directory to `<dir>.cleanup.<pid>`, and drop the lock prior to deletion. A concurrent worker executing `open()` can open `lockfile` before the rename, but block waiting for `flock()` until after the rename completes. When it wakes up, it holds an exclusive lock on an *orphaned, renamed file*, while another new process creates a fresh directory and lockfile at the original path. Both processes execute simultaneously believing they have exclusive access, causing state tearing, split-brain executive daemons, and corrupted configurations.

**WHEN TO APPLY**:
All POSIX daemon/CLI systems implementing file-based mutual exclusion where the lockfile or its enclosing directory can be unlinked, archived, or rotated.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{DirBuilder, File};
use std::os::unix::fs::{DirBuilderExt, MetadataExt};
use std::path::Path;
use anyhow::{Context, Result, bail};

const MAX_LOCK_ATTEMPTS: usize = 100;

pub fn acquire_verified_lock(lock_path: &Path) -> Result<File> {
    let parent = lock_path.parent().context("Lock path must have a parent directory")?;

    for attempt in 0..MAX_LOCK_ATTEMPTS {
        DirBuilder::new()
            .recursive(true)
            .mode(0o700)
            .create(parent)?;

        let lock_file = match open_lock_file(lock_path) {
            Ok(file) => file,
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => continue,
            Err(err) => return Err(err).context("Failed to open lockfile"),
        };

        // Acquire advisory lock (blocking)
        lock_file.lock().context("Failed to acquire advisory lock")?;

        // Extract metadata from the locked file descriptor
        let locked_meta = lock_file.metadata().context("Failed to stat locked file handle")?;

        // Re-stat the filesystem path to ensure no rename/unlink occurred before lock acquisition
        match std::fs::metadata(lock_path) {
            Ok(current_meta) if (current_meta.dev(), current_meta.ino()) == (locked_meta.dev(), locked_meta.ino()) => {
                // Inode and device match: lock is valid and bound to active path
                return Ok(lock_file);
            }
            Ok(_) => {
                // Inode changed: directory or file was replaced under us; drop lock and retry
            }
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:12.322Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812212322",
    "title": "Identity Verification for Concurrent File-System Locks via Inode and Device Matching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox-flox-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e1f0fd52333884e89ca264507186733b45551c5a749293f6fb3a0cdc61b737ee"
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
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:12.322Z"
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
  "auth_token": "3f1f864540b2ce4568412389cf256a32a1abbf80b69f6b4c7fbad881cccc93a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-LGH2] Identity Verification for Concurrent File-System Locks via Inode and Device Matching

<!-- PROVENANCE_START
{
  "source_repository": "flox/flox",
  "source_url": "https://github.com/flox/flox",
  "source_version": "a583b2b6",
  "license": "GPL-2.0",
  "timestamp": "2026-12-09T10:30:07.526Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flox-flox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox/flox](https://github.com/flox/flox) (Revision: `a583b2b6`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-09T10:30:07.526Z`  
> **Learning ID**: `learn-github-flox-flox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                // Path vanished; directory was renamed during open; drop lock and retry
            }
            Err(err) => return Err(err).context("Failed to stat lock path on filesystem"),
        }
    }

    bail!(
        "Failed to lock {}: lock path was replaced {} consecutive times",
        lock_path.display(),
        MAX_LOCK_ATTEMPTS
    );
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blind lock acquisition without inode confirmation
pub fn bad_acquire_lock(lock_path: &Path) -> Result<File> {
    let file = File::open(lock_path)?;
    file.lock()?; // BUG: The file might have been renamed or unlinked while waiting for the lock!
    Ok(file)
}
```

**VERIFICATION METHOD**:
Simulate TOCTOU directory replacement using parallel threads:
Thread A continuously opens and locks `state.lock`. Thread B renames the parent directory and recreates it. Assert that Thread A never returns a lock handle whose `ino()` does not match `stat(lock_path).ino()`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:07.525Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812207525",
    "title": "Identity Verification for Concurrent File-System Locks via Inode and Device Matching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox/flox",
    "source_uri": "https://github.com/flox/flox",
    "source_version": "HEAD",
    "content_hash": "dafdaaacb770008d6b0e32b8f68fbb44c5a69c413dbf2489f6513732b90bffa2"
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
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:07.525Z"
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
  "auth_token": "e4bd17fdef86a801e0ffd25d2c19810244f2b72519d3aad61251d5ae38e8f430"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

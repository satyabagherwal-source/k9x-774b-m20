# Candidate Directive: [CD-NAHH] POSIX-Guarded Atomic Migration and Crash-Resistant State File Operations

<!-- PROVENANCE_START
{
  "source_repository": "fish2018-pansou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T09:16:19.309Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fish2018-pansou-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018-pansou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T09:16:19.309Z`  
> **Learning ID**: `LEARN-EVO-fish2018-pansou-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
File-based persistence layers handling sensitive runtime states (such as authentication tokens, credentials, and local database directories) MUST enforce:
1. Directory path isolation via strict file creation permissions (`0o700` for directories, `0o600` for files on Unix).
2. Process exclusivity via non-blocking file locking (`flock` / `try_lock`).
3. Atomic mutations via the write-flush-fsync-rename dance (writing to a unique `NamedTempFile` on the *same filesystem/directory*, explicitly calling `sync_all()`, then persisting via atomic `rename`).
4. Explicit directory fsync (`File::open(parent_dir)?.sync_all()`) to guarantee directory entry updates hit physical disk platters before marking state valid.

**WHY**:
Writing directly to target config/state files results in truncated or zero-byte files when the host process experiences unexpected termination, power loss, or OOM crashes mid-write. Omitting the parent directory sync means the file data is persisted to disk blocks, but the directory entry indexing the file is not flushed from the filesystem journal, leading to state disappearance on reboot.

**WHEN TO APPLY**:
All file-based caches, key-value stores, credential vaults, and configuration managers running on POSIX systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, File};
use std::io::Write;
use std::path::Path;
use anyhow::{Context, Result, ensure};

pub fn atomic_write_private_state(
    dir: &Path,
    filename: &str,
    data: &[u8],
    max_limit: u64,
) -> Result<()> {
    ensure!(data.len() as u64 <= max_limit, "Payload exceeds size quota");

    // 1. Ensure directory has strictly 0o700 permissions
    fs::create_dir_all(dir)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let meta = fs::metadata(dir)?;
        if meta.permissions().mode() & 0o077 != 0 {
            fs::set_permissions(dir, fs::Permissions::from_mode(0o700))?;
        }
    }

    // 2. Write to atomic temp file inside the target directory
    let mut temp = tempfile::NamedTempFile::new_in(dir)
        .context("Failed to initialize tempfile in target partition")?;
    
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        temp.as_file().set_permissions(fs::Permissions::from_mode(0o600))?;
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:16:19.540Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798708579540",
    "title": "POSIX-Guarded Atomic Migration and Crash-Resistant State File Operations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018-pansou-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9b8d26b4c7c0095eb7a21700558367a336f4739278adb87a3b0372836192b324"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:16:19.540Z"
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
  "auth_token": "87f5a3f95f01d47d36818f5d52d09ff7d4aab21071b5f3de3a7be9a415594e2a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

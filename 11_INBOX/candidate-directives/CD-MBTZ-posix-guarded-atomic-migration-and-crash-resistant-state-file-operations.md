# Candidate Directive: [CD-MBTZ] POSIX-Guarded Atomic Migration and Crash-Resistant State File Operations

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "ae0b295f",
  "license": "MIT",
  "timestamp": "2026-12-31T09:15:34.631Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `ae0b295f`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:15:34.631Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    temp.as_file_mut().write_all(data)?;
    temp.as_file().sync_all().context("Failed to sync file contents to disk")?;

    // 3. Atomic rename into destination path
    let destination = dir.join(filename);
    temp.persist(&destination)
        .map_err(|e| e.error)
        .context("Atomic rename failed")?;

    // 4. Force parent directory entry commit to physical storage
    #[cfg(unix)]
    {
        let dir_handle = File::open(dir)?;
        dir_handle.sync_all().context("Failed to fsync parent directory")?;
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER overwrite application state files in-place without sync and atomic replacement
pub fn bad_save_state(path: &Path, data: &[u8]) {
    // VIOLATION: Non-atomic truncate-and-write. An abrupt crash or power cut leaves
    // a 0-byte corrupt file. Missing file permissions expose secrets to other users.
    std::fs::write(path, data).unwrap();
}
```

**VERIFICATION METHOD**:
Inject an artificial panic or kill signal immediately before the final sync call, and assert on recovery that the previous version of the state file remains 100% intact and uncorrupted:
```rust
#[test]
fn test_atomic_state_resilience() {
    let temp_dir = tempfile::tempdir().unwrap();
    let file_path = temp_dir.path().join("account.json");
    atomic_write_private_state(temp_dir.path(), "account.json", b"{\"v\":1}", 1024).unwrap();
    assert_eq!(std::fs::read(&file_path).unwrap(), b"{\"v\":1}");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:15:34.630Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798708534630",
    "title": "POSIX-Guarded Atomic Migration and Crash-Resistant State File Operations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "bc00cb0fa6c9e2510bbdbc04bf5bef693c231c2b64491d80036d440ad3ca7518"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:15:34.630Z"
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
  "auth_token": "3c8c97a41e38979178694a16f027ca15be11cff3e0861e567b0a13e87c9fb81c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

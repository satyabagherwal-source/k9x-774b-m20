# Candidate Directive: [CD-I9PU] Atomic Credential Persistence and Pre-Rename Permission Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Kuberwastaken/claurst",
  "source_url": "https://github.com/Kuberwastaken/claurst",
  "source_version": "30f41829",
  "license": "GPL-3.0",
  "timestamp": "2026-12-11T10:02:59.634Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuberwastaken-claurst",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) (Revision: `30f41829`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-11T10:02:59.634Z`  
> **Learning ID**: `learn-github-kuberwastaken-claurst`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting sensitive application state (credentials, tokens, secrets, encryption keys) to the filesystem, the process MUST write the payload to a distinct temporary file on the exact same physical filesystem mount, MUST set the file permissions to owner-only read/write (`0o600` on POSIX) BEFORE modifying the directory entry, and MUST atomically overwrite the target file via filesystem rename. The temporary file MUST NEVER be left world-readable or group-readable at any point in its creation lifecycle.

**WHY**:
Standard file truncation/overwrite (`std::fs::write`, `open(O_WRONLY | O_CREAT | O_TRUNC)`) creates a window of vulnerability where a process crash or disk-full condition leaves a zero-byte file, permanently erasing user authentication state. Concurrently, setting permissions *after* renaming leaves a race window where another local process can open and read credentials before permissions are tightened. If the temporary file is created on a different physical mount, `rename` fails with `EXDEV` (cross-device link), resulting in non-atomic copy-and-delete operations.

**WHEN TO APPLY**:
Apply to all file writes involving API keys, session tokens, cryptographic keyrings, and configuration states across all platforms supporting POSIX file attributes or Windows DACLs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{File, OpenOptions};
use std::io::Write;
use std::path::{Path, PathBuf};

#[cfg(unix)]
use std::os::unix::fs::{OpenOptionsExt, PermissionsExt};

pub fn atomic_save_restricted<P: AsRef<Path>>(target_path: P, content: &[u8]) -> std::io::Result<()> {
    let target = target_path.as_ref();
    let parent = target.parent().unwrap_or_else(|| Path::new("."));

    // Ensure parent directory exists with owner-only access (0o700)
    std::fs::create_dir_all(parent)?;
    #[cfg(unix)]
    {
        let parent_perms = std::fs::Permissions::from_mode(0o700);
        let _ = std::fs::set_permissions(parent, parent_perms);
    }

    // Generate PID + monotonic timestamp temporary file in the same directory (same mount point)
    let tmp_file_name = format!(
        ".{}.tmp-{}-{}",
        target.file_name().and_then(|n| n.to_str()).unwrap_or("secret"),
        std::process::id(),
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap_or_default()
            .as_nanos()
    );
    let tmp_path = parent.join(tmp_file_name);

    // Create file with atomic 0o600 mode on POSIX systems directly at creation time
    let mut options = OpenOptions::new();
    options.write(true).create_new(true);

    #[cfg(unix)]
    {
        options.mode(0o600);
    }

    let mut file = match options.open(&tmp_path) {
        Ok(f) => f,
        Err(e) => {
            // Clean up any stale artifact on failure
            let _ = std::fs::remove_file(&tmp_path);
            return Err(e);
        }
    };

    // Write buffer and flush fully to physical media
    if let Err(e) = file.write_all(content).and_then(|_| file.sync_all()) {
        drop(file);
        let _ = std::fs::remove_file(&tmp_path);
        return Err(e);
    }
    drop(file);

    // Double-verify permissions on POSIX before renaming into live target
    #[cfg(unix)]
    {
        let perms = std::fs::Permissions::from_mode(0o600);
        let _ = std::fs::set_permissions(&tmp_path, perms);
    }

    // Atomic filesystem metadata pointer swap
    if let Err(e) = std::fs::rename(&tmp_path, target) {
        let _ = std::fs::remove_file(&tmp_path);
        return Err(e);
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER write credentials directly to the target file.
// Truncates target to 0 bytes before writing; crash mid-write wipes file completely.
// File inherits default umask (e.g. 022 -> mode 644), making secrets world-readable!
pub fn bad_save_credentials(path: &Path, secrets_json: &str) {
    let _ = std::fs::write(path, secrets_json); // Vulnerable to data loss & eavesdropping
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        // TOCTOU Race: Window of time exists between write and set_permissions
        let _ = std::fs::set_permissions(path, std::fs::Permissions::from_mode(0o600));
    }
}
```

**VERIFICATION METHOD**:
Implement an automated integration test that asserts:
1. File permissions on POSIX are strictly `0o600`.
2. A crash/thread abort injected prior to rename leaves the target file untouched.
3. Verify via `lsof` / file descriptors that no intermediary world-readable handles are leaked.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:02:59.632Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796983379632",
    "title": "Atomic Credential Persistence and Pre-Rename Permission Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuberwastaken/claurst",
    "source_uri": "https://github.com/Kuberwastaken/claurst",
    "source_version": "HEAD",
    "content_hash": "18d8b365951ab445c0ba25eca725ddb7765c069442abd63abb8a53f98fc6770e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:02:59.632Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "3eea472313da18db9bb8c6c4b3d139b590d6a3ea61a4e1ede903b45a38b9748e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

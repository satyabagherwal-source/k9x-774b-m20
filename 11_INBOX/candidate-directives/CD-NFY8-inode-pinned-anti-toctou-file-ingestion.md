# Candidate Directive: [CD-NFY8] Inode-Pinned Anti-TOCTOU File Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "bb4ddd93",
  "license": "AGPL-3.0",
  "timestamp": "2027-01-01T09:04:07.040Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `bb4ddd93`).  
> **License**: AGPL-3.0 | **Timestamp**: `2027-01-01T09:04:07.040Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When opening security-critical system resources (such as Custom CA PEM bundles, session vaults, or authentication keys) from user-specified file paths, code MUST open the file using symlink-rejection flags (`O_NOFOLLOW | O_NONBLOCK` on POSIX, `FILE_FLAG_OPEN_REPARSE_POINT` on Windows) and MUST verify that the metadata obtained prior to path resolution strictly matches the opened file descriptor (`fstat`) metadata by verifying matching `st_dev` and `st_ino`. It MUST NOT rely solely on path canonicalization.

**WHY**:
Standard `std::fs::canonicalize` followed by `std::fs::File::open` is vulnerable to Time-of-Check to Time-of-Use (TOCTOU) race conditions. An unprivileged attacker can replace a validated path with a symbolic link or hard link to an arbitrary target (e.g., `/etc/shadow`, credentials in other directories) between the initial check and the file descriptor open call. Furthermore, non-blocking flags prevent FIFO or named-pipe deadlocks where the process hangs indefinitely during open.

**WHEN TO APPLY**:
Apply in any filesystem operations involving TLS certificates, private keys, credential vaults, or configuration files loaded by utilities executing with elevated privileges or processing untrusted local input.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{File, OpenOptions};
use std::io::{self, Read};
use std::path::Path;

pub const MAX_SAFE_PEM_BYTES: usize = 1024 * 1024; // 1 MiB hard ceiling

pub fn read_secure_file(path: &Path) -> io::Result<Vec<u8>> {
    let canonical = std::fs::canonicalize(path)?;
    let pre_meta = std::fs::symlink_metadata(&canonical)?;
    if !pre_meta.is_file() {
        return Err(io::Error::new(
            io::ErrorKind::InvalidInput,
            "Target path is not a regular file",
        ));
    }

    let mut options = OpenOptions::new();
    options.read(true);

    #[cfg(unix)]
    {
        use std::os::unix::fs::OpenOptionsExt;
        #[cfg(target_os = "linux")]
        let flags = 0x0002_0000 | 0x0000_0800; // O_NOFOLLOW | O_NONBLOCK
        #[cfg(target_os = "macos")]
        let flags = 0x0000_0100 | 0x0000_0004; // O_NOFOLLOW | O_NONBLOCK
        #[cfg(not(any(target_os = "linux", target_os = "macos")))]
        let flags = 0;
        options.custom_flags(flags);
    }
    #[cfg(windows)]
    {
        use std::os::windows::fs::OpenOptionsExt;
        options.custom_flags(0x0020_0000); // FILE_FLAG_OPEN_REPARSE_POINT
    }

    let file = options.open(&canonical)?;
    let fd_meta = file.metadata()?;

    if !fd_meta.is_file() {
        return Err(io::Error::new(
            io::ErrorKind::InvalidInput,
            "Opened descriptor is not a regular file",
        ));
    }

    #[cfg(unix)]
    {
        use std::os::unix::fs::MetadataExt;
        if (pre_meta.dev(), pre_meta.ino()) != (fd_meta.dev(), fd_meta.ino()) {
            return Err(io::Error::new(
                io::ErrorKind::PermissionDenied,
                "TOCTOU violation detected: file identity changed during open",
            ));
        }
    }
    #[cfg(windows)]
    {
        use std::os::windows::fs::MetadataExt;
        if fd_meta.file_attributes() & 0x0000_0400 != 0 {
            return Err(io::Error::new(
                io::ErrorKind::PermissionDenied,
                "Reparse point detected on Windows handle",
            ));
        }
    }

    let mut buf = Vec::new();
    file.take((MAX_SAFE_PEM_BYTES as u64) + 1).read_to_end(&mut buf)?;
    if buf.len() > MAX_SAFE_PEM_BYTES {
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            format!("File payload exceeded {} bytes limit", MAX_SAFE_PEM_BYTES),
        ));
    }

    Ok(buf)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive path check followed by open
pub fn unsafe_read_ca(path: &Path) -> std::io::Result<Vec<u8>> {
    // VULNERABLE: Attacker flips path to symlink right after metadata check
    if path.is_file() {
        // Blocks indefinitely if target is a FIFO / named pipe
        // Dereferences rogue symlink if swapped here
        return std::fs::read(path);
    }
    Err(std::io::Error::new(std::io::ErrorKind::NotFound, "not a file"))
}
```

**VERIFICATION METHOD**:
Verify using a concurrent test harness: spawn a thread continuously swapping a file between a valid file and a symlink via `renameat2(..., RENAME_EXCHANGE)` while calling `read_secure_file`. Ensure that the call either successfully returns the valid file or fails with `PermissionDenied` / `InvalidInput`, but never reads the symlink destination.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:07.037Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794247037",
    "title": "Inode-Pinned Anti-TOCTOU File Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "aa9802a455cc660f2bc4efca773690f5292bcdeafe5248e346e4a8ad08004839"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:07.037Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d59f6c507c3b836d4db135dfb7e6b289e3bc607affd7b8c78db5bb12e13d93f2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

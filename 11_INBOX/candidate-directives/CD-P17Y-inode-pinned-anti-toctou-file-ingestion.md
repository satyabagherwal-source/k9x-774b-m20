# Candidate Directive: [CD-P17Y] Inode-Pinned Anti-TOCTOU File Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:05:21.016Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:05:21.016Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:05:21.257Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794321257",
    "title": "Inode-Pinned Anti-TOCTOU File Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9cdb1cb0f37c6203f5cb10a9b64ee1558b8c21539348133a0b6fb83c5682d23f"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:05:21.258Z"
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
  "auth_token": "b8aaaab5fc4034445e8f6b376aa6a6a7c51795e3f83a1ff22d2671da16ccbe76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-J0E5] Atomic Credential Persistence and Pre-Rename Permission Invariant

<!-- PROVENANCE_START
{
  "source_repository": "kuberwastaken-claurst-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T10:03:34.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuberwastaken-claurst-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuberwastaken-claurst-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T10:03:34.043Z`  
> **Learning ID**: `LEARN-EVO-kuberwastaken-claurst-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:03:34.201Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796983414201",
    "title": "Atomic Credential Persistence and Pre-Rename Permission Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kuberwastaken-claurst-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4e9cae8189886ea0ffc3c4b1a22c4ff0d4bf5d21e42ac86c67e12274fa69ec20"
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:03:34.202Z"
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
  "auth_token": "34554533cb4e08b93d4119341451feb19bd63505f5d8c5156e8bbaee24c4bf83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

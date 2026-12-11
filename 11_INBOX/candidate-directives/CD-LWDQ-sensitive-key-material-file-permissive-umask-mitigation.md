# Candidate Directive: [CD-LWDQ] Sensitive Key Material File Permissive Umask Mitigation

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "2b48cc06",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T08:41:50.126Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `2b48cc06`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T08:41:50.126Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When creating or opening files that store ephemeral cryptographic session keys, SSL keylogs, or TLS certificates (`SSLKEYLOGFILE`), Unix filesystems MUST be explicitly restricted using POSIX creation modes `0o600` (read/write for owner only) on the `OpenOptions` before file descriptor allocation.

**WHY**:
By default, standard file creation in high-level runtimes respects the ambient process `umask`. If a process runs under a permissive umask (e.g., `0000` or `0022`), files created without explicit modes become world-readable (`0o666` or `0o644`). An unprivileged local attacker or container-sharing process can read the symmetric traffic keys from the keylog file and decrypt TLS network traffic in real time.

**WHEN TO APPLY**:
Any logging component, key-export mechanism, certificate cache, private key persistence layer, or credential dumper across Unix/POSIX platforms.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{File, OpenOptions};
use std::path::Path;
use std::io;

#[cfg(unix)]
use std::os::unix::fs::OpenOptionsExt;

pub fn open_exclusive_keylog(path: &Path) -> io::Result<File> {
    let mut options = OpenOptions::new();
    options.append(true).create(true);

    #[cfg(unix)]
    options.mode(0o600); // Strictly owner read/write; overrides ambient process umask leak

    options.open(path)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Default file creation leaks keys based on process umask
pub fn open_insecure_keylog(path: &Path) -> io::Result<File> {
    // VULNERABILITY: Under umask 0000 or 0022, creates world-readable file
    OpenOptions::new()
        .append(true)
        .create(true)
        .open(path)
}
```

**VERIFICATION METHOD**:
Integration test on Linux/macOS asserting explicit POSIX permissions via `std::os::unix::fs::PermissionsExt`:
```rust
#[cfg(unix)]
#[test]
fn test_file_permissions_are_strict_0600() {
    use std::os::unix::fs::PermissionsExt;
    let temp_file = tempfile::NamedTempFile::new().unwrap();
    let file = open_exclusive_keylog(temp_file.path()).unwrap();
    let metadata = file.metadata().unwrap();
    let mode = metadata.permissions().mode() & 0o777;
    assert_eq!(mode, 0o600, "File mode must be exactly 0o600");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:41:50.126Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978510126",
    "title": "Sensitive Key Material File Permissive Umask Mitigation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "b0f022df8226a0b804206642efe3911531242d47e0ef84c05322056d7c0cd077"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:41:50.126Z"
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
  "auth_token": "87446378df0a3fe9e7731df12d2c1a6033eb04d30193d0d31374fce2da1ee6e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

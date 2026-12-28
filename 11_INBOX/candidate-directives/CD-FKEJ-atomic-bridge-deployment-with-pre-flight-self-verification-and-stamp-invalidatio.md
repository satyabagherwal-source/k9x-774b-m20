# Candidate Directive: [CD-FKEJ] Atomic Bridge Deployment with Pre-Flight Self-Verification and Stamp Invalidation

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang/skills-manager",
  "source_url": "https://github.com/xingkongliang/skills-manager",
  "source_version": "28c9f62e",
  "license": "MIT",
  "timestamp": "2026-12-28T10:43:17.131Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingkongliang-skills-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) (Revision: `28c9f62e`).  
> **License**: MIT | **Timestamp**: `2026-12-28T10:43:17.131Z`  
> **Learning ID**: `learn-github-xingkongliang-skills-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When publishing, updating, or bootstrapping external helper binaries or CLI shims from a parent GUI application, the system MUST NOT copy or overwrite the target binary in-place, and MUST NOT rely on filesystem timestamps or exit codes alone. 

The system MUST:
1. Invalidate an external marker/stamp file prior to touching the filesystem.
2. Write the executable payload to a staging sibling file on the same filesystem mount point.
3. Apply executable permissions (`0o755` on Unix).
4. Spawn the staged binary with platform-appropriate GUI flags (e.g., `CREATE_NO_WINDOW` on Windows) and assert complete version string equality via stdout.
5. Execute an atomic rename across the destination target, retrying exclusively on OS sharing violations (Windows error 32).
6. Commit the stamp file only after the rename succeeds.

**WHY**:
In-place binary replacement fails catastrophically on Windows if an agent or background scanner has the binary mapped into memory (`ERROR_ACCESS_DENIED` or `ERROR_SHARING_VIOLATION`). If an installer or parent process crashes mid-write, a zero-byte or partially written binary remains on PATH. 

Subordinate agents executing this corrupt binary will either crash, hang, or invoke incompatible APIs. The stamp file acts as a cryptographic/semantic fence: downstream consumers verify the presence and contents of `.version` before executing the binary.

**WHEN TO APPLY**:
- Desktop frameworks (Tauri, Electron) bundling command-line utilities.
- Self-updating agent runtimes and daemon bridge installers.
- Any process exposing a dynamic binary interface across OS user boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Production Pattern: Rust (Tauri Subprocess Manager)
use anyhow::{bail, Context, Result};
use std::path::{Path, PathBuf};
use std::process::Command;

pub fn publish_bridge_binary(
    source_exe: &Path,
    dest_dir: &Path,
    bin_name: &str,
    expected_version: &str,
) -> Result<PathBuf> {
    let target = dest_dir.join(bin_name);
    let stamp_file = dest_dir.join(".version");
    let staged = dest_dir.join(format!(".{bin_name}.staged"));

    // 1. Fast-Path: Valid stamp and existing binary matches expected version
    if let Ok(stamp) = std::fs::read_to_string(&stamp_file) {
        if stamp.trim() == expected_version && target.is_file() {
            return Ok(target);
        }
    }

    // 2. Invalidate: Remove stamp first to signal distrust to external callers
    let _ = std::fs::remove_file(&stamp_file);

    std::fs::create_dir_all(dest_dir)
        .with_context(|| format!("Failed to create bridge directory {}", dest_dir.display()))?;

    // 3. Staged copy beside target (guarantees same filesystem for atomic rename)
    let _ = std::fs::remove_file(&staged);
    std::fs::copy(source_exe, &staged)
        .with_context(|| format!("Failed copying to staging path {}", staged.display()))?;

    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(&staged, std::fs::Permissions::from_mode(0o755))
            .context("Failed setting executable permissions (0755)")?;
    }

    // 4. Pre-flight verification: Execute staged binary without GUI flash
    let mut cmd = Command::new(&staged);
    #[cfg(target_os = "windows")]
    {
        use std::os::windows::process::CommandExt;
        cmd.creation_flags(0x08000000); // CREATE_NO_WINDOW
    }
    let output = cmd
        .arg("--version")
        .output()
        .with_context(|| format!("Pre-flight verification failed for {}", staged.display()))?;

    if !output.status.success() {
        let _ = std::fs::remove_file(&staged);
        bail!("Staged CLI --version exited with status: {}", output.status);
    }

    let stdout_clean = String::from_utf8_lossy(&output.stdout);
    let reported_version = stdout_clean.split_whitespace().last().unwrap_or_default();
    if reported_version != expected_version {
        let _ = std::fs::remove_file(&staged);
        bail!("Version mismatch: expected '{expected_version}', got '{reported_version}'");
    }

    // 5. Atomic rename loop handling transient Windows sharing violations (AV scanners)
    const ERROR_SHARING_VIOLATION: i32 = 32;
    let mut attempts = 0;
    loop {
        match std::fs::rename(&staged, &target) {
            Ok(()) => break,
            Err(e) if cfg!(windows) && e.raw_os_error() == Some(ERROR_SHARING_VIOLATION) => {
                attempts += 1;
                if attempts > 20 {
                    let _ = std::fs::remove_file(&staged);
                    return Err(e).context("Sharing violation timeout replacing target binary");
                }
                std::thread::sleep(std::time::Duration::from_millis(100));
            }
            Err(e) => {
                let _ = std::fs::remove_file(&staged);
                return Err(e).context("Atomic rename from staged to target failed");
            }
        }
    }

    // 6. Write stamp file marking the binary trusted
    std::fs::write(&stamp_file, expected_version)
        .with_context(|| format!("Failed to commit stamp file {}", stamp_file.display()))?;

    Ok(target)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct in-place copy without verification or stamp fencing
pub fn bad_publish(source: &Path, target: &Path) {
    // BUG 1: If target is executing, Windows throws ERROR_ACCESS_DENIED.
    // BUG 2: If power loss occurs mid-copy, target contains corrupt/partial bytes.
    // BUG 3: External agent reading target immediately cannot verify if write completed.
    std::fs::copy(source, target).unwrap();
}
```

**VERIFICATION METHOD**:
Automated integration test executing concurrently during active child process invocation:
1. Spawn a lingering subprocess from `target`.
2. Invoke `publish_bridge_binary` with a simulated new version.
3. Assert that intermediate failures do not delete the old executable, that staged files are cleaned up upon failure, and that the `.version` stamp strictly reflects verified binaries.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T10:43:17.128Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798454597128",
    "title": "Atomic Bridge Deployment with Pre-Flight Self-Verification and Stamp Invalidation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingkongliang/skills-manager",
    "source_uri": "https://github.com/xingkongliang/skills-manager",
    "source_version": "HEAD",
    "content_hash": "38de6de75ecaed330430f130a2f6589e92398686ba116d29ab521eb110c61419"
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
        "Harvested/verified timestamp recorded: 2026-12-28T10:43:17.128Z"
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
  "auth_token": "d98e0cbdb6c8e43ab343c73b949c93321b1a73a5f4c44eaae5a7771f77d157b5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

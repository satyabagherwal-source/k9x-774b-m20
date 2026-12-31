# Candidate Directive: [CD-QUW0] Atomic Symlink-Preserving Configuration Mutation Rule

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "ede4a956",
  "license": "MIT",
  "timestamp": "2026-12-31T08:51:06.336Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `ede4a956`).  
> **License**: MIT | **Timestamp**: `2026-12-31T08:51:06.336Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting configuration or state files over existing paths, software MUST detect symbolic links before executing atomic file replacements (write-to-temp-then-rename). If the target path is a symlink, the process MUST resolve the final canonical physical file target via bounded iteration (maximum 40 traversals to prevent infinite link loops) and execute the atomic replacement on the resolved physical path directly. Software MUST NOT execute `rename(tmp, symlink_path)`, as POSIX and Windows filesystem semantics will destroy the symlink pointer and replace it with a regular file, breaking external dotfile/vault managers.

**WHY**:
Developer dotfiles and agent configurations are frequently symlinked across partitions or into synchronization vaults (e.g., Chezmoi, Nix, Git submodules, Obsidian vaults). Standard atomic writes create a temporary file and issue a rename syscall over the target. On POSIX filesystems (`rename(2)`) and Windows (`SetFileInformationByHandle`), overwriting a symlink severs the link and turns it into a standalone file. Unresolved recursive links trigger stack overflows or denial-of-service hangs unless explicitly bounded.

**WHEN TO APPLY**:
Any configuration manager, CLI tool, or state store that writes to user configuration paths (e.g., `~/.config/...`, `~/.sleepytoken/config.toml`, dotfile targets) in Rust, C++, Go, or Python.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, OpenOptions};
use std::io::{ErrorKind, Write};
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};
use anyhow::{bail, Context, Result};

static TEMP_SEQUENCE: AtomicU64 = AtomicU64::new(0);

pub fn resolve_symlink_bounded(path: &Path, max_depth: usize) -> Result<PathBuf> {
    if let Ok(real) = fs::canonicalize(path) {
        return Ok(real);
    }
    let mut current = path.to_path_buf();
    for _ in 0..max_depth {
        let meta = match fs::symlink_metadata(&current) {
            Ok(m) => m,
            Err(_) => return Ok(current),
        };
        if !meta.file_type().is_symlink() {
            return Ok(current);
        }
        let target = fs::read_link(&current)
            .with_context(|| format!("reading link {}", current.display()))?;
        current = if target.is_absolute() {
            target
        } else {
            current.parent().unwrap_or_else(|| Path::new(".")).join(target)
        };
    }
    bail!("too many levels of symbolic links at {}", path.display());
}

pub fn atomic_write_preserving_links(target_path: &Path, content: &[u8]) -> Result<()> {
    // Retain link target if it is a symlink
    let target_physical = if fs::symlink_metadata(target_path)
        .map(|m| m.file_type().is_symlink())
        .unwrap_or(false)
    {
        resolve_symlink_bounded(target_path, 40)?
    } else {
        target_path.to_path_buf()
    };

    let parent = target_physical
        .parent()
        .filter(|p| !p.as_os_str().is_empty())
        .unwrap_or_else(|| Path::new("."));
    fs::create_dir_all(parent)
        .with_context(|| format!("creating directory {}", parent.display()))?;

    let seq = TEMP_SEQUENCE.fetch_add(1, Ordering::Relaxed);
    let tmp_path = parent.join(format!(
        ".tmp-{}-{seq}.swap",
        std::process::id()
    ));

    let write_res = (|| -> Result<()> {
        let mut file = OpenOptions::new()
            .write(true)
            .create_new(true)
            .open(&tmp_path)
            .with_context(|| format!("creating temp file {}", tmp_path.display()))?;
        file.write_all(content)
            .with_context(|| format!("writing temp file {}", tmp_path.display()))?;
        file.flush()
            .with_context(|| format!("flushing temp file {}", tmp_path.display()))?;
        file.sync_all()
            .with_context(|| format!("syncing temp file {}", tmp_path.display()))?;
        Ok(())
    })();

    if let Err(e) = write_res {
        let _ = fs::remove_file(&tmp_path);
        return Err(e);
    }

    if let Err(e) = fs::rename(&tmp_path, &target_physical) {
        let _ = fs::remove_file(&tmp_path);
        return Err(e).with_context(|| {
            format!(
                "renaming {} to {}",
                tmp_path.display(),
                target_physical.display()
            )
        });
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct rename onto path without symlink evaluation
pub fn unsafe_atomic_write(target: &Path, content: &[u8]) {
    let tmp = target.with_extension("tmp");
    std::fs::write(&tmp, content).unwrap();
    // DEFECT: If `target` is a symlink pointing to ~/dotfiles/config.toml,
    // this replaces the symlink itself with a regular file, destroying dotfile sync!
    std::fs::rename(tmp, target).unwrap();
}
```

**VERIFICATION METHOD**:
Create a temporary symlink pointing to a target file. Execute the write function with modified content. Assert via `fs::symlink_metadata` that the original path remains a symlink, its target path receives the updated bytes, and that circular symlinks (`a -> b -> a`) fail with an explicit "too many levels" error at iteration 40 without hanging the thread.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:51:06.333Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798707066333",
    "title": "Atomic Symlink-Preserving Configuration Mutation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "298d15ab3a890d3adc8f193a5850ad2288d94b751ee055229a945cc76b361f5f"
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
        "Harvested/verified timestamp recorded: 2026-12-31T08:51:06.334Z"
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
  "auth_token": "207cf8af155d6be74c91eaa4ec9899a2b2456bc5136b79a15fa82cb0fc0073f2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

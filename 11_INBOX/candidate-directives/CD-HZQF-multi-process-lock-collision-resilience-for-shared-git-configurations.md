# Candidate Directive: [CD-HZQF] Multi-Process Lock Collision Resilience for Shared Git Configurations

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "b328e036",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T11:09:49.479Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `b328e036`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T11:09:49.479Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When reading, writing, or unsetting configuration keys in a shared Git repository (`.git/config`), the client MUST NOT assume single-process ownership. The client MUST detect lock contention exit codes (`255` on Unix, `-1` on Windows) and implement a deadline-bounded backoff retry loop that inspects the actual presence of the lock file (`.git/config.lock`). If the lock file is missing but the command returns lock failure, the system MUST ratify an unheld counter threshold before giving up.

**WHY**:
In agent fleets, multiple autonomous workers execute operations (such as setting activity markers, storing session variables, and recording branch state) against a single repository simultaneously. Git 2.56 introduced `core.configLockTimeout` (default 1s), but older versions of Git or configurations with timeout disabled fail immediately with exit code 255/-1 when `config.lock` is acquired by a concurrent process. Without client-side backoff loops, hook invocations crash agent sessions.

**WHEN TO APPLY**:
Any application, daemon, or extension executing concurrent CLI Git operations across worktrees sharing a common `.git` directory (`git_common_dir`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/git/repository/config.rs
use std::path::{Path, PathBuf};
use std::process::{Command, Output};
use std::time::{Duration, Instant};
use anyhow::Context;

pub fn write_config_with_backoff(
    git_common_dir: &Path,
    args: &[&str],
    timeout: Duration,
) -> anyhow::Result<Output> {
    let config = git_common_dir.join("config");
    // Canonicalize path across symlinks and junctions
    let mut lock = dunce::canonicalize(&config)
        .unwrap_or(config)
        .into_os_string();
    lock.push(".lock");

    let deadline = Instant::now() + timeout;
    let mut unheld_attempts = 0;
    const POLL_INTERVAL: Duration = Duration::from_millis(25);

    loop {
        let output = Command::new("git")
            .args(args)
            .output()
            .context("Failed to spawn git process")?;

        // Git exits 255 (Unix) or -1 (Windows) on lock failure
        let exit_code = output.status.code();
        let is_lock_failure = matches!(exit_code, Some(255 | -1));

        if !is_lock_failure || unheld_attempts >= 3 || Instant::now() >= deadline {
            return Ok(output);
        }

        // Check if the physical lockfile exists on disk
        if Path::new(&lock).exists() {
            std::thread::sleep(POLL_INTERVAL);
        } else {
            // Lock collision reported, but lock file is gone (released mid-execution)
            // Allow up to 3 rapid retries to clear the race window
            unheld_attempts += 1;
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct invocation assuming Git config operations are infallible or self-locking
pub fn set_agent_marker(key: &str, val: &str) -> anyhow::Result<()> {
    let status = Command::new("git").args(["config", key, val]).status()?;
    if !status.success() {
        // Crashes concurrent agents when five agents write state markers simultaneously
        anyhow::bail!("git config write failed with exit code: {:?}", status.code());
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Integration test with simulated contention: Create a background thread holding an exclusive file handle on `.git/config.lock` for 300ms. Assert that `write_config_with_backoff` successfully writes the config once the lock file is released without surfacing errors or aborting.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:09:49.479Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283389479",
    "title": "Multi-Process Lock Collision Resilience for Shared Git Configurations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "645f179cd3961981635bc3a3b2bda4f540176175e69ceca6e32e60bb30e8fec1"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:09:49.479Z"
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
  "auth_token": "8040fe5541e06816357aba33cff808af8784e925f276107dcc2b4fa6ea8c7007"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

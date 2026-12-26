# Candidate Directive: [CD-IX40] Multi-Process Lock Collision Resilience for Shared Git Configurations

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:32.547Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:32.547Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:10:32.736Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283432736",
    "title": "Multi-Process Lock Collision Resilience for Shared Git Configurations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "26efb391a9d32ae5b123a28492c4632e3dec8383ee6250ab6d250444eaef0c40"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:10:32.736Z"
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
  "auth_token": "dd1427b85ec31b5e85d69627cfd443c0a87fa5aea02a8d032082cad29f54ca21"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

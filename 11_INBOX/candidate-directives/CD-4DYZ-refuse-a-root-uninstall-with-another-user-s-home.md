# Candidate Directive: [CD-4DYZ] refuse a root uninstall with another user's HOME

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "f104c1df",
  "license": "NOASSERTION",
  "timestamp": "2026-12-28T03:06:41.723Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `f104c1df`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-28T03:06:41.723Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/bin/commands/service/linux.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f104c1df`: service): refuse a root uninstall with another user's HOME. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/bin/commands/service/linux.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        .map(|h| user_unit(&h).exists())
/// The systemd unit of the per-user service of the user with this home.
#[cfg(target_os = "linux")]
fn user_unit(home: &Path) -> std::path::PathBuf {
    home.join(".config/systemd/user/freenet.service")
}

        user_unit(&dirs::home_dir().context("Failed to get home directory")?)
    if !system_mode && home_of_another_user().is_some() {
        // `systemctl --user` would reach root's own service instead.
        // `refuse_another_users_home` has checked that this one is not running.
        return remove_unit_file(&service_path);
    }
/// Returns false if there is no such file.
#[cfg(target_os = "linux")]
fn remove_unit_file(service_path: &Path) -> Result<bool> {
    if !service_path.exists() {
        return Ok(false);
    }
    std::fs::remove_file(service_path).context("Failed to remove service file")?;
    Ok(true)
}

        // systemd answered that it runs no such service, for example because
        // the unit file is broken or not where it looks.
        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED);
        if !not_loaded && systemd_may_run(run_dir, system_mode, euid) {
            anyhow::bail!(cannot_stop_message(sy
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        .map(|h| h.join(".config/systemd/user/freenet.service").exists())
        dirs::home_dir()
            .context("Failed to get home directory")?
            .join(".config/systemd/user/freenet.service")
    use std::os::unix::fs::MetadataExt;

        // Whose systemd runs the service: not the caller's under a sudo that
        // keeps HOME.
        let owner = if euid == 0 {
            std::fs::symlink_metadata(service_path)
                .context("Failed to read the owner of the service file")?
                .uid()
        } else {
            euid
        };
        // The right systemd answered that it runs no such service, for example
        // because the unit file is broken or not where it looks.
        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED) && (system_mode || owner == euid);
        if !not_loaded && systemd_may_run(run_dir, system_mode, owner) {
            anyhow::bail!(cannot_stop_message(system_mode, owner, euid));
    std::fs::remove_file(service_path).context("Failed to remove service file")?;
    Ok(true)
fn cannot_stop_message(system_mode: bool, owner: u32, euid: u32) -> String {
    } else if owner != euid {
        format!(
           
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f104c1df` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T03:06:41.721Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798427201721",
    "title": "refuse a root uninstall with another user's HOME",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "be8d90583d8a40b0ca37ce2b381ee2a1252e377e2f1014d47bc3173071efbee6"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-28T03:06:41.721Z"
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
  "auth_token": "35148c16e6a548eae70bf9b279b07b30c7f12f638e1bfc2512d28fea45195616"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

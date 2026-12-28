# Candidate Directive: [CD-9COJ] Disallow Dry-Run Exit Masking for Policy-Forbidden Invocations

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "f1845e4e",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-28T09:14:28.339Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `f1845e4e`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-28T09:14:28.339Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
A command-line interface or automation tool MUST NOT return exit status `0` (`SUCCESS`) on a `--dry-run` or preview execution if the requested operation is deprecated, disabled, or rejected by architectural security policies. `--dry-run` MUST only return `0` when the proposed mutation would succeed if executed without `--dry-run`. If an operation is unconditionally blocked, previewing it MUST output the structured preview or warning and return a non-zero exit status (`1` or specific error code).

**WHY**:
In automated CI/CD deployments and operator orchestration scripts, `--dry-run` is universally used as a pre-flight validation gate:
```bash
if tdln ext install --dry-run dangerous-plugin; then
    tdln ext install dangerous-plugin
fi
```
If the dry-run command returns exit code `0` when the feature is deprecated or blocked, the caller assumes the configuration is valid and safe to proceed. Returning exit code `1` while simultaneously emitting the preview to stdout/stderr preserves auditability and stops automation pipelines from progressing down invalid or dangerous code paths.

**WHEN TO APPLY**:
All CLI utilities supporting preview flags (`--dry-run`, `--check`, `--validate`, `--plan`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CliExit {
    Ok = 0,
    General = 1,
    Usage = 2,
    Auth = 3,
}

fn report_blocked_action(
    action: &str,
    err_msg: &str,
    dry_run: bool,
    json: bool,
) -> Result<CliExit, CliError> {
    if json {
        write_json_stdout(&json!({
            "action": action,
            "deprecated": true,
            "dry_run": dry_run,
            "blocked": true,
            "execution_blocked": true
        }))?;
    } else if dry_run {
        write_stdout_line(&format!("[dry-run] Extension {action} is blocked/deprecated: {err_msg}"))?;
    } else {
        write_stderr_line(err_msg)?;
    }
    // Universal Invariant: Blocked or illegal operations MUST fail the dry-run preflight.
    Ok(CliExit::General)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Returning Ok(0) on dry run for unsupported or forbidden operations
fn report_blocked_action_unsafe(action: &str, dry_run: bool) -> Result<CliExit, CliError> {
    if dry_run {
        // BUG: Preflight script thinks the operation is valid and executable!
        println!("[dry-run] Action {} is disabled", action);
        Ok(CliExit::Ok)
    } else {
        eprintln!("Action {} is disabled", action);
        Ok(CliExit::General)
    }
}
```

**VERIFICATION METHOD**:
CLI integration test verifying non-zero exit code on dry-run of blocked capabilities:
```rust
#[test]
fn test_blocked_extension_dry_run_exits_with_code_one() {
    let out = tdln_cmd().args(&["ext", "install", "--dry-run", "owner/repo"]).output().unwrap();
    assert_eq!(out.status.code(), Some(1));
    assert!(String::from_utf8_lossy(&out.stdout).contains("[dry-run]"));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:14:28.338Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449268338",
    "title": "Disallow Dry-Run Exit Masking for Policy-Forbidden Invocations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "889064e638a514dc8f485b66dd8b9f3a3ad6e844badeac969ebd6d768907f6e7"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:14:28.338Z"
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
  "auth_token": "b1b89d708801aded219f1df4ec6206fca2add7aa4c41ca2480f21deb98f1b7c6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

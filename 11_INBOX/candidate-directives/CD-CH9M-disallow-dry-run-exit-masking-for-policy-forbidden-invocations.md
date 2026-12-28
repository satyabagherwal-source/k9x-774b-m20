# Candidate Directive: [CD-CH9M] Disallow Dry-Run Exit Masking for Policy-Forbidden Invocations

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:16:54.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:16:54.023Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:54.250Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449414250",
    "title": "Disallow Dry-Run Exit Masking for Policy-Forbidden Invocations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1bac0393b3e25e7ceddd652b80b26c71318468a4c49911eab420468e0c393777"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:54.250Z"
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
  "auth_token": "10ae27813172a231eaabef63a6626d9445fdc93499d69ff8066dfc7038edec3b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-W0WM] Asymmetric Consent Mutation Invariant for Interactive CLI Prompts

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai-rtk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T12:33:39.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rtk-ai-rtk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai-rtk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T12:33:39.355Z`  
> **Learning ID**: `LEARN-EVO-rtk-ai-rtk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When prompting a user for privacy-sensitive configuration consent (e.g., telemetry opt-in under GDPR Art. 6/7), an interactive terminal flow MUST distinguish between the **Initial Unset Prompt** (`First`) and a **Subsequent Re-Prompt** triggered by schema changes or version bumps (`Again`).
- On `First`: Default-deny applies; pressing `<Enter>` (empty input) or any input other than explicit `y`/`yes` MUST evaluate to `false` (opt-out).
- On `Again`: State preservation applies; pressing `<Enter>` (empty input) MUST NOT alter the existing stored choice. The loop MUST prompt repeatedly until an explicit `y`/`yes` or `n`/`no` is provided, OR terminate preserving the previous state on EOF (0 bytes read).

**WHY**:
Treating an accidental `<Enter>` on a re-prompt as an implicit `false` revokes a user's explicitly configured telemetry status without their intention, corrupting cohort metrics and configuration state. Conversely, defaulting to `true` on empty input violates GDPR mandates for affirmative, unambiguous consent.

**WHEN TO APPLY**:
Any interactive CLI tool, onboarding script, or daemon asking for user consent where migrations or schema upgrades prompt the user across software lifecycle phases.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use anyhow::{Context, Result};
use std::io::BufRead;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ConsentQuestion {
    First,
    Again,
}

pub fn explicit_consent_answer(line: &str) -> Option<bool> {
    match line.trim().to_lowercase().as_str() {
        "y" | "yes" => Some(true),
        "n" | "no" => Some(false),
        _ => None,
    }
}

pub fn read_consent_answer(
    input: &mut impl BufRead,
    question: ConsentQuestion,
) -> Result<Option<bool>> {
    loop {
        let mut line = String::new();
        let bytes_read = input.read_line(&mut line).context("Failed to read user input")?;
        let answer = explicit_consent_answer(&line);

        // First prompt: Default-deny. Anything other than explicit 'yes' is false.
        if question != ConsentQuestion::Again {
            return Ok(Some(answer == Some(true)));
        }

        // Re-prompt (Again): EOF (0 bytes) returns None (preserve previous).
        // Valid answers (y/n) return Some(bool).
        // Empty string / invalid input re-prompts without changing state.
        if answer.is_some() || bytes_read == 0 {
            return Ok(answer);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:39.477Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992419477",
    "title": "Asymmetric Consent Mutation Invariant for Interactive CLI Prompts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai-rtk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e60bd671ebaecc0d441f64a3f879872de51955ad7404e576bdba63cd89edc6ff"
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
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:39.477Z"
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
  "auth_token": "5e07d7a2382e35ad869980f45400ae7142c646babd09f1ac429b6e9aba5dd8ca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-VXHO] Asymmetric Consent Mutation Invariant for Interactive CLI Prompts

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai/rtk",
  "source_url": "https://github.com/rtk-ai/rtk",
  "source_version": "771733e7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T12:33:35.052Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rtk-ai-rtk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (Revision: `771733e7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T12:33:35.052Z`  
> **Learning ID**: `learn-github-rtk-ai-rtk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        }
        eprint!("Please answer y or n: ");
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Conflating initial default-deny with subsequent migration prompts
pub fn bad_read_consent(input: &mut impl BufRead) -> bool {
    let mut line = String::new();
    input.read_line(&mut line).unwrap();
    // DANGER: If this is an upgrade prompt, pressing Enter wipes out the user's
    // previously given consent!
    line.trim().to_lowercase() == "y"
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_consent_migration_does_not_revoke_on_empty_enter() {
    let mut cursor = std::io::Cursor::new("\n\n");
    let result = read_consent_answer(&mut cursor, ConsentQuestion::Again).unwrap();
    assert_eq!(result, None, "Empty input on Re-Prompt must yield None to keep prior choice");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:35.051Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992415051",
    "title": "Asymmetric Consent Mutation Invariant for Interactive CLI Prompts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai/rtk",
    "source_uri": "https://github.com/rtk-ai/rtk",
    "source_version": "HEAD",
    "content_hash": "8c1345c7d3bf4914010be0c4f494fb682422d362e3c875c6cc5a6bda29ac89bc"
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
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:35.051Z"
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
  "auth_token": "0fcec90da611c31cf408b4b42b05b495f1ee8f01b071f7a387f2c6350994e944"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

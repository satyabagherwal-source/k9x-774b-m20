# Candidate Directive: [CD-K7C5] own scheduled tasks, allow add-resource into output dirs, and clarify

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "efaf7442",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-08T05:33:32.837Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `efaf7442`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-08T05:33:32.837Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ragfs/src/global_policy/frontmatter.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `681aff6b`: compile): own scheduled tasks, allow add-resource into output dirs, and clarify global policy errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ragfs/src/global_policy/frontmatter.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
                return Err(GlobalPolicyError::invalid(format!(
                    "policy field {} is not allowed; allowed fields are type, schema_version, default and rules",
                    quoted(&key)
                )));
    let policy_type = match type_value.ok_or_else(missing_fields)? {
        StrictValue::Str(value) => value,
        other => {
            return Err(GlobalPolicyError::invalid(format!(
                "policy field \"type\" must be a string, got {}",
                yaml_type_name(&other)
            )));
        }
    };
        return Err(GlobalPolicyError::invalid(format!(
            "invalid policy type: expected {POLICY_TYPE:?}, got {}",
            quoted(&policy_type)
        )));
    let default_text = expect_string(default_value.ok_or_else(missing_fields)?, "default")?;
    let default = PolicyEffect::parse(&default_text).ok_or_else(|| {
        GlobalPolicyError::invalid(format!(
            "policy default must be \"allow\" or \"deny\", got {}",
            quoted(&default_text)
        ))
    })?;
        other => {
            return Err(GlobalPolicyError::invalid(format!(
                "policy rules must be a list, got {}",
          
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
                return Err(GlobalPolicyError::invalid(
                    "policy fields must be type, schema_version, default and rules",
                ));
    let policy_type = expect_string(type_value.ok_or_else(missing_fields)?, "type")?;
        return Err(GlobalPolicyError::invalid("invalid policy type"));
    let default = PolicyEffect::parse(&expect_string(
        default_value.ok_or_else(missing_fields)?,
        "default",
    )?)
    .ok_or_else(|| GlobalPolicyError::invalid("policy requires an allow/deny default"))?;
        _ => {
            return Err(GlobalPolicyError::invalid("policy requires a rules list"));
        _ => Err(GlobalPolicyError::invalid(
            "policy schema_version must be an integer",
        )),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `681aff6b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T05:33:32.835Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796708012835",
    "title": "own scheduled tasks, allow add-resource into output dirs, and clarify",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine/OpenViking",
    "source_uri": "https://github.com/volcengine/OpenViking",
    "source_version": "HEAD",
    "content_hash": "0fac048e74ae2d5cd6658f6193f93ab2aeee0b44d51b3ef0bd95d12b8041f705"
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
        "Harvested/verified timestamp recorded: 2026-12-08T05:33:32.835Z"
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
  "auth_token": "8aae33777f66e13f8eb73b8d5a57bc238379a6de715b1658ea0837e0f2f52ec0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

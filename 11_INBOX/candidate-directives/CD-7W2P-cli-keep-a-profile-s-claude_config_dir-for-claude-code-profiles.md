# Candidate Directive: [CD-7W2P] cli): keep a profile's CLAUDE_CONFIG_DIR for Claude Code profiles

<!-- PROVENANCE_START
{
  "source_repository": "nolabs-ai-nono-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T16:25:47.623Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nolabs-ai-nono-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nolabs-ai-nono-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T16:25:47.623Z`  
> **Learning ID**: `LEARN-EVO-nolabs-ai-nono-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/nono-cli/src/sandbox_prepare.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nolabs-ai/nono. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e76d733f`: cli): keep a profile's CLAUDE_CONFIG_DIR for Claude Code profiles. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/nono-cli/src/sandbox_prepare.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Whether the host environment or the profile's `set_vars` already chose
/// Claude Code's config directory. nono's `~/.claude` default (and its
/// migration) must not override either: `set_vars` are appended in order, so a
/// later default would win over the profile's own value.
#[cfg(unix)]
fn claude_config_dir_is_chosen(profile_set_vars: Option<&[(String, String)]>) -> bool {
    std::env::var_os("CLAUDE_CONFIG_DIR").is_some()
        || profile_set_vars
            .is_some_and(|vars| vars.iter().any(|(key, _)| key == "CLAUDE_CONFIG_DIR"))
}

        } else if !claude_config_dir_is_chosen(profile_set_vars.as_deref()) {
    #[cfg(unix)]
    #[test]
    fn profile_set_claude_config_dir_is_not_overridden() {
        let _lock = crate::test_env::ENV_LOCK.lock().expect("env lock");
        let env = crate::test_env::EnvVarGuard::set_all(&[("CLAUDE_CONFIG_DIR", "")]);
        env.remove("CLAUDE_CONFIG_DIR");

        assert!(!claude_config_dir_is_chosen(None));
        let other = vec![("HOME".to_string(), "/home/u".to_string())];
        assert!(!claude_config_dir_is_chosen(Some(&other)));
        let chosen = vec![(
            "CLAUDE_CONFIG_DIR".to_string(),
            "/run
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        } else if std::env::var_os("CLAUDE_CONFIG_DIR").is_none() {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e76d733f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T16:25:47.804Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796228747804",
    "title": "cli): keep a profile's CLAUDE_CONFIG_DIR for Claude Code profiles",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nolabs-ai-nono-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1cc10270c75678e3556edca53dfb7f57142350e40a5a4835869bce5cf0d24b9f"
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
        "Harvested/verified timestamp recorded: 2026-12-02T16:25:47.805Z"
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
  "auth_token": "7a7bf0b976a4e929c4d310d00e616044cb81db0acba4ec2e52d8c1c1379a1fc4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

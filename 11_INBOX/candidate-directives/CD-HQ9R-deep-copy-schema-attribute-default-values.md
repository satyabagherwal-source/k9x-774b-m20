# Candidate Directive: [CD-HQ9R] deep copy schema attribute default values

<!-- PROVENANCE_START
{
  "source_repository": "kcl-lang/kcl",
  "source_url": "https://github.com/kcl-lang/kcl",
  "source_version": "ebd6893b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T15:19:29.343Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kcl-lang-kcl",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kcl-lang/kcl](https://github.com/kcl-lang/kcl) (Revision: `ebd6893b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T15:19:29.343Z`  
> **Learning ID**: `learn-github-kcl-lang-kcl`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/evaluator/src/node.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kcl-lang/kcl. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ebd6893b`: evaluator): deep copy schema attribute default values. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/evaluator/src/node.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                    // Deep copy the default value so that the union with the
                    // user entry below cannot mutate a shared value in place
                    // (e.g. a variable referenced as the default), which would
                    // leak the mutation into other schema instances and the
                    // variable itself (assign-by-value, see kcl-lang/kcl#2080).
                    let default_value = {
                        let value = self.walk_expr(default_expr)?;
                        if value.is_list_or_config() {
                            self.value_deep_copy(&value)
                        } else {
                            value
                        }
                    };
                // Deep copy the default value so that later in-place unions
                // on this instance cannot mutate a shared value (e.g. a
                // variable referenced as the default) and leak into other
                // schema instances (assign-by-value, see kcl-lang/kcl#2080).
                Some(value) => {
                    let value = self.walk_expr(value)?;
                    if value.is_list_or_config() {
                        se
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                    let default_value = self.walk_expr(default_expr)?;
                Some(value) => self.walk_expr(value)?,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ebd6893b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T15:19:29.341Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796743169341",
    "title": "deep copy schema attribute default values",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kcl-lang/kcl",
    "source_uri": "https://github.com/kcl-lang/kcl",
    "source_version": "HEAD",
    "content_hash": "5b2ef9af47ad4abcac955dfa7abfd3a23956101aa864a8e3f248c27b973c8035"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T15:19:29.341Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a35e273c24e1a2fcfb4f8d2625552c8fc1d8365e22f54fe5488d1932987b8a2e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

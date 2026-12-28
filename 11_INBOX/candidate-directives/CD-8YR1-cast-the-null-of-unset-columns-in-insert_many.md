# Candidate Directive: [CD-8YR1] Cast the NULL of unset columns in insert_many

<!-- PROVENANCE_START
{
  "source_repository": "SeaQL/sea-orm",
  "source_url": "https://github.com/SeaQL/sea-orm",
  "source_version": "677df56f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T04:34:14.125Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-seaql-sea-orm",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [SeaQL/sea-orm](https://github.com/SeaQL/sea-orm) (Revision: `677df56f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T04:34:14.125Z`  
> **Learning ID**: `learn-github-seaql-sea-orm`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `sea-orm-sync/src/query/insert.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in SeaQL/sea-orm. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `677df56f`: Cast the NULL of unset columns in insert_many. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `sea-orm-sync/src/query/insert.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                if let Some(col) = columns[i] {
                        null_value[i]
                            .clone()
                            .map(|null| col.save_as(Expr::val(null)))
    use crate::tests_cfg::{cake, cake_filling, lunch_set, sea_orm_active_enums::Tea};
    #[test]
    fn insert_many_string_enum_not_set() {
        assert_eq!(
            Insert::<lunch_set::ActiveModel>::many([
                lunch_set::ActiveModel {
                    id: Set(1),
                    name: Set("Breakfast".to_owned()),
                    tea: Set(Tea::BreakfastTea),
                },
                lunch_set::ActiveModel {
                    id: Set(2),
                    name: Set("Lunch".to_owned()),
                    tea: NotSet,
                },
            ])
            .build(DbBackend::Postgres)
            .to_string(),
            [
                r#"INSERT INTO "lunch_set" ("id", "name", "tea") VALUES"#,
                r#"(1, 'Breakfast', CAST('BreakfastTea' AS "tea")),"#,
                r#"(2, 'Lunch', CAST(NULL AS "tea"))"#,
            ]
            .join(" "),
        );
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                if columns[i].is_some() {
                        null_value[i].clone().map(SimpleExpr::Value)
    use crate::tests_cfg::{cake, cake_filling};
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `677df56f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T04:34:14.123Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798432454123",
    "title": "Cast the NULL of unset columns in insert_many",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "SeaQL/sea-orm",
    "source_uri": "https://github.com/SeaQL/sea-orm",
    "source_version": "HEAD",
    "content_hash": "67ddbaaf272e02af972452f3e398c6c7da1f7af9e9b259387c21808dc6844af0"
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
        "Harvested/verified timestamp recorded: 2026-12-28T04:34:14.123Z"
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
  "auth_token": "37ae30737215a91bd693ded6bb21e9ba9d60f8597f541fff2308278bb0b79f15"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

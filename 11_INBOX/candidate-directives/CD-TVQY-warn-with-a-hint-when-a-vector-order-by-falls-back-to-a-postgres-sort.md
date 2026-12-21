# Candidate Directive: [CD-TVQY] warn with a hint when a vector ORDER BY falls back to a Postgres sort

<!-- PROVENANCE_START
{
  "source_repository": "paradedb/paradedb",
  "source_url": "https://github.com/paradedb/paradedb",
  "source_version": "8701b90d",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-21T00:12:52.090Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-paradedb-paradedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb/paradedb](https://github.com/paradedb/paradedb) (Revision: `8701b90d`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-21T00:12:52.090Z`  
> **Learning ID**: `learn-github-paradedb-paradedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `basescan/src/postgres/customscan/basescan/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e598dc81`: vector): warn with a hint when a vector ORDER BY falls back to a Postgres sort. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `basescan/src/postgres/customscan/basescan/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::postgres::customscan::vector_sort::{VectorSortDecline, VectorSortReason};
            #[cfg(feature = "pg15")]
            let baserels = (*builder.args().root).all_baserels;
            #[cfg(not(feature = "pg15"))]
            let baserels = (*builder.args().root).all_query_rels;

            let vector_decline = match &topk_pathkey_info {
                PathKeyInfo::Unusable(UnusableReason::Vector(decline))
                    if raw_limit_offset.is_some() =>
                {
                    Some(decline)
                }
                _ => None,
            };
                && vector_decline.is_none()
                 has_vector_orderby: bool,
            let quals = extract_scan_quals(
                &mut builder,
                has_vector_orderby,
                &ann_null_tests,
                &mut deferred_plan_quals,
            );
            if missing_partial_index_predicate(paradedb_index.rd_indpred, &restrict_info) {
                return None;
            }

            let (mut quals, warn_only) = match quals {
                Some(q) => (q, None),
                None if has_window_aggs => (Qual::All, None),
                    (Qual::All,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                if let (
                    Some(limit_offset),
                    PathKeyInfo::Unusable(UnusableReason::VectorMetricMismatch {
                        field_metric,
                        op_metric,
                    }),
                ) = (&raw_limit_offset, &topk_pathkey_info)
                {
                    warn_vector_metric_mismatch(
                        limit_offset,
                        *field_metric,
                        *op_metric,
                        "PostgreSQL",
                        source_context.heaprel.name(),
                    );
                }
            let quals = extract_scan_quals(&mut builder, &ann_null_tests, &mut deferred_plan_quals);
            let mut quals = match quals {
                Some(q) => q,
                None if has_window_aggs => Qual::All,
                    Qual::All
                None => return None,
            if missing_partial_index_predicate(paradedb_index.rd_indpred, &restrict_info) {
                return None;
            }

            //
            // ===================
            // If we make it this far, we're going to
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e598dc81` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T00:12:52.087Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797811972087",
    "title": "warn with a hint when a vector ORDER BY falls back to a Postgres sort",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "paradedb/paradedb",
    "source_uri": "https://github.com/paradedb/paradedb",
    "source_version": "HEAD",
    "content_hash": "ab9cc82ab892a61de73420caf7d38d3fe6b7d5e5383d8df949030e711726dd63"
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
        "Harvested/verified timestamp recorded: 2026-12-21T00:12:52.087Z"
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
  "auth_token": "0b600abd09cc42fd766b046fea39c3351f7151f859cc88a153d28892e484f9f7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

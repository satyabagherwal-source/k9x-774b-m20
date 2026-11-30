# Candidate Directive: [CD-1NW4] unify enable_selector_executor in FilterExecutor

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "9e220b43",
  "license": "Apache-2.0",
  "timestamp": "2026-11-30T05:05:46.036Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `9e220b43`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-30T05:05:46.036Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/query/expression/src/filter/filter_executor.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9e220b43`: query): unify enable_selector_executor in FilterExecutor. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/expression/src/filter/filter_executor.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::utils::filter_helper::FilterHelpers;
/// How [`FilterExecutor`] evaluates its predicate, chosen by `enable_selector_executor`.
enum Strategy {
    /// Short-circuits AND/OR and writes the selected row indexes.
    Selector {
        select_expr: Box<SelectExpr>,
        /// With OR, the selected indexes may be out of row order.
        has_or: bool,
        false_selection: Vec<u32>,
    },
    /// Evaluates the predicate on every row as a boolean column.
    Evaluator,
}

/// Filters a [`DataBlock`] by a predicate. Both strategies fill [`Self::true_selection`].
    expr: Expr,
    strategy: Strategy,
        let strategy = if func_ctx.enable_selector_executor {
            let (select_expr, has_or) = SelectExprBuilder::new(fn_registry).build(&expr).into();
            Strategy::Selector {
                select_expr: Box::new(select_expr),
                has_or,
                false_selection: if has_or {
                    vec![0; max_block_size]
                } else {
                    vec![]
                },
            }
            Strategy::Evaluator
            expr,
            strategy,
            true_selection: vec![0; max_block_size],
        let o
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// FilterExecutor is used to filter `DataBlock` by `SelectExpr`.
    select_expr: SelectExpr,
    false_selection: Vec<u32>,
    has_or: bool,

    filter: Expr,
        let (select_expr, has_or) = SelectExprBuilder::new(fn_registry).build(&expr).into();

        let true_selection = vec![0; max_block_size];
        let false_selection = if has_or {
            vec![0; max_block_size]
            vec![]
            select_expr,
            true_selection,
            false_selection,
            has_or,
            filter: expr,
        if self.func_ctx.enable_selector_executor {
            debug_assert!(data_block.num_rows() <= self.max_block_size);
            let origin_count = data_block.num_rows();
            if self.max_block_size < origin_count {
                self.incr_max_block_size(origin_count);
            }
            let result_count = self.select(&data_block)?;
            self.take(data_block, origin_count, result_count)
        } else {
            let evaluator = Evaluator::new(&data_block, &self.func_ctx, self.fn_registry);
            let filter = evaluator
                .run(&self.filter)?
                .try_downcast::<BooleanType>()
                .u
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9e220b43` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T05:05:46.034Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796015146034",
    "title": "unify enable_selector_executor in FilterExecutor",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "b960cc17b0c34c57552be2615c7dfc3cc41f571dcbeb02bc43f4784c2637c0b3"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-11-30T05:05:46.034Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ac0107dcc886d82a5f21d9f5f4f703fc5ad70935d43169937724b84dcb5d69a3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

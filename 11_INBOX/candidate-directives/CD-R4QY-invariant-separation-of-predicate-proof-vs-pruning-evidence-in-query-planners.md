# Candidate Directive: [CD-R4QY] Invariant Separation of Predicate Proof vs. Pruning Evidence in Query Planners

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:29:33.758Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:29:33.758Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When building compile-time or scan-time static expression evaluators using zonemap/min-max/null row-group statistics, an engine **MUST NOT** propagate optional optimization hints or heuristic filter-prune callbacks as formal logic truth-values for disjunctions (`OR` branches). Optional pruning callbacks **MUST** only be applied to conjunctions (`AND`) where a false result guarantees total row-group exclusion.

**WHY**:
An optional filter wrapper (such as a runtime Bloom filter or a heuristic prefix match) has a private contract: if the check fails, the candidate row group does *not* contain matches for that specific clause. However, if the filter is evaluated as part of a disjunctive expression (`A OR B`), treating an unverified or optional pruning check on `A` as logically `FALSE` forces the engine to assume the disjunction hinges entirely on `B`. If `A` is an optional filter that technically allows every row through at scan time (e.g., an uninitialized bloom filter, dynamic probe hint, or loose prefix check), proving `A` false via heuristic pruning erroneously drops row groups where `A` might actually produce valid matches, causing silent query result corruption.

**WHEN TO APPLY**:
Apply in any query optimizer, storage pushdown evaluator, or columnar pruning framework whenever abstract expression statistics (`CanDeriveExpressionStatistics`) evaluate composite predicates combining exact domain comparisons (`<`, `<=`, `>`, `>=`, `=`, `IS NULL`) with scalar functions (`prefix()`) or dynamic runtime filters.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from src/planner/filter/expression_filter.cpp
bool CanPropagateExpressionStatistics(const Expression &expr) {
    switch (expr.GetExpressionClass()) {
    case ExpressionClass::BOUND_COMPARISON: {
        const auto &comp = expr.Cast<BoundComparisonExpression>();
        return CanDeriveExpressionStatistics(*comp.left) &&
               CanDeriveExpressionStatistics(*comp.right);
    }
    case ExpressionClass::BOUND_OPERATOR: {
        const auto &op = expr.Cast<BoundOperatorExpression>();
        if (expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NULL ||
            expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NOT_NULL) {
            return CanDeriveExpressionStatistics(*op.GetChildren()[0]);
        }
        return false;
    }
    case ExpressionClass::BOUND_FUNCTION: {
        const auto &func = expr.Cast<BoundFunctionExpression>();
        // CRITICAL INVARIANT: Optional wrapper functions describe private pruning predicates.
        // The wrapper itself is permissible to pass every row; it CANNOT serve as proof
        // of falsity inside an OR-branch.
        if (!func.Function().HasFilterPruneCallback() || IsOptionalInternalFunction(func)) {
            return false;
        }
        for (const auto &child : func.GetChildren()) {
            if (!CanDeriveExpressionStatistics(*child)) {
                return false;
            }
        }
        return true;
    }
    case ExpressionClass::BOUND_CONJUNCTION: {
        const auto &conj = expr.Cast<BoundConjunctionExpression>();
        for (const auto &child : conj.GetChildren()) {
            if (!CanPropagateExpressionStatistics(*child)) {
                return false;
            }
        }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:29:33.896Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067773896",
    "title": "Invariant Separation of Predicate Proof vs. Pruning Evidence in Query Planners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb-duckdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e68a72684a627c7631d6d047172aa2090af268f0826f624ef1a167f18f375789"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:29:33.896Z"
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
  "auth_token": "0a17ada369a77c559ae8fe0f0c3aa9b8f2d88edb35139728e4cef5c67f25f5bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-PTTU] Invariant Separation of Predicate Proof vs. Pruning Evidence in Query Planners

<!-- PROVENANCE_START
{
  "source_repository": "duckdb/duckdb",
  "source_url": "https://github.com/duckdb/duckdb",
  "source_version": "bdceff3c",
  "license": "MIT",
  "timestamp": "2026-12-12T09:28:33.090Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-duckdb-duckdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb/duckdb](https://github.com/duckdb/duckdb) (Revision: `bdceff3c`).  
> **License**: MIT | **Timestamp**: `2026-12-12T09:28:33.090Z`  
> **Learning ID**: `learn-github-duckdb-duckdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        return true;
    }
    default:
        return false;
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Blindly delegating bound function evaluation to pruning callbacks
// within arbitrary logical nodes.
bool CanPropagateExpressionStatistics(const Expression &expr) {
    if (expr.GetExpressionClass() == ExpressionClass::BOUND_FUNCTION) {
        // DEFECT: If this function is part of an OR tree (e.g., `prefix(s, 'foo') OR a > 10`),
        // returning true here allows CheckRowStatistics to evaluate an optional filter.
        // If the optional filter has no statistics, it defaults to FILTER_ALWAYS_FALSE,
        // corrupting disjunction logic!
        return true; 
    }
    return false;
}
```

**VERIFICATION METHOD**:
Enforce compliance via AST property tests comparing unoptimized sequential scans against pushed-down row-group pruned scans on synthetic tables with skewed data distributions across disjunctive boundaries:
```cpp
// Concrete verification harness
auto query = "SELECT sum(a) FROM table WHERE a > b OR c IS NULL;";
auto unoptimized = con.Query("SET disabled_optimizers='filter_pushdown'; " + query);
auto optimized = con.Query("PRAGMA enable_verification; " + query);
REQUIRE(unoptimized->Equals(*optimized));
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:28:33.088Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067713088",
    "title": "Invariant Separation of Predicate Proof vs. Pruning Evidence in Query Planners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb/duckdb",
    "source_uri": "https://github.com/duckdb/duckdb",
    "source_version": "HEAD",
    "content_hash": "a585f928257f0a0e32ee6f3d2945ac20f940bcd1e048bf3cd55661006695a446"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:28:33.088Z"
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
  "auth_token": "9f1ab5747e0b8aaafbef6569564c98ca6372b508d2f2e0e52d22544589aa6200"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

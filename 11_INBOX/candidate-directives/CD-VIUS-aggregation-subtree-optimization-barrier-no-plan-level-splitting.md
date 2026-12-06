# Candidate Directive: [CD-VIUS] Aggregation Subtree Optimization Barrier: No Plan-Level Splitting

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:58.113Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:58.113Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When optimizing aggregate functions (such as `AVG(x)` which internally requires $\sum(x)$ and $\text{Count}(x)$), the query planner **MUST NOT** decompose the aggregate node into separate relational plan operators ($\sum$, $\text{Count}$, and arithmetic division expressions) if the physical execution operator already computes both statistics in a single pass. Subexpression sharing and intermediate reuse **MUST** remain encapsulated inside the vector aggregate operator engine.

**WHY**:
Decomposing `AVG(x)` into `SUM(x) / COUNT(x)` in the logical/physical planner causes massive structural regressions:
1. **Join Amplification**: If placed above a join (e.g. `CROSS JOIN`), the finalizer division runs once per joined row rather than once per aggregation bucket.
2. **Pruning Defeat**: A query requesting only `AVG` or projecting outer expressions loses pruning invariants, computing redundant sum/count pipelines when downstream consumers require single scalar results.
3. **Double Accumulation vs Single Accumulation**: True performance gains in benchmarks like TPC-H Q1 come from avoiding calculating `AVG(l_quantity)` and `SUM(l_quantity)` across two distinct memory sweeps. Decomposing in the plan forces separate operator tracking rather than sharing the memory vector inside the accumulator.

**WHEN TO APPLY**:
Query optimizers, vectorized SQL execution engines, and analytical projection builders processing aggregate algebraic rewrites.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Correct: Keep aggregate intact in plan; share common argument subexpressions inside colexec
type GroupOperator struct {
	Aggregates []AggregationDef
	SharedMemo *SubexpressionMemo
}

func (op *GroupOperator) EvaluateBatch(bat *batch.Batch) error {
	// 1. Evaluate shared subexpression trees once per batch (e.g. bounded decimal conversions)
	for _, subexpr := range op.SharedMemo.PlainExpressions {
		if err := subexpr.Eval(bat); err != nil {
			return err
		}
	}

	// 2. Accumulate aggregates in single pass without rewriting AST
	for _, agg := range op.Aggregates {
		// Single sweep computes both sum and count accumulator in the SAME state block
		agg.Accumulate(bat)
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Splitting AVG in planner into SUM, COUNT, and Finalizer Expression
func PlanRewriteAvg(plan *Plan, col Column) PlanNode {
    // WRONG: Pollutes plan tree, causes join multiplication, breaks export serializers
    sumNode := NewAggNode(OpSum, col)
    countNode := NewAggNode(OpCount, col)
    divNode := NewBinaryOpNode(OpDiv, sumNode, countNode)
    return divNode
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:26:58.228Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545618228",
    "title": "Aggregation Subtree Optimization Barrier: No Plan-Level Splitting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin-matrixone-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "77cd67bebb77e3069fd4c092919a5fcc79d76e456c6a8b1f7ae09612f9d1916d"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:26:58.228Z"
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
  "auth_token": "dd727a2044a131bbdacd26a49b41b438cc6ec810a5812e4ee2c313873d1c15bf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

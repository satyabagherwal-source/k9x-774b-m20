# Candidate Directive: [CD-TSOO] Aggregation Subtree Optimization Barrier: No Plan-Level Splitting

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "38db73c9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T08:25:37.656Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `38db73c9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T08:25:37.656Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Run an optimizer unit test comparing plan tree nodes:
Assert that `EXPLAIN SELECT AVG(a), SUM(a) FROM t` outputs exactly two aggregate functions in a single `GROUP` node, and verify via row-execution counters that `AVG`'s division is invoked strictly equal to the number of grouped output tuples.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:25:37.655Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545537655",
    "title": "Aggregation Subtree Optimization Barrier: No Plan-Level Splitting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "48d7e753202667635bc54a8fbb8a7691dbdf3caadd3f695bf7a8fcff01ae425b"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:25:37.655Z"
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
  "auth_token": "d3d3b6242bc8d571cd542e837dbbe58ea5e10a0887301ea476390d797971e717"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-GOU5] wrong results from selection ORDER BY segment pruning under null handling

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "6de30cf3",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T01:07:34.974Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `6de30cf3`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T01:07:34.974Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pinot-core/src/main/java/org/apache/pinot/core/query/pruner/SelectionQuerySegmentPruner.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `abac5c11`: wrong results from selection ORDER BY segment pruning under null handling. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-core/src/main/java/org/apache/pinot/core/query/pruner/SelectionQuerySegmentPruner.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import org.apache.pinot.segment.spi.index.reader.NullValueVectorReader;
///   pruned when they might still hold a top-n matching row. With null handling enabled, a segment that may contain
///   nulls in the order-by column is always kept without contributing towards the LIMIT, and one that may contain
///   nulls in a predicate column never provably matches that predicate. Protected top-1 queries can also prune when
///   stable bounds prove that the remaining segments cannot beat a segment that is entirely within the row policy.
    // doc counts, which a filter invalidates).
    return orderByExpressions != null
        && orderByExpressions.get(0).getExpression().getType() == ExpressionContext.Type.IDENTIFIER;
    // Skip the pruning when a segment can have replaced or deleted docs, which are included in the total docs but not
    // returned. Check all the segments because a logical table can have both upsert and regular tables.
    for (IndexSegment segment : segments) {
      if (segment.getValidDocIds() != null || segment.hasDeletedDocIds()) {
        return segments;
      }
      // Read the total docs before checking nulls and min/max value, so that the checks cover all 
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import org.apache.pinot.spi.data.FieldSpec;
import org.apache.pinot.spi.data.Schema;
///   pruned when they might still hold a top-n matching row. The optimization is skipped when null handling is active
///   for the order-by/predicate columns because nulls are stored as a default value that pollutes the min/max
///   metadata (see #18685). Protected top-1 queries can also prune when stable bounds prove that the remaining
///   segments cannot beat a segment that is entirely within the row policy.
    // doc counts, which a filter invalidates). Additionally, null handling must not be active for the order-by column,
    // because nulls are stored as a default value that pollutes the column min/max metadata used for sorting and the
    // boundary.
    if (orderByExpressions == null) {
      return false;
    }
    ExpressionContext firstOrderByExpression = orderByExpressions.get(0).getExpression();
    return firstOrderByExpression.getType() == ExpressionContext.Type.IDENTIFIER
        && !isNullHandlingActive(query, firstOrderByExpression.getIdentifier());
    // The upsert and deleted-doc signals are uniform for an ordinary table, so the first segment suffices.
    IndexSegment 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `abac5c11` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T01:07:34.971Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797556054971",
    "title": "wrong results from selection ORDER BY segment pruning under null handling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "f5abf37db7f5d9dffa358eabb2adeacfdce92e13944e23533a508b2e516e69f8"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T01:07:34.971Z"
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
  "auth_token": "0b0960801bc67a140bbbd31d81f9fe0da9896d437c3a68e57178d38993ddc8e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-AGCC] Invariant Scope Cleanup in AST Tree Walkers

<!-- PROVENANCE_START
{
  "source_repository": "crate-crate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:02:19.624Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crate-crate-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate-crate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:02:19.624Z`  
> **Learning ID**: `LEARN-EVO-crate-crate-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When walking an Abstract Syntax Tree (AST) or expression graph where an ancestor node establishes a contextual validation state (such as an aggregate boundary, subquery scope, or transaction context), the visitor MUST wrap the traversal of child nodes in a `try ... finally` block that unconditionally clears or restores the context to its antecedent state upon unwinding. Mutating visitor context across siblings without unwinding is STRICTLY PROHIBITED.

**WHY**:
In visitor patterns where state flags or parent pointers are stored directly on the visitor context object (e.g., `context.aggregateFunctionVisited = symbol`), failing to reset state inside a `finally` block creates cross-sibling contamination. If an expression contains sibling subtrees (e.g., `SUM(a) + MAX(b)` or `COALESCE(SUM(a), 0)`), the validation flag set during the traversal of the first branch leaks into subsequent branches. This causes the validator to misinterpret independent sibling aggregates as illegal nested aggregates (e.g., falsely flagging `MAX(b)` as nested within `SUM(a)`), resulting in invalid query rejections.

**WHEN TO APPLY**:
Apply to all query analyzers, expression validators, compilers, linters, and AST visitors in Java, C++, Rust, Go, or TypeScript that track hierarchical node contexts (e.g., aggregate depths, nullability contexts, transaction barriers).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade invariant cleanup pattern in AST visitor
@Override
public Void visitFunction(Function symbol, ValidatorContext context) {
    switch (symbol.flavor()) {
        case AGGREGATE:
            if (context.aggregateFunctionVisited == null) {
                // Establish contextual boundary
                context.aggregateFunctionVisited = symbol;
                try {
                    // Traverse arguments under the aggregate boundary
                    for (Symbol arg : symbol.arguments()) {
                        arg.accept(this, context);
                    }
                } finally {
                    // MUST unwind context unconditionally on exit of this aggregate node
                    context.aggregateFunctionVisited = null;
                }
                break;
            } else {
                throw new UnsupportedOperationException(
                    String.format(
                        Locale.ENGLISH,
                        "Aggregate function calls cannot be nested '%s'",
                        symbol
                    )
                );
            }
        default:
            for (Symbol arg : symbol.arguments()) {
                arg.accept(this, context);
            }
            break;
    }
    return null;
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:02:19.834Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711339834",
    "title": "Invariant Scope Cleanup in AST Tree Walkers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate-crate-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b8e45130e8a886dc9d39c3d4c6b1654d0134fe85a3070b70be90be2cf05e431d"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:02:19.834Z"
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
  "auth_token": "fb3dded3479d36e04d5e6ce7c39a67aeb8309a980d7af4451abd505aefda7f95"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

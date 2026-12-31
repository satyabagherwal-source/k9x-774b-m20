# Candidate Directive: [CD-50K8] Invariant Scope Cleanup in AST Tree Walkers

<!-- PROVENANCE_START
{
  "source_repository": "crate/crate",
  "source_url": "https://github.com/crate/crate",
  "source_version": "d3dc826a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T09:58:06.104Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crate-crate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate/crate](https://github.com/crate/crate) (Revision: `d3dc826a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T09:58:06.104Z`  
> **Learning ID**: `learn-github-crate-crate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```java
// ANTI-PATTERN: Leaks contextual boundary state to subsequent sibling expressions
case AGGREGATE:
    if (context.aggregateFunctionVisited == null) {
        context.aggregateFunctionVisited = symbol;
        for (Symbol arg : symbol.arguments()) {
            arg.accept(this, context);
        }
        // DEFECT: aggregateFunctionVisited remains non-null after exiting the aggregate call!
        // Subsequent sibling nodes in expressions like `SUM(i) + MAX(i)` will see
        // aggregateFunctionVisited != null and throw a false-positive nested aggregate error.
        break;
    }
```

**VERIFICATION METHOD**:
Enforce AST state unwinding using property-based testing and unit test suites:
```java
@Test
public void testVisitorCleansContextAcrossSiblings() {
    ValidatorContext ctx = new ValidatorContext();
    Function expressionWithSiblings = createBinaryScalarFunction(
        createAggregateFunction("sum", columnRef("i")),
        createAggregateFunction("max", columnRef("i"))
    );
    OrderByWithAggregationValidator.INSTANCE.process(expressionWithSiblings, ctx);
    assertThat(ctx.aggregateFunctionVisited).isNull();
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:58:06.102Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711086102",
    "title": "Invariant Scope Cleanup in AST Tree Walkers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate/crate",
    "source_uri": "https://github.com/crate/crate",
    "source_version": "HEAD",
    "content_hash": "371e910bf3a6d33b1ffa58825916797653504d69a2240d6b4c63a5a04e7fd160"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:58:06.102Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "43a112515417fb0f821fed798e473a46ba1d8c46ebedc363fd1b4148e44174d5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

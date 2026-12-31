# Candidate Directive: [CD-AGCC] Disjunctive Validation Decoupling for Aliased Scoped Symbols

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When validating whether an expression or column reference in an ancillary clause (`ORDER BY`, `HAVING`) is legal relative to the projected projection list (`SELECT` target list), the resolution engine MUST evaluate both raw canonical references (`Reference`) and scoped/aliased symbols (`ScopedSymbol`, `AliasSymbol`) against the projection expressions before falling back to context-dependent bypasses (such as aggregate membership).

**WHY**:
Table aliasing (`SELECT (SUM(q0.i) + 0) FROM t0 AS q0 ORDER BY COALESCE(SUM(q0.i), 0)`) introduces multiple levels of symbol indirection: `ScopedSymbol`, `Reference`, and `AliasSymbol`. If column validation logic branches prematurely based on whether the reference sits inside an aggregation, and segregates `visitReference` from `visitField`/`ScopedSymbol`, references wrapped in aliased table qualifiers bypass the projection matching logic or hit unhandled type checks. This causes false-positive "field must appear in the SELECT clause" errors on valid SQL statements.

**WHEN TO APPLY**:
Apply to SQL planners, analytical engines, and database compilers when validating projection constraints, `DISTINCT` constraints, and `GROUP BY` column validation.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade column validation unifying Reference and ScopedSymbol
@Override
public Void visitReference(Reference ref, ValidatorContext context) {
    return validateColumn(ref, context);
}

@Override
public Void visitField(ScopedSymbol field, ValidatorContext context) {
    return validateColumn(field, context);
}

private static Void validateColumn(Symbol symbol, ValidatorContext context) {
    // Invariant 1: Columns inside an aggregate function do not need to be in output symbols
    if (context.aggregateFunctionVisited != null) {
        return null;
    }
    // Invariant 2: Direct match with output symbols
    if (context.outputSymbols.contains(symbol)) {
        return null;
    }
    // Invariant 3: Match against aliased symbols in output list
    for (Symbol outputSymbol : context.outputSymbols) {
        if (outputSymbol instanceof AliasSymbol aliasSymbol && aliasSymbol.symbol().equals(symbol)) {
            return null;
        }
    }
    // Invariant 4: Non-matching unaggregated column outside GROUP BY/output projections fails
    String template = context.isDistinct ? INVALID_FIELD_IN_DISTINCT_TEMPLATE : INVALID_FIELD_TEMPLATE;
    throw new UnsupportedOperationException(Symbols.format(template, symbol));
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Asymmetric validation paths for Reference vs ScopedSymbol
@Override
public Void visitReference(Reference ref, ValidatorContext context) {
    if (context.aggregateFunctionVisited == null) {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:02:19.836Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711339836",
    "title": "Disjunctive Validation Decoupling for Aliased Scoped Symbols",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate-crate-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e239084fc783efc4bd55946950a847f2f57f06e40b286433ec073bcb0be1b96e"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:02:19.836Z"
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
  "auth_token": "8d65c8c333680dd5343a5d99aacecfacc1109884b90d1fb646b70cd48bf6126b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

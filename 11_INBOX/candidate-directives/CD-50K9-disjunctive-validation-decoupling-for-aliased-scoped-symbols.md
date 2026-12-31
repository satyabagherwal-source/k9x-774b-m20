# Candidate Directive: [CD-50K9] Disjunctive Validation Decoupling for Aliased Scoped Symbols

<!-- PROVENANCE_START
{
  "source_repository": "crate/crate",
  "source_url": "https://github.com/crate/crate",
  "source_version": "d3dc826a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T09:58:06.105Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crate-crate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate/crate](https://github.com/crate/crate) (Revision: `d3dc826a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T09:58:06.105Z`  
> **Learning ID**: `learn-github-crate-crate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        return ensureOutputsContainColumn(ref, context);
    } else {
        return null;
    }
}

@Override
public Void visitField(ScopedSymbol field, ValidatorContext context) {
    // DEFECT: visitField completely ignores context.aggregateFunctionVisited!
    // Aliased references (which become ScopedSymbols) inside aggregates are unconditionally
    // checked against outputs, throwing illegal exceptions when inside an aggregate function.
    return ensureOutputsContainColumn(field, context);
}
```

**VERIFICATION METHOD**:
Execute parameterized queries verifying permutations of table aliases, column aliases, scalar operations, and aggregate arguments:
```java
@Test
public void testValidateColumnWithTableAliasInsideAggregate() {
    execute("CREATE TABLE t0 (i INT)");
    execute("INSERT INTO t0 VALUES (1), (2)");
    execute("REFRESH TABLE t0");
    // Verify aliased references within aggregates wrapped in scalar functions validate cleanly
    execute("SELECT (SUM(q0.i) + 0) AS g0 FROM t0 AS q0 ORDER BY COALESCE(SUM(q0.i), 0)");
    assertThat(response).hasRows("3");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:58:06.105Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711086105",
    "title": "Disjunctive Validation Decoupling for Aliased Scoped Symbols",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate/crate",
    "source_uri": "https://github.com/crate/crate",
    "source_version": "HEAD",
    "content_hash": "a4d2dbdf6f312af3568bc62f8b8caa678582b4cee2e71dfcf32e2003d0ccf4d7"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:58:06.105Z"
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
  "auth_token": "7ab226ec3e7dbff6530c04245c71927bf0328e2d1a7a2d6a3aa221aa1037da29"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

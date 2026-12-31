# Candidate Directive: ORDER BY Aggregate Expression Validation Leak and Alias Rejection (BUG-CRATE-20962)

- **Directive ID**: `CD-REV-94F785`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `crate-crate`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/crate-crate-learnings.md`
- **Observed At**: 2026-12-31T10:02:19.067Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
AST visitor state must always be cleaned up using structural `try ... finally` semantics. Divergent dispatch paths for symbol specializations (`Reference` vs `ScopedSymbol`) violate structural subtyping invariants unless consolidated into a single validator.
```

## Identified Root Cause / Problem
Two interacting bugs:
  1. In `OrderByWithAggregationValidator.java`, when visiting a `Function` of type `AGGREGATE`, `context.aggregateFunctionVisited = symbol` was set, but it was **never reset to `null`** when visitor traversal unwound. When traversing `SUM(i) + MAX(i)`, the first aggregate set the pointer. When the AST walker reached the second sibling aggregate `MAX(i)`, `context.aggregateFunctionVisited` was still non-null, tripping the nested-aggregate check.
  2. `visitField(ScopedSymbol field, ValidatorContext context)` called `ensureOutputsContainColumn(field, context)` without checking `context.aggregateFunctionVisited != null`. Table-aliased columns resolve to `ScopedSymbol` rather than raw `Reference`. Raw `Reference` had the aggregate check, while `ScopedSymbol` did not, causing asymmetric validation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

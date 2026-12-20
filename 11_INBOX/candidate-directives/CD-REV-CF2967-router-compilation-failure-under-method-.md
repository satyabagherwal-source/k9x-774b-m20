# Candidate Directive: Router Compilation Failure Under Method Chaining and Procedural Macro Churn (BUG-SALVO-02)

- **Directive ID**: `CD-REV-CF2967`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `salvo-rs-salvo`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`
- **Observed At**: 2026-12-20T08:30:38.311Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Higher-order conditional builder closures (`.then(|r| ...)`) in Rust frequently suffer from closure borrow-checker friction. Express conditional configuration using straightforward imperative re-assignment with owned values (`router = router.push(...)`).
```

## Identified Root Cause / Problem
The fluent builder pattern on `Router` consumed `self` by value in `.push()`, but the `.then()` higher-order closure lacked strict lifetime and ownership bounds, causing move conflicts and type unification failures when assigning modified router references across conditional branches.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

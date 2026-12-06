# Candidate Directive: Referential Stability Regression on `setValue` with Dirty Tracking (BUG-STATE-02)

- **Directive ID**: `CD-REV-CF6E9C`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `react-hook-form-react-hook-form`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/react-hook-form-react-hook-form-learnings.md`
- **Observed At**: 2026-12-06T09:05:53.209Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Mutating state containers must adhere to reference purity: emit a new reference if and only if internal state undergoes a functional transition.
```

## Identified Root Cause / Problem
The function managing dirty-flag recalculations executed an unconditional spread/re-instantiation of the top-level dictionary instead of checking if the target path was already registered as dirty.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

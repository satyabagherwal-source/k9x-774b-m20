# Candidate Directive: Silent Error Swallowing in Extension IPC Leading to Broken UI State (BUG-HUSH-01)

- **Directive ID**: `CD-REV-EAC6EF`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `oblador-hush`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/oblador-hush-learnings.md`
- **Observed At**: 2026-12-15T08:50:25.782Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Async states must strictly differentiate between *Pending* (`.undetermined`), *Success* (`.enabled`/`.disabled`), and *System Fault* (`.unavailable`). UI switches handling state enums must never discard errors into initial/pending cases.
```

## Identified Root Cause / Problem
Overloaded semantics of `.undetermined`. The initial loading state before the async check runs was identical to the failure state when the async check errored out.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

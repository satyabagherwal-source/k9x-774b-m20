# Candidate Directive: DQ Lock Actor Process Abortion Under RPC Faults (BUG-YTSAURUS-1916)

- **Directive ID**: `CD-REV-CAE81C`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `ytsaurus-ytsaurus`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`
- **Observed At**: 2026-12-20T09:50:20.415Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Strict-state actor handlers must either enforce a non-zero pending request count guard before transitioning or provide dead-letter absorption in intermediate states.
```

## Identified Root Cause / Problem
State transition occurred while concurrent sibling RPC completions were unresolved, violating actor state encapsulation by exposing a strict handler to an in-flight message race.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

# Candidate Directive: Race Condition & Cursor Poisoning in Non-Preloaded Dimension Tables (BUG-PINOT-DIM-LOOKUP-TOCTOU)

- **Directive ID**: `CD-REV-3A527D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `apache-pinot`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/apache-pinot-learnings.md`
- **Observed At**: 2026-12-29T09:41:59.256Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
When retrofitting zero-copy or memory-sparing mechanisms onto existing reader classes, any embedded read context holding cursor or chunk state must either be made thread-local or guarded by synchronization barriers.
```

## Identified Root Cause / Problem
Architectural design violated thread isolation: stateful column reader contexts were shared across concurrent query worker threads without synchronization.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

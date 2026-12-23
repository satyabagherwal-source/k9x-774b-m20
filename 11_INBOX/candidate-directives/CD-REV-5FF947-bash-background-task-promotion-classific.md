# Candidate Directive: Bash Background Task Promotion Classification Desynchronization (BUG-JCODE-01)

- **Directive ID**: `CD-REV-5FF947`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `1jehuang-jcode`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`
- **Observed At**: 2026-12-23T08:16:40.694Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Subsystem handoffs across distributed systems must never be conflated with terminal execution receipts. Always check lifecycle state before treating RPC returns as completions.
```

## Identified Root Cause / Problem
The orchestrator inspected transport status rather than domain-level lifecycle receipts. It failed to identify that a promotion event is not a task exit, and allowed callers to retry commands that were still modifying disk state on the worker.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

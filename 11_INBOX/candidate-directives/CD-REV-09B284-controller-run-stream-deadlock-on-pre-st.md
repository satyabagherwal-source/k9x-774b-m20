# Candidate Directive: Controller Run Stream Deadlock on Pre-Store Graceful Shutdown (BUG-KUBE-01)

- **Directive ID**: `CD-REV-09B284`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `kube-rs-kube`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/kube-rs-kube-learnings.md`
- **Observed At**: 2026-12-22T09:59:05.919Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Every asynchronous polling state machine with guard conditions (`if predicate`) on terminal events (`Ready(None)`) **MUST** provide an exhaustive terminal fallback branch (`Ready(None) => break Ready(None)`) to prevent permanent deadlock when the predicate is false.
```

## Identified Root Cause / Problem
The runner state machine monitored `scheduler.as_mut().hold().poll_next_unpin(cx)`. When the scheduler returned `Poll::Ready(None)` upon shutdown request, the match statement only checked `Poll::Ready(None) if has_active_slots => break Poll::Pending`. If `has_active_slots` was `false`, it fell through or failed to break with `Poll::Ready(None)`, leaving the runner blocked on a pending state with no wake-up trigger.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

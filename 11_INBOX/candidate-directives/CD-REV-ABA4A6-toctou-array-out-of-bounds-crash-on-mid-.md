# Candidate Directive: TOCTOU Array Out-of-Bounds Crash on Mid-Drag Span Deletion (BUG-TEND-02)

- **Directive ID**: `CD-REV-ABA4A6`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `alejandrobujan-tendedero`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/alejandrobujan-tendedero-learnings.md`
- **Observed At**: 2026-12-09T08:17:35.213Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Pointer manipulation sessions must validate index bounds prior to mutation on every single event tick, and key events mutating the active collection must be gated on whether an active pointer gesture (`grip == nil`) is in progress.
```

## Identified Root Cause / Problem
Stale index referencing combined with concurrent asynchronous input stream handling (simultaneous pointer drag and keyboard event mutation of array state).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

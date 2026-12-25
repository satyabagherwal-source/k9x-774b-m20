# Candidate Directive: VoiceOver & Accessibility Frame Desynchronization Post-Swipe (BUG-CALF-02)

- **Directive ID**: `CD-REV-6F756E`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `mohamedrejeb-calf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/mohamedrejeb-calf-learnings.md`
- **Observed At**: 2026-12-25T11:44:21.563Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
An embedded declarative subsystem will not automatically track mutations driven purely by external imperative animation engines. You must establish explicit lifecycle re-synchronization triggers.
```

## Identified Root Cause / Problem
Compose maintains accessibility node geometry in window-relative coordinates. During an iOS native navigation swipe, UIKit translates the container view controller's view. Compose does not listen to UIKit view layout transformations if no internal Compose resize occurs. Therefore, Compose's semantic tree retained the coordinates calculated midway through the swipe.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

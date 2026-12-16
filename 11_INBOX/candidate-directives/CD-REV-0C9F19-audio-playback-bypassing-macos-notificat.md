# Candidate Directive: Audio Playback Bypassing macOS Notification Center & Focus State (BUG-NOTIF-01)

- **Directive ID**: `CD-REV-0C9F19`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `anymorph-ai-morph-code`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/anymorph-ai-morph-code-learnings.md`
- **Observed At**: 2026-12-16T08:35:13.094Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never invoke hardware audio drivers directly for notifications; always encapsulate delivery parameters into platform-level notification envelopes (`UNNotificationRequest`).
```

## Identified Root Cause / Problem
The developer coupled notification presentation with local sound reproduction by manually dispatching `NSSound.play()` in `MorphNotificationManager.deliver(...)`, while configuring `UNMutableNotificationContent.sound = nil`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

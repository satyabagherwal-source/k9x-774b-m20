# Candidate Directive: Double-Tap Gesture Dropped Due to AWT Multi-Click Interval Mismatch (BUG-CROSSPASTE-02)

- **Directive ID**: `CD-REV-31E706`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `crosspaste-crosspaste-desktop`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`
- **Observed At**: 2026-12-14T09:05:34.989Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Multiplatform frameworks ported from mobile (such as Jetpack Compose) harbor hard-coded mobile-first assumptions (e.g., 300ms double-tap timeouts). Desktop implementations MUST bridge native platform properties (`awt.multiClickInterval`) into framework view configurations.
```

## Identified Root Cause / Problem
Compose Multiplatform Desktop's `PlatformContext.DefaultViewConfiguration` hard-coded the maximum double-tap delay to **300 ms**. However, desktop operating systems (specifically macOS and Windows) default to **500 ms** (or user-customized intervals configured in system preferences, exposed via AWT as `Toolkit.getDefaultToolkit().getDesktopProperty("awt.multiClickInterval")`). A double-click with a 380 ms gap was recognized by the host OS as a native double-click, but Compose's gesture detector discarded the second tap because it exceeded the hard-coded 300 ms threshold, treating it as two distinct single clicks.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

# Candidate Directive: Panel Desync & Lockout in Multi-App Workflow (BUG-TEND-01)

- **Directive ID**: `CD-REV-C760DB`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `alejandrobujan-tendedero`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/alejandrobujan-tendedero-learnings.md`
- **Observed At**: 2026-12-09T08:17:35.213Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Every floating or auxiliary window in a menu-bar/daemon application MUST explicitly configure `hidesOnDeactivate = false` unless intentionally bound to the lifecycle of an active frontmost modal session.
```

## Identified Root Cause / Problem
Omitting `panel.hidesOnDeactivate = false` on borderless `NSPanel` instances in an accessory application.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

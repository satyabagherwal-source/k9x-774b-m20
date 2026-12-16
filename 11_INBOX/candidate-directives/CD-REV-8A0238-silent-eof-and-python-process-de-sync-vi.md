# Candidate Directive: Silent EOF and Python Process De-sync via Nanosecond Timestamp Panic (BUG-CX-01)

- **Directive ID**: `CD-REV-8A0238`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `sfu-db-connector-x`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/sfu-db-connector-x-learnings.md`
- **Observed At**: 2026-12-16T08:35:48.042Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Code generation and builder associations must never duplicate type-system definitions across streaming and non-streaming destinations. All panic paths must maintain identical token-level error constants validated by `catch_unwind` tests.
```

## Identified Root Cause / Problem
1. `DateTime<Utc>::timestamp_nanos_opt()` returns `None` for timestamps outside the 64-bit integer nanosecond window (years 1677 to 2262).
  2. `arrowstream` and `arrow` had duplicated implementations of `ArrowAssoc` with divergence in panic string formats (`"out of range DateTime!"` vs `"out of range DateTime"`).
  3. No `std::panic::catch_unwind` bridge existed to convert worker thread panics into Python exceptions.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

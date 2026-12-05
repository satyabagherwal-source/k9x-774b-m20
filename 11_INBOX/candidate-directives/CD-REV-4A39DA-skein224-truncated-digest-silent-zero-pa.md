# Candidate Directive: Skein224 Truncated Digest Silent Zero-Padding (BUG-SKEIN-01)

- **Directive ID**: `CD-REV-4A39DA`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `rustcrypto-hashes`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/rustcrypto-hashes-learnings.md`
- **Observed At**: 2026-12-05T10:48:47.991Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
`chunks_exact_mut` is an invariant hazard when output types are generic over typenum array sizes (`OutputSizeUser`). When target slices are not guaranteed multiples of word lengths, either use `chunks_mut` or explicitly handle `.into_remainder()`.
```

## Identified Root Cause / Problem
The implementation used `chunks_exact_mut(8)` on `out: &mut Output<Self>`. For an output size of 28 bytes, `28 / 8 = 3` full chunks. The 3 chunks copied 24 bytes from the first 3 state words. The 4 remaining bytes were never processed, because `chunks_exact_mut` silently ignores the remainder without panicking or returning it unless `.into_remainder()` is checked.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

# Candidate Directive: Speculative MTP KV Cache Pointer Aliasing (BUG-MTP-02)

- **Directive ID**: `CD-REV-E5566B`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-autotrust-glm5.3-flash-e224-dgx-spark`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings.md`
- **Observed At**: 2026-12-12T11:15:16.766Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
In models where indexing parameters and representations are shared between draft and target heads, speculative rollback procedures must clear speculative state in both heads simultaneously.
```

## Identified Root Cause / Problem
The KV cache slot allocator reused buffer offsets between the base model and the MTP draft module without performing an atomic roll-back of the sequence pointer in the linear attention layers (`index_kpool: 4`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

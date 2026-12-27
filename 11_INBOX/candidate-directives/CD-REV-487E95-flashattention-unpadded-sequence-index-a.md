# Candidate Directive: FlashAttention Unpadded Sequence Index Alignment Drift (BUG-NOMIC-02)

- **Directive ID**: `CD-REV-487E95`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-nomic-ai-nomic-embed-text-v1.5`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-nomic-ai-nomic-embed-text-v1.5-learnings.md`
- **Observed At**: 2026-12-27T12:58:47.550Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
High-performance attention kernels that operate on ragged/flattened layouts MUST expose deterministic guarantees on output dimensionality, governed by configuration flags like `dense_seq_output`.
```

## Identified Root Cause / Problem
Passing `dense_seq_output: false` emits a flattened 1D tensor $[N_{\text{total\_tokens}}, D]$. Downstream pooling operations that expect standard 3D batch output $[B, S, D]$ fail or silently pool across token boundaries.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

# Candidate Directive: Recurrent State Allocation in Linear Attention Under Dynamic Batching (BUG-JEV-02)

- **Directive ID**: `CD-REV-AC1C58`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-autotrust-jev-27b-vl`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-autotrust-jev-27b-vl-learnings.md`
- **Observed At**: 2026-12-11T08:02:27.139Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Interleaved hybrid architectures require state managers that preserve both convolutional temporal buffers and recurrent linear states alongside standard key-value blocks.
```

## Identified Root Cause / Problem
The 1D conv kernel requires preserving the last $(K - 1)$ sequence steps ($4 - 1 = 3$ token embeddings) per layer. Standard attention caches only store projection matrices $(K, V)$ and discard hidden input state history.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

# Candidate Directive: Multimodal RoPE Dimension Desynchronization (BUG-SAGE-02)

- **Directive ID**: `CD-REV-88BD35`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-internscience-sage-a1.5`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-internscience-sage-a1.5-learnings.md`
- **Observed At**: 2026-12-16T08:16:42.024Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Rotary factor computations must validate the mathematical duality between frequency channel pairs and complex vector dimensions before slicing tensors.
```

## Identified Root Cause / Problem
The rotary embedding kernel attempted to slice 64 rotary channels, but the M-RoPE configuration specified sections totaling 32 channels. Because each section component ($T, H, W$) represents a 2D rotation pair (sine/cosine pairs of size $2 \times 32 = 64$), unaligned slice logic doubled the rotary dimensions or threw dimension mismatches against the un-rotated passthrough channel slice ($256 - 64 = 192$).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.

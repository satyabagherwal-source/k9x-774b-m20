# Candidate Directive: Double-Gated Short-Conv State Cache Dimension Misalignment During Single-Token Prefill/Decode

- **Directive ID**: `CD-REV-585E26`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-liquidai-lfm2.5-24b-a2b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-liquidai-lfm2.5-24b-a2b-learnings.md`
- **Observed At**: 2026-12-20T04:17:55.394Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Convolutional state space layers in autoregressive decoders must strictly enforce historical padding via state buffers during $T=1$ decoding, never relying on zero-padding or bare input passes.
```

## Identified Root Cause / Problem
Autoregressive decode feeds 1 token at a time ($T=1$). A causal Conv1D with $K=3$ requires at least $K$ elements along the temporal axis to produce an unpadded output. Without concatenating the persistent cached states $[T-2, T-1]$, the convolution fails boundary assertions.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
